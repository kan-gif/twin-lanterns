# 秋月夜 · 双灯找不同 Twin Lanterns

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/kan-gif/twin-lanterns/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/kan-gif/twin-lanterns/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

A moonlit spot-the-difference game: two near-identical lantern-lake pictures
side by side, seven differences hidden in each of three scenes （湖畔灯会
Lantern Lake, 暮色集市 Dusk Market, 雪夜双灯 Snowy Twin Lanterns). Found
differences are ringed in green on both pictures, a counter and checklist
track how many remain, and a magnifying glass follows your mouse.

Built as an entry for the make.fun "Make the best spot the difference game"
bounty. Original idea, art (drawn in code on a canvas), names and sounds
(generated with Web Audio) — no external assets and no network requests.

## How to play

1. Compare the left and right pictures. Click either picture on a difference
   to mark it: a missing cat, a recoloured lantern, a crescent moon, a sail
   without stripes, a dark window, an extra bird, a missing blossom cluster…
2. Each find scores 100 plus a combo bonus; a wrong click costs 30 points
   and breaks the combo. The checklist reveals each difference's name as you
   find it, and the HUD counts down how many remain.
3. You have 3 hints per level (H, −50 points) that circle one remaining
   difference, and a per-level timer. Find all 7 to advance; finish all
   three scenes for a star rating.

## Controls

- Mouse / touch: move for the magnifying glass, click to mark a difference.
- Keyboard: arrow keys move the crosshair, Tab switches picture,
  Space/Enter marks, H hint, R restart.

## Run locally

No dependencies and no build step. The game is a single static file:

```bash
node serve.ts          # then open http://localhost:8080
```

or serve `game/` with any static HTTP server, or open `game/index.html`
directly in a desktop browser. It plays fully offline.

## Repository layout

- `game/index.html` — the complete game (canvas rendering, inline CSS/JS).
- `main.ts` — Node 22 entry point that copies `game/` and `screenshots/` to
  the output directory and writes `dossier.json` (set `MAKEFUN_OUTPUT_DIR`
  outside the grader).
- `vendor/makefun-game.ts` — the make.fun kit library, copied unchanged.
- `screenshots/` — real renders of the game (gameplay with magnifier,
  level 2, start screen, completion).
- `shots.json` — the screenshot poses used to take them (`?shot=...`).
- `serve.ts` — a tiny static server for local play-testing.

## License

MIT — see [LICENSE](LICENSE). SPDX-License-Identifier: MIT
