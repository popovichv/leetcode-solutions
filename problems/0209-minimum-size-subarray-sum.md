# 209. Minimum Size Subarray Sum

**Difficulty:** `Medium`  
**Topics:** `Array` `Binary Search` `Sliding Window` `Prefix Sum`

Given an array of positive integers `nums` and a positive integer `target`, return the minimal length of a subarray whose sum is greater than or equal to `target`. If there is no such subarray, return `0` instead.

## Explanation

Use a sliding window with a running sum. Move `R` forward and add `nums[R]` to the sum. While the sum is at least `target`, the window is valid: record its length, then subtract `nums[L]` and move `L` forward to try a shorter window. Every valid window gets measured during the shrink, so the smallest one is found.

Because all numbers are positive, adding an element only increases the sum and removing one only decreases it, which is why shrinking from the left is safe. `minLen` starts at `len(nums) + 1` as a sentinel, so if it never changes, no valid subarray exists and we return `0`.

## Code

Time complexity: `O(n)`  
Space complexity: `O(1)`

```python
# Python 3
class Solution:
    def minSubArrayLen(self, target: int, nums: list[int]) -> int:
        minLen = len(nums) + 1
        L = 0
        runningSum = 0

        for R in range(len(nums)):
            runningSum += nums[R]

            while runningSum >= target:
                minLen = min(minLen, R - L + 1)
                runningSum -= nums[L]
                L += 1

        return minLen if minLen < len(nums) + 1 else 0
```
