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
```
import numpy as np

# Define two arrays
x = np.array([10, 20, 30, 40, 50])
y = np.array([15, 20, 25, 35, 60])

# Find indices where x >= y
indices = np.where(x >= y)

# Print the indices
print("Indices where x >= y:")
print(indices)
```

## Output

<img width="366" height="96" alt="image" src="https://github.com/user-attachments/assets/c11312d0-3480-42a3-a10a-7ed0fe4f6d4b" />


## Result

The program has been executed successfully
