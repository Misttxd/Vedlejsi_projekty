# Passing Parameters and Return Values

This project demonstrates how to pass parameters (arrays and strings) from C to assembly (NASM) functions and return values.

## Contents

- **`c-main.c`**: The main C code, which calls assembly functions with various parameters and prints the results.
- **`asm-module.asm`**: An assembly module containing two main functions:
    - `str_merge_diff`: A string processing function intended to create a new string containing characters present in the first string but not in the second. The code also includes a second, corrected version, `str_merge_diff2`.
    - `arr_sum_and_return`: Adds the elements at a specified index from two arrays and returns the result. Includes a check against reading beyond the array bounds.

## Goal

The goal of the project is to demonstrate calling conventions for passing more complex data types such as arrays and strings to assembly, and how to work safely with pointers and return values.
