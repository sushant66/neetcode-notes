# Merge Two Sorted Lists

Question Link: https://neetcode.io/problems/merge-two-sorted-linked-lists/question
Solution Link: https://neetcode.io/solutions/merge-two-sorted-lists

## Pattern
Iteration / Dummy Node

## Core Idea
Build the merged list by repeatedly attaching the smaller current node from `list1` or `list2`.

## When To Use This Pattern
Use this when merging sorted linked lists while preserving sorted order.

## Algorithm
1. Create a dummy node and a `node` pointer.
2. While both lists are non-empty, compare their current values.
3. Attach the smaller node to `node.next`.
4. Move forward in the chosen list.
5. Move `node` forward.
6. Attach the remaining non-empty list.
7. Return `dummy.next`.

## Why This Works
Because both lists are sorted, the smaller current head must be the next node in the merged list. A dummy node avoids special handling for the first node.

## Other Approaches
- Recursion: Picks the smaller head node and recursively merges the rest. This is clean but uses O(n + m) recursion stack space.

## Complexity
Time: O(n + m)
Space: O(1)

## Mistakes / Edge Cases
- Handle empty input lists.
- Attach the remaining nodes after one list becomes empty.
