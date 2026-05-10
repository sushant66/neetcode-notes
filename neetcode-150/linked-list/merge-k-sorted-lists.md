# Merge K Sorted Lists

Question Link: https://neetcode.io/problems/merge-k-sorted-linked-lists/question
Solution Link: https://neetcode.io/solutions/merge-k-sorted-lists

## Pattern
Divide And Conquer / Iterative Pairwise Merge

## Core Idea
Repeatedly merge lists in pairs until only one sorted list remains.

## When To Use This Pattern
Use this when many sorted linked lists can be reduced by repeatedly applying merge-two-sorted-lists.

## Algorithm
1. If `lists` is empty, return null.
2. While more than one list remains, create `mergedLists`.
3. Iterate through `lists` in steps of two.
4. Merge each pair with the standard merge-two-lists routine.
5. If a list has no pair, merge it with null.
6. Replace `lists` with `mergedLists`.
7. Return the only remaining list.

## Why This Works
Pairwise merging keeps the merge depth balanced. Each node participates in one merge per level, and there are about `log k` levels.

## Other Approaches
- Brute Force: Collects all values, sorts them, and builds a new linked list. This costs O(n log n) time and O(n) space.
- Iteration: Repeatedly scans all list heads to choose the smallest current node. This costs O(n * k) time.
- Merge Lists One By One: Merges the running result with each next list. This also costs O(n * k) time.
- Heap: Pushes current heads into a min-heap, repeatedly pops the smallest, and pushes its next node. This runs in O(n log k) time with O(k) space.
- Divide And Conquer (Recursion): Recursively splits the list array and merges halves. This runs in O(n log k) time with O(log k) recursion space.

## Complexity
Time: O(n log k)
Space: O(k)

## Mistakes / Edge Cases
- Handle empty lists inside the input array.
- Advance the pointer of the chosen list after selecting a node.
- Use a min-heap comparator when using the heap approach.
- Use a dummy node for building merged lists.
- Avoid overwriting the input list array incorrectly during merging.
