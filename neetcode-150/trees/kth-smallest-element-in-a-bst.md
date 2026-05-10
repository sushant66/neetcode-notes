# Kth Smallest Element In a Bst

Question Link: https://neetcode.io/problems/kth-smallest-integer-in-bst/question
Solution Link: https://neetcode.io/solutions/kth-smallest-element-in-a-bst

## Pattern
Iterative Inorder Traversal

## Core Idea
Inorder traversal of a BST visits nodes in sorted order, so the k-th visited node is the k-th smallest.

## When To Use This Pattern
Use this when BST ordering makes inorder traversal equivalent to sorted order.

## Algorithm
1. Initialize an empty stack and `curr = root`.
2. Push all left descendants onto the stack.
3. Pop the top node and decrement `k`.
4. If `k == 0`, return that node’s value.
5. Move to the popped node’s right child.
6. Repeat until the answer is found.

## Why This Works
BST inorder traversal processes values from smallest to largest. Counting visits directly identifies the k-th smallest.

## Other Approaches
- Recursive Inorder: Traverses left, node, right recursively and counts visited nodes.
- Full Inorder Collection: Stores the inorder traversal in an array and returns the k-th entry.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Remember inorder order is left, node, right.
- Only decrement `k` when a node is actually visited.

