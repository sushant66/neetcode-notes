# Spiral Matrix

Question Link: https://neetcode.io/problems/spiral-matrix/
Solution Link: https://neetcode.io/solutions/spiral-matrix

## Pattern
Iteration (Optimal)

## Core Idea
Instead of tracking four boundaries directly, NeetCode’s optimal solution tracks the current direction and the remaining horizontal and vertical step counts, shrinking those counts after each turn.

## When To Use This Pattern
Use this when a traversal repeatedly cycles through directions and the available movement in each dimension shrinks after each layer.

## Algorithm
1. Start from the top-left corner.
2. Track the current direction among right, down, left, and up.
3. Keep the remaining horizontal and vertical step counts.
4. Walk the required number of steps in the current direction, collecting elements.
5. After finishing that direction, rotate to the next one and shrink the relevant step count.
6. Continue until all elements are collected.

## Why This Works
Spiral traversal alternates between moving across a row span and a column span. After each completed direction, one layer of that span is exhausted, so the corresponding remaining step count shrinks by one.

## Other Approaches
- Recursion: Peel off one outer layer at a time and recursively process the inner submatrix.
- Iteration: Use the standard four-boundary approach with `top`, `bottom`, `left`, and `right`.

## Complexity
Time: O(m∗n)
Space: O(1) extra space, O(m∗n) space for the output list

## Mistakes / Edge Cases
- After each direction, the next movement must still respect the remaining bounds.
- Non-square matrices need the step counts to shrink correctly by dimension.
- Direction rotation logic is easy to offset.
