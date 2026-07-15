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

The program then takes the following steps to produce the required output:
1. Compute pairwise similarity scores between each word in the input list and each word of the dictionary, as an integer percentage between 0 and 100.
2. For each word in the input list, output a row in the resulting file that contains the initial word, the similarity scores with each word in the dictionary, and a recommendation of the most similar word (if the similarity score is > 75, or **N/F** otherwise).
3. After completion, the program will output in the console the name of the file containing the results.
4. The program will exit completely after generating the result file.

This operating mode simulates how word suggestions for auto-correction works. For example, in other programs (such as *MS Word*), when the user makes a mistake in the spelling of a word, the program is then able to auto-correct the word to the nearest word in the dictionary, based on the distance between the words.

An example of the console screen in this mode is presented in Listing 3.2.

**Listing 3.2: Statistics Mode Example**
```
D:/>proj.exe
D:/>Choose operating mode:
intr [Interactive]
stat [Statistical]
tri [Triangle Inequation]
D:/>stat
D:/>Input two file names (words to check, dictinary) in order, separated by space
D:/>w2c.txt dict.txt
D:/>The similarity matrix is saved in result.csv
Exiting...
D:/>
```

The format of the resulting file is presented in below. Note that all the values in the file are comma separated. The column names represent the words in the dictinary. The first column contains words from the input list, followed by the similarity scores with each word in the dictionary, and lastly, the best match within the dictionary.

**Listing 3.3: result.csv content**
```
Input Word,apple,banana,orange,cherry,grape,Best Match
apples,83,0,0,0,17,apple
banan,0,83,33,0,0,banana
orangee,29,29,86,0,43,orange
cherri,0,0,0,83,0,cherry
grapes,17,0,33,0,83,grape
kiwis,0,0,0,0,0,N/F
berrie,17,17,17,33,33,N/F
```

The following assumptions hold true for the statistical mode:
1. The user input will always be correct.
2. Words in the input files will contain **only** lowercase letter of the English alphabet (a-z).
3. Words in the input files are each written on a separate line.
4. All user input words have, at most, 64 characters.

### 3.1 Triangle Inequality Mode

The user may select the triangle inequality mode within the console by typing the word `tri`. When selecting this mode, the user should be prompted to input three strings, separated by new lines.

Additionally, in this mode, the program should execute ina loop, always prompting the user to input three new strings after the result of the previous computation is displayed. The user may choose to exit the triangle inequality mode by pressing the **Q** key from the keyboard, followed by **ENTER**. In this case, the program will exit completely.

An example of the console screen in this mode is presented in Listing 3.4.

**Listing 3.4: Triangle Inequality Mode Example**
```
D:/>proj.exe
D:/>Choose operating mode:
intr [Interactive]
stat [Statistical]
tri [Triangle Inequation]
D:/>tri
D:/>Input three words separated by ENTER or input Q to exit
D:/>test
text
temp
D:/>Pairwise Levensthein distances
lev(test, text) = 1
lev(text, temp) = 2
lev(test, temp) = 2
Triangle inequalities
lev(test, text) < lev(test, temp) + lev(text, temp) : 1 < 4 - TRUE
lev(test, temp) < lev(test, text) + lev(temp, text) : 2 < 3 - TRUE
lev(text, temp) < lev(text, test) + lev(text, temp) : 2 < 3 - TRUE
D:/>Input three words separated by ENTER or input Q to exit
D:/>q
D:/>Exiting...
D:/>
```

For this operating mode, the program should compute the pairwise Levensthein distance and test all three combinations to check if the triangle inequality holds true, printing TRUE, or FALSE otherwise.

The following assumptions hold true for the triangle inequality mode:
1. The user input will always be correct.
2. Words in the input files wil contain **only** lowercase letters of the English alphabet (a-z).
3. The user will not input Q as a stand-alone word. The user will only input the letter Q when wishing to exit the program.
4. All user input words have, at most, 64 characters. 
