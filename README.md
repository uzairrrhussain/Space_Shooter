# 🚀 Space Shooter

A classic arcade-style space shooter built with Python and Pygame. Battle waves of enemy ships, survive as long as you can, and see how high a level you can reach.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python) ![Pygame](https://img.shields.io/badge/Pygame-2.x-green) ![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## Gameplay

- Pilot a yellow spaceship and fend off waves of red, green, and blue enemy ships
- Each wave grows by 5 more enemies — how far can you go?
- You have 5 lives; enemies that reach the bottom of the screen cost you one
- Taking a direct hit from an enemy or their lasers drains your health
- The game ends when your lives or health reach zero

**Controls**

| Key | Action |
|-----|--------|
| ← → ↑ ↓ | Move ship |
| Space | Shoot |

---

## Getting Started

### Prerequisites

- Python 3.x
- Pygame

```bash
pip install pygame
```

### Installation

```bash
git clone https://github.com/your-username/space-shooter.git
cd space-shooter
```

### Assets

The game expects a folder called `assets/` in the project root containing the following files:

```
assets/
├── pixel_ship_yellow.png
├── pixel_ship_red_small.png
├── pixel_ship_green_small.png
├── pixel_ship_blue_small.png
├── pixel_laser_yellow.png
├── pixel_laser_red.png
├── pixel_laser_green.png
├── pixel_laser_blue.png
└── background-black.png
```

### Running the game

```bash
python main.py
```

Click the mouse on the title screen to start.

---

## Project Structure

```
space-shooter/
├── assets/          # Sprite and background images
├── main.py          # Entry point and all game logic
└── README.md
```

**Key classes:**

- `Ship` — base class; handles lasers, cooldown, and drawing
- `Player(Ship)` — player-controlled ship with a health bar
- `Enemy(Ship)` — AI ship; colour determines its sprite and laser type
- `Laser` — projectile with pixel-perfect mask collision

---

## Features

- Pixel-perfect collision detection using Pygame masks
- Progressive difficulty — enemy count and wave speed increase each level
- Per-ship health bar rendered beneath the player sprite
- Randomised enemy spawn positions and firing intervals
- Clean class hierarchy making it easy to add new ship types

---

## Possible Extensions

- Score counter and high-score persistence
- Power-ups (shield, rapid fire, multi-shot)
- Boss enemies at milestone levels
- Sound effects and background music
- Multiple player lives visualised as ship icons

---

## License

This project is open source and available under the [MIT License](LICENSE).
