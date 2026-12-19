# 📝 Hệ thống Bài tập Thực hành: Hàng đợi Ưu tiên, Cây Heap Nhị phân & Heap Sort

**Cập nhật lần cuối:** 19 tháng 12 năm 2026

> **Học phần:** Cấu trúc Dữ liệu và Giải thuật với Python (DSAI1002)  
> **Giảng viên:** TS. Vũ Đức Minh (`minhvd@neu.edu.vn`) – Khoa Khoa học Dữ liệu & Trí tuệ Nhân tạo, Trường Đại học Kinh tế Quốc dân (NEU)  
> **Chủ đề:** Part 07 – Hàng đợi Ưu tiên, Cây Heap Nhị phân & Thuật toán Heap Sort (*Priority Queues, Binary Heaps & Heap Sort*)  
> **Tài liệu tham khảo:** Goodrich, Tamassia & Goldwasser (2013), *Data Structures and Algorithms in Python*, Chapter 9; Cormen et al. (CLRS), *Introduction to Algorithms*, Chapter 6.  
> **Cấu trúc bộ tài liệu:**
> - **Phần 1:** Câu hỏi Trắc nghiệm & Lý thuyết Cốt lõi (12 câu Quiz trắc nghiệm có đáp án và giải thích chi tiết)
> - **Phần 2:** Bài tập Tự luận, Chứng minh Toán học & Phân tích Kiến trúc (5 bài toán chuyên sâu `T1`–`T5`)
> - **Phần 3:** Cài đặt Cấu trúc Dữ liệu & Thao tác Cốt lõi (`C01`–`C03`: Min/Max-Heap từ đầu, In-Place Heap Sort, Indexed Priority Queue)
> - **Phần 4:** Bài tập Lập trình Cơ bản – Easy Level (6 bài toán chọn lọc `01`–`06` chuẩn LeetCode & GeeksforGeeks)
> - **Phần 5:** Bài tập Lập trình Trung bình & Nâng cao – Medium/Hard Level (6 bài toán kinh điển `07`–`12` chuẩn LeetCode & GeeksforGeeks)

---

## 📌 Bảng Tổng hợp Bài tập Luyện Code (LeetCode & GeeksforGeeks)

### Nhóm I: Cài đặt Cấu trúc Dữ liệu & Thao tác Cốt lõi (Core ADT Operations)

