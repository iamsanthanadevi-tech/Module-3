# Strings – Palindrome Check in Python (Without Built-in Functions)

## Aim
To write a Python program to check whether the string "google" is a palindrome or not.

## Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string using slicing `[::-1]`.
3. Compare the original string with the reversed string.
4. If both are equal, print palindrome.
5. Otherwise, print not a palindrome.

## Program
```python
s = "google"
rev = s[::-1]

if s == rev:
    print("Palindrome")
else:
    print("Not a palindrome")
```

## Output
```text
Not a palindrome
```

## Result
Thus, the Python program to check whether the string "google" is a palindrome or not was executed successfully.
