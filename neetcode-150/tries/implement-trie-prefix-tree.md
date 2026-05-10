# Implement Trie Prefix Tree

Question Link: https://neetcode.io/problems/implement-prefix-tree/question
Solution Link: https://neetcode.io/solutions/implement-trie-prefix-tree

## Pattern
Trie / Prefix Tree

## Core Idea
Store characters along root-to-node paths so common prefixes are shared, and mark word endings separately with an `endOfWord` flag.

## When To Use This Pattern
Use this when fast word lookup and prefix lookup are both required across many strings.

## Algorithm
1. Use Trie nodes with 26 children and an `endOfWord` flag.
2. For `insert(word)`, walk character by character, creating missing child nodes.
3. After the last character, mark the node as `endOfWord = true`.
4. For `search(word)`, traverse the path and return true only if the final node exists and marks the end of a word.
5. For `startsWith(prefix)`, traverse the prefix path and return true if the path exists.

## Why This Works
Every inserted word creates or reuses exactly one path through the trie. Prefix checks only need that path to exist, while full-word checks additionally require the terminal marker.

## Other Approaches
- Prefix Tree (Hash Map): Store children in a hash map instead of a fixed array. This keeps the same trie behavior but uses dynamic child storage instead of 26 fixed slots.

## Complexity
Time: O(n) for each function call
Space: O(t)

## Mistakes / Edge Cases
- `search()` and `startsWith()` are not the same; `search()` must check the word-ending marker.
- In the array-based trie, convert each character with `c - 'a'` logic.
- Create missing child nodes before moving forward during insertion.

