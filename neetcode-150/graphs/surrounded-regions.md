# Surrounded Regions

Question Link: https://neetcode.io/problems/surrounded-regions/question
Solution Link: https://neetcode.io/solutions/surrounded-regions

## Pattern
Depth First Search

## Core Idea
Mark all border-connected `O` cells as safe first, then flip the remaining `O` cells because only those are truly surrounded.

## When To Use This Pattern
Use this when capture logic depends on whether a region can reach the border rather than on its interior shape.

## Algorithm
1. Run DFS from every border cell containing `O`.
2. During DFS, mark reachable safe cells as `T`.
3. After all border traversals, scan the board.
4. Flip remaining `O` cells to `X`.
5. Convert temporary `T` cells back to `O`.

## Why This Works
Any region connected to the border cannot be surrounded. After those safe regions are marked, every other `O` must be enclosed by `X`.

## Other Approaches
- Breadth First Search: Use a queue to mark all border-connected `O` cells as safe.
- Disjoint Set Union: Union connected `O` cells and connect border `O` cells to a dummy border node.

## Complexity
Time: O(m * n)
Space: O(m * n)

## Mistakes / Edge Cases
- Do not try to detect surrounded regions directly.
- Check all four borders.
- Use a temporary marker before the final flip pass.

