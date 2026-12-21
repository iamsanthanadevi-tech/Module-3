# Regex in Python: Filter Words Without the Letter 'e'

## Aim
To write a Python program that filters out all elements from a list that do not contain the letter 'e', using regular expressions.

## Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1`.
3. Define a list of words.
4. Check each word using `re.search()`.
5. If the letter 'e' is not found, append the word to `l1`.
6. Print the filtered list.

## Program
```python
import re

l1 = []
items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']

for i in items:
    if not re.search(r"e", i):
        l1.append(i)

print("Filtered list:", l1)
```

## Output
```text
Filtered list: ['goal', 'sit']
```

## Result
Thus, the Python program to filter words that do not contain the letter 'e' using regular expressions was executed successfully.
