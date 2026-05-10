# Rotate Image

Question Link: https://neetcode.io/problems/rotate-matrix/
Solution Link: https://neetcode.io/solutions/rotate-image

## Pattern
Reverse And Transpose

## Core Idea
NeetCode’s optimal solution breaks a 90-degree clockwise rotation into two in-place steps: reverse the matrix vertically, then transpose it across the main diagonal.

## When To Use This Pattern
Use this when a matrix rotation can be decomposed into simpler in-place matrix transformations.

## Algorithm
1. Reverse the matrix vertically so the first row becomes the last and vice versa.
2. Transpose the matrix by swapping `matrix[i][j]` with `matrix[j][i]` for `i < j`.
3. Return the rotated matrix in place.

## Why This Works
Vertical reversal flips the matrix upside down, and transposition then swaps rows with columns. Those two transformations together produce a clockwise 90-degree rotation.

## Other Approaches
- Brute Force: Build a new matrix and place every element directly into its rotated position.
- Rotate By Four Cells: Rotate the matrix layer by layer by cycling groups of four corresponding cells.

## Complexity
Time: O(n^2)
Space: O(1)

## Mistakes / Edge Cases
- Do not confuse clockwise rotation with counter-clockwise rotation.
- In the transpose step, only swap across the upper triangle once.
- Layer-based index math is easy to get wrong in the four-cell approach.
