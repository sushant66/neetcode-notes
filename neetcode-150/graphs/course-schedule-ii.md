# Course Schedule II

Question Link: https://neetcode.io/problems/course-schedule-ii/question
Solution Link: https://neetcode.io/solutions/course-schedule-ii

## Pattern
Topological Sort / DFS

## Core Idea
Use DFS to detect cycles and append each course after all its prerequisites are processed, which builds a valid topological order.

## When To Use This Pattern
Use this when dependency constraints require an actual valid ordering, not just a yes/no feasibility answer.

## Algorithm
1. Build a graph from each course to its prerequisites.
2. Keep `cycle` for the current DFS path and `visit` for fully processed courses.
3. DFS each course.
4. If a course is revisited in `cycle`, return `[]`.
5. DFS all prerequisites first.
6. After they finish, add the course to the output.
7. Return the built ordering if all DFS calls succeed.

## Why This Works
Adding a node after its prerequisites is postorder over the dependency graph, which is exactly a topological ordering when no cycle exists.

## Other Approaches
- Topological Sort (Kahn's Algorithm): Remove indegree-0 courses with BFS and return the resulting order if all courses are processed.

## Complexity
Time: O(V + E)
Space: O(V + E)

## Mistakes / Edge Cases
- Separate current-path tracking from fully processed tracking.
- A cycle means the answer must be an empty list.
- Be consistent about edge direction when building the graph.

