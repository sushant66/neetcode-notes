# Search a 2D Matrix

Question Link: https://neetcode.io/problems/search-2d-matrix/question
Solution Link: https://neetcode.io/solutions/search-a-2d-matrix

## Pattern
Binary Search / Matrix Index Conversion

## Core Idea
Treat the matrix as one sorted array without actually flattening it. Convert a 1D midpoint into `(row, col)` using division and modulo.

## When To Use This Pattern
Use this when a matrix is sorted row-wise and the rows are ordered so the whole matrix behaves like one sorted list.

## Algorithm
1. Let `ROWS` and `COLS` be the matrix dimensions.
2. Set `l = 0` and `r = ROWS * COLS - 1`.
3. While `l <= r`, compute the 1D midpoint `m`.
4. Convert `m` to coordinates: `row = m // COLS`, `col = m % COLS`.
5. Compare `matrix[row][col]` with `target`.
6. If equal, return `true`.
7. If smaller, move `l = m + 1`; otherwise move `r = m - 1`.
8. Return `false` if not found.

## Why This Works
The matrix ordering preserves sorted order if viewed as a single array. Binary search can use a virtual 1D index and map it back to the matrix.

## Other Approaches
- Brute Force: Checks every cell one by one. This ignores the sorted structure and costs O(m * n) time.
- Staircase Search: Starts at the top-right corner and moves left or down, eliminating a row or column each step. This costs O(m + n) time.
- Binary Search: First binary-searches for the candidate row, then binary-searches inside that row. This runs in O(log m + log n).

## Complexity
Time: O(log(m * n))
Space: O(1)

## Mistakes / Edge Cases
- Convert with `row = m // COLS` and `col = m % COLS`.
- In the two-pass approach, recalculate the row before the second binary search.
- Check for an empty matrix or empty row before accessing `matrix[0]`.
