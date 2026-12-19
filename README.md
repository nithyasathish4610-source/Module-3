# List Operations in Python: Sum of List Items

## 🎯 Aim
To write a Python program that calculates the **sum of all elements** in a list.

## 🧠 Algorithm
1. Define a list of numbers.
2. Use Python’s built-in `sum()` function to calculate the total.
3. Print the result.

## 🧾 Program

numbers = [10, 20, 30, 40, 50]

total = sum(numbers)

print("Sum of list items:", total)

## Output
<img width="1170" height="405" alt="image" src="https://github.com/user-attachments/assets/64d278c7-0c26-4f5b-804e-ef333239735c" />

## Result
The Python program was executed successfully. The built-in sum() function was used to calculate the sum of all elements in the list. The total sum obtained is 150.
# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
import re

items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']
l1 = []

for i in items:
    if not re.search("e", i):
        l1.append(i)

print(l1)
## Output
<img width="1186" height="202" alt="image" src="https://github.com/user-attachments/assets/71b20113-994e-4d01-914c-5e9f7a922199" />

## Result
The Python program was executed successfully using the re module. It filters the words that do not contain the letter 'e' using regular expressions and displays the filtered list.
