# Two Sum II Input Array Is Sorted

Question Link: https://neetcode.io/problems/two-integer-sum-ii/question
Solution Link: https://neetcode.io/solutions/two-sum-ii-input-array-is-sorted

## Pattern
Two Pointers

## Core Idea
Because the array is sorted, the current sum can be adjusted by moving one pointer. Move the right pointer left when the sum is too large, and move the left pointer right when the sum is too small.

## When To Use This Pattern
Use this when pointers can start at both ends of a sorted array and move based on a sum comparison.

## Algorithm
1. Set `l = 0` and `r = len(numbers) - 1`.
2. While `l < r`, compute `curSum = numbers[l] + numbers[r]`.
3. If `curSum > target`, move `r` left.
4. If `curSum < target`, move `l` right.
5. If `curSum == target`, return `[l + 1, r + 1]`.
6. Return an empty list if no pair is found.

## Why This Works
In a sorted array, moving the right pointer left can only reduce the sum, and moving the left pointer right can only increase it. This lets the pointers close in on the target without checking every pair.

## Other Approaches
- Brute Force: Checks every pair with nested loops and returns the 1-indexed pair when the target is found. This is simple but costs O(n^2) time.
- Binary Search: For each number, searches the sorted suffix for `target - numbers[i]`. This uses the sorted property but costs O(n log n) time.
- Hash Map: Stores seen numbers with 1-indexed positions and checks complements while scanning. This runs in O(n), but uses O(n) space instead of the sorted-array two-pointer O(1) space.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- Return 1-indexed positions, not 0-indexed positions.
- Use the sorted property; a hash map works but uses unnecessary O(n) extra space.
- Move the correct pointer: right for a sum that is too large, left for a sum that is too small.
