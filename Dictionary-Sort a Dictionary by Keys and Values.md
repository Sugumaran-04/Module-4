# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
data = {'banana': 'yellow', 'apple': 'red', 'cherry': 'dark red', 'date': 'brown'}
sorted_by_key = dict(sorted(data.items()))
print(sorted_by_key)


## Sample Output
<img width="840" height="237" alt="image" src="https://github.com/user-attachments/assets/b4d0aa89-1e30-4015-a5b3-4654f6629960" />

## Result
The result was sucessfully executed
