# AGENTS.md

## Project Goal

This repository contains DSA revision notes for NeetCode problems.

The notes are meant for fast future revision, not full tutorials. Keep them concise and focused on recognizing the pattern, remembering the core idea, and avoiding the mistakes highlighted by NeetCode.

## Source Of Truth

- Use NeetCode as the source of truth.
- For each problem, open the NeetCode question page and the NeetCode solution page.
- The algorithm, complexity, and pitfalls must strictly follow the NeetCode solution section.
- Do not add extra explanations, alternate approaches, edge cases, or personal DSA knowledge unless they are present in the NeetCode solution page.
- Write the notes in your own words, but preserve the meaning of NeetCode's solution.

## Browser Workflow

- Use `agent-browser` for browsing NeetCode.
- Run it in headed mode when opening NeetCode pages.
- Start from the NeetCode 150 practice page:
  `https://neetcode.io/practice/practice/neetcode150`
- Work section by section in the same order as NeetCode.
- Expand the section on the practice page to get the exact problem order.
- For each problem, visit the corresponding NeetCode solution page and base the note on that solution.

## Directory Structure

Use one folder per NeetCode section and one markdown file per problem.

Example:

```text
neetcode-150/
  arrays-and-hashing/
    contains-duplicate.md
    valid-anagram.md
    two-sum.md
```

Rules:

- Folder names should be lowercase kebab-case.
- Problem filenames should be lowercase kebab-case.
- Do not create one combined markdown file for an entire section.
- Keep each problem in its own file.

## Note Template

Use this structure for every problem:

```md
# Problem Name

Question Link:
Solution Link:

## Pattern

## Core Idea

## When To Use This Pattern

## Algorithm
1.
2.
3.

## Why This Works

## Other Approaches
-

## Complexity
Time: O()
Space: O()

## Mistakes / Edge Cases
-
```

The reusable template is stored in:

```text
dsa-note-template.md
```

## Content Rules

- Do not include full code in notes.
- Do not include a `Similar Problems` section.
- Include an `Other Approaches` section when NeetCode lists alternate approaches.
- `Other Approaches` must be 1-2 lines per approach.
- Only include alternate approaches shown on the NeetCode solution page.
- Keep each section short and revision-friendly.
- Prefer the optimal NeetCode solution when NeetCode presents multiple approaches.
- If NeetCode's optimal solution has a named approach, use that as the pattern.
- Include both:
  - `Question Link`
  - `Solution Link`
- Complexity must match the NeetCode solution page.
- Pitfalls should come from NeetCode's `Common Pitfalls` section when available.

## Current Completed Sections

The following sections have been split into individual problem files:

```text
neetcode-150/arrays-and-hashing/
neetcode-150/two-pointers/
neetcode-150/sliding-window/
neetcode-150/stack/
neetcode-150/binary-search/
neetcode-150/linked-list/
neetcode-150/trees/
neetcode-150/heap-priority-queue/
neetcode-150/backtracking/
neetcode-150/tries/
neetcode-150/graphs/
neetcode-150/advanced-graphs/
neetcode-150/1-d-dynamic-programming/
neetcode-150/2-d-dynamic-programming/
neetcode-150/greedy/
neetcode-150/intervals/
neetcode-150/math-and-geometry/
neetcode-150/bit-manipulation/
```
