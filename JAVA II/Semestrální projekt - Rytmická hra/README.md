# Semester Project - Rhythm Game

The semester project consists of a JavaFX rhythm game extended with a Spring Boot server. The game features falling notes, difficulty levels, scores, a combo system, and communication with the server component.

## Features

- **JavaFX game**: A game window, menu, settings, multilingual text, and graphical hit effects.
- **Game mechanics**: Various difficulty levels, long notes, release notes, a combo multiplier, and overdrive.
- **Music maps**: Maps are stored in resources together with music files and song descriptions.
- **REST client**: The desktop application includes a client for communicating with the server.
- **Spring server**: A separate server component manages players, songs, maps, and scores.

## Running

Server component:

```powershell
cd server
mvn spring-boot:run
```

```powershell
mvn javafx:run
```


