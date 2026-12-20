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
Add code here
```

f = open("story.txt", "w")
f.write("The sun rose early.\na bird sang.\nTom walked to the river.\nIt was a quiet day.\n")
f.close()


f = open("story.txt", "r")
count = 0
line = f.readline()

while line != "":
    if line[0] != 'T':
        count += 1
    line = f.readline()

f.close()
print(count
```
## Output
<img width="1198" height="700" alt="image" src="https://github.com/user-attachments/assets/50056dc6-4668-472c-b39d-4e8c5eca05a8" />

## Result
The code is Successfully executed!!
