# The Ultimate Golf

A four-level 2D mini-golf game built in C with [raylib](https://www.raylib.com/) for the BUET CSE 102 game project.

![Gameplay preview of the Event Horizon level](docs/gameplay-preview.png)

*Level 3 — Event Horizon*

## Features

- Four themed levels:
  - **Foundry**
  - **Shoreline**
  - **Event Horizon**
  - **Lost Temple**
- Physics-based ball movement, friction, and collision response
- Interactive obstacles and hazards, including moving platforms, magnets, lasers, traps, and teleportation
- Three difficulty modes with different stroke limits, obstacle speeds, and aim assistance
- Player profiles, per-level scoring, and a local leaderboard
- Persistent scores stored in `scores.txt`
- Menus, sound effects, music, and scalable rendering

## Built With

- **C11**
- **raylib 6.0**
- **raymath**

## Requirements

- A C compiler with C11 support
- raylib 6.0
- `pkg-config`
- The files in `the_ultimate_golf/assets/`

## Build and Run

Install raylib 6.0, then run the following commands from the project root:

```bash
cd the_ultimate_golf
gcc -std=c11 the_ultimate_golf.c -I../raylib/include $(pkg-config --cflags --libs raylib) -lm -o the_ultimate_golf
./the_ultimate_golf
```

> [!IMPORTANT]
> Run the executable from `the_ultimate_golf/`. The game uses relative paths to load its assets.

## How to Play

1. Enter a player name.
2. Select one of the four levels.
3. Choose a difficulty.
4. Click and drag away from the ball to aim and set the shot strength.
5. Release the mouse button to shoot.
6. Reach the hole before exceeding the stroke limit.

## Controls

| Input | Action |
| --- | --- |
| Left mouse drag and release | Aim and shoot |
| Mouse | Navigate menus and select levels |
| `R` | Restart the current level |
| `Esc` | Return to the previous screen or exit |

## Difficulty Modes

| Mode | Stroke Limit | Obstacle Speed | Aim Preview |
| --- | --- | --- | --- |
| Easy | Increased | Slower | Longer |
| Medium | Standard | Standard | Medium |
| Hard | Reduced | Faster | Disabled |

## Project Structure

```text
raylib/
└── include/                  raylib headers

the_ultimate_golf/
├── assets/                   textures, music, and sound effects
└── the_ultimate_golf.c       game source code
```

## Team

- **2505093 — Abdullah Al Nafi**
- **2505114 — Syed Abdul Fahim**

Developed for the **BUET CSE 102 Game Project**.
