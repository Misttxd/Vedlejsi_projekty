# Project: Merging Sorted Lists

This C++ project implements an algorithm for merging `k` sorted lists of numbers into a single sorted output list. The program is designed to efficiently process a large number of input files.

## Algorithm Description

The program repeatedly searches for the minimum. At each step, it iterates over all input lists, finds the smallest currently available element, and writes it to the output file. This process repeats until all input lists have been fully processed.

## Project Structure

-   `Projekt_main.cpp`: The main file, which processes command-line arguments, loads data from files, and controls the entire process.
-   `Slevani.cpp`: Contains the logic of the merging algorithm itself.
-   `Seznam.h`: Defines a simple `Seznam` class for storing the data and current state of each input list.
-   `generate_data.py`: A Python script for generating a set of test data.

## Usage
This project serves as an academic exercise in understanding and implementing algorithms for merging sorted lists. It includes a helper Python script for data generation and C++ source files.

