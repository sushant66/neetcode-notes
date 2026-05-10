# Time Based Key Value Store

Question Link: https://neetcode.io/problems/time-based-key-value-store/question
Solution Link: https://neetcode.io/solutions/time-based-key-value-store

## Pattern
Hash Map + Binary Search

## Core Idea
Store each key's values in timestamp order. On `get`, binary search for the rightmost timestamp less than or equal to the query timestamp.

## When To Use This Pattern
Use this when values are grouped by key and each group has sorted timestamps that need floor queries.

## Algorithm
1. Maintain a dictionary from `key` to a list of `[value, timestamp]` pairs.
2. On `set`, append `[value, timestamp]` to the key's list.
3. On `get`, retrieve the list for the key or an empty list.
4. Binary search the list by timestamp.
5. When `values[m][1] <= timestamp`, save `values[m][0]` as the current result and search right.
6. Otherwise, search left.
7. Return the saved result, or `""` if none was found.

## Why This Works
Timestamps for each key are stored in increasing order. Binary search can find the latest timestamp that does not exceed the query timestamp.

## Other Approaches
- Brute Force: Stores values by timestamp and scans all timestamps for a key during `get`. This makes `get` O(n).
- Binary Search (Sorted Map): Keeps timestamps in a sorted map and uses a floor search. This gives O(log n) `get`, but `set` depends on the sorted map implementation.

## Complexity
Time: O(1) for `set()` and O(log n) for `get()`
Space: O(m * n)

## Mistakes / Edge Cases
- Search for the largest timestamp less than or equal to the query, not only exact matches.
- Avoid off-by-one errors when returning the floor timestamp.
- If the key exists but all timestamps are later than the query, return `""`.
