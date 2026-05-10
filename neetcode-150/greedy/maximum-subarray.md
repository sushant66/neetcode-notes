# Maximum Subarray

Question Link: https://neetcode.io/problems/maximum-subarray/
Solution Link: https://neetcode.io/solutions/maximum-subarray

## Pattern
Divide & Conquer

## Core Idea
For any range, the maximum subarray must lie entirely in the left half, entirely in the right half, or cross the middle. NeetCode’s optimal solution solves the left and right halves recursively and computes the best crossing sum directly.

## When To Use This Pattern
Use this when a range problem naturally splits into left-only, right-only, and cross-boundary cases.

## Algorithm
1. Recursively split the array into two halves.
2. Compute the best subarray fully in the left half.
3. Compute the best subarray fully in the right half.
4. Compute the best subarray that crosses the middle by extending left and right from the midpoint.
5. Return the maximum of those three values.

## Why This Works
Any contiguous subarray in a range must belong to exactly one of the three cases: left, right, or crossing the midpoint. Covering all three cases guarantees the correct answer for that range.

## Other Approaches
- Brute Force: Check every possible subarray sum directly and keep the largest one.
- Recursion: Try continuing or restarting the current subarray recursively from each position.
- Dynamic Programming (Top-Down): Memoize the best result of continuing a subarray from each index.
- Dynamic Programming (Bottom-Up): Build the best subarray ending at each index using the previous result.
- Dynamic Programming (Space Optimized): Keep only the running subarray sum and the best answer seen so far.
- Kadane's Algorithm: Greedily decide whether to extend the current subarray or restart at the current element.

## Complexity
Time: O(nlogn)
Space: O(logn)

## Mistakes / Edge Cases
- Initializing the result to `0` breaks all-negative arrays.
- Resetting the running sum at the wrong point can drop a valid best segment.
