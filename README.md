# Proof Notes

A handwriting notebook for the iPad with a sidebar that follows a proof one step at a time.

**Open it: https://ghadikhoury.github.io/proof-notes/?try**

Nothing to install and no account. Use Safari on an iPad, ideally with an Apple Pencil. It also works in a browser on a computer, with the mouse as the pen.

## Two minutes, if that is all you have

1. Open the link above on the iPad. A notebook opens with the sidebar already showing a proof, *One number is at least the mean*.
2. Press **Next** in the sidebar a few times. Watch the goal, the gap and the known facts change.
3. Tap a known fact to see what it means and which step it came from.
4. Tap **Proof map** to see the whole proof at once, and **Picture** for an example that follows the steps (from step 9 on).
5. Write something on the page with the pen, then scribble quickly back and forth over it to erase it.

To try the proof yourself, open **… in the proof sidebar → Study mode**. Write the next step on the page before tapping **Reveal step**. The same menu lets you compare four sidebar layouts.

## Short on time? Let your AI explain it

Give your AI assistant this page and say: *"Read this and walk me through Proof Notes, one thing at a time."* The rest of this page is the complete guide it needs.

---

# Complete guide

## Notes for an AI assistant helping someone use this

- This repository holds only the built app. The files in `assets/` are compiled code, so they are not worth reading. Everything a user needs is on this page. The source code is private.
- The person most likely uses an iPad with an Apple Pencil and has little time. Start with the link, then the two-minute tour above, one step at a time. Ask what they see before going on.
- You cannot see their screen or operate the app for them. If something does not match this page, ask them to describe it; do not guess at buttons that are not listed here.
- What they may want to judge: is the sidebar helpful or distracting next to live handwriting, is the wording right for first-year students, and which of the four sidebar designs reads best.
- Say plainly what it cannot do (see "What it does not do yet").

## What it is for

In a lecture, students lose track of a proof: what is known, what is only assumed for now, what is still to be shown. The sidebar keeps track of that next to the handwriting. It is an early research prototype and has not been used with a class yet.

## The proof sidebar

The panel button at the top right opens and closes it. On this site there are four proofs; tap the proof's title to switch:

- *One number is at least the mean*: induction with two cases, 25 steps, with pictures. Link: `?try`
- *The square root of 2 is irrational*: by contradiction, 15 steps. Link: `?try=sqrt-two`
- *Postage with 4-cent and 5-cent stamps*: strong induction with four base cases, 15 steps. Link: `?try=stamps`
- *The Erdős-Szekeres theorem*: pigeonhole and two cases, 17 steps. Link: `?try=erdos-szekeres`

The link's choice counts the first time only. After that it returns to the same notebook, so switch by the title.

| Part | What it shows |
|---|---|
| Top line | Where we are, for example Inductive step > Case 2 |
| Step | The line being proved now, with a short reason |
| Goal | The one thing to show right now. It changes as the proof goes on |
| Gap | What is still missing, as a question |
| Know | Facts we may use, each marked given, assumed or proved. At most three show; "+ more" opens the rest |
| Notation | What the letters and words mean. Tap to open |

**Moving:** Next and Back, the slider, the arrow keys, or a presentation clicker.

**Tap a fact** for its meaning and the step it came from. "Back to step ..." returns.

**Dotted words**, such as *irrational*, open their definition when tapped.

**Proof map** shows every step, where the proof splits into cases and where it comes back together. Tap a step to see what it uses. Replay walks through the whole proof.

**Picture** is a small example that lights up what the step talks about. It can be dragged by its title and resized from its corner. Not every proof or step has one.

**The "..." button** in the sidebar switches between four designs: Focus (the default), Bridge, Story and Dock (along the bottom). It also sets the week of the class: words taught in earlier weeks are then no longer explained.

**Resize** by dragging the small grey handle in the middle of the sidebar's left edge (its top edge in the Dock design). Double-tap it for the usual size.

### Study mode

Use **… → Study mode** in the proof sidebar to pause before each next step. Keep the current goal, assumptions and known facts in view while you work on the page. **Hint**, when available, shows a question about the current gap. **Reveal step** shows the prepared step and its reason when one is provided. Your handwriting stays on the page. There is no grading.

