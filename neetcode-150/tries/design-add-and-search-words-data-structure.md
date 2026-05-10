# Design Add And Search Words Data Structure

Question Link: https://neetcode.io/problems/design-word-search-data-structure/question
Solution Link: https://neetcode.io/solutions/design-add-and-search-words-data-structure

## Pattern
Trie / DFS

## Core Idea
Store words in a trie, and during search use DFS whenever a `.` wildcard appears so every matching child path is explored.

## When To Use This Pattern
Use this when stored words need efficient exact lookup plus wildcard matching over characters.

## Algorithm
1. Build a trie where each node stores children and a `word` flag.
2. For `addWord(word)`, insert characters one by one and mark the last node as a complete word.
3. For `search(word)`, run DFS from the trie root.
4. Walk characters left to right.
5. If the character is a normal letter, move to that child or fail if it does not exist.
6. If the character is `.`, recursively try every child node from that point.
7. When the pattern is consumed, return whether the current node marks a full word.

## Why This Works
The trie compresses shared prefixes across all stored words. DFS over wildcard positions explores only paths that could still match the pattern.

## Other Approaches
- Brute Force: Store every word in a list and compare each one character by character during search, treating `.` as a wildcard. This works but becomes slow as the dictionary grows.

## Complexity
Time: O(n) for `addWord()`, O(n) for `search()`
Space: O(t + n)

## Mistakes / Edge Cases
- Reaching the end of the pattern is not enough; the final node must mark a full word.
- For `.`, try all children, not just the first one.
- Distinguish “path exists” from “full word exists”.

