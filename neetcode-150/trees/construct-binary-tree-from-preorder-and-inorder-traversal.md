# Construct Binary Tree From Preorder And Inorder Traversal

Question Link: https://neetcode.io/problems/binary-tree-from-preorder-and-inorder-traversal/question
Solution Link: https://neetcode.io/solutions/construct-binary-tree-from-preorder-and-inorder-traversal

## Pattern
Recursion + Hash Map

## Core Idea
Preorder gives the root first, and inorder splits the left and right subtrees. A hashmap of inorder positions lets recursion build subtrees quickly.

## When To Use This Pattern
Use this when one traversal identifies roots and another traversal identifies subtree boundaries.

## Algorithm
1. Build a map from inorder value to inorder index.
2. Maintain a preorder index for the next root value.
3. Recursively build a subtree from an inorder range `[l, r]`.
4. If the range is empty, return null.
5. Take the current preorder value as the root.
6. Split the inorder range at that root’s index.
7. Recursively build the left subtree, then the right subtree.
8. Return the root.

## Why This Works
Preorder always chooses the current root first, while inorder tells exactly which nodes belong to the left and right subtrees.

## Other Approaches
- Brute Force: Repeatedly searches for root positions in the inorder array without a hashmap.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Keep preorder index movement synchronized with recursion.
- Use inorder boundaries correctly when splitting left and right subtrees.

