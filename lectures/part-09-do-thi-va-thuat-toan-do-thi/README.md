# 🕸️ Part 09: Đồ thị và các Thuật toán Đồ thị Cốt lõi (Graphs & Core Graph Algorithms)

> **Học phần:** Cấu trúc dữ liệu và Giải thuật với Python (DSAI1002)  
> **Giảng viên:** TS. Vũ Đức Minh (`minhvd@neu.edu.vn`)  
> **Đơn vị:** Khoa Khoa học Dữ liệu & Trí tuệ Nhân tạo – Trường Đại học Kinh tế Quốc dân (NEU)

---

## 📚 Danh mục Tài liệu & Học liệu (Learning Resources)

Thư mục này cung cấp toàn bộ tài liệu học tập, bài giảng lý thuyết chuyên sâu và hệ thống bài tập thực hành song ngữ Việt – Anh cho **Part 09**:

### 1. Bài giảng & Bài đọc Lý thuyết (Lecture Notes & Readings)
- 📖 **[part09-graphs-algorithms-vn.md](part09-graphs-algorithms-vn.md)** *(Bản Tiếng Việt – Đồ thị và các Thuật toán Đồ thị Cốt lõi)*:
  - Mô hình toán học $G = (V, E)$, mạng lưới thực tế trong Tài chính & Thương mại điện tử, Bổ đề Bắt tay (*Handshaking Lemma*), cây, đồ thị hai phía (*Bipartite*), đồ thị thưa/dày và DAG.
  - Biểu diễn đồ thị trong bộ nhớ: Ma trận kề (*Adjacency Matrix*), Danh sách kề (*Adjacency List*), Danh sách cạnh (*Edge List*) và cài đặt lớp OOP `Graph` chuẩn mực bằng Python.
  - Các thuật toán duyệt đồ thị $O(|V| + |E|)$: **BFS** (`collections.deque`, đường đi ngắn nhất không trọng số, thành phần liên thông, kiểm tra hai phía) và **DFS** (đệ quy & khử đệ quy, nhãn thời gian `disc`/`fin`, phát hiện chu trình vô hướng vs. có hướng 3 màu `WHITE/GRAY/BLACK`).
  - Đồ thị có hướng không chu trình (**DAG**) và **Sắp xếp Tô-pô (*Topological Sorting*)**: Thuật toán bậc vào của Kahn & Đảo ngược hậu thứ tự DFS.
  - **Cây khung nhỏ nhất (*Minimum Spanning Trees – MST*)**: Tính chất Lát cắt (*Cut Property*), cấu trúc **Disjoint Set Union (Union-Find)** từ đầu ($O(\alpha(|V|))$), thuật toán **Kruskal** và **Prim** (`heapq`).
  - **Đường đi ngắn nhất từ một nguồn (*SSSP*)**: Nguyên lý nới lỏng cạnh (*Edge Relaxation*), **Dijkstra** ($O((|V| + |E|) \log |V|)$ với bảng trace từng bước & phản ví dụ cạnh âm) và **Bellman-Ford** ($O(|V| \cdot |E|)$ & phát hiện chu trình âm).
  - Ứng dụng thực tế: Định tuyến chuỗi cung ứng chi phí tối thiểu (Dijkstra) & Phát hiện kinh doanh chênh lệch tỷ giá ngoại hối (*FX Arbitrage*) bằng $-\ln(\text{rate})$ + Bellman-Ford.
- 📖 **[part09-graphs-algorithms-en.md](part09-graphs-algorithms-en.md)** *(English Version – Graphs & Core Graph Algorithms)*:
  - Comprehensive university-grade English lecture notes covering mathematical graph foundations $G = (V, E)$, memory representations and OOP `Graph` design, BFS & 3-color DFS traversals, DAG topological sorting (Kahn & DFS post-order), Union-Find and MST algorithms (Kruskal & Prim), SSSP algorithms (Dijkstra & Bellman-Ford with negative-weight counterexamples), and quantitative applications in supply-chain routing and FX currency arbitrage detection.

