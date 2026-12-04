# Modules and Score Storage

The exercise splits the original JavaFX game into multiple Maven modules and separates the score storage API from specific implementations.

## Contents

- **java2lab02v1**: A modified game using `ScoreStorageInterface`.
- **score-api**: A shared interface, score model, and exception.
- **db-store**: A database implementation of score storage.
- **fsstore**: A file-based implementation of score storage.

## Features

- **ServiceLoader**: Selecting a storage implementation without directly coupling the game to a specific class.
- **Maven modules**: Separate projects for the API, database, files, and game.
- **Score storage**: Supports multiple persistence options.
