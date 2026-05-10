# Lowest Common Ancestor of a Binary Search Tree

Question Link: https://neetcode.io/problems/lowest-common-ancestor-in-binary-search-tree/question
Solution Link: https://neetcode.io/solutions/lowest-common-ancestor-of-a-binary-search-tree

## Pattern
Iteration / BST Property

## Core Idea
Use BST ordering to move left or right until the current node splits the paths to `p` and `q`, or matches one of them.

## When To Use This Pattern
Use this when ancestor search can be narrowed by BST value ordering.

## Algorithm
1. Start at `root`.
2. If both `p` and `q` are smaller than `root`, move to `root.left`.
3. If both are larger than `root`, move to `root.right`.
4. Otherwise, return the current node.

## Why This Works
In a BST, all values in the left subtree are smaller and all values in the right subtree are larger. The first node where `p` and `q` stop being on the same side is their lowest common ancestor.

## Other Approaches
- Recursion: Uses the same BST comparisons recursively and returns when the split point is found.

## Complexity
Time: O(h)
Space: O(1)

## Mistakes / Edge Cases
- Use BST ordering instead of generic tree traversal.
- Keep the comparison logic consistent for values on both sides.

