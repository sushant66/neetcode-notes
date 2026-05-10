# Detect Squares

Question Link: https://neetcode.io/problems/count-squares/
Solution Link: https://neetcode.io/solutions/detect-squares

## Pattern
Hash Map - II

## Core Idea
For the query point `(x1, y1)`, iterate through points on the same vertical line `(x1, y2)`. Each such point determines a potential square side length and therefore the two possible x-coordinates for completing a square to the left or right.

## When To Use This Pattern
Use this when geometric counting can be reduced to fixing one aligned partner and looking up the remaining required corners by frequency.

## Algorithm
1. Store added points with counts in a hash map.
2. For a query point, iterate through points sharing the same x-coordinate.
3. Use each vertical partner to compute the square side length.
4. Check the two possible squares, one to the right and one to the left.
5. Multiply the counts of the three required partner points and add them to the answer.

## Why This Works
An axis-aligned square is fully determined once one vertical partner of the query point is chosen. The remaining two corners then have fixed coordinates, so their frequencies can be looked up directly.

## Other Approaches
- Hash Map - I: Use a different point-indexing structure while still counting valid square completions with frequency lookups.

## Complexity
Time: O(n)
Space: O(n)

## Mistakes / Edge Cases
- Both possible diagonal directions have to be checked.
- Duplicate points contribute multiplicatively and cannot be ignored.
- Do not confuse diagonal candidates with adjacent side points.
