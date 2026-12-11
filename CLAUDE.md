# Gardens of Distant Suns

A web-based solarpunk idle game. Each star system is a tableau: rings of panes (6, 12, 18 slots) around a sun, and systems link through wormholes and gates. State keeps a `systems` array; `Y` is the system on screen and `tickAll` steps every system, then the gates. The player plants seeds, panes grow from Seed to Radiant, and the system goes from grey to stained-glass color.

## Where the design lives

The design document is not in this repo. It is the "Gardens of Distant Suns: Design Doc" Claude Doc in the claude.ai project "Gardens Of Distant Suns" (settled decisions dated Dec 10, 2026). Read it before changing game rules. Lines marked [Mikel] are his decisions and need his approval to change; [Proposal] lines and all numbers are cheap to tune.

## Never edit Undertone

Undertone (mikelgrenzner/undertone, Mikel's pomodoro timer at mikelgrenzner.github.io/undertone) is the visual style reference for this game: largish tiles with clear gaps, a dark ground, and its color palettes. Work on this game may read it but must never edit, commit to, or push to it. Don't request push access to it from here. Copy anything borrowed into this repo instead. This rule applies to work on this game only; it does not restrict work done for Undertone itself.

## Layout

- `index.html`: the current prototype, one self-contained page (HTML, CSS and script inline). No build step, no dependencies.
- `archive/tile-patterns/`: the November version (suns, gates and knots on tile patterns), kept playable with its tests. Don't build on it.

## Conventions

- Plain JavaScript, no build step and no dependencies. The game must run by serving the repo root as static files (GitHub Pages works).
- Every tuning number lives in the `CFG` block at the top of the script in `index.html`.
- A pane's color is never set by hand: seed family sets hue, growth stage sets saturation, ring sets lightness.
- The save lives in localStorage under `gods-prototype-v1`. Keep old saves loading when the shape changes (fill new fields from `fresh()`), or bump the key on purpose.
- Prototype choices not in the design doc are listed in README.md under Tuning. Keep that list current.
- Run `npm test` (Node 20+, nothing to install) before committing; it covers the archived version.
