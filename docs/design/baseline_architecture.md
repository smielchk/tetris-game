# Tetris MVP - Baseline Architecture

## 1. Module Structure
The current project is implemented as a monolithic single-page web application. 
- **`src/index.html`**: The single source of truth containing all markup, styles, and logic.
  - **HTML**: Provides the basic structure (Canvas element, Score display).
  - **CSS (Inline)**: Minimal styling for the dark theme and layout.
  - **JavaScript (Inline)**: Contains the entire game engine, game loop, and state management.

There is currently no separation of concerns into distinct files (e.g., no separate `.js` or `.css` files) and no build system or module bundler (like Webpack or Vite) is used.

## 2. Dependencies
The application is entirely self-contained with **zero external dependencies**.
- Pure Vanilla JavaScript (ES6+ features used).
- HTML5 Canvas API for rendering.
- No external libraries or frameworks (e.g., no React, no lodash).
- No external assets (images, fonts, or sounds). Pieces are drawn programmatically using simple shapes and colors.

## 3. Core Mechanisms

### 3.1 State Management
The game state is maintained globally within the script via two primary structures:
- **`arena`**: A 12x20 2D array (matrix) representing the playfield. Values are integers where `0` is empty space, and numbers `1-7` represent different colored blocks.
- **`player`**: An object containing the currently active, falling piece. It holds:
  - `pos`: Object with `x` and `y` coordinates.
  - `matrix`: A 2D array representing the shape of the current piece.
  - `score`: The player's current score.

### 3.2 Game Loop & Timing
- Powered by `requestAnimationFrame()` calling an `update()` function.
- Calculates `deltaTime` to ensure smooth game speed regardless of frame rate.
- Uses `dropCounter` and `dropInterval` (default 1000ms) to trigger automated downward movement (`playerDrop()`).

### 3.3 Rendering Engine
- **HTML5 Canvas 2D API**: Rendering is done on a `<canvas>` element.
- **Scaling**: The canvas context is scaled by `20` (`ctx.scale(20, 20)`), meaning 1 logical unit in the game matrix maps to 20x20 pixels on screen. This abstracts away pixel math.
- **Drawing (`draw()` and `drawMatrix()`)**: Clears the board to black on every frame, draws the static `arena` blocks, and then overlays the active `player` piece.

### 3.4 Game Logic & Physics
- **Piece Generation (`createPiece`)**: Defines the 7 classic Tetromino shapes (T, J, L, O, S, Z, I) as numerical 2D arrays.
- **Collision Detection (`collide`)**: Iterates through the player's matrix and compares it against the `arena` bounds and existing blocks to prevent illegal moves or out-of-bounds errors.
- **Movement (`playerMove`, `playerDrop`)**: Tentatively updates coordinates. If a collision is detected, the move is reverted. If a downward drop causes a collision, the piece is "merged" into the arena.
- **Rotation (`playerRotate`, `rotate`)**: Transposes and reverses the 2D array of the piece. Implements a basic "wall kick" algorithm to push the piece away from walls/blocks if a rotation causes an intersection.
- **Line Clearing (`arenaSweep`)**: Scans the arena from bottom to top. Fully occupied rows are spliced out, and new empty rows are unshifted to the top. Scores increase geometrically for consecutive lines cleared simultaneously.
- **Game Over / Reset (`playerReset`)**: Spawns a new random piece at the top. If it immediately collides upon spawn, the `arena` is wiped clean and the score resets to 0.

### 3.5 Input Handling
- Uses a global `keydown` event listener mapping legacy `keyCode` properties to game actions:
  - `37` (Left Arrow): Move Left
  - `39` (Right Arrow): Move Right
  - `40` (Down Arrow): Soft Drop
  - `38` (Up Arrow): Rotate Clockwise
