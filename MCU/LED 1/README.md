# MCU Project: LED 1 - LED Control

This project demonstrates various ways to control LEDs on the MCXN-KIT development board using buttons and timers (Tickers).

## Functionality

The program controls an array of 11 LEDs and responds to button presses with various lighting effects.

*   **LED control**: Controls an array of 11 LEDs connected to various pins.
*   **Button input**: Reads input from four digital buttons (BUT1, BUT2, BUT3, BUT4).
*   **Timed events (Tickers)**: Uses `Ticker` objects to schedule functions to run periodically, enabling animations and timed operations.
*   **CV1 function (Button 1)**: After the `BUT1` button is pressed and released, individual LEDs light up sequentially.
*   **CV2 function (Button 2)**: While the `BUT2` button is held, the currently selected LED (from CV1) blinks. The blinking speed is controlled by a counter.
*   **CV3 function (Button 3 - PWM-like)**: While the `BUT3` button is held, it implements a simple PWM-like effect on the currently selected LED. The LED brightness (or on-time) is controlled by the variable `seconds_counter`, which increases every second.
*   **`LED_ON_WHEN_END()`**: If buttons `BUT2` and `BUT3` are not pressed, the currently selected LED stays on.
*   **`seconds_inc()`**: Increments `seconds_counter` every second; used in the `CV3` function.

## Files

*   `LED1.cpp`: The main source file containing the program logic.
*   Other files (e.g. `mcxn-kit.h`) are external libraries for working with the MCXN-KIT board.

## Usage

The project is intended for the MCXN-KIT development board. After the firmware is uploaded to the board, the program responds to button presses and controls the LEDs.
