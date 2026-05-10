# Word Ladder

Question Link: https://neetcode.io/problems/word-ladder/question
Solution Link: https://neetcode.io/solutions/word-ladder

## Pattern
Breadth First Search

## Core Idea
Treat words as nodes in an unweighted graph and use BFS so the first time `endWord` is reached gives the shortest transformation sequence.

## When To Use This Pattern
Use this when a shortest transformation count is needed and each valid single-step change has equal cost.

## Algorithm
1. If `endWord` is not in `wordList`, return `0`.
2. Put all words into a set for fast lookup.
3. Start BFS from `beginWord`.
4. For each popped word, generate neighbors by changing one character at a time.
5. If a generated word exists in the set, enqueue it and remove it from the set.
6. Return the level count when `endWord` is found.
7. If BFS finishes first, return `0`.

## Why This Works
BFS explores all transformations with `k` words before any with `k + 1` words, so the first successful hit on `endWord` is minimal.

## Other Approaches
- Breadth First Search - I: Precompute the full word graph by comparing all pairs, then BFS on that graph.

## Complexity
Time: O(m^2 * n)
Space: O(m * n)

## Mistakes / Edge Cases
- The answer counts words in the sequence, not just edge transitions.
- Return `0` immediately if `endWord` is absent.
- Mark words visited when enqueuing, not later.

