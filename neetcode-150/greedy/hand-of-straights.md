# Hand of Straights

Question Link: https://neetcode.io/problems/hand-of-straights/
Solution Link: https://neetcode.io/solutions/hand-of-straights

## Pattern
Hash Map

## Core Idea
Use a frequency map and repeatedly form groups from the smallest possible start of each consecutive run. NeetCode’s optimal solution walks left to the earliest start, then keeps building consecutive groups while counts remain.

## When To Use This Pattern
Use this when every value must be consumed exactly once into fixed-size consecutive groups and the smallest available start controls valid grouping.

## Algorithm
1. If the hand size is not divisible by `groupSize`, return `false`.
2. Build a frequency map of the cards.
3. For each number, walk left to the earliest possible start of its run.
4. While that start still has remaining cards, build one full consecutive group of size `groupSize`.
5. Decrement the count of every card used in the group.
6. If any required card is missing, return `false`.
7. If all groups are formed, return `true`.

## Why This Works
Any valid group must begin at the smallest available card in its run. Forming groups from that earliest start prevents leaving behind cards that can no longer be placed later.

## Other Approaches
- Sorting: Sort the cards and greedily build consecutive groups in order.
- Heap: Use a min-heap to always start from the smallest remaining card.
- Ordered Map: Keep counts in sorted-key order and repeatedly consume consecutive runs.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Fail early if the hand size is not divisible by the group size.
- Start groups from the smallest available card in a run.
- Every card used in a group must have its count decremented correctly.
