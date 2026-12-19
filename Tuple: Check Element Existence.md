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
