# Exception Handling in Python: Avoiding Index Errors
# NAME: SIVA SAKTHI A 
# REG NO:212224223005

## 🎯 Aim
To write a Python program that handles an **IndexError** when trying to access an element beyond the available range of a list.

## 🧠 Algorithm
1. Define a list `list1` with some integer elements.
2. Use a **try-except** block:
   - In the `try` block, attempt to access an index that is out of range (e.g., `list1[5]`).
   - In the `except` block, catch the error and print a custom message `"You're out of list range"`.
3. Print the result based on whether the index access succeeds or fails.

## 🧾 Program
~~~
list1 = [10, 20, 30, 40, 50]

try:
    print(list1[5])
except IndexError:
    print("You're out of list range")
~~~
## Output
<img width="296" height="51" alt="image" src="https://github.com/user-attachments/assets/ec809e88-e1d5-4a27-8abf-7375546dbd66" />

## Result
Thus, the Python program was executed successfully by handling the IndexError exception using a try-except block.
