# Brief: a fair way to answer, and a way back, told from Vesper's side

*For the Dispatch team regroup · rough draft · not reviewed by engineering · data 29 Jun – 6 Sep 2026*

**The ask:** pick which timing option to test first, and agree the changes below go to design and engineering.

## The person it happens to

**Vesper** flies, de-escalates and handles hazmat in Old Town. Before 4.2, Vesper was asked first for 85% of Old Town callouts (61 of 72). That was about 14 pings a week, and 68 taken out of 83 in the six weeks before.

## What happened to Vesper

- In the week of 10 Aug, 4 of 12 pings were missed. In the six weeks before, 3 were missed. Pings then went 5, 2, 1 a week.
- Since 12 Aug, Old Town work is asked first of Nightwell (32%), Captain Vantage (29%) and The Longcast (26%). Vesper is first for 13%.
- A missed ping costs more than an accepted one earns. Nothing gives points back over time. Our rebuilt estimate ends at 0. It is a simulation from the ping log, not a stored score.
- Vesper's handler hears the buzz through a ceiling, then "by the time he's actually got a thumb on the screen, it's gone".
- Nothing in the app tells Vesper why the offers stopped, or what to do.

## The fixed world

`prototype.html` shows it from Vesper's phone, then as a before and after slide. It runs as a guided story (Next) or free click-through. The timing switch replays one offer under each option. Sliders change the answer and delivery times, so no option is picked by the example.

Vesper is one example: a flight responder in Old Town. The same rule would apply to any responder whose offers fell. The prototype does not show or test it for others.

Five things are fixed in it:

1. **A fair wait.** The timing option the team chooses (below).
2. **Scores ease back.** A quiet responder moves back toward normal over time. The rule is to be set and is not built. This answers the 2019 `TODO` in `history.py`.
3. **Delivery is confirmed.** The phone says "got it", so "my phone never went off" can be checked. A "never confirmed" row shows in the offer log.
4. **Answer times are recorded.** A late answer and a missing offer look different.
5. **Why Vesper is quiet.** Vesper sees the likely reason and what helps, in plain words and without a rank number. A handler view is not built. The prototype shows a mock-up card only: alert at send, "delivered, no answer yet", and "moved on to a nearby responder".

Items 2 to 5 are not in the data today. In the prototype they are marked as illustration or "Needs build".

## The timing options

| Option | What it does | What it should help | What it costs or risks | Evidence |
|---|---|---|---|---|
| **A. Stay at 60s** | No change. | Nothing new. Keeps today's behaviour. | Late answers keep counting as misses. | Missed pings went from 1–3% of pings a week to 13–21% after 12 Aug. The gap after a missed ping fell from about 92s to 62s. |
| **B. Back to 90s** | Restore the 4.1 wait. | Slower answers fit again. | Slower to reach the next responder. It alone does not bring the four back. | Our what-if model keeps the four at about 7–9 pings a week with a revert alone. |
| **C. 60s counted from delivery** | The clock starts when the phone confirms it got the offer. | Delay in the phone no longer counts against the responder. | Needs delivery confirmation, which does not exist yet. In the code, sending to the phone is an empty placeholder. | Untested. We do not know yet whether offers reach phones. |

Whichever option is chosen, scores should be reset or eased back. In the what-if model, a revert with a reset gives about 9, 11, 25 or 40 pings a week for the four, if the revert wins back none, half, three quarters or all of the extra misses. The win-back share is unknown, because the data has no answer times.

## What it fixes, for whom

- **Quiet responders** (Vesper and three others went from about 12 pings a week to 0 or 1): fair time to answer, a visible reason, a route back.
- **Handlers:** they can explain a quiet week and are not guessing.
- **Dispatch:** responders who slip down once are not stuck there.

## Who may lose out

Old Town work is a fixed pool. If a quiet responder recovers, nearby responders' offers may drop. Since 12 Aug, Nightwell, Captain Vantage and The Longcast are first asked for 87% of Old Town callouts between them. The prototype says this in one line. Any recovery rule must be tested offline against this before it ships. How fairness is measured is not decided.

## What it leaves out

- **Why the four missed so much at the start.** Slow answers and offers not arriving are both open.
- **Ranking weights, travel estimates and the console.**
- **Responders who are not quiet.**

## Before anyone ships

- Confirm whether scores are saved. A restart may reset everyone to 0.5 and erase the evidence.
- Test any recovery rule offline first.
- Tell the engineering manager before any value in `config.py` changes. Tell Supply if the availability record changes.

## How we would know it worked

- Vesper is back toward about 14 pings a week, and the other three toward about 12. This is a hope, not a forecast.
- Missed pings are back near 1–3% of pings a week.
- Handlers and responders can say why an offer stopped.

## What we don't know

Answer times for missed pings, delivery logs for 12–14 Aug, and real scores. The scores in the prototype are estimated from the ping log, not stored.

## Still to do before customers

- A full handler console, and who sees which records.
- The full "who picked up the work" row.
- The quiet weeks, then an offer, then an accept sequence.
- Examples for other quiet cases: an aquatic responder, and a quiet responder next to a busy neighbour.
- Whether a miss still costs 0.12, and whether a decline should.
- A "test my phone" check.

## How this was checked

Ten simulated voices (five responders, five handlers) reviewed the prototype over three rounds. This is simulated opinion. Only four handlers were ever interviewed. No responder was.

## Decision needed

1. Which timing option to test first: A, B or C.
2. Whether the "see it" changes (items 3 to 5) go to design first. They change nothing about who gets asked.
