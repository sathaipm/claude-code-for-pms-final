# Stage 6: Simulated review

**Goal:** find what is wrong or missing in the brief and the prototype before the team sees them, by asking simulated people to react.

**Reads:** all earlier files  **Writes:** `04-review.md`  **Ends with:** Gate 4, then a ranked fix list.

The reviewers are a model's guess at how people would react. They are not real feedback. Say so every time you show their results.

## Pick the panel

About ten voices, described by role. Draw them from the evidence in `00-context.md` and `01-evidence.md`.

- **People who would use it.** Different kinds of user, including ones it helps most, ones it helps least, and ones who might lose out.
- **Teams who would build or support it.** For example engineering, design, support, data.
- **Decision makers.** Someone who would approve it, someone who controls budget or priorities.
- **A sceptic on purpose.** One voice whose job is to argue it should not be built.

For each voice, write a short profile from the evidence: role, what they do, what the data says about them, and any quote you have (by role). Where you have no direct evidence for a voice, say "inferred, not interviewed".

Spread the models: roughly three on the strongest model, four on a mid model, three on a light one. Give the strongest to the voices with the hardest or most central view.

## Gate 4

Before any agent runs, show the user: each role, its model, and what material it will read. Say it is the brief and the prototype plus its own profile, and nothing else. Ask: "Run this panel?" **Stop.** Wait for yes. If they change the panel, change it and ask again.

## Round 1: independent

Send each agent its profile and the paths to read: `prototype.html` and `03-brief.md`. Tell them:
- This is a simulated role. It is a fictional or private scenario. Never try to identify real people. Do not write, edit or delete any file. Read only.
- Review as that role. Say which parts are the role's plausible view rather than a quote.
- Under 400 words, short plain sentences:
  1. First reaction, two sentences.
  2. What works (up to 3).
  3. What confuses them, feels wrong, or would not help them (up to 5). For each: which step, the problem, one concrete fix.
  4. For each: when to fix it. BEFORE TEAM, BEFORE CUSTOMERS or LATER.
  5. Anything on the page that is wrong or unsupported.

Run them in parallel.

## Check what they said

Agents get facts wrong. For every factual claim an agent makes, check it against the ledger and the sources. Do not accept it until you have. Where they are wrong, say so in the report and correct it before the next round.

## Round 2: respond to the list

Write one combined list of all issues raised, lettered, each with its fix idea. Group duplicates. Send it to all agents. Ask each to:
1. Give their top 5 to fix BEFORE TEAM, in order, with one clause of why. Up to 3 for BEFORE CUSTOMERS. Say what they would drop.
2. Say where they disagree with another voice or an item.
3. Add anything the list missed (up to 2).
4. End with "ALIGNED" or "NOT ALIGNED: <what blocks you>".

## Round 3: one proposed list

Build one proposed final list from round 2: ordered fixes before the team, a list for before customers, and a list for later. Send it to all. Ask each for "ALIGNED" or "NOT ALIGNED: <one sentence and the smallest change that would fix it>", and any one move up or down. Adopt a small fix that resolves a "not aligned". Stop after three rounds. Report what is still disagreed.

## Write `04-review.md`

- The panel: role and model. Say it is simulated and say who was actually interviewed.
- The ranked list: fix before the team, before customers, later.
- Where they still differ.
- Corrections you made to what an agent claimed.
- A line for each person type that no real person has been asked yet.

Use roles only.

## Then

Ask: "Apply the fixes before the team?" On yes, apply them to `prototype.html` and `03-brief.md`, re-check the numbers and the click-through, and say what changed. Update `status.md`.
