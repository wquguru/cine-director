# 原始提示词归档

本目录按**生产阶段与提示词架构**归档多位创作者的原始提示词，原文保持不动。未在文件头标注作者的篇目来自 John（[@johnAGI168](https://x.com/johnAGI168)）。另有创作者包括陶阿狗君（[@taoagou_X](https://x.com/taoagou_X)），具体篇目以各文件头部的作者字段为准。

共收录 28 份提示词（已去重：大峡谷求婚提示词在原始素材中重复出现一次，仅保留一份完整版）与 3 份工作流笔记（含 2 份成片逆向拆解）。HappyWan 篇目的文件名沿用旧代号 `black-falcon`。

## 目录索引

### 1. 上游图像与角色资产（`image/`）
| 文件 | 类型 | 画幅 | 核心特征 |
| --- | --- | --- | --- |
| [01-cinematic-night-alley.md](./image/01-cinematic-night-alley.md) | 电影感单人剧照（英文） | 3:4 | 35mm 胶片、手机屏冷白仰光+路灯轮廓光、面部星形痣锚点 |
| [02-three-panel-character-sheet.md](./image/02-three-panel-character-sheet.md) | 三格人物设定参考图 | 横向三格 | 左格正面无头人台、中格背面全身、右格齐胸特写；18% 中灰无影平光 |
| [03-gym-mirror-selfie.md](./image/03-gym-mirror-selfie.md) | 健身房对镜自拍剧照（M1 Candid） | 3:4 | `M1 candid narrative register`、对镜光学反射、手持白色卡片机、粉色杠铃片 10% 呼应 |
| [04-closet-pov-invitation.md](./image/04-closet-pov-invitation.md) | 暖光衣帽间前景伸手剧照（M1 Cinematic） | 3:4 | `M1 cinematic narrative register`、前景伸手透视、`highlight halation`、非写实发色真人化 |

### 2. 连续调度导演提示词（`video-director/`）
> 结构特征：`GLOBAL CONTINUITY`（含 60:30:10 色彩法则）+ `CAMERA CONTINUITY` + `PERFORMANCE/ACTION ENGINE` + 分时段节拍 + `Negative`

| 文件 | 题材 | 时长 / 画幅 | 核心技法 |
| --- | --- | --- | --- |
| [01-miniature-doll-unboxing.md](./video-director/01-miniature-doll-unboxing.md) | 微缩真人娃娃盲盒变装 | 20s / 9:16 | 比例反差、4 次 Match Cut、丝衣→亮片裙干净切换 |
| [02-indoor-selfie-blocking.md](./video-director/02-indoor-selfie-blocking.md) | 室内低机位一镜到底走位 | 15s / 9:16 | 机位锁死，纯靠前后走位完成景别变化、开场即在动 |
| [03-morning-kiss-orange-cat.md](./video-director/03-morning-kiss-orange-cat.md) | 晨光吻醒与橘白猫反转 | 14s / 9:16 | 60° 斜俯拍一镜到底、Slow pan right 主角转移至猫咪 |
| [04-midnight-cafe-boarding-pass.md](./video-director/04-midnight-cafe-boarding-pass.md) | MAGI-2 深夜咖啡馆登机牌对峙 | 20s / 16:9 | 斯坦尼斯拉夫斯基动机引擎、实际光源、逐字中文口型 |
| [05-night-walk-last-train.md](./video-director/05-night-walk-last-train.md) | 夜间步道日剧《牙刷/末班车》 | 30s / 16:9 | 35mm 后退跟拍一镜到底、手机换手状态机、日语口型 |
| [06-beach-3a-game-comedy.md](./video-director/06-beach-3a-game-comedy.md) | 3A 开放世界海滩喜剧 | 20s / 16:9 | 实时光追游戏实机风、禁 UI、第三人称环绕跟拍 |
| [07-office-ruler-discipline.md](./video-director/07-office-ruler-discipline.md) | 总裁办公室戒尺训诫 | 19s / 16:9 | 严格 2 次硬切回同机位、受力反应递进、防走光/防暴力约束 |
| [08-handheld-selfie-pov.md](./video-director/08-handheld-selfie-pov.md) | 手机前置单手自拍大特写 | 15s / 9:16 | 反稳定器（防三脚架/云台）、呼吸下沉、真实背景视差与自动测光 |
| [09-ugc-iphone-talking-head-wan3.md](./video-director/09-ugc-iphone-talking-head-wan3.md) | iPhone 室内有线耳机 UGC 口播 | 15s / 9:16 | `Wan 3.0 Prime` / `MAGI-2`、`{image1}` + `{script}`、低光噪点压缩感、逐字口播防加词 |

### 3. 多镜头分镜叙事提示词（`video-storyboard/`）
> 结构特征：`SUBJECT`（`@图片` 仅声明一次）+ `ENVIRONMENT / 空间轴线` + `AUDIO`（0.1s 级时间戳）+ `SHOT 1..N` + `NEGATIVE`（含综艺体/分屏体/纯文生 Schema 体）

| 文件 | 题材 | 时长 / 画幅 | 核心技法 |
| --- | --- | --- | --- |
| [01-water-wall-game-show.md](./video-storyboard/01-water-wall-game-show.md) | 水上人形墙挑战综艺 | 15s / 16:9 | 因果触发反应（接触后才失衡）、画外解说卡点、流体水花 |
| [02-japanese-alley-time-stop.md](./video-storyboard/02-japanese-alley-time-stop.md) | 日式街拍时间静止喜剧反转 | 25s / 16:9 | 斯坦尼康一镜起幅+拉焦、前景遮挡、时停状态机 |
| [03-canyon-proposal-ram.md](./video-storyboard/03-canyon-proposal-ram.md) | 大峡谷求婚公羊反转 | 24s / 9:16 | 多角色+纯文本动物、英文对白卡点、伞面英文拼写锁死 |
| [04-kdrama-confession.md](./video-storyboard/04-kdrama-confession.md) | 韩剧高光浪漫告白 | 15s / 16:9 | 左右空间轴线死锁、韩语四音节口型同步、OTS 正反打反差 |
| [05-talkshow-still-looking.md](./video-storyboard/05-talkshow-still-looking.md) | 深夜双人访谈《Still Looking》 | 30s / 9:16 | L-cut 跨镜结巴、留白静默、高频交锋不同步口型约束 |
| [06-bedroom-towel-reaction.md](./video-storyboard/06-bedroom-towel-reaction.md) | 双人剧情反应戏掀被 | 20s / 16:9 | 快动作接长停顿反应、延迟揭示男主、双毛巾道具隔离 |
| [07-maid-split-screen-card.md](./video-storyboard/07-maid-split-screen-card.md) | 蓝白蕾丝女仆装分屏角色卡 | 6s / 16:9 | 左右分屏（左连续说话口型 / 右全身转身+细节特写硬切） |
| [08-storm-lighthouse-schema.md](./video-storyboard/08-storm-lighthouse-schema.md) | 风暴灯塔纯文生视频 Schema | 30s / 16:9 | `# global_caption / # reference_bank / # shot_timeline / # audio_event_timeline` |
| [09-supercar-market-drift-black-falcon.md](./video-storyboard/09-supercar-market-drift-black-falcon.md) | 45s 市集超跑漂移车戏（HappyWan） | 45s / 16:9 | `@image1..3` 多资产街区拼装、19 镜高潮加密切点、子弹时间 120° 环绕与声场压低/恢复、擦痕状态继承 |
| [10-1971-sf-crime-chase-black-falcon.md](./video-storyboard/10-1971-sf-crime-chase-black-falcon.md) | 1971 旧金山复古警匪追车（HappyWan） | 长分镜 / 21:9 | 35mm 变形宽银幕、实拍特技声明、`Shot 1..4` 经典叙事、尾段切入 funk bass 配乐 |
| [11-coastal-megacity-tsunami-black-falcon.md](./video-storyboard/11-coastal-megacity-tsunami-black-falcon.md) | 45s 海啸吞城灾难大片（HappyWan） | 45s / 宽屏 | 极简高概念一句话、14 次硬切奇观节点、结尾声画骤停死寂反转 |

### 4. 参考视频复刻与人物替换（`video-replication/`）
> 结构特征：`@source` 保留/剥离 + `@subject` 忽略灰底平光 + **环境重打光 (Relighting)** + **排他性防残留约束** + **状态机**

| 文件 | 题材 | 时长 / 画幅 | 核心技法 |
| --- | --- | --- | --- |
| [01-outdoor-gesture-dance.md](./video-replication/01-outdoor-gesture-dance.md) | 户外手势舞人物替换 | 11s / 9:16 | `@source` + `@subject`、午后户外暖阳重打光、去抠图白边 |
| [02-mannequin-duet-dance.md](./video-replication/02-mannequin-duet-dance.md) | 白模双人舞替换 | 15s / 9:16 | `@subject1` + `@subject2`、去除白模光头、接触阴影 |
| [03-living-room-glasses-swap.md](./video-replication/03-living-room-glasses-swap.md) | 客厅自转背身遮挡戴镜变装 | 15s / 9:16 | 排他性防外套/防手持高跟鞋约束、背身遮挡变装状态机 |
| [04-white-void-avant-garde-dance.md](./video-replication/04-white-void-avant-garde-dance.md) | 纯白空间先锋舞蹈 | 11s / 16:9 | 排他性防包包约束、单向流畅动作状态机 |

### 5. 工作流与模型选型笔记（`workflow-notes/`）
- [01-replication-workflow-and-models.md](./workflow-notes/01-replication-workflow-and-models.md)：Antigravity + 内置浏览器驱动视频复刻流程、Gemini 3.8 / MiniMax-h3 / Seedance 2.5 模型分级选型。
- [02-happywan-launch-film-breakdown.md](./workflow-notes/02-happywan-launch-film-breakdown.md)：HappyWan 官方发布片（2:49）逆向拆解，多段生成 + 后期总装的段落表、贯穿线与角色参考池，对应模板 K 模式三。
- [03-happywan-higgsfield-feature-reel-breakdown.md](./workflow-notes/03-happywan-higgsfield-feature-reel-breakdown.md)：Higgsfield 版 HappyWan 功能宣传片（1:24）逆向拆解，一段一卖点的单段直出 + 字卡包装，含 3D 白模预演 → 多机位、灰模 → 写实两种输入法；片中 Logo 证实 Black Falcon 即 HappyWan。
