# MCU Project: LED 2 - Advanced LED Animations

This directory contains two independent projects (`KNIGHT RIDER.cpp` and `ZELEZNICE.cpp`) demonstrating advanced LED animations and control on the MCXN-KIT development board.

## Project 1: `KNIGHT RIDER.cpp` (Knight Rider Effect)

This project implements a "Knight Rider"-style LED animation in which a sequence of LEDs lights up and then reverses direction, creating a smooth effect. It also includes speed and brightness control and a function for expanding the "light bar" to two LEDs.

### Functionality

*   **LED array control**: Controls an array of 8 LEDs.
*   **Knight Rider effect**: The `posun()` function creates the classic sweeping LED pattern.
*   **Speed control (BUT1)**: Pressing `BUT1` decreases the variable `rychlost`, speeding up the animation.
*   **Brightness control (BUT2 - PWM-like)**: Pressing `BUT2` decreases the variable `brightness`, which affects the duty cycle of the simple PWM implemented in the `PWM()` function, making the LEDs appear dimmer.
*   **LED count control (BUT3)**: Pressing `BUT3` switches between a single LED and a two-LED "light bar" for the sweeping effect.
*   **Timers (Tickers)**: Uses `Ticker` objects to manage animation, PWM, and button checks.

## Project 2: `ZELEZNICE.cpp` (Railway Crossing Simulation)

This project simulates a railway crossing barrier system using LEDs. It has two main programs that can be switched using buttons, controlling different sets of LEDs to represent barriers and warning lights.

### Functionality

*   **LED control**: Controls an array of 8 main LEDs and a 3x3 RGB LED matrix.
*   **Program selection (BUT1, BUT2)**: `BUT1` selects "Program 1" (closing barriers), and `BUT2` selects "Program 2" (opening barriers).
*   **`Zavory()` (Barriers)**:
    *   **Program 1**: LEDs from both ends light up toward the center, simulating closing barriers.
    *   **Program 2**: LEDs turn off from the center outward, simulating opening barriers.
*   **`Blikani_STOP()` (STOP Flashing)**: In Program 1, specific RGB LEDs (probably red warning lights) at the ends flash.
*   **`Blikani_GO()` (GO Flashing)**: In Program 2, other RGB LEDs (probably green lights) in the center flash.
*   **Timers (Tickers)**: Uses `Ticker` objects to manage the animation and timing of barrier and flashing effects.

## Files

*   `KNIGHT RIDER.cpp`: The source file for the Knight Rider effect.
*   `ZELEZNICE.cpp`: The source file for the railway crossing simulation.
*   Other files (e.g. `mcxn-kit.h`) are external libraries for working with the MCXN-KIT board.

## Usage

The projects are intended for the MCXN-KIT development board. After the appropriate firmware is uploaded to the board, the programs respond to button presses and control the LEDs.
