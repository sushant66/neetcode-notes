# Rotting Oranges

Question Link: https://neetcode.io/problems/rotting-fruit/question
Solution Link: https://neetcode.io/solutions/rotting-oranges

## Pattern
Multi Source BFS

## Core Idea
All rotten oranges spread rot simultaneously, so BFS from every rotten orange at once gives the minimum minutes by BFS layers.

## When To Use This Pattern
Use this when multiple active sources expand through an unweighted grid over discrete time steps.

## Algorithm
1. Add all rotten oranges to a queue.
2. Count how many fresh oranges exist.
3. While the queue is not empty and fresh oranges remain:
4. Process one BFS level as one minute.
5. For each rotten orange, rot any fresh 4-directional neighbors, decrement fresh count, and enqueue them.
6. Increment time after finishing the level.
7. Return `time` if no fresh oranges remain, else `-1`.

## Why This Works
Each BFS layer represents one minute of simultaneous spread. The first time a fresh orange is reached is the earliest minute it can rot.

## Other Approaches
- Breadth First Search (No Queue): Simulate BFS in-place by marking newly rotten oranges with a temporary value and converting them after each minute.

## Complexity
Time: O(m * n)
Space: O(m * n)

## Mistakes / Edge Cases
- Initialize BFS with all rotten oranges, not just one.
- Track the fresh count so unreachable fresh oranges can return `-1`.
- Increment time per BFS level, not per orange.

