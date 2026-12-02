# Rubik's Cube solver

Two-phase (Kociemba) solver in one file, no dependencies. `main.ts` is the minified build.

Run: `node main.ts` — reads `/input/<id>/cube.txt` (54 facelets, URFDLB order), writes `/output/<id>/solution.txt` (half-turn metric).

- Tables are built at start-up; nothing is precomputed or stored.
- Each cube is searched from six starts (three axes, cube and inverse) with up to four pre-moves and one shared bound.
- Short phase-2 endings are read from an exact near-solved table instead of being searched.
- A first answer is written for every cube, then improved within a fixed node pool shared by the set, longest answers first.
- No clock, randomness, network or child processes: same input, same output.

MIT licence.
