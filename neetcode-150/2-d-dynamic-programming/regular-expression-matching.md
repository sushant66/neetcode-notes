# Regular Expression Matching

Question Link: https://neetcode.io/problems/regular-expression-matching/
Solution Link: https://neetcode.io/solutions/regular-expression-matching

## Pattern
Dynamic Programming (Optimal)

## Core Idea
The state `dp[i][j]` answers whether `s[i:]` matches `p[j:]`. NeetCode’s optimal solution updates one DP array in place while carefully preserving the diagonal value needed for direct-character transitions.

## When To Use This Pattern
Use this when matching rules depend on suffixes and local pattern operators like `.` and `*`, and each state can be expressed with nearby future states.

## Algorithm
1. Build a 1D DP array for pattern suffix matches.
2. Process the string from right to left.
3. At each pattern index, determine whether the next pattern character is `*`.
4. If there is no `*`, require a direct match and use the saved diagonal value.
5. If there is a `*`, either skip the `x*` pattern part or consume one matching character and stay on the same pattern position.
6. Update the DP array in place and return the result for the full strings.

## Why This Works
The `*` operator creates two legal transitions: match zero copies of the previous character or match one more copy and stay on the same pattern node. Every other case advances both pointers normally, so the suffix DP captures the full matching logic.

## Other Approaches
- Recursion: Recursively match the current suffixes, branching when a `*` can either be skipped or used to consume a character.
- Dynamic Programming (Top-Down): Memoize by `(i, j)` so repeated suffix matches are computed once.
- Dynamic Programming (Bottom-Up): Fill a 2D table of suffix matches from the ends of the strings.
- Dynamic Programming (Space Optimized): Use two 1D arrays instead of a full 2D table.

## Complexity
Time: O(m∗n)
Space: O(n)

## Mistakes / Edge Cases
- `*` applies to the previous pattern character, not any arbitrary future segment.
- `x*` can represent zero occurrences as well as many.
- Be careful when checking whether `*` exists at the next pattern position.
- Empty string and empty pattern cases still need valid DP base handling.
- Keep the DP transitions for `*` and non-`*` cases separate.
