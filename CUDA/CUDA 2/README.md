# CUDA Project 2: Combining and Overlaying Images

This project demonstrates combining and overlaying images using CUDA technology with unified memory. The program takes multiple input images, combines the first two side by side, and then overlays subsequent images onto the combined image with a transparency effect. All image processing takes place on the GPU using CUDA kernels.

## Functionality

The program loads up to five images. The first two images are combined side by side into a single wider image. Subsequent images are then overlaid onto this combined image with transparency (alpha = 0.5). All operations are performed in parallel on the GPU.

## Files

*   `main5_unm.cpp`: The main application, which loads and optionally resizes images, prepares data structures for CUDA, calls functions for combining and overlaying images, and displays the final result.
*   `cuda5_unm.cu`: Contains two CUDA kernels:
    *   `kernel_combine`: Combines two images side by side.
    *   `kernel_overlay`: Overlays one image onto another with transparency.
*   `cuda_img.h`: (Used from the previous project) Defines the `CudaImg` structure for passing image data between the CPU and GPU.

## Usage

The program is run from the command line with image paths as arguments. Example:

```bash
./program_name <cesta_k_obrazku1> <cesta_k_obrazku2> [cesta_k_obrazku3] ...
```

*   `<cesta_k_obrazkuX>`: Paths to the input images (up to 5 images).
