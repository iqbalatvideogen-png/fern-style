# 3D investigation style bible (full)

## 1. Palette

| Role | Hex | Three.js colour | Notes |
| --- | --- | --- | --- |
| Void | `#0A1420` | `scene.background`, fog | Never pure black |
| Clay lit | `#B9C6CC` | clay material | Reads warm under the key |
| Plinth | `#5D6D78` | clayDark | |
| Floor | `#2B3742` | floor material | |
| Steel | `#90A4AF` | secondary props | |
| Cyan | `#72E6FF` | footprints, rim, routes | |
| Amber | `#FFAA42` | practicals, cursor | |
| Red | `#FF3752` | the event | ≤ 2 % of frame |
| Paper | `#F4F4EC` | mannequin, overlay text | |

Role colours for multiple figures: subject paper, second person cyan `#72E6FF`, staff steel `#90A4AF`, authority amber `#FFAA42`.

## 2. Overlay type

| Element | 16:9 | 9:16 | Font |
| --- | --- | --- | --- |
| Title | 80 px, tracking 16–30 | 84 px | Inter 200 |
| Clock | 42 px | 42 px | JetBrains Mono 500 |
| Clock label | 18 px caps, tracking 5 | 18 px | Inter 600 cyan |
| Event label | 30 px caps | 30 px | Inter 700 red/cyan on dark pill |
| Finding | 60 px | 64 px | Inter 300 |
| Note | 28 px | 28 px | Inter 400, 70 % paper |

## 3. Post and texture

- Vignette: radial 30 % → 70 % of the long side, to 60 % black.
- Grain: overlay 50 % of a 22-alpha noise tile, 6 tiles cycled.
- Optional bloom (UnrealBloomPass, strength 0.4, threshold 0.85) only for practicals and the red event.
- Dust points 0.025 m, 50 % opacity, drift ±0.08 m.

## 4. Camera numbers

| Rig | Values (16:9) | 9:16 change |
| --- | --- | --- |
| Orbit | R 15.5 m, H 8.5 m, FOV 34°, 90° sweep in 5.4 s | R 17, H 10.5, FOV 50° |
| Track | offset (+1.2, 5.2, 5.0), look (+0.5, 0.7, 0) | (+0.6, 6.4, 6.2) |
| Rise | 3.4 s ease in-out | plan height 21 m |
| Plan | height 17 m, up-vector −Z | |

## 5. Event encoding

| Thing | Encoding |
| --- | --- |
| Certain route | solid cyan footprints / line |
| Estimated route | dashed cyan, "estimated" tag |
| Critical event | red light up + red label + `beam_alarm_tick` |
| Timestamp | mono label on a dark pill, cyan; critical in red |
| Distance | paper dimension line with end ticks + mono value |

## 6. Sound map

| Event | Cue |
| --- | --- |
| Scene start | room tone in |
| Door | door creak |
| Step | footstep (one per stride, from `events`) |
| Event | alarm tick / red sting |
| Rise to plan | `riser` / swell |
| Finding | `sub_drop` / low hit |

Bed: `cyber_grid` (pulsing synth) or `docu_drone`, −9 dB under voice.

## 7. Narration

**Cinematic documentary** preset for setting and stakes; **News explainer** preset for timestamp-dense passages. Always say scene time explicitly when the clock changes meaning.
