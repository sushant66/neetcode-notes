# Maximum Product Subarray

Question Link: https://neetcode.io/problems/maximum-product-subarray/
Solution Link: https://neetcode.io/solutions/maximum-product-subarray

## Pattern
Prefix & Suffix

## Core Idea
The best product can appear as a prefix product or a suffix product inside a zero-free segment. NeetCode scans from both directions and resets after zeroes.

## When To Use This Pattern
Use this when negative values can flip a bad product into a good one, zeroes split the array into independent segments, and a left-to-right scan alone is not enough.

## Algorithm
1. Scan from left to right, multiplying a running prefix product.
2. Update the best answer after each multiplication.
3. Reset the running product after a zero.
4. Scan from right to left with the same idea using a suffix product.
5. Return the best product seen across both scans.

## Why This Works
Inside a segment without zeroes, the optimal product is determined by whether dropping a prefix up to the first negative or a suffix after the last negative gives the best positive product. Scanning from both sides captures both cases.

## Other Approaches
- Brute Force: Multiply every possible contiguous subarray directly and keep the largest product found.
- Sliding Window: Split the array around zeroes and reason about each zero-free segment based on its count of negative numbers.
- Kadane's Algorithm: Track both the maximum and minimum product ending at each position because a negative number can swap their roles.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- A negative product can become the maximum after another negative multiplier.
- Zeroes break running products and should reset the scan state.
- If using the Kadane-style alternative, save the previous maximum before updating both states.
