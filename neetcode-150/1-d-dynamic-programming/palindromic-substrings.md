# Palindromic Substrings

Question Link: https://neetcode.io/problems/palindromic-substrings/
Solution Link: https://neetcode.io/solutions/palindromic-substrings

## Pattern
Manacher's Algorithm

## Core Idea
Normalize the string with separators and reuse palindrome information from the current best window so each center does not need to expand from scratch.

## When To Use This Pattern
Use this when counting all palindromic substrings and the repeated center expansions of the quadratic approach are too expensive.

## Algorithm
1. Insert separators so every palindrome has a unified center form.
2. Track the current palindrome window and a radius array.
3. Use mirror information to seed the radius at each position.
4. Expand while both sides still match.
5. Add the palindrome contribution from each center to the total count.

## Why This Works
The transformed string makes odd and even palindromes behave the same way. The mirror relation inside the active palindrome window lets the algorithm carry forward work that was already done.

## Other Approaches
- Brute Force: Enumerate every substring, test whether it is a palindrome, and count the valid ones.
- Dynamic Programming: Store whether each substring is palindromic and reuse inner-substring results to build larger ones.
- Two Pointers: Expand around every center and count each successful expansion as one palindrome.
- Two Pointers (Optimal): Use a helper to expand from odd and even centers so the center-expansion logic stays shared.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Do not forget even-length palindromes.
- Keep DP indices aligned if using a table-based alternative.
- Count each palindromic substring once per successful expansion.
