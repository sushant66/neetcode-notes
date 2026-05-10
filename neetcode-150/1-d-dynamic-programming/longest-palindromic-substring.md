# Longest Palindromic Substring

Question Link: https://neetcode.io/problems/longest-palindromic-substring/
Solution Link: https://neetcode.io/solutions/longest-palindromic-substring

## Pattern
Manacher's Algorithm

## Core Idea
Insert separators so odd and even palindromes are handled uniformly, then reuse symmetry from the current rightmost palindrome to avoid redundant expansion.

## When To Use This Pattern
Use this when you need the longest palindromic substring in linear time and center expansion would repeat too much work.

## Algorithm
1. Transform the string by inserting separators between characters.
2. Maintain the current palindrome center and its right boundary.
3. For each index, use its mirrored position to initialize a palindrome radius when possible.
4. Expand while the characters on both sides match.
5. Update the current rightmost palindrome when the new one extends farther.
6. Convert the best radius in the transformed string back to the original substring.

## Why This Works
The transformed string turns every palindrome into a single-center case. Reusing mirrored results inside the current palindrome window avoids rechecking characters that symmetry already guarantees.

## Other Approaches
- Brute Force: Check every substring and test whether it is a palindrome, then keep the longest valid one.
- Dynamic Programming: Store whether `s[i..j]` is a palindrome and build longer palindromes from shorter confirmed ones.
- Two Pointers: Expand from every odd and even center independently and track the longest expansion.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Handle both odd-length and even-length palindromes correctly.
- Keep substring extraction indices consistent when mapping back to the original string.
- Return the right answer for single-character inputs.
