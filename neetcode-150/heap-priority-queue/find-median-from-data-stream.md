# Find Median From Data Stream

Question Link: https://neetcode.io/problems/find-median-in-a-data-stream/question
Solution Link: https://neetcode.io/solutions/find-median-from-data-stream

## Pattern
Two Heaps

## Core Idea
Split the stream into a max-heap for the smaller half and a min-heap for the larger half, then read the median from the heap tops.

## When To Use This Pattern
Use this when numbers arrive incrementally and you need repeated median queries without re-sorting the full data set.

## Algorithm
1. Keep `small` as a max-heap for the lower half and `large` as a min-heap for the upper half.
2. On `addNum(x)`, compare `x` with the top of `large` and push it into the appropriate heap.
3. Rebalance if one heap becomes larger than the other by more than 1.
4. On `findMedian()`, return the top of the larger heap if sizes differ.
5. If sizes are equal, return the average of both heap tops.

## Why This Works
The heaps maintain two invariants: their sizes differ by at most one, and every value in `small` is less than or equal to every value in `large`. That makes the median either the top of the larger half or the average of both boundary values.

## Other Approaches
- Sorting: Store all numbers in a list and sort whenever the median is requested. This is easy to implement but too slow for repeated queries.

## Complexity
Time: O(log n) for `addNum()`, O(1) for `findMedian()`
Space: O(n)

## Mistakes / Edge Cases
- The lower half must behave like a max-heap and the upper half like a min-heap.
- Rebalance after every insertion so heap sizes differ by at most 1.
- For an even number of elements, the median is the average of both tops, using floating-point division.

