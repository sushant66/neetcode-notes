# Reverse Nodes In K Group

Question Link: https://neetcode.io/problems/reverse-nodes-in-k-group/question
Solution Link: https://neetcode.io/solutions/reverse-nodes-in-k-group

## Pattern
Iteration / Linked List Group Reversal

## Core Idea
Find each full group of `k` nodes, reverse that segment in-place, reconnect it, and leave any remaining fewer-than-k nodes unchanged.

## When To Use This Pattern
Use this when linked list nodes must be reversed in fixed-size groups while preserving leftover nodes.

## Algorithm
1. Create a dummy node pointing to `head`.
2. Set `groupPrev = dummy`.
3. Find the `k`th node from `groupPrev`.
4. If there are fewer than `k` nodes, stop.
5. Set `groupNext = kth.next`.
6. Reverse nodes from `groupPrev.next` up to before `groupNext`.
7. Connect `groupPrev.next` to `kth`.
8. Move `groupPrev` to the original first node of the group.
9. Repeat and return `dummy.next`.

## Why This Works
Each full group is isolated by its `k`th node and `groupNext`. Reversing pointers within that boundary and reconnecting through `groupPrev` preserves the rest of the list.

## Other Approaches
- Recursion: Checks whether a full group of `k` exists, recursively processes the rest, then reverses the current group and connects it to the processed remainder. This uses recursion stack space.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- Leave remaining nodes unchanged when fewer than `k` remain.
- Reconnect the reversed group back to the rest of the list.
- Save the original first node because it becomes the previous node for the next group.
- Count exactly `k` nodes before reversing.
- Use a dummy node to avoid special-casing the head.
