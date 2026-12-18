# 业务题材分镜词库、四大赛道风格分类与万能组装模板

## 十、按业务题材扩充：四大高频场景专属分镜词库

### 1. 短剧 / 剧情爽剧（Vertical Short Drama & Narrative）
> **核心目标**：9:16 竖屏友好、前 2 秒强钩子、高情绪张力与正反打节奏、人物情绪克制但有压迫感。

| 高频分镜术语 | 英文 Prompt 表达 | 适用剧情节点 |
|---|---|---|
| **正反打情绪施压** | `Shot-reverse-shot, tightening from medium to close-up` | 对峙、摊牌、打脸反转 |
| **越轴/打破常规冲击** | `Subtle Dutch angle on the antagonist, low-angle power framing` | 反派压迫、身份揭露 |
| **微表情定格留钩子** | `Slow push-in to tight close-up, eyes narrowing subtly, micro-pause before cut` | 每集结尾悬念 / 反转前一秒 |
| **道具特写伏笔** | `Macro insert shot of clenched fist / trembling hand / shattered jade` | 情绪外化（Show, don't tell） |
| **走廊/电梯压迫纵深** | `Symmetric corridor framing, backlighting silhouette advancing toward camera` | 霸总/主角气场登场 |

### 2. 品牌商业广告（Commercial & Product Film）
> **核心目标**：材质高级感、光影干净通透、运动丝滑精准、焦点永远服务于产品卖点。

| 高频分镜术语 | 英文 Prompt 表达 | 适用广告节点 |
|---|---|---|
| **微距材质游走** | `100mm macro slow lateral glide across brushed metal / condensation droplets` | 展示工艺、质感、成分 |
| **高速升格流体爆发** | `120fps ultra-slow motion splash, suspended water droplets catching rim light` | 饮品、美妆、香水爆点 |
| **精准卡点变速** | `Bounce speed ramp: fast whip-in plunging into silky slow motion on the logo reveal` | 3C 数码、汽车、运动品牌 |
| **光影扫光（产品轮廓）** | `Controlled studio light sweep gliding across sleek matte black curves, crisp specular highlight` | 高端工业设计、手机、腕表 |
| **干净商业奶油光** | `Clean commercial softbox lighting, warm creamy tones, soft highlight roll-off, no harsh shadows` | 护肤品、家居、轻奢生活方式 |

### 3. 国风 / 文旅大片（Guofeng & Cultural Tourism Epic）
> **核心目标**：东方美学意境、大空间史诗调度、古今时空无缝转场（如器物图形匹配、材质变形、声音桥接等跨时空手法）。

| 高频分镜术语 | 英文 Prompt 表达 | 适用文旅/国风节点 |
|---|---|---|
| **航拍穿越云海/建筑** | `Sweeping aerial crane dive piercing through misty mountain clouds toward ancient tiled eaves` | 城市/景区宏大开篇 |
| **水墨/烟雾溶变转场** | `Ink-wash dissolve / swirling incense smoke wiping across lens to reveal a new era` | 千年历史跨时空衔接 |
| **器物图形匹配** | `Graphic match cut from bronze ritual pattern to glowing modern city skyline geometry` | 古今文明对话 |
| **丝绸/水流物理飘动** | `Slow-motion silk sleeves billowing in mountain wind, volumetric golden morning haze` | 非遗、汉服、东方韵味 |
| **古今声音桥接** | `Sound bridge: resonant guzheng pluck and rushing river fading into modern high-speed rail hum` | 城市历史与现代科技融合 |

### 4. 直播切片 / 短视频引流（Livestream Hook & Social Viral / UGC）
> **核心目标**：强真实感（去“广告腔/AI假感”）、黄金前 3 秒强视觉停顿、原生手机拍摄质感。

| 高频分镜术语 | 英文 Prompt 表达 | 适用引流/短视频节点 |
|---|---|---|
| **原生手机直拍感** | `Candid smartphone 9:16 handheld footage, natural ambient indoor light, slight authentic focus hunting` | 口播引流、种草、素人测评 |
| **黄金前 3 秒视觉反常** | `Cold open macro hook: unexpected physical contrast in first 1.5 seconds, snap zoom-in` | 提高 3 秒完播率 |
| **快节奏跳切口播** | `Locked-off eye-level frame, energetic jump cuts, casual relaxed conversational lip-sync` | 知识干货、带货痛点输出 |
| **对比分屏/前后反差** | `Smash cut from chaotic messy problem state to crisp satisfying solved state` | 痛点引流、效果对比 |
| **画内实景环境音** | `Authentic diegetic room ambience, crisp close-mic voice, no glossy cinematic score` | 建立信任感，降低用户划走防备 |

