# Project: Sisyphus - Searching Files

`sisyphus` is a simple command-line tool written in C that works similarly to `grep`. It searches for a specified text string (needle) in a file (haystack) and prints matching lines.

## Functionality
-   Searching for text in a specified file.
-   Case-insensitive searching using the `-i` flag.
-   Redirecting output to a specified file using the `-o` flag.
-   Robust command-line argument parsing for correct input handling.

## Usage

### Compilation
```sh
gcc sisyphus.c -o sisyphus
```
**Note:** The program uses the `strcasestr` function, which is a GNU extension. Compilation on some systems (e.g. Windows with MinGW) may require the special flag `-D_GNU_SOURCE` or may fail if the library does not provide this function.

### Arguments
The program is run with the following arguments:
```
./sisyphus <vstupní_soubor> <hledaný_řetězec> [volitelné_přepínače]
```
-   `<vstupní_soubor>`: The path to the file to search.
-   `<hledaný_řetězec>`: The text to search for.
-   `[-i]`: An optional flag for case-insensitive searching.
-   `[-o <výstupní_soubor>]`: An optional flag for saving results to a file.

### Example
Suppose `data.txt` contains:
```
Hello World
hello world
Another line
HELLO
```

Running a case-insensitive search for the word "hello" with output to `results.txt`:
```sh
./sisyphus data.txt hello -i -o results.txt
```

### Output (`results.txt`)
```
Hello World
hello world
HELLO
```
