# Word Search

Question Link: https://neetcode.io/problems/search-for-word/question
Solution Link: https://neetcode.io/solutions/word-search

## Pattern
Backtracking / DFS on Grid

## Core Idea
Start DFS from each cell, match the word one character at a time, and mark the current cell as visited so it cannot be reused in the same path.

## When To Use This Pattern
Use this when a path must be formed in a grid under adjacency rules and cells cannot be reused within one attempt.

## Algorithm
1. Try every board cell as a starting point.
2. Run DFS with `(r, c, i)` where `i` is the current index in `word`.
3. If `i == len(word)`, return true.
4. If out of bounds, mismatched, or already visited, return false.
5. Mark the current cell as visited.
6. Recurse in the 4 directions with `i + 1`.
7. Unmark the cell before returning.

## Why This Works
DFS explores every valid path that could match the word. Backtracking restores the board state after each attempt, so every path is checked independently.

## Other Approaches
- Backtracking (Visited Array): Use a separate boolean matrix instead of a hash set to track the current path.

## Complexity
Time: O(m * 4^n)
Space: O(n)

## Mistakes / Edge Cases
- Restore the visited state after exploring a path.
- Do not reuse a cell in the same path.
- Starting DFS only from cells matching the first character avoids useless work.

