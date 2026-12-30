## 01. Bubble Sort

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/bubble-sort/1)

### Problem Description

**Task:** Given an array arr[], sort the array using bubble sort algorithm.Examples :Input: arr[] = [4, 1, 3, 9, 7]

#### Examples

##### Example 1

- **Output:**
```text
[1, 2, 3, 4, 5]Explanation: An array that is already sorted should remain unchanged after applying bubble sort.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-07-31 18:26:00
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def bubbleSort(self,arr):
        # code here
        def f(num):
            n=len(num)
            swapped=False
            for i in range(0,n-1):
                if num[i]>num[i+1]:
                    num[i],num[i+1]=num[i+1],num[i]
                    swapped=True
            if not swapped:
                return
            return f(num)
        f(arr)
```

*Generated on: 12/31/2026, 12:35:16 AM*