# Project: Interactive CSV Editor

This project is a command-line tool written in C for interactively manipulating data in CSV files. The program loads data into memory and allows the user to perform database operations such as adding rows/columns and calculating statistics.

## Functionality

-   Loading and parsing CSV files.
-   Dynamic memory allocation for storing the data structure.
-   An interactive console for entering commands.
-   Performing data editing operations (adding a row/column).
-   Calculating aggregate data (average, min, max, sum).
-   Saving modified data to an output file.

## Usage
This project serves as a practical exercise in manipulating CSV files, managing dynamic memory, and designing a command-line interface (CLI) in C.


## Commands

-   `addrow <hodnota1>,<hodnota2>,...`: Adds a new row. The number of values must match the number of columns.
-   `addcol <název> <hodnota1>,<hodnota2>,...`: Adds a new column. The number of values must match the number of rows.
-   `average <název-sloupce>`: Prints the average value of the specified column.
-   `max <název-sloupce>`: Prints the largest value in the specified column.
-   `min <název-sloupce>`: Prints the smallest value in the specified column.
-   `sum <název-sloupce>`: Prints the sum of the values in the specified column.
-   `print`: Prints the current state of the database to the console.
-   `exit`: Saves changes to the output file and exits the program.
