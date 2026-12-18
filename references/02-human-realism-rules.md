# YY-Fox 真人人物生成：去 AI 味导演约束铁律

## 八、真人人物生成：去 AI 味导演约束铁律（De-AI-ifying Human Performance）

> **为什么单独设这一章？** 真人出镜的 AI 视频最容易跌入“恐怖谷”（一眼假）。解决之道不是堆砌“超写实（hyper-realistic）”——那个词反而容易触发 3D 游戏 CG 塑料感——而是用**表演克制（Understated Acting）+ 物理锚定（Physical Grounding）+ 光学瑕疵（Optical Imperfection）**反向锁死真实度。

### ⚠️ 提示词工程关键提醒：避开“粉红大象效应”
- **如果你是把规则喂给“上游文本 AI（如辅助写分镜/提示词的大语言模型）”**：直接用“禁止瞪眼、不要张大嘴”非常有效，因为大语言模型懂否定逻辑。
- **如果你是直接写进“视频生成模型（Seedance / Kling / Veo）”的正向 Prompt**：尽量**不要写** `no bulging eyes, don't open mouth wide`（部分视频模型会忽略否定词，反而生成瞪眼和大嘴），而是**正向描述克制状态**，把夸张表情词放进 **Negative Prompt（负向提示词）** 栏。

### 1. 四大核心面部与表演铁律（核心表演红线）

| 约束维度 | 导演铁律（中文） | 正向提示词高阶锚点（写进 Prompt） | 负向约束词（写进 Negative Prompt） |
|---|---|---|---|
| **① 眼部克制** | 眼眶、眼珠变化幅度极小；除特殊剧本要求外，禁止突然瞪眼、眼球突出、眼泪秒出 | `Understated eye acting, relaxed natural eyelids, minimal eye movement, restrained emotion held behind the eyes, subtle glint rather than sudden tears` | `bulging eyes, wide-eyed shock, sudden wide eyes, popping eyeballs, instant crying, exaggerated tear streams` |
| **② 面部微表情** | 所有表情保持电影级克制与自然，杜绝肌肉抽搐、五官拉扯与面部变形 | `Subtle micro-expressions, understated naturalistic acting, stable facial geometry, calm muscle tension, quiet internal emotion` | `exaggerated facial expressions, facial twitching, face morphing, distorted cheeks, melodramatic grimace, overacting` |
| **③ 自然对口型** | 说话时不刻意清晰咬字，嘴型、下巴、腮帮保持小幅度松弛运动，像日常低声交谈而非播音/哑剧 | `Relaxed casual speech, minimal jaw excursion, subtle soft lip movement, natural understated lip-sync, slight breath between words, no exaggerated enunciation` | `over-enunciated mouth, wide-open mouth while speaking, exaggerated jaw movement, stretched lips, theatrical mouth shapes, flapping jaw` |
| **④ 真实皮肤质感** | 皮肤保留真实毛孔与自然肌理，拒绝“过度磨皮塑料脸”，也拒绝“过度锐化/深沟壑恐怖感” | `Authentic unretouched human skin, subtle natural pores, soft fine lines matching age, gentle subsurface scattering, natural skin oil sheen without waxy smoothness or harsh sharpening` | `airbrushed plastic skin, waxy porcelain face, overly sharpened wrinkles, deep carved creases, gritty HDR skin, uncanny 3D render` |

### 2. 补充四条“全身与物理去 AI 味”高阶约束

| 约束维度 | 英文专业术语 | 为什么重要（解决什么 AI 假感） | 正向提示词实战写法 |
|---|---|---|---|
| **⑤ 视线与自然眨眼** | `Grounded Eye-line` / `Natural Blink Cadence` | 解决“死盯镜头像机器人”或“高频机械眨眼/眼珠乱飘” | `Steady grounded eye-line slightly off-camera, unhurried natural blink cadence, authentic catchlights matching the practical window light.` |
| **⑥ 手部支点与重量感** | `Anchored Hands` / `Physical Weight` | 解决“手在空中尴尬比划、手指融化、身体无重力飘移” | `Hands naturally anchored resting on the wooden table edge, subtle weight shift in shoulders, grounded posture with realistic gravity.` |
| **⑦ 呼吸感与微瑕疵** | `Subtle Breathing` / `Organic Imperfections` | 解决“人像蜡像般僵硬、头发衣服一动不动” | `Subtle chest rise from quiet breathing, stray wisps of hair moving slightly, natural fabric creases in a worn cotton collar, minor asymmetrical smile.` |
| **⑧ 去 CG 光学纪律** | `Anti-CG Optics` | 解决“画面太干净、打光太均匀、像虚幻引擎过场动画” | `Shot on 35mm film lens, candid documentary lighting, slightly imperfect exposure, soft highlight roll-off, fine organic 35mm film grain, no glossy studio sheen.` |

### 3. 拿来即用的“去 AI 味”复用代码块

#### A. 直接追加到英文视频 Prompt 末尾（正向约束块）
```text
Acting & Realism Constraints: understated naturalistic performance, minimal eye and eyelid movement, subtle micro-expressions with stable facial geometry, relaxed conversational speech with minimal jaw excursion and soft lip movement, authentic unretouched skin with natural pores and soft age-appropriate lines (neither waxy-smooth nor harshly etched), steady off-camera eye-line, natural blink cadence, subtle breathing, candid 35mm film texture.
```

#### B. 填入视频模型 Negative Prompt 栏（如 Kling / ComfyUI / Runway）
```text
overacting, exaggerated facial expressions, bulging eyes, wide-eyed shock, sudden tears, facial twitching, face distortion, wide-open mouth while speaking, exaggerated jaw movement, over-enunciated lip-sync, plastic airbrushed skin, waxy face, overly sharpened deep wrinkles, uncanny 3D CGI look, glossy studio lighting, floating hands.
```

#### C. 粘贴给上游“AI 导演/编剧助手”的系统规则（中文版）
```text
【真人人物去 AI 味导演铁律】
1. 眼部克制：任何情绪下眼眶、眼珠变化幅度必须微小，除非明确指定，禁止瞪大双眼、眼球突出、张大嘴、眼泪秒出等过演动作。
2. 表情克制：采用电影级微表情表演（Understated Acting），严禁夸张肌肉抽搐、五官拉扯与面部变形；用眼神停顿、呼吸、肩膀起伏传达情绪。
3. 自然口型：说话与对口型时保持日常松弛幅度，嘴型不过度张大、不过度清晰咬字，避免下巴/腮帮/嘴唇联动变形。
4. 真实肤质：皮肤质感自然写实，保留适度毛孔与自然纹路，既禁止过度磨皮的塑料蜡像感，也禁止过度锐化、沟壑夸张的恐怖刻画。
5. 输出给视频模型的英文 Prompt 时，必须将上述“禁止项”转译为正向表演与光学描述，并将禁止项单独归入 Negative Prompt。
```

---
