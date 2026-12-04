# What handlers told us about pings: findings from the September interviews

**For:** the Dispatch team · **Source:** four recorded handler interviews, 2–5 Sep 2026 (Rook wiki, Customer interviews) · **Status:** draft, not reviewed by engineering

## Executive summary

Four handlers were interviewed about the console redesign. Three of them also described, unprompted or when asked for anything else, offers moving on before their responder could act on them. Two described very uneven workloads: some responders go quiet while others get everything.

**What we can say**
- Handlers see two symptoms: offers that vanish too quickly, and work that is lopsided between responders.
- Two release changes could plausibly produce them. Both shipped together on 12 Aug: the ping wait cut from 90s to 60s, and the ranking shifted toward proximity and away from recent acceptance.
- Handlers can't tell from the console why a responder is busy, quiet or passed over.

**What we can't say**
- Whether either symptom is new. One handler says it also happened earlier this year.
- Which change caused what. The interviews can't separate the 60s wait from the ranking change, or either from a seasonal dip.
- How common it is. Four handlers, second-hand accounts, few dates, no counts. The interviews were about the console and nobody was asked about 4.2.

**Suggested next step:** test the candidates below against the `pings` data before drawing conclusions.

---

## 1. Findings

### Finding 1: Offers move on before responders can act
*Evidence strength: moderate.*
- **Mr. Ambrose (Captain Vantage):** the responder was "halfway into the suit" when the offer went elsewhere, about two weeks before 2 Sep. Slower responses used to still win the job more often than not, and "lately that doesn't seem to hold." He says it wasn't the first time this year.
- **Aunt Dot (Vesper):** the phone buzzes, the responder comes downstairs, and "by the time he's actually got a thumb on the screen, it's gone." More than it used to, and he loses more often than he wins.
- **Halloran (Sgt. Bulwark):** mentioned at the end, when asked if there was anything else, that a callout went elsewhere before Bulwark "had his boots on," sometime in August. He didn't think much of it.
- **Candidate explanation:** the 60s ping wait. Aunt Dot's account (a buzz, a shout upstairs, a trip downstairs) describes a delay that fits inside 90 seconds but not always inside 60.

### Finding 2: Work is lopsided between responders
*Evidence strength: weak to moderate.*
- **Kip (Meteor Mite and The Gale):** in one week Meteor Mite got nothing and asked if something was broken, while The Gale "hasn't stopped." Kip says it felt different from usual lumpiness: "all the way to one side or all the way to the other, no middle."
- **Aunt Dot:** describes stretches where the phone "just sits there." This came after the interviewer asked directly about quiet weeks.
- **Candidate explanations:**
  - Proximity now weighs more (0.45→0.60) and recent acceptance less (0.40→0.25), which could concentrate offers on whoever is nearest where incidents happen. Kip says the two responders are in the same city, but proximity is travel time per responder and area, so that doesn't rule it out.
  - A missed ping counts as a decline and lowers a responder's score, and the score never fades. This could be a secondary amplifier.

### Finding 3: The two symptoms may be connected
*Evidence strength: weak. This is an inference, not something handlers said.*
Aunt Dot describes both and says she had never put them side by side. If responders who miss offers drop down the ranking, the same mechanism could explain both. Only the ping data can test this.

### Finding 4: Handlers can't see why
*Evidence strength: moderate.*
Ambrose learned the offer had gone from his responder, not the console. Aunt Dot relies on hearing a buzz through a ceiling. Kip says nothing on screen helps him make sense of why two cards tell such different stories. This isn't a cause of the symptoms, but it is why handlers can't explain them.

---

## 2. Summary by handler

| Handler (responder) | Interview date | Described | Dated after 12 Aug? |
|---|---|---|---|
| Mr. Ambrose (Captain Vantage) | 2 Sep | Offer gone while getting ready; slower responses used to win | Yes, about 19 Aug |
| Aunt Dot (Vesper) | 3 Sep | Offers gone before answering; quiet stretches | No date given |
| Kip (Meteor Mite, The Gale) | 4 Sep | One responder quiet, the other non-stop | "All week", no date |
| Halloran (Sgt. Bulwark) | 5 Sep | One offer gone before boots on | "Sometime in August" |

---

## 3. Candidate explanations and how to test them

| # | Candidate | What would support it | What would rule it out | Where to look |
|---|---|---|---|---|
| A | 60s ping wait | More missed pings after 12 Aug; fewer accepts arriving between 60 and 90 seconds | Missed pings flat after 12 Aug | `pings` |
| B | Ranking weights concentrate offers | Offers going to fewer responders after 12 Aug | Offers spread the same as before | `pings`, `responders`, `callouts` |
| C | Miss penalty compounds | Responders who missed offers are pinged less afterwards | Pings per responder don't follow earlier misses | `pings` over time |
| D | Seasonal dip | Similar drop in earlier Augusts | No comparable drop earlier | Prior-year weekly numbers from the data analyst |
| E | Problem predates 4.2 | Same patterns before 12 Aug | Patterns start on 12 Aug | `pings`, `support_tickets` from 29 Jun |

---

## 4. Limits of this evidence
- **Small, second-hand sample.** Four handlers describing what their responders told them. No responders were interviewed.
- **Not about 4.2.** Recorded for the console redesign. The ping stories came up as asides and one was prompted by a leading question.
- **Few dates and no numbers.** Only two examples can be placed after 12 Aug.
- **A prior occurrence.** One handler says an offer vanished before this year's release too.
- **Tickets differ.** Support reported about two thirds of tickets as "phone never goes off" and one third as "gone before I could answer" (26 Aug). Among the interviews, "gone before I could answer" is the more common account. Four interviews are too few to read much into this.
- **Some responders may be unaffected.** Halloran calls Bulwark steady and mostly doesn't use the console.

## 5. Open questions
1. Was the 4.2 ranking change meant to apply to responders who decline? (Asked 14 Aug, no answer on the page.)
2. What do the real weekly acceptance, missed and turned-down numbers show before and after 12 Aug?
3. Did these symptoms exist before 4.2, and how often?
4. Can we separate the 60s wait from the ranking change in the data?
