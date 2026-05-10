# Unique Paths

Question Link: https://neetcode.io/problems/count-paths/
Solution Link: https://neetcode.io/solutions/unique-paths

## Pattern
Math

## Core Idea
Every valid path uses exactly `m - 1` down moves and `n - 1` right moves. NeetCode’s optimal solution treats this as a combinations problem and counts how many ways those moves can be arranged.

## When To Use This Pattern
Use this when the path constraints force a fixed number of each move type, so the answer is the number of arrangements rather than a search over different path shapes.

## Algorithm
1. If either dimension is `1`, return `1`.
2. Treat the answer as choosing positions for one move type among all required moves.
3. Use the smaller of `m - 1` and `n - 1` to reduce the amount of multiplication.
4. Compute the combination iteratively and return the result.

## Why This Works
Every path is just an ordering of the same total moves. Counting distinct orderings of those moves gives the number of unique paths directly.

## Other Approaches
- Recursion: From each cell, recursively try moving right and down, counting valid paths that reach the destination.
- Dynamic Programming (Top-Down): Memoize the number of paths from each cell so repeated subproblems are not recomputed.
- Dynamic Programming (Bottom-Up): Fill a table from the destination backward, where each cell is the sum of the cell below and the cell to the right.
- Dynamic Programming (Space Optimized): Keep only one row of DP state because each row depends only on itself and the row below.
- Dynamic Programming (Optimal): Use a single 1D array and update it in place from right to left.

## Complexity
Time: O(min(m, n))
Space: O(1)

## Mistakes / Edge Cases
- Do not confuse the number of rows and columns with the number of moves needed.
- Preserve the base case for the destination correctly in recursive and DP forms.
- Be careful about overflow in the math-based computation.
