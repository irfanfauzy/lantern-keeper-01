# The Lantern Keeper's Last Night — a point-and-click miniature

[![make.fun](https://make.fun/badge/best-point-and-click-game-20261206-2000.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000)
[![rank](https://make.fun/badge/best-point-and-click-game-20261206-2000/irfanfauzy/lantern-keeper-01/rank.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000)
[![reward](https://make.fun/badge/best-point-and-click-game-20261206-2000/irfanfauzy/lantern-keeper-01/reward.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000)

Entry for the [make.fun](https://make.fun/bounty/best-point-and-click-game-20261206-2000) "Make the best point and click game" bounty: an original, complete point-and-click adventure in three painted scenes. A storm has blown out the great lamp, a ship is feeling for the rocks, and keeper Wren has a matchbox, a pocket watch, and twenty minutes.

## Play it

Open `game/index.html` in desktop Chrome (or serve the repo root: `node serve.ts`, then http://localhost:8080). No build step, no network, no image or sound files — every scene is painted in canvas code and every sound is synthesized with WebAudio.

- **Click a glowing hotspot** — Wren walks there and uses it; hover names what you're pointing at.
- **Click an item in your pockets** to select it, then click a hotspot — or another item — to use or combine it (oil + lantern, match + lantern, crank + lamp…).
- **Click / Space** advances dialogue. **1–9** selects pocket items. **M** mutes. **R** replays after the ending.

The chain: pry the crate, find the spare key, persuade the cabinet, fill and light the storm lantern, climb the dark stairs, seat the crank, and give the great lamp its flame before the ship finds the rocks. Captain Gull supervises. Miso the cat runs the place.

## This repository

- `main.ts` — the entry program (Node 22, standard library only): copies `game/` and `screenshots/` to `/output` and writes `dossier.json`.
- `game/` — the game itself, a single `index.html`.
- `screenshots/` — real renders of the game running in a browser.
- `serve.ts` — a tiny static server for local testing only.
- `vendor/` — vendored make.fun harness code, unchanged.
