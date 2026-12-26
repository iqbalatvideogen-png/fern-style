# Building the maquette in Three.js

The template `templates/scene.html` implements every step below. Units are metres; +X along the main corridor, +Y up, +Z toward the camera's default side.

## 1. Renderer and compositing

- Import map pins `three@0.160.0` from cdn.jsdelivr.net.
- Render into an offscreen canvas (`WebGLRenderer({ antialias: true, preserveDrawingBuffer: true })`), then `ctx.drawImage(gl, 0, 0)` onto the 2D `#stage` canvas and draw overlays (clock, labels, rulers, grain) in 2D on top. This keeps the scene contract: one `<canvas id="stage">`.
- `renderer.shadowMap.type = PCFSoftShadowMap`, `toneMapping = ACESFilmicToneMapping`, `outputColorSpace = SRGBColorSpace`, `setPixelRatio(1)` for deterministic size.

## 2. Plinth, floor, grid

- Plinth: box 1–2 m larger than the footprint, 0.5 m tall, dark clay.
- Floor: thin box with dark floor material; `GridHelper` at 0.5 m spacing just above the floor for a survey feel.

## 3. Walls from a plan

Write walls as segments `[x1, z1, x2, z2]` from the source plan, then build each as a box of length = segment length, height WH, thickness T, rotated to the segment angle. Leave gaps for doors (0.9–1.4 m). Doors are a pivot `Group` at the hinge with the leaf offset by half its width; animate `rotation.y`.

```js
function wall([x1, z1, x2, z2], WH = 1.4, T = 0.18) {
  const len = Math.hypot(x2 - x1, z2 - z1), m = new THREE.Mesh(new THREE.BoxGeometry(len, WH, T), clay);
  m.position.set((x1 + x2) / 2, WH / 2, (z1 + z2) / 2); m.rotation.y = -Math.atan2(z2 - z1, x2 - x1);
  m.castShadow = m.receiveShadow = true; scene.add(m); return m;
}
```

## 4. Props

Simple boxes and cylinders: desks (top + legs), cabinets, shelves, vehicles as rounded boxes. Keep under 200 meshes; merge static geometry with `BufferGeometryUtils.mergeGeometries` if needed.

## 5. Lights

| Light | Settings |
| --- | --- |
| Hemisphere | sky `#8FB4D0`, ground `#101820`, 0.5–0.6 |
| Key SpotLight | `#FFD7A8`, intensity ~300 (physical units, r160), distance 40, angle 0.55, penumbra 0.6, castShadow, map 2048 |
| Rim Directional | `#6FD8FF`, 0.6, from behind-right |
| Practical PointLight | `#FFAA42`, 5–6, distance 4, decay 2 |
| Event PointLight | `#FF3752`, 0 → 4 when the event fires |

## 6. Mannequin and walk cycle

Hierarchy: `fig` group → torso capsule, head sphere, four limbs. Each limb: hip group → upper capsule → knee group → lower capsule.

Phase from distance, not time, so feet never slide: `ph = (x − x0) / stride · π`.

- Hips: `rotation.z = ±sin(ph) · 0.48`
- Knees: bend `−max(0, ∓cos(ph)) · 0.7`
- Arms: counter-swing `∓sin(ph) · 0.38`, elbows 0.25
- Body bob: `|sin(ph)| · 0.035`
- Footprints: one per stride, alternating ±0.11 m from the centre line, visible once `x` passes them.

For turns, move the figure along a polyline, set `fig.rotation.y` to the segment heading, and ease heading changes over 0.3 s.

## 7. Scene clock

`sceneSeconds = lerp(eventStart, eventEnd, clamp((t − filmStart) / (filmEnd − filmStart)))`. Format `HH:MM:SS:FF` with FF = frames at 30 fps. When the film compresses time, show "×N" next to the clock.

## 8. Camera choreography

Blend three rigs with eased weights:
- Orbit: position on a circle of radius R at height H around the target; angle eased over the shot.
- Track: offset from the figure (`fx + 1.2, 5.2, 5.0`), look slightly ahead.
- Plan: high above the centre, look straight down; up-vector lerps from (0,1,0) to (0,0,−1) to avoid gimbal flip.
`pos = orbit.lerp(track, kB).lerp(plan, kC)`; same for look target.

## 9. Overlays projected from 3D

`v.clone().project(camera)` → NDC → pixels: `x = (p.x/2 + 0.5)·W`, `y = (−p.y/2 + 0.5)·H`. Do this after `camera.updateMatrixWorld()`. Clamp labels inside the safe area and connect with a leader to the true point.

## 10. Determinism checklist

No `Math.random()`; dust and grain from `mulberry32`; figure pose, door angle, light intensity and camera are functions of t only; `renderAt(t)` renders synchronously; `ready` resolves after fonts and the first render.

## 11. Film time vs scene time (freezes, slow motion)

Write one function per timeline and use it everywhere (figures, cars, clock, labels):

```js
const sMain = t => t < 2.4 ? t - 2.4 : t < 11 ? 0 : (t - 11) * 0.5;   // real time, freeze (PAUSED), then x0.5
```

The clock shows `sMain(t)`, never `t`. Show a tag beside the clock for every non-1:1 stretch: `PAUSED` on an amber pill, `×0.5 SLOW` on a cyan pill. Freeze for 0.8–1.2 s at the critical instant so the viewer can read a live value (speed, distance) before the action continues.

## 12. Motion with real kinematics

When the evidence is a distance (stopping, falling, sliding), drive the object from the physics, not from an ease curve: constant speed `v` for the reaction time, then constant deceleration `a = v² / (2·d)` until it stops. Display the live speed on a pill above the object; paint the distance covered in each phase onto the floor as translucent strips (cyan = reaction, amber = braking) that grow with the object.

## 13. Cheap light on CPU WebGL

Headless renders often run on swiftshader (CPU). Cost grows with pixels × lights. Budget: hemisphere + one shadow-casting directional + one rim + at most one spot. Fake everything else:

```js
function glowDisc(x, y, z, size, tex, color = 0xffffff) {   // tex: radial-gradient CanvasTexture
  const m = new THREE.Mesh(new THREE.PlaneGeometry(size, size), new THREE.MeshBasicMaterial({ map: tex, color,
    transparent: true, blending: THREE.AdditiveBlending, depthWrite: false, toneMapped: false }));
  m.rotation.x = -Math.PI / 2; m.position.set(x, y, z); scene.add(m); return m;
}
```

Use it for street-lamp pools and the red "event" glow (animate `material.opacity`).

## 14. Overlay safety

- Overlay-coloured materials (footprints, beams, strips, ghosts): `toneMapped: false`.
- Projected labels: skip when the anchor is off screen; clamp pills inside the safe area and above the caption band.
- Bottom scrim behind thin titles and findings when the maquette behind them is lit.
