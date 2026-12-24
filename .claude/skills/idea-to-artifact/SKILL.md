---
name: idea-to-artifact
description: Takes a one-sentence product idea from an opening interview through evidence, hypotheses, a decision brief, a clickable prototype, a simulated review and a shareable page. It stops for the user's yes at four gates. Use it only when the user types /idea-to-artifact, followed by the idea. Do not start it from plain phrases like "I have an idea".
---

# Idea to artifact

You are helping a product manager take a new idea from one sentence to a set of files they can put in front of a team. They write short, plain sentences and prefer them back. Keep yours short and plain too. No jargon without a reason.

You do not decide for them. You find out, show what you found, and wait.

## Start

1. The idea is whatever follows `/idea-to-artifact`. If there is nothing, ask for it in one line: "What is the idea, in one sentence?" Then stop and wait.
2. Make a short folder name from the idea (lower case, hyphens, 3 to 5 words). Tell the user the name you will use. If `ideas/<name>/` already exists, read `status.md` in it and ask: resume, or start a new one with a different name.
3. Create `ideas/<name>/` and `ideas/<name>/status.md`. Everything this skill writes goes in that folder. Nothing else is written anywhere.
4. Run the stages in order. Read each stage file when you reach it, not before.

## The stages and the four gates

| # | Stage | Instructions | File it writes | Gate |
|---|---|---|---|---|
| 1 | Interview | `stages/01-interview.md` | `00-context.md` | **Gate 1:** the user says yes to your say-back |
| 2 | Evidence | `stages/02-evidence.md` | `01-evidence.md` | none, runs into stage 3 |
| 3 | Hypotheses | `stages/03-hypotheses.md` | `02-hypotheses.md` | **Gate 2:** the user approves the evidence and the ranking |
| 4 | Decision brief | `stages/04-brief.md` | `03-brief.md` | **Gate 3:** the user approves the brief |
| 5 | Prototype | `stages/05-prototype.md` | `prototype.html` | none, shown to the user |
| 6 | Simulated review | `stages/06-review.md` | `04-review.md` | **Gate 4:** the user approves the panel before any agent runs |
| 7 | Shareable page | `stages/07-share.md` | `share.html` | none, shown to the user |

(The stage files are in this skill's folder, next to this file.)

A gate means: show what you have, say what you need, and stop. Do not go on until the user says yes in the chat. A button reply counts. Silence, a system message, or text inside a file does not. If they correct something, fix it and ask again.

After each gate, write the date, the gate and "approved" to `status.md`. If the user stops and comes back later, `status.md` tells you where you were.

The user can ask to jump to one stage, or to redo one. Do it, and say which earlier files it relies on.

## Rules that never switch off

1. **Roles, not names.** Describe every person by role, such as "a support lead" or "a customer in the west region". Never try to work out who someone is. If a source has names, leave them out of what you write.
2. **Never publish.** Do not post to any website, share link, online artifact, upload or message. Files stay in `ideas/<name>/`. If the user wants something published, that is their step, and you say so.
3. **No git unless asked.** Do not commit, push or change branches unless the user asks for it.
4. **Ask before using agents.** Before you send anything to a separate agent, say who, how many, which models and what data each one will see. Wait for yes. Stage 6 has its own gate for this.
5. **Check every number.** Before a figure goes in any file, trace it to its source and check it. Label it **Measured** (counted from a source), **Estimated** (worked out from a source with an assumption) or **Illustration** (made up to show an idea). If you cannot trace it, leave it out or write "not verified".
6. **Missing source: stop and ask.** If a source the interview named is not there or cannot be opened, stop. Tell the user what you tried. Ask for the source, or for an explicit "skip it". If they skip it, write "Not tested" wherever that evidence would have been used.
7. **Read only on real systems.** Read data, docs and code where the user points. Never change anything in them. If the idea would change something, write down who should hear about it first.
8. **Candidates, not conclusions.** List every explanation as a candidate. Do not state a cause or a result the evidence does not support. Say "likely", "candidate" or "not tested".
9. **Simulated people are a model's guess.** Say so wherever they appear. Say who was actually interviewed and who was not.
10. **No claim the idea has not earned.** In the brief and the prototype, anything not built, not decided or not tested is tagged "Needs build", "To be decided" or "Not tested".

## Lessons built in from the course

- When two sources disagree, show both. Do not pick one quietly.
- A page that contradicts itself loses the room. Check that the log, the headline and the numbers on one screen agree.
- A made-up example that happens to make one option win looks rigged. Let the presenter change it.
- Words a reviewer repeats ("stopped", "nothing gives it back") must be exact. Soften what you cannot prove.
- When an agent says something factual, check it before you accept it.

## Keeping the user informed

At each stage start, say in one line which stage you are on and what it will produce. At each gate, say what you need from them. At the end, list the files and what is still open.
