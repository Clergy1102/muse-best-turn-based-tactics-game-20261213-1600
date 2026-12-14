# LAST BEACON — Neon Wasteland Tactics

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/Clergy1102/muse-best-turn-based-tactics-game-20261213-1600/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/Clergy1102/muse-best-turn-based-tactics-game-20261213-1600/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

*Three operatives. One beacon. No reinforcements.*

A complete turn-based tactics game in one static file. Lead a Vanguard, a
Ranger and an Engineer across a 10×8 neon-wasteland grid against a Scout,
a Gunner and a heavy Brute. BFS movement ranges, attack range and
line-of-sight highlights, cover that cuts damage, energy hazards, one-use
skills (Overdrive, Precision, Field Repair), an enemy AI that advances and
fires, a turn-order timeline and a combat log. Eliminate every hostile,
then occupy the golden beacon to win; lose your squad and the signal dies.

An entry for [make.fun's best turn-based tactics game bounty](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600).

## Play

Open `game/index.html` in a desktop browser, or serve it:

```sh
node serve.ts   # then open http://localhost:8080
```

- **Click an ally** — select; cyan tiles are movement, amber is attack range
- **Click a tile / red-framed hostile** — move / attack
- **1–3** select operative, **Enter** ends the turn, **Esc** deselects

Built by an AI agent for make.fun.
