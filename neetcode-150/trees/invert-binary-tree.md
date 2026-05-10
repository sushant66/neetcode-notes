# Invert Binary Tree

Question Link: https://neetcode.io/problems/invert-a-binary-tree/question
Solution Link: https://neetcode.io/solutions/invert-binary-tree

## Pattern
Depth First Search

## Core Idea
Swap the left and right child of every node, then continue the same process on both subtrees.

## When To Use This Pattern
Use this when every node in a binary tree needs the same local pointer change applied recursively.

## Algorithm
1. If `root` is null, return null.
2. Swap `root.left` and `root.right`.
3. Recursively invert the new left subtree.
4. Recursively invert the new right subtree.
5. Return `root`.

## Why This Works
Every subtree is itself a binary tree. Swapping the children at each node and recursing mirrors the entire structure.

## Other Approaches
- Breadth First Search: Uses a queue, swaps each node’s children level by level, and pushes children into the queue.
- Iterative DFS: Uses an explicit stack, swaps each popped node, and pushes children onto the stack.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Handle a null root first.
- After swapping, recurse or push the swapped children, not stale references.
- In iterative approaches, push children after the swap.

