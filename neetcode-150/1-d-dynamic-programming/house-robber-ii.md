# House Robber II

Question Link: https://neetcode.io/problems/house-robber-ii/
Solution Link: https://neetcode.io/solutions/house-robber-ii

## Pattern
Dynamic Programming (Space Optimized)

## Core Idea
Because the houses form a circle, the first and last houses cannot both be robbed. NeetCode splits the problem into two linear House Robber runs: exclude the first house or exclude the last house.

## When To Use This Pattern
Use this when a circular adjacency constraint can be broken into a small number of linear cases, each solvable with the same DP recurrence.

## Algorithm
1. If there is only one house, return its value.
2. Solve House Robber on `nums[1:]`.
3. Solve House Robber on `nums[:-1]`.
4. Return the larger of the two answers.

## Why This Works
Any valid answer must exclude either the first house or the last house. Evaluating both linear cases covers all valid possibilities without double-counting any illegal circular selection.

## Other Approaches
- Recursion: Track whether the first house was robbed and use that flag to prevent taking the last house later.
- Dynamic Programming (Top-Down): Memoize states by index and first-house flag so each circular case is solved once.
- Dynamic Programming (Bottom-Up): Split into the two valid linear ranges and solve both with a standard DP table.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- Handle the single-house case first.
- Do not allow both the first and last houses to be taken.
- Be careful with the slice boundaries for the two linear cases.
