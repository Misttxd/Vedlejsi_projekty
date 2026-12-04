# Working with Variables in Assembly

This project demonstrates basic work with variables in assembly (NASM) combined with C.

## Contents

- **`c-main.c`**: The main C code, which calls assembly functions and prints the results.
- **`asm-module.asm`**: An assembly module containing two functions:
    - `merge_and_extend`: Combines two `char` values into a single `short` and extends it to `int`.
    - `decode`: Decodes a 4-byte `int` into a text string.

## Goal

The goal of the project is to show how to share and manipulate variables between C and assembly.
