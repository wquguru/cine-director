<h1 align="center">Cine Director</h1>

<p align="center">一句想法，直接出片：定妆照、三格角色卡和防穿帮的电影级视频提示词。默认一镜到底，适配 MAGI-2 / Seedance 2.5 / MiniMax-h3。</p>

<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a></p>

<p align="center">
  <a href="#快速开始"><img src="https://img.shields.io/badge/Quick_Start-一句话安装-E8552B?style=for-the-badge" alt="Quick Start" height="36"></a>
  <a href="prompts/README.md"><img src="https://img.shields.io/badge/Prompts-25_套实战归档-15171C?style=for-the-badge" alt="Prompts Archive" height="36"></a>
  <a href="https://x.com/wquguru"><img src="https://img.shields.io/badge/Follow-@wquguru-000000?style=for-the-badge&logo=x&logoColor=white" alt="Follow @wquguru on X" height="36"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Skill-11_套导演骨架-6E40C9?style=flat-square" alt="11 Prompt Templates">
  <img src="https://img.shields.io/badge/Default_Model-MAGI--2-blue?style=flat-square" alt="MAGI-2">
  <img src="https://img.shields.io/badge/Compatible-Seedance_2.5%20%7C%20MiniMax--h3%20%7C%20Wan_3.0-lightgrey?style=flat-square" alt="Compatible Models">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT License">
</p>

<p align="center">⭐ 如果这套提示词引擎和 Skill 帮到了你的 AI 视频创作，欢迎点个 Star 让更多人找到它</p>

<p align="center">
  <img src="docs/demo.gif" width="792" alt="三条 MAGI-2 竖屏成片：雨夜贩卖机前的酒红丝绒长裙女生、霓虹练舞室里甩发起跳的黑色吊带短裙女生、粉色蕾丝裙女生鼓腮斗鸡眼破功">
</p>

<p align="center"><sub>一句话描述 → cine-director 自动写定妆照、三格角色卡和视频提示词 → MAGI-2 直出。中间「霓虹练舞室」为当前默认管线（GPT Image 定妆 + 角色卡）成片<br>三条完整提示词：<a href="docs/cases/vending-machine.md">贩卖机</a> · <a href="docs/cases/neon-dance-studio.md">霓虹练舞室</a> · <a href="docs/cases/cross-eyed-gag.md">斗鸡眼</a></sub></p>

## 成片

下面所有图和视频都由本仓库 Skill 生成的提示词直出：静帧用 `nano-banana-2` / `gpt-image-2.6`，视频用 `MAGI-2` 参考生视频（2026-12-02 至 12-03）。

<table>
<tr>
<td width="50%" valign="top"><img src="docs/gifs/corn-twist.gif"><br><b>擦边反转啃玉米</b> · 15s 9:16<br>氛围感开场，11.4 秒抄起玉米怼脸啃，一秒破功<br><a href="docs/cases/corn-twist.md">提示词</a></td>
<td width="50%" valign="top"><img src="docs/gifs/dessert-shop.gif"><br><b>甜品店卡点转场</b> · 16s 9:16<br>街边甜品店门口，双马尾卡点比心<br><a href="docs/cases/dessert-shop.md">提示词</a></td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top"><img src="docs/gifs/rainy-night-towel.gif"><br><b>雨夜擦发</b> · 18s 16:9<br>双人戏，左右轴线锁死，毛巾持握状态全程不断线<br><a href="docs/cases/rainy-night-towel.md">提示词</a></td>
<td width="50%" valign="top"><img src="docs/gifs/yellowstone-sunset.gif"><br><b>黄石山顶夕阳</b> · 18s 16:9<br>同一对角色换景，逆光与风吹发丝自然连贯<br><a href="docs/cases/yellowstone-sunset.md">提示词</a></td>
</tr>
</table>

每个案例都公开了从定妆照、三格角色卡到视频提示词的全文，索引见 [docs/cases](docs/cases/README.md)。

### 实测对比：同一条提示词，GPT Image vs nano banana

