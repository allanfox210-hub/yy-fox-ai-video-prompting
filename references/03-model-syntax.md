# 主力 AI 视频模型语法偏好速查卡（Seedance 2.5 / Kling 3.0 / Veo 3）

## 九、主力模型语法偏好速查卡（Seedance 2.5 / Kling 3.0 / Veo 3）

> 不同模型对**时间戳、对白符号、参考图绑定、负向词**的解析机制完全不同。混用语法会直接导致对白丢失、角色串脸或画面崩坏。

### 1. 核心能力与语法速查对比表

| 维度 | **Seedance 2.5（即梦/豆包）** | **Kling 3.0（可灵）** | **Veo 3 / 3.1（Google）** |
|---|---|---|---|
| **单次最长时长** | **30 秒**（支持续写至 60s / 超长模式至 180s） | **15 秒**（3.0 / 3.0 Turbo / 3.0 Omni） | **4 / 6 / 8 秒**（单条精准高质） |
| **多镜头机制** | 强项：秒级时间窗 `[0-4s]` + 明确 `End state` | 强项：最多 **6 镜头**，`Shot 1 (0-3s). ...` | 支持多镜头，复杂连续性建议用 **JSON 结构** |
| **角色/素材锁定** | **50 槽位多模态参考**：`@Image 1` / `@Video 1` / `@Audio 1`，且必须逐一声明职责与排除项 | 提示词内 **`[Character A: ...]`** 标签锚定（Omni 支持 Elements 3.0 绑音色） | Veo 3.1 支持 `reference_1` 成分图 + `First Frame` |
| **对白与音效语法** | 专用符号：**对白 `{ }`、音效 `< >`、音乐 `( )`、字幕 `【 】`** | **P1–P4 协议**：动作锚定 + 音色标签 `[Character A, raspy voice]: "..."` + 衔接词 `Immediately,` | 强制引导动词 + 双引号：`He whispers, "..."`；音效用 `SFX:` / `Audio:` / `( )` |
| **负向约束（禁词）** | **支持正向内写明确禁令**（如“无字幕、无BGM、无夸张哭泣”在 2.5 已可靠生效） | **独立 Negative Prompt 栏**：直接写实体词（如 `bulging eyes`），**不要写 `no`** | 正向描述克制；避免堆砌 `no X`，复杂防串色用 JSON 隔离 |
| **最擅长场景** | 15–30s 连续叙事短片、多资产参考一致性、真实人脸+多语种口型、视频局部重绘 | 10–15s 多人对话正反打、强物理动作、4K 商业交付、低成本口播（Turbo） | 极高质感商业广告、自然同步音效/对白、严格防串色 JSON 控场 |

---

### 2. 三大模型专属实战模板

#### ① Seedance 2.5 专属写法（三段式防崩骨架 + 专用音画符号）
- **核心秘诀**：给每个 3 秒以上的时间窗写明 **动作指令 + 潜台词（告诉它“为什么这样做”）+ 可见终态（End state）**；参数（比例/时长）在界面选，不写 `--duration` 后缀。
```text
[参考层] @Image 1 定义女主外貌与服装（不使用原图背景）；@Audio 1 定义女主音色。
[全局防崩] 35mm 胶片质感，有源实景暖光，克制微表情表演。禁止项：纯视频，无字幕，无BGM，无突然瞪眼与大哭，无快速跳切。
[0-5s] 中近景慢推。女主坐在窗边，手指轻敲桌面停顿两秒后抬眼看向门外。（潜台词：她不是生气，而是在等一个早已猜到的答案。）终态：目光定格在门口。
[5-10s] 切特写，移焦。女主用自然放松的中文轻声说：{你早就知道了，对吗？} <远处传来防盗门轻响> (无配乐，仅保留夜晚房间底噪)。
```

#### ② Kling 3.0 专属写法（五层结构 + `[Character A]` + 对白 P1–P4）
- **核心秘诀**：开头先锚定人物标签；说台词前**必须先给一个具体动作**（否则口型易漂移）；两句台词之间加时间衔接词（`Immediately,` / `After a beat,`）；注意 Kling 开启音频后有时会自动加 BGM，需要纯人声可在后期剥离或关闭音频后配。
```text
[Character A: 30s female detective, dark trench coat, tired calm eyes]
[Character B: 40s male witness, grey sweater, restless hands]

Master intent: tense quiet interrogation in a dim rainy diner.
Shot 1 (0-4s). Over-the-shoulder medium shot. Character A slides a folded photo across the wet table, pauses, and speaks. [Character A, low steady voice]: "You were there at midnight."
Shot 2 (4-8s). Shot-reverse-shot close-up on Character B. Immediately, he glances down at the photo, swallows subtly, minimal jaw movement. [Character B, hushed nervous voice]: "I only walked past."
Shot 3 (8-12s). Macro insert on Character B's thumb tapping the coffee cup rim.
Camera: 50mm, subtle handheld breathing. Lighting: cold neon window spill and warm table lamp.
Audio: steady rain on diner glass, faint coffee cup clink, low room tone.
```
> **Kling Negative Prompt 栏（不写 no）**：`bulging eyes, wide-open mouth, exaggerated jaw, facial twitching, plastic skin, subtitles, watermark, distorted hands`

#### ③ Veo 3 / 3.1 专属写法（单条 4–8s 精品 + 严格对白时长 + JSON 防串色）
- **核心秘诀**：台词严格控制在 8 秒内（5 秒镜头约 10–14 个英文词或 15–20 个中文字，多了会变快进腔）；图生视频（3.1）加一句 `Maintain the subject from the first frame`，只写运动和光影变化，不重复描述静态画面。
```text
35mm anamorphic medium close-up, slow dolly-in. Maintain the subject from the first frame. A tired chef leans on a stainless steel counter in a quiet late-night kitchen, exhales slowly, and wipes flour from his hand with a linen towel. He says in a weary, understated voice: "Close the shutters. We're done for tonight." Warm overhead practical lamp carving soft shadows, cool blue alley light through the back window, subtle steam rising, natural unretouched skin texture, 35mm film grain.
Audio: quiet fridge hum, soft cloth rustle, distant rain outside.
Duration: 6 seconds.
```

---