| STT | Tên bài toán | Cấu trúc | Thao tác trọng tâm | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| C01 | **Design Binary Min-Heap & Max-Heap** (Cài đặt Heap từ đầu) | Binary Heap | `push`, `pop`, `peek`, `delete_at`, `heapify` trong $O(n)$ | — | [GfG Binary Heap Ops](https://www.geeksforgeeks.org/problems/operations-on-binary-min-heap/1) \| [GfG Build Heap](https://www.geeksforgeeks.org/problems/building-heap-from-array/1) |
| C02 | **In-Place Heap Sort Implementation** (Sắp xếp vun đống tại chỗ) | Max-Heap | Pha 1 `heapify` $O(n)$ + Pha 2 trích xuất tại chỗ $O(n \log n)$, bộ nhớ $O(1)$ | [#912](https://leetcode.com/problems/sort-an-array/) | [GfG Heap Sort](https://www.geeksforgeeks.org/problems/heap-sort/1) |
| C03 | **Indexed Priority Queue** (Hàng đợi ưu tiên có chỉ mục) | Indexed Min-PQ | Ánh xạ hai chiều `_heap` $\leftrightarrow$ `_pos`, `update_priority` & `remove(key)` trong $O(\log n)$ | — | [GfG Indexed PQ](https://www.geeksforgeeks.org/indexed-priority-queue-with-implementation/) |

### Nhóm II: Bài tập Lập trình Thuật toán – Mức độ Cơ bản (Easy Level)

| STT | Tên bài toán | Cấp độ | Kỹ thuật trọng tâm | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| 01 | **Kth Largest Element in a Stream** (Phần tử lớn thứ $K$ trên luồng) | 🟢 Easy | Min-Heap giới hạn kích thước $k$ (`heapreplace`) | [#703](https://leetcode.com/problems/kth-largest-element-in-a-stream/) | [GfG Practice](https://www.geeksforgeeks.org/problems/kth-largest-element-in-a-stream2220/1) |
| 02 | **Last Stone Weight** (Trọng lượng viên đá cuối cùng) | 🟢 Easy | Mô phỏng Max-Heap bằng đảo dấu âm (`-w`) | [#1046](https://leetcode.com/problems/last-stone-weight/) | [GfG Practice](https://www.geeksforgeeks.org/problems/last-stone-weight/1) |
| 03 | **Relative Ranks** (Xếp hạng vận động viên) | 🟢 Easy | Max-Heap lưu cặp `(-score, index)` | [#506](https://leetcode.com/problems/relative-ranks/) | [GfG Practice](https://www.geeksforgeeks.org/relative-ranks/) |
| 04 | **Take Gifts From Richest Pile / Minimum Cost of Ropes** | 🟢 Easy | Tham lam trích xuất cực trị & chèn lại (`heapreplace` / Huffman) | [#2558](https://leetcode.com/problems/take-gifts-from-the-richest-pile/) | [GfG Min Cost Ropes](https://www.geeksforgeeks.org/problems/minimum-cost-of-ropes-1587115620/1) |
| 05 | **Check if Array Represents a Binary Max-Heap** (Kiểm tra mảng Heap) | 🟢 Easy | Kiểm tra bất biến nút trong $0 \dots \lfloor n/2 \rfloor - 1$ | — | [GfG Array Heap](https://www.geeksforgeeks.org/problems/does-array-represent-heap4345/1) |
| 06 | **The K Weakest Rows / Delete Greatest Value in Each Row** | 🟢 Easy | Tìm kiếm nhị phân + Bounded Heap `(strength, row)` | [#1337](https://leetcode.com/problems/the-k-weakest-rows-in-a-matrix/) \| [#2500](https://leetcode.com/problems/delete-greatest-value-in-each-row/) | [GfG Practice](https://www.geeksforgeeks.org/find-k-weakest-rows-in-a-matrix/) |

### Nhóm III: Bài tập Lập trình Thuật toán – Mức độ Trung bình & Nâng cao (Medium / Hard Level)

| STT | Tên bài toán | Cấp độ | Kỹ thuật trọng tâm | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| 07 | **Kth Largest Element in an Array** (Phần tử lớn thứ $K$ trong mảng) | 🟡 Medium | Min-Heap kích thước cố định $k$ ($O(n \log k)$ thời gian, $O(k)$ bộ nhớ) | [#215](https://leetcode.com/problems/kth-largest-element-in-an-array/) | [GfG Practice](https://www.geeksforgeeks.org/problems/k-largest-elements4206/1) |
| 08 | **Top K Frequent Elements** ($K$ phần tử xuất hiện nhiều nhất) | 🟡 Medium | Bảng băm đếm tần suất + Min-Heap kích thước $k$ | [#347](https://leetcode.com/problems/top-k-frequent-elements/) | [GfG Practice](https://www.geeksforgeeks.org/problems/top-k-frequent-elements-in-array/1) |
| 09 | **K Closest Points to Origin** ($K$ điểm gần gốc tọa độ nhất) | 🟡 Medium | Max-Heap giới hạn kích thước $k$ trên bình phương khoảng cách Euclid | [#973](https://leetcode.com/problems/k-closest-points-to-origin/) | [GfG Practice](https://www.geeksforgeeks.org/problems/k-closest-points-to-origin--172242/1) |
| 10 | **Task Scheduler** (Bộ lập lịch tác vụ có thời gian hồi) | 🟡 Medium | Max-Heap tần suất + Hàng đợi chờ hồi chiêu (`deque`) | [#621](https://leetcode.com/problems/task-scheduler/) | [GfG Practice](https://www.geeksforgeeks.org/problems/task-scheduler/1) |
| 11 | **Merge K Sorted Lists / Arrays** (Trộn $K$ danh sách đã sắp xếp) | 🔴 Hard | Trộn $K$ đường bằng Min-Heap kèm chỉ số chống đụng độ `(val, idx, node)` | [#23](https://leetcode.com/problems/merge-k-sorted-lists/) | [GfG Merge K Arrays](https://www.geeksforgeeks.org/problems/merge-k-sorted-arrays/1) |
| 12 | **Find Median from Data Stream** (Tìm trung vị luồng dữ liệu) | 🔴 Hard | Kiến trúc Hai Heap đối xứng (Max-Heap nửa dưới + Min-Heap nửa trên) | [#295](https://leetcode.com/problems/find-median-from-data-stream/) | [GfG Stream Median](https://www.geeksforgeeks.org/problems/find-median-in-a-stream-1587115620/1) |

---

# Phần 1: Câu hỏi Trắc nghiệm & Lý thuyết Cốt lõi (Conceptual Quizzes)

### Quiz 01. Hàng đợi Ưu tiên (Priority Queue ADT) so với Hàng đợi FIFO và Cây BST
Phát biểu nào sau đây phân biệt **chính xác nhất** bản chất của Kiểu dữ liệu trừu tượng Hàng đợi ưu tiên (*Priority Queue ADT*) được cài đặt bằng **Binary Heap** so với Hàng đợi chuẩn (*FIFO Queue*) và Cây tìm kiếm nhị phân cân bằng (*Balanced BST*)?

- [ ] A. Hàng đợi ưu tiên luôn trích xuất phần tử vào sớm nhất như FIFO Queue, nhưng lưu trữ trên cây nhị phân thay vì mảng.
- [ ] B. Khác với FIFO Queue phục vụ thuần túy theo thời điểm đến, Priority Queue trích xuất phần tử có khóa ưu tiên cực trị; khi cài đặt bằng Binary Heap, nó nới lỏng thứ tự toàn phần (*total order*) của BST thành thứ tự bộ phận (*partial order*), nhờ đó đạt `peek` $O(1)$, `push`/`pop` $O(\log n)$, khởi tạo hàng loạt $O(n)$ và không tốn bộ nhớ con trỏ.
- [ ] C. Binary Heap duy trì thứ tự toàn phần giữa con trái và con phải nên hỗ trợ tìm kiếm khóa bất kỳ trong $O(\log n)$ giống hệt cây AVL.
- [ ] D. Cài đặt Priority Queue bằng danh sách đã sắp xếp (*Sorted List*) luôn nhanh hơn Binary Heap ở cả hai thao tác chèn và xóa cực trị.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- **FIFO Queue** xử lý nghiêm ngặt theo thứ tự thời gian đến (*First-In, First-Out*), không phân biệt mức độ khẩn cấp. **Priority Queue ADT** gán mỗi phần tử một khóa ưu tiên và luôn trích xuất phần tử có khóa nhỏ nhất (Min-PQ) hoặc lớn nhất (Max-PQ).
- **Balanced BST** (AVL, Red-Black Tree) duy trì thứ tự toàn phần ($\text{left} < \text{node} < \text{right}$), tốn 2–3 con trỏ mỗi nút và xây dựng mất $O(n \log n)$. Ngược lại, **Binary Heap** chỉ yêu cầu cha ưu tiên hơn hai con (*partial order* — không áp đặt thứ tự giữa con trái và con phải), cho phép lưu gọn trên mảng phẳng không con trỏ, tối ưu bộ nhớ đệm CPU và xây dựng trong $O(n)$.
- Phương án C sai vì tìm một phần tử bất kỳ trong Binary Heap mất $O(n)$. Phương án D sai vì chèn vào mảng đã sắp xếp mất $O(n)$ để dịch chuyển phần tử.

</details>

---

### Quiz 02. Hai bất biến nền tảng và chiều cao của Cây Heap Nhị phân
Một Cây Heap Nhị phân (*Binary Heap*) chứa $n \ge 1$ phần tử phải thỏa mãn đồng thời Tính chất Cấu trúc (*Complete Binary Tree*) và Tính chất Thứ tự Heap (*Heap-Order Property*). Chiều cao chính xác $h$ (tính theo số cạnh trên đường đi dài nhất từ gốc tới lá) của cây là bao nhiêu?

- [ ] A. $h = \lceil \log_2(n + 1) \rceil$, và trong trường hợp dữ liệu đầu vào đã sắp xếp giảm dần có thể suy biến thành $h = n - 1$.
- [ ] B. $h = \lfloor \log_2 n \rfloor$ trong **mọi** trường hợp, tuyệt đối không bao giờ suy biến thành $O(n)$.
- [ ] C. $h = \lfloor n / 2 \rfloor$.
- [ ] D. $h = \log_2 n + 1$ chỉ khi $n$ là lũy thừa của $2$.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
Theo bất biến cấu trúc, cây nhị phân hoàn chỉnh (*Complete Binary Tree*) chiều cao $h$ lấp đầy toàn bộ các mức từ $0$ đến $h - 1$ và điền mức đáy $h$ liên tục từ trái sang phải. Do đó tổng số nút $n$ luôn thỏa mãn bất đẳng thức chặt:
$$2^h \le n \le 2^{h+1} - 1 \implies h \le \log_2 n < h + 1 \implies h = \lfloor \log_2 n \rfloor$$
Vì hình dáng của cây nhị phân hoàn chỉnh được quy định duy nhất bởi số lượng nút $n$ (không phụ thuộc vào thứ tự giá trị chèn vào như cây BST thường), Binary Heap **không bao giờ** bị suy biến thành danh sách thẳng $O(n)$.

</details>

---

### Quiz 03. Công thức ánh xạ chỉ số mảng: 0-Based so với 1-Based
Khi biểu diễn một cây nhị phân hoàn chỉnh trên mảng phẳng, việc nhầm lẫn giữa quy ước đánh chỉ số từ `0` (*0-based indexing*, chuẩn của Python `list` và `heapq`) và đánh chỉ số từ `1` (*1-based indexing*, sách giáo khoa CLRS) là lỗi kinh điển. Tổ hợp công thức `(parent(i), left(i), right(i))` nào dưới đây là **hoàn toàn chính xác**?

- [ ] A. **0-based:** `((i - 1) // 2, 2*i + 1, 2*i + 2)` | **1-based:** `(i // 2, 2*i, 2*i + 1)`
- [ ] B. **0-based:** `(i // 2, 2*i + 1, 2*i + 2)` | **1-based:** `((i - 1) // 2, 2*i, 2*i + 1)`
- [ ] C. **0-based:** `((i - 1) // 2, 2*i, 2*i + 1)` | **1-based:** `(i // 2, 2*i + 1, 2*i + 2)`
- [ ] D. **0-based:** `(i // 2, 2*i, 2*i + 1)` cho cả hai quy ước.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: A**

**Giải thích:**
- Với **1-based indexing** (gốc đặt tại chỉ số `1`, ô `0` bỏ trống): con trái là $2i$, con phải là $2i + 1$, nút cha của $i > 1$ là $\lfloor i / 2 \rfloor$ (`i // 2`).
- Với **0-based indexing** (gốc đặt tại chỉ số `0` trong Python): mọi chỉ số đều tịnh tiến giảm đi $1$ đơn vị so với 1-based. Nút ở vị trí 0-based là $i$ tương ứng với vị trí $(i + 1)$ trong 1-based:
  - Con trái: $2(i + 1) - 1 = 2i + 1$.
  - Con phải: $[2(i + 1) + 1] - 1 = 2i + 2$.
  - Nút cha (với $i > 0$): $\lfloor (i + 1) / 2 \rfloor - 1 = \lfloor (i - 1) / 2 \rfloor$ (`(i - 1) // 2`).
- Kiểm tra nhanh tại $i = 2$ (con phải của gốc `0` trong 0-based): `(2 - 1) // 2 = 0` (đúng!), trong khi công thức sai `2 // 2 = 1` sẽ gán nhầm con phải của gốc làm con của nút `1`!

</details>

---

### Quiz 04. Dải chỉ số của các nút lá trong Binary Heap 0-Based
Cho một Binary Heap gồm $n$ phần tử được lưu trữ trong mảng đánh chỉ số từ `0` đến `n - 1`. Dải chỉ số chính xác của tất cả các **nút lá** (*leaf nodes*) và số lượng nút lá là bao nhiêu?

- [ ] A. Từ `n // 2 + 1` đến `n - 1` (gồm $\lfloor n / 2 \rfloor$ nút lá).
- [ ] B. Từ `(n - 1) // 2` đến `n - 1` (gồm $\lceil n / 2 \rceil + 1$ nút lá).
- [ ] C. Từ `n // 2` đến `n - 1` (gồm $n - \lfloor n / 2 \rfloor = \lceil n / 2 \rceil$ nút lá), và nút trong cuối cùng nằm tại chỉ số `(n // 2) - 1`.
- [ ] D. Chỉ các nút ở mức sâu nhất $h = \lfloor \log_2 n \rfloor$ mới là nút lá.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: C**

**Giải thích:**
- Một nút tại chỉ số $i$ là **nút lá** khi và chỉ khi nó không có con trái (do cây hoàn chỉnh điền từ trái sang phải, không có con trái đồng nghĩa chắc chắn không có con phải):
  $$2i + 1 \ge n \iff 2i \ge n - 1 \iff i \ge \frac{n - 1}{2}$$
  Với số nguyên $i$, điều kiện $i \ge (n - 1)/2$ tương đương hoàn toàn với $i \ge \lfloor n / 2 \rfloor$ (`n // 2`) cho cả $n$ chẵn lẫn $n$ lẻ!
- Do đó:
  - Các **nút trong** (*internal nodes*) nằm tại `0 .. (n // 2) - 1` (gồm $\lfloor n / 2 \rfloor$ nút).
  - Các **nút lá** (*leaves*) nằm tại `n // 2 .. n - 1` (gồm $n - \lfloor n / 2 \rfloor = \lceil n / 2 \rceil$ nút — chiếm ít nhất một nửa toàn bộ mảng!).
- Lưu ý: Phương án D là bẫy tư duy phổ biến — khi mức đáy chưa đầy hết, các nút ở cuối mức $h - 1$ không có con cũng là nút lá!

</details>

---

### Quiz 05. Vị trí của phần tử LỚN NHẤT trong một Min-Heap
Cho một **Min-Heap** hợp lệ chứa $n$ phần tử đôi một phân biệt ($n \ge 2$). Phần tử có giá trị **lớn nhất** (*maximum element*) có thể nằm ở đâu và độ phức tạp thời gian tối ưu nhất để tìm nó (khi không duy trì cấu trúc phụ) là bao nhiêu?

- [ ] A. Luôn nằm ở vị trí cuối cùng của mảng `A[n - 1]`, tìm được trong $O(1)$.
- [ ] B. Luôn là một trong hai nút con của nút cuối cùng, tìm được trong $O(\log n)$.
- [ ] C. Bắt buộc phải nằm ở một trong $\lceil n / 2 \rceil$ **nút lá** thuộc đoạn `A[n // 2 .. n - 1]`, đòi hỏi $\Theta(n)$ phép so sánh trong trường hợp xấu nhất.
- [ ] D. Có thể nằm ở bất kỳ nút trong nào thuộc mức $1$ hoặc mức $2$.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: C**

**Giải thích:**
- Giả sử phản chứng rằng phần tử lớn nhất $M$ nằm tại một **nút trong** $u$ ($0 \le u \le \lfloor n / 2 \rfloor - 1$). Vì $u$ là nút trong, $u$ có ít nhất một con trái $v = 2u + 1 < n$. Do các phần tử đôi một phân biệt và bất biến Min-Heap đảm bảo $A[u] < A[v]$, ta suy ra $M < A[v]$ — mâu thuẫn với giả thiết $M$ là phần tử lớn nhất!
- Vì vậy, phần tử lớn nhất bắt buộc phải là một **nút lá** trong đoạn `A[n // 2 .. n - 1]`.
- Do Min-Heap không áp đặt bất kỳ quan hệ thứ tự nào giữa các nút lá ở các nhánh khác nhau, bất kỳ lá nào trong số $\lceil n / 2 \rceil$ nút lá đều có thể là cực đại toàn cục. Ta phải quét qua toàn bộ $\lceil n / 2 \rceil$ lá, tốn đúng $\lceil n / 2 \rceil - 1 = \Theta(n)$ phép so sánh.

</details>

---

### Quiz 06. Cơ chế Vun lên (`_sift_up`) và Vun xuống (`_sift_down`) trên Min-Heap
Khi thực hiện thao tác `_sift_down(i)` trên một **Min-Heap** tại nút $i$ đang có hai nút con `left` và `right` đều nhỏ hơn `A[i]` (`A[left] < A[i]` và `A[right] < A[i]`), quy tắc hoán đổi nào là **bắt buộc** để bảo toàn bất biến Min-Heap?

- [ ] A. Luôn hoán đổi `A[i]` với con trái `A[left]` để ưu tiên nhánh trái của cây hoàn chỉnh.
- [ ] B. Bắt buộc phải hoán đổi `A[i]` với **nút con có giá trị nhỏ hơn** trong hai con (`min(A[left], A[right])`).
- [ ] C. Bắt buộc phải hoán đổi `A[i]` với nút con có giá trị lớn hơn trong hai con.
- [ ] D. Gọi `_sift_up` trên cả hai nút con cùng lúc.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
Giả sử tại nút $i$ ta có `A[i] = 50`, `A[left] = 20`, `A[right] = 10`.
- Nếu ta hoán đổi nhầm `A[i]` với `A[left] = 20`, thì giá trị `20` sẽ nhảy lên làm nút cha mới tại vị trí $i$, trong khi con phải vẫn là `10`. Khi đó `A[parent] = 20 > 10 = A[right]`, **phá vỡ ngay lập tức bất biến Min-Heap** ở nhánh phải!
- Ngược lại, khi chọn nút con nhỏ hơn (`10`) đưa lên làm cha tại vị trí $i$, vì $10 \le 20$ và $10 < 50$, nút cha mới chắc chắn nhỏ hơn hoặc bằng cả hai nhánh con! Đồng thời mỗi tầng đi xuống chỉ cần tối đa $2$ phép so sánh khóa (con trái với cha, con phải với phần tử nhỏ nhất hiện tại), nên tổng thời gian bị chặn bởi $2h = O(\log n)$.

</details>

---

### Quiz 07. Bẫy xóa phần tử tại vị trí bất kỳ `delete_at(i)` trong Min-Heap
Để xóa phần tử tại một chỉ số bất kỳ $i$ ($0 \le i < n - 1$) trong Min-Heap mảng `A`, một sinh viên ghi đè phần tử cuối mảng vào vị trí $i$ (`A[i] = A.pop()`) rồi **chỉ gọi duy nhất** `_sift_down(i)`. Cài đặt này đúng hay sai?

- [ ] A. Hoàn toàn đúng, vì `heappop()` cũng chỉ gọi `_sift_down(0)`.
- [ ] B. Sai! Phần tử cuối mảng `last` đến từ một nhánh khác của cây nên có thể **nhỏ hơn cả nút cha `A[parent(i)]`**; nếu chỉ gọi `_sift_down(i)`, thuật toán dừng ngay và bỏ sót vi phạm hướng lên, bắt buộc phải kiểm tra để gọi `_sift_up(i)` khi `i > 0` và `A[i] < A[parent(i)]` (ngược lại mới gọi `_sift_down(i)`).
- [ ] C. Sai, vì xóa phần tử bất kỳ bắt buộc phải gọi lại `heapify(A)` mất $O(n)$.
- [ ] D. Sai, vì không được phép ghi đè `A[i]` bằng phần tử cuối mảng do làm hỏng cây nhị phân hoàn chỉnh.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
Khi xóa tại gốc `i = 0` (`heappop`), nút `0` không có nút cha nên phần tử thay thế chỉ có thể đi xuống (`_sift_down(0)`). Nhưng tại một chỉ số nội bộ $i > 0$, phần tử cuối mảng `last` có thể nằm ở một nhánh rất nông hoặc mang giá trị nhỏ hơn `A[parent(i)]`!
- **Phản ví dụ cụ thể:** Xét Min-Heap hợp lệ `A = [1, 10, 2, 20, 30, 3]`:
  - Nhánh trái của gốc `1` có nút `10` (idx `1`) với hai con `20` (idx `3`), `30` (idx `4`).
  - Nhánh phải của gốc `1` có nút `2` (idx `2`) với con trái `3` (idx `5` — phần tử cuối mảng).
  - Nếu xóa `A[3] = 20`: ta lấy `last = A.pop() = 3` ghi vào `A[3]`, mảng thành `[1, 10, 2, 3, 30]`.
  - Vị trí `idx = 3` là nút lá nên `_sift_down(3)` **không làm gì cả**! Kết quả còn lại `A[1] = 10 > 3 = A[3]`, vi phạm nghiêm trọng tính chất Min-Heap!
- **Cách sửa chuẩn $O(\log n)$:** Sau khi gán `A[i] = last`, nếu `i > 0` và `A[i] < A[(i - 1) // 2]` thì gọi `_sift_up(i)`; ngược lại gọi `_sift_down(i)`.

</details>

---

### Quiz 08. Xây dựng Heap từ dưới lên của Floyd (`heapify`) so với Chèn liên tiếp
Cho mảng chưa sắp xếp gồm $n$ phần tử. Tại sao thuật toán **Floyd's Bottom-Up `heapify`** xây dựng Heap chỉ trong thời gian tuyến tính $\Theta(n)$, trong khi chèn lần lượt $n$ phần tử bằng `heappush` (`_sift_up`) lại có độ phức tạp trường hợp xấu nhất là $\Theta(n \log n)$?

- [ ] A. Vì `heapify` trong Python được viết bằng ngôn ngữ C còn `heappush` viết bằng Python thuần.
- [ ] B. Vì `heapify` bỏ qua $\lceil n / 2 \rceil$ nút lá (chiếm một nửa mảng, chi phí $0$) và thực hiện `_sift_down` để phần lớn các nút nằm gần đáy đi quãng đường $O(1)$ rất ngắn ($\sum h / 2^h = 2$), trong khi `_sift_up` buộc $\lceil n / 2 \rceil$ nút lá ở tầng sâu nhất có thể phải leo ngược toàn bộ chiều cao $\lfloor \log_2 n \rfloor$ lên gốc.
- [ ] C. Vì `heapify` sắp xếp toàn bộ mảng bằng Counting Sort trước khi tạo cây.
- [ ] D. Thực chất cả hai thuật toán đều có độ phức tạp trường hợp xấu nhất là $\Theta(n \log n)$.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
Sự khác biệt nằm ở việc **trọng số công việc tập trung ở tầng nhiều nút nhất (tầng đáy $\approx n/2$ nút)**:
- **Bottom-Up (`_sift_down`):** Chi phí mỗi nút tỷ lệ với **chiều cao $h$** (khoảng cách xuống đáy). Khoảng $n/2$ nút là lá có $h = 0$ (0 bước), $n/4$ nút có $h = 1$ ($\le 1$ hoán đổi), $n/8$ nút có $h = 2$ ($\le 2$ hoán đổi)... Chỉ duy nhất 1 nút gốc mới có thể đi hết $\log_2 n$ bước. Tổng công việc hội tụ: $\sum_{h=0}^{\lfloor \log_2 n \rfloor} \frac{n}{2^{h+1}} h \le \frac{n}{2} \sum_{h=0}^{\infty} \frac{h}{2^h} = \frac{n}{2} \cdot 2 = n = O(n)$.
- **Top-Down (`_sift_up`):** Chi phí mỗi nút tỷ lệ với **độ sâu $d$** (khoảng cách lên gốc). Nửa sau các phần tử chèn vào ($n/2$ nút ở tầng đáy) đều nằm ở độ sâu $d \approx \log_2 n$. Nếu mảng đầu vào giảm dần nghiêm ngặt (khi xây Min-Heap), mọi nút mới đều phải nổi bọt lên tận gốc, tiêu tốn $\ge \frac{n}{2}(\lfloor \log_2 n \rfloor - 1) = \Theta(n \log n)$ phép hoán đổi!

</details>

---

### Quiz 09. Tại sao Heap Sort tăng dần phải dùng Max-Heap thay vì Min-Heap?
Khi cài đặt thuật toán **Heap Sort** để sắp xếp mảng `arr` kích thước $n$ theo thứ tự **tăng dần** ngay tại chỗ (*in-place*, chỉ dùng $O(1)$ bộ nhớ phụ), vì sao Pha 1 lại xây dựng **Max-Heap** thay vì Min-Heap?

- [ ] A. Vì Max-Heap có tốc độ `_sift_down` nhanh gấp đôi Min-Heap trên phần cứng CPU 64-bit.
- [ ] B. Vì trong Max-Heap, phần tử lớn nhất nằm ở `arr[0]`; khi hoán đổi `arr[0]` với ô cuối cùng vừa được giải phóng `arr[end]` của tiền tố Heap, phần tử lớn nhất rơi **đúng vào vị trí cuối cùng đã sắp xếp** mà không cần cấp phát mảng phụ hay dịch chuyển phần tử $O(n)$.
- [ ] C. Nếu dùng Min-Heap thì không thể sắp xếp mảng được ngay cả khi dùng thêm mảng phụ $O(n)$.
- [ ] D. Vì thư viện chuẩn của mọi ngôn ngữ lập trình chỉ hỗ trợ Max-Heap.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
Mảng `arr[0 .. n-1]` được phân hoạch động thành hai vùng không giao nhau:
$$\underbrace{\text{arr}[0 \dots \text{end}]}_{\text{Tiền tố Max-Heap đang hoạt động}} \;\Big|\; \underbrace{\text{arr}[\text{end} + 1 \dots n - 1]}_{\text{Hậu tố đã sắp xếp tăng dần}}$$
Khi trích xuất phần tử cực đại tại `arr[0]`, kích thước Heap giảm đi 1 nên ô `arr[end]` ở đuôi Heap vừa trống ra. Hoán đổi `arr[0] <-> arr[end]` đặt ngay phần tử lớn nhất còn lại vào đúng vị trí đích cuối cùng của mảng tăng dần với đúng **$O(1)$ bộ nhớ phụ**! (Ngược lại, nếu dùng Min-Heap tại chỗ thì việc hoán đổi `arr[0] <-> arr[end]` sẽ xếp phần tử nhỏ nhất về cuối mảng, tạo ra mảng sắp xếp **giảm dần**).

</details>

---

### Quiz 10. Độ phức tạp, Bộ nhớ phụ và Tính ổn định của Heap Sort
Tổ hợp đặc tính nào dưới đây mô tả **chính xác** thuật toán **In-Place Heap Sort** trên mảng $n$ phần tử?

- [ ] A. Thời gian xấu nhất $\Theta(n \log n)$, bộ nhớ phụ $O(1)$, **Không ổn định (Unstable)**.
- [ ] B. Thời gian xấu nhất $\Theta(n^2)$, bộ nhớ phụ $O(1)$, Không ổn định.
- [ ] C. Thời gian xấu nhất $\Theta(n \log n)$, bộ nhớ phụ $O(n)$, **Ổn định (Stable)**.
- [ ] D. Thời gian xấu nhất $\Theta(n \log n)$, bộ nhớ phụ $O(1)$, **Ổn định (Stable)**.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: A**

**Giải thích:**
- **Thời gian xấu nhất:** Pha 1 (`build_max_heap`) tốn $O(n)$; Pha 2 thực hiện $n - 1$ lần hoán đổi và `_sift_down` tốn $\sum_{k=1}^{n-1} O(\log k) = O(n \log n)$. Ngay cả trong trường hợp xấu nhất, thời gian chạy luôn được bảo chứng chặt ở mức $\Theta(n \log n)$ (không bị suy biến $\Theta(n^2)$ như Quick Sort).
- **Bộ nhớ phụ:** Khi cài đặt `_sift_down` bằng vòng lặp `while`, thuật toán chỉ dùng vài biến chỉ số nguyên nên tốn $O(1)$ bộ nhớ phụ (ưu việt hơn $O(n)$ của Merge Sort).
- **Tính ổn định:** **Không ổn định (Unstable)** vì phép hoán đổi tầm xa `arr[0] <-> arr[end]` bốc phần tử ở đầu mảng nhảy vọt qua các phần tử có khóa bằng nó ở giữa mảng về cuối mảng, đảo lộn thứ tự xuất hiện ban đầu (ví dụ `[2_A, 2_B, 1_C] -> [1_C, 2_B, 2_A]`).

</details>

---

### Quiz 11. Cạm bẫy đụng độ khóa Tuple trong mô-đun `heapq` của Python
Xét đoạn mã Python quản lý hàng đợi tác vụ khẩn cấp bằng thư viện chuẩn `heapq`:
```python
import heapq
pq = []
heapq.heappush(pq, (1, {"task": "Backup-DB"}))
heapq.heappush(pq, (1, {"task": "Send-Alert"}))
```
Điều gì xảy ra khi thực thi dòng `heappush` thứ hai và cách khắc phục chuẩn mực nhất là gì?

- [ ] A. Đoạn mã chạy bình thường và tự động ưu tiên `"Backup-DB"` theo thứ tự FIFO.
- [ ] B. Mô-đun `heapq` là Max-Heap nên đẩy `"Send-Alert"` lên trước `"Backup-DB"`.
- [ ] C. Phát sinh ngoại lệ `TypeError: '<' not supported between instances of 'dict' and 'dict'` do hai khóa ưu tiên đều bằng `1` khiến Python so sánh tiếp phần tử thứ hai của tuple; khắc phục chuẩn bằng tuple 3 thành phần `(priority, next(counter), payload)` với `counter = itertools.count()`.
- [ ] D. Phát sinh lỗi `KeyError` vì `heapq` không cho phép lưu kiểu `tuple`.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: C**

**Giải thích:**
- Python so sánh `tuple` theo thứ tự từ điển từng vị trí (*lexicographical comparison*): `(p1, d1) < (p2, d2)` trước hết kiểm tra `p1 < p2`. Khi `p1 == p2` (cùng mức ưu tiên `1`), Python tiếp tục kiểm tra `d1 < d2`. Vì đối tượng `dict` (hoặc các class nghiệp vụ không định nghĩa `__lt__`) không hỗ trợ toán tử `<`, chương trình bị sập ngay lúc runtime với lỗi `TypeError`!
- **Mẫu thiết kế chuẩn (Canonical Pattern):** Chèn một bộ đếm nguyên tăng nghiêm ngặt `seq = next(counter)` làm phần tử phân xử đồng hạng ở giữa: `(priority, seq, payload)`. Vì hai giá trị `seq` không bao giờ bằng nhau, Python luôn phân định xong kết quả ở phần tử thứ hai, **không bao giờ** chạm tới phép so sánh `payload`, đồng thời bảo toàn hoàn hảo thứ tự đến trước phục vụ trước (FIFO) cho các tác vụ đồng hạng!

</details>

---

### Quiz 12. Lựa chọn Min-Heap hay Max-Heap cho bài toán Streaming Top-$K$
Một luồng dữ liệu tài chính thời gian thực truyền qua $N = 10^9$ giao dịch (không thể lưu hết vào RAM), cần liên tục duy trì **$K = 50$ giao dịch có giá trị LỚN NHẤT**. Cấu trúc dữ liệu nào dưới đây là **tối ưu và chính xác nhất**?

- [ ] A. Duy trì một **Max-Heap giới hạn kích thước $K$**: khi phần tử mới lớn hơn đỉnh Heap thì pop đỉnh và đẩy phần tử mới vào.
- [ ] B. Duy trì một **Min-Heap giới hạn kích thước $K$**: gốc `heap[0]` đóng vai trò ngưỡng gác cổng (*gatekeeper* — phần tử nhỏ nhất trong Top-$K$ hiện tại); mọi phần tử mới `x <= heap[0]` bị loại ngay trong $O(1)$, còn `x > heap[0]` sẽ thay thế `heap[0]` bằng `heapreplace` trong $O(\log K)$, đạt tổng thời gian $O(N \log K)$ và bộ nhớ $O(K)$.
- [ ] C. Đưa toàn bộ $N$ phần tử vào một Max-Heap bằng `heapify` rồi gọi `heappop` $K$ lần để đạt bộ nhớ $O(K)$.
- [ ] D. Sắp xếp lại mảng sau mỗi giao dịch mới bằng Timsort trong $O(N \log N)$.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
Đây là quy tắc "ngược chiều trực giác" quan trọng bậc nhất khi làm việc với Heap:
- **Tìm Top-$K$ LỚN NHẤT $\implies$ Dùng Min-Heap kích thước $K$!** Tại sao? Để quyết định một ứng viên mới `x` có xứng đáng lọt vào nhóm $K$ phần tử dẫn đầu hay không, ta cần so sánh `x` với **kẻ yếu nhất (nhỏ nhất) đang nằm trong nhóm Top-$K$**, và nếu `x` lớn hơn thì trục xuất kẻ yếu nhất đó ra. Min-Heap đặt đúng phần tử nhỏ nhất của nhóm Top-$K$ ngay tại gốc `heap[0]`, cho phép kiểm tra ngưỡng trong $O(1)$ và thay thế trong $O(\log K)$!
- Phương án A là lỗi sai kinh điển: nếu dùng Max-Heap kích thước $K$ và trục xuất đỉnh `heap[0]`, ta lại đang vứt bỏ phần tử **lớn nhất** từng thấy (kết quả thu được sẽ là $K$ phần tử nhỏ nhất!).
- Phương án C tốn $O(N)$ RAM ($\approx$ hàng chục GB cho $10^9$ bản ghi), bất khả thi trên luồng vô hạn.

</details>

---

---

# Phần 2: Bài tập Tự luận, Chứng minh Toán học & Phân tích Kiến trúc (Theoretical Problems)

## Bài T1. Mô phỏng từng bước Floyd's Bottom-Up `heapify` so với Chèn Top-Down trên mảng 10 phần tử

### Đề bài
Cho mảng đầu vào gồm $n = 10$ số nguyên đôi một khác nhau:
$$A = [42,\; 35,\; 28,\; 19,\; 25,\; 14,\; 8,\; 10,\; 5,\; 2]$$

1. **Phương pháp 1 (Floyd's Bottom-Up `heapify`):** Mô phỏng từng bước quá trình biến đổi mảng $A$ tại chỗ thành một **Min-Heap** 0-based bằng cách gọi `_sift_down(i)` lùi từ nút trong cuối cùng về gốc. Tại mỗi bước `i`, hãy ghi rõ trạng thái mảng, các phép so sánh phần tử-với-phần tử (*element comparisons*) và số lần hoán đổi (*swaps*).
2. **Phương pháp 2 (Top-Down Sequential Insertions):** Bắt đầu từ một Min-Heap rỗng `H = []`, chèn lần lượt từng phần tử của $A$ từ trái sang phải bằng thao tác `push(x)` (`_sift_up`). Ghi lại trạng thái mảng sau mỗi lần chèn, tổng số phép so sánh phần tử và tổng số lần hoán đổi.
3. **So sánh & Giải thích:** Hai mảng kết quả cuối cùng có giống hệt nhau không? Giải thích vì sao hai thuật toán hoàn toàn đúng đắn lại có thể sinh ra hai mảng biểu diễn khác nhau cho cùng một tập dữ liệu.

<details>
<summary><strong>Lời giải chi tiết</strong></summary>

### 1. Phương pháp 1: Floyd's Bottom-Up `heapify`

Với $n = 10$, các nút lá nằm từ chỉ số `10 // 2 = 5` đến `9` (`[14, 8, 10, 5, 2]`). Nút trong cuối cùng là `(10 // 2) - 1 = 4`. Ta chạy `_sift_down(i)` cho $i = 4, 3, 2, 1, 0$ (quy ước: tại mỗi tầng đi xuống, so sánh con trái với phần tử nhỏ nhất hiện tại, và nếu có con phải thì so sánh tiếp con phải với phần tử nhỏ nhất hiện tại):

| Bước `i` | Nút đang xét & Các con | Diễn biến `_sift_down(i)` | Mảng `A` sau khi xử lý xong bước `i` | So sánh | Hoán đổi |
|:---:|:---|:---|:---|:---:|:---:|
| Ban đầu | — | — | `[42, 35, 28, 19, 25, 14, 8, 10, 5, 2]` | 0 | 0 |
| `i = 4` | `A[4]=25`; con trái `A[9]=2` (không có con phải) | So sánh `2 < 25` $\to$ đổi chỗ `A[4] <-> A[9]`. Tới `idx=9` (lá) $\to$ dừng. | `[42, 35, 28, 19, 2, 14, 8, 10, 5, 25]` | 1 | 1 |
| `i = 3` | `A[3]=19`; con `A[7]=10`, `A[8]=5` | So sánh `10 < 19` (nhỏ nhất tạm thời: `10`), `5 < 10` (nhỏ nhất: `5` tại `idx=8`). Đổi chỗ `19 <-> 5`. Tới `idx=8` (lá) $\to$ dừng. | `[42, 35, 28, 5, 2, 14, 8, 10, 19, 25]` | 2 | 1 |
| `i = 2` | `A[2]=28`; con `A[5]=14`, `A[6]=8` | So sánh `14 < 28`, `8 < 14` $\to$ con nhỏ hơn là `8` (`idx=6`). Đổi chỗ `28 <-> 8`. Tới `idx=6` (lá) $\to$ dừng. | `[42, 35, 8, 5, 2, 14, 28, 10, 19, 25]` | 2 | 1 |
| `i = 1` | `A[1]=35`; con `A[3]=5`, `A[4]=2` | Tầng 1: `5 < 35`, `2 < 5` $\to$ đổi chỗ `35 <-> 2` (xuống `idx=4`).<br>Tầng 2 tại `idx=4`: con trái `A[9]=25`, so sánh `25 < 35` $\to$ đổi chỗ `35 <-> 25` (xuống `idx=9`, lá). | `[42, 2, 8, 5, 25, 14, 28, 10, 19, 35]` | $2 + 1 = 3$ | 2 |
| `i = 0` | `A[0]=42`; con `A[1]=2`, `A[2]=8` | Tầng 1 (`idx=0`): `2 < 42`, `8 < 2` (sai) $\to$ đổi chỗ `42 <-> 2` (xuống `idx=1`).<br>Tầng 2 (`idx=1`): con `A[3]=5`, `A[4]=25`; `5 < 42`, `25 < 5` (sai) $\to$ đổi chỗ `42 <-> 5` (xuống `idx=3`).<br>Tầng 3 (`idx=3`): con `A[7]=10`, `A[8]=19`; `10 < 42`, `19 < 10` (sai) $\to$ đổi chỗ `42 <-> 10` (xuống `idx=7`, lá). | `[2, 5, 8, 10, 25, 14, 28, 42, 19, 35]` | $2 + 2 + 2 = 6$ | 3 |
| **Tổng** | | **Kết quả Floyd's Bottom-Up `heapify`** | **`[2, 5, 8, 10, 25, 14, 28, 42, 19, 35]`** | **14** | **8** |

### 2. Phương pháp 2: Chèn Top-Down liên tiếp (`heappush` từng phần tử)

Mỗi phần tử được nối vào cuối mảng `H` và thực hiện `_sift_up` (so sánh với `parent = (idx - 1) // 2` đến khi `H[idx] >= H[parent]` hoặc chạm gốc `0`):

| Lượt | Phần tử chèn | Đường nổi bọt `_sift_up` | Trạng thái mảng `H` sau khi ổn định | So sánh | Hoán đổi |
|:---:|:---:|:---|:---|:---:|:---:|
| 1 | `42` | Gốc `idx=0` (không cần so sánh) | `[42]` | 0 | 0 |
| 2 | `35` | `35 < 42` (`idx 1 -> 0`) | `[35, 42]` | 1 | 1 |
| 3 | `28` | `28 < 35` (`idx 2 -> 0`) | `[28, 42, 35]` | 1 | 1 |
| 4 | `19` | `19 < 42` (`3 -> 1`), `19 < 28` (`1 -> 0`) | `[19, 28, 35, 42]` | 2 | 2 |
| 5 | `25` | `25 < 28` (`4 -> 1`), `25 >= 19` (`1` dừng) | `[19, 25, 35, 42, 28]` | 2 | 1 |
| 6 | `14` | `14 < 35` (`5 -> 2`), `14 < 19` (`2 -> 0`) | `[14, 25, 19, 42, 28, 35]` | 2 | 2 |
| 7 | `8` | `8 < 19` (`6 -> 2`), `8 < 14` (`2 -> 0`) | `[8, 25, 14, 42, 28, 35, 19]` | 2 | 2 |
| 8 | `10` | `10 < 42` (`7 -> 3`), `10 < 25` (`3 -> 1`), `10 >= 8` (`1` dừng) | `[8, 10, 14, 25, 28, 35, 19, 42]` | 3 | 2 |
| 9 | `5` | `5 < 25` (`8 -> 3`), `5 < 10` (`3 -> 1`), `5 < 8` (`1 -> 0`) | `[5, 8, 14, 10, 28, 35, 19, 42, 25]` | 3 | 3 |
| 10 | `2` | `2 < 28` (`9 -> 4`), `2 < 8` (`4 -> 1`), `2 < 5` (`1 -> 0`) | `[2, 5, 14, 10, 8, 35, 19, 42, 25, 28]` | 3 | 3 |
| **Tổng** | | **Kết quả Top-Down Insertions** | **`[2, 5, 14, 10, 8, 35, 19, 42, 25, 28]`** | **19** | **17** |

### 3. Đối sánh cấu trúc cây và giải thích bản chất toán học

```text
   Floyd's Bottom-Up Min-Heap                  Top-Down Insertions Min-Heap
   (14 so sánh, 8 hoán đổi)                    (19 so sánh, 17 hoán đổi)

              [2]                                         [2]
            /     \                                     /     \
         [5]       [8]                               [5]       [14]
        /   \     /   \                             /   \     /    \
     [10]  [25] [14]  [28]                       [10]   [8] [35]  [19]
     /  \   /                                    /  \   /
  [42][19][35]                                [42][25][28]
```

- **Nhận xét 1 (Tính không duy nhất của Binary Heap):** Hai mảng kết quả `[2, 5, 8, 10, 25, 14, 28, 42, 19, 35]` và `[2, 5, 14, 10, 8, 35, 19, 42, 25, 28]` khác nhau tại 6/10 vị trí, nhưng **cả hai đều là các Min-Heap hoàn toàn hợp lệ** (mọi nút cha đều nhỏ hơn hai con và gốc đều là `2`). Nguyên nhân là vì bất biến Min-Heap chỉ định nghĩa một **quan hệ thứ tự bộ phận** (*partial order* $A[\text{parent}(i)] \le A[i]$), hoàn toàn không quy định nhánh trái phải nhỏ hơn hay lớn hơn nhánh phải. Một tập $n$ phần tử phân biệt có thể tạo thành nhiều cây Min-Heap hợp lệ khác nhau tùy vào lịch sử hoán đổi.
- **Nhận xét 2 (Hiệu quả chi phí):** Ngay trên mảng nhỏ $n = 10$ giảm dần này, Floyd's `heapify` chỉ cần **8 lần hoán đổi** (ít hơn một nửa so với **17 lần hoán đổi** của Top-Down). Khi $n = 10^6$, khoảng cách giữa $\Theta(n)$ và $\Theta(n \log n)$ càng trở nên khổng lồ.

</details>

---

## Bài T2. Chứng minh Toán học Độ phức tạp $\Theta(n)$ của Bottom-Up `build_heap` so với $\Theta(n \log n)$ của Top-Down

### Đề bài
1. Chứng minh chặt chẽ bằng giải tích chuỗi số rằng thuật toán **Floyd's Bottom-Up `build_heap`** chạy trong thời gian $\Theta(n)$ trong trường hợp xấu nhất trên mảng $n$ phần tử bất kỳ.
2. Xây dựng một dãy đầu vào trường hợp xấu nhất gồm $n$ phần tử và chứng minh chặt chẽ rằng phương pháp **Top-Down** (chèn tuần tự $n$ phần tử bằng `_sift_up`) bắt buộc thực hiện $\Omega(n \log n)$ phép hoán đổi, tức có độ phức tạp trường hợp xấu nhất là $\Theta(n \log n)$.

<details>
<summary><strong>Lời giải chi tiết</strong></summary>

### 1. Chứng minh Floyd's Bottom-Up `build_heap` có độ phức tạp $\Theta(n)$

#### a) Cận dưới $\Omega(n)$
Thuật toán bắt buộc phải duyệt vòng lặp `for i in range((n // 2) - 1, -1, -1)` qua toàn bộ $\lfloor n / 2 \rfloor$ nút trong và thực hiện ít nhất một phép kiểm tra biên chỉ số/khóa tại mỗi nút trong. Do đó thời gian thực thi hiển nhiên thỏa mãn $T_{\text{Floyd}}(n) = \Omega(n)$.

#### b) Cận trên $O(n)$
Gọi $H = \lfloor \log_2 n \rfloor$ là chiều cao của cây nhị phân hoàn chỉnh $n$ nút. Xét các nút nằm ở **chiều cao $h$** (tức khoảng cách cực đại tính theo số cạnh từ nút đó đi xuống một nút lá là $h$, với $0 \le h \le H$):
- Trong cây nhị phân hoàn chỉnh $n$ nút, số lượng nút có chiều cao đúng bằng $h$ không vượt quá:
  $$N(h) \le \left\lceil \frac{n}{2^{h+1}} \right\rceil$$
  *(Trực giác: $h = 0$ có $\le \lceil n/2 \rceil$ lá; $h = 1$ có $\le \lceil n/4 \rceil$ nút; ...; $h = H$ chỉ có đúng $1$ nút gốc).*
- Một lời gọi `_sift_down` trên nút ở chiều cao $h$ đi xuống tối đa $h$ cạnh, tốn tối đa $h$ phép hoán đổi và $2h$ phép so sánh khóa, tức chi phí bị chặn trên bởi $c \cdot h$ với hằng số dương $c$.

Để tránh dấu trần $\lceil \cdot \rceil$, lưu ý rằng với mọi $h \le H = \lfloor \log_2 n \rfloor$, ta có $n / 2^{h+1} \ge 2^H / 2^{h+1} = 2^{H - h - 1}$. Cụ thể, $\lceil x \rceil \le 2x$ với mọi $x \ge 1/2$ (khi $0 \le h \le H$, $n / 2^{h+1} \ge 2^H / 2^{H+1} = 1/2$ luôn đúng!). Hơn nữa, nếu xét cây nhị phân hoàn hảo đầy đủ kích thước $n' = 2^{H+1} - 1 \ge n$ (bổ sung thêm chưa tới $n$ nút giả ở đáy chỉ làm tăng công việc cực đại), số nút ở chiều cao $h$ là đúng $2^{H - h} = \frac{n' + 1}{2^{h+1}} \le \frac{n}{2^h}$. Khi đó tổng số phép hoán đổi tối đa $S(n)$ thỏa mãn:
$$S(n) \le \sum_{h=0}^{H} 2^{H-h} \cdot h = 2^H \sum_{h=0}^{H} \frac{h}{2^h} < n \sum_{h=0}^{\infty} \frac{h}{2^h}$$
*(Nếu tính chính xác trên cây hoàn hảo $n = 2^{H+1} - 1$, số nút ở chiều cao $h$ là $\frac{n+1}{2^{h+1}}$).*

Ta tính tổng chuỗi vô hạn hội tụ $\sum_{h=0}^{\infty} h x^h$ với $|x| < 1$:
- Xuất phát từ chuỗi cấp số nhân hội tụ với $|x| < 1$:
  $$\sum_{h=0}^{\infty} x^h = \frac{1}{1 - x}$$
- Lấy đạo hàm hai vế theo biến $x$ rồi nhân hai vế với $x$:
  $$\sum_{h=1}^{\infty} h x^{h-1} = \frac{1}{(1 - x)^2} \implies \sum_{h=0}^{\infty} h x^h = \frac{x}{(1 - x)^2}$$
- Thay $x = \frac{1}{2}$ vào đẳng thức trên:
  $$\sum_{h=0}^{\infty} \frac{h}{2^h} = \frac{1/2}{(1 - 1/2)^2} = \frac{1/2}{1/4} = 2$$

Thay kết quả này vào tổng công việc trên cây đầy đủ $n' = 2^{H+1} - 1 < 2n$:
$$S(n) \le \sum_{h=1}^{H} \frac{n' + 1}{2^{h+1}} \cdot h = \frac{n' + 1}{2} \sum_{h=1}^{H} \frac{h}{2^h} < \frac{2n}{2} \cdot 2 = 2n$$
*(Đặc biệt, trên cây hoàn hảo $n = 2^{H+1} - 1$, tính tổng hữu hạn cho chính xác $S_{\max}(n) = n - H - 1 = n - \lfloor \log_2(n + 1) \rfloor < n$ phép hoán đổi và tối đa $2n - 2\lfloor \log_2(n+1) \rfloor$ phép so sánh!).*

Do $T_{\text{Floyd}}(n) = \Omega(n)$ và $T_{\text{Floyd}}(n) = O(n)$, suy ra **$T_{\text{Floyd}}(n) = \Theta(n)$**. $\blacksquare$

---

### 2. Chứng minh Phương pháp Chèn Top-Down có độ phức tạp xấu nhất $\Theta(n \log n)$

- **Cận trên $O(n \log n)$:** Lần chèn thứ $i$ ($0 \le i \le n - 1$) thực hiện `_sift_up` từ độ sâu $\lfloor \log_2(i + 1) \rfloor \le \lfloor \log_2 n \rfloor$, nên tổng thời gian bị chặn trên bởi $\sum_{i=0}^{n-1} O(\log n) = O(n \log n)$.
- **Cận dưới $\Omega(n \log n)$ trên đầu vào xấu nhất:**  
  Xét việc xây dựng **Min-Heap** bằng cách chèn lần lượt dãy giảm dần nghiêm ngặt:
  $$A = [n,\; n - 1,\; n - 2,\; \dots,\; 2,\; 1]$$
  Tại thời điểm chèn phần tử thứ $i$ (chỉ số 0-based, giá trị $A[i] = n - i$), tất cả các phần tử đã nằm sẵn trong Heap đều thuộc tập $\{n, n - 1, \dots, n - i + 1\}$, tức **lớn hơn nghiêm ngặt** $n - i$.
  Vì vậy, nút mới tại chỉ số $i$ có độ sâu $d(i) = \lfloor \log_2(i + 1) \rfloor$ sẽ nhỏ hơn mọi tổ tiên trên đường về gốc, buộc `_sift_up(i)` phải hoán đổi liên tục qua **toàn bộ $d(i)$ cạnh** lên tới tận chỉ số `0`!

  Tổng số phép hoán đổi thực hiện chính xác bằng:
  $$W(n) = \sum_{i=0}^{n-1} \lfloor \log_2(i + 1) \rfloor$$
  Chỉ giữ lại nửa sau của tổng (từ $i = \lceil n / 2 \rceil$ đến $n - 1$, gồm $\lfloor n / 2 \rfloor$ số hạng), tại đó $i + 1 > n / 2 \implies \lfloor \log_2(i + 1) \rfloor \ge \lfloor \log_2 n \rfloor - 1$:
  $$W(n) \ge \sum_{i=\lceil n/2 \rceil}^{n-1} (\lfloor \log_2 n \rfloor - 1) = \left\lfloor \frac{n}{2} \right\rfloor (\lfloor \log_2 n \rfloor - 1) = \Omega(n \log n)$$

Kết hợp cận trên $O(n \log n)$ và cận dưới $\Omega(n \log n)$, suy ra phương pháp chèn Top-Down có độ phức tạp trường hợp xấu nhất là **$\Theta(n \log n)$**. $\blacksquare$

</details>

---

## Bài T3. Vết thực thi In-Place Heap Sort theo từng pha & Chứng minh Tính Không ổn định

### Đề bài
1. Hãy mô phỏng chi tiết từng pha của thuật toán **In-Place Heap Sort** để sắp xếp tăng dần mảng 8 phần tử sau:
   $$\text{arr} = [12,\; 7,\; 19,\; 3,\; 25,\; 14,\; 8,\; 15]$$
   Yêu cầu ghi rõ trạng thái mảng sau từng bước `i` của **Pha 1 (Build Max-Heap)** và trạng thái phân tách `[Tiền tố Max-Heap | Hậu tố đã sắp xếp]` sau cả bước hoán đổi lẫn bước `_sift_down_max` ở từng vòng `end` của **Pha 2**.
2. Định nghĩa chính xác **tính ổn định** (*stability*) của thuật toán sắp xếp và chứng minh **Heap Sort là thuật toán không ổn định** thông qua một phản ví dụ tối giản chỉ gồm **3 phần tử** có gắn nhãn phân biệt. Giải thích nguyên nhân cấu trúc gây mất ổn định.

<details>
<summary><strong>Lời giải chi tiết</strong></summary>

### 1. Bảng vết thực thi chi tiết In-Place Heap Sort ($n = 8$)

#### Pha 1: Xây dựng Max-Heap tại chỗ (`i` chạy từ `(8 // 2) - 1 = 3` lùi về `0`)
Mảng ban đầu: `[12, 7, 19, 3, 25, 14, 8, 15]`

- **`i = 3`** (`arr[3] = 3`, con trái `arr[7] = 15`): `15 > 3` $\to$ hoán đổi `3 <-> 15`:  
  $\implies$ `[12, 7, 19, 15, 25, 14, 8, 3]`
- **`i = 2`** (`arr[2] = 19`, hai con `arr[5] = 14`, `arr[6] = 8`): `19 >= max(14, 8)` $\to$ giữ nguyên:  
  $\implies$ `[12, 7, 19, 15, 25, 14, 8, 3]`
- **`i = 1`** (`arr[1] = 7`, hai con `arr[3] = 15`, `arr[4] = 25`): con lớn nhất là `25` (`idx=4`) $\to$ hoán đổi `7 <-> 25` (`idx=4` là lá):  
  $\implies$ `[12, 25, 19, 15, 7, 14, 8, 3]`
- **`i = 0`** (`arr[0] = 12`, hai con `arr[1] = 25`, `arr[2] = 19`): hoán đổi `12 <-> 25` (xuống `idx=1`); tại `idx=1`, hai con `arr[3] = 15`, `arr[4] = 7` $\to$ hoán đổi `12 <-> 15` (xuống `idx=3`); tại `idx=3`, con trái `arr[7] = 3 <= 12` $\to$ dừng:  
  $\implies$ **Max-Heap hoàn chỉnh:** `[25, 15, 19, 12, 7, 14, 8, 3]`

#### Pha 2: Trích xuất cực đại liên tiếp (`end` chạy từ `7` lùi về `1`)

| Vòng `end` | Bước 1: Hoán đổi `arr[0] <-> arr[end]` (`[Heap \| Sorted]`) | Bước 2: `_sift_down_max(0, end)` trên tiền tố `[0 .. end-1]` |
|:---:|:---|:---|
| `end = 7` | `[3, 15, 19, 12, 7, 14, 8 \| 25]` | `3 <-> 19` (`idx 2`), rồi `3 <-> 14` (`idx 5`) $\to$ `[19, 15, 14, 12, 7, 3, 8 \| 25]` |
| `end = 6` | `[8, 15, 14, 12, 7, 3 \| 19, 25]` | `8 <-> 15` (`idx 1`), rồi `8 <-> 12` (`idx 3`) $\to$ `[15, 12, 14, 8, 7, 3 \| 19, 25]` |
| `end = 5` | `[3, 12, 14, 8, 7 \| 15, 19, 25]` | `3 <-> 14` (`idx 2`, không còn con trong `[0..4]`) $\to$ `[14, 12, 3, 8, 7 \| 15, 19, 25]` |
| `end = 4` | `[7, 12, 3, 8 \| 14, 15, 19, 25]` | `7 <-> 12` (`idx 1`), rồi `7 <-> 8` (`idx 3`) $\to$ `[12, 8, 3, 7 \| 14, 15, 19, 25]` |
| `end = 3` | `[7, 8, 3 \| 12, 14, 15, 19, 25]` | `7 <-> 8` (`idx 1`) $\to$ `[8, 7, 3 \| 12, 14, 15, 19, 25]` |
| `end = 2` | `[3, 7 \| 8, 12, 14, 15, 19, 25]` | `3 <-> 7` (`idx 1`) $\to$ `[7, 3 \| 8, 12, 14, 15, 19, 25]` |
| `end = 1` | `[3 \| 7, 8, 12, 14, 15, 19, 25]` | Tiền tố kích thước 1 đã hợp lệ $\to$ **Hoàn tất!** |

**Mảng kết quả đã sắp xếp tăng dần:** `[3, 7, 8, 12, 14, 15, 19, 25]`.

---

### 2. Chứng minh Tính Không ổn định (Instability) bằng Phản ví dụ 3 phần tử

#### Định nghĩa tính ổn định
Một thuật toán sắp xếp được gọi là **ổn định** (*stable*) nếu với mọi cặp phần tử $x, y$ có khóa sắp xếp bằng nhau ($\text{key}(x) = \text{key}(y)$) và $x$ đứng trước $y$ trong mảng đầu vào ($\text{idx}_{\text{in}}(x) < \text{idx}_{\text{in}}(y)$), thì sau khi sắp xếp, $x$ vẫn đứng trước $y$ ($\text{idx}_{\text{out}}(x) < \text{idx}_{\text{out}}(y)$).

#### Phản ví dụ tối giản 3 phần tử
Xét mảng gồm 3 bản ghi được sắp xếp chỉ theo khóa số nguyên:
$$\text{arr} = [(2, \text{'A'}),\; (2, \text{'B'}),\; (1, \text{'C'})]$$
Trong đầu vào, bản ghi `(2, 'A')` đứng ở chỉ số `0` — **trước** bản ghi đồng hạng `(2, 'B')` ở chỉ số `1`.

1. **Pha 1 (Build Max-Heap):** Chỉ có 1 nút trong `i = 0` (`key = 2`). Hai nút con là `arr[1]` (`key = 2`) và `arr[2]` (`key = 1`). Vì không có nút con nào lớn hơn nghiêm ngặt `2` (`2 > 2` sai, `1 > 2` sai), mảng giữ nguyên là một Max-Heap hợp lệ:
   $$[(2, \text{'A'}),\; (2, \text{'B'}),\; (1, \text{'C'})]$$
2. **Pha 2 — Vòng `end = 2`:**
   - Hoán đổi gốc `arr[0]` với phần tử cuối `arr[2]`: bản ghi **`(2, 'A')` bị ném thẳng về cuối mảng (chỉ số `2`, đứng sau `(2, 'B')`)**:
     $$[(1, \text{'C'}),\; (2, \text{'B'}) \;\Big|\; (2, \text{'A'})]$$
   - Gọi `_sift_down_max(0, 2)` trên tiền tố `[(1, 'C'), (2, 'B')]`: con trái `arr[1]` có khóa `2 > 1` $\to$ hoán đổi `(1, 'C') <-> (2, 'B')`:
     $$[(2, \text{'B'}),\; (1, \text{'C'}) \;\Big|\; (2, \text{'A'})]$$
3. **Pha 2 — Vòng `end = 1`:**
   - Hoán đổi `arr[0]` với `arr[1]`:
     $$[(1, \text{'C'}) \;\Big|\; (2, \text{'B'}),\; (2, \text{'A'})]$$

**Kết quả cuối cùng:** `[(1, 'C'), (2, 'B'), (2, 'A')]`. Thứ tự tương đối giữa `(2, 'A')` và `(2, 'B')` đã **bị đảo ngược hoàn toàn**!

#### Nguyên nhân cấu trúc
Các phép hoán đổi tầm xa (*long-distance swaps*) `arr[0] <-> arr[end]` và phép vun dọc theo nhánh cây $i \leftrightarrow 2i + 1$ dịch chuyển phần tử nhảy cóc qua nhiều vị trí trung gian thuộc nhánh khác của cây mà không hề biết đến thứ tự chỉ số ban đầu của các khóa bằng nhau. *(Để ép ổn định, ta phải lưu thêm chỉ số gốc `(key, original_idx)` tốn $\Theta(n)$ bộ nhớ phụ — đánh mất lợi thế cốt lõi $O(1)$ space của Heap Sort).*

</details>

---

## Bài T4. Thiết kế Indexed Priority Queue $O(\log n)$ so với Kỹ thuật Xóa lười (Lazy Deletion) trong `heapq`

### Đề bài
Trong các thuật toán đồ thị (như Dijkstra, Prim) và hệ thống Sổ lệnh Chứng khoán (*Limit Order Book*), khóa ưu tiên của một định danh `key` liên tục được cập nhật (`decrease_key` / `update_priority`) hoặc hủy bỏ bất kỳ (`cancel_order(order_id)`). Mô-đun chuẩn `heapq` của Python chỉ thao tác trên một `list` thuần túy nên tìm kiếm và xóa một `key` bất kỳ mất $O(n)$.

1. Hãy trình bày kiến trúc dữ liệu của **Indexed Min-Priority Queue (`IndexedMinPQ`)** cho phép thực hiện đồng thời `insert`, `extract_min`, `update_priority(key, new_p)` và `remove(key)` trong thời gian **$O(\log n)$** trường hợp xấu nhất và tra cứu `get_priority(key)` trong **$O(1)$**. Giải thích bất biến đồng bộ giữa mảng Heap và bảng băm vị trí.
2. So sánh kiến trúc `IndexedMinPQ` với kỹ thuật **Xóa lười (*Lazy Deletion*)** trên `heapq` về: độ phức tạp thời gian, chi phí bộ nhớ RAM trên đồ thị dày $|E| = \Theta(|V|^2)$, hằng số tốc độ thực thi trong CPython, và rủi ro tràn bộ nhớ (*Out-Of-Memory*) trên luồng giao dịch chạy liên tục 24/7.

<details>
<summary><strong>Lời giải chi tiết</strong></summary>

### 1. Kiến trúc dữ liệu của `IndexedMinPQ`

Điểm nghẽn $O(n)$ của Binary Heap chuẩn khi cần cập nhật hay xóa `key` là **ta không biết `key` đang nằm ở chỉ số mảng `idx` nào**. Để triệt tiêu bước quét tuyến tính này xuống $O(1)$, `IndexedMinPQ` kết hợp hai cấu trúc dữ liệu đồng bộ chặt chẽ:

1. **Mảng Heap động `_heap: list[tuple[float, Key]]`:** Lưu các cặp `(priority, key)` tuân thủ bất biến Min-Heap 0-based theo `priority`.
2. **Bảng băm ánh xạ vị trí `_pos: dict[Key, int]`:** Ánh xạ mỗi định danh `key` hiện có sang chỉ số mảng chính xác `idx` của nó trong `_heap`.

#### Bất biến đồng bộ cốt lõi (*Synchronization Invariant*)
$$\forall \text{key} \in \text{\_pos}:\quad 0 \le \text{\_pos}[\text{key}] < |\text{\_heap}| \quad \text{và} \quad \text{\_heap}[\text{\_pos}[\text{key}]][1] == \text{key}$$

Để bất biến này **không bao giờ bị phá vỡ**, mọi phép đổi chỗ hai phần tử trong `_heap` đều bắt buộc phải đi qua một hàm nguyên tử duy nhất `_swap(i, j)`:
```python
def _swap(self, i: int, j: int) -> None:
    self._heap[i], self._heap[j] = self._heap[j], self._heap[i]
    self._pos[self._heap[i][1]] = i
    self._pos[self._heap[j][1]] = j
```

Nhờ có `_pos`, cả hai thao tác khó đều giảm xuống đúng **$O(\log n)$**:
- **`update_priority(key, new_p)`:** Tra `idx = self._pos[key]` trong $O(1)$, ghi đè `self._heap[idx] = (new_p, key)`. Nếu `new_p < old_p` thì gọi `_sift_up(idx)`; nếu `new_p > old_p` thì gọi `_sift_down(idx)` $\implies O(\log n)$.
- **`remove(key)`:** Tra `idx = self._pos[key]` trong $O(1)$. Nếu `idx == len(_heap) - 1`, chỉ cần `pop()` và `del _pos[key]` trong $O(1)$. Ngược lại, gọi `_swap(idx, len(_heap) - 1)`, `pop()` phần tử cuối, `del _pos[key]`, rồi kiểm tra phần tử vừa chuyển tới `idx` để gọi cả `_sift_up(idx)` hoặc `_sift_down(idx)` $\implies O(\log n)$!

---

### 2. Bảng đối sánh toàn diện: `IndexedMinPQ` vs. `heapq` + Lazy Deletion

Trong kỹ thuật **Xóa lười (*Lazy Deletion*)**, ta giữ một bảng băm `active_p: dict[Key, float]` lưu độ ưu tiên hợp lệ mới nhất (hoặc gán `REMOVED` khi hủy). Khi cập nhật `key`, ta **không sửa bản ghi cũ** trong `heapq` mà cứ `heappush` thêm bản ghi mới `(new_p, key)` vào Heap; khi `heappop` gặp bản ghi cũ có `p != active_p.get(key)`, ta bỏ qua (*skip stale entry*).

| Tiêu chí | `IndexedMinPQ` (Cập nhật trực tiếp) | `heapq` + Lazy Deletion (Xóa lười) |
|:---|:---|:---|
| **Kích thước tối đa của Heap trên đồ thị $G=(V, E)$** | Luôn bị chặn chặt bởi **$\le |V|$** (mỗi đỉnh xuất hiện tối đa 1 lần). | Có thể phình lên tới **$|E|$** bản ghi rác (trên đồ thị dày $|E| = \Theta(|V|^2)$!). |
| **Bộ nhớ RAM** | **$O(|V|)$** — tối ưu tuyệt đối và dự đoán được. | **$O(|E|)$** trong trường hợp xấu nhất. |
| **Độ phức tạp thời gian Dijkstra** | $O((|V| + |E|) \log |V|)$. | $O((|V| + |E|) \log |E|) = O((|V| + |E|) \log |V|)$ (vì $\log |E| \le 2\log |V|$ với đồ thị đơn). |
| **Hằng số tốc độ thực tế trong CPython** | Chậm hơn khoảng $2\times$–$4\times$ trên đồ thị thưa vì `_sift_up`/`_sift_down` và cập nhật `dict` chạy ở tầng bytecode Python. | **Rất nhanh trên đồ thị vừa và thưa** vì `heappush`/`heappop` được biên dịch bằng C thuần trong mô-đun `_heapq`. |
| **Hệ thống chạy vô hạn 24/7 (Limit Order Book)** | **An toàn tuyệt đối:** Lệnh bị hủy được giải phóng khỏi RAM ngay lập tức trong $O(\log n)$. | **Nguy cơ tràn RAM (OOM):** Nếu hàng triệu lệnh đặt ở xa giá khớp rồi hủy bỏ, các bản ghi "xác sống" không bao giờ chạm tới đỉnh Heap để được dọn dẹp! |

**Kết luận kiến trúc:** Trong thi đấu lập trình hoặc chạy thuật toán Dijkstra một lần trên đồ thị thưa, `heapq` + Lazy Deletion là lựa chọn ngắn gọn và nhanh nhất trong Python. Ngược lại, trong các dịch vụ chạy dài hạn (*long-lived daemons*, sổ lệnh tài chính, bộ lập lịch hệ điều hành) hoặc đồ thị dày bị giới hạn RAM, **`IndexedMinPQ`** (hoặc Lazy Deletion kèm cơ chế **dọn rác định kỳ `heapify` lại trong $O(n)$** mỗi khi số bản ghi rác vượt quá số bản ghi sống) là yêu cầu bắt buộc.

</details>

---

## Bài T5. Đánh đổi Kiến trúc cho Hệ thống Giám sát Streaming Top-$K$ trên $N = 10^9$ Giao dịch Tài chính

### Đề bài
Một cổng thanh toán quốc gia xử lý luồng $N = 10^9$ giao dịch trong ngày (mỗi đối tượng giao dịch chiếm trung bình $128\text{ bytes}$ trong bộ nhớ Python). Ban kiểm soát rủi ro yêu cầu một bảng điều khiển thời gian thực luôn trả về ngay lập tức **$K = 100$ giao dịch có giá trị thanh toán lớn nhất tính đến giây hiện tại**.

Hãy phân tích định lượng (thời gian tính toán, dung lượng RAM tiêu thụ, độ trễ truy vấn và tính đúng đắn) của 4 phương án thiết kế sau:
1. **Phương án A:** Lưu toàn bộ giao dịch vào danh sách rồi gọi `sort(reverse=True)[:K]` (Batch Sorting).
2. **Phương án B:** Nạp toàn bộ $N$ giao dịch vào mảng, chạy Floyd's `heapify` tạo Max-Heap trong $O(N)$ rồi gọi `pop()` $K$ lần.
3. **Phương án C:** Duy trì một **Max-Heap giới hạn kích thước $K = 100$** trên luồng.
4. **Phương án D:** Duy trì một **Min-Heap giới hạn kích thước $K = 100$** trên luồng với ngưỡng gác cổng `heap[0]`.

<details>
<summary><strong>Lời giải chi tiết</strong></summary>

### 1. Phân tích định lượng từng phương án

| Phương án | Thời gian tổng thể | Bộ nhớ RAM thực tế ($N=10^9, K=100$) | Độ trễ truy vấn thời gian thực | Đánh giá kỹ thuật |
|:---|:---:|:---:|:---:|:---|
| **A. Batch Sort (`Timsort`)** | $\Theta(N \log N)$ ($\approx 3 \times 10^{10}$ phép so sánh) | $O(N) \approx 10^9 \times 128\text{ B} \approx \mathbf{128\text{ GB}}$ (+ mảng con trỏ 8 GB) | Không hỗ trợ trực tuyến (hoặc $O(N \log N)$ mỗi truy vấn) | **Thất bại (Tràn RAM & Quá chậm):** Vượt quá bộ nhớ máy chủ tiêu chuẩn và không thể cập nhật theo từng mili-giây. |
| **B. Full Max-Heap + $K$ `pop`** | $\Theta(N + K \log N)$ ($\approx 10^9 + 3000$ bước) | $O(N) \approx \mathbf{136\text{ GB}}$ RAM | Chỉ chạy được cuối ngày (*offline batch*) | **Thất bại về bộ nhớ & tính trực tuyến:** Tuy thời gian tiệm cận rất tốt khi dữ liệu đã nằm sẵn trên RAM, nhưng không thể nạp $10^9$ bản ghi của luồng trực tuyến vào một mảng duy nhất. |
| **C. Bounded Max-Heap cỡ $K$** | $O(N \log K)$ | $O(K) \approx 13\text{ KB}$ | — | **SAI THUẬT TOÁN!** Đỉnh Max-Heap giữ phần tử *lớn nhất*; nếu thay thế đỉnh khi gặp phần tử mới, ta vứt mất giao dịch lớn nhất (hoặc nếu thay khi `x < heap[0]`, ta thu được **Top-$K$ nhỏ nhất** chứ không phải lớn nhất!). |
| **D. Bounded Min-Heap cỡ $K$** | Xấu nhất: $O(N \log K)$<br>Kỳ vọng ngẫu nhiên: **$O(N + K \log K \ln N)$** | **$O(K) \approx \mathbf{13\text{ KB}}$** (nằm gọn trọn vẹn trong **L1 CPU Cache**!) | **$O(K \log K)$** ($\approx 700$ phép toán, dưới $5\,\mu\text{s}$) | **TỐI ƯU TUYỆT ĐỐI:** Chuẩn công nghiệp cho hệ thống xử lý luồng (*stream processing*). |

---

### 2. Giải mã hiệu năng vượt trội của Phương án D trong thực tế (Phân tích trường hợp trung bình)

Trong Phương án D, gốc `min_heap[0]` lưu giao dịch **nhỏ nhất trong nhóm 100 giao dịch lớn nhất hiện tại** (ngưỡng gác cổng *gatekeeper threshold*):
```python
if len(min_heap) < K:
    heapq.heappush(min_heap, entry)
elif entry[0] > min_heap[0][0]:      # O(1) gatekeeper check!
    heapq.heapreplace(min_heap, entry)  # O(log K) <= 7 bước!
```
- **Chi phí trường hợp xấu nhất** (dữ liệu tăng dần nghiêm ngặt — mọi giao dịch mới đều phá kỷ lục): Mỗi giao dịch tốn $\log_2 100 \approx 6.64$ bước vun xuống, tổng cộng $\approx 6.64 \times 10^9$ phép toán với chỉ **$13\text{ KB}$ RAM**.
- **Chi phí kỳ vọng khi luồng giao dịch phân phối ngẫu nhiên độc lập (i.i.d.):** Xác suất để giao dịch thứ $t$ ($t > K$) lọt vào Top-$K$ của $t$ giao dịch đầu tiên chỉ là $\frac{K}{t}$!
  Do đó, tổng số lần thực sự phải gọi `heapreplace` trên cả $N = 10^9$ giao dịch có kỳ vọng bằng:
  $$\mathbb{E}[\text{Replacements}] = \sum_{t=K+1}^{N} \frac{K}{t} = K (H_N - H_K) \approx K \ln\left(\frac{N}{K}\right) = 100 \times \ln(10^7) \approx 100 \times 16.12 \approx \mathbf{1,612\text{ lần!}}$$
  Điều này có nghĩa là trong **hơn 99.9998%** số giao dịch ($999,998,288 / 1,000,000,000$ giao dịch), hệ thống chỉ thực hiện đúng **1 phép so sánh số thực `entry[0] > min_heap[0][0]` trong $O(1)$** (trên dữ liệu nằm sẵn trong L1 Cache) rồi bỏ qua ngay lập tức mà không hề chạm vào cấu trúc Heap!

</details>

---

---

# Phần 3: Cài đặt Cấu trúc Dữ liệu & Thao tác Cốt lõi (Core ADT Operations)

Phần này yêu cầu sinh viên tự cài đặt từ đầu (*from scratch*) các cấu trúc nền tảng của Chương 7 mà **không gọi `heapq`**, nhằm nắm vững hoàn toàn cơ chế ánh xạ chỉ số mảng 0-based, vun lên, vun xuống, xây dựng Heap tuyến tính và ánh xạ chỉ mục hai chiều.

---

## Bài C01. Thiết kế Binary Min-Heap & Max-Heap từ đầu (Design Binary Heap from Scratch)

- **Mức độ:** 🟡 Medium (Nền tảng cốt lõi)
- **Nền tảng:** GeeksforGeeks
- **Đường dẫn thực hành:**
  - [GeeksforGeeks – Operations on Binary Min Heap](https://www.geeksforgeeks.org/problems/operations-on-binary-min-heap/1)
  - [GeeksforGeeks – Building Heap from Array](https://www.geeksforgeeks.org/problems/building-heap-from-array/1)

### Mô tả bài toán
Hãy thiết kế hai lớp `BinaryMinHeap` và `BinaryMaxHeap` dựa trên mảng động 0-based của Python (không sử dụng mô-đun `heapq`), hỗ trợ đầy đủ các thao tác cốt lõi sau:
1. `__init__(items=None)`: Nếu `items` được truyền vào, xây dựng Heap ngay tại chỗ bằng thuật toán **Floyd's Bottom-Up `heapify`** trong thời gian **$O(n)$**.
2. `push(val)`: Chèn phần tử `val` vào Heap trong thời gian $O(\log n)$.
3. `pop()`: Trích xuất và trả về phần tử cực trị ở gốc (`min` hoặc `max`) trong thời gian $O(\log n)$; ném `IndexError` nếu Heap rỗng.
4. `peek()`: Xem phần tử ở gốc trong thời gian $O(1)$ mà không xóa.
5. `delete_at(idx)`: Xóa phần tử nằm tại chỉ số mảng `idx` bất kỳ ($0 \le \text{idx} < n$) và khôi phục bất biến Heap trong thời gian **$O(\log n)$**.

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thiết kế
- Cả `BinaryMinHeap` và `BinaryMaxHeap` dùng chung công thức chỉ số 0-based: `parent = (i - 1) // 2`, `left = 2 * i + 1`, `right = 2 * i + 2`.
- Trong `delete_at(idx)`: nếu `idx == len(_data) - 1`, ta chỉ cần `pop()` phần tử cuối trong $O(1)$. Nếu `idx < len(_data) - 1`, ta ghi đè `_data[idx] = _data.pop()` rồi **kiểm tra cả hai hướng**: nếu phần tử thay thế vi phạm quan hệ với nút cha thì gọi `_sift_up(idx)`, ngược lại gọi `_sift_down(idx)`.

```python
from typing import Generic, Iterable, Optional, TypeVar

T = TypeVar("T")


class BinaryMinHeap(Generic[T]):
    """Cài đặt Binary Min-Heap 0-based từ đầu không dùng heapq."""

    def __init__(self, items: Optional[Iterable[T]] = None) -> None:
        self._data: list[T] = list(items) if items is not None else []
        if len(self._data) > 1:
            self.heapify()

    def __len__(self) -> int:
        return len(self._data)

    def is_empty(self) -> bool:
        return len(self._data) == 0

    def peek(self) -> T:
        if not self._data:
            raise IndexError("peek từ Min-Heap rỗng")
        return self._data[0]

    def push(self, val: T) -> None:
        self._data.append(val)
        self._sift_up(len(self._data) - 1)

    def pop(self) -> T:
        if not self._data:
            raise IndexError("pop từ Min-Heap rỗng")
        min_val = self._data[0]
        last_val = self._data.pop()
        if self._data:
            self._data[0] = last_val
            self._sift_down(0)
        return min_val

    def delete_at(self, idx: int) -> T:
        """Xóa phần tử tại chỉ số idx bất kỳ trong O(log n)."""
        n = len(self._data)
        if idx < 0 or idx >= n:
            raise IndexError("Chỉ số idx nằm ngoài phạm vi Min-Heap")
        removed = self._data[idx]
        last_val = self._data.pop()
        if idx < n - 1:
            self._data[idx] = last_val
            parent = (idx - 1) // 2
            if idx > 0 and self._data[idx] < self._data[parent]:
                self._sift_up(idx)
            else:
                self._sift_down(idx)
        return removed

    def heapify(self) -> None:
        """Thuật toán Floyd xây dựng Min-Heap từ dưới lên trong O(n)."""
        n = len(self._data)
        for i in range((n // 2) - 1, -1, -1):
            self._sift_down(i)

    def _sift_up(self, idx: int) -> None:
        while idx > 0:
            parent = (idx - 1) // 2
            if self._data[idx] < self._data[parent]:
                self._data[idx], self._data[parent] = self._data[parent], self._data[idx]
                idx = parent
            else:
                break

    def _sift_down(self, idx: int) -> None:
        n = len(self._data)
        while True:
            smallest = idx
            left = 2 * idx + 1
            right = 2 * idx + 2
            if left < n and self._data[left] < self._data[smallest]:
                smallest = left
            if right < n and self._data[right] < self._data[smallest]:
                smallest = right
            if smallest != idx:
                self._data[idx], self._data[smallest] = self._data[smallest], self._data[idx]
                idx = smallest
            else:
                break


class BinaryMaxHeap(Generic[T]):
    """Cài đặt Binary Max-Heap 0-based từ đầu không dùng heapq."""

    def __init__(self, items: Optional[Iterable[T]] = None) -> None:
        self._data: list[T] = list(items) if items is not None else []
        if len(self._data) > 1:
            self.heapify()

    def __len__(self) -> int:
        return len(self._data)

    def is_empty(self) -> bool:
        return len(self._data) == 0

    def peek(self) -> T:
        if not self._data:
            raise IndexError("peek từ Max-Heap rỗng")
        return self._data[0]

    def push(self, val: T) -> None:
        self._data.append(val)
        self._sift_up(len(self._data) - 1)

    def pop(self) -> T:
        if not self._data:
            raise IndexError("pop từ Max-Heap rỗng")
        max_val = self._data[0]
        last_val = self._data.pop()
        if self._data:
            self._data[0] = last_val
            self._sift_down(0)
        return max_val

    def delete_at(self, idx: int) -> T:
        """Xóa phần tử tại chỉ số idx bất kỳ trong O(log n)."""
        n = len(self._data)
        if idx < 0 or idx >= n:
            raise IndexError("Chỉ số idx nằm ngoài phạm vi Max-Heap")
        removed = self._data[idx]
        last_val = self._data.pop()
        if idx < n - 1:
            self._data[idx] = last_val
            parent = (idx - 1) // 2
            if idx > 0 and self._data[idx] > self._data[parent]:
                self._sift_up(idx)
            else:
                self._sift_down(idx)
        return removed

    def heapify(self) -> None:
        """Thuật toán Floyd xây dựng Max-Heap từ dưới lên trong O(n)."""
        n = len(self._data)
        for i in range((n // 2) - 1, -1, -1):
            self._sift_down(i)

    def _sift_up(self, idx: int) -> None:
        while idx > 0:
            parent = (idx - 1) // 2
            if self._data[idx] > self._data[parent]:
                self._data[idx], self._data[parent] = self._data[parent], self._data[idx]
                idx = parent
            else:
                break

    def _sift_down(self, idx: int) -> None:
        n = len(self._data)
        while True:
            largest = idx
            left = 2 * idx + 1
            right = 2 * idx + 2
            if left < n and self._data[left] > self._data[largest]:
                largest = left
            if right < n and self._data[right] > self._data[largest]:
                largest = right
            if largest != idx:
                self._data[idx], self._data[largest] = self._data[largest], self._data[idx]
                idx = largest
            else:
                break
```

- **Độ phức tạp thời gian:** `peek`: $O(1)$; `push`, `pop`, `delete_at`: $O(\log n)$; `heapify` / khởi tạo từ mảng có sẵn: $\Theta(n)$.
- **Bộ nhớ phụ:** $O(1)$ ngoài mảng lưu trữ dữ liệu `_data`.

</details>

---

## Bài C02. Cài đặt Thuật toán Sắp xếp Vun đống Tại chỗ (In-Place Heap Sort)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 912 | GfG: Heap Sort
- **Đường dẫn thực hành:**
  - [LeetCode #912 – Sort an Array](https://leetcode.com/problems/sort-an-array/)
  - [GeeksforGeeks – Heap Sort](https://www.geeksforgeeks.org/problems/heap-sort/1)

### Mô tả bài toán
Cho một mảng số nguyên `nums` gồm $n$ phần tử, hãy sắp xếp mảng theo thứ tự **tăng dần** bằng thuật toán **In-Place Heap Sort** đạt độ phức tạp thời gian $\Theta(n \log n)$ trong mọi trường hợp (tốt nhất, trung bình và xấu nhất với khóa phân biệt) và sử dụng **đúng $O(1)$ bộ nhớ phụ** (khử hoàn toàn đệ quy để không tiêu tốn $O(\log n)$ ngăn xếp lời gọi hàm).

**Ví dụ:**
```text
Đầu vào: nums = [5, 1, 1, 2, 0, 0, -4, 9]
Đầu ra:  [-4, 0, 0, 1, 1, 2, 5, 9]
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
1. **Tối ưu phép gán trong `_sift_down_max` (Floyd's hole/shift optimization hoặc iterative swap):** Cài đặt hàm `_sift_down_max(nums, start, end)` bằng vòng lặp `while` thuần túy trên nửa khoảng `[0, end)`.
2. **Pha 1 ($O(n)$):** Vun xuống từ nút trong cuối cùng `(n // 2) - 1` lùi về `0` để biến toàn bộ `nums` thành Max-Heap.
3. **Pha 2 ($O(n \log n)$):** Lặp `end` từ `n - 1` lùi về `1`, hoán đổi `nums[0]` (cực đại hiện tại) với `nums[end]`, rồi gọi `_sift_down_max(nums, 0, end)` để khôi phục Max-Heap trên tiền tố giảm dần.

```python
def _sift_down_max(nums: list[int], start: int, end: int) -> None:
    """Vun xuống bằng vòng lặp trên vùng Max-Heap nums[0 .. end - 1] với O(1) bộ nhớ."""
    root = start
    while True:
        left = 2 * root + 1
        if left >= end:
            break
        largest = left
        right = left + 1
        if right < end and nums[right] > nums[left]:
            largest = right
        if nums[largest] > nums[root]:
            nums[root], nums[largest] = nums[largest], nums[root]
            root = largest
        else:
            break


def heapSort(nums: list[int]) -> list[int]:
    """Sắp xếp mảng tăng dần tại chỗ bằng Heap Sort trong O(n log n) thời gian, O(1) bộ nhớ."""
    n = len(nums)
    if n <= 1:
        return nums

    # Pha 1: Xây dựng Max-Heap từ dưới lên trong O(n)
    for i in range((n // 2) - 1, -1, -1):
        _sift_down_max(nums, i, n)

    # Pha 2: Trích xuất liên tiếp cực đại về cuối mảng trong O(n log n)
    for end in range(n - 1, 0, -1):
        nums[0], nums[end] = nums[end], nums[0]
        _sift_down_max(nums, 0, end)

    return nums
```

- **Độ phức tạp thời gian:** $T(n) = O(n) + \sum_{k=1}^{n-1} O(\log k) = O(n \log n)$ được bảo chứng trong cả trường hợp xấu nhất.
- **Bộ nhớ phụ:** $S(n) = O(1)$ nghiêm ngặt (không mảng phụ, không đệ quy).

</details>

---

## Bài C03. Hàng đợi Ưu tiên có Chỉ mục với `update_priority` và `remove(key)` trong $O(\log n)$

- **Mức độ:** 🟡 Medium / 🔴 Hard
- **Nền tảng:** Thiết kế ADT Hệ thống / GeeksforGeeks
- **Đường dẫn thực hành:** [GeeksforGeeks – Indexed Priority Queue with Implementation](https://www.geeksforgeeks.org/indexed-priority-queue-with-implementation/)

### Mô tả bài toán
Hãy cài đặt lớp `IndexedMinPQ` quản lý các định danh duy nhất `key` (có thể băm được, ví dụ mã đỉnh đồ thị hoặc mã lệnh chứng khoán `order_id`) kèm khóa ưu tiên số `priority`, hỗ trợ các thao tác:
1. `push_or_update(key, priority)`: Nếu `key` chưa tồn tại thì chèn mới; nếu đã tồn tại thì cập nhật độ ưu tiên thành `priority` ($O(\log n)$).
2. `peek() -> tuple[Any, float]`: Trả về `(key, priority)` có độ ưu tiên nhỏ nhất ($O(1)$).
3. `pop() -> tuple[Any, float]`: Xóa và trả về `(key, priority)` nhỏ nhất ($O(\log n)$).
4. `update_priority(key, new_priority)`: Thay đổi khóa ưu tiên của `key` hiện có (cả trường hợp giảm khóa lẫn tăng khóa) trong $O(\log n)$.
5. `remove(key) -> float`: Xóa trực tiếp một `key` bất kỳ khỏi hàng đợi và trả về độ ưu tiên cũ của nó trong **$O(\log n)$**.
6. `get_priority(key) -> float` và `__contains__(key) -> bool` trong **$O(1)$**.

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thiết kế
- Duy trì mảng `_heap: list[tuple[float, Any]]` lưu `(priority, key)` và từ điển `_pos: dict[Any, int]` lưu vị trí `idx` hiện tại của từng `key` trong `_heap`.
- Đóng gói mọi phép đổi chỗ vào phương thức `_swap(i, j)` để luôn cập nhật đồng thời `_pos`.
- Trong `remove(key)`, sau khi đổi chỗ phần tử tại `idx` với phần tử cuối cùng và cắt đuôi `_heap.pop()`, nếu `idx < len(_heap)` (tức `key` bị xóa không phải phần tử cuối mảng), ta gọi cả `_sift_up(idx)` và `_sift_down(idx)` (chỉ tối đa một trong hai hàm thực sự di chuyển nút) để xử lý triệt để mọi trường hợp phần tử thay thế nhỏ hơn cha hoặc lớn hơn con.

```python
from typing import Any


class IndexedMinPQ:
    """Hàng đợi ưu tiên cực tiểu có chỉ mục hỗ trợ cập nhật và xóa khóa bất kỳ trong O(log n)."""

    def __init__(self) -> None:
        self._heap: list[tuple[float, Any]] = []
        self._pos: dict[Any, int] = {}

    def __len__(self) -> int:
        return len(self._heap)

    def __contains__(self, key: Any) -> bool:
        return key in self._pos

    def is_empty(self) -> bool:
        return len(self._heap) == 0

    def get_priority(self, key: Any) -> float:
        if key not in self._pos:
            raise KeyError(f"Khóa {key!r} không tồn tại trong IndexedMinPQ")
        return self._heap[self._pos[key]][0]

    def peek(self) -> tuple[Any, float]:
        if not self._heap:
            raise IndexError("peek từ IndexedMinPQ rỗng")
        priority, key = self._heap[0]
        return key, priority

    def push_or_update(self, key: Any, priority: float) -> None:
        if key in self._pos:
            self.update_priority(key, priority)
            return
        idx = len(self._heap)
        self._heap.append((priority, key))
        self._pos[key] = idx
        self._sift_up(idx)

    def update_priority(self, key: Any, new_priority: float) -> None:
        if key not in self._pos:
            raise KeyError(f"Khóa {key!r} không tồn tại trong IndexedMinPQ")
        idx = self._pos[key]
        old_priority, _ = self._heap[idx]
        self._heap[idx] = (new_priority, key)
        if new_priority < old_priority:
            self._sift_up(idx)
        elif new_priority > old_priority:
            self._sift_down(idx)

    def pop(self) -> tuple[Any, float]:
        if not self._heap:
            raise IndexError("pop từ IndexedMinPQ rỗng")
        min_priority, min_key = self._heap[0]
        self.remove(min_key)
        return min_key, min_priority

    def remove(self, key: Any) -> float:
        """Xóa một khóa bất kỳ khỏi hàng đợi ưu tiên trong O(log n)."""
        if key not in self._pos:
            raise KeyError(f"Khóa {key!r} không tồn tại trong IndexedMinPQ")
        idx = self._pos[key]
        last_idx = len(self._heap) - 1
        removed_priority, _ = self._heap[idx]

        if idx != last_idx:
            self._swap(idx, last_idx)

        self._heap.pop()
        del self._pos[key]

        if idx < len(self._heap):
            self._sift_up(idx)
            self._sift_down(idx)

        return removed_priority

    def _swap(self, i: int, j: int) -> None:
        self._heap[i], self._heap[j] = self._heap[j], self._heap[i]
        self._pos[self._heap[i][1]] = i
        self._pos[self._heap[j][1]] = j

    def _sift_up(self, idx: int) -> None:
        while idx > 0:
            parent = (idx - 1) // 2
            if self._heap[idx][0] < self._heap[parent][0]:
                self._swap(idx, parent)
                idx = parent
            else:
                break

    def _sift_down(self, idx: int) -> None:
        n = len(self._heap)
        while True:
            smallest = idx
            left = 2 * idx + 1
            right = 2 * idx + 2
            if left < n and self._heap[left][0] < self._heap[smallest][0]:
                smallest = left
            if right < n and self._heap[right][0] < self._heap[smallest][0]:
                smallest = right
            if smallest != idx:
                self._swap(idx, smallest)
                idx = smallest
            else:
                break
```

- **Độ phức tạp thời gian:**
  - `peek`, `__contains__`, `get_priority`, `__len__`: $O(1)$ trung bình.
  - `push_or_update`, `update_priority`, `remove`, `pop`: $O(\log n)$.
- **Bộ nhớ lưu trữ:** $O(n)$ cho đúng $n$ khóa đang hoạt động (không phát sinh bản ghi rác).

</details>

---

---

# Phần 4: Bài tập Lập trình Cơ bản – Easy Level

## Bài 01. Phần tử Lớn thứ $K$ trên Luồng Dữ liệu (Kth Largest Element in a Stream)

- **Mức độ:** 🟢 Easy
- **Mã bài:** LeetCode 703 | GfG: Kth largest element in a stream
- **Đường dẫn thực hành:** [LeetCode #703](https://leetcode.com/problems/kth-largest-element-in-a-stream/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/kth-largest-element-in-a-stream2220/1)

### Mô tả bài toán
Thiết kế lớp `KthLargest` để liên tục theo dõi điểm số thi tuyển **cao thứ $k$** trên một luồng điểm số thời gian thực:
- `KthLargest(k: int, nums: list[int])`: Khởi tạo bộ theo dõi với số nguyên $k$ và danh sách điểm ban đầu `nums` (có thể chứa ít hơn, bằng, hoặc nhiều hơn $k$ phần tử; đề bài đảm bảo tại thời điểm gọi `add` luôn có ít nhất $k$ phần tử).
- `add(val: int) -> int`: Ghi nhận thêm điểm số mới `val` vào luồng và trả về phần tử lớn thứ $k$ tính đến hiện tại.

**Ví dụ:**
```text
Đầu vào: k = 3, nums = [4, 5, 8, 2]
add(3)  -> 4   (Top 3 hiện tại: [8, 5, 4])
add(5)  -> 5   (Top 3 hiện tại: [8, 5, 5])
add(10) -> 5   (Top 3 hiện tại: [10, 8, 5])
add(9)  -> 8   (Top 3 hiện tại: [10, 9, 8])
add(4)  -> 8   (Top 3 hiện tại: [10, 9, 8])
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
Duy trì một **Min-Heap giới hạn kích thước tối đa $k$** lưu giữ đúng $k$ điểm số cao nhất từng xuất hiện:
- Trong `__init__`: Biến `nums` thành Min-Heap bằng `heapq.heapify` ($O(n)$), sau đó gọi `heappop` cho tới khi kích thước còn không quá $k$.
- Trong `add(val)`:
  - Nếu `len(heap) < k`: đẩy `val` vào bằng `heappush`.
  - Ngược lại, nếu `val > heap[0]`: phần tử nhỏ nhất của Top-$k$ bị loại và thay bằng `val` chỉ trong một bước `heapq.heapreplace(heap, val)`.
  - Nếu `val <= heap[0]`: bỏ qua ngay trong $O(1)$!
- Đỉnh `heap[0]` luôn chính là phần tử lớn thứ $k$.

```python
import heapq


class KthLargest:
    def __init__(self, k: int, nums: list[int]) -> None:
        self.k = k
        self.min_heap = list(nums)
        heapq.heapify(self.min_heap)
        while len(self.min_heap) > k:
            heapq.heappop(self.min_heap)

    def add(self, val: int) -> int:
        if len(self.min_heap) < self.k:
            heapq.heappush(self.min_heap, val)
        elif val > self.min_heap[0]:
            heapq.heapreplace(self.min_heap, val)
        return self.min_heap[0]
```

- **Độ phức tạp thời gian:** Khởi tạo tốn $O(n + \max(0, n - k)\log n)$; mỗi lời gọi `add(val)` tốn $O(\log k)$ trong trường hợp xấu nhất và $O(1)$ khi `val <= heap[0]`.
- **Bộ nhớ phụ:** $O(k)$ sau khi hoàn tất khởi tạo.

</details>

---

## Bài 02. Trọng lượng Viên đá Cuối cùng (Last Stone Weight)

- **Mức độ:** 🟢 Easy
- **Mã bài:** LeetCode 1046 | GfG: Last Stone Weight
- **Đường dẫn thực hành:** [LeetCode #1046](https://leetcode.com/problems/last-stone-weight/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/last-stone-weight/1)

### Mô tả bài toán
Cho mảng số nguyên dương `stones` biểu diễn trọng lượng các viên đá. Ở mỗi lượt, ta chọn ra **hai viên đá nặng nhất** (giả sử có trọng lượng $x$ và $y$ với $x \le y$) rồi đập chúng vào nhau:
- Nếu $x == y$: cả hai viên đá đều vỡ vụn hoàn toàn.
- Nếu $x \ne y$: viên đá nặng $x$ vỡ vụn, còn viên đá nặng $y$ giảm trọng lượng xuống còn $y - x$ và được đặt trở lại đống đá.

Lặp lại cho tới khi còn nhiều nhất 1 viên đá. Trả về trọng lượng viên đá cuối cùng (hoặc `0` nếu không còn viên đá nào).

**Ví dụ:**
```text
Đầu vào: stones = [2, 7, 4, 1, 8, 1]
Đầu ra:  1
Giải thích: Đập (8, 7) -> còn 1 => [2, 4, 1, 1, 1]; đập (4, 2) -> còn 2 => [2, 1, 1, 1];
            đập (2, 1) -> còn 1 => [1, 1, 1]; đập (1, 1) -> hết => còn lại [1].
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
Do `heapq` của Python là Min-Heap, ta đảo dấu toàn bộ trọng lượng thành số âm `max_heap = [-s for s in stones]` rồi gọi `heapq.heapify(max_heap)` trong $O(n)$. Mỗi vòng lặp lấy ra 2 viên nặng nhất `y = -heappop(max_heap)` và `x = -heappop(max_heap)`; nếu `y > x` thì đẩy `-(y - x)` trở lại Heap.

```python
import heapq


def lastStoneWeight(stones: list[int]) -> int:
    max_heap = [-s for s in stones]
    heapq.heapify(max_heap)

    while len(max_heap) > 1:
        y = -heapq.heappop(max_heap)  # Viên nặng nhất
        x = -heapq.heappop(max_heap)  # Viên nặng thứ nhì
        if y != x:
            heapq.heappush(max_heap, -(y - x))

    return -max_heap[0] if max_heap else 0
```

- **Độ phức tạp thời gian:** $T(n) = O(n \log n)$ (`heapify` mất $O(n)$, tối đa $n - 1$ vòng va chạm, mỗi vòng mất $O(\log n)$).
- **Bộ nhớ phụ:** $S(n) = O(n)$ cho danh sách Heap (hoặc $O(1)$ nếu đảo dấu trực tiếp trên mảng đầu vào `stones`).

</details>

---

## Bài 03. Xếp hạng Tương đối Vận động viên (Relative Ranks)

- **Mức độ:** 🟢 Easy
- **Mã bài:** LeetCode 506 | GfG: Relative Ranks
- **Đường dẫn thực hành:** [LeetCode #506](https://leetcode.com/problems/relative-ranks/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/relative-ranks/)

### Mô tả bài toán
Cho mảng số nguyên `score` gồm $n$ điểm số **đôi một phân biệt** của $n$ vận động viên, trong đó `score[i]` là điểm của vận động viên thứ $i$. Hãy trả về mảng chuỗi `answer` kích thước $n$ ghi danh hiệu xếp hạng từ cao xuống thấp:
- Hạng 1: `"Gold Medal"`
- Hạng 2: `"Silver Medal"`
- Hạng 3: `"Bronze Medal"`
- Hạng $r$ ($r \ge 4$): chuỗi số thứ tự `str(r)` (ví dụ `"4"`, `"5"`, ...).

**Ví dụ:**
```text
Đầu vào: score = [10, 3, 8, 9, 4]
Đầu ra:  ["Gold Medal", "5", "Bronze Medal", "Silver Medal", "4"]
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
Đóng gói từng phần tử thành tuple `(-s, idx)` để mô phỏng Max-Heap theo điểm số mà vẫn bảo toàn chỉ số vị trí gốc `idx`. Gọi `heapq.heapify` trong $O(n)$, sau đó trích xuất tuần tự từ hạng `1` đến hạng `n` và điền trực tiếp nhãn danh hiệu vào `result[idx]`.

```python
import heapq

MEDALS = ("Gold Medal", "Silver Medal", "Bronze Medal")


def findRelativeRanks(score: list[int]) -> list[str]:
    n = len(score)
    max_heap = [(-s, idx) for idx, s in enumerate(score)]
    heapq.heapify(max_heap)

    result = [""] * n
    for rank in range(1, n + 1):
        _, idx = heapq.heappop(max_heap)
        if rank <= 3:
            result[idx] = MEDALS[rank - 1]
        else:
            result[idx] = str(rank)
    return result
```

- **Độ phức tạp thời gian:** $T(n) = O(n \log n)$.
- **Bộ nhớ phụ:** $S(n) = O(n)$.

</details>

---

## Bài 04. Lấy Quà từ Đống Giàu Nhất & Chi phí Nối Dây Tối thiểu (Take Gifts / Minimum Cost of Ropes)

- **Mức độ:** 🟢 Easy
- **Mã bài:** LeetCode 2558 & GeeksforGeeks Minimum Cost of Ropes
- **Đường dẫn thực hành:**
  - [LeetCode #2558 – Take Gifts From the Richest Pile](https://leetcode.com/problems/take-gifts-from-the-richest-pile/)
  - [GeeksforGeeks – Minimum Cost of Ropes](https://www.geeksforgeeks.org/problems/minimum-cost-of-ropes-1587115620/1)

### Mô tả bài toán
Hai bài toán tham lam kinh điển minh họa thao tác **trích xuất cực trị rồi đẩy kết quả biến đổi trở lại Heap**:
- **Biến thể A (LeetCode #2558 – Take Gifts From the Richest Pile):** Cho mảng `gifts` biểu diễn số món quà trong các đống quà và số nguyên `k`. Trong mỗi giây (lặp `k` lần), chọn đống có **nhiều quà nhất** có số lượng $g$ và để lại đúng $\lfloor \sqrt{g} \rfloor$ món quà (lấy đi phần còn lại). Trả về tổng số quà còn lại trên tất cả các đống sau `k` giây.
- **Biến thể B (GfG – Minimum Cost of Ropes):** Cho mảng `ropes` chứa chiều dài của $n$ sợi dây. Chi phí để nối hai sợi dây dài $a$ và $b$ bằng $a + b$ (tạo thành một sợi dây mới dài $a + b$). Hãy tìm tổng chi phí nhỏ nhất để nối toàn bộ $n$ sợi dây thành một sợi dây duy nhất.

**Ví dụ:**
```text
Biến thể A: gifts = [25, 64, 9, 4, 100], k = 4  -> Đầu ra: 29  (còn lại [5, 8, 9, 4, 3])
Biến thể B: ropes = [4, 3, 2, 6]                -> Đầu ra: 29  (nối 2+3=5; 4+5=9; 6+9=15 -> 5+9+15 = 29)
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Cả hai biến thể)</strong></summary>

### Phân tích thuật toán
- **Biến thể A:** Dùng Max-Heap (đảo dấu âm) khởi tạo bằng `heapify` trong $O(n)$. Ở mỗi bước, nếu đỉnh đã bằng `-1` (tức đống lớn nhất chỉ còn `1` món quà thì $\lfloor \sqrt{1} \rfloor = 1$), dừng sớm ngay lập tức! Ngược lại, dùng `math.isqrt(-max_heap[0])` (căn bậc hai nguyên chính xác tuyệt đối, tránh sai số dấu phẩy động cho số lớn) và cập nhật trong 1 bước bằng `heapq.heapreplace`.
- **Biến thể B (Nguyên lý cây mã Huffman):** Để tối thiểu hóa tổng chi phí tích lũy, những sợi dây được gộp sớm sẽ được cộng lặp lại nhiều lần ở các bước nối sau; do đó chiến lược tham lam tối ưu là luôn nối **hai sợi dây ngắn nhất hiện có** bằng **Min-Heap**.

```python
import heapq
import math


def pickGifts(gifts: list[int], k: int) -> int:
    """Biến thể A (LeetCode #2558): O(n + k log n) thời gian."""
    max_heap = [-g for g in gifts]
    heapq.heapify(max_heap)

    for _ in range(k):
        if max_heap[0] == -1:  # Cắt tỉa dừng sớm khi mọi đống đều <= 1
            break
        richest = -max_heap[0]
        heapq.heapreplace(max_heap, -math.isqrt(richest))

    return -sum(max_heap)


def minCostOfRopes(ropes: list[int]) -> int:
    """Biến thể B (GfG Minimum Cost of Ropes): O(n log n) thời gian."""
    if len(ropes) <= 1:
        return 0

    min_heap = list(ropes)
    heapq.heapify(min_heap)

    total_cost = 0
    while len(min_heap) > 1:
        first = heapq.heappop(min_heap)
        second = heapq.heappop(min_heap)
        merged = first + second
        total_cost += merged
        heapq.heappush(min_heap, merged)

    return total_cost
```

- **Độ phức tạp thời gian:** Biến thể A tốn $O(n + k \log n)$; Biến thể B tốn $O(n \log n)$.
- **Bộ nhớ phụ:** $O(n)$ cho danh sách Heap.

</details>

---

## Bài 05. Kiểm tra Mảng có Biểu diễn Binary Max-Heap hay không (Does Array Represent Heap)

- **Mức độ:** 🟢 Easy
- **Nền tảng:** GeeksforGeeks
- **Đường dẫn thực hành:** [GeeksforGeeks – Does array represent Heap](https://www.geeksforgeeks.org/problems/does-array-represent-heap4345/1)

### Mô tả bài toán
Cho mảng số nguyên `arr` gồm $n$ phần tử (đánh chỉ số từ `0`). Hãy kiểm tra xem mảng `arr` có biểu diễn một **Binary Max-Heap** hợp lệ hay không. Trả về `True` nếu hợp lệ, ngược lại trả về `False`.

**Ví dụ:**
```text
Đầu vào 1: arr = [90, 15, 10, 7, 12, 2]       -> Đầu ra: True
Đầu vào 2: arr = [9, 15, 10, 7, 12, 11]       -> Đầu ra: False (vì arr[0]=9 < arr[1]=15)
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
- Một mảng kích thước $n$ tự động thỏa mãn **Tính chất Cấu trúc** (cây nhị phân hoàn chỉnh điền liên tục từ `0` đến `n - 1`).
- Để kiểm tra **Tính chất Thứ tự Max-Heap**, ta **chỉ cần duyệt qua các nút trong** từ `i = 0` đến `(n // 2) - 1` (tiết kiệm một nửa vòng lặp vì $\lceil n / 2 \rceil$ nút lá không có nút con!):
  - Mọi nút trong `i` chắc chắn có con trái `left = 2 * i + 1 < n`: kiểm tra nếu `arr[left] > arr[i]` thì trả về `False`.
  - Con phải `right = 2 * i + 2`: nếu `right < n` và `arr[right] > arr[i]` thì trả về `False`.

```python
def isMaxHeap(arr: list[int]) -> bool:
    n = len(arr)
    for i in range(n // 2):
        left = 2 * i + 1
        right = 2 * i + 2
        if arr[left] > arr[i]:
            return False
        if right < n and arr[right] > arr[i]:
            return False
    return True
```

- **Độ phức tạp thời gian:** $T(n) = O(n)$ (chỉ kiểm tra đúng $\lfloor n / 2 \rfloor$ nút trong, tối đa $n - 1$ phép so sánh khóa).
- **Bộ nhớ phụ:** $S(n) = O(1)$.

</details>

---

## Bài 06. $K$ Hàng Yếu nhất trong Ma trận & Xóa Giá trị Lớn nhất mỗi Hàng (Matrix Heap Problems)

- **Mức độ:** 🟢 Easy
- **Mã bài:** LeetCode 1337 & LeetCode 2500
- **Đường dẫn thực hành:**
  - [LeetCode #1337 – The K Weakest Rows in a Matrix](https://leetcode.com/problems/the-k-weakest-rows-in-a-matrix/)
  - [LeetCode #2500 – Delete Greatest Value in Each Row](https://leetcode.com/problems/delete-greatest-value-in-each-row/)

### Mô tả bài toán
- **Biến thể A (LeetCode #1337 – The K Weakest Rows in a Matrix):** Cho ma trận nhị phân `mat` kích thước $m \times n$ gồm các số `1` (binh lính, luôn đứng dồn hết về bên trái) và các số `0` (dân thường, đứng bên phải). Hàng $i$ được coi là **yếu hơn** hàng $j$ nếu số binh lính ở hàng $i$ ít hơn hàng $j$, hoặc số binh lính bằng nhau nhưng $i < j$. Hãy trả về danh sách chỉ số của **$k$ hàng yếu nhất** theo thứ tự từ yếu nhất trở đi.
- **Biến thể B (LeetCode #2500 – Delete Greatest Value in Each Row):** Cho ma trận số nguyên dương `grid` kích thước $m \times n$. Lặp cho tới khi ma trận rỗng: ở mỗi lượt, xóa phần tử lớn nhất khỏi từng hàng và cộng giá trị lớn nhất trong số các phần tử vừa bị xóa ở lượt đó vào tổng điểm. Trả về tổng điểm cuối cùng.

**Ví dụ (Biến thể A):**
```text
mat = [[1,1,0,0,0],
       [1,1,1,1,0],
       [1,0,0,0,0],
       [1,1,0,0,0],
       [1,1,1,1,1]], k = 3
Đầu ra: [2, 0, 3]   (số lính từng hàng: hàng 2 có 1, hàng 0 có 2, hàng 3 có 2, hàng 1 có 4, hàng 4 có 5)
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Cả hai biến thể)</strong></summary>

### Phân tích thuật toán
- **Biến thể A ($O(m(\log n + \log k))$):**
  1. Vì mỗi hàng có dạng `[1, 1, ..., 1, 0, ..., 0]`, ta dùng **Tìm kiếm nhị phân** để đếm số lượng số `1` trong thời gian $O(\log n)$ thay vì `sum(row)` mất $O(n)$.
  2. Ta cần tìm **$k$ cặp `(soldiers, row_idx)` nhỏ nhất** $\implies$ Duy trì một **Max-Heap giới hạn kích thước $k$** lưu `(-soldiers, -row_idx)`. Khi kết thúc, pop các phần tử ra và đảo ngược danh sách để được thứ tự từ yếu nhất đến mạnh dần.
- **Biến thể B ($O(m \cdot n \log n)$):** Biến từng hàng thành Max-Heap (qua đảo dấu + `heapify` mất $O(n)$ mỗi hàng), sau đó qua $n$ lượt, mỗi lượt gọi `heappop` trên cả $m$ hàng để lấy cực đại của lượt đó.

```python
import heapq


def _count_soldiers(row: list[int]) -> int:
    """Đếm số lượng số 1 đứng đầu hàng bằng Binary Search trong O(log n)."""
    lo, hi = 0, len(row)
    while lo < hi:
        mid = (lo + hi) // 2
        if row[mid] == 1:
            lo = mid + 1
        else:
            hi = mid
    return lo


def kWeakestRows(mat: list[list[int]], k: int) -> list[int]:
    """Biến thể A (LeetCode #1337): O(m * (log n + log k)) thời gian, O(k) bộ nhớ Heap."""
    max_heap: list[tuple[int, int]] = []  # (-soldiers, -row_idx)
    for row_idx, row in enumerate(mat):
        entry = (-_count_soldiers(row), -row_idx)
        if len(max_heap) < k:
            heapq.heappush(max_heap, entry)
        elif entry > max_heap[0]:
            heapq.heapreplace(max_heap, entry)

    result: list[int] = []
    while max_heap:
        _, neg_idx = heapq.heappop(max_heap)
        result.append(-neg_idx)
    result.reverse()
    return result


def deleteGreatestValue(grid: list[list[int]]) -> int:
    """Biến thể B (LeetCode #2500): Dùng Max-Heap cho từng hàng trong O(m * n log n)."""
    row_heaps = [[-val for val in row] for row in grid]
    for h in row_heaps:
        heapq.heapify(h)

    ans = 0
    cols = len(grid[0])
    for _ in range(cols):
        round_max = 0
        for h in row_heaps:
            val = -heapq.heappop(h)
            if val > round_max:
                round_max = val
        ans += round_max
    return ans
```

- **Độ phức tạp thời gian:** Biến thể A đạt $O(m (\log n + \log k))$ (nhanh hơn hẳn $O(m \cdot n + m \log m)$ khi $n$ và $m$ lớn); Biến thể B đạt $O(m \cdot n \log n)$.
- **Bộ nhớ phụ:** Biến thể A chỉ dùng $O(k)$ bộ nhớ Heap; Biến thể B dùng $O(m \cdot n)$.

</details>

---

---

# Phần 5: Bài tập Lập trình Trung bình & Nâng cao – Medium / Hard Level

## Bài 07. Phần tử Lớn thứ $K$ trong Mảng (Kth Largest Element in an Array)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 215 | GfG: K largest elements
- **Đường dẫn thực hành:** [LeetCode #215](https://leetcode.com/problems/kth-largest-element-in-an-array/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/k-largest-elements4206/1)

### Mô tả bài toán
Cho mảng số nguyên chưa sắp xếp `nums` và số nguyên $k$ ($1 \le k \le \text{len}(\text{nums})$). Hãy tìm phần tử **lớn thứ $k$** trong mảng theo thứ tự sắp xếp (lưu ý: đây là phần tử đứng ở vị trí thứ $k$ từ lớn xuống nhỏ, không phải phần tử phân biệt lớn thứ $k$). Yêu cầu giải quyết bài toán mà **không sắp xếp toàn bộ mảng**.

**Ví dụ:**
```text
Đầu vào 1: nums = [3, 2, 1, 5, 6, 4], k = 2             -> Đầu ra: 5
Đầu vào 2: nums = [3, 2, 3, 1, 2, 4, 5, 5, 6], k = 4    -> Đầu ra: 4
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
Khởi tạo một **Min-Heap cố định kích thước $k$** từ $k$ phần tử đầu tiên `nums[:k]` bằng `heapq.heapify` trong $O(k)$. Sau đó duyệt qua $n - k$ phần tử còn lại:
- Mỗi phần tử `x` được so sánh trực tiếp với ngưỡng gác cổng `min_heap[0]` trong $O(1)$.
- Chỉ khi `x > min_heap[0]`, ta mới trục xuất `min_heap[0]` và đưa `x` vào qua `heapq.heapreplace(min_heap, x)` tốn $O(\log k)$.
- Kết thúc vòng lặp, `min_heap` chứa chính xác $k$ phần tử lớn nhất của mảng, và phần tử nhỏ nhất trong nhóm đó — `min_heap[0]` — chính là phần tử lớn thứ $k$!

*(Ghi chú kỹ thuật: Phương pháp Min-Heap cỡ $k$ không bị suy biến $\Theta(n^2)$ trên mảng có hàng trăm nghìn phần tử trùng nhau như Quickselect phân hoạch 2 nhánh đơn giản, và chỉ tốn $O(k)$ bộ nhớ phụ mà không làm thay đổi mảng đầu vào `nums`).*

```python
import heapq


def findKthLargest(nums: list[int], k: int) -> int:
    min_heap = nums[:k]
    heapq.heapify(min_heap)

    for x in nums[k:]:
        if x > min_heap[0]:
            heapq.heapreplace(min_heap, x)

    return min_heap[0]
```

- **Độ phức tạp thời gian:** $T(n, k) = O(k + (n - k) \log k) = O(n \log k)$.
- **Bộ nhớ phụ:** $S(k) = O(k)$.

</details>

---

## Bài 08. Top $K$ Phần tử Xuất hiện Nhiều nhất (Top K Frequent Elements)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 347 | GfG: Top K Frequent Elements in Array
- **Đường dẫn thực hành:** [LeetCode #347](https://leetcode.com/problems/top-k-frequent-elements/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/top-k-frequent-elements-in-array/1)

### Mô tả bài toán
Cho mảng số nguyên `nums` và số nguyên `k`, hãy trả về `k` phần tử có tần suất xuất hiện cao nhất (kết quả có thể trả về theo bất kỳ thứ tự nào; đề bài đảm bảo đáp án là duy nhất). Yêu cầu độ phức tạp thời gian phải **tốt hơn $O(n \log n)$**.

**Ví dụ:**
```text
Đầu vào: nums = [1, 1, 1, 2, 2, 3], k = 2
Đầu ra:  [1, 2]
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
Kết hợp hai cấu trúc dữ liệu bổ trợ hoàn hảo cho nhau:
1. **Pha 1 – Gom tần suất bằng Bảng băm (`collections.Counter`):** Quét một lượt qua `nums` để tạo ánh xạ `num -> freq` trong thời gian tuyến tính $O(n)$ với $u \le n$ khóa phân biệt.
2. **Pha 2 – Lọc Top-$k$ bằng Min-Heap kích thước $k$:** Duyệt qua $u$ cặp `(num, freq)`:
   - Nếu `k == u`, trả về ngay toàn bộ khóa trong $O(n)$!
   - Ngược lại, duy trì Min-Heap kích thước $k$ lưu cặp `(freq, num)`. Mỗi khi `freq > min_heap[0][0]`, gọi `heapreplace`. Tổng chi phí Pha 2 chỉ là $O(u \log k)$, nhỏ hơn nghiêm ngặt $O(n \log n)$ khi $k < n$.

```python
from collections import Counter
import heapq


def topKFrequent(nums: list[int], k: int) -> list[int]:
    freq_map = Counter(nums)
    if k >= len(freq_map):
        return list(freq_map.keys())

    min_heap: list[tuple[int, int]] = []
    for num, freq in freq_map.items():
        if len(min_heap) < k:
            heapq.heappush(min_heap, (freq, num))
        elif freq > min_heap[0][0]:
            heapq.heapreplace(min_heap, (freq, num))

    return [num for _, num in min_heap]
```

- **Độ phức tạp thời gian:** $T(n, k) = O(n + u \log k) \le O(n \log k)$ (trong đó $u$ là số phần tử phân biệt).
- **Bộ nhớ phụ:** $S(u, k) = O(u + k) = O(u)$.

</details>

---

## Bài 09. $K$ Điểm Gần Gốc Tọa độ Nhất (K Closest Points to Origin)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 973 | GfG: K Closest Points to Origin
- **Đường dẫn thực hành:** [LeetCode #973](https://leetcode.com/problems/k-closest-points-to-origin/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/k-closest-points-to-origin--172242/1)

### Mô tả bài toán
Cho danh sách `points` trên mặt phẳng tọa độ Oxy, trong đó `points[i] = [x_i, y_i]`, và một số nguyên $k$. Hãy trả về **$k$ điểm có khoảng cách Euclid gần gốc tọa độ $(0, 0)$ nhất** (có thể trả về theo thứ tự bất kỳ).

**Ví dụ:**
```text
Đầu vào: points = [[3, 3], [5, -1], [-2, 4]], k = 2
Đầu ra:  [[3, 3], [-2, 4]]   (bình phương khoảng cách lần lượt là 18, 26, 20 -> chọn 18 và 20)
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
1. **Triệt tiêu phép khai căn dấu phẩy động:** Vì hàm $\sqrt{z}$ đồng biến nghiêm ngặt trên $[0, +\infty)$, ta có $\sqrt{x_1^2 + y_1^2} < \sqrt{x_2^2 + y_2^2} \iff x_1^2 + y_1^2 < x_2^2 + y_2^2$. So sánh trên số nguyên `dist_sq = x*x + y*y` vừa nhanh hơn vừa tránh hoàn toàn sai số làm tròn số thực.
2. **Tìm Top-$k$ NHỎ NHẤT $\implies$ Dùng Max-Heap giới hạn kích thước $k$!**
   - Ta lưu tuple `(-dist_sq, x, y)` trong `max_heap` kích thước tối đa $k$.
   - Đỉnh `max_heap[0]` giữ điểm **xa gốc tọa độ nhất** trong nhóm $k$ ứng viên hiện tại (`-max_heap[0][0]` là khoảng cách ngưỡng).
   - Khi điểm mới có `dist_sq < -max_heap[0][0]` (tương đương `-dist_sq > max_heap[0][0]`), ta trục xuất điểm xa nhất và nạp điểm mới bằng `heapreplace` trong $O(\log k)$.

```python
import heapq


def kClosest(points: list[list[int]], k: int) -> list[list[int]]:
    if k >= len(points):
        return points

    max_heap: list[tuple[int, int, int]] = []
    for x, y in points:
        neg_dist_sq = -(x * x + y * y)
        if len(max_heap) < k:
            heapq.heappush(max_heap, (neg_dist_sq, x, y))
        elif neg_dist_sq > max_heap[0][0]:
            heapq.heapreplace(max_heap, (neg_dist_sq, x, y))

    return [[x, y] for _, x, y in max_heap]
```

- **Độ phức tạp thời gian:** $T(n, k) = O(n \log k)$.
- **Bộ nhớ phụ:** $S(k) = O(k)$.

</details>

---

## Bài 10. Bộ Lập lịch Tác vụ CPU có Thời gian Hồi (Task Scheduler)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 621 | GfG: Task Scheduler
- **Đường dẫn thực hành:** [LeetCode #621](https://leetcode.com/problems/task-scheduler/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/task-scheduler/1)

### Mô tả bài toán
Cho danh sách các tác vụ CPU `tasks` (mỗi tác vụ được biểu diễn bằng một chữ cái in hoa `'A'`–`'Z'`) và một số nguyên không âm `n` biểu diễn **thời gian hồi chiêu** (*cooldown interval*): hai tác vụ **cùng loại** bắt buộc phải cách nhau ít nhất `n` chu kỳ CPU. Trong mỗi chu kỳ, CPU có thể thực thi 1 tác vụ hoặc nghỉ chờ (*idle*). Hãy tính **tổng số chu kỳ CPU tối thiểu** cần thiết để hoàn thành toàn bộ các tác vụ.

**Ví dụ:**
```text
Đầu vào: tasks = ["A", "A", "A", "B", "B", "B"], n = 2
Đầu ra:  8
Giải thích: Lịch chạy tối ưu: A -> B -> idle -> A -> B -> idle -> A -> B (8 chu kỳ).
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
Chiến lược lập lịch tham lam chuẩn mực kết hợp **Max-Heap** và **FIFO Queue (`collections.deque`)**:
1. **Tại sao phải ưu tiên tác vụ còn tần suất lớn nhất?** Nếu trì hoãn các loại tác vụ xuất hiện nhiều nhất về cuối, CPU sẽ bị ép nghỉ chờ (*idle*) hàng loạt giữa các bản sao của cùng một tác vụ đó. Do đó, tại mỗi chu kỳ `time`, trong số các tác vụ **đang sẵn sàng** (không bị khóa hồi chiêu), ta luôn rút từ **Max-Heap** tác vụ còn số lượng nhiều nhất để chạy.
2. **Quản lý thời gian hồi chiêu bằng `deque`:** Sau khi chạy 1 lượt của tác vụ đó, nếu nó vẫn còn số lần cần chạy `rem > 0`, nó sẽ sẵn sàng trở lại tại thời điểm `ready_time = time + n + 1` (tức sau khi qua `n` chu kỳ khác). Ta đẩy cặp `(-rem, time + n + 1)` vào cuối hàng đợi `cooldown_q`. Vì mọi phần tử đẩy vào `cooldown_q` đều có `ready_time` tăng ngặt theo `time`, hàng đợi tự động có thứ tự thời gian — ở đầu mỗi chu kỳ chỉ cần kiểm tra `cooldown_q[0]` trong $O(1)$!
3. **Tối ưu nhảy cóc qua khoảng `idle`:** Nếu tại một thời điểm `max_heap` rỗng nhưng `cooldown_q` còn phần tử, thay vì tăng `time += 1` từng bước chờ đợi khi `n` lớn, ta nhảy thẳng đồng hồ `time = cooldown_q[0][1]` trong $O(1)$!

```python
from collections import Counter, deque
import heapq


def leastInterval(tasks: list[str], n: int) -> int:
    max_heap = [-cnt for cnt in Counter(tasks).values()]
    heapq.heapify(max_heap)

    # Hàng đợi FIFO lưu (neg_remaining_count, ready_time)
    cooldown_q: deque[tuple[int, int]] = deque()
    time = 0

    while max_heap or cooldown_q:
        if not max_heap:
            # Nhảy cóc đồng hồ trực tiếp tới chu kỳ tác vụ đầu tiên hết hồi chiêu
            time = cooldown_q[0][1]
        else:
            time += 1

        # Mở khóa tất cả tác vụ đã hết thời gian hồi tại chu kỳ hiện tại
        while cooldown_q and cooldown_q[0][1] <= time:
            neg_rem, _ = cooldown_q.popleft()
            heapq.heappush(max_heap, neg_rem)

        # Thực thi tác vụ sẵn sàng có số lượng còn lại lớn nhất
        neg_cnt = heapq.heappop(max_heap)
        remaining = (-neg_cnt) - 1
        if remaining > 0:
            cooldown_q.append((-remaining, time + n + 1))

    return time
```

- **Độ phức tạp thời gian:** $T(|T|) = O(|T| \log \Sigma) = O(|T|)$ vì bảng chữ cái chỉ có tối đa $\Sigma \le 26$ loại tác vụ trong Heap ($\log_2 26 < 5$, hằng số!) và nhờ bước nhảy đồng hồ không tốn vòng lặp cho các chu kỳ `idle`.
- **Bộ nhớ phụ:** $S(\Sigma) = O(1)$ (Heap và `deque` chứa tối đa 26 phần tử).

</details>

---

## Bài 11. Trộn $K$ Danh sách Liên kết / Mảng đã Sắp xếp (Merge K Sorted Lists & Arrays)

- **Mức độ:** 🔴 Hard
- **Mã bài:** LeetCode 23 | GfG: Merge K Sorted Arrays
- **Đường dẫn thực hành:**
  - [LeetCode #23 – Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/)
  - [GeeksforGeeks – Merge k Sorted Arrays](https://www.geeksforgeeks.org/problems/merge-k-sorted-arrays/1)

### Mô tả bài toán
Cho $K$ danh sách liên kết đơn (hoặc $K$ mảng) mà mỗi danh sách đã được sắp xếp theo thứ tự tăng dần. Hãy hợp nhất tất cả $K$ danh sách này thành **một danh sách duy nhất đã sắp xếp tăng dần** với tổng số phần tử là $N$.

**Ví dụ:**
```text
Đầu vào: lists = [1 -> 4 -> 5,  1 -> 3 -> 4,  2 -> 6]
Đầu ra:  1 -> 1 -> 2 -> 3 -> 4 -> 4 -> 5 -> 6
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Cho cả Linked Lists & Arrays)</strong></summary>

### Phân tích thuật toán
- Thay vì nối tất cả rồi sắp xếp lại mất $O(N \log N)$ thời gian và $O(N)$ bộ nhớ, hoặc trộn tuần tự từng cặp một mất $O(N \cdot K)$, ta áp dụng **Trộn $K$ đường bằng Min-Heap (*$K$-Way Heap Merge*)**:
- Tại mọi thời điểm, phần tử nhỏ nhất tiếp theo của toàn tập bắt buộc phải là một trong $K$ phần tử đầu hiện tại của $K$ danh sách.
- Ta chỉ duy trì một **Min-Heap chứa tối đa $K$ phần tử đại diện** (mỗi danh sách khác rỗng góp đúng 1 phần tử đầu tiên):
  - **Với Danh sách liên kết (`ListNode`):** Đối tượng `ListNode` không định nghĩa toán tử `<`, nên nếu lưu `(node.val, node)` sẽ bị lỗi `TypeError` ngay khi hai nút có cùng giá trị `val`! Ta dùng chỉ số luồng `list_idx` (luôn đôi một phân biệt giữa $K$ nút đang nằm đồng thời trong Heap!) làm khóa phân xử đồng hạng: `(node.val, list_idx, node)`.
  - Mỗi bước `heappop` trích xuất nút nhỏ nhất toàn cục nối vào sau `tail`, và nếu `node.next` tồn tại thì đẩy `(node.next.val, list_idx, node.next)` vào lại Heap.

```python
import heapq
from typing import Optional


class ListNode:
    def __init__(self, val: int = 0, next: Optional["ListNode"] = None) -> None:
        self.val = val
        self.next = next


def mergeKLists(lists: list[Optional[ListNode]]) -> Optional[ListNode]:
    """LeetCode #23: Hợp nhất K danh sách liên kết trong O(N log K) thời gian, O(K) bộ nhớ."""
    min_heap: list[tuple[int, int, ListNode]] = []
    for list_idx, head in enumerate(lists):
        if head is not None:
            min_heap.append((head.val, list_idx, head))
    heapq.heapify(min_heap)  # Khởi tạo trong O(K)

    dummy = ListNode(0)
    tail = dummy

    while min_heap:
        _, list_idx, node = heapq.heappop(min_heap)
        tail.next = node
        tail = node
        if node.next is not None:
            heapq.heappush(min_heap, (node.next.val, list_idx, node.next))

    return dummy.next


def mergeKSortedArrays(arrays: list[list[int]]) -> list[int]:
    """GfG Merge K Sorted Arrays: O(N log K) thời gian, O(K) bộ nhớ phụ Heap."""
    min_heap: list[tuple[int, int, int]] = []
    for arr_idx, arr in enumerate(arrays):
        if arr:
            min_heap.append((arr[0], arr_idx, 0))
    heapq.heapify(min_heap)

    merged: list[int] = []
    while min_heap:
        val, arr_idx, elem_idx = heapq.heappop(min_heap)
        merged.append(val)
        next_elem_idx = elem_idx + 1
        if next_elem_idx < len(arrays[arr_idx]):
            next_val = arrays[arr_idx][next_elem_idx]
            heapq.heappush(min_heap, (next_val, arr_idx, next_elem_idx))

    return merged
```

- **Độ phức tạp thời gian:** $T(N, K) = O(K + N \log K) = O(N \log K)$ (với $N$ là tổng số phần tử trên toàn bộ $K$ danh sách).
- **Bộ nhớ phụ:** $S(K) = O(K)$ cho Min-Heap (tái sử dụng hoàn toàn các nút `ListNode` sẵn có!).

</details>

---

## Bài 12. Tìm Trung vị từ Luồng Dữ liệu Thời gian Thực (Find Median from Data Stream)

- **Mức độ:** 🔴 Hard
- **Mã bài:** LeetCode 295 | GfG: Find median in a stream
- **Đường dẫn thực hành:**
  - [LeetCode #295 – Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/)
  - [GeeksforGeeks – Find median in a stream](https://www.geeksforgeeks.org/problems/find-median-in-a-stream-1587115620/1)

### Mô tả bài toán
**Trung vị** (*median*) là giá trị đứng chính giữa của một danh sách số đã sắp xếp (nếu số lượng phần tử chẵn, trung vị là trung bình cộng của hai số đứng giữa). Hãy thiết kế lớp `MedianFinder` xử lý luồng số trực tuyến:
- `MedianFinder()`: Khởi tạo cấu trúc rỗng.
- `addNum(num: int) -> None`: Thêm số nguyên `num` từ luồng dữ liệu vào cấu trúc.
- `findMedian() -> float`: Trả về trung vị chính xác của toàn bộ các phần tử đã nhận tính đến thời điểm hiện tại.

**Ví dụ:**
```text
addNum(1), addNum(2) -> findMedian() trả về 1.5
addNum(3)            -> findMedian() trả về 2.0
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Kiến trúc Hai Heap Đối xứng)</strong></summary>

### Phân tích thuật toán
Nếu chèn vào mảng đã sắp xếp (`bisect.insort`), mỗi phép `addNum` mất $O(n)$ dịch chuyển mảng. Bằng kiến trúc **Hai Heap Đối xứng (*Two-Heap Partitioning*)**, ta chia tập dữ liệu đã thấy thành hai nửa cân bằng:
1. **`lower_max` (Max-Heap — lưu bằng số đảo dấu âm):** Chứa $\lceil n / 2 \rceil$ phần tử thuộc **nửa nhỏ hơn**; đỉnh `-lower_max[0]` là phần tử lớn nhất của nửa dưới.
2. **`upper_min` (Min-Heap chuẩn):** Chứa $\lfloor n / 2 \rfloor$ phần tử thuộc **nửa lớn hơn**; đỉnh `upper_min[0]` là phần tử nhỏ nhất của nửa trên.

```text
   Nửa nhỏ hơn (Max-Heap: lower_max)          Nửa lớn hơn (Min-Heap: upper_min)
   [ ... các số nhỏ <=  max_lower ]   <===>   [ min_upper  <= các số lớn ... ]
                            ^                       ^
                            |____ Vùng Trung vị ____|
```

Ta duy trì nghiêm ngặt hai bất biến sau mỗi lần gọi `addNum(num)`:
- **Bất biến Thứ tự:** $\max(\text{lower}) \le \min(\text{upper})$.
- **Bất biến Kích thước:** $|\text{lower\_max}| == |\text{upper\_min}|$ (khi $n$ chẵn) hoặc $|\text{lower\_max}| == |\text{upper\_min}| + 1$ (khi $n$ lẻ).

**Quy trình cân bằng tinh gọn tối đa 2–3 thao tác Heap:**
- Nếu hai Heap đang bằng kích thước nhau (`len(lower_max) == len(upper_min)`): ta muốn `lower_max` tăng thêm 1 phần tử. Chỉ cần đẩy `num` qua `upper_min` bằng `smallest_upper = heapq.heappushpop(upper_min, num)` rồi đẩy `-smallest_upper` vào `lower_max` (chỉ **2 thao tác Heap**!).
- Ngược lại (`len(lower_max) == len(upper_min) + 1`): ta muốn `upper_min` tăng thêm 1 phần tử để hai bên cân bằng. Chỉ cần đẩy `-num` qua `lower_max` bằng `largest_lower = -heapq.heappushpop(lower_max, -num)` rồi đẩy `largest_lower` vào `upper_min` (cũng chỉ **2 thao tác Heap**!).

```python
import heapq


class MedianFinder:
    """Theo dõi trung vị chính xác trên luồng dữ liệu: O(log n) cập nhật, O(1) truy vấn."""

    def __init__(self) -> None:
        self._lower_max: list[int] = []  # Max-Heap nửa dưới (lưu giá trị âm)
        self._upper_min: list[int] = []  # Min-Heap nửa trên (lưu giá trị dương)

    def addNum(self, num: int) -> None:
        if len(self._lower_max) == len(self._upper_min):
            # Lọc qua nửa trên để đưa phần tử nhỏ nhất của (upper U {num}) về nửa dưới
            smallest_upper = heapq.heappushpop(self._upper_min, num)
            heapq.heappush(self._lower_max, -smallest_upper)
        else:
            # Lọc qua nửa dưới để đưa phần tử lớn nhất của (lower U {num}) sang nửa trên
            largest_lower = -heapq.heappushpop(self._lower_max, -num)
            heapq.heappush(self._upper_min, largest_lower)

    def findMedian(self) -> float:
        if not self._lower_max:
            raise ValueError("Chưa có dữ liệu trong luồng")
        if len(self._lower_max) > len(self._upper_min):
            return float(-self._lower_max[0])
        return (-self._lower_max[0] + self._upper_min[0]) / 2.0
```

- **Độ phức tạp thời gian:**
  - `addNum`: $O(\log n)$ (luôn chỉ tốn đúng 1 lần `heappushpop` + 1 lần `heappush`, cực kỳ tối ưu!).
  - `findMedian`: **$O(1)$**.
- **Bộ nhớ lưu trữ:** $S(n) = O(n)$ để lưu trữ $n$ phần tử chia đều vào hai mảng Heap.

</details>

---

> © 2026 TS. Vũ Đức Minh – Khoa Khoa học Dữ liệu & Trí tuệ Nhân tạo, Trường Đại học Kinh tế Quốc dân (NEU).
