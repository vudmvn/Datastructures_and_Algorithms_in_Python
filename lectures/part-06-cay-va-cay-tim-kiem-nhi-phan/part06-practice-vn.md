# 📝 Hệ thống Bài tập Thực hành: Cây, Cây Tìm kiếm Nhị phân & Cây Tự cân bằng AVL (Trees, BST & AVL Practice Set)

**Cập nhật lần cuối:** 19 tháng 12 năm 2026

> **Học phần:** Cấu trúc Dữ liệu và Giải thuật với Python (DSAI1002)  
> **Giảng viên:** TS. Vũ Đức Minh (`minhvd@neu.edu.vn`)  
> **Đơn vị:** Khoa Khoa học Dữ liệu & Trí tuệ Nhân tạo – Trường Đại học Kinh tế Quốc dân (NEU)  
> **Chủ đề:** Cây nhị phân, Cây Tìm kiếm Nhị phân (BST) & Cây Tự cân bằng AVL  
> **Tài liệu tham khảo:** Narasimha Karumanchi (2020), *Data Structures and Algorithmic Thinking with Python*, Chapter 6; Michael T. Goodrich, Roberto Tamassia, & Michael H. Goldwasser (2013), *Data Structures and Algorithms in Python*, Chapters 8 & 11.  
> **Cấu trúc bộ tài liệu:**
> - **Phần 1:** Câu hỏi Trắc nghiệm & Lý thuyết Cốt lõi (12 câu Quiz trắc nghiệm `Quiz 01`–`Quiz 12` có đáp án và giải thích chi tiết)
> - **Phần 2:** Bài tập Tự luận, Truy vết Cấu trúc & Chứng minh Toán học (5 bài toán chuyên sâu `T1`–`T5`)
> - **Phần 3:** Cài đặt Thao tác Cốt lõi – Duyệt Cây Nhị phân, BST & Cây Tự cân bằng AVL (3 bài toán lớn `C01`–`C03`)
> - **Phần 4:** Bài tập Lập trình Cơ bản – Easy Level (6 bài toán chuẩn LeetCode & GeeksforGeeks `01`–`06`)
> - **Phần 5:** Bài tập Lập trình Trung bình – Medium Level (6 bài toán chuẩn LeetCode & GeeksforGeeks `07`–`12`)

---

## 📌 Bảng Tổng hợp Bài tập Luyện Code (LeetCode & GeeksforGeeks)

### Nhóm I: Cài đặt Cấu trúc Dữ liệu & Thao tác Cốt lõi (Core ADT Operations)

