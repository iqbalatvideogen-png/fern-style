---
name: fern-style
description: >-
  Produces 3D reconstruction investigations in a Fern-style look: a lit clay maquette of the real
  location floating in a dark void, a faceless mannequin walking the reconstructed route, footprints,
  a running scene clock, dimension lines, and a camera that orbits, tracks and rises to a plan view.
  Covers Three.js scene building (cutaway rooms, materials, warm key and cool fill lighting, shadows,
  ACES tone mapping), procedural walk cycles, timeline and measurement overlays, split-timeline and
  blueprint variants, camera grammar, shot recipes, sound and narration, plus a runnable Three.js
  template in 16:9 and 9:16. Use when the user says "Fern-style", "like Fern", "3D crime
  reconstruction", "reconstruct the heist in 3D", "maquette investigation", "Kento Bento blueprint",
  "minute-by-minute reconstruction" or wants an event rebuilt spatially and in time.
---

# Fern-Style 3D Investigation

Rebuild a place as a clean clay model and replay what happened inside it, second by second. The viewer understands an event by seeing where things are, how far apart, and how long each move took. The skill covers building the maquette in Three.js, animating figures and the clock, and composing measurement overlays, rendered deterministically for 16:9 and 9:16.

## When to use

- Heists, escapes, accidents, disasters, security failures, sports incidents: any event where space and time are the evidence.
- Reconstructions from floor plans, reports, CCTV timestamps or court records.
- Minute-by-minute "how did this happen" timelines.

## When not to use

- Document-led mysteries with no spatial component: use `lemmino-noir-style`.
- Machines and how things work inside: use `branch-education-cutaway-style`.
- Ancient sites rebuilt for atmosphere: use `history-3d-reconstruction-style`.
- Character-driven cartoon reenactments: use `oversimplified-style`.

## Inputs

Read `brief.md`, `research/ledger.md`, `script/script.md`, `voice/words.json`, `storyboard/shots.json`. If missing, ask once:

1. The event and its time window (start and end times).
2. Plans, photos, dimensions and timestamps available, with sources.
3. People to represent (always faceless mannequins; colour-coded roles).
4. Length, aspects, variation.
5. Which facts are uncertain (they get dashed routes or "estimated" tags).

## Workflow

1. **Spatial ledger.** In `research/ledger.md` list rooms with dimensions, doors, objects, and each timed event (time, place, who, source, confidence). **Gate:** user approves the ledger; uncertain items marked.
2. **Blockout.** Build the maquette from boxes in metres (walls 0.15–0.2 m thick, cutaway height 1.2–1.6 m) following `references/maquette-build.md`. Render a plan view and compare to the source plan. **Gate:** layout approved.
3. **Style frame.** Lighting, materials, clock and overlays from `templates/scene.html`. Stills at t = 2.5, 7, 9.2, 17 in both aspects. **Gate.**
4. **Animated sample (10–20 s)**: orbit, one walk with clock, rise to plan. Render with `deterministic-canvas-engine/scripts/render_scene.py` (needs WebGL; see Troubleshooting). **Gate:** motion, pace, sound approved; record in `brief.md` `## Decisions`.
5. **Timeline sync.** Map scene time to film time per sequence (real time, slowed, or compressed with a visible "×4" tag). Store the mapping in `storyboard/shots.json` notes.
6. **First full scene.** **Gate.**
7. **Full production**, overlay readcheck, `events` (footsteps, doors, alarms) to `sound-design-mix`, then `video-assembly-render` and `video-quality-review`.

## Style bible

Details in `references/style-bible.md`; build steps in `references/maquette-build.md`.

### Palette (default "Night Maquette")

| Role | Hex | Use |
| --- | --- | --- |
| Void | `#0A1420` | Background and fog |
| Clay | `#B9C6CC` (lit) / `#5D6D78` (plinth) | Walls and objects |
| Steel | `#90A4AF` | Secondary objects, grid |
| Cyan | `#72E6FF` | Footprints, routes, time marks, rim light |
| Amber | `#FFAA42` | Practical lights, measurement cursor, highlights |
| Red | `#FF3752` | The critical event (beam, alarm, contact) |
| Paper | `#F4F4EC` | Overlay text, mannequins |

### Typography

- Titles and findings: `Inter` 200–300, wide tracking (0.2 em), 60–84 px.
- Clock and numbers: `JetBrains Mono` or `IBM Plex Mono` 500 (fallback DejaVu Sans Mono), 36–48 px, format `HH:MM:SS:FF`.
- Labels: Inter 600–700 caps 24–30 px on a dark 90 % pill.

### Materials and light

- Clay: MeshStandardMaterial roughness 0.8–0.9, metalness 0; no textures, or very faint noise normal.
- Key: warm spot (`#FFD7A8`) high and to the side, PCF soft shadows 2048 map; fill: hemisphere sky `#8FB4D0` ground `#101820` at 0.5; rim: cool directional `#6FD8FF` 0.6.
- Practicals: amber point lights in lamps and screens; red point light near the critical object, rising when the event happens.
- Tone mapping ACES Filmic, exposure 1.0–1.1, sRGB output. Fog from 20 to 50 m in void colour.
- Dust: 300–600 seeded points drifting in the key light.

