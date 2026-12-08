# 五大标准提示词骨架模板

生成提示词时，根据任务类型选用对应骨架并完整填充所有字段，切勿删减结构模块。

---

## 模板 A：连续调度导演提示词 (`DIRECTOR PROMPT`)

> **适用场景**：一镜到底、极少硬切（0–4 次）、重情绪/微表情/物理连续性/自拍 POV/微缩创意。

```text
MAGI-2 DIRECTOR PROMPT
Duration: <X>秒
Aspect ratio: <9:16 或 16:9>
Reference: @图片1＝<角色中文名1>，锁定面部五官、发型、体型与全套造型，全片严格一致，不额外描述或更换穿着（如引用三视图，加注：完全忽略参考图的三视图分栏与灰底）。
           （如有第二角色）@图片2＝<角色中文名2>，锁定面部、发型、体型与全套造型。
           以下正文一律使用中文名字指代，不再出现 @图片/@视频编号。
Audio: <环境底噪 + 精准拟音 + 是否有对白/口型同步声明 + 无旁白/无音乐/无字幕声明>
Overall style: <画质/摄影机/焦段透视 + 光影质感 + 真实物理/肌理 + 开场即在动 + 拒绝CG感声明>

GLOBAL CONTINUITY
Setting:
<具体场景陈设、空间纵深与静态背景元素>
Main subject:
<主角定位与一致性锁定>
Props:（如有关键道具）
<道具尺寸/材质/初始位置与状态转移链>
Blocking:（如有走位或双人站位）
<画左/画右/距离/朝向/移动路径>
Lighting:
<只用实际光源的色温、方向、轮廓光与漫反射，无外部补光>
Color:
60:30:10——<主色60%> / <次色30%> / <点缀色10%>

CAMERA CONTINUITY
<机位类型（如 Locked-off / Reverse tracking / Handheld selfie POV）、等效焦段、一镜到底或严格切镜时间点与转场方式>

PERFORMANCE ENGINE（剧情/微表情类）或 ACTION ENGINE（动作/创意类）
<角色名>｜目的：<...> 障碍：<...> 隐藏的恐惧：<...> 保护策略：<...>
情绪曲线 / 动作链：<阶段1> → <阶段2> → <阶段3> → <阶段4>

0.0–<t1>秒｜<节拍标题1>
<开场已在运动中。详细描写人物动作、眼神、呼吸、物理互动与道具状态>

<t1>–<t2>秒｜<节拍标题2>
<...>

（依次覆盖至总时长终点）

Performance:
① <分阶段微表情/触发→面部→目光→呼吸→结束状态，及逐字口型要求>
② <...>

Environment:
<环境动态与背景视差/光影稳定性>

Camera:
<0.0–t1秒 焦段/景别/运镜 → t1–t2秒 焦段/景别/运镜 → ...>

Constraints:
<机位/轴线/道具闭环/比例/物理因果硬性约束>

---
Negative:
<造型漂移类禁用词>
<运镜与切镜类禁用词>
<表演与物理错误类禁用词>
<画质/CG/UI/字幕类禁用词>
```

---

## 模板 B：多镜头分镜叙事提示词 (`MAGI-2` Storyboard)

> **适用场景**：4–10 镜强叙事、正反打对话、喜剧反转、综艺挑战（含画外解说）、多场景/多机位调度（默认头部写 `MAGI-2`；若需画外解说/精细动作对齐，可在 `SHOT` 的 `Action` 与 `AUDIO` 中内嵌子时间戳如 `0.0s–0.8s`）。仅当用户明确指定时才换为 `SEEDANCE 2.5`。

```text
MAGI-2 / <片名与类型>导演提示词
Duration：<X>秒
Aspect ratio：<16:9横屏 或 9:16竖屏>
Overall style：<电影/综艺/日韩剧质感、胶片/数字参数、光影色温、物理动量连贯、严禁静止发呆开场、严禁字幕水印UI>

SUBJECT / 角色与道具绑定：
@图片1 命名为【<角色A>】，面容、发型、体型、服装及配饰严格以角色卡为准，全片保持一致。
@图片2 命名为【<角色B>】...（或【纯文本角色/动物】详细外观描述）
（@只在此处声明一次，正文与负面约束严禁再出现@或图片编号，一律使用中文角色名指代）
比例与状态约束：<身高差、站距、环境风/水等持续状态>

ENVIRONMENT / 空间轴线：
<场景空间结构。严格锁定左右轴线：【角色A】始终在画左、面朝画右，【角色B】始终在画右、面朝画左。光源方向与背景元素>

AUDIO / 声音与台词位置，严格按时间：
- <0.0s–t1>：<环境音>
- <t1–t2>：【<角色名>】（语气与声线）"<台词>"
- <t3>：<关键音效/配乐切入点>

--------------------------------------------------------------------------------

SHOT 1（0.0s-<t1>）| <镜头标题>
Subject：<出镜主体与前景虚化带入>
Action：<0.0s已在运动中，精确到0.Xs的动作与反应因果>
Environment：<本镜背景、光影与前景遮挡>
Camera：<焦段 + 景别 + 机位高度/角度 + 运镜方式，如 85mm OTS Close-up, Subtle handheld breathing>
Style：<影调与质感延续>
Performance / Dialogue：<台词、逐字/逐音节 Lip-sync 要求，或无台词微表情>
Constraints：<本镜必须守住的物理、视线、口型与防穿模约束>

SHOT 2（<t1>-<t2>）| <镜头标题>
...（按此 7 要素结构展开所有镜头至片尾）

--------------------------------------------------------------------------------

NEGATIVE / 全片负面约束：
<浓缩覆盖：静止开场、字幕水印、跨镜换脸/服装漂移、越轴/视线看镜头、口型错位/听者跟读、多手多指/穿模、塑料CG皮肤>
```

