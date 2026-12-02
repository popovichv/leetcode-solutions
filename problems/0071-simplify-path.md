# 71. Simplify Path

**Difficulty:** `Medium`  
**Topics:** `String` `Stack`

You are given an absolute path for a Unix-style file system, which always begins with a slash `'/'`. Your task is to transform this absolute path into its simplified canonical path.

## Explanation

Split the path by `/` and process each part with a stack that holds the directory names of the current path.

- `..` means go up one level, so pop from the stack (if it's not empty).
- `.` and empty strings (from repeated, leading or trailing slashes) do nothing, so skip them.
- Anything else is a directory name, so push it.

At the end, join the stack with `/` and add a leading `/`. An empty stack gives `"/"`, which is the root.

## Code

Time complexity: `O(n)`  
Space complexity: `O(n)`

```python
# Python 3
class Solution:
    def simplifyPath(self, path: str) -> str:
        stack = []

        for substr in path.split("/"):
            if substr == "..":
                if stack:
                    stack.pop()
            elif substr and substr != ".":
                stack.append(substr)

        return "/" + "/".join(stack)
```
