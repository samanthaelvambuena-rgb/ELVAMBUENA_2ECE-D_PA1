# ELVAMBUENA_2ECE-D_PA1
**Made by: Samantha B. Elvambuena | 2ECE-D**

This contains the Programming Assignment 1 for our course "Advance Computer Programming" this A.Y. 2026-2027.
This project covers three phyton problems relevant to the Module 1 - Base Computing with Phyton

## Objectives of the Experiment
> At the end of this laboratory activity, the student should be able to:
>1. use basic Python functions, operators, and string operations;
>2. manipulate strings using indexing, slicing, and built-in string methods;
>3. apply sequence unpacking to manipulate the elements of a list; and
>4. construct simple Python functions that return a specified result.

## A. WORD ROTATION PROBLEM
>Create a function named **rotate_word** that accepts a non-empty string. Move the **first character** of the string to the end while keeping all remaining characters in their original order. Preserve the capitalization of every character.

Example: `rotate_word("logic")` -> "ogicl"

The following functions were used in this problem:

Firstly, the function **rotate_word** is defined to accept a string:
```python
def rotate_word(text):
```
Then, use a string slicing function which indicates that the index 1 through the end will be extracted as the ":" means no specific characters but until the end of the string as adding a number after **:** indicates where the slicing will stop. This is to ensure that the string would remain in order.
```python
text[1:]
```
Next, use a function that declares the first component of the string which utilizes indexing.
```python
text[0]
```
Lastly, the operator **+** is used to combine the **text[1:]** then **text[0]** to perform the task of putting the first component at the last order. And **return** is used to give back the result produced by the function.
```python
return text[1:] + text[0]
``` 
These functions were combined in order to perform:
```python
def rotate_word(text):
  return text[1:] + text[0]
```
Sample Output:
```python
rotate_word(python)
'ythonp'
```

## B. USERNAME BUILDER PROBLEM
>Create a function named **make_username()** that accept two strings: **first_name** and **last_name**.
The function must:
>1. convert all letters to lowercase;
>2. remove all spaces from the first name;
>3. remove all spaces from the last name; and
>4. join the processed first and last names using one period (.).

Example: `make_username("Ada", "Lovelace")` -> "ada.lovelace"

The following functions were used in this problem:

Firstly, the function **make_username** is defined to accept two strings:
```python
def make_username(first_name, last_name):
```
Then, a function is used to convert all letters from the word that will be given inside the parenthesis() into **lowercase**.
```python
.lower()
```
Next, a built-in function is used to **remove all spaces** from the given first and last names.
```python
.replace(" ", "")
```
Lastly, the operator **+** is used to combine the **first** and **last name** by adding a **dot** between them. And **return** is used to give back the result produced by the function.
```python
return first_name+"."+last_name
``` 

These functions were combined in order to perform:
```python
def make_username(first_name, last_name):
  first_name=first_name.lower().replace(" ","")
  last_name=last_name.lower().replace(" ","")
  return first_name+"."+last_name
```
Sample Output
```python
make_username("Ada", "Lovelace")
'ada.lovelace'
```

## C. BOOKEND SWAP PROBLEM
>Create a function named **swap_bookends()** that accepts a list containing at least two elements. Unpack the list into three variables:
>- first – the first element;
>- middle – a list containing everything between the first and last elements; and
>- last – the last element.

>Using these variables, return a new list in which the first and last elements have exchanged positions.
>The elements in middle must remain in their original order. Do not modify the input list.

Example: `swap_bookends([1, 2, 3, 4, 5, 6,])` -> "[6, 2, 3, 4, 5, 1]"

The following functions were used in this problem:

Firstly, the function **swap_bookends** is defined to accept a list through the items parameter:
```python
def swap_bookends(items):
```
Then, the function **first** is used to extract the first element, the middle elements using ***middle** as the asterisk collects the middle elements into a single sublist, and the last element using **last**, utilizing extended sequence unpacking.
```python
first, *middle, last = items
```
Finally, the function **last,** ***middle,** **first** is used to combine and construct the new list with the swapped first and last elements. And **return** is used to give back the result produced by the function.
```python
return [last, *middle, first]
``` 

These functions were combined in order to perform:
```python
def swap_bookends(items):
  first, *middle, last = items
  return [last, *middle, first]
```
Sample Output
```python
swap_bookends(["red", "green", "blue"])
['blue', 'green', 'red']
```

Thank you for reading!

To see the main phyton program, click this [link](https://github.com/samanthaelvambuena-rgb/ELVAMBUENA_2ECE-D_PA1/blob/main/PA1_ELVAMBUENA.ipynb) and download.

### HISTORY
September 1, 2026 - Final touches made the final improvements and corrections to the code and README.

August 26, 2026 - README structure Created the overall structure and organization of the README.

August 25, 2026 - Initial commit Created the initial code and implemented the main functionality of the project.
