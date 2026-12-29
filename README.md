# BobehRun

A 2D jump-and-run game written in **plain Java**, without any game engine or external libraries.

> **Status:** work in progress. The game is playable, but not finished.

<img width="1843" height="1015" alt="BobehRun gameplay screenshot" src="https://github.com/user-attachments/assets/7df68986-451f-44c5-873c-7191f5c1769f" />

## The game

Run through the level, collect coins and fight a wild boar. **Collect 10 coins to win.**

- The level holds 8 coins. Defeating the boar gives the last 2.
- A jump potion lets you jump higher.
- You have 10 hearts. Each boar hit costs one.

## Controls

| Key | Action |
|-----|--------|
| `A` / `D` | Move left / right |
| `Space` | Jump |
| `Q` | Attack |
| Mouse | Start and exit buttons |

## Tech stack

| Area | Used |
|------|------|
| Language | Java |
| Window and graphics | Swing, AWT (`Canvas`, `BufferStrategy`, `Graphics2D`) |
| Images | `ImageIO` |
| Sound | `javax.sound.sampled` |
| IDE | IntelliJ IDEA |

## What is built from scratch

- **Game loop:** updates and draws the game at 60 ticks per second.
- **Tile-based level:** a 128 × 22 grid loaded from a text file, so the map can be changed without touching code.
- **Physics and collisions:** gravity, jumping and rectangle hitboxes.
- **Scrolling world:** once the player reaches the middle of the screen, the world and background move instead.
- **Enemy behaviour:** the boar chases the player and retreats when its health drops below half.
- **Animation and HUD:** sprite animations, health bar, coin counter, attack indicator, menu, win and death screens.
- **Sound:** background music and effects.

## Project structure

```
src/main/
├── java/
│   ├── core/            Start, window and game loop
│   │   ├── hud/         Main menu and in-game display
│   │   └── sound/       Sound player
│   ├── inputs/          Keyboard and mouse
│   └── level/           Connects all parts of a level
│       └── objects/     Player
│           ├── tiles/       Map
│           ├── items/       Coins and jump potion
│           ├── npc/         Enemy
│           └── backround/   Clouds and scenery
└── ressources/          Textures, sounds, font, level data
```

## Run it

You need **JDK 17 or newer**.

**IntelliJ IDEA**

1. Clone the repository and open the folder.
2. Check that `src` is marked as *Sources Root* and a JDK is selected.
3. Run `src/main/java/core/Run.java`.

**Terminal (macOS / Linux)**

```bash
git clone https://github.com/maximusnolte/BobehRun.git
cd BobehRun
javac -d build $(find src/main -name '*.java')
cp -r src/main/ressources build/main/
java -cp build main.java.core.Run
```

## Author

**Maximus Nolte**
