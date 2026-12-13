<div align="center">

# 🎬 SHOW OPEN SLAM

### 节拍网格驱动的 AI 开场视频生成技能

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-SKILL.md-1f2937?style=flat-square)](https://github.com/anthropics/skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=flat-square)](./LICENSE)
[![Platform](https://img.shields.io/badge/platform-AI%20agnostic-0969da?style=flat-square)](#-安装)
[![Styles](https://img.shields.io/badge/styles-8-f72585?style=flat-square)](./examples)
[![Beat Grid](https://img.shields.io/badge/beat%20grid-60~155%20BPM-06b6d4?style=flat-square)](./skills/show-open-slam/references/beat-grid-sync.md)
[![Output](https://img.shields.io/badge/output-16%3A9%20%7C%209%3A16%20%7C%204K-8338ec?style=flat-square)]()

[English](./README.en.md) · 简体中文

![四条样片静音循环预览](./assets/images/demo.gif)

</div>

**目录**：[简介](#-简介) · [Demo](#-demo) · [特点](#-特点) · [风格](#-风格) · [运行流程](#-运行流程) · [限制](#-限制) · [安装](#-安装) · [提示词示例](#-提示词示例) · [仓库结构](#-仓库结构) · [许可证](#-许可证)

---

## 🧩 简介

SHOW OPEN SLAM 是一个遵循 Agent Skills 规范的视频创作技能，产出 3–15 秒的舞台开场短片，覆盖企业活动、品牌发布、展会 LED 大屏、电音演出和短视频片头。

技能以 BPM 节拍网格为时间基准安排镜头、转场和配乐，切点、闪光与结尾标题对齐到拍点。生成路径有两条：视觉视频模型（配合首尾帧参考图）和代码渲染（HTML/Canvas，文字与时序完全确定）。

| 🎤 舞台演出 | 🏢 企业活动 | 📱 内容生产 |
| --- | --- | --- |
| 电音节 / 夜店 VJ 开场 | 年会与颁奖典礼 | 短视频栏目片头 |
| 电竞战队出场 ident | 新品发布会揭幕 | 频道包装 |
| 启动仪式倒计时 | 展会大屏循环片 | Logo / 标题动画 |

## 🎬 Demo

四条样片均可在页面内直接播放，仓库内保留同名 MP4 文件。

|   |   |
|---|---|
| https://github.com/user-attachments/assets/4ff56e21-2427-4f8b-863a-61c2cc777903 | https://github.com/user-attachments/assets/2909176b-2a59-4029-9924-983d248a6e21 |
| <b>1</b><br><small>1280×720 · 24fps · 10s · <a href="./assets/videos/doubao-cyber-glitch-10s.mp4">⬇️ MP4</a></small> | <b>2</b><br><small>1280×720 · 24fps · 12s · <a href="./assets/videos/doubao-gold-dust-12s.mp4">⬇️ MP4</a></small> |
| https://github.com/user-attachments/assets/277d8c59-40da-4aa0-ae4f-6777a889ec8b | https://github.com/user-attachments/assets/33af957c-523e-4f7e-94a8-de8c39ed2e74 |
| <b>3</b><br><small>1280×720 · 24fps · 15s · <a href="./assets/videos/doubao-oriental-ink-15s.mp4">⬇️ MP4</a></small> | <b>4</b><br><small>1920×1080 · 30fps · 10s · 128 BPM · <a href="./assets/videos/code-swiss-kinetic-10s.mp4">⬇️ MP4</a></small> |

四条样片在标题出现前不含任何文字、数字或水印，结尾统一为正立两行 `SHOW OPEN`，均配有分层合成的无人声电子乐。

## ✨ 特点

|   | 能力 | 说明 |
| --- | --- | --- |
| 🥁 | 节拍网格 | 以拍长（60/BPM）为时间单位安排切点，视觉重音对齐整拍或半拍 |
| 🔤 | 文字控制 | 标题帧来自参考图或代码渲染，不直接交给视频模型；落版前无文字，拼写逐字母核对 |
| 📐 | 量化自检 | 交付前用 ffmpeg 和 numpy 测量切点落格、时间误差、响度和频闪；不通过则返工，最多三轮 |
| ⚡ | 频闪限制 | 任意 3 秒窗口内全屏白闪不超过 3 次、单次不超过 3 帧，适配 LED 大屏与直播 |
| 🎚️ | 独立配乐 | 分层合成无人声电子乐，鼓点量化到半拍，标题首帧与音乐重拍对齐 |
| 🛣️ | 两条生成路径 | 视觉模型路径负责画面质感，代码路径负责文字零误差和毫秒级时序 |
| 🎨 | 八套风格模板 | 见 [`examples/`](./examples)，提示词可直接复制到各类视频生成平台 |

## 🎨 风格

![八套风格一览](./assets/images/style-map.png)

| # | 风格 | 视觉关键词 | 参考 BPM | 支持度 | 提示词 |
| --- | --- | --- | --- | --- | --- |
| 1 | 奢华黑金粒子 | 香槟金、晶体碎片、金属汇聚 | ~155 | ✅ 原生 | [01](./examples/01-luxury-gold-particles.md) |
| 2 | 赛博故障 VJ | RGB 色差、故障切片、HUD 隧道 | ~120 | ✅ 原生 | [02](./examples/02-cyber-glitch-vj.md) |
| 3 | 霓虹合成器浪潮 | 紫粉青、网格地平线、synthwave | ~110 | ✅ 原生 | [03](./examples/03-synthwave-neon.md) |
| 4 | 科技商务蓝 HUD | 蓝白光线、点线网络、数据圆环 | ~124 | ✅ 原生 | [04](./examples/04-tech-hud-blue.md) |
| 5 | 极简动力学字 | 单色背景、大字块、硬切排版 | ~128 | ✅ 原生 | [05](./examples/05-minimal-kinetic-type.md) |
| 6 | 三维液态铬 | 液态金属、全息反射、拉丝镜面 | ~100 | ✅ 原生 | [06](./examples/06-liquid-chrome-logo.md) |
| 7 | 红金国风 | 鎏金水墨、祥云山水、书法标题 | ~120 | 🟡 部分 | [07](./examples/07-red-gold-oriental.md) |
| 8 | 蒸汽波 VHS | 粉青撞色、CRT 扫描线、磁带噪点 | ~96 | 🟡 部分 | [08](./examples/08-vaporwave-vhs.md) |

> 🟡 部分 = 风格可做，但生肖、水墨实物、石膏像等具象元素需要自备参考图，不交给模型凭空生成。写实真人、公众人物和可识别 IP 不在适用范围内。

## 🧭 运行流程

```mermaid
flowchart LR
    A[时长 · BPM · 画幅] --> B[风格与配色]
    B --> C[首尾帧锚点图]
    C --> D{图片确认}
    D -- 修改意见 --> C
    D -- 确认 --> E[视频模型 / 代码渲染]
    E --> F[清晰度选择]
    F --> G[节拍锁格与配乐]
    G --> H[量化自检]
    H --> I[MP4 交付]
```

### 开始前需要确认的参数

次要项可以不答，按默认值补齐：

- **落版文字**（必填）：`SHOW OPEN`、品牌名或活动名；全大写英文的成字效果最稳定。
- **时长与画幅**：3–15 秒，默认 10 秒；16:9 用于 LED 和横版画面，9:16 用于短视频。
- **播放场景**：舞台 LED 大屏、发布会、手机预览或直播，决定清晰度和频闪策略。
- **风格与配色**：八套风格可选；不确定时通过几个选择题收敛方向。
- **节奏**：直接给 BPM，或用「克制」「层层递进」「全程快切」之类的描述，由技能映射到节拍网格。

### 两个确认节点

1. **锚点图确认（生视频前）**：先出两张图——无文字首帧和带最终标题的尾帧。尾帧拼写逐字母核对后再发出；修改直接用日常语言描述，例如「粒子再密一点」「换成蓝紫配色」「标题分两行」。图片未确认不会提交视频任务。
2. **交付清晰度选择（生视频前）**：视频模型原生输出通常为 720p–1080p，最终规格在此选定：

   | 规格 | 适用场景 |
   | --- | --- |
   | 原生 720p–1080p | 手机预览、内部评审，无额外增强消耗 |
   | AI 超分 2K（2560×1440） | 折中方案 |
   | AI 超分 4K（3840×2160） | LED 大屏默认推荐 |

   超分分 standard、professional 两档；正式提交前会再确认一次源规格、目标规格、预计耗时与费用。代码路径没有原生低清问题，直接按目标分辨率渲染（默认 3840×2160、30fps），不经过超分。

### 交付与调整

- 成片为 MP4：恒定帧率、yuv420p、moov 前置，网页和大屏可即时起播，附带无人声电子乐。
- 也可以只取提示词、首尾帧锚点图，或交给动效工作室的代码工程指令。
- 交付后的改动用一句话提出即可：落版文字、节奏、配色、视觉元素、画幅、片长或字体质感，未点名的部分保持不变。
- 频闪限制在所有版本中保持不变。

## 🚧 限制

- 技能本身不含视频模型，画面质量取决于所用的第三方视频生成平台及其账号额度。
- 量化自检依赖本机 `ffmpeg`、Python 3、numpy 和 Pillow。
- 国风等风格的具象元素需要用户提供参考图，模型不凭空生成生肖、人物或实物。
- 写实真人、公众人物、可识别 IP 和带商标的内容不在适用范围内。
- 代码渲染路径适用于图形化、排版类画面，不适合写实影像。

## 📦 安装

支持 Agent Skills 的客户端，把技能目录复制到对应技能路径即可：

```bash
# Claude Code、Codex 类客户端
cp -r skills/show-open-slam ~/.claude/skills/

# 或作为项目级技能
mkdir -p .claude/skills && cp -r skills/show-open-slam .claude/skills/
```

不支持技能机制的客户端，可以直接把 [`SKILL.md`](./skills/show-open-slam/SKILL.md) 和所需的 `references/` 文档放入自定义指令或项目上下文；内容均为平台中立的 Markdown。

## 💡 提示词示例

> 帮我做一条 10 秒的开场视频，公司是电音厂牌 PULSE WAVE，用在户外电音节的大屏上，氛围年轻、酷、霓虹感强一点，最后出现 PULSE WAVE 几个字。

> 帮我做一条 12 秒的年会开场视频，公司是星瀚集团，用在年度盛典的舞台 LED 大屏上。整体大气、沉稳、有高级感，黑金粒子风格，节奏层层递进但不要太闪，结尾落版 SHINGHON 2027，配无人声电子乐。

## 📁 仓库结构

```
.
├── skills/show-open-slam/        # 技能本体
│   ├── SKILL.md                  # 主入口：工作流、参数与要求
│   └── references/               # 参考文档
├── examples/                     # 八套风格的可复制提示词
├── assets/
│   ├── images/                   # 风格图、封面帧与预览动图
│   └── videos/                   # 样片 MP4（含配乐）
├── LICENSE
├── README.md                     # 中文
└── README.en.md                  # English
```

## 📄 许可证

[MIT License](./LICENSE)，可自由商用、修改和分发，请保留版权声明。
