# 7. Reverse Integer

**Difficulty:** `Medium`  
**Topics:** `Math`

Given a signed 32-bit integer `x`, return `x` _with its digits reversed_. If reversing `x` causes the value to go outside the signed 32-bit integer range `[-2^31, 2^31 - 1]`, then return `0`.

Assume the environment does not allow you to store 64-bit integers (signed or unsigned).

## Explanation

Save the sign and work on `abs(x)`, because Python's `%` and `//` round toward negative infinity, which breaks digit extraction for negative numbers.

- `x % 10` takes the last digit and `x //= 10` removes it. `reversed_number * 10 + last_digit` appends that digit to `reversed_number`.
- Repeat until `x` becomes `0`, which reverses every digit.
- Overflow can only happen at `reversed_number * 10`, so check before it. If `reversed_number > INT_MAX // 10` (`214748364`), multiplying by 10 is already out of range, so return `0`.
- The extra check for `reversed_number == INT_MAX // 10` is not needed. That only happens with a 10-digit input, and then the last digit added is the first digit of `x`, which is at most `2`. This also covers the negative limit `2^31`.

At the end, apply the sign back. Trailing zeros drop out naturally (`120` becomes `21`).

## Code

Time complexity: `O(log n)`  
Space complexity: `O(1)`

```python
# Python 3
class Solution:
    def reverse(self, x: int) -> int:
        INT_MAX = 2**31 - 1
        sign = x > 0

        x = abs(x)
        reversed_number = 0
        while x != 0:
            last_digit = x % 10
            x //= 10

            if reversed_number > INT_MAX // 10:
                return 0

            reversed_number = reversed_number * 10 + last_digit

        return reversed_number if sign else -reversed_number
```
