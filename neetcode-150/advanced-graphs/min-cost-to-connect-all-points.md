# Min Cost to Connect All Points

Question Link: https://neetcode.io/problems/min-cost-to-connect-points/question
Solution Link: https://neetcode.io/solutions/min-cost-to-connect-all-points

## Pattern
Prim's Algorithm

## Core Idea
Grow the minimum spanning tree one point at a time, always connecting the closest unvisited point to the current MST and updating best-known distances on the fly.

## When To Use This Pattern
Use this when all nodes must be connected with minimum total cost and building all edges explicitly would be too expensive.

## Algorithm
1. Keep `visit[i]` for whether point `i` is already in the MST.
2. Keep `dist[i]` as the cheapest known cost to connect point `i` to the current MST.
3. Start from node `0`.
4. Mark the current node visited.
5. For every unvisited point, compute its Manhattan distance from the current node and update `dist[i]`.
6. Choose the unvisited point with the smallest `dist[i]` as the next node.
7. Add that distance to the answer and continue until `n - 1` edges are added.

## Why This Works
Prim’s algorithm always extends the current spanning tree with the cheapest valid edge crossing from the visited set to an unvisited node, which produces an MST.

## Other Approaches
- Kruskal's Algorithm: Generate all edges, sort them by Manhattan distance, and use Union-Find to add non-cycle edges.
- Prim's Algorithm: Build the full adjacency structure first and use a min-heap to pull the next cheapest edge.

## Complexity
Time: O(n^2)
Space: O(n)

## Mistakes / Edge Cases
- The problem uses Manhattan distance, not Euclidean distance.
- Do not create self-loops when generating candidate edges in other approaches.
- Stop once `n - 1` edges have been added to the MST.

