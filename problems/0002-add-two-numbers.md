# 2. Add Two Numbers

**Difficulty:** `Medium`  
**Topics:** `Linked List` `Math`

You are given two non-empty linked lists representing two non-negative integers. The digits are stored in reverse order, and each of their nodes contains a single digit. Add the two numbers and return the sum as a linked list.

You may assume the two numbers do not contain any leading zero, except the number 0 itself.

## Explanation

We add digit by digit like column addition, writing each result digit into `l1` in place instead of building a new list. At each step, `s` is the current `l1` digit plus `carryover`, plus the `l2` digit if `l2` still has nodes. The digit we keep is `s - 10 * carryover`, and the carry moves on to the next node.

Edge cases:

- `l2` is longer: when `l1` reaches its last node but `l2` still has nodes, we attach the rest of `l2` to the end of `l1` and set `l2` to `None`. From then on we just keep adding the carry to the attached nodes, so no new nodes are needed.
- Early return: once `l2` is used up and `carryover` is `0`, the remaining nodes don't change, so we return `head` right away without walking to the end.
- Final carry: if we reach the last node with `carryover` still `1` (e.g. `[5] + [5]`), we append a new node with value `1`. This is the only node we ever create.

## Code

Time complexity: `O(max(n, m))`  
Space complexity: `O(1)`

```python
# Python 3
class Solution:
    def addTwoNumbers(self, l1: ListNode | None, l2: ListNode | None) -> ListNode | None:
        carryover = 0
        head = node = l1

        while True:
            s = node.val + carryover
            if l2:
                s += l2.val
                l2 = l2.next

            carryover = 1 if s >= 10 else 0
            node.val = s - 10 * carryover

            if node.next is None and l2:
                node.next, l2 = l2, None

            if not l2 and not carryover:
                return head

            if node.next is None:
                node.next = ListNode(1)
                return head

            node = node.next
```
