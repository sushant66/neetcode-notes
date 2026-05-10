# Coin Change II

Question Link: https://neetcode.io/problems/coin-change-ii/
Solution Link: https://neetcode.io/solutions/coin-change-ii

## Pattern
Dynamic Programming (Optimal)

## Core Idea
Count combinations, not permutations. NeetCode’s optimal solution uses one DP array where each coin updates the number of ways to form every amount from that coin value onward.

## When To Use This Pattern
Use this when items can be reused unlimited times, order does not matter, and each state can be built from the current item and smaller totals.

## Algorithm
1. Initialize a DP array of size `amount + 1`.
2. Set the base case for forming amount `0`.
3. Iterate through the coins one by one.
4. For each coin, update all reachable amounts from left to right.
5. Add the number of ways to form `a - coin` into the number of ways to form `a`.
6. Return the DP value for the target amount.

## Why This Works
Processing coins outermost ensures each combination is counted once by fixing a coin order. Reusing the same DP array works because the current row depends on the same coin and earlier amounts.

## Other Approaches
- Recursion: At each coin index, either skip the coin or use it and reduce the remaining amount.
- Dynamic Programming (Top-Down): Memoize by coin index and remaining amount to reuse overlapping subproblems.
- Dynamic Programming (Bottom-Up): Use a 2D table where each state counts ways using coins from a given index onward.
- Dynamic Programming (Space Optimized): Compress the 2D table into two rows because each row depends on itself and the row below.

## Complexity
Time: O(n∗a)
Space: O(a)

## Mistakes / Edge Cases
- Do not count different orders of the same coins as different answers.
- Preserve the base case for amount `0`.
- Avoid invalid negative amount accesses.
