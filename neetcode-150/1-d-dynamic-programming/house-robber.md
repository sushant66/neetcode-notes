# House Robber

Question Link: https://neetcode.io/problems/house-robber/
Solution Link: https://neetcode.io/solutions/house-robber

## Pattern
Dynamic Programming (Space Optimized)

## Core Idea
At each house, either skip it and keep the previous best, or rob it and add its value to the best result from two houses back. NeetCode keeps only those two running states.

## When To Use This Pattern
Use this when each choice affects whether the immediately adjacent element can be taken, and each state depends only on the previous two results.

## Algorithm
1. Maintain two values: best up to `i - 2` and best up to `i - 1`.
2. For each house, compute the better of skipping it or robbing it.
3. Shift the two stored values forward.
4. Return the best value after the final house.

## Why This Works
The recurrence only needs the best result excluding the current house and the best result far enough back to allow robbing it. Carrying those two values is enough to reproduce the full DP.

## Other Approaches
- Recursion: At each house, branch into skipping it or robbing it and jumping ahead by two.
- Dynamic Programming (Top-Down): Cache the best answer from each house index so repeated subproblems are solved once.
- Dynamic Programming (Bottom-Up): Build a DP array where each position stores the best total possible up to that house.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- Initialize the first one or two houses correctly before the general recurrence.
- Use the correct recurrence between skipping and robbing.
- Handle empty and single-element arrays explicitly.
