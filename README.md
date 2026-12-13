<div align="center">

# 🎬 SHOW OPEN SLAM

### 节拍网格驱动的 AI 开场视频生成技能 · Beat-Grid Title Opener Agent Skill

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-SKILL.md-1f2937?style=flat-square)](https://github.com/anthropics/skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=flat-square)](./LICENSE)
[![Platform](https://img.shields.io/badge/platform-AI%20agnostic-0969da?style=flat-square)](#-安装)
[![Styles](https://img.shields.io/badge/styles-8-f72585?style=flat-square)](./examples)
[![Beat Grid](https://img.shields.io/badge/beat%20grid-60~155%20BPM-06b6d4?style=flat-square)](./skills/show-open-slam/references/beat-grid-sync.md)
[![Output](https://img.shields.io/badge/output-16%3A9%20%7C%209%3A16%20%7C%204K-8338ec?style=flat-square)]()

[English](./README.en.md) · 简体中文

![六条样片联展](./assets/images/demo.gif)

</div>

上方 GIF 为静音循环预览。下方 Demo 中的完整视频带有配乐，可直接在页面内播放（播放器默认静音，点一下音量按钮即可听到声音）。

**目录**：[简介](#-简介) · [Demo](#-demo) · [特点](#-特点) · [风格](#-风格) · [使用流程](#-使用流程) · [安装](#-安装) · [提示词示例](#-提示词示例) · [仓库结构](#-仓库结构) · [许可证](#-许可证)

## 🧩 简介

SHOW OPEN SLAM 是一个遵循 Agent Skills 规范的视频创作技能，用于生成 3–15 秒的舞台开场短片，适用场景包括企业活动、品牌发布、展会 LED 大屏、电音演出和短视频片头。

技能先确定 BPM 节拍网格，再安排镜头、转场和音乐，让画面切换、闪光和结尾标题对齐到拍点。它支持两条生成路径：视觉视频模型（配合首尾帧参考图）和代码渲染（基于 HTML/Canvas，文字与时序完全可控）。

## 🎬 Demo

四条代表样片，均可在 README 内直接播放；每个播放器下方有仓库内的 MP4 下载链接。

<table>
<tr>
<td width="50%" valign="top">

<video src="https://github.com/user-attachments/assets/d0f409b1-2f60-42b1-a3e7-f3de0478b17c" controls="controls" muted="muted" width="100%"></video>

<br />
<b>赛博故障纯文生版</b><br />
<small>720p · 10s ｜ 全息侧脸与霓虹环隧，纯文本提示生成 · <a href="./assets/videos/doubao-cyber-glitch-10s.mp4">⬇️ MP4</a></small>

</td>
<td width="50%" valign="top">

<video src="https://github.com/user-attachments/assets/c7c22a64-6fc3-49a2-b025-c768c43fab6f" controls="controls" muted="muted" width="100%"></video>

<br />
<b>鎏金粒子</b><br />
<small>720p · 12s ｜ 黑金尘埃粒子汇聚成标题 · <a href="./assets/videos/doubao-gold-dust-12s.mp4">⬇️ MP4</a></small>

</td>
</tr>
<tr>
<td width="50%" valign="top">

<video src="https://github.com/user-attachments/assets/c8c707aa-79ab-4a65-b6af-03162e60bccd" controls="controls" muted="muted" width="100%"></video>

<br />
<b>国风水墨</b><br />
<small>720p · 15s ｜ 白描瑞兽、锦鲤祥云，慢节奏版本 · <a href="./assets/videos/doubao-oriental-ink-15s.mp4">⬇️ MP4</a></small>

</td>
<td width="50%" valign="top">

<video src="https://github.com/user-attachments/assets/af2981b2-effe-4f07-bde2-5b0618088c8b" controls="controls" muted="muted" width="100%"></video>

<br />
<b>代码渲染动力学字</b><br />
<small>1080p · 10s · 128 BPM ｜ 瑞士国际主义排版，文字零误差 · <a href="./assets/videos/code-swiss-kinetic-10s.mp4">⬇️ MP4</a></small>

</td>
</tr>
</table>

所有样片在标题出现前不含任何文字、数字或水印，结尾统一为正立两行 `SHOW OPEN`。

## ✨ 特点

- **节拍网格**：以拍长（60/BPM）为时间单位安排切点，视觉重音对齐整拍或半拍。
- **文字控制**：标题帧通过参考图或代码渲染生成，不直接交给视频模型；落版前保持无文字，标题逐字母核对。
- **量化检查**：交付前用 ffmpeg 和 numpy 统计切点落格、时间误差、响度曲线和频闪，不依赖肉眼判断；检查不通过会返工，最多三轮。
- **频闪限制**：任意 3 秒窗口内全屏白闪不超过 3 次、单次不超过 3 帧，适配 LED 大屏和直播场景。
- **独立配乐**：分层合成无人声电子乐，鼓点量化到半拍，标题首帧与音乐重拍对齐。
- **两条生成路径**：视觉模型路径侧重画面质感，代码路径保证文字零误差和毫秒级时序。
- **八套风格模板**：见 [`examples/`](./examples)，提示词可直接复制到各类视频生成平台使用。

## 🎨 风格

![八套风格一览](./assets/images/style-map.png)

| # | 风格 | 视觉关键词 | 参考 BPM | 提示词 |
| --- | --- | --- | --- | --- |
| 1 | 奢华黑金粒子 | 香槟金、晶体碎片、金属汇聚 | ~155 | [01](./examples/01-luxury-gold-particles.md) |
| 2 | 赛博故障 VJ | RGB 色差、故障切片、HUD 隧道 | ~120 | [02](./examples/02-cyber-glitch-vj.md) |
| 3 | 霓虹合成器浪潮 | 紫粉青、网格地平线、synthwave | ~110 | [03](./examples/03-synthwave-neon.md) |
| 4 | 科技商务蓝 HUD | 蓝白光线、点线网络、数据圆环 | ~124 | [04](./examples/04-tech-hud-blue.md) |
| 5 | 极简动力学字 | 单色背景、大字块、硬切排版 | ~128 | [05](./examples/05-minimal-kinetic-type.md) |
| 6 | 三维液态铬 | 液态金属、全息反射、拉丝镜面 | ~100 | [06](./examples/06-liquid-chrome-logo.md) |
| 7 | 红金国风 | 鎏金水墨、祥云山水、书法标题 | ~120 | [07](./examples/07-red-gold-oriental.md) |
| 8 | 蒸汽波 VHS | 粉青撞色、CRT 扫描线、磁带噪点 | ~96 | [08](./examples/08-vaporwave-vhs.md) |

国风等风格中的具象元素（生肖、水墨实物、石膏像等）需要自备参考图，不建议让模型凭空生成。写实真人、公众人物和可识别 IP 不在适用范围内。

## 🔄 使用流程

### 开始前会和你确认什么

技能不会一上来就生成视频，先对齐一组参数，次要项可以不答，由默认值补齐：

- **落版文字**：必填，例如 `SHOW OPEN`、品牌名或活动名，全大写英文的成字效果最稳定。
- **时长与画幅**：常规 3–15 秒（默认 10 秒）；横屏 16:9 用于 LED 和横版画面，竖屏 9:16 用于短视频。
- **播放场景**：舞台 LED 大屏、发布会现场、手机端预览、直播等，决定清晰度和频闪策略。
- **风格与配色**：八套风格可选；拿不定主意时，技能会用几个选择题帮你收敛方向，再定配色和节奏预设。
- **节奏**：可以直接给 BPM，或只描述「克制高级」「层层递进」「全程快切」这类感觉，由技能映射到节拍网格。

### 两个确认节点

1. **锚点图确认（生视频前）**：先出两张图——不带任何文字的首帧、带最终标题的尾帧。尾帧拼写会逐字母核对后再发给你；你可以直接用日常语言提修改，比如「粒子再密一点」「换成蓝紫配色」「标题分两行」，图片没确认之前不会生成视频。
2. **交付清晰度选择（生视频前）**：视频模型原生输出通常只有 720p–1080p，此时需要选定最终规格：

   | 规格 | 适用场景 |
   | --- | --- |
   | 原生 720p–1080p | 手机预览、内部评审，最快且无额外增强消耗 |
   | AI 超分 2K（2560×1440） | 折中方案 |
   | AI 超分 4K（3840×2160） | LED 大屏默认推荐，也是技能主动推荐的最高规格 |

   增强分 standard 和 professional 两档，后者面向影视级要求。正式提交超分前还会再确认一次「源规格 → 目标规格、预计耗时和费用影响」。走代码路径时不存在原生低清问题，可以直接按目标分辨率渲染（默认 3840×2160、30fps），无需超分。

### 交付与后续调整

- 成片为 MP4（30fps 恒定帧率、yuv420p、moov 前置，便于网页和大屏即时起播），配有分层合成的无人声电子乐。
- 如果只想要文案素材，也可以只要可粘贴的提示词、首尾帧锚点图，或交给动效工作室的代码工程指令。
- 交付后随时可以用一句话调整：改落版文字、改节奏快慢、换配色、增减视觉元素、切换画幅或片长、改字体质感，技能会只改你点名的部分、其余沿用。
- 频闪安全规则在任何版本中都保持不变。

## 📦 安装

支持 Agent Skills 的客户端，把技能目录复制到对应的技能路径即可：

```bash
# Claude Code、Codex 类客户端
cp -r skills/show-open-slam ~/.claude/skills/

# 或作为项目级技能
mkdir -p .claude/skills && cp -r skills/show-open-slam .claude/skills/
```

不支持技能机制的客户端，可以直接把 [`SKILL.md`](./skills/show-open-slam/SKILL.md) 和需要的 `references/` 文档放入自定义指令或项目上下文；内容均为平台中立的 Markdown。

## 💡 提示词示例

不用一次把参数说全，没提到的项会按默认值补齐，并在两个确认节点和你核对。

> 帮我做一条 10 秒的开场视频，公司是电音厂牌 PULSE WAVE，用在户外电音节的大屏上，氛围年轻、酷、霓虹感强一点，最后出现 PULSE WAVE 几个字。

> 帮我做一条 12 秒的年会开场视频，公司是星瀚集团，用在年度盛典的舞台 LED 大屏上。整体大气、沉稳、有高级感，黑金粒子风格，节奏层层递进但不要太闪，结尾落版 SHINGHON 2027，配无人声电子乐。

## 📁 仓库结构

```
.
├── skills/show-open-slam/        # 技能本体
│   ├── SKILL.md                  # 主入口：工作流、参数与要求
│   └── references/               # 7 篇参考文档
├── examples/                     # 八套风格的可复制提示词
├── assets/
│   ├── images/                   # 演示 GIF、封面与风格图
│   └── videos/                   # 样片 MP4（含配乐）
├── LICENSE
├── README.md                     # 中文
└── README.en.md                  # English
```

## 📄 许可证

[MIT License](./LICENSE)，可自由商用、修改和分发，请保留版权声明。
