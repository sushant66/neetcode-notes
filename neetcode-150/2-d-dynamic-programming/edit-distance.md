# Edit Distance

Question Link: https://neetcode.io/problems/edit-distance/
Solution Link: https://neetcode.io/solutions/edit-distance

## Pattern
Dynamic Programming (Optimal)

## Core Idea
`dp[i][j]` is the minimum operations needed to convert `word1[i:]` into `word2[j:]`. NeetCode’s optimal solution compresses the DP to one array because each state only needs delete, insert, and replace or match transitions nearby.

## When To Use This Pattern
Use this when transforming one sequence into another with local edit operations, and each state depends on neighboring suffix states.

## Algorithm
1. Build a 1D DP array representing the base conversion costs for suffixes of `word2`.
2. Iterate backward through `word1`.
3. Save the diagonal value before overwriting entries.
4. If the current characters match, reuse the diagonal value.
5. Otherwise take `1 + min(delete, insert, replace)`.
6. Continue row by row and return the first DP entry.

## Why This Works
Each mismatch must be resolved by one of three local operations, and each operation moves to a smaller suffix pair. Since the recurrence depends only on adjacent states and the diagonal, the 2D table can be compressed.

## Other Approaches
- Recursion: Compare the current characters and recursively try insert, delete, and replace when they do not match.
- Dynamic Programming (Top-Down): Memoize the minimum edit cost for every `(i, j)` suffix pair.
- Dynamic Programming (Bottom-Up): Fill a 2D table from the ends of both strings toward the front.
- Dynamic Programming (Space Optimized): Use two 1D arrays, one for the current row and one for the next row.

## Complexity
Time: O(m∗n)
Space: O(min(m, n))

## Mistakes / Edge Cases
- Keep insert and delete transitions conceptually separate.
- Initialize the base row and column correctly.
- Add `1` for the current edit when characters do not match.
- Keep the extra DP dimensions aligned to avoid off-by-one errors.
- If characters already match, do not charge an extra operation.
