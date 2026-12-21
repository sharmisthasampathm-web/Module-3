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
Add code here
import re

items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']
filtered = []

for word in items:
    if re.search(r'e', word) is None:
        filtered.append(word)

print(filtered)
## Output
<img width="162" height="50" alt="image" src="https://github.com/user-attachments/assets/15cecd00-bf29-451e-bbb1-967e811b3da3" />

## Result
Hence above program we can understand that filters out and returns all elements from a list.
