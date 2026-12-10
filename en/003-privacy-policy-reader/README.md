<img src="../../assets/skill-003-privacy-policy-reader-cover.png" alt="Skill 003 cover: privacy policy reader" width="150" align="right">

# Skill 003 · privacy-policy-reader

**English** · [Türkçe](../../tr/003-gizlilik-politikasi-okuyucu) · [All skills](../../README.md)

**Find out what a game or app really collects, who it goes to, and what you agreed to, on one page, straight from the document behind the Accept button.**

<br clear="right">

<img src="../../assets/skill-003-comic-strip.jpg" alt="Comic strip: GTA 6 wouldn't start until I hit Accept. What did I just agree to? So Claude read every line of it, and put it on one page." width="100%">

## What you end up with

Run the skill on any game, app or service and Claude reads its privacy policy and terms for you. You get one file:

| Section of `privacy-report.md` | What's in it |
|---|---|
| Documents read | Which documents, which company is really in charge, their dates |
| What they collect | Every category in the document's own words, with the open-ended phrases quoted |
| Where it goes | Advertisers, the corporate group, governments, buyers in a merger, aggregated data |
| What you agreed to | Legal basis, retention, deletion, monitoring, arbitration, minors |
| Claims, checked | The rumor you heard, held against the document and public records |
| What you can do | The opt-outs, data requests and settings that actually exist |

**The one rule:** every line points to the document. Each claim carries a mark: **Documented**, **Reported**, **Estimate** or **Unverified**. If the document doesn't say it, the report doesn't either.

## How it works

<img src="../../assets/skill-003-six-steps.jpg" alt="Six comic panels: find, inventory, follow, rights, check, act" width="100%">

1. **Find.** The right privacy policy (often the publisher's group policy), the terms, the data request page and the platform's policy, with their dates.
2. **Inventory.** What is collected, category by category, and what is collected even without an account. Open-ended phrases are quoted.
3. **Follow.** Who receives it: sold or shared with advertisers, handed to governments "when required" or "when requested", passed on in a merger, or released once it is "aggregated".
4. **Rights.** What you actually agreed to: legal basis, retention, deletion, monitoring, arbitration and its opt-out window, rules for minors.
5. **Check.** Viral claims against the document, company filings and fact-checks. Then what the real document already says about the same worry.
6. **Act.** Only the moves that exist: "Do Not Sell or Share", data access and deletion requests, in-game and console settings.

## Get started

1. **Download the skill:** [privacy-policy-reader.zip](../../dist/privacy-policy-reader.zip)
2. **Add it to Claude:**
   - **Claude app:** Settings → Capabilities → Skills → upload the zip.
   - **Claude Code:** unzip it into `~/.claude/skills/`.
3. **Start a new chat and name the game or app**, for example:

   > I just started GTA 6 and clicked Accept on the privacy policy. What did I agree to? Give me the one-page report.

Claude reads [`SKILL.md`](SKILL.md) and the files in [`references/`](references) and leads from there.

## From the video

<a href="https://www.youtube.com/@the-workerbee"><img src="../../assets/video-003-cover.jpg" alt="Watch on YouTube: GTA 6 Is Keeping a File on You. Think Twice Before You Rob." width="420" align="left"></a>

▶ **[GTA 6 Is Keeping a File on You. Think Twice Before You Rob.](https://www.youtube.com/@the-workerbee)**

Iraq banned GTA 6 and a viral "Lens" leak claimed the game profiles its players. I couldn't verify the leak, so I read the policy everyone clicked Accept on. It says plenty on its own.

**One policy · 9 data categories · 7 kinds of recipient · 4 things you can do today.**

<br clear="left">

## Files in this skill

| File | Use |
|---|---|
| [`SKILL.md`](SKILL.md) | The method, step by step |
| [`references/report-template.md`](references/report-template.md) | The one-page report |
| [`references/where-to-look.md`](references/where-to-look.md) | Where the important lines hide |
| [`references/rights-checklist.md`](references/rights-checklist.md) | Rights and agreement checklist |
| [`references/claim-check.md`](references/claim-check.md) | Checking a viral claim |

The report describes what the documents say. It is not legal advice.

---

Free and open source. If it saves you time, a ⭐ on [the repository](https://github.com/akaytaran/the-worker-bee-skills) keeps the bee working. More on [The Worker Bee](https://www.youtube.com/@the-workerbee).
