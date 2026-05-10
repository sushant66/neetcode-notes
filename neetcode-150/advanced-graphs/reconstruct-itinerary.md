# Reconstruct Itinerary

Question Link: https://neetcode.io/problems/reconstruct-flight-path/question
Solution Link: https://neetcode.io/solutions/reconstruct-itinerary

## Pattern
Hierholzer's Algorithm

## Core Idea
Treat the tickets as a directed Eulerian path problem, always consume the lexicographically smallest available edge, and build the route in reverse during backtracking.

## When To Use This Pattern
Use this when every edge must be used exactly once and the graph structure matches an Eulerian path setup.

## Algorithm
1. Sort tickets in reverse lexicographical order.
2. Build an adjacency list so the smallest destination can be popped last.
3. Run DFS from `JFK`.
4. While the current airport has outgoing edges, pop one destination and DFS into it.
5. When no outgoing edges remain, append the current airport to the result.
6. Reverse the result at the end.

## Why This Works
Hierholzer’s algorithm constructs an Eulerian path by exhausting edges before recording nodes. Sorting the adjacency order ensures the resulting reversed path is lexicographically smallest.

## Other Approaches
- Depth First Search: Try destinations in sorted order with full backtracking, undoing flights when a path fails. This works but is more expensive than Hierholzer’s approach.
- Hierholzer's Algorithm (Iteration): Simulate the same postorder traversal with an explicit stack instead of recursion.

## Complexity
Time: O(E log E)
Space: O(E)

## Mistakes / Edge Cases
- The path must start from `JFK`.
- Each ticket is single-use, so edges must be removed as they are consumed.
- With Hierholzer, the built result is reversed and must be flipped at the end.

