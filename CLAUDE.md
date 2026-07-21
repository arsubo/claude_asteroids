# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A clone of the classic arcade game Asteroids, rendered on an HTML5 canvas. Pure vanilla JavaScript — no framework, no bundler, no dependencies, no build step. The entire game (input, entities, physics, collisions, rendering, game loop) lives in one file: `game.js`. `index.html` just sets up an 800x600 `<canvas>` and loads the script.

## Running

There is no build/test/lint tooling in this repo. To run the game:

- Open `index.html` directly in a browser, or
- Serve it locally: `npx serve .` then visit `http://localhost:3000`

To verify a change works, open the page in a browser and play — there are no automated tests.

## Architecture

Everything is in `game.js`, organized top-to-bottom into clear sections (marked with `── Section ──` comment banners):

1. **Input** — `keys` (held) and `justPressed` (edge-triggered) maps populated by `keydown`/`keyup` listeners; `pressed(code)` consumes a just-pressed flag once.
2. **Utils** — `wrap` (toroidal position wrap), `dist`, `rand`, `randInt`.
3. **Entity classes** — `Bullet`, `Asteroid`, `Ship`, `Particle`. Each has its own `update(dt)` and `draw()`; there's no shared base class or entity-component system.
4. **Game state** — module-level `let` variables (`ship`, `bullets`, `asteroids`, `particles`, `score`, `lives`, `level`, `state`) rather than a state object/class. `state` is a string machine: `'playing' | 'dead' | 'gameover'`.
5. **`update(dt)`** — branches on `state` first, then advances entities, filters dead ones out of arrays (arrays are reassigned via `.filter`, not mutated in place), and runs collision checks (bullet↔asteroid, ship↔asteroid) by brute-force O(n*m) distance checks.
6. **`draw()`** — clears canvas, draws particles → asteroids → bullets → ship → HUD, then a game-over overlay if applicable.
7. **Main loop** — `requestAnimationFrame` loop computing `dt` in seconds (capped at 0.05s to avoid physics blowups after tab-switch stalls).

### Key mechanics to know before editing

- **World is toroidal**: all moving entities wrap position via `wrap(v, W/H)` — canvas is 800x600 (`W`, `H` constants at top).
- **Asteroid sizes**: 3 = large, 2 = medium, 1 = small, indexed into `RADII`, `SPEEDS`, `POINTS` arrays. `Asteroid.split()` turns one asteroid into two of `size - 1` (small asteroids don't split further).
- **Ship invincibility**: `ship.invincible` counts down after spawn/respawn; collision checks are skipped while `> 0`, and the ship blink-hides itself in `draw()` during this window.
- **Level progression**: when `asteroids.length === 0`, `nextLevel()` fires, increasing asteroid count (`3 + level`) and resetting the ship/bullets/particles.
- All gameplay text (HUD labels, game-over message) is in Spanish, matching the README.

### Known gap

The README advertises power-ups and a "shooting star" asteroid type as features, but no such code exists in `game.js` yet (only the base large/medium/small asteroid split logic is implemented). Don't assume these exist — check the code, not just the README, before referencing them.
