# Reverse Bits

Question Link: https://neetcode.io/problems/reverse-bits/
Solution Link: https://neetcode.io/solutions/reverse-bits

## Pattern
Bit Manipulation (Optimal)

## Core Idea
Reverse bits in increasingly smaller blocks: swap 16-bit halves, then bytes, then nibbles, then bit pairs, then individual bits. This bitwise divide-and-conquer method rearranges all 32 bits in constant time.

## When To Use This Pattern
Use this when a fixed-width bit reversal can be decomposed into structured block swaps.

## Algorithm
1. Swap the left and right 16-bit halves.
2. Swap bytes inside each 16-bit block.
3. Swap 4-bit nibbles.
4. Swap 2-bit pairs.
5. Swap individual adjacent bits.
6. Return the final rearranged 32-bit result.

## Why This Works
Each stage moves bits closer to their final mirrored positions. After swapping large blocks first and smaller blocks afterward, every bit ends up in its exact reversed index.

## Other Approaches
- Brute Force: Extract bits one by one and place them into the reversed result position.
- Bit Manipulation: Rebuild the answer iteratively by shifting and appending the current least significant bit.

## Complexity
Time: O(1)
Space: O(1)

## Mistakes / Edge Cases
- Some languages distinguish signed and unsigned right shifts.
- The bit width must match the intended 32-bit problem statement.
- The page’s visualization headings are not pitfalls; the actual logic is the staged block swapping.