---

## 模板 C：参考视频复刻与人物替换 (`@source` + `@subject` / 状态机)

> **适用场景**：上传 `@source` / `@视频1` 参考视频，替换为 `@subject` 人物角色卡，复刻舞蹈、手势舞、运镜转场或变装。

```text
@source
：原始<时长><画幅><场景类型>参考视频 - <概括原视频画面、动作、运镜与背景>。严格保留原视频的全部画面构图、焦段、手持跟拍/运镜轨迹、动作与舞蹈时序、眼神表情节奏及场景背景；仅将画面中的原人物整体替换为
@subject
，彻底移除原视频人物的面容、<原发型>、<原外套/服饰/配饰细节>，不保留任何原人物服饰与发型残留。

@subject
：<角色卡描述> - <五官、发型、耳饰、服装、鞋履材质>。仅作为人物外貌与服装材质的外观参考；完全忽略参考图的三视图分栏排版、白线边框、纯灰无影背景与平光棚拍打光，不要将其带入场景。

写实摄影质感。<画幅>。<时长>。<目标场景自然光/环境光方向与色调>。仅保留原视频音频与环境音效。

<分秒级时序复刻段落：0.0至t1秒... t1至t2秒...，写清动作、重心、发丝衣料物理与卡点表情>

【空间定锚与排他性防残留约束（如原图有冗余物品如风衣/包包/手持物）】
- 严禁出现<原图多余衣物/包包/道具，可附英文 No ...>，双手空出自由运动。
- 道具状态机（如有变装/戴镜）：<00:00–00:t1 状态A → 背身遮挡/卡点瞬间 → 状态B>。

【环境重打光与融合】
全画面按 @source 的真实环境光对 @subject 彻底重打光：<主光方向、边缘光、服装高光/亮片折射、暗部漫反射、手部/肢体接触阴影、近景景深虚化与动态模糊>，彻底消除棚拍灰底反光与抠图白边。全程锁死 @subject 面部与造型一致，手部结构自然无多指穿模，原视频背景、运镜与剪辑节奏 100% 不变。

仅保留原视频音频与环境音效：<音乐节拍/人声倒数/环境底噪，动作精准踩在节拍点上，无多余旁白与字幕>。
```

---

## 模板 C-2：多角色参考视频复刻 + 对白替换体 (`{image1..N}` + `{video1}` + `{script}`)

> **适用场景**：上传 `{video1}` 作为动作、微表情、道具交互、运镜、硬切与场景参考，结合 1–N 张角色卡（`{image1}`、`{image2}`…）替换角色身份，同时**忽略原视频对白**、注入 `{script}` 生成单人或双人原创人声（如街采、双人互动、手持 iPhone 伪纪实）。

```text
Create a hyper-realistic <duration>-second <vertical 9:16 / horizontal 16:9> <handheld iPhone / camera style> <scene type, e.g., street interview> featuring <Role A> from {image1} and <Role B> from {image2}.

Use {video1} as the strict visual reference for movements, facial expressions, <prop handling, e.g., microphone handling>, camera angles, framing, editing, background and overall aesthetic.

CHARACTER IDENTITY:
Strictly preserve <both / all> characters’ exact facial features, hairstyles, skin tones, body proportions and outfits from their respective character sheets (if using 3-panel character sheets, completely ignore panel dividers, white borders, flat 18% gray backgrounds and flat studio lighting).
<Role A wears exact outfit description from {image1}, including footwear.> <Role B wears exact outfit description from {image2}, including footwear.>
Never modify their outfits. Preserve <shared/scene props from {video1}, e.g., the microphone and black handbag> as scene props.

SCENE & BACKGROUND:
Recreate the exact <urban / indoor> environment from {video1}, including <concrete sidewalk, storefronts, architectural textures, reflections, practical/natural daylight, background activity and spatial continuity>.
Re-light {image1} and {image2} using {video1}’s natural/practical environment lighting, shadows and reflections.

PERFORMANCE:
<Role A energy & micro-expressions: e.g., authentic Gen Z energy, spontaneous eyebrow movements, natural blinking, head tilts, brief glances toward the camera, expressive free-hand gestures.>
<Role B energy & micro-expressions: e.g., relaxed, friendly and slightly amused stranger reaction.>
Precisely reproduce <prop choreography from {video1}, e.g., microphone finger placement, wrist rotations, elbow movements and arm extensions: kept near mouth while speaking, extended toward the other speaker during their answer, naturally retracted afterward>.

CAMERA & EDITING:
00:00–00:<t1> — <Recreate shot 1 framing, movement rhythm, gestures and expressions.>
00:<t1>–00:<t2> — <Reproduce abrupt hard cut to shot 2; speaker asks/acts and extends prop toward listener.>
00:<t2>–00:<t3> — <Listener responds naturally while first speaker listens without mouthing along; camera movement matches reference.>
00:<t3>–00:<duration> — <Final beat: retract prop, glance/react toward camera.>
Use authentic <handheld iPhone footage, vertical 9:16, natural camera shake, realistic skin texture, visible pores, natural shadows, smartphone compression and subtle motion blur>.

EXACT SCRIPT:
“{script}”

VOICE & DELIVERY:
Generate <two original, realistic voices: e.g., a casual, expressive young female voice and a deep, slightly textured male voice>.
<Both characters / Speaker> must sound conversational and spontaneous, not scripted or promotional.
Synchronize facial expressions, gestures and <prop positioning / microphone positioning> with each speaker’s dialogue. Preserve natural <street ambience, distant traffic, footsteps and realistic microphone audio>.

STRICT REQUIREMENTS:
* Exactly <duration> seconds.
* Preserve <both / all> character sheet identities and outfits.
* Match the reference’s movements, <prop choreography> and hard cuts.
* Speak only the provided script, word for word.
* Ignore the original dialogue.
* Start speaking immediately.
* Accurate lip sync and speaker separation.
* No invented, repeated or skipped words.
* No subtitles, captions or text overlays.
* No additional cuts, transitions or B-roll.
* No background music.
* No beauty filters or artificial stabilization.
* No identity drift or distorted hands.
```

