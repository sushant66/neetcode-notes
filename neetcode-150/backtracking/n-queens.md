# N Queens

Question Link: https://neetcode.io/problems/n-queens/question
Solution Link: https://neetcode.io/solutions/n-queens

## Pattern
Backtracking / Hash Set

## Core Idea
Place queens row by row and use sets to track blocked columns and diagonals so safety checks are O(1).

## When To Use This Pattern
Use this when objects are placed incrementally under row/column/diagonal constraints and invalid states should be pruned immediately.

## Algorithm
1. Keep sets for used columns, positive diagonals `(row + col)`, and negative diagonals `(row - col)`.
2. Backtrack row by row.
3. For each column in the current row, skip it if it is already blocked in any set.
4. If safe, place `Q`, add its column and diagonals to the sets, and recurse to the next row.
5. When all rows are filled, convert the board to strings and save it.
6. Backtrack by removing the queen and clearing the set entries.

## Why This Works
Each row must contain exactly one queen, so placing row by row is sufficient. The three sets encode every attack direction that matters for future rows, letting the search prune invalid placements immediately.

## Other Approaches
- Backtracking: Check safety by scanning the board upward in the column and both diagonals before each placement.
- Backtracking (Visited Array): Replace the sets with boolean arrays for columns and diagonals.

## Complexity
Time: O(n!)
Space: O(n^2)

## Mistakes / Edge Cases
- Columns alone are not enough; both diagonals must also be tracked.
- Negative diagonals need the `row - col` identity handled correctly.
- Fully undo board and tracking state after each recursive branch.

