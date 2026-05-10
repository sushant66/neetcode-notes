# Network Delay Time

Question Link: https://neetcode.io/problems/network-delay-time/question
Solution Link: https://neetcode.io/solutions/network-delay-time

## Pattern
Dijkstra's Algorithm

## Core Idea
Use a min-heap to always expand the currently closest node; the last finalized shortest path time is the answer if all nodes are reachable.

## When To Use This Pattern
Use this when a weighted directed graph has non-negative edges and you need shortest travel time from one source to all nodes.

## Algorithm
1. Build an adjacency list from `times`.
2. Initialize a min-heap with `(0, k)`.
3. Keep a visited set of finalized nodes.
4. Repeatedly pop the node with the smallest current time.
5. If already visited, skip it.
6. Mark it visited and update the current answer time.
7. Push all unvisited neighbors with accumulated travel times.
8. If all `n` nodes are visited, return the last popped time; otherwise return `-1`.

## Why This Works
Dijkstra’s algorithm finalizes shortest paths in non-decreasing order of distance. The maximum finalized distance is the time when the last reachable node gets the signal.

## Other Approaches
- Depth First Search: Explore all weighted paths and prune when a path is already worse than the best known time for a node.
- Floyd Warshall Algorithm: Compute all-pairs shortest paths, then read the source row.
- Bellman Ford Algorithm: Relax all edges for `n - 1` rounds.
- Shortest Path Faster Algorithm: Queue only nodes whose distances improve.

## Complexity
Time: O(E log V)
Space: O(V + E)

## Mistakes / Edge Cases
- Return `-1` if any node is unreachable.
- Keep node indexing consistent because the graph is 1-based.
- In Dijkstra, skip nodes once their shortest time is finalized.