| STT | Tên bài toán | Cấu trúc | Thao tác trọng tâm | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| C01 | **Binary Tree Traversals Suite** (Bộ giải thuật duyệt cây nhị phân) | Binary Tree | Đệ quy & Khử đệ quy `Pre-order`, `In-order`, `Post-order` + `Level-order` BFS | [#144](https://leetcode.com/problems/binary-tree-preorder-traversal/) \| [#94](https://leetcode.com/problems/binary-tree-inorder-traversal/) \| [#145](https://leetcode.com/problems/binary-tree-postorder-traversal/) \| [#102](https://leetcode.com/problems/binary-tree-level-order-traversal/) | [GfG Preorder](https://www.geeksforgeeks.org/problems/preorder-traversal/1) \| [GfG Inorder](https://www.geeksforgeeks.org/problems/inorder-traversal/1) \| [GfG Postorder](https://www.geeksforgeeks.org/problems/postorder-traversal/1) \| [GfG Level Order](https://www.geeksforgeeks.org/problems/level-order-traversal/1) |
| C02 | **Binary Search Tree Core Operations** (Thao tác cốt lõi trên cây BST) | BST | `searchBST`, `insertIntoBST`, `deleteNode` (đủ 3 trường hợp xóa) | [#700](https://leetcode.com/problems/search-in-a-binary-search-tree/) \| [#701](https://leetcode.com/problems/insert-into-a-binary-search-tree/) \| [#450](https://leetcode.com/problems/delete-node-in-a-bst/) | [GfG Search](https://www.geeksforgeeks.org/problems/search-a-node-in-bst/1) \| [GfG Insert](https://www.geeksforgeeks.org/problems/insert-a-node-in-a-bst/1) \| [GfG Delete](https://www.geeksforgeeks.org/problems/delete-a-node-from-bst/1) |
| C03 | **Self-Balancing AVL Tree Core** (Cài đặt cây tự cân bằng AVL) | AVL Tree | `insert`, `delete`, 4 phép quay `LL`/`RR`/`LR`/`RL`, truy vấn khoảng `range_query` | — | [GfG AVL Insert](https://www.geeksforgeeks.org/problems/avl-tree-insertion/1) \| [GfG AVL Delete](https://www.geeksforgeeks.org/problems/avl-tree-deletion/1) \| [GfG BST Range](https://www.geeksforgeeks.org/problems/print-bst-elements-in-given-range/1) |

### Nhóm II: Bài tập Lập trình Thuật toán – Mức độ Cơ bản (Easy Level)

| STT | Tên bài toán | Cấp độ | Kỹ thuật trọng tâm | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| 01 | **Maximum Depth of Binary Tree** (Độ sâu tối đa của cây nhị phân) | 🟢 Easy | Đệ quy chia để trị dưới lên (Bottom-up DFS) / BFS theo tầng | [#104](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | [GfG Practice](https://www.geeksforgeeks.org/problems/height-of-binary-tree/1) |
| 02 | **Invert Binary Tree** (Đảo ngược phản chiếu cây nhị phân) | 🟢 Easy | Hoán đổi đệ quy hai nhánh con `left` $\leftrightarrow$ `right` | [#226](https://leetcode.com/problems/invert-binary-tree/) | [GfG Practice](https://www.geeksforgeeks.org/problems/mirror-tree/1) |
| 03 | **Symmetric Tree** (Kiểm tra cây đối xứng gương) | 🟢 Easy | Đệ quy song hành kiểm tra cặp nút đối xứng gương | [#101](https://leetcode.com/problems/symmetric-tree/) | [GfG Practice](https://www.geeksforgeeks.org/problems/symmetric-tree/1) |
| 04 | **Balanced Binary Tree** (Kiểm tra cây cân bằng chiều cao) | 🟢 Easy | Cắt tỉa dưới lên $O(n)$ với giá trị lính canh `-1` | [#110](https://leetcode.com/problems/balanced-binary-tree/) | [GfG Practice](https://www.geeksforgeeks.org/problems/check-for-balanced-tree/1) |
| 05 | **Diameter of Binary Tree** (Đường kính của cây nhị phân) | 🟢 Easy | Duyệt hậu thứ tự cập nhật cực đại `left_depth + right_depth` | [#543](https://leetcode.com/problems/diameter-of-binary-tree/) | [GfG Practice](https://www.geeksforgeeks.org/problems/diameter-of-binary-tree/1) |
| 06 | **Range Sum of BST** (Tổng các khóa trong khoảng trên BST) | 🟢 Easy | Cắt tỉa nhánh tìm kiếm theo bất biến thứ tự BST | [#938](https://leetcode.com/problems/range-sum-of-bst/) | [GfG Practice](https://www.geeksforgeeks.org/problems/range-sum-of-bst/1) |

### Nhóm III: Bài tập Lập trình Thuật toán – Mức độ Trung bình (Medium Level)

| STT | Tên bài toán | Cấp độ | Kỹ thuật trọng tâm | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| 07 | **Validate Binary Search Tree** (Kiểm tra tính hợp lệ toàn cục của BST) | 🟡 Medium | Lan truyền khoảng mở nghiêm ngặt `(low, high)` | [#98](https://leetcode.com/problems/validate-binary-search-tree/) | [GfG Practice](https://www.geeksforgeeks.org/problems/check-for-bst/1) |
| 08 | **Kth Smallest Element in a BST** (Phần tử nhỏ thứ $k$ trong BST) | 🟡 Medium | Duyệt trung thứ tự khử đệ quy dùng `stack` dừng sớm | [#230](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) | [GfG Practice](https://www.geeksforgeeks.org/problems/find-k-th-smallest-element-in-bst/1) |
| 09 | **Lowest Common Ancestor of BT & BST** (Tổ tiên chung thấp nhất) | 🟡 Medium | Điểm rẽ nhánh $O(h)$ trên BST & Đệ quy hậu thứ tự $O(n)$ trên BT | [#235](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) \| [#236](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | [GfG LCA BST](https://www.geeksforgeeks.org/problems/lowest-common-ancestor-in-a-bst/1) \| [GfG LCA BT](https://www.geeksforgeeks.org/problems/lowest-common-ancestor-in-a-binary-tree/1) |
| 10 | **Construct Binary Tree from Preorder & Inorder** (Dựng cây từ 2 dãy duyệt) | 🟡 Medium | Ánh xạ chỉ số In-order bằng Hash Map $O(n)$ | [#105](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) | [GfG Practice](https://www.geeksforgeeks.org/problems/construct-tree-1/1) |
| 11 | **Binary Tree Right Side View & Zigzag Level Order** (Góc nhìn phải & Duyệt zíc-zắc) | 🟡 Medium | BFS theo tầng chụp biên phải & Hàng đợi hai đầu `deque` | [#199](https://leetcode.com/problems/binary-tree-right-side-view/) \| [#103](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/) | [GfG Right View](https://www.geeksforgeeks.org/problems/right-view-of-binary-tree/1) \| [GfG ZigZag](https://www.geeksforgeeks.org/problems/zigzag-tree-traversal/1) |
| 12 | **Balance a Binary Search Tree** (Tái cân bằng cây tìm kiếm nhị phân) | 🟡 Medium | Trải phẳng In-order + Chia để trị chọn trung vị $O(n)$ | [#1382](https://leetcode.com/problems/balance-a-binary-search-tree/) | [GfG Practice](https://www.geeksforgeeks.org/problems/normal-bst-to-balanced-bst/1) |

---

# Phần 1: Câu hỏi Trắc nghiệm & Lý thuyết Cốt lõi (Conceptual Quizzes)

### Quiz 01. Cận chiều cao và độ sâu của Cây Nhị phân
Theo quy ước chuẩn đếm theo **số cạnh** (cây chỉ có 1 nút gốc có chiều cao $h = 0$, cây rỗng có $h = -1$), chiều cao nhỏ nhất $h_{\min}$ và chiều cao lớn nhất $h_{\max}$ của một cây nhị phân gồm $n = 100$ nút lần lượt là bao nhiêu?

- [ ] A. $h_{\min} = 7$ và $h_{\max} = 100$
- [ ] B. $h_{\min} = 6$ và $h_{\max} = 99$
- [ ] C. $h_{\min} = 5$ và $h_{\max} = 99$
- [ ] D. $h_{\min} = 6$ và $h_{\max} = 50$

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- Một cây nhị phân có chiều cao $h$ chứa tối thiểu $n_{\min} = h + 1$ nút (khi cây suy biến thành chuỗi đơn nhánh) và chứa tối đa $n_{\max} = 2^{h+1} - 1$ nút (khi cây là nhị phân hoàn hảo).
- Từ bất đẳng thức $h + 1 \le n \le 2^{h+1} - 1$, ta suy ra cận chặt của chiều cao theo $n$:
  $$\lfloor \log_2 n \rfloor \le h \le n - 1$$
- Thay $n = 100$: do $2^6 = 64 \le 100 < 128 = 2^7$ nên $h_{\min} = \lfloor \log_2 100 \rfloor = 6$ (đạt được trên cây nhị phân hoàn chỉnh), và $h_{\max} = 100 - 1 = 99$ (đạt được trên cây lệch đơn nhánh).

</details>

---

### Quiz 02. Phân loại Cây Nhị phân: Đầy đủ (Full), Hoàn chỉnh (Complete) và Hoàn hảo (Perfect)
Nhận định nào sau đây là **chính xác nhất** khi so sánh các phân lớp cấu trúc của cây nhị phân và khả năng biểu diễn bằng mảng?

- [ ] A. Mọi cây nhị phân Đầy đủ (*Full Binary Tree*) đều là cây nhị phân Hoàn chỉnh (*Complete Binary Tree*).
- [ ] B. Mọi cây nhị phân Hoàn chỉnh (*Complete Binary Tree*) đều là cây nhị phân Đầy đủ (*Full Binary Tree*).
- [ ] C. Cây nhị phân Hoàn chỉnh lấp đầy hoàn toàn mọi mức trừ có thể mức cuối cùng, và tại mức cuối các nút được dồn sát sang bên trái; nhờ đó nó ánh xạ khít vào mảng 0-indexed mà không có ô trống lãng phí bộ nhớ, với con trái ở `2*i + 1` và con phải ở `2*i + 2`.
- [ ] D. Cây nhị phân Hoàn hảo (*Perfect Binary Tree*) có thể có số nút là một số chẵn dương bất kỳ.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: C**

**Giải thích:**
- **Cây Đầy đủ (*Full / Proper*):** Mọi nút chỉ có $0$ hoặc $2$ con. Một cây đầy đủ có thể mọc lệch sâu ở nhánh phải trong khi nhánh trái là lá ngay ở mức 1, nên **không** nhất thiết hoàn chỉnh (loại A).
- **Cây Hoàn chỉnh (*Complete*):** Nếu tổng số nút $n$ là số chẵn (ví dụ $n = 2$: gốc và 1 con trái), nút gốc chỉ có đúng 1 con nên **không** phải cây đầy đủ (loại B).
- **Cây Hoàn hảo (*Perfect*):** Mọi nút trong có 2 con và mọi lá cùng độ sâu $h \implies n = 2^{h+1} - 1$ luôn là một **số lẻ** (loại D).
- Đặc tính không có "lỗ hổng" theo thứ tự từng tầng từ trái qua phải của **Cây Hoàn chỉnh** giúp lưu trữ trực tiếp trong mảng phẳng kích thước $n$ (nền tảng của cấu trúc **Binary Heap**).

</details>

---

### Quiz 03. Định lý liên hệ Số nút lá và Số nút trong trên Cây Nhị phân Đầy đủ ($L = I + 1$)
Một cây nhị phân đầy đủ (*Full / Proper Binary Tree*) khác rỗng (mọi nút trong đều có đúng 2 nút con) có $I = 47$ nút trong (*internal nodes*). Tổng số nút lá $L$ và tổng số nút $n$ của cây đó là bao nhiêu?

- [ ] A. $L = 47, \quad n = 94$
- [ ] B. $L = 48, \quad n = 95$
- [ ] C. $L = 46, \quad n = 93$
- [ ] D. Không thể xác định duy nhất vì phụ thuộc vào hình dáng cân bằng hay lệch của cây.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
Trong bất kỳ cây nhị phân đầy đủ khác rỗng nào, bất kể cây cân bằng hay bị lệch, hệ thức **$L = I + 1$** luôn đúng tuyệt đối!
- **Chứng minh nhanh qua số cạnh:** Tổng số nút là $n = I + L$, nên tổng số cạnh của cây là $|E| = n - 1 = I + L - 1$. Mặt khác, chỉ có các nút trong mới phát sinh cạnh đi xuống con, mỗi nút trong có đúng $2$ cạnh đi ra nên $|E| = 2I$.
- Cân bằng hai vế: $2I = I + L - 1 \implies L = I + 1$.
- Với $I = 47$, ta luôn có $L = 47 + 1 = 48$ nút lá, và tổng số nút $n = I + L = 47 + 48 = 95$ nút.

</details>

---

### Quiz 04. Đặc trưng của các Phép Duyệt Cây (Pre-order, In-order, Post-order & Level-order)
Cho một cây nhị phân hoàn hảo (*Perfect Binary Tree*) gồm $n = 2^{h+1} - 1$ nút. Phát biểu nào sau đây về các giải thuật duyệt cây là **sai**?

- [ ] A. Trong dãy kết quả duyệt tiền thứ tự (**Pre-order**), phần tử đầu tiên luôn là nút gốc; trong dãy hậu thứ tự (**Post-order**), phần tử cuối cùng luôn là nút gốc.
- [ ] B. Phép duyệt trung thứ tự (**In-order**) trên một Cây Tìm kiếm Nhị phân (BST) hợp lệ luôn xuất ra các khóa theo thứ tự tăng dần nghiêm ngặt (giả sử các khóa phân biệt).
- [ ] C. Trên cây nhị phân hoàn hảo $n$ nút, cả hai phép duyệt DFS theo chiều sâu (`stack`) và BFS theo tầng (`deque`) đều tiêu tốn bộ nhớ phụ tối đa là $O(\log n)$.
- [ ] D. Cả 4 phép duyệt (Pre-order, In-order, Post-order, Level-order) đều thăm mỗi nút đúng 1 lần nên cùng có độ phức tạp thời gian $\Theta(n)$.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: C (Phát biểu sai)**

**Giải thích:**
- Trên cây nhị phân hoàn hảo có $n$ nút, chiều cao của cây là $h = \Theta(\log n)$, do đó ngăn xếp DFS (đệ quy hoặc tường minh) chỉ lưu tối đa một nhánh từ gốc xuống lá nên tốn không gian **$O(h) = O(\log n)$**.
- Ngược lại, hàng đợi `deque` của **Level-order BFS** tại tầng lá cuối cùng phải chứa đồng thời toàn bộ $w = \frac{n + 1}{2}$ nút lá! Do đó, bộ nhớ phụ của BFS trên cây hoàn hảo là **$O(w) = \Theta(n)$**, hoàn toàn không phải $O(\log n)$.

</details>

---

### Quiz 05. Điều kiện Khôi phục Duy nhất một Cây Nhị phân từ các Dãy Duyệt
Cho một cây nhị phân có các khóa đôi một phân biệt. Cặp thông tin nào sau đây **không đủ** để khôi phục lại duy nhất cấu trúc cây nhị phân tổng quát ban đầu?

- [ ] A. Dãy duyệt **Pre-order** kết hợp với dãy duyệt **In-order**.
- [ ] B. Dãy duyệt **Post-order** kết hợp với dãy duyệt **In-order**.
- [ ] C. Dãy duyệt **Pre-order** kết hợp với dãy duyệt **Post-order** trên một cây nhị phân bất kỳ (không có giả thiết cây đầy đủ).
- [ ] D. Chỉ riêng một dãy duyệt **Pre-order** nhưng biết trước cây đó là một **Cây Tìm kiếm Nhị phân (BST)**.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: C**

**Giải thích:**
- Khi không có dãy **In-order**, cặp **Pre-order + Post-order** thất bại ngay khi trong cây tồn tại nút bậc $1$ (chỉ có 1 con). Phản ví dụ nhỏ nhất gồm 2 nút:
  - Cây 1: gốc `A` có **con trái** là `B` $\implies \text{Pre} = [A, B], \text{Post} = [B, A]$.
  - Cây 2: gốc `A` có **con phải** là `B` $\implies \text{Pre} = [A, B], \text{Post} = [B, A]$.  
  Hai cây khác hẳn nhau về cấu trúc trái–phải nhưng cho cùng Pre-order và Post-order!
- *(Lưu ý:* Nếu đề bài bổ sung điều kiện cây là **Cây nhị phân đầy đủ – Full Binary Tree**, không có nút bậc 1, thì Pre-order + Post-order *có thể* khôi phục duy nhất. Còn với phương án D, vì là BST nên dãy In-order chính là bản sắp xếp tăng dần của dãy Pre-order, do đó BST được xác định hoàn toàn duy nhất chỉ từ Pre-order!).

</details>

---

### Quiz 06. Bẫy Kiểm tra Cục bộ trong Bất biến Toàn cục của BST
Một sinh viên viết hàm kiểm tra cây nhị phân có phải là BST hay không bằng cách kiểm tra tại mọi nút `u`: nếu có con trái thì `u.left.val < u.val` và nếu có con phải thì `u.right.val > u.val`. Hàm này trả về `True` cho cây nào dưới đây mặc dù cây đó **vi phạm** định nghĩa BST?

- [ ] A. Gốc `20`; nhánh trái là `10` (có con trái `5`, con phải `15`); nhánh phải là `30`.
- [ ] B. Gốc `20`; nhánh trái là `10` (có con trái `5`, con phải `25`); nhánh phải là `30`.
- [ ] C. Gốc `20`; nhánh trái là `25`; nhánh phải là `30`.
- [ ] D. Gốc `20`; nhánh trái là `None`; nhánh phải là `30` (có con phải `40`).

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
Trong phương án B:
- Tại gốc `20`: con trái `10 < 20` và con phải `30 > 20` (thỏa mãn cục bộ).
- Tại nút `10`: con trái `5 < 10` và con phải `25 > 10` (cũng thỏa mãn cục bộ!).
- Tuy nhiên, nút `25` nằm trong **cây con bên trái của nút gốc `20`** nhưng lại có khóa $25 > 20$, vi phạm **bất biến toàn cục của BST** (*mọi* khóa thuộc cây con trái của $u$ đều phải nhỏ hơn nghiêm ngặt `u.val`). Để kiểm tra đúng, ta bắt buộc phải truyền khoảng giới hạn mở `(low, high)` xuống từng nhánh đệ quy (ở đây nút `10` chỉ được sinh con phải trong khoảng `(10, 20)`).

</details>

---

### Quiz 07. Cơ chế Xóa nút có 2 con trên Cây Tìm kiếm Nhị phân (BST)
Khi xóa một nút $u$ có đủ **2 nút con** khác rỗng trên BST, ta thường thay khóa của $u$ bằng khóa của nút kế cận trung thứ tự (**In-order Successor**) $s = \min(u.\text{right})$, sau đó xóa nút $s$ khỏi cây con phải của $u$. Vì sao thao tác xóa nút $s$ ở bước sau luôn đơn giản và không bao giờ rơi lại vào trường hợp có 2 con?

- [ ] A. Vì nút $s$ luôn luôn là một nút lá (không có bất kỳ nút con nào).
- [ ] B. Vì nút $s$ là phần tử nhỏ nhất trong cây con phải của $u$, nên $s$ **chắc chắn không có con trái** (`s.left is None`); do đó $s$ có tối đa 1 con phải và luôn rơi vào Trường hợp 1 (lá) hoặc Trường hợp 2 (1 con).
- [ ] C. Vì nút $s$ luôn là con phải trực tiếp của $u$.
- [ ] D. Vì cây con phải của $u$ luôn tự cân bằng sau khi tìm min.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- Giả sử phản chứng rằng $s = \min(u.\text{right})$ vẫn còn một con trái $c = s.\text{left} \ne \text{None}$. Theo tính chất BST, khóa của $c$ sẽ nhỏ hơn khóa của $s$ ($c.\text{val} < s.\text{val}$) mà $c$ vẫn nằm trong $u.\text{right}$ — mâu thuẫn với việc $s$ là khóa nhỏ nhất trong $u.\text{right}$!
- Lưu ý: $s$ **vẫn có thể có con phải** (`s.right is not None`), nên phương án A sai. Vì `s.left is None`, việc xóa $s$ chỉ cần nối cha của $s$ trực tiếp tới `s.right`. Tương tự, nếu chọn **In-order Predecessor** $p = \max(u.\text{left})$ thì $p$ chắc chắn không có con phải (`p.right is None`).

</details>

---

### Quiz 08. Độ phức tạp Xây dựng Cây BST khi Dữ liệu đầu vào đã Sắp xếp
Nếu ta chèn lần lượt dãy $n$ số nguyên tăng dần nghiêm ngặt `[1, 2, 3, ..., n]` vào một Cây Tìm kiếm Nhị phân (BST) thông thường **không tự cân bằng** ban đầu rỗng, tổng thời gian thực thi để hoàn tất $n$ phép chèn là bao nhiêu?

- [ ] A. $\Theta(n)$
- [ ] B. $\Theta(n \log n)$
- [ ] C. $\Theta(n^2)$
- [ ] D. $\Theta(\log n)$

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: C**

**Giải thích:**
- Khi chèn dãy tăng dần vào BST không cân bằng, mỗi phần tử mới luôn lớn hơn mọi phần tử trước đó nên bị đẩy xuống tận cùng nhánh phải, biến cây thành một danh sách liên kết lệch phải có chiều cao tăng dần $0, 1, 2, \dots, n - 1$.
- Phép chèn thứ $i$ phải đi qua $i - 1$ phép so sánh từ gốc xuống lá phải sâu nhất. Tổng chi phí cho $n$ lần chèn là:
  $$\sum_{i=1}^{n} (i - 1) = \frac{n(n - 1)}{2} = \Theta(n^2)$$
- Ngược lại, nếu chèn cùng dãy này vào **Cây AVL**, cây tự quay cân bằng liên tục nên tổng thời gian chèn toàn bộ $n$ phần tử được đảm bảo chặt ở mức **$\Theta(n \log n)$** trong trường hợp xấu nhất.

</details>

---

### Quiz 09. Hệ số Cân bằng và Phép quay Kép trên Cây Tự cân bằng AVL
Trong quá trình chèn một khóa mới vào cây AVL, giả sử tổ tiên mất cân bằng thấp nhất là nút $z$ có hệ số cân bằng $BF(z) = \text{height}(z.\text{left}) - \text{height}(z.\text{right}) = +2$, và con trái của nó là $y = z.\text{left}$ có hệ số cân bằng $BF(y) = -1$. Tổ hợp phép quay nào sau đây là **bắt buộc** để khôi phục tính cân bằng AVL?

- [ ] A. Phép quay đơn sang phải tại $z$ (`rotate_right(z)`).
- [ ] B. Phép quay đơn sang trái tại $z$ (`rotate_left(z)`).
- [ ] C. Phép quay kép **Left-Right (LR)**: Quay trái tại $y$ trước (`z.left = rotate_left(y)`), sau đó quay phải tại $z$ (`rotate_right(z)`).
- [ ] D. Phép quay kép **Right-Left (RL)**: Quay phải tại $y$ trước, sau đó quay trái tại $z$.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: C**

**Giải thích:**
- $BF(z) = +2$ báo hiệu cây bị nặng về nhánh **Trái** (*Left*) của $z$.
- $BF(y) = -1$ báo hiệu bên trong cây con $y$, phần nặng hơn lại nằm ở nhánh **Phải** (*Right*) của $y$ (tạo thành đường gấp khúc zíc-zắc $z \xrightarrow{\text{Left}} y \xrightarrow{\text{Right}} x$).
- Nếu chỉ thực hiện một phép quay phải đơn tại $z$ (phương án A), cây con gốc $x$ chỉ bị chuyển từ con phải của $y$ sang con trái của $z$ mà không hề giảm độ sâu, khiến nút mới vẫn bị mất cân bằng $-2$!
- Ta bắt buộc phải duỗi thẳng đường zíc-zắc bằng cách **Quay trái tại $y$** (đưa $x$ lên dưới $z$, chuyển về thế LL), rồi **Quay phải tại $z$** (đưa $x$ lên làm gốc mới cân bằng với con trái $y$ và con phải $z$).

</details>

---

### Quiz 10. Số nút Tối thiểu của Cây AVL và Hệ thức Truy hồi Fibonacci
Gọi $N(h)$ là số lượng nút **tối thiểu** cần thiết để tạo thành một cây AVL hợp lệ có chiều cao $h$ (tính theo số cạnh, với $N(0) = 1$ và $N(1) = 2$). Giá trị của $N(5)$ (số nút ít nhất để một cây AVL đạt tới chiều cao $h = 5$) là bao nhiêu?

- [ ] A. $12$ nút
- [ ] B. $15$ nút
- [ ] C. $20$ nút
- [ ] D. $32$ nút

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: C**

**Giải thích:**
Để cây AVL đạt chiều cao $h$ mà tốn ít nút nhất, một cây con của gốc phải có chiều cao $h - 1$ với số nút tối thiểu $N(h - 1)$, và cây con kia được phép thấp hơn tối đa $1$ đơn vị (chiều cao $h - 2$) với số nút tối thiểu $N(h - 2)$:
$$N(h) = 1 + N(h - 1) + N(h - 2)$$
Tính lần lượt từ cơ sở:
- $N(0) = 1$
- $N(1) = 2$
- $N(2) = 1 + 2 + 1 = 4$
- $N(3) = 1 + 4 + 2 = 7$
- $N(4) = 1 + 7 + 4 = 12$
- $N(5) = 1 + 12 + 7 = \mathbf{20}$  
*(Kiểm tra theo công thức đóng $N(h) = F_{h+3} - 1$: với $F_8 = 21$, ta có $N(5) = 21 - 1 = 20$ nút).*

</details>

---

### Quiz 11. Khác biệt về Số phép quay giữa Thao tác Chèn và Xóa trên Cây AVL
So sánh số lượng phép quay tái cân bằng (*rotations*) trong trường hợp xấu nhất của một thao tác `insert(key)` và một thao tác `delete(key)` trên cây AVL có $n$ nút, khẳng định nào sau đây là **đúng**?

- [ ] A. Cả `insert` và `delete` đều chỉ cần tối đa $1$ phép quay (đơn hoặc kép).
- [ ] B. Cả `insert` và `delete` đều có thể cần tới $\Theta(\log n)$ phép quay dọc theo đường đi lên gốc.
- [ ] C. `insert` chỉ cần **tối đa $1$ phép quay** (đơn hoặc kép) trên toàn cây, trong khi `delete` có thể kích hoạt tới **$O(\log n)$ phép quay** lan truyền dọc theo đường lùi về nút gốc.
- [ ] D. `delete` không bao giờ làm mất cân bằng cây AVL vì việc xóa nút chỉ làm giảm số nút.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: C**

**Giải thích:**
- **Khi chèn (`insert`):** Trước khi chèn, cây con gốc $z$ (tổ tiên mất cân bằng thấp nhất) có chiều cao $H$. Sau khi chèn làm nó tăng lên $H + 1$ (gây $|BF(z)| = 2$), một phép quay đơn hoặc kép tại $z$ sẽ đưa chiều cao cây con đó **trở lại đúng bằng $H$ như trước khi chèn**. Vì chiều cao nhìn từ các tổ tiên phía trên $z$ không hề thay đổi, không một tổ tiên nào phía trên bị mất cân bằng thêm $\implies$ tối đa 1 phép quay!
- **Khi xóa (`delete`):** Việc quay cân bằng tại $z$ có thể làm chiều cao của cây con gốc mới **giảm đi $1$** so với trước khi xóa. Sự sụt giảm chiều cao này tiếp tục làm biến đổi hệ số cân bằng của cha, ông... của $z$, nên quá trình kiểm tra và quay có thể lan truyền tối đa $O(h) = O(\log n)$ lần lên tới tận gốc.

</details>

---

### Quiz 12. Độ phức tạp Truy vấn Khoảng có Thứ tự (`range_search`) trên Cây AVL
Cho một cây AVL lưu trữ $n$ khóa phân biệt. Ta thực hiện truy vấn `range_search(low, high)` để liệt kê tất cả $k$ khóa nằm trong đoạn `[low, high]` theo thứ tự tăng dần bằng kỹ thuật **cắt tỉa nhánh BST** (*subtree pruning*). Độ phức tạp thời gian trong trường hợp xấu nhất là bao nhiêu?

- [ ] A. $O(n)$ trong mọi trường hợp bất kể giá trị $k$ nhỏ hay lớn.
- [ ] B. $O(\log n + k)$
- [ ] C. $O(k \log n)$
- [ ] D. $O(1 + k)$ giống như bảng băm (`dict`).

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- Khi đứng tại nút `u`: nếu `u.key <= low`, ta cắt bỏ hoàn toàn nhánh trái `u.left` (vì mọi khóa trong đó đều $< \text{low}$); nếu `u.key >= high`, ta cắt bỏ hoàn toàn nhánh phải `u.right`.
- Các nút được hàm đệ quy ghé thăm chỉ rơi vào 3 tập hợp:
  1. Các nút nằm trên đường biên tìm kiếm khóa `low`: tối đa $h + 1 = O(\log n)$ nút.
  2. Các nút nằm trên đường biên tìm kiếm khóa `high`: tối đa $h + 1 = O(\log n)$ nút.
  3. Các nút nằm bên trong khoảng `[low, high]` và cây con hợp lệ giữa hai biên: tỷ lệ tuyến tính với số kết quả đầu ra $O(k)$.
- Tổng số nút được thăm bị chặn trên bởi **$O(\log n + k)$**. (Lưu ý ở phương án D: bảng băm `dict` băm các khóa ra vị trí ngẫu nhiên, mất thứ tự hoàn toàn nên truy vấn khoảng trên bảng băm buộc phải quét toàn bộ bảng mất $\Theta(n)$ thời gian!).

</details>

---

---

# Phần 2: Bài tập Tự luận, Truy vết Cấu trúc & Chứng minh Toán học (Theoretical Problems)

## Bài T1. Khôi phục Duy nhất Cây Nhị phân từ Dãy Duyệt Pre-order và In-order

### Đề bài
Một cây nhị phân gồm $9$ nút mang các nhãn ký tự đôi một phân biệt có kết quả hai phép duyệt như sau:
- **Pre-order ($NLR$):** `[F, B, A, D, C, E, G, I, H]`
- **In-order ($LNR$):**  `[A, B, C, D, E, F, G, H, I]`

1. Hãy trình bày nguyên lý chia để trị giải thích vì sao cặp dãy **Pre-order + In-order** luôn xác định **duy nhất** một cây nhị phân.
2. Thực hiện truy vết từng bước (*step-by-step trace*) quá trình tách gốc và phân hoạch mảng con trái/phải để vẽ sơ đồ ASCII hoàn chỉnh của cây nhị phân này.
3. Từ cây vừa khôi phục, hãy viết ra dãy kết quả duyệt **Post-order ($LRN$)** và **Level-order (BFS)**.
4. Phân tích sự khác biệt về độ phức tạp thời gian giữa cách cài đặt ngây thơ dùng `inorder.index(root_val)` kèm cắt lát mảng (*list slicing*) và cách tối ưu dùng bảng băm (*Hash Map*) kết hợp chỉ số biên `(in_left, in_right)`.

<details>
<summary><strong>Lời giải chi tiết</strong></summary>

### 1. Nguyên lý Xác định Duy nhất (Uniqueness Invariant)
- Trong phép duyệt **Pre-order** ($\text{Root} \to \text{Left} \to \text{Right}$), phần tử đầu tiên của mọi đoạn con khác rỗng **chắc chắn là nút gốc** $r$ của cây con đó.
- Vì các khóa là đôi một phân biệt, nút gốc $r$ xuất hiện tại một vị trí chỉ số `mid` **duy nhất** trong dãy **In-order** ($\text{Left} \to \text{Root} \to \text{Right}$).
- Vị trí `mid` chia dãy In-order thành hai nửa tách biệt hoàn toàn: toàn bộ các phần tử bên trái `mid` tạo thành cây con trái $T_L$ (kích thước $k$ nút), và toàn bộ các phần tử bên phải `mid` tạo thành cây con phải $T_R$. Tiếp đó, đúng $k$ phần tử kế tiếp ngay sau $r$ trong dãy Pre-order chính là dãy Pre-order của $T_L$, phần còn lại là của $T_R$. Bằng quy nạp theo số nút, mọi nút gốc và hai nhánh trái/phải ở mọi cấp đều được cố định duy nhất!

### 2. Truy vết Từng bước và Sơ đồ Cây ASCII
- **Bước 1 (Gốc toàn cây):** Phần tử đầu của Pre-order là **`F`**. Tìm `F` trong In-order `[A, B, C, D, E | F | G, H, I]`:
  - Nhánh trái của `F`: In-order `[A, B, C, D, E]` ($5$ nút), Pre-order tương ứng `[B, A, D, C, E]`.
  - Nhánh phải của `F`: In-order `[G, H, I]` ($3$ nút), Pre-order tương ứng `[G, I, H]`.
- **Bước 2 (Cây con trái của `F`):** Gốc đầu Pre-order `[B, A, D, C, E]` là **`B`**. Chia In-order `[A | B | C, D, E]`:
  - Con trái của `B`: `[A]` ($1$ nút $\implies$ nút lá **`A`**).
  - Nhánh phải của `B`: In-order `[C, D, E]`, Pre-order `[D, C, E]`.
- **Bước 3 (Nhánh phải của `B`):** Gốc đầu Pre-order `[D, C, E]` là **`D`**. Chia In-order `[C | D | E]`:
  - Con trái của `D`: nút lá **`C`**; Con phải của `D`: nút lá **`E`**.
- **Bước 4 (Cây con phải của `F`):** Gốc đầu Pre-order `[G, I, H]` là **`G`**. Chia In-order `[ | G | H, I]`:
  - Con trái của `G`: **Rỗng (`None`)** (vì không có phần tử nào đứng trước `G` trong đoạn In-order `[G, H, I]`).
  - Nhánh phải của `G`: In-order `[H, I]`, Pre-order `[I, H]`.
- **Bước 5 (Nhánh phải của `G`):** Gốc đầu Pre-order `[I, H]` là **`I`**. Chia In-order `[H | I | ]`:
  - Con trái của `I`: nút lá **`H`**; Con phải của `I`: **Rỗng (`None`)**.

**Cây nhị phân khôi phục hoàn chỉnh:**
```text
              [ F ]
             /     \
          [ B ]   [ G ]
          /   \       \
       [ A ] [ D ]   [ I ]
             /   \    /
          [ C ] [ E ][ H ]
```

### 3. Kết quả Duyệt Post-order và Level-order
- **Post-order ($LRN$):** `['A', 'C', 'E', 'D', 'B', 'H', 'I', 'G', 'F']`
- **Level-order (BFS):** `['F', 'B', 'G', 'A', 'D', 'I', 'C', 'E', 'H']`

### 4. Phân tích Độ phức tạp: Ngây thơ $O(n^2)$ so với Hash Map $O(n)$
- **Cách ngây thơ:** Mỗi lời gọi đệ quy quét tuyến tính `inorder.index(root_val)` và copy mảng con bằng slicing tốn $O(m)$ trên đoạn kích thước $m$. Nếu cây bị lệch trái hoàn toàn, hệ thức truy hồi trở thành $T(n) = T(n - 1) + O(n) \implies \mathbf{T(n) = \Theta(n^2)}$.
- **Cách tối ưu với Hash Map:** Tiền xử lý `idx_map = {val: i for i, val in enumerate(inorder)}` một lần duy nhất trong $\Theta(n)$ thời gian và bộ nhớ. Khi đệ quy, chỉ truyền cặp chỉ số biên `(in_left, in_right)` và tra cứu `mid = idx_map[root_val]` trong $O(1)$. Mỗi nút thực hiện đúng $O(1)$ phép toán nên tổng thời gian đạt tối ưu tuyệt đối **$\mathbf{T(n) = \Theta(n)}$** trên mọi hình dáng cây!

</details>

---

## Bài T2. Truy vết Phép Chèn và 3 Trường hợp Xóa trên Cây Tìm kiếm Nhị phân (BST)

### Đề bài
Cho một Cây Tìm kiếm Nhị phân (BST) ban đầu rỗng.
1. Hãy chèn lần lượt dãy $9$ khóa sau vào BST theo đúng thứ tự: `[50, 30, 70, 20, 40, 60, 80, 35, 65]` và vẽ cây kết quả kèm chiều cao $h$ của cây.
2. Tiếp theo, trên cây vừa tạo được, thực hiện **nối tiếp nhau** 3 thao tác xóa sau (sử dụng chiến lược thế mạng bằng **In-order Successor** cho trường hợp 2 con). Vẽ lại sơ đồ ASCII của cây sau **từng** thao tác xóa và chỉ rõ thao tác đó thuộc trường hợp nào:
   - Thao tác (a): `delete(20)`
   - Thao tác (b): `delete(40)`
   - Thao tác (c): `delete(50)`

<details>
<summary><strong>Lời giải chi tiết</strong></summary>

### 1. Cây BST sau khi chèn dãy `[50, 30, 70, 20, 40, 60, 80, 35, 65]`
- `50` trở thành gốc; `30 < 50` sang trái, `70 > 50` sang phải.
- `20 < 30` làm con trái `30`; `40 > 30` làm con phải `30`; `35` rơi vào `50 -> 30 -> 40` làm con trái của `40`.
- `60` làm con trái `70`; `80` làm con phải `70`; `65` rơi vào `50 -> 70 -> 60` làm con phải của `60`.

```text
                [ 50 ]                      (Mức 0)
               /      \
           [ 30 ]    [ 70 ]                 (Mức 1)
           /    \    /    \
        [20]   [40][60]  [80]               (Mức 2)
               /      \
            [35]      [65]                  (Mức 3)
```
Chiều cao của cây (tính theo số cạnh): **$h = 3$**. Dãy In-order kiểm chứng: `[20, 30, 35, 40, 50, 60, 65, 70, 80]`.

### 2. Truy vết 3 Thao tác Xóa Nối tiếp

#### (a) Thao tác `delete(20)` — Trường hợp 1: Xóa nút lá (Leaf Node)
Nút `20` không có con trái lẫn con phải (`left = None, right = None`). Ta chỉ cần gỡ liên kết `left` của nút cha `30` thành `None`:

```text
                [ 50 ]
               /      \
           [ 30 ]    [ 70 ]
                \    /    \
               [40][60]  [80]
               /      \
            [35]      [65]
```

#### (b) Thao tác `delete(40)` — Trường hợp 2: Xóa nút có đúng 1 con (Single Child)
Nút `40` chỉ có duy nhất 1 con trái là `35` (`40.right is None`). Ta cho nút cha `30` nối vòng (*bypass*) qua `40` để trỏ `30.right` trực tiếp xuống `35`:

```text
                [ 50 ]
               /      \
           [ 30 ]    [ 70 ]
                \    /    \
               [35][60]  [80]
                      \
                      [65]
```

#### (c) Thao tác `delete(50)` — Trường hợp 3: Xóa nút có đủ 2 con (Two Children)
Nút gốc `50` có đủ cả hai con là `30` và `70`:
1. Tìm **In-order Successor** của `50`: đi sang con phải `70`, rồi trượt hết cỡ sang trái $\implies$ gặp nút **`60`** (`60.left is None`, lưu ý `60` vẫn có con phải là `65`).
2. Chép khóa `60` đè lên nút gốc (thay `50` bằng `60`).
3. Gọi đệ quy xóa khóa `60` trong cây con phải gốc `70`: lúc này nút `60` cũ không có con trái và có 1 con phải là `65` (rơi về **Trường hợp 2**), nên `70.left` được nối thẳng xuống `65`!

```text
                [ 60 ]
               /      \
           [ 30 ]    [ 70 ]
                \    /    \
               [35][65]  [80]
```
Kiểm chứng lại bất biến BST: Dãy In-order của cây cuối cùng là `[30, 35, 60, 65, 70, 80]` (tăng dần nghiêm ngặt), chiều cao giảm xuống còn $h = 2$.

</details>

---

## Bài T3. Truy vết Từng bước Cây Tự cân bằng AVL qua đủ 4 Phép quay (RR, LL, LR, RL)

### Đề bài
Chèn tuần tự dãy $7$ khóa sau vào một **Cây Tự cân bằng AVL** ban đầu rỗng:
$$\text{Dãy khóa chèn: } [10, \; 20, \; 30, \; 5, \; 2, \; 8, \; 25]$$

Tại mỗi bước chèn:
1. Ghi rõ hệ số cân bằng $BF(u) = \text{height}(u.\text{left}) - \text{height}(u.\text{right})$ của các nút dọc theo đường chèn.
2. Nếu xuất hiện nút mất cân bằng $|BF(z)| = 2$, hãy xác định tổ tiên mất cân bằng thấp nhất $z$, phân loại chính xác dạng mất cân bằng (**LL, RR, LR hay RL**), chỉ rõ phép quay cần thực hiện và vẽ sơ đồ ASCII của cây kèm $BF$ của mọi nút sau khi tái cân bằng.

<details>
<summary><strong>Lời giải chi tiết</strong></summary>

*(Quy ước: $\text{height}(\text{None}) = -1$, nút lá có $\text{height} = 0$. Ký hiệu `k(bf)` biểu thị nút khóa `k` có hệ số cân bằng `bf`).*

### Bước 1 & 2: Chèn `10`, sau đó chèn `20`
- Chèn `10`: Cây chỉ có gốc `10(0)`.
- Chèn `20`: `20` làm con phải của `10`. $BF(20) = 0$, $BF(10) = (-1) - 0 = -1 \in \{-1, 0, +1\}$ (cân bằng).

### Bước 3: Chèn `30` $\implies$ Kích hoạt mất cân bằng RR (Quay đơn Trái)
- Trước khi quay: `10 -> right: 20 -> right: 30`. Hệ số cân bằng từ dưới lên: $BF(30) = 0$, $BF(20) = -1$, **$BF(10) = -2$**.
- Tổ tiên mất cân bằng thấp nhất: $z = 10$ ($BF = -2$), con phải $y = 20$ ($BF = -1$) $\implies$ **Mất cân bằng Right-Right (RR)**.
- Khắc phục: Thực hiện **Quay trái đơn tại `10`** (`rotate_left(10)`):

```text
Trước khi quay:               Sau RotateLeft(10):
  10(-2)                            20(0)
    \                              /     \
    20(-1)      ===>            10(0)   30(0)
      \
      30(0)
```

### Bước 4 & 5: Chèn `5`, sau đó chèn `2` $\implies$ Kích hoạt mất cân bằng LL (Quay đơn Phải)
- Chèn `5`: `5` làm con trái của `10`. $BF(10) = +1$, $BF(20) = +1$ (vẫn cân bằng).
- Chèn `2`: `2` làm con trái của `5`. Lúc này $BF(2) = 0$, $BF(5) = +1$, **$BF(10) = +2$**.
- Tổ tiên mất cân bằng thấp nhất: $z = 10$ ($BF = +2$), con trái $y = 5$ ($BF = +1$) $\implies$ **Mất cân bằng Left-Left (LL)**.
- Khắc phục: Thực hiện **Quay phải đơn tại `10`** (`rotate_right(10)`), nối gốc mới `5` vào `20.left`:

```text
Trước khi quay:                   Sau RotateRight(10):
        20(+2 tạm)                       20(+1)
       /      \                         /      \
    10(+2)   30(0)                   5(0)     30(0)
    /                                /   \
  5(+1)             ===>           2(0) 10(0)
  /
2(0)
```

### Bước 6: Chèn `8` $\implies$ Kích hoạt mất cân bằng LR (Quay kép Trái–Phải)
- `8 < 20` (trái), `8 > 5` (phải), `8 < 10` (trái) $\implies$ `8` làm con trái của `10`.
- Tính $BF$ ngược lên:
  - $BF(8) = 0 \implies h(8) = 0$.
  - $BF(10) = 0 - (-1) = +1 \implies h(10) = 1$.
  - $BF(5) = h(2) - h(10) = 0 - 1 = -1 \implies h(5) = 2$.
  - **$BF(20) = h(5) - h(30) = 2 - 0 = +2$**!
- Tổ tiên mất cân bằng thấp nhất: $z = 20$ ($BF = +2$), con trái $y = 5$ ($BF = -1$), cháu trong $x = 10$ $\implies$ **Mất cân bằng Left-Right (LR)**.
- Khắc phục (Quay kép):
  1. **Quay trái tại $y = 5$** (`rotate_left(5)`): đưa `10` lên dưới `20`, đẩy `5` xuống trái của `10`, chuyển `8` sang con phải của `5`.
  2. **Quay phải tại $z = 20$** (`rotate_right(20)`): đưa `10` lên làm gốc toàn cây!

```text
Trước khi quay:            Sau RotateLeft(5):          Sau RotateRight(20):
      20(+2)                     20(+2)                        10(0)
     /      \                   /      \                      /     \
   5(-1)   30(0)             10(+2)   30(0)                5(0)     20(-1)
   /   \                     /                            /   \         \
 2(0) 10(+1)     ===>      5(0)               ===>      2(0)  8(0)     30(0)
      /                   /   \
    8(0)                2(0)  8(0)
```

### Bước 7: Chèn `25` $\implies$ Kích hoạt mất cân bằng RL (Quay kép Phải–Trái)
- `25 > 10` (phải), `25 > 20` (phải), `25 < 30` (trái) $\implies$ `25` làm con trái của `30`.
- Tính $BF$ ngược lên:
  - $BF(25) = 0 \implies h(25) = 0$.
  - $BF(30) = 0 - (-1) = +1 \implies h(30) = 1$.
  - **$BF(20) = h(\text{None}) - h(30) = (-1) - 1 = -2$**!
- Tổ tiên mất cân bằng thấp nhất: $z = 20$ ($BF = -2$), con phải $y = 30$ ($BF = +1$), cháu trong $x = 25$ $\implies$ **Mất cân bằng Right-Left (RL)**.
- Khắc phục (Quay kép):
  1. **Quay phải tại $y = 30$** (`rotate_right(30)`): đưa `25` lên dưới `20`, đẩy `30` sang phải `25`.
  2. **Quay trái tại $z = 20$** (`rotate_left(20)`): đưa `25` lên làm con phải của gốc `10`!

```text
Cây AVL hoàn chỉnh sau 7 bước chèn (Cây nhị phân hoàn hảo chiều cao h = 2, mọi nút đều có BF = 0!):

                    [ 10 (0) ]
                   /          \
             [ 5 (0) ]      [ 25 (0) ]
             /       \      /        \
          [2(0)]   [8(0)] [20(0)]  [30(0)]
```

</details>

---

## Bài T4. Chứng minh Chiều cao Cây AVL bị Chặn bởi $O(\log n)$ qua Hệ thức Truy hồi Fibonacci

### Đề bài
Một cây AVL $n$ nút duy trì bất biến $|BF(u)| = |\text{height}(u.\text{left}) - \text{height}(u.\text{right})| \le 1$ tại mọi nút $u$. Gọi $N(h)$ là số lượng nút **tối thiểu** trong một cây AVL có chiều cao $h$ (đếm theo số cạnh, $h \ge 0$).
1. Hãy xác lập các giá trị cơ sở $N(0), N(1)$ và chứng minh hệ thức truy hồi $N(h) = 1 + N(h - 1) + N(h - 2)$ với mọi $h \ge 2$.
2. Chứng minh bằng quy nạp toán học rằng $N(h) = F_{h+3} - 1$, trong đó $\{F_k\}$ là dãy số Fibonacci chuẩn ($F_1 = 1, F_2 = 1, F_k = F_{k-1} + F_{k-2}$).
3. Từ bất đẳng thức tỷ lệ vàng $F_k > \frac{\varphi^k}{\sqrt{5}} - 1$ với $\varphi = \frac{1 + \sqrt{5}}{2} \approx 1.61803$, hãy rút ra cận trên tường minh của chiều cao $h$ theo $\log_2 n$ và tính chiều cao tối đa có thể xảy ra của một cây AVL chứa $n = 1{,}000{,}000$ khóa.

<details>
<summary><strong>Lời giải chi tiết</strong></summary>

### 1. Thiết lập Cơ sở và Hệ thức Truy hồi
- **Cơ sở:**
  - Khi $h = 0$: cây có chiều cao $0$ phải chứa ít nhất $1$ nút gốc (nút lá) $\implies N(0) = 1$.
  - Khi $h = 1$: gốc phải có ít nhất một nhánh cao $0$; để tối thiểu hóa tổng số nút, nhánh còn lại để rỗng ($h = -1$, $|0 - (-1)| = 1 \le 1$ hợp lệ) $\implies N(1) = 1 + 1 + 0 = 2$.
- **Bước truy hồi ($h \ge 2$):**
  Xét cây AVL có chiều cao $h$ với số nút ít nhất. Gốc $r$ bắt buộc phải có ít nhất một cây con đạt chiều cao $h - 1$ (vì $h(r) = 1 + \max(h_L, h_R)$). Để cây vẫn thỏa mãn điều kiện AVL $|h_L - h_R| \le 1$ đồng thời chứa ít nút nhất, cây con còn lại phải có chiều cao nhỏ nhất được phép là $h - 2$. Khi cả hai cây con cũng tự tối thiểu hóa số nút của chúng, tổng số nút tối thiểu đạt:
  $$N(h) = 1 + N(h - 1) + N(h - 2) \quad (\forall h \ge 2)$$

### 2. Chứng minh Quy nạp $N(h) = F_{h+3} - 1$
Ta có dãy Fibonacci: $F_1 = 1, F_2 = 1, F_3 = 2, F_4 = 3, F_5 = 5, \dots$
- **Kiểm tra cơ sở:**
  - Với $h = 0$: $F_{0+3} - 1 = F_3 - 1 = 2 - 1 = 1 = N(0)$ (Đúng).
  - Với $h = 1$: $F_{1+3} - 1 = F_4 - 1 = 3 - 1 = 2 = N(1)$ (Đúng).
- **Giả thiết quy nạp:** Giả sử công thức đúng với mọi $0 \le m < h$ (với $h \ge 2$), tức là $N(h - 1) = F_{h+2} - 1$ và $N(h - 2) = F_{h+1} - 1$.
- **Bước quy nạp:** Thay vào hệ thức truy hồi:
  $$N(h) = 1 + (F_{h+2} - 1) + (F_{h+1} - 1) = (F_{h+2} + F_{h+1}) - 1 = F_{h+3} - 1$$
  Theo nguyên lý quy nạp mạnh, $N(h) = F_{h+3} - 1$ đúng với mọi $h \ge 0$. $\blacksquare$

### 3. Suy ra Cận trên Logarit và Tính cho $n = 1{,}000{,}000$
Với một cây AVL bất kỳ có $n$ nút và chiều cao $h$, số nút thực tế $n$ luôn thỏa mãn $n \ge N(h)$:
$$n \ge F_{h+3} - 1 > \left(\frac{\varphi^{h+3}}{\sqrt{5}} - 1\right) - 1 \implies \varphi^{h+3} < \sqrt{5}(n + 2)$$
Lấy logarit cơ số $2$ cả hai vế:
$$(h + 3)\log_2 \varphi < \frac{1}{2}\log_2 5 + \log_2(n + 2)$$
$$h < \frac{1}{\log_2 \varphi}\log_2(n + 2) + \frac{\frac{1}{2}\log_2 5}{\log_2 \varphi} - 3$$
Vì $\log_2 \varphi = \log_2(1.6180339887) \approx 0.69424$, ta có $\frac{1}{\log_2 \varphi} \approx 1.44042$ và hằng số tự do $\approx 1.6723 - 3 = -1.3277$:
$$h < 1.4405 \log_2(n + 2) - 1.327 \implies \mathbf{h = O(\log n)}$$

**Áp dụng cho $n = 1{,}000{,}000$:**
$$\log_2(1{,}000{,}002) \approx 19.93157 \implies h < 1.44042 \times 19.93157 - 1.3277 \approx 27.382$$
Vì $h$ là số nguyên (và thực tế kiểm tra trực tiếp $N(27) = F_{30} - 1 = 832{,}040 - 1 = 832{,}039 \le 10^6 < N(28) = F_{31} - 1 = 1{,}346{,}268$), chiều cao tối đa của cây AVL 1 triệu nút **không bao giờ vượt quá $h = 27$** (tối đa $28$ phép so sánh từ gốc xuống lá!).

</details>

---

## Bài T5. Phân tích Bộ nhớ Call Stack Đệ quy so với Stack/Queue Tường minh trên Cây Cân bằng và Cây Suy biến

### Đề bài
Trong môi trường CPython 64-bit (với giới hạn đệ quy mặc định `sys.getrecursionlimit() == 1000`), xét bài toán duyệt toàn bộ $n = 100{,}000$ nút của một cây nhị phân trong hai kịch bản hình thái cực đoan:
- **Kịch bản A:** Cây nhị phân gần như hoàn hảo / cân bằng chặt ($h \approx 16$, bề rộng tầng lá lớn nhất $w \approx 50{,}000$).
- **Kịch bản B:** Cây nhị phân suy biến lệch đơn nhánh ($h = 99{,}999$, bề rộng mọi tầng $w = 1$), xét cả trường hợp **lệch trái hoàn toàn** và **lệch phải hoàn toàn**.

Hãy phân tích và lập bảng so sánh mức tiêu thụ bộ nhớ phụ đỉnh (*peak auxiliary memory*) cũng như tính an toàn vận hành (*runtime safety*) của 4 chiến lược cài đặt:
1. **DFS Đệ quy** (`inorder_recursive`).
2. **DFS Khử đệ quy – Pre-order dùng `stack`** (chỉ đẩy con khác `None` vào `stack`).
3. **DFS Khử đệ quy – In-order dùng `stack`** (`while curr: stack.append(curr); curr = curr.left`).
4. **BFS Theo tầng dùng `collections.deque`**.

<details>
<summary><strong>Lời giải chi tiết</strong></summary>

### 1. Bản chất Khác biệt Kiến trúc Bộ nhớ giữa Call Stack và Explicit Heap Stack
- **Ngăn xếp lời gọi hàm (CPython Call Stack):** Mỗi lời gọi hàm đệ quy cấp phát một khung thực thi Python (`PyFrameObject` / `_PyInterpreterFrame`) lưu con trỏ lệnh, biến cục bộ, tham chiếu đối tượng và ngữ cảnh ngoại lệ (nặng khoảng **150 – 400 bytes** mỗi tầng), đồng thời bị chặn cứng bởi chốt bảo vệ `sys.getrecursionlimit() = 1000` để ngăn tràn ngăn xếp C (*C stack overflow / segfault*).
- **Ngăn xếp tường minh (`stack = []` trên Heap):** Là một mảng động lưu trực tiếp các con trỏ tham chiếu 8-byte tới `TreeNode` trên vùng nhớ Heap rộng hàng Gigabyte, hoàn toàn không bị ràng buộc bởi giới hạn 1000 tầng lời gọi hàm và nhẹ hơn hàng chục lần trên mỗi phần tử!

### 2. Bảng Phân tích So sánh trên $n = 100{,}000$ Nút

| Chiến lược duyệt | Kịch bản A: Cây cân bằng ($h \approx 16, w \approx 50{,}000$) | Kịch bản B1: Cây lệch trái ($h = 99{,}999, w = 1$) | Kịch bản B2: Cây lệch phải ($h = 99{,}999, w = 1$) | Đánh giá an toàn Production |
|:---|:---|:---|:---|:---|
| **1. DFS Đệ quy** (`inorder_recursive`) | **Rất nhẹ:** Tối đa $\sim 17$ khung đệ quy ($\approx 4\text{ KB}$). Chạy an toàn. | **CRASH!** Chạm ngưỡng tầng $1{,}000 \implies$ văng lỗi `RecursionError`. | **CRASH!** Chạm ngưỡng tầng $1{,}000 \implies$ văng lỗi `RecursionError`. | ❌ Không an toàn nếu cây đầu vào chưa đảm bảo cân bằng (ví dụ BST thô, DOM sâu). |
| **2. Iterative Pre-order** (`stack`) | **Tối ưu:** Đỉnh stack $\le h + 1 \approx 17$ con trỏ ($\approx 200\text{ B}$). | **Cực tối ưu $O(1)$!** Mỗi bước pop gốc và chỉ push 1 con trái $\implies$ stack chỉ chứa đúng **$1$ nút**! | **Cực tối ưu $O(1)$!** Mỗi bước pop gốc và chỉ push 1 con phải $\implies$ stack chỉ chứa đúng **$1$ nút**! | ✅ Rất an toàn và tiết kiệm bộ nhớ nhất cho duyệt tiền thứ tự. |
| **3. Iterative In-order** (`stack`) | **Tối ưu:** Đỉnh stack $\le h + 1 \approx 17$ con trỏ ($\approx 200\text{ B}$). | **Tốn $O(n)$ nhưng AN TOÀN:** Đẩy cả $100{,}000$ con trỏ vào `list` ($\approx 0.8\text{ MB}$ trên Heap), chạy hoàn tất không lỗi. | **Cực tối ưu $O(1)$!** Push 1 nút, pop ngay rồi sang phải $\implies$ stack chứa tối đa **$1$ nút**! | ✅ Chuẩn mực công nghiệp thay thế đệ quy khi cần thứ tự tăng dần BST. |
| **4. Level-order BFS** (`collections.deque`) | **Tốn $O(n)$:** Tầng đáy giữ $\approx 50{,}000$ con trỏ trong `deque` ($\approx 0.45\text{ MB}$). | **Cực tối ưu $O(1)$!** Mỗi tầng rộng $w = 1 \implies$ `deque` luôn chứa tối đa **$1$ nút**! | **Cực tối ưu $O(1)$!** Mỗi tầng rộng $w = 1 \implies$ `deque` luôn chứa tối đa **$1$ nút**! | ✅ Rất an toàn, ưu tiên cho bài toán khoảng cách ngắn nhất hoặc xử lý theo lớp. |

### 3. Kết luận Thiết kế Kỹ thuật
- **Quy tắc Vàng trong Python:** Chỉ dùng đệ quy trực tiếp khi cấu trúc dữ liệu có bảo chứng toán học về độ cao logarit (như **Cây AVL** với $h < 1.44 \log_2 n \le 45$ cho hàng tỷ nút). Đối với cây nhị phân tổng quát hoặc BST không cân bằng từ dữ liệu bên ngoài, luôn ưu tiên **khử đệ quy bằng `stack` tường minh** hoặc **BFS với `collections.deque`** để miễn nhiễm hoàn toàn với `RecursionError`.

</details>

---

---

# Phần 3: Cài đặt Cấu trúc Dữ liệu & Thao tác Cốt lõi (Core ADT Operations)

Bộ bài tập này tập trung vào kỹ năng nền tảng cốt lõi nhất của Phần 06: **tự cài đặt từ đầu** (*from scratch*) toàn bộ hệ thống giải thuật duyệt cây nhị phân (cả đệ quy lẫn khử đệ quy), các thao tác từ điển trên **Cây Tìm kiếm Nhị phân (BST)** và cơ chế tự quay tái cân bằng kèm truy vấn khoảng trên **Cây AVL**.

---

## Bài C01. Bộ Giải thuật Duyệt Cây Nhị phân Toàn diện (Binary Tree Traversals Suite)

- **Mức độ:** 🟢 Easy / 🟡 Medium (Toàn diện Đệ quy & Khử đệ quy)
- **Mã bài:** LeetCode 144, 94, 145, 102 | GfG: Preorder, Inorder, Postorder & Level Order Traversal
- **Đường dẫn thực hành:**
  - [LeetCode #144 – Binary Tree Preorder Traversal](https://leetcode.com/problems/binary-tree-preorder-traversal/)
  - [LeetCode #94 – Binary Tree Inorder Traversal](https://leetcode.com/problems/binary-tree-inorder-traversal/)
  - [LeetCode #145 – Binary Tree Postorder Traversal](https://leetcode.com/problems/binary-tree-postorder-traversal/)
  - [LeetCode #102 – Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/)

### Mô tả bài toán
Cho nút gốc `root` của một cây nhị phân `TreeNode(val, left, right)`. Hãy cài đặt hoàn chỉnh bộ giải thuật duyệt cây gồm:
1. **Pre-order Traversal ($NLR$):** Bản đệ quy và bản khử đệ quy dùng `stack`.
2. **In-order Traversal ($LNR$):** Bản đệ quy và bản khử đệ quy dùng `stack` + con trỏ dẫn đường `curr`.
3. **Post-order Traversal ($LRN$):** Bản đệ quy và bản khử đệ quy **một ngăn xếp duy nhất** với con trỏ `last_visited` (đảm bảo không gian bộ nhớ thực sự là $O(h)$ thay vì đảo ngược mảng $O(n)$).
4. **Level-order Traversal (BFS):** Gom nhóm giá trị các nút theo từng tầng trả về dạng `List[List[int]]` bằng `collections.deque`.

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích kỹ thuật khử đệ quy
- **Iterative Pre-order:** Đẩy `root` vào `stack`. Mỗi bước `pop()` nút hiện tại đưa vào kết quả, sau đó đẩy **`node.right` trước rồi mới đẩy `node.left`** (do tính chất LIFO của ngăn xếp nên `left` sẽ được lấy ra xử lý trước).
- **Iterative In-order:** Dùng con trỏ `curr` trượt sâu hết mức sang trái (`while curr: stack.append(curr); curr = curr.left`), `pop()` nút trái nhất để ghi nhận, sau đó rẽ sang nhánh phải `curr = curr.right`.
- **Iterative Post-order (1 Stack):** Khi đứng ở đỉnh ngăn xếp `peek_node = stack[-1]`, ta chỉ được phép xử lý `peek_node` khi nhánh phải của nó rỗng **hoặc** nhánh phải vừa mới được xử lý xong (`last_visited is peek_node.right`). Ngược lại, ta chuyển hướng đi xuống nhánh phải `curr = peek_node.right`.
- **Level-order BFS:** Tại đầu mỗi vòng lặp `while queue`, chụp lại `level_size = len(queue)` để tách bạch chính xác số lượng nút thuộc tầng hiện tại.

```python
from collections import deque
from typing import List, Optional


class TreeNode:
    def __init__(
        self,
        val: int = 0,
        left: Optional["TreeNode"] = None,
        right: Optional["TreeNode"] = None,
    ) -> None:
        self.val = val
        self.left = left
        self.right = right


# 1. Duyệt Tiền thứ tự (Pre-order: Root -> Left -> Right)
def preorderRecursive(root: Optional[TreeNode]) -> List[int]:
    result: List[int] = []

    def dfs(node: Optional[TreeNode]) -> None:
        if node is None:
            return
        result.append(node.val)
        dfs(node.left)
        dfs(node.right)

    dfs(root)
    return result


def preorderIterative(root: Optional[TreeNode]) -> List[int]:
    if root is None:
        return []
    result: List[int] = []
    stack: List[TreeNode] = [root]
    while stack:
        node = stack.pop()
        result.append(node.val)
        # Đẩy con phải trước để con trái nằm trên đỉnh stack (LIFO)
        if node.right is not None:
            stack.append(node.right)
        if node.left is not None:
            stack.append(node.left)
    return result


# 2. Duyệt Trung thứ tự (In-order: Left -> Root -> Right)
def inorderRecursive(root: Optional[TreeNode]) -> List[int]:
    result: List[int] = []

    def dfs(node: Optional[TreeNode]) -> None:
        if node is None:
            return
        dfs(node.left)
        result.append(node.val)
        dfs(node.right)

    dfs(root)
    return result


def inorderIterative(root: Optional[TreeNode]) -> List[int]:
    result: List[int] = []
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


# 3. Duyệt Hậu thứ tự (Post-order: Left -> Right -> Root)
def postorderRecursive(root: Optional[TreeNode]) -> List[int]:
    result: List[int] = []

    def dfs(node: Optional[TreeNode]) -> None:
        if node is None:
            return
        dfs(node.left)
        dfs(node.right)
        result.append(node.val)

    dfs(root)
    return result


def postorderIterative(root: Optional[TreeNode]) -> List[int]:
    """Khử đệ quy Post-order chuẩn 1 stack với bộ nhớ phụ đúng O(h)."""
    result: List[int] = []
    stack: List[TreeNode] = []
    curr = root
    last_visited: Optional[TreeNode] = None

    while curr is not None or stack:
        if curr is not None:
            stack.append(curr)
            curr = curr.left
        else:
            peek_node = stack[-1]
            if peek_node.right is not None and last_visited is not peek_node.right:
                curr = peek_node.right
            else:
                result.append(peek_node.val)
                last_visited = stack.pop()
    return result


# 4. Duyệt Theo tầng (Level-order BFS)
def levelOrder(root: Optional[TreeNode]) -> List[List[int]]:
    if root is None:
        return []
    levels: List[List[int]] = []
    queue: deque[TreeNode] = deque([root])

    while queue:
        level_size = len(queue)
        current_level: List[int] = []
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

- **Độ phức tạp thời gian:** $T(n) = \Theta(n)$ cho mọi hàm (mỗi nút được đẩy vào và lấy ra đúng 1 lần).
- **Bộ nhớ phụ (không tính mảng kết quả):** $S(n) = O(h)$ cho tất cả các phép duyệt DFS; $S(n) = O(w) \le O(n)$ cho `levelOrder` BFS (với $w$ là bề rộng tầng lớn nhất).

</details>

---

## Bài C02. Thao tác Cốt lõi trên Cây Tìm kiếm Nhị phân (Binary Search Tree Core Operations)

- **Mức độ:** 🟢 Easy / 🟡 Medium
- **Mã bài:** LeetCode 700, 701, 450 | GfG: Search, Insert & Delete in a BST
- **Đường dẫn thực hành:**
  - [LeetCode #700 – Search in a Binary Search Tree](https://leetcode.com/problems/search-in-a-binary-search-tree/)
  - [LeetCode #701 – Insert into a Binary Search Tree](https://leetcode.com/problems/insert-into-a-binary-search-tree/)
  - [LeetCode #450 – Delete Node in a BST](https://leetcode.com/problems/delete-node-in-a-bst/)

### Mô tả bài toán
Trên cấu trúc `TreeNode` của một Cây Tìm kiếm Nhị phân (BST) chứa các khóa đôi một phân biệt, hãy cài đặt 3 thao tác nền tảng:
1. `searchBST(root, val)`: Tìm và trả về nút gốc của cây con mang giá trị `val` (hoặc `None` nếu không tồn tại) với không gian bộ nhớ $O(1)$.
2. `insertIntoBST(root, val)`: Chèn một khóa mới `val` vào đúng vị trí lá bảo toàn tính chất BST và trả về gốc của cây.
3. `deleteNode(root, key)`: Xóa nút mang khóa `key` khỏi BST (xử lý trọn vẹn cả 3 trường hợp: nút lá, nút có 1 con, và nút có 2 con thông qua **In-order Successor**) rồi trả về gốc mới.

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
- **`searchBST` & `insertIntoBST`:** Khai thác định hướng nhị phân tại mỗi nút (`val < curr.val` rẽ trái, `val > curr.val` rẽ phải) bằng vòng lặp `while`, giúp triệt tiêu hoàn toàn chi phí bộ nhớ ngăn xếp đệ quy xuống $S(n) = O(1)$.
- **`deleteNode`:**
  - Khi định vị được `root.val == key`:
    - Nếu thiếu con trái (`root.left is None`), trả về `root.right` (bao gồm luôn cả trường hợp nút lá khi `root.right` cũng là `None`).
    - Nếu thiếu con phải (`root.right is None`), trả về `root.left`.
    - Nếu có đủ 2 con: tìm nút nhỏ nhất bên cây con phải (`successor`), gán `root.val = successor.val`, sau đó gọi đệ quy `root.right = deleteNode(root.right, successor.val)`.

```python
from typing import Optional


def searchBST(root: Optional[TreeNode], val: int) -> Optional[TreeNode]:
    """Tìm kiếm khóa trên BST bằng vòng lặp tối ưu O(1) bộ nhớ phụ."""
    curr = root
    while curr is not None:
        if val == curr.val:
            return curr
        curr = curr.left if val < curr.val else curr.right
    return None


def insertIntoBST(root: Optional[TreeNode], val: int) -> TreeNode:
    """Chèn khóa mới vào BST bằng vòng lặp trong O(h) thời gian, O(1) bộ nhớ phụ."""
    if root is None:
        return TreeNode(val)
    curr = root
    while True:
        if val < curr.val:
            if curr.left is None:
                curr.left = TreeNode(val)
                break
            curr = curr.left
        elif val > curr.val:
            if curr.right is None:
                curr.right = TreeNode(val)
                break
            curr = curr.right
        else:
            # Khóa đã tồn tại trong BST
            break
    return root


def deleteNode(root: Optional[TreeNode], key: int) -> Optional[TreeNode]:
    """Xóa nút mang khóa key trên BST (đủ 3 trường hợp) và trả về gốc mới."""
    if root is None:
        return None

    if key < root.val:
        root.left = deleteNode(root.left, key)
    elif key > root.val:
        root.right = deleteNode(root.right, key)
    else:
        # Trường hợp 1 (nút lá) & Trường hợp 2 (chỉ có 1 con)
        if root.left is None:
            return root.right
        if root.right is None:
            return root.left

        # Trường hợp 3 (có đủ 2 con): Tìm In-order Successor (nhỏ nhất nhánh phải)
        successor = root.right
        while successor.left is not None:
            successor = successor.left

        root.val = successor.val
        root.right = deleteNode(root.right, successor.val)

    return root
```

- **Độ phức tạp thời gian:** $T(n) = O(h)$ cho cả 3 thao tác — trung bình $O(\log n)$ trên dữ liệu ngẫu nhiên, xấu nhất $O(n)$ nếu cây suy biến.
- **Bộ nhớ phụ:** $O(1)$ cho `searchBST` và `insertIntoBST`; $O(h)$ ngăn xếp đệ quy cho `deleteNode`.

</details>

---

## Bài C03. Cài đặt Cây Tự cân bằng AVL Toàn diện (Self-Balancing AVL Tree Core)

- **Mức độ:** 🟡 Medium / 🔴 Hard (Chuẩn cấu trúc dữ liệu hệ thống)
- **Nền tảng:** GeeksforGeeks
- **Đường dẫn thực hành:**
  - [GeeksforGeeks – AVL Tree Insertion](https://www.geeksforgeeks.org/problems/avl-tree-insertion/1)
  - [GeeksforGeeks – AVL Tree Deletion](https://www.geeksforgeeks.org/problems/avl-tree-deletion/1)
  - [GeeksforGeeks – Print BST elements in given range](https://www.geeksforgeeks.org/problems/print-bst-elements-in-given-range/1)

### Mô tả bài toán
Hãy thiết kế lớp `AVLNode` (lưu trữ thuộc tính chiều cao theo cạnh `height`) và lớp `AVLTree` tự cân bằng hoàn chỉnh hỗ trợ:
1. Các phép quay cơ sở $O(1)$: `_rotate_left(z)`, `_rotate_right(z)` và hàm điều phối tái cân bằng `_rebalance(node)` bao quát đủ 4 trường hợp **LL, RR, LR, RL**.
2. `insert(key, value)` và `delete(key)`: Chèn và xóa khóa đồng thời tự động tái cân bằng dọc theo đường lùi đệ quy trong thời gian xấu nhất $O(\log n)$.
3. `range_query(low, high)`: Trả về danh sách các khóa thỏa mãn `low <= key <= high` theo thứ tự tăng dần với kỹ thuật **cắt tỉa nhánh** đạt độ phức tạp $O(\log n + k)$.

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích kỹ thuật cốt lõi
- **Quy ước chiều cao:** `_height(None) = -1` và nút lá mới tạo có `node.height = 0`. Nhờ đó công thức `1 + max(_height(left), _height(right))` đúng đồng nhất ở mọi nút mà không cần rẽ nhánh đặc biệt.
- **Thứ tự cập nhật chiều cao khi quay:** Trong `_rotate_right(z)` (đưa `y = z.left` lên làm gốc mới trên `z`), bắt buộc phải gọi `_update_height(z)` **trước** rồi mới gọi `_update_height(y)`, vì `z` đã trở thành con của `y`!
- **Xử lý tinh tế khi xóa (`BF == 0` ở con):** Sau phép xóa, khi `bf(z) == +2`, hệ số cân bằng của `z.left` có thể bằng `+1`, `0` hoặc `-1`. Điều kiện `if self._balance_factor(node.left) < 0` chỉ kích hoạt quay kép LR khi `bf == -1`, còn cả hai trường hợp `+1` và `0` đều được giải quyết chuẩn xác chỉ bằng 1 phép quay đơn phải!

```python
from typing import Any, List, Optional


class AVLNode:
    def __init__(self, key: int, value: Any = None) -> None:
        self.key = key
        self.value = key if value is None else value
        self.left: Optional["AVLNode"] = None
        self.right: Optional["AVLNode"] = None
        self.height: int = 0  # Chiều cao tính theo số cạnh (lá = 0, None = -1)


class AVLTree:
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
        # Bắt buộc cập nhật nút thấp hơn z trước khi cập nhật gốc mới y
        self._update_height(z)
        self._update_height(y)
        return y

    def _rotate_left(self, z: AVLNode) -> AVLNode:
        y = z.right
        assert y is not None
        t2 = y.left
        y.left = z
        z.right = t2
        self._update_height(z)
        self._update_height(y)
        return y

    def _rebalance(self, node: AVLNode) -> AVLNode:
        self._update_height(node)
        bf = self._balance_factor(node)

        # Nặng trái (BF == +2)
        if bf > 1:
            if self._balance_factor(node.left) < 0:  # Trường hợp LR
                assert node.left is not None
                node.left = self._rotate_left(node.left)
            return self._rotate_right(node)          # Trường hợp LL

        # Nặng phải (BF == -2)
        if bf < -1:
            if self._balance_factor(node.right) > 0:  # Trường hợp RL
                assert node.right is not None
                node.right = self._rotate_right(node.right)
            return self._rotate_left(node)           # Trường hợp RR

        return node

    def search(self, key: int) -> Optional[AVLNode]:
        curr = self.root
        while curr is not None:
            if key == curr.key:
                return curr
            curr = curr.left if key < curr.key else curr.right
        return None

    def insert(self, key: int, value: Any = None) -> None:
        def _insert(node: Optional[AVLNode], k: int, v: Any) -> AVLNode:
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

    def delete(self, key: int) -> None:
        def _min_node(node: AVLNode) -> AVLNode:
            curr = node
            while curr.left is not None:
                curr = curr.left
            return curr

        def _delete(node: Optional[AVLNode], k: int) -> Optional[AVLNode]:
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
                succ = _min_node(node.right)
                node.key, node.value = succ.key, succ.value
                node.right = _delete(node.right, succ.key)
            return self._rebalance(node)

        self.root = _delete(self.root, key)

    def range_query(self, low: int, high: int) -> List[int]:
        """Truy vấn khoảng có cắt tỉa nhánh trong thời gian xấu nhất O(log n + k)."""
        result: List[int] = []

        def _query(node: Optional[AVLNode]) -> None:
            if node is None:
                return
            if node.key > low:
                _query(node.left)
            if low <= node.key <= high:
                result.append(node.key)
            if node.key < high:
                _query(node.right)

        _query(self.root)
        return result
```

- **Độ phức tạp thời gian (Trường hợp xấu nhất):**
  - `search`, `insert`, `delete`: $O(\log n)$ chặt chẽ (do $h < 1.44 \log_2(n + 2)$).
  - `range_query(low, high)`: $O(\log n + k)$ với $k$ là số khóa thỏa mãn.
- **Bộ nhớ phụ:** $O(1)$ cho `search`; $O(\log n)$ ngăn xếp đệ quy cho `insert`, `delete`, `range_query`.

</details>

---

# Phần 4: Bài tập Lập trình Cơ bản (Easy Level)

## Bài 01. Độ sâu Tối đa của Cây Nhị phân (Maximum Depth of Binary Tree)

- **Mức độ:** 🟢 Easy
- **Mã bài:** LeetCode 104 | GfG: Height of Binary Tree
- **Đường dẫn thực hành:** [LeetCode #104](https://leetcode.com/problems/maximum-depth-of-binary-tree/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/height-of-binary-tree/1)

### Mô tả bài toán
Cho nút gốc `root` của một cây nhị phân, hãy trả về **độ sâu tối đa** của nó.  
*(Lưu ý quy ước của LeetCode #104: Độ sâu tối đa ở bài này được định nghĩa là **số lượng nút** nằm trên đường đi dài nhất từ nút gốc xuống tới nút lá xa nhất — tức là cây rỗng trả về `0`, cây chỉ có 1 nút gốc trả về `1`, liên hệ với chiều cao theo cạnh bởi $\text{maxDepth} = h_{\text{edges}} + 1$).*

**Ví dụ:**
```text
Đầu vào: root = [3, 9, 20, None, None, 15, 7]
        3
       / \
      9  20
        /  \
       15   7
Đầu ra: 3 (đường đi 3 -> 20 -> 15 hoặc 3 -> 20 -> 7 gồm 3 nút)
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
- **Cách 1 (Đệ quy Chia để trị dưới lên – Bottom-up DFS):** Nếu `root is None` trả về `0`; ngược lại trả về `1 + max(maxDepth(root.left), maxDepth(root.right))`.
- **Cách 2 (BFS Theo tầng – Miễn nhiễm tràn đệ quy):** Đếm số tầng được quét qua bằng `collections.deque`.

```python
from collections import deque
from typing import Optional


def maxDepth(root: Optional[TreeNode]) -> int:
    """Cách 1: Đệ quy DFS dưới lên ngắn gọn."""
    if root is None:
        return 0
    return 1 + max(maxDepth(root.left), maxDepth(root.right))


def maxDepthBFS(root: Optional[TreeNode]) -> int:
    """Cách 2: Duyệt BFS đếm số tầng (an toàn với cây lệch cực sâu)."""
    if root is None:
        return 0
    depth = 0
    queue: deque[TreeNode] = deque([root])
    while queue:
        depth += 1
        for _ in range(len(queue)):
            node = queue.popleft()
            if node.left is not None:
                queue.append(node.left)
            if node.right is not None:
                queue.append(node.right)
    return depth
```

- **Độ phức tạp thời gian:** $T(n) = O(n)$ (thăm mỗi nút đúng 1 lần).
- **Bộ nhớ phụ:** $S(n) = O(h)$ cho DFS đệ quy; $S(n) = O(w)$ cho BFS.

</details>

---

## Bài 02. Đảo ngược Phản chiếu Cây Nhị phân (Invert Binary Tree)

- **Mức độ:** 🟢 Easy
- **Mã bài:** LeetCode 226 | GfG: Mirror Tree
- **Đường dẫn thực hành:** [LeetCode #226](https://leetcode.com/problems/invert-binary-tree/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/mirror-tree/1)

### Mô tả bài toán
Cho nút gốc `root` của một cây nhị phân, hãy lật đối xứng gương toàn bộ cây (hoán đổi cây con trái và cây con phải tại mọi nút) và trả về `root`.

**Ví dụ:**
```text
Trước khi đảo:             Sau khi đảo:
       4                         4
     /   \                     /   \
    2     7       ===>        7     2
   / \   / \                 / \   / \
  1   3 6   9               9   6 3   1
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
Tại mỗi nút khác `None`, ta hoán đổi hai tham chiếu `node.left, node.right = node.right, node.left` và thực hiện tương tự cho cả hai nhánh con (có thể viết đệ quy hoặc khử đệ quy bằng `stack`).

```python
from typing import List, Optional


def invertTree(root: Optional[TreeNode]) -> Optional[TreeNode]:
    """Đảo cây nhị phân bằng đệ quy."""
    if root is None:
        return None
    root.left, root.right = invertTree(root.right), invertTree(root.left)
    return root


def invertTreeIterative(root: Optional[TreeNode]) -> Optional[TreeNode]:
    """Đảo cây nhị phân bằng ngăn xếp tường minh (không lo tràn Call Stack)."""
    if root is None:
        return None
    stack: List[TreeNode] = [root]
    while stack:
        node = stack.pop()
        node.left, node.right = node.right, node.left
        if node.left is not None:
            stack.append(node.left)
        if node.right is not None:
            stack.append(node.right)
    return root
```

- **Độ phức tạp thời gian:** $T(n) = O(n)$.
- **Bộ nhớ phụ:** $S(n) = O(h)$.

</details>

---

## Bài 03. Kiểm tra Cây Đối xứng Gương (Symmetric Tree)

- **Mức độ:** 🟢 Easy
- **Mã bài:** LeetCode 101 | GfG: Symmetric Tree
- **Đường dẫn thực hành:** [LeetCode #101](https://leetcode.com/problems/symmetric-tree/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/symmetric-tree/1)

### Mô tả bài toán
Cho nút gốc `root` của một cây nhị phân, hãy kiểm tra xem cây có đối xứng gương quanh trục dọc đi qua nút gốc hay không.

**Ví dụ:**
```text
Đối xứng (True):           Không đối xứng (False):
        1                           1
      /   \                       /   \
     2     2                     2     2
    / \   / \                     \     \
   3   4 4   3                     3     3
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
Hai cây con gốc `t1` và `t2` là ảnh phản chiếu gương của nhau khi và chỉ khi:
1. Cả hai cùng là `None` (`True`), hoặc cả hai cùng khác `None` và có `t1.val == t2.val`.
2. **Nhánh ngoài đối xứng nhau:** `is_mirror(t1.left, t2.right)` là `True`.
3. **Nhánh trong đối xứng nhau:** `is_mirror(t1.right, t2.left)` là `True`.

```python
from typing import Optional


def isSymmetric(root: Optional[TreeNode]) -> bool:
    def is_mirror(t1: Optional[TreeNode], t2: Optional[TreeNode]) -> bool:
        if t1 is None and t2 is None:
            return True
        if t1 is None or t2 is None or t1.val != t2.val:
            return False
        return is_mirror(t1.left, t2.right) and is_mirror(t1.right, t2.left)

    return True if root is None else is_mirror(root.left, root.right)
```

- **Độ phức tạp thời gian:** $T(n) = O(n)$ (so khớp từng cặp nút đối xứng tối đa $n/2$ lần).
- **Bộ nhớ phụ:** $S(n) = O(h)$.

</details>

---

## Bài 04. Kiểm tra Cây Nhị phân Cân bằng Chiều cao (Balanced Binary Tree)

- **Mức độ:** 🟢 Easy
- **Mã bài:** LeetCode 110 | GfG: Check for Balanced Tree
- **Đường dẫn thực hành:** [LeetCode #110](https://leetcode.com/problems/balanced-binary-tree/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/check-for-balanced-tree/1)

### Mô tả bài toán
Một cây nhị phân được gọi là **cân bằng chiều cao** (*height-balanced* — điều kiện cấu trúc của cây AVL) nếu tại **mọi nút** trong cây, độ chênh lệch chiều cao giữa cây con trái và cây con phải của nút đó không vượt quá $1$. Cho `root`, hãy kiểm tra cây có cân bằng chiều cao hay không trong thời gian tối ưu **$O(n)$**.

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán: Tránh bẫy Top-Down $O(n^2)$
- **Cách ngây thơ (Top-Down):** Tại mỗi nút gọi lại hàm `height(left)` và `height(right)` độc lập sẽ tính lặp lại chiều cao nhiều lần, tốn $O(n \log n)$ hoặc $O(n^2)$.
- **Cách tối ưu $O(n)$ (Bottom-Up với Lính canh `-1`):** Viết hàm `check_height(node)` vừa tính chiều cao (đếm theo số nút từ `0` trở lên), vừa kiểm tra cân bằng từ lá ngược lên gốc. Ngay khi phát hiện một cây con không cân bằng (`abs(left_h - right_h) > 1`), hàm trả ngay mã lỗi **`-1`** và truyền thẳng `-1` ngược lên gốc (cắt tỉa sớm mà không tính tiếp!).

```python
from typing import Optional


def isBalanced(root: Optional[TreeNode]) -> bool:
    def check_height(node: Optional[TreeNode]) -> int:
        if node is None:
            return 0

        left_h = check_height(node.left)
        if left_h == -1:
            return -1  # Cắt tỉa sớm khi nhánh trái đã mất cân bằng

        right_h = check_height(node.right)
        if right_h == -1:
            return -1  # Cắt tỉa sớm khi nhánh phải đã mất cân bằng

        if abs(left_h - right_h) > 1:
            return -1  # Phát hiện mất cân bằng tại nút hiện tại

        return 1 + max(left_h, right_h)

    return check_height(root) != -1
```

- **Độ phức tạp thời gian:** $T(n) = O(n)$ (mỗi nút chỉ tính chiều cao tối đa đúng 1 lần).
- **Bộ nhớ phụ:** $S(n) = O(h)$.

</details>

---

## Bài 05. Đường kính của Cây Nhị phân (Diameter of Binary Tree)

- **Mức độ:** 🟢 Easy
- **Mã bài:** LeetCode 543 | GfG: Diameter of a Binary Tree
- **Đường dẫn thực hành:** [LeetCode #543](https://leetcode.com/problems/diameter-of-binary-tree/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/diameter-of-binary-tree/1)

### Mô tả bài toán
**Đường kính** (*diameter*) của một cây nhị phân là độ dài (tính bằng **số cạnh**) của đường đi đơn dài nhất giữa hai nút bất kỳ trong cây. Lưu ý: đường đi dài nhất này **có thể đi qua hoặc không đi qua nút gốc `root`**.

**Ví dụ:**
```text
          1
         / \
        2   3
       / \
      4   5
Đầu ra: 3 (đường đi dài nhất là [4 -> 2 -> 1 -> 3] hoặc [5 -> 2 -> 1 -> 3] gồm 3 cạnh)
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
Mọi đường đi đơn trên cây đều có duy nhất một **nút đỉnh cao nhất** $u$ (tổ tiên chung thấp nhất của hai đầu mút đường đi). Đường đi dài nhất lấy $u$ làm đỉnh uốn chính là tổng độ dài nhánh sâu nhất đi xuống bên trái `u.left` cộng với độ dài nhánh sâu nhất đi xuống bên phải `u.right`!
- Gọi `depth(node)` là số nút trên nhánh dài nhất từ `node` xuống lá (`depth(None) = 0`, `depth(leaf) = 1`).
- Khi đó, số cạnh từ `node` đi qua con trái xuống lá sâu nhất bên trái đúng bằng `left_d = depth(node.left)`, và bên phải đúng bằng `right_d = depth(node.right)`.
- Tại mỗi nút trong quá trình duyệt hậu thứ tự, ta cập nhật `max_diameter = max(max_diameter, left_d + right_d)`.

```python
from typing import Optional


def diameterOfBinaryTree(root: Optional[TreeNode]) -> int:
    max_diameter = 0

    def depth(node: Optional[TreeNode]) -> int:
        nonlocal max_diameter
        if node is None:
            return 0
        left_d = depth(node.left)
        right_d = depth(node.right)
        # Số cạnh của đường đi dài nhất uốn qua node là left_d + right_d
        max_diameter = max(max_diameter, left_d + right_d)
        return 1 + max(left_d, right_d)

    depth(root)
    return max_diameter
```

- **Độ phức tạp thời gian:** $T(n) = O(n)$.
- **Bộ nhớ phụ:** $S(n) = O(h)$.

</details>

---

## Bài 06. Tổng các Khóa trong Khoảng trên BST có Cắt tỉa Nhánh (Range Sum of BST)

- **Mức độ:** 🟢 Easy
- **Mã bài:** LeetCode 938 | GfG: Range Sum of BST
- **Đường dẫn thực hành:** [LeetCode #938](https://leetcode.com/problems/range-sum-of-bst/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/range-sum-of-bst/1)

### Mô tả bài toán
Cho nút gốc `root` của một Cây Tìm kiếm Nhị phân (BST) và hai số nguyên `low`, `high`. Hãy tính tổng giá trị của tất cả các nút có khóa nằm trong đoạn đóng `[low, high]`. Yêu cầu khai thác bất biến BST để **cắt tỉa các cây con nằm ngoài khoảng**.

**Ví dụ:**
```text
Đầu vào: root = [10, 5, 15, 3, 7, None, 18], low = 7, high = 15
Đầu ra:  32 (các khóa nằm trong [7, 15] là 7 + 10 + 15 = 32; nhánh trái của 5 là 3 và nhánh phải của 15 là 18 bị cắt tỉa!)
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán cắt tỉa nhánh (Branch Pruning)
Đứng tại một nút `node`:
1. Nếu `node.val < low`: Toàn bộ cây con trái của `node` đều nhỏ hơn `node.val < low`, chắc chắn không chứa phần tử hợp lệ nào $\implies$ **bỏ qua hoàn toàn `node.left`**, chỉ xét `node.right`.
2. Nếu `node.val > high`: Toàn bộ cây con phải của `node` đều lớn hơn `node.val > high` $\implies$ **bỏ qua hoàn toàn `node.right`**, chỉ xét `node.left`.
3. Nếu `low <= node.val <= high`: Cộng `node.val` vào tổng và tiếp tục tìm ở cả hai nhánh.

```python
from typing import List, Optional


def rangeSumBST(root: Optional[TreeNode], low: int, high: int) -> int:
    """Phiên bản đệ quy có cắt tỉa nhánh BST."""
    if root is None:
        return 0
    if root.val < low:
        return rangeSumBST(root.right, low, high)
    if root.val > high:
        return rangeSumBST(root.left, low, high)
    return (
        root.val
        + rangeSumBST(root.left, low, high)
        + rangeSumBST(root.right, low, high)
    )


def rangeSumBSTIterative(root: Optional[TreeNode], low: int, high: int) -> int:
    """Phiên bản khử đệ quy dùng stack."""
    total = 0
    stack: List[Optional[TreeNode]] = [root]
    while stack:
        node = stack.pop()
        if node is None:
            continue
        if low <= node.val <= high:
            total += node.val
        if node.val > low:
            stack.append(node.left)
        if node.val < high:
            stack.append(node.right)
    return total
```

- **Độ phức tạp thời gian:** $O(h + k)$ — đạt $O(\log n + k)$ trên BST cân bằng (xấu nhất $O(n)$ khi toàn bộ cây nằm trong khoảng).
- **Bộ nhớ phụ:** $S(n) = O(h)$.

</details>

---

# Phần 5: Bài tập Lập trình Trung bình (Medium Level)

## Bài 07. Kiểm tra Tính Hợp lệ Toàn cục của Cây BST (Validate Binary Search Tree)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 98 | GfG: Check for BST
- **Đường dẫn thực hành:** [LeetCode #98](https://leetcode.com/problems/validate-binary-search-tree/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/check-for-bst/1)

### Mô tả bài toán
Cho nút gốc `root` của một cây nhị phân, hãy xác định xem nó có phải là một **Cây Tìm kiếm Nhị phân (BST) hợp lệ** hay không:
- Cây con bên trái của mọi nút chỉ chứa các khóa **nhỏ hơn nghiêm ngặt** khóa của nút đó.
- Cây con bên phải của mọi nút chỉ chứa các khóa **lớn hơn nghiêm ngặt** khóa của nút đó.
- Cả hai cây con trái và phải cũng phải là các BST hợp lệ.

**Ví dụ bẫy kinh điển:**
```text
        10
       /  \
      5    15
          /  \
         6   20
Đầu ra: False (nút 6 < 15 đúng cục bộ, nhưng 6 nằm bên nhánh phải của gốc 10 mà 6 < 10 nên sai toàn cục!)
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
Ta có hai phương pháp chuẩn mực $O(n)$:
1. **Lan truyền Khoảng Mở `(low, high)` (Top-Down DFS):** Gốc ban đầu được phép nhận giá trị trong `(-inf, +inf)`. Khi đi sang con trái của `node`, cận trên bị siết lại thành `(low, node.val)`. Khi đi sang con phải của `node`, cận dưới bị nâng lên thành `(node.val, high)`. Nếu tại bất kỳ nút nào điều kiện `low < node.val < high` bị vi phạm $\implies$ trả về `False`.
2. **Duyệt Trung thứ tự Tăng dần Nghiêm ngặt (Iterative In-order):** Dãy In-order của một BST hợp lệ phải tăng dần nghiêm ngặt (`prev_val < curr.val`).

```python
import math
from typing import List, Optional


def isValidBST(root: Optional[TreeNode]) -> bool:
    """Cách 1: Lan truyền khoảng giới hạn mở (low, high)."""

    def validate(node: Optional[TreeNode], low: float, high: float) -> bool:
        if node is None:
            return True
        if not (low < node.val < high):
            return False
        return validate(node.left, low, node.val) and validate(
            node.right, node.val, high
        )

    return validate(root, -math.inf, math.inf)


def isValidBSTInorder(root: Optional[TreeNode]) -> bool:
    """Cách 2: Duyệt In-order khử đệ quy kiểm tra tính tăng dần nghiêm ngặt."""
    stack: List[TreeNode] = []
    curr = root
    prev_val = -math.inf

    while curr is not None or stack:
        while curr is not None:
            stack.append(curr)
            curr = curr.left
        curr = stack.pop()
        if curr.val <= prev_val:
            return False
        prev_val = curr.val
        curr = curr.right

    return True
```

- **Độ phức tạp thời gian:** $T(n) = O(n)$.
- **Bộ nhớ phụ:** $S(n) = O(h)$.

</details>

---

## Bài 08. Tìm Phần tử Nhỏ thứ $k$ trong BST (Kth Smallest Element in a BST)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 230 | GfG: k-th Smallest in BST
- **Đường dẫn thực hành:** [LeetCode #230](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/find-k-th-smallest-element-in-bst/1)

### Mô tả bài toán
Cho nút gốc `root` của một Cây Tìm kiếm Nhị phân (BST) và một số nguyên dương `k` ($1 \le k \le n$), hãy trả về giá trị nhỏ thứ `k` (1-indexed) trong tất cả các nút của cây mà **không cần trải phẳng toàn bộ $n$ phần tử ra mảng**.

**Ví dụ:**
```text
Đầu vào: root = [5, 3, 6, 2, 4, None, None, 1], k = 3
Đầu ra:  3 (thứ tự tăng dần các khóa là 1, 2, 3, 4, 5, 6 -> phần tử thứ 3 là 3)
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
Phép duyệt **In-order khử đệ quy dùng `stack`** thăm các nút của BST theo đúng thứ tự từ nhỏ nhất đến lớn nhất. Thay vì duyệt hết cả cây mất $\Theta(n)$, ta giảm biến đếm `k -= 1` mỗi khi `pop()` một nút khỏi ngăn xếp và **dừng ngay lập tức** khi `k == 0`!
- *(Mở rộng thiết kế hệ thống – Follow-up của LeetCode:* Nếu BST bị chèn/xóa liên tục và truy vấn `kthSmallest` được gọi hàng triệu lần, ta mở rộng cấu trúc `TreeNode` lưu thêm `subtree_size` — kích thước cây con — giống Order-Statistic AVL Tree để tìm phần tử nhỏ thứ $k$ chỉ trong **$O(\log n)$** thời gian!).

```python
from typing import List, Optional


def kthSmallest(root: Optional[TreeNode], k: int) -> int:
    stack: List[TreeNode] = []
    curr = root

    while curr is not None or stack:
        while curr is not None:
            stack.append(curr)
            curr = curr.left

        curr = stack.pop()
        k -= 1
        if k == 0:
            return curr.val

        curr = curr.right

    raise ValueError("Giá trị k vượt quá số lượng nút trong cây")
```

- **Độ phức tạp thời gian:** $T(n) = O(h + k)$ — chỉ mất $O(\log n + k)$ trên cây cân bằng (không cần duyệt hết $n$ nút).
- **Bộ nhớ phụ:** $S(n) = O(h)$.

</details>

---

## Bài 09. Tổ tiên Chung Thấp nhất trên BST & Cây Nhị phân Tổng quát (Lowest Common Ancestor)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 235 (BST) & LeetCode 236 (Binary Tree) | GfG: LCA in a BST & Binary Tree
- **Đường dẫn thực hành:**
  - [LeetCode #235 – Lowest Common Ancestor of a Binary Search Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/)
  - [LeetCode #236 – Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/)

### Mô tả bài toán
Cho hai nút `p` và `q` tồn tại trong cây có gốc `root`. **Tổ tiên chung thấp nhất (LCA)** của `p` và `q` là nút sâu nhất trong cây nhận cả `p` và `q` làm hậu duệ (một nút được tính là hậu duệ của chính nó). Hãy cài đặt thuật toán tìm LCA trong hai bài toán:
1. **Trên Cây Tìm kiếm Nhị phân (BST – LeetCode #235):** Đạt thời gian $O(h)$ và bộ nhớ phụ $O(1)$.
2. **Trên Cây Nhị phân Tổng quát bất kỳ (Binary Tree – LeetCode #236):** Không có thứ tự khóa và không có con trỏ `parent`, đạt thời gian $O(n)$.

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích hai thuật toán
1. **Trên BST (#235 – Điểm Rẽ nhánh / Split Point):** Đi từ `root` xuống:
   - Nếu cả `p.val` và `q.val` cùng nhỏ hơn `curr.val` $\implies$ LCA chắc chắn nằm bên nhánh trái (`curr = curr.left`).
   - Nếu cả `p.val` và `q.val` cùng lớn hơn `curr.val` $\implies$ LCA chắc chắn nằm bên nhánh phải (`curr = curr.right`).
   - Khoảnh khắc đầu tiên `p` và `q` tách sang hai phía của `curr` (hoặc một trong hai trùng với `curr`), `curr` chính là LCA!
2. **Trên Cây Nhị phân Tổng quát (#236 – Đệ quy Hậu thứ tự):**
   - Cơ sở: nếu `root is None` hoặc `root is p` hoặc `root is q`, trả về `root`.
   - Tìm đệ quy ở nhánh trái (`left_hit`) và nhánh phải (`right_hit`).
   - Nếu **cả hai** `left_hit` và `right_hit` đều khác `None` (mỗi nhánh chứa 1 nút mục tiêu), thì `root` hiện tại chính là điểm hội tụ thấp nhất (LCA)! Ngược lại, trả về nhánh nào khác `None`.

```python
from typing import Optional


def lowestCommonAncestorBST(
    root: Optional[TreeNode], p: TreeNode, q: TreeNode
) -> Optional[TreeNode]:
    """LeetCode #235: Tìm LCA trên BST trong O(h) thời gian và O(1) bộ nhớ phụ."""
    curr = root
    while curr is not None:
        if p.val < curr.val and q.val < curr.val:
            curr = curr.left
        elif p.val > curr.val and q.val > curr.val:
            curr = curr.right
        else:
            return curr
    return None


def lowestCommonAncestorBT(
    root: Optional[TreeNode], p: TreeNode, q: TreeNode
) -> Optional[TreeNode]:
    """LeetCode #236: Tìm LCA trên Cây nhị phân tổng quát bất kỳ trong O(n) thời gian."""
    if root is None or root is p or root is q:
        return root

    left_hit = lowestCommonAncestorBT(root.left, p, q)
    right_hit = lowestCommonAncestorBT(root.right, p, q)

    if left_hit is not None and right_hit is not None:
        return root
    return left_hit if left_hit is not None else right_hit
```

- **Độ phức tạp:**
  - Trên BST (#235): $T(n) = O(h)$, $S(n) = O(1)$.
  - Trên Binary Tree (#236): $T(n) = O(n)$, $S(n) = O(h)$.

</details>

---

## Bài 10. Dựng Cây Nhị phân từ Dãy Preorder và Inorder trong $O(n)$ (Construct Binary Tree)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 105 | GfG: Construct Tree from Inorder & Preorder
- **Đường dẫn thực hành:** [LeetCode #105](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/construct-tree-1/1)

### Mô tả bài toán
Cho hai mảng số nguyên `preorder` và `inorder` biểu diễn kết quả duyệt tiền thứ tự và trung thứ tự của cùng một cây nhị phân có các giá trị đôi một phân biệt. Hãy khôi phục cây nhị phân đó và trả về nút gốc trong thời gian tối ưu **$O(n)$**.

**Ví dụ:**
```text
Đầu vào: preorder = [3, 9, 20, 15, 7], inorder = [9, 3, 15, 20, 7]
Đầu ra:  Cây có gốc 3, con trái 9, con phải 20 (con trái 15, con phải 7)
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán $O(n)$ với Hash Map & Con trỏ Preorder
Như đã chứng minh tại **Bài T1**, để đạt thời gian tuyến tính $O(n)$:
1. Xây dựng từ điển ánh xạ `inorder_map = {val: idx for idx, val in enumerate(inorder)}` để định vị vị trí gốc trong dãy `inorder` trong $O(1)$.
2. Duy trì một chỉ số `pre_idx` tiến tuần tự từ $0 \to n - 1$ trên mảng `preorder`. Vì phép đệ quy dựng **cây con trái trước rồi mới dựng cây con phải**, thứ tự tiêu thụ `preorder[pre_idx]` khớp tuyệt đối với cấu trúc Pre-order ($N \to L \to R$) mà không cần cắt lát mảng!

```python
from typing import List, Optional


def buildTree(preorder: List[int], inorder: List[int]) -> Optional[TreeNode]:
    inorder_map = {val: idx for idx, val in enumerate(inorder)}
    pre_idx = 0

    def construct(in_left: int, in_right: int) -> Optional[TreeNode]:
        nonlocal pre_idx
        if in_left > in_right:
            return None

        root_val = preorder[pre_idx]
        pre_idx += 1
        root = TreeNode(root_val)

        mid = inorder_map[root_val]
        # Bắt buộc dựng nhánh trái trước vì pre_idx đang đi theo thứ tự Root -> Left -> Right
        root.left = construct(in_left, mid - 1)
        root.right = construct(mid + 1, in_right)
        return root

    return construct(0, len(inorder) - 1)
```

- **Độ phức tạp thời gian:** $T(n) = \Theta(n)$.
- **Bộ nhớ phụ:** $S(n) = \Theta(n)$ cho bảng băm `inorder_map` (cộng $O(h)$ ngăn xếp đệ quy).

</details>

---

## Bài 11. Góc nhìn Bên phải & Duyệt Tầng Zíc-zắc (Right Side View & Zigzag Level Order)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 199 & LeetCode 103 | GfG: Right View of Binary Tree & ZigZag Tree Traversal
- **Đường dẫn thực hành:**
  - [LeetCode #199 – Binary Tree Right Side View](https://leetcode.com/problems/binary-tree-right-side-view/)
  - [LeetCode #103 – Binary Tree Zigzag Level Order Traversal](https://leetcode.com/problems/binary-tree-zigzag-level-order-traversal/)
  - [GeeksforGeeks – Right View of Binary Tree](https://www.geeksforgeeks.org/problems/right-view-of-binary-tree/1)

### Mô tả bài toán
Cho nút gốc `root` của một cây nhị phân, hãy vận dụng kỹ thuật BFS phân tách từng tầng để giải hai bài toán kinh điển:
1. `rightSideView(root)` (LeetCode #199): Tưởng tượng bạn đứng nhìn cây từ phía bên phải, hãy trả về danh sách giá trị các nút bạn nhìn thấy theo thứ tự từ đỉnh xuống đáy. *(Chú ý bẫy thường gặp: không phải chỉ đi dọc nhánh `root.right`, vì nếu nhánh trái sâu hơn nhánh phải thì các nút dưới sâu của nhánh trái vẫn lộ ra ở góc nhìn bên phải!).*
2. `zigzagLevelOrder(root)` (LeetCode #103): Duyệt cây theo dạng đường zíc-zắc — tầng 0 từ trái sang phải, tầng 1 từ phải sang trái, tầng 2 từ trái sang phải, luân phiên liên tục.

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
- **`rightSideView`:** Khi duyệt BFS từng tầng có kích thước `level_size`, nút cuối cùng của tầng đó (`i == level_size - 1`) chính là nút cực phải che khuất toàn bộ các nút còn lại cùng tầng!
- **`zigzagLevelOrder`:** Vẫn giữ nguyên thứ tự duyệt BFS chuẩn trong `queue`, nhưng dùng một hàng đợi hai đầu `level_deque = deque()` để hứng giá trị của tầng hiện tại: nếu chiều thuận (`left_to_right == True`) thì `level_deque.append(node.val)`, nếu chiều ngược thì `level_deque.appendleft(node.val)` trong $O(1)$ mà không cần lật mảng sau đó!

```python
from collections import deque
from typing import List, Optional


def rightSideView(root: Optional[TreeNode]) -> List[int]:
    """LeetCode #199: Thu nhận nút cực phải của mỗi tầng bằng BFS."""
    if root is None:
        return []
    view: List[int] = []
    queue: deque[TreeNode] = deque([root])

    while queue:
        level_size = len(queue)
        for i in range(level_size):
            node = queue.popleft()
            if i == level_size - 1:
                view.append(node.val)
            if node.left is not None:
                queue.append(node.left)
            if node.right is not None:
                queue.append(node.right)
    return view


def zigzagLevelOrder(root: Optional[TreeNode]) -> List[List[int]]:
    """LeetCode #103: Duyệt tầng zíc-zắc dùng deque chèn hai đầu O(1)."""
    if root is None:
        return []
    result: List[List[int]] = []
    queue: deque[TreeNode] = deque([root])
    left_to_right = True

    while queue:
        level_deque: deque[int] = deque()
        for _ in range(len(queue)):
            node = queue.popleft()
            if left_to_right:
                level_deque.append(node.val)
            else:
                level_deque.appendleft(node.val)

            if node.left is not None:
                queue.append(node.left)
            if node.right is not None:
                queue.append(node.right)

        result.append(list(level_deque))
        left_to_right = not left_to_right

    return result
```

- **Độ phức tạp thời gian:** $T(n) = \Theta(n)$ cho cả hai hàm.
- **Bộ nhớ phụ:** $S(n) = O(w) \le O(n)$ cho hàng đợi BFS.

</details>

---

## Bài 12. Tái cân bằng Cây Tìm kiếm Nhị phân (Balance a Binary Search Tree)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 1382 | GfG: Normal BST to Balanced BST
- **Đường dẫn thực hành:** [LeetCode #1382](https://leetcode.com/problems/balance-a-binary-search-tree/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/normal-bst-to-balanced-bst/1)

### Mô tả bài toán
Cho nút gốc `root` của một Cây Tìm kiếm Nhị phân (BST) bất kỳ (có thể đang bị lệch hoặc suy biến thành chuỗi chiều cao $O(n)$). Hãy trả về một **BST cân bằng chiều cao** chứa đúng tập các giá trị khóa ban đầu (tại mọi nút, chiều cao hai cây con chênh nhau không quá $1$).

**Ví dụ:**
```text
Đầu vào (BST lệch phải, h = 3):       Đầu ra (BST cân bằng tối ưu, h = 2):
  1                                           2
   \                                         / \
    2                    ===>               1   3
     \                                           \
      3                                           4
       \
        4
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán 2 Pha $O(n)$ (In-order + Chia để trị)
Khi cần tái cân bằng tĩnh (*static bulk rebalancing*) toàn bộ một cây BST có sẵn:
- **Pha 1 (Trải phẳng In-order – $\Theta(n)$):** Duyệt In-order (khử đệ quy bằng `stack` để an toàn tuyệt đối ngay cả khi cây đầu vào lệch $10^5$ nút!) nhằm thu được danh sách các đối tượng `TreeNode` đã nằm sẵn theo thứ tự khóa tăng dần `sorted_nodes`.
- **Pha 2 (Chia để trị chọn Trung vị – $\Theta(n)$):** Với đoạn `sorted_nodes[left..right]`, chọn phần tử chính giữa `mid = (left + right) // 2` làm gốc. Gán đệ quy nửa trái `[left..mid-1]` làm cây con trái và nửa phải `[mid+1..right]` làm cây con phải. Vì số nút hai bên luôn chênh lệch tối đa $1$, cây thu được có chiều cao tối thiểu lý thuyết $h = \lfloor \log_2 n \rfloor$ và tái sử dụng ngay các đối tượng `TreeNode` cũ mà không cần cấp phát nút mới!

```python
from typing import List, Optional


def balanceBST(root: Optional[TreeNode]) -> Optional[TreeNode]:
    if root is None:
        return None

    # Pha 1: Thu thập danh sách nút theo thứ tự In-order tăng dần (khử đệ quy an toàn)
    sorted_nodes: List[TreeNode] = []
    stack: List[TreeNode] = []
    curr: Optional[TreeNode] = root
    while curr is not None or stack:
        while curr is not None:
            stack.append(curr)
            curr = curr.left
        curr = stack.pop()
        sorted_nodes.append(curr)
        curr = curr.right

    # Pha 2: Chia để trị dựng lại BST cân bằng chiều cao tối thiểu
    def build_balanced(left: int, right: int) -> Optional[TreeNode]:
        if left > right:
            return None
        mid = (left + right) // 2
        node = sorted_nodes[mid]
        node.left = build_balanced(left, mid - 1)
        node.right = build_balanced(mid + 1, right)
        return node

    return build_balanced(0, len(sorted_nodes) - 1)
```

- **Độ phức tạp thời gian:** $T(n) = \Theta(n)$ (Pha 1 mất $\Theta(n)$, Pha 2 mất $\Theta(n)$).
- **Bộ nhớ phụ:** $S(n) = \Theta(n)$ cho mảng tham chiếu `sorted_nodes` (ngăn xếp đệ quy của Pha 2 chỉ sâu tối đa $\lfloor \log_2 n \rfloor + 1 = O(\log n)$).

</details>

---

> © 2026 TS. Vũ Đức Minh – Khoa Khoa học Dữ liệu & Trí tuệ Nhân tạo, Trường Đại học Kinh tế Quốc dân (NEU).
