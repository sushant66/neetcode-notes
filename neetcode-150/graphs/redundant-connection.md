# Redundant Connection

Question Link: https://neetcode.io/problems/redundant-connection/question
Solution Link: https://neetcode.io/solutions/redundant-connection

## Pattern
Depth First Search / Cycle Detection

## Core Idea
Build the graph once, find the unique cycle, then scan edges in reverse and return the last edge whose endpoints both lie on that cycle.

## When To Use This Pattern
Use this when an undirected graph is almost a tree and exactly one extra edge creates a single cycle.

## Algorithm
1. Build the full undirected adjacency list.
2. Run DFS once to detect the cycle.
3. While unwinding recursion, record every node on that cycle.
4. Scan the input edges from the end.
5. Return the first edge whose two endpoints are both cycle nodes.

## Why This Works
The graph contains exactly one cycle. Any removable redundant edge must be on that cycle, and scanning from the back enforces the “last in input” rule.

## Other Approaches
- Cycle Detection (DFS): Add edges one by one and run DFS after each insertion to find the first edge that creates a cycle.
- Topological trimming: Repeatedly peel leaves until only cycle nodes remain.

## Complexity
Time: O(V + E)
Space: O(V + E)

## Mistakes / Edge Cases
- For DFS-based cycle finding, remember the graph is undirected.
- Skip the parent edge during DFS to avoid false cycle detection.
- The required answer is the last valid removable cycle edge in the input.

