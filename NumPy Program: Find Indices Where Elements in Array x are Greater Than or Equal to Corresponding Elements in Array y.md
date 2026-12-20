# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program
import numpy as np

# Define two NumPy arrays of the same shape
x = np.array([10, 25, 30, 5, 40])
y = np.array([15, 25, 20, 10, 40])

# Boolean arrays for greater-than and equal-to comparisons
greater_than = x > y
equal_to = x == y
condition = greater_than | equal_to  # equivalent to x >= y

# Find indices where x >= y holds true
indices = np.where(condition)[0]

print("Array x:", x)
print("Array y:", y)
print("x > y:", greater_than)
print("x == y:", equal_to)
print("Indices where x >= y:", indices)
print("Matching elements of x:", x[indices])


## Output
Array x: [10 25 30  5 40]
Array y: [15 25 20 10 40]
x > y: [False False  True False  True]
x == y: [False  True False False  True]
Indices where x >= y: [1 2 4]
Matching elements of x: [25 30 40]
## Result
The NumPy program successfully compares two equal-shaped arrays x and y using boolean conditions (x > y and x == y) and retrieves the indices [1 2 4] where x >= y is satisfied using np.where().
