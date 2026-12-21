# Module-3
# Strings – Remove Nth Index Character from a String

## Aim
To write a Python program that accepts a string and removes the character at a specified index.

## Algorithm
1. Define a function named `remove`.
2. Read a string and index `n` from the user.
3. Initialize an empty string `a`.
4. Use a `for` loop to check each character.
5. If the index is not equal to `n`, add the character to `a`.
6. Return the modified string.
7. Print the final result.

## Program
```python
def remove(s):
    n = int(input("Enter index to remove: "))
    a = ""

    for i in range(len(s)):
        if i != n:
            a = a + s[i]

    return a

s = input("Enter a string: ")
print("Result:", remove(s))
```

## Output
```text
Enter a string: Python
Enter index to remove: 2
Result: Pyhon
```

## Result
Thus, the Python program to remove a character at a specified index from a string was executed successfully.
