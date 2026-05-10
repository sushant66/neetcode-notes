# Longest Substring Without Repeating Characters

Question Link: https://neetcode.io/problems/longest-substring-without-duplicates/question
Solution Link: https://neetcode.io/solutions/longest-substring-without-repeating-characters

## Pattern
Sliding Window / Hash Map

## Core Idea
Store the last index where each character appeared. When a duplicate appears, jump the left pointer to one position after the previous occurrence, without moving it backward.

## When To Use This Pattern
Use this when a window must contain unique characters and duplicate positions can be tracked with a hash map.

## Algorithm
1. Create a map `mp` for the last index of each character.
2. Set `l = 0` and `res = 0`.
3. Iterate through the string with right pointer `r`.
4. If `s[r]` is already in the map, set `l = max(mp[s[r]] + 1, l)`.
5. Update `mp[s[r]] = r`.
6. Update `res` with `r - l + 1`.
7. Return `res`.

## Why This Works
The map remembers where duplicates last appeared. Jumping `l` past the duplicate keeps the window valid while preserving the longest possible current window.

## Other Approaches
- Brute Force: Starts at every index and extends until a repeated character appears. It is guaranteed to find the answer but is slower because it restarts work.
- Sliding Window: Maintains a set of characters in the current window and removes from the left until duplicates are gone. This is O(n), but removes characters one by one instead of jumping directly.

## Complexity
Time: O(n)
Space: O(m)

## Mistakes / Edge Cases
- Use `max(left, lastIndex[char] + 1)` so the left pointer never moves backward.
- Update the character's last index after processing each character.
- Window size is `right - left + 1`.
