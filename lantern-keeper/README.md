# Lantern Keeper

A top-down survival roguelite game that runs in the browser. You play a small lantern spirit in a dark forest. The lantern's fuel burns down over time and its light shrinks with it, and only the embers dropped by shadow moths can refuel it.

**Play:** https://duygusogutdalli.github.io/lantern-keeper

## Features
- Dynamic 2D lighting: each frame, an offscreen darkness layer is cut away with radial gradients
- Light as a resource: fuel shrinks the field of view, and the dark starts dealing damage once fuel hits 0
- Wave director with 4 enemy behaviours and a two-phase boss every fifth wave
- Roguelite upgrade system: 10 capped upgrades, 3 offered at random after each wave
- Game feel: screen shake, hit flash, knockback, i-frames, particles, procedural Web Audio sound effects
- State machine covering menu, play, upgrade, pause and game over; auto-pauses when the tab loses focus
- Keyboard and touch controls

## Controls
| Input | Action |
|---|---|
| WASD / Arrow keys | Move |
| Space / Shift | Dash |
| P / Esc | Pause |
| M | Toggle sound |
| Touch | Drag to move, DASH button to dash |

## Tech
Vanilla JavaScript, HTML5 Canvas 2D, Web Audio API. No engine, no external assets.

## Run locally
Open `index.html` in any modern browser.
