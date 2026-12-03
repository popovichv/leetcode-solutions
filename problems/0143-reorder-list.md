# 143. Reorder List

**Difficulty:** `Medium`  
**Topics:** `Linked List` `Two Pointers`

You are given the head of a singly linked-list. The list can be represented as:

> L0 → L1 → … → Ln - 1 → Ln

Reorder the list to be on the following form:

> L0 → Ln → L1 → Ln - 1 → L2 → Ln - 2 → …

You may not modify the values in the list's nodes. Only nodes themselves may be changed.

## Explanation

The target order alternates between the front and the back of the list. A singly linked list can only be walked forward, so we can't jump to the last node. The fix is to split the list in half, reverse the second half, and then merge the two halves by alternating nodes.

1. Find the middle

Use slow and fast pointers. `slow` moves one step and `fast` moves two, so when `fast` reaches the end, `slow` is at the middle. For even lengths this returns the second middle, so the first half is always as long as the second half or longer.

Then cut the list after `mid` by setting `mid.next = None`:

```
1 → 2 → 3        4 → 5
```

2. Reverse the second half

Walk the second half and flip each arrow backward. `prev` always points to the start of the part reversed so far. When `curr` reaches `None`, `prev` is the head of the reversed half.

3. Merge by alternating

Walk both halves together. Each round:

1. Save `first.next` and `second.next` in `tmp1` and `tmp2`, because changing the arrows would otherwise lose the rest of each half.
2. Point `first` at `second`.
3. Point `second` at `tmp1`, the next node of the first half.
4. Move `first` and `second` to the saved nodes.

```
Round 1:  1 → 5 → 2 → 3      (first = 2, second = 4)
Round 2:  1 → 5 → 2 → 4 → 3  (first = 3, second = None)
```

The loop stops when `second` is `None`. Any leftover node from the first half is already in place and ends with `None` because of the cut in step 1.

## Code

Time complexity: `O(n)`  
Space complexity: `O(1)`

```python
class Solution:
    def reorderList(self, head: ListNode | None) -> None:
        """
        Do not return anything, modify head in-place instead.
        """
        def find_middle(head):
            slow = fast = head
            while fast and fast.next:
                slow = slow.next
                fast = fast.next.next
            return slow

        mid = find_middle(head)
        curr = mid.next
        mid.next = None

        prev = None
        while curr:
            nxt = curr.next
            curr.next = prev
            prev = curr
            curr = nxt

        first, second = head, prev
        while second:
            tmp1, tmp2 = first.next, second.next
            first.next = second
            second.next = tmp1
            first, second = tmp1, tmp2
```
