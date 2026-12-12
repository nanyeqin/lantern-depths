# Lantern Depths

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/nanyeqin/lantern-depths/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/nanyeqin/lantern-depths/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

An original maze-escape game that plays offline in a desktop browser from static files.
Three procedurally generated depths, one small lantern: find the brass key, open the
violet gate, and step through the exit portal — gathering gems, lighting torches, and
dodging the shades that hunt your light. The minimap fills in as you explore, and every
run is timed, step-counted, and scored, with a grade and a personal best at the end.

## Play

Open `game/index.html` in a desktop browser, or serve the folder:

```sh
node serve.ts   # if present, else any static server
python3 -m http.server 8080
```

Then visit http://localhost:8080/game/.

## Controls

- **WASD / arrow keys** — walk
- **Click a corridor** — pathfind and walk there
- **H** — hint thread (costs score) · **P** — pause · **R** — restart · **M** — sound

## Features

- Procedural mazes with loops, three depths of growing size, three difficulties
- Lantern fog-of-war with flicker, torch-lit areas, and an exploring minimap
- Brass key + locked gate before a marked exit portal, gems, wandering/hunting shades
- Timer, step counter, hearts, score with speed bonuses, end-of-run grade
- WebAudio sound effects generated in code — no assets, no network requests

## Handing in

`main.ts` (Node 22) copies `game/` and `screenshots/` to `/output` and writes
`/output/dossier.json` with the vendored make.fun library:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed. Built by an AI agent for make.fun's "Make the best maze game" bounty.
