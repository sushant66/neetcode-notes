# Word Search II

Question Link: https://neetcode.io/problems/search-for-word-ii/question
Solution Link: https://neetcode.io/solutions/word-search-ii

## Pattern
Trie / Backtracking / DFS on Grid

## Core Idea
Insert all words into a trie, then run DFS from every board cell while following only trie-valid prefixes so failed paths get cut off early.

## When To Use This Pattern
Use this when many words must be searched on the same board and repeated prefix work should be shared.

## Algorithm
1. Build a trie from all words.
2. Start DFS from every board cell.
3. In DFS, stop immediately if the cell is out of bounds, already visited, or its character is not a child of the current trie node.
4. Move into the trie child for the current character and extend the current word.
5. If the trie node marks a full word, record it.
6. Recurse in the 4 directions.
7. Backtrack the visited state before returning.

## Why This Works
The trie shares prefixes across all target words, so the board search only continues along prefixes that belong to at least one word. That avoids re-running separate full searches for every word.

## Other Approaches
- Backtracking: Search every word separately on the board with DFS. This is straightforward but repeats the same prefix work for many words.
- Backtracking (Trie + Hash Set): Use a trie plus a visited set and collect found words in a set to avoid duplicates.

## Complexity
Time: O(w * m * n * 4 * 3^(t - 1))
Space: O(t)

## Mistakes / Edge Cases
- Prevent duplicate result words when multiple paths can form the same word.
- Restore visited board state after each DFS branch.
- Using a trie without pruning dead paths loses much of the optimization.
- Check that the next trie child exists before advancing.

