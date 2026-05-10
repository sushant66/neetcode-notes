# Kth Largest Element In An Array

Question Link: https://neetcode.io/problems/kth-largest-element-in-an-array/question
Solution Link: https://neetcode.io/solutions/kth-largest-element-in-an-array

## Pattern
Quick Select

## Core Idea
Convert the k-th largest query into the index `n - k` in sorted order, then use partitioning to find that index without sorting the whole array.

## When To Use This Pattern
Use this when you need one order-statistic value from an unsorted array and full sorting is unnecessary.

## Algorithm
1. Convert `k` to the target sorted index `n - k`.
2. Choose a pivot and partition the array around it.
3. Let `p` be the pivot’s final index.
4. If `p == target`, return that value.
5. If `p > target`, continue on the left side.
6. If `p < target`, continue on the right side.
7. Repeat until the target index is found.

## Why This Works
Partitioning puts the pivot into its final sorted position. Once the pivot lands at `n - k`, that value is exactly the k-th largest element.

## Other Approaches
- Sorting: Sort the array and return the element at index `n - k`. This is simple but costs `O(n log n)`.
- Min-Heap: Keep a min-heap of size `k` while scanning the array. The heap root is the k-th largest at the end.

## Complexity
Time: O(n) on average
Space: O(1)

## Mistakes / Edge Cases
- The target index is `n - k`, not `k - 1`. This is the most common off-by-one mistake here.
- In the heap approach, use a min-heap of size `k`, not a max-heap of all elements.
- Quick Select can degrade to `O(n^2)` with consistently bad pivots, especially on already sorted input.

