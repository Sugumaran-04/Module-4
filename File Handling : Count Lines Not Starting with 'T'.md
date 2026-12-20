# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
import io
file_content = (
    "The sun was setting.\n"
    "A cool breeze blew.\n"
    "They walked home.\n"
    "it was a quiet evening.\n"
    "Time passed slowly.\n"
    "Nobody spoke.\n")
count = 0
for line in io.StringIO(file_content):
    if not line.startswith("T"):
        count += 1
print("Number of lines not starting with 'T':", count)
## Output
<img width="497" height="218" alt="image" src="https://github.com/user-attachments/assets/be3aba34-b2a0-4ebe-924c-059ff654330b" />

## Result
The program was sucessfully executed
