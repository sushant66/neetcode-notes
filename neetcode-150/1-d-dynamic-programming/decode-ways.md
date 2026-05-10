# Decode Ways

Question Link: https://neetcode.io/problems/decode-ways/
Solution Link: https://neetcode.io/solutions/decode-ways

## Pattern
Dynamic Programming (Space Optimized)

## Core Idea
Each position depends only on the number of decodings one step ahead and two steps ahead. NeetCode keeps those two values and processes the string from right to left.

## When To Use This Pattern
Use this when a digit string can branch into one-character and two-character decisions, and each state depends only on the next two states.

## Algorithm
1. Initialize values representing the answers for `i + 1` and `i + 2`.
2. Iterate from right to left.
3. If `s[i]` is `'0'`, the current answer is `0`.
4. Otherwise start with the one-digit contribution.
5. If the two-digit number is valid from `10` to `26`, add the two-digit contribution.
6. Shift the stored values forward and continue.

## Why This Works
The number of decodings at index `i` is fully determined by the valid one-digit and two-digit choices from that index. Since those choices only look one or two steps ahead, two rolling DP states are sufficient.

## Other Approaches
- Recursion: At each index, try taking one valid digit or one valid two-digit code and recursively count both branches.
- Dynamic Programming (Top-Down): Memoize the number of decodings from each index so repeated suffixes are solved once.
- Dynamic Programming (Bottom-Up): Build a DP table from the end of the string toward the front using the same one-digit and two-digit rules.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- Leading zeroes cannot start a valid decoding.
- Validate two-digit numbers carefully so only `10` through `26` are accepted.
- The empty-suffix base case contributes one valid decoding path.
