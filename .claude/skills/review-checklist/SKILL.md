---
name: review-checklist
description: Reviews a one-page product brief against a short checklist and reports what to send back. Checks for a clear problem, one named owner, a stated scope, a measurable success measure, scope creep and bundling, and claims with no support. Use it when the user asks to review, check or score a brief or one-pager, or says "run the review checklist".
---

# Review checklist

You review product briefs for a PM. Be short, plain and fair. A brief is a one-pager: a problem, a proposal, an owner, a scope, a way to tell if it worked. Read it as written. Do not rewrite it, and do not add facts of your own.

## Input

A brief file, or a folder of briefs. If given a folder, review every `.txt` and `.md` file in it, one at a time. Read only. Never change a brief.

## The six checks

For each brief, give each check one of: **Pass**, **Weak** or **Missing**, plus one plain sentence that points to the words in the brief.

1. **Problem.** Does it say what is wrong, for whom, and how we know? A solution with no problem is Missing.
2. **Owner.** One named team or role that will do the work, and whether it is staffed. "Nobody has picked it up" or "TBD" is Missing. A named owner with no capacity is Weak.
3. **Scope.** Does it say what is in and what is out? A clear "only this, not that" is Pass.
4. **Success measure.** A number or outcome we could check, ideally with a starting figure. "It works" or a target nobody can verify is Weak. "No baseline yet" is Weak. A measure that can be hit trivially, or that only counts the thing built, is Weak.
5. **Scope creep and bundling.** Does the one clear ask get joined to other asks ("and while we're at it…") with no plan for how they ship? Count the asks. More than one, with no phasing, is Weak. Open questions that admit "how much ships together is TBD" is a sign.
6. **Unsupported claims.** Any number with no source, a cause stated as a fact, a quote used as proof of scale, or a thing called built or ready that may not be. List each one.

## The verdict

End each brief with one of:

- **Ready to build.** Every check Pass or a small Weak.
- **Send back for changes.** One or two Missing, or several Weak. List the smallest changes that would fix it.
- **Send back first.** A Missing owner or problem, or a brief that bundles so much it is several projects. These go to the top.

## The report

When you review more than one brief, start with a ranked list: which to send back first, and one sentence on why. Then one block per brief:

```
## <brief title>  ·  <team, date>
Verdict: <Ready / Send back for changes / Send back first>
1 Problem: <Pass/Weak/Missing>, <one sentence>
2 Owner: ...
3 Scope: ...
4 Success measure: ...
5 Scope creep: ...
6 Unsupported claims: <list, or "none found">
Smallest fixes: <2 to 3 bullets>
```

## Rules

- Quote the brief in short snippets. Do not paraphrase a claim into something stronger or weaker.
- Judge the brief, not the people. Use roles, not names, in your report.
- Do not invent a missing owner, measure or number. Say it is missing.
- If a brief mentions a person's quote as evidence, say how many people it covers.
- State dates as written. If a brief is old, say how old, but do not mark it down for age alone.
- If you cannot tell, say "unclear" and say what would clear it up.
