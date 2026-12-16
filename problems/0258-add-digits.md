# 258. Add Digits

**Difficulty:** `Easy`  
**Topics:** `Math` `Simulation` `Number Theory`

Given an integer `num`, repeatedly add all its digits until the result has only one digit, and return it.

## Explanation

While the number has more than one digit, we convert it to a string, add up its digits, and replace `num` with that sum. Once only one digit is left, we return it.

## Code

Time complexity: `O(log n)`  
Space complexity: `O(log n)`

```python3
class Solution:
    def addDigits(self, num: int) -> int:
        while len(str(num)) > 1:
            result = 0
            for d in str(num):
                result += int(d)
            num = result
        return num
```
