# 🎬 Video Replication 1:1 — 把爆款短视频 1:1 复刻出来

**元启AI（YQI AI）：** 62个模型一个Key按量付费，Claude/GPT/Gemini/DeepSeek/Grok等，¥10起充未用可退，邀请返利10%可自用可提现，链接 https://api.yqiai.ai

[![skills.sh](https://skills.sh/b/WakeCC/video-replication-1to1-skill)](https://skills.sh/WakeCC/video-replication-1to1-skill)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/skills-1-blue.svg)](skills/)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-compatible-green.svg)](https://skills.sh)

**中文** | [English](README.en.md)

> 不要把视频丢给 AI 说「反推提示词」。量硬数、读坐标、套模板——这才是复刻。

一个 Agent Skill：给你的 AI 助手装上它，发一条参考视频（+ 一张人物图），它按工程流程拆解并复刻：机器量分辨率/帧率/精确时长/切镜点，10% 网格读构图坐标，按景别套微生理档或强动词档模板，绕开视频模型的 5 个硬坑，最后交付可直接生成的提示词包或成片。换人时保原片衣服、动作相位逐秒对齐、成片贴回原片音乐。

## 📦 安装

### 方式一：skills CLI（推荐）

```bash
npx skills add WakeCC/video-replication-1to1-skill
```

全局安装（所有项目可用）：

```bash
npx skills add WakeCC/video-replication-1to1-skill -g
```

或者复制链接发给你的 AI，让它自己安装：

```text
请安装这个 skill：https://github.com/WakeCC/video-replication-1to1-skill
```

### 方式二：手动复制

```bash
git clone https://github.com/WakeCC/video-replication-1to1-skill.git

# Claude Code
cp -r video-replication-1to1-skill/skills/video-replication-1to1 ~/.claude/skills/

# Codex / Cursor 等（.agents 约定）
cp -r video-replication-1to1-skill/skills/video-replication-1to1 ~/.agents/skills/

# Muse
cp -r video-replication-1to1-skill/skills/video-replication-1to1 ~/workspace/custom-skills/
```

前置条件：本机有 `ffmpeg`（取证用），助手能生成视频（如 Meta Muse Video）或至少能写提示词。

### 哪些 AI 能直接装，哪些要手动

**能直接装（复制链接发给它，或跑安装命令）：** Claude Code、Codex、Cursor、Muse、Gemini CLI、Windsurf、Cline 等本地 Agent —— 它们有终端和文件系统，能自己拉仓库。

**要手动（网页版聊天 AI）：** Gemini 网页版、ChatGPT 网页版、Claude.ai 网页版等 —— 它们没有终端，装不了任何 skill。用法：打开本仓库，把 `skills/video-replication-1to1/SKILL.md` 的内容复制发给它，或下载后上传文件，它就能照着流程做。

## ⚡ 30 秒快速开始

1. 装好技能（上面任一方式）
2. 把**原视频**和**人物图片**发给助手，粘贴这句话：

```text
复刻这个视频，人物换成图片里的，立马成片。
衣服用原片的，拿原片首帧当画布只换脸和头发，服装花型、领口、袖口锁死不变。
动作相位和原片对齐，逐秒时间轴按原片节奏，不要提前不要压缩，时长和原片一致。
背景音乐贴原片音轨，对齐首拍。
超10秒分段生成，尾帧接续，锁定段逐字复用，最后拼接。
先锁首帧：先生成首帧图核对人物一致，再用首帧跑视频。
交付：成片直出 + 小版直链 + 左复刻右原版（原版脸打码）对比版。
```

3. 验收三样：脸像不像、衣服对不对、动作相位和音乐对不对。不对就说哪一秒偏差，按定向返工只修那一维。

不想换人就把第一句改成「复刻这个视频，人物不变」；只要提示词就加「只给提示词包，方案 A 加方案 B」。单独一份在 [PROMPT.txt](PROMPT.txt)。

## 🧰 包含什么

| 内容 | 说明 |
|---|---|
| 核心原则 | 为什么反推提示词必翻车，抽象词→相机指令翻译表 |
| 四步法 | 量硬数 → 读坐标瑕疵 → 分档套模板 → 绕开 5 个硬坑 |
| 微生理档模板 | 近景特写/自拍，1,200–3,500 字，七段结构 |
| 强动词档模板 | 全身舞/多镜/分段，每段 500–1,200 字，六段结构 |
| 提示词包格式 | 拆解速览 + 方案 A 首帧驱动 + 方案 B 纯文直出 + 终检 |
| 换人保衣服 | 原片首帧当画布只换脸，服装锚点锁死 |
| 先锁首帧 | 先出首帧图核对一致，再图生视频，防脸漂 |
| 定向返工 | 同秒对比定位漂移，只改 1–2 段，不推倒重来 |
| 默认交付 | 成片 + 小版 + 左复刻右原版打码对比 + 贴原音乐 |

## 🔍 原理：四步

1. **机器量硬数** — ffprobe 查画幅/帧率/精确时长，导出首帧、2fps 接触表、10% 网格图、16k 音轨，切镜与节拍峰值。半秒错，卡点全散。
2. **读坐标和瑕疵** — 网格读头顶%/眼线%/肩线%，钉 2–3 个恒定锚点防换脸；反推颗粒、拖影、不均匀眨眼去塑料感；排掉水印贴纸和眨眼废帧。
3. **按景别分档** — 近景特写走微生理档，全身舞/多镜/分段走强动词档。提示词不是越长越像，错档全废。
4. **绕开 5 个硬坑** — 中文文件名报 400（图在前文在后）；单段硬顶 10 秒（切镜点拆段、尾帧接续、锁定段逐字复用、全时长不漏尾）；原曲传不了（后期贴回原音轨）；原生 720p/24fps 不硬要 4K；热舞删小包避大镜面。

## 📝 模板一览

- **微生理档**：锁第 0 帧 → 开场构图坐标 → 骨相肤质与恒定锚点 → 场景光线缺陷 → 逐秒微动作（眼球→眼皮→头→发丝）→ 声音 → 负面清单
- **强动词档**：主体恒定锁定（多段一字不改）→ 场景光影 → 镜头剪辑逻辑 → 分段节拍时间轴 → 声音与 BPM → 否定清单

完整模板原文在 [SKILL.md](skills/video-replication-1to1/SKILL.md)。

## ❓ FAQ

**衣服为什么变了？** 复刻是重新生成不是像素复制，重新生成首帧时衣服会被重画。修法：拿原片首帧当画布只换脸，服装花型/领口/袖口写成恒定锚点锁死。

**背景音乐为什么不对？** 视频模型传不了原曲，写歌名也唱不出来。生成时用同 BPM 节拍稳动作，成片后抽原片音轨贴回对齐首拍——本技能默认这样交付。

**脸漂了怎么办？** 先锁首帧：先生成首帧图，核对脸/身材/服装一致，再用首帧跑视频；恒定锚点写 2–3 个小细节。

**动作比原片快？** 时间轴逐秒对齐原片相位，明确写「不要提前」，成片时长与原片一致，必要时整体变速对齐。

**超过 10 秒？** 在切镜点拆段，单镜均分全覆盖不漏尾，第二段用第一段尾帧接续，锁定段逐字复用，最后 ffmpeg concat 拼接。

**上传首帧报错？** 文件名含中文触发 HTTP 400。改纯英文数字下划线，图在前、文在后。

**能出 4K 60fps 吗？** 模型原生上限约 720p/24fps，硬要只浪费词权。按真实秒数写节奏，后期超分。

**原片有水印/贴纸？** 先出干净无水印首帧再图生视频，别把原帧直接传进去。

**什么时候别用？** 大段中文口播、20 秒以上多人群舞、大镜面+手部魔术、原生 4K 商用交付。

## 📁 仓库结构

```text
video-replication-1to1-skill/
├── README.md                        # 本文件（中文）
├── README.en.md                     # English
├── PROMPT.txt                       # 一句话开跑提示词
├── LICENSE                          # MIT
└── skills/
    └── video-replication-1to1/
        └── SKILL.md                 # 技能本体
```

## 🙏 致谢

方法源自 Eric [@LiEvancool](https://x.com/LiEvancool)《用 Muse 1:1 复刻爆款视频｜实拆 10 条案例，4 步法与 5 个硬坑》：<https://x.com/LiEvancool/status/2129942885785325971>

本仓库在原文方法基础上整理成可安装技能，并补充了换人保衣服、先锁首帧、默认交付等实操规则。复刻请只用公开视频做结构与镜头语言参考，尊重原作者版权，不要克隆他人脸或声音商用。

## 📄 License

[MIT](LICENSE)
