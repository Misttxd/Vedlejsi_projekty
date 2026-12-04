# Project 3: Drawing with `drawing.h`

A C program that uses the external graphics library `drawing.h` to draw various scenes, including flowers, a meadow, and a simple animation.

## Functionality

The program calls various drawing functions based on numeric user input (0-4):
-   Dashed line
-   Stairs
-   Flower arrangement
-   Meadow with flowers
-   Simple animation

## Usage

### Dependencies
This project requires the `drawing.h` header file and its corresponding implementation (e.g. `drawing.c` or a compiled library) to compile. These files are not included in this repository.

### Compilation
If you have the `drawing.c` file, you can compile the project using the following command:
```sh
gcc Projekt3_BRU0098.c drawing.c -o projekt3
```

### Running
After starting, the program expects a single number (0-4) as input to determine which scene to draw.
```sh
echo "2" | ./projekt3
```
This example would call the function for drawing a flower arrangement.
