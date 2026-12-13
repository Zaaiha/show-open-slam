<div align="center">

# SHOW OPEN SLAM

### 节拍网格驱动的 AI 开场视频生成技能

[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=flat-square)](./LICENSE)

[English](./README.en.md) · 简体中文

![六条样片联展](./assets/images/demo.gif)

</div>

上方 GIF 为静音循环预览。完整视频带有配乐，在下方 [Demo](#demo) 中点击封面即可打开播放。

## 简介

SHOW OPEN SLAM 是一个遵循 Agent Skills 规范的视频创作技能，用于生成 3–15 秒的舞台开场短片，适用场景包括企业活动、品牌发布、展会 LED 大屏、电音演出和短视频片头。

技能先确定 BPM 节拍网格，再安排镜头、转场和音乐，让画面切换、闪光和结尾标题对齐到拍点。它支持两条生成路径：视觉视频模型（配合首尾帧参考图）和代码渲染（基于 HTML/Canvas，文字与时序完全可控）。交付前用 ffmpeg 和 numpy 做量化检查，不依赖主观判断。

## Demo

GitHub 的 README 不能直接内嵌播放 MP4，点击封面会打开视频页面（含声音）。

| 封面（点击播放） | 说明 | 规格 |
| --- | --- | --- |
| [![赛博故障 VJ](./assets/images/posters/neon-visual.jpg)](./assets/videos/gemini-neon-visual-10s.mp4) | 赛博故障 VJ，视觉模型路径，五段素材剪辑，结尾两行标题 | 1080p · 10s · 120 BPM |
| [![赛博故障纯文生版](./assets/images/posters/cyber-glitch.jpg)](./assets/videos/doubao-cyber-glitch-10s.mp4) | 全息侧脸与霓虹环隧，纯文本提示生成 | 720p · 10s |
| [![鎏金粒子](./assets/images/posters/gold-dust.jpg)](./assets/videos/doubao-gold-dust-12s.mp4) | 黑金尘埃粒子汇聚成标题 | 720p · 12s |
| [![国风水墨](./assets/images/posters/oriental-ink.jpg)](./assets/videos/doubao-oriental-ink-15s.mp4) | 白描瑞兽、锦鲤祥云，慢节奏版本 | 720p · 15s |
| [![糖果泡泡](./assets/images/posters/candy-bubbles.jpg)](./assets/videos/doubao-candy-bubbles-8s.mp4) | 泡泡微距与波点填充字 | 720p · 8s |
| [![代码渲染动力学字](./assets/images/posters/code-swiss.jpg)](./assets/videos/code-swiss-kinetic-10s.mp4) | 代码路径渲染，瑞士国际主义排版 | 1080p · 10s · 128 BPM |

所有样片在标题出现前不含任何文字、数字或水印，结尾统一为正立两行 `SHOW OPEN`。

## 特点

- **节拍网格**：以拍长（60/BPM）为时间单位安排切点，视觉重音对齐整拍或半拍。
- **文字控制**：标题帧通过参考图或代码渲染生成，不直接交给视频模型；落版前保持无文字，标题逐字母核对。
- **量化检查**：用 ffmpeg 和 numpy 统计落格率、时间误差、网格召回率和响度曲线，检查不通过则修改，最多三轮。
- **频闪限制**：任意 3 秒窗口内全屏白闪不超过 3 次、单次不超过 3 帧，适配 LED 大屏和直播场景。
- **独立配乐**：分层合成无人声电子乐，鼓点量化到半拍，标题首帧与音乐重拍对齐。
- **两条生成路径**：视觉模型路径侧重画面质感，代码路径保证文字零误差和毫秒级时序。
- **八套风格模板**：见 [`examples/`](./examples)，提示词可直接复制到各类视频生成平台使用。

## 风格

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

## 工作流程

1. 确定时长、画幅和 BPM，选择风格。
2. 生成无文字的首帧和带标题的尾帧参考图，人工确认拼写和画面后再生成视频。
3. 视觉路径走图生视频；代码路径按工程指令直接渲染帧序列。
4. 按节拍网格剪辑，合成无人声电子乐。
5. 运行量化检查并按结果修改，最后按需超分导出。

## 量化检查指标

| 指标 | 通过标准 | 检查方式 |
| --- | --- | --- |
| 视觉重音落格率（±1 帧） | ≥ 70% | 帧间差与亮度跳变识别重音，对照节拍网格统计 |
| 落点时间误差中位数 | ≤ 1 帧（30fps 下为 33ms） | 计算每个重音到最近网格线的距离 |
| 高潮段网格召回率 | 100% | 每个网格拍点需有可感知的画面重音 |
| 响度曲线 | 整体不递减，标题段为全片最高 | 音频分窗 RMS 统计 |
| 峰值安全 | 峰值 ≤ 0.97，无削波、无人声 | 波形峰值检测 |
| 规格 | 30fps CFR、帧数与时长精确对应、yuv420p、moov 前置 | ffprobe 核验 |

仓库中的两条 10 秒样片分别达到 95.7%（视觉路径，中位误差 0.5 帧）和 100%（代码路径，42/42 落格点命中）。

## 安装

支持 Agent Skills 的客户端，把技能目录复制到对应的技能路径即可：

```bash
# Claude Code、Codex 类客户端
cp -r skills/show-open-slam ~/.claude/skills/

# 或作为项目级技能
mkdir -p .claude/skills && cp -r skills/show-open-slam .claude/skills/
```

不支持技能机制的客户端，可以直接把 [`SKILL.md`](./skills/show-open-slam/SKILL.md) 和需要的 `references/` 文档放入自定义指令或项目上下文；内容均为平台中立的 Markdown。

## 快速试跑

> 生成一条 10 秒 16:9 的赛博故障开场：近黑底上电光青、电蓝、紫外、品红四色发光体高速切换，带 RGB 色差和横向故障切片，切点对齐 120 BPM 半拍网格，节奏逐渐加快；结尾一帧白闪后出现故障风 `SHOW OPEN` 并停留 0.5 秒，配无人声电子乐，标题出现前画面无任何文字。

## 仓库结构

```
.
├── skills/show-open-slam/        # 技能本体
│   ├── SKILL.md                  # 主入口：工作流、参数与要求
│   └── references/               # 7 篇参考文档
├── examples/                     # 八套风格的可复制提示词
├── assets/
│   ├── images/                   # 演示 GIF、封面与风格图
│   └── videos/                   # 六条样片（MP4，含配乐）
├── LICENSE
├── README.md                     # 中文
└── README.en.md                  # English
```

## 许可证

[MIT License](./LICENSE)，可自由商用、修改和分发，请保留版权声明。
