# Cheapest Flights Within K Stops

Question Link: https://neetcode.io/problems/cheapest-flight-path/question
Solution Link: https://neetcode.io/solutions/cheapest-flights-within-k-stops

## Pattern
Shortest Path Faster Algorithm

## Core Idea
Use a queue to propagate only improved states, while carrying both current cost and stops used so the stop limit is enforced.

## When To Use This Pattern
Use this when shortest-path relaxation must respect a maximum-edge-count constraint instead of unrestricted path length.

## Algorithm
1. Build an adjacency list from flights.
2. Initialize `prices[src] = 0` and all others to infinity.
3. Start a queue with `(0, src, 0)`.
4. Pop `(cost, node, stops)`.
5. If `stops > k`, skip expansion.
6. For each outgoing flight, compute `nextCost`.
7. If `nextCost` improves `prices[neighbor]`, update it and push `(nextCost, neighbor, stops + 1)`.
8. Return `prices[dst]` if reachable, else `-1`.

## Why This Works
Only states that improve the known best price keep propagating through the graph, while the stop counter prevents relaxations from exceeding the allowed path length.

## Other Approaches
- Dijkstra's Algorithm: Use a min-heap where the state includes both city and stops used.
- Bellman Ford Algorithm: Relax all flights exactly `k + 1` times using a temporary array each round.

## Complexity
Time: O(n * k)
Space: O(n + m)

## Mistakes / Edge Cases
- `k` stops means at most `k + 1` flights.
- Bellman-Ford needs a temporary array per round.
- Standard Dijkstra without stop-aware state is not enough.

