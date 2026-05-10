# Course Schedule

Question Link: https://neetcode.io/problems/course-schedule/question
Solution Link: https://neetcode.io/solutions/course-schedule

## Pattern
Cycle Detection / DFS

## Core Idea
Treat courses and prerequisites as a directed graph and detect whether a cycle exists. If there is a cycle, finishing all courses is impossible.

## When To Use This Pattern
Use this when a dependency graph must be checked for feasibility rather than for an explicit ordering.

## Algorithm
1. Build a graph from each course to its prerequisites.
2. Keep a set for the current DFS path.
3. DFS each course.
4. If a course is seen again in the current path, a cycle exists.
5. If a course’s prerequisites are already cleared, it is safe.
6. After finishing a course, clear its prerequisite list to memoize success.

## Why This Works
Cycles in a directed prerequisite graph are exactly the impossible cases. DFS with current-path tracking detects those back edges.

## Other Approaches
- Topological Sort (Kahn's Algorithm): Repeatedly remove courses with indegree 0 and check whether all courses can be processed.

## Complexity
Time: O(V + E)
Space: O(V + E)

## Mistakes / Edge Cases
- Track the current DFS path, not just globally visited nodes.
- Check every course, including disconnected components.
- Build prerequisite edges in the direction your traversal expects.

