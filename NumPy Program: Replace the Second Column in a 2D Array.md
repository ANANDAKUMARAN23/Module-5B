# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program

import numpy as np

rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

if cols < 2:
    raise ValueError("Array must have at least 2 columns to replace the second column.")

elements = []
print("Enter elements row by row:")
for _ in range(rows):
    row = list(map(int, input().split()))
    if len(row) != cols:
        raise ValueError(f"Expected {cols} elements, got {len(row)}.")
    elements.append(row)

arr = np.array(elements)

print(f"Enter {rows} elements for the new second column:")
new_col = list(map(int, input().split()))
if len(new_col) != rows:
    raise ValueError(f"Expected {rows} elements, got {len(new_col)}.")

# Delete the second column (index 1) along axis=1
arr_deleted = np.delete(arr, 1, axis=1)

# Insert the new column at index 1 along axis=1
updated_arr = np.insert(arr_deleted, 1, new_col, axis=1)

print("\nOriginal 2D Array:")
print(arr)

print("\nUpdated 2D Array (after replacing column 1):")
print(updated_arr)

## Output
Enter number of rows: 3
Enter number of columns: 3
Enter elements row by row:
10 20 30
40 50 60
70 80 90
Enter 3 elements for the new second column:
200 500 800

Original 2D Array:
[[10 20 30]
 [40 50 60]
 [70 80 90]]

Updated 2D Array (after replacing column 1):
[[ 10 200  30]
 [ 40 500  60]
 [ 70 800  90]]
## Result
The NumPy program successfully reads a 2D array and a replacement column from the user, removes the second column (index 1) using np.delete(), and inserts the new column at index 1 using np.insert() without mutating the original array.
