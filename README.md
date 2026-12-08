# Space Shooting Game (Pygame)

> A fast paced 2D space shooter built with Python and Pygame, dodge enemy fire, blast UFOs, level up, and survive as long as you can.

[Python](https://img.shields.io/badge/Python-3.8+-blue)
[Pygame](https://img.shields.io/badge/Pygame-2.0+-green)
[License](https://img.shields.io/badge/license-MIT-lightgrey)
[Status](https://img.shields.io/badge/status-playable-brightgreen)

---

# Table of Contents
- [About](#-about)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Installation](#-installation)
- [How to Play](#-how-to-play)
- [Game Mechanics](#-game-mechanics)
- [Project Structure](#-project-structure)
- [What Junior Developers Can Learn](#-what-junior-developers-can-learn-from-building-this-game)
- [Stretch Goals](#-stretch-goals-try-these-yourself)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)

---

# About

Space Shooting Game is a vertical-scrolling arcade shooter where you control a spaceship at the bottom of the screen, shoot down waves of UFO enemies and avoid their bullets. The game features progressive difficulty, a level system, particle explosions, a parallax starfield background and invincibility frames after taking damage.

It's a complete, self-contained project that demonstrates object-oriented game design, collision detection, particle systems and game state management all in a single Python file.

---

# Features

- Enemy UFOs with wobbling movement and shooting AI
- Player ship drawn with polygons (triangle body, cockpit, thrusters)
- Bullet system for both player and enemies (inheritance-based)
- Particle explosion effects on every hit and kill
- Animated starfield background (80 parallax stars)
- 3 lives with invincibility frames (flashing) after taking damage
- Level progression — kill enough enemies to advance, difficulty scales
- Enemy HP scaling — tougher purple UFOs appear at higher levels
- Score system that rewards more points at higher levels
- Game over screen with final score and level reached
- Instant restart with `R`, quit with `ESC`
- 60 FPS smooth gameplay with a controlled fire rate (cooldown)

---

# Tech Stack

- Language: Python 3.8+
- Library: [Pygame](https://www.pygame.org/) 2.0+
- Architecture: Object-oriented (classes for `Player`, `Enemy`, `Bullet`, `Particle`, `Star`)
- Math: `math.sin` for wobble movement, trigonometry for particle scatter

---

# Installation

# 1. Clone the repository
```bash
git clone https://github.com/samkeloblessing08-sketcher/space-shooter.git
cd space-shooter
```

# 2. (Recommended) Create a virtual environment
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate
```

# 3. Install Pygame
```bash
pip install pygame
```

# 4. Run the game
```bash
python space_shooter.py
```

>  The uploaded file is named `import pygame.txt` — rename it to `space_shooter.py` before running, since Python requires the `.py` extension.

---

## How to Play

| Key | Action |
|-----|--------|
| ⬅️ / ➡️ Arrow Left / Right | Move ship horizontally |
| ⬆️ / ⬇️ Arrow Up / Down | Move ship vertically (upper half only) |
| `Space` or `Z` | Fire bullets |
| `R` | Restart (after game over) |
| `Esc` | Quit the game |

## Goal: Destroy UFOs, survive enemy fire, and reach the highest level possible.

## Rules:
- You start with 3 lives (hearts)
- Every enemy that passes the bottom costs 1 life
- Getting hit by an enemy bullet or crashing into a UFO costs 1 life
- After taking damage, you get ~1.5 seconds of invincibility (flashing)
- Kill 8 enemies to advance to Level 2, then +4 more each level

---

## Game Mechanics

### Difficulty Scaling
| Level | Enemy Speed | Enemy HP | Spawn Rate | Extra Spawn Chance |
|-------|-------------|----------|------------|--------------------|
| 1 | 1.5–1.8 | 1 | Every 55 frames | 0% |
| 2 | 2.0–2.6 | 1 | Every 50 frames | 0% |
| 3 | 2.5–3.4 | 2 | Every 45 frames | 0% |
| 4 | 3.0–4.2 | 2 | Every 40 frames | 30% double spawn |
| 5+ | 3.5+ | 2–3+ | Every 20–35 frames | 30% double spawn |

## Scoring
- Each kill = 10 × current level points
- Higher levels = more points per kill, but harder enemies

## Enemy AI
- UFOs wobble side-to-side using `math.sin`
- Each enemy has a **random shoot timer** that gets shorter at higher levels
- Purple enemies have more HP than red ones


## Project Structure

```
space-shooter/
├── space_shooter.py   # Main game file (rename from import pygame.txt)
└── README.md
```

## Class Overview
| Class | Responsibility |
| `Player` | Ship movement, drawing, cooldown, lives, invincibility |
| `Bullet` | Base bullet with position, velocity, and drawing |
| `EnemyBullet` | Inherits `Bullet`, red and slower |
| `Enemy` | UFO with wobble AI, HP, and shooting logic |
| `Particle` | Explosion effect with velocity, decay, and fading |
| `Star` | Background star with parallax speed |

---

## What Junior Developers Can Learn From Building This Game

This project is an excellent step up from simple games. Here's exactly what you'll learn:

## 1. Object-Oriented Programming (OOP) in Practice
This game is fully class-based:
```python
class Player:
    def __init__(self): ...
    def move(self, keys): ...
    def draw(self, surf): ...
    def update(self): ...
```
## Lesson: Each object owns its state (position, speed, HP) and behavior (move, draw, update). This is the foundation of every real game engine.

## 2. Inheritance (DRY Principle)
```python
class EnemyBullet(Bullet):
    def __init__(self, x, y):
        super().__init__(x, y, vy=5, color=RED, radius=4)
```
## Lesson: `EnemyBullet` reuses all of `Bullet`'s logic with just 3 lines. When you find yourself copying code, ask: "Should this be a subclass?"

## 3. The Game Loop with State Guards
```python
if not state["game_over"]:
    # update + draw gameplay
# particles still animate even on game over
```
## Lesson: Splitting "should I update?" from "should I draw?" lets you pause, freeze, or overlay screens cleanly.

## 4. Particle Systems (Juice!)
```python
class Particle:
    def __init__(self, x, y, color):
        angle = random.uniform(0, math.pi * 2)
        speed = random.uniform(1, 5)
        self.vx = math.cos(angle) * speed
        self.vy = math.sin(angle) * speed
```
## Lesson: "Juice" — small visual feedback (explosions, screen shake, flashes) makes games feel 10x better. This is the cheapest way to make your game feel professional.

## 5. Trigonometry in Games
- `math.sin(wobble)` → smooth side-to-side enemy movement
- `math.cos(angle), math.sin(angle)` → scatter particles in a circle

## Lesson: You don't need to be a math genius — sin and cos are your best friends for anything circular or wavy.

## 6. Frame-Based Timers (Not `time. Sleep`)
```python
self.cooldown = 10          # can shoot again after 10 frames
self.invincible = 90        # invincible for 90 frames (~1.5s at 60 FPS)
self.shoot_counter -= 1     # countdown per frame
```
## Lesson: Never use `time.sleep()` in a game loop — it freezes everything. Count frames instead. At 60 FPS, 60 frames = 1 second.

## 7. Collision Detection: Rect vs. Circle vs. Point
Three different collision methods in one project:
```python
e.get_rect().collidepoint(b.x, b.y)     # point-in-rect (bullet hit)
player_rect.collidepoint(eb.x, eb.y)    # point-in-rect (player hit)
e.get_rect().colliderect(player_rect)   # rect-overlap (ship crash)
```
## Lesson: Pick the right tool — pixel-perfect collision is expensive, rect collision is fast and usually good enough.

## 8. Iterating Safely While Mutating
```python
for b in list(state["bullets"]):      # ← copy with list()
    for e in list(state["enemies"]):
        if collide: state["enemies"].remove(e)
```
## Lesson: Never mutate a list while iterating it. `list(...)` creates a shallow copy — a classic Python gotcha that crashes beginners.

## 9. Layered Rendering (Draw Order Matters)
```
1. Black background
2. Stars
3. Bullets
4. Enemies
5. Player
6. Particles
7. HUD
8. Game over overlay
```
## Lesson: The last thing drawn is on top. This order is intentional — particles should appear over enemies, HUD over everything.

## 10. Level Design Through Simple Math
```python
effective_delay = max(20, state["spawn_delay"] - state["level"] * 5)
self.hp = 1 + (level - 1) // 2
points = 10 * state["level"]
```
## Lesson: A whole difficulty curve lives in 3 lines. You don't need complex systems — you need well-tuned formulas.

## 11. State Machines (Simplified)
The game tracks `game_over`, `invincible`, and `cooldown` as independent states. Lesson: Even simple booleans/counters form a state machine — a concept used in every serious game.

## 12. Drawing Beyond Rectangles
```python
pygame.draw.polygon(surf, BLUE, [(cx, top_y), (left_x, bottom_y), (right_x, bottom_y)])
pygame.draw.ellipse(surf, self.color, rect)
pygame.draw.circle(surf, WHITE, (cx, cy), radius)
```
## Lesson: You can draw anything from basic shapes — polygons, circles, ellipses. No images required.

## 13. Debugging Lessons You'll Hit
- The "remove while iterating" bug — fixed with `list(...)`
- The "can shoot infinitely fast" bug — fixed with `cooldown`
- The "double damage from one hit" bug — fixed with `invincible` frames
- The "enemy stays on screen forever" bug — fixed with off-screen cleanup
- The "level up doesn't reset kills" bug — fixed by resetting `enemies_killed`

Each of these is a real bug you'd encounter; understanding them makes you a stronger dev.

## 14. Clean Reset Pattern
```python
def reset_game():
    return { "player": Player(), "bullets": [], ... }
```
## Lesson: A single factory function that returns a fresh state means restart = `state = reset_game()`. No cleanup spaghetti.

## 15. Separation of Concerns
- `Player.move()` handles input
- `Player.update()` handles timers
- `Player.draw()` handles rendering
- `main()` orchestrates

## Lesson: Each method does one thing. This makes bugs easy to locate.

---

## Stretch Goals (Try These Yourself!)

Ready to level up? Here are projects to extend this game:

## Beginner
- Add sounds — shoot, explosion, hit (`pygame.mixer.Sound`)
- High-score saving — write best score to `highscore.txt`
- Pause key — `P` to pause/unpause
- Different ship colors — let the player pick a ship

## Intermediate
- Power-ups — spread shot, shield, extra life, rapid fire
- Boss enemy every 5 levels with a health bar
- Drops — enemies occasionally drop power-ups
- Parallax layers — add a second, slower star layer for depth
- Mouse/touch controls — drag the ship with the mouse

## Advanced
- Refactor into modules — split into `player.py`, `enemy.py`, `game.py`
- Screen shake on explosions (visual juice)
- AI co-pilot — auto-aim assistant
- Bullet patterns — enemies shoot in waves, spirals, or aimed shots
- Unit tests with `pytest` for collision logic
- Sprite sheets — replace shapes with actual images
- Gamepad support with `pygame.joystick`

---

## Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the project
2. Create your branch: `git checkout -b feature/my-feature`
3. Commit: `git commit -m "Add my feature"`
4. Push: `git push origin feature/my-feature`
5. Open a Pull Request

---

## License

This project is licensed under the MIT License — free to use, learn from and modify.


## Contact

Samkelo Blessing:
0659704147
- GitHub: [@samkeloblessing08-sketcher](https://github.com/samkeloblessing08-sketcher)


If this project helped you learn something, give it a star!
