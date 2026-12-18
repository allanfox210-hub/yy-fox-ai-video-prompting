# 影视工业高阶词库（剪辑、导演调度、运镜焦段、光影色彩、编剧节奏、声音设计）

## 一、使用心法：如何让 AI 真正“听懂”高阶词？

1. **拒绝玄学词，改用物理可见词**
   - ❌ 无效词：`cinematic`（电影感）、`epic`（史诗感）、`sad`（难过）、`cool transition`（酷炫转场）。
   - ✅ 有效词：`35mm anamorphic lens, slow dolly-in, warm practical lamp from frame-left, shoulders slumped, eyes fixed on the floor`。
2. **高阶生僻词必须“术语 + 画面翻译”并用**
   - 常见词（如 `Slow push-in`、`Close-up`、`Rack focus`）模型直接认识；
   - 复杂/复合词（如 `Graphic Match Cut`、`Invisible Cut`、`Split Diopter`）建议遵循公式：
     > **`[英文专业术语] + [触发主体] + [可见的视觉变化过程] + [方向/速度/前后景关系]`**
   - 例：`Rack focus: focus smoothly shifts from the raindrops on the foreground glass to the woman's silhouette outside, foreground blurs while background turns crisp.`
3. **单镜头运动克制原则**
   - 5 秒内的单镜头，**只给 1 个主运镜**（最多叠加 1 个微弱辅助运动，如“推镜 + 轻微手持呼吸感”）。同时堆砌“推+拉+环绕+甩镜”会导致画面崩坏。
4. **声音与转场的模型适配**
   - **支持多镜头/原生音画模型**（如 Seedance 2.0/2.5、Veo 3、Kling 3.0）：可直接在提示词中写 `Cut to`、转场术语及 `SFX:` / `Audio:`。
   - **纯单镜头模型**：把转场拆成“首尾帧衔接”（如用前景遮挡物收尾），声音词仍可用于帮 AI 控制画面节奏，后期再配音。

---

---

## 二、剪辑与转场（Editing & Transitions）

> *本节收录并扩展了影视剪辑与跨时空转场的 16 个核心高阶术语（★ 标注为最常用的跨时空衔接手法）。*

