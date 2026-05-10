# Group Anagrams

Question Link: https://neetcode.io/problems/anagram-groups/question
Solution Link: https://neetcode.io/solutions/group-anagrams

## Pattern
Hash Map / Frequency Signature

## Core Idea
Convert each word into a canonical signature. Anagrams share the same signature, so group by that key.

## When To Use This Pattern
Use this when different strings should be grouped by character composition rather than order.

## Algorithm
1. Create a map from signature to list of words.
2. For each word, build a frequency count signature.
3. Convert the count array to an immutable key, such as a tuple.
4. Append the word to that key's group.
5. Return all grouped values.

## Why This Works
Anagrams have identical character frequencies. Non-anagrams differ in at least one frequency, so they end up under different keys.

## Other Approaches
- Sorting: Sorts each string and uses the sorted string as the hash map key. This groups anagrams correctly, but sorting each word costs extra time compared with counting characters.

## Complexity
Time: O(m * k), where `m` is number of words and `k` is max word length
Space: O(m * k) including output

## Mistakes / Edge Cases
- Lists cannot be hash map keys; use a tuple or string signature.
- The count-array signature assumes lowercase English letters.
- Avoid custom key formats that can collide.
