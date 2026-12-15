# 424. Longest Repeating Character Replacement

**Difficulty:** `Medium`  
**Topics:** `Hash Table` `String` `Sliding Window`

Given a string `s` of uppercase English letters and an integer `k`, you can change any character to any other uppercase letter at most `k` times. Return the length of the longest substring containing the same letter after these operations.

## Explanation

Use a sliding window with letter counts. A window needs `length - most frequent count` changes, so it's valid while that is at most `k`.

For each `right`, add `s[right]` to the counts. While the window is invalid, remove `s[left]` and move `left` forward. Then update `longest`.

## Code

Time complexity: `O(n)`  
Space complexity: `O(1)`

```python
# Python 3
class Solution:
    def characterReplacement(self, s: str, k: int) -> int:
        longest = 0
        left = 0

        counts = defaultdict(int)
        for right in range(len(s)):
            counts[s[right]] += 1

            while (right - left + 1) - max(counts.values()) > k:
                counts[s[left]] -= 1
                left += 1

            longest = max(longest, right - left + 1)

        return longest
```
