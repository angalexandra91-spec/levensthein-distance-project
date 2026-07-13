Levensthein Distance

1 Problem Statement

The purpose of this project is to write a program that computes the Levensthein Distance (also known as Edit distance) between two strings.

2 Algorithm Description

The Levensthein distance between two words is the minimum number of signle-character edits (insertions, deletions or substitutions) required to change one word into the other.

More details about the Levenshtein distance can be found at https://en.wikipedia.org/wiki/Levensthein_distance#Definition.

3.1 Operating Modes

- Interactive mode - the user is prompted to input two strings separated by newline and the program returns the Levensthein distance between these two strings. The program stays in this loop until the user presses the Q (quit) key from the keyboard.
- Statistics mode - the user inputs the name of two text files and their extensions: a list of words to be checked (W2C - words to check) and a list of words belonging to a dictionary (DICT). The program returns the name of the file in which the statistics of how close each word in the W2C list is to each word in the DICT list.
- Triangle inequality mode - 
