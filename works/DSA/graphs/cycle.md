## Cycle Detection in Graphs - Directed and Undirected

Cycle detection is an important concept in graph theory. It helps in identifying whether a graph contains a cycle or not. The approach to detect cycles differs for directed and undirected graphs.

### Cycle Detection in Undirected Graphs

In an undirected graph, a cycle can be detected using Depth First Search (DFS). The idea is to traverse the graph using DFS and keep track of visited vertices. If we encounter a vertex that has already been visited and is not the parent of the current vertex, then a cycle exists.

### Cycle Detection in Directed Graphs

In a directed graph, cycle detection can also be done using DFS. We maintain a recursion stack (path visited array) to keep track of vertices in the current path. If we encounter a vertex that is already in the recursion stack, then a cycle exists.

- **Time Complexity:** O(V + E), where V is the number of vertices and E is the number of edges in the graph.
- **Space Complexity:** O(V), where V is the number of vertices in the graph. This is due to the recursion stack used in DFS.
- **Video:** [Cycle Detection in Graphs](https://www.youtube.com/watch?v=9twcmtQj4DU)

**General Idea:**
1. For undirected graphs, use DFS and check if a visited vertex is not the parent of the current vertex.
2. For directed graphs, use DFS with a recursion stack to check if a vertex is already in the current path.
3. Solve sample problem (undirected graph): https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1
4. Solve sample problem (directed graph): https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1

**Problem Agnostic Solution:**
```python
# Problem agnostic solution for cycle detection in undirected graphs using BFS
from collections import deque

class Solution:
    def isCycle(self, adj: list) -> bool:
        n = len(adj)
        visited = set()

        for i in range(n):
            if i in visited: continue

            q = deque([(i, -1)])
            visited.add(i)

            while q:
                node, parent = q.popleft()

                for adj_node in adj[node]:
                    if adj_node not in visited:
                        q.append((adj_node, node))
                        visited.add(adj_node)

                    elif adj_node != parent:
                        return True

        return False

# Problem agnostic solution for cycle detection in directed graphs using DFS
class SolutionDirected:
    def isCycle(self, adj: list) -> bool:
        n = len(adj)
        visited = [False] * n
        path_visited = [False] * n

        def dfs(node):
            visited[node] = True
            path_visited[node] = True

            for adj_node in adj[node]:
                if not visited[adj_node]:
                    if dfs(adj_node):
                        return True
                elif path_visited[adj_node]:
                    return True

            path_visited[node] = False
            return False

        for i in range(n):
            if not visited[i]:
                if dfs(i):
                    return True

        return False
```