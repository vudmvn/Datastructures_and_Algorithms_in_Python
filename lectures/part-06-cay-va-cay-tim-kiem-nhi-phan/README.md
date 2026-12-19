# 🌳 Part 06: Cây, Cây Tìm kiếm Nhị phân & Cây Tự cân bằng AVL (Trees, Binary Search Trees & Self-Balancing AVL Trees)

> **Học phần / Course:** Cấu trúc dữ liệu và Giải thuật với Python – Data Structures and Algorithms in Python (DSAI1002)  
> **Giảng viên / Lecturer:** TS. Vũ Đức Minh / Dr. Minh Duc Vu (`minhvd@neu.edu.vn`)  
> **Đơn vị / Institution:** Khoa Khoa học Dữ liệu & Trí tuệ Nhân tạo – Trường Đại học Kinh tế Quốc dân (NEU)

---

## 📚 Danh mục Tài liệu & Học liệu (Learning Resources)

Thư mục này cung cấp tài liệu học tập và bài giảng lý thuyết song ngữ chuyên sâu cho **Part 06** (*Tuần 10 – Tuần 12 trong đề cương DSAI1002*):

### 1. Bài giảng & Bài đọc Lý thuyết (Lecture Notes & Readings)

- 📖 **[part06-trees-bst-avl-vn.md](part06-trees-bst-avl-vn.md)** *(Bản Tiếng Việt – Cây, Cây Tìm kiếm Nhị phân BST & Cây Tự cân bằng AVL)*:
  - Động lực chuyển dịch từ cấu trúc dữ liệu tuyến tính sang cấu trúc phân cấp phi tuyến tính.
  - Cây tổng quát (*General Trees*), hệ thống thuật ngữ cốt lõi, định nghĩa toán học của độ sâu (*depth*) và chiều cao (*height*), biểu diễn Con trái – Anh em phải (*Left-Child Right-Sibling – LCRS*).
  - Cây nhị phân (*Binary Trees*): phân loại cấu trúc (*Full, Complete, Perfect, Degenerate*), các định lý cận chiều cao $\lfloor \log_2 n \rfloor \le h \le n - 1$, biểu diễn mảng ngầm định so với nút liên kết `TreeNode`.
  - Giải thuật duyệt cây: **Pre-order ($NLR$)**, **In-order ($LNR$)**, **Post-order ($LRN$)** (đệ quy và khử đệ quy bằng `stack` kèm bảng vết từng bước), **Level-order BFS** với `collections.deque`, so sánh bộ nhớ $O(h)$ và $O(w)$.
  - Cây tìm kiếm nhị phân (*Binary Search Tree – BST*): bất biến thứ tự toàn cục, bẫy kiểm tra cục bộ (`is_valid_bst`), cài đặt hoàn chỉnh `BinarySearchTree` (`search`, `insert`, `find_min`, `find_max`, `inorder_successor`, `delete` đủ 3 trường hợp) và phân tích suy biến $O(n)$.
  - Cây tự cân bằng **AVL**: hệ số cân bằng $BF(u) \in \{-1, 0, +1\}$, chứng minh chiều cao $O(\log n)$ qua cận dưới Fibonacci, 4 phép quay tái cân bằng (**LL, RR, LR, RL**) và cài đặt hoàn chỉnh `AVLTree` hỗ trợ `range_search(low, high)` có cắt tỉa nhánh.
  - Ứng dụng Tài chính & Thương mại điện tử: Xây dựng Sổ lệnh Giới hạn (*Financial Limit Order Book*) & Chỉ mục Thanh khoản theo Khoảng giá trên nền cây AVL.
  - Checklist ôn tập và bộ câu hỏi phân tích chuyên sâu cuối bài.

- 📖 **[part06-trees-bst-avl-en.md](part06-trees-bst-avl-en.md)** *(English Version – Trees, Binary Search Trees & Self-Balancing AVL Trees)*:
  - Motivation for hierarchical non-linear data structures beyond arrays and linked lists.
  - General rooted trees, core terminology, rigorous edge-based definitions of depth and height, and Left-Child Right-Sibling (LCRS) isomorphism.
  - Binary tree structural archetypes (*Full/Proper, Complete, Perfect, Degenerate/Skewed*), tight mathematical bounds, and implicit array vs. linked `TreeNode` memory layouts.
  - Recursive and iterative Depth-First Traversals (**Pre-order**, **In-order**, **Post-order**) with execution traces, Breadth-First Level-Order traversal via `collections.deque`, and $O(h)$ vs. $O(w)$ space trade-offs.
  - Binary Search Trees (BST): global ordering invariant, `is_valid_bst` interval validation, complete from-scratch `BinarySearchTree` class covering all three deletion cases, and sorted-input degeneration analysis.
  - Self-Balancing AVL Trees: balance factor invariant, Fibonacci lower-bound height proof, single and double rotations (**LL, RR, LR, RL**), complete `AVLTree` implementation with pruned $O(\log n + k)$ `range_search`, and multi-structure complexity matrix.
  - Practical Quantitative Finance & E-Commerce Case Study: `LimitOrderBook` and Price-Range Liquidity Index in Python.
  - Mastery self-check checklist and analytical complexity review questions.

