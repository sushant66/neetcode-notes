# Remove Nth Node From End of List

Question Link: https://neetcode.io/problems/remove-node-from-end-of-linked-list/question
Solution Link: https://neetcode.io/solutions/remove-nth-node-from-end-of-list

## Pattern
Two Pointers / Dummy Node

## Core Idea
Keep a gap of `n` nodes between `right` and `left`. When `right` reaches the end, `left.next` is the node to remove.

## When To Use This Pattern
Use this when removing or finding a node relative to the end of a linked list in one pass.

## Algorithm
1. Create a dummy node pointing to `head`.
2. Set `left = dummy` and `right = head`.
3. Move `right` forward `n` steps.
4. Move both pointers until `right` reaches the end.
5. Skip `left.next` by setting `left.next = left.next.next`.
6. Return `dummy.next`.

## Why This Works
The fixed gap means that when `right` finishes the list, `left` is positioned immediately before the node that is `n` from the end.

## Other Approaches
- Brute Force: Stores all nodes in an array and removes the node at `len(nodes) - n`. This uses O(N) space.
- Iteration (Two Pass): Counts the total length first, then traverses again to remove the target node. This uses O(1) space but requires two passes.
- Recursion: Traverses to the end and counts backward during unwinding. This uses O(N) recursion stack space.

## Complexity
Time: O(N)
Space: O(1)

## Mistakes / Edge Cases
- Use a dummy node to handle removing the head.
- Move `right` exactly `n` steps before moving both pointers.
- Return the updated head with `dummy.next`.
