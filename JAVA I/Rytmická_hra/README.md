# Rhythm Game (Rhythm Game)

A semester project in Java focused on an interactive music game inspired by popular rhythm games (e.g. Guitar Hero or osu!mania).

## Description
The application is built in JavaFX and allows the user to play songs by hitting falling notes to the rhythm of the music. The accuracy of keystrokes is measured and rated. The game supports user profile management and saving historical results (score, accuracy, date) to a local H2 database.

## Feature Overview
- **Real-time game engine**: Music playback and synchronized falling notes based on a game map.
- **Accuracy detection**: Rating keystrokes (Perfect, Great, Good, Miss) based on timing deviation.
- **Player and profile management**: Registration and user switching.
- **Score table (Leaderboard)**: A ranking of the best results loaded from the database.
- **Data storage**: An integrated persistent H2 database running in embedded mode.

## Running and Building

**Maven** and **Java JDK 17** (or newer) are required to run and build the game.

### Running the game in dev mode:
```bash
mvn clean javafx:run
```

### Building a redistributable package (JAR):
```bash
mvn clean package
```
The resulting compiled JAR file with dependencies can be found in the `target/` directory.
