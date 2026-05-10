# Multiply Strings

Question Link: https://neetcode.io/problems/multiply-strings/
Solution Link: https://neetcode.io/solutions/multiply-strings

## Pattern
Multiplication

## Core Idea
Use one result array to accumulate all digit-pair products directly in their final positional buckets, then resolve carries and convert the array back to a string.

## When To Use This Pattern
Use this when string-based multiplication should mimic grade-school multiplication without relying on big integer conversion.

## Algorithm
1. Return `"0"` immediately if either input is `"0"`.
2. Create a result array of size `len(num1) + len(num2)`.
3. Reverse both strings so indices line up with place values.
4. Multiply every digit pair and add the product into the appropriate result position.
5. Sweep the result array to propagate carries.
6. Strip leading zeroes from the final representation and build the output string.

## Why This Works
Every digit pair contributes to a fixed place value in the final product. Accumulating into one array and normalizing carries afterward reproduces standard multiplication exactly.

## Other Approaches
- Multiplication & Addition: Build partial products one by one and add them as strings afterward.

## Complexity
Time: O(m∗n)
Space: O(m+n)

## Mistakes / Edge Cases
- The zero case should be handled before the main logic.
- Positional indexing for digit products must match place values correctly.
- Leading zeroes in the result need to be removed after carry propagation.
