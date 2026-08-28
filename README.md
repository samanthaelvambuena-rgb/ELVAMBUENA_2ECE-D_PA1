# ELVAMBUENA_2ECE-D_PA1
**Made by: Samantha B. Elvambuena | 2ECE-D**

This contains the Programming Assignment 1 for our course "Advance Computer Programming" this A.Y. 2026-2027.
This project covers three phyton problems relevant to the Module 1 - Base Computing with Phyton

## A. WORD ROTATION PROBLEM
Create a function named **rotate_word** that accepts a non-empty string. Move the **first character** of the string to the end while keeping all remaining characters in their original order. Preserve the capitalization of every character.

Example: `rotate_word("logic")` -> "ogicl"

The following functions were used in this problem:
- `text[1:]` - this is a string slicing function which indicates that the index 1 through the end will be extracted as the ":" means no specific characters but until the end of the string. This is to ensure that the string would remain in order.
- `text[0]` - this function declares the first component of the string.
- `+` - this operator is used to combine the **text[1:]** then **text[0]** to perform the task of putting the first component at the last order.

These functions were combined in order to perform:
```python
def rotate_word(text):
  return text[1:] + text[0]

rotate_word(" ")
```

## B. USERNAME BUILDER PROBLEM
Create a function named **make_username()** that accept two strings: **first_name** and **last_name**.
The function must:
1. convert all letters to lowercase;
2. remove all spaces from the first name;
3. remove all spaces from the last name; and
4. join the processed first and last names using one period (.).

Example: `make_username("Ada", "Lovelace")` -> "ada.lovelace"

The following functions were used in this problem:
- `.lower()` - this function is used to convert all letters from the word that will be given inside the parenthesis() into **lowercase**.
- `.replace(" ", "")` - this built-in function is used to **remove all spaces** from the given first and last names.
- `+"."+` - this operator is used to combine the **first** and **last name** by adding a dot between them.

These functions were combined in order to perform:
```python
def make_username(first_name, last_name):
  first_name=first_name.lower().replace(" ","")
  last_name=last_name.lower().replace(" ","")
  return first_name+"."+last_name

make_username(" ", " ")
```

## C. BOOKEND SWAP PROBLEM
Create a function named **swap_bookends()** that accepts a list containing at least two elements. Unpack the list into three variables:

- first – the first element;
- middle – a list containing everything between the first and last elements; and
- last – the last element.

Using these variables, return a new list in which the first and last elements have exchanged positions.
The elements in middle must remain in their original order. Do not modify the input list.

Example: `swap_bookends([1, 2, 3, 4, 5, 6,])` -> "[6, 2, 3, 4, 5, 1]"

The following functions were used in this problem:
- `first, *middle, last = items` - this function is used to extract the first element, the middle elements as the asterisk collects the middle elements into a single sublist, and the last element from the list.
- `last, *middle, first` - this function is used to combine and construct the new list with the swapped first and last elements.

These functions were combined in order to perform:
```python
def swap_bookends(items):
  first, *middle, last = items
  return [last, *middle, first]

swap_bookends([" "])
```

Thank you for reading!

To see the main phyton program, click this [link](https://github.com/samanthaelvambuena-rgb/ELVAMBUENA_2ECE-D_PA1/blob/main/PA1_ELVAMBUENA.ipynb) and download.

### HISTORY
August 28, 2026 - Final touches made the final improvements and corrections to the code and README.

August 26, 2026 - README structure Created the overall structure and organization of the README.

August 25, 2026 - Initial commit Created the initial code and implemented the main functionality of the project.
