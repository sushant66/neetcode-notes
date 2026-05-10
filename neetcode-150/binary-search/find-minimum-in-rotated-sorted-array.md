# Find Minimum In Rotated Sorted Array

Question Link: https://neetcode.io/problems/find-minimum-in-rotated-sorted-array/question
Solution Link: https://neetcode.io/solutions/find-minimum-in-rotated-sorted-array

## Pattern
Binary Search / Lower Bound

## Core Idea
Compare the middle value with the rightmost value. If `nums[mid] < nums[right]`, the minimum is in the left half including `mid`; otherwise it is in the right half after `mid`.

## When To Use This Pattern
Use this when a sorted array has been rotated and the minimum is the first value in the rotated portion.

## Algorithm
1. Set `l = 0` and `r = len(nums) - 1`.
2. While `l < r`, compute `m = l + (r - l) // 2`.
3. If `nums[m] < nums[r]`, set `r = m`.
4. Otherwise, set `l = m + 1`.
5. Return `nums[l]`.

## Why This Works
Comparing with the rightmost value identifies whether the midpoint is in the sorted right portion or the rotated left portion. The search shrinks until only the minimum remains.

## Other Approaches
- Brute Force: Scans all values and returns the smallest one. This always works but costs O(n) time.
- Binary Search: Tracks a current answer and checks whether the current window is already sorted, then searches the half containing the rotation. This also reaches O(log n).

## Complexity
Time: O(log n)
Space: O(1)

## Mistakes / Edge Cases
- In the lower-bound approach, compare `nums[mid]` with `nums[right]`.
- Use `right = mid` when `nums[mid] < nums[right]` because `mid` may be the minimum.
- Use `left = mid + 1` when the minimum must be to the right.
- Handle the non-rotated case correctly.
