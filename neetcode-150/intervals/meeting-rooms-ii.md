# Meeting Rooms II

Question Link: https://neetcode.io/problems/meeting-schedule-ii/
Solution Link: https://neetcode.io/solutions/meeting-rooms-ii

## Pattern
Greedy

## Core Idea
Convert each meeting into start and end events, sweep the timeline from left to right, and track the maximum number of simultaneously active meetings. That maximum is the number of rooms required.

## When To Use This Pattern
Use this when interval concurrency can be answered by counting how many intervals are active at each point in time.

## Algorithm
1. Convert every meeting into one start event and one end event.
2. Sort all events by time with the approach’s tie handling.
3. Sweep through the events from left to right.
4. Increase the active count on a start event.
5. Decrease the active count on an end event.
6. Track the maximum active count during the sweep and return it.

## Why This Works
Each active meeting consumes one room. The peak number of active meetings during the sweep is exactly the minimum number of rooms needed.

## Other Approaches
- Min Heap: Track the earliest ending meeting room and reuse rooms as soon as they become available.
- Sweep Line Algorithm: Use timeline events directly to track how many meetings overlap at once.
- Two Pointers: Sort start times and end times separately, then sweep both arrays to count active rooms.

## Complexity
Time: O(nlogn)
Space: O(n)

## Mistakes / Edge Cases
- The comparison used to reuse or free a room has to match the chosen event ordering.
- Meetings must be sorted or eventized before processing.
- The final answer is the maximum concurrent count, not just the heap size at the end of one specific step.
