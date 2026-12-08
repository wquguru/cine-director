# HappyWan × Higgsfield 功能宣传片拆解（单段直出 + 字卡包装）

- **类型**：成片逆向拆解（不是原始提示词。由本仓库逐帧抽样、剪辑点检测和字卡识读得出，没有官方提示词可对照）
- **素材**：Higgsfield 发布的 “Introducing HappyWan” 功能宣传片，1:24（84.1s），1920×1080，24fps，16:9
- **对应模板**：单段生成对应模板 L（HappyWan）；整片对应模板 K 模式三的简化版（无贯穿线，按卖点平铺）
- **对照**：[02-happywan-launch-film-breakdown.md](./02-happywan-launch-film-breakdown.md)（官方 2:49 叙事发布片）

## 1. 结论

这是一条**按卖点平铺的功能宣传片（sizzle reel）**，剪辑量比 02 那条小得多：

- 84s 里只检测到 22 个硬切（02 那条 169s 有约 150 个），多数段落是一条完整生成的片段，配一张卖点字卡。
- 没有贯穿叙事线，每个卖点一段，段与段用字卡和黑场衔接。
- 后期负责：荧光绿大字标题加小字说明、画中画插图（原图细节、机位示意）、播放进度条、Logo 动画、结尾文字。
- **0:05 的 Logo 动画直接把 “Higgsfield BLACK FALCON” 变形成 “HAPPY WAN”**，证实 Black Falcon 就是 HappyWan 发布前的代号。

## 2. 段落表

时间码来自每秒抽帧，误差 ±1s。字卡原文照录。

| 时间 | 卖点字卡 | 画面 | 生成或后期 |
| --- | --- | --- | --- |
| 0:00–0:05 | （冷开场） | 纽约滨水区，女孩手架黑鹰吃棉花糖，巨型蜘蛛突袭 | 单段生成 |
| 0:05–0:09 | Logo | “Higgsfield BLACK FALCON” 故障变形为 “HAPPY WAN”，Logo 框内嵌蜘蛛画面 | 后期动效 |
| 0:09–0:14 | THE NEXT-GEN AI VIDEO / Unprecedented clarity, motion, physics and detail hold together at full force, through the wildest action. | 巨型蜘蛛与红白机甲在街头肉搏、爆炸 | 生成 + 字卡 |
| 0:14–0:17 | HANDHELD CAMERA / Pure handheld energy. Shake, weight and momentum in every move — the camera dives into the action and stays locked on it. | 同一场打斗，车内手持跟拍 | 生成 + 字卡 |
| 0:17–0:28 | UP TO 45 SECONDS / One long take or a full sequence of cuts — up to 45 seconds, and it holds together start to finish | 唱片店老 DJ 打碟，窗外蜘蛛和机甲打斗，最后撞穿橱窗 | 一条 45s 生成，后期加进度条并 ×10 快进压到约 11s |
| 0:28–0:29 | — | 黑场 | 后期 |
| 0:29–0:38 | CONTEXTUAL EDITING / Full grasp of the mise-en-scène: space, objects, action. Scene understanding leads to cuts at the right moment and continuity across frames. | 先展示地铁通道里的 3D 白模走位（粉、橙人偶），再出真人打斗成片；画中画标注 Cam 1 / Cam 3 / Cam 4 | 3D 预演作输入 → 生成多机位成片；画中画是后期 |
| 0:39–0:44 | ADVANCED CGI / Incredible CGI straight from a prompt. Crisp textures, massive scale, physical weight and seamless integration into the shot. | 齿轮机械微距、摩托车轮穿行 | 生成 + 字卡 |
| 0:44–0:51 | INPUT → OUTPUT | 灰模 3D 跑车 → 写实车内 → 红色跑车沙漠公路漂移 | 灰模视频作输入 → 视频转视频生成 |
| 0:51–0:59 | MACRO-LEVEL DETAIL / A revolution in fine detail. Microscopic texture, perfect sharpness and depth at the closest distance. | 摄影棚抱白猫的女孩（眼睛放大插图）、喝抹茶的女孩（饮料放大插图）、刷睫毛膏大特写 | 生成 + 画中画放大 |
| 0:59–1:02 | 70 ASSET INPUTS, ONE GRADE / Up to 50 images, 10 videos and 10 audio files as inputs. Cinematic color with hue, contrast and saturation in perfect balance. | 豪宅客厅派对，舞者、白马、灯具、皮纳塔依次“掉”进画面，挥棒打爆皮纳塔 | 多资产生成 + 资产名小标签 |
| 1:02–1:10 | LIMITLESS ANIMATION / A whole universe of animation styles in one model. Each look vivid, expressive and consistent. | 同一场复古飞车追逐，在日式 2D 动画、美式复古卡通、3D 玩具风之间切换 | 同题材多风格分别生成，后期硬切 |
| 1:10–1:16 | REAL ACTING / Your characters really act. Lips land on each word, eyes tell the story, and the emotion shows right on screen. | 皮衣男流泪 → 暴怒 → 崩溃，甩镜头揭示是在试镜，评委席三人 | 单段生成，结尾用甩镜反转 |
| 1:16–1:22 | NATURAL BODY MOVEMENTS / Natural body movements with true weight, balance and rhythm — paired with dynamic camera work that flows through the scene. | 紫毛外套女孩在发光地砖房间跳舞，镜头环绕 | 单段生成 + 字卡 |
| 1:22–1:24 | HappyWan is now available on Higgsfield.ai | 舞者特写 | 后期文字 |

## 3. 和 02 发布片的区别

| 维度 | 02 官方叙事发布片 | 03 本片 |
| --- | --- | --- |
| 结构 | 贯穿线（程序员召唤世界）+ 角色参考池跨段复用 | 卖点平铺，一段一卖点，段间无角色复用 |
| 剪辑量 | 约 150 个切点，多段拼接 + 风格闪切 + UI 演示 | 22 个切点，多数段落是一条完整生成 |
| 后期包装 | 字幕、编辑 UI、素材面板动效、统一配乐 | 大字标题卡、画中画插图、进度条、Logo 动画 |
| 45s 的展示方式 | 时间轴 UI 叠在成片上 | 进度条 + ×10 快进，观众实际只看约 11s |

## 4. 能复用的做法

1. **3D 白模预演 → 多机位成片**：先用白模人偶摆好走位，作为参考视频输入，让模型按场面调度自己切 Cam 1 / 3 / 4。适合打斗、追逐这类走位复杂的戏。
2. **灰模 → 写实**：跑车这类硬表面物体先出灰模动画锁定运动轨迹和机位，再用视频转视频补材质和光影。
3. **一段一个卖点**：每段只证明一件事（手持、长镜头、微距、表演、舞蹈），字卡全部后期叠加，提示词里不让模型写字。
4. **长镜头用快进展示**：45s 一镜到底在宣传片里只用快进加进度条交代，别让观众看完整 45s。
5. **表演段用反转收尾**：情绪戏先拉满，最后甩镜揭示“这是在试镜”，单段内就能完成一个小故事。

## 5. 套用到本仓库

- 做这类功能宣传片时，用模板 K 模式三，但“贯穿线”填“无，按卖点平铺”，段落清单每段写一个卖点。
- 单段 ≤45s 用模板 L（HappyWan）。白模预演和灰模输入都属于 `@video1..N` 参考视频，要遵守模板 L 的首尾帧互斥红线。
- 每段提示词结尾写“无字幕、无标题文字、无 UI”，字卡、画中画、进度条留给后期。
