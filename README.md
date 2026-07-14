# Levensthein Distance

## 1 Problem Statement

The purpose of this project is to write a program that computes the Levensthein Distance (also known as Edit distance) between two strings.

## 2 Algorithm Description

The Levensthein distance between two words is the minimum number of signle-character edits (insertions, deletions or substitutions) required to change one word into the other.

More details about the Levenshtein distance can be found at https://en.wikipedia.org/wiki/Levensthein_distance#Definition.

## 3 Operating Modes

- Interactive mode - the user is prompted to input two strings separated by newline and the program returns the Levensthein distance between these two strings. The program stays in this loop until the user presses the Q (quit) key from the keyboard.
- Statistics mode - the user inputs the name of two text files and their extensions: a list of words to be checked (W2C - words to check) and a list of words belonging to a dictionary (DICT). The program returns the name of the file in which the statistics of how close each word in the W2C list is to each word in the DICT list.
- Triangle inequality mode - the user inputs three strings (e.g., str1, str2, str3) and the program computes the pairwise Levensthein distance (lev(str1, str2), lev(str2, str3), lev(str1, str3)) in order to show the **Triangle Inequality**, which states that the distance between two strings, which states that the distance between two strings (e.g., lev(str1, str2)) is always less that or equal to the sum of the distances of those two strings to a third string (e.g., lev(str1, str3) + lev(str2, str3)).

Each of these operating modes will be described in detail in the following subsections. The implemented stand-alone procedure, **lev**, takes two parameters: the address of `str1`, and the address of `str2` and returns the Levensthein distance between the two strings in the `DL` register.

### 3.1 Interactive mode

The user may select the interactive mode within the console by typing the word `intr`. When selecting this mode, the user should then be prompted to input two strings, separated by a new line. The program will then display the Levensthein distance between the two strings

Additionally, in this mode, the program should execute in a loop, always prompting the user to input two new strings after the result of the previous computation is displayed. The user may choose to exit the interactive mode by pressing the **Q** (quit) key from the keyboard, followed by **ENTER**. In this case, the program will exit completely.

An example of the console screen in this mode is presented in Listing 3.1.

**Listing 3.1: Interactive Mode Example**

```
D:/>proj.exe
D:/>Choose operating mode:
intr [Interactive]
stat [Statistical]
tri [Triangle Inequation]
D:/>intr
D:/>Input two words separated by ENTER or input Q to exit
D:/>test
text
D:/>The Levensthein distance is: 1
D:/>Input two words separated by ENTER or input Q to exit
D:/>KiTTen
siTtINg
D:/>The Levensthein distance is: 3
D:/>Input two words separated by ENTER or input Q to exit
D:/>q
D:/>Exiting...
D:/>
```

The following assumptions hold true for the interactive mode:
  1. The user input will always be true.
  2. Words that the user inputs will contain **only** lowercase or uppercase letters of the English alphabet (a-z or A-Z).
  3. The user will not input Q as a stand-alone word. The user will only input the letter Q when wishing to exit the program.
  4. All user input words have, at most, 64 characters.

### 3.2 Statistics mode
The user may select the statistics mode within the console by typing the word `stat`. When selecting this mode, the user should then be prompted to input two strings, representing filenames and their extensions, separated by space. The first filename points to the file containing the words to be checked against the dictionary in the file pointed to by the second file name.

The program
