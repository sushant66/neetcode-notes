# Kth Largest Element In a Stream

Question Link: https://neetcode.io/problems/kth-largest-integer-in-a-stream/question
Solution Link: https://neetcode.io/solutions/kth-largest-element-in-a-stream

## Pattern
Min-Heap

## Core Idea
Keep only the `k` largest elements seen so far in a min-heap. The smallest value inside that heap is the k-th largest overall.

## When To Use This Pattern
Use this when a stream keeps growing and you only need the current top `k` elements instead of all values.

## Algorithm
1. Build a min-heap from the initial numbers.
2. While the heap size is greater than `k`, pop the smallest value.
3. On each `add(val)`, push `val` into the heap.
4. If the heap size becomes greater than `k`, pop the smallest value.
5. Return the heap root.

## Why This Works
The heap always stores exactly the `k` largest elements seen so far. Since it is a min-heap, the root is the smallest among those `k` values, which is exactly the k-th largest overall.

## Other Approaches
- Sorting: Append each new value, sort the whole array again, and read the element at index `len(arr) - k`. This is simple but too slow because sorting happens after every insertion.

## Complexity
Time: O(m * log k)
Space: O(k)

## Mistakes / Edge Cases
- Do not use a max-heap for this design. The min-heap root is what directly gives the k-th largest value.
- After every insertion, shrink the heap back to size `k`. If it grows larger, the root no longer represents the k-th largest element.

