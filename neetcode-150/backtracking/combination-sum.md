# Combination Sum

Question Link: https://neetcode.io/problems/combination-target-sum/question
Solution Link: https://neetcode.io/solutions/combination-sum

## Pattern
Backtracking

## Core Idea
Sort the numbers, try every candidate from the current index onward, and stop early once adding a number would exceed the target. Reuse is allowed, so recursive calls stay on the same index after taking a number.

## When To Use This Pattern
Use this when you need all combinations that reach a target sum and an element may be chosen multiple times.

## Algorithm
1. Sort `nums`.
2. Run DFS with `(i, cur, total)`.
3. If `total == target`, add a copy of `cur` to the result.
4. Loop `j` from `i` to the end.
5. If `total + nums[j] > target`, stop the loop.
6. Add `nums[j]`, recurse with `dfs(j, cur, total + nums[j])`, then backtrack.

## Why This Works
Sorting makes the candidates non-decreasing, so once one candidate is too large, all later candidates are also too large. Staying at `j` after inclusion correctly models unlimited reuse of the same number.

## Other Approaches
- Backtracking: At each index, either include `nums[i]` and stay on `i`, or skip it and move to `i + 1`. This works but explores more unnecessary paths.

## Complexity
Time: O(2^(t/m))
Space: O(t/m)

## Mistakes / Edge Cases
- After taking a number, stay at the same index so reuse remains allowed.
- Iterate only forward from the current index to avoid duplicate combinations in different orders.
- Stop exploring as soon as the running sum exceeds the target.

