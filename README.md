# 🏓 Pong Game

A modern take on the classic Pong arcade game, built entirely with **HTML5 Canvas** and **vanilla JavaScript** — no dependencies, no build step. Just open `index.html` and play.

## Preview

![Pong Game Screenshot](https://user-images.githubusercontent.com/placeholder/pong-preview.png)

> **Play instantly** — open `index.html` in any modern browser.

---

## Features

### Core Gameplay
- **Player vs AI** — challenge a medium-difficulty AI opponent
- **Mouse or keyboard controls** — use `← →` arrow keys or move your mouse to steer the paddle
- **Progressive difficulty** — ball speed increases by 5% with every paddle hit
- **Win condition** — first to **5 points** wins

### Visual Effects
| Effect | Description |
|---|---|
| Ball trail | Fading ghost trail behind the ball |
| Speed colour | White → Yellow → Orange → Red as speed increases |
| Glow | Ball glows at high speed |
| Speed HUD | On-screen percentage showing current ball speed |

### Audio (Web Audio API)
- Paddle hit — short square-wave blip
- Wall bounce — soft sine-wave tap
- Score — rising triangle-wave tone

> No audio files required — all sounds are synthesised in-browser.

---

## Controls

| Input | Action |
|---|---|
| `SPACE` | Start game / restart after game over |
| `← →` Arrow Keys | Move player paddle |
| `MOUSE` | Move mouse left/right over the canvas to steer paddle |

---

## How to Play

1. Open `index.html` in any modern web browser.
2. Press **SPACE** to start.
3. Control the **green paddle** (bottom) with arrow keys or your mouse.
4. Stop the ball from passing your paddle.
5. Get the ball past the **red AI paddle** (top) to score.
6. First to **5 points** wins. Press **SPACE** to play again.

---

## Technical Details

- **Stack** — Pure HTML5, CSS3, JavaScript (no frameworks, no build tools)
- **Canvas** — 800 × 600 px
- **Audio** — Web Audio API (procedurally generated)
- **Browser support** — all modern browsers with HTML5 Canvas support

---

## Game Mechanics

### Ball Physics
- Starts from centre with a random direction each round
- Speed increases 5% per paddle hit, capped at `maxSpeed` (12 px/frame)
- Hit position on the paddle changes the outgoing angle

### AI Behaviour
- Only pursues the ball when it is heading toward the AI side
- Predicts ball position 10 frames ahead (`targetX = ball.x + ball.speedX * 10`)
- Moves at 4.5 px/frame — beatable but competitive

---

## File Structure

```
pong-game/
├── index.html    # Complete game — HTML, CSS, and JavaScript in one file
└── README.md     # This file
```

---

## Customisation

All tunable values live in `index.html`. No build required — just edit and refresh.

| What to change | Where | Values |
|---|---|---|
| AI difficulty | `ai.speed` (≈ line 106) | Easy: `3.0` · Medium: `4.5` · Hard: `6.0` |
| Winning score | `checkWinner()` function (≈ line 336) | default `5` |
| Ball base speed | `ball.baseSpeed` (≈ line 85) | default `5` |
| Ball max speed | `ball.maxSpeed` (≈ line 86) | default `12` |
| Paddle width | `player.width` / `ai.width` (≈ lines 94, 104) | default `120` |

---

## License

This project is released under the [MIT License](LICENSE).

---

*Created as a modern take on the classic Pong game with enhanced visual and audio feedback. Enjoy! 🎮*
