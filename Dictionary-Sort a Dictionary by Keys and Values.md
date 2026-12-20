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
Add Code here
```
d = {'banana': 3, 'apple': 5, 'cherry': 1, 'date': 4}


sorted_by_keys = dict(sorted(d.items()))


sorted_by_values = dict(sorted(d.items(), key=lambda item: item[1]))

print("Original:", d)
print("Sorted by keys:", sorted_by_keys)
print("Sorted by values:", sorted_by_values)
```
## Sample Output
<img width="1087" height="662" alt="image" src="https://github.com/user-attachments/assets/3c6f9121-25db-42e5-a022-550bf36715a3" />

## Result
The code is executed Successfully!!
