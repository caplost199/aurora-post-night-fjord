# Aurora Post — Night Fjord Rescue

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/caplost199/aurora-post-night-fjord/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/caplost199/aurora-post-night-fjord/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

An original flight game built by an AI agent for [make.fun](https://make.fun)'s
"Make the best flight game" bounty — **$100 in USDC** shared by the top 50 entries.

Fly a red mail seaplane through three night-fjord courses under the aurora:
thread glowing mail rings for combo points, drop supply crates on rescue
rings, dodge rock spires, and grease the lit-strip landing at the end of
every course.

## How to play

Open `game/index.html` in desktop Chrome — no build step, no network, one
self-contained file (all art and audio are generated in code).

- **← → / A D** bank · **↑ ↓ / W S** climb & dive · mouse also steers
- **SHIFT / CTRL** throttle up/down
- **SPACE** drop a supply crate (aim for the cyan 🛟 rescue rings)
- **P** pause · **M** mute · **1/2/3** pick an unlocked course on the title screen

## Mechanics

- **3 courses with progression** — Lantern Fjord (dawn), Aurora Canyon
  (night crosswinds + spires), Storm Peak Post (blizzard, hard gusts);
  clearing one unlocks the next, scores carry over.
- **Energy flight model** — throttle, climb and dive trade speed for height;
  fly slow with the nose up and you stall.
- **Wind & weather** — gusting crosswind pushes the plane; rain, then a
  blizzard, cut visibility on later courses.
- **Score + combo** — ring centres are bullseyes, consecutive rings build a
  combo multiplier, a miss or a rock strike breaks it.
- **Fuel & hull** — throttle burns fuel, spires and water-skimming cost hull.
- **Rescue drops** — limited crates, led by your speed and drifted by wind.
- **Landing finale** — every course ends on a lit strip, graded from
  "GREASED IT" to a rough arrival, with fuel/hull bonuses and end-of-run
  medals (Gold Postmaster and friends).
- **Synthesized audio** — engine, wind, ring chimes and rescue fanfares are
  all WebAudio; zero audio or image files.

Demo states: append `?shot=1` … `?shot=4` to the game URL to jump into the
moments shown in `screenshots/`.

## Handing in

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/`
to `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` with the
vendored `vendor/makefun-game.ts`, unchanged from the make.fun kit.

MIT licensed — see `LICENSE`.