### Figures

- Faceless capsule mannequins, 1.7–1.8 m, colour by role (paper = subject, cyan = staff, amber = police).
- Procedural walk: stride 0.55–0.75 m, hip swing ±0.45 rad, knee bend on the back half of the cycle, arm counter-swing 0.8×, 3–4 cm vertical bob. Use `walk-cycle-character-motion` for more detail.
- Footprints appear as the figure passes and stay as the route record.

### Overlay grammar

- Scene clock top centre, always visible during action; film time and scene time are never confused.
- Distance ruler or dimension lines with end ticks; values from the ledger.
- Event labels projected from 3D positions with leader lines, on dark pills.
- Uncertain routes: dashed; certain: solid.

### Camera grammar

- Establish: orbit 60–100° around the maquette at a high three-quarter view, 4–6 s.
- Action: track beside the figure, low (2–6 m above floor), looking slightly ahead.
- Explain: rise to a top-down plan (up-vector eased toward −Z to avoid flipping), then overlays.
- Never cut inside a continuous action; transitions are camera moves.

### Timing

- Orbit 4–6 s, track = duration of the action (compressed if over 15 s), rise 3–4 s, plan hold ≥ 3 s with overlays staggered 0.3 s.
- Clock frames update every film frame; time-lapse shows a "×N" tag.

### Sound palette

Bed `cyber_grid` or `docu_drone` (low synth pulse), −9 dB. Spot: room tone, `keystroke`-like soft ticks on clock jumps, footsteps synced to the walk events, door creak, alarm tick for the red event, `riser` into the plan rise, `sub_drop` on the finding.

### Narration

Measured, specific, time-stamped ("At 2:18 and three seconds, the beam is broken."). Use the **Cinematic documentary** preset for atmosphere and the **News explainer** preset for dense timeline passages.

### Dual aspect

16:9: maquette centred, clock top centre, findings bottom left. 9:16: wider FOV (50°), higher camera, clock below the title in the opener, findings centred above y 1700.

## Variations

1. **Night Maquette** (default): palette above.
2. **Blueprint**: background `#0B2A4A`, white line-only materials (EdgesGeometry, LineBasicMaterial), grid `#3E6E9E`, amber highlights. For Kento Bento-style schematic explanations.
3. **Split Timeline**: two synchronized viewports (left/right in 16:9, top/bottom in 9:16) with two clocks, for parallel actions (render two cameras into scissor regions).
4. **Daylight Model**: warm grey void `#D9D4CC`, white clay, soft sun, ink overlays `#1B1B1B`. For accidents and engineering failures.
5. **Shorts Replay**: 9:16, 20–40 s, one walk, clock large in the top band, rise to plan in the last 5 s.

## Quality checklist

- [ ] Every dimension and timestamp on screen is in `research/ledger.md`; estimates are tagged "estimated" and drawn dashed.
- [ ] Mannequins are faceless; no likeness of real people; victims are not depicted in harm.
- [ ] Scene clock is consistent with the narration and the ledger at every event.
- [ ] Film-time compression is shown (×N tag) when used.
- [ ] Plan view matches the source plan (overlay check).
- [ ] Overlays readable: dark pills behind labels over lit walls; text in safe areas; readcheck passes.
- [ ] Deterministic: figure pose, dust and camera are pure functions of t.
- [ ] Both aspects checked at 3+ timestamps.

## Common mistakes

- Walls too tall: the camera cannot see inside. Cut away to 1.2–1.6 m or hide the near wall.
- Camera flips at the top of the rise. Interpolate the up-vector toward −Z.
- Walking that slides. Stride length × steps must equal the distance covered.
- Clock driven by film time instead of scene time.
- Overlays drawn in 2D but not projected from 3D, so they drift off the objects.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Black frame / "WebGL context could not be created" in headless | Run Chromium with GPU access (outside restrictive sandboxes) or `--use-angle=swiftshader --enable-unsafe-swiftshader`. |
| Three.js does not load offline | Pin `three@0.160.0`; cache the module and serve it locally or route the CDN URL in Playwright. |
| Shadow acne | `shadow.bias = -0.0004`, enlarge map, tighten the spot angle. |
| Overlays lag the 3D by a frame | Project after `camera.updateMatrixWorld()` in the same `renderAt`. |
| Label unreadable on lit wall | Add the dark pill (90 %) and keep labels ≥ 26 px. |

## Works with

- Receives from: `deep-topic-research`, `source-verification`, `story-architecture`, `storyboard-shot-planning`.
- Uses: `walk-cycle-character-motion`, `camera-direction-cinematics`, `deterministic-canvas-engine`, `voiceover-direction`.
- Hands off to: `sound-design-mix`, `video-assembly-render`, `video-quality-review`.
- Alternatives: `lemmino-noir-style`, `branch-education-cutaway-style`, `history-3d-reconstruction-style`, `bytebytego-system-design-style`.

References: `references/maquette-build.md` (Three.js build steps, walk cycle, overlays), `references/style-bible.md`, `references/shot-recipes.md`, `templates/scene.html` (18 s: orbit, walk with clock and beam, rise to plan), `examples/corridor-request.md`.
