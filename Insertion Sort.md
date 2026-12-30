## 01. Insertion Sort

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/insertion-sort/1)

### Problem Description

**Task:** Given an array arr[] of positive integers, the task is to sort the array in-place using Insertion Sort. Examples:Input: arr[] = [4, 1, 3, 9, 7]

#### Examples

##### Example 1

- **Output:**
```text
[1, 4, 9]Explanation: The sorted array will be [1, 4, 9].
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-08-01 16:01:47
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def insertionSort(self, arr):
        # code here
        def f(num):
            swapped = False
            for i in range(0, len(num) - 1):
                if num[i] > num[i + 1]:
                    key = num[i + 1]
                    insertion_idx = i + 1
                    for j in range(i, -1, -1):
                        if num[j] > key:
                            num[j + 1] = num[j]
                            insertion_idx = j
                        else:
                            break
                    num[insertion_idx] = key
                    swapped = True
            if swapped:
                return f(num)
            return num
        f(arr)
        return arr
```

*Generated on: 12/31/2026, 12:33:39 AM*