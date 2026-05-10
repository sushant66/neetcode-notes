# Task Scheduler

Question Link: https://neetcode.io/problems/task-scheduling/question
Solution Link: https://neetcode.io/solutions/task-scheduler

## Pattern
Greedy / Frequency Counting

## Core Idea
Count how many idle slots the most frequent task creates, then let the other tasks fill those slots as much as possible.

## When To Use This Pattern
Use this when the schedule length is driven by the most frequent item and cooldown gaps can be reasoned about directly.

## Algorithm
1. Count the frequency of each task.
2. Find `maxf`, the maximum frequency.
3. Compute initial idle slots as `(maxf - 1) * n`.
4. For every other task count `c`, subtract `min(maxf - 1, c)` from the idle slots.
5. If idle slots remain positive, add them to `len(tasks)`.
6. Otherwise return `len(tasks)`.

## Why This Works
The most frequent task determines the minimum number of gaps that must exist. Every other task can only fill those gaps up to the number of available slots, so the final answer is the task count plus whatever idle space cannot be filled.

## Other Approaches
- Brute Force: Simulate the CPU one time unit at a time and pick the best valid task each step. This works but is much slower.
- Max-Heap: Always run the most frequent available task and use a cooldown queue for blocked tasks. This is efficient, but the frequency-counting formula is simpler and faster here.

## Complexity
Time: O(m)
Space: O(1)

## Mistakes / Edge Cases
- The greedy logic depends on prioritizing the most frequent task. Picking arbitrary tasks can create extra idle time.
- Cooldown timing is easy to get off by one in simulation-based approaches.
- In the formula, count how many tasks share the maximum frequency. Ignoring ties underestimates the schedule length.

