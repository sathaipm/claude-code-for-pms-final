# Release 4.2: what went wrong and what we do about it

*Rook Dispatch · draft for the Dispatch team · data 29 Jun – 7 Sep 2026 · not reviewed by engineering*

## 1. Problem
Since 4.2 shipped on 12 Aug, pings are being missed far more often. Four responders now get almost no pings while ten others get more. Support tickets have tripled.

## 2. How we know
- Missed pings rose from 1–3% of all pings a week to 13–21%.
- Four of 16 responders fell from about 12 pings a week to 0 or 1.
- Tickets about pings vanishing or going quiet went from 0 before 12 Aug to 45 after.

## 3. What we want to do about it: hypotheses, ranked by strength of evidence
1. **The 60-second ping wait:** the change is confirmed in the data and misses jumped the same week, so we test a longer wait.
2. **A miss-penalty loop:** responders who missed early got fewer pings and could not rebuild their score, so we check whether scores can recover.
3. **Wrong travel-time estimates for flying responders:** the system thinks they are about 30 minutes slower than they are, so we fix the estimate and see if it matters.

## 4. Gaps in our hypotheses
We have no response times, ranks or scores. The wait and the ranking change shipped together. We have only six weeks of baseline and four interviews.

## 5. Next steps
Ask the staff engineer whether a score can recover after a run of misses. Ask the data analyst for response times and prior-year Augusts. Agree a time-boxed test of the ping wait with the engineering manager.
