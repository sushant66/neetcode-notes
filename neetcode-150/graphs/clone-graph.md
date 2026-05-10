# Clone Graph

Question Link: https://neetcode.io/problems/clone-graph/question
Solution Link: https://neetcode.io/solutions/clone-graph

## Pattern
Depth First Search / Hash Map

## Core Idea
Use DFS to clone the graph while keeping a map from original nodes to cloned nodes so each node is copied exactly once.

## When To Use This Pattern
Use this when a graph with cycles must be deeply copied without duplicating nodes or looping forever.

## Algorithm
1. If the input node is null, return null.
2. Keep a map from original node to cloned node.
3. In DFS, if the node is already in the map, return its clone.
4. Otherwise create the clone and store it immediately in the map.
5. Recursively clone each neighbor and append it to the clone’s neighbor list.
6. Return the clone of the starting node.

## Why This Works
The map guarantees one clone per original node. DFS then rebuilds the exact same neighbor structure using those shared clones.

## Other Approaches
- Breadth First Search: Traverse the graph level by level, creating clones lazily and wiring neighbors through the same original-to-copy map.

## Complexity
Time: O(V + E)
Space: O(V)

## Mistakes / Edge Cases
- Always handle cycles with an original-to-clone map.
- Add the clone to the map before recursing on neighbors.
- Multiple references to the same original node must point to the same clone.

