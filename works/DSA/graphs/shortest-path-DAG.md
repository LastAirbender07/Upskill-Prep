## Shortest Path in Directed Acyclic Graph (DAG) from a given source vertex

To find the shortest path in a DAG from a given source vertex, we can use topological sorting. Once we have the topological order of the vertices, we can relax the edges in that order. This ensures that each vertex is processed only after all its predecessors have been processed, leading to an efficient O(V + E) solution.

### Algorithm

1. Perform topological sorting of the DAG.
2. Initialize distances from the source vertex to all other vertices as infinity, except for the source vertex itself, which should be 0.
3. Process each vertex in topological order:
   - For each neighbor `v` of the current vertex `u`, if the distance to `v` can be minimized by going through `u`, update the distance to `v`.
4. After processing all vertices, the distance array contains the shortest distances from the source to all other vertices.
5. **Video:** [Shortest Path in DAG](https://www.youtube.com/watch?v=ZUFQfFaU-8U)
6. **Sample Problem:** [Shortest Path in DAG - GeeksforGeeks](https://www.geeksforgeeks.org/problems/shortest-path-in-directed-acyclic-graph/1)

### Time Complexity
- O(V + E), where V is the number of vertices and E is the number of edges.

### Space Complexity
- O(V) for storing distances and the topological order.

### Problem Agnostic Solution
```python
from collections import defaultdict, deque

def shortest_path_dag(vertices, edges, source):
    graph = defaultdict(list)
    for u, v, w in edges:
        graph[u].append((v, w))

    # Topological sort using DFS
    visited = [False] * vertices
    topo_order = []

    def dfs(u):
        visited[u] = True
        for v, _ in graph[u]:
            if not visited[v]:
                dfs(v)
        topo_order.append(u)

    for i in range(vertices):
        if not visited[i]:
            dfs(i)

    topo_order.reverse()

    # Initialize distances
    dist = [float('inf')] * vertices
    dist[source] = 0

    # Relax edges in topological order
    for u in topo_order:
        if dist[u] != float('inf'):
            for v, w in graph[u]:
                if dist[v] > dist[u] + w:
                    dist[v] = dist[u] + w

    return dist
```