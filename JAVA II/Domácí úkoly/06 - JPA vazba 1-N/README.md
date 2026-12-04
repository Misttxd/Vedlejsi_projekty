# JPA 1-N Relationship

A simple JPA project created according to the assignment for an empty homework project. It models a player and their results in a 1:N relationship.

## Features

- **Player entity**: A player with a nickname and a collection of scores.
- **ScoreRecord entity**: An individual result with a song, points, and creation time.
- **1:N relationship**: One player has multiple results through `@OneToMany` and `@ManyToOne`.
- **ScoreStorage**: A simple layer over `EntityManager` for saving and loading data.
- **H2 database**: Development storage through JPA configuration in `persistence.xml`.
