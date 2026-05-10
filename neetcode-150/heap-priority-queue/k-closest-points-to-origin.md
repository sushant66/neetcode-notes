# K Closest Points to Origin

Question Link: https://neetcode.io/problems/k-closest-points-to-origin/question
Solution Link: https://neetcode.io/solutions/k-closest-points-to-origin

## Pattern
Quick Select

## Core Idea
Partition points by squared distance until the pivot lands at index `k`. Then the first `k` points are the answer, without fully sorting the array.

## When To Use This Pattern
Use this when you need the top `k` elements by some ordering, but you do not need the entire result sorted.

## Algorithm
1. Compare points by squared distance `x^2 + y^2`.
2. Pick a pivot and partition the array so smaller distances go left and larger distances go right.
3. Let `p` be the pivot’s final index.
4. If `p == k`, stop.
5. If `p < k`, continue on the right side.
6. If `p > k`, continue on the left side.
7. Return the first `k` points.

## Why This Works
Partitioning places the pivot in its final sorted position. Once index `k` is fixed, everything before it is no farther than everything after it, so the first `k` points are exactly the `k` closest points.

## Other Approaches
- Sorting: Sort all points by squared distance and return the first `k`. This is straightforward but does more work than necessary.
- Min-Heap: Push all points into a min-heap by distance and pop `k` times. This avoids full sorting but still stores all points.
- Max Heap: Keep a max-heap of size `k` so the farthest of the current best candidates stays on top. This is efficient but still slower on average than Quick Select.

## Complexity
Time: O(n) on average
Space: O(1)

## Mistakes / Edge Cases
- Do not compute actual Euclidean distance with `sqrt`; squared distance preserves the same ordering.
- Keep the heap type straight in heap-based alternatives. Mixing up min-heap and max-heap changes which points are kept.
- In languages with overflow concerns, use a large enough integer type for `x^2 + y^2`.

