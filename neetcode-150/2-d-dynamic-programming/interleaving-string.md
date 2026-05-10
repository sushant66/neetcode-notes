# Interleaving String

Question Link: https://neetcode.io/problems/interleaving-string/
Solution Link: https://neetcode.io/solutions/interleaving-string

## Pattern
Dynamic Programming (Optimal)

## Core Idea
At state `(i, j)`, the next required character in `s3` is fixed at `i + j`. NeetCode’s optimal solution uses one DP row because each state only depends on the row below and the current row as it is built.

## When To Use This Pattern
Use this when two sequences are consumed in order to form a third sequence, and the position in the target is determined by how much was already taken from the first two.

## Algorithm
1. First check that `len(s1) + len(s2) == len(s3)`.
2. Build a 1D DP array representing whether suffixes can still form the corresponding suffix of `s3`.
3. Iterate `i` backward through `s1`.
4. Iterate `j` backward through `s2`.
5. Mark a state true if taking the next character from `s1` works or taking the next character from `s2` works.
6. Return the entry for using none of the characters yet.

## Why This Works
Once `i` and `j` are fixed, the next index in `s3` is also fixed, so the state is fully determined by the two source indices. The recurrence only needs nearby future states, which allows row compression.

## Other Approaches
- Recursion: At each position in `s3`, try consuming the next matching character from `s1` or from `s2`.
- Dynamic Programming (Top-Down): Memoize by `(i, j)` so the same partial interleavings are checked once.
- Dynamic Programming (Bottom-Up): Fill a 2D table of suffix states from the ends of the strings toward the start.
- Dynamic Programming (Space Optimized): Use one row at a time instead of the full 2D table.

## Complexity
Time: O(m∗n)
Space: O(min(m, n))

## Mistakes / Edge Cases
- Reject immediately if the lengths do not add up correctly.
- Track positions using `i + j` rather than a separate drifting index.
- Greedy matching can fail when both strings can match the same next character.
