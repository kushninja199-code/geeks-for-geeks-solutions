## 01. Array to Linked List

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/introduction-to-linked-list/1)

### Problem Description

**Task:** You are given an array arr[] of integers. You have to construct a singly linked list from the elements of the arr[] and return the head of the linked list.Examples:Input: arr[] = [1, 2, 3, 4, 5]

#### Examples

##### Example 1

- **Output:**
```text
10 - > 11 - > 12 - > 13 - > 14
```
- **Explanation:** Linked list for the given array will be,

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-30 23:48:37
- **Status:** Correct
- **Marks:** 2

```python
''' Linked List Node Structure
# Node Class
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None
'''

class Solution:
    def arrayToList(self, arr: list[int]) -> 'Node':
        # code here
        if not arr:
            return
        head=Node(arr[0])
        curr=head
        for i in range(1,len(arr)):
            curr.next=Node(arr[i])
            curr=curr.next
        return head
```

*Generated on: 12/31/2026, 12:28:28 AM*