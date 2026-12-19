# #️⃣ Part 08: Hàm Băm, Bảng Băm và Xử lý Xung đột (Hash Functions, Hash Tables & Collision Resolution)

> **Học phần:** Cấu trúc dữ liệu và Giải thuật với Python (DSAI1002)  
> **Giảng viên:** TS. Vũ Đức Minh (`minhvd@neu.edu.vn`)  
> **Đơn vị:** Khoa Khoa học Dữ liệu & Trí tuệ Nhân tạo – Trường Đại học Kinh tế Quốc dân (NEU)

---

## 📚 Danh mục Tài liệu & Học liệu (Learning Resources)

Thư mục này cung cấp hệ thống bài giảng lý thuyết chuyên sâu song ngữ (Tiếng Việt & Tiếng Anh), cài đặt cấu trúc dữ liệu từ đầu (*from scratch*), bài tập phân tích và hệ thống bài tập thực hành luyện code chuẩn LeetCode & GeeksforGeeks cho **Part 08**:

### 1. Bài giảng & Bài đọc Lý thuyết (Lecture Notes & Readings)
- 📖 **[part08-hash-tables-vn.md](part08-hash-tables-vn.md)** *(Bản Tiếng Việt: Hàm Băm, Bảng Băm và Xử lý Xung đột)*:
  - Đặc tả Kiểu dữ liệu trừu tượng Ánh xạ / Từ điển (*Map / Dictionary ADT*) và so sánh với mảng, cây BST tự cân bằng và bảng địa chỉ trực tiếp (*Direct-Address Table*).
  - Kiến trúc hàm băm hai giai đoạn (*Hash Code Map + Compression Map*), hàm băm đa thức cuốn theo Quy tắc Horner (*Polynomial Rolling Hash & Horner's Rule*), phương pháp Chia lấy dư (*Division Method*) và hàm nén phổ quát MAD (*Multiply-Add-and-Divide*).
  - Hợp đồng bất biến giữa `__hash__` và `__eq__` trong Python, lý do các kiểu khả biến (`list`, `dict`, `set`) không thể băm và cơ chế chống tấn công *Hash-Flooding DoS* (`SipHash`).
  - Định lượng xung đột qua Nguyên lý Chuồng bồ câu (*Pigeonhole Principle*), Nghịch lý Ngày sinh (*Birthday Paradox*) và hệ số tải $\alpha = n / m$.
  - Hai họ chiến lược xử lý xung đột kèm cài đặt hoàn chỉnh từ đầu bằng Python: **Nối kết riêng biệt (`ChainingHashTable`)** và **Địa chỉ mở (`OpenAddressingHashTable`)** hỗ trợ Dò tuyến tính, Dò bậc hai, Băm kép và xóa lười bằng lính canh bia mộ (`_TOMBSTONE`).
  - Phân tích khấu hao $O(1)$ (*Amortized Analysis*) khi băm lại động (*Dynamic Rehashing*) và kiến trúc hai mảng nén (`dk_indices` + `dk_entries`) của kiểu `dict` hiện đại trong CPython 3.6+.
  - Ứng dụng thực tiễn Tài chính số & Thương mại điện tử: Bộ lọc chống thanh toán trùng lặp thời gian thực & Bộ tổng hợp rủi ro gian lận cửa sổ trượt $O(1)$.
- 📖 **[part08-hash-tables-en.md](part08-hash-tables-en.md)** *(English Version: Hash Functions, Hash Tables & Collision Resolution)*:
  - Full academic English lecture notes covering the Map/Dictionary ADT, two-stage hashing pipelines (Horner's Rule polynomial rolling hash, prime Division, and 2-universal MAD compression), Python's `__hash__`/`__eq__` contract, Birthday Paradox collision theory, Separate Chaining ($O(1 + \alpha)$ under SUHA), Open Addressing (Linear Probing, Quadratic Probing $\alpha < 0.5$ theorem, Double Hashing, and `_TOMBSTONE` lazy deletion), amortized $O(1)$ dynamic rehashing, CPython compact `dict` internals, and real-time fintech payment deduplication & fraud velocity aggregation.

### 2. Câu hỏi Tự luận & Phân tích Chuyên sâu (Analytical Review Questions)
- 📝 **[part08-hash-tables-vn.md (Mục 8)](part08-hash-tables-vn.md#8-checklist-ôn-tập--câu-hỏi-tự-luận-phân-tích)** | **[EN (Section 8)](part08-hash-tables-en.md#8-summary-checklist--analytical-review-questions)**: Hệ thống checklist tự đánh giá và 7 bài toán phân tích/mô phỏng vết xung đột, gỡ lỗi hợp đồng `__hash__`, quy hoạch dung lượng theo Nghịch lý Ngày sinh, tính toán bộ nhớ CPython `dict` và thiết kế kiến trúc lai Hash Table + Balanced BST.

### 3. Bài tập Thực hành & Luyện Code (Practice Problems & Coding Exercises)
- 📖 **[part08-practice-vn.md](part08-practice-vn.md)**: Hệ thống bài tập thực hành toàn diện gồm 12 câu trắc nghiệm cốt lõi (`Quiz 01`–`Quiz 12`), 5 bài toán tự luận mô phỏng vết xung đột/bộ nhớ/kiến trúc (`T1`–`T5`) và 15 bài toán lập trình chuẩn LeetCode & GeeksforGeeks (3 bài cài đặt thao tác cốt lõi từ đầu `C01`–`C03`: Separate Chaining HashSet/HashMap, Open Addressing Linear Probing với `_TOMBSTONE`, Polynomial Rolling Hash & Rabin-Karp + 6 bài Easy `01`–`06` + 6 bài Medium `07`–`12` bao gồm LRU Cache $O(1)$) kèm lời giải và mã nguồn Python tối ưu.
- 📖 **[part08-practice-en.md](part08-practice-en.md)**: English version containing 12 conceptual quizzes (`Quiz 01`–`Quiz 12`), 5 theoretical/analytical problems (`T1`–`T5`), and 15 curated LeetCode & GeeksforGeeks coding exercises (3 core from-scratch ADT implementations `C01`–`C03`: Separate Chaining HashSet/HashMap, Open Addressing with `_TOMBSTONE`, Polynomial Rolling Hash & Rabin-Karp + 6 Easy `01`–`06` + 6 Medium `07`–`12` including $O(1)$ LRU Cache) with optimal Python solutions.

---

## 🧠 Nội dung Trọng tâm (Key Topics Covered)

```text
Part 08: Hash Functions, Hash Tables & Collision Resolution
├── 1. Map / Dictionary ADT & Motivation
│   ├── Associative operations: put(k, v), get(k), remove(k), contains(k)
│   ├── Trade-offs of Unsorted Lists O(n), Sorted Arrays O(n) insert, Balanced BSTs O(log n)
│   └── Direct-Address Tables: O(1) worst-case vs O(|U|) memory explosion
├── 2. Hash Functions (Two-Stage Pipeline)
│   ├── Stage 1 (Hash Code): Integer cast, Component sum (anagram flaw), Polynomial Rolling Hash (Horner's Rule)
│   ├── Stage 2 (Compression): Division method (prime m vs common-factor clustering) & MAD universal hashing
│   └── Python's __hash__ / __eq__ invariant, mutability hazard, and SipHash DoS protection
├── 3. Collisions & Load Factor (alpha = n / m)
│   ├── Pigeonhole Principle (|U| >> m)
│   └── Birthday Paradox intuition (50% collision threshold around n ≈ 1.18 * sqrt(m))
├── 4. Collision Resolution I: Separate Chaining
│   ├── Auxiliary bucket chains & O(1 + alpha) expected complexity under SUHA
│   └── Complete from-scratch ChainingHashTable implementation with dynamic prime resizing
├── 5. Collision Resolution II: Open Addressing
│   ├── Linear Probing: Cache locality, primary clustering & _TOMBSTONE lazy deletion mechanics
│   ├── Quadratic Probing: Secondary clustering & prime m / alpha < 0.5 slot guarantee
│   ├── Double Hashing: h2(k) = q - (k mod q) != 0 and gcd(h2(k), m) = 1
│   └── Complete from-scratch OpenAddressingHashTable with tombstone compaction
├── 6. Dynamic Rehashing & CPython dict Internals
│   ├── Load factor thresholds (0.75 chaining vs 0.66 open addressing) & Amortized O(1) proof
│   ├── CPython 3.6+ compact dict: sparse dk_indices + dense insertion-ordered dk_entries
│   └── Comparative matrix: Separate Chaining vs Open Addressing vs AVL / Red-Black Tree
└── 7. Fintech & E-Commerce Engineering Application
    └── Real-time idempotent duplicate payment guard & rolling-window fraud velocity aggregator
```

---

> © 2026 TS. Vũ Đức Minh – Khoa Khoa học Dữ liệu & Trí tuệ Nhân tạo, Trường Đại học Kinh tế Quốc dân (NEU).
