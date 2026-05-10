# Target Sum

Question Link: https://neetcode.io/problems/target-sum/
Solution Link: https://neetcode.io/solutions/target-sum

## Pattern
Dynamic Programming (Space Optimized)

## Core Idea
Track how many ways each running sum can be formed after processing each number. NeetCode’s optimal solution reuses one map of sum counts because each step depends only on the previous step.

## When To Use This Pattern
Use this when every element creates two transitions from each state, and you need the count of ways to reach each resulting value.

## Algorithm
1. Start with one way to form sum `0`.
2. Process the numbers from left to right.
3. For each current sum, branch to `sum + num` and `sum - num`.
4. Accumulate the counts of those new sums in a fresh map.
5. Replace the old map with the new map after each number.
6. Return the count stored for `target`.

## Why This Works
Each number independently creates exactly two continuations for every previous sum. Since only the immediately previous distribution of sums matters, a single evolving map is enough.

## Other Approaches
- Recursion: Try placing either `+` or `-` in front of each number and count the branches that finish at the target.
- Dynamic Programming (Top-Down): Memoize states by index and current total so repeated partial sums are not recomputed.
- Dynamic Programming (Bottom-Up): Build a table of reachable sums and their counts one index at a time.

## Complexity
Time: O(n∗m)
Space: O(m)

## Mistakes / Edge Cases
- The memoization state must include both the index and the current sum.
- Negative sums need special handling if using array-based storage.
- Do not mutate the same map while iterating through it.
