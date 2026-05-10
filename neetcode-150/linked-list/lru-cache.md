# LRU Cache

Question Link: https://neetcode.io/problems/lru-cache/question
Solution Link: https://neetcode.io/solutions/lru-cache

## Pattern
Hash Map + Doubly Linked List

## Core Idea
Use a hash map for O(1) key lookup and a doubly linked list to move nodes to most-recent position or remove the least-recent node in O(1).

## When To Use This Pattern
Use this when cache access and eviction both need constant-time updates to recency order.

## Algorithm
1. Store `key -> node` in a hash map.
2. Keep dummy `left` and `right` nodes for least-recent and most-recent boundaries.
3. `remove(node)` unlinks a node from the list.
4. `insert(node)` inserts a node before `right`.
5. On `get`, return `-1` if missing; otherwise remove and reinsert the node, then return its value.
6. On `put`, remove the existing node if present.
7. Insert the new node and store it in the map.
8. If capacity is exceeded, remove `left.next` and delete its key from the map.

## Why This Works
The hash map locates nodes immediately, and the doubly linked list keeps usage order with O(1) remove and insert operations.

## Other Approaches
- Brute Force: Stores key-value pairs in a list and moves accessed items to the end. This makes `get` and `put` O(n).
- Built-In Data Structure: Uses an ordered map/dictionary to move accessed keys to the most recent position and evict the oldest key. This gives O(1) average operations with library support.

## Complexity
Time: O(1) for each `put()` and `get()` operation
Space: O(n)

## Mistakes / Edge Cases
- `get()` must update recency.
- When removing or inserting in the doubly linked list, update all required pointers.
- Store keys in list nodes so eviction can delete from the hash map in O(1).
