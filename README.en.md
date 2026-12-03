<h1 align="center">Cine Director</h1>

<p align="center">One sentence in, a shootable director prompt and a 3-panel character sheet out. Default is a one-take. Default model is MAGI-2.</p>

<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a></p>

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/Quick_Start-One--line_Install-E8552B?style=for-the-badge" alt="Quick Start" height="36"></a>
  <a href="prompts/README.md"><img src="https://img.shields.io/badge/Prompts-23_Archived-15171C?style=for-the-badge" alt="Prompts Archive" height="36"></a>
  <a href="https://x.com/wquguru"><img src="https://img.shields.io/badge/Follow-@wquguru-000000?style=for-the-badge&logo=x&logoColor=white" alt="Follow @wquguru on X" height="36"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Default_Model-MAGI--2-blue?style=flat-square" alt="MAGI-2">
  <img src="https://img.shields.io/badge/Compatible-MiniMax--h3%20%7C%20Seedance_2.5-lightgrey?style=flat-square" alt="Compatible Models">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT License">
</p>

<p align="center">⭐ If this prompt engine and Skill helps your AI video workflow, drop a Star so more creators can find it</p>

<p align="center">
  <img src="docs/demo.gif" width="792" alt="Three vertical MAGI-2 clips: a woman in a burgundy velvet gown at a vending machine on a rainy night, a woman in a black cami and mini skirt flipping her hair mid-jump in a neon dance studio, and a girl in a pink lace dress puffing her cheeks and crossing her eyes">
</p>

<p align="center"><sub>One-line idea → cine-director writes the stills, character sheet, and video prompt → MAGI-2 renders it. The neon dance studio clip in the middle uses the current default pipeline (GPT Image stills and character sheet)<br>Full prompts for all three: <a href="docs/cases/vending-machine.md">vending machine</a> · <a href="docs/cases/neon-dance-studio.md">neon dance studio</a> · <a href="docs/cases/cross-eyed-gag.md">cross-eyed gag</a></sub></p>

## Results

Every image and clip below came straight from prompts this Skill wrote: stills on nano-banana-2 / gpt-image-2.6, video on MAGI-2 reference-to-video (Dec 2–3, 2026).

<table>
<tr>
<td width="50%" valign="top"><img src="docs/gifs/corn-twist.gif"><br><b>Sultry, then corn</b> · 15s 9:16<br>A slow, sexy open, then at 11.4s she grabs an ear of corn and chomps it into the lens<br><a href="docs/cases/corn-twist.md">Prompts</a></td>
<td width="50%" valign="top"><img src="docs/gifs/dessert-shop.gif"><br><b>Dessert shop beat-sync</b> · 16s 9:16<br>Twin tails, heart hands, cuts on the beat<br><a href="docs/cases/dessert-shop.md">Prompts</a></td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top"><img src="docs/gifs/rainy-night-towel.gif"><br><b>Drying his hair, rainy night</b> · 18s 16:9<br>Two-hander with the screen axis locked; the towel stays in hand the whole shot<br><a href="docs/cases/rainy-night-towel.md">Prompts</a></td>
<td width="50%" valign="top"><img src="docs/gifs/yellowstone-sunset.gif"><br><b>Yellowstone at sunset</b> · 18s 16:9<br>Same couple, new location, backlight and wind in the hair<br><a href="docs/cases/yellowstone-sunset.md">Prompts</a></td>
</tr>
</table>

Each case lists every prompt verbatim, from still to character sheet to video. Index: [docs/cases](docs/cases/README.md).

### GPT Image vs nano banana, same prompt

![nano-banana-2 vs gpt-image-2.6 on an identical prompt](docs/compare/gpt-vs-nano.jpg)

