# Container With Most Water

Question Link: https://neetcode.io/problems/max-water-container/question
Solution Link: https://neetcode.io/solutions/container-with-most-water

## Pattern
Two Pointers

## Core Idea
Start with the widest container. The shorter line limits the area, so move the pointer at the shorter line inward.

## When To Use This Pattern
Use this when pointers from opposite ends of an array can efficiently search for the optimal pair.

## Algorithm
1. Set `l = 0` and `r = len(heights) - 1`.
2. Set `res = 0`.
3. While `l < r`, compute `area = min(heights[l], heights[r]) * (r - l)`.
4. Update `res` with the maximum area.
5. If `heights[l] <= heights[r]`, move `l` right.
6. Otherwise, move `r` left.
7. Return `res`.

## Why This Works
The current area is limited by the shorter line. Moving the taller line only reduces width while keeping the limiting height no better, so the meaningful move is to advance the shorter side.

## Other Approaches
- Brute Force: Tries every pair of lines and computes the area using the shorter height and the distance between indices. This guarantees the maximum but costs O(n^2) time.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- Move the pointer at the shorter height.
- Do not confuse this with Trapping Rain Water; this problem finds one container from two lines.
- Width is `r - l`, not `r - l + 1`.
