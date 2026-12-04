# Jealous Husbands

A solver for the "Jealous Husbands" logic puzzle (a variant of the missionaries and cannibals problem).

## Approach
- Uses **Breadth-First Search (BFS)** to explore the state space.
- Finds the shortest sequence of moves to transport all couples across the river.
- Checks state validity (husbands must not leave their wives with other men unsupervised).
