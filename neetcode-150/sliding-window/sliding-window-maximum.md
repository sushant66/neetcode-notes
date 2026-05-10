# Sliding Window Maximum

Question Link: https://neetcode.io/problems/sliding-window-maximum/question
Solution Link: https://neetcode.io/solutions/sliding-window-maximum

## Pattern
Deque / Monotonic Queue

## Core Idea
Store indices in a deque in decreasing order of their values. The front of the deque always points to the maximum of the current window.

## When To Use This Pattern
Use this when maintaining the maximum of a fixed-size sliding window and elements can be added and removed from both ends.

## Algorithm
1. Create an empty output list and an empty deque of indices.
2. Move the right pointer through `nums`.
3. Before adding `r`, pop from the back while `nums[q[-1]] < nums[r]`.
4. Append `r` to the deque.
5. If the left pointer has passed the front index, pop from the front.
6. Once the window size reaches `k`, append `nums[q[0]]` to output.
7. Move the left pointer after recording a full window.
8. Return output.

## Why This Works
Smaller values behind a larger new value cannot become a future maximum, so they are removed. The deque keeps only useful candidates, with the current maximum at the front.

## Other Approaches
- Brute Force: Scans every window of size `k` and picks the maximum. This is easy to understand but costs O(n * k) time.
- Segment Tree: Builds a range maximum structure and queries each window. This answers range maximums faster than brute force but costs O(n log n) time and O(n) space.
- Heap: Stores values with indices in a max heap and removes expired indices lazily. This works but costs O(n log n) time and O(n) space.
- Dynamic Programming: Uses block-based `leftMax` and `rightMax` arrays to answer each window maximum. This gives O(n) time but uses O(n) space.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Store indices in the deque, not values.
- The first valid window exists when `right >= k - 1`.
- Maintain decreasing order in the deque.
- The output size is `n - k + 1`.
- Segment tree range queries use the inclusive range `[i, i + k - 1]`.
