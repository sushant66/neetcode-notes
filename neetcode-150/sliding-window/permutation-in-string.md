# Permutation In String

Question Link: https://neetcode.io/problems/permutation-string/question
Solution Link: https://neetcode.io/solutions/permutation-in-string

## Pattern
Fixed-Size Sliding Window / Frequency Array

## Core Idea
A permutation of `s1` must have the same character counts as `s1`. Maintain a window in `s2` of length `len(s1)` and compare count arrays using a `matches` counter.

## When To Use This Pattern
Use this when each candidate window has a fixed size and must match exact character frequencies.

## Algorithm
1. If `s1` is longer than `s2`, return `false`.
2. Build frequency arrays for `s1` and the first window of `s2`.
3. Count how many of the 26 positions match.
4. Slide the window through `s2`.
5. Add the new right character and update `matches`.
6. Remove the left character and update `matches`.
7. If `matches == 26`, return `true`.
8. After the loop, return whether `matches == 26`.

## Why This Works
Two frequency arrays match exactly when the current window contains the same lowercase character counts as `s1`, which means the window is a permutation.

## Other Approaches
- Brute Force: Sorts `s1`, then sorts and compares every substring of `s2`. This is simple but very slow because it examines all substrings and sorts each one.
- Hash Table: Counts characters in `s1`, then rebuilds counts from each start position in `s2`. This avoids sorting but still restarts counting for each position.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- Return `false` immediately if `s1` is longer than `s2`.
- The window must be exactly `len(s1)`.
- Update the `matches` counter carefully when counts move into or out of equality.
