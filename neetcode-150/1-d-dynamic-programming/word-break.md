# Word Break

Question Link: https://neetcode.io/problems/word-break/
Solution Link: https://neetcode.io/solutions/word-break

## Pattern
Dynamic Programming (Trie)

## Core Idea
Store the dictionary in a Trie and use DP on string suffixes. From each starting index, walk forward through the Trie and use `dp` to check whether the rest of the string can still be segmented.

## When To Use This Pattern
Use this when repeated prefix checks against many dictionary words are expensive and a Trie can prune invalid paths early.

## Algorithm
1. Build a Trie from `wordDict`.
2. Let `dp[i]` mean whether `s[i:]` can be segmented.
3. Set the base case `dp[len(s)] = true`.
4. Iterate indices from right to left.
5. From each index, walk forward through the Trie while characters keep matching.
6. If a Trie node marks a complete word and the remaining suffix is segmentable, mark `dp[i] = true`.
7. Return `dp[0]`.

## Why This Works
The Trie lets each starting index follow only prefixes that actually exist in the dictionary. DP ensures that once a suffix is known to be segmentable or not, later checks can reuse that result immediately.

## Other Approaches
- Recursion: At each index, try every dictionary word that matches there and recurse on the remaining suffix.
- Recursion (Hash Set): Try all possible substrings from the current index and use a set for fast word lookup.
- Dynamic Programming (Top-Down): Memoize whether each suffix can be segmented to avoid recomputing failed and successful starts.
- Dynamic Programming (Hash Set): Limit substring checks using the maximum word length, use a set for lookup, and memoize by index.
- Dynamic Programming (Bottom-Up): Fill a boolean DP array from the end of the string, marking positions whose suffixes can be segmented.

## Complexity
Time: O((n * t^2) + m)
Space: O(n + (m * t))

## Mistakes / Edge Cases
- Initialize the DP array with the correct end-of-string base case.
- Do not read substrings past the end of the string.
- Convert the dictionary to a structure with efficient membership or prefix checks.
