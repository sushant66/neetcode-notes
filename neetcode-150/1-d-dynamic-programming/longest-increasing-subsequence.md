# Longest Increasing Subsequence

Question Link: https://neetcode.io/problems/longest-increasing-subsequence/
Solution Link: https://neetcode.io/solutions/longest-increasing-subsequence

## Pattern
Dynamic Programming + Binary Search

## Core Idea
Maintain an array where each position stores the smallest possible ending value of an increasing subsequence of that length. Use binary search to replace the earliest valid position and keep future extensions flexible.

## When To Use This Pattern
Use this when you only need the LIS length and want to keep the best possible tail value for every subsequence length.

## Algorithm
1. Initialize `dp` with the first number.
2. For each next number:
3. If it is larger than the last value in `dp`, append it.
4. Otherwise, binary-search the first position whose value is at least the current number.
5. Replace that position with the current number.
6. Return `len(dp)`.

## Why This Works
Keeping the smallest possible tail for each subsequence length preserves the ability to extend those subsequences later. Replacing a larger tail with a smaller one never hurts the LIS length and can only help future numbers attach.

## Other Approaches
- Recursion: At each index, decide whether to skip the current element or include it if it stays increasing.
- Dynamic Programming (Top-Down) - I: Memoize states by current index and previously chosen index.
- Dynamic Programming (Top-Down) - II: Memoize the LIS length starting from each index only.
- Dynamic Programming (Bottom-Up) - I: Fill a 2D DP table that mirrors the top-down state definition iteratively.
- Dynamic Programming (Bottom-Up) - II: Use a 1D DP array where each index stores the LIS length starting there.
- Segment Tree: Coordinate-compress the values, query the best LIS length among smaller values, then update the current value.

## Complexity
Time: O(nlogn)
Space: O(n)

## Mistakes / Edge Cases
- The binary-search array is not the actual subsequence itself.
- Use the correct binary-search condition when choosing the replacement index.
- In the bottom-up alternatives, return the overall best length rather than a single local state.
