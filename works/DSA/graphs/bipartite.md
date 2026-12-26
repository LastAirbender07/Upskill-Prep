## Bipartite Graph Detection

A bipartite graph is a graph whose vertices can be divided into two disjoint sets such that no two vertices within the same set are adjacent. In other words, all edges connect a vertex from one set to a vertex from the other set.

**General Idea**:
1. The main idea is a graph is not bipartite if it contains an odd-length cycle. This is because in a bipartite graph, vertices can be colored using two colors such that no two adjacent vertices have the same color. If an odd-length cycle exists, it is impossible to color the vertices with two colors without having two adjacent vertices with the same color - other type of graphs such as linear chains or even-length cycles can be bipartite.
2. To check if a graph is bipartite, we can try to color the graph using two colors while performing a BFS or DFS traversal. If we find a vertex that has the same color as one of its adjacent vertices, the graph is not bipartite. Otherwise, it is bipartite.
3. If the graph is disconnected, we need to check each connected component separately to ensure the entire graph is bipartite.
4. If we successfully color all vertices without conflicts, the graph is bipartite.

- **Time Complexity:** O(V + E), where V is the number of vertices and E is the number of edges in the graph.
- **Space Complexity:** O(V), where V is the number of vertices in the graph. This is due to the color array used to store the colors of the vertices.
- **Video:** [Bipartite Graph Detection](https://www.youtube.com/watch?v=KG5YFfR0j8A)
- **Sample Problem:** [Check if a Graph is Bipartite](https://www.geeksforgeeks.org/problems/bipartite-graph/1)

**Problem Agnostic Solution:**
```python
from collections import deque

class Solution:
    def isBipartite(self, adj: list) -> bool:
        n = len(adj)
        color = [-1] * n

        for i in range(n):
            if color[i] != -1:
                continue

            q = deque([i])
            color[i] = 0

            while q:
                node = q.popleft()

                for adj_node in adj[node]:
                    if color[adj_node] == -1:
                        color[adj_node] = 1 - color[node]
                        q.append(adj_node)
                    elif color[adj_node] == color[node]:
                        return False

        return True
```
