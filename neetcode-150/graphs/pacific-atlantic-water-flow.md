# Pacific Atlantic Water Flow

Question Link: https://neetcode.io/problems/pacific-atlantic-water-flow/question
Solution Link: https://neetcode.io/solutions/pacific-atlantic-water-flow

## Pattern
Depth First Search

## Core Idea
Reverse the flow direction: start DFS from each ocean border and move only to equal-or-higher cells. Cells reached by both ocean traversals are the answer.

## When To Use This Pattern
Use this when reachability to multiple boundaries is easier to solve by reversing the movement rule.

## Algorithm
1. Keep two visited sets: `pac` and `atl`.
2. Run DFS from all Pacific border cells into `pac`.
3. Run DFS from all Atlantic border cells into `atl`.
4. In DFS, move to a neighbor only if its height is at least the current height.
5. Collect all cells that appear in both sets.

## Why This Works
If an ocean can climb to a cell by moving uphill or flat in reverse, then water from that cell can flow downhill or flat to that ocean in the original direction.

## Other Approaches
- Brute Force (Backtracking): Start from every cell and search outward to see whether both oceans can be reached directly.

## Complexity
Time: O(m * n)
Space: O(m * n)

## Mistakes / Edge Cases
- The reverse-flow comparison is `neighbor >= current`, not the downhill rule.
- Only two multi-source traversals are needed.
- Initialize all four relevant borders correctly.

