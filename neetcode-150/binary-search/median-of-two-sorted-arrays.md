# Median of Two Sorted Arrays

Question Link: https://neetcode.io/problems/median-of-two-sorted-arrays/question
Solution Link: https://neetcode.io/solutions/median-of-two-sorted-arrays

## Pattern
Binary Search / Array Partitioning

## Core Idea
Binary search the partition in the smaller array. The matching partition in the larger array is determined by the total half length, and a valid partition has every left-side value less than or equal to every right-side value.

## When To Use This Pattern
Use this when two sorted arrays must be partitioned so the combined left and right halves are balanced around the median.

## Algorithm
1. Let `A` be the smaller array and `B` the larger array.
2. Compute `total` and `half = total // 2`.
3. Binary search the cut index `i` in `A`.
4. Compute `j = half - i - 2` for `B`.
5. Define `Aleft`, `Aright`, `Bleft`, and `Bright`, using `-infinity` or `infinity` for empty sides.
6. If `Aleft <= Bright` and `Bleft <= Aright`, the partition is valid.
7. If total length is odd, return `min(Aright, Bright)`.
8. If total length is even, return `(max(Aleft, Bleft) + min(Aright, Bright)) / 2`.
9. If `Aleft > Bright`, move the cut in `A` left; otherwise move it right.

## Why This Works
A valid partition places half the combined elements on the left and guarantees all left elements are less than or equal to all right elements. The median is then determined by the border values around the partition.

## Other Approaches
- Brute Force: Merges both arrays and sorts the result before taking the median. This is simple but ignores that the input arrays are already sorted.
- Two Pointers: Simulates merging only until the middle and tracks the last one or two values. This improves to O(n + m) time and O(1) space.
- Binary Search: Recursively finds the k-th smallest element by discarding about half of one array each step. This runs in O(log(m + n)) but uses recursion stack space.

## Complexity
Time: O(log(min(n, m)))
Space: O(1)

## Mistakes / Edge Cases
- Binary search on the smaller array.
- Keep partition index formulas consistent.
- Use sentinel values for empty partitions.
- Handle odd and even total lengths differently.
- Do not sort or fully merge the arrays when using the optimal approach.
