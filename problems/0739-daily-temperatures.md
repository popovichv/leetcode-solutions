# 739. Daily Temperatures

**Difficulty:** `Medium`  
**Topics:** `Array` `Stack` `Monotonic Stack`

Given an array of integers `temperatures` represents the daily temperatures, return an array `answer` such that `answer[i]` is the number of days you have to wait after the `ith` day to get a warmer temperature. If there is no future day for which this is possible, keep `answer[i] == 0` instead.

## Explanation

Iterate from right to left and keep a stack of indices of days that could still be the "next warmer day" for something further left. Temperatures in the stack increase from top to bottom, so the nearest warmer day is always on top.

For each day `i`:

1. Pop every index whose temperature is less than or equal to `temperatures[i]`. Those days can never be the answer for any earlier day, because day `i` is closer and at least as warm.
2. If the stack is not empty, its top is the nearest warmer day, so `result[i] = stack[-1] - i`. Otherwise there is no warmer day and `result[i]` stays `0`.
3. Push `i` onto the stack.

Indices are stored instead of temperatures because the answer is a distance. The temperature is still available through `temperatures[stack[-1]]`.

Each index is pushed and popped at most once, so the whole pass is linear.

## Code

Time complexity: `O(n)`  
Space complexity: `O(n)`

```python
# Python 3
class Solution:
    def dailyTemperatures(self, temperatures: list[int]) -> list[int]:
        stack = []
        result = [0] * len(temperatures)

        for i in range(len(result) - 1, -1, -1):
            while stack and temperatures[stack[-1]] <= temperatures[i]:
                stack.pop()

            if stack:
                result[i] = stack[-1] - i

            stack.append(i)

        return result
```
