# Product of Array Except Self

Question Link: https://neetcode.io/problems/products-of-array-discluding-self/question
Solution Link: https://neetcode.io/solutions/product-of-array-except-self

## Pattern
Prefix / Suffix Product

## Core Idea
The answer for each index is the product of everything before it times the product of everything after it.

## When To Use This Pattern
Use this when each output depends on all elements except the current one, and division is not allowed or is risky because of zeros.

## Algorithm
1. Create an output array.
2. Scan left to right, storing the product before each index.
3. Scan right to left with a running suffix product.
4. Multiply each output value by the suffix product after that index.
5. Return the output array.

## Why This Works
For index `i`, all elements except `nums[i]` are split into two independent parts: left of `i` and right of `i`.

## Other Approaches
- Brute Force: For each index, multiplies every other element directly. This is simple but costs O(n^2) time.
- Division: Computes the total product and divides by the current value. This is efficient when valid, but zeros require special handling.
- Prefix & Suffix: Builds separate prefix and suffix arrays, then combines them. This runs in O(n) time but uses O(n) extra space compared with the optimal output-array version.

## Complexity
Time: O(n)
Space: O(1) extra space, excluding the output array

## Mistakes / Edge Cases
- Division needs special handling for zeros; the prefix/suffix approach avoids that.
- Update the running product after using it for the current index.
- Be careful with off-by-one mistakes while building prefix and suffix products.
- Large products may overflow fixed-width integer types in some languages.
