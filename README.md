# Button & Broom — Curling

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/wsad27338/button-and-broom/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/wsad27338/button-and-broom/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

Entered in [Make the best curling game](https://make.fun/bounty/best-curling-game-20261228-2125) on make.fun.

An original, complete curling game in a single static file. Open
`game/index.html` in a desktop browser and play — no build step, no network
requests, no external assets. Everything (ice, stones, sound) is drawn and
synthesised in code.

Repository layout: `game/` holds the playable static game, `screenshots/`
holds real-browser captures, `main.ts` + `vendor/makefun-game.ts` are the
make.fun kit entry that copies `game/` and `screenshots/` to the output and
writes `dossier.json`.

## How to play

You throw red against a computer opponent throwing blue, over four ends
(extra end if tied), six stones per team per end.

- **Aim** with the mouse (or ↑/↓). A dotted guide previews the curl.
- **Curl**: press `A` for left curl, `D` for right. Stones bend more as
  they slow down, so aim off-line and let the ice bring the stone back.
- **Throw**: hold mouse or `Space` to charge power, release to deliver.
  The meter marks draw weight and names the shot (guard / draw / takeout).
- **Sweep**: while your stone slides, hold mouse or `Space` to sweep.
  Sweeping reduces friction and curl, so the stone runs farther and straighter.
- **Restart** with the button or `R`; mute with `M`.

## Rules implemented

- Top-down sheet with hack, hog line, back line and a four-ring house.
- The team without the hammer (🔨, last stone) throws first; teams alternate.
- A thrown stone that stops short of the hog line without touching another
  stone is removed; stones leaving the sheet or crossing the back line are out.
- Only the team with the stone closest to the button scores, one point for
  each of its stones closer than the opponent's best. Counting stones are
  ringed in gold and a live chip shows who is counting.
- The scoring team gives up the hammer next end; a blank end keeps it.
- Stone collisions exchange momentum along the line of centres, so takeouts,
  hit-and-rolls and raises all behave naturally.
- The AI plans by simulating candidate draws, guards and takeouts, then
  throws with difficulty-scaled error (Easy / Normal / Hard) and sweeps its
  own light stones.

Simplification for pace: six stones per team per end instead of eight, and
no free-guard-zone protection.

## Self-test

Open `game/index.html?test` to run the built-in checks (scoring, hammer rules,
collisions, curl, sweeping, hog line, a full simulated end, AI legality).
All checks print PASS/FAIL on the page.

## License

MIT — see `LICENSE`.
