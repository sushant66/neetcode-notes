# Car Fleet

Question Link: https://neetcode.io/problems/car-fleet/question
Solution Link: https://neetcode.io/solutions/car-fleet

## Pattern
Stack

## Core Idea
Sort cars from closest to target to farthest. Compute each car's time to target; if a car behind arrives no later than the fleet ahead, it merges into that fleet.

## When To Use This Pattern
Use this when sorted positions determine whether later elements merge into earlier groups based on computed arrival times.

## Algorithm
1. Pair each car's position with its speed.
2. Sort pairs in descending order by position.
3. For each car, compute `(target - position) / speed`.
4. Push the time onto a stack.
5. If the new time is less than or equal to the time before it, pop it because it merges with that fleet.
6. Return the stack size.

## Why This Works
Cars closer to the target define fleets ahead. A car behind that reaches the target at the same time or earlier catches that fleet and cannot pass it.

## Other Approaches
- Iteration: Sorts cars the same way and tracks only the previous fleet time. A car forms a new fleet only when its time is greater than the previous fleet time.

## Complexity
Time: O(n log n)
Space: O(n)

## Mistakes / Edge Cases
- Sort cars by position in descending order.
- Cars with equal arrival time merge, so use `<=` for fleet merging.
- Use floating-point division for arrival times in languages with integer division.
