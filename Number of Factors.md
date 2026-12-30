## 01. Number of Factors

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/number-of-factors1435/1)

### Problem Description

**Task:** Find the number of factors for a given integer n. Examples:Input: n = 5

#### Examples

##### Example 1

- **Output:**
```text
3
```
- **Explanation:** 25 has 3 factors 1, 5, 25

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(sqrt(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (3)

#### Solution 1 (Python)

- **Submitted:** 2026-07-27 17:21:52
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def countFactors (self, n):
        # code here
        num=n
        a=1
        b=int(num/2)
        for i in range(1,b+1):
            if num%i==0:
                a+=1
        return a
```

#### Solution 2 (Python)

- **Submitted:** 2026-07-27 17:15:58
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def countFactors (self, n):
        # code here
        num=n
        a=0
        for i in range(1,num+1):
            if num%i==0:
                a+=1
        return a
```

#### Solution 3 (Python)

- **Submitted:** 2026-07-27 17:15:32
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def countFactors (self, n):
        # code here
        num=n
        a=0
        for i in range(1,num+1):
            if num%i==0:
                a+=1
            else:
                continue
        return a
```

*Generated on: 12/31/2026, 12:41:32 AM*