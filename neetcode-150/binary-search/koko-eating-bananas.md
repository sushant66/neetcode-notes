# Koko Eating Bananas

Question Link: https://neetcode.io/problems/eating-bananas/question
Solution Link: https://neetcode.io/solutions/koko-eating-bananas

## Pattern
Binary Search On Answer

## Core Idea
The total eating time decreases as the eating speed increases. Binary search the speed range from `1` to `max(piles)` to find the smallest speed that finishes within `h` hours.

## When To Use This Pattern
Use this when possible answers form an ordered range and a condition changes monotonically across that range.

## Algorithm
1. Set `l = 1` and `r = max(piles)`.
2. Store `res = r`.
3. While `l <= r`, test speed `k = (l + r) // 2`.
4. Compute total time by summing `ceil(pile / k)` for each pile.
5. If total time is at most `h`, record `k` and search smaller speeds with `r = k - 1`.
6. Otherwise, search larger speeds with `l = k + 1`.
7. Return `res`.

## Why This Works
If a speed can finish within `h` hours, every faster speed can also finish. This monotonic property allows binary search for the smallest valid speed.

## Other Approaches
- Brute Force: Tries speeds starting from `1` and simulates each one until it finds a valid speed. This works but costs O(m * n), where `m` is the largest pile.

## Complexity
Time: O(n * log m)
Space: O(1)

## Mistakes / Edge Cases
- Use ceiling division for each pile.
- The lower bound is `1`, not `0`.
- The upper bound is `max(piles)`.
- Use a large enough integer type for total time in fixed-width languages.
