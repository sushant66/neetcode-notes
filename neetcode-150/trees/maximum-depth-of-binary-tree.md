# Maximum Depth of Binary Tree

Question Link: https://neetcode.io/problems/depth-of-binary-tree/question
Solution Link: https://neetcode.io/solutions/maximum-depth-of-binary-tree

## Pattern
Recursive DFS

## Core Idea
The depth of a node is `1 + max(depth(left), depth(right))`, with an empty tree having depth `0`.

## When To Use This Pattern
Use this when a tree answer depends on combining results from the left and right subtrees.

## Algorithm
1. If `root` is null, return `0`.
2. Recursively compute the depth of `root.left`.
3. Recursively compute the depth of `root.right`.
4. Return `1 + max(leftDepth, rightDepth)`.

## Why This Works
The deepest path from a node must continue into either the left or right subtree. Taking the larger subtree depth and adding the current node gives the full depth.

## Other Approaches
- Iterative DFS (Stack): Stores `(node, depth)` pairs in a stack and updates the maximum depth as nodes are popped.
- Breadth First Search: Processes the tree level by level and counts how many levels exist.

## Complexity
Time: O(n)
Space: O(h), where `h` is the tree height

## Mistakes / Edge Cases
- Distinguish depth counting from height conventions consistently.
- Return `0` for an empty tree.

