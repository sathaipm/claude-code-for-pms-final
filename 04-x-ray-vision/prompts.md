# 04 · X-Ray Vision: prompts

**Context:** You joined Rook two weeks ago as PM on Dispatch.
Release 4.2 shipped on 12 August, just before you arrived, and
landed badly.

Last session you checked what people said against the pings.

At the end of this session, type `wrap up`. Claude Code saves the
prompts you wrote yourself and, below, your main findings from the
code: your group's theory for what is happening to responders, your
answer to Marcus, and your verdict on what the code does to responders.
It then saves your work to GitHub.

---

### 1.

start module 4

### 2.

read the code base

### 3.

Now you read the code base, find the gaps in the code based on the hypothesis

### 4.

stack rank hypothesis based on the evidences, data avialable, gap analysis, etc

### 5.

merge it

### 6.

resume module 4

### 7.

turn the hypothesis into a sharable artifact.  After the sharalea artifact is created, I want you to play the role of each stakeholder using different modeil(Sonnet and opus). I want the stakeholders to debate until they are aligned on my proposed stack ranking and understanding of each hyome back to me once they are done and let me know what if any changes we should we consider

### 8.

if we proceed with the first hypothesis and revert the 60s time, can we run some kind of modeling around the data that we have to see how it'd change the shape of things?

---

## What I found

**Lab A, the code:** Our theory for what is happening to responders is that missed pings push them down the list and they can't get back up, because a miss costs the same as a no, the score never fades, and only a yes to a new ping can raise it.

**Lab B, Marcus's question:** Our answer to Marcus is that the new weights apply to every responder alike, including ones who turn jobs down, because the code has one score formula and one set of weights with no separate rule for them. It looks like it fell out that way, and whether it was ever decided is still unanswered.

**Lab C, how the code scores responders:** Our verdict on what the code does to responders is that it punishes a miss as hard as a refusal and never gives it back, so a run of early misses can lock a responder out, because a miss or decline costs 0.12, only an accept earns 0.08, the score never fades, and nothing checks that an offer reached the phone.
