# CUDA Project 1: Image Color Reduction

This project demonstrates the use of CUDA technology with unified memory for image processing. Its main purpose is to reduce the color components (red, green, blue) of an input image.

## Functionality

The program loads an image (using the OpenCV library) and applies color reduction. The user can specify reduction factors for the red, green, and blue components. Image processing takes place on the GPU using a CUDA kernel, allowing pixels to be processed in parallel.

## Files

*   `main4_unm.cpp`: The main application, which loads images, prepares data for CUDA, and displays results. It also processes command-line arguments for the image filename and color reduction factors.
*   `cuda4_unm.cu`: Contains the CUDA kernel `kernel_redukce`, which performs the actual color reduction on the GPU.
*   `cuda_img.h`: Defines the `CudaImg` structure for passing image data between the CPU and GPU.

## Usage

The program is run from the command line. Example:

```bash
./program_name <cesta_k_obrazku> [faktor_cervena] [faktor_zelena] [faktor_modra]
```

*   `<cesta_k_obrazku>`: The path to the input image.
*   `[faktor_cervena]`, `[faktor_zelena]`, `[faktor_modra]`: Optional reduction factors for individual color components (values between 0.0 and 1.0). If omitted, no reduction is performed.
