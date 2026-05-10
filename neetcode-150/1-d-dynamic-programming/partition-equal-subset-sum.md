# Partition Equal Subset Sum

Question Link: https://neetcode.io/problems/partition-equal-subset-sum/
Solution Link: https://neetcode.io/solutions/partition-equal-subset-sum

## Pattern
Dynamic Programming (Bitset)

## Core Idea
Reduce the problem to subset sum for `target = total / 2`. NeetCode’s bitset solution tracks all reachable sums in one integer and shifts it by each number.

## When To Use This Pattern
Use this when reachable subset sums can be represented compactly as bits and each new number simply adds shifted versions of previously reachable sums.

## Algorithm
1. Compute the total sum and return `false` if it is odd.
2. Set `target = total / 2`.
3. Initialize a bitset with only sum `0` reachable.
4. For each number, shift the bitset left by that number and OR it into the current bitset.
5. Check whether the bit corresponding to `target` is set.

## Why This Works
If a bit for sum `s` is set, then shifting by `num` sets the bit for `s + num`, which means taking the current number extends every previously reachable sum. After processing all numbers, the target bit exactly answers the subset-sum question.

## Other Approaches
- Recursion: At each index, either take the current number into the subset or skip it while trying to reach `target`.
- Dynamic Programming (Top-Down): Memoize by index and remaining target so repeated subset states are solved once.
- Dynamic Programming (Bottom-Up): Use the classic 0/1 subset-sum table where `dp[i][j]` tells whether sum `j` is reachable with the first `i` numbers.
- Dynamic Programming (Space Optimized): Collapse the subset-sum table into a 1D boolean array and build the next row from the previous row.
- Dynamic Programming (Hash Set): Track all reachable sums in a set and update it as each number is processed.
- Dynamic Programming (Optimal): Use a 1D boolean DP array updated from right to left so each number is used at most once.

## Complexity
Time: O(n∗target)
Space: O(target)

## Mistakes / Edge Cases
- Return early when the total sum is odd.
- In the 1D DP alternative, iterate from right to left so the same number is not reused in one pass.
- Keep the target calculation stable and consistent.
