<img src="../../assets/skill-002-profession-sim-game-cover.png" alt="Skill 002 cover: profession sim game" width="150" align="right">

# Skill 002 · profession-sim-game

<img src="../../assets/flag-us.png" width="21" height="14" alt="US flag"> **English** · <img src="../../assets/flag-tr.png" width="21" height="14" alt="Türk bayrağı"> [Türkçe](../../tr/002-meslekten-simulasyon-oyunu) · [All skills](../../README.md)

**Turn a job you know from the inside into a hands-on simulation game, with Claude doing the programming and you keeping the taste.**

<br clear="right">

<img src="../../assets/skill-002-comic-strip.jpg" alt="Comic strip: I spent five years at a local paper. What if my old job were a game? So Claude and I turned it into one, until people lined up to play it." width="100%">

## What you end up with

Run the skill on your own job (shop, workshop, newspaper, clinic, farm, garage…) and Claude walks you from an idea to a playable demo. Along the way it leaves real files you can keep:

| File | What's in it |
|---|---|
| `benchmark.md` | The proven game that sets the bar, and the one thing your job has that it doesn't |
| `GDD.md` | The design document, built from an interview about how you really did the job |
| `plans/phase-N.md` | A written plan for every build phase, each ending playable and tested |
| `licences.md` | Every model, sound and font in the game, with its licence |
| `demo.md` + `store/` | What the first hour shows, and the store-page checklist |

**The one rule:** nothing about the job is made up. Every line of the design document says where it came from: your experience, a cited source, a balance value, or a deliberate game abstraction.

## How it works

<img src="../../assets/skill-002-six-steps.jpg" alt="Six comic panels: compare, interview, pillars, build, assets, demo" width="100%">

1. **Compare.** Pick one successful hands-on simulator as the yardstick and map its loop against your job's loop. Write down the hook only your job has.
2. **Interview.** Claude asks about a normal day, the money, the customers, what goes wrong and how it ended. Your answers become the design document, in your words.
3. **Pillars.** Five to eight design rules every feature is tested against: do it by hand first, short juicy actions, decisions as gestures, one new thing a day.
4. **Build.** Unity with Claude Code. One written plan per phase, tests for the game rules, an automatic player that plays many days unattended, and a playable build at the end of every phase.
5. **Assets.** Free libraries cover most of a small simulator. No file enters the project before its licence is read and written down.
6. **Demo.** The first hour of the game, measured on your weakest machine, an early store page, and real people watched while they play.

## Get started

1. **Download the skill:** [profession-sim-game.zip](../../dist/profession-sim-game.zip)
2. **Add it to Claude:**
   - **Claude app:** Settings → Capabilities → Skills → upload the zip.
   - **Claude Code:** unzip it into `~/.claude/skills/`.
3. **Start a new chat and say what you did for a living**, for example:

   > I ran a small bakery for twelve years. I'd like to turn it into a hands-on simulation game. Let's start with the benchmark.

Claude reads [`SKILL.md`](SKILL.md) and the files in [`references/`](references) and leads from there.

## From the video

<a href="https://youtu.be/3EH7MvNWYb4"><img src="../../assets/video-002-cover.jpg" alt="Watch on YouTube: I Built a Newspaper Simulator With AI" width="420" align="left"></a>

▶ **[I Built a Newspaper Simulator With AI](https://youtu.be/3EH7MvNWYb4)**

I used this method on the five years I spent at a local paper, then let an AI play the game for three in-game years. Readers loved it, trust hit 100, and the paper still went bankrupt.

**17 days · about 60,000 lines of code · 400+ automated tests · a demo covering the first 10 days in 14 languages.**

<br clear="left">

## Files in this skill

| File | Use |
|---|---|
| [`SKILL.md`](SKILL.md) | The method, stage by stage |
| [`references/loop-mapping.md`](references/loop-mapping.md) | Benchmark loop vs. your job's loop |
| [`references/gdd-template.md`](references/gdd-template.md) | Design document template with source marks |
| [`references/pillars.md`](references/pillars.md) | Why each design rule works |
| [`references/build-phases.md`](references/build-phases.md) | Phase plans, tests, the automatic player |
| [`references/asset-licence-table.md`](references/asset-licence-table.md) | Licence table |
| [`references/demo-and-store-checklist.md`](references/demo-and-store-checklist.md) | Demo and store page checklist |

A good process does not guarantee sales. Treat the first demo as the start of the measurement, not the result.

---

Free and open source. If it saves you time, a ⭐ on [the repository](https://github.com/akaytaran/the-worker-bee-skills) keeps the bee working. More on [The Worker Bee](https://www.youtube.com/@the-workerbee).
