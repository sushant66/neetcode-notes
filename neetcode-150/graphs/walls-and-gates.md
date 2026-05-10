# Walls And Gates

Question Link: https://neetcode.io/problems/islands-and-treasure/question
Solution Link: https://neetcode.io/solutions/walls-and-gates

## Pattern
Multi Source BFS

## Core Idea
Start BFS from all treasure cells at once so each empty room gets filled when first reached, which is its shortest distance to any treasure.

## When To Use This Pattern
Use this when multiple sources spread through an unweighted grid and each cell needs distance to the nearest source.

## Algorithm
1. Put all treasure cells (`0`) into a queue.
2. Mark them visited.
3. Run BFS level by level with `dist`.
4. For each popped cell, set its grid value to `dist`.
5. Add valid unvisited non-wall neighbors to the queue.
6. Increment `dist` after each BFS layer.

## Why This Works
BFS explores in increasing distance order. Since all treasures start together, the first time a room is reached is from its nearest treasure.

## Other Approaches
- Brute Force (Backtracking): For each empty room, run DFS to search all paths to a treasure.
- Breadth First Search: Run BFS separately from each empty room to find its nearest treasure.

## Complexity
Time: O(m * n)
Space: O(m * n)

## Mistakes / Edge Cases
- Do not start BFS from each empty room; start from all treasures together.
- Walls are never enqueued or updated.
- Update distance when a cell is first discovered in BFS order.

