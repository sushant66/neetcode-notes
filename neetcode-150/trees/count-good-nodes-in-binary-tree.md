# Count Good Nodes In Binary Tree

Question Link: https://neetcode.io/problems/count-good-nodes-in-binary-tree/question
Solution Link: https://neetcode.io/solutions/count-good-nodes-in-binary-tree

## Pattern
Depth First Search

## Core Idea
Carry the maximum value seen so far on the path from the root. A node is good if its value is at least that maximum.

## When To Use This Pattern
Use this when each node decision depends on path state inherited from ancestors.

## Algorithm
1. Start DFS at the root with `maxSoFar = root.val`.
2. At each node, check whether `node.val >= maxSoFar`.
3. Count the node if it is good.
4. Update `maxSoFar = max(maxSoFar, node.val)`.
5. Recurse into the left and right children.
6. Return the total count.

## Why This Works
The definition of a good node depends only on the maximum ancestor value along its root-to-node path. DFS can pass that path state downward.

## Other Approaches
- Iterative DFS: Uses an explicit stack of `(node, maxSoFar)` pairs.
- Breadth First Search: Stores `(node, maxSoFar)` in a queue and counts good nodes level by level.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Update the path maximum before recursing to children.
- Start with the root’s value as the initial maximum.

