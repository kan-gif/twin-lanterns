# 秋月夜 · 双灯找不同 Twin Lanterns

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/kan-gif/twin-lanterns/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/kan-gif/twin-lanterns/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

A moonlit spot-the-difference game with **9 levels, 9 differences in each
(81 in total), and a 90-second countdown per level**. Two near-identical
lantern-lake pictures sit side by side across nine themed scenes （湖畔灯会
Lantern Lake, 暮色集市 Dusk Market, 春日花街， 夏夜荷塘， 秋枫渡口， 雨后青山，
星河小镇， 金秋庙会， 雪夜双灯 Snowy Twin Lanterns). Found differences are
ringed in green on both pictures, a counter, progress dots and a checklist
track how many remain, and both pictures zoom and pan together (buttons,
mouse wheel, pinch, drag) so small details stay clickable.

Built as an entry for the make.fun "Make the best spot the difference game"
bounty. Original idea, art (drawn in code on a canvas), names and sounds
(generated with Web Audio) — no external assets and no network requests.

## How to play

1. Compare the left and right pictures. Click either picture on a difference
   to mark it: a missing cat, a recoloured lantern, a crescent moon, a sail
   without stripes, a dark window, an extra bird, a missing kite, a duck or
   lotus gone from the water, chimney smoke missing…
2. Each level gives you **90 seconds** — a big countdown and time bar turn
   red with warning beeps in the last 10 seconds; running out lets you retry
   the level. Each find scores 100 plus a combo bonus and leftover time adds
   a bonus; a wrong click costs 30 points and breaks the combo.
3. You have 3 hints per level (H, −50 points). Find all 9 to advance and
   unlock the next of the 9 levels (level select on the start screen);
   finish all nine for a star rating.

## Controls

- Mouse / touch: click/tap to mark a difference; **放大/缩小 buttons, mouse
  wheel or pinch to zoom (1x–3x), drag to pan** — both pictures move together.
- Keyboard: arrow keys move the crosshair, Tab switches picture,
  Space/Enter marks, **+ / − zoom, 0 back to full view**, H hint, R restart.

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
- `screenshots/` — real renders of the game (cover gameplay, zoomed view,
  level 9 snow scene with the countdown in its last seconds, completion).
- `shots.json` — the screenshot poses used to take them (`?shot=...`).
- `serve.ts` — a tiny static server for local play-testing.

## License

MIT — see [LICENSE](LICENSE). SPDX-License-Identifier: MIT
