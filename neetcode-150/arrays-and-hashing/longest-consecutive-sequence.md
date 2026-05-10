# Longest Consecutive Sequence

Question Link: https://neetcode.io/problems/longest-consecutive-sequence/question
Solution Link: https://neetcode.io/solutions/longest-consecutive-sequence

## Pattern
Hash Set / Sequence Starts

## Core Idea
Put all numbers in a set, then only start counting from numbers that do not have a previous neighbor.

## When To Use This Pattern
Use this when you need consecutive relationships in an unsorted array and the target complexity is O(n).

## Algorithm
1. Put all numbers into a set.
2. Initialize the best length to `0`.
3. For each number, check if `num - 1` is absent.
4. If absent, this number starts a sequence.
5. Count upward while `num + length` exists in the set.
6. Update the best length.

## Why This Works
Each sequence is counted only from its smallest number. This avoids recounting the same chain from every element.

## Other Approaches
- Brute Force: Starts from each number and repeatedly searches for the next consecutive value. This is direct but too slow because each lookup scans the array.
- Sorting: Sorts the numbers, then scans adjacent values to count consecutive runs. This handles duplicates but costs O(n log n) time.
- Hash Map: Tracks sequence lengths with a map. This can also run in O(n), but the hash-set approach counts only from sequence starts.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Starting a sequence from every number can degrade to O(n^2).
- Use a set to remove duplicates.
- Empty input should return `0`.
