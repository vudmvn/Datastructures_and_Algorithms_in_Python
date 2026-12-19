# Part 09: Graphs & Core Graph Algorithms

**Last updated:** December 19, 2026

> **Course:** Data Structures and Algorithms in Python (DSAI1002)  
> **Program:** Data Science in Finance and E-commerce (DSFE)  
> **Lecturer:** Dr. Minh Duc Vu (`minhvd@neu.edu.vn`) – National Economics University (NEU)

---

## 1. Learning Objectives & Graph Mathematical Model $G = (V, E)$

### 1.1. Learning Objectives

Linear data structures (arrays, linked lists, stacks, queues) model sequential $1\text{-to-}1$ relationships, while hierarchical structures (trees, heaps) model strict parent–child $1\text{-to-}k$ hierarchies without cycles. However, most real-world economic, financial, and digital ecosystems involve arbitrary **many-to-many** interactions. **Graphs** generalize both lists and trees into a universal mathematical abstraction for pairwise relationships.

After completing this lecture, students will be able to:

- Formulate real-world network problems mathematically as $G = (V, E)$ and apply fundamental graph invariants such as the **Handshaking Lemma**.
- Evaluate memory and time complexity trade-offs among **Adjacency Matrix**, **Adjacency List**, and **Edge List** representations for sparse versus dense graphs.
- Implement **Breadth-First Search (BFS)** and **Depth-First Search (DFS)** in $O(|V| + |E|)$ time to solve unweighted shortest paths, connected components, bipartiteness testing, and cycle detection in both undirected and directed graphs.
- Schedule dependent tasks on **Directed Acyclic Graphs (DAGs)** via **Kahn's In-Degree Algorithm** and **DFS Post-Order Reversal**.
- Construct **Disjoint Set Union (Union-Find)** from scratch with Path Compression and Union by Rank ($O(\alpha(|V|))$ amortized) and apply **Kruskal's** and **Prim's** algorithms to compute **Minimum Spanning Trees (MST)**.
- Apply the **Edge Relaxation** principle to solve **Single-Source Shortest Paths (SSSP)** using **Dijkstra's Algorithm** ($O((|V| + |E|) \log |V|)$) and **Bellman-Ford** ($O(|V| \cdot |E|)$), explain why negative weights invalidate Dijkstra's greedy invariant, and detect negative-weight cycles.
- Model and implement real-world **E-Commerce Supply-Chain Minimum-Cost Routing** and **Foreign-Exchange (FX) Arbitrage Detection** in Python.

---

### 1.2. Real-World Networks in Finance, E-Commerce, and Computing

| Domain | Vertices ($V$) | Edges ($E$) | Graph Type & Core Algorithmic Problem |
|---|---|---|---|
| **Interbank Payment Settlement** | Commercial banks & clearing houses | Wire transfers / credit exposures | Directed weighted graph; liquidity routing & systemic contagion analysis |
| **Foreign-Exchange (FX) Markets** | Currencies (`USD`, `EUR`, `GBP`, `JPY`) | Exchange rates $R_{u \to v}$ | Directed weighted complete graph; negative-cycle arbitrage detection |
| **E-Commerce Recommendation** | Customers $U$ and Products $P$ | Purchases, clicks, or ratings | Weighted **Bipartite Graph** ($V = U \cup P$); collaborative filtering |
| **Supply-Chain & Logistics** | Warehouses, ports, fulfillment hubs | Transit lanes with shipping cost/time | Directed weighted graph; minimum-cost routing (Dijkstra) & network design (MST) |
| **Data Pipelines & Course Plans** | ETL jobs, packages, university courses | Prerequisite constraints ($u \to v$) | **Directed Acyclic Graph (DAG)**; valid execution order (Topological Sort) |

---

### 1.3. Formal Definition and Core Terminology

A **graph** is an ordered pair $G = (V, E)$, where:
- $V$ is a finite, non-empty set of **vertices** (or **nodes**), representing entities.
- $E$ is a set of **edges** (or **links** / **arcs**), representing pairwise connections between vertices.

> **Notation Convention:** In asymptotic analysis, $|V|$ denotes the number of vertices and $|E|$ denotes the number of edges. Whenever writing $O(|V| + |E|)$, remember that an algorithm must at minimum inspect isolated vertices even when $|E| = 0$.

#### 1. Undirected vs. Directed Graphs (Digraphs)
- **Undirected Graph:** Each edge is an unordered pair $\{u, v\} \in E$ ($u \neq v$). The connection is symmetric: if $u$ is adjacent to $v$, then $v$ is adjacent to $u$.
- **Directed Graph (Digraph):** Each edge is an ordered pair $(u, v) \in E$, written $u \to v$, directed from **tail** $u$ to **head** $v$. Having $(u, v) \in E$ does not imply $(v, u) \in E$.

```text
Undirected Graph:                   Directed Graph (Digraph):
    (A) ------- (B)                     (A) ------> (B)
     | \         |                       ^ \         |
     |   \       |                       |   v       v
    (C)   \---- (D)                     (C) <------ (D)
```

#### 2. Weighted vs. Unweighted Graphs
- **Unweighted Graph:** Edges simply indicate presence/absence of a relationship (implicitly unit cost $w(e) = 1$).
- **Weighted Graph:** Associated with a weight function $w: E \to \mathbb{R}$ assigning a numerical cost, distance, latency, capacity, or log-return $w(u, v)$ to each edge.

#### 3. Simple Graphs vs. Multigraphs
- **Simple Graph:** Contains **no self-loops** (edges of the form $(u, u)$) and **no parallel (multiple) edges** connecting the same vertex pair in the same direction.
  - Maximum edges in a simple undirected graph: $|E| \le \binom{|V|}{2} = \frac{|V|(|V| - 1)}{2}$.
  - Maximum edges in a simple directed graph: $|E| \le |V|(|V| - 1)$.
- **Multigraph:** Permits multiple parallel edges between the same pair of vertices and/or self-loops (common in multi-modal transport networks or multi-transaction ledgers). Unless stated otherwise, algorithms in this course assume **simple graphs**.

#### 4. Degree, In-Degree, Out-Degree, and the Handshaking Lemma
- In an **undirected graph**, the **degree** $\deg(v)$ of vertex $v$ is the number of edges incident to $v$ (each self-loop, if allowed, counts twice).
- **Handshaking Lemma (Undirected):** Every undirected edge $\{u, v\}$ contributes $+1$ to $\deg(u)$ and $+1$ to $\deg(v)$. Summing over all vertices counts every edge twice:

$$\sum_{v \in V} \deg(v) = 2|E|$$

  *Corollary:* In any undirected graph, the number of vertices with **odd degree** is always even.
- In a **directed graph**, each vertex $v$ has:
  - **In-degree** $\deg^-(v)$: number of incoming edges $(u, v) \in E$.
  - **Out-degree** $\deg^+(v)$: number of outgoing edges $(v, w) \in E$.
  - **Directed Handshaking Identity:**

$$\sum_{v \in V} \deg^-(v) = \sum_{v \in V} \deg^+(v) = |E|$$

#### 5. Paths, Simple Paths, and Cycles
- **Path:** A sequence of vertices $P = \langle v_0, v_1, \dots, v_k \rangle$ such that $(v_{i-1}, v_i) \in E$ for all $1 \le i \le k$. The **length** of $P$ in an unweighted graph is the edge count $k$; in a weighted graph, its **path weight** is $w(P) = \sum_{i=1}^{k} w(v_{i-1}, v_i)$.
- **Simple Path:** A path in which all vertices $v_0, v_1, \dots, v_k$ are pairwise distinct.
- **Cycle:** A path $\langle v_0, v_1, \dots, v_k \rangle$ with $k \ge 1$ where $v_0 = v_k$ (for undirected simple graphs, $k \ge 3$ with $v_0, \dots, v_{k-1}$ distinct so traversing a single edge back-and-forth $u - v - u$ is not considered a cycle). A graph with no cycles is **acyclic**.

#### 6. Connectivity: Connected Components & Strongly Connected Components (SCCs)
- **Undirected Connectivity:** An undirected graph is **connected** if there exists a path between every pair of vertices $u, v \in V$. Otherwise, $V$ partitions uniquely into maximal connected subgraphs called **Connected Components**.
- **Directed Strong Connectivity:** A directed graph is **strongly connected** if for every pair $u, v \in V$, both a directed path $u \leadsto v$ and a directed path $v \leadsto u$ exist. Maximal strongly connected subgraphs partition $V$ into **Strongly Connected Components (SCCs)**.

