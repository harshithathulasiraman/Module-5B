# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

```python
import numpy as np

arr = np.array([[1, 2, 3],
                [4, 5, 6],
                [7, 8, 9]])

new_col = np.array([10, 20, 30])

arr = np.delete(arr, 1, axis=1)
arr = np.insert(arr, 1, new_col, axis=1)

print(arr)
```

Output:

```
[[ 1 10  3]
 [ 4 20  6]
 [ 7 30  9]]
```

Result: The program deletes the second column using `np.delete()` and inserts a new column at the same position using `np.insert()`, producing the updated array.
