# Copy List With Random Pointer

Question Link: https://neetcode.io/problems/copy-linked-list-with-random-pointer/question
Solution Link: https://neetcode.io/solutions/copy-list-with-random-pointer

## Pattern
Space Optimized Pointer Manipulation

## Core Idea
Temporarily use each original node's `random` pointer to store its copied node, then repair copied random pointers and restore the original list.

## When To Use This Pattern
Use this when copying a random-pointer linked list while avoiding an extra hash map.

## Algorithm
1. If `head` is null, return null.
2. For each original node, create a copy.
3. Store the copy in the original node's `random` pointer, and store the old random pointer in the copy's `next`.
4. Traverse again and set each copied node's random pointer using the stored old random pointer.
5. Traverse again to restore each original random pointer.
6. Connect copied nodes through their `next` pointers.
7. Return the copied head.

## Why This Works
Each original node temporarily points directly to its copy, so copied nodes can be found without a hash map. The old random pointer is preserved in the copy's `next` until the copied random pointers are fixed.

## Other Approaches
- Recursion + Hash Map: Recursively copies `next` and `random`, using a map to avoid duplicate copies. This uses O(n) space.
- Hash Map (Two Pass): First maps every original node to a copy, then assigns `next` and `random` in a second pass. This is simple but uses O(n) space.
- Hash Map (One Pass): Uses a map that creates copy nodes on access, filling values and pointers in one traversal. This still uses O(n) space.
- Space Optimized - I: Interleaves copied nodes inside the original `next` chain, assigns random pointers, then unweaves both lists. This uses O(1) extra space.

## Complexity
Time: O(n)
Space: O(1) extra space; O(n) for the output

## Mistakes / Edge Cases
- Do not create multiple copies of the same original node.
- Handle null random pointers.
- Restore the original list when using space-optimized approaches.