#### 7. Bipartite Graphs, Trees, Sparse vs. Dense Graphs, and DAGs
- **Bipartite Graph:** A graph whose vertex set partitions into two disjoint independent sets $V = V_1 \cup V_2$ ($V_1 \cap V_2 = \emptyset$) such that every edge connects a vertex in $V_1$ to a vertex in $V_2$ (no edge lies strictly inside $V_1$ or inside $V_2$).
  - *Characterization Theorem:* A graph is bipartite **if and only if** it contains **no odd-length cycle**.
- **Tree:** A **connected, acyclic undirected graph**. For any graph $T = (V, E)$ with $|V| \ge 1$, any two of the following properties imply the third (making $T$ a tree):
  1. $T$ is connected;
  2. $T$ is acyclic;
  3. $|E| = |V| - 1$.
  Adding any single edge to a tree creates a unique cycle; removing any single edge disconnects it into two components. A disjoint union of trees is a **forest**.
- **Sparse vs. Dense Graphs:**
  - **Sparse Graph:** $|E| = O(|V|)$ or $|E| \ll |V|^2$ (e.g., road networks where intersections average degree $\approx 3\text{--}4$, social networks, citation graphs).
  - **Dense Graph:** $|E| = \Theta(|V|^2)$, close to the maximum possible edge count (e.g., complete FX exchange rate matrices, pairwise correlation graphs of financial assets).
- **Directed Acyclic Graph (DAG):** A directed graph containing **no directed cycles**. DAGs are the canonical mathematical model for causal networks, task scheduling, build systems, spreadsheet cell formulas, and deep learning computation graphs.

---

## 2. Graph Representations & Trade-Offs

A graph $G = (V, E)$ is an Abstract Data Type (ADT). To execute graph algorithms efficiently in memory, we choose among three concrete data structures: **Adjacency Matrix**, **Adjacency List**, and **Edge List**.

Consider a sample weighted directed graph with $|V| = 4$ vertices $\{0, 1, 2, 3\}$ and $|E| = 5$ edges:
`0 -> 1 (w=4)`, `0 -> 2 (w=1)`, `2 -> 1 (w=2)`, `1 -> 3 (w=1)`, `2 -> 3 (w=5)`.

```text
Sample Weighted Digraph:
        4             1
  (0) -----> (1) ---------> (3)
   |          ^              ^
 1 |        2 |              | 5
   v          |              |
  (2) --------+--------------+
```

### 2.1. Adjacency Matrix

An **Adjacency Matrix** represents $G$ as a $|V| \times |V|$ 2D array $A$, where:
- For an unweighted graph: $A[u][v] = 1$ if $(u, v) \in E$, else $0$.
- For a weighted graph: $A[u][v] = w(u, v)$ if $(u, v) \in E$, $0$ on the diagonal $A[u][u] = 0$, and $\infty$ (or `None`) when $(u, v) \notin E$.
- For an **undirected** graph, the matrix is always symmetric: $A[u][v] = A[v][u]$.

```text
Adjacency Matrix A (4 x 4):
       to:  0    1    2    3
from 0 [ [  0,   4,   1, inf ],
     1   [ inf,  0, inf,   1 ],
     2   [ inf,  2,   0,   5 ],
     3   [ inf, inf, inf,  0 ] ]
```

- **Strength:** Checking whether edge $(u, v)$ exists or retrieving $w(u, v)$ takes worst-case $O(1)$ array indexing.
- **Weakness:** Consumes $\Theta(|V|^2)$ memory regardless of how few edges exist! For an e-commerce graph with $|V| = 10^6$ users, a $10^6 \times 10^6$ matrix of 8-byte floats demands $8 \text{ TB}$ of RAM. Furthermore, iterating over neighbors of $u$ requires scanning an entire row of length $|V|$ in $\Theta(|V|)$ time even if $\deg^+(u) = 2$.

### 2.2. Adjacency List

An **Adjacency List** stores, for every vertex $u \in V$, a dynamic container (in Python: `dict[u, list[tuple[v, w]]]` or `list[list[tuple[int, float]]]`) holding only the vertices directly adjacent to $u$.

```text
Adjacency List:
  0 : [ (1, 4), (2, 1) ]
  1 : [ (3, 1) ]
  2 : [ (1, 2), (3, 5) ]
  3 : [ ]
```

- **Strength:** Memory scales proportionally to actual graph size: $\Theta(|V| + |E|)$. Iterating over outgoing neighbors of $u$ takes $\Theta(\deg^+(u))$ (or $\Theta(\deg(u))$ in undirected graphs). Summing neighbor scans across all vertices during full traversal yields $\sum_{u \in V} (1 + \deg^+(u)) = |V| + |E| = \Theta(|V| + |E|)$.
- **Weakness:** Testing whether a specific edge $(u, v)$ exists takes $O(\deg^+(u))$ if neighbors are stored in a `list` (though replacing the inner list with a hash map `dict[v, w]` achieves expected $O(1)$ edge lookup at the cost of extra hash-table memory overhead).

### 2.3. Edge List

An **Edge List** simply stores a flat sequence of edge tuples `[(u, v, w), ...]`:

```text
Edge List:
  [ (0, 1, 4), (0, 2, 1), (2, 1, 2), (1, 3, 1), (2, 3, 5) ]
```

- **Strength:** Extremely compact $\Theta(|E|)$ storage and trivially sortable by edge weight. Ideal for edge-centric algorithms such as **Kruskal's MST** and **Bellman-Ford**.
- **Weakness:** Finding all neighbors of a given vertex $u$ requires scanning the entire list in $\Theta(|E|)$ time.

### 2.4. Complexity Comparison Table

| Metric / Operation | Adjacency Matrix | Adjacency List (`list` of neighbors) | Edge List |
|---|---|---|---|
| **Space Complexity** | $\Theta(\|V\|^2)$ | $\Theta(\|V\| + \|E\|)$ | $\Theta(\|E\|)$ |
| **Check if edge $(u, v)$ exists** | $O(1)$ | $O(\deg^+(u))$ *(or $O(1)$ avg with inner `dict`)* | $O(\|E\|)$ |
| **Iterate over neighbors of $u$** | $\Theta(\|V\|)$ | $\Theta(\deg^+(u))$ | $\Theta(\|E\|)$ |
| **Add an edge $(u, v, w)$** | $O(1)$ | $O(1)$ amortized | $O(1)$ amortized |
| **Remove an edge $(u, v)$** | $O(1)$ | $O(\deg^+(u))$ | $O(\|E\|)$ |
| **Full Graph Traversal (BFS/DFS)** | $\Theta(\|V\|^2)$ | $\Theta(\|V\| + \|E\|)$ | $O(\|V\| \cdot \|E\|)$ |
| **Best Suited For** | Dense graphs ($\|E\| \approx \|V\|^2$), Floyd-Warshall | Sparse graphs (default choice for 95% of applications) | Kruskal's MST, Bellman-Ford, streaming edge logs |

### 2.5. Clean Object-Oriented `Graph` Class in Python

```python
from __future__ import annotations
from typing import Dict, Generic, Hashable, List, Optional, Tuple, TypeVar
import math

T = TypeVar("T", bound=Hashable)


class Graph(Generic[T]):
    """Clean OOP Graph supporting directed/undirected and weighted/unweighted edges."""

    def __init__(self, directed: bool = False) -> None:
        self.directed: bool = directed
        self._adj: Dict[T, Dict[T, float]] = {}

    def add_vertex(self, u: T) -> None:
        if u not in self._adj:
            self._adj[u] = {}

    def add_edge(self, u: T, v: T, weight: float = 1.0) -> None:
        self.add_vertex(u)
        self.add_vertex(v)
        self._adj[u][v] = weight
        if not self.directed:
            self._adj[v][u] = weight

    def has_edge(self, u: T, v: T) -> bool:
        return u in self._adj and v in self._adj[u]

    def get_weight(self, u: T, v: T) -> Optional[float]:
        return self._adj.get(u, {}).get(v)

    def neighbors(self, u: T) -> List[Tuple[T, float]]:
        return list(self._adj.get(u, {}).items())

    def vertices(self) -> List[T]:
        return list(self._adj.keys())

    def edges(self) -> List[Tuple[T, T, float]]:
        result: List[Tuple[T, T, float]] = []
        seen_undirected = set()
        for u, nbrs in self._adj.items():
            for v, w in nbrs.items():
                if self.directed:
                    result.append((u, v, w))
                else:
                    pair = frozenset((u, v))
                    if pair not in seen_undirected or u == v:
                        seen_undirected.add(pair)
                        result.append((u, v, w))
        return result

    def to_adjacency_matrix(self) -> Tuple[List[T], List[List[float]]]:
        nodes = self.vertices()
        idx = {node: i for i, node in enumerate(nodes)}
        n = len(nodes)
        matrix = [[0.0 if i == j else math.inf for j in range(n)] for i in range(n)]
        for u, nbrs in self._adj.items():
            for v, w in nbrs.items():
                matrix[idx[u]][idx[v]] = w
        return nodes, matrix


# Quick verification
g = Graph[int](directed=True)
for u, v, w in [(0, 1, 4), (0, 2, 1), (2, 1, 2), (1, 3, 1), (2, 3, 5)]:
    g.add_edge(u, v, w)
assert g.has_edge(0, 2) and not g.has_edge(2, 0)
assert g.get_weight(2, 1) == 2.0
```

