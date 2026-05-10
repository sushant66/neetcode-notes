# Best Time to Buy And Sell Stock With Cooldown

Question Link: https://neetcode.io/problems/buy-and-sell-crypto-with-cooldown/
Solution Link: https://neetcode.io/solutions/best-time-to-buy-and-sell-stock-with-cooldown

## Pattern
Dynamic Programming (Space Optimized)

## Core Idea
At each day, the state is either allowed to buy or holding a stock and needing to sell. NeetCode’s optimal solution keeps only the next-day and day-after-next values because the cooldown only looks ahead a constant distance.

## When To Use This Pattern
Use this when trading decisions depend on a small number of future states and a cooldown or delay introduces a fixed lookahead in the recurrence.

## Algorithm
1. Process days from right to left.
2. Track the best profit for the buy state and the sell state using only future-day values.
3. In the buy state, choose between buying now or skipping the day.
4. In the sell state, choose between selling now and jumping over the cooldown day or skipping the day.
5. Shift the stored future states backward as the iteration continues.
6. Return the value for starting at day `0` in the buy state.

## Why This Works
Each state depends only on the next day and, after a sell, the day after the cooldown. Since no older history is needed, the full DP table can be compressed into a few variables.

## Other Approaches
- Recursion: At each day, branch on whether to buy, sell, or skip, while respecting the cooldown rule after a sale.
- Dynamic Programming (Top-Down): Memoize by day and buy/sell state so the same trading state is solved once.
- Dynamic Programming (Bottom-Up): Build a DP table backward for both buy and sell states at every day.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- After selling, the next day is blocked by the cooldown.
- Keep the buy and sell states distinct.
- Be careful with the bottom-up bounds so the cooldown jump does not go out of range.
