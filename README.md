<h1 align="center">🐤 Flappy Bird</h1>
<p align="center"><strong>Classic & Rage Edition</strong></p>
<p align="center">A Python and Pygame desktop game with obstacle-based gameplay and humorous crash reactions.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pygame-43853D?style=for-the-badge" alt="Pygame">
</p>

## About the Project

An unofficial, educational recreation of the Flappy Bird gameplay concept. Control a bird, fly through randomly positioned pipe gaps and earn points while avoiding collisions.

The project explores game loops, basic physics, keyboard input, collision detection, sprite rendering and sound playback.

## Game Modes

| Classic Edition | Rage Edition |
| --- | --- |
| Run `main.py` | Run `main2.py` |
| Traditional obstacle-based gameplay | Same gameplay with humorous crash reactions |
| Flap, score and collision sounds | Red crash screen, random messages and an extra reply sound |

## Features

- Gravity and keyboard-controlled flapping
- Randomly generated pipe obstacles
- Real-time collision detection
- On-screen score tracking
- Sprite-based graphics and WAV sound effects
- Two playable game modes
- Return to the welcome screen after a collision

## Visuals

<table>
  <tr>
    <th>Welcome artwork</th>
    <th>Rage Edition preview</th>
  </tr>
  <tr>
    <td align="center"><img src="gallery/sprites/message.png" width="220" alt="In-game welcome artwork"></td>
    <td align="center"><img src="screenshots/rage-edition-preview.svg" width="220" alt="Illustration of the Rage Edition crash screen"></td>
  </tr>
</table>

The welcome artwork is an included game asset; the Rage Edition preview is a reconstructed illustration, not a live gameplay capture.

## Installation & Usage

### Prerequisites

- Python 3
- Pygame 2.5 or newer (below 3)
- A desktop environment with working display and audio support

### 1. Clone the repository

```bash
git clone https://github.com/Kisna122/flappy-bird.git
cd flappy-bird
```

Alternatively, download the repository ZIP from GitHub and extract it.

### 2. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 3. Run the game

**Classic Edition**

```bash
python main.py
```

**Rage Edition**

```bash
python main2.py
```

Run these commands from the project root so the relative asset paths resolve correctly.

## Controls

| Key | Action |
| --- | --- |
| Space | Start game / Flap |
| Up arrow | Start game / Flap |
| Esc | Exit |
| Close window | Exit |

## Project Structure

```text
flappy-bird/
├── main.py                  # Classic Edition
├── main2.py                 # Rage Edition
├── requirements.txt         # Pygame dependency
├── gallery/
│   ├── sprites/             # 17 PNG graphics
│   └── audio/
│       ├── die.wav
│       ├── hit.wav
│       ├── point.wav
│       ├── reply.wav
│       ├── swoosh.wav
│       └── wing.wav
├── screenshots/
│   └── rage-edition-preview.svg
├── .gitignore
└── README.md
```

## How It Works

1. Pygame loads graphics and sound assets.
2. The welcome screen waits for keyboard input.
3. The game loop processes input, applies gravity and moves the pipes at a target of 32 FPS.
4. Passing a pipe increments the score; collisions end the current round.
5. In Rage Edition, a random message and reply sound play on a red crash screen before returning to the welcome screen.

## Learning Outcomes

Python programming, event handling, game state, coordinate-based collision detection, random obstacle generation, image rendering and audio integration.

## Project Status & Credits

All 17 sprite files and all six WAV audio files are present in the repository. Both Python scripts have passed syntax parsing; live gameplay and audio playback have not been independently verified.

This is an unofficial learning project inspired by Flappy Bird, originally created by Dong Nguyen. Third-party graphics, audio and any tutorial-derived code remain subject to their respective owners' terms. Asset provenance and redistribution licenses have not been independently verified; do not assume that the assets are freely licensed.

<p align="center">Built for learning Python game development.</p>
