# Binary Tree Maximum Path Sum

Question Link: https://neetcode.io/problems/binary-tree-maximum-path-sum/question
Solution Link: https://neetcode.io/solutions/binary-tree-maximum-path-sum

## Pattern
Depth First Search

## Core Idea
At each node, compute the best downward path contribution from the left and right subtrees, but update a global answer with the full path through the node.

## When To Use This Pattern
Use this when a tree path answer needs both a global best path and a local contribution returned upward.

## Algorithm
1. Run DFS on the tree.
2. For each node, recursively compute the best contribution from the left and right children.
3. Ignore negative contributions by clamping them to `0`.
4. Update the global maximum with `node.val + left + right`.
5. Return `node.val + max(left, right)` to the parent.

## Why This Works
The best path through a node may use both children, but a parent can continue through only one side. DFS separates those two roles: update global path and return one-sided contribution.

## Other Approaches
- Brute Force: Tries path combinations from many nodes and recomputes path sums repeatedly.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Do not return both left and right branches upward.
- Negative child paths should not reduce the contribution to the parent.

