# Last Stone Weight

Question Link: https://neetcode.io/problems/last-stone-weight/question
Solution Link: https://neetcode.io/solutions/last-stone-weight

## Pattern
Bucket Sort / Frequency Counting

## Core Idea
Because stone weights stay in a limited range, track how many stones exist for each weight instead of repeatedly sorting or using a heap.

## When To Use This Pattern
Use this when values fall in a manageable range and repeated “largest element” operations can be replaced by frequency counting.

## Algorithm
1. Find the maximum stone weight.
2. Build a frequency array `bucket` where `bucket[w]` counts stones of weight `w`.
3. Start from the heaviest weight and skip weights with even counts, since those cancel in pairs.
4. When one stone of a weight remains, find the next heaviest available stone.
5. Smash them, decrease both counts, and add the difference back into the bucket.
6. Continue until one unmatched weight remains or all stones cancel.

## Why This Works
The bucket array preserves exactly how many stones of each weight are available. Pair cancellations and leftover differences can be updated directly in that frequency structure, so the simulation stays correct without reordering all stones each round.

## Other Approaches
- Sorting: Re-sort the array each round, pop the two largest stones, and push back the difference if needed. This works but repeatedly sorting is expensive.
- Binary Search: Keep the array sorted and binary-search the insertion point for each leftover stone. This avoids full re-sorts but still requires shifting elements.
- Heap: Use a max-heap to repeatedly pop the two heaviest stones and push back the difference. This is efficient, but the bucket approach is better when the weight range is limited.

## Complexity
Time: O(n + w)
Space: O(w)

## Mistakes / Edge Cases
- In heap-based solutions, using a min-heap directly gives the wrong stones; you need max-heap behavior.
- After all smashing, all stones may cancel out. Return `0` instead of reading from an empty result.

