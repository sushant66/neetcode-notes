# Number of 1 Bits

Question Link: https://neetcode.io/problems/number-of-one-bits/
Solution Link: https://neetcode.io/solutions/number-of-1-bits

## Pattern
Built-In Function

## Core Idea
NeetCode’s last-listed solution uses the language’s built-in bit-counting or binary-conversion utility to count set bits directly.

## When To Use This Pattern
Use this when the environment provides a correct built-in for set-bit counting and the goal is clarity rather than manual bit logic.

## Algorithm
1. Convert the number to a binary representation or call the built-in bit-count utility.
2. Return the count of `1` bits.

## Why This Works
The built-in utility already performs the required bit counting, so the problem reduces to using the correct standard function for the language.

## Other Approaches
- Bit Mask - I: Check one bit at a time with a shifting mask and count set positions.
- Bit Mask - II: Shift the number itself while counting the least significant bit.
- Bit Mask (Optimal): Use the standard bit trick that repeatedly removes the lowest set bit.

## Complexity
Time: O(1)
Space: O(1)

## Mistakes / Edge Cases
- Signed and unsigned handling can matter depending on the language.
- Division-based digit logic is the wrong tool here; use bit operations or the built-in utility.
