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
```
import numpy as np

# Get input from the user
rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

# Create a 2D array
arr = np.array([
    list(map(int, input().split()))
    for i in range(rows)
])

# Get the new column
new_col = np.array(list(map(int, input("Enter new column elements: ").split())))

# Delete the second column
arr = np.delete(arr, 1, axis=1)

# Insert the new column at the second position
arr = np.insert(arr, 1, new_col, axis=1)

# Display the result
print("Array after replacing second column:")
print(arr)
```
## Output

<img width="590" height="322" alt="image" src="https://github.com/user-attachments/assets/9a9d62b6-b048-436e-91d3-8e6b4b817d4b" />


## Result

The program has been executed successfully
