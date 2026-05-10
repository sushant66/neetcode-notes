# Top K Frequent Elements

Question Link: https://neetcode.io/problems/top-k-elements-in-list/question
Solution Link: https://neetcode.io/solutions/top-k-frequent-elements

## Pattern
Hash Map + Bucket Sort

## Core Idea
Count each number, then place numbers into buckets indexed by frequency. Scan from highest frequency down until `k` elements are collected.

## When To Use This Pattern
Use this when the frequency range is bounded by `n` and you need better than full sorting.

## Algorithm
1. Count frequencies with a hash map.
2. Create `n + 1` buckets, where index means frequency.
3. Put each number into the bucket matching its count.
4. Scan buckets from high to low.
5. Add numbers to the answer until it has `k` elements.

## Why This Works
No element can appear more than `n` times. Bucket index directly represents frequency, so scanning backwards visits elements from most frequent to least frequent.

## Other Approaches
- Sorting: Counts frequencies, then sorts elements by frequency. This works but costs O(n log n) time.
- Min-Heap: Keeps the top `k` elements by frequency in a heap. This is useful but costs O(n log k), while bucket sort reaches O(n).

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Bucket array needs size `n + 1` because frequency can be `n`.
- Ties can be returned in any order unless the problem says otherwise.
- For the heap approach, use a min-heap of size `k`; using a max-heap changes the intended optimization.