---

## 模板 D：纯文生视频结构化 Schema (`# global_caption`)

> **适用场景**：无参考图纯文生视频、多实体/多道具/高工业质感短片（30s 左右，8–10 镜），需要严格的实体 ID 与声效 ID 映射。

```text
# global_caption
core_caption:<一句话概括全片时长、镜头数、核心事件与情绪弧线>
format_and_structure:<时长，画幅，真实时间运动，切镜时间点列表>
narrative_and_emotional_design:<情绪推进与视听驱动力>
visual_design:<胶片/器材画质、色彩对比、主光演变、焦段序列、天气/粒子>
audio_design:<环境音、拟音、配乐/对白规则>
continuity_requirements:<用 | 分隔每个实体/场景的全片锁定特征>

# reference_bank
## reference_bank1
reference_identifier:ref_<id>
reference_type:<character | object | setting>
label:<中文短名>
role:<在片中的功能定位>
description:<固定全称>
appearance_or_design:<详尽外貌/材质/初始状态>

# shot_timeline
## shot_timeline1
shot_identifier:shot_01_<slug>
time_range_seconds:0.0 | <t1>
scene_reference_identifier:ref_<setting_id>
shot_caption:<镜头核心叙事画面>
camera_lighting_and_composition:<视角 + 焦段景深 + 运镜 + 光影 + 构图>
motion_and_physical_logic:<精确到 0.Xs 的物理动作与因果逻辑>
reference_identifiers:ref_<id1> | ref_<id2>
audio_event_identifiers:audio_<id1> | audio_<id2>

# audio_event_timeline
## audio_event_timeline1
audio_event_identifier:audio_<id>
event_type:<ambient | sound effect | foley | dialogue>
time_range_seconds:<t_start> | <t_end>
source_reference_identifier:ref_<id>
audio_caption:<声音质感描述>
synchronization_note:<与对应镜头的毫秒级同步说明>

generation_requirements:<纯文生视频 | 切镜次数与时间点 | 对白与配乐 | 风格 | 画面可见文字数量 | 禁忌项>
```

---

## 模板 E：左右分屏角色展示体

> **适用场景**：6–10 秒角色卡动态展示，左幅连续口型说话、右幅全身 360° 转身 + 服饰细节硬切。

核心模块：`【生成目标】` → `【参考素材职责】`（明确左/中/右三格分工，声明左格无头仅为展示方式）→ `【分屏构图】` → `【人物状态】` → `【事件脚本】`（分秒写清左幅/右幅各自动作）→ `【声音】`（精确断句与停顿）→ `【保持一致】`。

---

## 模板 F：UGC 口播自拍 / 无参考视频街采对话体 (`MAGI-2` / `Wan 3.0 Prime`)

> **适用场景**：13–15 秒竖屏单人固定机位口播、Instagram Reel / 抖音博主分享，或**无 `{video1}` 仅靠 `{image1}`（+ `{image2}`）**的双人街头采访/UGC 对话（有完整台词 `{script}` 且追求“不完美手机实拍真实感”）。

