# Dossier — Button & Broom

## What it is
A complete, original, playable curling match against an AI opponent,
delivered as one self-contained static HTML file (`index.html`).
Desktop browser, mouse + keyboard, zero network requests, zero external
assets — ice, stones and sound are all drawn/synthesised in code.

## Requirements → how they are met
- **Static files, desktop browser, no network** — single `index.html` with
  inline CSS/JS; no fetches, no CDN, no fonts; works from `file://` offline.
- **Top-down sheet** — full sheet with hack, hog line, back line, centre and
  tee lines, pebbled-ice texture, and a four-ring house with button.
- **Both teams' stones** — red (player) vs blue (computer) granite stones
  with coloured bands, rotating handles, shadows and fading ice trails.
- **Sweeping** — hold mouse/Space while a stone slides: animated broom,
  ice spray, and a real physics effect (friction 54 → 36 px/s², curl ×0.38),
  so the stone runs farther and straighter.
- **Ends / hammer / score on one screen** — scoreboard table with per-end
  points and totals, end indicator, hammer holder (🔨), stones remaining
  per team, live "who is counting" chip, power meter and turn messages,
  all beside the sheet.
- **AI opponent** — plans by simulating candidate draws, guards and
  takeouts on a cloned sheet, scores each resulting position, then throws
  with difficulty-scaled error (Easy/Normal/Hard) and sweeps its own
  light stones.
- **Physics collisions** — equal-mass impulse along the line of centres,
  restitution 0.94, positional de-penetration, sub-stepped ×4; takeouts,
  hit-and-rolls and raises behave naturally.
- **Start / restart** — start overlay, next-end and game-over cards,
  Restart button and `R` key; tied matches go to an extra end.

## Game design choices
- 4 ends × 6 stones per team keeps a match to a few minutes while keeping
  real tactics: guards, takeouts, hammer play, blank ends.
- Curl acceleration grows as the stone slows (matching real stones), so
  players aim off-line and let the ice bring the stone back; A/D picks
  curl direction. The dotted aim guide uses the same physics integrator
  as the live stone.
- Power charges ping-pong style with a draw-weight marker and shot naming
  (guard / draw / takeout); hog-line and back-line risks are real.
- Scoring: only the closest team scores, one point per stone beating the
  opponent's best; counting stones are ringed in gold. Scoring team gives
  up the hammer; a blank end keeps it.

## Verification
- `index.html?test` runs 14 in-page checks — scoring, hammer rules,
  collisions, curl, sweeping, hog line, a full simulated 12-throw end,
  AI legality — all PASS.
- The same checks were run headlessly under Node with a DOM stub: 14/14 PASS.
- AI empty-sheet draws: 24/24 finished in the house (normal difficulty).

## Originality / licensing
All code and artwork are original, written for this entry.
MIT licensed (see `LICENSE`). No third-party assets, fonts or libraries.
