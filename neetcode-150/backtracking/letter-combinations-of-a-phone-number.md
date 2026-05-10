# Letter Combinations of a Phone Number

Question Link: https://neetcode.io/problems/combinations-of-a-phone-number/question
Solution Link: https://neetcode.io/solutions/letter-combinations-of-a-phone-number

## Pattern
Backtracking

## Core Idea
For each digit, choose one mapped character and recurse to the next digit until one character has been chosen for every digit.

## When To Use This Pattern
Use this when each position has a small set of allowed choices and you need every possible ordered combination.

## Algorithm
1. Return `[]` immediately if `digits` is empty.
2. Build the digit-to-letters mapping.
3. Run `backtrack(i, curStr)`.
4. If `len(curStr) == len(digits)`, save the string.
5. Otherwise, loop through each mapped character for `digits[i]`.
6. Append that character conceptually by recursing with `i + 1`.

## Why This Works
Each recursion level fixes the character for exactly one digit. Since every mapped letter is tried for every position, all valid combinations are generated.

## Other Approaches
- Iteration: Start with `[""]` and expand the list one digit at a time by appending every possible mapped character.

## Complexity
Time: O(n * 4^n)
Space: O(n) extra space, plus O(n * 4^n) for the output

## Mistakes / Edge Cases
- Empty input should return `[]`, not `[""]`.
- Digits `7` and `9` have 4 letters.
- Keep the digit-to-letter mapping exact.

