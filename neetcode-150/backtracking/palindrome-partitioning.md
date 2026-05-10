# Palindrome Partitioning

Question Link: https://neetcode.io/problems/palindrome-partitioning/question
Solution Link: https://neetcode.io/solutions/palindrome-partitioning

## Pattern
Backtracking / Dynamic Programming

## Core Idea
Precompute which substrings are palindromes, then backtrack over cut positions and only choose substrings that are already known to be palindromic.

## When To Use This Pattern
Use this when all partitions must satisfy a repeated substring property and that property can be cached ahead of the search.

## Algorithm
1. Build a DP table `dp[i][j]` indicating whether `s[i..j]` is a palindrome.
2. Run DFS from start index `i`.
3. If `i` reaches the end of the string, save the current partition.
4. For every end index `j >= i`, check `dp[i][j]`.
5. If `s[i..j]` is a palindrome, add it to the current partition and recurse from `j + 1`.
6. Backtrack and try the next cut.

## Why This Works
Every valid partition is a sequence of palindrome substrings. The DP table makes palindrome checks O(1), so the backtracking step only focuses on trying valid cuts.

## Other Approaches
- Backtracking - I: Expand a substring with two pointers and branch between cutting now or extending further.
- Backtracking - II: Try every possible next cut and check palindrome validity on the fly with two pointers.

## Complexity
Time: O(n * 2^n)
Space: O(n) extra space, plus O(n * 2^n) for the output

## Mistakes / Edge Cases
- Save a copy of the current partition when a full partition is found.
- The base case should trigger when the start index reaches the end of the string.
- Re-checking the same substrings repeatedly is the main waste that DP removes.

