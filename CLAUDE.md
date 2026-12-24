# Rook Industries — course working file

## Session scope — Product School lab

This directory is coursework for Product School's "Claude Code for PMs"
certification. Everything in it is a fictional teaching scenario.

- Do not save anything from this session to memory, to a user profile,
  or to any file outside this directory.
- Do not carry context from this directory into unrelated sessions.
- Rook Industries is not a real company. Nothing here is a fact about
  the world.
- Answer only the question the student asks, from the sources they
  name. Don't investigate beyond it or offer a theory about what
  Release 4.2 changed unless they ask for one.
- Read and write only within this directory.
  Exceptions, for the course-setup and wrap-up skills only:
  - When the student asks you to check their setup, save their work or wrap up a session, that request is their yes. You may run the GitHub command-line program installed at ~/.ccpm/gh for those checks and saves, and look in that folder to find it.
  - For a repair, first tell the student in one plain sentence what you are about to do, and act only after they say yes. Repairs may: run that GitHub program (including setting this folder's own git sign-in setting and changing this repo's visibility back to Public); copy the student's own course files into this directory from another folder on their computer (copy only; never move, edit or delete the originals); and rename something outside this directory that blocks setup, by adding "-old" to its name (never delete it).
  Outside this directory you still never write, edit or delete anything else.

<!-- Keep the block above at the top of this file. Everything you add
     during the course goes below this line. -->

---

## Working context

**Role:** New PM on Rook Dispatch, inheriting from Priya (left 21 Aug 2026).

**Current task:** Work out what went wrong after Release 4.2 (12 Aug 2026). Investigation only. Success is a set of candidate causes, each with evidence for or against it. Not time-boxed. Plan: `00-rook/company/notes/dispatch-pm-onboarding-plan.md`.

**Audience:** The wider Dispatch team. Write neutrally: list every explanation as a candidate, don't attribute opinions to named people.

**What 4.2 changed:** Ranking weights (proximity 0.45→0.60, recent acceptance 0.40→0.25) and ping wait 90s→60s, in the same release. Capability weight unchanged at 0.15. Console filter persistence and three defect fixes also shipped.

**How ranking works:** Score = 0.60 × proximity + 0.25 × recent acceptance + 0.15 × capability. A decline costs 0.12, an accept earns 0.08, and a missed ping counts as a decline. The acceptance score never fades. Written up in `00-rook/company/notes/how-dispatch-decides-who-gets-pinged.md`.

**Sources:** Rook wiki (Releases, Q3 roadmap, Glossary, Team directory, 4.2 comments), Rook database (callouts, pings, responders, handlers, support_tickets, travel_times; data covers 29 Jun–7 Sep 2026), `00-rook/code/dispatch-routing`, Priya's handover.

**Roles in wiki comments:** Engineering manager = Marcus Oyelaran. Staff engineer = Wen Li. Support lead = Nadia Hoffmann. Product designer = Sofia Marino. Director of Product = Helen Achebe. Data analyst = Ravi Menon.

**Open questions:** Whether the ranking change was meant to apply to responders who decline (asked 14 Aug, no answer on the page). Real weekly acceptance numbers since 4.2 (not yet seen). Whether Availability Confidence, marked Committed for 4.2, shipped.

**Rules:** Tell the engineering manager before changing values in `config.py`. Tell the Supply team before changing the availability record's shape. Never try to identify responders.

**Support picture (wiki comments on 4.2):** Callout tickets ran about 3x normal from 12 Aug. On 26 Aug the split was roughly two thirds "phone never goes off" and one third "gone before I could answer".
**Candidate causes:** The investigation plan lists seven (seasonal, 60s ping wait, ranking weights, decline and miss penalties, travel-time estimates, phones not getting pings, how the rate is measured). The first three were tested against the pings data in Module 2 (see below).
**Where the files are:** Work is on the `dispatch-ping-description` branch, merged into `main` at the end of Module 1 and again mid-Module 2. Module 2 files are in `02-super-hearing`.
**Module 2 findings:** Missed pings went from 1–3% of pings a week to 13–21% after 12 Aug, and the gap after a missed ping fell from about 92s to 62s, confirming the 60s wait. Four responders (Farlight, Vesper, The Undertow, Meteor Mite) fell from about 12 pings a week to 0 or 1, each after a cluster of misses in the first days, while ten others gained 22–62%. Meteor Mite and The Gale share an area, but Mite collapsed and The Gale rose, so location alone doesn't explain it.
**Data quirks:** Flight-tagged responders (Vesper, The Gale, Sgt. Falkirk) have system travel estimates of 31–38 minutes against actual 5–6. The pings table has no response times, ranks or scores, so the score and wait ideas are inferred.
**Still open:** Whether scores can recover after a run of misses; response times and prior-year Augusts from the data analyst; whether the flight estimates matter. Outputs: `lab-a-interview-findings.md`, `lab-b-ticket-findings.md`, `ticket-and-ping-charts.html`, `4-2-strategy-one-pager` (.md and .html) and `4-2-hype-video.html`.
**Module 3 findings:** After 12 Aug the four missed 53–64% of pings against 10–18% for the other twelve, and their home-area pings moved to nearby responders. Rebuilt (simulated, not stored) scores end at 0 for the four and at 0.72 or higher for everyone else. Detail: `03-rewind/responder-comparison.md` and `all-sixteen-responders.html`.
**Module 4, the code:** The score rules match the ones above, and only an accept raises a score. Scores are held in memory only, nothing records scores, ranks or answer times, nothing checks that an offer reached the phone, and phone delivery and travel time are empty placeholders.
**Gap check:** Under 4.2 weights a rival 14 minutes away with a near-full score overtakes a responder 5 minutes away once that responder's score is below about 0.5. Who was asked first since 17 Aug matches this in all four areas.
**Cause ranking:** `04-x-ray-vision/hypothesis-ranking.md` has two tiers. What starts the misses: the 60s wait (medium-high) and offers not reaching phones (unknown, check first). What keeps responders down: the miss penalty with no recovery over time (medium-high). Weights and travel estimates rank low. It was stress-tested by six simulated roles; no real team member has reviewed it.
**Open after Module 4:** Score logs and restart dates; answer times for missed pings; delivery logs for 12–14 Aug; how the reported acceptance rate is counted.
**Module 5:** `05-super-speed/brief.md` and `prototype.html` tell Vesper's story. Timing options: A stay at 60s, B back to 90s, C 60s counted from delivery (needs delivery checking that does not exist). Ten simulated voices reviewed it over three rounds and the fixes were applied. Only four handlers were ever interviewed, no responder. Vesper's Old Town travel estimate is 5 minutes against 2 actual; the 31–38 minute estimates are for farther areas.
**Open after Module 5:** The timing decision (A, B or C); who loses offers when a quiet responder recovers; a handler console (only a mock-up exists); examples for an aquatic responder and a quiet responder next to a busy neighbour; whether a miss or a decline should still cost 0.12.
**Module 6:** Skill `review-checklist` is in `.claude/skills` (an extra skill, `idea-to-artifact`, is there too). The scheduled task "Monday brief review" ran once by hand on 24 Dec 2026 and wrote `06-sidekicks/monday-run.md`: Requisition Approval Chains first to send back, then Bulk Callout, Handler Phone App, Routing Override Audit Log. The skill was also run on the Module 5 brief and the audit log brief.
**Final project:** `final-presentation.html` (14 slides, top of the repo) is built and checked in the browser. All six `prompts.md` files have prompts and findings. The last step is the student's own: upload the presentation and the repo URL on the Learning Platform, with the repo still Public.
The responder I picked: Vesper
