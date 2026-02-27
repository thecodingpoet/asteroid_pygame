# Asteroids Game

A simple Python implementation of the classic Asteroids game.

## Features
- Player-controlled spaceship
- Asteroid field generation
- Shooting mechanics
- Basic game state management

## Getting Started

1. **Requirements:**
   - Python 3.8+
   - uv (package manager)

## Installation

1. Install uv:
   ```bash
   curl -Ls https://astral.sh/uv/install.sh | sh
   ```

2. Install dependencies:
   ```bash
   uv sync
   ```

2. **Run the game:**
   ```bash
   uv run main.py
   ```

## Project Structure
- `main.py`: Entry point for the game
- `player.py`: Player spaceship logic
- `asteroid.py`: Asteroid object logic
- `asteroidfield.py`: Asteroid field management
- `shot.py`: Shooting mechanics
- `circleshape.py`: Shape utilities
- `constants.py`: Game constants
- `logger.py`: Logging utilities
