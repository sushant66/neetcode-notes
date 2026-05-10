# Counting Bits

Question Link: https://neetcode.io/problems/counting-bits/
Solution Link: https://neetcode.io/solutions/counting-bits

## Pattern
Bit Manipulation (Optimal)

## Core Idea
Build the answer with the relation `dp[i] = dp[i >> 1] + (i & 1)`. Right-shifting removes the last bit, and `(i & 1)` tells whether that removed bit was `1`.

## When To Use This Pattern
Use this when the bit count of a number can be derived from a smaller number produced by shifting.

## Algorithm
1. Create a DP array of size `n + 1`.
2. Set `dp[0] = 0`.
3. For each `i` from `1` to `n`, compute `dp[i] = dp[i >> 1] + (i & 1)`.
4. Return the DP array.

## Why This Works
Shifting `i` right by one removes its least significant bit, so the remaining count is already known from a smaller state. Adding `(i & 1)` restores the contribution of the bit that was removed.

## Other Approaches
- Bit Manipulation - I: Count bits independently for every number using repeated masking.
- Bit Manipulation - II: Remove set bits one by one while counting for each number.
- In-Built Function: Use the language’s bit-count utility for each value.
- Bit Manipulation (DP): Use a related DP recurrence based on previously computed values.

## Complexity
Time: O(n)
Space: O(1) extra space, O(n) space for the output array

## Mistakes / Edge Cases
- The right shift has to be applied in the correct direction.
- Loop bounds need to include every value from `0` through `n`.
