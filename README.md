# Stone Age (Throw Rocks)

A casual browser game. Stroll down a winding park path in a soft, semi first person view and sling rocks at old people. Slapstick, family friendly, no fail state: only score.

**Version:** 0.0.1 (playable MVP) · Single file, vanilla JS, no dependencies. Open `index.html` in a browser.

## Controls

| Input | Action |
|---|---|
| Mouse or touch: drag back, release | Aim and throw (pull distance = power) |
| Left / Right or A / D | Steer aim |
| Hold Space, release | Charge power, throw |
| P / Esc, R, H | Pause, restart, debug readout |

## Design in brief

- Auto-walk at a set speed along a curving path; each level is a fixed-length scene.
- Spawns: hand-placed authored elders per level, plus a dynamic layer on Normal and Hard that scales with the player's hit rate. Hit rate counts both throw results and elders walked past (rolling window of 10 events).
- No life bar. Missing an elder only costs the chance to score.
- Combos and streaks are deferred until after the MVP is playtested.

## Extending

Content is plain data at the top of `index.html`: `ROCK_TYPES`, `ELDER_TYPES`, `DIFFICULTIES`, `LEVELS` (including `placed` spawns, `dynamic` spawn settings, and `curve` sine layers for path bends). Core classes (`Entity`, `Elder`, `Rock`, `Spawner`, `HitRate`) can be subclassed. In the browser console, `StoneAge.game.walkMul = 2` changes walk speed live.

## Changelog

- **0.0.1** First tagged state: pseudo 3D walk, slingshot (mouse, touch, keyboard), one rock type, one elder type, one level, three difficulties, hit-rate-driven spawning, curving path.
