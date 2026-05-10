# Serialize And Deserialize Binary Tree

Question Link: https://neetcode.io/problems/serialize-and-deserialize-binary-tree/question
Solution Link: https://neetcode.io/solutions/serialize-and-deserialize-binary-tree

## Pattern
Depth First Search / Preorder Serialization

## Core Idea
Serialize the tree with preorder traversal and explicit null markers so structure and values can be reconstructed exactly.

## When To Use This Pattern
Use this when a tree must be converted to a string and rebuilt without losing null-child structure.

## Algorithm
1. Serialize with preorder traversal.
2. For each node, append its value.
3. For null children, append a null marker.
4. Join the tokens into a string.
5. To deserialize, read tokens in preorder order.
6. If the next token is the null marker, return null.
7. Otherwise create a node and recursively build its left and right children.

## Why This Works
Preorder plus null markers uniquely identifies the full tree structure and node values, so recursive parsing can rebuild the tree exactly.

## Other Approaches
- Breadth First Search: Serializes the tree level by level with null markers using a queue.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Null markers are required to preserve structure.
- Consume tokens in the same order used during serialization.

