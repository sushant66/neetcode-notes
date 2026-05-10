# Sum of Two Integers

Question Link: https://neetcode.io/problems/sum-of-two-integers/
Solution Link: https://neetcode.io/solutions/sum-of-two-integers

## Pattern
Bit Manipulation (Optimal)

## Core Idea
Use XOR for sum-without-carry and AND-plus-left-shift for carry. Repeat until no carry remains, while masking to fixed width so negative values behave correctly in languages with 32-bit integer semantics.

## When To Use This Pattern
Use this when integer addition must be simulated from binary logic instead of built-in arithmetic operators.

## Algorithm
1. While the carry value is not zero:
2. Compute the carry with `(a & b) << 1`.
3. Compute the partial sum without carry using `a ^ b`.
4. Apply the fixed-width mask to control overflow behavior.
5. Repeat with the new partial sum and carry.
6. Convert the masked result back to a signed value if needed.

## Why This Works
XOR adds bits without carrying, while AND identifies where carries are produced. Feeding the carry back into the same process repeats normal binary addition until nothing is left to carry.

## Other Approaches
- Brute Force: Simulate addition more directly but without the clean bitwise decomposition.
- Bit Manipulation: Use the same XOR/carry idea with a less polished handling of fixed-width negative numbers.

## Complexity
Time: O(1)
Space: O(1)

## Mistakes / Edge Cases
- Negative numbers need correct fixed-width handling.
- A bad carry loop can become infinite with negative values.
- XOR gives sum without carry; AND identifies carry bits.
