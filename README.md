# Wasteland Runner

A procedurally generated, endless desert-wasteland platformer shooter that runs
entirely in the browser. No backend, no save data — just open the file and play.

The player is a pixel-art cowboy with a laser pistol who runs to the right through
an endless, progressively harder desert. The screen pans with the player (who stays
on the left third of the screen, *à la* Super Mario Bros). Zombies spawn regularly;
one laser shot kills them. Touch a zombie and you're defeated.

## Controls

- **WASD** or **Arrow keys** — move / jump
- **Space** — shoot (in the direction you're facing)
- **R** — restart after defeat

## Scoring

Score = meters traveled + 10 per zombie killed.

## Run it

Just open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Stack

A single self-contained `index.html` file (HTML + CSS + Canvas 2D). No build
step, no dependencies.
