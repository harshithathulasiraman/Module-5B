# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

```python
import numpy as np

x = np.array([5, 2, 8, 4, 7])
y = np.array([3, 2, 9, 1, 7])

indices = np.where(x >= y)

print(indices)
```

Output:

```
(array([0, 1, 3, 4]),)
```

Result: The program uses `np.where()` with the condition `x >= y` to find the indices where elements of `x` are greater than or equal to the corresponding elements of `y`, and prints them.
