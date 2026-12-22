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
```
import pandas as pd

# Create first DataFrame
student_data1 = {
    'Name': ['Anna', 'John', 'Peter'],
    'Age': [20, 21, 22],
    'Marks': [85, 90, 88]
}

df1 = pd.DataFrame(student_data1)

# Create second DataFrame
student_data2 = {
    'Name': ['James', 'David', 'Mary'],
    'Age': [23, 24, 20],
    'Marks': [92, 80, 95]
}

df2 = pd.DataFrame(student_data2)

# Join two DataFrames along rows
result = pd.concat([df1, df2], axis=0)

# Display the result
print("Combined DataFrame:")
print(result)

```

## Output

<img width="377" height="262" alt="image" src="https://github.com/user-attachments/assets/39842769-077f-4cbf-9085-19c5d293fd88" />


## Result

The program has been executed successfully