---

---

## 十一、按视频风格类型扩充：四大赛道分类法与专属词库

### 为什么不能把“国风动漫、日系动漫、现代写实、古装”平级混排？
因为它们混杂了两个不同维度：**「渲染媒介（实拍 / 2D / 3D / 定格）」** 和 **「时代与美学流派（现代 / 古装 / 赛博 / 水墨 / 赛璐珞）」**。在 AI 提示词里，如果只写“古装”不锁定媒介，模型很容易在**真人古装**和**3D网游CG**之间反复横跳（俗称**风格串台**）。

最清晰、工程化最强的分法是 **4 大渲染媒介主赛道 × 细分美学流派**：

```text
风格 Prompt 公式 = [主媒介锁定词] + [细分流派/时代美术词] + [材质与帧率质感词] + [防串台排除词]
```

---

### 赛道 A：真人实拍系（Live-Action / Photorealistic）
> **防串台必加底词**：`Live-action footage, shot on real cinema camera, photorealistic, authentic physical textures`（负向排除：`3D render, CGI, anime, illustration`）

| 细分风格 | 英文核心风格词库（直接复制组合） | 画面识别特征 |
|---|---|---|
| **A1. 现代写实 / 都市纪实** | `Contemporary live-action realism, 35mm documentary style, natural unpolished lighting, candid urban textures, subtle handheld breathing` | 像真实电影/纪录片，去精修感 |
| **A2. 华语古装 / 武侠 / 宫廷** | `Chinese historical period drama, live-action wuxia cinema, authentic woven silk and linen fabrics, weathered timber architecture, misty natural daylight, muted earthy mineral tones` | 拒绝影楼塑料古装与网游光效 |
| **A3. 复古胶片 / 港风文艺** | `90s Hong Kong cinema, Kodak Vision3 500T 35mm film, warm sodium vapor neon spill, halation around practical lights, rich emerald greens and deep reds, organic film grain` | 王家卫/复古胶片氛围感 |
| **A4. 科幻 / 赛博朋克大片** | `Live-action sci-fi cinema, anamorphic 40mm lens, rain-slicked brutalist architecture, volumetric neon haze, tactile worn metal and damp concrete, high-contrast cold teal shadows` | 实拍科幻质感（《银翼杀手2049》风） |
| **A5. 高定商业 / 极简棚拍** | `Editorial luxury commercial, medium-format digital clarity, sculpted softbox lighting, minimalist architectural backdrop, refined muted neutral palette` | 杂志大片、高端品牌调性 |

### 赛道 B：2D 动画与手绘系（2D Animation & Illustration）
> **防串台必加底词**：`2D hand-drawn animation, flat painted shading, clean line art`（负向排除：`3D CGI, photorealistic, Unreal Engine, glossy plastic`）

| 细分风格 | 英文核心风格词库（直接复制组合） | 画面识别特征 |
|---|---|---|
| **B1. 国风 2D / 水墨写意 / 敦煌** | `Chinese 2D guofeng animation, traditional ink-wash (shuimo) brushwork, Xuan paper grain texture, mineral pigment palette (cinnabar red, malachite green, ochre gold), flowing calligraphic linework, poetic negative space` | 东方水墨/《中国奇谭》/敦煌壁画质感 |
| **B2. 日系现代动漫（光影派）** | `High-budget modern Japanese 2D anime, Makoto Shinkai inspired luminous sky clouds, crisp cel-shaded characters, delicate lens flare, detailed painterly urban backgrounds, emotional golden-hour palette` | 新海诚式通透光影、细腻背景 |
| **B3. 日系复古赛璐珞 / 吉卜力** | `1990s retro Japanese cel animation, hand-painted gouache backgrounds, soft analog film bloom, warm nostalgic earthy palette, expressive hand-inked outlines, subtle frame-by-frame organic wobble` | 90 年代胶片动漫 / 温暖手绘感 |
| **B4. 美漫 / 涂鸦抽帧风** | `Stylized 2D/3D hybrid graphic novel animation, stepped 12fps motion, halftone Ben-Day dots, bold ink crosshatching, chromatic aberration highlights, kinetic action smears` | 《蜘蛛侠：纵横宇宙》式潮酷抽帧 |

### 赛道 C：3D 渲染与实体材质系（3D CG & Tactile / Stop-Motion）
> **防串台必加底词**：明确指定渲染引擎/材质物理（如 `3D animation / PBR textures / tactile claymation`），不要只写笼统的 `3D`。

