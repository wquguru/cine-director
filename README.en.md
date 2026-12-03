<h1 align="center">Cine Director</h1>

<p align="center">One line in, shootable out: character stills, a 3-panel character sheet, and continuity-locked video prompts. One-take by default, tuned for MAGI-2, Seedance 2.5, and MiniMax-h3.</p>

<p align="center"><a href="README.md">简体中文</a> · <a href="README.en.md">English</a></p>

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/Quick_Start-One--line_Install-E8552B?style=for-the-badge" alt="Quick Start" height="36"></a>
  <a href="prompts/README.md"><img src="https://img.shields.io/badge/Prompts-25_Archived-15171C?style=for-the-badge" alt="Prompts Archive" height="36"></a>
  <a href="https://x.com/wquguru"><img src="https://img.shields.io/badge/Follow-@wquguru-000000?style=for-the-badge&logo=x&logoColor=white" alt="Follow @wquguru on X" height="36"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Skill-11_Director_Templates-6E40C9?style=flat-square" alt="11 Director Templates">
  <img src="https://img.shields.io/badge/Default_Model-MAGI--2-blue?style=flat-square" alt="MAGI-2">
  <img src="https://img.shields.io/badge/Compatible-Seedance_2.5%20%7C%20MiniMax--h3%20%7C%20Wan_3.0-lightgrey?style=flat-square" alt="Compatible Models">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT License">
</p>

<p align="center">⭐ If this prompt engine and Skill helps your AI video workflow, drop a Star so more creators can find it</p>

<p align="center">
  <img src="docs/demo.gif" width="792" alt="Three vertical MAGI-2 clips: a woman in a burgundy velvet gown at a vending machine on a rainy night, a woman in a black cami and mini skirt flipping her hair mid-jump in a neon dance studio, and a girl in a pink lace dress puffing her cheeks and crossing her eyes">
</p>

<p align="center"><sub>One-line idea → cine-director writes the stills, character sheet, and video prompt → MAGI-2 renders it. The neon dance studio clip in the middle uses the current default pipeline (GPT Image stills and character sheet)<br>Full prompts for all three: <a href="docs/cases/vending-machine.md">vending machine</a> · <a href="docs/cases/neon-dance-studio.md">neon dance studio</a> · <a href="docs/cases/cross-eyed-gag.md">cross-eyed gag</a></sub></p>

## Results

Every image and clip below came straight from prompts this Skill wrote: stills on `nano-banana-2` / `gpt-image-2.6`, video on `MAGI-2` reference-to-video (Dec 2–3, 2026).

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

