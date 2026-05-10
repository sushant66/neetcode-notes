# Merge Triplets to Form Target Triplet

Question Link: https://neetcode.io/problems/merge-triplets-to-form-target/
Solution Link: https://neetcode.io/solutions/merge-triplets-to-form-target-triplet

## Pattern
Greedy (Optimal)

## Core Idea
Ignore any triplet that exceeds the target in any position, because merge values can only increase. Then check whether valid triplets can cover each target coordinate independently.

## When To Use This Pattern
Use this when combining items only increases coordinates, so anything already above the target is permanently unusable.

## Algorithm
1. Iterate through the triplets.
2. Skip any triplet with a value larger than the target at any index.
3. For valid triplets, track whether each target position can be matched exactly.
4. Return true only if all three target positions can be satisfied.

## Why This Works
Merging takes coordinate-wise maximums, so an oversized value can never be corrected later. If each target coordinate is achievable from valid triplets, merging those triplets produces the target exactly.

## Other Approaches
- Greedy: Filter invalid triplets and collect which target indices can be matched using a set or equivalent tracking structure.

## Complexity
Time: O(n)
Space: O(1)

## Mistakes / Edge Cases
- Any triplet exceeding the target in one position must be ignored.
- Do not look only for a single triplet equal to the target.
- Filtering invalid triplets is required before checking coordinate coverage.
