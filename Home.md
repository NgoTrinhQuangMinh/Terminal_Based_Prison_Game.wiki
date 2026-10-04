# COMP2120 A3 - Prison Escape RPG

This wiki records the current version of our text-based prison escape RPG. It covers the game, its main features, the current software structure, project planning, testing, and the steps required to build and run the project.

The game is written in Java 17 and built with Gradle. JUnit 5 is used for automated unit testing. A separate automatic game tester runs complete gameplay scenarios through the same `GameEngine` command interface used by the terminal game.

## Wiki Contents

- [Project Overview](project-overview)
- [Gameplay and Features](gameplay-and-features)
- [Installation, Build, Run and Test](installation-build-run-test)
- [Software Architecture](architecture)
- [Testing and Automatic Game Tester](testing-and-game-tester)
- [Planning and Development Workflow](planning-and-workflow)
- [Team Roles and Review](team-roles-and-review)
- [Development History and Scope Changes](development-history-and-scope)
- [Activity 3 - Project License](Activity-3---Project-Documentation)

## Project Introduction

| Area | Current implementation |
|---|---|
| Language | Java 17 |
| Build system | Gradle Wrapper, Gradle 8.10 |
| Unit testing | JUnit 5 |
| Interface | Continuous terminal UI, plus a line-based mode (`--line`) |
| Game setting | Prison escape |
| Map | Three bundled difficulty maps (Easy, Normal, Hard) loaded from text files |
| Player actions | Movement, combat, riddles, inventory and item use |
| NPCs | Configurable health, attack, riddles, answers and rewards |
| Progression | Obtain the exit key and reach the prison exit |
| Automatic tester | Seven repeatable gameplay scenarios |
| CI/CD | GitLab pipeline with build and test stages |
| Packaging | Dockerfile and Compose file for running the game in a container |

The game offers three difficulty choices, each with its own map and NPC configuration. The player can resolve an NPC through combat or a riddle, collect rewards, use items and escape after obtaining the exit key.