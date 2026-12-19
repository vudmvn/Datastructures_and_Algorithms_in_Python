# ⛰️ Part 07: Hàng đợi Ưu tiên & Cấu trúc Heap (Priority Queues, Binary Heaps & Heap Sort)

> **Học phần:** Cấu trúc dữ liệu và Giải thuật với Python (DSAI1002)  
> **Giảng viên:** TS. Vũ Đức Minh (`minhvd@neu.edu.vn`)  
> **Đơn vị:** Khoa Khoa học Dữ liệu & Trí tuệ Nhân tạo – Trường Đại học Kinh tế Quốc dân (NEU)

---

## 📚 Danh mục Tài liệu & Học liệu (Learning Resources)

Thư mục này cung cấp toàn bộ bài giảng lý thuyết song ngữ Việt – Anh, mã nguồn cài đặt từ đầu (*from scratch*), hướng dẫn thực chiến với thư viện chuẩn `heapq` và bài toán ứng dụng tài chính – thương mại điện tử cho **Part 07**:

### 1. Bài giảng & Bài đọc Lý thuyết (Lecture Notes & Readings)
- 📖 **[part07-priority-queue-heap-vn.md](part07-priority-queue-heap-vn.md)** *(Bản Tiếng Việt: Hàng đợi Ưu tiên, Cây Heap Nhị phân & Thuật toán Heap Sort)*:
  - Đặc tả Kiểu dữ liệu trừu tượng Hàng đợi ưu tiên (*Priority Queue ADT*) và đối sánh các phương pháp cài đặt (*Unsorted List*, *Sorted List*, *Balanced BST*, *Binary Heap*).
  - Cơ sở lý thuyết về **Binary Heap**: Tính chất Cấu trúc (*Complete Binary Tree*) và Tính chất Thứ tự Heap (*Min-Heap* / *Max-Heap*), biểu diễn mảng gọn 0-based không con trỏ và tính cục bộ bộ nhớ đệm (*CPU cache locality*).
  - Minh họa từng bước bằng sơ đồ ASCII cho các thao tác cốt lõi: Vun lên (`_sift_up` / `heappush`), Vun xuống (`_sift_down` / `heappop`) và Hàng đợi ưu tiên có chỉ mục (`IndexedMinPQ` – `decrease_key` / `increase_key`) trong $O(\log n)$.
  - Thuật toán **Floyd's Bottom-Up `heapify`** và chứng minh toán học đầy đủ cho độ phức tạp tuyến tính $\Theta(n)$.
  - Cài đặt OOP đầy đủ cho `MinHeap`, `MaxHeap`, `IndexedMinPQ` từ đầu; cẩm nang sử dụng mô-đun `heapq` của Python, xử lý đồng hạng an toàn, bài toán Streaming Top-$K$ ($O(n \log k)$) và trộn $K$ luồng đã sắp xếp ($O(N \log K)$).
  - Thuật toán sắp xếp tại chỗ hai pha **Heap Sort** ($O(n \log n)$ thời gian xấu nhất, $O(1)$ bộ nhớ phụ) và đối sánh với Merge Sort, Quick Sort.
  - Ứng dụng thực tiễn trong Tài chính & Thương mại điện tử: Hệ thống giám sát Top-$K$ giao dịch rủi ro cao, trung vị trượt hai Heap (*Two-Heap Streaming Median*) và sổ lệnh giới hạn (*Price-Time Priority Limit Order Book*).
  - Checklist chuẩn đầu ra và 7 câu hỏi tự luận phân tích độ phức tạp chuyên sâu.
- 📖 **[part07-priority-queue-heap-en.md](part07-priority-queue-heap-en.md)** *(English Version: Priority Queues, Binary Heaps & Heap Sort)*:
  - Full academic English counterpart covering the Priority Queue ADT, Binary Heap invariants and 0-based array arithmetic, step-by-step `_sift_up` / `_sift_down` ASCII traces, rigorous $O(n)$ proof of Floyd's bottom-up `heapify`, from-scratch OOP implementations (`MinHeap`, `MaxHeap`, `IndexedMinPQ`), Python `heapq` idioms, two-phase in-place Heap Sort, real-time financial/e-commerce analytics engines, and analytical review problems.

