## 01. Selection Sort

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/selection-sort/1)

### Problem Description

**Task:** Given an array arr[], use selection sort to sort arr[] in increasing order.Examples :Input: arr[] = [4, 1, 3, 9, 7]

#### Examples

##### Example 1

- **Output:**
```text
[14, 20, 30, 31, 38]
```
- **Explanation:** Maintain sorted (in bold) and unsorted subarrays. Select 1. Array becomes 1 4 3 9 7. Select 3. Array becomes 1 3 4 9 7. Select 4. Array becomes 1 3 4 9 7. Select 7. Array becomes 1 3 4 7 9. Select 9. Array becomes 1 3 4 7 9.Input: arr[] = [10, 9, 8, 7, 6, 5, 4, 3, 2, 1]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-07-31 16:11:00
- **Status:** Correct
- **Marks:** 0

```python
class Solution: 
    def selectionSort(self, arr):
        # code here
        def sort(num):
            n=len(num)
            for i in range(0,n):
                index=i
                for j in range(i+1,n):
                    if num[j]<num[index]:
                        index=j
                num[i],num[index]=num[index],num[i]
            return num
        return sort(arr)
```

#### Solution 2 (Python)

- **Submitted:** 2026-07-25 22:36:11
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def select(self, arr, i):
        n = len(arr)
        for i in range(0, n):
            min_index = i
            for j in range(i + 1, n):
                if arr[j] < arr[min_index]:
                    min_index = j
            arr[i], arr[min_index] = arr[min_index], arr[i]

    def selectionSort(self, arr):
        self.select(arr, 0)
```

*Generated on: 12/31/2026, 12:42:18 AM*