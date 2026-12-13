<div align="center">

# 🎬 SHOW OPEN SLAM

### A beat-grid driven Agent Skill for AI title-opener videos

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-SKILL.md-1f2937?style=flat-square)](https://github.com/anthropics/skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=flat-square)](./LICENSE)
[![Platform](https://img.shields.io/badge/platform-AI%20agnostic-0969da?style=flat-square)](#-install)
[![Styles](https://img.shields.io/badge/styles-8-f72585?style=flat-square)](./examples)
[![Beat Grid](https://img.shields.io/badge/beat%20grid-60~155%20BPM-06b6d4?style=flat-square)](./skills/show-open-slam/references/beat-grid-sync.md)
[![Output](https://img.shields.io/badge/output-16%3A9%20%7C%209%3A16%20%7C%204K-8338ec?style=flat-square)]()

简体中文 · [English](./README.en.md)

![Silent looping preview of the four sample clips](./assets/images/demo.gif)

</div>

**Contents**: [What it is](#-what-it-is) · [Demo](#-demo) · [Features](#-features) · [Styles](#-styles) · [How a run works](#-how-a-run-works) · [Limits](#-limits) · [Install](#-install) · [Prompt examples](#-prompt-examples) · [Repository layout](#-repository-layout) · [License](#-license)

---

## 🧩 What it is

SHOW OPEN SLAM is an Agent Skill for producing 3–15 second title-opener clips for corporate events, product launches, LED stage screens, electronic music shows, and short-video intros.

The workflow uses a BPM beat grid as its timing reference: shots, transitions, and music are planned so that cuts, flashes, and the end title land on the beat. Two generation paths are supported — a visual video-model path with first/last-frame reference images, and a code-render path (HTML/Canvas) where typography and timing are fully deterministic.

| 🎤 Stage | 🏢 Corporate | 📱 Content |
| --- | --- | --- |
| Festival / club VJ opener | Year-end gala and awards | Short-video channel intro |
| Esports team ident | Product launch reveal | Channel branding |
| Countdown ceremony | Exhibition wall loop | Logo / title animation |

## 🎬 Demo

All four clips play inline on this page. The matching MP4 files are kept in the repository.

|   |   |
|---|---|
| https://github.com/user-attachments/assets/4ff56e21-2427-4f8b-863a-61c2cc777903 | https://github.com/user-attachments/assets/2909176b-2a59-4029-9924-983d248a6e21 |
| <b>1</b><br><small>1280×720 · 24fps · 10s · <a href="./assets/videos/doubao-cyber-glitch-10s.mp4">⬇️ MP4</a></small> | <b>2</b><br><small>1280×720 · 24fps · 12s · <a href="./assets/videos/doubao-gold-dust-12s.mp4">⬇️ MP4</a></small> |
| https://github.com/user-attachments/assets/277d8c59-40da-4aa0-ae4f-6777a889ec8b | https://github.com/user-attachments/assets/33af957c-523e-4f7e-94a8-de8c39ed2e74 |
| <b>3</b><br><small>1280×720 · 24fps · 15s · <a href="./assets/videos/doubao-oriental-ink-15s.mp4">⬇️ MP4</a></small> | <b>4</b><br><small>1920×1080 · 30fps · 10s · 128 BPM · <a href="./assets/videos/code-swiss-kinetic-10s.mp4">⬇️ MP4</a></small> |

Every clip keeps the screen free of text, numbers, and watermarks until the end title — an upright two-line `SHOW OPEN`. Each ships with a layered, instrumental electronic score.

## ✨ Features

|   | Feature | What it does |
| --- | --- | --- |
| 🥁 | Beat grid | Cuts are planned against beat length (60/BPM); visual accents land on full or half beats |
| 🔤 | Typography control | The title comes from a reference image or code rendering, never straight from a video model; no text before the end title, letter-by-letter spelling checks |
| 📐 | Measured self-check | Before delivery, ffmpeg and numpy measure cut alignment, timing error, loudness, and flashing; a failing check sends the clip back, up to three rounds |
| ⚡ | Flash safety | No more than 3 full-screen white flashes per 3-second window, each at most 3 frames — suitable for LED walls and live broadcast |
| 🎚️ | Separate audio mix | Layered instrumental electronics with drums quantized to half beats; the title's first frame aligns with the downbeat |
| 🛣️ | Two generation paths | The visual-model path handles look and texture; the code path guarantees typography accuracy and millisecond timing |
| 🎨 | Eight style templates | Copy-ready prompts live in [`examples/`](./examples) and work with mainstream video generation platforms |

## 🎨 Styles

![Eight style overview](./assets/images/style-map.png)

| # | Style | Visual keywords | Reference BPM | Support | Prompt |
| --- | --- | --- | --- | --- | --- |
| 1 | Luxury gold particles | Champagne gold, crystal shards, converging metal | ~155 | ✅ Native | [01](./examples/01-luxury-gold-particles.md) |
| 2 | Cyber glitch VJ | RGB split, glitch slices, HUD tunnels | ~120 | ✅ Native | [02](./examples/02-cyber-glitch-vj.md) |
| 3 | Synthwave neon | Purple/pink/cyan, grid horizon, synthwave | ~110 | ✅ Native | [03](./examples/03-synthwave-neon.md) |
| 4 | Tech business HUD | Blue-white beams, networks, data rings | ~124 | ✅ Native | [04](./examples/04-tech-hud-blue.md) |
| 5 | Minimal kinetic type | Flat background, large type, hard-cut layout | ~128 | ✅ Native | [05](./examples/05-minimal-kinetic-type.md) |
| 6 | 3D liquid chrome | Liquid metal, holographic reflection, brushed mirror | ~100 | ✅ Native | [06](./examples/06-liquid-chrome-logo.md) |
| 7 | Red-and-gold oriental | Gilded ink wash, auspicious clouds, calligraphic title | ~120 | 🟡 Partial | [07](./examples/07-red-gold-oriental.md) |
| 8 | Vaporwave VHS | Pink/cyan contrast, CRT scanlines, tape noise | ~96 | 🟡 Partial | [08](./examples/08-vaporwave-vhs.md) |

> 🟡 Partial means the style is supported, but representational elements (zodiac animals, ink objects, plaster busts) require user-supplied reference images rather than free generation. Realistic human likenesses, public figures, and recognizable IP are out of scope.

## 🔄 How a run works

```mermaid
flowchart LR
    A[Duration · BPM · aspect] --> B[Style and palette]
    B --> C[First/last anchor frames]
    C --> D{Image review}
    D -- Revision --> C
    D -- Approved --> E[Video model / code render]
    E --> F[Resolution pick]
    F --> G[Beat lock and audio mix]
    G --> H[Measured self-check]
    H --> I[MP4 delivery]
```

### Parameters confirmed up front

Optional items can be skipped and are filled with defaults:

- **End title text** (required): `SHOW OPEN`, a brand name, or an event name. All-caps English gives the most stable particle-typography results.
- **Duration and aspect ratio**: 3–15 seconds, 10 by default; 16:9 for LED and landscape, 9:16 for short video.
- **Playback context**: LED wall, launch event, mobile preview, or live stream. This drives resolution and flash-safety choices.
- **Style and palette**: eight styles to choose from; when unsure, a few multiple-choice questions narrow the direction.
- **Rhythm**: give a BPM directly, or describe the feel (restrained, steadily building, fast cuts throughout) and it is mapped onto a beat grid.

### Two checkpoints

1. **Anchor-image review (before any video is produced)**: two images come first — a text-free opening frame and a final frame with the end title. Spelling is checked letter by letter before the images are sent. Revisions are stated in plain language, such as "denser particles", "switch to blue-purple", or "split the title into two lines". No video job is submitted until the images are approved.
2. **Delivery resolution (before any video is produced)**: video models usually output 720p–1080p natively, so the final spec is picked here:

   | Spec | Best for |
   | --- | --- |
   | Native 720p–1080p | Mobile preview and internal review; no enhancement cost |
   | AI-upscaled 2K (2560×1440) | Balanced option |
   | AI-upscaled 4K (3840×2160) | Default recommendation for LED walls |

   Upscaling comes in standard and professional tiers. A second confirmation shows source spec, target spec, estimated time, and billing impact before the job is submitted. The code path has no native-resolution limit: frames render directly at the target resolution (3840×2160, 30fps by default), with no upscaling step.

### Delivery and revisions

- The deliverable is an MP4: constant frame rate, yuv420p, faststart with `moov` first for instant playback on web and LED walls, with an instrumental electronic score.
- You can also take just the prompts, the two anchor images, or code instructions for a motion-graphics agent.
- Post-delivery changes take one sentence — title text, pacing, palette, visual elements, aspect ratio, duration, or type treatment. Anything not named stays as it was.
- Flash-safety rules apply unchanged in every version.

## 🚧 Limits

- The skill ships no video model of its own; visual quality depends on the third-party generation platform and its account quota.
- Measured self-checks require local `ffmpeg`, Python 3, numpy, and Pillow.
- Representational elements in styles such as the oriental variant need user-supplied reference images; animals, people, and objects are not generated from imagination.
- Realistic human likenesses, public figures, recognizable IP, and trademarked content are out of scope.
- The code-render path suits graphic and typographic pieces, not live-action realism.

## 📦 Install

For clients that support Agent Skills, copy the skill folder into the skills directory:

```bash
# Claude Code, Codex, and similar clients
cp -r skills/show-open-slam ~/.claude/skills/

# Or as a project-level skill
mkdir -p .claude/skills && cp -r skills/show-open-slam .claude/skills/
```

For clients without a skill mechanism, paste [`SKILL.md`](./skills/show-open-slam/SKILL.md) and the needed `references/` documents into custom instructions or project context. All content is platform-neutral Markdown.

## 💡 Prompt examples

> Make a 10-second opener for PULSE WAVE, an electronic music label. It will play on the big screen at an outdoor festival: young, cool, strongly neon vibes, and the words PULSE WAVE appear at the end.

> Make a 12-second annual-gala opener for Shinghon Group, shown on the stage LED wall at our year-end ceremony. The feel should be grand, composed, and premium — black-and-gold particles, a steady build without aggressive flashing, an instrumental electronic score, and the end title SHINGHON 2027.

## 📁 Repository layout

```
.
├── skills/show-open-slam/        # The skill itself
│   ├── SKILL.md                  # Main entry: workflow, parameters, rules
│   └── references/               # Reference documents
├── examples/                     # Copy-ready prompts for eight styles
├── assets/
│   ├── images/                   # Style map, cover frames and preview gif
│   └── videos/                   # Sample MP4 clips with audio
├── LICENSE
├── README.md                     # Chinese
└── README.en.md                  # English
```

## 📄 License

[MIT License](./LICENSE) — free for commercial use, modification, and redistribution, with the copyright notice retained.
