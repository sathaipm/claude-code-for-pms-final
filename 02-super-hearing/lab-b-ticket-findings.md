# What the support tickets show: findings from all 155 tickets

**For:** the Dispatch team · **Source:** `support_tickets` in the Rook database, 29 Jun – 7 Sep 2026, every body read · **Status:** draft, categories are one reader's judgement and not reviewed by engineering

## Executive summary

Before 12 Aug (release 4.2) there were 48 tickets and none were about pings vanishing or going quiet. From 12 Aug there were 107, and 45 of them (42%) are about pings. They fall into two groups with different responders.

- **Offers gone before the responder could answer:** 13 tickets, 9 responders.
- **Far fewer pings than usual:** 30 tickets, only 4 responders. Two of them (Farlight, The Undertow) went from about 12 a week to almost none.
- **Both:** two tickets from the two quietest responders, each describing their first ping in 5–9 days being gone before they could answer.

**What the tickets can show:** who complained, when, and what handlers saw. **What they can't show:** why. They also can't show quiet responders whose handlers didn't write in.

---

## 1. What changed after 12 Aug

| Theme | Before 12 Aug (48 tickets) | From 12 Aug (107 tickets) |
|---|---|---|
| Offer gone before responder could answer | 0 | 13 |
| Quiet: far fewer pings than usual | 0 | 30 |
| Both (first ping in days, then missed) | 0 | 2 |
| Pinged for jobs far from the responder | 6 | 0 |
| Console filters | 2 | 14 |
| Duplicate notifications | 3 | 0 |
| Other ping delivery (no signal, wrong button, older phones, overnight) | 4 | 0 |
| Console usability and feature requests | 22 | 31 |
| Supply, gear, maintenance, billing | 11 | 17 |

Weekly ticket volume was 5–9 through the week of 3 Aug, then 21, 27, 32 and 25.

## 2. Offers gone before the responder could answer (13)
- **Tickets:** 3049, 3051, 3055, 3056, 3060, 3063, 3064, 3073, 3085, 3086, 3099, 3121, 3131.
- **Responders:** The Drift, Captain Vantage, Sgt. Falkirk (2), Ironvale (2), Halfmoon, Nightwell (2), Stormwrack, Cindermark (2), The Longcast.
- **Wording:** "phone buzzed, by the time i unlocked it, gone." Three handlers ask whether there is a set time before it moves on (3055, 3064, 3073), so the ping wait isn't visible to them.
- **Timing:** the first (3049) was filed on release day. Ticket 3051 says it is "not the first time it has happened this year."

## 3. Quiet: far fewer pings than usual (30)
| Responder | Tickets | Pings per week |
|---|---|---|
| Farlight | 10 | about 12 before mid-Aug, then 4, 2, 3, 2; none for 6 days |
| The Undertow | 10 | about 12, then 6, 5, 2, 1 |
| Corporal Ashgrove | 5 | about 10, then 6–7 |
| Halfmoon | 5 | about 11, then 7–8 |

- Handlers say availability and tags are set correctly and nothing looks wrong on their side.
- Farlight and The Undertow each asked their handler whether they are still in the system (3128, 3129).
- First quiet ticket: 17 Aug (3068).

## 4. Both: first ping in days, then missed (2)
Ticket 3118 (Farlight, first ping in 5 days) and 3148 (The Undertow, first in 9 days). Each was gone before the responder could answer.

## 5. Before 12 Aug: other ping-related tickets
- **Pinged for far-away jobs (6):** 3005, 3014, 3017, 3034, 3036, 3048. Wording such as "a good forty minutes from where he lives." This is the clearest written evidence in the data for why 4.2 weighted proximity more.
- **Duplicate notifications (3):** 3008, 3020, 3047. These match the duplicate-push fix in 4.2.
- **Other ping delivery (4):** 3012, 3018, 3039, 3040 (overnight pings, no signal, pressed the wrong button, older phones).

## 6. Console filters (16)
Two requests before 12 Aug (3006, 3015) and 14 tickets after. A few are thanks (3070, 3108). Others report filters resetting after an update without warning (3052, 3072, 3080, 3142) or showing the wrong person's filters on shared computers.

## 7. Everything else
- **Console usability and requests (53):** dark mode (4), small status badges, sign-outs, detail panel covering the map, shortcuts, alert sounds, screen reader support, handover notes, training for new handlers, and more.
- **Supply, gear, maintenance, billing (28):** requisitions waiting on approval, vest plates, back-ordered masks, boot resoles, maintenance booked on a bad day, billing errors.

## 8. Things worth noting
- **The timing is sharp.** No vanishing or quiet ticket appears before 12 Aug. Handlers date the quiet drop to "mid August."
- **Quiet and fast-vanishing are mostly different responders.** Only Halfmoon appears in both groups, apart from the two "first ping" cases.
- **A handler says The Undertow is based right by a clock tower job** (3048, 11 Aug), yet The Undertow is now one of the two quietest responders. Proximity alone may not explain who is quiet.

## 9. Limits
- Categories are my reading of each ticket. Some could fit two themes.
- Tickets show who complained, not why.
- Responders who are quiet but whose handlers didn't write in don't appear.
- The two release changes (60s ping wait and the ranking weights) shipped together, so the tickets can't separate them.

## 10. Open questions
1. What do the `pings` table and weekly numbers show for Farlight, The Undertow, Corporal Ashgrove and Halfmoon before and after 12 Aug?
2. Where are those four responders based, and where were incidents happening?
3. Are the 13 "gone before answering" cases pings that were missed at 60 seconds, or pings the responder never received?
