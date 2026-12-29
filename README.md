# glacier-house-curling

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/laoke2555-png/glacier-house-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/laoke2555-png/glacier-house-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

**Glacier House Curling** — a complete, original curling match in one static
page. Four ends, four stones a side, the hammer throwing last. Aim with the
mouse, set the weight (guard · draw · takeout), choose your turn so the stone
curls around the guard, then sweep hard to carry a light draw into the house.
An AI skip reads the ice against you at three levels, or play local
two-player on one keyboard.

## How to play

- **Aim** — mouse, or ←/→ for a fine line; the dotted guide previews the curl
- **Weight** — mouse wheel or W/S; presets on 1 (guard), 2 (draw), 3 (takeout)
- **Turn** — Q out-turn, E in-turn; the bend grows as the stone slows
- **Deliver** — click or SPACE
- **Sweep** — hold SPACE / mouse / F while it slides: less friction, less curl,
  with a visible brush trail on the ice
- **Rules** — real scoring (closest to the button counts, one per stone inside
  the opponent's best), hog-line and back-line removal, hammer passes to the
  team that did not score, extra end if tied
- **Extras** — stone collisions with momentum, procedural WebAudio (slide,
  clacks, chimes), pause/help/mute, match wins remembered locally

## Run it

Open `game/index.html` in desktop Chrome — no build step, no network requests.
Or serve the folder with any static server. The hand-in program (Node 22):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>
