# What went wrong after 4.2: causes ranked by evidence

*Rook Dispatch · draft for the Dispatch team · pings 29 Jun – 6 Sep 2026, support tickets, routing code · not reviewed by engineering*

## Ranking

| Rank | Hypothesis | Evidence for | Gap or evidence against | Confidence |
|---|---|---|---|---|
| 1 | **60-second wait** raised missed pings | Misses went from 1–3% to 13–21% of pings a week. The shorter wait shows in the data. Tickets say "gone before I could answer." | No answer times | **High** for the extra misses |
| 2 | **Miss penalty with no recovery** kept four responders down | The four took only 18–29% of pings after 12 Aug. Their pings moved to the rivals the score formula predicts. The code confirms the rules. | Scores are rebuilt, not real | **Medium-high** |
| 3 | **Phones not getting pings** started the early misses | The four's misses came in tight early clusters. The code would score a failed delivery as a miss. | No delivery logs. A silent phone also fits rank 2. | **Unknown**, untested |
| 4 | **Seasonal or lower demand** | Fits the dips for Corporal Ashgrove and Halfmoon | Too small to explain the four. No prior-year August. | **Medium** for the dips only |
| 5 | **New ranking weights** | Distance now counts for more | The old weights would have let rivals overtake even sooner | **Low** for the four's collapse |
| 6 | **Wrong travel-time estimates** | Large errors for the three flight-tagged responders | Two of the three gained pings. Home-area estimates are close. | **Low** |
| 7 | **How the acceptance rate is measured** | The code treats a miss like a decline | We haven't seen how the reported rate is counted | **Not tested** |

**How the top ones fit together:** the shorter wait likely caused more misses. The penalty rule then kept some responders down. What we can't explain is why those four missed so much more than everyone else.

## Gap check: could rivals really overtake the four?

At home, each of the four has a 5-minute travel estimate. A rival 14 minutes away with a near-full score moves ahead once the stuck responder's score drops below about 0.5.

| Area (stuck responder) | Who could overtake | Who was asked first, 17 Aug – 6 Sep |
|---|---|---|
| Uptown (Farlight) | Cindermark, Sgt. Bulwark, Sgt. Falkirk (14 min) | Falkirk 12, Cindermark 10, Bulwark 4, Farlight 1 |
| Old Town (Vesper) | Nightwell, Captain Vantage, The Longcast (14 min) | Nightwell 11, Vantage 10, Longcast 8, Vesper 5 |
| Harborside (The Undertow) | Stormwrack, Ironvale, The Drift (14 min) | Stormwrack 12, Ironvale 8, Drift 3, Undertow 5 |
| Eastgate (Meteor Mite) | The Gale (5 min), then Sgt. Bulwark and Nightwell (14 min) | Gale 39, Bulwark 4, Mite 3, Nightwell 2 |

This is consistent with rank 2. It is not proof. The scores are rebuilt, and the data doesn't say what each callout needed or who was free, so skills are treated as equal.

## Gaps in the code

| Gap | Where | What it means |
|---|---|---|
| A score never recovers with time | `history.py` | A low score stays until a new accepted ping |
| A miss is treated like a decline | `history.py` | A slow answer is penalised like a refusal |
| A miss costs more than an accept earns | `config.py` | Under 60% accepted, the score slides down |
| Nothing checks that the offer reached the phone | `offer.py` | A failed delivery would count as a miss |
| No guaranteed share of offers | `offer.py` | The first accept ends it, so people lower down are rarely asked |
| Nothing records scores, ranks or answer times | `offer.py`, `history.py` | We can't prove what happened |
| Scores are held in memory only | `history.py` | As written, a restart resets everyone to 0.5. The live system may differ. |

## What would move the ranking

1. **Answer times for missed pings** (data analyst). Many answers between 61 and 90 seconds would confirm rank 1.
2. **Real score logs and restart dates** (staff engineer). These confirm or sink rank 2.
3. **Delivery logs for 12–14 Aug** (engineering). These settle rank 3.
4. **The definition of the reported acceptance rate** (data analyst). This tests rank 7.

Tell the engineering manager before changing any value in `config.py`.
