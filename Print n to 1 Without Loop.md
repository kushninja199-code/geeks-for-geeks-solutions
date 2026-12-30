## 01. Print n to 1 Without Loop

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/print-n-to-1-without-loop/1)

### Problem Description

**Task:** My SubmissionsRefresh Time (IST)StatusMarksLangTest CasesCode2026-07-30 23:43:58Correct0python3160 / 160View2026-07-30 23:43:25Correct2python3160 / 160ViewDiscussions ( 195 Threads )Most Recent💡Discussion Guidelines×Please avoid posting complete solutions or full code in the comments.Ask questions, share hints, discuss approaches, or report any issues. Let's help everyone learn together.Sylvester3 months agoSep 03, 2026 19:01 (GMT +5:30)class Solution: def printNos(self, n): # Code here if n = = 0: return print(n, end = " ") self.printNos(n - 1)0ReplySylvester3 months agoSep 03, 2026 19:00 (GMT +5:30)/** * @param {number} N * @returns {void} */class Solution { printNos(n) { // code here if(n = = 0){ return; } process.stdout.write(n + " "); this.printNos(n-1); }}0ReplyAbhishek Chaturvedi4 months agoAug 03, 2026 14:53 (GMT +5:30)class Solution { public: void printNos(int n) { // code here if(n = = 0)return; cout < < n < < " "; printNos(n-1); }};0ReplyMamidi Dhanalakshmi5 months agoAug 01, 2026 19:09 (GMT +5:30)Java Solution:class Solution { void printNos(int n) { // code here if(n = = 0){ return; } System.out.print(n+" "); printNos(n-1); }}0ReplyIshwar Inamdar6 months agoJun 25, 2026 10:26 (GMT +5:30)class Solution: def printNos(self, n): if n = = 0: return else: print(n, end = ' ') self.printNos(n-1)1ReplyAbhay Yadav6 months agoJun 13, 2026 13:35 (GMT +5:30)class Solution { public: void printNos(int n) { // code here if(n >= 1){ cout < < n < < " "; printNos(n-1); } }};0ReplyAlman8 months agoMay 04, 2026 13:41 (GMT +5:30)PYTHON CODE:
class Solution:
def printNos(self, n):
# Code here
if n < 1:
return
print(n, end = " ")
self.printNos(n-1)
0ReplyAlman8 months agoMay 04, 2026 13:41 (GMT +5:30)PYTHON CODE:0ReplyAlman8 months agoMay 04, 2026 13:41 (GMT +5:30)PYTHON CODE:0ReplyNiraj Nilesh Mate9 months agoMar 31, 2026 16:03 (GMT +5:30)class Solution {
void printNos(int N) {
// code here
if(N = = 0){
return;
}
System.out.print(N+" ");
printNos( N-1);
}
}
1Reply

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** Not found
- **Expected Auxiliary Space Complexity:** Not found

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-07-30 23:43:58
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def printNos(self, n):
        # Code here
        def func(i,n):
            if i>n:
                return
            print(n,end=" ")
            func(i,n-1)
        func(1,n)
```

#### Solution 2 (Python)

- **Submitted:** 2026-07-30 23:43:25
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def printNos(self, n):
        # Code here
        def func(i,n):
            if i>n:
                return
            print(n,end=" ")
            func(i,n-1)
        func(1,n)
```

*Generated on: 12/31/2026, 12:37:47 AM*