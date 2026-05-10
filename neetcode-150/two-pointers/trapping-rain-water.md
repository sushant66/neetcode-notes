# Trapping Rain Water

Question Link: https://neetcode.io/problems/trapping-rain-water/question
Solution Link: https://neetcode.io/solutions/trapping-rain-water

## Pattern
Two Pointers

## Core Idea
Track the highest wall seen from the left and from the right. Move the pointer on the side with the smaller max height because that side determines the water level.

## When To Use This Pattern
Use this when left and right pointers move toward each other while tracking maximum heights from both sides.

## Algorithm
1. If `height` is empty, return `0`.
2. Set `l = 0` and `r = len(height) - 1`.
3. Set `leftMax = height[l]` and `rightMax = height[r]`.
4. Set `res = 0`.
5. While `l < r`, compare `leftMax` and `rightMax`.
6. If `leftMax < rightMax`, move `l` right, update `leftMax`, and add `leftMax - height[l]`.
7. Otherwise, move `r` left, update `rightMax`, and add `rightMax - height[r]`.
8. Return `res`.

## Why This Works
Water at a position is limited by the shorter side between the left and right maximums. Moving the side with the smaller max height safely calculates water for that side.

## Other Approaches
- Brute Force: For every index, scans left and right to find the tallest bars and computes the trapped water. This repeats work and costs O(n^2) time.
- Prefix & Suffix Arrays: Precomputes `leftMax` and `rightMax` arrays so each index can be processed in O(1). This gives O(n) time but uses O(n) space.
- Stack: Uses a monotonic stack to find bounded regions when a taller right wall appears. This runs in O(n) time but uses O(n) space.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- Boundary bars cannot hold water above them.
- Use running maximum heights, not just the current bar heights.
- Avoid adding negative water values.
- In the two-pointer approach, move the pointer on the side with the smaller max height.
