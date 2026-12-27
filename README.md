<h1 align="center">Pong</h1>

<p align="center"><b>A two-player Pong clone written in C with SDL2.</b><br>Pixel-font menus with drop shadows, and a character customisation screen where each player picks the colour of their paddle.</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-unfinished-c4601f?style=flat-square" alt="Status: unfinished">
  <img src="https://img.shields.io/badge/C-99-1d1c19?style=flat-square" alt="C99">
  <img src="https://img.shields.io/badge/SDL-2-1d1c19?style=flat-square" alt="SDL2">
  <img src="https://img.shields.io/badge/version-0.0.2-1d1c19?style=flat-square" alt="Version 0.0.2">
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#build">Build</a> ·
  <a href="#controls">Controls</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

<p align="center"><img src="screenshots/screen1.png" width="820" alt="The title screen: PONG in pale green pixel letters with a grey drop shadow, the version V 0.0.2 beside it, and PRESS ANY KEY TO CONTINUE in yellow at the bottom."></p>

---

## Features

- **Title screen.** The game's name and version in a pixel font, with a "press any key" prompt that bobs.
- **Character customisation.** Each player has their own half of the screen with a preview paddle. Click the `<` and `>` arrows to cycle through the colours, and the preview repaints at once. The arrows grow when the mouse is over them.
- **Ready up.** Player 1 presses `1` and player 2 presses `2` to lock in their choice. The prompt turns orange, and once both are ready the game moves on.
- **Loading screen.** Animated dots and four gameplay tips.
- **Game screen.** Both scores, the two paddles in the colours the players chose, and the ball.
- **3D text.** Every label is drawn twice, once in grey and offset, to give it a drop shadow.

## Status

This is a work in progress. Every screen exists and the flow from the title to the game works, but the match itself does not play yet: the paddles and the ball are drawn, and nothing moves.

## Build

You need SDL2 and SDL2_ttf. On macOS with Homebrew:

```bash
brew install sdl2 sdl2_ttf
```

The game uses the [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) font. Its path is hard-coded in `src/inc/game_ui.h` (`BMP_FONT`), so install the font and point that line at your copy.

The Makefile passes the wrong include folder for `SDL2/SDL.h`, so until it is fixed build with:

```bash
make CFLAGS="-I/opt/homebrew/include -D_THREAD_SAFE -std=gnu99" LDLIBS="-lSDL2 -lSDL2_ttf"
./bin/game
```

The paths assume Homebrew on Apple Silicon (`/opt/homebrew`).

## Controls

| Where | Input | Does |
|---|---|---|
| Title | any key | Go to character customisation |
| Customisation | click `<` / `>` | Previous / next paddle colour |
| Customisation | `1` / `2` | Player 1 / player 2 is ready |
| Anywhere | `Esc` | Quit |

## How it works

The game is a small state machine: `MENU` → `PLAYER_CUSTOMIZATION` → `LOADING` → `GAME`. `main()` runs the usual loop of `input()`, `update()` and `render()`, and `render()` draws whichever screen the current state belongs to.

| File | What it does |
|---|---|
| `src/state.c` | SDL setup, the state machine, input handling and the main render |
| `src/menu.c` | The title screen |
| `src/player_customization.c` | The two player panels, arrows and preview paddles |
| `src/loading.c` | The loading dots and tips |
| `src/game.c` | The game screen: scores, paddles and ball |
| `src/game_ui.c` | Shared drawing: 3D text, text effects, hoverable buttons, paddles, colour selection |
| `src/inc/colors.h` | The colour palettes |

## Roadmap

- [x] Title screen
- [x] Character customisation: paddle colour per player, hover effects, ready up
- [x] Loading screen with tips
- [x] Game screen layout: scores, paddles, ball
- [ ] Paddle movement: `W`/`S` for player 1, `↑`/`↓` for player 2 (already shown in the loading tips)
- [ ] Ball physics: serve with `Space`, bounce off walls and paddles, speed up on hits
- [ ] Scoring, and a game over screen (`game_over.c` is still empty)
- [ ] Use delta time in `update()` so the speed does not depend on the frame rate
- [ ] Give player 2 the same nine colours as player 1 (they cycle through six today)
- [ ] Settings screen (`game_settings.c` is a stub)
- [ ] Load the font from the repo instead of a hard-coded path
- [ ] Fix the Makefile include path, and stop tracking `bin/` and `build/`
