## 01. Rotate Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/rotate-array-by-n-elements-1587115621/1)

### Problem Description

**Task:** Given an array arr[]. Rotate the array to the left (counter-clockwise direction) by d steps, where d is a positive integer. Do the mentioned change in the array in place.Note: Consider the array as circular.Examples :Input: arr[] = [1, 2, 3, 4, 5], d = 2

#### Examples

##### Example 1

- **Output:**
```text
[3, 9, 1, 7]
```
- **Explanation:** when we rotate 9 times, we'll get [3, 9, 1, 7] as resultant array.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-31 15:18:19
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def rotateArr(self, arr, d):
        # code here
        n =len(arr)
        d %= n
        self.reverse(arr,0,d-1)
        self.reverse(arr,d,n-1)
        self.reverse(arr,0,n-1)
    def reverse(self,arr, start, end):
        while start < end:
            arr[start],arr[end] = arr[end],arr[start]
            start +=1
            end -=1
```

#### Solution 2 (Python)

- **Submitted:** 2026-12-31 15:18:07
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def rotateArr(self, arr, d):
        # code here
        n =len(arr)
        d %= n
        self.reverse(arr,0,d-1)
        self.reverse(arr,d,n-1)
        self.reverse(arr,0,n-1)
    def reverse(self,arr, start, end):
        while start < end:
            arr[start],arr[end] = arr[end],arr[start]
            start +=1
            end -=1
```

*Generated on: 12/31/2026, 3:18:35 PM*