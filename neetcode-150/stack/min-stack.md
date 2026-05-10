# Min Stack

Question Link: https://neetcode.io/problems/minimum-stack/question
Solution Link: https://neetcode.io/solutions/min-stack

## Pattern
Stack / Difference Encoding

## Core Idea
Use one stack to store encoded differences from the current minimum. Negative encoded values mark when a new minimum was pushed, allowing the previous minimum to be restored on pop.

## When To Use This Pattern
Use this when a stack operation must also track changing minimum values in constant time.

## Algorithm
1. Maintain a stack of encoded values and a variable `min` for the current minimum.
2. On the first push, push `0` and set `min` to the value.
3. On later pushes, push `val - min`.
4. If `val` is smaller than `min`, update `min`.
5. On pop, if the popped encoded value is negative, restore the previous minimum.
6. On top, return `encoded + min` if the encoded value is positive; otherwise return `min`.
7. On getMin, return `min`.

## Why This Works
The encoded difference records how each value relates to the current minimum. A negative value means the pushed value became the new minimum, so popping it can decode the previous minimum.

## Other Approaches
- Brute Force: Stores normal stack values and scans the whole stack during `getMin`. This makes `getMin` O(n).
- Two Stacks: Keeps a normal stack and a `minStack` where each level stores the minimum so far. This gives O(1) operations with O(n) space.

## Complexity
Time: O(1) for all operations
Space: O(n)

## Mistakes / Edge Cases
- In the two-stack approach, keep the main stack and min stack synchronized.
- In the encoded-value approach, fixed-width integer languages can overflow when storing `val - min`; use a wider type when needed.