### 2. Câu hỏi Tự luận & Phân tích Chuyên sâu (Analytical Review Questions)
- 📝 **[part07-priority-queue-heap-vn.md (Mục 8)](part07-priority-queue-heap-vn.md#8-checklist-ôn-tập--câu-hỏi-tự-luận-phân-tích)** | **[EN (Section 8)](part07-priority-queue-heap-en.md#8-summary-checklist--analytical-review-questions)**: Hệ thống checklist chuẩn đầu ra và 7 câu hỏi tự luận phân tích độ phức tạp chuyên sâu (vị trí cực đại trong Min-Heap, cây $d$-ary Heap, xóa chỉ số bất kỳ, phân vị trượt 95th percentile bằng Hai Heap).

### 3. Bài tập Thực hành & Luyện Code (Practice Problems & Coding Exercises)
- 📖 **[part07-practice-vn.md](part07-practice-vn.md)**: Hệ thống bài tập thực hành toàn diện bằng Tiếng Việt gồm 12 câu trắc nghiệm lý thuyết cốt lõi (`Quiz 01`–`Quiz 12`), 5 bài toán tự luận chứng minh toán học & thiết kế kiến trúc (`T1`–`T5`), và 15 bài toán lập trình chuẩn LeetCode & GeeksforGeeks (3 bài cài đặt ADT cốt lõi `C01`–`C03`: `BinaryMinHeap`/`BinaryMaxHeap`, `heapSort` tại chỗ $O(1)$ bộ nhớ, `IndexedMinPQ` + 6 bài Easy `01`–`06` + 6 bài Medium/Hard `07`–`12`) kèm lời giải chi tiết và mã nguồn Python tối ưu.
- 📖 **[part07-practice-en.md](part07-practice-en.md)**: Full academic English practice set containing 12 conceptual multiple-choice quizzes (`Quiz 01`–`Quiz 12`), 5 theoretical/analytical problems (`T1`–`T5`), and 15 curated LeetCode & GeeksforGeeks coding exercises (3 core ADT implementations `C01`–`C03`: from-scratch `BinaryMinHeap`/`BinaryMaxHeap`, in-place $O(1)$-space `heapSort`, `IndexedMinPQ` + 6 Easy `01`–`06` + 6 Medium/Hard `07`–`12`) with verified optimal Python solutions.

---

## 🧠 Nội dung Trọng tâm (Key Topics Covered)

```text
Part 07: Priority Queues, Binary Heaps & Heap Sort
├── 1. Priority Queue Abstract Data Type (ADT)
│   ├── Limitations of FIFO queues under heterogeneous priorities
│   ├── Core operations: insert, peek, extract_min/max, change_priority
│   └── Complexity trade-offs: Unsorted/Sorted Lists vs Balanced BST vs Binary Heap
├── 2. Binary Heap Fundamentals
│   ├── Structural Property: Complete Binary Tree & height bound h = floor(log2 n)
│   ├── Heap-Order Property: Min-Heap vs Max-Heap (partial order vs BST total order)
│   └── Compact 0-based array representation & CPU cache locality advantages
├── 3. Core Heap Operations & Indexed Priority Queues
│   ├── Insertion & Up-Heap Bubbling (_sift_up) in O(log n)
│   ├── Extremum Extraction & Down-Heap Bubbling (_sift_down) in O(log n)
│   └── Priority updates (decrease_key / increase_key) via IndexedMinPQ & lazy deletion
├── 4. Linear-Time Heap Construction (Floyd's Bottom-Up heapify)
│   ├── Top-down O(n log n) insertions vs Bottom-up internal-node sifting
│   └── Mathematical proof of Theta(n) complexity via convergent series sum(h / 2^h) = 2
├── 5. Python Implementations & Algorithmic Patterns
│   ├── Object-oriented MinHeap, MaxHeap, and IndexedMinPQ from scratch
│   ├── Standard library heapq idioms, tuple tie-breaking, and Max-Heap wrappers
│   └── Streaming Top-K in O(n log k) & K-way sorted stream merging in O(N log K)
├── 6. Heap Sort Algorithm
│   ├── Two-phase in-place sorting with Max-Heap (O(n log n) worst-case, O(1) space)
│   └── Comparative analysis: Heap Sort vs Merge Sort vs Quick Sort (& Introsort)
└── 7. Finance & E-Commerce Streaming Applications
    ├── Real-time Top-K Anomalous Financial Transactions Monitor
    ├── Continuous Two-Heap Streaming Median Tracker (O(log n) update, O(1) query)
    └── Price-Time Priority Limit Order Book & Bid-Ask Spread Engine
```

---

> © 2026 TS. Vũ Đức Minh – Khoa Khoa học Dữ liệu & Trí tuệ Nhân tạo, Trường Đại học Kinh tế Quốc dân (NEU).
