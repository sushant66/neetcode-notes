# Longest Repeating Character Replacement

Question Link: https://neetcode.io/problems/longest-repeating-substring-with-replacement/question
Solution Link: https://neetcode.io/solutions/longest-repeating-character-replacement

## Pattern
Sliding Window / Frequency Counting

## Core Idea
A window is valid if `window size - max frequency <= k`. Track character counts and the highest frequency in the window while expanding and shrinking.

## When To Use This Pattern
Use this when a variable-size window is valid based on how many characters must be replaced.

## Algorithm
1. Create a frequency map `count`.
2. Set `l = 0`, `maxf = 0`, and `res = 0`.
3. Move `r` across the string.
4. Increment the count of `s[r]`.
5. Update `maxf` with the highest frequency seen.
6. While `(r - l + 1) - maxf > k`, decrement `count[s[l]]` and move `l` right.
7. Update `res` with the current window size.
8. Return `res`.

## Why This Works
The most frequent character can stay unchanged. Every other character in the window must be replaced, so the window is valid exactly when those replacements are at most `k`.

## Other Approaches
- Brute Force: Tries every substring and tracks the most frequent character inside it. This works but checks many overlapping substrings and costs O(n^2) time.
- Sliding Window: Fixes each possible target character and slides a window for that character. This is simpler but costs O(m * n) time.

## Complexity
Time: O(n)
Space: O(m)

## Mistakes / Edge Cases
- Do not recalculate `maxf` by scanning all counts after shrinking.
- When shrinking, decrement `count[s[l]]` before moving `l`.
- Window size is `r - l + 1`.
