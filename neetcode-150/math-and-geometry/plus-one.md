# Plus One

Question Link: https://neetcode.io/problems/plus-one/
Solution Link: https://neetcode.io/solutions/plus-one

## Pattern
Iteration - II

## Core Idea
Simulate elementary addition from right to left. If a digit is less than `9`, increment and stop; if it is `9`, set it to `0` and carry left. If carry survives the full scan, prepend `1`.

## When To Use This Pattern
Use this when digit-array arithmetic only affects a suffix and can be resolved by carry propagation.

## Algorithm
1. Traverse the digits from right to left.
2. If the current digit is less than `9`, increment it and return immediately.
3. Otherwise set it to `0` and continue carrying left.
4. If all digits were `9`, create the new leading `1` result.

## Why This Works
Adding one changes only the trailing part of the number. Once a digit less than `9` is found, the carry ends and all more significant digits stay unchanged.

## Other Approaches
- Recursion: Propagate the carry recursively from the least significant side.
- Iteration - I: Use a more explicit carry variable while scanning from right to left.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- All-nines input needs a new leading digit.
- Forward iteration makes carry handling awkward and error-prone.