```text
Create a hyper-realistic <13-15>-second vertical iPhone video featuring the person from {image1} (or @图片1＝<角色中文名>)<and optional {image2}＝Role B for street interview / duet>.

Use {image1} <and {image2}> as the exclusive character identity reference(s). Strictly preserve facial features, hairstyles, skin tone, outfits, and physical characteristics throughout the entire video (if using 3-panel character sheets, completely ignore panel dividers, white borders, flat 18% gray background, and flat studio lighting).

SCENE & BACKGROUND:
<单人：坐姿/站姿、日常穿着与室内实际光源；双人街采：城市街道/便利店橱窗/自然日光 + 显式空间轴线（如 Interviewer stays on frame-left facing right; Interviewee stays on frame-right facing left）>
<核心真实感道具与归属：如单人手捏白色有线耳机麦贴近嘴边；或双人街采右手持黑色手持麦、左肩背黑色单肩包>

PERFORMANCE:
<自然分享/街采能量：频繁微挑眉、自然眨眼、眼神微亮、自发浅笑、轻歪头/点头、以及偶尔视线短暂移开镜头 (occasional glances away from the camera)>
<单人：空余手随语义做自然手势；双人街采：麦克风状态机（说话者贴近嘴边 → 提问后伸臂递向对方 → 听者闭嘴倾听不抢口型 → 结束收回）>

CAMERA & LIGHTING (or CAMERA & EDITING if street interview):
Authentic iPhone <front-camera / handheld operator> recording, vertical 9:16, <medium-wide framing / natural handheld shake>.
<单人固定机位：Position the camera slightly below eye level, with generous negative space above the head.>
<双人街采可选 1–2 次硬切时间轴：00:00–00:t1 handheld walking shot → 00:t1–00:t2 abrupt hard cut to wide two-person shot → 00:t2–end slow push-in & reaction.>
Use <warm indoor practical lighting / natural street daylight>, realistic skin texture, visible pores, natural shadows, <subtle low-light noise>, smartphone compression, and realistic motion blur.

EXACT SCRIPT:
“{script}”

VOICE & DELIVERY:
Generate <a realistic voice / two distinct original realistic voices (e.g., casual young female voice and deep textured male voice)> with natural conversational pacing, dynamic intonation, subtle breaths, and spontaneous pitch variations. Synchronize facial expressions, eyebrow movements, hand gestures, <microphone positioning>, and emotional intensity with each speaker’s lines. <Preserve natural street ambience when outdoors.>

STRICT REQUIREMENTS:
Exactly <13-15> seconds. Speak only the provided script, word for word. Start speaking immediately. Accurate lip sync <and speaker separation>.
No invented, repeated, or skipped words. No on-screen text, subtitles, or captions. <Single-person: No cuts, transitions, graphics, or B-roll. / Street interview: No additional cuts beyond the specified timeline.> No background music. No beauty filters or artificial skin smoothing. No identity drift or distorted hands. No exaggerated acting.
Prioritize natural expressiveness, spontaneous gestures, realistic facial movements, and imperfect smartphone recording quality.
```

---

## 模板 G：时尚 OOTD / 平面 UI 交互卡点变装体 (`MAGI-2`)

> **适用场景**：10–25 秒时尚 Lookbook、虚拟试衣、潘通色卡 / 登机牌相框 / 试衣镜 / 手机 UI 鼠标指针交互、强鼓点卡点变装大片（真人实拍立体感 × 平面设计视觉层）。
> **换装数量与文字控装**：默认按 **8 套**高反差快节奏变装设计（除非用户明确只要 2–4 套）；用 `@图片1` 锁定基准身份（可选 `@图片2` 锚定收尾高定造型），其余造型通过高对比色彩、材质与剪裁文字描述精确控制，按 `120–135 BPM` 每拍零帧硬切（若平台单段时长受限，则拆成多段各 4 套接力生成后拼接）。
> **能力边界提示**：本仓库主打“单段一镜到底 AI 直出”，模板 G 仅作为 AI 直出简化版（约还原 60%–70%）。如需 100% 还原高清矢量 UI/印刷文字与 3DGS 空间穿梭，请在输出时主动提示用户采用“AI 多段白底素材 + 3DGS + AE 后期合成 + 鼓点精剪”（当前 Skill 暂未覆盖后期工程流）。

```text
MAGI-2 / 时尚平面交互卡点变装导演提示词
Duration：<12–24>秒
Aspect ratio：<9:16竖屏 或 2:3>
Overall style：高定时尚平面设计与真人实拍混搭质感（Editorial Fashion Lookbook × Graphic Design），50mm 标准定焦镜头，真实皮肤毛孔与织物纹理，180°快门运动模糊。60:30:10 色彩配比：60% <纯白无影棚底 / 极简室内底> / 30% <高饱和度彩色穿搭与对应平面道具> / 10% <黑色印刷字体与鞋底接触阴影>。严禁人物变成 2D 纸片或 CG 塑料人，保持真人物理立体感与平面设计层的强烈材质反差。

SUBJECT / 角色与变装资产绑定：
@图片1＝【<主角名>】（基准身份与初始造型，脚下有真实接触阴影）。
@图片2＝【造型B】（第二套完整 OOTD 描述）。
@图片3＝【造型C】（第三套完整 OOTD 描述）。
（@图片编号仅在此处声明一次，正文与负面约束一律使用中文名指代。）

ENVIRONMENT / 平面交互设计层：
<纯白无缝摄影棚背景 (#FFFFFF) 或实景底；明确声明悬浮/包裹人物的平面交互元素，如：超大实体潘通色卡、登机牌边框、双面试衣镜与艺术画框、手绘白色涂鸦箭头、或手机聊天界面与像素鼠标指针>

AUDIO / 鼓点、人声采样与拟音（严格按时间）：
- 0.0s–<t1>：<前奏 + 极简英文采样或环境音>
- <t1>：<重低音鼓点落点 + 换装触发音效（响指声 / 快门咔嚓声 / 纸张抽拉声 / 鼠标点击声）>
- <t1>–<总时长>：<95–115 BPM 强节奏鼓点贯穿，每次换装硬切 0 帧咬合重拍>

--------------------------------------------------------------------------------

SHOT 1（0.0s-<t1>）| 基准开场与平面载体入画
...（7要素展开：0.0s 已在律动/步行中，建立人物立体感与平面道具空间关系）

SHOT 2（<t1>-<t2>）| 鼓点卡点·触发变装（造型B）
...（7要素展开：明确写出换装触发器——打响指 / 360°背身自转 / 镜面踏步 / 色卡扫过 / 鼠标点击，同步切换平面设计层文字或配色）

SHOT 3..N（依次覆盖至总时长终点，结尾可定格为杂志海报排版或相机取景框）

--------------------------------------------------------------------------------

NEGATIVE / 全片负面约束：
静止发呆开场，换装缓慢渐变叠化，人物纸片化，人物变成2D平面贴图，脚底悬浮无阴影，改变主角面部五官或发型，多手多指，手部穿模，转身时头身错位，背景灰暗脏污，水印，多余路人，动漫渲染，塑料CG皮肤。平面设计层的色卡、登机牌和界面文字不要写成字幕禁令。
```

