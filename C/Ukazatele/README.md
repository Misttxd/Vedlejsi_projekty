# Project 4: Histogram Generator

This C program generates and prints a text histogram based on the provided data. The program can generate both horizontal and vertical histograms.

## Usage

The program is interactive and expects a sequence of inputs:
1.  **Orientation:** The character `h` for horizontal or `v` for vertical.
2.  **Parameters:** Two integers `n` and `m`, where `n` is the number of values to process and `m` is the starting value of the first histogram column.
3.  **Data:** `n` integer values, each on a new line or separated by spaces.

### Compilation
```sh
gcc cv4.c -o histogram
```

### Running
The best way to provide input data is through file redirection or using `echo` with newline formatting.

**Example for a horizontal histogram:**
```sh
# Vytvoření souboru s daty
echo -e "h\n5 10\n10\n11\n10\n12\n20" > data.txt

# Spuštění s přesměrováním
./histogram < data.txt
```

### Example Output
For the data above, the program generates the following horizontal histogram:
```
10 ##
11 #
12 #
13
14
15
16
17
18
invalid: #
```
