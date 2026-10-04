Welcome to the Terminal_Based_Prison_Game wiki!
# Software Architecture

## Current Source Structure

The application is organised as follows:

```text
src/main/java/
├── Main.java
├── command/
│   └── Command.java
├── config/
│   ├── DifficultyLoader.java
│   ├── MazeLoader.java
│   └── NpcLoader.java
├── engine/
│   └── GameEngine.java
├── model/
│   ├── Difficulty.java
│   ├── Inventory.java
│   ├── Maze.java
│   ├── Npc.java
│   ├── Player.java
│   └── Position.java
├── tester/
│   └── GameTester.java
└── ui/
    ├── ConsoleUI.java
    ├── DifficultyMenu.java
    ├── GameControls.java
    ├── GameLauncher.java
    ├── LineConsoleUI.java
    └── PlayerStatusView.java
```

The test source tree mirrors these packages. Bundled map and NPC resources are
stored under `src/main/resources/`, including the default Normal resources and
the Easy and Hard resources under `difficulty/`.

## Main Responsibilities

| Component | Responsibility |
|---|---|
| `Main` | Starts the difficulty-aware terminal launcher, or the line-based Normal interface when `--line` is supplied |
| `GameLauncher` | Opens one terminal, runs difficulty selection and starts the selected game session |
| `DifficultyMenu` | Reads Easy, Normal or Hard selection and handles cancellation |
| `ConsoleUI` | Runs the continuous terminal screen, reads immediate keys and displays the current game state |
| `GameControls` | Translates immediate keys, manages inventory visibility and edits riddle answers |
| `LineConsoleUI` | Provides the original line-oriented interface for scripted input and non-terminal use |
| `PlayerStatusView` | Formats inventory and player status text |
| `Command` | Parses line commands and extracts command arguments |
| `GameEngine` | Owns one game session and processes gameplay actions through `execute(String)` |
| `Difficulty` | Describes a selectable difficulty and identifies its paired resources |
| `DifficultyLoader` | Loads the selected map and NPC configuration and creates a fresh game session |
| `MazeLoader` | Loads and validates a map resource through `Maze` |
| `NpcLoader` | Loads NPC statistics, riddles, answers and rewards for map markers |
| `Maze` | Stores and validates the map layout, walls, exit and NPC markers |
| `Position` | Represents an immutable map coordinate |
| `Player` | Stores player position, health, attack, equipment and inventory access |
| `Inventory` | Stores collected item names and supports item lookup and removal |
| `Npc` | Stores NPC combat, riddle, reward and resolution state |
| `GameTester` | Runs automatic player-style scenarios through the same engine entry point as the line UI |

Docker and GitLab CI package the application; they do not contain gameplay
rules. The Docker image runs the installed application as an unprivileged user.

## Runtime Flow

The normal interactive flow is:

```text
Main
 │
 └── GameLauncher
       │
       ├── DifficultyMenu ──→ Difficulty
       │                         │
       │                         ▼
       └────────────── DifficultyLoader
                              │
                    ┌─────────┴─────────┐
                    ▼                   ▼
                MazeLoader           NpcLoader
                    │                   │
                    └──────→ GameEngine
                                  │
                                  ▼
                              ConsoleUI
                                  │
                                  ▼
                            GameControls
                                  │
                                  ▼
                      GameEngine.execute(command)
                                  │
              ┌───────────────────┼───────────────────┐
              ▼                   ▼                   ▼
          Maze/Position     Player/Inventory          Npc
                                  │
                                  ▼
                         GameEngine.render()
                                  │
                                  ▼
                       PlayerStatusView and terminal
```

`GameControls` belongs to the continuous UI layer. It translates keys and
maintains input state; it does not implement movement, combat, riddles or item
rules. Those rules remain in `GameEngine` and the model classes.

The line-based compatibility flow is:

```text
Main --line → LineConsoleUI → GameEngine.execute(String) → models
```

## Automatic Tester Flow

The automatic tester uses the same public gameplay entry point as normal line
commands:

```text
GameTester
    │
    ▼
GameEngine.execute(input)
    │
    ▼
Player / Maze / NPC / Inventory state
```

It does not duplicate gameplay rules. Scenarios issue commands, inspect public
state and feedback, and verify blocked movement, combat, riddles, rewards, item
use, locked exits and successful escape.

## Configuration

### Difficulty resources

`Difficulty` maps each menu choice to one map resource and one matching NPC
properties resource:

| Choice | Map set | Resource pair |
|---|---|---|
| Easy | Shorter map with weaker encounters | `difficulty/easy/maze.txt` and `difficulty/easy/npcs.properties` |
| Normal | Original prison map | `maze.txt` and `npcs.properties` |
| Hard | Larger map with tougher encounters | `difficulty/hard/maze.txt` and `difficulty/hard/npcs.properties` |

`DifficultyLoader` loads both resources together. Each selection creates fresh
map and NPC state. Difficulty selection currently starts one map per game;
linked-map campaigns are a separate future extension.

### Maze

Map resources use these symbols:

| Symbol | Meaning |
|---|---|
| `-`, `\|` | Wall |
| `.` | Walkable floor |
| `P` | Player starting point |
| `X` | Exit |
| `1`–`9` | NPC configuration markers |

`Maze` validates rectangular layouts, one player start, one exit and unique NPC
markers. `MazeLoader` only reads resources and delegates structural validation
to `Maze`.

### NPC configuration

Each NPC properties resource stores:

- health;
- attack;
- riddle;
- accepted answer;
- reward items.

Supported reward tokens are `herb`, `weapon` and `key`. `NpcLoader` matches
properties to the numbered markers found in the selected maze.

## Packaging and CI

The Dockerfile has a Java 17 build stage and a smaller Java 17 runtime stage.
The build stage runs the Gradle tests and creates the application distribution.
The runtime starts the installed launcher as the `game` user. Compose provides
an interactive terminal for the image.

GitLab CI runs `build` and `test` stages. 

## Architectural Decisions

The final implementation uses this shared boundary:

```text
ConsoleUI / LineConsoleUI → GameEngine.execute(String) → Models
```

`Command` is used inside `GameEngine` for line-command parsing. `GameControls`
is used only by the continuous terminal interface for key translation and
riddle text editing. `GameTester` enters through `GameEngine.execute(String)`
and therefore exercises the same gameplay path as player commands.