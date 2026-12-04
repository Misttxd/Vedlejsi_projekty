# Coin Collecting (Coin Collecting)

A solution to the coin collecting problem using dynamic programming.

## Description
Finds a path that collects the maximum number of coins in a grid while moving only right and down.

## Algorithm
- Uses a 2D table `F[i][j]` to store the maximum number of coins reachable at cell `(i, j)`.
- `F[i][j] = max(F[i-1][j], F[i][j-1]) + C[i][j]`
