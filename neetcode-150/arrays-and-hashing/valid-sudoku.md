# Valid Sudoku

Question Link: https://neetcode.io/problems/valid-sudoku/question
Solution Link: https://neetcode.io/solutions/valid-sudoku

## Pattern
Hash Sets / Constraint Validation

## Core Idea
Each filled digit must be unique in its row, column, and 3x3 box.

## When To Use This Pattern
Use this when a grid has multiple independent uniqueness constraints.

## Algorithm
1. Create sets for rows, columns, and boxes.
2. Iterate over every cell.
3. Skip empty cells.
4. Compute the box key with integer division: `(row // 3, col // 3)`.
5. If the digit already exists in its row, column, or box, return `false`.
6. Otherwise, add the digit to all three sets.
7. Return `true` after checking all cells.

## Why This Works
Every Sudoku rule violation is exactly a duplicate digit in one row, one column, or one 3x3 box.

## Other Approaches
- Brute Force: Checks each row, column, and 3x3 box directly for duplicates. This works but repeats validation work across the board.
- Bitmask: Uses bits to represent seen digits in rows, columns, and boxes. This follows the same one-pass validation idea with a more compact representation.

## Complexity
Time: O(1), because the board is fixed at 9x9
Space: O(1), because the maximum stored digits are fixed

## Mistakes / Edge Cases
- Skip `.` cells.
- Use integer division for the 3x3 box key.
- This checks whether the current board is valid, not whether it is solvable.