| 细分风格 | 英文核心风格词库（直接复制组合） | 画面识别特征 |
|---|---|---|
| **C1. 国漫 3D 仙侠 / 玄幻** | `High-end Chinese 3D donghua CG, intricate silk embroidery physics, jade and metallic hairpins, ethereal volumetric clouds, glowing particle energy, stylized Asian facial aesthetics, dramatic martial arts choreography` | 《凡人》《白蛇》《哪吒》级国漫 3D |
| **C2. 欧美 3D 动画（皮克斯风）** | `Stylized 3D feature animation, soft subsurface scattering skin, expressive oversized proportions, warm storytelling rim light, rich tactile fabric fur and wood textures, clean cinematic bokeh` | 温暖合家欢、极高材质亲和力 |
| **C3. 虚幻引擎写实 CG（UE5）** | `Unreal Engine 5 photorealistic dark fantasy CG, hyper-detailed weathered armor, ray-traced reflections, dramatic volumetric fog, epic scale environment` | 3A 游戏宣传片、暗黑奇幻/机甲 |
| **C4. 定格动画 / 黏土 / 毛毡微缩** | `Tactile stop-motion animation, handcrafted claymation / needle-felted wool textures, subtle thumbprint imperfections, stepped 12fps cadence, miniature tilt-shift shallow depth of field, warm tabletop studio lighting` | 极具辨识度与治愈感的实体微缩风 |

### 赛道 D：实验与新媒体原生系（Mixed Media & Social Native）
| 细分风格 | 英文核心风格词库（直接复制组合） | 画面识别特征 |
|---|---|---|
| **D1. 实拍 + 2D 涂鸦混合媒介** | `Mixed media collage video, live-action footage overlaid with energetic hand-drawn white chalk doodles, torn paper cutout transitions, kinetic typography accents` | 潮流品牌、音乐 MV、年轻化广告 |
| **D2. 伪纪录片 / 监控 / VHS 复古** | `Authentic found footage / grainy CCTV security cam / 1998 MiniDV camcorder aesthetic, timestamp overlay, harsh direct flash, natural color bleed, slight tracking distortion` | 悬疑惊悚、怀旧叙事、极强真实代入 |

---

---

## 十二、附录：拿来即用的 AI 视频提示词组装模板

### 1. 单镜头高精度模板（通用英文骨架）
```text
[Framing & Lens] + [Camera Movement] + [Subject & Concrete Blocking (Start -> Change -> End)] + [Environment & Atmospheric Pressure] + [Lighting Source, Direction & Quality] + [Color Palette] + [Audio / SFX]
```

**实战例句**：
> `35mm anamorphic medium close-up, slow dolly-in. A weary architect sits alone at a cluttered drafting table; she pauses mid-sketch, sets down her pencil, and slowly looks up as rain lashes the tall window behind her. Motivated warm brass desk lamp from frame-right carving soft shadows, cool blue-gray city glow through wet glass in background, subtle volumetric dust, muted teal-and-amber palette, fine 35mm film grain. Audio: steady rain tapping on glass, faint pencil scratch stopping abruptly.`

### 2. 多镜头转场串联模板（适配 Seedance / Kling 3.0 / Veo）
```text
Shot 1 (0–4s): [景别+运镜+动作+光影].
Transition: [精确转场术语 + 触发瞬间 + 视觉衔接方式].
Shot 2 (4–8s): [延续同一视觉锚点/色调/声音桥接 + 新场景动作与情绪反转].
Audio: [声音桥接 / J-Cut / 骤停等设计].
```

### 3. 低效词 → 高阶词速查替换表

| 别再写（AI 听不懂） | 换成这样写（AI 精准执行） |
|---|---|
| 很有电影感 (`cinematic`) | `35mm anamorphic lens, shallow depth of field, motivated practical lighting, subtle film grain` |
| 镜头很丝滑 (`smooth camera`) | `Slow gimbal glide` / `Steady dolly-in` / `Smooth 180-degree orbit shot` |
| 转场很酷 (`cool transition`) | `Graphic match cut` / `Occlusion mask wipe` / `Whip pan transition` / `Morphing transition` |
| 画面很有氛围 (`atmospheric`) | `Volumetric haze catching backlight, wet specular reflections, drifting dust motes` |
| 人物很伤心 (`very sad`) | `Shoulders collapsed, gaze fixed on the floor, trembling lower lip, slow exhale in cold air` |
| 节奏很紧张 (`tense pacing`) | `Tight handheld close-ups, rapid cross-cutting, harsh overhead flicker, rising low-frequency drone` |
