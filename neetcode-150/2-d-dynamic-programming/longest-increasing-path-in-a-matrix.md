# Longest Increasing Path In a Matrix

Question Link: https://neetcode.io/problems/longest-increasing-path-in-matrix/
Solution Link: https://neetcode.io/solutions/longest-increasing-path-in-a-matrix

## Pattern
Topological Sort (Kahn's Algorithm)

## Core Idea
Treat the matrix as a DAG with edges from smaller cells to larger neighboring cells. NeetCode’s optimal solution uses Kahn’s Algorithm and counts BFS levels, where each level corresponds to one step in the increasing path length.

## When To Use This Pattern
Use this when transitions are strictly increasing, which makes the graph acyclic and allows longest-path reasoning through topological order.

## Algorithm
1. Build indegrees for every cell based on smaller neighboring cells pointing into larger ones.
2. Add all indegree-0 cells to a queue.
3. Process the queue level by level.
4. For each cell, reduce the indegree of larger neighbors reachable from it.
5. When a neighbor’s indegree becomes `0`, push it into the queue.
6. Count how many BFS layers are processed and return that count.

## Why This Works
Strictly increasing moves prevent cycles, so the matrix graph is a DAG. Kahn’s Algorithm removes nodes in topological layers, and the number of layers is the length of the longest increasing path.

## Other Approaches
- Recursion: Start from every cell and recursively explore all increasing moves in four directions.
- Dynamic Programming (Top-Down): Use DFS with memoization so the best path starting from each cell is computed once and reused.

## Complexity
Time: O(m∗n)
Space: O(m∗n)

## Mistakes / Edge Cases
- Compare values directly instead of relying on a visited array alone.
- The best path can start at any cell, not just one corner.
- Memoization or graph state must be keyed by the cell position.
- The inequality must stay strictly increasing.
- Handle tiny matrices cleanly.
