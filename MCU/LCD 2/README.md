# MCU Project: LCD 2 - Interactive Graphics and a Simple Game

This directory contains two independent projects (`lcd_2_1.cpp` and `lcd_2_2.cpp`) demonstrating more advanced LCD display control and interaction on the MCXN-KIT development board.

## Project 1: `lcd_2_1.cpp` (Pong-Style Game)

This project implements a simple Pong-like game or a demonstration of ball and paddle movement on an LCD. It contains a moving circle (ball) and two rectangular paddles (players) that can be controlled through touch input.

### Functionality

*   **LCD initialization and drawing**: Uses the `Cirkel` and `Rectangle` classes to draw shapes.
*   **Touch input**: Reads touch points to control the vertical position of the left and right paddles.
*   **Moving ball**: A `Cirkel` object moves horizontally across the screen.
*   **Paddles**: Two `Rectangle` objects (`Levy_hrac`, `Pravy_hrac`) are drawn at the sides, and their positions are updated through touch input.
*   **Animation**: Uses `Ticker` objects to periodically call functions for ball movement and paddle updates.

## Project 2: `lcd_2_2.cpp` (Button-Controlled Circle)

This project implements a simple interactive application in which a circle can be moved around the LCD screen using the development board's buttons.

### Functionality

*   **LCD initialization and drawing**: Uses the `Cirkel` class to draw and manipulate a circle.
*   **Button input**: Reads input from four digital buttons (BUT1, BUT2, BUT3, BUT4).
*   **Interactive circle movement**:
    *   `BUT1`: Moves the circle left.
    *   `BUT2`: Moves the circle up.
    *   `BUT3`: Moves the circle right.
    *   `BUT4`: Moves the circle down.
*   **Animation**: Uses a `Ticker` object to periodically call the `Cirkle_move()` function to update the circle's position based on button presses.

## Files

*   `lcd_2_1.cpp`: The source file for the Pong-style game.
*   `lcd_2_2.cpp`: The source file for button-based circle control.
*   Other files (e.g. `lcd_lib.h`, `cts_lib.h`, `mcxn-kit.h`) are external libraries for working with the LCD, touchscreen, and MCXN-KIT board.

## Usage

The projects are intended for the MCXN-KIT development board. After the appropriate firmware is uploaded to the board, the program responds to LCD touches and button presses.
