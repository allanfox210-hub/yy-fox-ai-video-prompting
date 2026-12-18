# YY-Fox AI Video Prompting Skill

<p align="center">
  <img src="./assets/yuanying-logo.png" alt="元映视觉 Logo" width="260" />
</p>

> **影视级 AI 视频提示词工程技能（Agent Skill）**  
> **出品**：元映视觉 · **作者**：Allan（YY-Fox）& Antigravity

用**导演、摄影、剪辑、编剧、声音设计**领域的精确工业术语替代模糊形容词，结合**真人去 AI 味导演铁律**、**主力模型语法速查（Seedance 2.5 / Kling 3.0 / Veo 3.1）**、**四大业务题材分镜词库**与**四大赛道风格防串台规则**，让 AI 视频生成从“抽卡”变为可复现的视觉生产工作流。

---

## 核心特性

1. **影视工业级高阶词库**：涵盖剪辑转场（Graphic Match Cut / Morphing / Match on Action / Invisible Cut / Sound Bridge / J-Cut / Pull-back Reveal 等 16 种）、导演调度与构图、运镜与焦段、光影色彩、编剧节奏、声音设计。
2. **YY-Fox 真人去 AI 味导演铁律**：直击眼部过演、面部肌肉抽搐、夸张对口型、皮肤质感走极端四大恐怖谷痛点，附正向锚点词 + Negative Prompt 词包 + 全身物理约束。
3. **主力模型语法精调**：
   - **Seedance 2.5**：30s 三段式防崩骨架、50 槽位 `@Image/@Video/@Audio` 角色声明、`{ } < > ( ) 【 】` 专用音画符号。
   - **Kling 3.0**：最多 6 镜头多镜语法、`[Character A]` 锚定、P1–P4 对白防漂移协议、Negative Prompt 规范。
   - **Veo 3 / 3.1**：引导动词对白语法、8s 语速预算、JSON 防串色结构。
4. **业务题材 & 风格四大赛道防串台**：覆盖短剧/剧情、品牌广告、国风/文旅大片、直播切片/短视频引流，以及真人实拍 / 2D 动画 / 3D CG / 实体定格与混合媒介四大渲染赛道。

---

## 目录结构

```text
yy-fox-ai-video-prompting/
├── SKILL.md                             # Skill 核心入口、工作流与强制导演铁律
├── README.md                            # 项目说明
├── assets/
│   └── yuanying-logo.png                # 元映视觉 Logo
└── references/
    ├── 01-cinematography-editing.md     # 剪辑转场、导演调度、运镜焦段、光影色彩、编剧与声音词库
    ├── 02-human-realism-rules.md        # 真人人物去 AI 味导演约束铁律与复用代码块
    ├── 03-model-syntax.md               # Seedance 2.5 / Kling 3.0 / Veo 3.1 语法速查卡
    └── 04-genres-and-styles.md          # 四大业务题材分镜词库 + 四大赛道风格词库与万能模板
```

---

## 安装与使用

### 方式一：本地 Agent（Antigravity / Claude Code / Codex）安装
将本仓库克隆或软链接至你的全局 skills 目录：

```bash
git clone https://github.com/allanfox210-hub/yy-fox-ai-video-prompting.git ~/.agents/skills/yy-fox-ai-video-prompting
```

### 方式二：直接触发
安装后，在对话中直接使用以下指令即可自动调用：
- 「用 YY-Fox 视频技能帮我写一段 Seedance 2.5 的国风转场提示词」
- 「按去 AI 味铁律优化这段 Kling 3.0 真人对话分镜」
- 「帮我把这段短剧剧本拆成 Veo 3.1 英文提示词」

---

## License

MIT License · Copyright © 2026 元映视觉 / Allan (YY-Fox) & Antigravity
