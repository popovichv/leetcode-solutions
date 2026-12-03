# 19. Remove Nth Node From End of List

**Difficulty:** `Medium`  
**Topics:** `Linked List` `Two Pointers`

Given the `head` of a linked list, remove the `nth` node from the end of the list and return its head.

## Explanation

To remove a node, we need the node before it. A dummy node in front of `head` makes sure one always exists, even when the head itself gets removed.

Both pointers start at `dummy`. `fast` moves every step, and `slow` starts moving once `fast` is `n + 1` nodes ahead. When `fast` reaches `None`, `slow` is right before the `nth` node from the end.

Example with `[1, 2, 3, 4, 5]`, `n = 2`: `slow` stops on `3`, so `slow.next = slow.next.next` removes `4` and leaves `[1, 2, 3, 5]`. Return `dummy.next`.

## Code

Time complexity: `O(n)`  
Space complexity: `O(1)`

```python
class Solution:
    def removeNthFromEnd(self, head: ListNode | None, n: int) -> ListNode | None:
        dummy = ListNode(0, head)
        slow = fast = dummy
        delay = 0
        while fast:
            if delay > n:
                slow = slow.next

            fast = fast.next
            delay += 1

        slow.next = slow.next.next
        return dummy.next
```