![同一提示词下 nano-banana-2 与 gpt-image-2.6 的对比](docs/compare/gpt-vs-nano.jpg)

每组左右两张的提示词逐字相同，各出 1 张（展示 13 组定妆照里的 6 组）。13 组里 `gpt-image-2.6` 整体更亮更锐，缎面、蕾丝、绑带这些服装细节和身材曲线都画足了，人物也更显年轻；`nano-banana-2` 更像随手实拍，服装细节和身材表现偏保守。所以自 [`b4b606e`](https://github.com/wquguru/cine-director/commit/b4b606e) 起，定妆照和三格角色卡默认切到 **GPT Image**。

三格角色卡的对比更直观：同一条提示词、同一张参考定妆照，只换生图模型（共 11 组，图中展示 2 组；左为 `nano-banana-2`，右为 `gpt-image-2.6`）：

![三格角色卡：nano-banana-2 与 gpt-image-2.6](docs/compare/character-sheets.jpg)

### 每次改 Skill，出片都在肉眼变好

![按 commit 分批的生成结果时间线](docs/timeline.jpg)

同一个画布、约 14 小时、9 次提交，每改一版 Skill 就接着出一批。最早的版本人物偏成熟、还会凭空加痣；[`64ad609`](https://github.com/wquguru/cine-director/commit/64ad609) 默认年轻东亚主角、不再乱加脸部标记；[`9c3fe02`](https://github.com/wquguru/cine-director/commit/9c3fe02) 删掉了把人拍老的负面词；[`b4b606e`](https://github.com/wquguru/cine-director/commit/b4b606e) 换上 GPT Image，改为脸和身材优先的构图。（每批题材不同，这里是迭代时间线，批次按生成时间落在哪两次提交之间划分。）

## 为什么做这个

写 AI 视频提示词最头疼的往往不是词藻不够华丽，而是一跑就穿帮：

- 三格角色卡的 18% 灰底和白线边框直接糊进正片；
- 双人正反打切着切着，左右站位和视线全反了；
- 原图里的风衣、手提包在下一秒凭空出现或消失；
- 第 0 秒人物站着发呆半天不动，或者台词还没说完对面已经跟着动嘴。

**Cine Director** 把一线创作者实战验证过的 25 套提示词和 6 条硬性导演纪律，做成了一个可以直接装进 Claude Code / Codex / Antigravity 的 Agent Skill。你只需要说一句想法（或者扔给它一张图、一条参考视频），它就按片场导演的思路帮你补全焦段、实际光源、空间轴线、物理因果和口型时间戳，直接吐出一份能复制进生成平台开拍的提示词。

## Skill 核心能力

`cine-director` 不只是一个提示词模板库，它是一套完整的**导演工作流引擎**：

### 1. 自动工作流与资产流水线
- **关键分叉先确认，其余全自动补全**：遇到猜错就得整份重写的分歧（有没有参考图、一镜到底还是多镜、台词谁来写），只问一轮最多 3 道选择题；时长、画幅、60:30:10 色彩、焦段和光源全部按题材最优默认值自动补全。
- **资产先行三步走**：碰到强依赖颜值、身材曲线或复杂穿搭的题材（纯欲、辣妹、高定变装等）且你没给参考图时，不硬用纯文生硬凑，直接按顺序给你出齐：**① 单人定妆照（默认 GPT Image）→ ② 18% 灰底三格角色卡 → ③ `@图片1` 下游视频提示词**，从源头锁死脸和衣服。
- **跨模板通用插件**：自带 **3–5 人圆桌群像矩阵**、**科幻特效实际光源化**、**动物/非人第一视角**三组通用规则，可随时叠加到任意镜头骨架里。

### 2. 覆盖 11 种拍摄场景（模板 A–K）

| 模板 | 适用场景 | 交付内容 |
|---|---|---|
| **A · 连续调度一镜到底** | 剧情微表情、自拍 POV、颜值展示+结尾反转 | `DIRECTOR PROMPT`，含斯坦尼动机引擎与时间段节拍 |
| **B · 多镜头分镜叙事** | 4–10 镜强叙事、正反打对话、综艺挑战、喜剧反转 | 逐镜 `SHOT 1..N`（7 要素）+ 0.1s 级对白位置 |
| **C · 参考视频复刻与换人** | 把舞蹈、手势、运镜参考视频换成自己的角色 | `@source` + `@subject` 状态机、环境重打光、防原图残留 |
| **D · 纯文生结构化 Schema** | 工业级纯文生视频、多实体与声效 ID 严格绑定 | `# global_caption` + `# reference_bank` + `# shot_timeline` |
| **E · 左右分屏角色展示** | 同框展示角色正脸口型与全身穿搭转身细节 | 左右分屏脚本（左连续说话 / 右全身动态硬切） |
| **F · UGC 博主口播自拍** | 15s 单人固定机位、有线耳机麦、完整口播台词 | 适配 `MAGI-2` / `Wan 3.0 Prime` 的逐字防加词口播脚本 |
| **G · 平面交互卡点变装** | 时尚 OOTD、色卡/登机牌/UI 指针触发零帧换装 | 多造型锚定 + 鼓点 SFX 时间表 + 遮挡/响指换装触发 |
| **H · 伪纪录片与监控视角** | CCTV 监控、执法记录仪、行车记录仪悬疑片段 | 鱼眼畸变 + CMOS 果冻 + 低照度噪点 + 单声道底噪 |
| **I · 风格化材质与混搭** | 定格黏土、羊毛毡微缩、2D 手绘赛璐珞 × 实拍 | 独立材质物理 + 12fps 抽帧 + 实拍共享光源与接触阴影 |
| **J · 商业高速与微距 ASMR** | 1000fps 高速摄影、流体张力、穿孔穿梭、微观拟音 | `Speed Ramp` 时间曲线 + `Match-Move` + 微观 ASMR 声效 |
| **K · 多段接力与后期拆镜** | 超过 30 秒的长片串联，或高还原度后期合成规划 | Clip N 结束状态快照账本 / 白底拆镜清单 + UI 安全区 |

### 3. 六条导演铁律 + 12 组防翻车词库
- **`@图片N` 只声明一次**：仅在开头绑定角色中文名，正文和负面约束一律用中文名指代，防止编号泄露进画面。
- **第 0.0 秒开场即在动**：开镜瞬间人物已在呼吸、行走或视线交互，严禁站桩发呆开场。
- **左右轴线死锁**：双人戏在全局写死谁在画左、谁在画右、面朝哪边，正反打绝不越轴。
- **剥离角色卡灰底平光**：引用三视图时自动声明忽略分栏、白框、18% 灰底与棚拍平光，按目标场景实际光源重新打光。
- **道具与服装状态机**：手机换手、摘戴眼镜、睡衣变礼服全程交代清楚过渡，不凭空出现或消失。
- **12 组精准负面词库**：按题材自动挂上防 CG 塑料肌、防原图包包/外套泄露、防多指穿模、防听者跟着动嘴、防把年轻脸拍老等禁用词。

### 4. 翻车急救（Prompt Debugger）
视频已经生成了但某一秒崩了？不用推倒重来。把翻车提示词发给它并说明哪里不对（比如抠图白边、抢词、越轴、换脸、道具穿模），Skill 会对照第 12 组诊断映射表，只动出问题的那几行，做**最小化外科手术式改写**。

## 快速开始

直接对 Claude Code / Codex 说一句：

```text
安装 https://github.com/wquguru/cine-director 里的 cine-director skill，然后帮我写一条 15 秒竖屏一镜到底：下雨夜的便利店门口，男生把热美式递给躲雨的女生，眼神戏拉满。
```

<details><summary>手动安装与其他 Agent</summary>

Claude Code（软链接，`git pull` 后自动生效）：

```bash
git clone https://github.com/wquguru/cine-director.git
ln -s "$PWD/cine-director/skills/cine-director" ~/.claude/skills/cine-director
```

Codex / Antigravity 等其他 Agent：直接在本仓库目录里打开，Agent 会读取 [`AGENTS.md`](AGENTS.md) 并按 [`SKILL.md`](skills/cine-director/SKILL.md) 执行。

</details>

<details><summary>仓库目录</summary>

```text
cine-director/
├── AGENTS.md                        # 仓库协作规范与硬性导演纪律
├── prompts/                         # 25 套原始提示词与工作流笔记归档
│   ├── image/                       # 三格角色卡与 35mm 电影剧照
│   ├── video-director/              # 连续调度 / 一镜到底 / 口播提示词
│   ├── video-storyboard/            # 多镜头分镜 / 正反打 / 综艺 / Schema
│   ├── video-replication/           # @source+@subject 参考视频复刻与状态机
│   └── workflow-notes/              # 浏览器自动化复刻与模型分级笔记
└── skills/cine-director/            # 可安装 Skill（name: cine-director）
    ├── SKILL.md                     # 5 步路由、分叉提问与自检工作流
    ├── references/
    │   ├── methodology.md           # 六条核心导演纪律拆解
    │   ├── templates.md             # 模板 A–K 完整骨架
    │   └── anti-patterns-and-constraints.md  # 12 组负面词库、跨模板插件与翻车诊断表
    └── assets/
        └── character-sheet-template.md       # 18% 中灰无影三格角色卡模板
```

</details>

<details><summary>输出长什么样（节选自归档原文「深夜咖啡馆登机牌对峙」）</summary>

```text
MAGI-2 DIRECTOR PROMPT
Duration: 20秒
Aspect ratio: 16:9
...
Blocking:
程远坐画左面朝画右，林夏坐画右面朝画左，两人隔着宽约 0.9 米的木桌正对而坐，互不遮挡。
Lighting:
室内主灯关闭，仅靠桌面正上方一盏低垂暖钨丝吊灯（2800K）照亮桌面与两人半侧脸……
...
PERFORMANCE ENGINE
程远｜目的：把登机牌推回给林夏劝她别走 障碍：说出口就等于承认自己输了 ……
情绪曲线：控制 → 加压 → 裂缝 → 暴露 → 残留

0.0–7.0秒｜推牌试探
镜头开场即在运动中，程远右手食指和中指压在桌面登机牌边缘，把登机牌顺着木纹慢慢往林夏那边推过 10 厘米后手指停住……
```

完整原文：[prompts/video-director/04-midnight-cafe-boarding-pass.md](prompts/video-director/04-midnight-cafe-boarding-pass.md)

</details>

## 精选原始归档案例

| 案例 | 类型 / 规格 | 核心技法 | 原文 |
|---|---|---|---|
| 深夜咖啡馆登机牌对峙 | 剧情对白 · 20s 16:9 | 2800K 实际光源、斯坦尼表演引擎、逐字中文口型 | [查看](prompts/video-director/04-midnight-cafe-boarding-pass.md) |
| 微缩真人娃娃盲盒变装 | 创意广告 · 20s 9:16 | 巨手 vs 微缩真人比例、4 次 Match Cut、睡衣→礼服干净切换 | [查看](prompts/video-director/01-miniature-doll-unboxing.md) |
| 大峡谷求婚公羊反转 | 冒险喜剧 · 24s 9:16 | 多角色+纯文本动物、先命中后失衡、伞面英文拼写锁死 | [查看](prompts/video-storyboard/03-canyon-proposal-ram.md) |
| 户外手势舞人物替换 | 视频复刻 · 11s 9:16 | 剥离三视图灰底平光、午后暖阳重打光、去抠图白边 | [查看](prompts/video-replication/01-outdoor-gesture-dance.md) |

全部 25 份原始提示词与 1 份工作流笔记见 [prompts/README.md](prompts/README.md)。

## 常见问题

<details>
<summary>和直接让大模型自由写视频提示词有什么区别？</summary>

平时自己让大模型自由写，胜在随手一问就能出字；但到了真正进视频模型出片时，最容易在连续性上翻车：参考图三视图的灰底和白框被带进正片、双人正反打越轴、原图里的风衣和包泄露进新场景、第 0 秒人站着发呆、或者台词还没说完对面就已经在跟着动嘴。Cine Director 把这些片场踩坑经验全部做成了硬性检查项，生成前先路由骨架、生成后过一遍自检清单。

</details>

<details>
<summary>默认用哪个模型？成本和效果怎么选？</summary>

- **静帧与三格角色卡**：默认用 **GPT Image**（实测同提示词下比 nano banana 更锐、服装细节和年轻感更稳）。
- **视频主力**：默认输出 **MAGI-2** 规格，性价比高，能吃透 `PERFORMANCE ENGINE` 和微表情；15s 单人英文/口播 UGC 也支持 **Wan 3.0 Prime**。
- **跑量与高难度兜底**：简单的参考视频换人可以用 **MiniMax-h3（海螺）** 跑量；遇到密集多镜头硬切、复杂流体/碰撞物理或高频多语种口型时，再把头部标签切到 **Seedance 2.5**。

</details>

<details>
<summary>已经出片但有局部穿帮，能只改那一段吗？</summary>

可以。直接把你跑崩的提示词和翻车现象（比如「第 6 秒手穿模了」「人物带出了原图的黑包」「两个人视线反了」）贴给 Agent，它会跳过重新生成，直接调用 Skill 里的翻车诊断表做最小化修改。

</details>

## 更新

- **2026-12-02** 静帧和三格角色卡默认用 GPT Image，主角构图改为脸和身材优先（[`b4b606e`](https://github.com/wquguru/cine-director/commit/b4b606e)）
- **2026-12-02** 去掉会把年轻主角拍老的默认负面词（[`9c3fe02`](https://github.com/wquguru/cine-director/commit/9c3fe02)）
- **2026-12-02** 默认年轻东亚主角，不再凭空加痣等标记（[`64ad609`](https://github.com/wquguru/cine-director/commit/64ad609)）
- **2026-12-02** 需求里还有没定的关键分歧时，先问再生成（[`7668c17`](https://github.com/wquguru/cine-director/commit/7668c17)）
- **2026-12-02** 首发：原始提示词归档、cine-director Skill、中英 README（[`58b2478`](https://github.com/wquguru/cine-director/commit/58b2478)）

## 路线图

- [x] 成片动图与 GPT Image / nano banana 对比（见[成片](#成片)）
- [ ] 同一条 brief 在各版本 Skill 上重跑的同题对比
- [ ] 增加自动化提示词自检脚本（校验时间轴连续性、`@图片N` 泄露与口型格式）
- [ ] 持续归档新题材原始提示词与实战复盘

## 社区

- 维护者：[@wquguru](https://github.com/wquguru)
- 问题、想法、新题材：[GitHub Issues](https://github.com/wquguru/cine-director/issues)
- 投稿成片：[提交案例](https://github.com/wquguru/cine-director/issues/new?template=showcase.yml)；想拍什么画面：[求提示词](https://github.com/wquguru/cine-director/issues/new?template=prompt-request.yml)
- 更新和后续案例：X [@wquguru](https://x.com/wquguru)

## 致谢

- 六条导演纪律与早期归档：**John**（X [@johnAGI168](https://x.com/johnAGI168)）
- 创作者还包括：**陶阿狗君**（X [@taoagou_X](https://x.com/taoagou_X)）。篇目以各提示词文件头部的作者字段为准。

## License

- `skills/`、README 与仓库脚手架：[MIT](LICENSE)
- `prompts/` 下的原始提示词版权归各篇作者所有，仅作学习与方法论研究归档，不在 MIT 授权范围内；转载或商用请联系对应作者。未标注作者的早期篇目归 John（[@johnAGI168](https://x.com/johnAGI168)）。
