# Non Overlapping Intervals

Question Link: https://neetcode.io/problems/non-overlapping-intervals/
Solution Link: https://neetcode.io/solutions/non-overlapping-intervals

## Pattern
Greedy (Sort By End)

## Core Idea
Sort by end time and always keep the interval that ends earliest. That leaves the most room for future intervals, so every overlap is best resolved by discarding the later-ending choice.

## When To Use This Pattern
Use this when selecting intervals without overlap and the best local choice is the one that finishes earliest.

## Algorithm
1. Sort intervals by their end time.
2. Keep the end of the last interval chosen.
3. Scan the sorted list from left to right.
4. If the current interval overlaps the kept one, increment the removal count.
5. Otherwise, keep the current interval and update the tracked end.
6. Return the number of removed intervals.

## Why This Works
An earlier ending interval can never reduce future options compared with a later ending overlapping interval. Sorting by end time turns that exchange argument into a direct greedy pass.

## Other Approaches
- Recursion: Try keeping or removing intervals recursively and minimize removals.
- Dynamic Programming (Top-Down): Memoize decisions over sorted intervals.
- Dynamic Programming (Bottom-Up): Build the best answer iteratively across intervals.
- Dynamic Programming (Binary Search): Combine DP with binary search to jump to the next non-overlapping interval.
- Greedy (Sort By Start): Process intervals by start time and resolve overlaps with a different local rule.

## Complexity
Time: O(nlogn)
Space: O(1) or O(n) depending on the sorting algorithm

## Mistakes / Edge Cases
- Sorting by the wrong field breaks the greedy argument.
- Overlap detection must match NeetCode’s interval convention.
- The answer asks for removed intervals, not kept intervals.
