# Contains Duplicate

Question Link: https://neetcode.io/problems/duplicate-integer/question
Solution Link: https://neetcode.io/solutions/contains-duplicate

## Pattern
Hash Set / Hash Set Length

## Core Idea
Use a hash set because it stores only unique values. If the set length is smaller than the array length, a duplicate was removed.

## When To Use This Pattern
Use this when the problem asks whether a value has appeared before, or when fast membership checks are the main operation.

## Algorithm
1. Convert `nums` into a set.
2. Compare the set length with the original array length.
3. If the set is smaller, return `true`.
4. Otherwise, return `false`.

## Why This Works
A set removes duplicate values. If duplicates existed, the set must contain fewer elements than the original array.

## Other Approaches
- Brute Force: Checks every pair of distinct indices directly. This is intuitive but examines every combination, giving O(n^2) time.
- Sorting: Sorts the array so duplicate values become adjacent, then scans neighbors. This is simpler than brute force but costs O(n log n) time and can modify the input.
- Hash Set: Tracks seen values while iterating and returns as soon as a duplicate is found. This uses the same hash-set idea with O(n) time and O(n) space.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- In brute force, start the inner loop at `i + 1` so you do not compare an element with itself.
- The sorting approach modifies the input array unless you sort a copy.
