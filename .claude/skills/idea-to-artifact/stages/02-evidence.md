# Stage 2: Evidence

**Goal:** pull what the sources say about the problem and the idea, and keep what people say apart from what the numbers say.

**Reads:** `00-context.md`  **Writes:** `01-evidence.md`  **Next:** stage 3, no gate between them.

## Before you read anything

For each source in `00-context.md`, check that you can open it. Try it. If you cannot, **stop and ask**: say which source, what you tried, and ask for the source or an explicit "skip it". If they skip it, record "Not tested: <source>".

Read only. Never change a source.

## The four kinds of evidence

Work through the kinds that have a source. For each, write what you found in short plain sentences.

1. **Customer interviews and notes.** Read all of them, not a sample. Group what people say into themes. Say how many conversations raised each theme. Quote a few short lines, attributed by role. Note the strength: strong (many people, specific), moderate, weak (one mention, offhand). Note who was not heard.
2. **Usage and analytics data.** Say what is counted and over what dates. Compare people who have the problem with people who do not, and before with after if there is a change. Give counts, not just percentages. Note data quirks and anything missing. Run read-only queries only.
3. **Tickets, feedback and requests.** Read every one in range. Count by category and by week. Say when they started, and who files them, by role. Separate "how many" from "how loud".
4. **Docs, wiki and code.** Look for past decisions, constraints, owners and anything that says whether the idea is easy or hard to build. For code, read it only. Note what exists, what is a placeholder, and what would have to change. Do not suggest changes to values; note who to tell first.

## Put the two piles side by side

Close the file with a short comparison:
- What people say.
- What the numbers say.
- Where they agree.
- Where they differ, or one is silent.

Do not pick a winner. Say what each pile can and cannot tell us.

## The evidence ledger

At the end of `01-evidence.md`, add a table of every figure you used:

| Claim | Value | Label (Measured / Estimated / Illustration) | Source and how it was worked out |
|---|---|---|---|

Check each figure against its source again before you finish. If you cannot trace one, delete it or mark it "not verified".

## Don't

- Don't state a cause or propose a solution here. That is stage 3 and 4.
- Don't use names. Use roles.
- Don't fill a gap with a guess. Write "no evidence yet".

Update `status.md`, then go straight to stage 3.
