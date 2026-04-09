# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running the game

Open any game file directly in a browser — no build step, no server needed:
```
open shooter.html
```

Or double-click the file in Finder. Changes take effect on the next browser reload.

## Git workflow

Every meaningful change must be committed and pushed immediately after completion:
```bash
git add <files>
git commit -m "descriptive message"
git push
```

Remote: `https://github.com/Ronenol/browser-games` (branch: `master`)

## Architecture — shooter.html

The entire game is a single self-contained HTML file (~620 lines). All code lives in one `<script>` block with no external dependencies. The sections are marked with `// ── SECTION ──` banners:

### Game state machine
One global `state` string drives the main loop: `MENU → TRANSITION → PLAYING → TRANSITION → … → VICTORY | GAMEOVER`. The `loop()` function (called via `requestAnimationFrame`) branches on `state` first and either renders a screen or runs the full update+render pipeline.

### Data model
- **`player`** — object recreated each level by `initLevel()`. Fields: position (`x`,`y`), velocity (`vx`,`vy`), `hp`, `angle` (radians toward mouse), `shootCd` (frames until next shot), `walkCycle` (animation phase), `iframes` (invincibility frames after hit).
- **`enemies[]`** — each entry has `type` (`grunt|speeder|tank|shooter`), physics fields, `hp`, `hitFlash` (frames of white flash), `walkCycle`, and type-specific fields (`zigDir`/`zigTimer` for speeder, `shootCd` for shooter).
- **`bullets[]`** — `{x, y, vx, vy, owner:'player'|'enemy', r}`. Iterated in reverse so splice is safe.
- **`particles[]`** — `{x, y, vx, vy, life, maxLife, color, r}`. Purely visual, no gameplay effect.

### Level definitions
`LEVEL_DEFS` is a 5-element array of spawn group arrays. `ENEMY_DEFS` holds the static stats per type (radius, speed, hp, color, score value). To add a new enemy type, add an entry to `ENEMY_DEFS` and add a draw branch in `drawEnemy()`.

### Rendering
All drawing uses `ctx.save()/ctx.restore()` + `ctx.translate()` so each entity draws relative to its own origin. Characters are built from canvas primitives (arcs, ellipses, lines) — there are no image assets. Walk animation is driven by `Math.sin(walkCycle)` to oscillate legs. The gun arm on the player rotates via `ctx.rotate(p.angle)` after translating to the player's center.

### Collision
Circle-circle only. All radii are stored on the entity. The player's effective hit radius is hardcoded to 18 in `updateBullets()` and `updateEnemies()`.

### Input
- `keys` object updated by `keydown`/`keyup` — checked each frame in `updatePlayer()`.
- `mouse` object updated by `mousemove`/`mousedown`/`mouseup`. Auto-fire fires every `shootCd` frames while `mouse.down` is true.
- UI button clicks are handled in `handleClick()` by checking bounding-box hit tests against hardcoded button coordinates matching what `drawMenu/drawGameOver/drawVictory` render.
