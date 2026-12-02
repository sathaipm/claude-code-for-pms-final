# Dispatch PM onboarding plan (first 30 days) — DRAFT

*Built from the Rook wiki (About Rook, Glossary, Team directory, Releases, Q3 roadmap, product briefs, the 4.2 comments), Priya's handover and the dispatch-routing code. Draft for the PM to edit; nobody has reviewed it.*

## Goal for the first month
Understand how Dispatch decides who gets pinged, establish what actually happened to acceptance after 4.2 using real numbers, and agree with the Director of Product what you are committed to.

## Week 1: Learn the product and the people
| Do | With | Why |
|---|---|---|
| Read the ping description (`how-dispatch-decides-who-gets-pinged.md`) and walk the staff engineer through it | Wen Li (Staff Engineer) | Priya says there is no good document, only a conversation. Confirm what I wrote is right. |
| Ask the open 4.2 question: should the ranking change apply to responders who've been turning jobs down? Was that a decision? | Wen Li, Marcus Oyelaran | Raised 14 Aug, no answer on the page. |
| Intro and standing 15 minutes | Nadia Hoffmann (Support Lead) | Hears handler complaints first. Has the ticket breakdown ready. |
| Intro; agree how to get real numbers | Marcus Oyelaran (Eng Manager), Ravi Menon (Data Analyst) | Marcus is your first stop for anything unclear. Ravi reports weekly on how often responders take pings. |
| Intro | Helen Achebe (Director of Product) | Your director. See Week 2. |
| Learn the vocabulary: ping, taken, turned down, missed, ping wait, acceptance rate, time-to-accept, coverage gap | Glossary | Several terms mean something specific at Rook. |

## Week 2: Get the facts on 4.2
- **Get the real weekly numbers from Ravi:** acceptance rate and time-to-accept, before and after 12 Aug, with taken, turned down and missed shown separately. Ask for the same weeks in earlier years, to test the seasonal explanation.
- **Get the support ticket breakdown from Nadia:** the "phone never goes off" and "gone before I could answer" split, over time.
- **Understand the two changes separately:** the ranking weights (proximity 0.45→0.60, recent acceptance 0.40→0.25) and the ping wait (90s→60s). Both shipped together, so ask whether the data can tell them apart.
- **Read the customer interviews** (Customer interviews database in the wiki). Sofia Marino ran them.
- **Write down what you know and what you don't.** Priya's view (seasonal) and the support lead's view (the 60s cut explains one theme) are opinions until the numbers are in.

## Week 3: Commitments and priorities
- **With Helen Achebe:** go through the Q3 roadmap and decide which items are still commitments. Specifically:
  - Availability Confidence is marked Committed for 4.2 but isn't in the 4.2 release notes.
  - Ping timeout tuning is marked Committed for 4.2. Confirm whether the 90→60s cut was that item or only part of it.
  - Requisition approval chains is Committed for 4.3. It is a Supply item and its brief has grown well beyond its first ask.
  - Handler phone app and shared cover are Q4 explorations.
- **Don't spend time on** console filter persistence tickets. Priya calls them cosmetic noise.

## Week 4: Share a view
- Write a short note for Marcus, Helen and Nadia: what the data shows about 4.2, what is still unknown, and what you propose to do next.
- Decide with engineering whether any change to the ranking or the ping wait is warranted. Per `config.py`, tell the engineering manager before changing any tuning value.
- Put the ping description in the wiki after Wen Li has reviewed it.

## Things to keep in mind
- **Supply depends on Dispatch.** Rook Supply reads the responder availability record. Tell the Supply team before changing its shape.
- **Responder identity.** Rook never stores real identities. Don't design anything that assumes it does, and don't try to work out who anyone is.
- **Your window.** Priya's advice: arriving without attachment to past decisions is an advantage that wears off in the first month.

## Open questions to resolve
1. Was the 4.2 ranking change meant to apply to responders who have been declining? (Marcus, Wen Li)
2. What do the real weekly acceptance numbers show since 12 Aug, compared with earlier Augusts? (Ravi)
3. Which Q3 items are still commitments? (Helen)
4. Missed pings and turned-down pings are recorded separately in the glossary, but both lower the acceptance score in code. Intended? (Wen Li)
