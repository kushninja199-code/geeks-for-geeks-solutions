## 01. Reverse Subarray

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/reverse-sub-array5620/1)

### Problem Description

**Task:** Given an array arr, you need to reverse a subarray of that array. The range of this subarray is given by indices l and r (1-based indexing).Examples:Input: arr[] = [1, 2, 3, 4, 5, 6, 7], l = 2, r = 4

#### Examples

##### Example 1

- **Output:**
```text
[4, 7, 6, 1]
```
- **Explanation:** After reversing the elements in range 1 to 4 (1, 6, 7, 4), modified array is 4, 7, 6, 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-07-31 15:16:31
- **Status:** Correct
- **Marks:** 1

```python
class Solution:
    def reverseSubArray(self, arr, l, r):
        def f(l, r):
            if l >= r:
                return arr
            arr[l], arr[r] = arr[r], arr[l]
            return f(l + 1, r - 1)
        return f(l-1, r-1)
```

*Generated on: 12/31/2026, 12:36:39 AM*