---

## 3. Graph Traversal Algorithms ($O(|V| + |E|)$)

Graph traversal systematically visits every reachable vertex and inspects every incident edge starting from a source vertex $s$ (or across all vertices when $G$ is disconnected). Unlike tree traversal, graphs can contain **cycles** and **converging paths**, so every graph traversal MUST maintain a `visited` state to prevent infinite loops.

### 3.1. Breadth-First Search (BFS)

**Breadth-First Search (BFS)** explores a graph **level by level** (in concentric waves of distance $0, 1, 2, \dots$ edges from source $s$) using a First-In, First-Out (**FIFO Queue**, implemented with `collections.deque` in Python so both `append` and `popleft` execute in $O(1)$ time; never use `list.pop(0)`, which costs $O(|V|)$!).

#### Key Theoretical Properties of BFS
1. **Time & Space Complexity:** Every vertex is enqueued at most once ($O(|V|)$ queue operations) and its adjacency list is scanned once ($O(|E|)$ edge inspections total), yielding **$O(|V| + |E|)$ time** and **$O(|V|)$ auxiliary space**.
2. **Unweighted Shortest-Path Guarantee:** In any unweighted graph (directed or undirected), BFS discovers each reachable vertex $v$ at its exact minimum edge count $\delta(s, v)$ from $s$. Recording `parent[v] = u` upon first discovering $v$ builds a **BFS Shortest-Path Tree**, allowing path reconstruction from $s$ to $v$ in $O(\delta(s, v))$ steps.
3. **Connected Components & Bipartiteness Testing:**
   - Running outer-loop BFS from every unvisited vertex identifies all **Connected Components** of an undirected graph in $O(|V| + |E|)$.
   - Assigning alternating colors `color[v] = 1 - color[u]` (`0` and `1`) during BFS tests **bipartiteness**: if we ever encounter an edge $(u, v)$ where `color[u] == color[v]`, an odd cycle exists and the graph is **not bipartite**.

```python
from collections import deque
from typing import Dict, Hashable, List, Optional, Set, Tuple


def bfs_shortest_path(
    adj: Dict[Hashable, List[Hashable]],
    source: Hashable,
    target: Hashable,
) -> Tuple[Optional[int], List[Hashable]]:
    """Return (shortest_edge_distance, path) in an unweighted graph using BFS."""
    if source not in adj or target not in adj:
        return None, []

    visited: Set[Hashable] = {source}
    parent: Dict[Hashable, Optional[Hashable]] = {source: None}
    dist: Dict[Hashable, int] = {source: 0}
    queue: deque[Hashable] = deque([source])

    while queue:
        u = queue.popleft()
        if u == target:
            break
        for v in adj.get(u, []):
            if v not in visited:
                visited.add(v)
                parent[v] = u
                dist[v] = dist[u] + 1
                queue.append(v)

    if target not in dist:
        return None, []

    # Reconstruct path from target back to source via parent pointers
    path: List[Hashable] = []
    curr: Optional[Hashable] = target
    while curr is not None:
        path.append(curr)
        curr = parent[curr]
    path.reverse()
    return dist[target], path


def connected_components_undirected(
    adj: Dict[Hashable, List[Hashable]]
) -> List[List[Hashable]]:
    """Partition an undirected graph into its connected components via BFS."""
    visited: Set[Hashable] = set()
    components: List[List[Hashable]] = []

    for start in adj:
        if start not in visited:
            comp: List[Hashable] = []
            visited.add(start)
            queue: deque[Hashable] = deque([start])
            while queue:
                u = queue.popleft()
                comp.append(u)
                for v in adj.get(u, []):
                    if v not in visited:
                        visited.add(v)
                        queue.append(v)
            components.append(comp)
    return components


def is_bipartite(adj: Dict[Hashable, List[Hashable]]) -> Tuple[bool, Dict[Hashable, int]]:
    """2-coloring BFS test for bipartiteness across all connected components."""
    color: Dict[Hashable, int] = {}
    for start in adj:
        if start not in color:
            color[start] = 0
            queue: deque[Hashable] = deque([start])
            while queue:
                u = queue.popleft()
                for v in adj.get(u, []):
                    if v not in color:
                        color[v] = 1 - color[u]
                        queue.append(v)
                    elif color[v] == color[u]:
                        return False, {}
    return True, color
```

---

### 3.2. Depth-First Search (DFS)

**Depth-First Search (DFS)** plunges as deep as possible along each branch before **backtracking**, governed by a Last-In, First-Out (**LIFO Stack**) — either implicitly via the Python call stack (recursive DFS) or explicitly via a Python `list` stack (iterative DFS, essential in Python when $|V| > 1000$ to avoid `RecursionError`).

#### Discovery/Finish Timestamps & 3-Color Vertex States

During DFS, maintaining a global clock `timer` records two crucial timestamps for each vertex $u$:
- `disc[u]` (**discovery time**): when $u$ is first entered (turns **GRAY**).
- `fin[u]` (**finish time**): when all outgoing edges of $u$ have been exhausted and DFS backtracks from $u$ (turns **BLACK**).

The **3-Color Model** classifies every vertex at any instant of DFS:
- `WHITE (0)`: Undiscovered.
- `GRAY  (1)`: Discovered and currently **active on the recursion stack** (ancestors of the current vertex).
- `BLACK (2)`: Finished (completely explored along with its entire reachable subtree).

> **Parenthesis Theorem:** For any two vertices $u, v$, the intervals $[\text{disc}[u], \text{fin}[u]]$ and $[\text{disc}[v], \text{fin}[v]]$ are either completely disjoint or one is strictly nested inside the other ($u$ is an ancestor of $v$ in the DFS forest iff $\text{disc}[u] < \text{disc}[v] < \text{fin}[v] < \text{fin}[u]$).

#### Subtle Crucial Distinction: Cycle Detection in Undirected vs. Directed Graphs

1. **Undirected Cycle Detection:** Every undirected edge $\{u, v\}$ appears twice in adjacency lists (`v` in `adj[u]` and `u` in `adj[v]`). When DFS moves from `u` to `v`, seeing `u` already visited from `v` is just the trivial parent edge! An undirected cycle exists **if and only if** DFS encounters an already-visited neighbor `v` such that `v != parent[u]`.
2. **Directed Cycle Detection:** Simply checking `v in visited` is **WRONG** for directed graphs! Consider a diamond DAG `A -> B -> D` and `A -> C -> D`: after DFS explores `B -> D`, `D` is marked visited (`BLACK`). When DFS later explores `A -> C -> D`, encountering `D` is a harmless **cross/forward edge**, NOT a cycle!
   - **Theorem:** A directed graph contains a directed cycle **if and only if** DFS encounters a **back edge** — an edge $(u, v)$ pointing to a vertex $v$ that is currently **`GRAY`** (active on the current recursion stack)!

