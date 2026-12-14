# 167. Two Sum II - Input Array Is Sorted

**Difficulty:** `Medium`  
**Topics:** `Array` `Two Pointers`

You are given a 1-indexed array of integers `numbers` that is already sorted in non-decreasing order.

Find two numbers such that they add up to a specific `target` number. Let these two numbers be `numbers[index1]` and `numbers[index2]` where `1 <= index1 < index2 <= numbers.length`.

Return the indices of the two numbers `index1` and `index2` as an integer array `[index1, index2]` of length 2.

The tests are generated such that there is exactly one solution. You may not use the same element twice.

Your solution must use only constant extra space.

## Explanation

Since the array is sorted, use two pointers: `left` at the start and `right` at the end.

- If the sum is less than `target`, move `left` forward to get a larger sum.
- If the sum is greater than `target`, move `right` back to get a smaller sum.
- If the sum equals `target`, return both indices plus 1, because the array is 1-indexed.

Each step removes one element that can't be part of the answer, so the pair is found in a single pass without extra memory.

## Code

Time complexity: `O(n)`  
Space complexity: `O(1)`

```python
# Python 3
class Solution:
    def twoSum(self, numbers: list[int], target: int) -> list[int]:
        left, right = 0, len(numbers) - 1

        while left < right:
            s = numbers[left] + numbers[right]
            if s < target:
                left += 1
            elif s > target:
                right -= 1
            else:
                return [left + 1, right + 1]
```
