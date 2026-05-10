# Subsets II

Question Link: https://neetcode.io/problems/subsets-ii/question
Solution Link: https://neetcode.io/solutions/subsets-ii

## Pattern
Backtracking

## Core Idea
Sort the input and, at each recursion level, skip duplicate values after the first occurrence so each subset is generated only once.

## When To Use This Pattern
Use this when you need all subsets but duplicate input values would otherwise create duplicate subsets.

## Algorithm
1. Sort `nums`.
2. Run `backtrack(i, subset)`.
3. Add a copy of `subset` to the result at the start of each call.
4. Loop `j` from `i` to the end.
5. If `j > i` and `nums[j] == nums[j - 1]`, skip this choice.
6. Add `nums[j]`, recurse with `j + 1`, then backtrack.

## Why This Works
Sorting places duplicates next to each other. Skipping repeated values at the same recursion depth prevents equivalent branches from generating the same subset again.

## Other Approaches
- Brute Force: Generate all subsets and deduplicate them with a set. This works but stores duplicates before removing them.
- Backtracking - I: Use include/exclude recursion and skip over duplicate values on the exclude branch.

## Complexity
Time: O(n * 2^n)
Space: O(n) extra space, plus O(2^n) for the output

## Mistakes / Edge Cases
- Sort before trying to skip duplicates.
- The duplicate skip condition must be tied to the current recursion level.
- Add a copy of the subset to the result.

