# Project Overview

## Game Description

The project is a terminal-based prison escape RPG.

The player starts inside a prison maze and moves between accessible locations. Walls and map boundaries block invalid movement. Unresolved NPCs appear on the map and can be approached through combat or a riddle.

Resolving an encounter can award items. The first configured NPC can provide the exit key, which is required before the player can enter the exit tile. The game ends when the player escapes, loses all health, or chooses to quit.

## Objective

The main objective is:

> Obtain the exit key from an NPC, then reach the exit marked `X`.

The current default game supports two ways to resolve an NPC encounter:

- fight the NPC until its health reaches zero;
- hear the NPC's riddle and submit the correct answer.

Both routes use the same encounter state and reward system.

## Current Game Features

| Feature | Current behaviour |
|---|---|
| Prison map | Loaded from text resources; `maze.txt` is the Normal map, with Easy and Hard maps under `difficulty/` |
| Difficulty selection | Easy, Normal or Hard is chosen before the game starts |
| Player movement | Forward, backward, left and right movement |
| Collision | Walls and map boundaries block movement |
| NPC encounters | Entering an unresolved NPC location reports its health and attack |
| Combat | Player attacks first; a surviving NPC counterattacks |
| Health | Player health ranges from 0 to 10 |
| Riddles | NPC riddles can be heard and answered without combat |
| Rewards | NPCs can award herbs, a weapon and the exit key |
| Inventory | Collected items are stored and can be displayed |
| Herb | Restores up to 4 health when healing is needed |
| Sword | Adds 2 attack when equipped |
| Locked exit | The exit cannot be entered until the player has the key |
| Continuous display | The map, status and feedback stay on one terminal screen and update after each key press |
| Line-based mode | `--line` keeps the original one-command-per-line interface |
| Win condition | Reach the exit while carrying the key |
| Loss condition | Player health reaches zero |
| Quit | The player can end the session manually |


![p2-gameplay_evidence](uploads/4435b76b203e3e5612d4c756d11d5db8/p2-gameplay_evidence.png){width=520 height=303}

*Figure 1. Initial game state in the line-based interface (`./gradlew run --args="--line"`), showing the prison map, available commands and player status.*

## Default Game Data

The default (Normal) map contains:

- one player start;
- one exit;
- two NPC markers.

NPC data is kept in `src/main/resources/npcs.properties`.

Each NPC has its own:

- position;
- health;
- attack value;
- riddle;
- accepted answer;
- reward list.

The configuration is loaded when a new game starts, so NPC model state remains separate from the resource data.

## Game Engine

`GameEngine` owns one game session. It stores the maze, player and NPC collection and coordinates the main gameplay actions.

`GameEngine.execute(String)` is the shared command entry point. Movement, combat, riddles, inventory actions and game control all pass through this method.

The terminal UI and automatic tester use the same engine interface.

## Automatic Game Tester

`tester.GameTester` runs seven gameplay scenarios without terminal input.

The scenarios cover:

1. blocked movement;
2. valid movement;
3. invalid commands;
4. the locked exit;
5. a complete riddle escape;
6. a complete combat escape;
7. NPC rewards and item use.

Each scenario starts with a fresh game created from the Normal `maze.txt` and `npcs.properties` resources. The Easy and Hard maps are not covered by the tester.