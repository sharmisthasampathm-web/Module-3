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
Add Code Here
def remove_nth_character(text, n):
    result = ""

    for i in range(len(text)):
        if i != n:
            result += text[i]

    return result


text = input("Enter a string: ")
n = int(input("Enter the index to remove (starting at 0): "))

if 0 <= n < len(text):
    print("Result:", remove_nth_character(text, n))
else:
    print("Index is out of range.")
## Output
<img width="496" height="102" alt="image" src="https://github.com/user-attachments/assets/3df9de5b-9624-4a00-81aa-a78418a07049" />

## Result
Hence from the above program we can understand that the string can be accepted or removed at a specified index.
