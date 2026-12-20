# NumPy Program: Column-wise Sorting of a 2D Array

## 🎯 Aim
To write a **NumPy** program that sorts the elements in each column of a given 2D array in ascending order.

```python
import numpy as np

arr = np.array([[8, 3, 5],
                [2, 9, 1],
                [6, 4, 7]])

sorted_arr = np.sort(arr, axis=0)

print("Original array:")
print(arr)
print("Column-wise sorted array:")
print(sorted_arr)
```

Output:

```
Original array:
[[8 3 5]
 [2 9 1]
 [6 4 7]]
Column-wise sorted array:
[[2 3 1]
 [6 4 5]
 [8 9 7]]
```



Result: The program uses `np.sort()` with `axis=0` to sort each column of the 2D array in ascending order and prints both the original and sorted arrays.
