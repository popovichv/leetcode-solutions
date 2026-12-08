# 1343. Number of Sub-arrays of Size K and Average Greater than or Equal to Threshold

**Difficulty:** `Medium`  
**Topics:** `Array` `Sliding Window` `Hash Table`

Given an array of integers `arr` and two integers `k` and `threshold`, return the number of sub-arrays of size `k` and average greater than or equal to `threshold`.

## Explanation

Use a fixed-size sliding window of length `k` and keep a running sum instead of recalculating it.

1. For each index `R`, add `arr[R]` to `window_sum`.
2. If the window grows past `k` elements, subtract `arr[L]` (the oldest element) and move `L` forward.
3. Once the window has exactly `k` elements, check whether `window_sum / k >= threshold`. If it is, increment `result`.

Each element enters and leaves the window once, so the whole array is processed in a single pass with constant extra space.

## Code

Time complexity: `O(n)`  
Space complexity: `O(1)`

```python
# Python 3
class Solution:
    def numOfSubarrays(self, arr: list[int], k: int, threshold: int) -> int:
        window_sum = 0
        result = 0
        L = 0

        for R in range(len(arr)):
            window_sum += arr[R]

            if R - L + 1 > k:
                window_sum -= arr[L]
                L += 1

            if R - L + 1 == k and window_sum / k >= threshold:
                result += 1

        return result
```
