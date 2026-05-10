# Graph Valid Tree

Question Link: https://neetcode.io/problems/valid-tree/question
Solution Link: https://neetcode.io/solutions/graph-valid-tree

## Pattern
Cycle Detection / DFS

## Core Idea
A valid tree must be acyclic and connected. DFS with parent tracking checks for cycles, and a final visited-count check confirms connectivity.

## When To Use This Pattern
Use this when an undirected graph must be verified against exact tree structure rules.

## Algorithm
1. If the graph has more than `n - 1` edges, return false.
2. Build an undirected adjacency list.
3. Run DFS from node `0`, carrying the parent node.
4. If DFS reaches an already visited node that is not the parent, a cycle exists.
5. After DFS, verify that all `n` nodes were visited.
6. Return true only if both checks pass.

## Why This Works
A tree is exactly one connected component with no cycles. DFS detects the cycle condition, and the visited count detects the connectivity condition.

## Other Approaches
- Breadth First Search: Traverse with `(node, parent)` in the queue and detect revisits that are not the parent edge.
- Disjoint Set Union: Reject any union that joins nodes already in the same component, then ensure exactly one component remains.

## Complexity
Time: O(V + E)
Space: O(V + E)

## Mistakes / Edge Cases
- In undirected graphs, always ignore the parent edge during cycle detection.
- A graph can be cycle-free but still disconnected.
- The edge-count shortcut is useful before traversal starts.

