# JPA Score Storage

The exercise replaces the original score storage with JPA persistence over an H2 database.

## Features

- **Score entity**: Scores are mapped as a JPA entity.
- **EntityManager**: The repository saves, loads, updates, and deletes records.
- **Persistence configuration**: The project includes `persistence.xml`.
- **Enum as text**: Score difficulty is stored as a readable text value.
