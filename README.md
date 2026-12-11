# Gardens of Distant Suns

A colorful solarpunk idle game. You restore a faded star system by growing it into a stained-glass mandala: plant seeds in rings of panes around a sun, let them grow, and watch the system move from grey to full color.

The look follows [Undertone](https://mikelgrenzner.github.io/undertone/): a dark ground, chunky rounded tiles with clear gaps.

## Play it

`index.html` is the whole game: one self-contained page with no build step and no dependencies. Open it in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

## How it plays

- Pick a seed and click open slots to plant. Rings (6, 12 and 18 slots) fill from the inside out.
- Panes grow on their own: Sapling at 5 minutes, Grove at 1 hour, Radiant at 8 hours. To pass each stage a pane is fed 5 Tints, then 3 Blends, then 1 Radiance.
- Color comes from what you build: seed type sets hue, growth stage sets saturation, ring sets lightness. Those three numbers drive output.
- Six seeds, one per hue family: Ember speeds neighbours, Sol makes Lumen, Verdance boosts neighbours, Tide presses Tints, Abyss stores, Aura raises Afterglow.
- When every pane is Radiant the system blooms. Letting its sun set resets only that system, pays Afterglow, and hangs the bloom in a gallery. Afterglow buys Heirlooms.
- Saves to localStorage, with export and import codes. Settings has a test speed (x1 to x600), Skip 1 hour, and Gift 1,000 Lumen.

## Tuning

Every number is in the `CFG` block at the top of the script in `index.html`.

Choices the design doc leaves open, made for this prototype:

- The central sun gives 0.5 Lumen per second, so planting the wrong seed first can't stall a system.
- The last seed planted can be undone for a full refund within 10 seconds, while it is still a Seed and unfed.
- Feeding presses on demand (`pressOnFeed`): Feed it and Feed every waiting pane make any missing Tints, Blends, Prism or Radiance from Lumen first. The button shows how much Lumen that pressing costs.
- Every pigment row has a Max button (presses as many as you can afford; Max on Tints spends all your Lumen).
- Standing orders, per system: keep each Tint, each Blend, Prism and Radiance at a target. They press from Lumen above the next seed's cost, bigger goods first, up to `orderSteps` presses a tick, and run offline too.
- Planting guards: hovering an open slot previews the selected seed; on touch screens the first tap previews and the second plants (`touchConfirm`); any Seed-stage pane can be uprooted for half its cost (`uprootRefund`).
- Tide panes press Tints for themselves and their neighbours, stopping at 25 of each color. Their summed strength in a system is its "Tide at A" for gate throughput.
- Two systems: Chroma Meridian (Garden World, home hue Sol) and Lantern Sea (Ocean World, home hue Tide). Planting all 36 slots of the first opens a wormhole to the second; the doc says "completing the third ring", read here as fully planted.
- The wormhole only lets you visit. A gate built across it is the link: cost 1 Prism + 10 x the slower system's Lumen/s, paid by the system you're in. It gives both systems N = 1 + 0.05 per gate, and moves one Tint at a time from the system with more of a color to the one with less, at 0.1 x min(Tide strength) Tints/s.
- Home hue: panes of the home family work 50% harder (output, Tide presses, Ember/Verdance boosts, Abyss storage).
- Ocean World twist: its outer ring turns one slot every game hour, carrying panes with it.
- Each system has its own Lumen, pigments and panes; Afterglow, Heirlooms and the gallery are shared. Saves from the one-system version load as system 1.
- Ember and Verdance give +10% per growth stage of the giving pane.
- Bloom = all 36 panes Radiant. The Afterglow divisor is 1e5, not the doc's 1e6.
- Heirlooms: Rooted ring, Quick roots, Deep cellar.
- Not built yet: more than two systems, constellations (loops of 3+), the galaxy map, the other system types, Ocean World bloom reward, story, sound.

## Earlier version

The November version (tile patterns with suns, gates and knots) is kept in `archive/tile-patterns/`. Serve the repo root and open `/archive/tile-patterns/` to play it. `npm test` runs its tests.
