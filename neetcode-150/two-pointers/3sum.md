# 3Sum

Question Link: https://neetcode.io/problems/three-integer-sum/question
Solution Link: https://neetcode.io/solutions/3sum

## Pattern
Sorting + Two Pointers

## Core Idea
Sort the array, fix one number, then use two pointers to find the other two numbers that make the sum zero.

## When To Use This Pattern
Use this when sorting enables duplicate handling and two pointers can find pairs that sum to a target.

## Algorithm
1. Sort the array.
2. Loop through the array with index `i` and value `a`.
3. If `a > 0`, break.
4. Skip duplicate values for the first number.
5. Set `l = i + 1` and `r = len(nums) - 1`.
6. While `l < r`, compute `threeSum = a + nums[l] + nums[r]`.
7. If `threeSum > 0`, move `r` left.
8. If `threeSum < 0`, move `l` right.
9. If `threeSum == 0`, add the triplet, move both pointers inward, and skip duplicate values at the left pointer.
10. Return all valid triplets.

## Why This Works
Sorting makes duplicate handling possible and makes pointer movement predictable. After fixing one value, moving the left pointer increases the sum and moving the right pointer decreases it.

## Other Approaches
- Brute Force: Tries every possible triplet and stores unique valid triplets in a set. This guarantees all triplets but costs O(n^3) time.
- Hash Map: Sorts the array, uses counts to check the needed third value, and skips duplicates. This improves to O(n^2) time but uses O(n) space.

## Complexity
Time: O(n^2)
Space: O(1) or O(n) extra space depending on the sorting algorithm; O(m) space for the output list

## Mistakes / Edge Cases
- Skip duplicates for the first element and the left pointer after finding a valid triplet.
- Sort the array before applying two pointers.
- Break when `nums[i] > 0`, not when `nums[i] >= 0`, so `[0, 0, 0]` is not missed.
