# Find The Duplicate Number

Question Link: https://neetcode.io/problems/find-duplicate-integer/question
Solution Link: https://neetcode.io/solutions/find-the-duplicate-number

## Pattern
Fast And Slow Pointers / Floyd's Cycle Detection

## Core Idea
Treat the array as a linked list where each index points to `nums[index]`. The duplicate creates a cycle, and the cycle entry is the duplicate value.

## When To Use This Pattern
Use this when values can be interpreted as pointers into the same array and a duplicate creates a cycle.

## Algorithm
1. Set `slow = 0` and `fast = 0`.
2. Move `slow = nums[slow]` and `fast = nums[nums[fast]]` until they meet.
3. Set `slow2 = 0`.
4. Move `slow` and `slow2` one step at a time.
5. When they meet, return that value as the duplicate.

## Why This Works
The duplicate causes multiple indices to point into the same path, creating a cycle. Floyd's algorithm first detects the cycle, then finds its entry point.

## Other Approaches
- Sorting: Sorts the array and checks adjacent values for equality. This costs O(n log n) and can modify the input.
- Hash Set: Tracks seen values and returns the first repeated value. This runs in O(n) time but uses O(n) space.
- Array: Uses a separate seen array indexed by `num - 1`. This also uses O(n) space.
- Negative Marking: Marks visited indices by negating values in the input array. This uses O(1) space but modifies the array.
- Binary Search: Binary-searches the value range using counts of values less than or equal to mid. This uses O(1) space but costs O(n log n).
- Bit Manipulation: Compares bit counts in `nums` against bit counts from `1` to `n - 1` to reconstruct the duplicate.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- Do not modify the array when the constraints forbid it.
- Be careful with value-to-index mapping.
- The first fast/slow meeting point is not necessarily the duplicate; run the second phase to find the cycle entry.
