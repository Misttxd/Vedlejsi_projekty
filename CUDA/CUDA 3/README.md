# CUDA Project 3: Simple Animation

This project implements a simple animation using CUDA technology. It simulates a flying helicopter dropping a ball, which then falls and rolls. The animation includes scaling, rotation, and image insertion, all performed on the GPU.

## Functionality

*   **Background:** A static background image (`more.jpg`).
*   **Helicopter:** An animated helicopter (`helicopter.png`) that moves horizontally across the screen.
*   **Ball:** A ball (`ball.png`) is "dropped" from the helicopter when it reaches the center of the screen. The ball then falls, hits the "ground" (the bottom of the screen), and rolls horizontally while rotating.
*   **Image transformations:** The ball undergoes scaling and rotation, processed using CUDA kernels.
*   **Image insertion:** Images (helicopter, ball) are inserted onto the background with alpha blending.

## Files

*   `main6_hdm_ani.cpp`: The main application, which initializes the animation, loads images, manages the animation loop, updates object positions (helicopter, ball), and displays the animated scene using OpenCV. It also handles user input (the ESC key to exit).
*   `cuda6_hdm_ani.cu`: Contains CUDA kernels for image manipulation:
    *   `kernel_insertimage`: Inserts a smaller image onto a larger image with alpha blending.
    *   `kernel_bilin_scale`: Performs bilinear image scaling.
    *   `kernel_rotate`: Rotates an image around its center.
*   `animation.h`: Defines the `Animation` class, which encapsulates the animation state and provides methods for starting, updating (`next`), and stopping the animation.
*   `cuda_img.h`: (Used from previous projects) Defines the `CudaImg` structure for image data.
*   `ball.png`, `helicopter.png`, `more.jpg`: Image assets used in the animation.

## Usage

The program runs without arguments. Pressing the ESC key exits the animation.
