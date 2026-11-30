# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Vanilla JavaScript Tetris on HTML5 Canvas. No dependencies, no `package.json`, no build step, no test suite, no linter. UI text and the README are in Spanish — keep user-facing strings in Spanish.

## Running

```bash
open index.html                 # open directly
python3 -m http.server 8000     # or serve statically, then visit http://localhost:8000
```

Verify changes by playing in the browser; there are no automated tests.

## Architecture

Three files: `index.html` (DOM + two canvases + overlay), `style.css` (dark theme), `game.js` (all logic, loaded as a classic `'use strict'` script, not a module).

Key points in `game.js`:

- **All game state is module-level `let` globals** (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `lastTime`, `dropAccum`, `dropInterval`, `animId`). `init()` resets all of them and is also the restart handler — any new state must be reset there.
- **Cell values double as piece type and color index.** `PIECES[n]` shapes are filled with the value `n`, and `merge()` copies those values into `board`, so `COLORS[board[r][c]]` renders them. Index `0`/`null` means empty in `PIECES`, `COLORS`, and the board. Adding a piece type means adding to both arrays at the same index and updating the `* 7` in `randomPiece()`.
- **Collision** (`collide(shape, x, y)`) is the single source of truth for validity; movement, rotation (with simple horizontal wall kicks `[0,-1,1,-2,2]`), soft/hard drop, ghost piece, and game-over detection all go through it. Cells with `y < 0` are allowed (above the board).
- **Piece lifecycle:** `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. `spawn()` promotes `next` to `current`, generates a new `next`, redraws the preview, and calls `endGame()` if the new piece collides immediately.
- **Game loop:** `requestAnimationFrame(loop)` accumulates `dt` into `dropAccum` and applies gravity once it exceeds `dropInterval`. Pause/game over stop the loop via `cancelAnimationFrame(animId)`; resuming calls `loop()` directly after resetting `lastTime`.
- **Scoring/level:** `LINE_SCORES[cleared] * level`; soft drop +1/row, hard drop +2/row. `level = floor(lines/10) + 1`, `dropInterval = max(100, 1000 - (level-1)*90)` — recomputed only inside `clearLines()`.
- **Rendering** redraws the whole board each frame (`draw()`); the next-piece preview (`drawNext()`) is only redrawn on spawn. `drawBlock()` is shared by both canvases and takes the cell size as a parameter.

## Coupled constants

`COLS × BLOCK` and `ROWS × BLOCK` must match the `width`/`height` of `<canvas id="board">` in `index.html` (currently 300×600). The preview canvas (120×120) assumes a 4×4 grid of 30px cells (`NB` in `drawNext()`).
