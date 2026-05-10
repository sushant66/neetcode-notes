# Gas Station

Question Link: https://neetcode.io/problems/gas-station/
Solution Link: https://neetcode.io/solutions/gas-station

## Pattern
Greedy

## Core Idea
If total gas is less than total cost, the route is impossible. Otherwise, whenever the running tank becomes negative, every station in that failed segment is invalid as a start, so the next station becomes the new candidate.

## When To Use This Pattern
Use this when a failure at one point proves an entire prefix of candidate starts cannot work.

## Algorithm
1. Check whether total gas is smaller than total cost; if so, return `-1`.
2. Track the current tank balance and a candidate start index.
3. Scan stations from left to right, adding `gas[i] - cost[i]` to the tank.
4. If the tank becomes negative, reset the tank to `0` and set the next index as the new start.
5. Return the final start index.

## Why This Works
If starting anywhere within a failed segment leads to the same or less gas before the failure point, none of those starts can succeed. That lets the scan skip all of them at once.

## Other Approaches
- Brute Force: Try every station as a starting point and simulate the full circular trip.
- Two Pointers: Expand and shrink a circular window while maintaining fuel balance.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- Always check total gas versus total cost first.
- After a failure, reset to the next station, not an index inside the failed segment.
- The reason failed stations can be skipped is the key greedy invariant.