```python
from typing import Dict, Hashable, List, Optional, Set, Tuple

WHITE, GRAY, BLACK = 0, 1, 2


def dfs_timestamps_and_directed_cycle(
    adj: Dict[Hashable, List[Hashable]]
) -> Tuple[bool, Dict[Hashable, int], Dict[Hashable, int]]:
    """
    Recursive 3-color DFS computing discovery/finish timestamps
    and detecting directed cycles via GRAY back-edges in O(|V| + |E|).
    """
    color: Dict[Hashable, int] = {u: WHITE for u in adj}
    disc: Dict[Hashable, int] = {}
    fin: Dict[Hashable, int] = {}
    timer = 0
    has_cycle = False

    def visit(u: Hashable) -> None:
        nonlocal timer, has_cycle
        color[u] = GRAY
        timer += 1
        disc[u] = timer

        for v in adj.get(u, []):
            if color.get(v, WHITE) == WHITE:
                visit(v)
            elif color[v] == GRAY:
                # Back edge to an active ancestor -> directed cycle!
                has_cycle = True

        color[u] = BLACK
        timer += 1
        fin[u] = timer

    for vertex in adj:
        if color[vertex] == WHITE:
            visit(vertex)

    return has_cycle, disc, fin


def dfs_iterative(
    adj: Dict[Hashable, List[Hashable]], start: Hashable
) -> List[Hashable]:
    """Iterative stack-based DFS avoiding Python recursion depth limits."""
    visited: Set[Hashable] = set()
    order: List[Hashable] = []
    stack: List[Hashable] = [start]

    while stack:
        u = stack.pop()
        if u in visited:
            continue
        visited.add(u)
        order.append(u)
        # Push neighbors in reverse so leftmost neighbor is popped first
        for v in reversed(adj.get(u, [])):
            if v not in visited:
                stack.append(v)
    return order


def has_cycle_undirected(adj: Dict[Hashable, List[Hashable]]) -> bool:
    """Detect cycles in an undirected graph using parent-check DFS."""
    visited: Set[Hashable] = set()

    for start in adj:
        if start in visited:
            continue
        stack: List[Tuple[Hashable, Optional[Hashable]]] = [(start, None)]
        visited.add(start)
        while stack:
            u, parent = stack.pop()
            for v in adj.get(u, []):
                if v not in visited:
                    visited.add(v)
                    stack.append((v, u))
                elif v != parent:
                    return True
    return False
```

---

## 4. Directed Acyclic Graphs (DAGs) & Topological Sorting

### 4.1. Why Cycles Prevent Valid Scheduling

Suppose vertices represent tasks (e.g., university courses or data-pipeline jobs) and each directed edge $u \to v$ means *"$u$ must finish before $v$ starts."*

A **Topological Ordering** of a directed graph $G = (V, E)$ is a linear sequence of all vertices $\langle v_1, v_2, \dots, v_{|V|} \rangle$ such that for every directed edge $(u, v) \in E$, $u$ appears strictly before $v$ in the sequence.

> **Fundamental Theorem:** A directed graph $G$ admits a topological ordering **if and only if** $G$ is a **Directed Acyclic Graph (DAG)**.
> *Proof Intuition:* If $G$ contains a cycle $v_1 \to v_2 \to \dots \to v_k \to v_1$, whoever appears earliest among $\{v_1, \dots, v_k\}$ in the linear order still has a predecessor inside the cycle that must appear before it — a contradiction! Note also that a DAG can have **multiple** valid topological orderings whenever independent branches can be interleaved.

```text
Course Prerequisite DAG:
  MATH101 ---> STAT201 ---+
                          v
  CS101 -----> DSAI1002 -> ML301 ---> FIN402

Valid topological orders include:
  [MATH101, CS101, STAT201, DSAI1002, ML301, FIN402]
  [CS101, DSAI1002, MATH101, STAT201, ML301, FIN402]
```

### 4.2. Algorithm 1: Kahn's In-Degree Algorithm (BFS-Based, $O(|V| + |E|)$)

Every finite non-empty DAG must have at least one vertex with **in-degree $0$** (otherwise, walking backward along incoming edges would repeat a vertex and expose a cycle). Kahn's algorithm repeatedly peels off $0\text{-in-degree}$ vertices:

1. Compute `in_degree[v]` for all $v \in V$ in $O(|V| + |E|)$.
2. Initialize a queue with all vertices having `in_degree[v] == 0`.
3. While the queue is non-empty:
   - Dequeue $u$, append $u$ to `topo_order`.
   - For each outgoing neighbor $v$ of $u$, decrement `in_degree[v] -= 1`; if `in_degree[v] == 0`, enqueue $v$.
4. **Built-in Cycle Detection:** If `len(topo_order) < |V|`, the remaining vertices all have residual `in_degree >= 1`, proving that $G$ **contains at least one directed cycle**!

### 4.3. Algorithm 2: DFS Post-Order Reversal ($O(|V| + |E|)$)

During 3-color DFS on a DAG, consider any edge $u \to v$:
- When $u$ inspects $v$:
  - If $v$ is `WHITE`, DFS explores and finishes $v$ completely before finishing $u$, so `fin[v] < fin[u]`.
  - If $v$ is `BLACK`, $v$ already finished earlier, so `fin[v] < fin[u]`.
  - $v$ can never be `GRAY` (since a DAG has no back edges; encountering `GRAY` immediately flags a cycle!).
- Therefore, for **every** edge $u \to v$ in a DAG, $\text{fin}[u] > \text{fin}[v]$. Reversing the post-order finish list sorts vertices in decreasing order of finish time, guaranteeing $u$ precedes $v$!

```python
from collections import deque
from typing import Dict, Hashable, List


def topological_sort_kahn(adj: Dict[Hashable, List[Hashable]]) -> List[Hashable]:
    """
    Kahn's BFS in-degree topological sort in O(|V| + |E|).
    Raises ValueError if a directed cycle exists.
    """
    in_degree: Dict[Hashable, int] = {u: 0 for u in adj}
    for u, nbrs in adj.items():
        for v in nbrs:
            in_degree[v] = in_degree.get(v, 0) + 1
            if v not in adj:
                adj[v] = []

    queue: deque[Hashable] = deque([u for u, deg in in_degree.items() if deg == 0])
    topo_order: List[Hashable] = []

    while queue:
        u = queue.popleft()
        topo_order.append(u)
        for v in adj[u]:
            in_degree[v] -= 1
            if in_degree[v] == 0:
                queue.append(v)

    if len(topo_order) != len(in_degree):
        raise ValueError("Cycle detected: graph is not a DAG; no topological sort exists.")
    return topo_order


def topological_sort_dfs(adj: Dict[Hashable, List[Hashable]]) -> List[Hashable]:
    """
    DFS Post-Order Reversal topological sort in O(|V| + |E|).
    Raises ValueError if a GRAY back-edge cycle is detected.
    """
    color: Dict[Hashable, int] = {u: 0 for u in adj}  # 0=WHITE, 1=GRAY, 2=BLACK
    post_order: List[Hashable] = []

    def dfs(u: Hashable) -> None:
        color[u] = 1
        for v in adj.get(u, []):
            state = color.get(v, 0)
            if state == 1:
                raise ValueError("Cycle detected: graph is not a DAG.")
            if state == 0:
                dfs(v)
        color[u] = 2
        post_order.append(u)

    for u in list(adj.keys()):
        if color[u] == 0:
            dfs(u)

    post_order.reverse()
    return post_order
```

---

## 5. Minimum Spanning Trees (MST)

### 5.1. Problem Formulation and the Cut Property

Given a **connected, undirected, weighted graph** $G = (V, E, w)$ (where edge weights may be positive, zero, or even negative!), a **Spanning Tree** is an acyclic subgraph $T = (V, E_T)$ with $E_T \subseteq E$ that connects all $|V|$ vertices (hence $|E_T| = |V| - 1$).

A **Minimum Spanning Tree (MST)** is a spanning tree minimizing total edge weight:

$$w(T) = \sum_{e \in E_T} w(e)$$

*Application Examples:* Designing minimum-cost fiber-optic cables linking bank branches, connecting regional fulfillment warehouses with minimum road construction cost, or single-linkage hierarchical clustering in data science.

#### Why Greedy MST Algorithms Work: The Cut Property
A **cut** $(S, V \setminus S)$ is any partition of $V$ into two non-empty disjoint sets. An edge $\{u, v\} \in E$ **crosses** the cut if $u \in S$ and $v \in V \setminus S$.

