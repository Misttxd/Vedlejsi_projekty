# Client-Server Communication

The exercise extends a JavaFX game with socket communication between the main game instance and spectators.

## Features

- **Game server**: The main instance sends the world state through a socket.
- **Spectator mode**: Additional instances can display the game state without running their own simulation.
- **Entity serialization**: Transferable classes are prepared for `Serializable`.
- **Safer collections**: Entity handling takes thread concurrency into account.
