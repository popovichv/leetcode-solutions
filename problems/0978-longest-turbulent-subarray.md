# 978. Longest Turbulent Subarray

**Difficulty:** `Medium`  
**Topics:** `Array` `Dynamic Programming` `Sliding Window`

Given an integer array `arr`, return the length of a maximum size turbulent subarray of `arr`.

A subarray is turbulent if the comparison sign flips between each adjacent pair of elements in the subarray.

More formally, a subarray `[arr[i], arr[i + 1], ..., arr[j]]` of `arr` is said to be turbulent if and only if:

- For `i <= k < j`:
  - `arr[k] > arr[k + 1]` when `k` is odd, and
  - `arr[k] < arr[k + 1]` when `k` is even.
- Or, for `i <= k < j`:
  - `arr[k] > arr[k + 1]` when `k` is even, and
  - `arr[k] < arr[k + 1]` when `k` is odd.

## Explanation

Use a sliding window over adjacent pairs, where `curSign` is the direction the next pair should go (`True` means increasing). For each pair `(R, R + 1)` there are three cases. If the elements are equal, no turbulent window can contain both, so the window restarts at `R + 1` with size 1. If the pair goes the expected direction, the window grows and `curSign` flips. If it goes the opposite direction, the pair itself still forms a valid window of size 2, so `L` moves to `R`.

In that last case `curSign` doesn't change: the breaking pair went the opposite way from what was expected, so the next pair should go the way originally expected. The window size is `R - L + 2`, since `R` indexes pairs, not elements. `maxSize` starts at `1` so a single-element array is handled.

## Code

Time complexity: `O(n)`  
Space complexity: `O(1)`

```python
# Python 3
class Solution:
    def maxTurbulenceSize(self, arr: list[int]) -> int:
        maxSize = 1
        L = 0

        curSign = True
        for R in range(len(arr) - 1):
            if arr[R] == arr[R+1]:
                L = R + 1
            elif (arr[R] < arr[R+1]) != curSign:
                L = R
            else:
                curSign = not curSign
            maxSize = max(maxSize, R - L + 2)

        return maxSize
```
