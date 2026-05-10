# Jump Game II

Question Link: https://neetcode.io/problems/jump-game-ii/
Solution Link: https://neetcode.io/solutions/jump-game-ii

## Pattern
Breadth First Search (Greedy)

## Core Idea
Treat each jump count as a BFS level. NeetCode’s optimal solution keeps a greedy window `[l, r]` of indices reachable with the current number of jumps, then computes the farthest index reachable in one more jump.

## When To Use This Pattern
Use this when you need the minimum number of steps and all states reachable in the same number of moves can be processed as one range.

## Algorithm
1. Start with a window containing only index `0`.
2. While the current window has not reached the end:
3. Scan all indices in the current window.
4. Compute the farthest index reachable from that window.
5. Shift the window to the next range and increment the jump count.
6. Return the number of jumps.

## Why This Works
Every window represents all positions reachable using the same number of jumps. Expanding to the farthest next window is exactly the BFS transition to the next level, so the first time the end is covered gives the minimum jumps.

## Other Approaches
- Recursion: Try every possible jump from each index and take the minimum valid result.
- Dynamic Programming (Top-Down): Memoize the minimum jumps needed from each index.
- Dynamic Programming (Bottom-Up): Build the minimum number of jumps to each position iteratively.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- Picking the locally largest jump directly is not the same as tracking the best next window.
- Window boundaries are easy to get off by one.
- Zero-value positions still work if they are inside a previously reachable window.
