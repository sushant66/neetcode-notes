# Largest Rectangle In Histogram

Question Link: https://neetcode.io/problems/largest-rectangle-in-histogram/question
Solution Link: https://neetcode.io/solutions/largest-rectangle-in-histogram

## Pattern
Monotonic Stack

## Core Idea
Keep indices in a stack with increasing bar heights. When a shorter bar appears, pop taller bars and compute the rectangle where each popped bar is the limiting height.

## When To Use This Pattern
Use this when each element needs the nearest smaller boundary on both sides to determine its maximum span.

## Algorithm
1. Set `maxArea = 0`.
2. Use a stack to store indices of bars in increasing height order.
3. Loop from `i = 0` to `n`, using the extra step as a virtual bar of height `0`.
4. While the stack is not empty and the current height is less than or equal to the height at the stack top, pop the top index.
5. Use the popped height as the rectangle height.
6. If the stack is empty, width is `i`; otherwise width is `i - stack.top() - 1`.
7. Update `maxArea`.
8. Push the current index.
9. Return `maxArea`.

## Why This Works
When a shorter bar appears, the popped bar cannot extend farther right. The new stack top gives the nearest smaller bar on the left, so the full width for that popped height is known.

## Other Approaches
- Brute Force: Treats each bar as the shortest bar and expands left and right until a shorter bar appears. This works but costs O(n^2) time.
- Divide And Conquer (Segment Tree): Uses the minimum-height bar in a range to split the problem and a segment tree for range minimum queries. This costs O(n log n) time and O(n) space.
- Stack: Precomputes nearest smaller bars on the left and right with monotonic stacks, then computes each area. This runs in O(n) time with O(n) space.
- Stack (One Pass): Stores `(start_index, height)` pairs and computes areas when a shorter bar appears, then processes remaining bars at the end. This is O(n) time and O(n) space.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Width is based on exclusive smaller boundaries: `right - left - 1`.
- Process remaining stack elements, or use the virtual final bar.
- Be consistent about strict vs non-strict inequality for equal heights.
- Handle empty-stack width calculation explicitly.
- Single-element arrays and uniform-height arrays should still compute correctly.
