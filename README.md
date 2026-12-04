# Flappy Bird - Python Game

An unofficial educational Flappy Bird-style desktop game built with Python and Pygame. Navigate through pipe obstacles, avoid collisions and earn points.

## Versions

- `main.py`: Classic Edition.
- `main2.py`: Rage Edition, with humorous crash messages and additional sound effects.

## Features

- Keyboard-controlled flight, gravity and flap acceleration.
- Random pipe obstacles.
- Collision detection and scoring.
- Sprite graphics and audio support.

## Visual preview

<img src="screenshots/rage-edition-preview.svg" alt="Reconstructed Rage Edition crash screen" width="230">

This is a recreated illustration of the crash screen, not a live gameplay capture. No personal photos are included. Further gameplay previews will be added once the graphics' redistribution rights are established.

## Run locally

The Python source and three original sprites (1.png, 3.png and base.png) are available. The remaining sprites and audio files are **not yet included in this public repository**. To run the game, supply your own appropriately licensed compatible assets under `gallery/sprites/` and `gallery/audio/`, using the filenames referenced in the source.

From the project folder:

```bash
python -m pip install -r requirements.txt
python main.py
```

For Rage Edition, run `python main2.py` instead.

| Key | Action |
| --- | --- |
| Space / Up arrow | Start or flap |
| Escape | Quit |

## Status and credits

Both scripts passed syntax parsing; interactive gameplay and sound have not been independently tested. This is not yet a standalone runnable repository because the required audio files are missing. The original archive did not establish redistribution rights for the supplied images and audio; ensure you have permission before sharing additional assets. Credit to the original Flappy Bird game and any tutorial or third-party code used; this is an unofficial learning project, not the original game.
