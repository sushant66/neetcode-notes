# Balanced Binary Tree

Question Link: https://neetcode.io/problems/balanced-binary-tree/question
Solution Link: https://neetcode.io/solutions/balanced-binary-tree

## Pattern
Depth First Search

## Core Idea
During DFS, compute subtree heights and detect imbalance at the same time instead of recomputing heights for every node.

## When To Use This Pattern
Use this when balance or validity depends on subtree heights and repeated height computation would be wasteful.

## Algorithm
1. Run DFS on the tree.
2. For each node, compute the height of the left subtree.
3. Compute the height of the right subtree.
4. If the height difference is greater than `1`, mark the tree as unbalanced.
5. Return `1 + max(leftHeight, rightHeight)` upward.
6. Return whether the tree stayed balanced.

## Why This Works
Every node needs both subtree heights to check the balance condition. A postorder DFS computes those heights exactly when they are needed.

## Other Approaches
- Brute Force: For every node, computes the heights of both subtrees and then recursively checks both children. This works but costs O(n^2).

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Distinguish the middle/height logic from the brute-force repeated height calculation.
- Empty trees are balanced.

