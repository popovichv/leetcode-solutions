# LeetCode Solutions

My personal tracker of the LeetCode problems I have solved. Each file has a
written explanation of the idea behind the solution, its time and space
complexity, and the code.

## Structure

```
problems/
  0001-two-sum.md        # <4-digit problem number>-<kebab-case-title>.md
update_readme.py         # regenerates the Solved table below
```

Every file follows the same layout:

- `# <number>. <Title>`: heading matching the LeetCode problem
- `**Difficulty:**` and `**Topics:**`: tag lines right under the heading, the
  first ending in two spaces so GitHub keeps them on separate lines
- the problem statement, straight from LeetCode
- `## Explanation`: how the solution works, and nothing else
- `## Code`: time/space complexity, then the implementation

When a problem has several worthwhile approaches, I split both sections into
matching `### <Name> Method` subsections, so each explanation sits next to the
code it describes.

The Solved table below is generated from these files using `update_readme.py` script.

## Solved (76)

| #    | Problem                                                                                                                                 | Difficulty | Topics                                              | Time               | Space        |
| ---- | --------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------------------------------------------- | ------------------ | ------------ |
| 1    | [Two Sum](problems/0001-two-sum.md)                                                                                                     | Easy       | Array, Hash Table                                   | `O(n)`             | `O(n)`       |
| 2    | [Add Two Numbers](problems/0002-add-two-numbers.md)                                                                                     | Medium     | Linked List, Math                                   | `O(max(n, m))`     | `O(1)`       |
| 11   | [Container With Most Water](problems/0011-container-with-most-water.md)                                                                 | Medium     | Array, Two Pointers                                 | `O(n)`             | `O(1)`       |
| 14   | [Longest Common Prefix](problems/0014-longest-common-prefix.md)                                                                         | Easy       | String                                              | `O(s*m)`           | `O(m)`       |
| 19   | [Remove Nth Node From End of List](problems/0019-remove-nth-node-from-end-of-the-list.md)                                               | Medium     | Linked List, Two Pointers                           | `O(n)`             | `O(1)`       |
| 20   | [Valid Parenthesis](problems/0020-valid-parenthesis.md)                                                                                 | Easy       | String, Stack                                       | `O(n)`             | `O(n)`       |
| 21   | [Merge Two Sorted Lists](problems/0021-merge-two-sorted-lists.md)                                                                       | Easy       | Linked List                                         | `O(n+m)`           | `O(1)`       |
| 23   | [Merge K Sorted Lists](problems/0023-merge-k-sorted-lists.md)                                                                           | Hard       | Linked List, Heap                                   | `O(n*logk)`        | `O(k)`       |
| 26   | [Remove Duplicates from Sorted Array](problems/0026-remove-duplicates-from-sorted-array.md)                                             | Easy       | Array, Two Pointers                                 | `O(n)`             | `O(1)`       |
| 27   | [Remove Duplicates](problems/0027-remove-element.md)                                                                                    | Easy       | Array, Two Pointers                                 | `O(n)`             | `O(1)`       |
| 35   | [Search Insert Position](problems/0035-search-insert-position.md)                                                                       | Easy       | Array, Binary Search                                | `O(logn)`          | `O(1)`       |
| 39   | [Combination Sum](problems/0039-combination-sub.md)                                                                                     | Medium     | Array, Backtracking                                 | `O(n^(T/M + 1))`   | `O((T/M)^2)` |
| 41   | [First Missing Positive](problems/0041-first-missing-positive.md)                                                                       | Hard       | Array, Hash Table                                   | `O(n)`             | `O(1)`       |
| 49   | [Group Anagrams](problems/0049-group-anagrams.md)                                                                                       | Medium     | String, Hash Table, Array, Sorting                  | `O(n*k*logk)`      | `O(n*k)`     |
| 70   | [Climbing Stairs](problems/0070-climbing-stairs.md)                                                                                     | Easy       | Dynamic Programming, Memoization                    | `O(n)`             | `O(n)`       |
| 71   | [Simplify Path](problems/0071-simplify-path.md)                                                                                         | Medium     | String, Stack                                       | `O(n)`             | `O(n)`       |
| 74   | [Search a 2D Matrix](problems/0074-search-a-2d-matrix.md)                                                                               | Medium     | Array, Binary Search, Matrix                        | `O(log(m*n))`      | `O(1)`       |
| 75   | [Sort Colors](problems/0075-sort-colors.md)                                                                                             | Medium     | Array, Counting Sort, Dutch National Flag Algorithm | `O(n)`             | `O(1)`       |
| 78   | [Subsets](problems/0078-subsets.md)                                                                                                     | Medium     | Array, Backtracking                                 | `O(n*2^n)`         | `O(n)`       |
| 88   | [Merge Sorted Arrays](problems/0088-merge-sorted-arrays.md)                                                                             | Easy       | Array, Two Pointers, Sorting                        | `O(m + n)`         | `O(1)`       |
| 94   | [Binary Tree Inorder Traversal](problems/0094-binary-tree-inorder-traversal.md)                                                         | Easy       | Tree, Binary Tree, DFS                              | `O(n)`             | `O(n)`       |
| 102  | [Binary Tree Level Order Traversal](problems/0102-binary-tree-level-order-traversal.md)                                                 | Medium     | Tree, Binary Tree, BFS                              | `O(n)`             | `O(n)`       |
| 104  | [Maximum Depth of Binary Tree](problems/0104-maximum-depth-of-binary-tree.md)                                                           | Easy       | Tree, Binary Tree, DFS, BFS                         | `O(n)`             | `O(h)`       |
| 105  | [Construct Binary Tree from Preorder and Inorder Traversal](problems/0105-construct-binary-tree-from-preorder-and-inorder-traversal.md) | Medium     | Array, Tree, Binary Tree                            | `O(n)`             | `O(1)`       |
| 110  | [Balanced Binary Tree](problems/0110-balanced-binary-tree.md)                                                                           | Easy       | Tree, Binary Tree, DFS                              | `O(n)`             | `O(h)`       |
| 112  | [Path Sum](problems/0112-path-sum.md)                                                                                                   | Easy       | Tree, Binary Tree, DFS                              | `O(n)`             | `O(h)`       |
| 125  | [Valid Palindrome](problems/0125-valid-palindrome.md)                                                                                   | Easy       | Two Pointers, String                                | `O(n)`             | `O(1)`       |
| 141  | [Linked List Cycle](problems/0141-linked-list-cycle.md)                                                                                 | Easy       | Linked List, Floyd's Cycle Finding Algorithm        | `O(n)`             | `O(1)`       |
| 143  | [Reorder List](problems/0143-reorder-list.md)                                                                                           | Medium     | Linked List, Two Pointers                           | `O(n)`             | `O(1)`       |
| 144  | [Binary Tree Preorder Traversal](problems/0144-binary-tree-preorder-traversal.md)                                                       | Easy       | Tree, Binary Tree, DFS                              | `O(n)`             | `O(n)`       |
| 145  | [Binary Tree Postorder Traversal](problems/0145-binary-tree-postorder-traversal.md)                                                     | Easy       | Tree, Binary Tree, DFS                              | `O(n)`             | `O(n)`       |
| 146  | [LRU Cache](problems/0146-lru-cache.md)                                                                                                 | Medium     | Hash Table, Doubly-Linked List, Design              | `O(1)`             | `O(n)`       |
| 150  | [Evaluate Reverse Polish Notation](problems/0150-evaluate-reverse-polish-notation.md)                                                   | Medium     | Array, Math, Stack                                  | `O(n)`             | `O(n)`       |
| 153  | [Find Minimum in Rotated Sorted Array](problems/0153-find-minimum-in-rotated-sorted-array.md)                                           | Medium     | Array, Binary Search                                | `O(logn)`          | `O(1)`       |
| 155  | [Min Stack](problems/0155-min-stack.md)                                                                                                 | Medium     | Stack, Design                                       | `O(1)`             | `O(n)`       |
| 169  | [Majority Element](problems/0169-majority-element.md)                                                                                   | Easy       | Array, Hash Table                                   | `O(n)`             | `O(n)`       |
| 199  | [Binary Tree Right Side View](problems/0199-binary-tree-right-side-view.md)                                                             | Medium     | Tree, Binary Tree, BFS, DFS                         | `O(n)`             | `O(n)`       |
| 206  | [Reverse Linked List](problems/0206-reverse-linked-list.md)                                                                             | Easy       | Linked List, Recursion                              | `O(n)`             | `O(1)`       |
| 215  | [Kth Largest Element in an Array](problems/0215-kth-largest-element-in-an-array.md)                                                     | Medium     | Array, Quickselect, Dutch National Flag Algorithm   | `O(n)`             | `O(logn)`    |
| 217  | [Contains Duplicate](problems/0217-contains-duplicate.md)                                                                               | Easy       | Array, Hash Table, Sorting                          | `O(n)`             | `O(n)`       |
| 219  | [Contains Duplicate II](problems/0219-contains-duplicate-ll.md)                                                                         | Easy       | Array, Sliding Window, Hash Table                   | `O(n)`             | `O(k)`       |
| 225  | [Implement Stack Using Queues](problems/0225-implement-stack-using-queues.md)                                                           | Easy       | Stack, Queue, Design                                | `O(1)`             | `O(n)`       |
| 226  | [Invert Binary Tree](problems/0226-invert-binary-tree.md)                                                                               | Easy       | Tree, Binary Tree, DFS, BFS                         | `O(n)`             | `O(h)`       |
| 230  | [Kth Smallest Element in a BST](problems/0230-kth-smallest-element-in-a-bst.md)                                                         | Medium     | Tree, Binary Tree, DFS                              | `O(h + k)`         | `O(h)`       |
| 232  | [Implement Queue Using Stacks](problems/0232-implement-queue-using-stacks.md)                                                           | Easy       | Stack, Queue, Design                                | `O(1)`             | `O(n)`       |
| 235  | [Lowest Common Ancestor of a Binary Search Tree](problems/0235-lowest-common-ancestor-of-a-binary-search-tree.md)                       | Medium     | Tree, Binary Tree, DFS, Lowest Common Ancestor      | `O(h)`             | `O(1)`       |
| 242  | [Valid Anagram](problems/0242-valid-anagram.md)                                                                                         | Easy       | String, Hash Table                                  | `O(n)`             | `O(n)`       |
| 344  | [Reverse String](problems/0344-reverse-string.md)                                                                                       | Easy       | Two Pointers, String                                | `O(n)`             | `O(1)`       |
| 347  | [Top K Frequent Elements](problems/0347-top-k-frequent-elements.md)                                                                     | Medium     | Array, Hash Map, Sorting, Quickselect, Bucket Sort  | `O(n)`             | `O(n)`       |
| 374  | [Guess Number Higher or Lower](problems/0374-guess-number-higher-or-lower.md)                                                           | Easy       | Binary Search                                       | `O(logn)`          | `O(1)`       |
| 450  | [Delete Node in a Binary Search Tree](problems/0450-delete-node-in-a-binary-search-tree.md)                                             | Medium     | Tree, Binary Search Tree, Binary Tree               | `O(h)`             | `O(h)`       |
| 485  | [Max Consecutive Ones](problems/0485-max-consecutive-ones.md)                                                                           | Easy       | Array                                               | `O(n)`             | `O(1)`       |
| 496  | [Next Greater Element I](problems/0496-next-greater-element.md)                                                                         | Easy       | Array, Stack, Monotonic Stack, Hash Table           | `O(n)`             | `O(n + m)`   |
| 543  | [Diamiter of a Binary Tree](problems/0543-diameter-of-a-binary-tree.md)                                                                 | Easy       | Tree, Binary Tree, DFS                              | `O(n)`             | `O(h)`       |
| 590  | [N-ary Tree Postorder Traversal](problems/0590-n-ary-tree-postorder-traversal.md)                                                       | Easy       | Tree, DFS                                           | `O(n)`             | `O(n)`       |
| 680  | [Valid Palindrome](problems/0680-valid-palindrome-ll.md)                                                                                | Easy       | Array, Two Pointers, Greedy                         | `O(n)`             | `O(1)`       |
| 682  | [Baseball Game](problems/0682-baseball-game.md)                                                                                         | Easy       | Array, Stack                                        | `O(n)`             | `O(n)`       |
| 701  | [Insert Into a Binary Search Tree](problems/0701-insert-into-a-binary-search-tree.md)                                                   | Medium     | Tree, Binary Search Tree, Binary Tree               | `O(h)`             | `O(h)`       |
| 703  | [Kth Largest Element in a Stream](problems/0703-kth-largest-element-in-a-stream.md)                                                     | Easy       | Tree, Heap, Design                                  | `O(logk - n*logn)` | `O(k)`       |
| 704  | [Binary Search](problems/0704-binary-search.md)                                                                                         | Easy       | Array, Binary Search                                | `O(logn)`          | `O(1)`       |
| 705  | [Design HashSet](problems/0705-design-hashset.md)                                                                                       | Easy       | Array, HashSet, Linked List, Design                 | `O(1)`             | `O(n)`       |
| 706  | [Design HashMap](problems/0706-design-hashmap.md)                                                                                       | Medium     | Array, HashMap, Linked List, Design                 | `O(1)`             | `O(n)`       |
| 707  | [Design Linked List](problems/0707-design-linked-list.md)                                                                               | Medium     | Linked List, Design                                 | `O(1)`             | `O(n)`       |
| 735  | [Asteroid Collision](problems/0735-asteroid-collision.md)                                                                               | Medium     | Array, Stack, Simulation                            | `O(n)`             | `O(n)`       |
| 739  | [Daily Temperatures](problems/0739-daily-temperatures.md)                                                                               | Medium     | Array, Stack, Monotonic Stack                       | `O(n)`             | `O(n)`       |
| 853  | [Car Fleet](problems/0853-car-fleet.md)                                                                                                 | Medium     | Array, Stack, Sorting, Monotonic Stack              | `O(n*logn)`        | `O(n)`       |
| 875  | [Koko Eating Bananas](problems/0875-koko-eating-bananas.md)                                                                             | Medium     | Array, Binary Search                                | `O(n*logm)`        | `O(1)`       |
| 901  | [Online Stock Span](problems/0901-online-stock-span.md)                                                                                 | Medium     | Stack, Monotonic Stack                              | `O(1)`             | `O(n)`       |
| 912  | [Sort an Array](problems/0912-sort-an-array.md)                                                                                         | Medium     | Array, Sorting, Merge Sort                          | `O(n*logn)`        | `O(n)`       |
| 973  | [k Closest Points to Origin](problems/0973-k-closest-points-to-origin.md)                                                               | Medium     | Array, Heap, Quickselect                            | `O(n)`             | `O(n)`       |
| 1046 | [Last Stone Weight](problems/1046-last-stone-weight.md)                                                                                 | Easy       | Array, Heap                                         | `O(n*logn)`        | `O(1)`       |
| 1299 | [Replace Elements with Greatest Element on Right Side](problems/1299-replace-elements-with-greatest-element-on-right-side.md)           | Easy       | Array                                               | `O(n)`             | `O(1)`       |
| 1472 | [Design Browser History](problems/1472-design-browser-history.md)                                                                       | Medium     | Linked List, Design                                 | `O(1)`             | `O(n)`       |
| 1700 | [Number of Students Unable to Eat Lunch](problems/1700-number-of-students-unable-to-eat-lunch.md)                                       | Easy       | Array, Stack, Queue                                 | `O(n)`             | `O(1)`       |
| 1768 | [Merge Strings Alternately](problems/1768-merge-strings-alternately.md)                                                                 | Easy       | String, Two Pointers                                | `O(n + m)`         | `O(n + m)`   |
| 1929 | [Concatenation of Array](problems/1929-concatenation-of-array.md)                                                                       | Easy       | Array                                               | `O(n)`             | `O(n)`       |
