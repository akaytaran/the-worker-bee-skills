---
name: profession-sim-game
description: Turn a job you know from the inside into a first-person, hands-on simulation game for Steam, built with Claude and Unity, from the first design document to a playable demo. Use when someone wants to make a "simulator" game about their own profession or trade (shop, workshop, newspaper, clinic, farm, garage…), asks how games like Supermarket Simulator are designed, wants a game design document, a build plan for Claude Code and Unity, an asset licence table, or a demo and store-page checklist. Plans and checks the work; it does not assume a particular studio size or budget.
---

# Your profession as a simulation game

Hands-on job simulators work because a real job already has a loop: things arrive, you work on them with your hands, someone pays, and the place grows. The person who did the job knows the details no designer can invent. This skill turns that knowledge into a game in six stages, and keeps the expensive part (building) until the cheap part (deciding) is done.

| Stage | What gets decided | File it leaves |
|---|---|---|
| 1. Benchmark | Which proven game sets the bar, and where yours differs | `benchmark.md` |
| 2. Interview and design document | The job, as the person really did it | `GDD.md` |
| 3. Pillars and loop | The rules every feature is tested against | top of `GDD.md` |
| 4. Build in phases | Playable slices, each with tests | `plans/phase-N.md` + code |
| 5. Assets and licences | Every model, sound and font, and its licence | `licences.md` |
| 6. Demo and store page | What the first hour shows, and what Steam requires | `demo.md` + `store/` |

## Ground rules

- **Nothing about the job is made up.** Every professional detail comes from the person's own experience or from a source that is written down. Mark each line of the design document with where it came from: **(T)** the person's experience, **(K)** a cited source, **(D)** a balance value chosen for the game, **(O)** a game abstraction with no claim to be real. If a detail has none of these, ask the person instead of writing it.
- **A fictional world.** Use invented countries, towns, people, companies and brands. Real names invite legal trouble and date the game.
- **Ask before spending.** Paid tools, assets, fees and generation are priced from their source on the day and shown before anything is bought.
- **Measure, don't guess.** Sales figures of other games are estimates unless the developer said them; write which is which, with the date.
- **Playable at every step.** No phase ends without something you can start and play.

## Stage 1: benchmark

Pick one successful hands-on simulator as the yardstick (in this genre, the usual one is a shop simulator: goods arrive, you stock the shelf, a customer buys, you take the money). Fill in `references/loop-mapping.md`:

1. Write the benchmark's loop in four to six verbs.
2. Write your job's loop in the same number of verbs, side by side.
3. Write the one thing your job has that the benchmark doesn't. This becomes the hook. (For a newspaper: every headline has a price.)
4. Search the store for games about the same job. Note whether they are hands-on (first person, you do the work) or desk management (you run things from screens). If they are all one kind, the other kind is your opening. A search is not proof; write "none found on <date>".
5. Read what the benchmark's developer said in interviews about their process: how long it took, how they launched the store page, what players struggled with. Write down only what they said, with the source.

## Stage 2: interview and design document

Claude interviews the person about the job, one topic at a time: a normal day from opening to closing, where the money comes from, who the customers and the troublemakers are, what goes wrong, what changed over the years, and how the job ended or grew. Every answer goes into `GDD.md` with a **(T)** mark, in the person's words where possible. Use `references/gdd-template.md`.

Then Claude proposes how each part becomes play, and marks those lines **(D)** or **(O)**. The person approves or corrects. The design document is the single source of truth: a developer, an artist or an AI should be able to build from it without asking.

Good questions to ask, because they produce the moments players remember:
- "What did you do with your hands every day?" (these become the actions)
- "What decision kept you awake?" (these become the dilemmas)
- "Who got angry with you, and why?" (these become the consequences)
- "How did it end?" (this can become one of the endings)

## Stage 3: pillars and loop

Write five to eight design rules at the top of the design document and test every feature against them. Rules that work for this genre (see `references/pillars.md` for the reasoning):

1. **Do it by hand, then hand it over.** Each job is first a short physical action; later a hired worker takes it over.
2. **Short, juicy actions.** Each action takes seconds and answers right away with sound and motion. Depth comes from decisions, not dexterity.
3. **Decisions are gestures.** No pop-up with options; you stamp the slip, put it in the drawer, hand it back.
4. **See it in the world first, then in the report.** The consequence shows up as an object, a sound or a visitor before it shows up as a number.
5. **One new thing a day.** The first days teach by adding one feature at a time; no separate tutorial.
6. **Every choice has a price.** Something that helps one group costs you with another.
7. **A relaxed mode.** Offer a mode without time pressure.

## Stage 4: build in phases

Use Unity (or the engine the person prefers) with Claude Code doing the programming. Details in `references/build-phases.md`. The rhythm:

- **One phase, one written plan.** Before code, Claude writes `plans/phase-N.md`: goal, files to touch, tasks small enough to finish and test one at a time.
- **Tests first where it counts.** Game rules (money, sales, reputation, saving and loading) live in plain classes with automated tests. Scenes and visuals are checked by playing.
- **Every phase ends playable.** Build, start, play the new part. Write what was checked.
- **An automatic player.** Once the day loop exists, add a test that plays many days unattended and reports where money and reputation end up. It finds balance problems before people do.
- **Fun comes before realism.** Real numbers are the starting point, not the rule. A player who does everything right must be able to make a living in the first month; if the real job is harsher than that, soften it and mark the value **(D)**.
- **A second model checks the first.** Have a second AI review anything the first one produced in bulk, above all translations and long texts, before it goes into the game.
- **Languages from day one.** Keep all text in tables, never in code, so translation later is a data job.
- **Keep the person in charge of taste.** Claude shows screenshots and short recordings; the person decides how it looks and feels.

## Stage 5: assets and licences

Free libraries cover most of what a small simulator needs (furniture, props, textures, sounds, fonts). Before any file enters the project, read its licence and add a row to `licences.md` (`references/asset-licence-table.md`). Prefer licences that allow commercial use without conditions; record the credit line for those that require attribution, and put it in the game's credits. Remove real brand names and logos from models and textures.

If any player-visible content (text, images, voices) was made with AI, the store's AI disclosure applies. Keep a list as you go so the form is easy to fill in.

## Stage 6: demo and store page

`references/demo-and-store-checklist.md` has the full list. In short:

- **The demo is the first days of the game,** around an hour, ending on a hook for what comes next.
- **Measure performance** on the weakest machine you have and write that machine down as the minimum requirement. Lower only after you have measured lower.
- **Open the store page early.** Wishlists collect while you build; the store page, a short trailer and real gameplay screenshots come before launch, not after.
- **Watch real people play the demo,** quietly, and note every place they hesitate. Small fixes (making an important number move, for example) often beat redesigns.
- **Read the store's current rules on the day:** screenshot requirements, capsule art rules, the registration fee, festival dates and conditions. Write each with its source and date.

## What this skill does not promise

A good process does not guarantee sales. Successful simulators combine years of practice, timing and luck. Treat the first demo as the start of the measurement, not the result.
