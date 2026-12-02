# What went wrong with 4.2? Investigation plan — DRAFT

**For:** the Dispatch team. **Scope:** investigation only. **Done when:** each candidate cause has evidence for or against it. Not time-boxed.

**What we know (from the wiki, code and changelog):** 4.2 shipped 12 Aug 2026. Pings taken fell and support tickets rose to about 3x normal from 12 Aug. Tickets fall into two themes: the phone never goes off, and the ping is gone before the responder can answer. 4.2 changed the ranking weights (proximity 0.45→0.60, recent acceptance 0.40→0.25) and cut the ping wait from 90s to 60s in the same release. No real weekly acceptance numbers have been shared yet.

## Candidate causes
All are open. None is assumed.

| # | Candidate | Would be supported by | Would be ruled out by | Where to look |
|---|---|---|---|---|
| 1 | **Seasonal dip.** August is always soft. | Similar drop in August of earlier years, at the same size | Earlier Augusts show no comparable drop | Weekly numbers from the data analyst for prior years. The database only covers 29 Jun–6 Sep 2026, so it can't show this alone. |
| 2 | **60s ping wait.** Responders can't answer in time. | More missed pings after 12 Aug; fewer answers arriving between 60 and 90s before; the "gone before I could answer" tickets | Missed pings flat after 12 Aug | `pings` (outcome, times); `support_tickets`; the glossary separates missed from turned down |
| 3 | **Ranking weights.** Proximity up, acceptance history down. | Different responders at the top of the list; pings concentrating on fewer responders; some responders pinged far less | Same responders pinged at the same rates before and after | `pings`, `responders`, `callouts`; `routing.py`, `config.py` |
| 4 | **Declined and missed pings pull responders down the list.** A decline costs 0.12 and an accept earns 0.08; a miss counts as a decline; the score never fades. | Responders who missed pings after 12 Aug are pinged less afterwards | Pings per responder don't follow their earlier misses | `pings` over time per responder; `history.py`; the engineering manager's open question on how the change treats decliners |
| 5 | **Travel-time estimates differ from real travel times.** Proximity now carries more weight. | Large gaps between estimated and actual minutes for some responders or areas | Estimates close to actual everywhere | `travel_times` (estimated vs actual) |
| 6 | **Phones not getting pings.** "Phone never goes off" is the larger ticket theme. | Pings recorded as sent but never opened; tickets clustered on certain devices or handlers | Delivery fine; pings reach phones | `pings`; `support_tickets`; 4.1 push reliability and 4.2 duplicate-notification fix notes |
| 7 | **The measure itself.** Acceptance rate may be moving for reasons that aren't about responders. | Rate shifts with the mix of callouts, regions or capabilities | Rate moves with the mix held fixed | `callouts` by region and capability; the data analyst's definition of the weekly figure |

## Steps
1. Get the weekly numbers (acceptance rate, time-to-accept; taken, turned down and missed shown separately) from the data analyst, before and after 12 Aug and for earlier years (candidate 1, 7).
2. Get the ticket breakdown by theme from the support lead (2, 6).
3. Compare pings before and after 12 Aug in the database: missed vs turned down, and pings per responder (2, 3, 4).
4. Check estimated vs actual travel time in `travel_times` (5).
5. Ask the staff engineer to confirm how ranking and history behave for responders who decline or miss (3, 4), and whether the 14 Aug question was ever settled.
6. Record for each candidate: evidence found, which way it points, how sure we are.

## Notes
- The 90→60s cut and the weight change shipped together, so for any drop we can't tell yet which caused it. Candidates 2 and 3 need to be separated in the data.
- Tuning values in `config.py` should not change without telling the engineering manager.
- Responder identities are never stored, and nothing here should try to find them.