### 3. Bài tập Thực hành & Luyện Code (Practice Problems & Coding Exercises)
- 📖 **[part09-practice-vn.md](part09-practice-vn.md)**: Hệ thống bài tập thực hành toàn diện gồm 12 câu trắc nghiệm cốt lõi (`Quiz 01`–`Quiz 12`), 5 bài toán tự luận phân tích bộ nhớ/mô phỏng vết thuật toán/kinh doanh chênh lệch tỷ giá FX (`T1`–`T5`) và 15 bài toán lập trình chuẩn LeetCode & GeeksforGeeks (3 bộ cài đặt cốt lõi `C01`–`C03` về Biểu diễn đồ thị, BFS/DFS, Union-Find, Kruskal/Prim, Dijkstra/Bellman-Ford + 6 bài Easy/Foundational `01`–`06` + 6 bài Medium `07`–`12`) kèm lời giải chi tiết và mã nguồn Python tối ưu.
- 📖 **[part09-practice-en.md](part09-practice-en.md)**: English version containing 12 conceptual quizzes (`Quiz 01`–`Quiz 12`), 5 theoretical/analytical trace & FX arbitrage problems (`T1`–`T5`), and 15 curated LeetCode & GeeksforGeeks coding exercises (3 core graph suites `C01`–`C03` covering Adjacency List, BFS/DFS, Union-Find, Kruskal/Prim, Dijkstra/Bellman-Ford + 6 Easy/Foundational `01`–`06` + 6 Medium `07`–`12`) with optimal Python solutions.

---

## 🧠 Nội dung Trọng tâm (Key Topics Covered)

```text
Part 09: Graphs & Core Graph Algorithms
├── 1. Mathematical Foundations of Graphs G = (V, E)
│   ├── Real-world financial, e-commerce, logistics & dependency networks
│   ├── Undirected vs Directed (Digraph), Weighted vs Unweighted, Simple vs Multigraph
│   ├── Degree, In-degree, Out-degree & Handshaking Lemma (sum deg(v) = 2|E|)
│   └── Paths, Cycles, Connected Components, SCCs, Bipartite Graphs, Trees & DAGs
├── 2. Graph Representations & Complexity Trade-Offs
│   ├── Adjacency Matrix: Theta(|V|^2) space, O(1) edge lookup, Theta(|V|) neighbors
│   ├── Adjacency List: Theta(|V| + |E|) space, Theta(deg(u)) neighbors
│   ├── Edge List: Theta(|E|) space, ideal for Kruskal & Bellman-Ford
│   └── Clean Generic OOP Graph implementation in Python
├── 3. Graph Traversal Algorithms — O(|V| + |E|)
│   ├── Breadth-First Search (BFS): FIFO deque, unweighted shortest paths, 2-coloring
│   └── Depth-First Search (DFS): Recursive/iterative stacks, timestamps & 3-color cycles
├── 4. Directed Acyclic Graphs (DAGs) & Topological Sorting
│   ├── Scheduling prerequisites & why cycles prevent valid linear ordering
│   ├── Kahn's In-Degree Algorithm (BFS + cycle detection)
│   └── DFS Post-Order Reversal
├── 5. Minimum Spanning Trees (MST)
│   ├── Cut Property greedy correctness intuition
│   ├── Disjoint Set Union (Union-Find): Path Compression + Union by Rank O(alpha(|V|))
│   └── Kruskal's Algorithm O(|E| log |E|) vs Prim's Min-Heap Algorithm O(|E| log |V|)
├── 6. Single-Source Shortest Paths (SSSP)
│   ├── Edge Relaxation invariant (MST != Shortest-Path Tree)
│   ├── Dijkstra's Algorithm with heapq lazy deletion & negative-weight counterexample
│   └── Bellman-Ford Algorithm O(|V| * |E|) & V-th pass negative-cycle detection
└── 7. Applied Finance & E-Commerce Case Studies
    ├── Supply-chain multimodal minimum-cost routing (Dijkstra)
    └── Foreign-Exchange (FX) currency arbitrage detection (-ln(rate) + Bellman-Ford)
```

---

> © 2026 TS. Vũ Đức Minh – Khoa Khoa học Dữ liệu & Trí tuệ Nhân tạo, Trường Đại học Kinh tế Quốc dân (NEU).
