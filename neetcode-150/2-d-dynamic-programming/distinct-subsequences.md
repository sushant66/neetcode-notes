# Distinct Subsequences

Question Link: https://neetcode.io/problems/count-subsequences/
Solution Link: https://neetcode.io/solutions/distinct-subsequences

## Pattern
Dynamic Programming (Optimal)

## Core Idea
`dp[i][j]` counts how many ways `t[j:]` can be formed from `s[i:]`. NeetCode’s optimal solution updates one DP array in place while preserving the diagonal value needed for matches.

## When To Use This Pattern
Use this when each character of the source string can either be skipped or used to match the current character of the target string, and you need the number of valid constructions.

## Algorithm
1. Initialize a 1D DP array for the target suffix counts.
2. Set the base case so an empty target has one valid formation.
3. Iterate through `s` from right to left.
4. Traverse the target indices from right to left while saving the old diagonal value.
5. Always keep the skip count.
6. If the characters match, also add the match count from the saved diagonal.
7. Return the count for forming the full target.

## Why This Works
At each source position, the recurrence always includes skipping the character and conditionally includes using it to match the current target character. Because only the next row and diagonal are needed, one array is sufficient.

## Other Approaches
- Recursion: At each source index, skip the character or use it if it matches the current target character.
- Dynamic Programming (Top-Down): Memoize counts for `(i, j)` so repeated suffix pairs are not recomputed.
- Dynamic Programming (Bottom-Up): Fill a full 2D table of subsequence counts from the string ends backward.
- Dynamic Programming (Space Optimized): Use two 1D arrays, one for the current row and one for the next row.

## Complexity
Time: O(m∗n)
Space: O(n)

## Mistakes / Edge Cases
- A subsequence is not the same as a substring.
- The empty target should count as one valid formation.
- Always include the skip option in the recurrence.
- Large counts can overflow fixed-size integer types.
