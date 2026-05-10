# Valid Palindrome

Question Link: https://neetcode.io/problems/is-palindrome/question
Solution Link: https://neetcode.io/solutions/valid-palindrome

## Pattern
Two Pointers

## Core Idea
Use one pointer at the start and one at the end. Move inward while skipping non-alphanumeric characters, and compare valid characters in lowercase form.

## When To Use This Pattern
Use this when comparing characters from both ends of a string while filtering characters and converting case.

## Algorithm
1. Set `l` to the start of the string and `r` to the end.
2. While `l < r`, move `l` forward until it points to an alphanumeric character.
3. Move `r` backward until it points to an alphanumeric character.
4. Compare `s[l]` and `s[r]` in lowercase.
5. If they differ, return `false`.
6. Move both pointers inward.
7. Return `true` if no mismatch is found.

## Why This Works
Only letters and digits matter for the palindrome check. Comparing the next valid character from each side verifies the string in-place without building a cleaned copy.

## Other Approaches
- Reverse String: Builds a cleaned lowercase string containing only alphanumeric characters, then compares it with its reverse. This is simple but uses O(n) extra space.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- Skip spaces, punctuation, and special characters.
- Compare letters case-insensitively.
