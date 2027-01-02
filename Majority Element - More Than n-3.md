## 01. Majority Element - More Than n/3

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/majority-vote/1)

### Problem Description

**Task:** Given an array arr[] consisting of n integers, find all the array elements which occurs more than floor(n/3) times. Return the resulting array in strictly increasing order. If no such elements exist, return an empty array.Examples:Input: arr[] = [2, 2, 3, 1, 3, 2, 1, 1]

#### Examples

##### Example 1

- **Output:**
```text
[-5]Explanation: The frequency of -5 is 2, which is more than floor n/3 (3/3 = 1).Input: arr[] = [3, 2, 2, 4, 1, 4]Output: []Explanation: There is no majority element.
```
- **Explanation:** The frequency of 1 and 2 is 3, which is more than floor n/3 (8/3 = 2).Input: arr[] = [-5, 3, -5]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2027-01-02 15:42:41
- **Status:** Correct
- **Marks:** 4

```python
class Solution:
    def findMajority(self, arr):
        # code here
        n = len(arr)
        ele1,ele2 = -1,-1
        cnt1,cnt2 = 0,0
        
        for ele in arr:
            
            if ele1 ==ele:
                cnt1+=1
            elif ele2 ==ele:
                cnt2+=1
            elif cnt1 ==0:
                ele1 =ele
                cnt1 +=1
            elif cnt2 ==0:
                ele2 =ele
                cnt2 +=1
            else:
                cnt1 -=1
                cnt2 -=1
                
        res =[]
        cnt1 , cnt2 = 0,0
            
        for ele in arr:
            if ele1 ==ele:
                cnt1 +=1
            if ele2 ==ele:
                cnt2 +=1
        if cnt1 > n/3:
            res.append(ele1)
        if cnt2 > n/3 and ele1 != ele2:
            res.append(ele2)
        if len(res) ==2 and res[0] > res[1]:
            res[0], res[1] = res[1],res[0]
        return res
```

*Generated on: 1/2/2027, 3:42:56 PM*