# Testing and Automatic Game Tester

## JUnit Testing

The project uses JUnit 5 through Gradle:

```kotlin
testImplementation(platform("org.junit:junit-bom:5.10.0"))
testImplementation("org.junit.jupiter:junit-jupiter")
```

and:

```kotlin
tasks.test {
    useJUnitPlatform()
}
```

The current repository contains 25 Java test files and 200 methods annotated with `@Test`.

Tests are organised by the same main package areas:

```text
command
config
engine
model
tester
ui
```

There is also a `MainTest` for application startup.

## Main Areas Covered by Unit Tests

The test suite covers:

- command parsing and command arguments;
- maze structure and validation;
- map resource loading;
- NPC configuration loading and validation;
- player position and movement;
- inventory storage;
- herb and weapon use;
- game-session state;
- locked exit behaviour;
- NPC selection and encounter persistence;
- combat;
- riddles;
- encounter rewards;
- map and status rendering;
- terminal UI behaviour;
- automatic tester behaviour.

Run the complete JUnit suite with:

```bash
./gradlew test
```

Run the full Gradle build with:

```bash
./gradlew build
```

## Automatic Game Tester

`tester.GameTester` is separate from the JUnit suite.

It creates a fresh game using the normal bundled configuration and sends the same command strings that a player would send through `GameEngine.execute(String)`.

Run it with:

```bash
./gradlew runTester
```

## Automatic Scenarios

The tester currently runs seven scenarios:

| Scenario | Behaviour checked |
|---|---|
| Blocked movement | A wall prevents movement |
| Valid movement | A valid movement command changes position |
| Invalid command | Unknown input leaves game state unchanged |
| Locked exit | The player cannot escape without the key |
| Riddle escape | The player solves a riddle, receives the key and escapes |
| Combat escape | The player defeats an NPC, receives the key and escapes |
| Rewards and item use | Rewards can be collected and a herb and weapon can be used |

Each scenario creates fresh game state.

## Tester Output


![p6-test](uploads/cc87749914f5567ee0e2b6f501d6886b/p6-test.png){width=517 height=306}

*Figure 4. Automatic game tester results from `./gradlew runTester`, showing all seven gameplay scenarios passing with no failures.*


A successful run produces:

```text
=== Automatic Game Tester ===
[PASS] Blocked movement
  Wall movement leaves the player at the start.
[PASS] Valid movement
  A valid command moves the player to the next floor tile.
[PASS] Invalid command
  Unknown input reports guidance and leaves game state unchanged.
[PASS] Locked exit
  The exit remains locked until the player has the key.
[PASS] Riddle escape
  The player solves the first riddle, receives the key and escapes.
[PASS] Combat escape
  The player defeats the first NPC, receives the key and escapes.
[PASS] Rewards and item use
  NPC rewards can be collected and used through player commands.

Summary: 7 passed, 0 failed.
```

## CI Test Execution

GitHub CI runs the JUnit suite after the build stage.

The test job executes:

```bash
./gradlew test
```

and publishes JUnit XML reports from:

```text
build/test-results/test/TEST-*.xml
```

This gives each pushed change an automated compile and test check.