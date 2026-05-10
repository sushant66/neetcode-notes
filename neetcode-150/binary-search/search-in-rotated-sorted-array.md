# Search In Rotated Sorted Array

Question Link: https://neetcode.io/problems/find-target-in-rotated-sorted-array/question
Solution Link: https://neetcode.io/solutions/search-in-rotated-sorted-array

## Pattern
Binary Search / Rotated Sorted Array

## Core Idea
At each midpoint, determine which half is sorted. Then decide whether the target lies inside that sorted half or the other half.

## When To Use This Pattern
Use this when searching a target in a sorted array that has been rotated into two sorted subarrays.

## Algorithm
1. Set `l = 0` and `r = len(nums) - 1`.
2. While `l <= r`, compute `mid`.
3. If `nums[mid] == target`, return `mid`.
4. If `nums[l] <= nums[mid]`, the left half is sorted.
5. If the target is outside the sorted left half, move `l = mid + 1`; otherwise move `r = mid - 1`.
6. Otherwise, the right half is sorted.
7. If the target is outside the sorted right half, move `r = mid - 1`; otherwise move `l = mid + 1`.
8. Return `-1` if not found.

## Why This Works
Even after rotation, one side of the midpoint is sorted. Knowing the sorted side lets binary search discard the half where the target cannot be.

## Other Approaches
- Brute Force: Scans the array from left to right until the target is found. This always works but costs O(n) time.
- Binary Search: First finds the pivot, then binary-searches both sorted halves. This keeps O(log n) time.
- Binary Search (Two Pass): Finds the pivot, chooses the half that can contain the target, then runs standard binary search only on that half.

## Complexity
Time: O(log n)
Space: O(1)

## Mistakes / Edge Cases
- Use `nums[l] <= nums[mid]` so small subarrays with `l == mid` are handled.
- Keep pivot finding separate from target finding in two-pass solutions.
- Non-rotated arrays should still work.
