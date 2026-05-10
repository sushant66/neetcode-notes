# Missing Number

Question Link: https://neetcode.io/problems/missing-number/
Solution Link: https://neetcode.io/solutions/missing-number

## Pattern
Math

## Core Idea
Start with `n`, then for each index add the index and subtract the array value. The running result collapses to the missing number without needing a separate full expected sum and actual sum pass.

## When To Use This Pattern
Use this when a complete known range differs from the input by exactly one value and arithmetic cancellation can isolate the missing element.

## Algorithm
1. Let `n` be the array length and initialize `res = n`.
2. For each index `i`, add `i` to `res` and subtract `nums[i]` from `res`.
3. Return `res`.

## Why This Works
Every present value cancels a corresponding expected value from the complete range `[0, n]`. The only uncancelled contribution is the missing number.

## Other Approaches
- Sorting: Sort the numbers and look for the first index where value and position diverge.
- Hash Set: Store all values and scan the range `[0, n]` for the absent one.
- Bitwise XOR: XOR indices and numbers together so matched values cancel out.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- The missing value can be `n`, not just a smaller index.
- Sum-based solutions can overflow in some languages if written carelessly.
