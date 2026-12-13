<div align="center">

# 🎬 SHOW OPEN SLAM

### A beat-grid driven Agent Skill for AI title-opener videos

[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=flat-square)](./LICENSE)

简体中文 · [English](./README.en.md)

![Showcase montage](./assets/images/demo.gif)

</div>

The GIF above is a silent loop. The full clips in the Demo section below include audio and play inline on this page (the player starts muted — click the volume button to hear the sound).

## 🧩 What it is

SHOW OPEN SLAM is an Agent Skill for producing 3–15 second title-opener clips for corporate events, product launches, LED stage screens, electronic music shows, and short-video intros.

The workflow starts from a BPM beat grid, then plans shots, transitions, and music so that every cut, flash, and the final title land on the beat. Two generation paths are supported: a visual video-model path with first/last-frame reference images, and a code-render path (HTML/Canvas) where typography and timing are fully deterministic. Delivery is checked with ffmpeg and numpy rather than eyeballing.

## 🎬 Demo

All six clips below play inline in this README. A repository MP4 download link is provided under each player.

**1. Cyber glitch VJ (visual-model path)**

1080p · 10s · 120 BPM ｜ Five-segment edit with a two-line end title

https://github.com/user-attachments/assets/16dcbc49-36b3-494d-b8da-f06536d8df83

[⬇️ Download MP4](./assets/videos/gemini-neon-visual-10s.mp4)

**2. Text-to-video cyber cut**

720p · 10s ｜ Holographic profile portrait and neon ring tunnels, pure text-to-video

https://github.com/user-attachments/assets/d0f409b1-2f60-42b1-a3e7-f3de0478b17c

[⬇️ Download MP4](./assets/videos/doubao-cyber-glitch-10s.mp4)

**3. Gold dust particles**

720p · 12s ｜ Black-and-gold dust particles converging into the title

https://github.com/user-attachments/assets/c7c22a64-6fc3-49a2-b025-c768c43fab6f

[⬇️ Download MP4](./assets/videos/doubao-gold-dust-12s.mp4)

**4. Oriental ink wash**

720p · 15s ｜ Line-art zodiac animal, koi and auspicious clouds, slow-paced cut

https://github.com/user-attachments/assets/c8c707aa-79ab-4a65-b6af-03162e60bccd

[⬇️ Download MP4](./assets/videos/doubao-oriental-ink-15s.mp4)

**5. Candy bubbles**

720p · 8s ｜ Macro soap bubbles and dot-filled typography

https://github.com/user-attachments/assets/3bb1199f-ee57-47b4-9207-e2adb78b46ca

[⬇️ Download MP4](./assets/videos/doubao-candy-bubbles-8s.mp4)

**6. Code-rendered kinetic type (code path)**

1080p · 10s · 128 BPM ｜ Swiss-style kinetic typography with zero text errors

https://github.com/user-attachments/assets/af2981b2-effe-4f07-bde2-5b0618088c8b

[⬇️ Download MP4](./assets/videos/code-swiss-kinetic-10s.mp4)

Every clip keeps the screen free of text, numbers, and watermarks until the end title, which is always an upright two-line `SHOW OPEN`.

## ✨ Features

- **Beat grid**: cuts are planned against beat length (60/BPM); visual accents land on full or half beats.
- **Typography control**: the title comes from a reference image or code rendering, never straight from a video model. No text before the end title; letter-by-letter spelling checks.
- **Quantified checks**: ffmpeg and numpy measure beat alignment, timing error, grid recall, and loudness. A failing check sends the clip back for revision, up to three rounds.
- **Flash safety**: no more than 3 full-screen white flashes in any 3-second window, each lasting at most 3 frames — suitable for LED walls and live broadcast.
- **Separate audio mix**: layered instrumental electronic music with drums quantized to half beats; the title's first frame aligns with the musical downbeat.
- **Two generation paths**: the visual-model path favors cinematic look, while the code path guarantees typography accuracy and millisecond-level timing.
- **Eight style templates**: ready-to-copy prompts live in [`examples/`](./examples) and work with any mainstream video generation platform.

## 🎨 Styles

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

## 🔄 How a run works

### What you will be asked first

