# Reverse Linked List

Question Link: https://neetcode.io/problems/reverse-a-linked-list/question
Solution Link: https://neetcode.io/solutions/reverse-linked-list

## Pattern
Iteration / Pointer Reversal

## Core Idea
Walk through the list and reverse each node's `next` pointer to point to the previous node.

## When To Use This Pattern
Use this when linked list pointers must be redirected in-place while preserving access to the remaining list.

## Algorithm
1. Set `prev = null` and `curr = head`.
2. While `curr` exists, save `curr.next` in `temp`.
3. Set `curr.next = prev`.
4. Move `prev` to `curr`.
5. Move `curr` to `temp`.
6. Return `prev` as the new head.

## Why This Works
`prev` always points to the already reversed part, while `curr` points to the unreversed part. Saving `temp` keeps access to the rest of the list before changing `curr.next`.

## Other Approaches
- Recursion: Recursively reverses the rest of the list, then points `head.next.next` back to `head`. This uses O(n) recursion stack space.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- Save the next node before changing `curr.next`.
- In the recursive approach, set the original head's `next` to `null` to avoid a cycle.
