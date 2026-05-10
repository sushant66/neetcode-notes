# Min Cost Climbing Stairs

Question Link: https://neetcode.io/problems/min-cost-climbing-stairs/
Solution Link: https://neetcode.io/solutions/min-cost-climbing-stairs

## Pattern
Dynamic Programming (Space Optimized)

## Core Idea
Update each step to represent the minimum cost to reach the top starting from that step. Since each state depends only on the next one or two steps, NeetCode optimizes space by updating in place.

## When To Use This Pattern
Use this when each state depends only on a constant number of future states and the original array can be reused as DP storage.

## Algorithm
1. Start from the third-last step and move backward.
2. For each index `i`, set `cost[i] = cost[i] + min(cost[i + 1], cost[i + 2])`.
3. After processing all relevant indices, return `min(cost[0], cost[1])`.

## Why This Works
At each step, the cheapest path to the top must choose the cheaper of the next two reachable steps. By folding that result into the current entry, every index becomes the minimum cost from that point onward.

## Other Approaches
- Recursion: From each step, pay its cost and recursively choose the cheaper path between moving 1 or 2 steps.
- Dynamic Programming (Top-Down): Memoize the minimum cost from each index so the same suffix is not recomputed.
- Dynamic Programming (Bottom-Up): Build a DP array where each step stores the cheapest way to reach that position from below.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- The goal is reaching the top beyond the last index, not landing on the last step itself.
- Remember that you may start from either step `0` or step `1`.
- Keep the DP base cases consistent with that starting rule.
