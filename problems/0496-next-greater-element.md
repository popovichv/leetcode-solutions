# 496. Next Greater Element I

**Difficulty:** `Easy`  
**Topics:** `Array` `Stack` `Monotonic Stack` `Hash Table`

The next greater element of some element `x` in an array is the first greater element that is to the right of `x` in the same array.

You are given two distinct 0-indexed integer arrays `nums1` and `nums2`, where `nums1` is a subset of `nums2`.

For each `0 <= i < nums1.length`, find the index `j` such that `nums1[i] == nums2[j]` and determine the next greater element of `nums2[j]` in `nums2`. If there is no next greater element, then the answer for this query is `-1`.

Return an array `ans` of length `nums1.length` such that `ans[i]` is the next greater element as described above.

## Explanation

Precompute the next greater element for every value in `nums2`, then look up each value from `nums1`.

Iterate over `nums2` from right to left with a stack of indices. Temperatures... values in the stack increase from top to bottom, so the nearest greater element is always on top.

For each index `i`:

1. Pop every index whose value is smaller than `nums2[i]`. Those elements can never be the answer for any earlier element, because `nums2[i]` is closer and larger.
2. If the stack is not empty, its top is the next greater element, so store `next_greater[nums2[i]] = nums2[stack[-1]]`.
3. Push `i` onto the stack.

Since all values are distinct, they can be used directly as dictionary keys. Values from `nums1` that are missing from the dictionary have no greater element, so they map to `-1`.

## Code

Time complexity: `O(n)`  
Space complexity: `O(n + m)`

```python
# Python 3
class Solution:
    def nextGreaterElement(self, nums1: list[int], nums2: list[int]) -> list[int]:
        stack = []
        next_greater = dict()

        for i in range(len(nums2) - 1, -1, -1):
            while stack and nums2[stack[-1]] < nums2[i]:
                stack.pop()

            if stack:
                next_greater[nums2[i]] = nums2[stack[-1]]

            stack.append(i)

        return [next_greater.get(n, -1) for n in nums1]
```
