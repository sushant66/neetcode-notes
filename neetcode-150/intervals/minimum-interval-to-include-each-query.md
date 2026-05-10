# Minimum Interval to Include Each Query

Question Link: https://neetcode.io/problems/minimum-interval-including-query/
Solution Link: https://neetcode.io/solutions/minimum-interval-to-include-each-query

## Pattern
Min Segment Tree (Lazy Propagation)

## Core Idea
Compress all relevant points, then use a segment tree with lazy propagation to apply interval-length updates across covered ranges and answer each query point with the minimum interval length that reaches it.

## When To Use This Pattern
Use this when many intervals apply range-wide minimum updates and many point queries ask for the best value at specific coordinates.

## Algorithm
1. Collect all interval endpoints and queries, then coordinate-compress them.
2. Build a segment tree over the compressed coordinates.
3. For each interval, compute its length and apply a range-min update over the points it covers.
4. For each query, look up its compressed position with a point query.
5. If no interval updated that point, return `-1`; otherwise return the stored minimum length.
6. Output answers in the original query order.

## Why This Works
Every interval contributes the same candidate length to every covered point. Lazy propagation applies those repeated range updates efficiently, and a point query retrieves the best interval length for that exact query coordinate.

## Other Approaches
- Brute Force: For each query, scan all intervals and pick the smallest covering one.
- Sweep Line Algorithm: Process sorted interval and query events while maintaining active intervals.
- Min Heap: Sort queries and intervals, add eligible intervals to a heap, and remove expired ones while answering queries in order.

## Complexity
Time: O((n+m)logk)
Space: O(k) extra space, O(m) space for the output array

## Mistakes / Edge Cases
- If queries are reordered for processing, their original order must be restored in the output.
- In the heap-based alternative, expired intervals have to be removed before answering a query.
- Sweep-line event ordering affects correctness.
- Interval length must be computed with the correct inclusive formula.
- Queries outside every interval should return `-1`.
