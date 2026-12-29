# 394. Decode String

**Difficulty:** `Medium`  
**Topics:** `String` `Stack` `Recursion`

Given an encoded string `s`, return its decoded version.

The encoding rule is `k[encoded_string]`: the text inside the square brackets is repeated exactly `k` times, where `k` is a positive integer.

The input is always valid: it has no extra spaces, and every bracket is properly matched. The original text contains no digits, so digits appear only as repeat counts.

## Explanation

We read the string once and keep three things:

- `cur`: the text being built at the current bracket level.
- `num`: the repeat count being read.
- `stack`: the work paused by each open bracket, saved as `(cur, num)` pairs.

Each `[` interrupts the text we are building. To continue after the matching `]`,
we need to know what we had before the bracket and how many times to repeat what is
inside it. Both belong to the same bracket, so we push them as one pair.
The last bracket opened is the first one closed, which is why a stack fits.

For each character:

- Digit: add it to `num` with `num * 10 + int(char)`, so numbers with several digits work.
- `[`: push `(cur, num)`, then reset both to start the inner text from scratch.
- `]`: pop `(prev, count)` and set `cur` to `prev + count * cur`. One bracket is one pop.
- Letter: append it to `cur`.

At the end every bracket is closed, the stack is empty, and `cur` holds the answer.

In the complexity below, `n` is the length of `s` and `L` is the length of the decoded string.

## Code

Time complexity: `O(n + L)`  
Space complexity: `O(n + L)`

```python
# Python 3
class Solution:
    def decodeString(self, s: str) -> str:
        stack = []
        cur = ""
        num = 0

        for char in s:
            if char.isdecimal():
                num = num * 10 + int(char)
            elif char == "[":
                stack.append((cur, num))
                cur, num = "", 0
            elif char == "]":
                prev, count = stack.pop()
                cur = prev + count * cur
            else:
                cur += char

        return cur
```
