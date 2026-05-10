# Max Area of Island

Question Link: https://neetcode.io/problems/max-area-of-island/question
Solution Link: https://neetcode.io/solutions/max-area-of-island

## Pattern
Depth First Search

## Core Idea
Run DFS from each land cell and return the size of its connected component, then keep the maximum area seen.

## When To Use This Pattern
Use this when a grid problem asks for the size of the largest 4-directionally connected component.

## Algorithm
1. Traverse all cells.
2. For each unvisited land cell, run DFS to compute the island area.
3. In DFS, stop on out-of-bounds, water, or visited cells.
4. Mark the cell visited.
5. Return `1 +` the areas from the 4 neighbors.
6. Update the global maximum with each DFS result.

## Why This Works
DFS visits each island cell exactly once and sums all cells in the same connected component, so the returned size is the island’s area.

## Other Approaches
- Breadth First Search: Explore an island with a queue and count cells as they are discovered.
- Disjoint Set Union: Union adjacent land cells and track the largest component size.

## Complexity
Time: O(m * n)
Space: O(m * n)

## Mistakes / Edge Cases
- Mark cells visited before exploring neighbors.
- In BFS, count cells when they are enqueued and marked, not later.
- Diagonals do not connect islands.

