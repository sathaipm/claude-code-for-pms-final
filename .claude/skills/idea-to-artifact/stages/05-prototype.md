# Stage 5: Prototype

**Goal:** a clickable page that shows what the hero would see if the idea worked, told from their side and built to be shown on a screen to a room.

**Reads:** `00-context.md`, `01-evidence.md`, `03-brief.md`  **Writes:** `prototype.html`  **Next:** show it to the user, then stage 6. No gate.

## Format

One HTML file. No outside links, scripts or fonts, so it works offline. It must read well on a projector and in light and dark.

- **Two ways to run it.** A guided story with Next and Back (arrow keys work), and an Explore mode with a tab for each step.
- **Large type for a room.** Body about 18px, step headings about 2rem, phone or screen content a size smaller. Plenty of space.
- **Told from the hero's side.** Show the hero's screen, in a phone or window frame if that fits. Use plain words, not internal terms.

## Steps (adjust to the idea, usually five)

1. **Before.** How it works for the hero today, at its best.
2. **The problem.** What the hero meets, with the real numbers (Measured) as a small chart or figure.
3. **The idea.** The change, from the hero's side. Where the brief has options, give a control so the presenter can switch between them and see the same example replay.
4. **The edge.** What happens in the hard case: when it fails, when it is slow, when someone else is affected.
5. **Before and after.** A table slide. Left: today. Right: with the idea. Each row tagged.

## Tags, always visible

- **Measured** (green): counted from a source.
- **Illustration** (yellow): made up to show the idea.
- **Needs build** (red): does not exist yet.

Add a banner under the step bar that says it is one example and that the same rule is not shown or tested for others, when that is true.

## Rules for the content

- Anything the brief calls "not built", "to be decided" or "not tested" is tagged on the screen itself, not only in a caption.
- Made-up numbers can be changed by the presenter. A single fixed example must not decide which option wins.
- Do not show a made-up number as evidence. Do not put a real person's name on it.
- Buttons must do something. Do not leave a dead button.
- Show who loses out, in one line, if the brief says anyone may.
- Do not claim a fix works for cases it is not shown for.

## Check it

If a browser is available, open the page and click through every step and every control. Check the console for errors. Check each figure against the ledger. Check the headline, the table and the log on one screen agree. Fix what you find. Then tell the user where the file is and open it for them if you can.

Update `status.md`.
