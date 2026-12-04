# Project 6: Text Transformation

This C program performs complex modifications and formatting of text strings. The program reads the number of lines to process and then applies a series of transformations to each line.

## Transformation Rules

The program performs the following steps for each input string:
1.  **Trimming:** Removes all whitespace (spaces) at the beginning and end of the string.
2.  **Word processing:** Splits the string into individual words and modifies each word:
    *   If a word contains at least one uppercase letter, it is converted to "InitialCapital" format (first letter uppercase, the rest lowercase).
    *   If a word contains only lowercase letters, the entire word is converted to uppercase.
3.  **Duplicate removal:** Removes consecutive duplicate characters from each modified word (e.g. `HELO` from `HHEEELLOO`).
4.  **Joining:** Joins the modified words back into a single string separated by single spaces.
5.  **Statistics:** Prints statistics comparing the number of lowercase letters, uppercase letters, and spaces in the original and modified strings.

## Usage

### Compilation
```sh
gcc Projekt6_BRU0098.c -o transform
```

### Running
The program first expects a number `n` indicating how many lines will follow. Input can be supplied using a file.

**Example:**
Contents of `data.txt`:
```
2
   hheeelloo   wOOOrld   
  testing 123  
```

Running:
```sh
./transform < data.txt
```

### Example Output
```
HELO World
lowercase: 13 -> 4
uppercase: 3 -> 5
spaces: 9 -> 1

TESTING 123
lowercase: 7 -> 0
uppercase: 0 -> 7
spaces: 5 -> 1
```
