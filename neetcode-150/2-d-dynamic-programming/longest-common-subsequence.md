# Longest Common Subsequence

Question Link: https://neetcode.io/problems/longest-common-subsequence/
Solution Link: https://neetcode.io/solutions/longest-common-subsequence

## Pattern
Dynamic Programming (Optimal)

## Core Idea
`dp[i][j]` represents the LCS length for the suffixes starting at `text1[i]` and `text2[j]`. NeetCode’s optimal solution compresses this to one array because each state only depends on the current row and the next row.

## When To Use This Pattern
Use this when two sequences are compared by matching or skipping elements, and each state depends on neighboring suffix states.

## Algorithm
1. If needed, swap the strings so the DP array is built on the shorter string.
2. Create one DP array for suffix results.
3. Iterate `i` from the end of `text1` to the beginning.
4. Track the diagonal value before overwriting each entry.
5. If the characters match, use `1 + diagonal`.
6. Otherwise use the better of skipping a character from either string.
7. Return the first DP entry.

## Why This Works
For each pair of suffixes, a match extends the subsequence, while a mismatch forces one of the strings to skip a character. Because the recurrence only needs adjacent future states, one array plus a saved diagonal value is enough.

## Other Approaches
- Recursion: Compare the current characters, and if they do not match, try skipping one character from either string and take the better result.
- Dynamic Programming (Top-Down): Cache results for each `(i, j)` pair to avoid recomputing overlapping suffix comparisons.
- Dynamic Programming (Bottom-Up): Fill a 2D table from the ends of both strings toward the front.
- Dynamic Programming (Space Optimized): Keep two 1D arrays, one for the current row and one for the next row.

## Complexity
Time: O(m∗n)
Space: O(min(m, n))

## Mistakes / Edge Cases
- A subsequence is not required to be contiguous, unlike a substring.
- Keep DP indices aligned with the extra base row and column.
- Fill the table in the correct reverse direction so dependencies are already computed.
