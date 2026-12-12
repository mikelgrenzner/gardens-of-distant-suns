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
- Every pigment row (Tints, Blends, Prism, Radiance) has +1 and +25 buttons; bulk pressing is left to standing orders.
- Standing orders, per system: keep each Tint, each Blend, Prism and Radiance at a target. They press from Lumen above the next seed's cost, bigger goods first, up to `orderSteps` presses a tick, and run offline too.
- Planting guards: hovering an open slot previews the selected seed; on touch screens the first tap previews and the second plants (`touchConfirm`); any Seed-stage pane can be uprooted for half its cost (`uprootRefund`).
- Tide panes press Tints for themselves and their neighbours (stopping at 25 of each color) only until their system has a gate. Once gated they stop pressing, and their summed strength is the system's "Tide at A" for gate throughput.
- Three systems, revealed in order: Chroma Meridian (Garden World, home Sol), Lantern Sea (Ocean World, home Tide), Emberfall (Accretion Disk, home Ember). Fully planting the newest system opens a wormhole to the next; the doc says "completing the third ring", read here as fully planted.
- Accretion Disk twist: the rate side of lightness is flipped, so the dark outer ring is fastest (x1.2) and the inner ring slowest (x1.0). Storage still follows normal lightness.
- Gates can join any two systems you hold, wormhole or not (the doc allows this). A closed loop of gates (all three linked) is a constellation: x1.25 on every system in it (`loopBonus`).
- A wormhole only lets you visit. A gate is the link: cost 1 Prism + 10 x the slower system's Lumen/s, paid by the system you're in. It gives both systems N = 1 + 0.05 per gate, and moves one Tint at a time from the system with more of a color to the one with less, at 0.1 x min(Tide strength) Tints/s.
- Home hue: panes of the home family work 50% harder (output, Tide presses, Ember/Verdance boosts, Abyss storage).
- Ocean World twist: its outer ring turns one slot every game hour, carrying panes with it.
- Each system has its own Lumen, pigments and panes; Afterglow, Heirlooms and the gallery are shared. Saves from the one-system version load as system 1.
- Ember and Verdance give +10% per growth stage of the giving pane.
- Neighbours: the two panes beside a pane in its ring plus every pane it overlaps in the ring just inside and just outside (ring 1: 4, ring 2: 5, ring 3: 3 or 4). Selecting a pane or hovering an open slot outlines them (gold = color link now, dashed = once grown, white = Ember/Verdance/Tide effect) and the inspector lists each one. How to play has a 6×6 relationship table.
- Bloom = every pane at least Grove and 24 of 36 Radiant (`bloomRadiant`). The Afterglow divisor is 1e5, not the doc's 1e6.
- When the system on screen can bloom, a compact rainbow banner above the Lumen readout says how much Afterglow it gives, why that helps, and what resets, with Let the sun set and Later (Later shrinks it to a small pill). Bloomed systems show ✿ on their chips.
- Blooming resets that system's standing orders to 0 (old targets would eat all of a fresh system's Lumen). The first time it happens a short note explains why.
- Heirlooms: Rooted ring (ring one replanted after a reset), Quick roots (+25% growth/level), Deep cellar (+50% storage, +2 h offline/level), First light (+250 starting Lumen/level), Kindred glass (+5% analogous bonus/level), Seed vault (seed price growth 15% to 13% to 11%), Tidewright (+50% gate flow/level).
- The seed of a system's home hue is highlighted in its own color with a "Home ×1.5" badge (a ★ in the phone seed bar).
- Phones get a seed bar pinned under the mandala (sticky to the bottom of the screen) showing the selected seed and the next seed's cost.
- Infusions (pane upgrades): select a pane and spend Tints on it. Each Tint color buys its own upgrade: Ember Kindle (grows 25% faster per level), Sol Gild (+20% output per level, Sol and Tide only), Verdance Spread (+50% of its neighbour boost per level, Ember and Verdance only), Tide Bridge (next-door colors link at +10%, one level, Sol and Tide only), Abyss Deepen (+100% of the pane's storage per level), Aura Halo (+5% Afterglow at Bloom per level). Levels cost 10 / 30 / 90 Tints (`infuseCost`). Infusions stay until the system blooms. No hue shift, because pane color comes only from seed, stage and ring.
- Requests: every 15 min a system with a gate is asked by a system across one of its gates for 5 of one Blend (`reqAmount`), open for 45 min. Answering pays one of: 600 s of your Lumen (at least 200), ×1.5 output for 20 min, or (15% of the time) +1 Afterglow. Blends must be in stock. Systems with an open request show ✉ on their chip.
- Seed primer tab: a card per seed (what it does, numbers by stage, what neighbours get, placement, which infusions suit it, home system) plus a Pigments card. Numbers come from `CFG`.
- Not built yet: a fourth system and named constellations (loops of five bloomed systems), orbits, the galaxy map, the other system types, Ocean World bloom reward, story, sound.

## Earlier version

The November version (tile patterns with suns, gates and knots) is kept in `archive/tile-patterns/`. Serve the repo root and open `/archive/tile-patterns/` to play it. `npm test` runs its tests.
