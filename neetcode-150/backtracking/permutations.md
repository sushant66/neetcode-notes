# Permutations

Question Link: https://neetcode.io/problems/permutations/question
Solution Link: https://neetcode.io/solutions/permutations

## Pattern
Backtracking

## Core Idea
Build the permutation one position at a time, choosing any number that has not been used yet, then backtrack and try a different choice.

## When To Use This Pattern
Use this when order matters and every element must appear exactly once in each constructed sequence.

## Algorithm
1. Keep `perm` for the current permutation, `pick` to mark used indices, and `res` for answers.
2. If `len(perm) == len(nums)`, save a copy of `perm`.
3. Loop through all indices.
4. If an index is unused, mark it used and append `nums[i]`.
5. Recurse to build the next position.
6. Backtrack by removing the number and unmarking the index.

## Why This Works
Each recursion level chooses the next unused number. Since every unused number is tried once per level, all valid orderings are generated exactly once.

## Other Approaches
- Recursion: Recursively permute the smaller suffix and insert the current number into every possible position.
- Iteration: Build permutations layer by layer by inserting each new number into every position of each existing permutation.

## Complexity
Time: O(n! * n)
Space: O(n! * n) for the output

## Mistakes / Edge Cases
- Save a copy of the completed permutation, not the live list.
- Backtrack both pieces of state: the current list and the used marker.
- Use constant-time used tracking instead of scanning the current permutation every time.

