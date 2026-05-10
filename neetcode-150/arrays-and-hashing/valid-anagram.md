# Valid Anagram

Question Link: https://neetcode.io/problems/is-anagram/question
Solution Link: https://neetcode.io/solutions/valid-anagram

## Pattern
Hash Table / Fixed-Size Character Count

## Core Idea
Because the input uses lowercase English letters, use a size-26 count array. Increment for characters in `s` and decrement for characters in `t`.

## When To Use This Pattern
Use this when the order of characters does not matter, but the exact frequency of each character does.

## Algorithm
1. If the string lengths are different, return `false`.
2. Create a count array of size 26 initialized to `0`.
3. Iterate through both strings at the same time.
4. Increment the count for `s[i]`.
5. Decrement the count for `t[i]`.
6. After the loop, return `false` if any count is not `0`.
7. Return `true` otherwise.

## Why This Works
For anagrams, every increment from `s` is cancelled by a matching decrement from `t`. Any nonzero count means the frequencies differ.

## Other Approaches
- Sorting: Sorts both strings and compares the sorted results. This works because anagrams become identical after sorting, but it costs O(n log n + m log m) time.
- Hash Map: Builds frequency maps for both strings and compares them. This also runs in O(n + m), but the fixed-size array avoids hashing for lowercase English letters.

## Complexity
Time: O(n + m)
Space: O(1), since there are at most 26 lowercase English letters

## Mistakes / Edge Cases
- Check length first.
- The given problem uses lowercase letters only; mixed-case inputs would need normalization if allowed.
