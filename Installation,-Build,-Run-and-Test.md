# Installation, Build, Run and Test

## Requirements

- Java Development Kit 17
- A real terminal for the continuous UI
- Internet access on the first Gradle run when dependencies are not cached

The repository includes the Gradle Wrapper, so a separate Gradle installation
is not required. Docker Desktop is needed only for container verification.

## Project Root

Run commands from the repository root containing `build.gradle.kts`,
`settings.gradle.kts`, `gradlew`, `gradlew.bat`, `Dockerfile` and `compose.yaml`.

## Check Java

```bash
java -version
```

The project targets Java 17.

## Build and Test

On macOS or Linux, grant the wrapper execute permission once if needed:

```bash
chmod +x gradlew
```

Build the project and run its tests:

```bash
./gradlew clean build
./gradlew test
```

HTML results are written to `build/reports/tests/test/index.html`; JUnit XML
results are written to `build/test-results/test/`.

On Windows, use the equivalent `gradlew.bat` commands, for example:

```text
./gradlew.bat clean build
./gradlew.bat test
```

## Run the Game

Start the continuous interface in a real terminal.

On macOS or Linux, build the distribution and start it directly:

```bash
./gradlew installDist
./build/install/comp2120-wed10_a3_u7842952_u7922002_u7986490_u8001214/bin/comp2120-wed10_a3_u7842952_u7922002_u7986490_u8001214
```

On Windows, run this from Windows Terminal or PowerShell. It performs the same
two steps:

```text
./play.bat
```

The game displays Easy, Normal and Hard choices. Press `1`, `2`, `3` or Enter
for Normal. Use a terminal at least 70 columns by 24 rows; 100 by 35 is
recommended for Hard.

For scripted input or consoles without terminal support, use the original
line-based Normal interface:

```bash
./gradlew run --args="--line" --console=plain
```

## Automatic Tester and JavaDoc

```bash
./gradlew runTester
./gradlew javadoc
```

The tester uses `GameEngine.execute(String)` without manual input. JavaDoc is
written to `build/docs/javadoc/`.

## Bundled Resources

Normal resources are `src/main/resources/maze.txt` and
`src/main/resources/npcs.properties`. Easy and Hard resources are under
`src/main/resources/difficulty/easy/` and
`src/main/resources/difficulty/hard/`.

`DifficultyLoader` loads the matching map and NPC resources. Each choice starts
a fresh single-map session.

## Docker

With Docker Desktop running in Linux-container mode:

```bash
docker compose run --build --rm game
```

Or:

```bash
docker build -t maze-escape-wed:local .
docker run --rm -it maze-escape-wed:local
```

The build stage runs Gradle tests and creates the application distribution. The
runtime uses Java 17 and runs as the unprivileged `game` user. The line-based
interface can be scripted without a pseudo-terminal:

```bash
docker run --rm -i maze-escape-wed:local --line
```

See [DOCKER.md](DOCKER.md) for terminal sizing and image details.

## CI/CD

The pipeline runs two stages:

```text
build → test
```

The build job runs `./gradlew assemble`; the test job runs `./gradlew test`.
JUnit XML files are uploaded from `build/test-results/test/TEST-*.xml`.

## Complete Verification

```bash
./gradlew clean test runTester installDist
```
