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

## 模板 B：多镜头分镜叙事提示词 (`MAGI-2` / `SEEDANCE 2.5` Storyboard)

> **适用场景**：4–10 镜强叙事、正反打对话、喜剧反转、综艺挑战、多场景/多机位调度（默认头部写 `MAGI-2`，高难度复杂物理/多语种对白可按需换为 `SEEDANCE 2.5`）。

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

## 模板 F：UGC 博主口播 / 有线耳机自拍体 (`MAGI-2` / `Wan 3.0 Prime`)

> **适用场景**：15 秒竖屏单人固定机位口播、Instagram Reel / 抖音博主分享、有完整口播文案（`{script}`）且追求“不完美手机实拍真实感”。

```text
Create a hyper-realistic 15-second vertical iPhone video featuring the person from {image1} (or @图片1＝<角色中文名>).

Use {image1} as the exclusive character identity reference. Strictly preserve facial features, hairstyle, skin tone, and physical characteristics throughout the entire video (if using a 3-panel character sheet, completely ignore panel dividers, gray background, and flat studio lighting).

SCENE & BACKGROUND:
<人物坐姿/站姿、日常居家穿着与物理接触（如坐在纹理米色扶手椅上、单膝微曲）>
<室内实际环境与实际光源（如落地灰窗帘、深色木饰面、2800K 暖琥珀色 LED 灯带）>
<核心真实感道具：如手捏白色有线耳机麦克风贴近嘴边，耳机线自然垂落胸前毛衣>

PERFORMANCE:
<自然分享感：对好友倾诉而非念稿，频繁微挑眉、自然眨眼、眼神微亮、自发浅笑、轻歪头/点头、以及偶尔视线短暂移开镜头 (occasional glances away from the camera)>
<另一只空余手随语义做捏指、摊掌、轻点等自然手势，头肩上身持续灵动起伏，严禁机械呆板>

CAMERA & LIGHTING:
Authentic iPhone front-camera recording, vertical 9:16, medium-wide framing.
Position the camera slightly below eye level, with generous negative space above the head.
Use warm indoor practical lighting, realistic skin texture, visible pores, natural shadows, subtle low-light noise, smartphone compression, and realistic motion blur.

EXACT SCRIPT:
“{script}”

VOICE & DELIVERY:
Generate a realistic voice with natural conversational pacing, dynamic intonation, subtle breaths, and spontaneous pitch variations. Synchronize facial expressions, eyebrow movements, hand gestures, and emotional intensity with the script.

STRICT REQUIREMENTS:
Exactly 15 seconds. Speak only the provided script, word for word. Start speaking immediately. Accurate lip sync.
No invented, repeated, or skipped words. No on-screen text, subtitles, or captions. No cuts, transitions, graphics, or B-roll. No background music. No beauty filters or artificial skin smoothing. No identity drift or distorted hands. No exaggerated acting.
Prioritize natural expressiveness, spontaneous gestures, realistic facial movements, and imperfect smartphone recording quality.
```

---

## 模板 G：时尚 OOTD / 平面 UI 交互卡点变装体 (`MAGI-2` / `Seedance 2.5`)

> **适用场景**：10–25 秒时尚 Lookbook、虚拟试衣、潘通色卡 / 登机牌相框 / 试衣镜 / 手机 UI 鼠标指针交互、强鼓点卡点变装大片（真人实拍立体感 × 平面设计视觉层）。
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
静止发呆开场，换装缓慢渐变叠化，人物纸片化，人物变成2D平面贴图，脚底悬浮无阴影，改变主角面部五官或发型，多手多指，手部穿模，转身时头身错位，背景灰暗脏污，字幕，水印，多余路人，动漫渲染，塑料CG皮肤。
```
