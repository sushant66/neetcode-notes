# Binary Tree Right Side View

Question Link: https://neetcode.io/problems/binary-tree-right-side-view/question
Solution Link: https://neetcode.io/solutions/binary-tree-right-side-view

## Pattern
Breadth First Search

## Core Idea
Use level-order traversal and record the last node seen at each level.

## When To Use This Pattern
Use this when the answer needs one representative node per level based on horizontal view.

## Algorithm
1. If `root` is null, return `[]`.
2. Initialize a queue with `root`.
3. While the queue is not empty, process one level at a time.
4. For each level, pop nodes in queue order.
5. Append children for the next level.
6. After finishing the level, record the value of the last node processed.
7. Return the collected values.

## Why This Works
The rightmost visible node at each depth is the last node encountered in that BFS level.

## Other Approaches
- Depth First Search: Traverses right-first and records the first node seen at each depth.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Record one value per level, not every node.
- Keep the level boundary handling correct.

