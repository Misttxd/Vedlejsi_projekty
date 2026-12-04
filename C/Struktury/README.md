# Project 7: Stock Data Report

This C program is a tool for generating HTML reports from financial data. The program accepts CSV data from standard input and generates a report for a specific stock symbol (ticker) based on command-line arguments.

## Functionality
-   Reads stock data (day, ticker, opening price, closing price, volume) from CSV.
-   Uses dynamically allocated structures to store data.
-   Identifies the day with the highest trading volume for the specified ticker.
-   Generates an HTML page containing:
    -   A summary of the day with the highest volume.
    -   A table of all loaded data, with rows for the selected ticker highlighted.
-   Formats large volume numbers using underscores for better readability.

## Usage

The program requires two command-line arguments and data on standard input.

### Arguments
1.  `ticker`: The stock symbol to analyze (e.g. `AMC`).
2.  `n`: The number of rows (days) to read from input.

### Compilation
```sh
gcc Projekt7_BRU0098.c -o report
```

### Running
The input CSV data must be redirected into the program.

**Example:**
Contents of `data.csv`:
```
1,GME,150.50,160.75,12000
2,AMC,30.25,35.50,85000
3,GME,162.00,158.25,11500
4,AMC,36.00,34.75,95000
```

Running from the command line:
```sh
./report AMC 4 < data.csv > report.html
```
This command analyzes 4 rows of data for the ticker `AMC` and saves the output to `report.html`.

### Example Output (`report.html`)
The output is a complete HTML page containing a summary and a data table.
