# Single Number

Question Link: https://neetcode.io/problems/single-number/
Solution Link: https://neetcode.io/solutions/single-number

## Pattern
Bit Manipulation

## Core Idea
Use XOR across the entire array. Every duplicated number cancels itself out, and the remaining value is the one that appears only once.

## When To Use This Pattern
Use this when pairs of identical values should cancel and one unmatched value must remain.

## Algorithm
1. Initialize a result variable to `0`.
2. XOR every number in the array into that result.
3. Return the final value.

## Why This Works
XOR has three key properties here: `a ^ a = 0`, `a ^ 0 = a`, and XOR is associative and commutative. All paired values vanish, leaving only the single number.

## Other Approaches
- Brute Force: Count occurrences of every number by scanning repeatedly.
- Hash Set: Track seen numbers and remove duplicates as they reappear.
- Sorting: Sort the array and look for the value that is not paired with an equal neighbor.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- The XOR cancellation property is the key fact the solution relies on.
- Extra space is unnecessary for the optimal approach.
