# Twinlight Atelier — Spot the Difference

[![make.fun](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/itserwe/twinlight-atelier/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/itserwe/twinlight-atelier/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400)

Four hand-painted scenes, each painted twice — seven quiet lies hide in every twin.

**Twinlight Atelier** is a spot-the-difference game drawn entirely in code on
`<canvas>`: no images, no libraries, no network. Every scene — a harbor at
dawn, a snowbound alpine cabin, a lantern-lit night market, and an
observatory under a ringed planet — is painted by the same procedural brush
twice, with exactly seven deliberate differences in the twin.

## How to play

- Click either painting where the two disagree. Found differences are ringed
  in teal on both panels, with a counter and progress pips up top.
- A wrong guess costs 5 seconds and breaks your streak; a hint rings one
  hiding difference in gold for 40 points.
- Score grows with your streak (up to ×5), and leftover time pays a bonus.
- Keyboard: `1–4` switch scene, `H` hint, arrow keys move a crosshair,
  `Enter` marks, `M` toggles the soft WebAudio chimes.

## Run it

Serve the `game/` folder with any static server (or `node serve.ts` from the
repo root) and open it in a desktop browser. It plays fully offline.

## Structure

- `game/index.html` — the whole game: paint kit, four scene painters, game logic.
- `main.ts` — hands `game/` and `screenshots/` to the grader and writes the dossier.
- `screenshots/` — real renders of the game in its cover, market, observatory
  and win states.
