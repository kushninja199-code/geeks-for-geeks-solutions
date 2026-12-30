## 01. Merge Sort

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/merge-sort/1)

### Problem Description

**Task:** Given an array arr[], its starting position l and its ending position r. Sort the array using the merge sort algorithm.Examples:Input: arr[] = [4, 1, 3, 9, 7]

#### Examples

##### Example 1

- **Output:**
```text
[1, 3, 4, 7, 9]Explanation: We get the sorted array after using merge sort
```

##### Example 2

- **Input:**
```text
arr[] = [10, 9, 8, 7, 6, 5, 4, 3, 2, 1]
```
- **Output:**
```text
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]Explanation: We get the sorted array after using merge sort
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-08-01 17:22:24
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def mergeSort(self, arr, l, r):
        # Helper function to merge two sorted arrays
        def merge_array(left, right):
            result = []
            i, j = 0, 0
            n, m = len(left), len(right)
            
            while i < n and j < m:
                if left[i] <= right[j]:
                    result.append(left[i])
                    i += 1
                else:
                    result.append(right[j])
                    j += 1
                    
            # Append remaining elements
            while i < n:
                result.append(left[i])
                i += 1
            while j < m:
                result.append(right[j])
                j += 1
                
            return result

        # Core recursive function mimicking your original 'f(num)'
        def divide_and_conquer(num):
            if len(num) <= 1:
                return num
            
            mid = len(num) // 2
            x = num[:mid]
            y = num[mid:]
            
            left = divide_and_conquer(x)
            right = divide_and_conquer(y)
            
            return merge_array(left, right)
            
        # 1. Slice out the specific sub-segment to sort
        sub_array = arr[l:r + 1]
        
        # 2. Run your merge sort logic on it
        sorted_sub = divide_and_conquer(sub_array)
        
        # 3. Update the original array in-place from index l to r
        arr[l:r + 1] = sorted_sub
```

*Generated on: 12/31/2026, 12:33:10 AM*