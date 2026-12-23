# 13. Roman to Integer

**Difficulty:** `Easy`  
**Topics:** `Hash Table` `Math` `String`

Symbols usually go from largest to smallest, left to right, and their values are added together. In six cases a smaller symbol is placed before a larger one and is subtracted instead:

- `I` before `V` (4) and `X` (9)
- `X` before `L` (40) and `C` (90)
- `C` before `D` (400) and `M` (900)

Given a valid Roman numeral as a string `s`, convert it to an integer.

## Explanation

We go through the string from right to left and keep the value of the previous symbol in `prev`. If the current value is smaller than `prev`, it stands before a larger symbol, so we subtract it. Otherwise, we add it. `prev` starts at 0, so the first symbol is always added.

## Code

Time complexity: `O(n)`  
Space complexity: `O(1)`

```python
# Python 3
class Solution:
    def romanToInt(self, s: str) -> int:
        numerals = {
            "I": 1,
            "V": 5,
            "X": 10,
            "L": 50,
            "C": 100,
            "D": 500,
            "M": 1000
        }

        total = 0
        prev = 0

        for n in reversed(s):
            value = numerals[n]

            if value < prev:
                total -= value
            else:
                total += value

            prev = value

        return total
```