> **Cut Property Theorem:** Let $X \subseteq E$ be a subset of edges already chosen as part of some MST, and let $(S, V \setminus S)$ be any cut that **respects** $X$ (no edge in $X$ crosses the cut). If $e^*$ is a **lightest** (minimum-weight) edge crossing $(S, V \setminus S)$, then $X \cup \{e^*\}$ is also a subset of some MST (i.e., $e^*$ is **safe** to add greedily).
>
> *Proof Sketch (Exchange Argument):* Suppose an MST $T$ does not contain $e^*$. Adding $e^*$ to $T$ creates a unique cycle $C$. Because $e^*$ crosses $(S, V \setminus S)$, cycle $C$ must cross back across $(S, V \setminus S)$ via at least one other edge $e' \notin X$. Since $e^*$ is a lightest crossing edge, $w(e^*) \le w(e')$. Replacing $e'$ with $e^*$ yields a new spanning tree $T' = (T \setminus \{e'\}) \cup \{e^*\}$ with $w(T') = w(T) + w(e^*) - w(e') \le w(T)$, so $T'$ is also an MST containing $X \cup \{e^*\}$!

Both **Kruskal's** and **Prim's** algorithms are direct specializations of the Cut Property.

---

### 5.2. Disjoint Set Union (Union-Find) Data Structure

Kruskal's algorithm repeatedly examines edges in non-decreasing weight order and asks: *"Do endpoints $u$ and $v$ already belong to the same connected component, or can we merge them without forming a cycle?"*

Answering connectivity queries and merging components via BFS/DFS would cost $O(|V|)$ per edge. Instead, **Disjoint Set Union (DSU / Union-Find)** maintains a partition of $V$ into disjoint rooted trees with two synergistic optimizations:

1. **Path Compression (in `find`):** While following parent pointers from $x$ up to the root $r$, redirect every visited node directly to $r$ (`parent[x] = find(parent[x])`), flattening the tree height for future queries.
2. **Union by Rank (in `union`):** Attach the root of the **shallower** (lower rank) tree under the root of the **deeper** (higher rank) tree; increment `rank` by $1$ only when two trees of equal rank merge.

**Complexity:** With both Path Compression and Union by Rank, a sequence of $m$ `find`/`union` operations on $n$ elements executes in $O(m \cdot \alpha(n))$ time — i.e., **$O(\alpha(|V|))$ amortized per operation**, where $\alpha(\cdot)$ is Tarjan's **inverse Ackermann function** ($\alpha(n) \le 4$ for all $n \le 10^{600}$, effectively constant $O(1)$ in practice!).

```python
from typing import Dict, Generic, Hashable, Iterable, TypeVar

V = TypeVar("V", bound=Hashable)


class DisjointSet(Generic[V]):
    """Disjoint Set Union (Union-Find) with Path Compression and Union by Rank."""

    def __init__(self, elements: Iterable[V]) -> None:
        self.parent: Dict[V, V] = {}
        self.rank: Dict[V, int] = {}
        self.num_sets: int = 0
        for x in elements:
            if x not in self.parent:
                self.parent[x] = x
                self.rank[x] = 0
                self.num_sets += 1

    def find(self, x: V) -> V:
        """Return canonical root of x with iterative/recursive path compression."""
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x: V, y: V) -> bool:
        """
        Merge sets containing x and y via Union by Rank.
        Returns True if two distinct sets were merged, False if already connected.
        """
        rx, ry = self.find(x), self.find(y)
        if rx == ry:
            return False
        if self.rank[rx] < self.rank[ry]:
            rx, ry = ry, rx
        self.parent[ry] = rx
        if self.rank[rx] == self.rank[ry]:
            self.rank[rx] += 1
        self.num_sets -= 1
        return True
```

---

### 5.3. Kruskal's Algorithm ($O(|E| \log |E|) = O(|E| \log |V|)$)

**Strategy (Edge-Centric Forest Merging):**
1. Sort all edges $E$ in non-decreasing order of weight: $O(|E| \log |E|)$. (Since $|E| \le |V|^2$ in a simple graph, $\log |E| \le 2 \log |V|$, so $O(|E| \log |E|) = O(|E| \log |V|)$.)
2. Initialize a `DisjointSet` with $|V|$ singleton components.
3. Scan sorted edges $(u, v, w)$: if `dsu.union(u, v)` returns `True` (i.e., $u$ and $v$ lie in different components, so $(u, v)$ is the lightest edge crossing the cut separating $u$'s component from the rest of the graph), add $(u, v, w)$ to the MST. Stop early once $|V| - 1$ edges are chosen.

### 5.4. Prim's Algorithm ($O(|E| \log |V|)$ with Binary Min-Heap)

**Strategy (Vertex-Centric Single-Tree Growth):**
1. Pick an arbitrary start vertex $s$, mark $s \in \text{visited}$, and push all edges incident to $s$ into a **Min-Heap** (`heapq`) keyed by edge weight: `(w, s, v)`.
2. Repeatedly pop the minimum-weight edge `(w, u, v)` from the heap:
   - If $v \in \text{visited}$, discard it (**lazy deletion**).
   - Otherwise, add $v$ to `visited`, include `(u, v, w)` in the MST (by the Cut Property across $(S, V \setminus S)$ where $S = \text{visited}$), and push all edges $(v, \text{nxt})$ with $\text{nxt} \notin \text{visited}$ into the heap.
3. Each edge is pushed/popped at most once in a heap of size $\le |E|$, costing $O(|E| \log |E|) = O(|E| \log |V|)$ time and $O(|V| + |E|)$ space.

### 5.5. When to Prefer Kruskal's vs. Prim's?

- **Prefer Kruskal's** when the graph is **sparse** ($|E| = O(|V|)$), already given as an **Edge List**, or disconnected (Kruskal naturally computes a **Minimum Spanning Forest** across all connected components without modification!).
- **Prefer Prim's** when the graph is stored as an **Adjacency List** and you want incremental single-tree growth from a hub, or when the graph is **very dense** ($|E| = \Theta(|V|^2)$), where an array-based (non-heap) Prim runs in $O(|V|^2)$ without sorting $\Theta(|V|^2)$ edges in $O(|V|^2 \log |V|)$.

```python
import heapq
from typing import Dict, Hashable, List, Tuple


def kruskal_mst(
    vertices: List[Hashable],
    edges: List[Tuple[Hashable, Hashable, float]],
) -> Tuple[float, List[Tuple[Hashable, Hashable, float]]]:
    """Compute MST total weight and edge list using Kruskal's Algorithm."""
    dsu = DisjointSet(vertices)
    sorted_edges = sorted(edges, key=lambda e: e[2])
    mst_edges: List[Tuple[Hashable, Hashable, float]] = []
    total_weight = 0.0

    for u, v, w in sorted_edges:
        if dsu.union(u, v):
            mst_edges.append((u, v, w))
            total_weight += w
            if len(mst_edges) == len(vertices) - 1:
                break

    if len(vertices) > 0 and len(mst_edges) != len(vertices) - 1:
        raise ValueError("Graph is disconnected; spanning tree does not exist.")
    return total_weight, mst_edges


def prim_mst(
    adj: Dict[Hashable, List[Tuple[Hashable, float]]],
    start: Hashable,
) -> Tuple[float, List[Tuple[Hashable, Hashable, float]]]:
    """Compute MST total weight and edge list using Prim's Algorithm with Min-Heap."""
    visited = {start}
    mst_edges: List[Tuple[Hashable, Hashable, float]] = []
    total_weight = 0.0

    # Heap entries: (weight, seq_tiebreaker, from_u, to_v)
    seq = 0
    min_heap: List[Tuple[float, int, Hashable, Hashable]] = []
    for v, w in adj.get(start, []):
        seq += 1
        heapq.heappush(min_heap, (w, seq, start, v))

    while min_heap and len(visited) < len(adj):
        w, _, u, v = heapq.heappop(min_heap)
        if v in visited:
            continue
        visited.add(v)
        mst_edges.append((u, v, w))
        total_weight += w
        for nxt, nxt_w in adj.get(v, []):
            if nxt not in visited:
                seq += 1
                heapq.heappush(min_heap, (nxt_w, seq, v, nxt))

    if len(visited) != len(adj):
        raise ValueError("Graph is disconnected; spanning tree does not exist.")
    return total_weight, mst_edges
```

---

## 6. Single-Source Shortest Paths (SSSP)

Given a weighted graph $G = (V, E, w)$ and a source vertex $s \in V$, the **Single-Source Shortest Paths (SSSP)** problem seeks, for every vertex $v \in V$, a minimum-weight path $s \leadsto v$:

$$\delta(s, v) = \begin{cases} \inf \left\{ w(P) : P \text{ is a path } s \leadsto v \right\} & \text{if } v \text{ is reachable from } s, \\ +\infty & \text{otherwise.} \end{cases}$$

> **Crucial Warning — MST $\neq$ Shortest-Path Tree!**  
> An MST minimizes the **global sum of all tree edges** $\sum_{e \in T} w(e)$, whereas an SSSP tree minimizes each **individual path distance** $w(s \leadsto v)$ from a specific root $s$. In a triangle with $w(S, A) = 5, w(S, B) = 5, w(A, B) = 1$, the MST picks $(S, A)$ and $(A, B)$ (total weight $6$, making distance $S \to A \to B$ equal $6$), whereas the shortest path from $S$ to $B$ is the direct edge $(S, B)$ of weight $5$!

### 6.1. The Edge Relaxation Principle

Every SSSP algorithm maintains an upper-bound estimate `dist[v]` initialized to `dist[s] = 0` and `dist[v] = +inf` for all $v \neq s$, along with `parent[v] = None`.

**Relaxing** a directed edge $(u, v)$ of weight $w$ tests whether routing through $u$ improves the best known path to $v$:

```python
if dist[u] + w < dist[v]:
    dist[v] = dist[u] + w
    parent[v] = u
```

Algorithms differ solely in **which edges they relax, in what order, and how many times**!

---

### 6.2. Dijkstra's Algorithm ($O((|V| + |E|) \log |V|)$, Non-Negative Weights $w(e) \ge 0$)

**Precondition:** Every edge weight MUST be non-negative: **$w(u, v) \ge 0$ for all $(u, v) \in E$**.

#### Greedy Mechanism & Lazy Deletion with `heapq`
1. Maintain a set of finalized vertices (implicitly or explicitly) and a Min-Heap storing `(candidate_dist, u)`. Push `(0.0, s)`.
2. Pop `(d, u)` with the smallest candidate distance:
   - **Lazy Deletion Check:** Python's standard `heapq` lacks an $O(\log |V|)$ `decrease_key` operation. Instead, whenever `dist[v]` improves, we simply push a **new** tuple `(new_dist, v)` onto the heap, leaving older stale entries behind. When an outdated tuple `(d, u)` is eventually popped with `d > dist[u]`, we ignore it in $O(1)$ (`if d > dist[u]: continue`)!
   - Otherwise, `dist[u]` is **permanently optimal** ($\text{dist}[u] = \delta(s, u)$). Relax every outgoing edge $(u, v, w)$; whenever `dist[u] + w < dist[v]`, update `dist[v]` and push `(dist[v], v)` onto the heap.
3. **Complexity:** At most $|E|$ heap pushes and $|E|$ heap pops occur on a heap of size $\le |E| \le |V|^2$. Since $\log |E| \le 2 \log |V|$, total time is **$O((|V| + |E|) \log |V|)$** and space is **$O(|V| + |E|)$**.

#### Step-by-Step Trace Table of Dijkstra's Algorithm

Consider the directed weighted graph from Section 2 with source $s = 0$:  
Edges: `0->1 (4)`, `0->2 (1)`, `2->1 (2)`, `1->3 (1)`, `2->3 (5)`.

| Step | Popped `(d, u)` | Action / Relaxations Performed | `dist[0]` | `dist[1]` | `dist[2]` | `dist[3]` | Min-Heap Contents After Step |
|:---:|:---:|---|:---:|:---:|:---:|:---:|---|
| Init | — | Initialize `dist[0] = 0` | **0** | $\infty$ | $\infty$ | $\infty$ | `[(0, 0)]` |
| 1 | `(0, 0)` | Relax `0->1 (4)`, `0->2 (1)` | 0 | **4** | **1** | $\infty$ | `[(1, 2), (4, 1)]` |
| 2 | `(1, 2)` | Relax `2->1`: $1+2=3 < 4 \checkmark$; `2->3`: $1+5=6 < \infty \checkmark$ | 0 | **3** | 1 | **6** | `[(3, 1), (4, 1), (6, 3)]` |
| 3 | `(3, 1)` | Relax `1->3`: $3+1=4 < 6 \checkmark$ | 0 | 3 | 1 | **4** | `[(4, 1), (4, 3), (6, 3)]` |
| 4 | `(4, 1)` | Stale entry (`4 > dist[1]=3`) $\to$ **Skip!** | 0 | 3 | 1 | 4 | `[(4, 3), (6, 3)]` |
| 5 | `(4, 3)` | Finalize `3` (no outgoing edges) | 0 | 3 | 1 | 4 | `[(6, 3)]` |
| 6 | `(6, 3)` | Stale entry (`6 > dist[3]=4`) $\to$ **Skip!** | **0** | **3** | **1** | **4** | `[]` |

Final shortest paths from `0`: `0` ($0$), `0 -> 2` ($1$), `0 -> 2 -> 1` ($3$), `0 -> 2 -> 1 -> 3` ($4$).

#### Counterexample: Why Negative Edge Weights Break Dijkstra's Greedy Invariant!

Dijkstra's correctness relies on the **non-decreasing path weight invariant**: once $u$ has the smallest tentative distance among all unfinalized vertices, no indirect detour through another unfinalized vertex $x$ ($d(s, x) \ge d(s, u)$) can ever reach $u$ more cheaply when all remaining edges satisfy $w \ge 0$.

If negative weights exist (even **without** any negative cycles!), a longer initial edge can later be offset by a negative edge! Consider this **3-vertex DAG counterexample** from source `S`:

```text
Counterexample DAG (No Cycles at All!):
        (A)
       /   \
   +5 /     \ -10
     /       v
   (S) ----> (B)
        +2
```

- Edges: `S -> A (w = +5)`, `S -> B (w = +2)`, `A -> B (w = -10)`.
- True shortest distance to `B`: `S -> A -> B` with weight $5 + (-10) = -5$.
- **What standard finalized-set Dijkstra does:**
  1. From `S`, relax `S -> B (+2)` and `S -> A (+5)`. Heap: `[(2, B), (5, A)]`.
  2. Pop `(2, B)` first! Standard Dijkstra marks `B` **permanently finalized** with $\text{dist}[B] = 2$, assuming no route through `A` (which already costs $5 > 2$) could ever beat $2$.
  3. Next pop `(5, A)`. Even if lazy-deletion Dijkstra updates `dist[B]` to $-5$ and re-pushes `B` on this tiny DAG, on graphs with negative-weight edges lazy-deletion Dijkstra degrades to **exponential $O(2^{|V|})$ re-expansions** (or loops forever on negative cycles), while standard `visited`-set Dijkstra simply outputs the **wrong answer $\text{dist}[B] = 2 \neq -5$**!

> **Rule to Remember:** Adding a positive constant $+C$ to every edge weight to eliminate negative weights **DOES NOT WORK** either! Adding $+C$ penalizes a 3-edge path by $+3C$ while penalizing a 1-edge path by only $+1C$, changing which path is shortest! When negative weights exist, use **Bellman-Ford**.

```python
import heapq
import math
from typing import Dict, Hashable, List, Optional, Tuple


def dijkstra(
    adj: Dict[Hashable, List[Tuple[Hashable, float]]],
    source: Hashable,
) -> Tuple[Dict[Hashable, float], Dict[Hashable, Optional[Hashable]]]:
    """
    Dijkstra's SSSP Algorithm with heapq lazy deletion in O((|V| + |E|) log |V|).
    Raises ValueError if any traversed edge has a negative weight.
    """
    dist: Dict[Hashable, float] = {u: math.inf for u in adj}
    parent: Dict[Hashable, Optional[Hashable]] = {u: None for u in adj}
    dist[source] = 0.0

    seq = 0
    pq: List[Tuple[float, int, Hashable]] = [(0.0, seq, source)]

    while pq:
        d, _, u = heapq.heappop(pq)
        if d > dist[u]:
            continue  # Lazy deletion of stale heap entry

        for v, w in adj.get(u, []):
            if w < 0:
                raise ValueError(
                    f"Negative edge weight ({u} -> {v}, w={w}) violates Dijkstra's precondition."
                )
            if v not in dist:
                dist[v] = math.inf
                parent[v] = None
            cand = d + w
            if cand < dist[v]:
                dist[v] = cand
                parent[v] = u
                seq += 1
                heapq.heappush(pq, (cand, seq, v))

    return dist, parent


def reconstruct_path(
    parent: Dict[Hashable, Optional[Hashable]],
    source: Hashable,
    target: Hashable,
) -> List[Hashable]:
    """Reconstruct shortest path from source to target using parent dictionary."""
    path: List[Hashable] = []
    curr: Optional[Hashable] = target
    while curr is not None:
        path.append(curr)
        if curr == source:
            path.reverse()
            return path
        curr = parent.get(curr)
    return []
```

---

### 6.3. Bellman-Ford Algorithm ($O(|V| \cdot |E|)$, Arbitrary Weights & Negative Cycle Detection)

When edges can have **negative weights** (e.g., cash rebates, energy regeneration, or logarithmic currency exchange rates), what if a reachable cycle $C$ has total weight $w(C) < 0$? Traversing $C$ arbitrarily many times drives path weight to $-\infty$, so no finite shortest path exists!

If **no negative-weight cycle** is reachable from $s$, every optimal shortest path is a **simple path** containing at most $|V|$ vertices and therefore **at most $|V| - 1$ edges**.

#### How Bellman-Ford Works
1. Initialize `dist[s] = 0`, `dist[v] = +inf` for $v \neq s$.
2. **$|V| - 1$ Relaxation Passes:** Repeat $|V| - 1$ times: relax **every** edge $(u, v, w) \in E$.
   - *Path-Relaxation Invariant:* After pass $k$, `dist[v]` is guaranteed to be at most the weight of any shortest path from $s$ to $v$ using $\le k$ edges. Hence after $|V| - 1$ passes, all true shortest distances $\delta(s, v)$ have converged! *(Early-exit optimization: if an entire pass produces zero updates, break immediately.)*
3. **The $|V|$-th Pass (Negative-Weight Cycle Detection):** Perform one extra check across all $(u, v, w) \in E$. If **any** edge still satisfies `dist[u] + w < dist[v]`, then a path with $|V|$ edges strictly beats every path of $\le |V| - 1$ edges — which by the Pigeonhole Principle is possible **if and only if a negative-weight cycle is reachable from $s$**!
4. **Complexity:** $|V|$ passes over $|E|$ edges require **$O(|V| \cdot |E|)$ time** and **$O(|V|)$ space**.

```python
import math
from typing import Dict, Hashable, List, Optional, Tuple


def bellman_ford(
    vertices: List[Hashable],
    edges: List[Tuple[Hashable, Hashable, float]],
    source: Hashable,
) -> Tuple[bool, Dict[Hashable, float], Dict[Hashable, Optional[Hashable]]]:
    """
    Bellman-Ford SSSP in O(|V| * |E|).
    Returns (has_negative_cycle, dist, parent).
    """
    dist: Dict[Hashable, float] = {v: math.inf for v in vertices}
    parent: Dict[Hashable, Optional[Hashable]] = {v: None for v in vertices}
    dist[source] = 0.0

    # |V| - 1 relaxation passes with early termination
    for _ in range(len(vertices) - 1):
        updated = False
        for u, v, w in edges:
            if dist[u] != math.inf and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                parent[v] = u
                updated = True
        if not updated:
            break

    # |V|-th pass: check for reachable negative-weight cycles
    has_neg_cycle = False
    for u, v, w in edges:
        if dist[u] != math.inf and dist[u] + w < dist[v]:
            has_neg_cycle = True
            break

    return has_neg_cycle, dist, parent
```

---

### 6.4. Master Algorithm Comparison Table

| Algorithm | Problem Solved | Graph & Weight Constraints | Core Data Structure | Time Complexity | Space Complexity |
|---|---|---|---|---|---|
| **BFS** | Unweighted SSSP, Connected Components, Bipartite Check | Directed or Undirected; **Unweighted** ($w = 1$) | FIFO Queue (`collections.deque`) | $O(\|V\| + \|E\|)$ | $O(\|V\|)$ |
| **Dijkstra** | Weighted SSSP | Directed or Undirected; **Non-negative weights** ($w \ge 0$) | Binary Min-Heap (`heapq`) | $O((\|V\| + \|E\|) \log \|V\|)$ | $O(\|V\| + \|E\|)$ |
| **Bellman-Ford** | Weighted SSSP & Negative-Cycle Detection | Directed (or Undirected if $w \ge 0$); **Arbitrary real weights** ($w \in \mathbb{R}$) | Edge List + `dist` Array | $O(\|V\| \cdot \|E\|)$ | $O(\|V\|)$ |
| **Prim** | Minimum Spanning Tree (MST) | **Undirected, Connected**; Arbitrary real weights ($w \in \mathbb{R}$) | Binary Min-Heap (`heapq`) | $O(\|E\| \log \|V\|)$ | $O(\|V\| + \|E\|)$ |
| **Kruskal** | Minimum Spanning Tree / Forest (MST / MSF) | **Undirected**; Arbitrary real weights ($w \in \mathbb{R}$) | Sorted Edge List + **Union-Find (DSU)** | $O(\|E\| \log \|E\|) = O(\|E\| \log \|V\|)$ | $O(\|V\| + \|E\|)$ |

---

## 7. Practical Finance & E-Commerce Applications

### 7.1. Case Study 1: E-Commerce Supply-Chain Minimum-Cost Routing (Dijkstra)

An e-commerce logistics platform dispatches urgent cargo from an import seaport (`Port_Alpha`) to a regional fulfillment center (`Depot_Omega`). Each transit leg incurs a combined logistics cost (freight + cold-chain handling + terminal fee, all $\ge 0$ in thousand USD). Because all leg costs are non-negative, **Dijkstra's Algorithm** finds the provably minimum-cost multimodal route in $O((|V| + |E|) \log |V|)$.

```python
# Multimodal E-Commerce Supply-Chain Network (cost in thousand USD)
supply_chain_adj = {
    "Port_Alpha": [("Hub_North", 3.5), ("Hub_Central", 10.0), ("Terminal_South", 20.0)],
    "Hub_North": [("Hub_Midland", 5.0), ("Hub_Central", 9.5)],
    "Hub_Midland": [("Hub_Central", 4.0)],
    "Hub_Central": [("Hub_Coast", 3.8), ("Terminal_South", 9.0)],
    "Hub_Coast": [("Terminal_South", 4.5)],
    "Terminal_South": [("Depot_Omega", 2.8)],
    "Depot_Omega": [],
}

costs, parents = dijkstra(supply_chain_adj, source="Port_Alpha")
optimal_route = reconstruct_path(parents, "Port_Alpha", "Depot_Omega")
assert optimal_route == ["Port_Alpha", "Hub_Central", "Hub_Coast", "Terminal_South", "Depot_Omega"]
assert abs(costs["Depot_Omega"] - 21.1) < 1e-9
print(f"Optimal Route: {' -> '.join(optimal_route)}")
print(f"Minimum Logistics Cost: ${costs['Depot_Omega']:.1f}k USD")
# Output:
# Optimal Route: Port_Alpha -> Hub_Central -> Hub_Coast -> Terminal_South -> Depot_Omega
# Minimum Logistics Cost: $21.1k USD
```

Notice the critical difference between **unweighted hop minimization (BFS)** and **weighted cost minimization (Dijkstra)**:
- **2-hop route (chosen by unweighted BFS):** `Port_Alpha -> Terminal_South -> Depot_Omega` costs $20.0 + 2.8 = \$22.8\text{k USD}$ (direct express air-freight).
- **4-hop route (chosen by Dijkstra):** `Port_Alpha -> Hub_Central -> Hub_Coast -> Terminal_South -> Depot_Omega` costs $10.0 + 3.8 + 4.5 + 2.8 = \$21.1\text{k USD}$, saving $\$1.7\text{k USD}$ per shipment via multimodal coastal routing!

---

### 7.2. Case Study 2: Foreign-Exchange (FX) Currency Arbitrage Detection ($-\ln(\text{rate})$ + Bellman-Ford)

In global foreign-exchange markets, an exchange rate $R(u \to v) > 0$ specifies how many units of currency $v$ one unit of currency $u$ buys. Along a closed trading loop $C = \langle c_0, c_1, \dots, c_k \rangle$ with $c_k = c_0$, starting with $1$ unit of $c_0$ yields a **multiplicative** return:

$$\prod_{i=1}^{k} R(c_{i-1} \to c_i) > 1 \quad \Longleftrightarrow \quad \text{Risk-Free Arbitrage Profit!}$$

Shortest-path algorithms optimize **additive** edge sums, not products! Taking the natural logarithm transforms multiplication into addition, and negating the sign flips $> 0$ into $< 0$:

$$\prod_{i=1}^{k} R(c_{i-1} \to c_i) > 1 \iff \sum_{i=1}^{k} \ln R(c_{i-1} \to c_i) > 0 \iff \sum_{i=1}^{k} \underbrace{\bigl(-\ln R(c_{i-1} \to c_i)\bigr)}_{w(c_{i-1}, c_i)} < 0$$

> **Mathematical Transformation:** Define directed edge weights $w(u, v) = -\ln R(u \to v)$. Then a risk-free FX arbitrage loop exists **if and only if** the transformed currency graph contains a **negative-weight cycle**!

To guarantee we find a negative cycle anywhere in the graph (even if the market graph has disconnected components), we initialize `dist[v] = 0.0` for **all** currencies simultaneously (equivalent to adding a virtual super-source $s^*$ connected to every currency with weight $0$). If an edge $(u, v)$ still relaxes on pass $|V|$, stepping backward $|V|$ times along `parent` pointers is guaranteed to land strictly inside the negative cycle, allowing exact extraction of the profitable trading loop!

```python
import math
from typing import Dict, List, Optional, Tuple


def detect_fx_arbitrage(
    rates: List[Tuple[str, str, float]]
) -> Tuple[bool, List[str], float]:
    """
    Detect FX currency arbitrage using w(u, v) = -ln(rate) and Bellman-Ford.
    Returns (found_arbitrage, cycle_currencies, profit_multiplier).
    """
    currencies_set = set()
    edges: List[Tuple[str, str, float]] = []
    rate_lookup: Dict[Tuple[str, str], float] = {}

    for u, v, r in rates:
        if r <= 0:
            raise ValueError("Exchange rates must be strictly positive.")
        currencies_set.add(u)
        currencies_set.add(v)
        edges.append((u, v, -math.log(r)))
        rate_lookup[(u, v)] = r

    currencies = sorted(currencies_set)
    n = len(currencies)

    # Virtual super-source trick: dist[c] = 0.0 for all currencies
    dist: Dict[str, float] = {c: 0.0 for c in currencies}
    parent: Dict[str, Optional[str]] = {c: None for c in currencies}

    last_relaxed_vertex: Optional[str] = None
    for _ in range(n):
        last_relaxed_vertex = None
        for u, v, w in edges:
            if dist[u] + w < dist[v] - 1e-12:
                dist[v] = dist[u] + w
                parent[v] = u
                last_relaxed_vertex = v

    if last_relaxed_vertex is None:
        return False, [], 1.0

    # Walk back n steps to ensure entry into the negative cycle itself
    curr: str = last_relaxed_vertex
    for _ in range(n):
        assert parent[curr] is not None
        curr = parent[curr]  # type: ignore[assignment]

    # Reconstruct the closed cycle in forward trading order
    cycle: List[str] = [curr]
    walker = parent[curr]
    while walker is not None and walker != curr:
        cycle.append(walker)
        walker = parent[walker]
    cycle.append(curr)
    cycle.reverse()

    multiplier = 1.0
    for i in range(len(cycle) - 1):
        multiplier *= rate_lookup[(cycle[i], cycle[i + 1])]

    return True, cycle, multiplier


# Demonstration on a 4-currency FX quote book
fx_quotes = [
    ("USD", "EUR", 0.92),
    ("EUR", "USD", 1.085),
    ("EUR", "GBP", 0.86),
    ("GBP", "JPY", 192.5),
    ("JPY", "USD", 0.00665),  # 0.92 * 0.86 * 192.5 * 0.00665 = 1.01283 > 1.0!
    ("USD", "JPY", 150.0),
]

found, loop, mult = detect_fx_arbitrage(fx_quotes)
assert found and mult > 1.01
print(f"Arbitrage Loop Detected: {' -> '.join(loop)}")
print(f"Gross Multiplier: {mult:.5f} (+{(mult - 1) * 100:.2f}% risk-free return per cycle)")
```

---

## 8. Summary Checklist & Analytical Review Questions

### 8.1. Mastery Summary Checklist

- [ ] Can I state the **Handshaking Lemma** for both undirected ($\sum \deg(v) = 2|E|$) and directed ($\sum \deg^-(v) = \sum \deg^+(v) = |E|$) graphs and characterize trees via $|E| = |V| - 1$?
- [ ] Can I justify why **Adjacency Lists** ($\Theta(|V| + |E|)$) outperform **Adjacency Matrices** ($\Theta(|V|^2)$) on sparse graphs?
- [ ] Do I always use `collections.deque` for **BFS** ($O(|V| + |E|)$) and know how to reconstruct unweighted shortest paths and test bipartiteness via 2-coloring?
- [ ] Can I explain why **undirected** cycle detection checks `v != parent[u]`, whereas **directed** cycle detection requires 3-color states (`WHITE / GRAY / BLACK`) to identify `GRAY` back edges?
- [ ] Can I implement both **Kahn's In-Degree Algorithm** and **DFS Post-Order Reversal** for **Topological Sorting** on DAGs, including cycle detection?
- [ ] Can I implement **Disjoint Set Union (Union-Find)** with Path Compression and Union by Rank ($O(\alpha(|V|))$) and compare **Kruskal's** vs. **Prim's** MST algorithms using the **Cut Property**?
- [ ] Can I construct a 3-vertex DAG counterexample proving why **Dijkstra's Algorithm** fails on negative edge weights, and implement **Bellman-Ford** to compute SSSP with negative weights and detect negative cycles?

---

### 8.2. Analytical & Complexity Review Questions

1. **Representation & Memory Scaling (Sparse vs. Dense):**  
   An interbank transaction monitor tracks $|V| = 200{,}000$ corporate accounts with $|E| = 1{,}200{,}000$ directed transfer links. Compare the asymptotic and approximate physical RAM usage of an Adjacency Matrix versus an Adjacency List, and determine the asymptotic runtime of running BFS from a single flagged account under each representation.

2. **Directed vs. Undirected Cycle Detection Pitfall:**  
   A student adapts undirected DFS cycle detection (`if v in visited and v != parent: return True`) to a directed graph. Construct a concrete 4-vertex **DAG** where this flawed algorithm falsely reports a cycle, and explain how the 3-color (`WHITE`, `GRAY`, `BLACK`) invariant fixes the bug.

3. **Topological Sort Uniqueness & Hamiltonian Path:**  
   Prove that a DAG $G = (V, E)$ has a **unique** topological ordering **if and only if** $G$ contains a directed path passing through all $|V|$ vertices (a Hamiltonian path). How can you verify uniqueness directly during **Kahn's Algorithm** in $O(|V| + |E|)$ time? *(Hint: look at `len(queue)` at every iteration!)*

4. **MST Weight Invariance vs. Shortest-Path Failure under $+C$ Shift:**  
   Suppose we add a constant $+100$ to the weight of **every** edge in a connected undirected graph $G$ with positive weights.  
   (a) Does the set of Minimum Spanning Trees of $G$ change? Prove your answer using $|E_T| = |V| - 1$.  
   (b) Does the set of Single-Source Shortest Paths from $s$ change? Give a 3-vertex counterexample explaining why shifting edge weights cannot rescue Dijkstra's Algorithm on graphs with negative weights.

5. **Kruskal vs. Prim Asymptotic Crossover on Complete Graphs:**  
   Suppose $G$ is a dense complete graph with $|E| = \Theta(|V|^2)$ whose edge weights are arbitrary floating-point numbers. Compare the time complexity of Kruskal's Algorithm, Prim's Algorithm with a Binary Min-Heap (`heapq`), and Prim's Algorithm using a simple 1D array of size $|V|$ without a heap. Which algorithm is asymptotically fastest when $|E| = \Theta(|V|^2)$?

6. **Lazy Deletion Complexity in Python's `heapq` Dijkstra:**  
   Why can Python's `heapq`-based Dijkstra push up to $|E|$ duplicate vertex entries onto the heap rather than keeping at most $|V|$ entries via `decrease_key`, yet still achieve $O((|V| + |E|) \log |V|)$ worst-case time on simple graphs? Express $\log |E|$ in terms of $\log |V|$ to justify your answer.

7. **FX Arbitrage with Transaction Fees:**  
   In Case Study 7.2, suppose every currency conversion $(u \to v)$ charges a proportional brokerage fee $\tau \in (0, 1)$ (for instance, $\tau = 0.002$ for a $0.2\%$ fee), so $1$ unit of $u$ yields $(1 - \tau) \cdot R(u \to v)$ units of $v$. How should the Bellman-Ford edge weight $w(u, v)$ be modified so that a negative cycle exists if and only if an arbitrage loop remains profitable **net of all transaction fees**?
