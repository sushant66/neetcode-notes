# Combination Sum II

Question Link: https://neetcode.io/problems/combination-target-sum-ii/question
Solution Link: https://neetcode.io/solutions/combination-sum-ii

## Pattern
Backtracking

## Core Idea
Sort the array, use each element at most once, and skip all duplicates together on the exclude branch so duplicate combinations are not generated.

## When To Use This Pattern
Use this when combinations must hit a target, each input element may be used once, and duplicates in the input must not create duplicate results.

## Algorithm
1. Sort `candidates`.
2. Run DFS with `(i, cur, total)`.
3. If `total == target`, save a copy of `cur`.
4. If `total > target` or `i` reaches the end, stop.
5. Include `candidates[i]` and recurse with `i + 1`.
6. Backtrack, then advance `i` past any duplicates.
7. Recurse on the exclude branch with the next unique index.

## Why This Works
Sorting groups equal values together. Skipping all duplicates when excluding ensures the same combination is not rebuilt through equivalent branches.

## Other Approaches
- Brute Force: Generate all subsets, store valid ones in a set, and convert them back to lists. This removes duplicates after generation but does extra work.

## Complexity
Time: O(n * 2^n)
Space: O(n) extra space, plus O(n * 2^n) for the output

## Mistakes / Edge Cases
- Sort first, otherwise duplicate-skipping logic does not work.
- Move to `i + 1` after taking a number since reuse is not allowed here.
- Skip duplicate values at the same decision level to avoid repeated combinations.

