## 01. Print GFG n times

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/print-gfg-n-times/1)

### Problem Description

**Task:** Given a positive number n, print the string "GFG" exactly n times separated by a single space.Examples:Input: n = 5

#### Examples

##### Example 1

- **Output:**
```text
GFG GFG GFGExplanation: The string "GFG" is printed 3 times separated by spaces.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-07-30 23:35:56
- **Status:** Correct
- **Marks:** 2

```python
n = int(input())

# Code here
count=0
def f(n):
    global count
    if count==n:
        return
    print("GFG",end=" ")
    count+=1
    f(n)
f(n)
```

*Generated on: 12/31/2026, 12:39:41 AM*