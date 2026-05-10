# Number of Connected Components In An Undirected Graph

Question Link: https://neetcode.io/problems/count-connected-components/question
Solution Link: https://neetcode.io/solutions/number-of-connected-components-in-an-undirected-graph

## Pattern
Depth First Search

## Core Idea
Each time DFS starts from an unvisited node, it visits one whole connected component, so the number of such starts is the answer.

## When To Use This Pattern
Use this when an undirected graph must be partitioned into connected groups.

## Algorithm
1. Build an undirected adjacency list.
2. Keep a visited array.
3. Iterate through all nodes.
4. If a node is unvisited, run DFS from it and mark its entire component.
5. Increment the component count each time DFS starts from a new node.

## Why This Works
DFS reaches all nodes in the same connected component. Starting DFS only from unvisited nodes counts each component exactly once.

## Other Approaches
- Breadth First Search: Use a queue to visit all nodes in one component from an unvisited start node.
- Disjoint Set Union: Start with `n` components and decrement the count each time a union merges two previously separate sets.

## Complexity
Time: O(V + E)
Space: O(V + E)

## Mistakes / Edge Cases
- Isolated nodes still count as components.
- Add each undirected edge in both directions.
- Mark nodes visited when they are first discovered.

