# Fern-Style 3D Investigation

> Lit 3D maquettes and isometric rooms that reconstruct events with timelines and measured camera.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Explainer animation styles). Version 1.3.1.

Produces 3D reconstruction investigations in a Fern-style look: a lit clay maquette of the real location floating in a dark void, a faceless mannequin walking the reconstructed route, footprints, a running scene clock, dimension lines, and a camera that orbits, tracks and rises to a plan view. Covers Three.js scene building (cutaway rooms, materials, warm key and cool fill lighting, shadows, ACES tone mapping), procedural walk cycles, timeline and measurement overlays, split-timeline and blueprint variants, camera grammar, shot recipes, sound and narration, plus a runnable Three.js template in 16:9 and 9:16. Use when the user says "Fern-style", "like Fern", "3D crime reconstruction", "reconstruct the heist in 3D", "maquette investigation", "Kento Bento blueprint", "minute-by-minute reconstruction" or wants an event rebuilt spatially and in time.

## Demo film

[![23 Metres: A Stopping Distance, Reconstructed](examples/demo/preview.gif)](examples/demo/demo-16x9.mp4)

**23 Metres: A Stopping Distance, Reconstructed**: A clay-model street replays the moment a ball rolls into the road, at 30 mph and then at 40 mph, with a running scene clock and dimension lines.
36 s · 16:9 · no narration, the script is shown as captions (CC) · [watch the full film](examples/demo/demo-16x9.mp4) · [captions file](examples/demo/cc.srt) · [poster](examples/demo/poster.jpg)

The film is rendered entirely from code by this skill ([`demo.html`](examples/demo/demo.html)). Rebuild it from the
central repository with `python3 tools/make_demo.py fern-style`.

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/fern-style.git ~/.claude/skills/fern-style
```

Project-only install: clone into `<your-project>/.claude/skills/fern-style` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `fern-style` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the fern-style skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  corridor-request.md
  demo/
    cc.srt
    demo-16x9.mp4
    demo.html
    demo.json
    poster.jpg
    preview.gif
    readcheck.json
references/
  maquette-build.md
  shot-recipes.md
  style-bible.md
templates/
  scene.html
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Inspired by the publicly visible techniques of fern. This is an independent, original skill: it is not affiliated with or endorsed by them, and it contains none of their assets. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