---

## 模板 H：伪纪录片 / CCTV 监控 / 执法记录仪 (`Found Footage & Bodycam`)

> **适用场景**：10–25 秒悬疑、惊悚、纪实突发事件或行车记录仪视角，追求“非电影感”的极端真实与临场压迫感。

```text
MAGI-2 / <监控/执法记录仪/行车记录仪>纪实提示词
Duration：<10–25>秒
Aspect ratio：<16:9 或 4:3监控比例>
Reference:（如有）@图片1＝<角色中文名>，锁定五官与服装，完全忽略角色卡灰底与平光；以下正文一律用中文名。
Overall style：<固定墙角广角监控 CCTV / 胸前执法记录仪 Bodycam / 车载行车记录仪 Dashcam>，强鱼眼边缘畸变，CMOS 果冻效应，低照度彩色噪点（或红外夜视单色绿/黑白颗粒），自动曝光呼吸（Auto-exposure hunting），低码率压缩块感。严禁电影级浅景深、完美布光或斯坦尼康平滑运镜。

CAMERA & OPTICS:
- 机位：<固定高角度墙角俯拍（Locked-off wall-mounted） / 胸口高度随呼吸与奔跑剧烈晃动 / 挡风玻璃固定视角>
- 光学缺陷：<镜头玻璃微尘/雨滴/炫光，突发强光导致过曝白屏 0.3s 后自动压暗恢复>
- 构图与OSD：<仅在画面边角保留极简时间戳与REC红点占位（或按需声明无任何UI文字）>

AUDIO:
<低保真机内单声道麦克风底噪（风噪/衣物摩擦声/对讲机电流吱嘎声/环境回声），严禁配乐或电影感立体声>

TIMELINE（0.0s–<总时长>）:
0.0–<t1>秒｜<日常或异常前兆，开场人物已在走动或动作中>
<t1>–<t2>秒｜<突发触发点：声响/强光/视线骤转/自动对焦拉风箱失焦再合焦>
<t2>–<总时长>｜<剧烈反应/遮挡镜头/信号微抖定格>

NEGATIVE:
电影级大光圈虚化，斯坦尼康平滑运镜，三点式影棚布光，好莱坞调色，完美无噪点画质，塑料CG皮肤，静止开场。人物走近并看向镜头时，不要写「禁止看镜头」。
```

---

## 模板 I：风格化材质 / 定格动画 / 2D×实拍混搭 (`Stylized & Hybrid Animation`)

> **适用场景**：定格黏土/羊毛毡微缩动画、韦斯·安德森式微缩模型、或 2D 手绘赛璐珞角色与实拍真人同框交互（本模板**覆盖**第 1 组通用写实词库中的“禁动漫渲染/禁塑料”限制）。

```text
MAGI-2 / <定格黏土 / 羊毛毡 / 2D×实拍混搭>导演提示词
Duration：<10–20>秒
Aspect ratio：<16:9 或 9:16>
Reference:（如有）@图片1＝<真人或2D角色中文名>，@图片2＝<搭档角色中文名>；以下正文一律用中文名。
Style & Material Engine:
- 模式一（定格微缩）：真实手工黏土/羊毛毡/木偶材质，表面可见微弱手工指纹微颤（subtle fingerprint boil），12fps 拍二格抽帧节奏（animated on twos），微缩移轴浅景深（tilt-shift miniature depth），全实景微缩道具与实际微型钨丝灯泡光源。
- 模式二（2D×实拍混搭）：实拍 35mm 真实场景与真人演员，搭配 2D 传统手绘赛璐珞角色同框；2D 角色必须受场景内同一实际光源（色温/方向）影响，在地面与桌面投下真实接触阴影，并产生环境色溢（color spill）。
Color: 60:30:10——<主色60%> / <次色30%> / <点缀色10%>

BLOCKING & INTERACTION:
<锁定实拍与动画角色（或微缩角色）的左右站位、身高比例与视线精准对齐（Eye-line match），物理碰撞遵循“先接触后形变/受力”>

TIMELINE（0.0s–<总时长>）:
0.0–<t1>秒｜<开场即在运动中，建立材质触感与光影统一>
<t1>–<t2>秒｜<核心交互动作：真人递物给2D角色 / 黏土物理挤压形变与回弹>
<t2>–<总时长>｜<情绪或动作收尾，保持帧率与材质一致>

AUDIO:
<与材质强绑定的拟音（黏土捏合摩擦声 / 纸张沙沙声 / 卡通弹性拟音与实拍环境音融合）>

NEGATIVE:
果冻融化变形，2D 贴纸悬浮无接触阴影，实拍与动画光影割裂，视线穿帮，廉价粗制网游3D渲染，字幕，水印。只有模式一加「AI 强制 60fps 丝滑插帧」。模式二的实拍保持常速，不写 12fps。
```

---

## 模板 J：商业高速摄影 / 微距 ASMR / 超现实穿梭 (`MOCO × 1000fps / ASMR / Match-Move`)

> **适用场景**：高端产品广告（饮品/美妆/腕表/汽车）、ASMR 极致微观物理声景、或“穿孔穿梭/重力反转”等超现实一镜到底奇观。

