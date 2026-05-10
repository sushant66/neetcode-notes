# Jump Game

Question Link: https://neetcode.io/problems/jump-game/
Solution Link: https://neetcode.io/solutions/jump-game

## Pattern
Greedy

## Core Idea
Work backward from the last index using a `goal` pointer. If an index can reach the current goal, it becomes the new goal; reaching goal `0` means the last index is reachable.

## When To Use This Pattern
Use this when reachability can be reduced to maintaining the leftmost position that must be reached.

## Algorithm
1. Initialize `goal` as the last index.
2. Scan the array from right to left.
3. If `i + nums[i]` can reach `goal`, update `goal = i`.
4. After the scan, return whether `goal == 0`.

## Why This Works
If an index can reach the current goal, then reaching that index is enough to finish the problem. Moving the goal leftward captures exactly the indices from which the end remains reachable.

## Other Approaches
- Recursion: From each index, recursively try all allowed jumps and return true if any path reaches the end.
- Dynamic Programming (Top-Down): Memoize whether each index can eventually reach the last index.
- Dynamic Programming (Bottom-Up): Mark indices as good or bad starting from the end and build the answer backward.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- A jump value is a maximum distance, not a destination index.
- Zeroes are only a problem when no earlier position can jump across them.
- The greedy scan must move from right to left.
