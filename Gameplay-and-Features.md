# Gameplay and Features

## Starting the Game

The default launcher starts the difficulty menu and continuous terminal UI.

On macOS or Linux, build the distribution and start it directly:

```bash
./gradlew installDist
./build/install/Terminal_Based_Prison_Game/bin/Terminal_Based_Prison_Game
```

On Windows, run this from Windows Terminal or PowerShell. It performs the same
two steps:

```text
./play.bat
```

Choose a terminal at least 70 columns by 24
rows; 100 by 35 is recommended for the larger Hard map.

The menu provides three bundled choices:

| Key | Difficulty | Map |
|---|---|---|
| `1` | Easy | Shorter map with weaker NPCs |
| `2` or Enter | Normal | Original prison map |
| `3` | Hard | Larger map with tougher NPCs |

Press `Q`, Escape, Ctrl+C, Ctrl+D or end-of-input to cancel before the game
starts. The selected difficulty is displayed in the game header.

The original line-based Normal interface remains available for scripts and
consoles without terminal support:

```bash
./gradlew run --args="--line" --console=plain
```

## Continuous UI

The continuous interface keeps the map, status and feedback on one terminal
screen. Actions are sent immediately without pressing Enter.

| Key | Behaviour |
|---|---|
| `W`/Up | Move one tile upward |
| `S`/Down | Move one tile downward |
| `A`/Left | Move one tile left |
| `D`/Right | Move one tile right |
| `F` | Fight the unresolved NPC on the current tile |
| `T` | Hear the current NPC's riddle and enter answer mode |
| `H` | Use a healing herb |
| `E` | Equip the sword |
| `I` | Show or hide the inventory |
| `Q` | End the current game |
| Ctrl+C/Ctrl+D | Quit from either normal or answer mode

While answering a riddle, printable characters are added to the answer.
Enter submits it, Backspace edits it and Escape cancels answer mode. Movement
and action letters are treated as answer text while this mode is active. Answers
are limited to 80 characters.

When the game ends, the result is shown before the terminal returns to its
normal screen. Terminal attributes, cursor visibility and screen mode are
restored when the loop exits, including after an input or rendering failure.

## Line-Based Controls

The `--line` interface accepts one command per line:

| Command | Alias | Behaviour |
|---|---|---|
| `forward` | `w` | Move one tile upward |
| `backward` | `s` | Move one tile downward |
| `left` | `a` | Move one tile left |
| `right` | `d` | Move one tile right |
| `fight` | `f` | Attack the unresolved NPC on the current tile |
| `talk` | `t` | Hear the current NPC's riddle |
| `answer <text>` | — | Submit an answer after hearing a riddle |
| `inventory` | `i` | Display the current inventory |
| `use herb` | — | Use a healing herb |
| `use weapon` | `equip weapon` | Equip the sword |
| `help` | `h`, `?` | Display supported commands |
| `look` | `map` | Display the game objective |
| `quit` | `q` | End the current game |

The line UI renders the current map again after each command.

## Rendered Map and Status

The line-based renderer converts the resource markers into live state. `P` is
the starting marker, `1`–`9` identify NPC configuration and `X` is the exit.
The live display uses `@` for the player and `N` for an unresolved NPC.

For the Normal map, the starting display includes:

```text
-----------
|@..|....X|
|.|.|.---.|
|.|...N...|
|.---.|.|.|
|.....|N..|
-----------
Legend: @ = player | N = unresolved NPC | X = exit
Health: 10/10 | Attack: 3 | Key: no
```

The continuous screen also shows the selected difficulty and available key
controls. The exact frame includes terminal headings and feedback text.

## Movement and Map Rules

The game uses zero-based positions internally. Movement is allowed only when
the destination is not a wall or map boundary. The `Maze` model handles both
checks, and positions outside the configured map are blocked.

The exit uses a separate movement rule. Entering `X` without the exit key
returns:

```text
The exit is locked. You need the key.
```

Once the player has the key, moving onto `X` ends the current game
successfully. Each difficulty currently contains one map. Linked-map campaigns
are outside this feature.

## NPC Encounters

Moving onto an unresolved NPC tile does not start combat automatically. The
game reports the NPC's current health and attack:

```text
NPC encountered. Health: 6, Attack: 2. Choose fight or talk.
```

The player can then choose combat or the riddle route.

### Combat

The player attacks first. If the NPC survives, it counterattacks. If the
player's attack reduces the NPC to zero health, the NPC is resolved immediately
and does not counterattack.

NPC health is preserved if the player leaves the location and returns later.
Resolved NPCs do not start another encounter.

### Riddles

The player first uses `talk`. The NPC displays its configured riddle. The player
then submits `answer <answer>` in line mode or types the answer in continuous
answer mode.

Answer comparison ignores letter case and surrounding whitespace. An incorrect
answer leaves the encounter active and can be retried. A correct answer
resolves the NPC without combat damage and awards its configured drops.

## Inventory and Items

NPC rewards are added to the player's inventory. The supported item types are:

| Item | Effect |
|---|---|
| Healing herb | Restores up to 4 health and is consumed when healing occurs |
| Sword | Adds 2 attack after it is equipped |
| Exit key | Allows the player to enter the exit |

A herb is kept if the player is already at full health. Equipping the sword
more than once does not stack its attack bonus. The status line displays current
health, attack and key ownership.

## Example Riddle Escape in Line Mode

With the Normal map, this command sequence reaches the first NPC, solves its
riddle and escapes:

```text
right
right
backward
backward
right
right
right
talk
answer clock
right
right
right
forward
forward
```

After the correct answer, the player receives:

```text
Drops collected: Healing herb, Exit key.
```

Entering the exit produces:

```text
You escaped!
```

The line UI then displays:

```text
Congratulations, you escaped the prison!
```

## Verification

Run the full Java tests and automatic tester with:

```bash
./gradlew test runTester
```
