# 918. Maximum Sum Circular Subarray

**Difficulty:** `Medium`  
**Topics:** `Array` `Divide and Conquer` `Dynamic Programming` `Queue` `Monotonic Queue`

Given a circular integer array `nums` of length `n`, return the maximum possible sum of a non-empty subarray of `nums`.

## Explanation

A circular subarray either wraps around the end of the array or it doesn't.

1. No wrap: this is the regular maximum subarray problem, solved with Kadane's algorithm.
2. Wrap: a wrapping subarray takes the end and the start of the array and skips one block in the middle. Its sum equals `total - skipped`. The total is fixed, so to maximize the sum we skip the block with the smallest sum, which is the minimum subarray. We find it with the same Kadane loop, using `min` instead of `max`.

The answer is the larger of `maxSum` and `total - minSum`.

Edge case: if every number is negative, the minimum subarray is the whole array, so `total - minSum` would be `0` (an empty subarray, which is not allowed). In that case `maxSum < 0`, and we return `maxSum` directly.

## Code

Time complexity: `O(n)`  
Space complexity: `O(1)`

```python
# Python 3
class Solution:
    def maxSubarraySumCircular(self, nums: list[int]) -> int:
        total = 0
        maxSum, curMax = nums[0], 0
        minSum, curMin = nums[0], 0

        for n in nums:
            total += n

            curMax = max(curMax, 0) + n
            maxSum = max(maxSum, curMax)

            curMin = min(curMin, 0) + n
            minSum = min(minSum, curMin)

        if maxSum < 0:
            return maxSum

        return max(maxSum, total - minSum)
```
