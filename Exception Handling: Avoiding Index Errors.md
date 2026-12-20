# Exception Handling in Python: Avoiding Index Errors

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
numbers = [10, 20, 30]
try:
    print(numbers[5])
except IndexError:
    print("Error: index is out of range")

## Output
<img width="377" height="307" alt="image" src="https://github.com/user-attachments/assets/df9aca8d-d50a-43d2-871a-cabfa64f35bc" />

## Result
The result was sucssfully executed
