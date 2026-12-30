## 01. Sum of Natural Number Cubes

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sum-of-first-n-terms5843/1)

### Problem Description

**Task:** Given an integer n, calculate the sum of series 1³ + 2³ + 3³ + 4³ + … till n-th term.Examples:Input: n = 5

#### Examples

##### Example 1

- **Output:**
```text
784
```
- **Explanation:** 1³ + 2³ + 3³ + 4³ + 5³ + 6³ + 7³ = 784

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-07-30 23:50:53
- **Status:** Correct
- **Marks:** 1

```python
class Solution:
    def sumOfSeries(self,n):
        #code here
        def f(sum,i,n):
            if i>n:
                return (sum)
            return f(sum+(i**3),i+1,n)
        return f(0,1,n)
```

*Generated on: 12/31/2026, 12:37:10 AM*