| 中文术语 | 英文术语 | 核心视觉/听觉效果 | AI 提示词实战写法（示例） |
|---|---|---|---|
| **图形匹配转场** ★ | `Graphic Match Cut` | 前后两个镜头的**几何形状、线条或构图位置完全重合**，实现跨时空无缝衔接（如太阳神鸟→金沙金饰、满月→拿铁拉花） | `Graphic match cut: close-up of a glowing full moon centered in the dark sky seamlessly cuts to a round white porcelain coffee cup in the exact same screen position.` |
| **变形转场** ★ | `Morphing Transition` | 物体在连续运动中**材质与形态平滑幻化**成另一物体（如琴弦幻化成金色丝线），无需硬切 | `Seamless morphing transition: vibrating violin strings gradually transform into flowing golden silk threads, maintaining the same horizontal motion and glow.` |
| **动作匹配剪辑** ★ | `Match on Action` | 镜头在**同一个动作的中途切换**（如 A 拉弓前半段切到 B 拉弓后半段），用运动惯性掩盖剪辑点 | `Match on action: mid-swing as the ancient archer draws his bowstring, hard cut to a modern violinist pulling the bow across strings in the exact same direction and speed.` |
| **隐藏剪辑** ★ | `Invisible Cut` | 借**高速运动、180°旋转、画面变黑或前景遮挡**把剪辑点藏起来，伪装成“一镜到底” | `Invisible cut: camera rapidly whips 180 degrees around a studio pillar; as the pillar wipes across the lens, the broadcast studio seamlessly becomes a quiet classroom.` |
| **声音桥接** ★ | `Sound Bridge` | 用**同一声音（或相似音色）贯穿两个不同场景**（如江水声延续到实验室电流/水流声），平滑跨越时空 | `Sound bridge: the rushing roar of an ancient river continues seamlessly across the cut, blending into the rhythmic hum of a high-tech microchip cleanroom.` |
| **声音先入** ★ | `J-Cut` | **下个场景的声音提前 1–2 秒进入**，画面随后切入，营造期待感与叙事连贯 | `J-Cut: while still showing the mother speaking in the living room, the bustling ambience and spotlight hum of the studio fade in early, then cut to the studio stage.` |
| **声音延后** | `L-Cut` | **画面已切到新场景，上个场景的对白或环境音仍延续几秒**，强化情绪余韵 | `L-Cut: cut from the crying woman to an empty rain-streaked train window, while her faint whisper continues over the new shot for two seconds.` |
| **拉远揭示** ★ | `Pull-back Reveal` | 镜头持续后拉，**逐步暴露出意料之外的更大环境或反转信息**（如演唱会画面拉远，发现只是电视屏幕） | `Pull-back reveal: tight shot of a roaring stadium concert slowly pulls backward, revealing it is playing on a tiny dusty TV inside a dim, empty repair shop.` |
| **前景遮挡转场** | `Occlusion Mask` / `Wipe Cut` | 行人、柱子、车门等**前景物体划过镜头遮黑画面**，移开后已是新场景 | `Occlusion mask transition: a dark subway train rushes closely past the lens, filling the frame black; as it clears, the rainy street has transformed into a sunlit beach.` |
| **甩镜转场** | `Whip Pan Transition` | 摄影机极速横甩产生**强烈动态模糊**，在模糊峰值处切入下一场景 | `Whip pan transition: camera violently whips right from the ticking wall clock with heavy motion blur, landing sharply on a speeding sports car on a highway.` |
| **穿透镜转场** | `Zoom-Through` / `Match Zoom` | 镜头高速冲入**瞳孔、锁孔、车窗或隧道**，穿过黑暗进入新世界 | `Zoom-through transition: camera dives straight into the reflection inside the detective's pupil, emerging into a neon-lit flashback alley.` |
| **猛切 / 反差硬切** | `Smash Cut` | 在**极静与极闹、极亮与极暗、极慢与极快**之间突兀硬切，制造强烈喜剧或惊悚冲击 | `Smash cut: serene close-up of a candle flame flickering in total silence abruptly smash-cuts to a deafening metal forge hammering glowing steel.` |
| **跳切** | `Jump Cut` | 同一机位、同一主体**抽掉中间时间段直接硬切**，表现时间流逝、焦躁不安或快节奏剪辑 | `Rapid jump cuts on a locked-off frame: the writer sits at the same desk as coffee cups multiply and daylight shifts to harsh midnight lamp light.` |
| **交叉剪辑** | `Cross-Cutting` / `Parallel Editing` | 两条同时发生的故事线交替切入，**切频越来越快**，拉满紧迫感 | `Fast cross-cutting: alternating between a ticking bomb timer in a basement and the runner sprinting up concrete stairs, cuts getting shorter each beat.` |
| **变速 / 节奏抽帧** | `Speed Ramp` / `Bounce Speed Ramp` | 镜头内**先快放、瞬间切入超慢动作、再骤然加速**，常见于动作大片与商业广告 | `Speed ramp: camera races rapidly toward the basketball player, plunges into crisp 120fps slow motion as sweat flies at the apex of the dunk, then snaps back to normal speed.` |
| **水墨/风格化溶变** | `Ink-Wash Dissolve` / `Match Dissolve` | 画面像墨汁晕染或光线叠加一样缓慢过渡，适合国风、梦境、回忆 | `Ink-wash dissolve: black ink drops bleed across the snowy mountain ridge, morphing into the dark robes of a martial artist standing in a misty courtyard.` |

---

---

## 三、导演调度与景别构图（Directing, Blocking & Composition）

### 1. 景别与视角（Framing & Angles）

