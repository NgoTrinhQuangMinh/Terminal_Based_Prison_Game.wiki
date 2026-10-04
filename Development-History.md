# Development History and Scope Changes

## Development Timeline

The dates below are taken from the GitLab issue and Merge Request timestamps.

| Period | Main work |
|---|---|
| 19–23 September | Gradle/JUnit setup and the initial planning issues were created |
| 23–27 September | Repository structure, CI/CD, project scope, architecture, runtime flow and team allocation were agreed |
| 29–30 September | The four core user-story sections were reviewed and combined |
| 30 September–3 October | Map, movement, inventory, NPC and shared engine development was implemented through separate issues and Merge Requests |
| 3–4 October | Command dispatch, rendering, terminal UI and the automatic game tester completed the main integration work |
| 4 October | Continuous UI, difficulty selection, Docker support and the wiki were completed |

The early planning issues were used as dependencies for later development work. Feature branches and Merge Requests then provided the implementation and review path for each task.

## Agreed Game Scope

Issue #10 records the agreed concept as a text-based prison escape RPG.

The core scope included:

- a prison map;
- player movement;
- enemies or NPCs;
- inventory and items;
- player interaction;
- a clear objective and ending.

The scope discussion also identified combat, health, keys, NPC interaction and win/loss behaviour as relevant game features.

The current implementation provides these behaviours through the player, NPC,
inventory, movement and engine components. Difficulty selection provides three
bundled single-map choices; linked multi-map campaigns are outside the current
implementation.

## Deliberate Out-of-Scope Features

Issue #10 explicitly left the following outside the project scope:

- complex enemy AI;
- multiplayer functionality;
- procedural or random map generation;
- large branching storylines;
- complex crafting systems;
- a graphical interface.

These were scope decisions, not unfinished implementation tasks.

## Additional User Stories

During the later user-story work, four additional feature groups were added to
`Activity-1-User-Stories.md`:

1. Continuous UI
2. Item Using — Weapon and Herb
3. Difficulty Selection
4. Answering Riddles

Five user stories were written for each group.

### Continuous UI

The current implementation supports this through:

```text
ConsoleUI
GameControls
GameEngine.render()
PlayerStatusView
```

`ConsoleUI` maintains a persistent terminal screen and translates immediate
keys through `GameControls`. `GameEngine` remains responsible for gameplay and
rendered state, while `PlayerStatusView` formats inventory and status text.

The original line-based interface is retained in `LineConsoleUI` for scripted
input and consoles without terminal support.

### Item Using — Weapon and Herb

The current implementation supports herb and weapon use through
`Player.use(String)`, invoked by `GameEngine` and exposed by both interfaces.

Herbs restore health when required. The sword increases attack once and cannot
apply the bonus repeatedly.

### Answering Riddles

The current implementation supports:

- hearing an NPC's riddle;
- entering answer mode in the continuous UI;
- submitting an answer;
- case-insensitive answer checking;
- retrying an incorrect answer;
- resolving an encounter with a correct answer;
- receiving the configured rewards after resolution.

### Difficulty Selection

Difficulty Selection was specified in user stories `DIFF-01` to `DIFF-05` and is
implemented in the current repository.

`Main` launches `GameLauncher`, which displays `DifficultyMenu`. The player can
choose Easy, Normal or Hard, press Enter for Normal, or cancel before a game
session is created. `DifficultyLoader` loads the matching map and NPC resource
and constructs a fresh `GameEngine` session.

The bundled choices are:

| Choice | Configuration |
|---|---|
| Easy | Shorter map with weaker NPCs |
| Normal | Original prison map and balanced NPCs |
| Hard | Larger map with tougher NPCs |

The selected difficulty is displayed in the continuous UI header. Each choice
currently contains one map; linked-map progression is a separate future issue.
The `--line` launcher option retains the original Normal map for scripted use.

## Architecture Changes

The planning discussion originally included a `GameControls` component between
the terminal UI and the engine.

The final implementation does contain `GameControls`, but its responsibility is
limited to continuous input handling:

```text
ConsoleUI
    │
    └── GameControls ──→ GameEngine.execute(String) ──→ Models
```

`GameControls` translates movement and action keys, toggles inventory display
state and edits riddle answers. It does not implement gameplay rules.

The line-based path is:

```text
LineConsoleUI ──→ GameEngine.execute(String) ──→ Models
```

`Command` parses line commands and extracts arguments inside the engine flow.
`GameEngine` performs command dispatch and gameplay coordination. `GameTester`
uses the same `GameEngine.execute(String)` boundary as player commands.

## Differences from the M1 Design

The M1 planning issues (#7, #13, #14) proposed a structure that changed once
the user stories were written and implementation started.

| M1 proposal | Final implementation | Reason |
|---|---|---|
| `Room` and `GameMap` classes | A grid-based `Maze` with `Position` coordinates | A text grid is simple to edit and maps directly to four-direction movement |
| A `Command` interface with one class per command | A `Command` enum, with dispatch in `GameEngine.execute(String)` | The command set is small, and one entry point is shared by both UIs and the tester |
| A separate `GameState` class | Session state held by `GameEngine` | The state is small, and the models already own their own data |
| `Item` and `Enemy` classes | Item names stored in `Inventory`; a single `Npc` class for combat and riddles | Only three item types exist, and each NPC supports both interaction routes |
| One `game.json` file | `maze.txt` plus `npcs.properties` for each difficulty | The map can be edited visually, and no JSON library is needed |

Issue #12 originally aimed to create all class skeletons in M1. The team
decided to add classes through the feature issues instead, so no class was
created before a user story required it.

## Planned but Not Implemented

- The automatic tester only covers the Normal map. Its routes are fixed, so it
  does not exercise the Easy and Hard maps.
- The automatic tester is run with `./gradlew runTester` and is not part of
  the CI pipeline.
- Each difficulty has a single map. Linked maps or multiple prison levels were
  discussed in #10 but not built.
- Items are only obtained from NPC encounters. Picking up items placed on the
  map and dropping items are not supported.

## Development Reflection

The shared components became clearer once the feature issues moved into implementation.

For example, player health and attack were needed by both item use and NPC combat. They were added to `Player` during the item-use work and then reused by combat.

The NPC reward flow created another shared boundary. NPC configuration identifies reward items, encounter completion awards them, and `Inventory` stores the resulting items.

Command dispatch and rendering were completed after the main models and feature behaviour were available. This gave the final terminal UI one engine path for movement, NPC actions, inventory actions and game status.

Difficulty selection was added after the core game and continuous UI were stable. It selects bundled configuration before constructing the session, so map and NPC loading remain separate from the terminal presentation layer.

The automatic tester follows that same path. Its scenarios send normal player commands through `GameEngine.execute(String)`, which keeps gameplay testing tied to the current implementation.
