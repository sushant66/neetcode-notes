# Partition Labels

Question Link: https://neetcode.io/problems/partition-labels/
Solution Link: https://neetcode.io/solutions/partition-labels

## Pattern
Two Pointers (Greedy)

## Core Idea
Precompute the last index of every character, then scan the string while extending the current partition to the farthest last occurrence of any character seen so far. When the scan reaches that boundary, the partition can end.

## When To Use This Pattern
Use this when each element imposes a farthest boundary that the current segment must cover before it can close.

## Algorithm
1. Record the last occurrence of each character.
2. Scan the string from left to right.
3. Track the farthest last occurrence among characters in the current partition.
4. Increase the current partition size as you scan.
5. When the current index reaches the farthest boundary, save the partition size and reset for the next partition.

## Why This Works
Every character in a partition must include all of its occurrences. Once the scan reaches the farthest last occurrence of every character seen in the current segment, that segment is complete and can close safely.

## Other Approaches
- Two Pointers (Greedy): NeetCode lists this as the single approach for the problem.

## Complexity
Time: O(n)
Space: O(m)

## Mistakes / Edge Cases
- Precompute last indices first.
- Reset the partition size after closing a partition.
- Partition boundary math is easy to get off by one.
