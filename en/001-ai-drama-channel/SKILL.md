---
name: ai-drama-channel
description: Prepare an AI-generated drama or short-film channel for YouTube, from "is this worth starting" to a published first episode. Use when someone wants to start an AI drama, AI series, AI short film or vertical micro-drama channel, asks how AI drama videos are made, wants a series bible, character sheets, a shot list or a production budget for AI video, or asks whether such a channel can earn money and stay monetised. Works with any image and video model; it plans, prices and checks the work rather than assuming a particular tool.
---

# AI drama channel: from idea to first episode

AI drama is cheap to imagine and expensive to render. Most of the money is lost in two places: starting without checking what typical channels earn, and generating video before the story, the cast and the shot list are fixed. This skill puts the cheap decisions first and the paid generation last.

It runs in six stages. Each stage ends with a file the person keeps, so the work can stop and resume at any point.

| Stage | What gets decided | File it leaves |
|---|---|---|
| 1. Reality check | Whether to start, and in which format | `verdict.md` |
| 2. Series bible | Story, cast, world, rules that never change | `bible.md` |
| 3. Reference set | One fixed look per character and place | `references/` images + `cast.md` |
| 4. Episode and shot list | Every shot, priced before it is made | `episode-01.md` |
| 5. Production | Draft cheap, finish once | clips + `ledger.csv` |
| 6. Publish | Disclosure, metadata, evidence | `publish.md` + evidence folder |

## Ground rules

- **Ask before spending.** Before any paid generation, show the quoted cost for that batch and wait for a yes. Read the price from the tool at that moment; credit prices and model prices change often, so never reuse a number from memory or from a tutorial.
- **Measure, don't guess.** Earnings figures, prices and policy rules are read from their source on the day and written down with the date. If something could not be checked, write "not checked", not an estimate.
- **The person writes the idea.** The premise, the characters' wants and the twist come from the person; the model develops and formats them. A channel that is visibly one person's work is also the safer position under the platform's rules (stage 6).
- **Nobody real.** No real people's faces or voices, no existing series, characters or music. Invented cast only.
- **Label it.** Realistic AI-generated scenes are disclosed as altered content on upload. This is a rule of the platform, not a style choice.

## Stage 1: reality check

Do this before writing anything. Follow `references/reality-check.md` and fill in `references/reality-check-worksheet.md`.

In short: measure search demand, sample channels created after the trend began, take the **median** estimated earnings (not the average, not the winners), split by format (short vertical episodes versus long episodes), and put a production receipt next to each. The verdict per format is **skip**, **wait** or **worth it**.

Two outcomes need saying out loud:

- If the typical channel in a format spends more than it earns, say so and stop unless the person has a reason other than ad income (a client, a product, a platform deal, practice).
- Ad income only exists after the platform accepts the channel into its partner programme, and acceptance is not guaranteed. Budget as if the first episodes earn nothing.

## Stage 2: series bible

One file that every later prompt is built from. Use `references/series-bible-template.md`. It fixes:

- **Premise in one sentence** a stranger understands in a second: who wants what, and what stands in the way.
- **Engine of the series:** the question that stays open across episodes, and what new obstacle or person each episode adds.
- **Cast:** for each character a name, a want, a flaw, a fixed appearance (face, hair, build, one signature outfit) and a **voice description** (age, pace, tone, accent described phonetically). The voice description is copied into every scene that character speaks in.
- **World:** the three to five places the story returns to, each described once.
- **Unchanging facts:** anything that must never drift (a scar, a ring, who knows the secret).
- **Variety plan:** the next two or three story types the channel will use. A channel whose every video is the same template with new names is what platforms call repetitive content; plan the variation now.

Keep the format decision from stage 1 at the top of the bible (aspect ratio, episode length, episodes per week). A realistic schedule matters: a publishing pace no person could keep reads as automation.

## Stage 3: reference set

Consistency comes from references, not from longer prompts. Details in `references/reference-set.md`. The essentials:

- One **character sheet** per character on a plain neutral background: full body front, full body back, face close-up. Keep exactly one clear face as the face reference so the model is never choosing between two.
- Separate close-up references for details that matter to the plot (jewellery, a tattoo, a prop).
- Each **location** from a three-quarter angle rather than flat-on, so new camera positions stay believable. For a one-off place, pass the main location as a style reference.
- Give every reference a short fixed name and use that same name in every prompt for the rest of the series. Record names and file paths in `cast.md`.

Images are far cheaper than video. Approve the whole reference set with the person before any video is generated.

## Stage 4: episode and shot list

Write the episode in four beats, then break it into shots. Template in `references/shot-list-template.md`.

1. **Hook:** open on the hardest moment of the episode, a few seconds, before any setup.
2. **Context:** who and where, with an emotional rise or fall every 20 to 30 seconds.
3. **Escalation:** the turn nobody expected, or a new person entering.
4. **Cliffhanger:** cut at the moment the answer is about to arrive.

Shot rules that save money and retakes:

- One action per shot, three to five seconds each.
- A speaking shot is a single-person close-up. A two-person conversation is two close-ups cut back and forth.
- **Reaction shots are their own shots.** At each key moment add a shot that is only a face reacting, and describe the feeling concretely ("as if seeing something she has never seen in her life") rather than naming it ("surprised"). Acting is what viewers stay for.
- Every shot row carries: duration, references used (by name), action, line and speaker, camera, and the prompt.

Then **price the list before making it**: seconds per model and resolution, times the price read from the tool today. Add a line for retakes (start with one retake in three shots and replace it with the real rate after the first episode). Show the total and get approval.

## Stage 5: production

- **Draft first.** Generate the episode once on the cheapest setting that still shows acting and continuity. Judge emotion and story there. Move a shot to the final model and resolution only after it works as a draft.
- **Retake with a reason.** When a shot fails, write down what was wrong and change the prompt or the reference accordingly; never press generate again unchanged.
- **Log every generation** in `ledger.csv`: date, shot, model, resolution, seconds, cost, kept or discarded. The ledger gives the true cost per finished minute, which replaces the estimate from stage 4 for the next episode.
- **Edit plainly:** hard cuts between shots, large centred captions (many viewers watch muted), sound effects and music you hold a licence for, and a last frame that points to the next episode. Upscale at the end if the final resolution was generated lower.

Watch the finished episode from start to finish with the person before upload. Check names, faces and outfits against `cast.md`.

## Stage 6: publish and stay monetisable

Follow `references/publish-and-policy.md`. It covers the altered-content disclosure, title and thumbnail, playlist per series, chapters, captions and translations, scheduling, and the habits that keep a channel inside the platform's originality rules:

- a real person visible behind the channel (name, About text, how it is made),
- an **evidence folder** per episode (bible, shot list, ledger, drafts) showing human authorship,
- varied stories rather than one template,
- nothing that leans on humiliation or distress for effect.

Read the platform's current policy pages before the first upload and note the date in `publish.md`. Rules in this area have changed several times.

## After the first episode

Compare the ledger with the stage 1 receipt. If the real cost per minute is higher than the receipt assumed, redo the verdict with the real number. Decide the stop rule now, with the person: how many episodes or how much money before the format is changed or the series ends.