| 中文术语 | 英文术语 | 情绪与叙事功能 | AI 提示词写法要点 |
|---|---|---|---|
| **大特写 / 微距插入** | `Extreme Close-Up (ECU)` / `Macro Insert` | 放大情绪痛点或关键道具细节（瞳孔收缩、指尖颤抖、水滴滑落） | `Macro insert of a trembling finger hovering millimeters above a red launch button, shallow depth of field.` |
| **过肩镜头** | `Over-the-Shoulder (OTS)` | 建立双人对话空间关系，让观众带入其中一方视角 | `Over-the-shoulder medium shot from behind the detective's dark coat, focusing on the suspect's nervous eyes.` |
| **第一人称主观** | `POV (Point of View)` | 极强沉浸感，观众即角色本人（可加手部入画强化代入） | `First-person POV walking through a narrow foggy alley, flashlight beam trembling in the lower right frame.` |
| **荷兰角 / 倾斜构图** | `Dutch Angle` / `Canted Frame` | 地平线倾斜 15°–30°，直接传达**失衡、疯狂、危险、压抑** | `Subtle 20-degree Dutch angle looking down a sterile hospital corridor, amplifying psychological unease.` |
| **仰拍英雄视角** | `Low-Angle Hero Shot` | 赋予主体权威、压迫感或史诗气场 | `Low-angle shot looking up at the firefighter emerging from thick orange smoke, towering against the night sky.` |
| **上帝视角 / 垂直俯拍** | `Top-Down` / `God's Eye View` | 剥离情感、展示几何秩序、命运渺小感或路线全貌 | `Strict 90-degree top-down shot of a lone red umbrella weaving through a sea of black umbrellas on a wet crosswalk.` |
| **画中画 / 框式构图** | `Frame-within-a-Frame` | 利用门框、车窗、镜子框住人物，传达**被困、窥视或隔阂** | `Frame-within-a-frame: the woman sits isolated inside a dimly lit doorway, viewed from across a cluttered dark hallway.` |
| **负空间 / 大留白** | `Negative Space` | 画面 70% 以上为空旷背景，主体缩在角落，营造**孤独、渺小或悬念** | `Extreme wide shot with vast negative space: a tiny astronaut stands in the lower-left corner against an endless pale desert.` |

### 2. 场面调度（Blocking & Staging）

| 中文术语 | 英文术语 | 作用 | AI 提示词实战写法 |
|---|---|---|---|
| **前中后景纵深调度** | `Deep Staging` / `Foreground-Midground-Background` | 让单镜头更有立体电影感，而非扁平贴图 | `Layered depth: blurred rain-streaked café glass in foreground, a couple arguing at a table in midground, neon traffic glowing in background.` |
| **移焦 / 变焦聚焦** | `Rack Focus` / `Pull Focus` | 不动镜头，靠**焦点转移**把观众注意力从 A 强行拽到 B（极佳的叙事反转手法） | `Rack focus from the forgotten wedding ring sharp in the foreground to the blurred door opening in the background as a figure enters.` |
| **分焦镜头** | `Split Diopter` | 前景极近物与背景极远物**同时清晰**，制造强烈的心理张力与对峙感 | `Split diopter effect: both the assassin's hand gripping a knife in the extreme left foreground and the unaware target walking in the distant right background remain razor-sharp.` |
| **走位揭示** | `Blocking Reveal` | 摄影机不动，靠**前景人物走开或转身**露出身后的关键信息 | `Static camera: a tall bodyguard steps aside from frame center, revealing a shattered glass vault door behind him.` |

---

---

## 四、摄影机运动与镜头语言（Camera Movement & Lens）

### 1. 高阶运镜（Camera Movement）

