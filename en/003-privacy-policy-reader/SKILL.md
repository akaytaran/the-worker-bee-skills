---
name: privacy-policy-reader
description: Read the privacy policy (and terms) of any game, app or service and turn it into a one-page report a normal person can act on, what is collected, who receives it, what you agreed to, which rumors are true, and the opt-outs that actually exist. Use when someone asks what a game or app collects, whether it sells or shares their data, what they agreed to by clicking Accept, whether a viral privacy claim is real, or how to opt out, request or delete their data. Quotes the documents; does not give legal advice.
---

# Privacy policy reader

Almost nobody reads the document behind the Accept button, and it usually answers the scary questions in plain sight. This skill reads it for the person, separates what the document says from what people say about it, and ends with one page they can act on.

| Step | What gets done | Where it goes in the report |
|---|---|---|
| 1. Find | The right documents, their dates and versions | "Documents read" |
| 2. Inventory | What is collected, in the document's own categories | "What they collect" |
| 3. Follow | Who receives it: sold, shared, handed over, inherited | "Where it goes" |
| 4. Rights | Legal basis, retention, deletion, arbitration, minors | "What you agreed to" |
| 5. Check claims | Rumors and headlines against the document | "Claims, checked" |
| 6. Act | The opt-outs, requests and settings that exist | "What you can do" |

The result is one file, `privacy-report.md`, built from `references/report-template.md`.

## Ground rules

- **The document is the source.** Every statement in the report points to a line in a named document, quoted word for word where it matters. If the document doesn't say it, the report doesn't either.
- **Mark every claim.** Use four marks: **Documented** (read in the primary document), **Reported** (a secondary source says it), **Estimate** (an analyst or a model), **Unverified** (nobody has shown evidence). Never upgrade a mark because a claim is popular.
- **Date everything.** Policies change. Write the "last updated" date of each document and the date you read it.
- **Not legal advice.** Describe what the text says. Don't tell the person whether it is lawful in their country; point to the regulator or a lawyer if they need that.
- **No scare language.** "Sold or shared with advertising providers" is strong enough as the document writes it. Don't add adjectives.
- **Read the whole thing.** The lines that matter are often in the California / US-state section, the international transfer section and the "aggregated data" paragraph, not at the top.

## Step 1: find the documents

Collect, for the product the person asked about:
1. The privacy policy (often the publisher's group policy, not the studio's or app's own page).
2. The terms of service / EULA (arbitration, monitoring, licences to your content).
3. The data request or "your privacy choices" page.
4. The platform's own policy if there is one in between (console maker, app store, launcher).

Write down who the data controller is (the legal company), the "last updated" date and where each document lives. If the product page links to a parent company's policy, that parent is the one to read. See `references/where-to-look.md`.

## Step 2: inventory

Fill the "What they collect" table using the document's own category names. For each category write: what is in it, whether it is collected automatically or provided by the person, and whether it is collected even without an account. Look specifically for:
- **Open-ended phrases** ("other information and statistics", "such as", "including but not limited to"). Quote them; they set no ceiling.
- **Gameplay / usage data** and how the document defines it.
- **Profile inferences** or similar: guesses derived from other data.
- **Data bought in** from outside (data brokers, platforms, analytics companies) and **cross-device** linking.
- **Sensitive data**: precise location, chat content, voice, government ID, children's data.

## Step 3: follow the data

List every recipient the document names, in the order the person would care about:
1. The corporate group (which company is really in charge).
2. Advertising and analytics partners: what categories are "sold" or "shared" (US-state disclosures usually list these for the last 12 months).
3. Service providers.
4. Governments and police: "when required" vs. "when requested".
5. Buyers in a merger, sale or bankruptcy.
6. Other users (leaderboards, public profiles).
7. Aggregated or de-identified data: what the document allows once data is no longer "personal".

Also note minors (what the document says about users under 18 or 13) and international transfers (which countries' courts and agencies can reach the data).

## Step 4: rights and what was agreed

From the policy and the terms, write down:
- The legal basis the document claims (consent, contract, legitimate interest). Many people assume "I consented"; often most processing doesn't rely on consent at all.
- Retention: a concrete period, or "as long as necessary".
- Deletion: what stays after an account is deleted.
- Monitoring clauses in the terms (anti-cheat, use of the service).
- Arbitration and class-action waivers, who they apply to, and any opt-out window (often 30 days from first acceptance).
- Licences the person grants over their own content.

Use `references/rights-checklist.md`.

## Step 5: check the claims

If the person came because of a rumor, a leak or a headline, check each claim against the documents and public records:
- Is the quoted policy line actually in the policy? Search the current and archived versions.
- Does the named company exist in the publisher's official filings (annual report subsidiary list)?
- Has anyone published documents, code, or network captures?
- What did fact-checkers find?

Write each claim with its mark. Then write the part people usually miss: what the real document already says about the same worry. See `references/claim-check.md`.

## Step 6: act

End with the moves that actually exist for this product, in order of effort:
1. The "Do Not Sell or Share" / "Your privacy choices" link, and whether browser signals (Global Privacy Control) are honoured.
2. A data access or deletion request: where, and the promised response time.
3. In-product and platform privacy and ad settings (check they really exist in the menu before listing them).
4. The arbitration opt-out window, if it is still open.
5. Reading the next Accept screen with this skill.

Only list moves the documents or the product actually offer. If a setting is mentioned but you couldn't find it, say so.

## The report

One page. Short sentences. Every line marked. Use `references/report-template.md`, and finish with the dates of the documents read and a one-line note: "This report describes what the documents say. It is not legal advice."