### 3. Bài tập Thực hành & Luyện Code (Practice Problems & Coding Exercises)

- 📖 **[part06-practice-vn.md](part06-practice-vn.md)**: Hệ thống bài tập thực hành toàn diện gồm 12 câu trắc nghiệm cốt lõi (`Quiz 01`–`Quiz 12`), 5 bài toán tự luận truy vết cấu trúc & chứng minh toán học (`T1`–`T5`), và 15 bài toán lập trình chuẩn LeetCode & GeeksforGeeks (3 bộ cài đặt thao tác cốt lõi `C01`–`C03` cho Duyệt Cây Nhị phân, BST, Cây Tự cân bằng AVL + 6 bài Easy `01`–`06` + 6 bài Medium `07`–`12`) kèm lời giải chi tiết và mã nguồn Python tối ưu.
- 📖 **[part06-practice-en.md](part06-practice-en.md)**: English version containing 12 conceptual quizzes (`Quiz 01`–`Quiz 12`), 5 theoretical/analytical trace and proof problems (`T1`–`T5`), and 15 curated LeetCode & GeeksforGeeks coding exercises (3 core ADT suites `C01`–`C03` implementing Binary Tree Traversals, BST, and Self-Balancing AVL Trees + 6 Easy `01`–`06` + 6 Medium `07`–`12`) with optimal Python solutions.
- 📝 **[part06-trees-bst-avl-vn.md (Mục 8)](part06-trees-bst-avl-vn.md#8-checklist-tổng-kết-và-câu-hỏi-ôn-tập-phân-tích-summary-checklist--analytical-review-questions)**: Checklist tự đánh giá mức độ nắm vững kiến thức và bộ câu hỏi thảo luận phân tích độ phức tạp chuyên sâu.

---

## 🧠 Nội dung Trọng tâm (Key Topics Covered)

```text
Part 06: Trees, Binary Search Trees & Self-Balancing AVL Trees
├── 1. General Trees & Hierarchical Representations
│   ├── Root, parent, child, sibling, leaf, internal node, degree, path, subtree
│   ├── Depth (upward edges to root) vs. Height (longest downward edges to leaf)
│   └── Dynamic child lists vs. Left-Child Right-Sibling (LCRS) binary isomorphism
├── 2. Binary Trees & Mathematical Properties
│   ├── Archetypes: Full (Proper), Complete, Perfect, Degenerate (Skewed)
│   ├── Bounds: nodes at depth d <= 2^d, total nodes n <= 2^(h+1) - 1, floor(log2 n) <= h <= n - 1
│   └── Memory representations: Implicit level-order array vs. linked TreeNode pointers
├── 3. Tree Traversal Paradigms
│   ├── Depth-First Search (DFS): Pre-order (NLR), In-order (LNR), Post-order (LRN)
│   ├── Recursive closures vs. explicit LIFO stack implementations
│   ├── Breadth-First Search (BFS): Level-order traversal via collections.deque
│   └── Complexity contrast: Theta(n) time; O(h) DFS stack space vs. O(w) BFS queue space
├── 4. Binary Search Trees (BST)
│   ├── Global ordering invariant & interval-propagation validation (is_valid_bst)
│   ├── Core operations: search, insert, find_min, find_max, inorder_successor
│   ├── Deletion mechanics: Leaf (Case 1), Single Child (Case 2), Two Children via Successor (Case 3)
│   └── Average O(log n) height vs. worst-case O(n) sorted-input degeneration
├── 5. Self-Balancing AVL Trees
│   ├── Balance Factor BF(u) = height(u.left) - height(u.right) in {-1, 0, +1}
│   ├── Fibonacci minimum-node recurrence N(h) = 1 + N(h-1) + N(h-2) => h < 1.44 log2(n + 2)
│   ├── Single & Double Rotations: Left-Left (LL), Right-Right (RR), Left-Right (LR), Right-Left (RL)
│   └── Pruned ordered range query range_search(low, high) in worst-case O(log n + k)
└── 6. Applied Finance & E-Commerce Indexing
    └── AVL-backed Financial Limit Order Book (Best Bid/Ask, Spread, Price-Band Liquidity Depth)
```

---

> © 2026 TS. Vũ Đức Minh / Dr. Minh Duc Vu – Khoa Khoa học Dữ liệu & Trí tuệ Nhân tạo, Trường Đại học Kinh tế Quốc dân (NEU).
