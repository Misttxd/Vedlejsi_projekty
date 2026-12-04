# Source Code Dependency Analysis

A tool for analyzing dependencies between source files and determining compilation requirements.

## Description
This project implements a dependency analyzer that:
1.  Reads a dependency graph (e.g. `fileA -> fileB`) from a text file.
2.  Builds the graph and its transpose (the reversed graph).
3.  Uses **Depth-First Search (DFS)** on the reversed graph to find all files that depend on the modified file (transitively).

## Output
For each file, it prints a list of all other files that must be recompiled if the original file is modified.
