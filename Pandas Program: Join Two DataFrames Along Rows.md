# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program

import pandas as pd

student_data1 = pd.DataFrame({
    "student_id": ["S1", "S2", "S3", "S4", "S5"],
    "name": ["Danniella Fenton", "Ryder Storey", "Bryce Jensen", "Ed Steele", "Kaitlyn Park"],
    "marks": [200, 210, 190, 222, 199],
})

student_data2 = pd.DataFrame({
    "student_id": ["S4", "S5", "S6", "S7", "S8"],
    "name": ["Scarlette Fisher", "Carla Williamson", "Dante Morse", "Kaiser William", "Madeeha Preston"],
    "marks": [201, 200, 198, 219, 201],
})

combined_students = pd.concat([student_data1, student_data2], axis=0, ignore_index=True)

print("First DataFrame:")
print(student_data1)

print("\nSecond DataFrame:")
print(student_data2)

print("\nCombined DataFrame (along rows):")
print(combined_students)

## Output
First DataFrame:
  student_id              name  marks
0         S1  Danniella Fenton    200
1         S2      Ryder Storey    210
2         S3      Bryce Jensen    190
3         S4         Ed Steele    222
4         S5      Kaitlyn Park    199

Second DataFrame:
  student_id             name  marks
0         S4  Scarlette Fisher    201
1         S5  Carla Williamson    200
2         S6       Dante Morse    198
3         S7    Kaiser William    219
4         S8   Madeeha Preston    201

Combined DataFrame (along rows):
  student_id              name  marks
0         S1  Danniella Fenton    200
1         S2      Ryder Storey    210
2         S3      Bryce Jensen    190
3         S4         Ed Steele    222
4         S5      Kaitlyn Park    199
5         S4  Scarlette Fisher    201
6         S5  Carla Williamson    200
7         S6       Dante Morse    198
8         S7    Kaiser William    219
9         S8   Madeeha Preston    201
## Result
The Pandas program successfully joins student_data1 and student_data2 along rows (axis=0) using pd.concat(), assigning all 10 records to combined_students with a clean sequential index (ignore_index=True).
