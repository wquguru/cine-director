<h1 align="center">Cine Director</h1>

<p align="center">输入一句话，得到一条可直接拍摄的电影级视频提示词和三格角色卡。默认一镜到底，默认适配 MAGI-2。</p>

<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a></p>

<p align="center">
  <a href="#快速开始"><img src="https://img.shields.io/badge/Quick_Start-一条命令安装-E8552B?style=for-the-badge" alt="Quick Start" height="36"></a>
  <a href="prompts/README.md"><img src="https://img.shields.io/badge/Prompts-23_套原始归档-15171C?style=for-the-badge" alt="Prompts Archive" height="36"></a>
  <a href="https://x.com/wquguru"><img src="https://img.shields.io/badge/Follow-@wquguru-000000?style=for-the-badge&logo=x&logoColor=white" alt="Follow @wquguru on X" height="36"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Default_Model-MAGI--2-blue?style=flat-square" alt="MAGI-2">
  <img src="https://img.shields.io/badge/Compatible-MiniMax--h3%20%7C%20Seedance_2.5-lightgrey?style=flat-square" alt="Compatible Models">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT License">
</p>

<p align="center">⭐ 如果这套提示词引擎和 Skill 帮到了你的 AI 视频创作，欢迎点个 Star 让更多人找到它</p>

<p align="center">
  <img src="docs/demo.gif" width="792" alt="三条 MAGI-2 竖屏成片：雨夜贩卖机前的酒红丝绒长裙女生、霓虹练舞室里甩发起跳的黑色吊带短裙女生、粉色蕾丝裙女生鼓腮斗鸡眼破功">
</p>

<p align="center"><sub>一句话描述 → cine-director 写定妆照、三格角色卡和视频提示词 → MAGI-2 出片。中间这条「霓虹练舞室」是当前默认管线（GPT Image 定妆 + 角色卡）的成片<br>三条的完整提示词：<a href="docs/cases/vending-machine.md">贩卖机</a> · <a href="docs/cases/neon-dance-studio.md">霓虹练舞室</a> · <a href="docs/cases/cross-eyed-gag.md">斗鸡眼</a></sub></p>

## 成片

下面所有图和视频都由本仓库 Skill 写的提示词直接生成：静帧用 nano-banana-2 / gpt-image-2.6，视频用 MAGI-2 参考生视频（2026-12-02 至 12-03）。

<table>
<tr>
<td width="50%" valign="top"><img src="docs/gifs/corn-twist.gif"><br><b>擦边反转啃玉米</b> · 15s 9:16<br>性感开场，11.4 秒抄起玉米怼脸啃，破功<br><a href="docs/cases/corn-twist.md">提示词</a></td>
<td width="50%" valign="top"><img src="docs/gifs/dessert-shop.gif"><br><b>甜品店卡点转场</b> · 16s 9:16<br>街边甜品店门口，双马尾卡点比心<br><a href="docs/cases/dessert-shop.md">提示词</a></td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top"><img src="docs/gifs/rainy-night-towel.gif"><br><b>雨夜擦发</b> · 18s 16:9<br>双人，左右轴线锁死，毛巾持握状态跨全片<br><a href="docs/cases/rainy-night-towel.md">提示词</a></td>
<td width="50%" valign="top"><img src="docs/gifs/yellowstone-sunset.gif"><br><b>黄石山顶夕阳</b> · 18s 16:9<br>同一对角色换景，逆光与风吹发丝<br><a href="docs/cases/yellowstone-sunset.md">提示词</a></td>
</tr>
</table>

每个案例都列出了定妆照、三格角色卡到视频的全部提示词原文，索引见 [docs/cases](docs/cases/README.md)。

### GPT Image 对比 nano banana：同一条提示词

![同一提示词下 nano-banana-2 与 gpt-image-2.6 的对比](docs/compare/gpt-vs-nano.jpg)

