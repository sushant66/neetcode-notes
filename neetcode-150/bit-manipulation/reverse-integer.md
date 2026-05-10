# Reverse Integer

Question Link: https://neetcode.io/problems/reverse-integer/
Solution Link: https://neetcode.io/solutions/reverse-integer

## Pattern
Iteration

## Core Idea
Build the reversed value digit by digit using modulo and division, but check for overflow before multiplying the current result by `10` and appending the next digit.

## When To Use This Pattern
Use this when digits must be processed numerically from least significant to most significant while respecting fixed integer bounds.

## Algorithm
1. Define the 32-bit signed integer bounds.
2. Repeatedly extract the last digit of the input number.
3. Before appending that digit, check whether `res * 10 + digit` would overflow.
4. If overflow would happen, return `0`.
5. Otherwise append the digit to `res` and remove it from the input.
6. Return the final reversed integer.

## Why This Works
Each loop moves one digit from the input into the reversed result. Overflow must be detected before the append step because once the multiplication and addition exceed the 32-bit range, the answer is already invalid.

## Other Approaches
- Brute Force: Convert through a more direct but less controlled reversal approach.
- Recursion: Reverse the digits recursively while rebuilding the result.

## Complexity
Time: O(1)
Space: O(1)

## Mistakes / Edge Cases
- Overflow has to be checked before it happens.
- Negative modulo/division behavior differs across languages.
- The 32-bit signed range is asymmetric and must be handled carefully.
