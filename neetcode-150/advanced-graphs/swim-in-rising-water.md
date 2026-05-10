# Swim In Rising Water

Question Link: https://neetcode.io/problems/swim-in-rising-water/question
Solution Link: https://neetcode.io/solutions/swim-in-rising-water

## Pattern
Dijkstra's Algorithm

## Core Idea
The cost of a path is the maximum elevation on that path, so use Dijkstra with `timeSoFar = max(previousTime, currentCellHeight)` and minimize that value.

## When To Use This Pattern
Use this when a path cost is defined by the worst edge or node seen so far rather than a sum of weights.

## Algorithm
1. Use a min-heap storing `(timeSoFar, r, c)`.
2. Start with `(grid[0][0], 0, 0)`.
3. Pop the state with the smallest `timeSoFar`.
4. If it is the destination, return `timeSoFar`.
5. For each valid unvisited neighbor, compute `newTime = max(timeSoFar, grid[nr][nc])`.
6. Push that neighbor state into the heap.
7. Mark cells visited once processed.

## Why This Works
Dijkstra still applies when the path cost is monotonic under extension. Here, extending a path only increases or keeps the maximum height seen, so the first time a cell is popped is its optimal minimum required time.

## Other Approaches
- Brute Force: Try every path and minimize the maximum height encountered.
- Depth First Search: Test reachability for each water level one by one.
- Binary Search + DFS: Binary search the smallest water level `t` for which the destination becomes reachable.
- Kruskal's Algorithm: Open cells in height order and union reachable neighbors.

## Complexity
Time: O(n^2 log n)
Space: O(n^2)

## Mistakes / Edge Cases
- Time is not step count; it is the maximum elevation on the chosen path.
- The start and end cell heights both matter.
- In binary-search variants, visited state must be reset between threshold checks.