The proof map, picture, slider and automatic progression stay out of the way during practice. To bring them back, turn off Study mode. **Highlight changes** in the same menu controls the brief emphasis on new assumptions, facts and changes of goal.

## Annotations

Hold a finger near the page margin or circle handwriting with **Lasso** and choose **Annotate**. Pick **Question**, **Important**, **Review later**, **Potential mistake**, **Insight** or **Office hours**. You decide what to flag. Tap a marker to add a comment, change its category, resolve it or delete it.

The inbox beside the presentation button lists annotations for this notebook. Filter by status or category, tap an entry to jump to the writing and tap **Return** to go back. The eye hides or shows markers. Backups include annotations. PDF exports leave them out.

## Writing

- **Tools** at the top: lasso, pen, eraser, laser pointer. The bar below them has the highlighter, sizes and colours. Tap a selected size or colour to change it.
- **Pens and stabilization:** fountain, ballpoint and brush, plus a **Stroke stabilization** slider (0–100%, off by default) behind the small arrow on the pen.
- **Eraser:** **Whole stroke** (the default) or only the part you touch (**Precise**). Tap the eraser again for its options.
- **Straight lines and shapes:** draw one and hold still at the end without lifting.
- **Scribble to erase:** with the pen tool chosen, go quickly back and forth over writing, highlights or shapes, at least four times, about as fast as when scratching something out. What turns red stays red and is erased when you lift the pen; slow strokes and writing stay ink. It can be switched off at the pen's small arrow.
- **Undo** with a two-finger tap, **redo** with a three-finger tap, or use the arrows at the top left.
- **Scroll** with one finger, **zoom** by pinching, fit the page with a two-finger double tap. Fingers do not draw unless "Draw with finger" is on in Settings.
- **Lasso:** circle something to move, resize, recolour, copy or delete it.

## Following handwriting (experimental, off until turned on)

The next version follows the writing: as a proof is written by hand, the sidebar moves to the step being written. Its parts are in this app, all off at first:

1. **Settings → Show lines (V3).** Each line of handwriting gets a box while it is written: dashed while writing, solid after a one-second pause. This works here.
2. **Settings → Read lines (V3).** Each finished line is read (by Claude or by Mathpix) and the text is shown under its box. The reader runs on a computer, and this site does not have one yet, so here the boxes say "no reader here". With the reader running (a demo can be arranged), a line is read in about 1 to 2 seconds.
3. **Proof sidebar "..." menu → Follow my writing.** The read lines are matched against every step of the prepared proofs; the sidebar opens the proof being written and moves to the step being written. The arrows still work and take over.

## Pages, files and presenting

- The house at the top left goes to the library. There you make notebooks, import a PDF to write on, and open Settings.
- Add a page, show the page thumbnails, change the paper and export as PDF from the top bar and its "..." menu.
- **Present** hides everything but the page and a small tool pill. The sidebar stays visible if it is open.
- **Replay sessions** in the "..." menu plays back how the page was written.
- **To keep it like an app:** in Safari, tap Share, then Add to Home Screen. It then also works without internet. Notes made in Safari do not move over to it.

## Privacy

Notes are stored only on the device. There is no account, no server and no tracking, and nothing that is written gets uploaded. (Where a reader is running, "Read lines" sends a picture of each finished line to it; on this site there is none.) Clearing Safari's website data deletes the notes, so export a backup (`.proofnotes`) or a PDF of anything important.

## What it does not do yet

- On this site it does not read handwriting yet: that needs the reader on a computer (see "Following handwriting"). Here the sidebar moves when you press Next.
- The four proofs here were prepared beforehand. A typed proof can be turned into a sidebar automatically, but that happens outside this app.
- Every step of these proofs was checked with Lean, a program that verifies mathematical reasoning. The wording and the pictures come from an AI, so they can still be unclear or wrong. Please say so if they are.

## If something goes wrong

| Problem | Try |
|---|---|
| The page stays empty | It needs iPadOS 16.4 or newer. Open the link in Safari itself, not inside a mail app |
| A finger scrolls but does not write | That is intended. Turn on "Draw with finger" in Settings if you have no Pencil |
| Something was erased by accident | Tap with two fingers to undo |
| No Picture button | Check whether Study mode is on. Only some proofs have pictures. |
| The sidebar is gone | Tap the panel button at the top right |
