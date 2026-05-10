# Merge Intervals

Question Link: https://neetcode.io/problems/merge-intervals/
Solution Link: https://neetcode.io/solutions/merge-intervals

## Pattern
Greedy

## Core Idea
NeetCode’s optimal solution records, for each start point, the farthest ending point of any interval beginning there, then scans left to right and closes a merged interval once the current coverage is fully consumed.

## When To Use This Pattern
Use this when overlapping intervals can be collapsed by maintaining the farthest point that current coverage must still reach.

## Algorithm
1. Record the farthest end for every interval start.
2. Scan from left to right across the relevant coordinate range.
3. When coverage begins, start a merged interval.
4. Extend the current required end whenever a start point pushes it farther right.
5. Once the scan reaches the farthest required end, close the merged interval.
6. Continue until the full range is processed.

## Why This Works
While the scan is inside active coverage, any interval that starts before the current merged interval closes must belong to that merged interval. Tracking the farthest required end guarantees the merged segment stays open until all overlaps are absorbed.

## Other Approaches
- Sorting: Sort intervals by start time and merge adjacent overlaps directly.
- Sweep Line Algorithm: Convert interval starts and ends into events, then merge while active coverage remains nonzero.

## Complexity
Time: O(n+m)
Space: O(n)

## Mistakes / Edge Cases
- Adjacent intervals that touch still overlap under the correct merge condition.
- When merging, the ending boundary has to be updated to the farthest reachable end.
- The intervals must be processed in the intended order of the approach.
