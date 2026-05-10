# Valid Parenthesis String

Question Link: https://neetcode.io/problems/valid-parenthesis-string/
Solution Link: https://neetcode.io/solutions/valid-parenthesis-string

## Pattern
Greedy

## Core Idea
Track a range of possible unmatched `'('` counts instead of one exact count. `leftMin` is the minimum possible open count and `leftMax` is the maximum possible open count after reading each character.

## When To Use This Pattern
Use this when one flexible character can represent multiple possibilities, and a range of valid states is enough to decide the answer.

## Algorithm
1. Initialize `leftMin = 0` and `leftMax = 0`.
2. For `'('`, increment both values.
3. For `')'`, decrement both values.
4. For `'*'`, decrement `leftMin` and increment `leftMax`.
5. If `leftMax` ever becomes negative, return `false`.
6. Clamp `leftMin` to at least `0`.
7. Return whether `leftMin == 0` at the end.

## Why This Works
`leftMin` and `leftMax` bound all possible open-parenthesis counts after each prefix. If the maximum possible count drops below zero, no interpretation survives; if the minimum possible count is zero at the end, at least one valid interpretation exists.

## Other Approaches
- Recursion: Try all three meanings of each `'*'` and check whether any interpretation is valid.
- Dynamic Programming (Top-Down): Memoize by index and open count to avoid recomputing interpretations.
- Dynamic Programming (Bottom-Up): Fill a table of reachable open counts for each prefix.
- Dynamic Programming (Space Optimized): Keep only the reachable counts for the previous step instead of the full table.
- Stack: Track indices of `'('` and `'*'`, then match them carefully while preserving order.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- `'*'` has three possible meanings: `'('`, `')'`, or empty.
- If `leftMax` becomes negative, the string is already invalid.
- In the stack approach, the order of wildcard indices matters.
