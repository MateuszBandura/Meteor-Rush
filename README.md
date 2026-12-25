# Meteor Rush

A 2D arcade space shooter written in C++17 with [SFML](https://www.sfml-dev.org/) 2.5.1. Fly your ship through an endless meteor field, shoot down what you can, dodge the rest, and beat your high score.

> **🧠 100% human-made, no AI.** The game was made entirely without AI: no code generators, no chatbots, no AI autocomplete. All of the game logic was designed, written and debugged by hand.

## Gameplay

- Meteors fly in from the right at random heights, with random speed and spin.
- You get **1 point** for every meteor you destroy and **1 point** for every meteor that gets past you.
- One collision ends the run.
- After each missile, the launcher has to recharge. The indicator in the top right corner shows when it is ready.
- Your best score is saved between sessions.

### Ships

Pick a ship in the main menu:

| Ship | Top speed | Acceleration | Missile recharge |
| --- | --- | --- | --- |
| **Heavy** | 200 px/s | Slower | 2 s |
| **Light** | 300 px/s | Twice as fast | 4 s |

The Heavy Ship shoots more often, while the Light Ship is better at dodging.

### Controls

| Input | Action |
| --- | --- |
| Arrow keys | Move |
| Space | Fire a missile |
| Left mouse button | Use the menu |

## Running the game (Windows)

The repository includes a prebuilt release version along with its assets and the SFML libraries. Start it from the build folder, because the game looks for its assets in the current directory:

```bat
cd build\Desktop_Qt_6_4_1_MinGW_64_bit-Release
release\meteorrush.exe
```

If Windows reports that `libstdc++-6.dll` or `libgcc_s_seh-1.dll` is missing, add the `bin` folder of your 64-bit MinGW installation to `PATH`. These runtime libraries are not included in the repository.

## Building from source

You need:

- Qt Creator with qmake and a 64-bit MinGW kit (the project was built with the Qt 6.4.1 kit). Qt is only used for the build, not by the game itself.
- SFML 2.5.1 for MinGW, unpacked to `C:/SFML-2.5.1`. If yours is elsewhere, change the paths in `meteorrush.pro`.

Then:

1. Open `meteorrush.pro` in Qt Creator.
2. Select the MinGW 64-bit kit and build the project.
3. Make sure the working directory contains the `graphics`, `sounds` and `fonts` folders, `score.txt` and the SFML DLLs. You can copy them from `build/Desktop_Qt_6_4_1_MinGW_64_bit-Release`.
4. Run the game.

`score.txt` has to exist and contain a number, for example `0`. To reset your high score, set it back to `0`.

## Code overview

| File | Contents |
| --- | --- |
| `main.cpp` | Asset loading, main loop, game states (menu, game, game over), collisions and scoring |
| `spaceship.*` | Ship movement with acceleration and inertia, engine flames, shooting |
| `animatedsprite.*` | Frame-by-frame sprite animation with sound; used for missiles, explosions, engine flames and the menu galaxy |
| `rock.*` | Meteor movement and rotation |
| `button.*` | Clickable text buttons and their actions |

## Author

[Mateusz Bandura](https://github.com/MateuszBandura)
