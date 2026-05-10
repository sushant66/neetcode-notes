# Number of Islands

Question Link: https://neetcode.io/problems/count-number-of-islands/question
Solution Link: https://neetcode.io/solutions/number-of-islands

## Pattern
Depth First Search

## Core Idea
Scan the grid, and whenever unvisited land is found, run DFS to sink that whole island so it gets counted only once.

## When To Use This Pattern
Use this when a grid problem asks for the number of connected components under 4-directional adjacency.

## Algorithm
1. Traverse every cell in the grid.
2. When a `'1'` cell is found, increment the island count.
3. Run DFS from that cell.
4. In DFS, stop on out-of-bounds or water.
5. Mark the current land cell as water.
6. Recurse in the 4 directions.

## Why This Works
Each DFS wipes out exactly one connected land component. Since every island is started once and then fully marked, the count matches the number of islands.

## Other Approaches
- Breadth First Search: Use a queue to visit and sink all land cells in an island level by level.
- Disjoint Set Union: Treat land cells as nodes and union adjacent land cells, decreasing the island count on successful merges.

## Complexity
Time: O(m * n)
Space: O(m * n)

## Mistakes / Edge Cases
- Mark land as visited before exploring further.
- Count islands only when starting a new traversal, not for every land cell.
- Only horizontal and vertical neighbors count.