| 中文术语 | 英文术语 | 核心视觉特征与情绪 | AI 提示词实战写法 |
|---|---|---|---|
| **慢推镜** | `Slow Dolly-in` / `Slow Push-in` | 镜头平稳前移，压缩心理距离，代表**觉察、压迫、情绪聚焦** | `Slow, steady dolly-in toward the CEO's face as her composed smile subtly cracks.` |
| **希区柯克变焦** | `Dolly Zoom` / `Vertigo Effect` | 机位后退同时焦距拉近（或反之），**主体大小不变但背景急剧拉伸/塌缩**，表现眩晕、震惊、世界崩塌 | `Hitchcock dolly zoom: the man stands frozen on a crowded bridge; his size stays constant while the background skyline stretches violently outward.` |
| **环绕运镜** | `Orbit Shot` / `360° Arc Shot` | 镜头绕主体平滑旋转，常用于**高光英雄时刻、命运转折、空间展示** | `Smooth 180-degree orbit shot circling two duelists standing face to face in falling snow, background swirling behind them.` |
| **横移跟拍** | `Lateral Tracking Shot` | 镜头与主体平行横移，展现速度感、穿行多个房间或环境变化 | `Smooth lateral tracking shot moving right alongside a cyclist weaving through golden-hour Tokyo backstreets.` |
| **胸挂主观固定机位** | `Snorricam` | 摄影机绑在演员身上正对脸部，**人脸绝对静止，背景天旋地转**，表现醉酒、恐慌、逃亡 | `Snorricam shot locked onto the runner's panicked face in the center frame while the dark forest and streetlights whip chaotically behind him.` |
| **穿越机俯冲** | `FPV Drone Dive` | 极速俯冲、贴地飞行、穿洞绕柱，带来失重与极致速度感 | `High-speed FPV drone dive plunging straight down a glass skyscraper facade, banking sharply through a narrow alley.` |
| **一镜到底** | `One-Take` / `Oner` | 连续不中断的长镜头穿越多个空间与动作，极致临场感（需明确起止点与路径） | `Continuous one-take gimbal glide following the chef from the chaotic fiery kitchen, pushing through swinging doors into the hushed candlelit dining room.` |
| **子弹时间** | `Bullet Time` | 动作近乎静止，摄影机高速环绕飞驰，定格瞬间爆发力 | `Bullet time: a shattering glass wine goblet hangs frozen mid-air with droplets suspended, as the camera sweeps rapidly 180 degrees around the explosion.` |
| **手持微晃** | `Handheld Micro-Shake` | 轻微自然的呼吸晃动，去除“CG 塑料感”，赋予纪实、紧张或亲密感 | `Subtle handheld micro-shake, documentary intimacy, natural camera breathing as she reads the letter.` |
| **绝对固定机位** | `Locked-off Frame` / `Static Tripod` | 机位纹丝不动，用冷峻克制的视角观察画面内的一切变化（常用于悬疑、高级冷幽默） | `Completely locked-off static frame: an empty subway platform stays rigid while a train roars through and vanishes.` |

### 2. 焦段与光学质感（Lens & Optics）

| 中文术语 | 英文术语 | 画面效果 | 适用场景 |
|---|---|---|---|
| **24mm 广角** | `24mm wide-angle lens` | 空间夸大、透视感强、贴近主体有压迫/沉浸感 | 狭小空间、追逐、宏大建筑、主观视角 |
| **35mm 人文焦段** | `35mm lens` | 最接近电影纪录片与自然叙事视角，兼顾人物与环境 | 绝大多数叙事剧情片、街头纪实 |
| **50mm 标准镜头** | `50mm lens` | 贴近人眼透视，克制、亲密、无畸变 | 日常对话、情感戏、产品自然展示 |
| **85mm 长焦人像** | `85mm telephoto lens` | 强烈空间压缩感、背景奶油般虚化、突出面部情绪 | 人物特写、慢动作回眸、繁华街头孤立感 |
| **变形宽银幕镜头** | `Anamorphic lens` | 2.39:1 电影感、椭圆形焦外光斑、横向蓝色/琥珀色拉丝眩光 | 科幻、赛博朋克、高端商业大片 |
| **浅景深 / 深焦** | `Shallow DOF` vs. `Deep Focus` | 浅景深：主体锐利背景虚化；深焦：前中后景全部清晰 | 聚焦单人情绪用浅景深；展示环境压迫/群像用深焦 |
| **胶片光晕与颗粒** | `Halation` / `35mm film grain` | 高光边缘泛柔和暖红光晕、细腻胶片颗粒，有效去除 AI 油腻感 | 复古胶片、王家卫风、文艺剧情片 |

