# 219. Contains Duplicate II

**Difficulty:** `Easy`  
**Topics:** `Array` `Sliding Window` `Hash Table`

Given an integer array `nums` and an integer `k`, return `true` if there are two distinct indices `i` and `j` in the array such that `nums[i] == nums[j]` and `abs(i - j) <= k`.

## Explanation

Keep a sliding window (a set) of the last `k` values seen before the current index. Any duplicate found inside that window is at most `k` positions away.

For each index `r`:

1. If the window covers more than `k` indices (`r - l > k`), remove `nums[l]` and move `l` forward.
2. If `nums[r]` is already in the set, a nearby duplicate exists, so return `true`.
3. Otherwise, add `nums[r]` to the set.

If the loop ends without a match, return `false`. The set never holds more than `k` values, so space is `O(k)`.

## Code

Time complexity: `O(n)`  
Space complexity: `O(k)`

```python
# Python 3
class Solution:
    def containsNearbyDuplicate(self, nums: list[int], k: int) -> bool:
        window = set()
        l = 0

        for r in range(len(nums)):
            if r - l > k:
                window.remove(nums[l])
                l += 1
            if nums[r] in window:
                return True
            window.add(nums[r])

        return False
```
