# Insert Interval

Question Link: https://neetcode.io/problems/insert-new-interval/
Solution Link: https://neetcode.io/solutions/insert-interval

## Pattern
Greedy

## Core Idea
Scan the sorted intervals from left to right and classify each one relative to `newInterval`: completely before, overlapping, or completely after. Once an interval starts after `newInterval` ends, the merged `newInterval` can be placed immediately.

## When To Use This Pattern
Use this when intervals are already sorted and a new interval can only affect one contiguous overlap region.

## Algorithm
1. Iterate through the intervals from left to right.
2. If the current interval ends before `newInterval` starts, add it unchanged.
3. If the current interval starts after `newInterval` ends, add `newInterval`, then append the rest and finish.
4. Otherwise, merge the current interval into `newInterval` by expanding its start and end.
5. If the scan ends without inserting it, add the final merged `newInterval`.

## Why This Works
Because the intervals are sorted and non-overlapping, all overlaps with `newInterval` appear in one consecutive block. Everything before that block stays unchanged, everything inside it merges, and everything after it stays unchanged.

## Other Approaches
- Linear Search: Find the insertion position and then handle overlap around that position more explicitly.
- Binary Search: Locate the insertion region faster, then merge the affected intervals.

## Complexity
Time: O(n)
Space: O(1) extra space, O(n) space for the output list

## Mistakes / Edge Cases
- Overlap detection must use the correct boundary comparisons.
- If no later interval comes after `newInterval`, it still has to be appended at the end.
- Avoid mutating the original input unexpectedly if the caller may rely on it.
