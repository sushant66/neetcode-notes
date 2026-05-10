# Minimum Window Substring

Question Link: https://neetcode.io/problems/minimum-window-with-characters/question
Solution Link: https://neetcode.io/solutions/minimum-window-substring

## Pattern
Sliding Window / Hash Maps

## Core Idea
Expand the window until it contains all required characters from `t`, then shrink from the left while it remains valid to find the smallest valid window.

## When To Use This Pattern
Use this when a dynamic window must contain required character frequencies and should be minimized.

## Algorithm
1. If `t` is empty, return `""`.
2. Build `countT` for characters in `t`.
3. Create a `window` map.
4. Track `have`, `need`, the best result indices, and the best length.
5. Expand with right pointer `r`, adding `s[r]` to `window`.
6. If a required character count reaches the needed count, increment `have`.
7. While `have == need`, update the best result if this window is smaller.
8. Shrink from the left, decrementing counts and reducing `have` when a required count falls below target.
9. Return the saved substring if found, otherwise `""`.

## Why This Works
`have == need` means the current window covers all required character counts. Shrinking only while valid ensures each valid window is minimized before moving on.

## Other Approaches
- Brute Force: Tries every substring and checks whether it contains all characters of `t` with the right counts. This is straightforward but costs O(n^2 * m) time.

## Complexity
Time: O(n + m)
Space: O(m)

## Mistakes / Edge Cases
- Track exact counts for duplicate characters in `t`.
- Update the result before shrinking the valid window.
- Increment `have` only when a character count exactly reaches the required amount.
- Return `""` when `t` is empty.
- Keep substring bounds consistent when extracting the final result.
