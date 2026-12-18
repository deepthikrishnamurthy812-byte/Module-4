## Dictionary Operations in Python: Merging Two Dictionaries

## 🎯 Aim
To write a Python program that merges **two dictionaries** and combines their key-value pairs.

## 🧠 Algorithm
1. Define two dictionaries `dict1` and `dict2` with some key-value pairs.
2. Define a function `merge()` that merges the two dictionaries using the `**` unpacking operator.
   - The merged result will combine keys from both dictionaries. If a key exists in both, the value from `dict2` will overwrite that from `dict1`.
3. Call the `merge()` function and print the merged dictionary.

## 🧾 Program

dict1 = {'a': 1, 'b': 2, 'c': 3}
dict2 = {'d': 4, 'e': 5, 'f': 6}

def merge():
    dict3 = {**dict1, **dict2}
    print(dict3)

merge()


## Output
<img width="572" height="89" alt="image" src="https://github.com/user-attachments/assets/7a54dda0-158c-4bf5-8f62-65c359c1ec9d" />

## Result
Thus, To write a Python program that merges two dictionaries and combines their key-value pairs is done.
