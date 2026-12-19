# Part 07: Hàng đợi Ưu tiên, Cây Heap Nhị phân & Thuật toán Heap Sort

**Cập nhật lần cuối:** 19 tháng 12 năm 2026

> **Học phần:** DSAI1002 – Cấu trúc dữ liệu và Giải thuật với Python  
> **Giảng viên:** TS. Vũ Đức Minh (`minhvd@neu.edu.vn`)  
> **Đơn vị:** Khoa Khoa học Dữ liệu và Trí tuệ Nhân tạo – Trường Đại học Kinh tế Quốc dân (NEU)

---

## 1. Mục tiêu Học tập & Kiểu Dữ liệu Trừu tượng Hàng đợi Ưu tiên (Priority Queue ADT)

### 1.1. Mục tiêu học tập

Sau khi hoàn thành bài giảng này, sinh viên có khả năng:

- Giải thích được hạn chế của hàng đợi vào trước ra trước (*First-In, First-Out – FIFO Queue*) khi các tác vụ có mức độ khẩn cấp khác nhau, và đặc tả chặt chẽ **Kiểu dữ liệu trừu tượng Hàng đợi ưu tiên** (*Priority Queue Abstract Data Type – ADT*).
- Phân biệt hai bất biến cốt lõi định nghĩa một **Cây Heap Nhị phân** (*Binary Heap*): **Tính chất Cấu trúc** (*Structural Property – Complete Binary Tree*) và **Tính chất Thứ tự Heap** (*Heap-Order Property – Min-Heap vs. Max-Heap*).
- Ánh xạ cây nhị phân hoàn chỉnh sang mảng liên tiếp đánh chỉ số từ `0` (*0-based compact array*) không cần con trỏ, thiết lập công thức tính chỉ số nút cha/con/lá và giải thích lợi thế vượt trội về **tính cục bộ bộ nhớ đệm CPU** (*CPU cache locality*).
- Mô phỏng từng bước và phân tích độ phức tạp $O(\log n)$ của thao tác **Vun lên** (`_sift_up` / *Up-Heap Bubbling*), **Vun xuống** (`_sift_down` / *Down-Heap Bubbling*) và **Cập nhật độ ưu tiên có chỉ mục** (`decrease_key` / `increase_key`).
- Chứng minh chặt chẽ bằng toán học vì sao thuật toán **Xây dựng Heap từ dưới lên của Floyd** (*Floyd's Bottom-Up `heapify`*) đạt độ phức tạp thời gian tuyến tính $O(n)$ thay vì $O(n \log n)$.
- Cài đặt hướng đối tượng (*OOP*) các lớp `MinHeap`, `MaxHeap`, `IndexedMinPQ` từ đầu (*from scratch*) và vận dụng thành thạo thư viện chuẩn `heapq` của Python (xử lý đồng hạng bằng tuple `(priority, tie_breaker, item)`, mô phỏng Max-Heap, bài toán Top-$K$ trên luồng dữ liệu và trộn $K$ luồng đã sắp xếp).
- Cài đặt và phân tích thuật toán sắp xếp tại chỗ hai pha **Heap Sort** ($O(n \log n)$ trong trường hợp xấu nhất, $O(1)$ bộ nhớ phụ) và đối sánh toàn diện với Merge Sort và Quick Sort.
- Thiết kế hệ thống phân tích thời gian thực trong tài chính định lượng và thương mại điện tử: giám sát Top-$K$ giao dịch bất thường, tính trung vị trượt bằng hai Heap (*Two-Heap Streaming Median*) và sổ lệnh khớp giá – thời gian (*Limit Order Book*).

---

### 1.2. Vì sao Hàng đợi FIFO truyền thống không đủ?

Một **Hàng đợi chuẩn** (*Standard Queue*) tuân thủ nghiêm ngặt nguyên tắc **Vào trước – Ra trước (FIFO)**: phần tử nào đến sớm hơn sẽ được phục vụ trước. Tuy nhiên, trong hầu hết các hệ thống tính toán và kinh tế thực tế, các sự kiện đi kèm với **mức độ ưu tiên** (*priority*) rất khác nhau:

1. **Lập lịch CPU trong Hệ điều hành (*OS CPU Scheduling*):** Các ngắt phần cứng (*kernel interrupts*) hoặc luồng xử lý âm thanh/hình ảnh thời gian thực phải được cấp phát CPU ngay lập tức, vượt qua các tiến trình chạy nền (*background batch jobs*) dù đến sau.
2. **Phân loại Cấp cứu Bệnh viện (*Hospital Emergency Triage*):** Bệnh nhân ngừng tim (Mức ưu tiên 1) bắt buộc được cấp cứu ngay trước các ca bong gân nhẹ (Mức ưu tiên 5) đã xếp hàng trước đó.
3. **Thuật toán Tối ưu hóa trên Đồ thị (*Graph Optimization*):** Thuật toán tìm đường đi ngắn nhất **Dijkstra**, cây khung nhỏ nhất **Prim** và tìm kiếm heuristic **$A^*$** liên tục trích xuất đỉnh biên có khoảng cách tạm thời hoặc chi phí ước lượng *nhỏ nhất*.
4. **Khớp lệnh Sàn Giao dịch Chứng khoán (*Stock Exchange Priority Matching*):** Sổ lệnh điện tử khớp theo nguyên tắc **Ưu tiên Giá – Thời gian** (*Price-Time Priority*): lệnh đặt mua giá cao nhất (*Max-Heap*) và lệnh đặt bán giá thấp nhất (*Min-Heap*) được khớp trước; thời điểm đặt lệnh chỉ dùng để phân xử khi cùng mức giá.

---

### 1.3. Đặc tả Priority Queue ADT

**Hàng đợi ưu tiên (*Priority Queue*)** là kiểu dữ liệu trừu tượng quản lý tập hợp động các cặp $(k, v)$, trong đó $k$ là **khóa ưu tiên** (*priority key* có thể so sánh thứ tự) và $v$ là **dữ liệu tải** (*item/payload*). Tùy bài toán, phần tử có khóa nhỏ nhất (**Min-Priority Queue**) hoặc lớn nhất (**Max-Priority Queue**) sẽ có quyền ưu tiên cao nhất.

#### Các phép toán cốt lõi của ADT (Quy ước Min-Priority Queue)

| Phép toán | Mô tả ngữ nghĩa | Giá trị trả về |
| :--- | :--- | :--- |
| `insert(priority, item)` | Chèn phần tử `item` đi kèm khóa ưu tiên `priority` vào hàng đợi. | `None` |
| `peek()` | Xem phần tử có khóa ưu tiên nhỏ nhất mà **không** xóa khỏi hàng đợi. | `(priority, item)` |
| `extract_min()` | Xóa và trả về phần tử có khóa ưu tiên nhỏ nhất (`extract_max()` với Max-PQ). | `(priority, item)` |
| `change_priority(item, new_p)` | Cập nhật khóa ưu tiên của `item` hiện có thành `new_p` và khôi phục thứ tự. | `None` |
| `is_empty()` | Kiểm tra hàng đợi ưu tiên có rỗng hay không. | `bool` |
| `len()` | Trả về số lượng phần tử hiện có $n$ trong hàng đợi ưu tiên. | `int` |

---

### 1.4. So sánh các phương pháp cài đặt Priority Queue

Trước khi nghiên cứu Binary Heap, ta đánh giá chi phí tiệm cận khi cài đặt Priority Queue kích thước $n$ bằng các cấu trúc dữ liệu tuyến tính và cây quen thuộc:

| Phương pháp cài đặt | `insert()` | `peek()` | `extract_min()` | Xây dựng $n$ phần tử | Bộ nhớ phụ & Đánh đổi hệ thống |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Danh sách chưa sắp xếp** (*Unsorted List*) | $O(1)$ khấu hao | $O(n)$ | $O(n)$ | $O(n)$ | Không tốn con trỏ; trích xuất quá chậm $O(n)$ |
| **Danh sách sắp xếp giảm dần** (*Sorted List*) | $O(n)$ | $O(1)$ | $O(1)$ | $O(n \log n)$ | Không tốn con trỏ; chèn phải dịch mảng $O(n)$ |
| **DSLK đã sắp xếp** (*Sorted Linked List*) | $O(n)$ | $O(1)$ | $O(1)$ | $O(n^2)$ | Tốn $O(n)$ con trỏ; cache miss rất cao |
| **Cây BST cân bằng** (*AVL / Red-Black Tree*) | $O(\log n)$ | $O(\log n)$ hoặc $O(1)^*$ | $O(\log n)$ | $O(n \log n)$ | Tốn 2–3 con trỏ + metadata mỗi nút; phức tạp |
| **Cây Heap Nhị phân** (*Array Binary Heap*) | **$O(\log n)$** | **$O(1)$** | **$O(\log n)$** | **$O(n)$** | **Không cần con trỏ; mảng liên tiếp; tối ưu cache** |

*\*Ghi chú: Cây BST cân bằng đạt `peek()` trong $O(1)$ nếu duy trì thêm một con trỏ trỏ trực tiếp tới nút cực tiểu sau mỗi phép cập nhật.*

**Nhận xét cốt lõi:** Danh sách chưa sắp xếp tối ưu hóa chiều nạp dữ liệu ($O(1)$) nhưng hy sinh chiều lấy dữ liệu ($O(n)$), còn danh sách đã sắp xếp thì ngược lại. Cây BST cân bằng duy trì **thứ tự toàn phần** (*total order*) trên toàn bộ khóa — quá dư thừa khi ta chỉ cần truy vấn phần tử cực trị! **Binary Heap** nới lỏng thứ tự toàn phần thành **thứ tự bộ phận** (*partial order*), đạt đồng thời `peek()` trong $O(1)$, cập nhật trong $O(\log n)$, khởi tạo hàng loạt trong $O(n)$ và lưu trữ gọn hoàn toàn trên mảng phẳng.

---

## 2. Cơ sở Lý thuyết về Cây Heap Nhị phân (Binary Heap Fundamentals)

Một **Binary Heap** là cây nhị phân thỏa mãn đồng thời hai bất biến nền tảng: **Tính chất Cấu trúc** (*Structural Property*) và **Tính chất Thứ tự Heap** (*Heap-Order Property*).

### 2.1. Bất biến 1: Tính chất Cấu trúc (Cây Nhị phân Hoàn chỉnh – Complete Binary Tree)

Cây Heap nhị phân bắt buộc là một **Cây nhị phân hoàn chỉnh** (*Complete Binary Tree*):
1. Mọi mức $0, 1, \dots, h - 1$ đều đầy kín với đúng $2^d$ nút ở độ sâu $d$.
2. Mức đáy $h$ được điền các nút **liên tục từ trái sang phải**, không có bất kỳ khoảng trống nào ở giữa.

Do cây nhị phân hoàn chỉnh chiều cao $h$ chứa từ $2^h$ đến $2^{h+1} - 1$ nút, ta có:

$$2^h \le n \le 2^{h+1} - 1 \implies h \le \log_2 n < h + 1 \implies h = \lfloor \log_2 n \rfloor$$

Nhờ đó, chiều cao của Binary Heap $n$ phần tử luôn bị chặn chặt bởi $\lfloor \log_2 n \rfloor = \Theta(\log n)$, tuyệt đối không bao giờ suy biến thành $O(n)$ như cây BST mất cân bằng.

---

### 2.2. Bất biến 2: Tính chất Thứ tự Heap (Min-Heap vs. Max-Heap)

- **Tính chất Min-Heap:** Với mọi nút $i$ khác nút gốc, khóa tại nút cha luôn nhỏ hơn hoặc bằng khóa tại nút $i$:
  $$A[\text{parent}(i)] \le A[i]$$
  Theo tính chất bắc cầu, phần tử **nhỏ nhất** toàn tập luôn nằm tại nút gốc $A[0]$.

- **Tính chất Max-Heap:** Với mọi nút $i$ khác nút gốc, khóa tại nút cha luôn lớn hơn hoặc bằng khóa tại nút $i$:
  $$A[\text{parent}(i)] \ge A[i]$$
  Theo tính chất bắc cầu, phần tử **lớn nhất** toàn tập luôn nằm tại nút gốc $A[0]$.

> **Lưu ý Phân biệt Heap và BST:** Trong Binary Heap, **không có bất kỳ ràng buộc thứ tự nào giữa con trái và con phải**, cũng như giữa các nhánh cây con khác nhau. Trong Min-Heap, con trái có thể lớn hơn hoặc nhỏ hơn con phải, và một nút ở tầng 3 bên nhánh trái hoàn toàn có thể nhỏ hơn một nút ở tầng 1 bên nhánh phải. Vì vậy, tìm kiếm một khóa bất kỳ trong Heap tốn $O(n)$ trong trường hợp xấu nhất.

---

### 2.3. Biểu diễn Mảng Gọn nhẹ (Compact Array Representation – 0-Based Indexing)

Vì cây nhị phân hoàn chỉnh **không có lỗ hổng cấu trúc** khi duyệt theo từng mức từ trên xuống dưới, từ trái sang phải (*level-order / BFS traversal*), ta lưu toàn bộ $n$ nút vào mảng liên tiếp `A[0 .. n-1]` mà không cần cấp phát đối tượng `Node` hay con trỏ `left`, `right`, `parent`.

#### Công thức Số học Chỉ số (0-Based Indexing)

Với nút bất kỳ tại chỉ số $i \in \{0, 1, \dots, n - 1\}$:
- **Nút gốc (*Root*):** chỉ số $0$
- **Nút cha (*Parent*):** $\text{parent}(i) = \lfloor (i - 1) / 2 \rfloor =$ `(i - 1) // 2` (với $i > 0$)
- **Con trái (*Left child*):** $\text{left}(i) = 2i + 1$ (tồn tại khi và chỉ khi $2i + 1 < n$)
- **Con phải (*Right child*):** $\text{right}(i) = 2i + 2$ (tồn tại khi và chỉ khi $2i + 2 < n$)
- **Các nút trong (*Internal nodes*):** từ chỉ số $0$ đến $\lfloor n / 2 \rfloor - 1$ (`(n // 2) - 1`)
- **Các nút lá (*Leaf nodes*):** từ chỉ số $\lfloor n / 2 \rfloor$ (`n // 2`) đến $n - 1$

*(Chứng minh ranh giới lá: Nút $i$ là lá khi và chỉ khi nó không có con trái, tức $2i + 1 \ge n \iff 2i \ge n - 1 \iff i \ge \lfloor n / 2 \rfloor$.)*

#### Sơ đồ Ánh xạ từ Cây sang Mảng (Min-Heap gồm $n = 10$ phần tử)

```text
                Cây Nhị phân Hoàn chỉnh Logic (Min-Heap)

                              [0] 10
                            /        \
                     [1] 15            [2] 20
                    /      \          /      \
               [3] 30     [4] 40  [5] 25     [6] 50
              /      \    /
          [7] 60  [8] 70 [9] 45

  Biểu diễn Mảng Vật lý trong Bộ nhớ (Theo thứ tự Level-Order):
  +--------+----+----+----+----+----+----+----+----+----+----+
  | Chỉ số |  0 |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 |
  +--------+----+----+----+----+----+----+----+----+----+----+
  | Giá trị| 10 | 15 | 20 | 30 | 40 | 25 | 50 | 60 | 70 | 45 |
  +--------+----+----+----+----+----+----+----+----+----+----+
             |<-------- Nút trong -------->|<---- Nút lá --->|
                    0 .. (10//2 - 1 = 4)         5 .. 9
```

Kiểm chứng nhanh tại nút `i = 3` (giá trị `30`):
- `parent(3) = (3 - 1) // 2 = 1` $\rightarrow$ `A[1] = 15` ($15 \le 30$, thỏa mãn Min-Heap!)
- `left(3)   = 2*3 + 1 = 7` $\rightarrow$ `A[7] = 60` ($30 \le 60$, thỏa mãn Min-Heap!)
- `right(3)  = 2*3 + 2 = 8` $\rightarrow$ `A[8] = 70` ($30 \le 70$, thỏa mãn Min-Heap!)

#### Lợi thế Kiến trúc Phần cứng & Hệ thống
1. **Triệt tiêu chi phí bộ nhớ con trỏ (*Zero Pointer Overhead*):** Tiết kiệm 3 tham chiếu 64-bit (`parent`, `left`, `right` = 24 bytes/nút) cùng chi phí quản lý cấp phát đối tượng rời rạc trong Python.
2. **Tối ưu hóa bộ nhớ đệm CPU (*Excellent Cache Locality*):** Các phần tử mảng nằm liền kề trên các dòng cache (*cache lines* 64 bytes), giúp giảm thiểu tối đa lỗi trượt bộ nhớ đệm (*L1/L2/L3 cache misses*) so với việc nhảy con trỏ ngẫu nhiên trên cây liên kết.

---

## 3. Các Thao tác Cốt lõi trên Heap & Minh họa Từng bước

Mọi phép biến đổi trên Binary Heap đều tuân theo quy tắc hai bước: **đảm bảo tính chất cây nhị phân hoàn chỉnh trước, sau đó khôi phục thứ tự Heap bằng các phép hoán đổi dọc theo một nhánh đơn từ gốc tới lá.**

### 3.1. Chèn phần tử & Vun lên (`_sift_up` / `heappush`)

Để chèn khóa mới $x$ vào Min-Heap kích thước $n$:
1. **Thêm vào vị trí lá kế tiếp:** Đặt $x$ vào cuối mảng tại chỉ số $i = n$ (`A.append(x)`), giữ nguyên hình dáng cây hoàn chỉnh.
2. **Vun lên (*Up-Heap Bubbling / `_sift_up`*):** Chừng nào $i > 0$ và `A[i] < A[parent(i)]`, hoán đổi `A[i]` với `A[parent(i)]` rồi cập nhật $i \leftarrow \text{parent}(i)$.

#### Minh họa từng bước: Chèn `12` vào Min-Heap `[10, 15, 20, 30, 40, 25, 50]`

```text
Bước 1: Thêm 12 vào cuối mảng tại chỉ số i = 7 (con trái của chỉ số 3, giá trị 30)
            10                            Mảng: [10, 15, 20, 30, 40, 25, 50, 12]
          /    \                          Vi phạm: A[7]=12 < A[parent(7)=3]=30
        15      20
       /  \    /  \
     30   40  25  50
    /
  [12]  <-- i = 7

Bước 2: Hoán đổi A[7]=12 với A[3]=30; cập nhật i = 3
            10                            Mảng: [10, 15, 20, 12, 40, 25, 50, 30]
          /    \                          Vi phạm: A[3]=12 < A[parent(3)=1]=15
        15      20
       /  \    /  \
    [12]  40  25  50
    /
   30

Bước 3: Hoán đổi A[3]=12 với A[1]=15; cập nhật i = 1
            10                            Mảng: [10, 12, 20, 15, 40, 25, 50, 30]
          /    \                          Kiểm tra parent(1)=0: A[1]=12 >= A[0]=10
       [12]     20                        Thứ tự Min-Heap đã khôi phục! Kết thúc.
       /  \    /  \
     15   40  25  50
    /
   30
```

- **Độ phức tạp thời gian:** Mỗi vòng lặp đưa phần tử lên 1 mức cây. Với chiều cao $h = \lfloor \log_2 n \rfloor$, `_sift_up` thực hiện tối đa $\lfloor \log_2 n \rfloor$ phép so sánh và hoán đổi $\implies O(\log n)$ trong trường hợp xấu nhất (và trung bình chỉ tốn $O(1)$ với dữ liệu ngẫu nhiên do một nửa số nút nằm ở tầng lá!).

---

### 3.2. Trích xuất Cực trị & Vun xuống (`_sift_down` / `heappop`)

Để lấy và xóa phần tử nhỏ nhất khỏi Min-Heap khác rỗng:
1. **Lưu giá trị gốc:** Ghi nhận `min_val = A[0]`.
2. **Đưa lá cuối cùng lên gốc:** Lấy phần tử cuối mảng `last = A.pop()` ghi đè vào `A[0] = last` (nếu mảng còn phần tử). Cấu trúc cây hoàn chỉnh lập tức được bảo toàn!
3. **Vun xuống (*Down-Heap Bubbling / `_sift_down`*):** Xuất phát từ $i = 0$, tìm con có giá trị **nhỏ nhất** $c_{\min}$ trong các con hiện có của $i$. Nếu `A[i] > A[c_min]`, hoán đổi `A[i]` với `A[c_min]` và gán $i \leftarrow c_{\min}$. Lặp lại cho tới khi $i$ là nút lá hoặc `A[i] <= A[c_min]`.

> **Vì sao bắt buộc đổi chỗ với con *nhỏ hơn* trong Min-Heap?** Giả sử nút hiện tại có hai con là `15` và `20`. Nếu ta đổi chỗ với `20`, giá trị `20` sẽ nhảy lên làm cha của `15`, trực tiếp gây ra vi phạm mới ($20 > 15$)! Đưa con nhỏ hơn (`15`) lên làm cha đảm bảo $15 \le 20$.

#### Minh họa từng bước: `extract_min()` trên `[10, 12, 20, 15, 40, 25, 50, 30]`

```text
Bước 1: Lưu gốc (10). Đưa lá cuối A[7]=30 lên gốc A[0]; kích thước giảm còn 7.
           [30]                           Mảng: [30, 12, 20, 15, 40, 25, 50]
          /    \                          Hai con của i=0: trái=12 (idx 1), phải=20 (idx 2)
        12      20                        Con nhỏ hơn là A[1]=12. Vì 30 > 12 -> hoán đổi!
       /  \    /  \
     15   40  25  50

Bước 2: Hoán đổi A[0]=30 với A[1]=12; cập nhật i = 1
            12                            Mảng: [12, 30, 20, 15, 40, 25, 50]
          /    \                          Hai con của i=1: trái=15 (idx 3), phải=40 (idx 4)
       [30]     20                        Con nhỏ hơn là A[3]=15. Vì 30 > 15 -> hoán đổi!
       /  \    /  \
     15   40  25  50

Bước 3: Hoán đổi A[1]=30 với A[3]=15; cập nhật i = 3
            12                            Mảng: [12, 15, 20, 30, 40, 25, 50]
          /    \                          Chỉ số i=3 có left=2*3+1=7 >= n (7) -> i=3 là nút lá.
        15      20                        Thứ tự Min-Heap đã khôi phục! Trả về gốc cũ = 10.
       /  \    /  \
    [30]  40  25  50
```

- **Độ phức tạp thời gian:** Tại mỗi mức, `_sift_down` thực hiện tối đa 2 phép so sánh và 1 phép hoán đổi. Qua tối đa $h = \lfloor \log_2 n \rfloor$ mức, tổng số phép so sánh $\le 2 \lfloor \log_2 n \rfloor \implies O(\log n)$ trong trường hợp xấu nhất.

---

### 3.3. Cập nhật Độ ưu tiên & Hàng đợi Ưu tiên có Chỉ mục (`decrease_key` / `increase_key`)

Trong thuật toán Dijkstra hoặc Prim, khi phát hiện cạnh nối ngắn hơn tới đỉnh $v$, ta cần giảm khóa ưu tiên của $v$ (`decrease_key(v, new_dist)`):
- **Nút thắt cổ chai trên Heap thông thường:** Việc định vị xem phần tử $v$ đang nằm ở chỉ số `i` nào trong mảng tốn $O(n)$ duyệt tuần tự.
- **Giải pháp 1 — Hàng đợi Ưu tiên có Chỉ mục (*Indexed Priority Queue – `IndexedMinPQ`*):** Duy trì thêm bảng băm ánh xạ `pos: dict[Item, int]` lưu vị trí mảng hiện tại của mỗi khóa. Mọi phép hoán đổi trong `_sift_up` và `_sift_down` đều cập nhật đồng bộ `pos` trong $O(1)$!
  - Nếu `new_priority < old_priority` (`decrease_key` trên Min-Heap): gọi `_sift_up(i)` trong $O(\log n)$.
  - Nếu `new_priority > old_priority` (`increase_key` trên Min-Heap): gọi `_sift_down(i)` trong $O(\log n)$.
- **Giải pháp 2 — Xóa lười (*Lazy Deletion Pattern* với thư viện chuẩn):** Cứ đẩy bản ghi mới `(new_priority, item)` vào Heap và cập nhật `best_p[item] = new_priority`. Khi `heappop` gặp bản ghi cũ có `priority != best_p[item]`, ta chỉ việc bỏ qua (*skip*).

---

## 4. Xây dựng Heap trong Thời gian Tuyến tính — Thuật toán Floyd `heapify` ($O(n)$)

Cho trước mảng chưa sắp xếp `A` gồm $n$ phần tử, làm thế nào để biến đổi tại chỗ (*in-place*) mảng `A` thành một Binary Heap hợp lệ nhanh nhất?

### 4.1. Chèn từ trên xuống ($O(n \log n)$) vs. Vun từ dưới lên của Floyd ($O(n)$)

1. **Cách tiếp cận Từ trên xuống (*Top-Down – $n$ lần `insert`*):** Lần lượt gọi `_sift_up(i)` cho $i = 0, 1, \dots, n - 1$. Vì nửa cuối mảng ($\approx n/2$ nút lá) nằm ở độ sâu lớn nhất $\approx \log_2 n$, nếu dữ liệu đầu vào giảm dần, $O(n)$ phần tử cuối phải leo ngược $O(\log n)$ mức lên gần gốc, dẫn tới chi phí $\Theta(n \log n)$.
2. **Cách tiếp cận Từ dưới lên của Floyd (*Floyd's Bottom-Up `build_heap`, 1964*):**
   - Toàn bộ các nút từ chỉ số $\lfloor n / 2 \rfloor$ đến $n - 1$ đều là **nút lá** — tự thân mỗi nút lá đã là một Heap hợp lệ kích thước 1!
   - Ta chỉ cần duyệt **ngược** qua các nút trong từ $i = \lfloor n / 2 \rfloor - 1$ về $0$ và gọi `_sift_down(i)`.
   - **Bất biến vòng lặp (*Loop Invariant*):** Ngay trước khi thực thi `_sift_down(i)`, cả hai cây con gốc `left(i)` và `right(i)` (có chỉ số lớn hơn $i$) đều đã là các Heap hợp lệ. Do đó, một lượt `_sift_down(i)` hợp nhất nút $i$ cùng hai cây con thành một Heap hợp lệ gốc $i$.

#### Minh họa Bottom-Up Min-Heap `heapify` trên `A = [50, 30, 20, 15, 10, 8, 16]` ($n = 7$)

Các nút lá nằm ở chỉ số `7 // 2 = 3 .. 6` (`[15, 10, 8, 16]`). Duyệt ngược các nút trong `i = 2, 1, 0`:
- **`i = 2` (`A[2] = 20`):** Hai con `A[5] = 8`, `A[6] = 16`. Con nhỏ nhất là `8` (idx 5). Đổi `20` $\leftrightarrow$ `8` $\rightarrow$ `[50, 30, 8, 15, 10, 20, 16]`.
- **`i = 1` (`A[1] = 30`):** Hai con `A[3] = 15`, `A[4] = 10`. Con nhỏ nhất là `10` (idx 4). Đổi `30` $\leftrightarrow$ `10` $\rightarrow$ `[50, 10, 8, 15, 30, 20, 16]`.
- **`i = 0` (`A[0] = 50`):** Hai con `A[1] = 10`, `A[2] = 8`. Con nhỏ nhất là `8` (idx 2). Đổi `50` $\leftrightarrow$ `8`; xuống `i = 2`, hai con là `A[5] = 20`, `A[6] = 16`, nhỏ nhất là `16` (idx 6). Đổi `50` $\leftrightarrow$ `16` $\rightarrow$ **`[8, 10, 16, 15, 30, 20, 50]`** (Hoàn tất Min-Heap chỉ sau đúng 4 phép hoán đổi!).

---

### 4.2. Chứng minh Toán học Chặt chẽ Độ phức tạp Tuyến tính $O(n)$

Vì sao gọi thủ tục `_sift_down` khoảng $n/2$ lần lại chỉ tốn tổng thời gian **$O(n)$** thay vì $O(n \log n)$? Trực giác nằm ở chỗ **phần lớn các nút trong cây nhị phân hoàn chỉnh tập trung ở gần đáy cây**, nơi chiều cao $h$ (quãng đường tối đa có thể vun xuống) rất nhỏ:

- Xấp xỉ $n/2$ nút là lá ở chiều cao $h = 0$ $\rightarrow$ tốn $0$ bước.
- Xấp xỉ $n/4$ nút ở chiều cao $h = 1$ $\rightarrow$ tối đa $1$ bước hoán đổi mỗi nút.
- Xấp xỉ $n/8$ nút ở chiều cao $h = 2$ $\rightarrow$ tối đa $2$ bước hoán đổi mỗi nút.
- Chỉ duy nhất $1$ nút (nút gốc) có chiều cao cực đại $h = \lfloor \log_2 n \rfloor$.

#### Chứng minh Giải tích

**Bổ đề:** Trong cây nhị phân hoàn chỉnh gồm $n$ nút, số lượng nút có chiều cao $h$ không vượt quá $\left\lceil \dfrac{n}{2^{h+1}} \right\rceil$.

Vì thực hiện `_sift_down` tại một nút có chiều cao $h$ tốn chi phí $O(h) \le c \cdot h$ (với hằng số $c > 0$), tổng thời gian chạy $T(n)$ của `build_heap` bị chặn trên bởi:

$$T(n) \le \sum_{h=0}^{\lfloor \log_2 n \rfloor} \left\lceil \frac{n}{2^{h+1}} \right\rceil \cdot c \cdot h$$

Với mọi $h \le \lfloor \log_2 n \rfloor$, ta có $2^h \le n$, suy ra $\left\lceil \frac{n}{2^{h+1}} \right\rceil \le \frac{n}{2^{h+1}} + 1 \le \frac{n}{2^{h+1}} + \frac{n}{2^{h+1}} = \frac{n}{2^h}$. Thay cận trên này vào tổng và mở rộng giới hạn trên tới $\infty$:

$$T(n) \le \sum_{h=0}^{\lfloor \log_2 n \rfloor} \left(\frac{n}{2^h}\right) c \cdot h = c \cdot n \sum_{h=0}^{\lfloor \log_2 n \rfloor} \frac{h}{2^h} \le c \cdot n \sum_{h=0}^{\infty} \frac{h}{2^h}$$

Ta tính tổng chuỗi vô hạn hội tụ $S = \sum_{h=0}^{\infty} \frac{h}{2^h}$. Xuất phát từ tổng chuỗi hình học $\sum_{h=0}^{\infty} x^h = \frac{1}{1 - x}$ với $|x| < 1$, lấy đạo hàm hai vế theo $x$ rồi nhân cả hai vế với $x$:

$$\sum_{h=1}^{\infty} h x^{h-1} = \frac{1}{(1 - x)^2} \implies \sum_{h=0}^{\infty} h x^h = \frac{x}{(1 - x)^2}$$

Thay $x = \frac{1}{2}$ vào đẳng thức trên:

$$S = \sum_{h=0}^{\infty} \frac{h}{2^h} = \frac{1/2}{(1 - 1/2)^2} = \frac{1/2}{1/4} = 2$$

*(Cách tính sơ cấp không cần đạo hàm: lấy $S - \frac{1}{2}S = \sum_{h=1}^{\infty} \frac{1}{2^h} = 1 \implies \frac{1}{2}S = 1 \implies S = 2$.)*

Thay $S = 2$ trở lại bất đẳng thức của $T(n)$:

$$T(n) \le c \cdot n \cdot 2 = 2cn = O(n)$$

Kết hợp với cận dưới $\Omega(n)$ (vì thuật toán phải duyệt qua $\lfloor n / 2 \rfloor$ nút trong), thuật toán `heapify` từ dưới lên của Floyd có độ phức tạp chặt **$\Theta(n)$**! $\blacksquare$

---

## 5. Cài đặt Python Từ đầu (From Scratch) & Thư viện Chuẩn `heapq`

### 5.1. Cài đặt Hướng đối tượng `MinHeap`, `MaxHeap` và `IndexedMinPQ` từ đầu

Dưới đây là mã nguồn Python chuẩn mực, đầy đủ chú thích kiểu (*type hints*) cho `MinHeap`, `MaxHeap` và `IndexedMinPQ` hỗ trợ `change_priority` trong $O(\log n)$.

```python
from typing import Any, Generic, Iterable, Optional, TypeVar

T = TypeVar("T")


class MinHeap(Generic[T]):
    """Cấu trúc Min-Heap nhị phân cài đặt trên mảng động từ đầu."""

    def __init__(self, items: Optional[Iterable[T]] = None) -> None:
        self._data: list[T] = list(items) if items is not None else []
        if self._data:
            self.build_heap()

    def __len__(self) -> int:
        return len(self._data)

    def is_empty(self) -> bool:
        return len(self._data) == 0

    def peek(self) -> T:
        if self.is_empty():
            raise IndexError("peek from an empty MinHeap")
        return self._data[0]

    def push(self, item: T) -> None:
        """Chèn phần tử mới vào Min-Heap trong thời gian O(log n)."""
        self._data.append(item)
        self._sift_up(len(self._data) - 1)

    def pop(self) -> T:
        """Xóa và trả về phần tử nhỏ nhất trong thời gian O(log n)."""
        if self.is_empty():
            raise IndexError("pop from an empty MinHeap")
        min_item = self._data[0]
        last_item = self._data.pop()
        if self._data:
            self._data[0] = last_item
            self._sift_down(0)
        return min_item

    def build_heap(self) -> None:
        """Xây dựng Heap từ dưới lên theo thuật toán Floyd trong O(n)."""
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


class MaxHeap(Generic[T]):
    """Cấu trúc Max-Heap nhị phân cài đặt trên mảng động từ đầu."""

    def __init__(self, items: Optional[Iterable[T]] = None) -> None:
        self._data: list[T] = list(items) if items is not None else []
        if self._data:
            self.build_heap()

    def __len__(self) -> int:
        return len(self._data)

    def is_empty(self) -> bool:
        return len(self._data) == 0

    def peek(self) -> T:
        if self.is_empty():
            raise IndexError("peek from an empty MaxHeap")
        return self._data[0]

    def push(self, item: T) -> None:
        self._data.append(item)
        self._sift_up(len(self._data) - 1)

    def pop(self) -> T:
        if self.is_empty():
            raise IndexError("pop from an empty MaxHeap")
        max_item = self._data[0]
        last_item = self._data.pop()
        if self._data:
            self._data[0] = last_item
            self._sift_down(0)
        return max_item

    def build_heap(self) -> None:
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


class IndexedMinPQ:
    """Hàng đợi ưu tiên có chỉ mục hỗ trợ change_priority trong O(log n)."""

    def __init__(self) -> None:
        self._heap: list[tuple[float, Any]] = []
        self._pos: dict[Any, int] = {}

    def __len__(self) -> int:
        return len(self._heap)

    def __contains__(self, key: Any) -> bool:
        return key in self._pos

    def insert(self, key: Any, priority: float) -> None:
        if key in self._pos:
            self.change_priority(key, priority)
            return
        idx = len(self._heap)
        self._heap.append((priority, key))
        self._pos[key] = idx
        self._sift_up(idx)

    def extract_min(self) -> tuple[Any, float]:
        if not self._heap:
            raise IndexError("extract_min from an empty IndexedMinPQ")
        min_priority, min_key = self._heap[0]
        last_entry = self._heap.pop()
        del self._pos[min_key]
        if self._heap:
            self._heap[0] = last_entry
            self._pos[last_entry[1]] = 0
            self._sift_down(0)
        return min_key, min_priority

    def change_priority(self, key: Any, new_priority: float) -> None:
        if key not in self._pos:
            raise KeyError(f"Key {key!r} not found in priority queue")
        idx = self._pos[key]
        old_priority, _ = self._heap[idx]
        self._heap[idx] = (new_priority, key)
        if new_priority < old_priority:
            self._sift_up(idx)
        elif new_priority > old_priority:
            self._sift_down(idx)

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
            left, right = 2 * idx + 1, 2 * idx + 2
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

---

### 5.2. Hướng dẫn Thực chiến Mô-đun `heapq` trong Thư viện Chuẩn Python

Thư viện chuẩn Python cung cấp mô-đun `heapq` (được tăng tốc bằng C qua `_heapq`). Thay vì tạo lớp bao đóng riêng, `heapq` thao tác **trực tiếp trên một `list` Python thông thường như một Min-Heap đánh chỉ số từ `0`**.

#### Bảng Tổng hợp các Hàm trong `heapq`

| Hàm / Cú pháp | Độ phức tạp | Chức năng & Tối ưu hóa thực tế |
| :--- | :---: | :--- |
| `heapq.heapify(x)` | $O(n)$ | Biến đổi tại chỗ danh sách `x` thành Min-Heap bằng thuật toán Floyd. |
| `heapq.heappush(h, item)` | $O(\log n)$ | Đẩy `item` vào cuối `h` và vun lên. |
| `heapq.heappop(h)` | $O(\log n)$ | Xóa và trả về phần tử nhỏ nhất `h[0]`; ném lỗi `IndexError` nếu rỗng. |
| `h[0]` | $O(1)$ | Truy vấn (`peek`) phần tử nhỏ nhất mà không làm thay đổi Heap. |
| `heapq.heappushpop(h, item)` | $O(\log n)$ | **Đẩy rồi lấy ra** trong 1 bước. Nếu `item <= h[0]`, trả về ngay trong $O(1)$! |
| `heapq.heapreplace(h, item)` | $O(\log n)$ | **Lấy gốc cũ rồi chèn mới** trong 1 lần vun xuống (nhanh hơn gọi rời `pop` + `push`). |
| `heapq.nsmallest(k, iter)` / `nlargest(k, iter)` | $O(n \log k)$ | Trích xuất $k$ phần tử nhỏ nhất / lớn nhất hiệu quả khi $k \ll n$. |

#### Kỹ thuật 1: Xử lý Đồng hạng An toàn bằng Tuple `(priority, tie_breaker, item)`

Python so sánh các tuple theo **thứ tự từ điển** (*lexicographical order*): khi so sánh `(p1, item1) < (p2, item2)`, nếu `p1 == p2`, Python sẽ tiếp tục so sánh `item1 < item2`. Nếu `item` là kiểu `dict` hoặc đối tượng không định nghĩa phép `<`, chương trình lập tức dừng với lỗi `TypeError: '<' not supported between instances of 'dict' and 'dict'`.

**Giải pháp chuẩn mực:** Chèn một bộ đếm nguyên tăng ngặt từ `itertools.count()` vào vị trí thứ hai: `(priority, next(counter), item)`. Vì hai giá trị đếm không bao giờ bằng nhau, Python **không bao giờ** chạm tới phép so sánh `item`, đồng thời tự động bảo toàn thứ tự đến trước phục vụ trước (FIFO) cho các tác vụ cùng độ ưu tiên!

#### Kỹ thuật 2: Mô phỏng Max-Heap Sạch sẽ với `heapq`

Do `heapq` mặc định chỉ cài đặt **Min-Heap**, ta có hai cách chuẩn để mô phỏng Max-Heap:
1. **Đổi dấu số học (*Numeric Negation*):** Với khóa số `p`, lưu `(-p, next(counter), item)` và đổi dấu ngược lại khi lấy ra.
2. **Lớp bao đảo chiều so sánh (*Order-Inverting Wrapper*):** Với khóa không phải số (như chuỗi ký tự hoặc đối tượng phức hợp), bọc khóa trong một lớp `@total_ordering` đảo ngược toán tử `__lt__`.

```python
from functools import total_ordering
import heapq
import itertools


@total_ordering
class ReverseOrder:
    """Lớp bọc đảo chiều so sánh giúp heapq hoạt động như một Max-Heap tổng quát."""

    __slots__ = ("val",)

    def __init__(self, val):
        self.val = val

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, ReverseOrder):
            return NotImplemented
        return self.val == other.val

    def __lt__(self, other: "ReverseOrder") -> bool:
        return self.val > other.val  # Đảo chiều phép toán '<' thành '>'


# Minh họa xử lý đồng hạng an toàn với dict + mô phỏng Max-Heap
counter = itertools.count()
task_pq: list[tuple[int, int, dict]] = []

heapq.heappush(task_pq, (1, next(counter), {"job": "Alert-A"}))
heapq.heappush(task_pq, (1, next(counter), {"job": "Alert-B"}))  # Trùng độ ưu tiên 1!
heapq.heappush(task_pq, (0, next(counter), {"job": "Kernel-Panic"}))

first = heapq.heappop(task_pq)[2]["job"]   # "Kernel-Panic" (ưu tiên 0)
second = heapq.heappop(task_pq)[2]["job"]  # "Alert-A" (giữ đúng thứ tự FIFO!)

# Max-Heap trên chuỗi ký tự dùng ReverseOrder
word_max_heap: list[ReverseOrder] = []
for w in ["delta", "alpha", "omega", "beta"]:
    heapq.heappush(word_max_heap, ReverseOrder(w))
largest_word = heapq.heappop(word_max_heap).val  # "omega"
```

---

### 5.3. Hai Mẫu Thuật toán Kinh điển: Streaming Top-$K$ & Trộn $K$ Luồng Đã sắp xếp

#### Mẫu 1: Tìm Top-$K$ Phần tử Lớn nhất trên Luồng dữ liệu trong $O(n \log k)$ Thời gian & $O(k)$ Bộ nhớ

Giả sử một luồng dữ liệu khổng lồ sinh ra $n = 10^9$ bản ghi và ta cần tìm $k = 10$ phần tử **lớn nhất**. Sắp xếp toàn bộ tốn $O(n \log n)$ thời gian và $O(n)$ RAM (tràn bộ nhớ!). Dùng Max-Heap chứa cả $n$ phần tử vẫn tốn $O(n)$ RAM.

**Chiến lược Tối ưu:** Duy trì một **Min-Heap dung lượng cố định $k$** lưu $k$ phần tử lớn nhất tính đến hiện tại!
- Nút gốc `heap[0]` chính là **phần tử nhỏ nhất trong nhóm Top-$K$** (đóng vai trò *ngưỡng gác cổng*).
- Khi phần tử mới `x` đi tới:
  - Nếu `len(heap) < k`: chèn `x` vào Heap.
  - Ngược lại, nếu `x > heap[0]`: loại bỏ `heap[0]` và thế chỗ bằng `x` ngay trong 1 lần vun xuống nhờ `heapq.heapreplace(heap, x)` ($O(\log k)$).
  - Ngược lại (`x <= heap[0]`): bỏ qua ngay lập tức trong **$O(1)$**!

#### Mẫu 2: Trộn $K$ Luồng Đã sắp xếp (*Merge $K$ Sorted Streams*) trong $O(N \log K)$ Thời gian & $O(K)$ Bộ nhớ

Cho $K$ tệp nhật ký (*log shards*) đã sắp xếp tăng dần với tổng cộng $N$ bản ghi. Ta nạp phần tử đầu tiên `(value, stream_id, iterator)` của mỗi luồng khác rỗng vào một Min-Heap kích thước tối đa $K$. Mỗi bước lấy phần tử nhỏ nhất toàn cục ra khỏi Heap rồi đẩy phần tử kế tiếp từ chính luồng đó vào Heap sẽ tạo ra luồng kết quả sắp xếp hoàn chỉnh chỉ với $O(K)$ RAM!

```python
import heapq
from typing import Iterable, Iterator, TypeVar

T = TypeVar("T")


def streaming_top_k(stream: Iterable[T], k: int) -> list[T]:
    """Tìm k phần tử lớn nhất trên luồng dữ liệu với O(n log k) thời gian và O(k) bộ nhớ."""
    if k <= 0:
        return []
    min_heap: list[T] = []
    for item in stream:
        if len(min_heap) < k:
            heapq.heappush(min_heap, item)
        elif item > min_heap[0]:
            heapq.heapreplace(min_heap, item)
    return sorted(min_heap, reverse=True)


def merge_k_sorted_streams(streams: list[Iterable[T]]) -> Iterator[T]:
    """Trộn K luồng đã sắp xếp (tổng N phần tử) trong O(N log K) thời gian và O(K) bộ nhớ."""
    min_heap: list[tuple[T, int, Iterator[T]]] = []
    for stream_id, stream in enumerate(streams):
        it = iter(stream)
        first = next(it, None)
        if first is not None:
            heapq.heappush(min_heap, (first, stream_id, it))

    while min_heap:
        val, stream_id, it = heapq.heappop(min_heap)
        yield val
        nxt = next(it, None)
        if nxt is not None:
            heapq.heappush(min_heap, (nxt, stream_id, it))
```

---

## 6. Thuật toán Sắp xếp Vun đống (Heap Sort Algorithm)

### 6.1. Thuật toán Heap Sort Tại chỗ Hai pha

Được đề xuất bởi J. W. J. Williams (1964) và hoàn thiện thành bản tại chỗ bởi R. W. Floyd (1964), **Heap Sort** sắp xếp mảng `arr` gồm $n$ phần tử **tăng dần** mà không cần cấp phát mảng phụ ($O(1)$ bộ nhớ bổ sung).

> **Vì sao sắp xếp tăng dần lại dùng Max-Heap chứ không dùng Min-Heap?**  
> Trong Max-Heap, phần tử lớn nhất nằm ở `arr[0]`. Mỗi khi rút phần tử lớn nhất ra, ô cuối cùng của vùng Heap hiện hành `arr[end]` vừa được giải phóng — và đó **chính xác là vị trí đích cuối cùng** của phần tử lớn nhất trong mảng tăng dần! Nhờ chia mảng thành tiền tố Max-Heap `arr[0 .. end]` và hậu tố đã sắp xếp `arr[end + 1 .. n - 1]`, thuật toán đạt $O(1)$ bộ nhớ phụ thực sự.

#### Hai Pha Thực thi
- **Pha 1 — Xây dựng Max-Heap ($O(n)$):** Chạy `_sift_down_max` từ dưới lên cho `i = (n // 2) - 1` về `0`.
- **Pha 2 — Trích xuất Liên tiếp ($O(n \log n)$):** Cho `end` chạy từ `n - 1` giảm về `1`:
  1. Hoán đổi `arr[0]` (phần tử lớn nhất còn lại) với `arr[end]`.
  2. Khôi phục tính chất Max-Heap trên vùng tiền tố `arr[0 .. end - 1]` bằng `_sift_down_max(arr, 0, end)`.

```python
def _sift_down_max(arr: list, start: int, end: int) -> None:
    """Vun xuống nút `start` trong vùng Max-Heap arr[0 .. end - 1]."""
    root = start
    while True:
        largest = root
        left = 2 * root + 1
        right = 2 * root + 2

        if left < end and arr[left] > arr[largest]:
            largest = left
        if right < end and arr[right] > arr[largest]:
            largest = right

        if largest != root:
            arr[root], arr[largest] = arr[largest], arr[root]
            root = largest
        else:
            break


def heap_sort(arr: list) -> list:
    """Sắp xếp Heap Sort tại chỗ: thời gian xấu nhất O(n log n), bộ nhớ phụ O(1)."""
    n = len(arr)
    # Pha 1: Xây dựng Max-Heap trong thời gian tuyến tính O(n)
    for i in range((n // 2) - 1, -1, -1):
        _sift_down_max(arr, i, n)

    # Pha 2: Trích xuất lần lượt từng cực đại về cuối mảng trong O(n log n)
    for end in range(n - 1, 0, -1):
        arr[0], arr[end] = arr[end], arr[0]  # Đưa cực đại hiện hành về đúng vị trí cuối
        _sift_down_max(arr, 0, end)          # Vun xuống khôi phục Max-Heap trên [0..end-1]
    return arr
```

---

### 6.2. Minh họa Chi tiết Từng bước Mảng của Heap Sort

Xét mảng đầu vào `arr = [4, 10, 3, 5, 1]` ($n = 5$):

```text
Mảng ban đầu:            [4, 10, 3, 5, 1]

--- PHA 1: Xây dựng Max-Heap (duyệt nút trong i = 1 về 0) ---
  i = 1 (arr[1]=10): hai con arr[3]=5, arr[4]=1 -> 10 >= max(5, 1), giữ nguyên.
                     Mảng: [4, 10, 3, 5, 1]
  i = 0 (arr[0]=4) : hai con arr[1]=10, arr[2]=3 -> đổi 4 <-> 10 (idx 1);
                     tại idx 1, hai con arr[3]=5, arr[4]=1 -> đổi 4 <-> 5 (idx 3).
                     Max-Heap thu được: [10, 5, 3, 4, 1]

--- PHA 2: Hoán đổi Gốc với Cuối vùng Heap & Vun xuống ---
  end = 4: Đổi arr[0]=10 <-> arr[4]=1   -> [1, 5, 3, 4 | 10]
           Vun xuống arr[0]=1 ở [0..3]  -> [5, 4, 3, 1 | 10]
  end = 3: Đổi arr[0]=5  <-> arr[3]=1   -> [1, 4, 3 | 5, 10]
           Vun xuống arr[0]=1 ở [0..2]  -> [4, 1, 3 | 5, 10] (hai con của idx 0 là 4 và 3; đổi 1 <-> 4)
  end = 2: Đổi arr[0]=4  <-> arr[2]=3   -> [3, 1 | 4, 5, 10]
           Vun xuống arr[0]=3 ở [0..1]  -> [3, 1 | 4, 5, 10] (3 >= 1, đã thỏa mãn Max-Heap)
  end = 1: Đổi arr[0]=3  <-> arr[1]=1   -> [1 | 3, 4, 5, 10]
           Vùng Heap còn 1 phần tử      -> Hoàn tất!

Mảng kết quả đã sắp xếp: [1, 3, 4, 5, 10]
```

---

### 6.3. Bảng Đối sánh Toàn diện: Heap Sort vs. Merge Sort vs. Quick Sort

| Tiêu chí đánh giá | **Heap Sort** | **Merge Sort** | **Quick Sort** (Chọn chốt ngẫu nhiên / Median-of-3) |
| :--- | :---: | :---: | :---: |
| **Thời gian Tốt nhất** | $\Theta(n \log n)$ (hoặc $O(n)$ nếu bằng nhau) | $\Theta(n \log n)$ | $\Theta(n \log n)$ |
| **Thời gian Trung bình** | $\Theta(n \log n)$ | $\Theta(n \log n)$ | $\Theta(n \log n)$ |
| **Thời gian Xấu nhất** | **$\Theta(n \log n)$** (Đảm bảo tuyệt đối!) | **$\Theta(n \log n)$** | $\Theta(n^2)$ |
| **Bộ nhớ phụ (*Auxiliary Space*)** | **$O(1)$ (Tại chỗ – In-place)** | $O(n)$ | $O(\log n)$ ngăn xếp đệ quy |
| **Tính ổn định (*Stability*)** | **Không ổn định (*Unstable*)** | **Ổn định (*Stable*)** | Không ổn định (bản chia tại chỗ) |
| **Tính cục bộ Cache CPU** | Trung bình/Kém (nhảy chỉ số $i \to 2i+1$) | Tốt (quét tuần tự) | **Xuất sắc** (quét tuần tự hai đầu) |

#### Phản ví dụ Chứng minh Heap Sort Không ổn định (*Instability Proof*)
Xét mảng 3 phần tử có khóa trùng nhau `[(2, 'A'), (2, 'B'), (1, 'C')]` sắp xếp chỉ theo khóa số:
1. Sau Pha 1, mảng `[2_A, 2_B, 1_C]` đã là Max-Heap hợp lệ.
2. Bước đầu Pha 2 (`end = 2`), gốc `arr[0]` (`2_A`) hoán đổi thẳng về cuối với `arr[2]` (`1_C`), đẩy **`2_A` ra đứng sau `2_B`**: `[1_C, 2_B | 2_A]`. Vun xuống cho `[2_B, 1_C | 2_A]`, và bước cuối đổi `2_B` với `1_C` thu được `[1_C, 2_B, 2_A]`. Thứ tự gốc `(2, 'A')` đứng trước `(2, 'B')` đã bị đảo ngược!

> **Góc nhìn Hệ thống (*Introsort*):** Dù trên thực tế Quick Sort thường chạy nhanh hơn Heap Sort khoảng $1.5\times$–$2\times$ nhờ quét bộ nhớ tuần tự thân thiện với cache CPU, thuật toán `std::sort` của C++ (**Introsort**) sử dụng **Heap Sort làm cơ chế phòng vệ**: ngay khi độ sâu đệ quy của Quick Sort vượt quá $2 \lfloor \log_2 n \rfloor$, thuật toán tự động chuyển sang Heap Sort để kết hợp tốc độ thực tế của Quick Sort với cam kết $O(n \log n)$ trường hợp xấu nhất và $O(1)$ bộ nhớ của Heap Sort!

---

## 7. Ứng dụng Thực tiễn trong Tài chính Định lượng & Thương mại Điện tử

Trong các nền tảng thanh toán điện tử và giao dịch tài chính tần suất cao, dữ liệu chảy liên tục (*real-time streams*) khiến việc sắp xếp lại toàn bộ tập dữ liệu sau mỗi sự kiện là bất khả thi. Cấu trúc Heap giải quyết trọn vẹn ba bài toán cốt lõi sau:

1. **Giám sát Thời gian thực Top-$K$ Giao dịch Tài chính Bất thường (*Anomalous Transaction Monitor*):** Hệ thống phòng chống gian lận chấm điểm rủi ro $s \in [0, 100]$ cho hàng chục nghìn giao dịch thẻ/ví điện tử mỗi giây. Một **Min-Heap giới hạn kích thước $K$** giữ lại chính xác $K$ giao dịch đáng ngờ nhất với chi phí $O(\log K)$ mỗi giao dịch và $O(K)$ bộ nhớ.
2. **Theo dõi Trung vị Trượt Hai Heap (*Continuous Two-Heap Median*) & Sổ lệnh Khớp giá – Thời gian (*Limit Order Book*):**
   - **Trung vị Trượt Hai Heap:** Chia luồng giá trị giao dịch thành hai nửa cân bằng: **Max-Heap `lower`** giữ nửa nhỏ hơn và **Min-Heap `upper`** giữ nửa lớn hơn sao cho $0 \le |\text{lower}| - |\text{upper}| \le 1$. Mỗi giao dịch mới cập nhật trong $O(\log n)$ và truy vấn trung vị chính xác tức thì trong **$O(1)$**!
   - **Sổ lệnh Giới hạn (*Limit Order Book – Bid-Ask Spread*):** Các lệnh đặt mua (*Bids*) lưu trong **Max-Heap** theo `(-price, timestamp)`, các lệnh đặt bán (*Asks*) lưu trong **Min-Heap** theo `(+price, timestamp)`. Khi $\text{best\_bid} \ge \text{best\_ask}$, hệ thống tự động khớp lệnh; ngược lại, chênh lệch giá mua – bán (**Bid-Ask Spread** $= \text{best\_ask} - \text{best\_bid}$) được báo giá trực tiếp trong $O(1)$.

```python
from dataclasses import dataclass
import heapq
import itertools


@dataclass(frozen=True)
class Transaction:
    tx_id: str
    merchant: str
    amount_usd: float
    risk_score: float


class AnomalousTransactionMonitor:
    """Bộ giám sát thời gian thực Top-K giao dịch rủi ro cao bằng Min-Heap cỡ K."""

    def __init__(self, k: int) -> None:
        if k <= 0:
            raise ValueError("k phải là số nguyên dương")
        self.k = k
        self._counter = itertools.count()
        self._min_heap: list[tuple[float, int, Transaction]] = []

    def ingest(self, tx: Transaction) -> None:
        entry = (tx.risk_score, next(self._counter), tx)
        if len(self._min_heap) < self.k:
            heapq.heappush(self._min_heap, entry)
        elif tx.risk_score > self._min_heap[0][0]:
            heapq.heapreplace(self._min_heap, entry)

    def top_alerts(self) -> list[Transaction]:
        return [
            entry[2]
            for entry in sorted(self._min_heap, key=lambda e: (-e[0], e[1]))
        ]


class StreamingMedianTracker:
    """Bộ theo dõi trung vị chính xác trên luồng dữ liệu: cập nhật O(log n), truy vấn O(1)."""

    def __init__(self) -> None:
        self._lower_max: list[float] = []  # Max-Heap thông qua đổi dấu số thực
        self._upper_min: list[float] = []  # Min-Heap tiêu chuẩn

    def add_value(self, x: float) -> None:
        # Bước 1: Đưa qua lower_max rồi chuyển phần tử lớn nhất của lower_max sang upper_min
        largest_lower = -heapq.heappushpop(self._lower_max, -x)
        heapq.heappush(self._upper_min, largest_lower)

        # Bước 2: Tái cân bằng kích thước sao cho len(lower_max) == len(upper_min) hoặc +1
        if len(self._upper_min) > len(self._lower_max):
            smallest_upper = heapq.heappop(self._upper_min)
            heapq.heappush(self._lower_max, -smallest_upper)

    def median(self) -> float:
        if not self._lower_max:
            raise ValueError("Chưa có dữ liệu giao dịch")
        if len(self._lower_max) > len(self._upper_min):
            return -self._lower_max[0]
        return (-self._lower_max[0] + self._upper_min[0]) / 2.0


class LimitOrderBook:
    """Sổ lệnh giới hạn khớp theo ưu tiên Giá - Thời gian & theo dõi Bid-Ask Spread."""

    def __init__(self, symbol: str) -> None:
        self.symbol = symbol
        self._seq = itertools.count(1)
        self._bids: list[tuple[float, int, str, int]] = []  # (-price, seq, id, qty)
        self._asks: list[tuple[float, int, str, int]] = []  # (+price, seq, id, qty)

    def submit_order(self, side: str, order_id: str, price: float, qty: int) -> list[str]:
        trades: list[str] = []
        seq = next(self._seq)
        if side.upper() == "BUY":
            heapq.heappush(self._bids, (-price, seq, order_id, qty))
        elif side.upper() == "SELL":
            heapq.heappush(self._asks, (price, seq, order_id, qty))
        else:
            raise ValueError("side phải nhận giá trị 'BUY' hoặc 'SELL'")

        # Khớp lệnh liên tục chừng nào giá đặt mua tốt nhất >= giá đặt bán tốt nhất
        while self._bids and self._asks and (-self._bids[0][0] >= self._asks[0][0]):
            neg_bid_p, b_seq, b_id, b_qty = heapq.heappop(self._bids)
            ask_p, a_seq, a_id, a_qty = heapq.heappop(self._asks)
            matched_qty = min(b_qty, a_qty)
            exec_price = ask_p if a_seq < b_seq else -neg_bid_p
            trades.append(
                f"MATCH {matched_qty} {self.symbol} @ ${exec_price:.2f} ({b_id} <-> {a_id})"
            )
            if b_qty > matched_qty:
                heapq.heappush(self._bids, (neg_bid_p, b_seq, b_id, b_qty - matched_qty))
            if a_qty > matched_qty:
                heapq.heappush(self._asks, (ask_p, a_seq, a_id, a_qty - matched_qty))
        return trades

    def quote_spread(self) -> tuple[float | None, float | None, float | None]:
        best_bid = -self._bids[0][0] if self._bids else None
        best_ask = self._asks[0][0] if self._asks else None
        spread = round(best_ask - best_bid, 4) if (best_bid and best_ask) else None
        return best_bid, best_ask, spread


if __name__ == "__main__":
    # 1. Giám sát Top-3 giao dịch thương mại điện tử rủi ro cao & trung vị trượt
    monitor = AnomalousTransactionMonitor(k=3)
    median_tracker = StreamingMedianTracker()
    sample_stream = [
        Transaction("TX-101", "ElectroMart", 120.0, 18.5),
        Transaction("TX-102", "LuxWatchGlobal", 4850.0, 94.2),
        Transaction("TX-103", "FreshGrocer", 45.0, 4.1),
        Transaction("TX-104", "CryptoGiftCards", 1990.0, 89.7),
        Transaction("TX-105", "CoffeeCorner", 8.5, 1.2),
        Transaction("TX-106", "OffshoreWireHub", 9200.0, 97.8),
    ]
    for tx in sample_stream:
        monitor.ingest(tx)
        median_tracker.add_value(tx.amount_usd)

    print("Top-3 Cảnh báo Rủi ro:", [(t.tx_id, t.risk_score) for t in monitor.top_alerts()])
    print(f"Trung vị Trượt Giá trị Giao dịch: ${median_tracker.median():.2f}")

    # 2. Sổ lệnh giới hạn khớp theo Giá - Thời gian (VN30F)
    lob = LimitOrderBook("VN30F")
    lob.submit_order("SELL", "S1", 1250.50, 10)
    lob.submit_order("SELL", "S2", 1250.00, 5)
    lob.submit_order("BUY", "B1", 1249.50, 8)
    print("Trước khi khớp (Bid, Ask, Spread):", lob.quote_spread())
    executions = lob.submit_order("BUY", "B2", 1250.50, 7)
    print("Kết quả khớp lệnh:", executions)
    print("Sau khi khớp (Bid, Ask, Spread):", lob.quote_spread())
```

**Kết quả thực thi mẫu:**
```text
Top-3 Cảnh báo Rủi ro: [('TX-106', 97.8), ('TX-102', 94.2), ('TX-104', 89.7)]
Trung vị Trượt Giá trị Giao dịch: $1055.00
Trước khi khớp (Bid, Ask, Spread): (1249.5, 1250.0, 0.5)
Kết quả khớp lệnh: ['MATCH 5 VN30F @ $1250.00 (B2 <-> S2)', 'MATCH 2 VN30F @ $1250.50 (B2 <-> S1)']
Sau khi khớp (Bid, Ask, Spread): (1249.5, 1250.5, 1.0)
```

---

## 8. Bảng Kiểm Ôn tập & Câu hỏi Phân tích Chuyên sâu

### 8.1. Checklist Tự đánh giá Chuẩn đầu ra

- [ ] **Phân tách ADT và Cấu trúc lưu trữ:** Phân biệt rõ *Priority Queue ADT* (`insert`, `peek`, `extract_min`, `change_priority`) với cấu trúc cài đặt cụ thể là *Binary Heap*.
- [ ] **Hai Bất biến của Binary Heap:** Kiểm chứng được *Tính chất Cấu trúc* (cây nhị phân hoàn chỉnh chiều cao $\lfloor \log_2 n \rfloor$) và *Tính chất Thứ tự Heap*, giải thích rõ vì sao Heap **không phải** là BST.
- [ ] **Công thức Chỉ số Mảng 0-Based:** Viết chính xác `parent(i) = (i - 1) // 2`, `left(i) = 2*i + 1`, `right(i) = 2*i + 2` và miền nút lá `n // 2 .. n - 1` không sai lệch chỉ số biên.
- [ ] **Thao tác Vun đống $O(\log n)$:** Mô phỏng bằng tay `_sift_up` và `_sift_down`, giải thích chặt chẽ vì sao `_sift_down` trên Min-Heap bắt buộc phải đổi chỗ với con *nhỏ hơn*.
- [ ] **Chứng minh $O(n)$ của Floyd `heapify`:** Trình bày lại đầy đủ phép biến đổi tổng $\sum_{h=0}^{\lfloor \log_2 n \rfloor} \lceil n / 2^{h+1} \rceil \cdot O(h) = O(n)$ dựa trên chuỗi hội tụ $\sum_{h=0}^{\infty} h / 2^h = 2$.
- [ ] **Kỹ thuật `heapq` Thực chiến:** Sử dụng thành thạo tuple `(priority, next(counter), item)` để tránh lỗi `TypeError`, mô phỏng Max-Heap và giải bài toán Top-$K$ với $O(n \log k)$ thời gian và $O(k)$ bộ nhớ.
- [ ] **Thuật toán Heap Sort:** Cài đặt trọn vẹn Heap Sort tại chỗ hai pha bằng Max-Heap, chứng minh độ phức tạp $\Theta(n \log n)$ mọi trường hợp, $O(1)$ bộ nhớ phụ và chỉ ra phản ví dụ chứng minh tính không ổn định.

---

### 8.2. Câu hỏi Tự luận & Phân tích Độ phức tạp

1. **Vị trí của Phần tử Lớn nhất trong Min-Heap:**  
   *Câu hỏi:* Trong một Min-Heap hợp lệ gồm $n$ phần tử đôi một phân biệt, phần tử **lớn nhất** bắt buộc phải nằm trong dải chỉ số nào của mảng? Độ phức tạp thời gian chính xác để tìm phần tử lớn nhất trong Min-Heap là bao nhiêu?  
   *Gợi ý phân tích:* Mọi nút trong đều có ít nhất một nút con lớn hơn nó; do đó phần tử lớn nhất bắt buộc phải là một trong $\lceil n / 2 \rceil$ **nút lá** (`A[n // 2 .. n - 1]`), đòi hỏi $\Theta(n)$ phép so sánh trong trường hợp xấu nhất.

2. **Vì sao Khởi tạo Heap từ trên xuống bằng `_sift_up` tốn $\Omega(n \log n)$?**  
   *Câu hỏi:* Giả sử ta xây dựng Min-Heap bằng cách chạy vòng lặp `for i in range(n): _sift_up(i)`. Hãy chỉ ra một dãy đầu vào kích thước $n$ (ví dụ dãy giảm ngặt $[n, n-1, \dots, 1]$) và chứng minh tổng số phép hoán đổi của thuật toán này đạt cận dưới $\Omega(n \log n)$.

3. **Quan hệ giữa Mảng Đã sắp xếp và Min-Heap:**  
   *Câu hỏi:* Mọi mảng đã sắp xếp không giảm có tự động là một Min-Heap hợp lệ hay không? Ngược lại, phép duyệt Tiền thứ tự (*Pre-order*), Trung thứ tự (*In-order*) hoặc Theo mức (*Level-order*) trên một Min-Heap có luôn sinh ra dãy đã sắp xếp hay không? Chứng minh hoặc nêu phản ví dụ cụ thể.

4. **Phân tích Đánh đổi trên Heap $d$-phân (*$d$-ary Heap*):**  
   *Câu hỏi:* Một **$d$-ary Heap** mở rộng Binary Heap bằng cách cho phép mỗi nút có tối đa $d$ nút con ($d \ge 2$) lưu trên mảng phẳng. Hãy thiết lập công thức chỉ số 0-based cho `parent(i)` và con thứ $k$ ($1 \le k \le d$), xác định chiều cao cây $\Theta(\log_d n)$ và so sánh số phép so sánh của `insert` với `extract_min`. Vì sao $d = 4$ thường chạy nhanh hơn $d = 2$ trong thuật toán Dijkstra trên đồ thị dày?

5. **Ba Chiến lược Tìm Phần tử Lớn thứ $k$ (*$k$-th Largest Element*):**  
   *Câu hỏi:* So sánh độ phức tạp thời gian và bộ nhớ phụ khi tìm phần tử lớn thứ $k$ trong $n$ phần tử bằng: (a) sắp xếp toàn mảng, (b) `heapify` Max-Heap trong $O(n)$ rồi gọi `pop()` đúng $k$ lần, và (c) duy trì Min-Heap kích thước $k$. Trong miền giá trị nào của $k$ theo $n$ (và ràng buộc dữ liệu luồng vs. dữ liệu nằm sẵn trong RAM) thì (b) ưu việt hơn (c) và ngược lại?

6. **Lỗi Sai Kinh điển khi Xóa Phần tử tại Chỉ số Bất kỳ `i` trong Min-Heap:**  
   *Câu hỏi:* Để xóa phần tử tại chỉ số $i$ bất kỳ ($0 \le i < n - 1$) trong Min-Heap, một lập trình viên gán `A[i] = A.pop()` rồi **chỉ gọi** `_sift_down(i)`. Hãy xây dựng một Min-Heap phản ví dụ cụ thể mà tại đó `_sift_down(i)` không thực hiện bước nào nhưng cây sau khi xóa lại **vi phạm tính chất Min-Heap** vì lẽ ra phải gọi `_sift_up(i)`!

7. **Mở rộng Hai Heap sang Phân vị Động Bất kỳ (*Dynamic Streaming Percentile*):**  
   *Câu hỏi:* Trong lớp `StreamingMedianTracker`, hai Heap duy trì tỷ lệ kích thước $50\% / 50\%$. Hãy thiết kế lại điều kiện tái cân bằng kích thước giữa `lower_max` và `upper_min` để theo dõi liên tục **Phân vị thứ 95 (*95th Percentile* – đo lường rủi ro VaR hoặc độ trễ SLA)** của luồng giao dịch tài chính với $O(\log n)$ mỗi lần cập nhật và $O(1)$ mỗi lần truy vấn.