Each pair shares a word-for-word identical prompt, one image per model; shown are 6 of 13 still pairs. Across all 13, gpt-image-2.6 comes out brighter and sharper, renders every costume detail and curve the prompt asks for (satin, lace, lacing), and keeps the leads younger. nano-banana-2 reads like a candid snapshot and tones down both the costume and the figure. That is why stills and character sheets default to GPT Image as of [`b4b606e`](https://github.com/wquguru/cine-director/commit/b4b606e).

The character-sheet test is cleaner still: same prompt, same reference still, only the model changes (11 pairs, 2 shown). nano-banana-2 on the left, gpt-image-2.6 on the right:

![3-panel character sheets: nano-banana-2 vs gpt-image-2.6](docs/compare/character-sheets.jpg)

### Every commit changes the output

![Generations grouped by commit](docs/timeline.jpg)

One board, about 14 hours, 9 commits, a new batch after each Skill change. v0 leads look older and carry moles nobody asked for. [`64ad609`](https://github.com/wquguru/cine-director/commit/64ad609) defaults to young East Asian leads without invented marks; [`9c3fe02`](https://github.com/wquguru/cine-director/commit/9c3fe02) drops the negatives that aged faces; [`b4b606e`](https://github.com/wquguru/cine-director/commit/b4b606e) switches to GPT Image and frames attractive leads face-and-figure first. Each batch is a different scene, so read this as a timeline, not a controlled comparison; batches are grouped by which two commits their generation time falls between.

## Why it exists

AI video breaks on continuity: a character-sheet gray backdrop and panel borders leak into the shot, reverse angles cross the axis, coats and bags appear or vanish, and the person stares blankly at second 0. Cine Director turns several creators' working prompts into one routed Skill, so an agent writes a prompt you can paste into the model under the same directing rules. The default route is a one-take. Storyboards, replication, and talking-head prompts are branches.

## Quick Start

Tell Claude Code or Codex:

```text
Install the cine-director skill from https://github.com/wquguru/cine-director, then write me a 15s vertical one-take: outside a convenience store on a rainy night, a guy hands a hot Americano to a girl sheltering from the rain, all in the eyes.
```

<details><summary>Manual install</summary>

Claude Code (symlinked, so `git pull` keeps it current):

```bash
git clone https://github.com/wquguru/cine-director.git
ln -s "$PWD/cine-director/skills/cine-director" ~/.claude/skills/cine-director
```

Codex / Antigravity and other agents: open the repo directory; the agent picks up [`AGENTS.md`](AGENTS.md) and follows [`SKILL.md`](skills/cine-director/SKILL.md).

</details>

<details><summary>Repository layout</summary>

```text
cine-director/
├── AGENTS.md                        # Repo rules & hard directorial constraints
├── prompts/                         # Original prompts from several creators
│   ├── image/                       # 3-panel character sheets & 35mm film stills
│   ├── video-director/              # Continuous blocking / long-take / MAGI-2 prompts
│   ├── video-storyboard/            # Multi-shot / shot-reverse-shot / variety / schema
│   ├── video-replication/           # @source+@subject video replication & state machines
│   └── workflow-notes/              # Browser automation & model tiering notes
└── skills/cine-director/            # Skill, name: cine-director
    ├── SKILL.md                     # 5-step routing & self-check workflow
    ├── references/                  # Methodology, 5 templates, negative & anti-leakage banks
    └── assets/                      # Upstream 3-panel character sheet template
```

</details>

What you get:

- **Upstream character sheet prompts**: A standardized 18% middle-gray 3-panel character sheet (headless front mannequin + full back + chest-up close-up) to prevent cross-shot face drift.
- **Ready-to-run director prompts**: Complete with duration, aspect ratio, focal lengths, 60:30:10 color ratios, motivated practical lighting, locked spatial axes, physical causality, and sub-second lip-sync timestamps.
- **Tailored negative & anti-leakage constraints**: Strips gray studio backgrounds from character cards and blocks stray props (coats, bags), extra fingers, and static staring openings.

<details><summary>What the output looks like (excerpt from the archived "Midnight Café Boarding Pass" prompt)</summary>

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
```

Prompts are written in Chinese with English film-term anchors, which is what the target models respond to best. Full text: [prompts/video-director/04-midnight-cafe-boarding-pass.md](prompts/video-director/04-midnight-cafe-boarding-pass.md)

</details>

## What It Covers

| Use Case | Example | Output |
|---|---|---|
| Continuous long-take / micro-acting | Late-night café confrontation over a boarding pass | `MAGI-2 DIRECTOR PROMPT` with Stanislavski performance engine & syllable lip-sync |
| Multi-shot comedy / variety show | Canyon proposal interrupted by a bighorn ram | 5–10 shot storyboard with locked left-right axis & contact-first physics |
| Video replication / character swap | Swapping a dancer in a reference clip with your character | `@source` + `@subject` prompt with scene relighting & contact shadows |
| Handheld POV / miniature ads | One-handed smartphone selfie POV, pearl-box doll outfit swap | Anti-stabilizer breathing & optical parallax, or clean prop/costume state machines |
| Pure T2V structured pipeline | 30s storm lighthouse blackout & restart | `# global_caption` + `# reference_bank` + `# shot_timeline` schema |

## Selected Archived Prompts

| Title | Type / Spec | Key Technique | Link |
|---|---|---|---|
| Midnight Café Boarding Pass | Drama · 20s 16:9 | 2800K practical lighting, performance engine, exact Mandarin lip-sync | [View](prompts/video-director/04-midnight-cafe-boarding-pass.md) |
| Miniature Doll Unboxing | Creative Ad · 20s 9:16 | Giant hand scale contrast, 4 match cuts, silk-to-sequin swap | [View](prompts/video-director/01-miniature-doll-unboxing.md) |
| Canyon Proposal & Ram | Adventure Comedy · 24s 9:16 | Multi-character + text animal, contact-before-fall physics, exact prop text | [View](prompts/video-storyboard/03-canyon-proposal-ram.md) |
| Outdoor Gesture Dance Swap | Replication · 11s 9:16 | Stripping 3-panel gray studio light, afternoon sun relighting | [View](prompts/video-replication/01-outdoor-gesture-dance.md) |

See [prompts/README.md](prompts/README.md) for all 23 archived prompts and the workflow note.

## How It Works

1. **Requirement Extraction**: Parses duration, aspect ratio, characters, practical lighting, and audio/lip-sync needs from plain language, filling missing specs with genre defaults.
2. **5-Template Routing**: Picks between Continuous `DIRECTOR PROMPT`, Multi-shot `MAGI-2` Storyboard, `@source+@subject` Replication, Structured Schema, or Split-Screen Card.
3. **Axis & Physics Locking**: Declares `@图片N` once in the header and uses Chinese character names throughout; locks left-right blocking, in-motion `0.0s` openings, cause-before-effect physics, and closed prop state machines.
4. **Relighting & Anti-CG**: Explicitly ignores 18% gray studio backgrounds from character cards and applies scene-motivated lighting, skin subsurface scattering, 35mm grain, and contact shadows.
5. **Constraint Matching & Audit**: Attaches matching anti-drift, anti-leakage, and lip-sync negative prompts before output.

## FAQ

<details>
<summary>How is this different from just asking an LLM to write a video prompt?</summary>

Freeform prompting is fast and flexible. This Skill targets the exact failure modes that break AI video continuity: 3-panel gray studio borders leaking into the scene, reverse-shot axis flips, unwanted coats/bags carried over from reference images, static staring at frame 0, and listeners mouthing along with the speaker.

</details>

<details>
<summary>Which video model should I use by default?</summary>

Prompts default to **MAGI-2** for everyday narrative and long-take work due to its cost-performance balance. For lightweight reference-video character swaps, **MiniMax-h3** is fast and economical. Reserve **Seedance 2.5** for high-difficulty scenes with dense hard cuts, complex fluid/collision physics, or rapid multi-language dialogue.

</details>

## Updates

- **2026-12-02** Stills and character sheets default to GPT Image; attractive leads are framed face and figure first ([`b4b606e`](https://github.com/wquguru/cine-director/commit/b4b606e))
- **2026-12-02** Dropped default negatives that aged young leads ([`9c3fe02`](https://github.com/wquguru/cine-director/commit/9c3fe02))
- **2026-12-02** Young East Asian leads by default, no invented moles or marks ([`64ad609`](https://github.com/wquguru/cine-director/commit/64ad609))
- **2026-12-02** Asks about unresolved forks in the brief before generating ([`7668c17`](https://github.com/wquguru/cine-director/commit/7668c17))
- **2026-12-02** First release: prompt archive, cine-director Skill, bilingual README ([`58b2478`](https://github.com/wquguru/cine-director/commit/58b2478))

## Roadmap

- [x] Demo GIFs and a GPT Image vs nano banana comparison (see [Results](#results))
- [ ] Re-run one fixed brief on every Skill version for a controlled before/after
- [ ] Add a lightweight linter script to validate timeline continuity and `@` tag leaks
- [ ] Continue archiving new prompt patterns and production breakdowns

## Community

- Maintainer: [@wquguru](https://github.com/wquguru)
- Questions and new genres: [GitHub Issues](https://github.com/wquguru/cine-director/issues)
- Made something with it? [Share a result](https://github.com/wquguru/cine-director/issues/new?template=showcase.yml). Want a shot written? [Request a prompt](https://github.com/wquguru/cine-director/issues/new?template=prompt-request.yml)
- Updates: X [@wquguru](https://x.com/wquguru)

## Acknowledgements

- The six directing rules and the early archive: **John** (X [@johnAGI168](https://x.com/johnAGI168))
- Also includes work by **Tao Agou** (X [@taoagou_X](https://x.com/taoagou_X)). A piece is credited in its file header.

## License

- `skills/`, READMEs and repo scaffolding: [MIT](LICENSE)
- Original prompts under `prompts/` stay with their authors. They are archived for study and are not covered by the MIT license. Contact the author of a piece for reuse or commercial use. Unmarked early pieces belong to John ([@johnAGI168](https://x.com/johnAGI168)).
