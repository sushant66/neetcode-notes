# Generate Parentheses

Question Link: https://neetcode.io/problems/generate-parentheses/question
Solution Link: https://neetcode.io/solutions/generate-parentheses

## Pattern
Backtracking

## Core Idea
Build only valid strings by adding `(` while openings remain and adding `)` only when it will not break validity.

## When To Use This Pattern
Use this when a string must be built under prefix-validity rules and invalid prefixes should be pruned immediately.

## Algorithm
1. Track `openN` and `closedN`.
2. If `openN == closedN == n`, join the current stack and save it.
3. If `openN < n`, add `(` and recurse.
4. If `closedN < openN`, add `)` and recurse.
5. Backtrack after each append.

## Why This Works
The conditions guarantee every prefix remains valid: openings never exceed `n`, and closings never exceed openings. That means only well-formed strings are ever explored.

## Other Approaches
- Brute Force: Generate every length-`2n` string of parentheses and validate each one afterward.
- Dynamic Programming: Build valid strings for `k` pairs from smaller valid strings of fewer pairs.

## Complexity
Time: O((4^n) / sqrt(n))
Space: O(n)

## Mistakes / Edge Cases
- The rule for adding `)` is `closedN < openN`, not `closedN < n`.
- If using a mutable builder, undo the append after the recursive call.
- The base case should represent exactly `n` opens and `n` closes.

