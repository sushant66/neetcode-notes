# Climbing Stairs

Question Link: https://neetcode.io/problems/climbing-stairs/
Solution Link: https://neetcode.io/solutions/climbing-stairs

## Pattern
Math

## Core Idea
The number of ways follows the Fibonacci sequence. NeetCode’s optimal solution uses Binet’s Formula to compute the corresponding Fibonacci value directly.

## When To Use This Pattern
Use this when the recurrence is Fibonacci-like and there is a closed-form formula that can compute the answer directly.

## Algorithm
1. Compute the golden ratio `phi` and its conjugate `psi`.
2. Shift `n` by one because the answer corresponds to `Fib(n + 1)`.
3. Apply Binet’s Formula.
4. Round the result to handle floating-point precision.

## Why This Works
The staircase recurrence is the Fibonacci recurrence. Binet’s Formula gives the Fibonacci number directly, so it can return the number of ways without iterating through every step.

## Other Approaches
- Recursion: Try both choices from each step, either move by 1 or by 2. This explores every valid path directly but repeats many subproblems.
- Dynamic Programming (Top-Down): Keep the recursive structure, but memoize the number of ways from each step so repeated states are reused.
- Dynamic Programming (Bottom-Up): Build the answer from smaller step counts, using the Fibonacci-like relation between consecutive states.
- Dynamic Programming (Space Optimized): Keep only the previous two Fibonacci-style values instead of storing the full DP array.
- Matrix Exponentiation: Model the Fibonacci recurrence with the standard 2x2 matrix and raise it with binary exponentiation.

## Complexity
Time: O(logn)
Space: O(1)

## Mistakes / Edge Cases
- Preserve the base cases correctly for small `n`.
- Handle `n = 1` and `n = 2` before applying a general DP-style recurrence.