Each pair shares a word-for-word identical prompt, one image per model; shown are 6 of 13 still pairs. Across all 13, `gpt-image-2.6` comes out brighter and sharper, renders every costume detail and curve the prompt asks for (satin, lace, lacing), and keeps the leads younger. `nano-banana-2` reads like a candid snapshot and tones down both the costume and the figure. That is why stills and character sheets default to **GPT Image** as of [`b4b606e`](https://github.com/wquguru/cine-director/commit/b4b606e).

The character-sheet test is cleaner still: same prompt, same reference still, only the model changes (11 pairs, 2 shown). `nano-banana-2` on the left, `gpt-image-2.6` on the right:

![3-panel character sheets: nano-banana-2 vs gpt-image-2.6](docs/compare/character-sheets.jpg)

### Every commit changes the output

![Generations grouped by commit](docs/timeline.jpg)

One board, about 14 hours, 9 commits, a new batch after each Skill change. v0 leads look older and carry moles nobody asked for. [`64ad609`](https://github.com/wquguru/cine-director/commit/64ad609) defaults to young East Asian leads without invented marks; [`9c3fe02`](https://github.com/wquguru/cine-director/commit/9c3fe02) drops the negatives that aged faces; [`b4b606e`](https://github.com/wquguru/cine-director/commit/b4b606e) switches to GPT Image and frames attractive leads face-and-figure first. Each batch is a different scene, so read this as a timeline, not a controlled comparison; batches are grouped by which two commits their generation time falls between.

## Why it exists

AI video rarely fails because the prose wasn't poetic enough. It breaks on continuity:

- The 18% gray backdrop and white panel borders from a character sheet leak straight into the shot;
- Reverse angles flip left-right blocking and eyelines mid-dialogue;
- Coats and handbags appear out of thin air or vanish between beats;
- Frame 0 starts with the subject staring blankly, or the listener mouths along with the speaker.

**Cine Director** turns 25 battle-tested creator prompts and 6 hard directing rules into an Agent Skill for Claude Code, Codex, and Antigravity. Give it one sentence—or a reference image or clip—and it fills in focal lengths, practical lighting, locked screen axes, physical causality, and sub-second lip-sync timestamps so you get a prompt ready to paste and render.

## What the Skill Can Do

`cine-director` is more than a prompt list—it runs a full **director workflow engine**:

### 1. Automated Workflow & Asset-First Pipeline
- **Asks before guessing big forks, auto-fills the rest**: When a brief has unresolved forks that would force a full rewrite (reference assets, one-take vs. multi-shot, dialogue source), it asks one round of up to 3 multiple-choice questions and fills duration, aspect ratio, 60:30:10 color, lens, and lighting from genre defaults.
- **3-step asset-first pipeline**: For looks-heavy or complex-outfit concepts without a reference image, it refuses to wing pure T2V and outputs the full chain in order: **① Hero still (GPT Image by default) → ② 18% gray 3-panel character sheet → ③ `@图片1` downstream video prompt**.
- **Cross-template plugins**: Built-in modules for **3–5 person roundtable ensembles**, **practical-lit sci-fi VFX**, and **animal/non-human POV** can be layered onto any shot skeleton.

### 2. 11 Production Templates (A–K)

| Template | Best For | What You Get |
|---|---|---|
| **A · Continuous One-Take** | Micro-acting drama, selfie POV, lookbook + comedic twist | `DIRECTOR PROMPT` with Stanislavski motivation engine & timed beats |
| **B · Multi-Shot Storyboard** | 4–10 shot narratives, shot-reverse-shot, variety/comedy | `SHOT 1..N` (7 elements each) + 0.1s audio & dialogue cues |
| **C · Video Replication & Swap** | Replacing the dancer/subject in a reference clip | `@source` + `@subject` state machine, scene relighting & anti-leakage |
| **D · Pure T2V Schema** | Industrial pure text-to-video with strict entity/SFX IDs | `# global_caption` + `# reference_bank` + `# shot_timeline` |
| **E · Split-Screen Character Card** | Lip-sync close-up alongside full-body outfit turns | Left/right split script (continuous speech vs. outfit detail cuts) |
| **F · UGC Talking-Head Selfie** | 15s fixed-frame wired-earbud creator monologues | Word-locked script format tuned for `MAGI-2` & `Wan 3.0 Prime` |
| **G · Flat-UI & Beat-Sync Swap** | OOTD, Pantone/boarding-pass UI triggers, zero-frame outfit swaps | Multi-look anchors + BPM/SFX cue sheet + snap/spin transitions |
| **H · Found Footage & CCTV** | Security cams, bodycams, dashcam suspense | Fisheye distortion, CMOS rolling shutter, low-light noise & mono hum |
| **I · Stylized & 2D×Live Hybrid** | Stop-motion clay, needle-felted miniatures, 2D cel × live action | Material physics, 12fps stepping & shared practical contact shadows |
| **J · 1000fps Macro & ASMR** | Commercial high-speed liquid, match-move portals, micro-ASMR | `Speed Ramp` curves, surface tension physics & sub-millimeter Foley |
| **K · Multi-Clip Ledger & Post** | 30s+ multi-clip relays or high-precision VFX/UI post-prep | Clip N end-state snapshot ledger / white-screen shot list & UI safe zones |

### 3. Six Directing Rules + 12 Negative Banks
- **Declare `@图片N` once**: Bind reference tags to character names only in the header; use names everywhere else so tag numbers never bleed into frames.
- **In motion at `0.0s`**: Characters are already breathing, walking, or tracking an eyeline at frame zero—never frozen.
- **Locked screen axis**: Two-handers lock who is screen-left/right and facing which way so reverse shots never cross the line.
- **Strip character-sheet studio light**: Automatically instructs the model to drop 3-panel borders, 18% gray backdrops, and flat studio light in favor of scene-motivated lighting.
- **Prop & wardrobe state machines**: Phone handoffs, putting on glasses, or pajama-to-gown swaps have explicit transition beats—nothing teleports.
- **12 tailored negative banks**: Blocks plastic CG skin, stray reference coats/bags, extra fingers, listener mouthing, and age-drift on young leads.

### 4. Prompt Debugger (Surgical Fixes)
Already rendered a clip and one beat broke? Paste the failing prompt and describe what went wrong (halo edges, line-crossing, stray bag, speaker/listener lip bleed, hand clipping). The Skill uses its 12th-bank diagnostic table to patch only the broken lines instead of rewriting from scratch.

## Quick Start

Tell Claude Code or Codex:

```text
Install the cine-director skill from https://github.com/wquguru/cine-director, then write me a 15s vertical one-take: outside a convenience store on a rainy night, a guy hands a hot Americano to a girl sheltering from the rain, all in the eyes.
```

<details><summary>Manual install & other agents</summary>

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
├── prompts/                         # 25 original prompts & workflow notes
│   ├── image/                       # 3-panel character sheets & 35mm film stills
│   ├── video-director/              # Continuous blocking / long-take / UGC prompts
│   ├── video-storyboard/            # Multi-shot / shot-reverse-shot / variety / schema
│   ├── video-replication/           # @source+@subject video replication & state machines
│   └── workflow-notes/              # Browser automation & model tiering notes
└── skills/cine-director/            # Installable Skill (name: cine-director)
    ├── SKILL.md                     # 5-step routing, fork questions & self-check
    ├── references/
    │   ├── methodology.md           # Breakdown of the 6 directing rules
    │   ├── templates.md             # Full skeletons for Templates A–K
    │   └── anti-patterns-and-constraints.md  # 12 negative banks, plugins & debugger
    └── assets/
        └── character-sheet-template.md       # 18% gray 3-panel character sheet
```

</details>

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

## Selected Archived Prompts

| Title | Type / Spec | Key Technique | Link |
|---|---|---|---|
| Midnight Café Boarding Pass | Drama · 20s 16:9 | 2800K practical lighting, performance engine, exact Mandarin lip-sync | [View](prompts/video-director/04-midnight-cafe-boarding-pass.md) |
| Miniature Doll Unboxing | Creative Ad · 20s 9:16 | Giant hand scale contrast, 4 match cuts, silk-to-sequin swap | [View](prompts/video-director/01-miniature-doll-unboxing.md) |
| Canyon Proposal & Ram | Adventure Comedy · 24s 9:16 | Multi-character + text animal, contact-before-fall physics, exact prop text | [View](prompts/video-storyboard/03-canyon-proposal-ram.md) |
| Outdoor Gesture Dance Swap | Replication · 11s 9:16 | Stripping 3-panel gray studio light, afternoon sun relighting | [View](prompts/video-replication/01-outdoor-gesture-dance.md) |

See [prompts/README.md](prompts/README.md) for all 25 archived prompts and the workflow note.

## FAQ

<details>
<summary>How is this different from just asking an LLM to write a video prompt?</summary>

Freeform prompting is fast and flexible, but AI video usually breaks on continuity: 3-panel gray studio borders leaking into the scene, reverse-shot axis flips, unwanted coats/bags carried over from reference images, static staring at frame 0, and listeners mouthing along with the speaker. Cine Director turns those set failures into hard rules, routes to the right shot structure, and runs a pre-output checklist.

</details>

<details>
<summary>Which video model should I use by default?</summary>

- **Stills & 3-panel character sheets**: **GPT Image** by default (sharper rendering, truer wardrobe details, and younger leads in our A/B tests).
- **Primary video model**: **MAGI-2** for everyday narrative and long-take work; **Wan 3.0 Prime** is also supported for 15s single-person UGC talking-head clips.
- **Volume & high-difficulty fallback**: **MiniMax-h3** is fast and economical for simple reference-video character swaps; switch the header to **Seedance 2.5** for dense hard cuts, complex fluid/collision physics, or rapid multi-language dialogue.

</details>

<details>
<summary>Can I fix just one broken beat in an already-generated clip?</summary>

Yes. Paste the prompt you ran and describe what went wrong (e.g., "hand clips at 6s", "carried over a black bag from the reference", "eyelines flipped"). The Skill skips full regeneration and applies a targeted patch from its Prompt Debugger mapping.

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
