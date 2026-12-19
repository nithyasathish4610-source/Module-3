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
# Module-3
# 🧹 Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program
def remove(a):
    n = int(input("Enter index: "))
    b = ""

    for i in range(len(a)):
        if i != n:
            b = b + a[i]

    return b

s = input("Enter a string: ")
print("Result:", remove(s))

## Output
<img width="1171" height="267" alt="image" src="https://github.com/user-attachments/assets/8b0315fa-cc7a-4e0c-a7e3-d146bd7e5f53" />

## Result
The Python program was executed successfully. It accepts a string and an index from the user, removes the character at the specified index using a for loop, and displays the modified string.
# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program

a = "google"
b = ""

for i in range(len(a) - 1, -1, -1):
    b = b + a[i]

if a == b:
    print("Palindrome")
else:
    print("Not a Palindrome")

## Output
<img width="1132" height="297" alt="image" src="https://github.com/user-attachments/assets/45fadc7c-3f2d-45da-b5b6-7ae26cf9717b" />

## Result
The Python program was executed successfully. The string "google" was reversed manually using a for loop and compared with the original string. Since both strings are not equal, the output is "Not a Palindrome".
# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program
a = "google"
b = ""

for i in range(len(a) - 1, -1, -1):
    b = b + a[i]

if a == b:
    print("Palindrome")
else:
    print("Not a Palindrome")

## Output
<img width="1131" height="277" alt="image" src="https://github.com/user-attachments/assets/92c8f405-9282-4fe4-a7fe-4362f277566b" />

## Result
The Python program was executed successfully. The string "google" was reversed using a for loop and checked for palindrome status. Since the original and reversed strings are not equal, the output is "Not a Palindrome".
