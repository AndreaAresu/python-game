# Python Asteroids Game

This project is a simple Asteroids-style arcade game implemented in Python using the Pygame library. The player controls a spaceship, navigates through an asteroid field, and shoots asteroids to survive as long as possible.

## Features
- Player spaceship with rotation, movement, and shooting mechanics
- Asteroid field with randomly spawning asteroids
- Collision detection between player, asteroids, and shots
- Cooldown system for shooting
- Game state and event logging

## Controls
- **W**: Move forward
- **S**: Move backward
- **A**: Rotate left
- **D**: Rotate right
- **Space**: Shoot

## Requirements
- Python 3.10+
- [Pygame](https://www.pygame.org/)
- (Optional) [uv](https://github.com/astral-sh/uv) for running the game

## Getting Started
1. Install dependencies:
   ```bash
   pip install pygame
   ```
   Or, if using `uv`:
   ```bash
   uv pip install pygame
   ```
2. Run the game:
   ```bash
   python main.py
   ```
   Or, if using `uv`:
   ```bash
   uv run main.py
   ```
