# Binary Search

Question Link: https://neetcode.io/problems/binary-search/question
Solution Link: https://neetcode.io/solutions/binary-search

## Pattern
Iterative Binary Search

## Core Idea
Use two pointers to keep the current search range. Compare the target with the middle element and discard the half where the target cannot exist.

## When To Use This Pattern
Use this when searching for a target in a sorted array.

## Algorithm
1. Set `l = 0` and `r = len(nums) - 1`.
2. While `l <= r`, compute `m = l + (r - l) // 2`.
3. If `nums[m] == target`, return `m`.
4. If `nums[m] < target`, search the right half with `l = m + 1`.
5. If `nums[m] > target`, search the left half with `r = m - 1`.
6. Return `-1` if the loop ends.

## Why This Works
The array is sorted, so comparing the middle element with the target tells which half can be safely discarded.

## Other Approaches
- Recursive Binary Search: Uses the same halving logic with recursive calls on the remaining range. It has O(log n) time but uses O(log n) recursion stack space.
- Upper Bound: Finds the first index with value greater than the target, then checks `index - 1`. This works but is a boundary-search variant.
- Lower Bound: Finds the first index with value greater than or equal to the target, then verifies it equals the target. This is useful with duplicates and sorted arrays.
- Built-In Function: Uses a library binary search such as `bisect_left`. It keeps O(log n) time but relies on built-in behavior.

## Complexity
Time: O(log n)
Space: O(1)

## Mistakes / Edge Cases
- Use `l + (r - l) // 2` to avoid midpoint overflow in fixed-width integer languages.
- Update pointers with `m + 1` or `m - 1` so the loop makes progress.
- Keep the loop condition consistent with the pointer update style.
- Verify the target was actually found before returning an index in boundary-search variants.