```text
MAGI-2 / <商业高速微距 / ASMR声景 / 超现实穿梭>导演提示词
Duration：<10–20>秒
Aspect ratio：<9:16 或 16:9>
Overall style: 商业 TVC 顶级实拍质感，Phantom 高速摄影机与探针微距镜头（Laowa Probe Macro / 100mm Macro）或 MOCO 机械臂精准轨迹。极致的物理材质细节（液体表面张力、金属拉丝反光、晶体折射、织物纤维），60:30:10 商业配色，只用高反差硬光与轮廓光。严禁廉价 CG 粒子或塑料感。

TIME & CAMERA ENGINE:
- 时间曲线：<只写这场需要的变速。倒液体、产品落位不必穿孔。用户要穿梭时才写 Match-move through cup/keyhole/mirror>
- 物理状态：<流体动量、重力方向、破碎/融化/重组因果链。重力反转只在用户要反重力时写>

AUDIO & ASMR ENGINE:
<ASMR 才关闭背景音乐，只留微观拟音。饮品、美妆、腕表、汽车广告保留配乐，并另写亚毫米级拟音（气泡、倾倒、金属、织物）与画面毫秒对齐>

TIMELINE（0.0s–<总时长>）:
0.0–<t1>秒｜<起手微距运动 + 触发物理事件（落水/切开/穿梭接近）>
<t1>–<t2>秒｜<时间膨胀高潮 / 穿孔进入新空间 / 液体表面张力定格瞬间>
<t2>–<总时长>｜<变速回常速 + 产品/主体稳稳落位，光影高光收束>

NEGATIVE:
液体穿模，果冻状粘连，穿孔转场硬切撕裂，廉价CG光晕贴图，塑料反光，字幕，水印，多余手部穿帮。重力反转的片子不要写「无重力失真飘浮」。
```

---

## 模板 K：跨片段连续性账本与半直出后期规划 (`Continuity Ledger & Post-Prep`)

> **适用场景**：
> 1. 拍超长多段串联短片/微电影（常规模型 >30s，HappyWan >45s）：为上一镜生成“结束状态快照”，为下一镜生成“继承状态机”。
> 2. 模板 G 的商用后期工程衔接：为需要 100% 还原矢量 UI/印刷文字/3DGS 穿梭的大片，规划白底拆镜、BPM 节拍表与构图安全区。
> 3. 跨题材多段长片 / 模型发布片 / 预告片总装：总时长远超单次生成上限，各段题材与画风可以跳变（古装战争 → 现代都市 → 卡通奇幻），段与段之间不靠末帧接首帧，而靠**贯穿线 + 同一套角色参考池**维持整体感；标题、UI、字幕、配乐交给后期。拆解案例见 [HappyWan 发布片拆解](../../../prompts/workflow-notes/02-happywan-launch-film-breakdown.md)。

代码块里只留空位。站位、湿衣服、杯子、眼镜、BPM、焦段都填这场戏里已经发生的状态，不沿用任何示例物品。

```text
=== 模式一：多段串联连续性账本（Clip N → Clip N+1 接力）===
【Clip N 结束状态快照（Last-Frame State Snapshot）】
- 人物最终站位与朝向：<画左或画右、身体朝向、手中仍持有的道具>
- 服饰与道具损耗状态：<这一镜结束时衣服、头发、配饰的实际状态>
- 光影与色温锚点：<这一镜的主光方向与色温>
- 情绪余温：<这一镜结束时的表情与呼吸>

【Clip N+1 衔接起手式（严格继承上述状态，禁止重置回初始状态）】
- 0.0s 首帧动作：从 Clip N 结束动作的惯性延续切入，不重新站好，不把已经改变的衣服和道具恢复成开场。
- 继承约束：<逐项重复上一镜结束时的站位、道具、衣物状态与主光方向>

=== 模式二：模板 G 商用半直出后期规划（AI 素材 + AE/剪映合成）===
1. 构图安全区（Safe Zone）：人物站位偏左或偏右 1/3，留出约 40% 纯色负空间，给后期叠加矢量文字或界面。提示词里不让 AI 自己生成小字。
2. 拆镜清单（白底动态素材）：按造型分段，每段写时长、动作、底色和脚底接触阴影。各段机位与焦段相同。
3. 鼓点节拍表（BPM Beat Sheet）：按用户要的 BPM 列出每次硬切落在哪一拍。

=== 模式三：多段长片 / 发布片总装规划（Multi-Segment Assembly Plan）===
【全片规格】总时长 <如 2–3 分钟> / 画幅 <如 16:9> / 单段上限 <所选模型的单次生成上限> / 段数 <N>

【贯穿线（Spine）】<一句话写清用什么把各段串起来：一个反复切回的旁观者或“召唤者”视角 / 同一主角穿越多个世界 / 一件跨段传递的道具>。贯穿线镜头单独成段，或作为短切回镜插在段与段之间。功能宣传片 / 卖点合集可填“无，按卖点平铺”：一段只证明一个卖点，段间用字卡或黑场衔接，下方角色参考池按段独立填写。

【全片角色参考池（Cast Bank）】每个跨段复用角色一行，每段生成都传同一套参考图：
- <中文名>｜参考图 <编号>｜不可变特征 <脸、发型、标志服饰或配色、体型>｜出场段 <段号列表>
- ……
（同一角色跨段只锁外观，不继承站位与姿态；若两段需要连续动作，那两段之间改用模式一做状态接力。）

【段落清单（Segment List）】每段一行，一段只讲一件事：
- 段 <n>｜<时长>｜<题材 / 画风>｜出场 <角色>｜入口 <承接方式：贯穿线切回 / 声音先入 / 动作匹配剪辑 / 黑场>｜出口 <末镜留给后期的接口：干净结束帧 / 留出负空间给字卡>｜生成模板 <A / B / I / J / L>
- ……

【后期层清单（Post Layer，各段提示词内一律禁止生成）】
- 标题字卡与卖点文案：<出现时间点与内容>
- UI 叠加（编辑框、鼠标、时间轴、素材面板）：<段号与时间点>
- 字幕（含多语种双行）：<段号>
- 统一配乐与混音：<全片音乐结构、哪些段保留段内对白与拟音>
- 转场：<黑场 / 遮罩圆 / 闪白的位置>
- 风格闪切蒙太奇：<同一构图按几种风格各生成一次，后期对齐后 0.1–0.2s 快切>
- 片尾：<logo 卡与上线信息>

【每段提示词的统一收尾约束】无字幕、无标题文字、无 UI 与水印；<段内音频策略：保留对白、环境音与拟音，不生成配乐 / 段内直出配乐>；<全片统一色彩与质感基线，题材跳变的段落在此注明例外>。
```

