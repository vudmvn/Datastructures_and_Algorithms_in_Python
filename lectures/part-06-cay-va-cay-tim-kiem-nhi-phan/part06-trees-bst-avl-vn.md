# Part 06: Cây, Cây Tìm kiếm Nhị phân (BST) và Cây Tự cân bằng AVL

**Cập nhật lần cuối:** 19 tháng 12 năm 2026

> **Học phần:** Cấu trúc dữ liệu và Giải thuật với Python (DSAI1002)  
> **Giảng viên:** TS. Vũ Đức Minh (`minhvd@neu.edu.vn`)  
> **Đơn vị:** Khoa Khoa học Dữ liệu & Trí tuệ Nhân tạo – Trường Đại học Kinh tế Quốc dân (NEU)  
> **Tài liệu tham khảo chính:** Narasimha Karumanchi (2020), *Data Structures and Algorithmic Thinking with Python*; Michael T. Goodrich, Roberto Tamassia, & Michael H. Goldwasser (2013), *Data Structures and Algorithms in Python*.

---

## 1. Mục tiêu Học tập và Động lực (Learning Objectives & Motivation)

### 1.1. Mục tiêu học tập

Sau khi hoàn thành bài giảng này, sinh viên có thể:

- Giải thích được vì sao các cấu trúc dữ liệu phân cấp phi tuyến tính (*hierarchical non-linear data structures*) giúp phá vỡ sự đánh đổi cố hữu giữa tìm kiếm và cập nhật trên mảng (*array*) và danh sách liên kết (*linked list*).
- Định nghĩa và tính toán chính xác các đại lượng cốt lõi trên cây — bao gồm **độ sâu** (*depth*), **chiều cao** (*height*), **bậc** (*degree*), **độ dài đường đi** (*path length*) và **kích thước cây con** (*subtree size*) — đồng thời chuyển đổi cây tổng quát $k$-nhánh sang biểu diễn **Con trái – Anh em phải** (*Left-Child Right-Sibling – LCRS*).
- Phân loại được 4 dạng cấu trúc của cây nhị phân: **Đầy đủ** (*Full / Proper*), **Hoàn chỉnh** (*Complete*), **Hoàn hảo** (*Perfect*) và **Suy biến / Lệch** (*Degenerate / Skewed*); chứng minh các cận toán học liên hệ giữa số nút $n$ và chiều cao $h$; so sánh biểu diễn mảng ngầm định với biểu diễn nút liên kết `TreeNode`.
- Cài đặt và vết từng bước (*step-by-step trace*) các giải thuật **Duyệt theo chiều sâu** (*Depth-First Traversal*: **Pre-order**, **In-order**, **Post-order**) bằng cả đệ quy lẫn vòng lặp với ngăn xếp tường minh (*explicit stack*), cùng **Duyệt theo chiều rộng** (*Breadth-First / Level-Order Traversal*) với `collections.deque`; phân biệt bộ nhớ phụ $O(h)$ và $O(w)$.
- Phát biểu bất biến thứ tự toàn cục của **Cây tìm kiếm nhị phân (BST)**, nhận diện bẫy kiểm tra cục bộ thông qua hàm `is_valid_bst`, và cài đặt hoàn chỉnh từ đầu (*from scratch*) các thao tác `search`, `insert`, `find_min`, `find_max`, `inorder_successor` và `delete` (đủ 3 trường hợp xóa).
- Chứng minh vì sao **Cây AVL** luôn đảm bảo chiều cao $h = O(\log n)$ dựa trên cận dưới dãy Fibonacci, thực hiện thành thạo 4 phép quay tái cân bằng (**LL**, **RR**, **LR**, **RL**) và cài đặt lớp `AVLTree` hỗ trợ truy vấn khoảng có cắt tỉa nhánh (`range_search`).
- Xây dựng ứng dụng thực tiễn trong Tài chính & Thương mại điện tử: **Sổ lệnh Giới hạn Tài chính và Chỉ mục Thanh khoản theo Khoảng giá** (*Financial Limit Order Book & Price-Range Liquidity Index*) bằng Python trên nền cây AVL.

### 1.2. Vì sao cần vượt ra ngoài các Cấu trúc Dữ liệu Tuyến tính?

Ở các phần trước của học phần DSAI1002, chúng ta đã nghiên cứu các cấu trúc dữ liệu tuyến tính (*linear data structures*): **Mảng** (*Array*), **Danh sách liên kết** (*Linked List*), **Ngăn xếp** (*Stack*) và **Hàng đợi** (*Queue*). Trong cấu trúc tuyến tính, mỗi phần tử chỉ có tối đa một phần tử đứng liền trước và một phần tử đứng liền sau. Dù rất hiệu quả khi quét tuần tự hoặc thao tác ở hai đầu, chúng gặp phải một "nút thắt cổ chai" không thể vượt qua khi cần duy trì một **tập dữ liệu có thứ tự thay đổi liên tục**:

| Cấu trúc Tuyến tính | Tìm kiếm (`key`) | Chèn / Xóa | Truy vấn khoảng `[low, high]` | Điểm nghẽn cốt lõi |
|:---|:---:|:---:|:---:|:---|
| **Mảng động chưa sắp xếp** | $O(n)$ | $O(1)$ khấu hao ở cuối; $O(n)$ vị trí bất kỳ | $O(n)$ | Phải quét tuyến tính toàn bộ mảng để tìm khóa hoặc khoảng |
| **Mảng động đã sắp xếp** | $O(\log n)$ (Binary Search) | $O(n)$ | $O(\log n + k)$ | Chèn hoặc xóa buộc phải dịch chuyển tới $n$ phần tử liên tiếp |
| **Danh sách liên kết đôi** | $O(n)$ | $O(1)$ khi biết con trỏ; $O(n)$ để định vị | $O(n)$ | Không truy cập ngẫu nhiên $O(1)$ tới điểm giữa để chia đôi |

Liệu chúng ta có thể đạt được đồng thời **tìm kiếm $O(\log n)$**, **chèn $O(\log n)$**, **xóa $O(\log n)$** và **truy vấn khoảng có thứ tự $O(\log n + k)$** hay không? Câu trả lời là **Có** — bằng cách tổ chức các con trỏ thành một **cấu trúc phân nhánh hai chiều theo tầng**: **Cây tìm kiếm tự cân bằng** (*Self-Balancing Search Tree*).

Hơn thế nữa, rất nhiều hệ thống thực tế mang bản chất phân cấp tự nhiên mà cấu trúc tuyến tính không thể mô hình hóa trực tiếp:

