<div align="center">

# SHOW OPEN SLAM

### A beat-grid driven Agent Skill for AI title-opener videos

[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=flat-square)](./LICENSE)

简体中文 · [English](./README.en.md)

![Showcase montage](./assets/images/demo.gif)

</div>

The GIF above is a silent loop. The full clips include audio — open any poster in the [Demo](#demo) section below to play them with sound.

## What it is

SHOW OPEN SLAM is an Agent Skill for producing 3–15 second title-opener clips for corporate events, product launches, LED stage screens, electronic music shows, and short-video intros.

The workflow starts from a BPM beat grid, then plans shots, transitions, and music so that every cut, flash, and the final title land on the beat. Two generation paths are supported: a visual video-model path with first/last-frame reference images, and a code-render path (HTML/Canvas) where typography and timing are fully deterministic. Delivery is checked with ffmpeg and numpy rather than eyeballing.

## Demo

GitHub does not inline-play MP4 files in README files. Click a poster to open the video page (with audio).

| Poster (click to play) | Description | Specs |
| --- | --- | --- |
| [![Cyber glitch VJ](./assets/images/posters/neon-visual.jpg)](./assets/videos/gemini-neon-visual-10s.mp4) | Cyber-glitch VJ opener, visual-model path, five-segment edit, two-line end title | 1080p · 10s · 120 BPM |
| [![Text-to-video cyber cut](./assets/images/posters/cyber-glitch.jpg)](./assets/videos/doubao-cyber-glitch-10s.mp4) | Holographic profile portrait and neon ring tunnels, pure text-to-video | 720p · 10s |
| [![Gold dust particles](./assets/images/posters/gold-dust.jpg)](./assets/videos/doubao-gold-dust-12s.mp4) | Black-and-gold dust particles converging into the title | 720p · 12s |
| [![Oriental ink wash](./assets/images/posters/oriental-ink.jpg)](./assets/videos/doubao-oriental-ink-15s.mp4) | Line-art zodiac animal, koi and auspicious clouds, slow-paced cut | 720p · 15s |
| [![Candy bubbles](./assets/images/posters/candy-bubbles.jpg)](./assets/videos/doubao-candy-bubbles-8s.mp4) | Macro soap bubbles and dot-filled typography | 720p · 8s |
| [![Code-rendered kinetic type](./assets/images/posters/code-swiss.jpg)](./assets/videos/code-swiss-kinetic-10s.mp4) | Code-rendered path, Swiss-style kinetic typography | 1080p · 10s · 128 BPM |

Every clip keeps the screen free of text, numbers, and watermarks until the end title, which is always an upright two-line `SHOW OPEN`.

## Features

- **Beat grid**: cuts are planned against beat length (60/BPM); visual accents land on full or half beats.
- **Typography control**: the title comes from a reference image or code rendering, never straight from a video model. No text before the end title; letter-by-letter spelling checks.
- **Quantified checks**: ffmpeg and numpy measure beat alignment, timing error, grid recall, and loudness. A failing check sends the clip back for revision, up to three rounds.
- **Flash safety**: no more than 3 full-screen white flashes in any 3-second window, each lasting at most 3 frames — suitable for LED walls and live broadcast.
- **Separate audio mix**: layered instrumental electronic music with drums quantized to half beats; the title's first frame aligns with the musical downbeat.
- **Two generation paths**: the visual-model path favors cinematic look, while the code path guarantees typographic accuracy and millisecond-level timing.
- **Eight style templates**: ready-to-copy prompts live in [`examples/`](./examples) and work with any mainstream video generation platform.

## Styles

![Eight style overview](./assets/images/style-map.png)

| # | Style | Visual keywords | Reference BPM | Prompt |
| --- | --- | --- | --- | --- |
| 1 | Luxury gold particles | Champagne gold, crystal shards, converging metal | ~155 | [01](./examples/01-luxury-gold-particles.md) |
| 2 | Cyber glitch VJ | RGB split, glitch slices, HUD tunnels | ~120 | [02](./examples/02-cyber-glitch-vj.md) |
| 3 | Synthwave neon | Purple/pink/cyan, grid horizon, synthwave | ~110 | [03](./examples/03-synthwave-neon.md) |
| 4 | Tech business HUD | Blue-white light beams, networks, data rings | ~124 | [04](./examples/04-tech-hud-blue.md) |
| 5 | Minimal kinetic type | Flat background, large type, hard-cut layout | ~128 | [05](./examples/05-minimal-kinetic-type.md) |
| 6 | 3D liquid chrome | Liquid metal, holographic reflection, brushed mirror | ~100 | [06](./examples/06-liquid-chrome-logo.md) |
| 7 | Red-and-gold oriental | Gilded ink wash, auspicious clouds, calligraphic title | ~120 | [07](./examples/07-red-gold-oriental.md) |
| 8 | Vaporwave VHS | Pink/cyan contrast, CRT scanlines, tape noise | ~96 | [08](./examples/08-vaporwave-vhs.md) |

Representational elements in styles such as the oriental variant (zodiac animals, ink objects, plaster busts) require user-supplied reference images rather than free generation. Realistic human likenesses, public figures, and recognizable IP are out of scope.

## Workflow

1. Lock duration, aspect ratio, and BPM, then pick a style.
2. Generate a text-free first frame and a title-bearing last frame; review spelling and composition before producing any video.
3. Run image-to-video on the visual path, or render a frame sequence directly on the code path.
4. Edit to the beat grid and mix instrumental electronic music.
5. Run the quantitative checks, revise as needed, and export with optional upscaling.

## Quantitative acceptance criteria

| Metric | Pass threshold | How it is measured |
| --- | --- | --- |
| Visual accent hit rate (±1 frame) | ≥ 70% | Frame differencing and luminance jumps mapped onto the beat grid |
| Median timing error | ≤ 1 frame (33 ms at 30 fps) | Distance from each accent to the nearest grid line |
| Grid recall in the climax section | 100% | Every grid beat needs a perceptible visual accent |
| Loudness curve | Non-decreasing overall, peaking at the title section | Windowed RMS analysis |
| Peak safety | Peak ≤ 0.97, no clipping, no vocals | Waveform peak detection |
| Container specs | 30 fps CFR, exact frame count for duration, yuv420p, faststart (`moov` first) | ffprobe |

The two 10-second samples in this repo reach 95.7% hit rate on the visual path (median error 0.5 frame) and 100% (42/42 accents) on the code path.

## Install

For clients that support Agent Skills, copy the skill folder into the skills directory:

```bash
# Claude Code, Codex, and similar clients
cp -r skills/show-open-slam ~/.claude/skills/

# Or as a project-level skill
mkdir -p .claude/skills && cp -r skills/show-open-slam .claude/skills/
```

For clients without a skill mechanism, paste [`SKILL.md`](./skills/show-open-slam/SKILL.md) and the needed `references/` documents into custom instructions or project context. All content is platform-neutral Markdown.

## 30-second test run

> A 10-second 16:9 cyber-glitch opener on a near-black background: glowing electric-cyan, blue, ultraviolet, and magenta elements cutting rapidly with RGB fringing and horizontal glitch slices, every cut locked to a 120 BPM half-beat grid, accelerating toward the end; a single white flash leads into a glitch-style `SHOW OPEN` held for 0.5 seconds, instrumental electronic music only, with no text on screen before the title.

## Repository layout

```
.
├── skills/show-open-slam/        # The skill itself
│   ├── SKILL.md                  # Main entry: workflow, parameters, rules
│   └── references/               # 7 reference documents
├── examples/                     # Copy-ready prompts for eight styles
├── assets/
│   ├── images/                   # Demo GIF, posters, style map
│   └── videos/                   # Six sample clips (MP4 with audio)
├── LICENSE
├── README.md                     # Chinese
└── README.en.md                  # English
```

## License

[MIT License](./LICENSE) — free for commercial use, modification, and redistribution, with the copyright notice retained.
