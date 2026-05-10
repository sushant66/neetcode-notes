# Happy Number

Question Link: https://neetcode.io/problems/non-cyclical-number/
Solution Link: https://neetcode.io/solutions/happy-number

## Pattern
Fast And Slow Pointers - II

## Core Idea
Repeatedly replace the number with the sum of the squares of its digits. NeetCode’s optimal solution uses Brent’s cycle detection method to determine whether the sequence reaches `1` or falls into a cycle.

## When To Use This Pattern
Use this when repeatedly applying a function creates a sequence that either terminates at a target or loops forever.

## Algorithm
1. Define a helper that computes the sum of squared digits.
2. Move through the sequence using Brent’s cycle detection scheme.
3. Compare a checkpoint value and the current advancing value at power-of-two intervals.
4. If the sequence reaches `1`, return `true`.
5. If a cycle is detected before reaching `1`, return `false`.

## Why This Works
The digit-square transformation defines a deterministic sequence. Such a sequence either reaches `1` or repeats a previous value, and Brent’s algorithm detects that repetition without extra memory.

## Other Approaches
- Hash Set: Store seen values and stop once the sequence repeats or reaches `1`.
- Fast And Slow Pointers - I: Use the standard Floyd cycle detection method with a slow and fast sequence pointer.

## Complexity
Time: O(logn)
Space: O(1)

## Mistakes / Edge Cases
- Without cycle detection, the process can loop forever.
- The digit extraction and square-summing helper has to be implemented correctly.
