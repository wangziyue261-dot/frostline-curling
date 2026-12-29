# Frostline — Aurora Sheet Curling

[![make.fun](https://img.shields.io/badge/make.fun-best--curling--game-blue)](https://make.fun/bounty/best-curling-game-20261228-2125)

A complete top-down curling game for the desktop browser. Eight stones a side,
ends, the hammer, free guards — draw around a guard, freeze to shot stone, or
take it out, then sweep hard to hold the line. Play against a computer skip
that plans its shots on the same physics you throw with, or share the keyboard
with a second player.

## How to play

- **Aim** — move the mouse (or ↑ / ↓). The dotted line is your stone's path on
  empty ice; it fades past the hog line, so weight is still a skill.
- **Turn** — A / D or the mouse wheel. A turning stone curls late, around guards.
- **Weight** — hold Space or the mouse button and release to throw:
  Guard · Draw · Hit · Peel.
- **Sweep** — hold Space or the mouse while the stone slides. Brushing makes
  it run farther and straighter; let go and the curl takes it.
- **Scoring** — only the team closest to the button scores, one point per
  stone inside the opponent's best.
- **Hammer** — last stone of the end. Score and you give it up; blank the end
  and you keep it. Tied after the last end? One extra end decides it.
- **Free-guard zone** — during the first five stones, a guard cannot be
  knocked out of play.
- H help · P pause · R new match · M sound · Shift fast-forwards a slide.

Choose 4, 6 or 8 ends and a Casual, Club or Pro computer skip on the title
screen. All art is drawn in canvas and all sound is synthesized with WebAudio;
the game is original and loads nothing from the network.

## Run it

Static files, no build step:

```sh
node serve.ts        # then open http://localhost:8080
```

`main.ts` is the competition entrypoint: it copies `game/` and `screenshots/`
to the output directory and writes `dossier.json` with the vendored make.fun
library (`vendor/makefun-game.ts`, unchanged).

## Source layout

- `game/src/config.js` — sheet geometry, teams, ice tuning
- `game/src/physics.js` — sliding, curl, collisions, sweeping, shot simulation
- `game/src/rules.js` — ends, hammer, scoring, free-guard zone
- `game/src/ai.js` — the computer skip's shot planning
- `game/src/render.js` / `game/src/hud.js` — the rink, scoreboard and panels
- `game/src/audio.js` — synthesized granite, ice and brush sounds
- `game/src/input.js`, `game/src/main.js`, `game/src/shots.js` — input, the
  match loop, and the staged screenshot scenes

## License

MIT — see `LICENSE`.
