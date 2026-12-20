# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

## 🧠 Algorithm

1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Accept a 2D NumPy array from the user.
3. **Sort Column-wise**: Use the `np.sort()` function with `axis=0` to sort each column in ascending order.
4. **Store Result**: Store the sorted result in a new array.
5. **Display Output**: Print the original array and the column-wise sorted array.

## 🧾 Program
import numpy as np

rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

elements = []
print("Enter elements row by row:")
for _ in range(rows):
    row = list(map(int, input().split()))
    if len(row) != cols:
        raise ValueError(f"Expected {cols} elements, got {len(row)}.")
    elements.append(row)

arr = np.array(elements)
sorted_arr = np.sort(arr, axis=0)

print("\nOriginal 2D Array:")
print(arr)

print("\nColumn-wise Sorted 2D Array (ascending):")
print(sorted_arr)

## Output
Enter number of rows: 3
Enter number of columns: 3
Enter elements row by row:
34 12 89
5 67 23
19 4 50

Original 2D Array:
[[34 12 89]
 [ 5 67 23]
 [19  4 50]]

Column-wise Sorted 2D Array (ascending):
[[ 5  4 23]
 [19 12 50]
 [34 67 89]]
## Result
The NumPy program successfully accepts a 2D array from the user and sorts its elements in ascending order along each column (axis=0) using np.sort(), storing the result in a new array without modifying the original input.
