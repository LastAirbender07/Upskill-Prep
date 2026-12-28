## Topological Sort for directed acyclic graphs (DAGs)

Topological sorting of a directed acyclic graph (DAG) is a linear ordering of its vertices such that for every directed edge `uv` from vertex `u` to vertex `v`, `u` comes before `v` in the ordering. Topological sorting is possible only for DAGs.
- Use Kahn's Algorithm when you need to detect cycles and maintain a simple, iterative approach.
- Use the DFS-based approach when you need to understand the structure of the graph or when working with problems related to strongly connected components.
- Both algorithms have the same time complexity of O(V + E), so the choice often depends on the specific requirements of the problem and personal preference.

### Algorithms for Topological Sort

1. **Kahn's Algorithm (BFS based)**
2. **Depth-First Search (DFS) based approach**

### Kahn's Algorithm (BFS based)

1. Compute in-degree (number of incoming edges) for each vertex.
2. Initialize a queue and enqueue all vertices with in-degree 0.
3. While the queue is not empty:
   - Dequeue a vertex `u` from the queue and add it to the topological order.
   - For each neighbor `v` of `u`, decrease its in-degree by 1.
   - If in-degree of `v` becomes 0, enqueue `v`.
4. If all vertices are processed, the topological order is valid; otherwise, the graph has a cycle.

- **Time Complexity:** O(V + E), where V is the number of vertices and E is the number of edges.
- **Space Complexity:** O(V) for storing in-degrees and the queue.

### Depth-First Search (DFS) based approach

1. Initialize all vertices as not visited.
2. For each unvisited vertex, perform a DFS.
3. During the DFS, after visiting all neighbors of a vertex, push it onto a stack.
4. After the DFS is complete for all vertices, pop vertices from the stack to get the topological order.

- **Time Complexity:** O(V + E), where V is the number of vertices and E is the number of edges.
- **Space Complexity:** O(V) for the recursion stack and the stack used for topological ordering.

### Notes
- Topological sorting is only applicable to Directed Acyclic Graphs (DAGs). If the graph contains a cycle, topological sorting is not possible.
- Kahn's Algorithm is useful for detecting cycles in a graph as well. If the number of vertices processed is less than the total number of vertices, the graph contains a cycle.
- The DFS-based approach can also be used to detect cycles by checking for back edges during the DFS traversal.
- There can be multiple valid topological orders for a given DAG.
- In practice, Kahn's Algorithm is often preferred for its simplicity and ability to detect cycles, while the DFS-based approach is useful for understanding the structure of the graph and for certain applications like finding strongly connected components.

**Problem Agnostic Solutions**
```python
from collections import deque, defaultdict

def kahn_topological_sort(vertices, edges):
    in_degree = [0] * vertices
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        in_degree[v] += 1
    queue = deque([i for i in range(vertices) if in_degree[i] == 0])
    topo_order = []
    while queue:
        u = queue.popleft()
        topo_order.append(u)
        for v in graph[u]:
            in_degree[v] -= 1
            if in_degree[v] == 0:
                queue.append(v)
    if len(topo_order) == vertices:
        return topo_order
    else:
        return []  # Graph has a cycle

def dfs_topological_sort(vertices, edges):
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
    visited = [False] * vertices
    stack = []

    def dfs(u):
        visited[u] = True
        for v in graph[u]:
            if not visited[v]:
                dfs(v)
        stack.append(u)

    for i in range(vertices):
        if not visited[i]:
            dfs(i)
    return stack[::-1]
```