---

---

## 五、光影、氛围与色彩控制（Lighting, Atmosphere & Color）

> **铁律**：不要写“光影很好看”，必须交代 **光源（Source）+ 方向（Direction）+ 质感（Quality）**。

| 中文术语 | 英文术语 | 视觉效果与情绪 | AI 提示词实战写法 |
|---|---|---|---|
| **明暗对照 / 低调布光** | `Chiaroscuro` / `Low-Key Lighting` | 大面积深沉阴影配局部强光，戏剧张力极强（黑色电影/悬疑） | `Chiaroscuro low-key lighting: half of the detective's face is carved by sharp venetian blind shadows, the rest lost in deep black.` |
| **有源实景光** | `Motivated Practical Lighting` | 光线明显来自画面里的真实光源（台灯、冰箱、手机屏、霓虹灯），极大提升真实感 | `Motivated practical lighting only: cold bluish glow from an open refrigerator illuminates his tired face in an otherwise pitch-black kitchen.` |
| **轮廓光 / 勾边光** | `Rim Light` / `Edge Light` | 从主体背后勾勒出明亮边缘，把人物从暗背景中“抠”出来 | `Strong warm amber rim light outlining the warrior's shoulders and floating dust motes against a dark indigo cave.` |
| **体积光 / 丁达尔光束** | `Volumetric Lighting` / `God Rays` | 光线穿过雾气、烟尘或雨幕形成肉眼可见的光柱，瞬间拉升空气感 | `Volumetric god rays slicing diagonally through dusty warehouse windows, illuminating swirling smoke.` |
| **逆光剪影** | `Backlit Silhouette` | 主体全暗成剪影，背景极亮，制造神秘感、仪式感或离别感 | `High-contrast backlit silhouette of a lone rider framed against a blazing crimson sunset.` |
| **底光** | `Underlighting` | 光线从下往上打（如篝火、手电筒、屏幕），天然带有诡异、紧张或秘密感 | `Harsh underlighting from a laptop screen casting upward shadows across the hacker's wide eyes.` |
| **湿润高光反射** | `Wet Reflections` / `Specular Highlights` | 雨后柏油路、汗水、金属或玻璃表面的反光，让暗景画面通透不发灰 | `Rain-slicked asphalt with crisp neon magenta and cyan wet reflections, specular highlights on dark leather.` |
| **具体色彩纪律** | `Color Palette Discipline` | 明确主色+辅色+禁用色，防止 AI 色彩脏乱 | `Fincher-inspired cold blue-gray shadows, desaturated skin tones, pale greenish fluorescent spill, crushed blacks, no warm orange tones.` |

---

---

## 六、编剧、剧本结构与叙事节奏（Screenwriting, Dramaturgy & Pacing）

> 当你写分镜脚本或生成 10–30 秒多镜头 AI 短片时，**画面再美没有戏剧结构也只是壁纸**。以下词汇用于规划脚本与提示词结构：

