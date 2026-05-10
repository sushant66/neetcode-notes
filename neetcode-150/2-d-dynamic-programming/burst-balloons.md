# Burst Balloons

Question Link: https://neetcode.io/problems/burst-balloons/
Solution Link: https://neetcode.io/solutions/burst-balloons

## Pattern
Dynamic Programming (Bottom-Up)

## Core Idea
Instead of choosing the first balloon to burst, choose the last balloon to burst inside a range. That fixes its neighbors and makes the subproblems on the left and right independent.

## When To Use This Pattern
Use this when making the last choice in an interval removes interaction between the left and right subranges and turns the problem into interval DP.

## Algorithm
1. Pad the balloon array with `1` at both ends.
2. Define a DP table over intervals.
3. Iterate over interval lengths from small to large.
4. For each interval `(l, r)`, try every balloon `i` inside it as the last balloon to burst.
5. Combine the best left interval, best right interval, and the coins gained from bursting `i` last.
6. Store the maximum value for that interval and return the full-range answer.

## Why This Works
If `i` is the last balloon in an interval, then all other balloons inside that interval are already gone, so its neighbors are fixed. That makes the left and right interval results independent and safe to combine.

## Other Approaches
- Brute Force (Recursion): Try every possible bursting order directly, which repeatedly recomputes equivalent subproblems.
- Dynamic Programming (Top-Down): Use memoization on intervals while still reasoning about the last balloon to burst in each range.

## Complexity
Time: O(n^3)
Space: O(n^2)

## Mistakes / Edge Cases
- Think in terms of the last balloon burst in a range, not the first.
- Pad the array with `1`s on both ends.
- Fill interval DP in the correct order so smaller intervals are ready first.
- Use the fixed boundary neighbors when computing the coins for the last burst.
- Empty ranges should contribute `0`.