每组左右两张的提示词逐字相同，各出 1 张；图中是 13 组定妆照里的 6 组。13 组里 gpt-image-2.6 都更亮、更锐，缎面、蕾丝、绑带这些服装细节和身材曲线都按提示词画足了，人物也更显年轻；nano-banana-2 更像随手实拍，服装细节和身材都往保守方向走。所以 [`b4b606e`](https://github.com/wquguru/cine-director/commit/b4b606e) 起，静帧和三格角色卡默认用 GPT Image。

三格角色卡对比更干净：同一条提示词、同一张参考定妆照，只换模型（共 11 组，图中 2 组）。左为 nano-banana-2，右为 gpt-image-2.6：

![三格角色卡：nano-banana-2 与 gpt-image-2.6](docs/compare/character-sheets.jpg)

### 每次提交，出图都在变

![按 commit 分批的生成结果时间线](docs/timeline.jpg)

同一个画布、约 14 小时、9 次提交：每改一次 Skill 就接着出一批。v0 的人物偏成熟、带凭空加的痣；[`64ad609`](https://github.com/wquguru/cine-director/commit/64ad609) 默认年轻东亚主角、不再乱加痣；[`9c3fe02`](https://github.com/wquguru/cine-director/commit/9c3fe02) 去掉把人拍老的负面词；[`b4b606e`](https://github.com/wquguru/cine-director/commit/b4b606e) 换 GPT Image、主角改为脸和身材优先的构图。每批题材不同，这里是时间线，不是同题对比；批次按生成时间落在哪两次提交之间划分。

## 为什么有用

AI 视频翻车多半出在连续性：角色卡灰底和分栏边框进了正片、双人正反打越轴、风衣和包凭空出现或消失、第 0 秒人物静止发呆。Cine Director 把多位创作者的实战提示词收成一套可路由的 Skill，让 Agent 按同一套导演纪律写出可直接投喂的提示词。默认走一镜到底，分镜、复刻和口播是分支。

## 快速开始

对 Claude Code / Codex 说一句：

```text
安装 https://github.com/wquguru/cine-director 里的 cine-director skill，然后帮我写一条 15 秒竖屏一镜到底：下雨夜的便利店门口，男生把热美式递给躲雨的女生，眼神戏拉满。
```

<details><summary>手动安装</summary>

Claude Code（软链接，`git pull` 后自动生效）：

```bash
git clone https://github.com/wquguru/cine-director.git
ln -s "$PWD/cine-director/skills/cine-director" ~/.claude/skills/cine-director
```

Codex / Antigravity 等其他 Agent：在本仓库目录里打开即可，Agent 会读取 [`AGENTS.md`](AGENTS.md) 并按 [`SKILL.md`](skills/cine-director/SKILL.md) 生成。

</details>

<details><summary>仓库目录</summary>

```text
cine-director/
├── AGENTS.md                        # 仓库协作规范与硬性导演纪律
├── prompts/                         # 多位创作者的原始提示词归档
│   ├── image/                       # 三格角色卡与 35mm 电影剧照
│   ├── video-director/              # 连续调度 / 一镜到底 / MAGI-2 导演提示词
│   ├── video-storyboard/            # 多镜头分镜 / 正反打 / 综艺 / Schema
│   ├── video-replication/           # @source+@subject 参考视频复刻与状态机
│   └── workflow-notes/              # 浏览器自动化复刻与模型分级笔记
└── skills/cine-director/            # Skill，name 为 cine-director
    ├── SKILL.md                     # 5 步路由与自检工作流
    ├── references/                  # 方法论、五大骨架模板、负面与防泄露词库
    └── assets/                      # 上游三格角色卡模板
```

</details>

你会得到：

- **上游角色资产提示词**：自带 18% 中灰无影三格角色卡模板（正面无头人台 + 背面全身 + 齐胸特写），从源头防跨镜头换脸。
- **可直接投喂的完整导演提示词**：自动补全时长、画幅、焦段、60:30:10 色彩、实际光源、空间轴线、物理因果与亚秒级口型时间戳。
- **对应题材的负面与防泄露词库**：直接剥离角色卡灰底平光，封堵风衣/包包等原图道具泄露、多指穿模和静止发呆开场。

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

## 它能做什么

| 场景 | 例子 | 得到什么 |
|---|---|---|
| 连续一镜到底 / 微表情剧情 | 深夜咖啡馆推登机牌对峙、夜间步道边走边聊 | `MAGI-2 DIRECTOR PROMPT`，含斯坦尼动机引擎与逐字口型同步 |
| 多镜头反转 / 综艺喜剧 | 大峡谷求婚公羊顶飞、水上人形墙落水 | 5–10 镜分镜脚本，锁死左右轴线、物理接触因果与流体细节 |
| 参考视频复刻 / 人物替换 | 把户外手势舞或双人舞白模换成自己的角色卡 | `@source` + `@subject` 复刻模板，自动注入环境重打光与接触阴影 |
| 手机自拍 / 微缩创意大片 | 前置单手自拍 POV、珍珠盲盒微缩真人开箱变装 | 反稳定器真实手持晃动参数，或跨镜头服装切换状态机 |
| 纯文生视频工业级管线 | 30 秒风暴灯塔断电重启全流程 | `# global_caption` + `# reference_bank` + `# shot_timeline` 结构化 Schema |

## 精选原始归档案例

| 案例 | 类型 / 规格 | 核心技法 | 原文 |
|---|---|---|---|
| 深夜咖啡馆登机牌对峙 | 剧情对白 · 20s 16:9 | 2800K 实际光源、斯坦尼表演引擎、逐字中文口型 | [查看](prompts/video-director/04-midnight-cafe-boarding-pass.md) |
| 微缩真人娃娃盲盒变装 | 创意广告 · 20s 9:16 | 巨手 vs 微缩真人比例、4 次 Match Cut、睡衣→礼服干净切换 | [查看](prompts/video-director/01-miniature-doll-unboxing.md) |
| 大峡谷求婚公羊反转 | 冒险喜剧 · 24s 9:16 | 多角色+纯文本动物、先命中后失衡、伞面英文拼写锁死 | [查看](prompts/video-storyboard/03-canyon-proposal-ram.md) |
| 户外手势舞人物替换 | 视频复刻 · 11s 9:16 | 剥离三视图灰底平光、午后暖阳重打光、去抠图白边 | [查看](prompts/video-replication/01-outdoor-gesture-dance.md) |

全部 23 份原始提示词与工作流笔记见 [prompts/README.md](prompts/README.md)。

## 原理

Cine Director 把零散的提示词写法收成一套 5 步闭环：

1. **需求解构**：从自然语言提取时长、画幅、角色、实际光源、音频/口型需求，缺省项按题材自动补全。
2. **五选一架构路由**：自动匹配「连续调度 `DIRECTOR PROMPT`」「多镜头 `MAGI-2` 分镜」「`@source+@subject` 复刻状态机」「结构化 Schema」或「分屏角色展示」。
3. **空间与物理锁定**：`@图片N` 只在开头声明一次，正文纯中文名指代；写死左右轴线、开场 0.0s 已在运动、先触发后反应、道具持握状态机闭环。
4. **重打光与去 CG 化**：显式忽略角色卡 18% 灰底与棚拍平光，按目标场景光源生成皮肤次表面散射、35mm 颗粒与接触阴影。
5. **负面词库匹配与自检**：按题材挂载防漂移、防道具泄露、防越轴、防口型错位词库后输出。

## 常见问题

<details>
<summary>和直接让大模型自由写视频提示词有什么区别？</summary>

直接让模型自由发挥胜在速度快、写法灵活；这套 Skill 专门解决 AI 视频生成里最容易翻车的连续性问题：比如参考图三视图的灰底和边框被带进正片、双人正反打越轴、原图里的风衣/包包泄露进新场景、人物第 0 秒静止发呆、台词还没说完就张嘴或听话者跟着动嘴。

</details>

<details>
<summary>默认用哪个视频模型？成本怎么控制？</summary>

Skill 默认输出 **MAGI-2** 规格的提示词作为日常主力（性价比高，能吃透 `PERFORMANCE ENGINE` 和精细微表情）。如果是简单的参考视频人物替换，可以用 **MiniMax-h3（海螺）** 跑量；遇到密集多镜头硬切、复杂流体/碰撞物理或高频多语种口型时，再把头部标签切到 **Seedance 2.5** 兜底。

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
