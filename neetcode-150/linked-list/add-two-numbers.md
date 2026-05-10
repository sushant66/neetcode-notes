# Add Two Numbers

Question Link: https://neetcode.io/problems/add-two-numbers/question
Solution Link: https://neetcode.io/solutions/add-two-numbers

## Pattern
Iteration / Carry Propagation

## Core Idea
Add digits from both linked lists along with carry, create a new digit node, and continue until both lists and carry are exhausted.

## When To Use This Pattern
Use this when numbers are stored digit-by-digit in reverse order and addition can proceed from least significant digit to most significant digit.

## Algorithm
1. Create a dummy node and set `cur` to it.
2. Set `carry = 0`.
3. While `l1`, `l2`, or `carry` exists, read current digits or `0`.
4. Compute `val = v1 + v2 + carry`.
5. Update `carry = val // 10` and digit `val % 10`.
6. Append a new node with the digit.
7. Move `l1`, `l2`, and `cur` forward.
8. Return `dummy.next`.

## Why This Works
The lists are in reverse order, so each step adds the current place value and forwards carry to the next place.

## Other Approaches
- Recursion: Recursively processes both lists and carry, returning a node for each digit. This matches the same addition logic but uses O(m + n) stack space.

## Complexity
Time: O(m + n)
Space: O(1) extra space; O(max(m, n)) for the output list

## Mistakes / Edge Cases
- Continue while there is a final carry.
- Continue when either list still has nodes, not only while both do.
