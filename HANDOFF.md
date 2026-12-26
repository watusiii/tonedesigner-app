# Handoff

Last touched: Dec 26, 2026, on branch `new-readme`.

## What this repo is

ToneDesigner: a modular synth in the browser that exports the patch as Tone.js code. Made by Watusi. It is live at https://watusi.cloud/tonedesigner. Plain HTML, CSS and JavaScript, no build step.

## How to run it

Open `index.html` in a browser while online and press the power button. Tone.js and p5.js load from the web.

## What changed in this pull request

- `README.md` is new: what it is, a loop, how to use it, what it's for, modules, credits, license.
- `media/tonedesigner.gif` is new, made from screenshots of the app really running.
- `DEVELOPING.md` is new. It holds the building docs that were in the old README, with two facts fixed: NOISE was missing, and EQ8 is 8 knobs averaged into a 3 band EQ.
- No app code changed.

Corrected from the old README: it said to drag modules onto the grid (you click **+**), called the live app a case study, and had two license sections that disagreed.

## What was tested

- In a real browser: start, wave select, knobs, computer keyboard, adding a module, opening and copying the code. The live page also starts.
- By driving the page's code, not by hand: adding a cable and removing one. Both change the export.
- Not tested: how it sounds, and opening `index.html` straight from a folder. The same files were opened through a web address.

## What's left, in order

1. Add a LICENSE file once the license is confirmed.
2. Pin the Tone.js version. The pages load `tone@latest`, so a new Tone.js release could break the app with no change here.
3. Pick one support link and use it in both places.
4. Delete the old `table/...` branches if they are not needed.

## Questions for Law

1. The old README said MIT and also "to be added", and there is no LICENSE file. Is MIT right?
2. The app's SUPPORT button goes to Buy Me a Coffee and the README goes to Ko-fi. Which one?
