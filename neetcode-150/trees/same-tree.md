# Same Tree

Question Link: https://neetcode.io/problems/same-binary-tree/question
Solution Link: https://neetcode.io/solutions/same-tree

## Pattern
Depth First Search

## Core Idea
Two trees are the same only if corresponding nodes are both null, or both non-null with the same value and matching left and right subtrees.

## When To Use This Pattern
Use this when two tree structures must be compared node-by-node.

## Algorithm
1. If both nodes are null, return `true`.
2. If one is null and the other is not, return `false`.
3. If the values differ, return `false`.
4. Recursively compare the left subtrees.
5. Recursively compare the right subtrees.
6. Return true only if both subtree comparisons succeed.

## Why This Works
Structural equality for binary trees is defined recursively. Each pair of nodes must match in value and in both child positions.

## Other Approaches
- Breadth First Search: Traverses both trees level by level in parallel and compares corresponding nodes iteratively.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Treat null vs non-null nodes as an immediate mismatch.
- Compare node references structurally, not just by values.