The skill does not generate any video up front. It aligns on a set of parameters first; optional items can be skipped and filled with defaults:

- **End title text** (required): for example `SHOW OPEN`, a brand name, or an event name. All-caps English gives the most stable particle-typography results.
- **Duration and aspect ratio**: typically 3–15 seconds (10 seconds by default); 16:9 for LED and landscape screens, 9:16 for short video.
- **Playback context**: LED stage wall, launch event, mobile preview, live stream, etc. This drives resolution and flash-safety choices.
- **Style and palette**: eight styles to choose from. If you are unsure, the skill walks you through a few short questions to narrow the direction, then picks a palette and rhythm preset.
- **Rhythm**: give a BPM directly, or just describe the feel — restrained and premium, steadily building, or fast cuts throughout — and it is mapped onto a beat grid.

### Two checkpoints

1. **Anchor-image review (before any video is produced)**: two images are generated first — a text-free opening frame and a final frame carrying the end title. The title spelling is checked letter by letter before the images reach you. You can reply in plain language with changes such as "denser particles", "switch to blue-purple", or "split the title into two lines". No video job is submitted until you approve the images.
2. **Delivery resolution (before any video is produced)**: video models typically output only 720p–1080p natively, so the final spec is chosen at this point:

   | Spec | Best for |
   | --- | --- |
   | Native 720p–1080p | Mobile preview and internal review; fastest, no enhancement cost |
   | AI-upscaled 2K (2560×1440) | Balanced option |
   | AI-upscaled 4K (3840×2160) | Default recommendation for LED walls; the highest spec the skill proactively offers |

   Enhancement comes in two tiers, standard and professional, the latter aimed at cinematic-grade output. Before an upscale job is actually submitted, you get one more confirmation showing source spec → target spec, estimated time, and billing impact. On the code path there is no native low-resolution limitation: frames render directly at the target resolution (3840×2160, 30 fps by default), so no upscaling is needed.

### Delivery and revisions

- The final file is an MP4 (30 fps constant frame rate, yuv420p, faststart with `moov` first for instant playback on web and LED walls), with a layered, instrumental electronic score.
- If you only need copy assets, you can ask for paste-ready prompts, the two anchor images, or parameterized code instructions for a motion-graphics agent.
- After delivery, any element can be changed in one sentence: title text, pacing, palette, visual elements, aspect ratio, duration, or type treatment. Only the parts you name are changed; everything else carries over.
- Clips that fail the quantitative checks are sent back for revision, up to three rounds. Flash-safety rules apply unchanged in every version.

## 📊 Quantitative acceptance criteria

| Metric | Pass threshold | How it is measured |
| --- | --- | --- |
| Visual accent hit rate (±1 frame) | ≥ 70% | Frame differencing and luminance jumps mapped onto the beat grid |
| Median timing error | ≤ 1 frame (33 ms at 30 fps) | Distance from each accent to the nearest grid line |
| Grid recall in the climax section | 100% | Every grid beat needs a perceptible visual accent |
| Loudness curve | Non-decreasing overall, peaking at the title section | Windowed RMS analysis |
| Peak safety | Peak ≤ 0.97, no clipping, no vocals | Waveform peak detection |
| Container specs | 30 fps CFR, exact frame count for duration, yuv420p, faststart (`moov` first) | ffprobe |

The two 10-second samples in this repo reach 95.7% hit rate on the visual path (median error 0.5 frame) and 100% (42/42 accents) on the code path.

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

You do not need to specify every parameter up front — anything missing is filled with defaults and confirmed with you at the two checkpoints.

> Make a 10-second opener for PULSE WAVE, an electronic music label. It will play on the big screen at an outdoor festival: young, cool, strongly neon vibes, and the words PULSE WAVE appear at the end.

> Make a 12-second annual-gala opener for Shinghon Group, shown on the stage LED wall at our year-end ceremony. The feel should be grand, composed, and premium — black-and-gold particles, a steady build without aggressive flashing, an instrumental electronic score, and the end title SHINGHON 2027.

## 📁 Repository layout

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

## 📄 License

[MIT License](./LICENSE) — free for commercial use, modification, and redistribution, with the copyright notice retained.
