# Daily Temperatures

Question Link: https://neetcode.io/problems/daily-temperatures/question
Solution Link: https://neetcode.io/solutions/daily-temperatures

## Pattern
Dynamic Programming

## Core Idea
Traverse from right to left and use already computed answers to jump over days that are not warmer, instead of checking each future day one by one.

## When To Use This Pattern
Use this when a future answer can help skip repeated comparisons while scanning backward.

## Algorithm
1. Create a result array filled with zeros.
2. Traverse temperatures from right to left.
3. For each day `i`, start checking at `j = i + 1`.
4. While `j` is in bounds and `temperatures[j] <= temperatures[i]`, jump forward by `res[j]`.
5. If `res[j]` is `0`, no warmer day exists from that point, so stop.
6. If a warmer day is found, set `res[i] = j - i`.
7. Return the result array.

## Why This Works
Previously computed answers tell how far to jump from a future day to its next warmer day. This skips days that cannot answer the current query.

## Other Approaches
- Brute Force: For each day, scans forward until it finds a warmer day. This is simple but can cost O(n^2) time.
- Stack: Keeps days waiting for a warmer temperature. When a warmer day appears, it resolves stack entries and fills their wait time in O(n) time.

## Complexity
Time: O(n)
Space: O(1) extra space; O(n) space for the output array

## Mistakes / Edge Cases
- The comparison must be strictly greater, not greater-than-or-equal.
- If using a stack, either store temperatures with indices or store indices and access `temperatures[index]`.
- The wait time is the difference in indices.
