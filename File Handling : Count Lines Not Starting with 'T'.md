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
from pathlib import Path

# Put story.txt in the same folder as this script
file_path = Path(__file__).resolve().parent / "story.txt"

# Create a sample file only if story.txt does not already exist

```
if not file_path.exists():
    sample_text = (
        "Today is a bright day.\n"
        "Birds were singing.\n"
        "The children played outside.\n"
        "We walked to the park.\n"
        "A quiet evening followed.\n"
    )
    file_path.write_text(sample_text, encoding="utf-8")
    print("story.txt was not found, so a sample file was created.")

count = 0
with open(file_path, "r", encoding="utf-8") as file:
    for line in file:
        if not line.startswith("T"):
            count += 1

print("Number of lines not starting with 'T':", count)
```
## Output

<img width="1722" height="50" alt="image" src="https://github.com/user-attachments/assets/b8c38170-d281-40f3-bc9a-c9a383b2e3ea" />

## Result
The given code is executed
