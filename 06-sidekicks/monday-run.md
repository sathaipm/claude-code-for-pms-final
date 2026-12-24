# Monday brief review

**Run date:** 24 December 2026
**Reviewed:** four briefs in `06-sidekicks/briefs`, read only, using the `review-checklist` skill.

## What to send back first

1. **Requisition Approval Chains** (Send back first): one approval step has grown into five asks, with no phasing and no settled scope.
2. **Bulk Callout** (Send back first): there is no owner, since "nobody's picked it up yet".
3. **Handler Phone App** (Send back for changes): the need rests on one handler's quote, the build is not staffed and there is no baseline.
4. **Routing Override Audit Log** (Send back for changes): it is the tightest of the four, but it has no success measure.

## Requisition Approval Chains  ·  Product, Supply, 14 July 2026
Verdict: Send back first
1 Problem: Weak, it says purchases over $2,000 rest on "one person's judgment", but the only evidence is that one person has "asked more than once" for a second check, with no case of a bad purchase.
2 Owner: Weak, "The Rook Supply team" is named, but the brief does not say whether it is staffed.
3 Scope: Missing, "That's the whole ask" is followed by more asks, nothing is ruled out, and what ships together is "TBD".
4 Success measure: Weak, the count of unsigned requisitions over $2,000 reaching "zero" only shows that the new step is being enforced, and there is no starting figure.
5 Scope creep: Weak, there are five asks with no phasing: (1) a second approval, (2) routing around a slow approver after 48 hours, (3) a pending-approvals dashboard across three sites, (4) a status view for handlers, (5) eventually replacing the gear-cage spreadsheet.
6 Unsupported claims:
- "$2,000": no reason or source for the threshold.
- "asked more than once": one person, with no count or dates.
- "48 hours": no source for the limit.
- "nobody has to ask around for status": assumes this is a problem today, with no evidence.
- "could eventually just replace" the spreadsheet: nothing shows the proposal covers what the spreadsheet does.

Smallest fixes:
- Cut to the second approval step and list the other four as out of scope or as later phases.
- Give the number of requisitions over $2,000 in a recent period and any that went wrong, and say what outcome should improve.
- Say whether the team has capacity. If routing around a slow approver stays, say whether it can skip the second sign-off.

## Bulk Callout  ·  Product, Dispatch, 12 January 2026
Verdict: Send back first
1 Problem: Weak, it says who is slowed ("a handler managing more than one responder") and how, but gives no incident or timing to show how often or how much.
2 Owner: Missing, "nobody's picked it up yet".
3 Scope: Pass, it is clear: "Only the existing callout flow, sent to more than one responder", with chat, bulk requisitions and ranking changes ruled out.
4 Success measure: Weak, there is "no clean baseline" for time-to-full-coverage, and the ticket measure depends on one particular phrase with no current count.
5 Scope creep: Pass, there is one ask.
6 Unsupported claims:
- "that's slow exactly when speed matters most": no timing data.
- One person on the Supply side "mentioned it too": one person, and the example given is about kitting people out, not sending callouts.
- "just started calling people directly": quoted from tickets, with no count or source.

Smallest fixes:
- Name the team that will build it and say when it has capacity.
- Add one or two real multi-responder incidents, with how long full coverage took.
- Set a baseline and target for time-to-full-coverage.

Age: written about 11 months ago and aimed at "next quarter". Check that it is still wanted.

## Handler Phone App  ·  Product, Dispatch, 8 September 2026
Verdict: Send back for changes
1 Problem: Weak, it says a handler is "tied to their desk", but the evidence is one handler's request, and the brief opens with the solution.
2 Owner: Weak, the product designer is "exploring" and it is "Not yet staffed for a build"; no build team is named.
3 Scope: Pass, "Just the three things above", with Supply and the activity log ruled out.
4 Success measure: Weak, "No baseline number yet", and it does not say how handlers would report a missed change.
5 Scope creep: Pass, it is one app with three stated features and no extra asks attached, though the quote supports notifications more directly than the status view or one-tap contact.
6 Unsupported claims:
- The quote ("maybe something that tells me too"): covers one handler, and is tentative.
- A handler is "tied to their desk to see anything about their responder": stated as fact, with no source.
- The app would deliver the information "the moment it happens": a promise, with nothing on whether notifications would arrive that fast.

Smallest fixes:
- Say how many handlers miss status changes, and how we know.
- Start collecting the baseline now and set a target.
- Name a build team, or relabel this as an exploration with a date for a decision. The Q4 window it mentions is nearly over, and the brief gives no result.

## Routing Override Audit Log  ·  Product, Dispatch, 5 March 2026
Verdict: Send back for changes
1 Problem: Pass, overrides leave "no record", and the support lead's team cannot confirm one when a complaint comes in.
2 Owner: Weak, the engineering manager's team is named, but can only start "once profile redesign wraps", with no date.
3 Scope: Pass, "Overrides only".
4 Success measure: Missing, the brief does not say how we would know it worked.
5 Scope creep: Pass, there is one ask: log overrides and show them in the activity view.
6 Unsupported claims:
- "hit this more than once": no count or dates.
- "no record of it anywhere": stated as fact, with no note of who checked.
- "Small, contained, ready to build": no estimate, and it is waiting on other work.
- The activity-view addition is "already mocked": no link to the mock.

Smallest fixes:
- Add a measure, for example the share of passed-over complaints where the override and who made it can be confirmed, with today's figure.
- Give a date or capacity for when the team can start.

Age: written about 10 months ago. Check whether the profile redesign has wrapped.

## Notes on this run

- Judged from the brief text only. Nothing was checked against the wiki, database or code.
- Names of people in the briefs are replaced with roles.
- 24 December 2026 is a Thursday, so this run did not fall on a Monday.
