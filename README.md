# Fruits vs Vegetables (Oct 2019)

A two-player 2D artillery game written in C++ with OpenGL and GLUT.

## Overview

Fruits Vs Vegetables is my first ever game, written in C++ on Visual Studio 2019. It took exactly two weeks. The idea of the game is like the very famous game *cat vs dog*, but instead of a cat there is an apple and instead of a dog there is a carrot. The apple throws its seeds while the carrot throws its leaves, and the game ends when one of them loses all of its health.

Everything on screen (the characters, a kitchen background with floor, fridge, cupboards and window, the health and power bars, the projectiles and the menus) is drawn with immediate-mode OpenGL primitives; there are no sprite images.

## Gameplay

- **Start screen** with the title, the instructions and a *Start* button.
- **Two characters**: the Apple on the left and the Carrot on the right, each with its own health bar.
- **Shooting**:
  1. Put the mouse on your character.
  2. Press and hold the left mouse button to charge the throw; a power bar shows the charge.
  3. Release the mouse button to shoot.
- **Trajectories**: the charge level picks one of four cubic Bezier curves for the seed or leaf. Only a full charge carries the projectile all the way to the opponent and deals damage.
- **Health**: every hit removes one third of the opponent's health bar, and short taunt messages appear under the characters.
- **End screen**: "Apple Wins The Game" or "Carrot Wins The Game" once one health bar is empty.
- **Audio**: `eating.wav` plays in a loop in the background.

## Tech stack

| Area | Used |
|---|---|
| Language | C++ |
| Graphics | OpenGL (fixed-function, immediate mode), GLUT (`glut32`) |
| Maths | Hand-written cubic Bezier evaluation for the projectile paths |
| Audio | Win32 `sndPlaySound` (Windows only) |
| IDE / build | Visual Studio 2019, platform toolset v142, Win32 |

## Repository structure

```
.
├── Fruits Vs Vegetables/
│   └── Fruits Vs Vegtables/
│       ├── texture19.cpp               # the game (single source file)
│       ├── TextureBuilder.h            # BMP texture loading helper
│       ├── OpenGL2DTemplate.vcxproj    # Visual Studio 2019 project
│       ├── glut.h, glut32.lib          # bundled GLUT (also glew and glaux files)
│       ├── Debug/                      # debug build output (Texture19.exe)
│       └── Fruits Vs Vegetables/       # build output with GAME.exe, glut32.dll, eating.wav
├── new updated code.txt                # another copy of the game source
├── bezier.txt                          # Bezier curve experiment
├── background image code.txt           # textured background experiment
├── OpenGL Lecture_04.pdf               # lecture notes: keyboard, mouse and menus in GLUT
├── How to load an image in OpenGl.webm # reference video on loading images
└── music.wav
```

## Build and run

**Requirements:** Windows and Visual Studio 2019 (or newer with the v142 toolset) with the *Desktop development with C++* workload. The GLUT header and import library are bundled in the project folder.

1. Open `Fruits Vs Vegetables/Fruits Vs Vegtables/OpenGL2DTemplate.vcxproj` in Visual Studio.
2. Select the **Win32** platform (Debug or Release) and build.
3. Keep `glut32.dll` and `eating.wav` next to the executable or in the working directory, then run it.

A prebuilt executable is also included: `Fruits Vs Vegetables/Fruits Vs Vegtables/Fruits Vs Vegetables/GAME.exe`, with `glut32.dll` and `eating.wav` in the same folder.

> **Note:** there might be an error in running the project as committed. If so, take the code, the audio files and the other assets and test them in a new project.

## Author

Abdelrahman Abdelrahman — https://abdelrahman.eu
