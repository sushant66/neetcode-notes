# Evaluate Reverse Polish Notation

Question Link: https://neetcode.io/problems/evaluate-reverse-polish-notation/question
Solution Link: https://neetcode.io/solutions/evaluate-reverse-polish-notation

## Pattern
Stack

## Core Idea
Push numbers onto a stack. When an operator appears, pop the two most recent numbers, apply the operator, and push the result back.

## When To Use This Pattern
Use this when operators apply to the most recent operands, as in postfix expressions.

## Algorithm
1. Create an empty stack.
2. Iterate through each token.
3. If the token is a number, convert it to an integer and push it.
4. If the token is an operator, pop the top two numbers.
5. Apply the operator in the correct operand order.
6. Push the result back onto the stack.
7. Return the final remaining stack value.

## Why This Works
Reverse Polish Notation always applies an operator to the two most recent operands. A stack keeps those operands available in the correct order.

## Other Approaches
- Brute Force: Repeatedly scans the token list for an operator, evaluates the two tokens before it, and replaces all three with the result. This works but repeatedly rebuilds and rescans the list.
- Doubly Linked List: Builds a linked list of tokens, then replaces each operand-operand-operator group with one result node. This runs in O(n) time but still uses O(n) space and more structure.
- Recursion: Processes tokens from the end and recursively evaluates operands for each operator. This mirrors the expression tree and runs in O(n) time with O(n) space.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- For subtraction and division, the first pop is the right operand and the second pop is the left operand.
- Division truncates toward zero.
- Negative numbers like `-3` are numbers, not operators.
