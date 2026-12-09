# 55. Maximum Subarray

**Difficulty:** `Medium`  
**Topics:** `Array` `Dynamic Programming` `Divide and Conquer`

Given an integer array `nums`, find the subarray with the largest sum, and return its sum.

## Explanation

Use Kadane's algorithm. Walk through the array once, keeping the sum of the best subarray that ends at the current element (`curSum`).

1. If the previous `curSum` is negative, drop it. Adding a negative prefix to the current element can only make the sum smaller, so it's better to start a new subarray at the current element.
2. Otherwise, extend the previous subarray by adding the current element.
3. After each step, update `maxSum` if `curSum` is larger.

`maxSum` starts at `nums[0]` rather than `0`, so an array with only negative numbers correctly returns its largest element.

## Code

Time complexity: `O(n)`  
Space complexity: `O(1)`

```python
# Python 3
class Solution:
    def maxSubArray(self, nums: list[int]) -> int:
        maxSum = nums[0]
        curSum = 0

        for n in nums:
            curSum = max(curSum, 0) + n
            maxSum = max(curSum, maxSum)

        return maxSum
```
