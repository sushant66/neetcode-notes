# Set Matrix Zeroes

Question Link: https://neetcode.io/problems/set-zeroes-in-matrix/
Solution Link: https://neetcode.io/solutions/set-matrix-zeroes

## Pattern
Iteration (Space Optimized)

## Core Idea
Reuse the first row and first column as marker storage for which rows and columns must become zero. Track the first row separately because `matrix[0][0]` cannot represent both axes independently.

## When To Use This Pattern
Use this when marker information can be stored inside the input grid itself with careful handling of one shared intersection cell.

## Algorithm
1. Scan the matrix and use the first row and first column to mark zeroed rows and columns.
2. Track separately whether the first row originally contained a zero.
3. Zero out cells based on the row and column markers.
4. Zero the first column if its marker indicates it.
5. Zero the first row if the separate flag indicates it.

## Why This Works
Every zero only needs to remember its row and column for a later pass. The first row and first column can store those markers in place, which removes the need for extra arrays.

## Other Approaches
- Brute Force: Immediately propagate zeroes outward after each discovered zero, which requires careful temporary marking.
- Iteration: Use separate row and column marker arrays, then do a second pass to zero the matrix.

## Complexity
Time: O(m∗n)
Space: O(1)

## Mistakes / Edge Cases
- Do not zero rows and columns immediately while still scanning for markers.
- The first row needs its own tracking flag.
- The final zeroing passes must happen in the correct order.
