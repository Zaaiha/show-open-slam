<div align="center">

# 🎬 SHOW OPEN SLAM

### 节拍网格驱动的 AI 舞台开场片技能 · Beat-Grid Title Opener Skill

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-SKILL.md-1f2937?style=flat-square)](https://github.com/anthropics/skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=flat-square)](./LICENSE)
[![Platform](https://img.shields.io/badge/platform-AI%20agnostic-0969da?style=flat-square)](#-安装)
[![Styles](https://img.shields.io/badge/styles-8-f72585?style=flat-square)](./examples)
[![Beat Grid](https://img.shields.io/badge/beat%20grid-60~155%20BPM-06b6d4?style=flat-square)](./skills/show-open-slam/references/beat-grid-sync.md)
[![Output](https://img.shields.io/badge/output-16%3A9%20%7C%209%3A16%20%7C%204K-8338ec?style=flat-square)]()

![show-open-slam hero banner](./assets/images/hero-banner.png)

![10s beat-grid title opener demo](./assets/images/demo.gif)

<b>🎞️ 10 秒实战成片：120BPM 网格锁格 · 落格率 80%+ · 重拍砸标题</b>

<b>先定节拍网格，再做画面 —— 让每一记硬切、爆闪和落版重拍都精确踩在拍点上。</b>

> 上方 GIF 为静音循环预览（GIF 格式不支持音轨）；带配乐的完整成片见下方[实战成片画廊](#-实战成片画廊)，点击播放器即可听到 120 BPM 无人声电子乐。

</div>

---

## ✨ 这是什么

**SHOW OPEN SLAM** 是一个遵循 [Agent Skills](https://github.com/anthropics/skills) 规范的视频创作技能，专门生产 **3–15 秒"高能快闪 + 结尾重拍聚合成精确标题"的舞台开场片**：企业年会、品牌发布会、展会 LED 大屏、活动倒计时、电竞/电音现场、短视频片头与栏目 Logo 动画。

它不是一份提示词合集，而是一套带**强制确认闸门、量化验收指标与修复轮次上限**的完整工作流，沉淀了真实项目中从失败片（落格率 22%）迭代到交付级成片（落格率 80%+、中位误差 8ms）的全部工程经验。

### 适用场景

| 🎤 舞台演出 | 🏢 企业活动 | 📱 内容生产 |
| --- | --- | --- |
| 电音节 / 夜店 VJ 开场 | 年会颁奖典礼 | 短视频栏目片头 |
| 电竞战队出场 ident | 新品发布会揭幕 | 博主频道包装 |
| 晚会 show open | 展会大屏循环片 | Logo / 标题动画 |
| 启动仪式倒计时 | 品牌形象片 | 竖屏 9:16 快闪 |

## 🎞️ 实战成片画廊

以下六条均按本技能工作流实跑交付，落版前零文字、零水印，结尾统一正立两行 **SHOW OPEN**；视频内含量化锁格的无人声电子乐，点击播放。

### 视觉视频模型路径（首尾帧锚定 + 节拍后期锁格）

**赛博故障 VJ · 1080p30 / 10s / 120 BPM** — 五段互斥剪辑，视觉重音落格率 95.7%、中位偏差 0.5 帧，落版重拍与音频峰值同帧（偏差 3ms），全屏白闪仅 1 次 1 帧。

<video src="./assets/videos/gemini-neon-visual-10s.mp4" controls preload="metadata" width="640"></video>

**赛博故障 · 全息侧脸纯文生版 · 720p / 10s** — 晶体棱面、全息人像与霓虹环隧，单镜风格化纯侧脸。

<video src="./assets/videos/doubao-cyber-glitch-10s.mp4" controls preload="metadata" width="640"></video>

**鎏金尘埃宏大粒子 · 720p / 12s** — 黑金粒子带、螺旋与放射阵列汇聚成灯管字。

<video src="./assets/videos/doubao-gold-dust-12s.mp4" controls preload="metadata" width="640"></video>

**国风水墨生肖 · 720p / 15s 慢镜档** — 白描瑞兽、锦鲤祥云与鎏金落版，慢节奏加长只加镜头不变速。

<video src="./assets/videos/doubao-oriental-ink-15s.mp4" controls preload="metadata" width="640"></video>

**糖果泡泡动力学字 · 720p / 8s** — 肥皂泡微距与波点填充字，轻快高饱和变体。

<video src="./assets/videos/doubao-candy-bubbles-8s.mp4" controls preload="metadata" width="640"></video>

### 代码动效路径（文字零误差 · 毫秒级时序）

**瑞士国际主义动力学字 · 1080p30 / 精确 300 帧 / 128 BPM** — 单文件 HTML 引擎无头渲染，程序内 42/42 落格点 100% 命中、最大偏差 0.5 帧，无削波、moov 前置。可在浏览器直接打开的引擎源码见 [`engines/show-open-swiss.html`](./engines/show-open-swiss.html)（空格/回车播放，R 录制导出）。

<video src="./assets/videos/code-swiss-kinetic-10s.mp4" controls preload="metadata" width="640"></video>

## 🧬 核心能力

| 能力 | 说明 |
| --- | --- |
| 🥁 **节拍网格锁格** | 以 `拍长 = 60/BPM` 为唯一时间标尺，视觉重音必须落在整拍/半拍；禁止先出随机切点再事后贴鼓点 |
| 📐 **量化验收** | ffmpeg + numpy 实测落格率、误差中位数、网格召回率、响度曲线，不达标不放行，自检最多 3 轮 |
| 🎨 **八大风格谱系** | 奢华黑金、赛博故障 VJ、合成器霓虹、商务 HUD、动力学字、3D 液态铬、红金国风、蒸汽波 VHS |
| 🛣️ **双生成路径** | 视觉视频模型（电影质感，首尾帧锚定文字）＋代码动效路径（文字零误差、毫秒级时序） |
| 🔤 **文字保真铁律** | 落版前全程零文字，标题逐字母核对；标题帧只进后期不进视频模型，根治 AI 错字 |
| ⏱️ **节拍驱动时长** | 时长改变 = 重新规划镜头数与音乐小节，**禁止整体变速把 10 秒硬拉成 20 秒** |
| ⚡ **频闪安全护栏** | 任意 3 秒窗口白闪 ≤3 次、单次 ≤3 帧，LED 大屏与现场直播友好 |
| 🎚️ **独立音频合成** | 无人声电子乐分层合成，每个鼓声量化到半拍样本；重拍峰值与标题首帧同帧 |

## 🎨 八大风格谱系

![eight style map](./assets/images/style-map.png)

| # | 风格 | 视觉关键词 | 参考 BPM | 支持度 | 测试提示词 |
| --- | --- | --- | --- | --- | --- |
| 1 | 奢华黑金粒子 | 香槟金、黑水晶、钻石碎片、金属汇聚 | ~155 | ✅ 原生 | [01](./examples/01-luxury-gold-particles.md) |
| 2 | 赛博故障 VJ | RGB 色差、故障切片、HUD 隧道、电音快切 | ~120 | ✅ 原生 | [02](./examples/02-cyber-glitch-vj.md) |
| 3 | 霓虹合成器浪潮 | 紫粉青、网格地平线、synthwave | ~110 | ✅ 原生 | [03](./examples/03-synthwave-neon.md) |
| 4 | 科技商务蓝 HUD | 蓝白光线、点线网络、数据圆环 | ~124 | ✅ 原生 | [04](./examples/04-tech-hud-blue.md) |
| 5 | 极简动力学字 | 单色背景、大字块、硬切弹跳排版 | ~128 | ✅ 原生 | [05](./examples/05-minimal-kinetic-type.md) |
| 6 | 三维液态铬 LOGO | 液态金属、全息反射、拉丝镜面 | ~100 | ✅ 原生 | [06](./examples/06-liquid-chrome-logo.md) |
| 7 | 红金节庆国风 | 鎏金水墨、祥云山水、书法落版 | ~120 | 🟡 部分支持 | [07](./examples/07-red-gold-oriental.md) |
| 8 | 复古蒸汽波 VHS | 粉青撞色、CRT 扫描线、磁带噪点 | ~96 | 🟡 部分支持 | [08](./examples/08-vaporwave-vhs.md) |

> 🟡 部分支持 = 风格可做，但具象元素（生肖、水墨实物、石膏像等）需要用户自备参考图锚定，不允许模型凭空生成。写实真人、公众人物与可识别 IP 不在开放范围内。

## 🧭 工作流程

三道强制确认闸门，图片不确认不生视频、画质不选择不超分：

```mermaid
flowchart LR
    A[锁定时长 BPM 画幅] --> B[八大风格选型]
    B --> C[生成首尾帧锚点图]
    C --> D{闸门A 图片确认}
    D -- 调整意见 --> C
    D -- 通过 --> E[图生视频 或 代码渲染]
    E --> F{闸门B 画质选择}
    F --> G[节拍网格后期锁格]
    G --> H[独立合成无人声电子乐]
    H --> I[量化自检 三轮上限]
    I --> J{闸门C 超分确认}
    J --> K[4K 成片交付]
```

## 📊 量化质量门槛（交付前必测）

这是本技能与"凭感觉卡点"的模板型提示词最大的区别：

| 指标 | 门槛 | 测量方式 |
| --- | --- | --- |
| 视觉重音落格率（±1 帧） | **≥ 70%** | 帧间差 + 亮度/饱和度跳变合成 accent 序列，对照节拍网格 |
| 落点时间误差中位数 | **≤ 1 帧（30fps 即 33ms）** | 视觉重音到最近网格线的距离 |
| 高潮段网格召回率 | **100%** | 每个网格拍点必须有可感知重音 |
| 响度曲线 | 每秒 RMS 整体非减，落版重拍为全片最高点 | 音频 RMS 分窗统计 |
| 峰值安全 | ≤ 0.97 无削波，无人声 | wav 峰值检测 |
| 三帧同刻 | 标题首帧 = 重拍峰值帧 = 白闪帧（偏差 ≤1 帧） | 解码音频 argmax 复核 |
| 规格 | 30fps CFR、帧预算精确（10s = 300 帧）、yuv420p、+faststart | ffprobe 核验 |

## 🚀 安装

### 方式一：支持 Agent Skills 的客户端（推荐）

将 `skills/show-open-slam` 整个文件夹复制到客户端的技能目录即可被自动发现：

```bash
# Claude Code / Codex 类客户端
cp -r skills/show-open-slam ~/.claude/skills/

# 也可作为项目级技能
mkdir -p .claude/skills && cp -r skills/show-open-slam .claude/skills/
```

技能目录约定：`<skills-root>/show-open-slam/SKILL.md`，文件夹名与 frontmatter 的 `name` 一致。

### 方式二：不支持技能机制的通用大模型

把 [`SKILL.md`](./skills/show-open-slam/SKILL.md) 全文与需要的 `references/` 文档粘贴进自定义指令、知识库或项目上下文，AI 即可按同一流程工作。所有内容为平台中立的 Markdown，无私有语法。

### 方式三：只想要提示词

直接进入 [`examples/`](./examples) ，复制八大风格的现成段落，粘贴到任意视频生成平台（Seedance、即梦、可灵等）即可试跑。

### 30 秒试跑

> 做一条 10 秒 16:9 的赛博故障 VJ 开场：近黑底上电光青、电蓝、紫外、品红四色发光体高速切换，带 RGB 色差与横向故障切片，切点全部压在 120BPM 半拍网格上、越往后越快；结尾一帧白闪后重拍砸出故障风 **SHOW OPEN** 定格 0.5 秒，无人声电子乐，落版前无任何文字。

## 📁 仓库结构

```
.
├── skills/
│   └── show-open-slam/            # 技能本体，复制即可安装
│       ├── SKILL.md               # 主入口（工作流 / 铁律 / 参数表）
│       └── references/            # 渐进披露的 7 篇参考文档
│           ├── style-taxonomy.md  # 八大风格谱系与选型问答
│           ├── style-kit.md       # 配色色板 / 故障语汇 / 元素护栏
│           ├── visual-prompt.md   # 视觉视频模型提示词骨架
│           ├── code-prompt.md     # 代码动效路径工程指令
│           ├── image-anchors.md   # 首尾帧锚点图生图模板
│           ├── beat-grid-sync.md  # 网格同步 / 量化验收 / 音频分层
│           └── quality-delivery.md# 确认闸门 / 4K 超分 SOP
├── examples/                      # 八大风格可复制测试提示词
│   ├── README.md
│   └── 01 … 08  *.md
├── engines/                       # 代码路径可运行引擎（单文件 HTML）
│   └── show-open-swiss.html
├── assets/
│   ├── images/                    # README 视觉素材（含静音 demo.gif）
│   └── videos/                    # 六条实战成片（含配乐 MP4）
├── LICENSE
└── README.md
```

## 🛠️ 可选的本地量化环境

提示词部分零依赖；若要跑完整的量化锁格与独立音频合成，需要：

- `ffmpeg` / `ffprobe` —— 抽帧、场景检测、规格核验、音视频封装
- `python3` + `numpy` —— onset 包络、自相关定拍、落格率统计、程序化鼓声合成

无此环境时，技能会自动退化为"提示词交付 + 人工目检"模式，并明确告知量化指标不可用。

## 📐 设计纪律

- **反重复**：每镜必须更换主体/材质/景别/色相/阵型至少一项，拼接前列全片主体互斥清单，contact sheet 逐镜审计。
- **反拖沓**：首镜即带方向性运动，固定机位连续不超过 4 拍，禁止"成形后静态展示"镜头。
- **反拉伸**：加长只加镜头与小节数，绝不拉长单镜或变速已有成片。
- **反廉价光效**：默认暗黑奢华基调，纯黑留白、物理反光、体积光、浅景深、高阈值 bloom。

## 🤝 贡献

欢迎提交 Issue 与 PR：新的风格预设、实测 BPM 曲线、量化脚本优化与各平台兼容性反馈都在接受范围内。提交前请确保技能目录保持纯净（仅 `SKILL.md` + `references/`，不含 README 等冗余文件）并通过命名与 frontmatter 校验。

## 📄 许可证

[MIT License](./LICENSE)，可自由商用、修改与分发，请保留版权声明。
