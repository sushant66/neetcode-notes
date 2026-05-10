# Reorder List

Question Link: https://neetcode.io/problems/reorder-linked-list/question
Solution Link: https://neetcode.io/solutions/reorder-list

## Pattern
Fast And Slow Pointers + Reverse And Merge

## Core Idea
Find the middle, reverse the second half, then merge the first half and reversed second half one node at a time.

## When To Use This Pattern
Use this when the target order alternates nodes from the front and back of a linked list.

## Algorithm
1. Use slow and fast pointers to find the middle.
2. Split the list by setting `slow.next = None`.
3. Reverse the second half.
4. Set `first = head` and `second = reversed_second_half`.
5. While `second` exists, save both next pointers.
6. Link `first.next` to `second`, then `second.next` to the saved first next node.
7. Move both pointers forward.

## Why This Works
After reversing the second half, the list's back nodes are available in the order needed for interleaving with the front half.

## Other Approaches
- Brute Force: Stores all nodes in an array, then links nodes from the front and back with two pointers. This is simple but uses O(n) space.
- Recursion: Recurses to the end and links back nodes with front nodes during unwinding. This avoids an array but uses O(n) recursion stack space.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- Initialize slow and fast pointers correctly when finding the middle.
- Disconnect the two halves before reversing.
- Save next pointers before rewiring during merge.
