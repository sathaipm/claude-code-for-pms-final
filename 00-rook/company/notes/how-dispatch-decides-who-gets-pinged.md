# How Dispatch decides who gets pinged

*Source: `00-rook/code/dispatch-routing` (config, routing, history, offer, availability) as of Release 4.2. Written for the incoming PM; not reviewed by engineering.*

## Summary
When an incident comes in, Dispatch builds a ranked list of every available responder in the region and offers the callout to them one at a time, best match first, until someone accepts. Ranking decides the **order** of offers, never **whether** someone is asked. Everyone available is on the list.

## Step 1: Who is on the list
Everyone marked available in the callout's region at that moment. Availability is set by the responder or their handler in the app; routing does not change it.

## Step 2: How each responder is scored
**Score = 0.60 × proximity + 0.25 × recent acceptance + 0.15 × capability match**

| Input | What it measures | Range |
|---|---|---|
| Proximity | Estimated road travel time to the callout. 1.0 if practically there, falling in a straight line to 0 at 45 minutes or more. | 0–1 |
| Recent acceptance | A running score per responder. Starts at 0.5. +0.08 for each accepted callout, −0.12 for each decline or missed offer. | 0–1 |
| Capability match | Share of the capabilities the callout needs that the responder has. 1.0 if all, or if none are required. | 0–1 |

Responders are sorted by score, highest first.

## Step 3: How offers go out
1. Push the offer to the top responder's device.
2. Wait up to **60 seconds** for an answer.
3. If they accept, the callout is assigned and their acceptance score goes up.
4. If they decline, or the 60 seconds pass with no answer, the offer is withdrawn from their phone, their score goes down, and the next responder is offered.
5. If the list runs out with no yes, nobody is assigned.

Offers are sequential, never parallel. Declines and missed offers are treated identically.

## What changed in 4.2 (12 Aug 2026)
| | 4.1 | 4.2 |
|---|---|---|
| Proximity weight | 0.45 | 0.60 |
| Recent-acceptance weight | 0.40 | 0.25 |
| Capability weight | 0.15 | 0.15 |
| Offer timeout | 90 s | 60 s |

## Behaviours worth knowing
- **Declines outweigh accepts.** −0.12 vs +0.08, so a responder who accepts fewer than 60% of offers drifts downward over time.
- **A miss counts as a decline.** A responder who doesn't see the offer in time is penalised the same as one who refuses.
- **The acceptance score never decays.** A 2019 code comment asks whether it should drift back toward 0.5; it was left as is. A responder who stops taking work stays low until they accept again.
- **Lower-ranked responders may never be asked.** Because offers stop at the first yes, those at the bottom of the list only get offers when everyone above them declines or misses.
- **Supply depends on availability.** Rook Supply reads the availability record to schedule gear servicing. Changing its shape needs notice to the Supply team.
- **Config changes need the engineering manager.** The comment in `config.py` says not to change tuning values without telling them.

## Not covered here
How acceptance, decline and timeout rates have actually moved since 4.2. This document describes the design only, not its effects.
