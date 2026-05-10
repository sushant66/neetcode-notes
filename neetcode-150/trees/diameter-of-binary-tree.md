# Diameter of Binary Tree

Question Link: https://neetcode.io/problems/binary-tree-diameter/question
Solution Link: https://neetcode.io/solutions/diameter-of-binary-tree

## Pattern
Depth First Search

## Core Idea
For each node, compute the left height and right height. Their sum is the diameter through that node, while the DFS returns height upward.

## When To Use This Pattern
Use this when a tree-wide answer depends on a local combination of left and right subtree information.

## Algorithm
1. Run DFS from the root.
2. For each node, recursively compute the height of the left subtree.
3. Recursively compute the height of the right subtree.
4. Update the global diameter with `leftHeight + rightHeight`.
5. Return `1 + max(leftHeight, rightHeight)` as the node’s height.
6. Return the maximum diameter found.

## Why This Works
Any longest path through a node uses the deepest path in its left subtree and the deepest path in its right subtree. DFS can compute both heights and update the best diameter in one traversal.

## Other Approaches
- Brute Force: For every node, computes left and right heights separately and compares that path with diameters from subtrees. This costs O(n^2).
- Iterative DFS: Simulates postorder processing with an explicit stack and stores subtree heights to update the diameter iteratively.

## Complexity
Time: O(n)
Space: O(h), where `h` is the tree height

## Mistakes / Edge Cases
- The DFS should return height, not diameter.
- The longest path does not have to go through the root.
