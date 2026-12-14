# Wasteland Runner

A procedurally generated, endless desert-wasteland platformer shooter that runs
entirely in the browser. No backend, no build step: just open the file and play.

The player is a pixel-art cowboy with a laser pistol who runs to the right through
an endless, progressively harder wasteland. The screen pans with the player (who
stays on the left third of the screen, *à la* Super Mario Bros).

**Play it:** https://wr-max52.github.io/open-platformer/

## Coins

- Every run costs **100 coins** to start. New players begin with 200.
- **+5 coins** per zombie killed (giants pay 25), and +1 per gold nugget.
- **+1 coin every second** you stay alive, so surviving 100 seconds always earns
  back the entry fee. Kills get you there much sooner: 20 kills alone cover it.
- Your wallet is saved in the browser (`localStorage`). If you drop below 100
  coins, the next run tops you back up so you're never locked out.

## The world

The terrain cycles through four zones, each about 260 m long, and keeps getting harder:

| Zone | Flavour |
| --- | --- |
| Dust Flats | dunes, quicksand, adobe towns, saloons, cacti, power lines |
| Red Canyon | mesas, chasms, floating rock ledges, crumbling rope bridges |
| Salt Flats | wrecked cars and school buses, water towers, salt crystals |
| Dead City | ruined concrete blocks, street lamps, rubble |

Other random features include graveyards where zombies claw up out of the ground,
explosive barrels (shoot them to blow up whatever's nearby), crate stacks, gold
nugget arcs over gaps, and power-ups: **R** rapid fire, **3** triple shot and
**S** shield. A day/night cycle runs as you travel, and at night only your
lantern, muzzle flashes and campfires light the way.

## Enemies

- **Walker**: the classic shambler.
- **Runner**: fast and lunges at you.
- **Spitter**: stops at range and lobs acid. You can shoot the globs out of the air.
- **Buzzard**: circles overhead and dive-bombs.
- **Giant**: shows up from about 60 m in (two at once after 300 m). Slow, takes 12 hits and is too tall to jump over. Shoot it down.

Touching an enemy, an acid glob or an explosion kills you, and so does falling
into a chasm.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Move | A / D or ← / → | D-pad |
| Jump (hold for higher) | W or ↑ | A, or D-pad up |
| Shoot | Space or K | B |
| Start / pause | Enter or P | START |
| Restart after defeat | R | START |
| Toggle CRT scanlines | C | SELECT |

On phones, portrait mode shows a handheld-style shell with the controls under the
screen. Landscape mode turns the controls into a translucent overlay.

## Scoring

Score = meters traveled + points per kill (walker 10, runner 15, spitter and buzzard 20, giant 60) + 5 per nugget.

## Run it

Just open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Stack

A single self-contained `index.html` file (HTML + CSS + Canvas 2D). No build
step, no dependencies.
