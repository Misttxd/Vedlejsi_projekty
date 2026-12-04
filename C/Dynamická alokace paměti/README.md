# Project 5: Turtle Graphics

A C program that simulates "turtle graphics" on a text grid. It allows one or more turtles to be controlled using simple commands to draw shapes. The program demonstrates dynamic allocation of a 2D array.

## Usage

The program first expects the grid dimensions (`šířka` and `výška`). It then accepts a sequence of single-letter commands.

### Commands
-   `r`: Turns all turtles right.
-   `l`: Turns all turtles left.
-   `m`: Moves all turtles one step forward.
-   `o`: Toggles the cell under each turtle (draws/erases 'o').
-   `f`: Adds a new turtle (max. 3).
-   `x`: Draws the final state of the grid and exits the program.

### Compilation
```sh
gcc Projekt5_BRU0098.c -o zelva
```

### Running
Input data (dimensions and commands) can be passed to the program using `echo`:
```sh
echo "10 10 omfomox" | ./zelva
```

### Example Output
For input `10 10 omfomox`, the program draws the following grid:
```
..o.......
..........
..........
..........
..........
..........
..........
..........
..........
..........
```
