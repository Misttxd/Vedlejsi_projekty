# MCU Project: LCD 1 - LCD Control and Touch Interaction

This project demonstrates LCD display control and interaction with touch input and buttons on the MCXN-KIT development board.

## Functionality

The program initializes the LCD display, shows the text "C" and "S", and then monitors touch input and button presses in an infinite loop. Based on these inputs, it changes color and draws a circle or rectangle in the center of the LCD.

*   **LCD initialization and drawing**: Uses functions for LCD initialization, drawing pixels, circles, rectangles, and displaying text.
*   **Touch input**: Reads touch points from the touchscreen.
*   **Button input**: Reads input from four digital buttons (BUT1, BUT2, BUT3, BUT4).
*   **Interactive drawing**:
    *   Pressing buttons BUT1-BUT4 changes the current drawing color (red, green, blue, white).
    *   Touching the left part of the screen (near "C") draws a circle.
    *   Touching the right part of the screen (near "S") draws a rectangle.
    *   Touching the center of the screen redraws the last selected shape in the currently selected color.

## Files

*   `lcd1.cpp`: The main source file containing the program logic.
*   Other files (e.g. `lcd_lib.h`, `cts_lib.h`, `mcxn-kit.h`) are external libraries for working with the LCD, touchscreen, and MCXN-KIT board.

## Usage

The project is intended for the MCXN-KIT development board. After the firmware is uploaded to the board, the program responds to LCD touches and button presses.
