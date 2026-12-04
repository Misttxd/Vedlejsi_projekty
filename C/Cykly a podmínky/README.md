# Project 2: Drawing Shapes

This C program interactively draws various geometric patterns and shapes in the console based on user input.

## Usage

The program expects three space-separated integers as input:
1.  `číslo obrazce` (0-7, 9) - specifies which shape to draw.
2.  `šířka` (a) - the horizontal dimension of the shape.
3.  `výška` (b) - the vertical dimension of the shape.

### Compilation
```sh
gcc Projekt2_BRU0098.c -o projekt2
```

### Running
You must provide input data to the program, for example using `echo`:
```sh
echo "1 10 5" | ./projekt2
```
This example draws shape no. 1 (a hollow rectangle) with dimensions 10x5.

### Example Output
For input `1 10 5`:
```
xxxxxxxxxx
x        x
x        x
x        x
xxxxxxxxxx
```
