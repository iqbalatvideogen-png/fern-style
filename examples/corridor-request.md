# Worked example: a fictional corridor break-in

Invented case for demonstrating the pipeline. With a real case, all dimensions and timestamps come from sourced records.

## Request

> "Fern-style 3D reconstruction of a break-in: someone walks down a corridor, breaks a sensor beam, and leaves through a side room. 8 minutes plus a 40-second Short. Show exactly how long it took."

## Decisions (brief.md)

- Variation: Night Maquette; Short uses Shorts Replay.
- Voice: ElevenLabs expressive v3, Cinematic documentary preset; timeline passages in News explainer preset.
- Scene time window 02:18:00 to 02:18:07 for the corridor walk, shown in real time (no compression).

## Spatial ledger (research/ledger.md extract)

| Item | Value | Source | Confidence |
| --- | --- | --- | --- |
| Corridor length walked | 6.60 m | floor plan (fictional) | high |
| Beam position | 3.30 m from start | plan | high |
| Walk start | 02:18:00 | log (fictional) | high |
| Beam broken | 02:18:03.5 | sensor log | high |
| Walk end | 02:18:07 | camera log | medium |

## Shot list extract

```json
[
  {"id": "S01", "beat": "B01", "start": 0.0, "end": 5.0, "visual": "orbit of lit maquette, title, clock 02:18:00:00", "camera": "orbit 90 deg", "text_on_screen": "THE CORRIDOR", "sfx": "room tone, door_creak", "style_skill": "fern-style"},
  {"id": "S02", "beat": "B02", "start": 5.0, "end": 12.0, "visual": "track walking mannequin, footprints, ruler", "camera": "track rig", "text_on_screen": "clock, distance", "sfx": "footstep x12", "style_skill": "fern-style"},
  {"id": "S03", "beat": "B02", "start": 9.0, "end": 12.0, "visual": "beam broken label, red light", "camera": "track continues", "text_on_screen": "BEAM BROKEN", "sfx": "beam_alarm_tick", "style_skill": "fern-style"},
  {"id": "S04", "beat": "B03", "start": 12.0, "end": 18.0, "visual": "rise to plan, dimension 6.60 m, three timestamps", "camera": "rise to top-down", "text_on_screen": "6.60 m in 7 seconds", "sfx": "riser, low_hit", "style_skill": "fern-style"}
]
```

The template renders exactly this sequence; replace the room builder with walls from the real plan.
