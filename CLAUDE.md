# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A collection of browser-playable games built with vanilla HTML5 Canvas + JavaScript. No build tools, no frameworks, no dependencies — every game is a single self-contained `.html` file that runs by opening it directly in a browser.

## Running Games

Open any `.html` file directly in a browser:
```
open shooter.html
open tictactoe.html
```

Or serve locally (useful for testing with proper HTTP):
```
python3 -m http.server 8080
```

There is no build step and no package manager.

## Deploying

Hosted on Netlify (anonymous deploy — claim it at netlify.com to make permanent):
- Shooter: `http://extraordinary-basbousa-6b55ff.netlify.app/shooter.html`
- Tic Tac Toe: `http://extraordinary-basbousa-6b55ff.netlify.app/tictactoe.html`

To redeploy after changes:
```
netlify deploy --dir . --prod --allow-anonymous
```

## Architecture

### Single-file game structure (`shooter.html`)

All game logic lives in one `<script>` tag, organized into clearly commented sections in this order:

1. **CONSTANTS & CONFIG** — canvas dimensions, color palette, tuning values (speeds, cooldowns, damage)
2. **LEVEL DEFINITIONS** — `LEVELS[]` array of hand-authored wave configs; `generateLevel(id)` for procedural scaling beyond level 3
3. **AUDIO ENGINE** — Web Audio API oscillator synthesis (no audio files); all sounds created lazily on first user gesture
4. **CANVAS UTILS** — `clamp()`, `rand()`, `randInt()`, `hexDarken()`
5. **ENTITY FACTORIES** — `createPlayer()`, `createEnemy(type, x, y, levelConfig)`, `createBullet()`, `createParticle()`
6. **COLLISION** — circle-circle overlap tests; `checkCollisions()` handles all bullet/enemy/player interactions
7. **GAME STATE MACHINE** — `setGameState(s)` transitions between `'menu' | 'playing' | 'levelComplete' | 'gameOver'`
8. **INPUT** — `keys{}` map for keyboard, `mouse{x,y,down}` updated from canvas events; audio context initialized on first gesture here
9. **GAME LOOP** — `requestAnimationFrame` loop with delta time capped at 50ms; `update(dt)` → `render()`

### Key data flow

- `waveState` drives enemy spawning: waves load into `spawnQueue[]`, released one at a time per `spawnInterval`; `waitingForNextWave` flag gates inter-wave delays
- All entities use circle collision (`radius` field); positions are world-space canvas pixels
- `player`, `enemies[]`, `playerBullets[]`, `enemyBullets[]`, `particles[]` are module-level arrays mutated each frame; dead entries are spliced out after each update pass
- Rendering pipeline: background → bullets → particles → enemies → player → particles (fg) → HUD → overlay (HUD and overlay drawn outside the shake `ctx.save/restore`)

### Enemy types

| type | behavior |
|------|----------|
| `basic` | direct chase |
| `fast` | oscillating flanker path using `sin(legPhase)` offset |
| `shooter` | slow chaser that fires `enemyBullets` on a timer |

### Level config format
```js
{
  id, 
  waves: [ { enemies: [{type, count}], delay } ],
  enemySpeedMult,   // multiplied into all enemy speeds
  spawnInterval,    // ms between individual enemy spawns within a wave
}
```

## Git & GitHub

- Remote: `https://github.com/NiharVete/browser-games`
- Branch: `main`
- Commit after every meaningful change; push when asked
- Keep commit messages concise and descriptive of intent, not just what changed
