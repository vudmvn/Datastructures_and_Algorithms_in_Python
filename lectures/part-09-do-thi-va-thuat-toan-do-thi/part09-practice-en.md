# 📝 Practice Problems, Conceptual Quizzes & Coding Exercises: Graphs & Core Graph Algorithms

**Last updated:** December 19, 2026

> **Course:** Data Structures and Algorithms in Python (DSAI1002)  
> **Lecturer:** Dr. Minh Duc Vu (`minhvd@neu.edu.vn`) – National Economics University (NEU)  
> **Topic:** Part 09 – Graphs & Core Graph Algorithms  
> **References:** Cormen et al. (*Introduction to Algorithms – CLRS*, 4th Ed., Part VI); Goodrich, Tamassia & Goldwasser (*Data Structures and Algorithms in Python*, Chapter 14); Narasimha Karumanchi (*Data Structures and Algorithmic Thinking with Python*, Chapter 9).  
> **Structure of this Document:**
> - **Part 1:** Conceptual Multiple-Choice Quizzes (12 questions `Quiz 01`–`Quiz 12` with detailed answers and explanations)
> - **Part 2:** Theoretical & Analytical Problems (5 in-depth mathematical, trace, and financial modeling problems `T1`–`T5`)
> - **Part 3:** Core Graph Structures & Algorithms (`C01`–`C03`: Graph Representations, BFS/DFS Suite, Union-Find & MST, Dijkstra & Bellman-Ford)
> - **Part 4:** Coding Practice – Easy / Foundational Level (6 curated LeetCode & GeeksforGeeks problems `01`–`06` with complete Python solutions)
> - **Part 5:** Coding Practice – Medium Level (6 curated LeetCode & GeeksforGeeks problems `07`–`12` with complete Python solutions)

---

## 📌 Coding Problem Set Index (LeetCode & GeeksforGeeks)

### Group I: Core Graph Structures & Algorithms

