# YY-Fox AI Video Prompting Skill

<p align="center">
  <img src="./assets/yuanying-logo.png" alt="元映视觉 YuanYing Visual Logo" width="260" />
</p>

<p align="center">
  <strong>中文</strong> &nbsp;|&nbsp; <a href="./README_EN.md">English</a>
</p>

<p align="center">
  影视级 AI 视频提示词工程 Agent Skill · 适配 <strong>Seedance 2.5 / Kling 3.0 / Veo 3.1 / Sora / Runway</strong><br/>
  出品：<strong>元映视觉（中国成都 · 20 年视频经验积淀的视觉营销增长服务商）</strong> · 作者：<strong>Allan（YY-Fox）& Antigravity</strong>
</p>

---

## 为什么需要这个 Skill？

大多数人写 AI 视频提示词时，习惯堆砌 `cinematic`、`epic`、`very sad`、`cool transition` 等模糊词——结果往往是**画风漂移、运镜混乱、真人出镜一眼 AI 假（瞪眼、张大嘴、肌肉抽搐、塑料磨皮脸）**。

本 Skill 将**元映视觉 20 年商业影视与视频营销实战经验**沉淀为结构化的 Agent Skill，用**导演、摄影、剪辑、编剧、声音设计**的工业级精准术语 + **真人去 AI 味四大铁律** + **主力模型专属语法**，把 AI 视频生成从“玄学抽卡”变为可复现的视觉生产工作流。

---

## 效果对比：普通 Prompt vs YY-Fox 高阶 Prompt

| 维度 | ❌ 普通写法（容易抽崩 / 一眼 AI） | ✅ 使用 YY-Fox Skill 后（电影级精准控制） |
|---|---|---|
| **情感与真人表演** | `A sad woman talks to the camera in a room, very cinematic, realistic face.` | `35mm lens medium close-up, slow dolly-in. Motivated warm desk lamp from frame-right. Understated naturalistic acting: relaxed eyelids, minimal eye movement, subtle micro-expressions, relaxed conversational speech with minimal jaw excursion and soft lip movement. Authentic unretouched skin with natural pores, 35mm film grain.` |
| **跨时空转场** | `Cool transition from a moon to a coffee cup, smooth camera.` | `Graphic match cut: close-up of a glowing full moon centered in the dark sky seamlessly cuts to a round white porcelain coffee cup in the exact same screen position, maintaining identical circular framing.` |
| **负向防崩约束** | 无（或正向里写 `don't open mouth wide` 触发粉红大象效应） | 独立 Negative Prompt：`overacting, bulging eyes, wide-eyed shock, facial twitching, wide-open mouth while speaking, exaggerated jaw movement, plastic airbrushed skin, uncanny 3D CGI look` |

---

## 核心特性

1. **影视工业级高阶词库**：涵盖 16 种剪辑转场（`Graphic Match Cut` / `Morphing Transition` / `Match on Action` / `Invisible Cut` / `Sound Bridge` / `J-Cut` / `Pull-back Reveal` 等）、导演调度与构图、运镜与焦段、光影色彩、编剧节奏、声音设计。
2. **YY-Fox 真人去 AI 味导演铁律**：直击眼部过演、面部肌肉抽搐、夸张对口型、皮肤质感走极端四大恐怖谷痛点，附正向锚点词 + Negative Prompt 词包 + 全身物理约束。
3. **主力模型语法精调**：
   - **Seedance 2.5**：30s 三段式防崩骨架、50 槽位 `@Image/@Video/@Audio` 角色声明、`{ } < > ( ) 【 】` 专用音画符号。
   - **Kling 3.0**：最多 6 镜头多镜语法、`[Character A]` 锚定、P1–P4 对白防漂移协议、Negative Prompt 规范。
   - **Veo 3 / 3.1**：引导动词对白语法、8s 语速预算、JSON 防串色结构。
4. **业务题材 & 四大赛道防串台**：覆盖短剧/剧情、品牌商业广告、国风/文旅大片、直播切片/短视频引流，以及**真人实拍 / 2D 动画 / 3D CG / 实体定格与混合媒介**四大渲染赛道锁定词。

---

## 安装与使用

### 方式一：通过 `skills` CLI 一键安装（推荐）
```bash
npx skills add allanfox210-hub/yy-fox-ai-video-prompting
```

### 方式二：Git 克隆到本地 Agent Skills 目录（Antigravity / Claude Code / Codex）
```bash
git clone https://github.com/allanfox210-hub/yy-fox-ai-video-prompting.git ~/.agents/skills/yy-fox-ai-video-prompting
```

### 方式三：非开发者 / 视频创作者直接下载 PDF 手册
前往本仓库右侧 **[Releases](https://github.com/allanfox210-hub/yy-fox-ai-video-prompting/releases)** 下载《元映视频制作经验及高阶词汇手册（PDF 排版版）》，开箱即阅。

### 对话触发示例
安装后，直接对你的 AI Agent 说：
- 「用 YY-Fox 视频技能帮我写一段 Seedance 2.5 的国风转场提示词」
- 「按去 AI 味铁律优化这段 Kling 3.0 真人对话分镜」
- 「帮我把这段短剧剧本拆成 Veo 3.1 英文提示词」

---

## 目录结构

```text
yy-fox-ai-video-prompting/
├── SKILL.md                             # Skill 核心入口、工作流与强制导演铁律
├── README.md                            # 中文说明
├── README_EN.md                         # English Documentation
├── LICENSE                              # MIT 开源协议
├── assets/
│   └── yuanying-logo.png                # 元映视觉 Logo
└── references/
    ├── 01-cinematography-editing.md     # 剪辑转场、导演调度、运镜焦段、光影色彩、编剧与声音词库
    ├── 02-human-realism-rules.md        # 真人人物去 AI 味导演约束铁律与复用代码块
    ├── 03-model-syntax.md               # Seedance 2.5 / Kling 3.0 / Veo 3.1 语法速查卡
    └── 04-genres-and-styles.md          # 四大业务题材分镜词库 + 四大赛道风格词库与万能模板
```

---

## 关于出品方 · 元映视觉（YuanYing Visual）

**元映视觉**是位于**中国成都**的一家**视觉营销增长服务商**，深耕视频与影视制作领域 **20 年**，专注以电影级视觉表达与前沿 AI 视频工作流驱动品牌增长与商业转化。

### 商业合作 / Business Inquiries
- **服务方向**：品牌商业视频 / AI 视频工作流定制 / 视觉营销增长
- **联系我们**：微信 `16100561` ｜ 邮箱 `allanfox210@gmail.com`

---

- **作者**：Allan（YY-Fox）& Antigravity
- **开源协议**：[MIT License](./LICENSE) — 欢迎 Star、Fork 与在团队内部自由使用
