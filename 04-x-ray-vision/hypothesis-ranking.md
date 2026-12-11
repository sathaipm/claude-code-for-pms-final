# What went wrong after 4.2: causes and proposed actions

*Rook Dispatch · draft for the Dispatch team · data 29 Jun – 6 Sep 2026 · not reviewed by engineering*

The shorter wait likely caused more missed pings for everyone. A penalty rule with no recovery over time then likely kept four responders down. We do not yet know why those four missed so many. The shareable version is `hypothesis-ranking.html`.

**Before any restart or deploy:** setting the wait back to 90 seconds does not by itself restore anyone's score. A change or a deploy likely needs a restart. If scores are held only in memory, a restart puts everyone back to the starting score, which hides the problem and erases the evidence.

## Causes

| Group | Cause | Confidence | Evidence and limit |
|---|---|---|---|
| Starts the misses | 1. 60-second wait | **Medium-high** | Missed pings went from 1–3% to 13–21% a week. Does not explain why four missed far more than the rest. No answer times. |
| Starts the misses | 2. Offers not reaching phones | **Unknown, check first** | The four kept missing while others improved. Nothing yet shows delivery failed. |
| Keeps responders down | 3. Miss penalty with no recovery over time | **Medium-high** | Who is asked first is consistent with the four having low scores. Scores are rebuilt, assuming a 0.5 start, no restart, and live code that matches ours. |
| Lower or unexplained | 4. Fewer callouts from release week, and how things are counted | **Open** | Season or recording change unknown. Reported acceptance rate not yet seen. |
| Lower | 5. New ranking weights | **Low** for the four | The old weights would have let rivals move ahead even sooner. |
| Lower | 6. Wrong travel-time estimates | **Low** | Far off for the three who fly, outside home areas. Two of the three gained pings. |

## Numbers behind it

**Support tickets about pings, 12 Aug – 6 Sep** (none before 12 Aug): "phone never goes off" 30, "gone before I could answer" 13, both 2.

| Share of pings missed, week starting | 10 Aug | 17 Aug | 24 Aug | 31 Aug |
|---|---|---|---|---|
| The four (43, 16, 6, 3 pings) | 40% | 56% | 67% | 100% |
| The other twelve | 16% | 13% | 13% | 11% |

**Callouts:** about 140 a week before, 110–127 after. Callouts nobody took: 3–8% before, 13–14% after, 5.5% in the week of 31 Aug.

## Could rivals really move ahead of the four?

The system estimates each of the four at 5 minutes from home. A rival it estimates at 14 minutes, with a near-full score, moves ahead once the four's score drops below about 0.5.

| Area (stuck responder) | Asked first, 17 Aug – 6 Sep |
|---|---|
| Uptown (Farlight) | Sgt. Falkirk 12, Cindermark 10, Sgt. Bulwark 4, Farlight 1 |
| Old Town (Vesper) | Nightwell 11, Captain Vantage 10, The Longcast 8, Vesper 5 |
| Harborside (The Undertow) | Stormwrack 12, Ironvale 8, The Drift 3, The Undertow 5 |
| Eastgate (Meteor Mite) | The Gale 39, Sgt. Bulwark 4, Meteor Mite 3, Nightwell 2 |

## Gaps in the code

| Gap | Where | What it means |
|---|---|---|
| A score never recovers with time | `history.py` | Only a new accepted ping raises it |
| A miss is treated like a decline | `history.py` | A slow answer is penalised like a refusal |
| A miss costs more than an accept earns | `config.py` | Under 60% accepted, the score slides down |
| Nothing visible checks that the offer reached the phone | `offer.py` | A failed delivery would count as a miss |
| No guaranteed share of offers | `offer.py` | People lower down are rarely asked |
| Nothing records scores, ranks or answer times | `offer.py`, `history.py` | We can't prove what happened |
| Scores are held in memory only; settings load at startup | `history.py`, `offer.py`, `routing.py` | A restart would reset everyone to 0.5 |

## Proposed actions

Dates are to be written in at sign-off.

| When | Action | Owner |
|---|---|---|
| First | Before any restart or deploy, confirm scores are saved. If not, export them. | Staff engineer |
| 2 working days | Reply to open ping tickets with no promise of recovery. Contact the handlers of quiet responders. | Support lead |
| 1 week | Get delivery logs for 12–14 Aug. Record each offer's score, rank, answer time and whether it reached the phone. | Engineering |
| 1 week | Check whether 4.2 changed how callouts are recorded. Pull last year's August volumes. | Data analyst |
| 2 weeks | Voluntary responder interviews and offer walkthroughs, through handlers, cover names only. | Product designer, support lead |
| 2 weeks | Decide on a 60 against 90 second test. Does not wait for recovery testing. | Engineering manager |
| Trigger | Once recording is live, if over 10% of callouts go untaken in a week, restore 90 seconds. Save scores first. Reset the threshold if callout recording changed. | Engineering manager |

Open concern: the four get no score relief before the two-week decision. Any change to the score rules needs offline testing first.

## How this was tested

Six simulated stakeholder roles debated the first version over three rounds. No one on the team has reviewed or agreed it. Tell the engineering manager before changing any value in `config.py`, and the Supply team before changing the availability record.