| No. | Problem Name | Structure | Core Operations & Algorithms | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| C01 | **Graph Representation, BFS & DFS Cycle Suite** | Graph / Digraph | Adjacency List, unweighted BFS shortest path, undirected & 3-color directed DFS cycle detection | — | [GfG BFS](https://www.geeksforgeeks.org/problems/bfs-traversal-of-graph/1) \| [GfG Undirected Cycle](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1) \| [GfG Directed Cycle](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1) |
| C02 | **Disjoint Set Union & Minimum Spanning Tree** | DSU + Min-Heap | Path Compression, Union by Rank $O(\alpha(V))$, Kruskal $O(E \log E)$ & Prim $O(E \log V)$ | — | [GfG Disjoint Set](https://www.geeksforgeeks.org/problems/disjoint-set-union-find/1) \| [GfG Minimum Spanning Tree](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1) |
| C03 | **Single-Source Shortest Paths Suite** | Min-Heap / Edge List | Edge Relaxation, lazy-deletion `heapq` Dijkstra, Bellman-Ford & negative-cycle check | — | [GfG Dijkstra](https://www.geeksforgeeks.org/problems/implementing-dijkstra-set-1-adjacency-matrix/1) \| [GfG Bellman-Ford](https://www.geeksforgeeks.org/problems/distance-from-the-source-bellman-ford-algorithm/1) |

### Group II: Hands-on Coding Practice – Easy / Foundational Level

| No. | Problem Name | Difficulty | Core Technique | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| 01 | **Find if Path Exists in Graph** | 🟢 Easy | Early-Exit BFS Queue $O(V + E)$ / Disjoint Set Union | [#1971](https://leetcode.com/problems/find-if-path-exists-in-graph/) | [GfG Practice](https://www.geeksforgeeks.org/problems/find-whether-path-exist5238/1) |
| 02 | **Find the Town Judge** | 🟢 Easy | Directed In-Degree & Out-Degree Balance ($\deg^-(v) - \deg^+(v) = n - 1$) | [#997](https://leetcode.com/problems/find-the-town-judge/) | [GfG Practice](https://www.geeksforgeeks.org/problems/the-celebrity-problem/1) |
| 03 | **Flood Fill** | 🟢 Easy | 2D Implicit Grid BFS / DFS + Identical-Color Guard | [#733](https://leetcode.com/problems/flood-fill/) | [GfG Practice](https://www.geeksforgeeks.org/problems/flood-fill-algorithm1856/1) |
| 04 | **Number of Islands** | 🟢 Foundational | Connected Components on 2D Implicit Grid via Iterative BFS | [#200](https://leetcode.com/problems/number-of-islands/) | [GfG Practice](https://www.geeksforgeeks.org/problems/find-the-number-of-islands/1) |
| 05 | **Clone Graph** | 🟢 Foundational | Deep Graph Copy via BFS + Hash Map (`old_to_clone`) | [#133](https://leetcode.com/problems/clone-graph/) | [GfG Practice](https://www.geeksforgeeks.org/problems/clone-graph/1) |
| 06 | **Number of Provinces** | 🟢 Foundational | Iterative DFS / Union-Find on Adjacency Matrix | [#547](https://leetcode.com/problems/number-of-provinces/) | [GfG Practice](https://www.geeksforgeeks.org/problems/number-of-provinces/1) |

### Group III: Hands-on Coding Practice – Medium Level

| No. | Problem Name | Difficulty | Core Technique | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| 07 | **Course Schedule & Course Schedule II** | 🟡 Medium | Topological Sort via Kahn's In-Degree BFS Algorithm | [#207](https://leetcode.com/problems/course-schedule/) \| [#210](https://leetcode.com/problems/course-schedule-ii/) | [GfG Practice](https://www.geeksforgeeks.org/problems/prerequisite-tasks/1) |
| 08 | **Is Graph Bipartite?** | 🟡 Medium | 2-Coloring BFS across All Disconnected Components | [#785](https://leetcode.com/problems/is-graph-bipartite/) | [GfG Practice](https://www.geeksforgeeks.org/problems/bipartite-graph/1) |
| 09 | **Rotting Oranges** | 🟡 Medium | Multi-Source Level-Order BFS | [#994](https://leetcode.com/problems/rotting-oranges/) | [GfG Practice](https://www.geeksforgeeks.org/problems/rotten-oranges2536/1) |
| 10 | **Redundant Connection** | 🟡 Medium | Incremental Cycle Detection via Union-Find | [#684](https://leetcode.com/problems/redundant-connection/) | [GfG Practice](https://www.geeksforgeeks.org/problems/redundant-connection/1) |
| 11 | **Min Cost to Connect All Points** | 🟡 Medium | Dense-Graph Prim's MST $O(V^2)$ vs. Kruskal's MST | [#1584](https://leetcode.com/problems/min-cost-to-connect-all-points/) | [GfG Practice](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1) |
| 12 | **Network Delay Time & Cheapest Flights Within K Stops** | 🟡 Medium | Dijkstra (`heapq`) & $(K + 1)$-Round Modified Bellman-Ford | [#743](https://leetcode.com/problems/network-delay-time/) \| [#787](https://leetcode.com/problems/cheapest-flights-within-k-stops/) | [GfG Practice](https://www.geeksforgeeks.org/problems/cheapest-flights-within-k-stops/1) |

---

# Part 1: Conceptual Multiple-Choice Quizzes

### Quiz 01. The Handshaking Lemma and Degree Parity
Consider a simple undirected graph $G = (V, E)$ with $|V| = 9$ vertices. If $6$ vertices have degree $3$ and $2$ vertices have degree $4$, which of the following statements is **strictly true** regarding the degree of the $9$-th vertex and the total edge count $|E|$?

- [ ] A. The $9$-th vertex can have degree $3$, yielding $|E| = 14.5$.
- [ ] B. The $9$-th vertex must have an **even** degree (for example, $\deg(v_9) = 2 \implies |E| = 14$), because by the Handshaking Lemma $\sum_{v \in V} \deg(v) = 2|E|$, the number of odd-degree vertices in any undirected graph is always even.
- [ ] C. The $9$-th vertex must have an **odd** degree so that the sum of degrees is divisible by $2$.
- [ ] D. The sum of vertex degrees in an undirected graph always equals $|E|$.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- By the **Handshaking Lemma**, every undirected edge $\{u, v\} \in E$ contributes exactly $2$ to the total degree sum ($1$ to $\deg(u)$ and $1$ to $\deg(v)$):
  $$\sum_{v \in V} \deg(v) = 2|E|$$
- The sum of the $8$ known degrees is $6 \times 3 + 2 \times 4 = 18 + 8 = 26$ (even). For $26 + \deg(v_9) = 2|E|$ to remain even, $\deg(v_9)$ must strictly be an **even integer** (e.g., $0, 2, 4, 6, 8$). For instance, if $\deg(v_9) = 2$, the degree sum is $28 \implies |E| = 14$ edges.
- General corollary: In every undirected graph, **the number of vertices with odd degree is always even**. (In a directed graph, the corresponding invariant is $\sum_{v \in V} \deg^-(v) = \sum_{v \in V} \deg^+(v) = |E|$).

</details>

---

### Quiz 02. Adjacency Matrix vs. Adjacency List on Sparse Graphs
Consider a sparse graph $G = (V, E)$ with $|V|$ vertices and $|E| = \Theta(|V|)$ edges. Which statement **most accurately** characterizes its storage space and the time required to iterate over all neighbors of a given vertex $u$?

- [ ] A. An Adjacency Matrix uses $\Theta(|V| + |E|)$ space and iterates over $u$'s neighbors in $\Theta(\deg(u))$ time.
- [ ] B. An Adjacency List uses $\Theta(|V|^2)$ space while supporting $O(1)$ worst-case edge lookup $(u, v)$.
- [ ] C. An Adjacency Matrix uses $\Theta(|V|^2)$ space and requires $\Theta(|V|)$ time to scan all neighbors of $u$, whereas an Adjacency List uses only $\Theta(|V| + |E|)$ space and iterates directly over $u$'s neighbors in $\Theta(\deg(u))$ time.
- [ ] D. Both representations achieve $\Theta(|V| + |E|)$ runtime when executing Breadth-First Search (BFS).

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: C**

**Explanation:**
- An **Adjacency Matrix** allocates a $|V| \times |V|$ table, consuming $\Theta(|V|^2)$ space regardless of how few edges exist. Finding all neighbors of $u$ requires scanning every column of row $u$ ($\Theta(|V|)$ operations), causing full BFS/DFS traversals to degrade to $\Theta(|V|^2)$.
- An **Adjacency List** maintains an array of $|V|$ lists storing only existing edges ($|E|$ entries for directed graphs, $2|E|$ for undirected graphs) $\implies \Theta(|V| + |E|)$ space, $\Theta(\deg(u))$ neighbor iteration, and optimal linear $\Theta(|V| + |E|)$ full-graph BFS/DFS traversal.

</details>

---

### Quiz 03. Shortest-Path Guarantee of BFS vs. DFS on Unweighted Graphs
On an unweighted graph (or a graph where every edge has uniform weight $1$), why does **Breadth-First Search (BFS)** starting from source $s$ guarantee finding a path with the minimum number of edges to every reachable vertex $v$, whereas **Depth-First Search (DFS)** does not?

- [ ] A. Because BFS uses a LIFO stack prioritizing the most recently discovered vertices.
- [ ] B. Because BFS uses a FIFO queue (`collections.deque`) enforcing a monotonic level-by-level expansion $d = 0, 1, 2, \dots$: all vertices at distance $k$ are dequeued and expanded before any vertex at distance $k + 1$, whereas DFS may plunge deeply along a multi-edge detour before inspecting a direct 1-hop edge.
- [ ] C. Because BFS pre-sorts all edges in ascending order before traversal.
- [ ] D. Because DFS cannot visit every vertex in the connected component containing $s$.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- The FIFO queue in **BFS** satisfies the *Two-Level Queue Invariant*: at any point during execution, the queue holds vertices from at most two consecutive distance layers $[k, k+1]$ in non-decreasing order. Consequently, the very first time vertex $v$ is discovered from $u$, `dist[v] = dist[u] + 1` is provably the minimum hop count from $s$ to $v$.
- Conversely, **DFS** aggressively explores the first branch it encounters to maximum depth. On a triangle with path $s \to a \to t$ and direct edge $s \to t$, if DFS visits $a$ first, it records the 2-edge path $s \to a \to t$ rather than the optimal 1-edge path $s \to t$.

</details>

---

### Quiz 04. Cycle Detection in Undirected vs. Directed Graphs (3-Color DFS)
Why does a simple boolean `visited` set (reporting a cycle whenever an already-`visited` neighbor other than the immediate parent is encountered) work correctly on **undirected graphs**, yet trigger **false positives** on **directed graphs**?

- [ ] A. Because directed graphs cannot contain cycles of length greater than $3$.
- [ ] B. Because on a Diamond Directed Acyclic Graph ($A \to B \to D$ and $A \to C \to D$), vertex $D$ is visited and completely finished during the first branch; when the second branch traverses cross edge $C \to D$, $D$ is already in `visited` despite having no path back to an ancestor. Directed cycle detection therefore requires **3-Color DFS** (`WHITE`, `GRAY`, `BLACK`) and reports a cycle **if and only if** a back edge reaches a **`GRAY`** vertex currently active on the recursion stack.
- [ ] C. Because directed graphs can only be checked for cycles using BFS rather than DFS.
- [ ] D. Because undirected graphs always have fewer edges than directed graphs with the same number of vertices.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- In an **undirected graph**, a DFS forest produces only *tree edges* and *back edges* — never *cross edges* between two already-completed subtrees. Hence, any non-parent `visited` neighbor is guaranteed to be an ancestor closing a cycle.
- In a **directed graph**, DFS can encounter **forward edges** and **cross edges** pointing to vertices whose subtrees have completely finished (**`BLACK`**). A directed cycle exists **if and only if** an edge $(u \to v)$ targets a vertex $v$ in state **`GRAY`** (meaning $v$ is an active ancestor of $u$ on the current recursion call stack).

</details>

---

### Quiz 05. Necessary and Sufficient Condition for Topological Sorting
Given a directed graph $G = (V, E)$, a linear ordering of all vertices $v_1, v_2, \dots, v_{|V|}$ such that $u$ precedes $v$ for every directed edge $(u \to v) \in E$ exists **if and only if**:

- [ ] A. $G$ is Strongly Connected.
- [ ] B. $G$ is a Bipartite Graph.
- [ ] C. $G$ is a **Directed Acyclic Graph (DAG)**.
- [ ] D. $G$ contains exactly one vertex with in-degree $0$ and exactly one vertex with out-degree $0$.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: C**

**Explanation:**
- **Forward direction ($\implies$):** Suppose $G$ contains a directed cycle $c_1 \to c_2 \to \dots \to c_k \to c_1$. In any linear ordering, some vertex in the cycle appears earliest — say $c_1$. Yet edge $c_k \to c_1$ requires $c_k$ to appear before $c_1$, a contradiction!
- **Converse ($\Longleftarrow$):** Every finite non-empty DAG has at least one vertex $u$ with in-degree $\deg^-(u) = 0$. Removing $u$ and its outgoing edges leaves a smaller DAG. By induction on $|V|$, a valid topological ordering always exists (which directly underpins **Kahn's In-Degree Algorithm**; if Kahn's queue terminates after outputting fewer than $|V|$ vertices, $G$ provably contains a directed cycle).

</details>

---

### Quiz 06. Amortized Complexity of Disjoint Set Union (Union-Find)
When implementing **Disjoint Set Union (Union-Find)** over $V$ elements by combining both **Path Compression** in `find(x)` and **Union by Rank (or Size)** in `union(x, y)`, the amortized time complexity per operation is:

- [ ] A. $O(V)$
- [ ] B. Strictly $\Theta(\log V)$
- [ ] C. $O(\alpha(V))$, where $\alpha(V)$ is the inverse Ackermann function ($\alpha(V) \le 4$ for all practically conceivable input sizes, effectively constant time $O(1)$).
- [ ] D. $O(V \log V)$

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: C**

**Explanation:**
- Without optimizations, union trees can degenerate into linear chains of height $O(V)$.
- Using *Union by Rank* alone bounds tree height by $O(\log V)$.
- Combining **Union by Rank** with **Path Compression** (`parent[x] = find(parent[x])`, flattening queried nodes directly onto the root) yields Tarjan's (1975) classic bound: $m$ operations on $V$ elements execute in $O((m + V)\,\alpha(V))$ total time, or $O(\alpha(V))$ amortized per operation.

</details>

---

### Quiz 07. Kruskal's vs. Prim's MST Complexity on Sparse vs. Dense Graphs
Consider a connected weighted undirected graph $G = (V, E)$. Which statement is **most accurate** when comparing **Kruskal's** and **Prim's** Minimum Spanning Tree algorithms on sparse graphs ($|E| = \Theta(|V|)$) versus dense graphs ($|E| = \Theta(|V|^2)$)?

- [ ] A. Kruskal's algorithm is asymptotically faster than Prim's on dense graphs $|E| = \Theta(|V|^2)$ because sorting $|V|^2$ edges takes $O(|V|)$ time.
- [ ] B. On sparse graphs, both Kruskal's $O(|E| \log |E|)$ and binary-heap Prim's $O(|E| \log |V|)$ run in $O(|V| \log |V|)$; however, on **dense graphs** ($|E| \approx |V|^2$, such as complete geometric point graphs), **unheaped array-based Prim's algorithm** runs in $O(|V|^2)$ time and $O(|V|)$ space, strictly outperforming the $O(|V|^2 \log |V|)$ runtime of Kruskal's and binary-heap Prim's.
- [ ] C. Kruskal's and Prim's algorithms generally produce spanning trees with different total MST weights.
- [ ] D. Prim's algorithm fails whenever the graph contains negative edge weights.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- **Kruskal's** sorts all $|E|$ edges, taking $O(|E| \log |E|) = O(|E| \log |V|)$ time. When $|E| = \Theta(|V|^2)$, this requires $\Theta(|V|^2 \log |V|)$ time and $\Theta(|V|^2)$ memory to materialize all edges.
- **Array-based Prim's** (scanning a 1D `min_dist` array of size $|V|$ across $|V|$ iterations without a binary heap) runs in $|V| \times O(|V|) + O(|E|) = O(|V|^2)$ time and uses only $O(|V|)$ auxiliary space — asymptotically optimal for dense/complete graphs (see Problem 11 – LeetCode #1584). *(Note: Both Kruskal's and Prim's remain 100% valid even in the presence of negative edge weights!)*

</details>

---

### Quiz 08. Why Dijkstra's Algorithm Fails on Negative Edge Weights
What is the fundamental mathematical reason why standard **Dijkstra's Algorithm** (permanently settling each vertex extracted from the Min-Heap) can produce incorrect shortest-path distances when negative edge weights exist — even on a Directed Acyclic Graph with zero negative cycles?

- [ ] A. Python's `heapq` module raises an exception if negative numbers are pushed onto a priority queue.
- [ ] B. Dijkstra's greedy finality invariant assumes that when vertex $u$ with minimum `dist[u]` among unsettled vertices is extracted, no future path passing through another unsettled vertex $v$ (`dist[v] >= dist[u]`) can ever achieve a smaller distance to $u$; this assumption collapses when a negative edge $w(v \to u) < 0$ yields `dist[v] + w(v, u) < dist[u]`.
- [ ] C. Adding a sufficiently large positive constant $+C$ to every edge weight so all weights become non-negative allows Dijkstra's algorithm to recover the exact original shortest paths.
- [ ] D. Negative edge weights cause the number of vertices in the graph to grow infinitely.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- Dijkstra's correctness hinges on path costs being monotonically non-decreasing as edges are appended ($w(e) \ge 0 \implies d[v] + w(v, u) \ge d[v] \ge d[u]$). When $w(v, u) < 0$, a vertex $v$ extracted later with a larger distance can retroactively improve an already-settled vertex $u$!
- **Why Option C is a classic fallacy:** Uniformly adding $+C$ to every edge penalizes paths proportionally to their **hop count**: a $k$-edge path increases by $k \cdot C$ whereas a $1$-edge direct path increases by only $1 \cdot C$, distorting the relative cost ordering of paths!

</details>

---

### Quiz 09. Bellman-Ford $|V| - 1$ Passes and $V$-th Pass Negative-Cycle Detection
In the **Bellman-Ford Algorithm** computing single-source shortest paths from source $s$ on a directed graph $G = (V, E)$, why does the algorithm perform at most $|V| - 1$ full relaxation passes over $E$, and what does it mean if an edge $(u, v)$ still satisfies `dist[u] + w(u, v) < dist[v]` during the $|V|$-th pass?

- [ ] A. $|V| - 1$ passes are needed because each vertex has degree at most $|V| - 1$; an improvement on pass $|V|$ means the graph is disconnected.
- [ ] B. Every simple shortest path (repeating no vertices) in a $|V|$-vertex graph contains at most $|V| - 1$ edges, so all finite shortest distances converge within $|V| - 1$ passes; any further decrease on the $|V|$-th pass proves the existence of a **negative-weight cycle** reachable from $s$.
- [ ] C. If an edge relaxes on pass $|V|$, running exactly one additional pass guarantees convergence.
- [ ] D. Bellman-Ford's worst-case time complexity is $O(|E| \log |V|)$.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- By the *Path-Relaxation Property*, if a shortest path from $s$ to $v$ is $\langle s = v_0, v_1, \dots, v_k = v \rangle$ with $k \le |V| - 1$ edges, `dist[v_i]` attains its true shortest-path distance after at most $i$ passes. Hence $|V| - 1$ passes ($O(|V| \cdot |E|)$ time) suffice for all simple paths.
- If a $|V|$-edge walk still strictly reduces `dist[v]` on pass $|V|$, by the Pigeonhole Principle its $|V| + 1$ vertices must repeat at least one vertex, and the enclosed cycle must have strictly negative total weight (otherwise traversing the cycle could not reduce path cost).

</details>

---

### Quiz 10. Characterization of Bipartite Graphs
An undirected graph $G = (V, E)$ is **Bipartite** — meaning $V$ can be partitioned into two disjoint independent sets $V_1 \cup V_2$ such that every edge connects a vertex in $V_1$ to one in $V_2$ (2-colorable) — **if and only if**:

- [ ] A. $G$ contains no cycles of any length (it must be a tree or forest).
- [ ] B. Every vertex in $G$ has an even degree.
- [ ] C. $G$ contains **no odd-length cycle**.
- [ ] D. The number of vertices $|V|$ is even.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: C**

**Explanation:**
- **König's Theorem (1916):** A graph is bipartite if and only if it has no cycle of odd length.
- When 2-coloring vertices layer by layer via BFS (`0` for even distance layers, `1` for odd distance layers), any even-length cycle (such as $C_4$) alternates colors an even number of times consistently, whereas any odd-length cycle (such as $C_3$ or $C_5$) forces an edge between two vertices in the same distance parity layer (identical color), creating an immediate coloring conflict.

</details>

---

### Quiz 11. Edge-Component Invariant for Acyclic Undirected Forests
Let $G = (V, E)$ be an acyclic undirected graph with $|V| = 12$ vertices. If $G$ consists of exactly $k = 3$ connected components (a forest of $3$ trees), how many edges $|E|$ does $G$ contain?

- [ ] A. $|E| = 11$
- [ ] B. $|E| = 9$
- [ ] C. $|E| = 12$
- [ ] D. $|E| = 8$

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: B**

**Explanation:**
- Every tree on $n_i$ vertices has exactly $n_i - 1$ edges.
- Summing across $k$ connected tree components of sizes $n_1, n_2, \dots, n_k$ (where $\sum_{i=1}^k n_i = |V|$):
  $$|E| = \sum_{i=1}^k (n_i - 1) = \left(\sum_{i=1}^k n_i\right) - k = |V| - k$$
- Substituting $|V| = 12$ and $k = 3$ gives $|E| = 12 - 3 = 9$ edges.

</details>

---

### Quiz 12. Lazy Deletion Pattern in Python `heapq` for Dijkstra's Algorithm
Python's standard `heapq` library does not expose an $O(\log |V|)$ `decrease_key` operation for items inside the heap. What is the canonical Python idiom in Dijkstra's algorithm that preserves the optimal $O((|V| + |E|) \log |V|)$ time bound?

- [ ] A. Call `heapq.heapify(min_heap)` after modifying an existing distance tuple in place.
- [ ] B. Call `min_heap.remove((old_dist, v))` before pushing `(new_dist, v)`.
- [ ] C. Push the updated tuple `(new_dist, v)` directly onto `min_heap`, and upon popping `d, u = heapq.heappop(min_heap)`, discard stale entries in $O(1)$ using `if d > dist[u]: continue`.
- [ ] D. Re-sort the list via `min_heap.sort()` after each edge relaxation.

<details>
<summary><strong>Answer & Detailed Explanation</strong></summary>

**Correct Answer: C**

**Explanation:**
- Options A, B, and D incur $O(|V|)$ or $O(|E| \log |E|)$ overhead per relaxation, degrading total runtime to $O(|E| \cdot |V|)$.
- With **Lazy Deletion** (Option C), each edge $(u, v) \in E$ triggers at most one `heappush` when $u$ is settled for the first time, bounding the heap size by $|E| + 1 \le |V|^2$. Because $\log(|V|^2) = 2 \log |V| = O(\log |V|)$, every heap operation still runs in $O(\log |V|)$ time, and `if d > dist[u]: continue` filters out superseded entries in $O(1)$ time, preserving $O((|V| + |E|) \log |V|)$.

</details>

---

---

# Part 2: Theoretical & Analytical Problems

## Problem T1. Memory & Runtime Analysis: Adjacency Matrix vs. Adjacency List on a Large-Scale Payment Network

### Problem Statement
A national digital wallet operates a peer-to-peer payment network over $|V| = 10^6$ user accounts. Recurring bilateral transfers are modeled as a simple undirected graph $G = (V, E)$ in which the average user has degree $\bar{d} = 20$ counterparties.

1. Using the **Handshaking Lemma**, compute the total number of edges $|E|$ and the graph density $\rho = \frac{2|E|}{|V|(|V| - 1)}$. Characterize the sparsity of the network.
2. Compute the minimum RAM footprint required to store this graph using:
   - An **Adjacency Matrix**, assuming a compact $1\text{ byte}$ (`uint8`) per cell. What percentage of the allocated matrix consists solely of zeros?
   - An **Adjacency List** stored as packed 64-bit integers ($8\text{ bytes}$ per integer: $|V|$ bucket offsets plus $2|E|$ neighbor IDs). Compute the memory reduction factor.
3. Compare the operation counts of both representations when: (a) enumerating all 1-hop counterparties of a single user $u$, and (b) running a full-network BFS traversal for anti-money-laundering (AML) contagion screening.

<details>
<summary><strong>Detailed Solution</strong></summary>

### 1. Edge Count $|E|$ and Graph Density $\rho$
- By the Handshaking Lemma:
  $$2|E| = \sum_{v \in V} \deg(v) = |V| \cdot \bar{d} = 10^6 \times 20 = 2 \times 10^7 \implies |E| = 10^7 \text{ edges}$$
- Graph density:
  $$\rho = \frac{2|E|}{|V|(|V| - 1)} = \frac{2 \times 10^7}{10^6 \times (10^6 - 1)} \approx 2 \times 10^{-5} = 0.002\%$$
- **Interpretation:** This is an **ultra-sparse graph** ($|E| = 10|V| \ll |V|^2$), typical of real-world financial, social, and e-commerce networks.

### 2. RAM Footprint Comparison
- **Adjacency Matrix ($1\text{ byte/cell}$):**
  $$\text{Memory}_{\text{Matrix}} = |V|^2 \times 1\text{ byte} = (10^6)^2\text{ bytes} = 10^{12}\text{ bytes} = 1,000\text{ GB} = 1\text{ TB} \; (\approx 931.32\text{ GiB})$$
  Only $2|E| = 2 \times 10^7$ cells are non-zero out of $10^{12}$ cells $\implies$ **$99.998\%$ of the $1\text{ TB}$ allocation stores nothing but zeros!** (In 64-bit Python object references at $8\text{ bytes/slot}$, an adjacency matrix would demand $8\text{ TB}$ of RAM — completely infeasible on commodity servers).
- **Adjacency List ($8\text{ bytes/integer}$):**
  $$\text{Memory}_{\text{AdjList}} = (|V| + 2|E|) \times 8\text{ bytes} = (10^6 + 2 \times 10^7) \times 8\text{ bytes} = 1.68 \times 10^8\text{ bytes} = 168\text{ MB}$$
  *(Even as a native 64-bit CPython `list[list[int]]` including ~64-byte per-list object headers, total memory remains around $\approx 250\text{–}300\text{ MB}$, easily fitting inside a standard laptop's RAM!)*
- **Memory Reduction Factor:** $\frac{10^{12}}{1.68 \times 10^8} \approx \mathbf{5,952\times}$ less memory.

### 3. Runtime Operation Comparison

| Algorithmic Workload | Adjacency Matrix | Adjacency List | Speedup Factor |
|---|---|---|---|
| **(a) Iterate over 1-hop neighbors of $u$** | Scans entire row $\|V\| = 10^6$ cells | Scans $\deg(u) \approx 20$ entries | **$50,000\times$ faster** |
| **(b) Full-network BFS traversal** | $\Theta(\|V\|^2) = 10^{12}$ cell checks | $\Theta(\|V\| + 2\|E\|) \approx 2.1 \times 10^7$ checks | **$\approx 47,600\times$ faster** (hours reduced to $< 0.1\text{ s}$) |

</details>

---

## Problem T2. Step-by-Step Trace of Kahn's Topological Sort and 3-Color DFS Cycle Detection

### Problem Statement
A data-engineering ETL pipeline consists of $6$ jobs $V = \{0, 1, 2, 3, 4, 5\}$ with directed prerequisite edges $(u \to v)$ indicating job $u$ must complete before job $v$ begins:
$$E_1 = \{(0 \to 2),\; (0 \to 3),\; (1 \to 3),\; (1 \to 4),\; (2 \to 5),\; (3 \to 2),\; (3 \to 5),\; (4 \to 5)\}$$

1. **Part A (Graph $G_1 = (V, E_1)$):** Compute the initial `in_degree` array and provide a complete step-by-step FIFO queue trace of **Kahn's In-Degree Algorithm** (breaking ties in ascending vertex index order during initialization and neighbor iteration) to obtain a valid topological execution schedule.
2. **Part B (Graph $G_2$ formed by adding feedback edge $(5 \to 3)$):**
   - Explain how Kahn's algorithm detects the deadlock on $G_2$.
   - Trace **3-Color DFS (`WHITE=0`, `GRAY=1`, `BLACK=2`)** starting at vertex `0` (iterating neighbors in ascending order) to pinpoint the exact back edge and reconstruct the directed cycle. Explain why edge $(3 \to 2)$ did **not** trigger a false cycle alarm on the original DAG $G_1$.

<details>
<summary><strong>Detailed Solution</strong></summary>

### 1. Part A: Kahn's Algorithm Trace on $G_1$
- **Sorted Adjacency Lists:** `0: [2, 3]`, `1: [3, 4]`, `2: [5]`, `3: [2, 5]`, `4: [5]`, `5: []`.
- **Initial `in_degree` array:**
  $$\deg^-(0) = 0,\quad \deg^-(1) = 0,\quad \deg^-(2) = 2,\quad \deg^-(3) = 2,\quad \deg^-(4) = 1,\quad \deg^-(5) = 3$$

| Step | Dequeued (`popleft`) | Edges Relaxed & In-Degree Decrements | Updated `in_degree` `[0..5]` | FIFO `queue` | `topo_order` Output |
|:---:|:---:|:---|:---:|:---:|:---|
| Init | — | Enqueue all vertices with $\deg^- = 0$ | `[0, 0, 2, 2, 1, 3]` | `[0, 1]` | `[]` |
| **1** | `0` | $0 \to 2$ ($\deg^-(2): 2 \to 1$), $0 \to 3$ ($\deg^-(3): 2 \to 1$) | `[0, 0, 1, 1, 1, 3]` | `[1]` | `[0]` |
| **2** | `1` | $1 \to 3$ ($\deg^-(3): 1 \to 0 \Rightarrow$ push `3`), $1 \to 4$ ($\deg^-(4): 1 \to 0 \Rightarrow$ push `4`) | `[0, 0, 1, 0, 0, 3]` | `[3, 4]` | `[0, 1]` |
| **3** | `3` | $3 \to 2$ ($\deg^-(2): 1 \to 0 \Rightarrow$ push `2`), $3 \to 5$ ($\deg^-(5): 3 \to 2$) | `[0, 0, 0, 0, 0, 2]` | `[4, 2]` | `[0, 1, 3]` |
| **4** | `4` | $4 \to 5$ ($\deg^-(5): 2 \to 1$) | `[0, 0, 0, 0, 0, 1]` | `[2]` | `[0, 1, 3, 4]` |
| **5** | `2` | $2 \to 5$ ($\deg^-(5): 1 \to 0 \Rightarrow$ push `5`) | `[0, 0, 0, 0, 0, 0]` | `[5]` | `[0, 1, 3, 4, 2]` |
| **6** | `5` | No outgoing edges | `[0, 0, 0, 0, 0, 0]` | `[]` | `[0, 1, 3, 4, 2, 5]` |

- Exactly $6 = |V|$ vertices were dequeued $\implies G_1$ is a valid **DAG** with topological order **`[0, 1, 3, 4, 2, 5]`**.

### 2. Part B: Analysis of $G_2 = G_1 \cup \{(5 \to 3)\}$
- **Kahn's Deadlock Detection on $G_2$:** Adding $(5 \to 3)$ raises $\deg^-(3)$ to $3$, giving initial `in_degree = [0, 0, 2, 3, 1, 3]`.
  - Kahn's queue processes `0`, `1`, and `4`, producing `topo_order = [0, 1, 4]`.
  - At this point the queue becomes **empty**, while residual in-degrees are `[0, 0, 1, 1, 0, 2]`: vertices `{2, 3, 5}` mutually block one another ($\deg^- > 0$). Since `len(topo_order) = 3 < 6`, Kahn's algorithm confirms **$G_2$ contains a cycle**.
- **3-Color DFS Trace on $G_2$ starting at `0`:**
  1. Call `dfs(0)`: set `color[0] = GRAY`. Active recursion stack: `[0]`.
  2. Inspect `0 -> 2` (`color[2] == WHITE`) $\implies$ call `dfs(2)`: set `color[2] = GRAY`. Stack: `[0, 2]`.
  3. Inspect `2 -> 5` (`color[5] == WHITE`) $\implies$ call `dfs(5)`: set `color[5] = GRAY`. Stack: `[0, 2, 5]`.
  4. Inspect `5 -> 3` (`color[3] == WHITE`) $\implies$ call `dfs(3)`: set `color[3] = GRAY`. Stack: `[0, 2, 5, 3]`.
  5. From `3`, inspect first neighbor `3 -> 2`: observe **`color[2] == GRAY`**! Vertex `2` is currently an active ancestor on the recursion stack `[0, 2, 5, 3]`.
  - **Conclusion:** Edge `(3 -> 2)` is a **Back Edge**, exposing the directed cycle **`2 -> 5 -> 3 -> 2`**.
  - *(Contrast with $G_1$ without $5 \to 3$: branch `0 -> 2 -> 5` finishes completely and marks both `5` and `2` **`BLACK`** before `0` explores `0 -> 3 -> 2`. When `3` inspects `2` in state `BLACK`, 3-color DFS correctly classifies `(3 -> 2)` as a harmless **Cross Edge** in a DAG rather than a cycle!)*

</details>

---

## Problem T3. Tracing Kruskal's (Union-Find) and Prim's (Min-Heap) Minimum Spanning Tree Algorithms

### Problem Statement
An e-commerce logistics operator must lease private fiber-optic links connecting $6$ regional fulfillment centers $V = \{A, B, C, D, E, F\}$. Lease costs (in million USD) across $9$ candidate bidirectional corridors are:
$$(A, B, 4),\; (A, C, 2),\; (B, C, 1),\; (B, D, 5),\; (C, D, 8),\; (C, E, 10),\; (D, E, 2),\; (D, F, 6),\; (E, F, 3)$$

1. Trace **Kruskal's Algorithm** step by step: sort all edges, show the Disjoint Set Union (Union-Find) partition after each step, and explicitly indicate which edges are accepted or rejected (and why).
2. Trace **Prim's Algorithm** starting from vertex $A$, recording the Min-Heap extractions, lazy-deletion skips, and growing MST vertex set at each step.
3. Verify that both algorithms yield the identical MST weight and justify this agreement via the **Cut Property**.

<details>
<summary><strong>Detailed Solution</strong></summary>

### 1. Step-by-Step Kruskal's Algorithm Trace
Sort the $9$ edges in non-decreasing weight order:
$(B, C, 1),\; (A, C, 2),\; (D, E, 2),\; (E, F, 3),\; (A, B, 4),\; (B, D, 5),\; (D, F, 6),\; (C, D, 8),\; (C, E, 10)$.  
Initial DSU partition: $\{A\}, \{B\}, \{C\}, \{D\}, \{E\}, \{F\}$.

| Step | Candidate Edge | Weight | `find(u)` vs. `find(v)` Check | Decision | DSU Connected Components After Step |
|:---:|:---:|:---:|:---|:---:|:---|
| **1** | $(B, C)$ | $1$ | `find(B) != find(C)` | ✅ **Accept** | $\{B, C\}, \{A\}, \{D\}, \{E\}, \{F\}$ |
| **2** | $(A, C)$ | $2$ | `find(A) != find(C)` | ✅ **Accept** | $\{A, B, C\}, \{D\}, \{E\}, \{F\}$ |
| **3** | $(D, E)$ | $2$ | `find(D) != find(E)` | ✅ **Accept** | $\{A, B, C\}, \{D, E\}, \{F\}$ |
| **4** | $(E, F)$ | $3$ | `find(E) != find(F)` | ✅ **Accept** | $\{A, B, C\}, \{D, E, F\}$ |
| **5** | $(A, B)$ | $4$ | `find(A) == find(B)` (both in $\{A, B, C\}$) | ❌ **Reject** (closes cycle $A\text{–}C\text{–}B$) | $\{A, B, C\}, \{D, E, F\}$ |
| **6** | $(B, D)$ | $5$ | `find(B) != find(D)` | ✅ **Accept** ($\|V\|-1 = 5$ edges $\implies$ Stop!) | $\{A, B, C, D, E, F\}$ |

- **Kruskal MST Edges:** $\{(B, C, 1),\; (A, C, 2),\; (D, E, 2),\; (E, F, 3),\; (B, D, 5)\}$.
- **Total MST Cost:** $1 + 2 + 2 + 3 + 5 = \mathbf{13}$ (million USD).

### 2. Step-by-Step Prim's Algorithm Trace (Starting at $A$)

| Step | Popped Min-Heap Tuple `(w, from, to)` | Action | Settled MST Set `visited` | Newly Pushed Frontier Edges |
|:---:|:---:|:---|:---:|:---|
| Init | `(0, -, A)` | Seed MST with source $A$ | $\{A\}$ | `(2, A, C), (4, A, B)` |
| **1** | `(2, A, C)` | Add edge $(A, C, 2)$ | $\{A, C\}$ | `(1, C, B), (8, C, D), (10, C, E)` |
| **2** | `(1, C, B)` | Add edge $(C, B, 1)$ | $\{A, C, B\}$ | `(5, B, D)` |
| *(Lazy skip)* | `(4, A, B)` | $B \in \text{visited} \implies$ **Discard** stale entry | $\{A, C, B\}$ | — |
| **3** | `(5, B, D)` | Add edge $(B, D, 5)$ | $\{A, C, B, D\}$ | `(2, D, E), (6, D, F)` |
| **4** | `(2, D, E)` | Add edge $(D, E, 2)$ | $\{A, C, B, D, E\}$ | `(3, E, F)` |
| **5** | `(3, E, F)` | Add edge $(E, F, 3)$ (All $6$ vertices settled $\implies$ Stop!) | $\{A, C, B, D, E, F\}$ | — |

- **Total MST Cost (Prim):** $2 + 1 + 5 + 2 + 3 = \mathbf{13}$ (million USD).

### 3. Justification via the Cut Property
Whether Kruskal's merges disjoint trees globally or Prim's grows a single tree from $A$ across the frontier cut $(S, V \setminus S)$, every accepted edge is the **minimum-weight light edge** crossing a cut respected by the edges chosen so far. By the *Cut Property Theorem*, every such edge is safe, guaranteeing that both greedy strategies converge to the exact optimal MST weight of **$13$**.

</details>

---

## Problem T4. Step-by-Step Trace of Dijkstra's Algorithm & Constructing a 3-Node Negative-Weight Counterexample

### Problem Statement
1. **Part A (Dijkstra Trace):** Consider a directed non-negative weighted graph on $5$ vertices $V = \{A, B, C, D, E\}$ with $8$ directed edges:
   $$A \to B\;(10),\quad A \to C\;(3),\quad C \to B\;(4),\quad C \to D\;(8),\quad C \to E\;(2),\quad B \to D\;(2),\quad E \to D\;(5),\quad D \to E\;(1)$$
   Trace **Dijkstra's Algorithm** step by step from source $A$, showing the extracted vertex at each iteration, the updated distance table `dist[A..E]`, and the `parent` pointers to reconstruct the shortest path from $A$ to $D$.
2. **Part B (3-Node Negative-Edge Counterexample):** Construct a minimal **Directed Acyclic Graph (DAG)** on $3$ vertices $\{S, U, T\}$ with $3$ directed edges (including a single negative-weight edge and **zero negative cycles**) on which standard settled-set Dijkstra outputs an **incorrect** shortest-path distance from $S$ to $T$, whereas **Bellman-Ford** computes the **exact** shortest path.

<details>
<summary><strong>Detailed Solution</strong></summary>

### 1. Part A: Dijkstra Execution Trace from Source $A$

| Step | Settled `(u, dist[u])` | Edge Relaxations Performed from `u` | `dist[A]` | `dist[B]` | `dist[C]` | `dist[D]` | `dist[E]` | `parent[B, C, D, E]` |
|:---:|:---:|:---|:---:|:---:|:---:|:---:|:---:|:---|
| Init | — | — | `0` | `∞` | `∞` | `∞` | `∞` | `[-, -, -, -]` |
| **1** | `(A, 0)` | $A \to B: 10 < \infty$; $A \to C: 3 < \infty$ | **`0`** | `10` | `3` | `∞` | `∞` | `[A, A, -, -]` |
| **2** | `(C, 3)` | $C \to B: 3+4=7 < 10$; $C \to D: 3+8=11$; $C \to E: 3+2=5$ | `0` | `7` | **`3`** | `11` | `5` | `[C, A, C, C]` |
| **3** | `(E, 5)` | $E \to D: 5+5=10 < 11$ | `0` | `7` | `3` | `10` | **`5`** | `[C, A, E, C]` |
| **4** | `(B, 7)` | $B \to D: 7+2=9 < 10$ *(stale `(10, B)` in heap ignored later)* | `0` | **`7`** | `3` | `9` | `5` | `[C, A, B, C]` |
| **5** | `(D, 9)` | $D \to E: 9+1=10 \not< 5$ (no update) | `0` | `7` | `3` | **`9`** | `5` | `[C, A, B, C]` |

- **Final Shortest Distances from $A$:** `dist = {A: 0, C: 3, E: 5, B: 7, D: 9}`.
- **Shortest Path from $A$ to $D$** (backtracking `parent[D]=B`, `parent[B]=C`, `parent[C]=A`): **`A -> C -> B -> D`** with total cost **`9`**.

### 2. Part B: 3-Node DAG Counterexample Where Dijkstra Fails
Define the 3-vertex DAG $V = \{S, U, T\}$ with directed edges:
$$S \to U \text{ (weight } +5\text{)}, \qquad S \to T \text{ (weight } +2\text{)}, \qquad U \to T \text{ (weight } -4\text{)}$$
- Because $G$ is a **DAG**, it contains no cycles whatsoever (and thus no negative-weight cycles). The true shortest path from $S$ to $T$ is $S \to U \to T$ with weight $5 + (-4) = \mathbf{1} < 2$.
- **Standard Settled-Set Dijkstra Trace:**
  1. Initialize `dist = {S: 0, U: ∞, T: ∞}`. Pop `(0, S)`, settle $S$. Relax `dist[T] = 2`, `dist[U] = 5`. Heap: `[(2, T), (5, U)]`.
  2. Pop minimum entry **`(2, T)`** (since $2 < 5$)! Permanently mark **$T$ as settled** with `dist[T] = 2` ($T$ has no outgoing edges).
  3. Pop `(5, U)`, settle $U$. Although edge $U \to T$ offers $5 + (-4) = 1 < 2$, standard Dijkstra **never re-opens already-settled vertex $T$** (and single-target Dijkstra terminates immediately upon popping $T$ in Step 2!). Output: `dist[T] = 2` (**INCORRECT!**).
- **Bellman-Ford Trace ($|V| - 1 = 2$ relaxation passes):**
  - **Pass 1:** Relax $(S, U, 5) \implies d[U]=5$; relax $(S, T, 2) \implies d[T]=2$; relax $(U, T, -4) \implies d[T] = \min(2, 5 - 4) = \mathbf{1}$.
  - **Pass 2 & Pass 3 (Negative-Cycle Check):** Zero further changes $\implies$ confirms no negative cycle exists and outputs the exact optimal distance `dist[T] = 1` via $S \to U \to T$.

</details>

---

## Problem T5. Modeling Foreign-Exchange (FX) Currency Arbitrage via Negative-Weight Cycle Detection

### Problem Statement
In a spot Foreign-Exchange (FX) market over $4$ currencies $V = \{\text{USD}, \text{EUR}, \text{GBP}, \text{JPY}\}$, direct conversion quotes $R_{u \to v}$ (units of currency $v$ received per $1$ unit of currency $u$) at a given instant are:
- $\text{USD} \to \text{EUR}: 0.92$
- $\text{EUR} \to \text{GBP}: 0.86$
- $\text{GBP} \to \text{USD}: 1.28$
- $\text{USD} \to \text{JPY}: 150.0$
- $\text{JPY} \to \text{GBP}: 0.0052$

1. Mathematically prove that a closed currency loop $c_0 \to c_1 \to \dots \to c_k = c_0$ yields risk-free arbitrage profit ($\prod_{i=0}^{k-1} R_{c_i \to c_{i+1}} > 1$) **if and only if** it forms a **negative-weight cycle** under transformed edge weights $w(u \to v) = -\ln(R_{u \to v})$.
2. Compute the transformed weights $w(u \to v) = -\ln(R_{u \to v})$ (rounded to $6$ decimal places) for all $5$ quotes. Evaluate candidate cycles $(\text{USD} \to \text{EUR} \to \text{GBP} \to \text{USD})$ and $(\text{USD} \to \text{JPY} \to \text{GBP} \to \text{USD})$ under Bellman-Ford to identify the arbitrage cycle and calculate the exact net profit in USD on a $\$1,000,000\text{ USD}$ notional principal.

<details>
<summary><strong>Detailed Solution</strong></summary>

### 1. Mathematical Derivation of the $-\ln(R_{u \to v})$ Reduction
Consider any closed directed cycle $C = \langle c_0, c_1, \dots, c_k \rangle$ with $c_k = c_0$ and positive exchange rates $R_{c_i \to c_{i+1}} > 0$. Starting with $1$ unit of currency $c_0$, sequential execution compounds multiplicatively, so risk-free arbitrage occurs if and only if:
$$\prod_{i=0}^{k-1} R_{c_i \to c_{i+1}} > 1$$
Because the natural logarithm $\ln(x)$ is strictly monotonically increasing on $(0, +\infty)$ and $\ln(1) = 0$:
$$\ln\!\left(\prod_{i=0}^{k-1} R_{c_i \to c_{i+1}}\right) > \ln(1) \iff \sum_{i=0}^{k-1} \ln(R_{c_i \to c_{i+1}}) > 0$$
Multiplying both sides by $-1$ reverses the inequality:
$$\sum_{i=0}^{k-1} \bigl(-\ln(R_{c_i \to c_{i+1}})\bigr) < 0$$
Defining additive edge weights $w(u \to v) = -\ln(R_{u \to v})$ reduces multiplicative FX arbitrage detection directly to **negative-weight cycle detection** solvable via **Bellman-Ford** in $O(|V| \cdot |E|)$ time!

### 2. Transformed Edge Weights & Arbitrage Profit Evaluation

| Directed Quote $(u \to v)$ | Exchange Rate $R_{u \to v}$ | Transformed Weight $w(u \to v) = -\ln(R_{u \to v})$ |
|:---:|:---:|:---:|
| $\text{USD} \to \text{EUR}$ | $0.92$ | $-\ln(0.92) \approx +0.083382$ |
| $\text{EUR} \to \text{GBP}$ | $0.86$ | $-\ln(0.86) \approx +0.150823$ |
| $\text{GBP} \to \text{USD}$ | $1.28$ | $-\ln(1.28) \approx -0.246860$ |
| $\text{USD} \to \text{JPY}$ | $150.0$ | $-\ln(150.0) \approx -5.010635$ |
| $\text{JPY} \to \text{GBP}$ | $0.0052$ | $-\ln(0.0052) \approx +5.259097$ |

- **Candidate Cycle 1 ($\text{USD} \to \text{EUR} \to \text{GBP} \to \text{USD}$):**
  - Sum of transformed weights: $W_1 = 0.083382 + 0.150823 + (-0.246860) = \mathbf{-0.012655 < 0}$ $\implies$ **Negative-Weight Cycle Detected!**
  - Multiplicative rate product: $e^{-W_1} = 0.92 \times 0.86 \times 1.28 = \mathbf{1.012736 > 1}$.
  - On the $|V|$-th ($4$-th) pass of Bellman-Ford, edge $\text{GBP} \to \text{USD}$ strictly decreases `dist[USD]`, and backtracking `parent` pointers $|V|$ steps recovers the exact loop $\text{USD} \to \text{EUR} \to \text{GBP} \to \text{USD}$.
- **Candidate Cycle 2 ($\text{USD} \to \text{JPY} \to \text{GBP} \to \text{USD}$):**
  - Sum of weights: $W_2 = -5.010635 + 5.259097 + (-0.246860) = \mathbf{+0.001602 > 0}$ (Rate product $= 150.0 \times 0.0052 \times 1.28 = 0.9984 < 1 \implies -0.16\%$ loss, no arbitrage).
- **Net Arbitrage Profit on $\$1,000,000\text{ USD}$ via Cycle 1:**
  1. $\$1,000,000\text{ USD} \times 0.92 = €920,000\text{ EUR}$
  2. $€920,000\text{ EUR} \times 0.86 = £791,200\text{ GBP}$
  3. $£791,200\text{ GBP} \times 1.28 = \mathbf{\$1,012,736.00\text{ USD}}$  
  $\implies$ Instantaneous risk-free profit per cycle execution: **$\$12,736.00\text{ USD}$** ($+1.2736\%$).

</details>

---

---

# Part 3: Core Graph Structures & Algorithms

This section builds a complete, reusable Python graph algorithms library **from scratch**, spanning Adjacency List representation, unweighted BFS shortest paths, and undirected/3-color directed DFS cycle detection (`C01`), Disjoint Set Union with Kruskal's and Prim's Minimum Spanning Tree (`C02`), and Single-Source Shortest Paths via Dijkstra and Bellman-Ford (`C03`).

---

## Problem C01. Graph Representation, BFS Unweighted Shortest Path & DFS Cycle Detection Suite

- **Difficulty:** 🟢 Easy / 🟡 Medium (Comprehensive)
- **Platform:** GeeksforGeeks Core Graph Track
- **Practice Links:**
  - [GeeksforGeeks – BFS of Graph](https://www.geeksforgeeks.org/problems/bfs-traversal-of-graph/1)
  - [GeeksforGeeks – Detect Cycle in an Undirected Graph](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1)
  - [GeeksforGeeks – Detect Cycle in a Directed Graph](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1)

### Problem Description
Design an object-oriented `GraphSuite` class backed by an **Adjacency List** over $V$ vertices indexed `0` through `V - 1` (supporting both undirected `directed=False` and directed `directed=True` modes) implementing:
1. `add_edge(u, v)`: Insert edge `u -> v` (and `v -> u` when undirected).
2. `bfs_traversal(start)`: Return the level-order BFS visitation sequence from `start` using `collections.deque` in $O(V + E)$ time.
3. `bfs_shortest_path(start, target)`: Reconstruct and return the minimum-hop path from `start` to `target` (or `[]` if unreachable).
4. `has_cycle_undirected()`: Detect whether an undirected graph contains a cycle across all connected components using DFS parent filtering (`v != parent`).
5. `has_cycle_directed()`: Detect whether a directed graph contains a cycle using **3-Color DFS (`WHITE=0`, `GRAY=1`, `BLACK=2`)**, avoiding false positives on diamond DAGs.

<details>
<summary><strong>Solution & Reference Python Implementation</strong></summary>

### Architectural Notes
- **Mark Visited Upon Enqueue:** Setting `visited[v] = True` immediately when pushing `v` into `deque` (rather than upon `popleft()`) guarantees each vertex enters the queue at most once.
- **Shortest-Path Reconstruction:** Recording `parent[v] = u` upon first discovery in BFS captures a shortest-path tree; reversing the chain from `target` back to `start` yields an exact minimum-edge path.
- **Undirected vs. Directed Cycle Logic:** Undirected DFS ignores the trivial edge back to the immediate `parent`, whereas directed DFS checks specifically for a back edge targeting an active **`GRAY`** ancestor on the recursion stack.

```python
from collections import deque
from typing import List


class GraphSuite:
    def __init__(self, num_vertices: int, directed: bool = False):
        self.V = num_vertices
        self.directed = directed
        self.adj: List[List[int]] = [[] for _ in range(num_vertices)]

    def add_edge(self, u: int, v: int) -> None:
        self.adj[u].append(v)
        if not self.directed:
            self.adj[v].append(u)

    def bfs_traversal(self, start: int) -> List[int]:
        """Level-order BFS traversal from start in O(V + E) time."""
        visited = [False] * self.V
        visited[start] = True
        queue = deque([start])
        order: List[int] = []

        while queue:
            u = queue.popleft()
            order.append(u)
            for v in self.adj[u]:
                if not visited[v]:
                    visited[v] = True
                    queue.append(v)
        return order

    def bfs_shortest_path(self, start: int, target: int) -> List[int]:
        """Return minimum-hop unweighted shortest path from start to target."""
        if start == target:
            return [start]

        visited = [False] * self.V
        parent = [-1] * self.V
        visited[start] = True
        queue = deque([start])

        while queue:
            u = queue.popleft()
            for v in self.adj[u]:
                if not visited[v]:
                    visited[v] = True
                    parent[v] = u
                    if v == target:
                        path: List[int] = []
                        curr = target
                        while curr != -1:
                            path.append(curr)
                            curr = parent[curr]
                        return path[::-1]
                    queue.append(v)
        return []

    def has_cycle_undirected(self) -> bool:
        """Detect cycles across all connected components of an undirected graph."""
        if self.directed:
            raise ValueError("Use has_cycle_directed() for directed graphs.")

        visited = [False] * self.V

        def dfs(u: int, parent: int) -> bool:
            visited[u] = True
            for v in self.adj[u]:
                if not visited[v]:
                    if dfs(v, u):
                        return True
                elif v != parent:
                    return True
            return False

        for i in range(self.V):
            if not visited[i]:
                if dfs(i, -1):
                    return True
        return False

    def has_cycle_directed(self) -> bool:
        """Detect directed cycles via 3-Color DFS (WHITE=0, GRAY=1, BLACK=2)."""
        if not self.directed:
            raise ValueError("Use has_cycle_undirected() for undirected graphs.")

        WHITE, GRAY, BLACK = 0, 1, 2
        color = [WHITE] * self.V

        def dfs(u: int) -> bool:
            color[u] = GRAY
            for v in self.adj[u]:
                if color[v] == GRAY:
                    return True  # Back edge to an active ancestor on the call stack
                if color[v] == WHITE and dfs(v):
                    return True
            color[u] = BLACK
            return False

        for i in range(self.V):
            if color[i] == WHITE:
                if dfs(i):
                    return True
        return False
```

- **Time Complexity:** $O(V + E)$ for traversal, unweighted shortest path, and both cycle detectors.
- **Space Complexity:** $O(V + E)$ for the adjacency list; $O(V)$ auxiliary memory for queue/state arrays and recursion stack.

</details>

---

## Problem C02. Disjoint Set Union (Union-Find) & Kruskal's / Prim's Minimum Spanning Tree

- **Difficulty:** 🟡 Medium
- **Platform:** GeeksforGeeks Core Graph Track
- **Practice Links:**
  - [GeeksforGeeks – Disjoint Set (Union-Find)](https://www.geeksforgeeks.org/problems/disjoint-set-union-find/1)
  - [GeeksforGeeks – Minimum Spanning Tree](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1)

### Problem Description
1. Implement `DisjointSetUnion` from scratch supporting `find(x)` with **Path Compression** and `union(x, y)` with **Union by Rank**, returning `True` if two disjoint components were merged and `False` if `x` and `y` already belonged to the same component.
2. Implement `kruskal_mst(n, edges)` accepting vertex count `n` and undirected weighted edge list `(u, v, w)`, returning `(total_weight, mst_edges)` (or `(-1, [])` if the graph is disconnected).
3. Implement `prim_mst(n, adj, start=0)` using `heapq` over weighted adjacency lists `adj[u] = [(v, w), ...]`, returning `(total_weight, mst_edges)`.

<details>
<summary><strong>Solution & Reference Python Implementation</strong></summary>

### Architectural Notes
- **Kruskal + DSU:** Sort edges in ascending weight order in $O(E \log E)$, merge distinct components via `dsu.union(u, v)`, and terminate early as soon as `n - 1` spanning edges have been collected.
- **Prim + Min-Heap:** Store frontier tuples `(weight, u, parent)` in `min_heap`. Whenever an unvisited vertex `u` is popped, accumulate `weight` into `total_weight` and push all outgoing frontier edges `(edge_w, v, u)` leading to unvisited neighbors `v`.

```python
import heapq
from typing import List, Tuple


class DisjointSetUnion:
    def __init__(self, n: int):
        self.parent = list(range(n))
        self.rank = [0] * n
        self.components = n

    def find(self, x: int) -> int:
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # Path compression
        return self.parent[x]

    def union(self, x: int, y: int) -> bool:
        root_x = self.find(x)
        root_y = self.find(y)
        if root_x == root_y:
            return False

        # Union by rank
        if self.rank[root_x] < self.rank[root_y]:
            self.parent[root_x] = root_y
        elif self.rank[root_x] > self.rank[root_y]:
            self.parent[root_y] = root_x
        else:
            self.parent[root_y] = root_x
            self.rank[root_x] += 1

        self.components -= 1
        return True


def kruskal_mst(
    n: int, edges: List[Tuple[int, int, int]]
) -> Tuple[int, List[Tuple[int, int, int]]]:
    """Compute MST via Kruskal's algorithm. Returns (-1, []) if disconnected."""
    if n <= 1:
        return 0, []

    sorted_edges = sorted(edges, key=lambda e: e[2])
    dsu = DisjointSetUnion(n)
    total_weight = 0
    mst_edges: List[Tuple[int, int, int]] = []

    for u, v, w in sorted_edges:
        if dsu.union(u, v):
            total_weight += w
            mst_edges.append((u, v, w))
            if len(mst_edges) == n - 1:
                break

    if len(mst_edges) != n - 1:
        return -1, []
    return total_weight, mst_edges


def prim_mst(
    n: int, adj: List[List[Tuple[int, int]]], start: int = 0
) -> Tuple[int, List[Tuple[int, int, int]]]:
    """Compute MST via Prim's Min-Heap algorithm."""
    if n == 0:
        return 0, []

    visited = [False] * n
    min_heap: List[Tuple[int, int, int]] = [(0, start, -1)]  # (weight, u, parent)
    total_weight = 0
    mst_edges: List[Tuple[int, int, int]] = []
    visited_count = 0

    while min_heap and visited_count < n:
        w, u, parent = heapq.heappop(min_heap)
        if visited[u]:
            continue
        visited[u] = True
        visited_count += 1
        total_weight += w
        if parent != -1:
            mst_edges.append((parent, u, w))

        for v, edge_w in adj[u]:
            if not visited[v]:
                heapq.heappush(min_heap, (edge_w, v, u))

    if visited_count != n:
        return -1, []
    return total_weight, mst_edges
```

- **Time Complexity:**
  - `DisjointSetUnion`: $O(\alpha(V))$ amortized per `find` / `union`.
  - `kruskal_mst`: $O(E \log E) = O(E \log V)$.
  - `prim_mst` (binary heap): $O((V + E) \log V)$.
- **Auxiliary Space:** $O(V)$ for DSU; $O(E)$ worst-case heap size for lazy-deletion Prim's.

</details>

---

## Problem C03. Single-Source Shortest Paths: Dijkstra (`heapq`) & Bellman-Ford with Negative-Cycle Detection

- **Difficulty:** 🟡 Medium
- **Platform:** GeeksforGeeks Core Graph Track
- **Practice Links:**
  - [GeeksforGeeks – Implementing Dijkstra Algorithm](https://www.geeksforgeeks.org/problems/implementing-dijkstra-set-1-adjacency-matrix/1)
  - [GeeksforGeeks – Distance from the Source (Bellman-Ford Algorithm)](https://www.geeksforgeeks.org/problems/distance-from-the-source-bellman-ford-algorithm/1)

### Problem Description
1. Implement `dijkstra_sssp(n, adj, src)` for graphs with **non-negative** edge weights ($w(u, v) \ge 0$) using `heapq` with lazy deletion (`if d > dist[u]: continue`), returning shortest distances `dist` and predecessor pointers `parent`, paired with `reconstruct_path(parent, target)`.
2. Implement `bellman_ford_sssp(n, edges, src)` for general directed weighted graphs (allowing negative edge weights):
   - Perform up to $n - 1$ edge-relaxation passes with an early-convergence `updated` flag.
   - Execute an $n$-th verification pass to detect any **reachable negative-weight cycle**, returning `(dist, parent, has_negative_cycle)`.

<details>
<summary><strong>Solution & Reference Python Implementation</strong></summary>

### Technical Mechanics
- **Dijkstra vs. Prim Heap Key:** Unlike Prim's (which pushes single-edge weights `edge_w`), Dijkstra pushes the **cumulative distance from the source** `dist[u] + w` onto `min_heap`.
- **Bellman-Ford Reachability Guard & Early Stop:** Guarding relaxations with `dist[u] != float('inf')` prevents unreachable negative edges from corrupting distances, while breaking as soon as `not updated` yields rapid convergence on most practical graphs.

```python
import heapq
from typing import List, Optional, Tuple


def dijkstra_sssp(
    n: int, adj: List[List[Tuple[int, float]]], src: int
) -> Tuple[List[float], List[int]]:
    """Dijkstra's SSSP algorithm with heapq lazy deletion for non-negative weights."""
    dist = [float("inf")] * n
    parent = [-1] * n
    dist[src] = 0.0
    min_heap: List[Tuple[float, int]] = [(0.0, src)]

    while min_heap:
        d, u = heapq.heappop(min_heap)
        if d > dist[u]:
            continue  # Lazy deletion of superseded distance record

        for v, w in adj[u]:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                parent[v] = u
                heapq.heappush(min_heap, (dist[v], v))

    return dist, parent


def reconstruct_path(parent: List[int], target: int) -> List[int]:
    """Reconstruct shortest path from source to target using parent pointers."""
    path: List[int] = []
    curr = target
    while curr != -1:
        path.append(curr)
        curr = parent[curr]
    return path[::-1]


def bellman_ford_sssp(
    n: int, edges: List[Tuple[int, int, float]], src: int
) -> Tuple[Optional[List[float]], List[int], bool]:
    """
    Bellman-Ford SSSP supporting negative edge weights and negative-cycle detection.
    Returns (dist, parent, has_negative_cycle). When a negative cycle is reachable, dist is None.
    """
    dist = [float("inf")] * n
    parent = [-1] * n
    dist[src] = 0.0

    # Up to n - 1 full relaxation passes
    for _ in range(n - 1):
        updated = False
        for u, v, w in edges:
            if dist[u] != float("inf") and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                parent[v] = u
                updated = True
        if not updated:
            break  # Early convergence

    # n-th pass: check for reachable negative-weight cycle
    for u, v, w in edges:
        if dist[u] != float("inf") and dist[u] + w < dist[v]:
            return None, parent, True

    return dist, parent, False
```

- **Time Complexity:**
  - `dijkstra_sssp`: $O((V + E) \log V)$.
  - `bellman_ford_sssp`: $O(V \cdot E)$ worst-case; $O(k \cdot E)$ when converging early in $k$ passes.
- **Auxiliary Space:** $O(V + E)$ for Dijkstra; $O(V)$ for Bellman-Ford over an existing edge list.

</details>

---

# Part 4: Coding Practice – Easy / Foundational Level

## Problem 01. Find if Path Exists in Graph

- **Difficulty:** 🟢 Easy
- **Problem ID:** LeetCode 1971 | GfG: Find whether path exist
- **Practice Links:** [LeetCode #1971](https://leetcode.com/problems/find-if-path-exists-in-graph/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/find-whether-path-exist5238/1)

### Problem Description
Given a bidirectional undirected graph with `n` vertices labeled `0` through `n - 1` and a 2D array `edges` where `edges[i] = [u_i, v_i]` denotes an undirected edge between `u_i` and `v_i`, determine whether there exists a valid path from vertex `source` to vertex `destination`.

**Example:**
```text
Input:  n = 6, edges = [[0,1],[0,2],[3,5],[5,4],[4,3]], source = 0, destination = 5
Output: False
Explanation: Vertex 0 belongs to component {0, 1, 2}, whereas vertex 5 belongs to {3, 4, 5}.
```

<details>
<summary><strong>Solution & Python Implementation (BFS & Union-Find)</strong></summary>

### Algorithm Analysis
- **Approach 1 (Early-Exit BFS on Adjacency List):** Construct the adjacency list in $O(V + E)$ and launch a FIFO BFS queue from `source`, returning `True` immediately upon discovering `destination`.
- **Approach 2 (Disjoint Set Union):** Avoid allocating an $O(E)$ adjacency list altogether by merging edge endpoints on the fly and testing `find(source) == find(destination)`.

```python
from collections import deque
from typing import List


def validPath(n: int, edges: List[List[int]], source: int, destination: int) -> bool:
    """Approach 1: Early-exit BFS in O(V + E) time."""
    if source == destination:
        return True

    adj: List[List[int]] = [[] for _ in range(n)]
    for u, v in edges:
        adj[u].append(v)
        adj[v].append(u)

    visited = [False] * n
    visited[source] = True
    queue = deque([source])

    while queue:
        u = queue.popleft()
        for v in adj[u]:
            if v == destination:
                return True
            if not visited[v]:
                visited[v] = True
                queue.append(v)
    return False


def validPathDSU(n: int, edges: List[List[int]], source: int, destination: int) -> bool:
    """Approach 2: Union-Find requiring only O(V) auxiliary space."""
    parent = list(range(n))
    rank = [0] * n

    def find(x: int) -> int:
        while parent[x] != x:
            parent[x] = parent[parent[x]]  # Path halving
            x = parent[x]
        return x

    for u, v in edges:
        ru, rv = find(u), find(v)
        if ru != rv:
            if rank[ru] < rank[rv]:
                parent[ru] = rv
            elif rank[ru] > rank[rv]:
                parent[rv] = ru
            else:
                parent[rv] = ru
                rank[ru] += 1

    return find(source) == find(destination)
```

- **Time Complexity:** BFS runs in $O(V + E)$; Union-Find runs in $O((V + E)\,\alpha(V))$.
- **Auxiliary Space:** BFS uses $O(V + E)$ for the adjacency list; Union-Find uses strictly $O(V)$.

</details>

---

## Problem 02. Find the Town Judge

- **Difficulty:** 🟢 Easy
- **Problem ID:** LeetCode 997 | GfG: The Celebrity Problem
- **Practice Links:** [LeetCode #997](https://leetcode.com/problems/find-the-town-judge/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/the-celebrity-problem/1)

### Problem Description
In a town of `n` people labeled from `1` to `n`, there is a rumor that one person is secretly the town judge. If the town judge exists, then:
1. The town judge **trusts nobody**.
2. **Everybody** (except for the town judge) trusts the town judge.

Given an array of directed pairs `trust[i] = [a_i, b_i]` representing that person `a_i` trusts person `b_i`, return the label of the town judge if they exist and can be uniquely identified, or `-1` otherwise.

**Example:**
```text
Input:  n = 3, trust = [[1,3],[2,3]]
Output: 3

Input:  n = 3, trust = [[1,3],[2,3],[3,1]]
Output: -1  (Person 3 trusts person 1, violating Condition 1)
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
Model each trust relation `[a, b]` as a directed edge $a \to b$:
- Condition 1 $\iff$ Judge has out-degree zero: $\deg^+(v) = 0$.
- Condition 2 $\iff$ Judge has in-degree $n - 1$: $\deg^-(v) = n - 1$ (since no duplicate edges exist).
- Combine both into a single 1D net-degree balance array `net_trust[v] = in_degree[v] - out_degree[v]`: because $\deg^-(v) \le n - 1$ and $\deg^+(v) \ge 0$, the equality $\deg^-(v) - \deg^+(v) = n - 1$ holds **if and only if** $\deg^-(v) = n - 1$ and $\deg^+(v) = 0$.

```python
from typing import List


def findJudge(n: int, trust: List[List[int]]) -> int:
    # Necessary condition: at least n - 1 directed edges must exist
    if len(trust) < n - 1:
        return -1

    net_trust = [0] * (n + 1)
    for a, b in trust:
        net_trust[a] -= 1  # Outgoing trust disqualifies judge candidacy
        net_trust[b] += 1  # Incoming trust increments endorsement count

    for person in range(1, n + 1):
        if net_trust[person] == n - 1:
            return person

    return -1
```

- **Time Complexity:** $O(V + E)$ where $V = n$ and $E = |\text{trust}|$.
- **Auxiliary Space:** $O(V)$ for the `net_trust` array.

</details>

---

## Problem 03. Flood Fill

- **Difficulty:** 🟢 Easy
- **Problem ID:** LeetCode 733 | GfG: Flood fill Algorithm
- **Practice Links:** [LeetCode #733](https://leetcode.com/problems/flood-fill/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/flood-fill-algorithm1856/1)

### Problem Description
An image is represented by an `m x n` integer grid `image`, where `image[i][j]` denotes the pixel value at row `i`, column `j`. Given a starting pixel `(sr, sc)` and a target `color`, perform a **Flood Fill**: recolor `(sr, sc)` and all 4-directionally connected pixels sharing the **exact same original color** as `image[sr][sc]` to `color`.

**Example:**
```text
Input:  image = [[1,1,1],[1,1,0],[1,0,1]], sr = 1, sc = 1, color = 2
Output: [[2,2,2],[2,2,0],[2,0,1]]
Explanation: Bottom-right pixel (2, 2) has value 1 but is only diagonally adjacent, so it is not recolored.
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
- Treat the 2D grid as an **implicit undirected graph**: each cell `(r, c)` is a vertex connected to at most $4$ orthogonal neighbors `(r ± 1, c)` and `(r, c ± 1)`.
- **Critical Infinite-Loop Guard:** If `orig_color == color`, return `image` immediately! Without this early return (when relying on in-place recoloring instead of a separate `visited` matrix), adjacent pixels would repeatedly enqueue one another forever.

```python
from collections import deque
from typing import List


def floodFill(
    image: List[List[int]], sr: int, sc: int, color: int
) -> List[List[int]]:
    orig_color = image[sr][sc]
    if orig_color == color:
        return image  # Essential guard preventing infinite traversal!

    rows, cols = len(image), len(image[0])
    queue = deque([(sr, sc)])
    image[sr][sc] = color
    directions = [(-1, 0), (1, 0), (0, -1), (0, 1)]

    while queue:
        r, c = queue.popleft()
        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and image[nr][nc] == orig_color:
                image[nr][nc] = color  # In-place recoloring acts as visited marker
                queue.append((nr, nc))

    return image
```

- **Time Complexity:** $O(m \cdot n)$ — each pixel is visited at most once.
- **Auxiliary Space:** $O(\min(m, n))$ to $O(m \cdot n)$ for the BFS queue (zero extra `visited` matrix).

</details>

---

## Problem 04. Number of Islands

- **Difficulty:** 🟢 / 🟡 Foundational (Canonical Grid Connected Components Problem)
- **Problem ID:** LeetCode 200 | GfG: Find the number of islands
- **Practice Links:** [LeetCode #200](https://leetcode.com/problems/number-of-islands/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/find-the-number-of-islands/1)

### Problem Description
Given an `m x n` 2D binary grid `grid` of `'1'`s (land) and `'0'`s (water), return the number of **islands**. An island is formed by connecting adjacent land cells horizontally or vertically (4-directionally) and is surrounded by water.

**Example:**
```text
Input:
grid = [
  ["1","1","0","0","0"],
  ["1","1","0","0","0"],
  ["0","0","1","0","0"],
  ["0","0","0","1","1"]
]
Output: 3
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
- Counting islands is equivalent to counting **connected components** over the subgraph induced by `'1'` cells.
- Scan every cell `(r, c)`: upon encountering an unvisited `'1'`, increment `islands += 1` and run an **iterative BFS** (avoiding Python's default `1000`-frame recursion limit on large $300 \times 300 = 90,000$-cell grids!) to sink all land cells in that connected island to `'0'`.

```python
from collections import deque
from typing import List


def numIslands(grid: List[List[str]]) -> int:
    if not grid or not grid[0]:
        return 0

    rows, cols = len(grid), len(grid[0])
    islands = 0
    directions = [(-1, 0), (1, 0), (0, -1), (0, 1)]

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == "1":
                islands += 1
                grid[r][c] = "0"  # Mark visited immediately upon discovery
                queue = deque([(r, c)])

                while queue:
                    cr, cc = queue.popleft()
                    for dr, dc in directions:
                        nr, nc = cr + dr, cc + dc
                        if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == "1":
                            grid[nr][nc] = "0"
                            queue.append((nr, nc))

    return islands
```

- **Time Complexity:** $O(m \cdot n)$ — every grid cell is scanned once and enqueued at most once.
- **Auxiliary Space:** $O(\min(m, n))$ — maximum BFS wavefront perimeter on a rectangular grid! *(If mutating `grid` is prohibited, maintain an $O(m \cdot n)$ boolean `visited` array).*

</details>

---

## Problem 05. Clone Graph

- **Difficulty:** 🟢 / 🟡 Foundational
- **Problem ID:** LeetCode 133 | GfG: Clone Graph
- **Practice Links:** [LeetCode #133](https://leetcode.com/problems/clone-graph/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/clone-graph/1)

### Problem Description
Given a reference to a `node` in a connected undirected graph where each vertex stores an integer `val` and a list of `neighbors: List[Node]`, return a completely independent **deep copy (clone)** of the graph (no `Node` instance in the cloned graph may alias any `Node` instance in the original graph).

**Example:**
```text
Input:  adjList = [[2,4],[1,3],[2,4],[1,3]] (4-cycle 1 - 2 - 3 - 4 - 1)
Output: Deep-copied graph exhibiting identical adjacency structure [[2,4],[1,3],[2,4],[1,3]]
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
- Unlike trees, general graphs contain **cycles**: naively instantiating `Node(curr.val)` recursively without memoization loops infinitely across any edge $1 \leftrightarrow 2$.
- Maintain a hash map `old_to_clone: Dict[Node, Node]` serving two purposes simultaneously:
  1. `visited` set: $O(1)$ check testing whether original vertex `nb` has already been cloned.
  2. Reference registry: retrieves `old_to_clone[nb]` to wire cyclic and shared neighbor edges accurately onto `old_to_clone[curr].neighbors`.

```python
from collections import deque
from typing import Dict, List, Optional


class Node:
    def __init__(self, val: int = 0, neighbors: Optional[List["Node"]] = None):
        self.val = val
        self.neighbors = neighbors if neighbors is not None else []


def cloneGraph(node: Optional["Node"]) -> Optional["Node"]:
    if node is None:
        return None

    # 1-to-1 bijection from original Node instances to cloned Node instances
    old_to_clone: Dict[Node, Node] = {node: Node(node.val)}
    queue = deque([node])

    while queue:
        curr = queue.popleft()
        for nb in curr.neighbors:
            if nb not in old_to_clone:
                old_to_clone[nb] = Node(nb.val)
                queue.append(nb)
            # Wire curr's clone to nb's corresponding clone
            old_to_clone[curr].neighbors.append(old_to_clone[nb])

    return old_to_clone[node]
```

- **Time Complexity:** $O(V + E)$ — every vertex and edge is processed once.
- **Auxiliary Space:** $O(V)$ for the `old_to_clone` dictionary and BFS queue (excluding output graph storage).

</details>

---

## Problem 06. Number of Provinces (Connected Components)

- **Difficulty:** 🟢 / 🟡 Foundational
- **Problem ID:** LeetCode 547 | GfG: Number of Provinces
- **Practice Links:** [LeetCode #547](https://leetcode.com/problems/number-of-provinces/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/number-of-provinces/1)

### Problem Description
There are `n` cities. Some are connected directly, while others are connected transitively. A **province** is a maximal group of directly or indirectly connected cities with no connections outside the group. Given an `n x n` symmetric adjacency matrix `isConnected` where `isConnected[i][j] = 1` if cities `i` and `j` share a direct road and `0` otherwise, return the total number of provinces.

**Example:**
```text
Input:  isConnected = [[1,1,0],[1,1,0],[0,0,1]]
Output: 2  (Province 1 = {0, 1}, Province 2 = {2})
```

<details>
<summary><strong>Solution & Python Implementation</strong></summary>

### Algorithm Analysis
- Because the input is already supplied as an $n \times n$ **Adjacency Matrix**, converting it into an adjacency list offers no asymptotic benefit.
- Iterate `city` from `0` to `n - 1`: whenever `!visited[city]`, increment `provinces += 1` and run an explicit-stack iterative DFS scanning row `u` (`for v in range(n)`) to mark every city reachable within that connected component.

```python
from typing import List


def findCircleNum(isConnected: List[List[int]]) -> int:
    n = len(isConnected)
    visited = [False] * n
    provinces = 0

    for city in range(n):
        if not visited[city]:
            provinces += 1
            visited[city] = True
            stack = [city]

            while stack:
                u = stack.pop()
                for v in range(n):
                    if isConnected[u][v] == 1 and not visited[v]:
                        visited[v] = True
                        stack.append(v)

    return provinces
```

- **Time Complexity:** $O(n^2)$ — optimal since inspecting an $n \times n$ adjacency matrix requires reading $\Omega(n^2)$ entries.
- **Auxiliary Space:** $O(n)$ for `visited` and the explicit DFS `stack`.

</details>

---

---

# Part 5: Coding Practice – Medium Level

## Problem 07. Course Schedule & Course Schedule II

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 207 & LeetCode 210 | GfG: Prerequisite Tasks
- **Practice Links:** [LeetCode #207](https://leetcode.com/problems/course-schedule/) \| [LeetCode #210](https://leetcode.com/problems/course-schedule-ii/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/prerequisite-tasks/1)

### Problem Description
You must take `numCourses` courses labeled `0` to `numCourses - 1`. Array `prerequisites` consists of pairs `[a, b]` indicating you must complete prerequisite `b` before enrolling in course `a` (directed edge $b \to a$).
1. **Course Schedule (#207):** Return `True` if you can finish all courses, or `False` otherwise.
2. **Course Schedule II (#210):** Return a valid linear ordering of all `numCourses` courses to finish them all; if impossible due to a cyclic dependency, return an empty list `[]`.

**Example:**
```text
Input:  numCourses = 4, prerequisites = [[1,0],[2,0],[3,1],[3,2]]
Output (#207): True
Output (#210): [0, 1, 2, 3] (or [0, 2, 1, 3])
```

<details>
<summary><strong>Solution & Python Implementation (Kahn's In-Degree Algorithm)</strong></summary>

### Algorithm Analysis
- **Kahn's BFS In-Degree Algorithm** cleanly solves both #207 and #210 without recursion depth hazards:
  1. Each pair `[course, prereq]` creates directed edge `prereq -> course` and increments `in_degree[course] += 1`.
  2. Enqueue every course having zero prerequisites (`in_degree[u] == 0`).
  3. Repeatedly pop `u`, append `u` to `topo_order`, and decrement `in_degree[v]` for all dependent courses `v`; enqueue `v` as soon as `in_degree[v] == 0`.
  4. All courses can be completed **if and only if** `len(topo_order) == numCourses` (otherwise, a directed dependency cycle deadlocked the remaining courses).

```python
from collections import deque
from typing import List


def findOrder(numCourses: int, prerequisites: List[List[int]]) -> List[int]:
    """LeetCode #210: Return valid topological order or [] if a cycle exists."""
    adj: List[List[int]] = [[] for _ in range(numCourses)]
    in_degree = [0] * numCourses

    for course, prereq in prerequisites:
        adj[prereq].append(course)
        in_degree[course] += 1

    queue = deque([u for u in range(numCourses) if in_degree[u] == 0])
    topo_order: List[int] = []

    while queue:
        u = queue.popleft()
        topo_order.append(u)
        for v in adj[u]:
            in_degree[v] -= 1
            if in_degree[v] == 0:
                queue.append(v)

    return topo_order if len(topo_order) == numCourses else []


def canFinish(numCourses: int, prerequisites: List[List[int]]) -> bool:
    """LeetCode #207: Verify whether the prerequisite digraph is a valid DAG."""
    return len(findOrder(numCourses, prerequisites)) == numCourses
```

- **Time Complexity:** $O(V + E)$ where $V = \text{numCourses}$ and $E = |\text{prerequisites}|$.
- **Auxiliary Space:** $O(V + E)$ for the adjacency list and in-degree table.

</details>

---

## Problem 08. Is Graph Bipartite?

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 785 | GfG: Bipartite Graph
- **Practice Links:** [LeetCode #785](https://leetcode.com/problems/is-graph-bipartite/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/bipartite-graph/1)

### Problem Description
Given an undirected graph of `n` nodes represented as an adjacency list `graph` (where `graph[u]` lists all neighbors of `u`, and the graph **may be disconnected**), return `True` if and only if the graph is **bipartite** — that is, its vertices can be partitioned into two independent sets $A$ and $B$ such that every edge connects a node in $A$ to one in $B$.

**Example:**
```text
Input:  graph = [[1,2,3],[0,2],[0,1,3],[0,2]]
Output: False (contains odd triangle cycle 0 - 1 - 2 - 0)

Input:  graph = [[1,3],[0,2],[1,3],[0,2]]
Output: True  (Partition A = {0, 2}, Partition B = {1, 3})
```

<details>
<summary><strong>Solution & Python Implementation (2-Coloring BFS)</strong></summary>

### Algorithm Analysis
- Maintain `color = [-1] * n` (`-1` = uncolored; partitions encoded as `0` and `1`).
- **Disconnected Components Guard:** Loop `for start in range(n)` and seed a fresh 2-coloring BFS from every uncolored vertex `color[start] == -1`.
- For each neighbor `v` of `u`:
  - If `color[v] == -1`, assign the opposite color `1 - color[u]` and enqueue `v`.
  - If `color[v] == color[u]`, an odd-length cycle exists $\implies$ return `False` immediately.

```python
from collections import deque
from typing import List


def isBipartite(graph: List[List[int]]) -> bool:
    n = len(graph)
    color = [-1] * n  # -1: uncolored, 0: set A, 1: set B

    for start in range(n):
        if color[start] != -1:
            continue

        color[start] = 0
        queue = deque([start])

        while queue:
            u = queue.popleft()
            for v in graph[u]:
                if color[v] == -1:
                    color[v] = 1 - color[u]
                    queue.append(v)
                elif color[v] == color[u]:
                    return False  # Same-color conflict implies an odd-length cycle

    return True
```

- **Time Complexity:** $O(V + E)$.
- **Auxiliary Space:** $O(V)$ for the `color` array and BFS queue.

</details>

---

## Problem 09. Rotting Oranges (Multi-Source BFS)

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 994 | GfG: Rotten Oranges
- **Practice Links:** [LeetCode #994](https://leetcode.com/problems/rotting-oranges/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/rotten-oranges2536/1)

### Problem Description
You are given an `m x n` `grid` where each cell has one of three values: `0` (empty cell), `1` (fresh orange), or `2` (rotten orange). Every minute, **any** fresh orange 4-directionally adjacent to a rotten orange becomes rotten simultaneously. Return the minimum number of minutes that must elapse until no fresh orange remains; if impossible, return `-1`.

**Example:**
```text
Input:  grid = [[2,1,1],[1,1,0],[0,1,1]]
Output: 4
```

<details>
<summary><strong>Solution & Python Implementation (Multi-Source BFS)</strong></summary>

### Algorithm Analysis
- Launching separate BFS traversals from each initially rotten orange would wastefully take $O((m \cdot n)^2)$ time.
- Instead, model a **Virtual Super-Source** connected at $t = 0$ to all initially rotten cells: **enqueue every initial rotten orange `(r, c)` into the same FIFO `deque` prior to starting the BFS loop**!
- Advance time in discrete 1-minute waves by processing `len(queue)` cells per level and decrementing `fresh` whenever a neighboring fresh orange rots.

```python
from collections import deque
from typing import List


def orangesRotting(grid: List[List[int]]) -> int:
    rows, cols = len(grid), len(grid[0])
    queue = deque()
    fresh = 0

    # Step 1: Seed multi-source queue with all t = 0 rotten oranges & count fresh ones
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == 2:
                queue.append((r, c))
            elif grid[r][c] == 1:
                fresh += 1

    if fresh == 0:
        return 0

    minutes = 0
    directions = [(-1, 0), (1, 0), (0, -1), (0, 1)]

    # Step 2: Expand multi-source wavefront minute by minute
    while queue and fresh > 0:
        minutes += 1
        for _ in range(len(queue)):
            r, c = queue.popleft()
            for dr, dc in directions:
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 1:
                    grid[nr][nc] = 2
                    fresh -= 1
                    queue.append((nr, nc))

    return minutes if fresh == 0 else -1
```

- **Time Complexity:** $O(m \cdot n)$ — each cell enters the queue at most once.
- **Auxiliary Space:** $O(m \cdot n)$ worst-case queue capacity.

</details>

---

## Problem 10. Redundant Connection

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 684 | GfG: Redundant Connection
- **Practice Links:** [LeetCode #684](https://leetcode.com/problems/redundant-connection/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/redundant-connection/1)

### Problem Description
A graph started as an undirected tree with `n` vertices labeled `1` to `n` ($n - 1$ edges), and **one additional undirected edge** was added connecting two distinct vertices, creating a single cycle. Given the `n` edges in `edges`, return an edge that can be removed so that the resulting graph is a tree of `n` vertices. If multiple answers exist, return the **edge that occurs last** in `edges`.

**Example:**
```text
Input:  edges = [[1,2],[2,3],[3,4],[1,4],[1,5]]
Output: [1,4]
Explanation: Edges [1,2], [2,3], [3,4] already connect 1 and 4; [1,4] is the final edge closing the cycle.
```

<details>
<summary><strong>Solution & Python Implementation (Union-Find)</strong></summary>

### Algorithm Analysis
- Running a fresh DFS reachability check per edge costs $O(n^2)$.
- Using **Disjoint Set Union (Union-Find)**, stream through `edges` in input order:
  - Whenever `find(u) != find(v)`, `u` and `v` lie in separate subtrees, so merge them without forming a cycle.
  - Because the graph has $n$ vertices and $n$ edges (containing a unique cycle), the **very first edge** for which `find(u) == find(v)` is guaranteed to be the **final cycle-closing edge** in `edges`!

```python
from typing import List


def findRedundantConnection(edges: List[List[int]]) -> List[int]:
    n = len(edges)
    parent = list(range(n + 1))
    rank = [0] * (n + 1)

    def find(x: int) -> int:
        while parent[x] != x:
            parent[x] = parent[parent[x]]
            x = parent[x]
        return x

    for u, v in edges:
        ru, rv = find(u), find(v)
        if ru == rv:
            return [u, v]  # Endpoints already connected -> this edge closes the unique cycle!

        if rank[ru] < rank[rv]:
            parent[ru] = rv
        elif rank[ru] > rank[rv]:
            parent[rv] = ru
        else:
            parent[rv] = ru
            rank[ru] += 1

    return []
```

- **Time Complexity:** $O(n \cdot \alpha(n)) \approx O(n)$ near-linear time.
- **Auxiliary Space:** $O(n)$ for `parent` and `rank`.

</details>

---

## Problem 11. Min Cost to Connect All Points

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 1584 | GfG: Minimum Spanning Tree
- **Practice Links:** [LeetCode #1584](https://leetcode.com/problems/min-cost-to-connect-all-points/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1)

### Problem Description
Given an array `points` representing integer coordinates of `n` points on a 2D plane (`points[i] = [x_i, y_i]`), the cost of connecting points `i` and `j` equals their **Manhattan distance**:
$$d(i, j) = |x_i - x_j| + |y_i - y_j|$$
Return the minimum total cost required to make all `n` points connected (i.e., the Minimum Spanning Tree weight).

**Example:**
```text
Input:  points = [[0,0],[2,2],[3,10],[5,2],[7,0]]
Output: 20
```

<details>
<summary><strong>Solution & Python Implementation (Optimal $O(n^2)$ Dense Prim's MST)</strong></summary>

### Algorithm Analysis & Dense-Graph Optimization
- Any pair of points can be connected, forming a **Complete Dense Graph** $K_n$ with $|E| = \frac{n(n - 1)}{2} = \Theta(n^2)$ implicit edges.
- Materializing all $\Theta(n^2)$ edges for Kruskal's or pushing $\Theta(n^2)$ entries into a Binary Heap in Prim's incurs $O(n^2 \log n)$ time and $O(n^2)$ memory (~500,000 edge tuples for $n = 1000$).
- Instead, **unheaped array-based Prim's algorithm** maintains a single 1D array `min_dist[v]` storing the cheapest Manhattan edge connecting each outside vertex `v` to the current MST. Across $n$ rounds, selecting the minimum `min_dist[u]` takes $O(n)$ and relaxing distances to remaining outside points takes $O(n)$, achieving optimal **$O(n^2)$ time** and strictly **$O(n)$ auxiliary memory**!

```python
from typing import List


def minCostConnectPoints(points: List[List[int]]) -> int:
    n = len(points)
    if n <= 1:
        return 0

    in_mst = [False] * n
    min_dist = [float("inf")] * n
    min_dist[0] = 0
    total_cost = 0

    for _ in range(n):
        # Step 1: Select non-MST vertex u with minimum connection cost in O(n)
        u = -1
        for i in range(n):
            if not in_mst[i] and (u == -1 or min_dist[i] < min_dist[u]):
                u = i

        in_mst[u] = True
        total_cost += min_dist[u]

        # Step 2: Relax Manhattan distances from u to all remaining non-MST vertices
        ux, uy = points[u]
        for v in range(n):
            if not in_mst[v]:
                manhattan = abs(ux - points[v][0]) + abs(uy - points[v][1])
                if manhattan < min_dist[v]:
                    min_dist[v] = manhattan

    return int(total_cost)
```

- **Time Complexity:** $O(n^2)$ — strictly faster than $O(n^2 \log n)$ Kruskal's / binary-heap Prim's on complete graphs $K_n$.
- **Auxiliary Space:** $O(n)$ — zero $\Theta(n^2)$ edge list allocation!

</details>

---

## Problem 12. Network Delay Time & Cheapest Flights Within K Stops

- **Difficulty:** 🟡 Medium
- **Problem ID:** LeetCode 743 & LeetCode 787 | GfG: Cheapest Flights Within K Stops
- **Practice Links:** [LeetCode #743](https://leetcode.com/problems/network-delay-time/) \| [LeetCode #787](https://leetcode.com/problems/cheapest-flights-within-k-stops/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/cheapest-flights-within-k-stops/1)

### Problem Description
This paired exercise contrasts unconstrained non-negative SSSP against hop-constrained SSSP:
1. **Network Delay Time (#743):** Given a network of `n` nodes (`1..n`) and directed weighted edges `times[i] = (u_i, v_i, w_i)` with non-negative propagation delays `w_i`, send a signal from node `k` and return the minimum time for **all `n` nodes** to receive the signal (or `-1` if any node is unreachable).
2. **Cheapest Flights Within K Stops (#787):** Given `n` cities (`0..n-1`) and flights `flights[i] = [from_i, to_i, price_i]`, return the cheapest total price from `src` to `dst` with **at most `k` intermediate stops** (i.e., **at most `k + 1` flight edges**), or `-1` if no such route exists.

**Example (#787):**
```text
Input:  n = 3, flights = [[0,1,100],[1,2,100],[0,2,500]], src = 0, dst = 2, k = 1
Output: 200 (0 -> 1 -> 2 uses 1 intermediate stop at city 1)
When k = 0 (non-stop direct flight only): Output is 500!
```

<details>
<summary><strong>Solution & Python Implementation (Dijkstra vs. $(K + 1)$-Round Bellman-Ford)</strong></summary>

### Algorithm Analysis
- **#743 (Unconstrained hop count, $w \ge 0$):** Run standard **Dijkstra's Algorithm** from `k`. The broadcast completion time equals $\max_{1 \le v \le n} \text{dist}[v]$ (or `-1` if $\infty$).
- **#787 (At most `k` stops $\iff$ at most `k + 1` edges):** Naive 1D `dist[u]` Dijkstra fails because it greedily settles an intermediate airport via a cheap multi-stop route, pruning away a slightly pricier fewer-stop route needed to reach `dst` within `k` stops! Conversely, **Modified Bellman-Ford running exactly `k + 1` rounds** over a **frozen snapshot `next_dist = dist[:]`** maintains the exact invariant that after round $r$ ($1 \le r \le k + 1$), `dist[v]` equals the minimum cost to reach `v` using **at most $r$ flight edges** (reading from frozen `dist` prevents chaining multiple flights within the same round).

```python
import heapq
from typing import List, Tuple


def networkDelayTime(times: List[List[int]], n: int, k: int) -> int:
    """LeetCode #743: Dijkstra with heapq lazy deletion in O((V + E) log V)."""
    adj: List[List[Tuple[int, int]]] = [[] for _ in range(n + 1)]
    for u, v, w in times:
        adj[u].append((v, w))

    dist = [float("inf")] * (n + 1)
    dist[k] = 0
    min_heap = [(0, k)]

    while min_heap:
        d, u = heapq.heappop(min_heap)
        if d > dist[u]:
            continue
        for v, w in adj[u]:
            if d + w < dist[v]:
                dist[v] = d + w
                heapq.heappush(min_heap, (dist[v], v))

    max_delay = max(dist[1:])
    return int(max_delay) if max_delay != float("inf") else -1


def findCheapestPrice(
    n: int, flights: List[List[int]], src: int, dst: int, k: int
) -> int:
    """LeetCode #787: (k + 1)-Round Bellman-Ford with level snapshot in O(k * E)."""
    dist = [float("inf")] * n
    dist[src] = 0

    # At most k intermediate stops <=> at most k + 1 flight edges
    for _ in range(k + 1):
        next_dist = dist[:]  # Snapshot prevents chaining > 1 edge within a single round!
        updated = False
        for u, v, price in flights:
            if dist[u] != float("inf") and dist[u] + price < next_dist[v]:
                next_dist[v] = dist[u] + price
                updated = True
        dist = next_dist
        if not updated:
            break

    return int(dist[dst]) if dist[dst] != float("inf") else -1
```

- **Time Complexity:**
  - `networkDelayTime` (Dijkstra): $O((V + E) \log V)$.
  - `findCheapestPrice` (Modified Bellman-Ford): $O((k + 1) \cdot E)$.
- **Auxiliary Space:** $O(V + E)$ for Dijkstra; strictly $O(V)$ for $(k + 1)$-round Bellman-Ford.

</details>

---

> © 2026 Dr. Minh Duc Vu – Faculty of Data Science and Artificial Intelligence, National Economics University (NEU).
