# 10th-week-plan-and-code

------------------------------------------------------
Week 10: Graphs
------------------------------------------------------
Day 64: Graph representation (adjacency list)
Day 65: DFS, BFS traversal problems (LC #200, #695)
Day 66: Detect cycles in graph (LC #207)
Day 67: Shortest path BFS/Dijkstra (LC #1091)
Day 68: Topological sort (LC #210)
Day 69: Union-Find basics (LC #547)
Day 70: Practice graph problems

"""
Day 64: Graph Representation – Adjacency List
Author: [Your Name]
Date: [Today's Date]

Topic:
Understanding how to represent graphs using adjacency lists.

Graph types:
1️⃣ Undirected Graph
2️⃣ Directed Graph
3️⃣ Weighted Graph
"""

# ----------------------------------------------------
# 🧩 Graph Representation (Adjacency List)
# ----------------------------------------------------
"""
A graph G(V, E) consists of:
- Vertices (V)
- Edges (E)

We can represent it as:
adj = {
   node1: [list_of_neighbors],
   node2: [list_of_neighbors],
   ...
}

For weighted graphs:
adj = {
   node1: [(neighbor, weight), ...],
   ...
}
"""

from collections import defaultdict

# ----------------------------------------------------
# 1️⃣ Undirected Graph
# ----------------------------------------------------
class UndirectedGraph:
    def __init__(self):
        self.graph = defaultdict(list)

    def add_edge(self, u, v):
        """Adds an undirected edge between u and v."""
        self.graph[u].append(v)
        self.graph[v].append(u)

    def display(self):
        """Displays adjacency list."""
        for node in self.graph:
            print(f"{node} -> {self.graph[node]}")


# ----------------------------------------------------
# 2️⃣ Directed Graph
# ----------------------------------------------------
class DirectedGraph:
    def __init__(self):
        self.graph = defaultdict(list)

    def add_edge(self, u, v):
        """Adds a directed edge u → v."""
        self.graph[u].append(v)

    def display(self):
        for node in self.graph:
            print(f"{node} -> {self.graph[node]}")


# ----------------------------------------------------
# 3️⃣ Weighted Graph
# ----------------------------------------------------
class WeightedGraph:
    def __init__(self):
        self.graph = defaultdict(list)

    def add_edge(self, u, v, w, directed=False):
        """Adds an edge with weight w. 
        If directed=False, adds both directions."""
        self.graph[u].append((v, w))
        if not directed:
            self.graph[v].append((u, w))

    def display(self):
        for node in self.graph:
            print(f"{node} -> {self.graph[node]}")


# ----------------------------------------------------
# Example Usage
# ----------------------------------------------------
if __name__ == "__main__":
    print("🔹 Undirected Graph:")
    ug = UndirectedGraph()
    ug.add_edge(1, 2)
    ug.add_edge(1, 3)
    ug.add_edge(2, 4)
    ug.display()

    print("\n🔹 Directed Graph:")
    dg = DirectedGraph()
    dg.add_edge(1, 2)
    dg.add_edge(2, 3)
    dg.add_edge(3, 1)
    dg.display()

    print("\n🔹 Weighted Graph:")
    wg = WeightedGraph()
    wg.add_edge(1, 2, 5)
    wg.add_edge(1, 3, 2)
    wg.add_edge(2, 4, 7)
    wg.display()


# ----------------------------------------------------
# 🧠 Key Takeaways:
# ----------------------------------------------------
# ✅ Adjacency List is more space-efficient than Adjacency Matrix.
# ✅ Used for most graph algorithms (BFS, DFS, Dijkstra, etc.)
# ✅ Undirected graphs → Add both (u,v) and (v,u)
# ✅ Directed graphs → Add only (u → v)
# ✅ Weighted graphs → Store (neighbor, weight) pairs
#
# 🚀 Next Steps:
#   - Day 65: BFS and DFS Traversal
#   - Day 66: Detect Cycle in Graph
# ----------------------------------------------------
