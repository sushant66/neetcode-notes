# Coin Change

Question Link: https://neetcode.io/problems/coin-change/
Solution Link: https://neetcode.io/solutions/coin-change

## Pattern
Breadth First Search

## Core Idea
Treat each amount as a node in an unweighted graph. From amount `x`, move to `x + coin` for every coin; the first time the target amount is reached is the minimum number of coins.

## When To Use This Pattern
Use this when each move has equal cost and the problem is really asking for the minimum number of steps to reach a target state.

## Algorithm
1. Start BFS from amount `0`.
2. For each current amount, try adding every coin to form the next amounts.
3. Skip states that exceed the target or were already visited.
4. Process BFS level by level, where each level represents one more coin used.
5. Return the current level when the target amount is first reached.
6. If BFS finishes without reaching the target, return `-1`.

## Why This Works
BFS explores states in increasing order of coins used. Since every edge means adding exactly one coin, the first visit to the target amount is guaranteed to use the fewest coins.

## Other Approaches
- Recursion: For a given amount, try every coin, solve the remaining amount recursively, and take the minimum valid result.
- Dynamic Programming (Top-Down): Memoize the minimum coins needed for each remaining amount to avoid recomputing the same states.
- Dynamic Programming (Bottom-Up): Build the minimum number of coins for every amount from `0` up to the target.

## Complexity
Time: O(n∗t)
Space: O(t)

## Mistakes / Edge Cases
- Do not use a greedy choice as if the largest coin is always best.
- Return `-1` when the amount cannot be formed exactly.
- Be careful when adding `1` to a sentinel value that represents an impossible state.
