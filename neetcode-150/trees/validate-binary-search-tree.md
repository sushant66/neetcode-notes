# Validate Binary Search Tree

Question Link: https://neetcode.io/problems/valid-binary-search-tree/question
Solution Link: https://neetcode.io/solutions/validate-binary-search-tree

## Pattern
Depth First Search / Bounds

## Core Idea
Each node must lie strictly between a lower and upper bound inherited from its ancestors.

## When To Use This Pattern
Use this when BST validity depends on constraints carried down from ancestor nodes, not just parent-child comparisons.

## Algorithm
1. Run DFS with parameters `(node, low, high)`.
2. If the node is null, return `true`.
3. If `node.val` is not strictly between `low` and `high`, return `false`.
4. Recurse on the left child with upper bound `node.val`.
5. Recurse on the right child with lower bound `node.val`.
6. Return true only if both subtrees are valid.

## Why This Works
Every BST node is constrained by all ancestors, not only its direct parent. Passing bounds downward preserves those constraints exactly.

## Other Approaches
- Brute Force: Checks subtree min/max conditions repeatedly from each node.
- Inorder Traversal: Validates that inorder traversal is strictly increasing.
- Iterative Inorder: Uses an explicit stack to perform the same increasing-order check without recursion.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Use strict inequalities for BST validity.
- Propagate ancestor bounds, not just local parent comparisons.

