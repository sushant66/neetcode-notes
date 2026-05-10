# Best Time to Buy And Sell Stock

Question Link: https://neetcode.io/problems/buy-and-sell-crypto/question
Solution Link: https://neetcode.io/solutions/best-time-to-buy-and-sell-stock

## Pattern
Dynamic Programming / Single Pass

## Core Idea
Track the lowest buy price seen so far and the best profit so far. At each price, treat it as a sell price and compare it against the lowest earlier buy price.

## When To Use This Pattern
Use this when scanning prices once while tracking the best previous value needed to optimize the current decision.

## Algorithm
1. Set `minBuy` to the first price.
2. Set `maxP = 0`.
3. Iterate through each price as `sell`.
4. Update `maxP` with `sell - minBuy`.
5. Update `minBuy` if the current price is lower.
6. Return `maxP`.

## Why This Works
For each sell day, the best possible buy day is the lowest price seen before or at that point. Tracking that minimum lets each day compute its best profit in one pass.

## Other Approaches
- Brute Force: Checks every possible buy-sell pair and keeps the highest profit. This works but costs O(n^2) time.
- Two Pointers: Uses `l` as the buy day and `r` as the sell day. If `prices[r]` is lower, `r` becomes the new buy pointer; otherwise, update the profit.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- The sell day must come after the buy day.
- If prices only decrease, return `0`, not a negative profit.