### 实操脚手架：`magi-2` 5s 多段接力与 `ffmpeg` 无损拼接
1. **抽取末帧**：`ffmpeg -y -sseof -0.1 -i clipN.mp4 -frames:v 1 -q:v 2 clipN_last.png`
2. **上传并提交接力段**：三步上传末帧拿 `asset_id` 后，`magi-2` 的 `images` **不可混传 `first_frame` 与 `reference`**（会报 `400 invalid_request`）；接力段单传 `[{"asset_id": "<clipN_last_id>", "role": "first_frame"}]` 即可锁住角色与当下穿搭。
3. **无损拼接**：同参数片段写入 `concat_list.txt`（每行 `file 'clipN.mp4'`），执行 `ffmpeg -y -f concat -safe 0 -i concat_list.txt -c copy final.mp4`。

---

## 模板 L：HappyWan 长片与多资产拼装体 (`HappyWan`, 仅指定时启用)

> **适用场景**：仅在用户明确指定使用 **HappyWan** 时启用。适合 `2–45s` 单条完整广告片、一集短剧、高密度硬切动作/灾难/科幻机甲怪兽大片、多资产空间拼装（主体/载具四视图 + 多张街景拼成同一街区）、21:9 电影宽幅、多语种/方言口播及全声场（对白+音效+音乐）一体直出。
>
> **硬规格与避坑红线**：
> - **时长与画幅**：`2–45s`；支持 `480P / 720P / 1080P`；画幅 `16:9 / 9:16 / 1:1 / 4:3 / 3:4 / 21:9`。
> - **参考素材池**：最多 `50` 张图片、`10` 段视频、`10` 段音频，合计最多 `70` 个；参考视频、参考音频各自总时长不超过 `45s`。
> - **首尾帧互斥红线**：若使用开场画面（首帧）、结束画面（尾帧）或首尾双帧，**不可再添加任何参考素材**。
> - **引用与减负纪律**：参考图用 `@image1..N`（视频/音频用 `@video1..N` / `@audio1..N`），同样遵循“首段单次锁定、正文用自然名称指代”；**不套用 MAGI-2 的长篇 `Negative:` 词库**，改为尾段 3–5 句正向一致性 + 声场动态 + 极简禁项。若传入参考 BGM/音色音频，正文不得与其冲突（如传了参考 BGM 就不要写“无音乐”）。涉及巨物破坏或动作打斗时，直接叠加 [anti-patterns-and-constraints.md](anti-patterns-and-constraints.md) 第 11 组技法插件。

按控制颗粒度三选一（默认优先**模式一**）；有白模 / 灰模预演视频时，在所选模式的资产声明段叠加文末的**预演视频插件**：

```text
=== 模式一：高精控 30–45s 紧凑时间轴 + 多资产拼装（主力） ===
生成一条完整的 <时长，如 45 秒><画幅，如横屏 16:9 / 21:9><题材>。
@image1 锁定<主体/人物/载具四视图的核心外观与结构特征，明确四视图/三视图对应同一对象>。
@image2 锁定<场景 A 的地标、建筑与光线特征>。
@image3 锁定<场景 B 的地标、道具与空间位置>。<说明多张场景图如何连成同一空间/街区与动线方向>。（如有参考音频，补充：@audio1 锁定<角色音色/配乐/特定音效>。）
按以下 00–<总时长> 秒时间轴硬切，<说明整体剪辑节奏，如：高潮段加密切点至 1.1–1.2s>。

00.0–02.5s｜<开场即在动：机位、前景遮挡、主体切入与初始声响>。
02.5–05.5s｜<运动轨迹、空间转换与景别推进>。
...
<中间可插入高潮交互 / 局部变速：如“撞击触发子弹时间，悬空物体近乎静止，镜头仍高速环绕穿行；恢复实速瞬间带出物理结果”>
...
<状态继承节点：明确保留前文产生的损伤/变化，如“撞击留下的轻微擦痕/水渍/道具变化继续保留”>
...
<末段加密切点与冲刺收尾：1.1–1.2s 高频硬切推高速度感与情绪，末镜硬切结束>。

全片保持同一<主体>、同一<空间/街区>和同一方向的自然光线。<说明画面质感/速度感/节奏来源>。声音<列出具体环境音、拟音、对白语种/方言与音乐进出点；若有子弹时间，写清压低与恢复全速声场的瞬间>。<极简边界约束，如：无音乐、无字幕 / 仅特技无碰撞>。
```

