# Encode and Decode Strings

Question Link: https://neetcode.io/problems/string-encode-and-decode/question
Solution Link: https://neetcode.io/solutions/encode-and-decode-strings

## Pattern
String Encoding / Length Prefix

## Core Idea
Encode each string as its length, a separator, and then the raw string. During decoding, read the length first and then take exactly that many characters.

## When To Use This Pattern
Use this when strings can contain any character, including separators, empty strings, or digits.

## Algorithm
1. Encode each string as `length#string`.
2. Concatenate all encoded pieces.
3. Decode by scanning until `#` to read the length.
4. Convert the length to an integer.
5. Read exactly that many characters as the next string.
6. Continue until the encoded string ends.

## Why This Works
The length prefix removes ambiguity. Even if the string contains `#` or digits, the decoder knows exactly where the string ends.

## Other Approaches
- Encoding & Decoding: Stores all string lengths first, separated by commas, then uses `#` before appending the actual strings. This is valid length-prefixing, but the optimal version attaches each string directly to its own length.

## Complexity
Time: O(n), where `n` is the total number of characters
Space: O(n)

## Mistakes / Edge Cases
- A delimiter-only approach breaks when strings contain the delimiter.
- Handle empty strings and an empty list.
- Multi-digit lengths require scanning until the separator, not reading one character.