1. **Hệ thống tệp tin của Hệ điều hành (*File Systems*):** Thư mục gốc (`/` hoặc `C:\`) phân nhánh đệ quy thành các thư mục con và tệp dữ liệu.
2. **Mô hình Đối tượng Tài liệu (*HTML / XML DOM*):** Trình duyệt web phân tích trang `<html>` thành cây gồm `<body>`, `<div>`, `<p>` để dàn trang và bắt sự kiện giao diện.
3. **Sơ đồ Tổ chức Doanh nghiệp (*Organizational Charts*):** Hệ thống quản trị phân cấp từ Hội đồng quản trị $\to$ CEO $\to$ các Khối/Phòng ban $\to$ Nhóm chuyên môn.
4. **Bộ máy Chỉ mục Cơ sở dữ liệu (*Database Indexes*):** Các hệ quản trị CSDL (PostgreSQL, MySQL InnoDB) sử dụng cây cân bằng nhiều nhánh (**B-Tree / B+ Tree**) để thực thi truy vấn khoảng (`WHERE price BETWEEN 100 AND 150`) chỉ với vài lần đọc đĩa.
5. **Sổ lệnh Giao dịch Tài chính (*Financial Limit Order Books*):** Các sàn chứng khoán và tài sản số lưu trữ các mức giá Đặt mua (*Bid*) và Đặt bán (*Ask*) trong cây cân bằng để khớp lệnh, hủy lệnh và thống kê độ sâu thanh khoản thị trường ở tốc độ micro-giây.

---

## 2. Cây Tổng quát và Hệ thống Thuật ngữ Cốt lõi (General Trees & Core Terminology)

### 2.1. Định nghĩa Toán học của Cây có Gốc (Rooted Tree)

Dưới góc nhìn lý thuyết đồ thị, một **cây tự do** (*free tree*) là một đồ thị vô hướng, liên thông và không có chu trình $G = (V, E)$, thỏa mãn $|E| = |V| - 1$. Trong cấu trúc dữ liệu, chúng ta hầu như luôn làm việc với **cây có gốc** (*rooted tree*), được định nghĩa đệ quy như sau:

> **Định nghĩa Đệ quy:** Một **cây có gốc** $T$ hoặc là rỗng, hoặc bao gồm một nút đặc biệt $r$ gọi là **nút gốc** (*root*) cùng một tập hữu hạn không hoặc nhiều cây có gốc rời nhau $T_1, T_2, \dots, T_k$ gọi là các **cây con** (*subtrees*) của $r$, trong đó gốc của mỗi cây con được nối từ $r$ bằng một cạnh có hướng.

Xét ví dụ một cây tổng quát gồm $n = 10$ nút dưới đây:

```text
Mức / Độ sâu 0:                  [ A ]                  <-- Nút gốc (Root)
                               /   |   \
Mức / Độ sâu 1:             [B]   [C]   [D]             <-- Các con của A (Siblings)
                            / \         /|\
Mức / Độ sâu 2:           [E] [F]     [G][H][I]
                              /
Mức / Độ sâu 3:             [J]                         <-- Nút lá sâu nhất (Deepest Leaf)
```

### 2.2. Các Thuật ngữ Cốt lõi trên Cây

- **Nút (*Node*):** Đơn vị cấu trúc cơ sở lưu trữ dữ liệu (`key` / `value`) và các tham chiếu liên kết tới các nút khác.
- **Nút gốc (*Root*):** Nút duy nhất nằm ở đỉnh cao nhất của cây, không có nút cha (`A` trong hình trên). Mọi cây khác rỗng có đúng một nút gốc.
- **Cạnh (*Edge*):** Liên kết có hướng $(u, v)$ nối từ nút cha $u$ xuống nút con $v$. Một cây có $n \ge 1$ nút luôn có đúng **$n - 1$ cạnh** (vì mọi nút ngoại trừ nút gốc đều có duy nhất một cạnh đi vào từ nút cha của nó).
- **Nút cha (*Parent*) và Nút con (*Child*):** Nếu có cạnh $(u, v)$ thì $u$ là **nút cha** của $v$, và $v$ là **nút con** của $u$ (ví dụ `B` là cha của `E` và `F`).
- **Nút anh em (*Siblings*):** Các nút có **cùng chung một nút cha** (ví dụ `{G, H, I}` là các nút anh em dưới nút cha `D`; lưu ý `{F, G}` *không* phải là anh em dù cùng ở mức 2).
- **Nút lá / Nút ngoài (*Leaf / External Node*):** Nút không có bất kỳ nút con nào (`E`, `J`, `C`, `G`, `H`, `I`).
- **Nút trong (*Internal Node*):** Nút có ít nhất một nút con (`A`, `B`, `D`, `F`). Nút gốc cũng là nút trong trừ khi cây chỉ có duy nhất 1 nút.
- **Đường đi (*Path*) và Độ dài đường đi (*Path Length*):** Đường đi từ nút $u_0$ xuống nút $u_k$ là dãy nút $\langle u_0, u_1, \dots, u_k \rangle$ sao cho $u_i$ là cha của $u_{i+1}$ với mọi $0 \le i < k$. **Độ dài đường đi** được đo bằng **số cạnh** $k$ trên đường đi đó (ví dụ đường đi $\langle A, B, F, J \rangle$ có độ dài bằng $3$). Trên cây, luôn tồn tại **duy nhất** một đường đi từ gốc tới mọi nút.
- **Tổ tiên (*Ancestor*) và Hậu duệ (*Descendant*):** Nếu có đường đi từ $u$ xuống $v$, ta gọi $u$ là **tổ tiên** của $v$ và $v$ là **hậu duệ** của $u$. Nếu $u \ne v$, ta gọi là **tổ tiên thực sự** (*proper ancestor*) và **hậu duệ thực sự** (*proper descendant*).
- **Bậc (*Degree*):** **Bậc của một nút** $\deg(u)$ là số nút con trực tiếp của $u$ ($\deg(A) = 3$, $\deg(F) = 1$, $\deg(J) = 0$). **Bậc của cây** là bậc lớn nhất trong tất cả các nút: $\max_{u \in V} \deg(u)$.
- **Cây con (*Subtree*):** Với mọi nút $u \in T$, **cây con gốc $u$** bao gồm chính nút $u$ và toàn bộ các hậu duệ của $u$.

### 2.3. Độ sâu (Depth) và Chiều cao (Height): Định nghĩa Toán học Chính xác

Sinh viên rất hay nhầm lẫn giữa **độ sâu** và **chiều cao**. Hãy ghi nhớ trực giác ngược chiều nhau: **Độ sâu nhìn ngược lên gốc** (như độ sâu đáy biển tính từ mặt nước), còn **Chiều cao nhìn xuôi xuống lá xa nhất** (như chiều cao tòa nhà tính từ mặt đất).

1. **Độ sâu của nút $u$, $\text{depth}(u)$:** Số cạnh trên đường đi duy nhất từ nút gốc $r$ xuống nút $u$:
   $$\text{depth}(u) = \begin{cases} 0 & \text{nếu } u = r \text{ (nút gốc)}, \\ 1 + \text{depth}(\text{parent}(u)) & \text{trong trường hợp còn lại.} \end{cases}$$
   Ở cây ví dụ: $\text{depth}(A) = 0$, $\text{depth}(F) = 2$ và $\text{depth}(J) = 3$. Tập hợp tất cả các nút có cùng độ sâu $d$ tạo thành **mức (tầng) thứ $d$** (*level $d$*).

2. **Chiều cao của nút $u$, $\text{height}(u)$:** Số cạnh trên đường đi xuôi *dài nhất* từ nút $u$ xuống một nút lá thuộc cây con gốc $u$:
   $$\text{height}(u) = \begin{cases} -1 & \text{nếu } u = \text{None (quy ước cây con rỗng)}, \\ 0 & \text{nếu } u \text{ là nút lá}, \\ 1 + \max_{v \in \text{children}(u)} \text{height}(v) & \text{trong trường hợp còn lại.} \end{cases}$$
   Ở cây ví dụ: $\text{height}(J) = 0$, $\text{height}(F) = 1$, $\text{height}(B) = 2$, $\text{height}(C) = 0$ và $\text{height}(A) = 3$.

3. **Chiều cao của cây $T$, $h(T)$:** Chính là chiều cao của nút gốc, và cũng bằng độ sâu lớn nhất của một nút trong cây:
   $$h(T) = \text{height}(r) = \max_{u \in V} \text{depth}(u)$$

> **Lưu ý về Quy ước Đếm cạnh:** Xuyên suốt học phần DSAI1002 (theo chuẩn giáo trình Goodrich et al. và CLRS), độ dài đường đi, độ sâu và chiều cao đều được định nghĩa theo **số cạnh**. Theo quy ước này, cây chỉ có 1 nút gốc có chiều cao $h = 0$, và cây rỗng có chiều cao $h = -1$. (Một số tài liệu cơ bản đếm theo *số nút* khiến chiều cao tăng thêm $1$; sinh viên cần đọc kỹ quy ước của từng bài toán).

### 2.4. Biểu diễn Con trái – Anh em phải (Left-Child Right-Sibling – LCRS)

Làm thế nào để biểu diễn cây tổng quát khi mỗi nút có số lượng con tùy ý?
- **Danh sách con động (*Dynamic List of Children*):** Mỗi nút lưu danh sách `children: list[GeneralTreeNode]`. Trực quan, dễ cài đặt trong Python nhưng mỗi nút phải cấp phát một đối tượng danh sách động.
- **Biểu diễn Con trái – Anh em phải (*Left-Child Right-Sibling – LCRS*):** Phép đẳng cấu kinh điển biến *mọi* cây tổng quát bất kỳ thành cấu trúc chỉ dùng **đúng 2 con trỏ cố định trên mỗi nút**:
  1. `first_child` (con trỏ trái): trỏ xuống nút con đầu tiên bên trái nhất của nút hiện tại.
  2. `next_sibling` (con trỏ phải): trỏ ngang sang nút anh em kế tiếp ngay bên phải có cùng cha.

```text
Cây Tổng quát Nhiều nhánh:          Biểu diễn Đẳng cấu Con trái - Anh em phải (LCRS):
          [CEO]                                    [CEO]
        /   |   \                                 /
     [CTO][CFO][COO]                           [CTO] -----> [CFO] -----> [COO]
     /   \                                     /
  [AI]  [Data]                              [AI]  -----> [Data]
```

```python
from typing import Any, List, Optional


class GeneralTreeNode:
    """Nút của cây tổng quát k-nhánh sử dụng danh sách con động."""

    def __init__(self, val: Any) -> None:
        self.val = val
        self.children: List["GeneralTreeNode"] = []


class LCRSNode:
    """Biểu diễn cây tổng quát bằng 2 con trỏ (Left-Child Right-Sibling)."""

    def __init__(self, val: Any) -> None:
        self.val = val
        self.first_child: Optional["LCRSNode"] = None
        self.next_sibling: Optional["LCRSNode"] = None


def convert_to_lcrs(root: Optional[GeneralTreeNode]) -> Optional[LCRSNode]:
    """Chuyển đổi cây tổng quát sang biểu diễn LCRS trong thời gian O(n)."""
    if root is None:
        return None
    lcrs_node = LCRSNode(root.val)
    if root.children:
        lcrs_node.first_child = convert_to_lcrs(root.children[0])
        curr = lcrs_node.first_child
        for child in root.children[1:]:
            assert curr is not None
            curr.next_sibling = convert_to_lcrs(child)
            curr = curr.next_sibling
    return lcrs_node
```

---

## 3. Cây Nhị phân (Binary Trees)

### 3.1. Định nghĩa và Phân loại Cấu trúc Cây Nhị phân

**Cây nhị phân** (*Binary Tree*) là cây có gốc có thứ tự, trong đó mỗi nút có **tối đa 2 nút con**, được phân biệt tường minh là **con trái** (*left child*) và **con phải** (*right child*). Ngay cả khi một nút chỉ có 1 con, việc nút con đó nằm ở nhánh trái hay nhánh phải tạo ra hai cây nhị phân hoàn toàn khác nhau!

Bốn dạng hình thái cấu trúc quan trọng nhất của cây nhị phân gồm:

```text
1. Full (Proper)           2. Complete                3. Perfect                 4. Degenerate (Skewed)
  (0 hoặc 2 con)            (Lấp đầy từ trái qua)     (Mọi lá ở cùng mức h)      (Mỗi nút trong có 1 con)

        (1)                        (1)                        (1)                        (1)
       /   \                      /   \                      /   \                         \
     (2)   (3)                  (2)   (3)                  (2)   (3)                       (2)
          /   \                /   \  /                   /  \   /  \                        \
        (4)   (5)            (4)  (5)(6)                (4) (5) (6) (7)                      (3)
                                                                                               \
                                                                                               (4)
```

1. **Cây nhị phân đầy đủ / chính quy (*Full / Proper / Strict Binary Tree*):** Mọi nút trên cây chỉ có **0 con (nút lá)** hoặc **đủ 2 con**; không tồn tại nút nào có đúng 1 con (ví dụ: cây mã hóa nén Huffman, cây biểu thức toán học hai ngôi).
2. **Cây nhị phân hoàn chỉnh (*Complete Binary Tree*):** Mọi mức từ $0, 1, \dots, h - 1$ đều chứa tối đa số nút, và ở mức cuối cùng $h$, tất cả các nút được **dồn sát về phía bên trái** không có khoảng trống ở giữa (nền tảng của cấu trúc **Binary Heap** trong Part 07).
3. **Cây nhị phân hoàn hảo (*Perfect Binary Tree*):** Mọi nút trong đều có đủ 2 con *và* tất cả các nút lá đều nằm ở cùng một độ sâu $h$. Mọi cây hoàn hảo đều đồng thời là cây đầy đủ và hoàn chỉnh, nhưng chiều ngược lại không đúng.
4. **Cây nhị phân suy biến / lệch (*Degenerate / Skewed Binary Tree*):** Mọi nút trong chỉ có đúng 1 nút con (lệch hẳn sang trái, lệch hẳn sang phải, hoặc gấp khúc đơn nhánh). Về mặt cấu trúc, cây suy biến trở thành danh sách liên kết đơn với chiều cao $h = n - 1$, đánh mất hoàn toàn lợi thế logarit.

### 3.2. Các Tính chất Toán học Nền tảng

Xét một cây nhị phân khác rỗng $T$ gồm $n \ge 1$ nút và có chiều cao $h \ge 0$:

- **Tính chất 1 (Số nút tối đa ở độ sâu $d$):** Tại bất kỳ độ sâu $d \ge 0$ nào, cây nhị phân có tối đa **$2^d$ nút** (chứng minh quy nạp dễ dàng: mức gốc có $2^0 = 1$ nút, mỗi nút ở mức $d - 1$ sinh tối đa $2$ con ở mức $d$).
- **Tính chất 2 (Quan hệ giữa tổng số nút $n$ và chiều cao $h$):**
  $$h + 1 \le n \le \sum_{d=0}^{h} 2^d = 2^{h+1} - 1$$
  Dấu bằng bên trái $n = h + 1$ xảy ra khi cây **suy biến** (mỗi mức chỉ có 1 nút qua $h + 1$ mức); dấu bằng bên phải $n = 2^{h+1} - 1$ xảy ra khi cây **hoàn hảo**.
- **Tính chất 3 (Cận chặt của chiều cao $h$ theo số nút $n$):** Từ bất đẳng thức ở Tính chất 2:
  - Từ $n \le 2^{h+1} - 1 \iff n + 1 \le 2^{h+1}$, lấy $\log_2$ hai vế được $h + 1 \ge \log_2(n + 1)$. Do $h$ nguyên nên điều này tương đương $h \ge \lfloor \log_2 n \rfloor$.
  - Từ $n \ge h + 1$, suy ra ngay $h \le n - 1$.
  $$\lfloor \log_2 n \rfloor \le h \le n - 1$$
  Sự khác biệt này là khổng lồ: với $n = 1{,}000{,}000$ nút, một cây nhị phân hoàn chỉnh chỉ cao $h = \lfloor \log_2(10^6) \rfloor = 19$ cạnh, trong khi cây suy biến cao tới $h = 999{,}999$ cạnh!
- **Tính chất 4 (Định lý số nút lá trên cây đầy đủ):** Gọi $n_0, n_1, n_2$ lần lượt là số nút có $0, 1, 2$ con. Tổng số nút là $n = n_0 + n_1 + n_2$. Đếm tổng số cạnh theo số nhánh đi ra ta có $|E| = 0\cdot n_0 + 1\cdot n_1 + 2\cdot n_2$, mặt khác $|E| = n - 1$:
  $$n_1 + 2n_2 = (n_0 + n_1 + n_2) - 1 \implies n_0 = n_2 + 1$$
  Do đó, trong **cây nhị phân đầy đủ** ($n_1 = 0$), số nút lá luôn nhiều hơn số nút trong đúng 1 đơn vị: $L = I + 1$.

### 3.3. Biểu diễn trong Bộ nhớ: Mảng Ngầm định so với Nút Liên kết `TreeNode`

#### A. Biểu diễn bằng Mảng Ngầm định (Array Representation)

Ta có thể đánh chỉ số các nút theo từng mức từ trên xuống dưới, từ trái sang phải vào một mảng `A` đánh số từ `0`:
- Nút gốc đặt tại `index = 0`.
- Với một nút tại chỉ số `i`:
  - **Con trái (*Left child*):** `2 * i + 1`
  - **Con phải (*Right child*):** `2 * i + 2`
  - **Nút cha (*Parent*, với `i > 0`):** `(i - 1) // 2`

```text
Cây Hoàn chỉnh (Complete):         Lưu trữ Mảng (Không lãng phí ô nhớ nào):
       [10] (0)                    Chỉ số:  0    1    2    3    4    5
      /    \                       Giá trị:[10,  20,  30,  40,  50,  60]
  [20](1)  [30](2)
   /   \    /
[40]  [50][60]
 (3)   (4) (5)

Cây Lệch phải (Right-Skewed):      Lưu trữ Mảng (Lãng phí bộ nhớ theo hàm mũ!):
  [10] (0)                         Chỉ số:  0     1     2     3     4     5     6
     \                             Giá trị:[10, None,   20, None, None, None,   30]
     [20] (2)
        \                          (Cây lệch phải chiều cao h cần mảng kích thước
        [30] (6)                    2^(h+1) - 1 chỉ để chứa h + 1 phần tử!)
```

Vì vậy, biểu diễn mảng **rất lý tưởng cho Cây nhị phân hoàn chỉnh** (như Binary Heap — tiết kiệm con trỏ, tối ưu bộ nhớ đệm CPU cache), nhưng **không phù hợp cho cây tìm kiếm tổng quát có chèn/xóa và quay cây linh hoạt**.

#### B. Biểu diễn bằng Nút Liên kết (`TreeNode` Representation)

Với cây nhị phân tổng quát, BST và cây AVL, mỗi nút là một đối tượng cấp phát động lưu giá trị `val` (hoặc `key`) cùng hai tham chiếu `left` và `right`:

```text
               +------+--------+--------+
       root -> | None |   10   |  *     |
               +--+---+--------+--+-----+
                  |               |
         +--------+               +--------+
         v                                 v
+------+---+------+               +------+----+-----+
| None | 5 | None |               | None | 15 | None|
+------+---+------+               +------+----+-----+
```

```python
from typing import Any, Optional


class TreeNode:
    """Nút liên kết tiêu chuẩn của Cây Nhị phân."""

    def __init__(
        self,
        val: Any,
        left: Optional["TreeNode"] = None,
        right: Optional["TreeNode"] = None,
    ) -> None:
        self.val = val
        self.left = left
        self.right = right
```

---

## 4. Các Giải thuật Duyệt Cây (Tree Traversal Algorithms)

**Duyệt cây** (*Tree Traversal*) là quy trình đi qua tất cả các nút của cây, mỗi nút **đúng một lần** theo một trật tự có hệ thống. Khác với danh sách tuyến tính chỉ có chiều xuôi hoặc ngược, cây nhị phân phân nhánh theo hai hướng nên hình thành hai họ giải thuật lớn: **Duyệt theo chiều sâu** (*Depth-First Search – DFS*) và **Duyệt theo chiều rộng** (*Breadth-First Search – BFS*).

Xuyên suốt mục này, chúng ta dùng chung cây nhị phân bất đối xứng gồm 7 nút sau để minh họa và vết thuật toán:

```text
              [ 10 ]             (Độ sâu 0)
             /      \
          [ 5 ]    [ 15 ]        (Độ sâu 1)
          /   \         \
       [ 2 ] [ 7 ]     [ 20 ]    (Độ sâu 2)
                       /
                    [ 18 ]       (Độ sâu 3)
```

### 4.1. Duyệt theo Chiều sâu (DFS): Pre-order, In-order và Post-order

Trong DFS, ta đi sâu hết mức vào một nhánh con trước khi quay lui (*backtrack*). Nếu giữ quy ước nhánh trái luôn đi trước nhánh phải, ba thứ tự kinh điển chỉ khác nhau ở **thời điểm thăm nút gốc hiện tại `N`** so với cây con trái `L` và cây con phải `R`:

| Phép duyệt | Thứ tự | Quy tắc ghi nhớ | Ứng dụng điển hình | Kết quả trên Cây Ví dụ |
|:---|:---:|:---|:---|:---|
| **Pre-order** (Tiền thứ tự) | **$N \to L \to R$** | Thăm nút *trước* hai nhánh con | Nhân bản/tuần tự hóa cây (*serialization*), biểu thức tiền tố, in cây thư mục | `[10, 5, 2, 7, 15, 20, 18]` |
| **In-order** (Trung thứ tự) | **$L \to N \to R$** | Thăm nút *ở giữa* hai nhánh con | Trích xuất **dãy khóa tăng dần** trên cây BST, in biểu thức trung tố | `[2, 5, 7, 10, 15, 18, 20]` |
| **Post-order** (Hậu thứ tự) | **$L \to R \to N$** | Thăm nút *sau* khi xong hai con | Tính toán từ dưới lên (chiều cao cây, dung lượng thư mục), tính biểu thức hậu tố | `[2, 7, 5, 18, 20, 15, 10]` |

#### Cài đặt Đệ quy (Recursive Implementations)

```python
from typing import Any, List, Optional


def preorder_recursive(root: Optional[TreeNode]) -> List[Any]:
    """Duyệt Tiền thứ tự đệ quy (Node -> Left -> Right)."""
    result: List[Any] = []

    def _dfs(node: Optional[TreeNode]) -> None:
        if node is None:
            return
        result.append(node.val)  # 1. Thăm Nút hiện tại
        _dfs(node.left)          # 2. Duyệt cây con Trái
        _dfs(node.right)         # 3. Duyệt cây con Phải

    _dfs(root)
    return result


def inorder_recursive(root: Optional[TreeNode]) -> List[Any]:
    """Duyệt Trung thứ tự đệ quy (Left -> Node -> Right)."""
    result: List[Any] = []

    def _dfs(node: Optional[TreeNode]) -> None:
        if node is None:
            return
        _dfs(node.left)          # 1. Duyệt cây con Trái
        result.append(node.val)  # 2. Thăm Nút hiện tại
        _dfs(node.right)         # 3. Duyệt cây con Phải

    _dfs(root)
    return result


def postorder_recursive(root: Optional[TreeNode]) -> List[Any]:
    """Duyệt Hậu thứ tự đệ quy (Left -> Right -> Node)."""
    result: List[Any] = []

    def _dfs(node: Optional[TreeNode]) -> None:
        if node is None:
            return
        _dfs(node.left)          # 1. Duyệt cây con Trái
        _dfs(node.right)         # 2. Duyệt cây con Phải
        result.append(node.val)  # 3. Thăm Nút hiện tại

    _dfs(root)
    return result
```

> **Kinh nghiệm Tối ưu Python:** Lưu ý cách ta dùng danh sách `result` chung và `append` bên trong hàm đóng `_dfs(node)` thay vì nối danh sách `return [node.val] + preorder(node.left) + preorder(node.right)`. Phép cộng danh sách tạo bản sao mới ở mỗi tầng đệ quy, làm độ phức tạp thời gian xấu đi từ $\Theta(n)$ thành $\Theta(n^2)$ trên cây lệch!

#### Cài đặt Không Đệ quy bằng Ngăn xếp Tường minh (Iterative Implementations)

Python giới hạn độ sâu lời gọi đệ quy mặc định (`sys.getrecursionlimit() == 1000`). Với cây lệch sâu $10{,}000$ nút, hàm đệ quy sẽ văng lỗi `RecursionError`. Khử đệ quy bằng **ngăn xếp LIFO tường minh** (*explicit stack*) giúp chương trình chạy an toàn với mọi kích thước cây:

```python
def preorder_iterative(root: Optional[TreeNode]) -> List[Any]:
    """Pre-order lặp (NLR): đẩy con phải vào stack trước con trái để con trái được lấy ra trước."""
    if root is None:
        return []
    result: List[Any] = []
    stack: List[TreeNode] = [root]
    while stack:
        node = stack.pop()
        result.append(node.val)
        if node.right is not None:
            stack.append(node.right)
        if node.left is not None:
            stack.append(node.left)
    return result


def inorder_iterative(root: Optional[TreeNode]) -> List[Any]:
    """In-order lặp (LNR): trượt hết sống lưng trái, pop ra thăm, rồi rẽ sang nhánh phải."""
    result: List[Any] = []
    stack: List[TreeNode] = []
    curr = root
    while curr is not None or stack:
        while curr is not None:
            stack.append(curr)
            curr = curr.left
        curr = stack.pop()
        result.append(curr.val)
        curr = curr.right
    return result


def postorder_iterative(root: Optional[TreeNode]) -> List[Any]:
    """Post-order lặp 1 ngăn xếp (LRN) sử dụng con trỏ đánh dấu last_visited."""
    result: List[Any] = []
    stack: List[TreeNode] = []
    curr = root
    last_visited: Optional[TreeNode] = None
    while curr is not None or stack:
        if curr is not None:
            stack.append(curr)
            curr = curr.left
        else:
            peek = stack[-1]
            # Nếu nhánh phải tồn tại và chưa được xử lý xong thì rẽ xuống nhánh phải
            if peek.right is not None and last_visited is not peek.right:
                curr = peek.right
            else:
                result.append(peek.val)
                last_visited = stack.pop()
    return result
```

#### Bảng Vết Từng bước (`inorder_iterative`) trên Cây Ví dụ

| Bước | Thao tác trượt nhánh trái (`push`) | Trạng thái `stack` (đáy $\to$ đỉnh) | Nút `pop` & Thăm | `curr` kế tiếp (`popped.right`) | Dãy kết quả `result` tích lũy |
|:---:|:---|:---|:---:|:---:|:---|
| 1 | Push `10`, `5`, `2` (`2.left` là `None`) | `[10, 5, 2]` | `2` | `None` | `[2]` |
| 2 | `curr` là `None` (không push) | `[10, 5]` | `5` | `7` | `[2, 5]` |
| 3 | Push `7` (`7.left` là `None`) | `[10, 7]` | `7` | `None` | `[2, 5, 7]` |
| 4 | `curr` là `None` (không push) | `[10]` | `10` | `15` | `[2, 5, 7, 10]` |
| 5 | Push `15` (`15.left` là `None`) | `[15]` | `15` | `20` | `[2, 5, 7, 10, 15]` |
| 6 | Push `20`, sau đó push `18` | `[20, 18]` | `18` | `None` | `[2, 5, 7, 10, 15, 18]` |
| 7 | `curr` là `None` (không push) | `[20]` | `20` | `None` | `[2, 5, 7, 10, 15, 18, 20]` |

Ta thấy kích thước tối đa của `stack` trong suốt quá trình chạy chỉ là $3$ phần tử, luôn bị chặn chặt bởi $h + 1 = 4$.

### 4.2. Duyệt theo Chiều rộng: Level-Order với `collections.deque`

**Duyệt theo chiều rộng** (*Breadth-First Search – BFS* hay *Level-Order Traversal*) thăm các nút theo từng tầng độ sâu từ trên xuống dưới ($d = 0 \to h$), và từ trái sang phải trong mỗi tầng. Thay vì ngăn xếp LIFO, BFS sử dụng **hàng đợi FIFO** qua `collections.deque` (đảm bảo cả `append` và `popleft` đều chạy trong $O(1)$ — tuyệt đối tránh dùng `list.pop(0)` vì tốn $O(n)$ cho mỗi lần lấy phần tử đầu!).

```python
from collections import deque


def level_order_bfs(root: Optional[TreeNode]) -> List[List[Any]]:
    """Duyệt cây theo từng tầng (BFS) với thời gian O(n) và bộ nhớ O(w)."""
    if root is None:
        return []
    levels: List[List[Any]] = []
    queue: deque[TreeNode] = deque([root])

    while queue:
        level_size = len(queue)  # Chốt số lượng nút thuộc tầng hiện tại
        current_level: List[Any] = []
        for _ in range(level_size):
            node = queue.popleft()
            current_level.append(node.val)
            if node.left is not None:
                queue.append(node.left)
            if node.right is not None:
                queue.append(node.right)
        levels.append(current_level)

    return levels
```

Trên cây ví dụ, `level_order_bfs` trả về `[[10], [5, 15], [2, 7, 20], [18]]` (hoặc trải phẳng: `[10, 5, 15, 2, 7, 20, 18]`).

### 4.3. Phân tích Độ phức tạp: Bộ nhớ Ngăn xếp $O(h)$ so với Hàng đợi $O(w)$

- **Độ phức tạp thời gian (*Time Complexity*):** Cả 4 phép duyệt (Pre-order, In-order, Post-order, Level-order) đều thăm mỗi nút trong $n$ nút và đi qua mỗi cạnh trong $n - 1$ cạnh một số hằng số lần. Do đó, thời gian chạy luôn là **$\Theta(n)$** với mọi hình dạng cây.
- **Độ phức tạp không gian phụ trợ (*Auxiliary Space Complexity*, không tính mảng kết quả đầu ra):**
  - **DFS (Đệ quy hoặc Stack tường minh):** Chỉ lưu trữ các nút dọc theo đường đi từ gốc tới nút đang xét, tốn **$O(h)$ bộ nhớ**, với $h$ là chiều cao cây.
  - **BFS (Hàng đợi `deque`):** Tại một thời điểm có thể chứa toàn bộ các nút của tầng rộng nhất, tốn **$O(w)$ bộ nhớ**, với $w$ là **bề rộng cực đại** (*maximum width*) của cây.

| Hình thái Cây | Chiều cao $h$ | Bề rộng cực đại $w$ | Bộ nhớ phụ DFS $O(h)$ | Bộ nhớ phụ BFS $O(w)$ | Lựa chọn tối ưu bộ nhớ |
|:---|:---:|:---:|:---:|:---:|:---:|
| **Cây Hoàn hảo / Cân bằng** | $\Theta(\log n)$ | $\lceil n / 2 \rceil = \Theta(n)$ | **$O(\log n)$** | $O(n)$ | **DFS** (nhỏ hơn theo hàm mũ!) |
| **Cây Suy biến / Lệch đơn nhánh** | $n - 1 = \Theta(n)$ | $1 = \Theta(1)$ | $O(n)$ | **$O(1)$** | **BFS** (hàng đợi chỉ chứa 1 nút!) |

---

## 5. Cây Tìm kiếm Nhị phân – Binary Search Trees (BST)

### 5.1. Bất biến Thứ tự Toàn cục của BST và Bẫy Kiểm tra Cục bộ

**Cây tìm kiếm nhị phân** (*Binary Search Tree – BST*) là cây nhị phân mà mỗi nút $u$ lưu một khóa có thể so sánh `u.key` (kèm dữ liệu vệ tinh `u.value` tùy chọn) thỏa mãn **Bất biến Thứ tự Toàn cục BST**:

> **Tính chất BST (*BST Ordering Invariant*):** Với *mọi* nút $u$ trên cây:
> 1. **Mọi** nút $x$ nằm trong **cây con bên trái** của $u$ đều có $x.\text{key} < u.\text{key}$.
> 2. **Mọi** nút $y$ nằm trong **cây con bên phải** của $u$ đều có $y.\text{key} > u.\text{key}$.

*(Quy ước về khóa trùng: Trong các cấu trúc từ điển chuẩn, các khóa là phân biệt; nếu chèn lại khóa đã có, ta cập nhật `u.value` hoặc tăng biến đếm tần suất `u.count`).*

**Hệ quả quan trọng:** Nhờ bất biến trên, phép duyệt **In-order ($L \to N \to R$)** trên một cây BST bất kỳ luôn liệt kê các khóa theo **thứ tự tăng dần nghiêm ngặt** trong thời gian $\Theta(n)$!

#### Bẫy Kinh điển khi Kiểm tra BST: Chỉ kiểm tra Con trực tiếp!

Một lỗi sai rất phổ biến của người mới học là chỉ kiểm tra điều kiện cục bộ `u.left.key < u.key < u.right.key` tại từng nút. Hãy xem phản ví dụ sau:

```text
          [ 20 ]
         /      \
      [ 10 ]   [ 30 ]
         \
        [ 25 ]    <-- Xét cục bộ tại nút 10 thì 25 > 10 (có vẻ hợp lệ!),
                      NHƯNG 25 nằm ở cây con TRÁI của gốc 20 (25 > 20 -> VI PHẠM BST!)
```

Để kiểm tra tính hợp lệ của BST chính xác trong thời gian $\Theta(n)$ và bộ nhớ $O(h)$, ta phải truyền khoảng giá trị cho phép `(low, high)` xuống từng lời gọi đệ quy:

```python
import math
from typing import Any, Optional


class BSTNode:
    """Nút của Cây Tìm kiếm Nhị phân lưu cặp (key, value)."""

    def __init__(self, key: Any, value: Any = None) -> None:
        self.key = key
        self.value = key if value is None else value
        self.left: Optional["BSTNode"] = None
        self.right: Optional["BSTNode"] = None


def is_valid_bst(root: Optional[BSTNode]) -> bool:
    """Kiểm tra bất biến thứ tự toàn cục của BST trong thời gian O(n), bộ nhớ O(h)."""

    def _validate(node: Optional[BSTNode], low: float, high: float) -> bool:
        if node is None:
            return True
        if not (low < node.key < high):
            return False
        return _validate(node.left, low, node.key) and _validate(
            node.right, node.key, high
        )

    return _validate(root, -math.inf, math.inf)
```

### 5.2. Các Thao tác Cốt lõi trên BST: Tìm kiếm, Chèn, Cực trị, Kế cận và Xóa

#### Tìm kiếm, Chèn, Min/Max và Phần tử Kế cận (In-order Successor)

- **Tìm kiếm (`search`):** So sánh `key` với `curr.key`. Nếu bằng thì trả về `curr`; nếu `key < curr.key` thì loại bỏ toàn bộ nhánh phải và rẽ trái; ngược lại rẽ phải. Bản lặp (*iterative*) chỉ tốn $O(1)$ bộ nhớ phụ so với $O(h)$ của bản đệ quy.
- **Chèn (`insert`):** Đi theo đúng đường tìm kiếm cho tới khi gặp liên kết `None`, sau đó gắn nút lá mới `BSTNode(key, value)` vào vị trí đó.
- **Tìm Min & Max (`find_min`, `find_max`):** Khóa nhỏ nhất luôn nằm ở nút ngoài cùng bên trái (trượt `.left` tới khi gặp `None`); khóa lớn nhất luôn nằm ở nút ngoài cùng bên phải (trượt `.right` tới khi gặp `None`).
- **Phần tử kế cận Trung thứ tự (`inorder_successor`):** Nút mang khóa nhỏ nhất nhưng lớn hơn nghiêm ngặt `u.key`. Có 2 trường hợp:
  - **Trường hợp A (`u.right` khác `None`):** Phần tử kế cận chính là `find_min(u.right)` (bước sang phải 1 bước rồi trượt kịch về bên trái).
  - **Trường hợp B (`u.right` là `None`):** Đi từ `root` xuống `u`, ghi nhận **tổ tiên thấp nhất** mà tại đó ta đã rẽ sang **nhánh trái** (`key < curr.key`). Tổ tiên đó chính là khóa đầu tiên lớn hơn `u.key`!

#### Phép Xóa Nút trên BST (`delete`): Phân tích Đủ 3 Trường hợp Cấu trúc

Xóa một nút `u` là thao tác tinh tế nhất trên BST vì khi gỡ bỏ một nút nằm giữa cây, ta phải nối lại các cây con sao cho bất biến BST không bị phá vỡ:

```text
TRƯỜNG HỢP 1: Xóa Nút Lá (20)          TRƯỜNG HỢP 2: Xóa Nút có 1 Con (30)
Trước khi xóa:     Sau khi xóa:        Trước khi xóa:        Sau khi xóa:
     [50]               [50]                [50]                  [50]
     /  \               /  \                /  \                  /  \
  [30]  [70]         [30]  [70]          [30]  [70]            [40]  [70]
  /  \                  \                   \                  /  \
[20] [40]               [40]               [40]             [35]  [45]
                                           /  \
                                        [35]  [45]

TRƯỜNG HỢP 3: Xóa Nút có đủ 2 Con (50) -> Thế mạng bằng In-order Successor (60)
Trước khi xóa:                         Sau khi chép 60 lên gốc & xóa đệ quy nút 60 ở dưới:
          [ 50 ]  <-- Cần xóa                    [ 60 ]
         /      \                               /      \
      [ 30 ]   [ 70 ]                        [ 30 ]   [ 70 ]
              /      \                               /      \
           [ 60 ]   [ 80 ]                        [ 65 ]   [ 80 ]
              \
             [ 65 ]   (60 là min của nhánh phải nên 60 CHẮC CHẮN không có con trái!)
```

Vì sao **Trường hợp 3** luôn dừng gọn gàng? Bởi `succ = find_min(u.right)` là nút trái nhất của nhánh phải, nên `succ.left` **chắc chắn bằng `None`**. Khi sao chép `(succ.key, succ.value)` đè lên nút `u`, mọi khóa bên trái `u` đều $< \text{succ.key}$ và mọi khóa còn lại bên phải `u` đều $> \text{succ.key}$. Bài toán xóa nút `succ` dư thừa trong `u.right` lập tức suy biến về Trường hợp 1 hoặc Trường hợp 2!

### 5.3. Cài đặt Hoàn chỉnh Lớp `BinarySearchTree` từ Đầu (From Scratch)

```python
class BinarySearchTree:
    """Cài đặt hoàn chỉnh từ đầu Cây Tìm kiếm Nhị phân (BST)."""

    def __init__(self) -> None:
        self.root: Optional[BSTNode] = None

    def search_recursive(self, key: Any) -> Optional[BSTNode]:
        """Tìm kiếm đệ quy trên BST trong thời gian O(h), bộ nhớ stack O(h)."""

        def _search(node: Optional[BSTNode], k: Any) -> Optional[BSTNode]:
            if node is None or node.key == k:
                return node
            if k < node.key:
                return _search(node.left, k)
            return _search(node.right, k)

        return _search(self.root, key)

    def search_iterative(self, key: Any) -> Optional[BSTNode]:
        """Tìm kiếm lặp trên BST trong thời gian O(h) và bộ nhớ phụ O(1)."""
        curr = self.root
        while curr is not None:
            if key == curr.key:
                return curr
            curr = curr.left if key < curr.key else curr.right
        return None

    def insert(self, key: Any, value: Any = None) -> None:
        """Chèn mới hoặc cập nhật cặp (key, value) trong thời gian O(h)."""

        def _insert(node: Optional[BSTNode], k: Any, v: Any) -> BSTNode:
            if node is None:
                return BSTNode(k, v)
            if k < node.key:
                node.left = _insert(node.left, k, v)
            elif k > node.key:
                node.right = _insert(node.right, k, v)
            else:
                node.value = k if v is None else v
            return node

        self.root = _insert(self.root, key, value)

    def find_min(self, node: Optional[BSTNode] = None) -> Optional[BSTNode]:
        """Trả về nút có khóa nhỏ nhất trong cây con (hoặc toàn bộ cây)."""
        curr = self.root if node is None else node
        if curr is None:
            return None
        while curr.left is not None:
            curr = curr.left
        return curr

    def find_max(self, node: Optional[BSTNode] = None) -> Optional[BSTNode]:
        """Trả về nút có khóa lớn nhất trong cây con (hoặc toàn bộ cây)."""
        curr = self.root if node is None else node
        if curr is None:
            return None
        while curr.right is not None:
            curr = curr.right
        return curr

    def inorder_successor(self, key: Any) -> Optional[BSTNode]:
        """Tìm nút có khóa nhỏ nhất lớn hơn nghiêm ngặt `key` trong thời gian O(h)."""
        successor: Optional[BSTNode] = None
        curr = self.root
        found = False
        while curr is not None:
            if key < curr.key:
                successor = curr  # Ghi nhận tổ tiên gần nhất nơi ta rẽ trái
                curr = curr.left
            elif key > curr.key:
                curr = curr.right
            else:
                found = True
                if curr.right is not None:
                    return self.find_min(curr.right)
                break
        return successor if found else None

    def delete(self, key: Any) -> None:
        """Xóa nút mang khóa `key` khỏi BST (xử lý đủ 3 trường hợp) trong O(h)."""

        def _delete(node: Optional[BSTNode], k: Any) -> Optional[BSTNode]:
            if node is None:
                return None
            if k < node.key:
                node.left = _delete(node.left, k)
            elif k > node.key:
                node.right = _delete(node.right, k)
            else:
                # Trường hợp 1 (nút lá) & Trường hợp 2 (chỉ có 1 con)
                if node.left is None:
                    return node.right
                if node.right is None:
                    return node.left
                # Trường hợp 3 (có đủ 2 con): thế mạng bằng In-order Successor
                succ = self.find_min(node.right)
                assert succ is not None
                node.key, node.value = succ.key, succ.value
                node.right = _delete(node.right, succ.key)
            return node

        self.root = _delete(self.root, key)
```

### 5.4. Phân tích Độ phức tạp và Hiện tượng Suy biến khi Dữ liệu Đã Sắp xếp

Mọi thao tác đơn khóa trên BST (`search`, `insert`, `find_min`, `find_max`, `inorder_successor`, `delete`) đều đi dọc theo một nhánh từ gốc xuống lá nên có độ phức tạp thời gian **$O(h)$**:

- **Trường hợp Trung bình (*Average Case – Hoán vị chèn ngẫu nhiên*):** Nếu $n$ khóa được chèn theo thứ tự ngẫu nhiên đồng đều, kỳ vọng toán học của chiều cao cây là $\mathbb{E}[h] = \Theta(\log n)$ (xấp xỉ $2.99 \log_2 n$, tương tự bài toán chọn chốt ngẫu nhiên trong Quicksort), giúp các thao tác đạt **$O(\log n)$ trung bình**.
- **Trường hợp Xấu nhất (*Worst Case – Dữ liệu vào đã có thứ tự*):** Trớ trêu thay, khi đưa dữ liệu *sạch, đã sắp xếp tăng dần* (như mã giao dịch theo thời gian hoặc chuỗi timestamp `[10, 20, 30, 40, 50]`) vào BST thường, cây lập tức suy biến thành một **chuỗi lệch phải** có chiều cao $h = n - 1$:

```text
Chèn [50, 20, 70, 10, 30] -> Cân bằng (h = 2)         Chèn [10, 20, 30, 40, 50] -> Suy biến (h = 4)
              [50]                                      [10]
             /    \                                        \
          [20]    [70]                                     [20]
          /  \                                                \
       [10]  [30]                                             [30] -> [40] -> [50]  (Tìm kiếm tốn O(n)!)
```

Trong các hệ thống tài chính và cơ sở dữ liệu thực tế — nơi dữ liệu theo chuỗi thời gian tăng dần xuất hiện hằng ngày — sự suy biến xuống $\Theta(n)$ là không thể chấp nhận. Chúng ta cần một cấu trúc cây biết **tự động cân bằng lại chiều cao** sau mỗi lần cập nhật.

---

## 6. Cây Tự cân bằng AVL (Self-Balancing AVL Trees)

### 6.1. Hệ số Cân bằng (Balance Factor) và Chứng minh Chiều cao $O(\log n)$ qua Dãy Fibonacci

Được phát minh năm 1962 bởi hai nhà toán học Liên Xô Georgy **A**delson-**V**elsky và Evgenii **L**andis, **Cây AVL** là cấu trúc cây tìm kiếm nhị phân tự cân bằng đầu tiên trong lịch sử khoa học máy tính.

> **Bất biến Cân bằng AVL (*AVL Balance Invariant*):** Cây AVL là một cây BST trong đó tại **mọi** nút $u$, **Hệ số cân bằng** (*Balance Factor*) $BF(u)$ — được định nghĩa bằng hiệu chiều cao giữa cây con trái và cây con phải — chỉ được phép nhận giá trị trong tập $\{-1, 0, +1\}$:
> $$BF(u) = \text{height}(u.\text{left}) - \text{height}(u.\text{right}) \in \{-1, 0, +1\}$$
> *(Nhắc lại quy ước: $\text{height}(\text{None}) = -1$ và $\text{height}(\text{leaf}) = 0$).*
> - $BF(u) = +1$: nút $u$ lệch trái 1 mức.
> - $BF(u) = 0$: hai nhánh của $u$ cao bằng nhau tuyệt đối.
> - $BF(u) = -1$: nút $u$ lệch phải 1 mức.
> - $|BF(u)| \ge 2$: **mất cân bằng** — bắt buộc khôi phục ngay lập tức bằng các **phép quay cây** (*tree rotations*).

#### Vì sao $|BF(u)| \le 1$ đảm bảo chặt chẽ $h = O(\log n)$? (Cận dưới Fibonacci)

Thay vì hỏi trực tiếp *"Cây AVL có $n$ nút cao tối đa bao nhiêu?"*, ta đặt câu hỏi đối ngẫu: *"Cần **tối thiểu** bao nhiêu nút $N(h)$ để dựng được một cây AVL hợp lệ có chiều cao $h$?"*

- Với $h = 0$: chỉ cần 1 nút gốc duy nhất, nên $N(0) = 1$.
- Với $h = 1$: cần tối thiểu 1 nút gốc và 1 nút con, nên $N(1) = 2$.
- Với mọi $h \ge 2$: để cây đạt chiều cao $h$, một nhánh con bắt buộc phải có chiều cao $h - 1$. Để tổng số nút là *ít nhất* mà vẫn giữ $|BF(\text{root})| \le 1$, nhánh con còn lại được phép thấp hơn tối đa 1 đơn vị, tức có chiều cao $h - 2$. Suy ra hệ thức truy hồi:
  $$N(h) = 1 + N(h - 1) + N(h - 2)$$

Đối chiếu với **dãy số Fibonacci** ($F_1 = 1, F_2 = 1, F_3 = 2, F_4 = 3, F_5 = 5, F_6 = 8, \dots$):
- Ta thấy $N(0) = 1 = F_3 - 1$, $N(1) = 2 = F_4 - 1$, $N(2) = 4 = F_5 - 1$, $N(3) = 7 = F_6 - 1$.
- Bằng quy nạp toán học, $N(h) = F_{h+3} - 1$. Áp dụng công thức tiệm cận Binet $F_k > \frac{\varphi^k}{\sqrt{5}} - 1$ với tỷ lệ vàng $\varphi = \frac{1 + \sqrt{5}}{2} \approx 1.61803$:
  $$n \ge N(h) = F_{h+3} - 1 \implies \varphi^{h+3} \lesssim \sqrt{5}(n + 2) \implies h < 1.4404 \log_2(n + 2) - 0.328$$

*(Đánh giá sơ cấp nhanh không cần Binet: từ $N(h) = 1 + N(h-1) + N(h-2) > 2 N(h-2)$, số nút tối thiểu tăng gấp đôi sau mỗi 2 tầng: $n \ge N(h) > 2^{\lfloor h/2 \rfloor} \implies h < 2 \log_2 n + 2 = O(\log n)$!)*

Như vậy, ngay cả khi chèn $n = 1{,}000{,}000$ khóa theo thứ tự tăng dần nghiêm ngặt, chiều cao của cây AVL **không bao giờ vượt quá $28$**!

### 6.2. Bốn Trường hợp Mất cân bằng và Các Phép Quay Cây $O(1)$

Giả sử sau khi chèn hoặc xóa, trên đường quay lui lên gốc ta bắt gặp nút tổ tiên thấp nhất bị mất cân bằng là $z$ với $|BF(z)| = 2$. Gọi $y$ là nút con cao hơn của $z$, và $x$ là nhánh con nặng hơn gây ra độ lệch. Điểm kỳ diệu của phép quay cây là **chỉ thay đổi $2$ đến $3$ con trỏ trong thời gian $O(1)$ nhưng bảo toàn tuyệt đối thứ tự In-order của BST** ($T_1 < x < T_2 < y < T_3 < z < T_4$)!

#### Trường hợp 1: Lệch Trái – Trái (Left-Left / LL) $\implies$ Quay Đơn Phải (`rotate_right(z)`)
Xảy ra khi $BF(z) = +2$ và $BF(y) \ge 0$ (nặng ở nhánh ngoài cùng bên trái):

```text
      z (BF=+2)                                y (BF=0 hoặc -1)
     / \                                      / \
    y   T4     --- Quay Phải (z) --->        x   z
   / \                                      / \ / \
  x   T3                                   T1 T2 T3 T4
 / \
T1  T2         Bảo toàn In-order: T1 < x < T2 < y < T3 < z < T4
```

#### Trường hợp 2: Lệch Phải – Phải (Right-Right / RR) $\implies$ Quay Đơn Trái (`rotate_left(z)`)
Đối xứng gương với LL: xảy ra khi $BF(z) = -2$ và $BF(y) \le 0$ (nặng ở nhánh ngoài cùng bên phải):

```text
  z (BF=-2)                                    y (BF=0 hoặc +1)
 / \                                          / \
T1  y          --- Quay Trái (z) --->        z   x
   / \                                      / \ / \
  T2  x                                    T1 T2 T3 T4
     / \
    T3  T4     Bảo toàn In-order: T1 < z < T2 < y < T3 < x < T4
```

#### Trường hợp 3: Lệch Trái – Phải (Left-Right / LR) $\implies$ Quay Kép Trái – Phải
Xảy ra khi $BF(z) = +2$ nhưng $BF(y) = -1$ (nhánh nặng gấp khúc chữ chi vào nút $x$ ở bên trong). Nếu chỉ quay phải đơn tại $z$, nút $x$ chỉ bị đẩy sang bên phải mà chiều cao không hề giảm! Do đó, ta phải "duỗi thẳng" đường gấp khúc bằng cách **Quay Trái tại con $y$** (đưa về dạng LL), rồi mới **Quay Phải tại $z$**:

```text
      z (+2)                         z (+2)                          x (0)
     / \                            / \                            /   \
    y (-1) T4  -- QuayTrái(y) -->  x   T4  -- QuayPhải(z) -->     y     z
   / \                            / \                            / \   / \
  T1  x                          y   T3                         T1 T2 T3 T4
     / \                        / \
    T2  T3                     T1  T2      In-order: T1 < y < T2 < x < T3 < z < T4
```

#### Trường hợp 4: Lệch Phải – Trái (Right-Left / RL) $\implies$ Quay Kép Phải – Trái
Đối xứng gương với LR: xảy ra khi $BF(z) = -2$ nhưng $BF(y) = +1$ (nhánh nặng gấp khúc vào $x$). Trước hết **Quay Phải tại con $y$** (đưa về dạng RR), sau đó **Quay Trái tại $z$**:

```text
  z (-2)                         z (-2)                              x (0)
 / \                            / \                                /   \
T1  y (+1)   -- QuayPhải(y) -> T1  x       -- QuayTrái(z) -->     z     y
   / \                            / \                            / \   / \
  x   T4                         T2  y                          T1 T2 T3 T4
 / \                                / \
T2  T3                             T3  T4  In-order: T1 < z < T2 < x < T3 < y < T4
```

### 6.3. Cài đặt Hoàn chỉnh Lớp `AVLTree` (Kèm Truy vấn Khoảng `range_search`)

Để tính $BF(u)$ trong thời gian $O(1)$ thay vì phải đệ quy đo lại chiều cao tốn $O(n)$, mỗi `AVLNode` lưu trữ trực tiếp thuộc tính `height` và cập nhật lại từ dưới lên ngay sau mỗi thao tác nối/quay con trỏ.

Đồng thời, ta cài đặt phương thức **`range_search(low, high)`** sử dụng kỹ thuật **Cắt tỉa Nhánh BST (*Subtree Pruning*)**:
- Chỉ đệ quy xuống `node.left` khi `node.key > low` (nếu `node.key <= low` thì toàn bộ nhánh trái đều $< \text{low}$, cắt bỏ ngay!).
- Ghi nhận `(node.key, node.value)` nếu `low <= node.key <= high`.
- Chỉ đệ quy xuống `node.right` khi `node.key < high` (ngược lại cắt bỏ toàn bộ nhánh phải!).

Nhờ cắt tỉa hai biên, thuật toán chỉ đi dọc tối đa hai đường biên dài $O(\log n)$ cộng với $k$ nút nằm trong đoạn `[low, high]`, đạt độ phức tạp **$O(\log n + k)$ trong trường hợp xấu nhất**!

```python
from typing import Any, List, Optional, Tuple


class AVLNode:
    """Nút của Cây tự cân bằng AVL có lưu trữ chiều cao theo số cạnh."""

    def __init__(self, key: Any, value: Any = None) -> None:
        self.key = key
        self.value = key if value is None else value
        self.left: Optional["AVLNode"] = None
        self.right: Optional["AVLNode"] = None
        self.height: int = 0  # Nút lá có height = 0; None có height = -1


class AVLTree:
    """Cài đặt hoàn chỉnh Cây AVL hỗ trợ insert, delete, search và range_search."""

    def __init__(self) -> None:
        self.root: Optional[AVLNode] = None

    @staticmethod
    def _height(node: Optional[AVLNode]) -> int:
        return -1 if node is None else node.height

    def _update_height(self, node: AVLNode) -> None:
        node.height = 1 + max(self._height(node.left), self._height(node.right))

    def _balance_factor(self, node: Optional[AVLNode]) -> int:
        if node is None:
            return 0
        return self._height(node.left) - self._height(node.right)

    def _rotate_right(self, z: AVLNode) -> AVLNode:
        y = z.left
        assert y is not None
        t3 = y.right
        y.right = z
        z.left = t3
        # Quan trọng: phải cập nhật chiều cao nút thấp hơn (z) TRƯỚC nút gốc mới (y)!
        self._update_height(z)
        self._update_height(y)
        return y

    def _rotate_left(self, z: AVLNode) -> AVLNode:
        y = z.right
        assert y is not None
        t2 = y.left
        y.left = z
        z.right = t2
        # Quan trọng: phải cập nhật chiều cao nút thấp hơn (z) TRƯỚC nút gốc mới (y)!
        self._update_height(z)
        self._update_height(y)
        return y

    def _rebalance(self, node: AVLNode) -> AVLNode:
        self._update_height(node)
        bf = self._balance_factor(node)

        # Lệch trái (BF == +2)
        if bf > 1:
            if self._balance_factor(node.left) < 0:  # Trường hợp 3: Left-Right (LR)
                assert node.left is not None
                node.left = self._rotate_left(node.left)
            return self._rotate_right(node)          # Trường hợp 1: Left-Left (LL)

        # Lệch phải (BF == -2)
        if bf < -1:
            if self._balance_factor(node.right) > 0:  # Trường hợp 4: Right-Left (RL)
                assert node.right is not None
                node.right = self._rotate_right(node.right)
            return self._rotate_left(node)           # Trường hợp 2: Right-Right (RR)

        return node

    def search(self, key: Any) -> Optional[AVLNode]:
        """Tra cứu khóa `key` trong thời gian xấu nhất O(log n), bộ nhớ O(1)."""
        curr = self.root
        while curr is not None:
            if key == curr.key:
                return curr
            curr = curr.left if key < curr.key else curr.right
        return None

    def find_min(self, node: Optional[AVLNode] = None) -> Optional[AVLNode]:
        """Tìm nút mang khóa nhỏ nhất trong thời gian xấu nhất O(log n)."""
        curr = self.root if node is None else node
        if curr is None:
            return None
        while curr.left is not None:
            curr = curr.left
        return curr

    def find_max(self, node: Optional[AVLNode] = None) -> Optional[AVLNode]:
        """Tìm nút mang khóa lớn nhất trong thời gian xấu nhất O(log n)."""
        curr = self.root if node is None else node
        if curr is None:
            return None
        while curr.right is not None:
            curr = curr.right
        return curr

    def insert(self, key: Any, value: Any = None) -> None:
        """Chèn hoặc cập nhật (key, value) và tự cân bằng trong thời gian O(log n)."""

        def _insert(node: Optional[AVLNode], k: Any, v: Any) -> AVLNode:
            if node is None:
                return AVLNode(k, v)
            if k < node.key:
                node.left = _insert(node.left, k, v)
            elif k > node.key:
                node.right = _insert(node.right, k, v)
            else:
                node.value = k if v is None else v
                return node
            return self._rebalance(node)

        self.root = _insert(self.root, key, value)

    def delete(self, key: Any) -> None:
        """Xóa khóa `key` và tái cân bằng dọc đường quay lui trong thời gian O(log n)."""

        def _delete(node: Optional[AVLNode], k: Any) -> Optional[AVLNode]:
            if node is None:
                return None
            if k < node.key:
                node.left = _delete(node.left, k)
            elif k > node.key:
                node.right = _delete(node.right, k)
            else:
                if node.left is None:
                    return node.right
                if node.right is None:
                    return node.left
                succ = self.find_min(node.right)
                assert succ is not None
                node.key, node.value = succ.key, succ.value
                node.right = _delete(node.right, succ.key)
            return self._rebalance(node)

        self.root = _delete(self.root, key)

    def range_search(self, low: Any, high: Any) -> List[Tuple[Any, Any]]:
        """Trả về danh sách có thứ tự mọi cặp (key, value) thuộc [low, high] trong O(log n + k)."""
        results: List[Tuple[Any, Any]] = []

        def _query(node: Optional[AVLNode]) -> None:
            if node is None:
                return
            if node.key > low:
                _query(node.left)
            if low <= node.key <= high:
                results.append((node.key, node.value))
            if node.key < high:
                _query(node.right)

        _query(self.root)
        return results
```

> **Điểm tinh tế giữa Phép Chèn và Phép Xóa trên Cây AVL:**  
> - Khi **`insert`**, ngay sau khi thực hiện phép quay tại tổ tiên mất cân bằng đầu tiên $z$, chiều cao của cây con gốc mới trở về đúng bằng chiều cao trước khi chèn. Do đó, mỗi lần chèn **chỉ cần tối đa 1 phép quay** (đơn hoặc kép) trên toàn cây!  
> - Khi **`delete`**, phép quay tại $z$ có thể làm chiều cao cây con giảm đi $1$, kéo theo sự mất cân bằng lan truyền tiếp lên các tổ tiên phía trên. Vì thế, một phép xóa có thể kích hoạt tới **$O(\log n)$ phép quay** dọc đường lên gốc — nhưng tổng thời gian vẫn bị chặn chặt bởi $O(\log n)$! Cũng lưu ý khi xóa, `BF(z.left)` có thể bằng `0` khi `BF(z) == +2`; điều kiện `< 0` trong `_rebalance` đã xử lý chuẩn xác trường hợp `BF == 0` bằng một phép quay phải đơn (LL).

### 6.4. Bảng So sánh Toàn diện các Cấu trúc Dữ liệu

| Thao tác / Tiêu chí | Mảng chưa sắp xếp (`list`) | Mảng đã sắp xếp | Danh sách liên kết đơn | Cây BST thường (TB / **Xấu nhất**) | **Cây AVL (Xấu nhất)** |
|:---|:---:|:---:|:---:|:---:|:---:|
| **Tìm kiếm (`search`)** | $O(n)$ | $O(\log n)$ | $O(n)$ | $O(\log n)$ / **$O(n)$** | **$O(\log n)$** |
| **Chèn (`insert`)** | $O(1)$ khấu hao | $O(n)$ | $O(1)$ ở đầu; $O(n)$ có thứ tự | $O(\log n)$ / **$O(n)$** | **$O(\log n)$** |
| **Xóa (`delete`)** | $O(n)$ | $O(n)$ | $O(n)$ | $O(\log n)$ / **$O(n)$** | **$O(\log n)$** |
| **Tìm Min / Max** | $O(n)$ | $O(1)$ | $O(n)$ ($O(1)$ nếu đã sắp) | $O(\log n)$ / **$O(n)$** | **$O(\log n)$** |
| **Kế cận (`Successor`)** | $O(n)$ | $O(\log n)$ ($O(1)$ theo chỉ số) | $O(n)$ | $O(\log n)$ / **$O(n)$** | **$O(\log n)$** |
| **Truy vấn khoảng `[low, high]`** | $O(n + k \log k)$ (nếu cần sắp) | $O(\log n + k)$ | $O(n)$ | $O(\log n + k)$ / **$O(n)$** | **$O(\log n + k)$** |
| **Chi phí bộ nhớ phụ / phần tử** | Thấp (vùng đệm dư) | Thấp | 1 con trỏ | 2 con trỏ | 2 con trỏ + số nguyên `height` |

---

## 7. Ứng dụng Thực tiễn trong Tài chính & Thương mại Điện tử: Sổ lệnh Giới hạn (Limit Order Book) & Chỉ mục Khoảng giá

### 7.1. Bối cảnh Bài toán trong Tài chính Định lượng & E-Commerce

Trên các sàn giao dịch chứng khoán điện tử (HOSE, NASDAQ) cũng như các sàn thương mại điện tử định giá động, hàng nghìn **Lệnh Giới hạn** (*Limit Orders*) được gửi vào, khớp lệnh hoặc hủy bỏ mỗi giây tại các bước giá (*price ticks*) rời rạc. Một **Sổ lệnh Giới hạn** (*Limit Order Book – LOB*) duy trì hai phía:
1. **Sổ Mua (*Bid Book*):** Tập hợp các mức giá người mua sẵn sàng trả. **Giá chào mua tốt nhất (*Best Bid*)** là mức giá mua *cao nhất* (`find_max`).
2. **Sổ Bán (*Ask Book*):** Tập hợp các mức giá người bán sẵn sàng bán. **Giá chào bán tốt nhất (*Best Ask*)** là mức giá bán *thấp nhất* (`find_min`).

Vì sao bảng băm `dict` (*Hash Table*) của Python không đủ để vận hành Sổ lệnh hay Bộ lọc Khoảng giá E-Commerce?
- Bảng băm tra cứu đúng một mức giá chính xác (`129.0`) trong $O(1)$ trung bình, **nhưng làm mất hoàn toàn thứ tự giữa các mức giá**: để tìm Best Bid/Ask, tìm mức giá tốt kế tiếp sau khi mức giá đầu sổ vừa khớp hết (`inorder_successor`), hoặc tính **độ sâu thanh khoản trong biên độ trượt giá** `[128.0, 129.2]`, bảng băm buộc phải quét toàn bộ $P$ mức giá đang mở với chi phí $O(P)$!
- Khi đánh chỉ mục $P$ mức giá bằng **Cây AVL**:
  - Thêm khối lượng lệnh mới hoặc xóa bỏ một mức giá vừa khớp cạn luôn đảm bảo **$O(\log P)$ trong trường hợp xấu nhất** (bất chấp thị trường tăng nóng khiến giá đặt lệnh tăng đơn điệu liên tục!).
  - Truy xuất Best Bid, Best Ask và Chênh lệch giá Mua–Bán (*Bid-Ask Spread*) chỉ tốn **$O(\log P)$**.
  - **Truy vấn Thanh khoản theo Dải giá** (`query_liquidity_band(low, high)`) tổng hợp tổng khối lượng cổ phiếu và tổng giá trị giải ngân trong mọi khoảng giá chỉ mất **$O(\log P + k)$** nhờ cắt tỉa nhánh AVL!

### 7.2. Cài đặt Python Hoàn chỉnh: Lớp `LimitOrderBook`

```python
class LimitOrderBook:
    """
    Sổ lệnh Giới hạn Tài chính & Chỉ mục Thanh khoản theo Khoảng giá dựa trên Cây AVL.
    Mỗi nút AVL đại diện cho một bước giá đang hoạt động: key = mức giá, value = tổng khối lượng.
    """

    def __init__(self, ticker: str) -> None:
        self.ticker = ticker
        self.bids = AVLTree()  # Cây AVL lưu các mức giá Đặt Mua (Bid)
        self.asks = AVLTree()  # Cây AVL lưu các mức giá Đặt Bán (Ask)

    def _select_side(self, side: str) -> AVLTree:
        side_norm = side.upper()
        if side_norm not in ("BUY", "SELL"):
            raise ValueError(f"Phía lệnh không hợp lệ: {side!r}. Chỉ nhận 'BUY' hoặc 'SELL'.")
        return self.bids if side_norm == "BUY" else self.asks

    def add_limit_order(self, side: str, price: float, volume: int) -> None:
        """Cộng dồn khối lượng `volume` vào bước giá `price` trong thời gian xấu nhất O(log P)."""
        if price <= 0 or volume <= 0:
            raise ValueError("Mức giá và khối lượng cổ phiếu phải lớn hơn 0.")
        book = self._select_side(side)
        node = book.search(price)
        updated_volume = volume + (node.value if node is not None else 0)
        book.insert(price, updated_volume)

    def cancel_or_fill(self, side: str, price: float, volume: int) -> int:
        """
        Giảm khối lượng tại bước giá `price` khi khớp lệnh hoặc hủy lệnh.
        Tự động xóa nút bước giá khỏi cây AVL nếu khối lượng còn lại về 0.
        """
        book = self._select_side(side)
        node = book.search(price)
        if node is None:
            return 0
        removed = min(node.value, volume)
        remaining = node.value - removed
        if remaining == 0:
            book.delete(price)
        else:
            book.insert(price, remaining)
        return removed

    def best_quote_and_spread(
        self,
    ) -> Tuple[Optional[Tuple[float, int]], Optional[Tuple[float, int]], Optional[float]]:
        """Trả về (best_bid, best_ask, bid_ask_spread) trong thời gian O(log P)."""
        max_bid = self.bids.find_max()
        min_ask = self.asks.find_min()
        best_bid = (max_bid.key, max_bid.value) if max_bid is not None else None
        best_ask = (min_ask.key, min_ask.value) if min_ask is not None else None
        spread = (
            round(best_ask[0] - best_bid[0], 4)
            if (best_bid is not None and best_ask is not None)
            else None
        )
        return best_bid, best_ask, spread

    def query_liquidity_band(
        self, side: str, low_price: float, high_price: float
    ) -> Tuple[int, float, List[Tuple[float, int]]]:
        """
        Thống kê tổng khối lượng và tổng giá trị vốn trong dải giá [low_price, high_price]
        trong thời gian O(log P + k) thông qua truy vấn khoảng có cắt tỉa nhánh trên AVL.
        """
        book = self._select_side(side)
        levels = book.range_search(low_price, high_price)
        total_shares = sum(vol for _, vol in levels)
        total_notional = sum(px * vol for px, vol in levels)
        return total_shares, total_notional, levels


if __name__ == "__main__":
    lob = LimitOrderBook("FPT")

    # Đưa các lệnh Mua vào sổ (dù giá tăng dần liên tục, cây AVL vẫn tự cân bằng hoàn hảo!)
    for px, vol in [(127.5, 1500), (128.0, 800), (128.5, 500), (129.0, 1200), (129.2, 400)]:
        lob.add_limit_order("BUY", px, vol)

    # Đưa các lệnh Bán vào sổ
    for px, vol in [(129.5, 600), (129.8, 900), (130.0, 2000), (130.5, 1100)]:
        lob.add_limit_order("SELL", px, vol)

    # Nhà đầu tư đặt mua thêm 300 cp ở giá 129.0; lệnh thị trường quét sạch mức bán 129.5
    lob.add_limit_order("BUY", 129.0, 300)
    lob.cancel_or_fill("SELL", 129.5, 600)

    best_bid, best_ask, spread = lob.best_quote_and_spread()
    shares, notional, depth = lob.query_liquidity_band("BUY", 128.0, 129.2)

    print(f"Best Bid: {best_bid} | Best Ask: {best_ask} | Spread: {spread}")
    # Kết quả: Best Bid: (129.2, 400) | Best Ask: (129.8, 900) | Spread: 0.6
    print(f"Thanh khoản Mua [128.0, 129.2]: {shares} cp, Giá trị = {notional:,.2f} nghìn VNĐ")
    # Kết quả: Thanh khoản Mua [128.0, 129.2]: 3200 cp, Giá trị = 411,830.00 nghìn VNĐ
    print(f"Chi tiết các mức giá: {depth}")
    # Kết quả: Chi tiết các mức giá: [(128.0, 800), (128.5, 500), (129.0, 1500), (129.2, 400)]
```

*Liên hệ sang Thương mại Điện tử (E-Commerce):* Chính phương thức `AVLTree.range_search(low_price, high_price)` này cũng là động cơ đứng sau tính năng **Lọc sản phẩm theo khoảng giá** (`500.000đ – 1.200.000đ`) trên các sàn thương mại điện tử, trong đó `node.value` lưu danh sách mã sản phẩm (`SKU`) ở cùng mức giá đó!

---

## 8. Checklist Tổng kết và Câu hỏi Ôn tập Phân tích (Summary Checklist & Analytical Review Questions)

### 8.1. Checklist Tự Đánh giá Mức độ Nắm vững Kiến thức

- [ ] Tôi phân biệt rõ ràng giữa **độ sâu** (*depth* — số cạnh hướng lên gốc) và **chiều cao** (*height* — số cạnh dài nhất hướng xuống lá), cũng như quy ước $\text{height}(\text{None}) = -1$.
- [ ] Tôi có thể chuyển đổi một cây tổng quát $k$-nhánh bất kỳ sang biểu diễn hai con trỏ **Con trái – Anh em phải (LCRS)**.
- [ ] Tôi phân biệt được cây nhị phân **Đầy đủ (Full)**, **Hoàn chỉnh (Complete)**, **Hoàn hảo (Perfect)** và **Suy biến (Degenerate)**, đồng thời chứng minh được cận $\lfloor \log_2 n \rfloor \le h \le n - 1$.
- [ ] Tôi cài đặt được **Pre-order**, **In-order**, **Post-order** bằng cả đệ quy lẫn vòng lặp với ngăn xếp tường minh, cùng **Level-order BFS** với `collections.deque`.
- [ ] Tôi giải thích được vì sao kiểm tra 2 con trực tiếp không đủ để kết luận BST hợp lệ và viết được hàm `is_valid_bst` truyền khoảng `(low, high)`.
- [ ] Tôi vẽ sơ đồ và cài đặt được cả **3 trường hợp xóa nút trên BST**, giải thích được vì sao nút thế mạng *In-order Successor* của nút có 2 con không bao giờ có con trái.
- [ ] Tôi thiết lập được hệ thức truy hồi Fibonacci $N(h) = 1 + N(h-1) + N(h-2)$ trên **Cây AVL** và thực hiện chính xác 4 phép quay **LL, RR, LR, RL**.

### 8.2. Câu hỏi Thảo luận và Phân tích Độ phức tạp

1. **Đánh đổi Bộ nhớ giữa Ngăn xếp DFS và Hàng đợi BFS:** Giả sử bạn cần tìm một nút thỏa mãn điều kiện cho trước trên (a) một cây nhị phân hoàn hảo có $2^{20} - 1 \approx 10^6$ nút, và (b) một cây lệch đơn nhánh có $10^5$ nút trong Python. Hãy so sánh DFS đệ quy, DFS lặp dùng `stack`, và BFS dùng `collections.deque` về mức tiêu thụ bộ nhớ đỉnh (*peak memory*) và nguy cơ văng lỗi `RecursionError`.
2. **Tính Duy nhất khi Khôi phục Cây từ Dãy Duyệt:** Cho trước *chỉ* hai dãy kết quả duyệt **Pre-order** và **Post-order** của một cây nhị phân có các khóa đôi một phân biệt. Liệu ta có luôn khôi phục được duy nhất một cây nhị phân ban đầu hay không? Nếu không, hãy chỉ ra một phản ví dụ nhỏ nhất gồm hai cây nhị phân khác nhau có cùng dãy Pre-order và Post-order, đồng thời giải thích vì sao khi biết thêm dãy **In-order** thì cây luôn được xác định duy nhất.
3. **Độ lệch Bất đối xứng khi Xóa trên BST (Định lý Hibbard):** Trong Trường hợp 3 của phép xóa BST, nếu ta *luôn luôn* chọn phần tử kế cận bên phải (*in-order successor*) để thế mạng qua hàng triệu thao tác chèn và xóa ngẫu nhiên đan xen, chiều cao trung bình của BST sẽ trôi dần từ $\Theta(\log n)$ lên $\Theta(\sqrt{n})$. Bằng trực giác cấu trúc, hãy giải thích vì sao việc chỉ rút nút thế mạng từ nhánh phải gây ra sự mất cân đối trái–phải, và đề xuất một chiến lược đơn giản để khắc phục.
4. **Số lượng Phép quay khi Chèn so với khi Xóa trên Cây AVL:** Hãy chứng minh vì sao thao tác `insert` một khóa mới vào cây AVL chỉ kích hoạt **tối đa 1 phép quay** (đơn hoặc kép), trong khi thao tác `delete` một khóa có thể kích hoạt tới $\Theta(\log n)$ phép quay lan truyền liên tiếp lên tận nút gốc. Hãy tự dựng một cây AVL nhỏ (khoảng 7–12 nút) mà việc xóa 1 nút lá buộc cây phải quay 2 lần.
5. **Chứng minh Độ phức tạp Cắt tỉa Nhánh trong `range_search`:** Chứng minh rằng hàm `AVLTree.range_search(low, high)` chỉ thăm tối đa $O(\log n + k)$ nút trong trường hợp xấu nhất, với $k$ là số khóa nằm trong đoạn `[low, high]`. *Gợi ý:* Phân loại mọi nút được hàm `_query` ghé thăm thành 3 nhóm: (i) nút nằm trên đường biên tìm kiếm của `low`, (ii) nút nằm trên đường biên tìm kiếm của `high`, và (iii) nút nằm lọt hoàn toàn bên trong hai đường biên.
6. **Cây AVL so với Bảng băm (`dict`) trong Hệ thống Giao dịch Tài chính:** Một thành viên trong nhóm đề xuất thay hai cây AVL trong lớp `LimitOrderBook` bằng kiểu `dict` có sẵn của Python (`price -> volume`) vì `dict` có thời gian tra cứu và chèn trung bình $O(1)$ nhanh hơn $O(\log P)$ của AVL. Hãy phân tích các kịch bản thực tế mà phương án dùng `dict` thất bại nặng nề (xét góc độ va chạm băm xấu nhất, cập nhật giá Best Bid/Ask ngay sau khi mức giá đầu sổ bị khớp hết, và truy vấn thanh khoản theo biên độ trượt giá).

---

> © 2026 TS. Vũ Đức Minh – Khoa Khoa học Dữ liệu & Trí tuệ Nhân tạo, Trường Đại học Kinh tế Quốc dân (NEU).
