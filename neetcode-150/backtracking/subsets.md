# Subsets

Question Link: https://neetcode.io/problems/subsets/question
Solution Link: https://neetcode.io/solutions/subsets

## Pattern
Backtracking

## Core Idea
At each index, make the binary choice to include the current number or exclude it, and save the built subset when the recursion reaches the end.

## When To Use This Pattern
Use this when every element independently creates a choose-or-skip decision and you need all possible combinations.

## Algorithm
1. Keep `res` for all subsets and `subset` for the current path.
2. Run DFS from index `i = 0`.
3. If `i` reaches the end, add a copy of `subset` to `res`.
4. Include `nums[i]`, recurse to `i + 1`, then backtrack.
5. Exclude `nums[i]` and recurse to `i + 1`.

## Why This Works
Each element contributes exactly two branches: included or excluded. Exploring both branches at every index generates all `2^n` possible subsets.

## Other Approaches
- Iteration: Start from `[[]]` and, for each number, append that number to every subset built so far. This also works but builds subsets layer by layer instead of with DFS.
- Bit Manipulation: Treat each subset as a bitmask from `0` to `2^n - 1` and include `nums[j]` when the `j`-th bit is set.

## Complexity
Time: O(n * 2^n)
Space: O(n) extra space, plus O(2^n) for the output

## Mistakes / Edge Cases
- Add a copy of `subset`, not the same list reference.
- The power set includes the empty subset.
- Use the correct next index when recursing so elements are not reused incorrectly.

