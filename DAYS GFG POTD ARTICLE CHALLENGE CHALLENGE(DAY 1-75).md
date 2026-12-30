## 01. 75 DAYS GFG POTD ARTICLE CHALLENGE CHALLENGE(DAY 1/75)

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/palindrome-string0817/1)

### Problem Description

**Task:** Given a string s, find if it is a palindrome. A string is considered a palindrome if it reads the same forwards and backwards.Examples :Input: s = "abba"

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** "abc" does not read the same forwards and backwards, so it is not a palindrome.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-07-31 15:34:44
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def isPalindrome(self, s):
        # code here
        return s==s[::-1]
```

*Generated on: 12/31/2026, 12:35:48 AM*