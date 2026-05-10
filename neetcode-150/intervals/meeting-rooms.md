# Meeting Rooms

Question Link: https://neetcode.io/problems/meeting-schedule/
Solution Link: https://neetcode.io/solutions/meeting-rooms

## Pattern
Sorting

## Core Idea
Sort meetings by start time, then only compare adjacent meetings. If any adjacent pair overlaps, all meetings cannot be attended.

## When To Use This Pattern
Use this when overlap detection across intervals can be reduced to adjacent comparisons after sorting.

## Algorithm
1. Sort the meetings by start time.
2. Iterate through the sorted meetings starting from the second one.
3. Compare each meeting with the one immediately before it.
4. If the previous meeting ends after the current one starts, return `false`.
5. If no overlap is found, return `true`.

## Why This Works
After sorting by start time, any overlap must appear between adjacent meetings. There is no need to compare every pair.

## Other Approaches
- Brute Force: Compare every pair of meetings directly to detect any overlap.

## Complexity
Time: O(nlogn)
Space: O(1) or O(n) depending on the sorting algorithm

## Mistakes / Edge Cases
- The overlap condition has to compare the previous end against the current start correctly.
- Sorting is required before making adjacent comparisons.
