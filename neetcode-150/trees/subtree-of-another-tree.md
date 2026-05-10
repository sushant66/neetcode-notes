# Subtree of Another Tree

Question Link: https://neetcode.io/problems/subtree-of-a-binary-tree/question
Solution Link: https://neetcode.io/solutions/subtree-of-another-tree

## Pattern
Depth First Search

## Core Idea
Traverse the main tree and, at each node, check whether the subtree rooted there is exactly the same as `subRoot`.

## When To Use This Pattern
Use this when one tree must be matched exactly against every possible root position in another tree.

## Algorithm
1. If `subRoot` is null, return `true`.
2. If `root` is null, return `false`.
3. Check whether the current trees are the same using a tree equality helper.
4. If they are the same, return `true`.
5. Otherwise, recursively check `root.left` and `root.right`.

## Why This Works
Any valid subtree match must start at some node in `root`. DFS visits every possible start node and uses exact tree comparison at each one.

## Other Approaches
- Serialization And Pattern Matching: Serializes both trees with null markers and uses pattern matching on the serialized strings to detect subtree inclusion in O(m + n) time.

## Complexity
Time: O(m * n) in the recursive comparison approach
Space: O(m + n)

## Mistakes / Edge Cases
- A subtree must match full structure, not just values.
- Null children must appear in the same positions during equality checks.

