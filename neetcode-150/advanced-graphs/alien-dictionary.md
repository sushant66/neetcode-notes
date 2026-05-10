# Alien Dictionary

Question Link: https://neetcode.io/problems/foreign-dictionary/question
Solution Link: https://neetcode.io/solutions/alien-dictionary

## Pattern
Topological Sort / DFS

## Core Idea
Compare adjacent words to extract directed ordering rules between characters, then topologically sort the resulting graph while detecting cycles.

## When To Use This Pattern
Use this when ordered strings imply precedence constraints between symbols and a consistent symbol ordering must be reconstructed.

## Algorithm
1. Create a graph node for every unique character.
2. For each adjacent word pair, detect the first differing character and add one directed edge.
3. If a longer word appears before its exact prefix, return `""`.
4. Run DFS on every character with 3-state visited tracking.
5. If a character is revisited while still in the current path, a cycle exists and the answer is invalid.
6. After all neighbors are processed, append the character to the result.
7. Reverse the result at the end.

## Why This Works
The first mismatch between adjacent sorted words is the only place that constrains character order. Those constraints form a DAG exactly when a valid alien alphabet exists.

## Other Approaches
- Topological Sort (Kahn's Algorithm): Track indegrees, repeatedly remove zero-indegree characters, and detect cycles if not all characters are output.

## Complexity
Time: O(N + V + E)
Space: O(V + E)

## Mistakes / Edge Cases
- Detect the invalid prefix case early.
- Add only the first differing-character edge from adjacent words.
- Include characters with no edges in the final alphabet too.
- Avoid duplicate edges when building indegrees in Kahn’s algorithm.

