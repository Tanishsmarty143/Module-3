# Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program
```
x = ("n", 8, "a", 5, "t", 12)

has_n = "n" in x
has_8 = 8 in x

print("Contains 'n':", has_n)
print("Contains 8:", has_8)
```

## Output
```
Contains 'n': True
Contains 8: True
```

## Result
Thus, the Python program used the `in` membership operator to check whether `'n'` and `8` exist in the tuple `("n", 8, "a", 5, "t", 12)` and successfully printed `True` for both checks.
