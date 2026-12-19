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
