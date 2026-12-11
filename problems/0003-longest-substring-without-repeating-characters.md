# 3. Longest Substring Without Repeating Characters

**Difficulty:** `Medium`  
**Topics:** `Hash Table` `String` `Sliding Window`

Given a string `s`, find the length of the longest substring without duplicate characters.

## Explanation

Use a sliding window `[left, right]` and a set holding the characters inside it.

- Move `right` forward one character at a time.
- If `s[right]` is already in the set, the window has a duplicate. Remove `s[left]` from the set and move `left` forward until the duplicate is gone.
- Add `s[right]` to the set. The window is now valid, so update `longest` with its size.

Each character is added once and removed at most once, so the nested `while` loop still gives O(n) overall.

## Code

Time complexity: `O(n)`  
Space complexity: `O(min(n, k))`, where `k` is the size of the character set

```python
# Python 3
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        substr = set()
        left = 0
        longest = 0

        for right in range(len(s)):
            while s[right] in substr:
                substr.remove(s[left])
                left += 1

            substr.add(s[right])
            longest = max(longest, len(substr))

        return longest
```
