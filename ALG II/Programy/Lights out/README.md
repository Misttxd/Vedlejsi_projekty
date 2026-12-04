# Lights Out Solver

A solver for the 'Lights Out' puzzle using linear algebra over the field Z2 (the binary field).

## Approach
- Represents the puzzle grid as a system of linear equations.
- Uses **Gaussian elimination** over GF(2) to find a solution vector (which buttons to press).
