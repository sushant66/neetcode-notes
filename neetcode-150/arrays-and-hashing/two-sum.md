# Two Sum

Question Link: https://neetcode.io/problems/two-integer-sum/question
Solution Link: https://neetcode.io/solutions/two-sum

## Pattern
Hash Map / Complement Lookup

## Core Idea
For each number, check whether `target - num` was seen earlier.

## When To Use This Pattern
Use this when each item needs to find a matching prior item quickly.

## Algorithm
1. Create a map from number to index.
2. Iterate through `nums` with index.
3. Compute the needed complement.
4. If the complement is in the map, return both indices.
5. Otherwise, store the current number and index.

## Why This Works
When processing index `i`, the map contains all earlier numbers. If the complement exists, the pair has already been found without reusing the current element.

## Other Approaches
- Brute Force: Checks every pair of different elements and returns the pair that sums to the target. This is direct but costs O(n^2) time.
- Sorting: Stores value-index pairs, sorts them, then uses two pointers. This is more efficient than brute force but costs O(n log n) time and O(n) space.
- Hash Map (Two Pass): Stores all values and indices first, then checks complements in a second pass. It has the same O(n) time and O(n) space, but one-pass combines lookup and insertion.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Store the current number after checking the complement to avoid using the same element twice.
- Return indices, not values.
- Duplicate values are valid, so the map must store indices.
- Compute the complement as `target - nums[i]`.
