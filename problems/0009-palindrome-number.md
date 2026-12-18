# 9. Palindrome Number

**Difficulty:** `Easy`  
**Topics:** `Math`

Given an integer `x`, return `true` if `x` is a palindrome, and `false` otherwise.

## Explanation

Instead of converting `x` to a string, reverse only the second half of the number and compare it with the first half.

- Negative numbers and numbers ending in `0` (except `0` itself) can't be palindromes, so return `false` right away.
- `x % 10` takes the last digit and `x //= 10` removes it. `reversed_half * 10 + digit` appends that digit to `reversed_half`.
- Keep moving digits while `x > reversed_half`. When the loop stops, we're at the middle.
- Even length: the halves must match, `x == reversed_half`. Odd length: the middle digit ends up in `reversed_half`, so drop it with `reversed_half // 10`.

For example, `12321`: `x` goes 1232, 123, 12 while `reversed_half` goes 1, 12, 123. Then `123 // 10 = 12 == x`, so it's a palindrome.

## Code

Time complexity: `O(log n)`  
Space complexity: `O(1)`

```python
# Python 3
class Solution:
    def isPalindrome(self, x: int) -> bool:
        if x < 0 or (x % 10 == 0 and x != 0):
            return False

        reversed_half = 0
        while x > reversed_half:
            reversed_half = reversed_half * 10 + x % 10
            x //= 10

        return x == reversed_half or x == reversed_half // 10
```
