# Binary Tree Level Order Traversal

Question Link: https://neetcode.io/problems/level-order-traversal-of-binary-tree/question
Solution Link: https://neetcode.io/solutions/binary-tree-level-order-traversal

## Pattern
Breadth First Search

## Core Idea
Process the tree level by level with a queue, collecting all nodes currently in the queue as one level before moving to the next.

## When To Use This Pattern
Use this when output or computation is naturally grouped by tree depth levels.

## Algorithm
1. If `root` is null, return `[]`.
2. Initialize a queue with `root`.
3. While the queue is not empty, record the current queue size.
4. Pop exactly that many nodes to form one level.
5. Append their children to the queue.
6. Add the level values to the result.
7. Return the result.

## Why This Works
At the start of each BFS round, the queue contains exactly the nodes for one depth level. Processing that fixed count preserves level boundaries.

## Other Approaches
- Depth First Search: Traverses recursively while passing the current level index and appending values into the corresponding result list.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Snapshot the queue length before processing a level.
- Handle an empty tree before accessing `root`.

