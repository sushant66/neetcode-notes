# Valid Parentheses

Question Link: https://neetcode.io/problems/validate-parentheses/question
Solution Link: https://neetcode.io/solutions/valid-parentheses

## Pattern
Stack

## Core Idea
Opening brackets are pushed onto a stack. When a closing bracket appears, it must match the most recent opening bracket at the top of the stack.

## When To Use This Pattern
Use this when items must be matched in last-opened, first-closed order.

## Algorithm
1. Create a stack for opening brackets.
2. Create a map from closing brackets to their matching opening brackets.
3. Iterate through each character.
4. If it is a closing bracket, check that the stack is not empty and the top matches.
5. If it matches, pop the stack; otherwise, return `false`.
6. If it is an opening bracket, push it.
7. Return `true` only if the stack is empty at the end.

## Why This Works
Valid parentheses must close the most recent unmatched opening bracket first. A stack directly models this LIFO order.

## Other Approaches
- Brute Force: Repeatedly removes valid pairs like `()`, `{}`, and `[]` until no more can be removed. This works but costs O(n^2) time and O(n) space.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Check that the stack is not empty before reading or popping the top.
- After processing all characters, the stack must be empty.
- Map closing brackets to opening brackets.
- Use a stack, not a queue, because matching follows LIFO order.
