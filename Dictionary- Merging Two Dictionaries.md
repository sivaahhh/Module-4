## Dictionary Operations in Python: Merging Two Dictionaries
# NAME: SIVA SAKTHI A 
# REG NO:212224223005

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program

~~~
dict1 = {'a': 10, 'b': 20}
dict2 = {'c': 30, 'd': 40}

def merge():
    result = {**dict1, **dict2}
    print(result)

merge()
~~~
## Output
<img width="416" height="62" alt="image" src="https://github.com/user-attachments/assets/a1368a54-05c2-4823-b84f-7a0a6764db90" />

## Result
Thus, the Python program was executed successfully to merge two dictionaries using the ** unpacking operator.
