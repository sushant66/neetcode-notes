# Linked List Cycle

Question Link: https://neetcode.io/problems/linked-list-cycle-detection/question
Solution Link: https://neetcode.io/solutions/linked-list-cycle

## Pattern
Fast And Slow Pointers

## Core Idea
Move `slow` one step and `fast` two steps. If there is a cycle, the fast pointer eventually meets the slow pointer.

## When To Use This Pattern
Use this when detecting a cycle in a linked structure without extra space.

## Algorithm
1. Set `slow = head` and `fast = head`.
2. While `fast` and `fast.next` exist, move `slow` one step and `fast` two steps.
3. If `slow == fast`, return `true`.
4. If the loop ends, return `false`.

## Why This Works
If a cycle exists, the faster pointer keeps gaining on the slower pointer and eventually meets it inside the cycle. Without a cycle, `fast` reaches `null`.

## Other Approaches
- Hash Set: Stores every visited node and returns true if a node is seen again. This is straightforward but uses O(n) space.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- Check that `fast` and `fast.next` exist before moving `fast` two steps.
- Compare node references, not node values.