| 中文术语 | 英文术语 | 核心含义 | 在 AI 视频创作中的用法 |
|---|---|---|---|
| **视觉化叙事（展示而非告知）** | `Show, Don't Tell` | 不写“他很愤怒/很焦虑”，改写**物理微动作与环境反馈** | ❌ `He feels anxious.` <br> ✅ `His thumb taps rapidly against the ceramic mug; sweat beads at his temple; he glances twice at the locked door.` |
| **情绪节拍** | `Emotional Beat` | 镜头内人物状态发生**一次明确变化**的节点（如：平静 → 惊觉 → 冻结） | 每个 5 秒镜头至少包含 1 个状态变化（起态 → 终态），避免全程静止发呆。 |
| **铺垫与回收（伏笔）** | `Setup & Payoff` | 前镜头刻意展示一个细节/道具，后镜头让它发挥决定性作用 | 镜头 1 特写摇晃的红酒杯（Setup）→ 镜头 3 震动加剧酒杯坠地摔碎（Payoff）。 |
| **视觉母题** | `Visual Motif` | 贯穿全片反复出现但每次含义递进的意象（如雨滴、红线、时钟、飞鸟） | 在多镜头提示词中固定同一意象的颜色与形态，形成统一记忆点。 |
| **冷开场 / 黄金钩子** | `Cold Open` / `Visual Hook` | 前 1–3 秒不铺垫背景，直接丢出**视觉奇观、冲突中段或反常画面**留住观众 | 开篇直接从动作高潮或反常特写切入（如水滴倒流、玻璃爆裂瞬间）。 |
| **张力递进** | `Escalation` / `Rising Tension` | 景别由远及近、剪辑由慢变快、动作幅度由小变大 | 分镜节奏梯队：`Wide (3s) → Medium (2s) → Close-up (1.2s) → ECU (0.6s)`。 |
| **戏剧反讽 / 信息差** | `Dramatic Irony` | 观众看到了角色没看到的危险或真相（如身后逼近的阴影） | 用 `Deep Staging` 或 `Pull-back Reveal` 在背景暴露角色未察觉的线索。 |
| **强对比 / 并置** | `Juxtaposition` | 把两个反差极大的画面紧挨着剪在一起，无需旁白就能产生隐喻 | 奢华宴会碰杯的特写，直接硬切到寒风中冻僵的手。 |
| **高潮帧与尾帧留白** | `Peak & Final Image` | 全片必须有一个**最强记忆点（Peak）**和一个**余韵收尾画面（Final Image）** | 避免平淡结束；尾帧通常留 1–2 秒静止或极慢运镜，让情绪落地。 |

---

---

## 七、声音设计与视听联动（Sound Design & Audio-Visual Sync）

> 适用于 Veo 3、Seedance 1.5/2.5、Kling 3.0 等带音频生成模型，也用于后期剪辑分镜表。

| 中文术语 | 英文术语 | 作用 | AI 提示词写法（示例） |
|---|---|---|---|
| **画内源声** | `Diegetic Sound` | 画面内真实发生的声音（脚步、倒水、雨打铁皮、收音机声），最提真实感 | `Audio: crisp footsteps on wet gravel, distant muffled subway rumble, heavy breathing.` |
| **画外配乐 / 非源声** | `Non-Diegetic Score` | 烘托情绪的背景音乐或氛围铺底（观众听得到、角色听不到） | `Audio: tense low cello drone building slowly under the scene.` |
| **拟音细节** | `Foley` / `Micro-SFX` | 极细微的物理摩擦声（衣料沙沙、打火机咔哒、冰块碰杯），瞬间拉满质感 | `SFX: sharp metallic click of a Zippo lighter, subtle fabric rustle, soft exhale.` |
| **环境底噪** | `Room Tone` / `Ambience` | 维持空间真实感的底层持续声（冰箱嗡鸣、老空调、雨夜风声） | `Ambience: quiet late-night room tone with a faint fluorescent tube buzz.` |
| **音效爬升蓄力** | `Audio Riser` / `Swell` | 音量与频率持续拉高，把观众推向转场或反转爆发点 | `SFX: rising metallic tension swell peaking right before the smash cut.` |
| **骤停静音** | `Sudden Silence` / `Audio Drop` | 在最高潮或撞击前一帧**突然抽干所有声音**，制造窒息感与极强冲击 | `Audio: roaring crowd noise abruptly drops into total dead silence as the ball leaves his fingertips.` |
| **低频重击** | `Sub-Bass Hit` / `Impact Boom` | 配合标题出现、猛切或重物落地的低音冲击波 | `SFX: deep sub-bass impact boom synced precisely with the slam of the vault door.` |

---
