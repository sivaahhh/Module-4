# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

# NAME: SIVA SAKTHI A
# REG NO:212224223005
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
~~~
d = {'b': 20, 'a': 40, 'c': 10}

sort_keys = dict(sorted(d.items()))

sort_values = dict(sorted(d.items(), key=lambda item: item[1]))

print("Original Dictionary:", d)
print("Sorted by Keys:", sort_keys)
print("Sorted by Values:", sort_values)
~~~
## Sample Output
<img width="455" height="79" alt="image" src="https://github.com/user-attachments/assets/cd568211-f2f8-49b2-b50b-e665098fccfa" />

## Result
Thus, the Python program was executed successfully to sort a dictionary alphabetically by keys and in ascending order by values.