```text
=== 模式二：经典电影分镜体（纯文生 / 强时代胶片感 / 对白短剧） ===
<总风格与摄影质感：年代、胶片/机身、画幅比例（如 2.39:1）、色彩基调、实拍/机位风格与极简边界声明（如 practical stunt only, no crashes）>

Shot 1: <环境建立、人物出场与自然对白（注明语种/方言与语气，无需逐音节拆口型）>。

Shot 2: <核心动作机位（如车头硬装/长焦压缩）、物理细节与纯现场音效（注明 no music）>。

Shot 3: <中段推进、空间纵深与环境交互事件>。

Shot 4: <反转或落点、人物收尾微动作，以及配乐切入点（如音乐类型与进入瞬间）>。
```

```text
=== 模式三：极简高概念体（仅用户明确要求“极简/让模型自由调度大场面”时使用） ===
<总时长 + 题材类型>：<一句话写清核心奇观规模、硬切总数/节奏、2–3 个标志性视觉冲击节点，以及结尾声画骤停与情绪/对白反转>。
```

```text
=== 模式四：商业解说反转体（75/25 动作自然转场 + 声画解耦，适合楼盘/空间/品牌账号日更） ===
生成一条完整的 <30 秒 / 15 秒> 横屏 16:9 实拍电影感商业反转短片（35mm anamorphic lens, natural practical lighting, real skin texture and contact shadows，完全拒绝 3D 动画感与发光魔幻特效）。
@image1 锁定<主角三格角色卡的外观、发型与穿搭，完全忽略三视图分栏、白线边框、18% 灰底与平光棚拍打光，按实景重新打光>。
@image2 锁定<前戏冲突场景/对手或道具，提示词动作必须严格顺应参考图初始状态，如门已虚掩则顺势推开，绝不出现掏钥匙开虚掩门的矛盾动作>。
@image3 锁定<最终露出的目标商业空间，如 270° 落日江景大平层 / 门店 / 展厅>。

【前戏冲突 00.0–21.5s（占总时长 75%，零商业露出）】
00.0–04.0s｜<开场即在动：强悬疑或强动作冲突建立，手持实拍微晃，仅出环境底噪与动作拟音，不生成解说旁白>。
04.0–18.5s｜<高密度实拍镜头推进冲突至高点，纯现场音效，绝口不提产品/品牌>。
18.5–21.5s｜<动机转场触发：主角推开透出暖光的门 / 冲进隧道强光 / 滑倒掉进洞口，借物理动作与光线变化自然衔接>。

【商业空间落点 21.5–30.0s（占总时长 25%，零硬广 CTA）】
21.5–25.0s｜<顺着转场动作无缝落进 @image3 目标商业空间，镜头由近景平滑拉远或环绕，自然带出空间光线与格局>。
25.0–29.0s｜<主角在实景光线下放松回眸，面向镜头自然说出 1 句简短中文/方言口播（Lip-sync），语气松弛不念广告稿>。
29.0–30.0s｜<画面留白 1 秒自然截断，不叠加二维码、电话号码或任何硬广贴片>。

全片保持同一主角面容与真实电影胶片颗粒质感。前 21.5 秒仅输出干净的现场环境音与动作音效（预留人声频段给后期 Seed Audio 1.5 独立配电影解说旁白，方便改词不重烧视频积分），21.5 秒后切为安静空间底噪与清晰人声口播。日常验证与信息流日更优先用 480p 出片，抽中满意运镜后再按需超分至 1080p；能用纯图参考解决时不挂参考视频以避免按秒叠加计费。
```

**预演视频插件（白模 / 灰模 → 成片）**：适合打斗、追车、复杂群戏这类走位难靠文字锁死的戏。先用 3D 白模人偶或灰模载具做出走位、机位与运动轨迹，作为 `@video1` 传入；人物与物体外观仍由 `@image1..N` 锁定。HappyWan 官方宣传片展示过这两种用法（拆解见 [03-happywan-higgsfield-feature-reel-breakdown.md](../../../prompts/workflow-notes/03-happywan-higgsfield-feature-reel-breakdown.md)），但官方未公开参考视频的控制强度，以下是推荐写法，不是接口承诺。

```text
@video1 是预演：只沿用其中的<人物走位 / 载具运动轨迹>、<机位与运镜路径>和<硬切时间点>。完全忽略预演里的白模人偶 / 灰模材质、纯色地面、平光与无阴影渲染，不保留任何人偶关节、网格线或低多边形边缘。
@image1 锁定<角色 A 的脸、发型、服饰>，对应预演里的<颜色或编号标识的人偶 A>；@image2 锁定<角色 B 或载具外观>，对应预演里的<人偶 B / 灰模车>。
按<目标场景的实际光源与时间>重新打光：<光线如何落在皮肤、衣料、车漆上，以及与地面的接触阴影>。
<多机位时逐个写清：Cam 1 <景别与位置>、Cam 3 <景别与位置>……各机位在预演的哪一秒切入>。
```

红线：预演视频计入参考素材池（参考视频合计不超过 `45s`），并同样触发首尾帧互斥红线；预演人偶与参考图必须一一对应，多出来的人偶要写明删除或替换成谁。

---

> **OpenDesign Cloud API (`magi-2` & `GPT Image`) 完整接口速查**：见 [opendesign-api.md](opendesign-api.md)。
