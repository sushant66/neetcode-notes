# Pow(x, n)

Question Link: https://neetcode.io/problems/pow-x-n/
Solution Link: https://neetcode.io/solutions/powx-n

## Pattern
Binary Exponentiation (Iterative)

## Core Idea
Use the binary representation of the exponent. Repeatedly square the base and halve the exponent; when the current exponent bit is odd, multiply the current base into the answer.

## When To Use This Pattern
Use this when exponentiation needs to be computed in logarithmic time instead of linear repeated multiplication.

## Algorithm
1. Handle negative exponents by working with the absolute value and taking the reciprocal at the end.
2. Initialize the running answer to `1`.
3. While the exponent is nonzero:
4. If the exponent is odd, multiply the base into the answer.
5. Square the base and halve the exponent.
6. Return the reciprocal if the original exponent was negative.

## Why This Works
Each halving step removes one binary digit of the exponent. Squaring updates the base to the next power of two, and odd bits indicate which powers must contribute to the final result.

## Other Approaches
- Brute Force: Multiply `x` by itself `n` times directly.
- Binary Exponentiation (Recursive): Apply the same repeated-squaring idea recursively.

## Complexity
Time: O(logn)
Space: O(1)

## Mistakes / Edge Cases
- Negating the smallest integer exponent can overflow in some languages.
- Negative exponents need reciprocal handling.
- Brute force is too slow for large exponents.
