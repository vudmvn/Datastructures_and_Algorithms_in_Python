# Part 09: Đồ thị và các Thuật toán Đồ thị Cốt lõi (Graphs & Core Graph Algorithms)

**Cập nhật lần cuối:** 19 tháng 12 năm 2026

> **Học phần:** Cấu trúc dữ liệu và Giải thuật với Python (DSAI1002)  
> **Chương trình đào tạo:** Khoa học Dữ liệu trong Tài chính và Thương mại điện tử (DSFE)  
> **Giảng viên:** TS. Vũ Đức Minh (`minhvd@neu.edu.vn`) – Trường Đại học Kinh tế Quốc dân (NEU)

---

## 1. Mục tiêu học tập & Mô hình Toán học của Đồ thị $G = (V, E)$

### 1.1. Mục tiêu học tập

Các cấu trúc dữ liệu tuyến tính (*linear data structures* như mảng, danh sách liên kết, ngăn xếp, hàng đợi) mô hình hóa quan hệ tuần tự $1\text{–}1$, trong khi các cấu trúc phân cấp (*hierarchical structures* như cây, heap) mô hình hóa quan hệ cha–con $1\text{–}k$ nghiêm ngặt không có chu trình. Tuy nhiên, phần lớn các hệ sinh thái kinh tế, tài chính và nền tảng số trong thực tế đều vận hành dựa trên các tương tác **nhiều–nhiều** (*many-to-many*) tùy ý. **Đồ thị (*Graph*)** tổng quát hóa cả danh sách liên kết lẫn cây thành một mô hình toán học vạn năng cho mọi quan hệ cặp đôi (*pairwise relationships*).

Sau khi hoàn thành bài giảng này, sinh viên có thể:

- Mô hình hóa các bài toán mạng lưới thực tế dưới dạng đồ thị $G = (V, E)$ và vận dụng các bất biến nền tảng như **Bổ đề Bắt tay (*Handshaking Lemma*)**.
- Phân tích đánh đổi chi phí bộ nhớ và thời gian giữa ba phương pháp biểu diễn đồ thị: **Ma trận kề (*Adjacency Matrix*)**, **Danh sách kề (*Adjacency List*)** và **Danh sách cạnh (*Edge List*)** trên đồ thị thưa (*sparse*) và đồ thị dày (*dense*).
- Cài đặt thành thạo hai thuật toán duyệt đồ thị **Tìm kiếm theo chiều rộng (*Breadth-First Search – BFS*)** và **Tìm kiếm theo chiều sâu (*Depth-First Search – DFS*)** với độ phức tạp $O(|V| + |E|)$ để giải bài toán đường đi ngắn nhất không trọng số, tìm thành phần liên thông, kiểm tra đồ thị hai phía (*bipartiteness*) và phát hiện chu trình trên cả đồ thị vô hướng lẫn có hướng.
- Lập lịch các tác vụ phụ thuộc trên **Đồ thị có hướng không chu trình (*Directed Acyclic Graph – DAG*)** bằng **Thuật toán Bậc vào của Kahn (*Kahn's In-Degree Algorithm*)** và **Đảo ngược thứ tự hậu thứ tự DFS (*DFS Post-Order Reversal*)**.
- Tự cài đặt từ đầu (*from scratch*) cấu trúc **Các tập hợp rời nhau (*Disjoint Set Union / Union-Find*)** kết hợp Nén đường đi (*Path Compression*) và Hợp theo hạng (*Union by Rank*) đạt $O(\alpha(|V|))$ khấu hao, từ đó triển khai thuật toán **Kruskal** và **Prim** tìm **Cây khung nhỏ nhất (*Minimum Spanning Tree – MST*)**.
- Nắm vững nguyên lý **Nới lỏng cạnh (*Edge Relaxation*)** để giải bài toán **Đường đi ngắn nhất từ một nguồn (*Single-Source Shortest Paths – SSSP*)** bằng **Thuật toán Dijkstra** ($O((|V| + |E|) \log |V|)$) và **Thuật toán Bellman-Ford** ($O(|V| \cdot |E|)$), chứng minh bằng phản ví dụ vì sao cạnh trọng số âm phá vỡ bất biến tham lam của Dijkstra và phát hiện chu trình âm (*negative-weight cycle*).
- Thiết kế và lập trình ứng dụng thực tiễn trong Tài chính & Thương mại điện tử: **Định tuyến chuỗi cung ứng chi phí tối thiểu** và **Phát hiện kinh doanh chênh lệch tỷ giá ngoại hối (*FX Currency Arbitrage Detection*)**.

---

### 1.2. Các mạng lưới thực tế trong Tài chính, Thương mại điện tử và Máy tính

| Lĩnh vực ứng dụng | Tập đỉnh ($V$) | Tập cạnh ($E$) | Loại đồ thị & Bài toán thuật toán cốt lõi |
|---|---|---|---|
| **Thanh toán bù trừ liên ngân hàng** | Ngân hàng thương mại & trung tâm bù trừ | Giao dịch chuyển khoản / hạn mức tín dụng | Đồ thị có hướng có trọng số; định tuyến thanh khoản & đánh giá rủi ro lây lan hệ thống |
| **Thị trường Ngoại hối (*FX Market*)** | Các đồng tiền (`USD`, `EUR`, `GBP`, `JPY`, `VND`) | Tỷ giá quy đổi $R_{u \to v}$ | Đồ thị đầy đủ có hướng có trọng số; phát hiện chu trình âm để tìm cơ hội *arbitrage* |
| **Hệ thống Gợi ý Thương mại điện tử** | Tập khách hàng $U$ và tập sản phẩm $P$ | Lượt mua, nhấp chuột hoặc điểm đánh giá | **Đồ thị hai phía (*Bipartite Graph*)** có trọng số ($V = U \cup P$); lọc cộng tác |
| **Logistics & Chuỗi cung ứng** | Cảng biển, kho trung chuyển, trạm giao nhận | Tuyến vận tải kèm chi phí / thời gian vận chuyển | Đồ thị có hướng có trọng số; định tuyến chi phí tối thiểu (Dijkstra) & thiết kế mạng (MST) |
| **Pipeline dữ liệu & Kế hoạch học tập** | Tác vụ ETL, gói phần mềm, học phần đại học | Ràng buộc tiên quyết ($u \to v$) | **Đồ thị có hướng không chu trình (DAG)**; sắp xếp thứ tự thực thi hợp lệ (*Topological Sort*) |

---

### 1.3. Định nghĩa Toán học và Hệ thống Thuật ngữ Cốt lõi

Một **đồ thị (*graph*)** là một cặp có thứ tự $G = (V, E)$, trong đó:
- $V$ là tập hợp hữu hạn, khác rỗng các **đỉnh (*vertices* / *nodes*)**, đại diện cho các thực thể.
- $E$ là tập hợp các **cạnh (*edges*)** hoặc **cung (*arcs* / *links*)**, đại diện cho mối liên kết cặp đôi giữa các đỉnh.

> **Quy ước ký hiệu tiệm cận:** Trong phân tích độ phức tạp, $|V|$ là số lượng đỉnh và $|E|$ là số lượng cạnh. Khi viết $O(|V| + |E|)$, cần nhớ rằng thuật toán tối thiểu vẫn phải duyệt qua các đỉnh cô lập ngay cả khi $|E| = 0$.

#### 1. Đồ thị vô hướng (*Undirected Graph*) vs. Đồ thị có hướng (*Directed Graph / Digraph*)
- **Đồ thị vô hướng:** Mỗi cạnh là một cặp không thứ tự $\{u, v\} \in E$ ($u \neq v$). Quan hệ mang tính đối xứng hai chiều: nếu $u$ kề với $v$ thì $v$ cũng kề với $u$.
- **Đồ thị có hướng (*Digraph*):** Mỗi cạnh là một cặp có thứ tự $(u, v) \in E$, ký hiệu $u \to v$, đi từ **đỉnh gốc (*tail*)** $u$ tới **đỉnh ngọn (*head*)** $v$. Sự tồn tại của $(u, v) \in E$ không suy ra $(v, u) \in E$.

```text
Đồ thị vô hướng (Undirected):       Đồ thị có hướng (Digraph):
    (A) ------- (B)                     (A) ------> (B)
     | \         |                       ^ \         |
     |   \       |                       |   v       v
    (C)   \---- (D)                     (C) <------ (D)
```

#### 2. Đồ thị có trọng số (*Weighted*) vs. Không trọng số (*Unweighted*)
- **Đồ thị không trọng số:** Các cạnh chỉ biểu thị sự tồn tại hay vắng mặt của kết nối (ngầm định chi phí đơn vị $w(e) = 1$).
- **Đồ thị có trọng số:** Đi kèm hàm trọng số $w: E \to \mathbb{R}$ gán một giá trị số thực $w(u, v)$ (chi phí, khoảng cách, độ trễ, dung lượng hoặc lợi suất logarit) cho mỗi cạnh.

#### 3. Đơn đồ thị (*Simple Graph*) vs. Đa đồ thị (*Multigraph*)
- **Đơn đồ thị (*Simple Graph*):** **Không có khuyên (*self-loop*)** dạng $(u, u)$ và **không có cạnh bội / cạnh song song (*parallel / multiple edges*)** nối cùng một cặp đỉnh theo cùng một chiều.
  - Số cạnh tối đa của đơn đồ thị vô hướng: $|E| \le \binom{|V|}{2} = \frac{|V|(|V| - 1)}{2}$.
  - Số cạnh tối đa của đơn đồ thị có hướng: $|E| \le |V|(|V| - 1)$.
- **Đa đồ thị (*Multigraph*):** Cho phép nhiều cạnh song song giữa cùng một cặp đỉnh và/hoặc khuyên (ví dụ: nhiều chuyến bay hoặc nhiều giao dịch chuyển tiền giữa cùng hai ngân hàng). Trừ khi nêu rõ khác đi, các thuật toán trong học phần này mặc định xét **đơn đồ thị**.

#### 4. Bậc (*Degree*), Bậc vào (*In-degree*), Bậc ra (*Out-degree*) và Bổ đề Bắt tay (*Handshaking Lemma*)
- Trong **đồ thị vô hướng**, **bậc (*degree*)** $\deg(v)$ của đỉnh $v$ là số cạnh liên thuộc với $v$ (nếu có khuyên thì mỗi khuyên đóng góp $2$ vào bậc).
- **Bổ đề Bắt tay (*Handshaking Lemma* – Đồ thị vô hướng):** Mỗi cạnh vô hướng $\{u, v\}$ đóng góp $+1$ vào $\deg(u)$ và $+1$ vào $\deg(v)$. Lấy tổng trên toàn bộ tập đỉnh sẽ đếm mỗi cạnh đúng hai lần:

$$\sum_{v \in V} \deg(v) = 2|E|$$

  *Hệ quả:* Trong mọi đồ thị vô hướng, số lượng đỉnh có **bậc lẻ** luôn luôn là một số chẵn.
- Trong **đồ thị có hướng**, mỗi đỉnh $v$ có:
  - **Bậc vào (*In-degree*)** $\deg^-(v)$: số cung đi vào $v$, tức các cung dạng $(u, v) \in E$.
  - **Bậc ra (*Out-degree*)** $\deg^+(v)$: số cung đi ra khỏi $v$, tức các cung dạng $(v, w) \in E$.
  - **Đồng nhất thức Bắt tay có hướng:**

$$\sum_{v \in V} \deg^-(v) = \sum_{v \in V} \deg^+(v) = |E|$$

#### 5. Đường đi (*Path*), Đường đi đơn (*Simple Path*) và Chu trình (*Cycle*)
- **Đường đi (*Path*):** Dãy các đỉnh $P = \langle v_0, v_1, \dots, v_k \rangle$ sao cho $(v_{i-1}, v_i) \in E$ với mọi $1 \le i \le k$. **Độ dài (*length*)** của đường đi trên đồ thị không trọng số là số cạnh $k$; trên đồ thị có trọng số, **trọng số đường đi** là $w(P) = \sum_{i=1}^{k} w(v_{i-1}, v_i)$.
- **Đường đi đơn (*Simple Path*):** Đường đi mà tất cả các đỉnh $v_0, v_1, \dots, v_k$ đôi một phân biệt.
- **Chu trình (*Cycle*):** Đường đi $\langle v_0, v_1, \dots, v_k \rangle$ ($k \ge 1$) khép kín với $v_0 = v_k$ (trên đơn đồ thị vô hướng, yêu cầu $k \ge 3$ và $v_0, \dots, v_{k-1}$ đôi một phân biệt để việc đi qua lại trên cùng một cạnh $u - v - u$ không bị tính là chu trình). Đồ thị không chứa chu trình nào được gọi là **không chu trình (*acyclic*)**.

#### 6. Tính liên thông: Thành phần liên thông (*CC*) & Thành phần liên thông mạnh (*SCC*)
- **Liên thông vô hướng:** Đồ thị vô hướng gọi là **liên thông (*connected*)** nếu tồn tại đường đi giữa mọi cặp đỉnh $u, v \in V$. Nếu không, tập đỉnh $V$ phân hoạch duy nhất thành các đồ thị con liên thông cực đại gọi là các **Thành phần liên thông (*Connected Components*)**.
- **Liên thông mạnh có hướng:** Đồ thị có hướng gọi là **liên thông mạnh (*strongly connected*)** nếu với mọi cặp $u, v \in V$, tồn tại đồng thời đường đi có hướng $u \leadsto v$ và đường đi có hướng $v \leadsto u$. Các đồ thị con liên thông mạnh cực đại phân hoạch $V$ thành các **Thành phần liên thông mạnh (*Strongly Connected Components – SCCs*)**.

#### 7. Đồ thị hai phía (*Bipartite*), Cây (*Tree*), Đồ thị thưa vs. dày và DAG
- **Đồ thị hai phía (*Bipartite Graph*):** Đồ thị có tập đỉnh phân hoạch được thành hai tập độc lập rời nhau $V = V_1 \cup V_2$ ($V_1 \cap V_2 = \emptyset$) sao cho mọi cạnh đều nối một đỉnh thuộc $V_1$ với một đỉnh thuộc $V_2$ (không có cạnh nào nối hai đỉnh cùng nằm trong $V_1$ hoặc cùng nằm trong $V_2$).
  - *Định lý đặc trưng:* Một đồ thị là đồ thị hai phía **khi và chỉ khi** nó **không chứa bất kỳ chu trình độ dài lẻ nào**.
- **Cây (*Tree*):** Là một **đồ thị vô hướng, liên thông và không có chu trình**. Với mọi đồ thị vô hướng $T = (V, E)$ có $|V| \ge 1$, bất kỳ hai trong ba tính chất sau đều suy ra tính chất còn lại (và xác định $T$ là một cây):
  1. $T$ liên thông;
  2. $T$ không có chu trình;
  3. $|E| = |V| - 1$.
  Thêm bất kỳ một cạnh mới nào vào cây sẽ tạo ra đúng một chu trình duy nhất; xóa bất kỳ cạnh nào khỏi cây sẽ làm cây mất liên thông (tách thành hai thành phần). Hợp rời rạc của nhiều cây gọi là một **rừng (*forest*)**.
- **Đồ thị thưa (*Sparse Graph*) vs. Đồ thị dày (*Dense Graph*):**
  - **Đồ thị thưa:** $|E| = O(|V|)$ hoặc $|E| \ll |V|^2$ (ví dụ: mạng lưới giao thông đường bộ nơi mỗi ngã tư chỉ có bậc trung bình $3\text{–}4$, mạng xã hội, mạng trích dẫn khoa học).
  - **Đồ thị dày:** $|E| = \Theta(|V|^2)$, tiến sát số cạnh tối đa (ví dụ: bảng tỷ giá ngoại hối đầy đủ giữa mọi cặp tiền tệ, ma trận tương quan danh mục tài sản tài chính).
- **Đồ thị có hướng không chu trình (*Directed Acyclic Graph – DAG*):** Đồ thị có hướng **không chứa chu trình có hướng nào**. DAG là mô hình toán học chuẩn tắc cho mạng nhân quả, lập lịch tác vụ, hệ thống biên dịch phần mềm, công thức ô bảng tính Excel và đồ thị tính toán (*computation graph*) trong Học sâu (*Deep Learning*).

---

## 2. Các Phương pháp Biểu diễn Đồ thị & Đánh đổi Độ phức tạp

Đồ thị $G = (V, E)$ là một Kiểu dữ liệu trừu tượng (*Abstract Data Type – ADT*). Để lưu trữ và thực thi thuật toán trong bộ nhớ máy tính, ta lựa chọn giữa ba cấu trúc dữ liệu cụ thể: **Ma trận kề (*Adjacency Matrix*)**, **Danh sách kề (*Adjacency List*)** và **Danh sách cạnh (*Edge List*)**.

Xét đồ thị mẫu có hướng, có trọng số gồm $|V| = 4$ đỉnh $\{0, 1, 2, 3\}$ và $|E| = 5$ cung:  
`0 -> 1 (w=4)`, `0 -> 2 (w=1)`, `2 -> 1 (w=2)`, `1 -> 3 (w=1)`, `2 -> 3 (w=5)`.

```text
Đồ thị có hướng có trọng số mẫu:
        4             1
  (0) -----> (1) ---------> (3)
   |          ^              ^
 1 |        2 |              | 5
   v          |              |
  (2) --------+--------------+
```

### 2.1. Ma trận kề (*Adjacency Matrix*)

**Ma trận kề** biểu diễn $G$ bằng mảng hai chiều kích thước $|V| \times |V|$ ký hiệu $A$, trong đó:
- Đồ thị không trọng số: $A[u][v] = 1$ nếu $(u, v) \in E$, ngược lại bằng $0$.
- Đồ thị có trọng số: $A[u][v] = w(u, v)$ nếu $(u, v) \in E$, đường chéo chính $A[u][u] = 0$, và $\infty$ (hoặc `None`) nếu $(u, v) \notin E$.
- Với **đồ thị vô hướng**, ma trận kề luôn đối xứng qua đường chéo chính: $A[u][v] = A[v][u]$.

```text
Ma trận kề A (4 x 4):
      đến:  0    1    2    3
từ   0 [ [  0,   4,   1, inf ],
     1   [ inf,  0, inf,   1 ],
     2   [ inf,  2,   0,   5 ],
     3   [ inf, inf, inf,  0 ] ]
```

- **Ưu điểm:** Kiểm tra sự tồn tại của cạnh $(u, v)$ hoặc truy xuất trọng số $w(u, v)$ chỉ tốn $O(1)$ thời gian trong trường hợp xấu nhất nhờ truy cập chỉ số mảng trực tiếp.
- **Nhược điểm:** Luôn tiêu tốn $\Theta(|V|^2)$ bộ nhớ bất kể đồ thị có ít cạnh đến đâu! Với mạng thương mại điện tử gồm $|V| = 10^6$ người dùng, ma trận $10^6 \times 10^6$ số thực 8-byte đòi hỏi tới $8 \text{ TB}$ RAM. Hơn nữa, việc liệt kê các đỉnh kề của đỉnh $u$ buộc phải quét toàn bộ hàng độ dài $|V|$ mất $\Theta(|V|)$ thời gian ngay cả khi $\deg^+(u) = 2$.

### 2.2. Danh sách kề (*Adjacency List*)

**Danh sách kề** lưu trữ cho mỗi đỉnh $u \in V$ một cấu trúc chứa động (trong Python thường là `dict[u, list[tuple[v, w]]]` hoặc `list[list[tuple[int, float]]]`) chỉ gồm các đỉnh kề trực tiếp của $u$.

```text
Danh sách kề (Adjacency List):
  0 : [ (1, 4), (2, 1) ]
  1 : [ (3, 1) ]
  2 : [ (1, 2), (3, 5) ]
  3 : [ ]
```

- **Ưu điểm:** Bộ nhớ tỷ lệ thuận chính xác với kích thước thực của đồ thị: $\Theta(|V| + |E|)$. Duyệt các đỉnh kề đi ra từ $u$ chỉ tốn $\Theta(\deg^+(u))$ (hoặc $\Theta(\deg(u))$ trên đồ thị vô hướng). Tổng chi phí duyệt kề trên toàn bộ đồ thị đạt $\sum_{u \in V} (1 + \deg^+(u)) = |V| + |E| = \Theta(|V| + |E|)$.
- **Nhược điểm:** Kiểm tra cạnh $(u, v)$ có tồn tại hay không tốn $O(\deg^+(u))$ nếu lưu bằng `list` (tuy nhiên nếu dùng bảng băm lồng nhau `dict[u][v] = w` trong Python, thời gian tra cứu cạnh trung bình đạt $O(1)$ với chi phí bộ nhớ bảng băm cao hơn một hằng số).

### 2.3. Danh sách cạnh (*Edge List*)

**Danh sách cạnh** lưu một danh sách phẳng gồm các bộ ba cạnh `[(u, v, w), ...]`:

```text
Danh sách cạnh (Edge List):
  [ (0, 1, 4), (0, 2, 1), (2, 1, 2), (1, 3, 1), (2, 3, 5) ]
```

- **Ưu điểm:** Cực kỳ gọn nhẹ với bộ nhớ $\Theta(|E|)$ và dễ dàng sắp xếp trực tiếp theo trọng số. Rất lý tưởng cho các thuật toán xử lý theo cạnh như **Kruskal tìm MST** và **Bellman-Ford**.
- **Nhược điểm:** Tìm tất cả các đỉnh kề của một đỉnh $u$ đòi hỏi phải quét toàn bộ danh sách cạnh mất $\Theta(|E|)$ thời gian.

### 2.4. Bảng So sánh Độ phức tạp giữa các Biểu diễn Đồ thị

| Tiêu chí / Thao tác | Ma trận kề (*Adjacency Matrix*) | Danh sách kề (*Adjacency List* dùng `list`) | Danh sách cạnh (*Edge List*) |
|---|---|---|---|
| **Độ phức tạp Bộ nhớ** | $\Theta(\|V\|^2)$ | $\Theta(\|V\| + \|E\|)$ | $\Theta(\|E\|)$ |
| **Kiểm tra cạnh $(u, v)$ tồn tại** | $O(1)$ | $O(\deg^+(u))$ *(hoặc $O(1)$ TB nếu dùng `dict` trong)* | $O(\|E\|)$ |
| **Duyệt mọi đỉnh kề của $u$** | $\Theta(\|V\|)$ | $\Theta(\deg^+(u))$ | $\Theta(\|E\|)$ |
| **Thêm một cạnh $(u, v, w)$** | $O(1)$ | $O(1)$ khấu hao (*amortized*) | $O(1)$ khấu hao (*amortized*) |
| **Xóa một cạnh $(u, v)$** | $O(1)$ | $O(\deg^+(u))$ | $O(\|E\|)$ |
| **Duyệt toàn bộ đồ thị (BFS/DFS)** | $\Theta(\|V\|^2)$ | $\Theta(\|V\| + \|E\|)$ | $O(\|V\| \cdot \|E\|)$ |
| **Trường hợp sử dụng tối ưu** | Đồ thị dày ($\|E\| \approx \|V\|^2$), Floyd-Warshall | Đồ thị thưa (lựa chọn mặc định cho 95% bài toán thực tế) | Thuật toán Kruskal, Bellman-Ford, luồng log giao dịch |

### 2.5. Cài đặt Lớp `Graph` Hướng đối tượng Chuẩn mực bằng Python

```python
from __future__ import annotations
from typing import Dict, Generic, Hashable, List, Optional, Tuple, TypeVar
import math

T = TypeVar("T", bound=Hashable)


class Graph(Generic[T]):
    """Lớp Graph hướng đối tượng hỗ trợ đồ thị có hướng/vô hướng và có/không trọng số."""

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


# Kiểm thử nhanh
g = Graph[int](directed=True)
for u, v, w in [(0, 1, 4), (0, 2, 1), (2, 1, 2), (1, 3, 1), (2, 3, 5)]:
    g.add_edge(u, v, w)
assert g.has_edge(0, 2) and not g.has_edge(2, 0)
assert g.get_weight(2, 1) == 2.0
```

---

## 3. Các Thuật toán Duyệt Đồ thị ($O(|V| + |E|)$)

Duyệt đồ thị (*graph traversal*) là quá trình thăm có hệ thống mọi đỉnh có thể đi tới và kiểm tra mọi cạnh liên thuộc xuất phát từ một đỉnh nguồn $s$ (hoặc lặp qua toàn bộ các đỉnh nếu đồ thị không liên thông). Khác với duyệt cây, đồ thị có thể chứa **chu trình (*cycles*)** và **nhiều đường đi hội tụ**, vì vậy mọi thuật toán duyệt đồ thị **bắt buộc** phải duy trì trạng thái `visited` để tránh vòng lặp vô hạn.

### 3.1. Tìm kiếm theo chiều rộng (*Breadth-First Search – BFS*)

**Tìm kiếm theo chiều rộng (BFS)** khám phá đồ thị **theo từng lớp khoảng cách** (*level-by-level*, lan tỏa như sóng đồng tâm có khoảng cách $0, 1, 2, \dots$ cạnh tính từ nguồn $s$) nhờ sử dụng **Hàng đợi Vào trước – Ra trước (*FIFO Queue*)**, được cài đặt bằng `collections.deque` trong Python để cả `append` lẫn `popleft` đều đạt $O(1)$ (tuyệt đối không dùng `list.pop(0)` vì thao tác dịch mảng đó tốn $O(|V|)$!).

#### Các Tính chất Lý thuyết Quan trọng của BFS
1. **Độ phức tạp Thời gian & Bộ nhớ:** Mỗi đỉnh được đưa vào hàng đợi tối đa một lần ($O(|V|)$ thao tác hàng đợi) và danh sách kề của nó chỉ được quét đúng một lần (tổng cộng $O(|E|)$ lần kiểm tra cạnh), đạt **$O(|V| + |E|)$ thời gian** và **$O(|V|)$ bộ nhớ phụ**.
2. **Định lý Đường đi ngắn nhất không trọng số:** Trên mọi đồ thị không trọng số (vô hướng hoặc có hướng), BFS khám phá mỗi đỉnh $v$ đúng tại khoảng cách số cạnh nhỏ nhất $\delta(s, v)$ tính từ $s$. Việc lưu vết `parent[v] = u` ngay khi phát hiện $v$ lần đầu sẽ tạo nên **Cây đường đi ngắn nhất BFS (*BFS Shortest-Path Tree*)**, cho phép truy vết ngược đường đi tối ưu từ $s$ tới $v$ trong $O(\delta(s, v))$ bước.
3. **Tìm Thành phần liên thông & Kiểm tra Đồ thị hai phía (*Bipartiteness Testing*):**
   - Bọc vòng lặp ngoài gọi BFS từ mọi đỉnh chưa thăm giúp liệt kê toàn bộ các **Thành phần liên thông** của đồ thị vô hướng trong thời gian $O(|V| + |E|)$.
   - Gán màu luân phiên `color[v] = 1 - color[u]` (hai màu `0` và `1`) trong quá trình BFS giúp kiểm tra **đồ thị hai phía**: nếu phát hiện bất kỳ cạnh $(u, v)$ nào mà `color[u] == color[v]`, đồ thị chắc chắn chứa một chu trình lẻ và **không phải là đồ thị hai phía**.

```python
from collections import deque
from typing import Dict, Hashable, List, Optional, Set, Tuple


def bfs_shortest_path(
    adj: Dict[Hashable, List[Hashable]],
    source: Hashable,
    target: Hashable,
) -> Tuple[Optional[int], List[Hashable]]:
    """Tìm (số_cạnh_ngắn_nhất, đường_đi) trên đồ thị không trọng số bằng BFS."""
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

    # Truy vết đường đi từ target ngược về source qua bảng parent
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
    """Phân hoạch đồ thị vô hướng thành danh sách các thành phần liên thông bằng BFS."""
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
    """Kiểm tra đồ thị hai phía bằng kỹ thuật tô 2 màu với BFS trên mọi thành phần liên thông."""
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

### 3.2. Tìm kiếm theo chiều sâu (*Depth-First Search – DFS*)

**Tìm kiếm theo chiều sâu (DFS)** tiến sâu nhất có thể dọc theo từng nhánh trước khi **quay lui (*backtracking*)**, vận hành theo cơ chế **Ngăn xếp Vào sau – Ra trước (*LIFO Stack*)** — thông qua ngăn xếp lời gọi hàm đệ quy (*recursive DFS*) hoặc ngăn xếp tường minh bằng `list` (*iterative DFS*, đặc biệt cần thiết trong Python khi $|V| > 1000$ để tránh lỗi tràn đệ quy `RecursionError`).

#### Nhãn Thời gian Khám phá / Kết thúc & Mô hình 3 Màu Đỉnh

Trong quá trình chạy DFS, biến đồng hồ toàn cục `timer` ghi lại hai mốc thời gian quan trọng cho mỗi đỉnh $u$:
- `disc[u]` (**thời điểm khám phá – *discovery time***): khi đỉnh $u$ vừa được bước vào lần đầu (đổi sang màu **XÁM – `GRAY`**).
- `fin[u]` (**thời điểm kết thúc – *finish time***): khi toàn bộ các cung đi ra từ $u$ đã được khảo sát xong và DFS quay lui khỏi $u$ (đổi sang màu **ĐEN – `BLACK`**).

**Mô hình 3 Màu Trạng thái** phân loại mọi đỉnh tại bất kỳ thời điểm nào của DFS:
- `WHITE (0)` – **Trắng**: Chưa được khám phá.
- `GRAY  (1)` – **Xám**: Đã được khám phá và **đang nằm trên ngăn xếp đệ quy hiện hành** (tức là tổ tiên trực tiếp của đỉnh đang xét).
- `BLACK (2)` – **Đen**: Đã hoàn tất (toàn bộ cây con khả đạt từ đỉnh đó đã duyệt xong).

> **Định lý Dấu ngoặc (*Parenthesis Theorem*):** Với mọi cặp đỉnh $u, v$, hai đoạn thời gian $[\text{disc}[u], \text{fin}[u]]$ và $[\text{disc}[v], \text{fin}[v]]$ hoặc rời nhau hoàn toàn, hoặc một đoạn chứa trọn đoạn kia ($u$ là tổ tiên của $v$ trong rừng DFS khi và chỉ khi $\text{disc}[u] < \text{disc}[v] < \text{fin}[v] < \text{fin}[u]$).

#### Điểm Khác biệt Sống còn: Phát hiện Chu trình trên Đồ thị Vô hướng vs. Có hướng

1. **Phát hiện chu trình vô hướng:** Mỗi cạnh vô hướng $\{u, v\}$ xuất hiện ở cả danh sách kề của $u$ và của $v$. Khi DFS đi từ `u` sang `v`, việc nhìn thấy lại `u` từ `v` chỉ là cạnh cha trực tiếp tầm thường! Chu trình vô hướng tồn tại **khi và chỉ khi** DFS gặp một đỉnh kề `v` đã thăm mà **`v != parent[u]`**.
2. **Phát hiện chu trình có hướng:** Nếu chỉ kiểm tra `v in visited` trên đồ thị có hướng thì kết quả **HOÀN TOÀN SAI**! Hãy xét DAG hình thoi `A -> B -> D` và `A -> C -> D`: sau khi nhánh `A -> B -> D` duyệt xong, đỉnh `D` đã được đánh dấu đã thăm (`BLACK`). Khi DFS duyệt sang nhánh `A -> C -> D` và gặp lại `D`, cung `C -> D` chỉ là một **cung chéo (*cross edge*)** vô hại hội tụ về nhánh đã đóng, hoàn toàn KHÔNG phải chu trình!
   - **Định lý:** Đồ thị có hướng chứa chu trình có hướng **khi và chỉ khi** DFS phát hiện một **cung ngược (*back edge*)** — tức cung $(u, v)$ trỏ tới một đỉnh $v$ đang mang màu **`GRAY`** (đang hoạt động trên ngăn xếp đệ quy hiện tại)!

```python
from typing import Dict, Hashable, List, Optional, Set, Tuple

WHITE, GRAY, BLACK = 0, 1, 2


def dfs_timestamps_and_directed_cycle(
    adj: Dict[Hashable, List[Hashable]]
) -> Tuple[bool, Dict[Hashable, int], Dict[Hashable, int]]:
    """
    DFS đệ quy 3 màu tính thời điểm disc/fin và phát hiện chu trình có hướng
    thông qua cung ngược trỏ vào đỉnh GRAY trong thời gian O(|V| + |E|).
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
                # Cung ngược trỏ về tổ tiên đang trên stack -> có chu trình có hướng!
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
    """DFS khử đệ quy dùng ngăn xếp tường minh, an toàn cho đồ thị sâu không lo RecursionError."""
    visited: Set[Hashable] = set()
    order: List[Hashable] = []
    stack: List[Hashable] = [start]

    while stack:
        u = stack.pop()
        if u in visited:
            continue
        visited.add(u)
        order.append(u)
        # Đẩy đỉnh kề theo thứ tự ngược để đỉnh bên trái được lấy ra trước
        for v in reversed(adj.get(u, [])):
            if v not in visited:
                stack.append(v)
    return order


def has_cycle_undirected(adj: Dict[Hashable, List[Hashable]]) -> bool:
    """Phát hiện chu trình trên đồ thị vô hướng bằng DFS kết hợp kiểm tra đỉnh cha."""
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

## 4. Đồ thị Có hướng Không chu trình (DAG) & Sắp xếp Tô-pô (*Topological Sorting*)

### 4.1. Vì sao Chu trình ngăn cản việc Lập lịch Hợp lệ?

Giả sử mỗi đỉnh đại diện cho một công việc (ví dụ: các học phần đại học hoặc các bước trong pipeline xử lý dữ liệu) và mỗi cung có hướng $u \to v$ biểu thị ràng buộc: *"$u$ bắt buộc phải hoàn thành trước khi $v$ được phép bắt đầu."*

Một **Thứ tự Tô-pô (*Topological Ordering*)** của đồ thị có hướng $G = (V, E)$ là một hoán vị tuyến tính của toàn bộ các đỉnh $\langle v_1, v_2, \dots, v_{|V|} \rangle$ sao cho với mọi cung có hướng $(u, v) \in E$, đỉnh $u$ luôn đứng trước đỉnh $v$ trong dãy.

> **Định lý Nền tảng:** Đồ thị có hướng $G$ có thứ tự tô-pô **khi và chỉ khi** $G$ là một **Đồ thị có hướng không chu trình (DAG)**.  
> *Trực giác chứng minh:* Nếu $G$ chứa chu trình $v_1 \to v_2 \to \dots \to v_k \to v_1$, thì bất kể đỉnh nào trong $\{v_1, \dots, v_k\}$ xuất hiện sớm nhất trong dãy tuyến tính, nó vẫn có một đỉnh tiền nhiệm nằm trong chính chu trình đó phải đứng trước nó — mâu thuẫn! Lưu ý thêm rằng một DAG có thể có **nhiều** thứ tự tô-pô hợp lệ khác nhau khi các nhánh độc lập có thể đan xen thứ tự thực hiện.

```text
DAG Học phần Tiên quyết:
  MATH101 ---> STAT201 ---+
                          v
  CS101 -----> DSAI1002 -> ML301 ---> FIN402

Các thứ tự tô-pô hợp lệ bao gồm:
  [MATH101, CS101, STAT201, DSAI1002, ML301, FIN402]
  [CS101, DSAI1002, MATH101, STAT201, ML301, FIN402]
```

### 4.2. Thuật toán 1: Thuật toán Bậc vào của Kahn (*Kahn's In-Degree Algorithm*, BFS – $O(|V| + |E|)$)

Mọi DAG hữu hạn khác rỗng đều phải có ít nhất một đỉnh có **bậc vào bằng $0$** (nếu mọi đỉnh đều có bậc vào $\ge 1$, đi lùi liên tiếp theo cung vào sẽ lặp lại đỉnh và lộ ra chu trình). Thuật toán Kahn bóc tách dần các lớp đỉnh có bậc vào bằng $0$:

1. Tính `in_degree[v]` cho mọi $v \in V$ trong thời gian $O(|V| + |E|)$.
2. Đưa tất cả các đỉnh có `in_degree[v] == 0` vào hàng đợi `deque`.
3. Khi hàng đợi chưa rỗng:
   - Lấy $u$ ra khỏi hàng đợi, nối $u$ vào kết quả `topo_order`.
   - Với mỗi đỉnh kề đi ra $v$ của $u$, giảm `in_degree[v] -= 1`; nếu `in_degree[v] == 0`, đưa $v$ vào hàng đợi.
4. **Tích hợp Phát hiện Chu trình:** Khi vòng lặp kết thúc, nếu `len(topo_order) < |V|`, các đỉnh còn sót lại đều bị khóa trong ràng buộc vòng tròn (`in_degree >= 1`), chứng tỏ đồ thị **chứa ít nhất một chu trình có hướng**!

### 4.3. Thuật toán 2: Đảo ngược Thứ tự Hậu thứ tự DFS (*DFS Post-Order Reversal* – $O(|V| + |E|)$)

Trong quá trình chạy DFS 3 màu trên một DAG, xét bất kỳ cung $u \to v$:
- Khi từ $u$ xét đỉnh kề $v$:
  - Nếu $v$ đang `WHITE`, DFS sẽ đệ quy khám phá và kết thúc hoàn toàn $v$ trước khi kết thúc $u$, suy ra `fin[v] < fin[u]`.
  - Nếu $v$ đang `BLACK`, $v$ đã kết thúc từ trước đó, suy ra `fin[v] < fin[u]`.
  - Trường hợp $v$ đang `GRAY` không thể xảy ra trên DAG (nếu gặp `GRAY`, ta lập tức báo lỗi phát hiện chu trình!).
- Như vậy, với **mọi** cung $u \to v$ trên DAG, ta luôn có $\text{fin}[u] > \text{fin}[v]$. Chỉ cần đưa đỉnh vào danh sách ngay lúc hoàn tất (*post-order*) rồi **đảo ngược danh sách** (tức sắp xếp giảm dần theo `fin`), ta thu được một thứ tự tô-pô chuẩn xác trong $O(|V| + |E|)$!

```python
from collections import deque
from typing import Dict, Hashable, List


def topological_sort_kahn(adj: Dict[Hashable, List[Hashable]]) -> List[Hashable]:
    """
    Sắp xếp tô-pô bằng thuật toán bậc vào của Kahn (BFS) trong O(|V| + |E|).
    Ném ngoại lệ ValueError nếu phát hiện đồ thị có chu trình có hướng.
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
        raise ValueError("Phát hiện chu trình: đồ thị không phải DAG nên không có thứ tự tô-pô.")
    return topo_order


def topological_sort_dfs(adj: Dict[Hashable, List[Hashable]]) -> List[Hashable]:
    """
    Sắp xếp tô-pô bằng Đảo ngược hậu thứ tự DFS (Post-Order Reversal) trong O(|V| + |E|).
    Ném ngoại lệ ValueError nếu gặp cung ngược trỏ tới đỉnh GRAY.
    """
    color: Dict[Hashable, int] = {u: 0 for u in adj}  # 0=WHITE, 1=GRAY, 2=BLACK
    post_order: List[Hashable] = []

    def dfs(u: Hashable) -> None:
        color[u] = 1
        for v in adj.get(u, []):
            state = color.get(v, 0)
            if state == 1:
                raise ValueError("Phát hiện chu trình: đồ thị không phải DAG.")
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

## 5. Cây Khung Nhỏ Nhất (*Minimum Spanning Trees – MST*)

### 5.1. Phát biểu Bài toán và Tính chất Lát cắt (*Cut Property*)

Cho một **đồ thị vô hướng, liên thông, có trọng số** $G = (V, E, w)$ (trọng số cạnh có thể dương, bằng $0$ hoặc âm!). Một **Cây khung (*Spanning Tree*)** là một đồ thị con không có chu trình $T = (V, E_T)$ với $E_T \subseteq E$ kết nối toàn bộ $|V|$ đỉnh của $G$ (do đó luôn có đúng $|E_T| = |V| - 1$ cạnh).

**Cây khung nhỏ nhất (*Minimum Spanning Tree – MST*)** là cây khung có tổng trọng số các cạnh đạt giá trị nhỏ nhất:

$$w(T) = \sum_{e \in E_T} w(e)$$

*Ứng dụng thực tế:* Thiết kế mạng cáp quang chi phí lắp đặt tối thiểu kết nối các chi nhánh ngân hàng, quy hoạch tuyến đường kết nối hệ thống kho vận vùng, hoặc phân cụm phân cấp đơn liên kết (*single-linkage hierarchical clustering*) trong Khoa học dữ liệu.

#### Cơ sở Toán học của Chiến lược Tham lam: Tính chất Lát cắt (*Cut Property*)
Một **lát cắt (*cut*)** $(S, V \setminus S)$ là một phân hoạch bất kỳ của tập đỉnh $V$ thành hai tập con khác rỗng rời nhau. Một cạnh $\{u, v\} \in E$ được gọi là **vắt qua (*crosses*)** lát cắt nếu $u \in S$ và $v \in V \setminus S$.

> **Định lý Tính chất Lát cắt (*Cut Property Theorem*):** Giả sử $X \subseteq E$ là tập các cạnh đã được chọn nằm trong một MST nào đó, và $(S, V \setminus S)$ là một lát cắt bất kỳ **tôn trọng** $X$ (không có cạnh nào thuộc $X$ vắt qua lát cắt này). Nếu $e^*$ là cạnh có **trọng số nhỏ nhất** trong tất cả các cạnh vắt qua $(S, V \setminus S)$, thì $X \cup \{e^*\}$ cũng nằm trong một MST nào đó (tức $e^*$ là cạnh **an toàn** để chọn tham lam).
>
> *Phác thảo chứng minh (Lập luận tráo đổi – Exchange Argument):* Giả sử tồn tại MST $T$ chứa $X$ nhưng không chứa $e^*$. Thêm $e^*$ vào $T$ sẽ tạo ra một chu trình duy nhất $C$. Do $e^*$ vắt qua $(S, V \setminus S)$, chu trình $C$ bắt buộc phải vắt ngược trở lại qua lát cắt tại ít nhất một cạnh khác $e' \notin X$. Vì $e^*$ là cạnh nhẹ nhất vắt qua lát cắt nên $w(e^*) \le w(e')$. Bỏ $e'$ và thay bằng $e^*$ tạo ra cây khung mới $T' = (T \setminus \{e'\}) \cup \{e^*\}$ có tổng trọng số $w(T') = w(T) + w(e^*) - w(e') \le w(T)$. Vậy $T'$ cũng là một MST và chứa $X \cup \{e^*\}$!

Cả hai thuật toán kinh điển **Kruskal** và **Prim** đều là hệ quả trực tiếp của Tính chất Lát cắt.

---

### 5.2. Cấu trúc Dữ liệu Các Tập hợp Rời nhau (*Disjoint Set Union / Union-Find*)

Thuật toán Kruskal xét lần lượt các cạnh theo thứ tự trọng số không giảm và liên tục đặt câu hỏi: *"Hai đầu mút $u$ và $v$ đã nằm trong cùng một thành phần liên thông chưa, hay ta có thể nối chúng mà không tạo chu trình?"*

Nếu dùng BFS/DFS để kiểm tra liên thông cho từng cạnh sẽ tốn tới $O(|V|)$ mỗi cạnh. Thay vào đó, **Cấu trúc Các tập hợp rời nhau (*Disjoint Set Union – DSU / Union-Find*)** biểu diễn mỗi tập hợp bằng một cây có gốc hướng lên cha, kết hợp hai kỹ thuật tối ưu hóa bổ trợ lẫn nhau:

1. **Nén đường đi (*Path Compression* trong hàm `find`):** Trong quá trình đi ngược theo con trỏ `parent` từ $x$ lên gốc đại diện $r$, gán trực tiếp cha của mọi nút đi qua trỏ thẳng về gốc $r$ (`parent[x] = find(parent[x])`), làm phẳng cây cho các truy vấn sau.
2. **Hợp theo hạng (*Union by Rank* trong hàm `union`):** Khi gộp hai cây khác gốc, luôn gắn gốc của cây có **hạng thấp hơn** (*shallower*) làm con của gốc cây có **hạng cao hơn**; chỉ tăng `rank` thêm $1$ khi hai cây có hạng bằng nhau.

**Độ phức tạp:** Khi kết hợp cả Path Compression và Union by Rank, một chuỗi $m$ thao tác `find`/`union` trên $n$ phần tử chỉ tốn $O(m \cdot \alpha(n))$ thời gian — tức **$O(\alpha(|V|))$ khấu hao (*amortized*) cho mỗi thao tác**, trong đó $\alpha(\cdot)$ là **hàm Ackermann ngược** của Tarjan ($\alpha(n) \le 4$ với mọi $n \le 10^{600}$, thực tế tương đương hằng số $O(1)$!).

```python
from typing import Dict, Generic, Hashable, Iterable, TypeVar

V = TypeVar("V", bound=Hashable)


class DisjointSet(Generic[V]):
    """Cấu trúc Disjoint Set Union (Union-Find) cài đặt Nén đường đi & Hợp theo hạng."""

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
        """Tìm gốc đại diện của tập chứa x kèm kỹ thuật nén đường đi."""
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x: V, y: V) -> bool:
        """
        Hợp nhất hai tập chứa x và y theo hạng (Union by Rank).
        Trả về True nếu hai tập khác nhau vừa được gộp, False nếu đã cùng tập hợp.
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

### 5.3. Thuật toán Kruskal ($O(|E| \log |E|) = O(|E| \log |V|)$)

**Chiến lược (Xử lý theo cạnh – Gộp rừng thành cây):**
1. Sắp xếp toàn bộ tập cạnh $E$ theo thứ tự trọng số tăng dần: tốn $O(|E| \log |E|)$. (Vì trên đơn đồ thị $|E| \le |V|^2$ nên $\log |E| \le 2 \log |V|$, suy ra $O(|E| \log |E|) = O(|E| \log |V|)$.)
2. Khởi tạo `DisjointSet` gồm $|V|$ tập đơn nguyên rời nhau.
3. Duyệt từng cạnh $(u, v, w)$ đã sắp xếp: nếu `dsu.union(u, v)` trả về `True` (hai đỉnh khác thành phần liên thông, tức $(u, v)$ là cạnh nhẹ nhất vắt qua lát cắt tách thành phần của $u$ với phần còn lại), đưa $(u, v, w)$ vào MST. Dừng sớm ngay khi thu đủ $|V| - 1$ cạnh.

### 5.4. Thuật toán Prim ($O(|E| \log |V|)$ với Binary Min-Heap)

**Chiến lược (Xử lý theo đỉnh – Mở rộng một cây duy nhất):**
1. Chọn một đỉnh xuất phát bất kỳ $s$, đánh dấu $s \in \text{visited}$ và đẩy tất cả các cạnh liên thuộc với $s$ vào **Min-Heap** (`heapq`) theo khóa trọng số `(w, s, v)`.
2. Lặp lại việc lấy cạnh nhỏ nhất `(w, u, v)` khỏi Min-Heap:
   - Nếu $v \in \text{visited}$, bỏ qua (**xóa lười – *lazy deletion***).
   - Ngược lại, thêm $v$ vào `visited`, kết nạp cạnh `(u, v, w)` vào MST (theo Tính chất Lát cắt giữa $S = \text{visited}$ và $V \setminus S$), rồi đẩy mọi cạnh $(v, \text{nxt})$ với $\text{nxt} \notin \text{visited}$ vào heap.
3. Mỗi cạnh được đẩy vào và lấy ra khỏi heap tối đa một lần với kích thước heap $\le |E|$, đạt độ phức tạp **$O(|E| \log |E|) = O(|E| \log |V|)$ thời gian** và **$O(|V| + |E|)$ bộ nhớ**.

### 5.5. Khi nào nên chọn Kruskal và khi nào nên chọn Prim?

- **Ưu tiên Kruskal** khi đồ thị **thưa** ($|E| = O(|V|)$), dữ liệu đầu vào đã ở dạng **Danh sách cạnh (*Edge List*)**, hoặc khi đồ thị không liên thông (Kruskal tự động tìm được **Rừng khung nhỏ nhất – *Minimum Spanning Forest*** cho mọi thành phần liên thông!).
- **Ưu tiên Prim** khi đồ thị lưu dưới dạng **Danh sách kề (*Adjacency List*)** và cần phát triển cây dần từ một trạm trung tâm, hoặc khi đồ thị **cực dày** ($|E| = \Theta(|V|^2)$), nơi cài đặt Prim bằng mảng 1 chiều không dùng heap đạt $O(|V|^2)$, tránh phải sắp xếp $\Theta(|V|^2)$ cạnh mất $O(|V|^2 \log |V|)$.

```python
import heapq
from typing import Dict, Hashable, List, Tuple


def kruskal_mst(
    vertices: List[Hashable],
    edges: List[Tuple[Hashable, Hashable, float]],
) -> Tuple[float, List[Tuple[Hashable, Hashable, float]]]:
    """Tính tổng trọng số và danh sách cạnh MST bằng Thuật toán Kruskal."""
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
        raise ValueError("Đồ thị không liên thông; không tồn tại cây khung.")
    return total_weight, mst_edges


def prim_mst(
    adj: Dict[Hashable, List[Tuple[Hashable, float]]],
    start: Hashable,
) -> Tuple[float, List[Tuple[Hashable, Hashable, float]]]:
    """Tính tổng trọng số và danh sách cạnh MST bằng Thuật toán Prim dùng Min-Heap."""
    visited = {start}
    mst_edges: List[Tuple[Hashable, Hashable, float]] = []
    total_weight = 0.0

    # Phần tử trong heap: (trọng_số, chỉ_số_phụ_tránh_so_sánh_đỉnh, từ_u, đến_v)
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
        raise ValueError("Đồ thị không liên thông; không tồn tại cây khung.")
    return total_weight, mst_edges
```

---

## 6. Đường Đi Ngắn Nhất từ Một Nguồn (*Single-Source Shortest Paths – SSSP*)

Cho đồ thị có trọng số $G = (V, E, w)$ và đỉnh nguồn $s \in V$, bài toán **Đường đi ngắn nhất từ một nguồn (SSSP)** yêu cầu tìm với mọi đỉnh $v \in V$ một đường đi $s \leadsto v$ có tổng trọng số nhỏ nhất:

$$\delta(s, v) = \begin{cases} \inf \left\{ w(P) : P \text{ là đường đi } s \leadsto v \right\} & \text{nếu } v \text{ khả đạt từ } s, \\ +\infty & \text{ngược lại.} \end{cases}$$

> **Cảnh báo Nhầm lẫn Kinh điển — Cây MST $\neq$ Cây Đường đi Ngắn nhất!**  
> MST cực tiểu hóa **tổng trọng số toàn cục của toàn bộ cây** $\sum_{e \in T} w(e)$, trong khi cây SSSP cực tiểu hóa **khoảng cách đường đi riêng lẻ** $w(s \leadsto v)$ tính từ một gốc cố định $s$. Xét tam giác có $w(S, A) = 5, w(S, B) = 5, w(A, B) = 1$: cây MST sẽ chọn $(S, A)$ và $(A, B)$ (tổng trọng số cây bằng $6$, khiến đường đi trên cây từ $S$ đến $B$ qua $A$ dài $6$), trong khi đường đi ngắn nhất từ $S$ đến $B$ là cạnh trực tiếp $(S, B)$ chỉ có trọng số $5$!

### 6.1. Nguyên lý Nới lỏng Cạnh (*Edge Relaxation Principle*)

Mọi thuật toán SSSP đều duy trì mảng cận trên ước lượng `dist[v]`, khởi tạo `dist[s] = 0` và `dist[v] = +inf` với mọi $v \neq s$, kèm mảng truy vết `parent[v] = None`.

Thao tác **nới lỏng (*relaxing*)** một cung $(u, v)$ có trọng số $w$ kiểm tra xem việc đi qua $u$ có cải thiện đường đi tốt nhất hiện biết tới $v$ hay không:

```python
if dist[u] + w < dist[v]:
    dist[v] = dist[u] + w
    parent[v] = u
```

Các thuật toán SSSP chỉ khác nhau ở câu hỏi: **chọn cạnh nào để nới lỏng, theo thứ tự nào và lặp lại bao nhiêu lần**!

---

### 6.2. Thuật toán Dijkstra ($O((|V| + |E|) \log |V|)$, Trọng số Không âm $w(e) \ge 0$)

**Điều kiện tiên quyết bắt buộc:** Mọi cạnh trên đồ thị phải có trọng số không âm: **$w(u, v) \ge 0$ với mọi $(u, v) \in E$**.

#### Cơ chế Tham lam & Kỹ thuật Xóa lười (*Lazy Deletion*) với `heapq`
1. Duy trì một Min-Heap chứa các cặp `(khoảng_cách_ứng_viên, đỉnh_u)`. Ban đầu đẩy `(0.0, s)` vào heap.
2. Lấy `(d, u)` có khoảng cách nhỏ nhất ra khỏi heap:
   - **Kiểm tra Xóa lười (*Lazy Deletion*):** Thư viện chuẩn `heapq` của Python không hỗ trợ thao tác `decrease_key` trong $O(\log |V|)$. Thay vì tìm sửa phần tử cũ trong heap, mỗi khi `dist[v]` được cải thiện nhỏ hơn, ta đẩy luôn một bản ghi **mới** `(new_dist, v)` vào heap và cứ để bản ghi cũ nằm lại. Khi một bản ghi lỗi thời `(d, u)` bị lấy ra sau này với `d > dist[u]`, ta chỉ cần bỏ qua nó trong $O(1)$ bằng lệnh `if d > dist[u]: continue`!
   - Nếu `d == dist[u]`, giá trị `dist[u]` đã **chốt tối ưu vĩnh viễn** ($\text{dist}[u] = \delta(s, u)$). Ta tiến hành nới lỏng mọi cung đi ra $(u, v, w)$; nếu `dist[u] + w < dist[v]`, cập nhật `dist[v]` và đẩy `(dist[v], v)` vào heap.
3. **Độ phức tạp:** Có tối đa $|E|$ lần đẩy vào và $|E|$ lần lấy ra trên heap kích thước $\le |E| \le |V|^2$. Do $\log |E| \le 2 \log |V|$, tổng thời gian chạy là **$O((|V| + |E|) \log |V|)$** và bộ nhớ là **$O(|V| + |E|)$**.

#### Bảng Chạy Từng Bước (*Step-by-Step Trace Table*) Thuật toán Dijkstra

Xét lại đồ thị có hướng ở Mục 2 với đỉnh nguồn $s = 0$:  
Các cung: `0->1 (4)`, `0->2 (1)`, `2->1 (2)`, `1->3 (1)`, `2->3 (5)`.

| Bước | Lấy khỏi Heap `(d, u)` | Thao tác / Các phép nới lỏng thực hiện | `dist[0]` | `dist[1]` | `dist[2]` | `dist[3]` | Trạng thái Min-Heap sau bước |
|:---:|:---:|---|:---:|:---:|:---:|:---:|---|
| Khởi tạo | — | Gán `dist[0] = 0` | **0** | $\infty$ | $\infty$ | $\infty$ | `[(0, 0)]` |
| 1 | `(0, 0)` | Nới lỏng `0->1 (4)`, `0->2 (1)` | 0 | **4** | **1** | $\infty$ | `[(1, 2), (4, 1)]` |
| 2 | `(1, 2)` | Nới lỏng `2->1`: $1+2=3 < 4 \checkmark$; `2->3`: $1+5=6 < \infty \checkmark$ | 0 | **3** | 1 | **6** | `[(3, 1), (4, 1), (6, 3)]` |
| 3 | `(3, 1)` | Nới lỏng `1->3`: $3+1=4 < 6 \checkmark$ | 0 | 3 | 1 | **4** | `[(4, 1), (4, 3), (6, 3)]` |
| 4 | `(4, 1)` | Bản ghi cũ (`4 > dist[1]=3`) $\to$ **Bỏ qua!** | 0 | 3 | 1 | 4 | `[(4, 3), (6, 3)]` |
| 5 | `(4, 3)` | Chốt đỉnh `3` (không có cung đi ra) | 0 | 3 | 1 | 4 | `[(6, 3)]` |
| 6 | `(6, 3)` | Bản ghi cũ (`6 > dist[3]=4`) $\to$ **Bỏ qua!** | **0** | **3** | **1** | **4** | `[]` |

Kết quả đường đi ngắn nhất từ `0`: `0` ($0$), `0 -> 2` ($1$), `0 -> 2 -> 1` ($3$), `0 -> 2 -> 1 -> 3` ($4$).

#### Phản ví dụ Kinh điển: Vì sao Trọng số Âm Phá vỡ Bất biến Tham lam của Dijkstra?

Tính đúng đắn của Dijkstra dựa trên **bất biến độ dài đường đi không giảm**: khi $u$ là đỉnh chưa chốt có khoảng cách tạm thời nhỏ nhất, không một đường vòng nào đi qua đỉnh chưa chốt khác $x$ (vốn đã có $d(s, x) \ge d(s, u)$) lại có thể quay về $u$ với chi phí rẻ hơn khi mọi cạnh tiếp theo đều có $w \ge 0$.

Khi xuất hiện cạnh trọng số âm (ngay cả khi đồ thị là DAG **hoàn toàn không có chu trình âm**!), một nhánh ban đầu rất đắt đỏ có thể được "hoàn tiền" bởi một cạnh âm ở phía sau! Hãy xét **phản ví dụ DAG 3 đỉnh** xuất phát từ `S`:

```text
Phản ví dụ trên DAG (Không hề có chu trình!):
        (A)
       /   \
   +5 /     \ -10
     /       v
   (S) ----> (B)
        +2
```

- Các cung: `S -> A (w = +5)`, `S -> B (w = +2)`, `A -> B (w = -10)`.
- Đường đi ngắn nhất thực sự tới `B`: `S -> A -> B` với tổng trọng số $5 + (-10) = -5$.
- **Điều gì xảy ra với thuật toán Dijkstra chuẩn (chốt tập `visited`):**
  1. Từ `S`, nới lỏng `S -> B (+2)` và `S -> A (+5)`. Heap: `[(2, B), (5, A)]`.
  2. Lấy `(2, B)` ra trước! Dijkstra chuẩn đánh dấu `B` **đã chốt tối ưu vĩnh viễn** với $\text{dist}[B] = 2$, vì ngộ nhận rằng đi qua `A` đã tốn $5 > 2$ thì không bao giờ rẻ hơn $2$ được.
  3. Kết quả trả về $\text{dist}[B] = 2 \neq -5$ (**SAI**)! Ngay cả biến thể xóa lười không dùng tập `visited` cho phép đẩy lại `B` vào heap cũng sẽ suy biến sang **độ phức tạp hàm mũ $O(2^{|V|})$** trên đồ thị có cạnh âm (hoặc treo vô hạn nếu có chu trình âm).

> **Quy tắc Vàng cần nhớ:** Thủ thuật cộng thêm một hằng số dương $+C$ vào mọi cạnh để làm mất số âm **CŨNG HOÀN TOÀN SAI**! Cộng $+C$ sẽ phạt một đường đi gồm $3$ cạnh thêm $+3C$, nhưng chỉ phạt đường đi trực tiếp $1$ cạnh thêm $+1C$, làm thay đổi hoàn toàn nghiệm đường đi ngắn nhất! Khi có trọng số âm, bắt buộc dùng **Bellman-Ford**.

```python
import heapq
import math
from typing import Dict, Hashable, List, Optional, Tuple


def dijkstra(
    adj: Dict[Hashable, List[Tuple[Hashable, float]]],
    source: Hashable,
) -> Tuple[Dict[Hashable, float], Dict[Hashable, Optional[Hashable]]]:
    """
    Thuật toán Dijkstra tìm SSSP với kỹ thuật xóa lười heapq trong O((|V| + |E|) log |V|).
    Ném ngoại lệ ValueError nếu phát hiện cạnh có trọng số âm.
    """
    dist: Dict[Hashable, float] = {u: math.inf for u in adj}
    parent: Dict[Hashable, Optional[Hashable]] = {u: None for u in adj}
    dist[source] = 0.0

    seq = 0
    pq: List[Tuple[float, int, Hashable]] = [(0.0, seq, source)]

    while pq:
        d, _, u = heapq.heappop(pq)
        if d > dist[u]:
            continue  # Xóa lười bản ghi cũ đã lỗi thời trong heap

        for v, w in adj.get(u, []):
            if w < 0:
                raise ValueError(
                    f"Cạnh trọng số âm ({u} -> {v}, w={w}) vi phạm điều kiện tiên quyết của Dijkstra."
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
    """Truy vết đường đi ngắn nhất từ source đến target thông qua từ điển parent."""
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

### 6.3. Thuật toán Bellman-Ford ($O(|V| \cdot |E|)$, Trọng số Thực Tùy ý & Phát hiện Chu trình Âm)

Khi đồ thị có **trọng số âm** (ví dụ: chiết khấu hoàn tiền, thu hồi năng lượng phanh tái sinh, hoặc logarit âm của tỷ giá hối đoái), điều gì xảy ra nếu tồn tại một chu trình $C$ khả đạt từ $s$ có tổng trọng số $w(C) < 0$? Đi vòng quanh $C$ vô số lần sẽ kéo tổng chi phí xuống $-\infty$, nên đường đi ngắn nhất hữu hạn không tồn tại!

Ngược lại, nếu **không có chu trình âm** nào khả đạt từ $s$, mọi đường đi ngắn nhất tối ưu đều là **đường đi đơn** đi qua tối đa $|V|$ đỉnh, tức chứa **tối đa $|V| - 1$ cạnh**.

#### Cơ chế Hoạt động của Bellman-Ford
1. Khởi tạo `dist[s] = 0` và `dist[v] = +inf` với mọi $v \neq s$.
2. **$|V| - 1$ Lượt Nới lỏng Toàn cục:** Lặp $|V| - 1$ lần, trong mỗi lượt duyệt và nới lỏng **toàn bộ** tập cạnh $(u, v, w) \in E$.
   - *Bất biến Nới lỏng Đường đi:* Sau lượt thứ $k$, `dist[v]` chắc chắn không vượt quá độ dài đường đi ngắn nhất từ $s$ tới $v$ sử dụng $\le k$ cạnh. Do đó sau $|V| - 1$ lượt, mọi khoảng cách ngắn nhất thực sự $\delta(s, v)$ đều đã hội tụ! *(Tối ưu dừng sớm: nếu trong một lượt không có bất kỳ `dist[v]` nào thay đổi, thuật toán lập tức `break` sớm.)*
3. **Lượt Kiểm tra thứ $|V|$ (Phát hiện Chu trình Âm):** Duyệt thêm một lượt thứ $|V|$ qua mọi cạnh $(u, v, w) \in E$. Nếu **vẫn còn** cạnh thỏa mãn `dist[u] + w < dist[v]`, nghĩa là tồn tại đường đi $|V|$ cạnh tốt hơn mọi đường đi $\le |V| - 1$ cạnh — theo Nguyên lý Chuồng bồ câu (*Pigeonhole Principle*), điều này xảy ra **khi và chỉ khi tồn tại ít nhất một chu trình âm khả đạt từ $s$**!
4. **Độ phức tạp:** $|V|$ lượt duyệt qua $|E|$ cạnh tiêu tốn **$O(|V| \cdot |E|)$ thời gian** và **$O(|V|)$ bộ nhớ**.

```python
import math
from typing import Dict, Hashable, List, Optional, Tuple


def bellman_ford(
    vertices: List[Hashable],
    edges: List[Tuple[Hashable, Hashable, float]],
    source: Hashable,
) -> Tuple[bool, Dict[Hashable, float], Dict[Hashable, Optional[Hashable]]]:
    """
    Thuật toán Bellman-Ford tìm SSSP trong O(|V| * |E|).
    Trả về bộ (có_chu_trình_âm, dist, parent).
    """
    dist: Dict[Hashable, float] = {v: math.inf for v in vertices}
    parent: Dict[Hashable, Optional[Hashable]] = {v: None for v in vertices}
    dist[source] = 0.0

    # |V| - 1 lượt nới lỏng toàn bộ cạnh kèm cơ chế dừng sớm
    for _ in range(len(vertices) - 1):
        updated = False
        for u, v, w in edges:
            if dist[u] != math.inf and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                parent[v] = u
                updated = True
        if not updated:
            break

    # Lượt thứ |V|: kiểm tra sự tồn tại của chu trình âm khả đạt từ source
    has_neg_cycle = False
    for u, v, w in edges:
        if dist[u] != math.inf and dist[u] + w < dist[v]:
            has_neg_cycle = True
            break

    return has_neg_cycle, dist, parent
```

---

### 6.4. Bảng Tổng hợp So sánh Toàn diện các Thuật toán Đồ thị Cốt lõi

| Thuật toán | Bài toán Giải quyết | Ràng buộc Đồ thị & Trọng số | Cấu trúc Dữ liệu Cốt lõi | Độ phức tạp Thời gian | Độ phức tạp Bộ nhớ |
|---|---|---|---|---|---|
| **BFS** | SSSP không trọng số, Thành phần liên thông, Kiểm tra 2 phía | Có hướng hoặc Vô hướng; **Không trọng số** ($w = 1$) | Hàng đợi FIFO (`collections.deque`) | $O(\|V\| + \|E\|)$ | $O(\|V\|)$ |
| **Dijkstra** | SSSP có trọng số | Có hướng hoặc Vô hướng; **Trọng số không âm** ($w \ge 0$) | Binary Min-Heap (`heapq`) | $O((\|V\| + \|E\|) \log \|V\|)$ | $O(\|V\| + \|E\|)$ |
| **Bellman-Ford** | SSSP có trọng số & Phát hiện chu trình âm | Có hướng (hoặc Vô hướng nếu $w \ge 0$); **Trọng số thực tùy ý** ($w \in \mathbb{R}$) | Danh sách cạnh + Mảng `dist` | $O(\|V\| \cdot \|E\|)$ | $O(\|V\|)$ |
| **Prim** | Cây khung nhỏ nhất (MST) | **Vô hướng, Liên thông**; Trọng số thực tùy ý ($w \in \mathbb{R}$) | Binary Min-Heap (`heapq`) | $O(\|E\| \log \|V\|)$ | $O(\|V\| + \|E\|)$ |
| **Kruskal** | Cây / Rừng khung nhỏ nhất (MST / MSF) | **Vô hướng**; Trọng số thực tùy ý ($w \in \mathbb{R}$) | Danh sách cạnh đã sắp xếp + **Union-Find (DSU)** | $O(\|E\| \log \|E\|) = O(\|E\| \log \|V\|)$ | $O(\|V\| + \|E\|)$ |

---

## 7. Ứng dụng Thực tiễn trong Tài chính & Thương mại Điện tử

### 7.1. Tình huống 1: Định tuyến Logistics Chuỗi cung ứng Chi phí Tối thiểu (Dijkstra)

Một sàn thương mại điện tử cần điều phối lô hàng lạnh khẩn cấp từ kho cảng nhập khẩu `HaiPhong` vào trung tâm phân phối vùng Đồng bằng Sông Cửu Long tại `CanTho`. Mỗi chặng trung chuyển phát sinh tổng chi phí logistics (cước vận tải + bảo quản lạnh + phí bốc dỡ cảng, tất cả đều $\ge 0$, tính bằng triệu VNĐ). Vì mọi chi phí chặng đều không âm, **Thuật toán Dijkstra** tìm ra lộ trình vận tải đa phương thức tối ưu trong thời gian $O((|V| + |E|) \log |V|)$.

```python
# Mạng lưới chuỗi cung ứng đa phương thức Bắc - Nam (chi phí tính theo triệu VNĐ)
supply_chain_adj = {
    "HaiPhong": [("HaNoi", 3.5), ("DaNang", 10.0), ("CatLai_HCM", 20.0)],
    "HaNoi": [("Vinh", 5.0), ("DaNang", 9.5)],
    "Vinh": [("DaNang", 4.0)],
    "DaNang": [("QuyNhon", 3.8), ("CatLai_HCM", 9.0)],
    "QuyNhon": [("CatLai_HCM", 4.5)],
    "CatLai_HCM": [("CanTho", 2.8)],
    "CanTho": [],
}

costs, parents = dijkstra(supply_chain_adj, source="HaiPhong")
optimal_route = reconstruct_path(parents, "HaiPhong", "CanTho")
assert optimal_route == ["HaiPhong", "DaNang", "QuyNhon", "CatLai_HCM", "CanTho"]
assert abs(costs["CanTho"] - 21.1) < 1e-9
print(f"Lộ trình tối ưu: {' -> '.join(optimal_route)}")
print(f"Tổng chi phí vận chuyển tối thiểu: {costs['CanTho']:.1f} triệu VNĐ")
# Kết quả:
# Lộ trình tối ưu: HaiPhong -> DaNang -> QuyNhon -> CatLai_HCM -> CanTho
# Tổng chi phí vận chuyển tối thiểu: 21.1 triệu VNĐ
```

Hãy quan sát sự khác biệt bản chất giữa **tối ưu số chặng bằng BFS** và **tối ưu tổng chi phí bằng Dijkstra**:
- **Tuyến 2 chặng (do BFS không trọng số chọn):** `HaiPhong -> CatLai_HCM -> CanTho` tốn $20.0 + 2.8 = 22.8\text{ triệu VNĐ}$ (vận chuyển hàng không thẳng).
- **Tuyến 4 chặng (do Dijkstra chọn):** `HaiPhong -> DaNang -> QuyNhon -> CatLai_HCM -> CanTho` chỉ tốn $10.0 + 3.8 + 4.5 + 2.8 = 21.1\text{ triệu VNĐ}$, tiết kiệm $1.7\text{ triệu VNĐ}$ trên mỗi container nhờ kết hợp vận tải ven biển!

---

### 7.2. Tình huống 2: Phát hiện Kinh doanh Chênh lệch Tỷ giá Ngoại hối (*FX Currency Arbitrage*) bằng $-\ln(\text{rate})$ và Bellman-Ford

Trên thị trường ngoại hối quốc tế (*Foreign Exchange – FX*), tỷ giá giao ngay $R(u \to v) > 0$ cho biết $1$ đơn vị tiền tệ $u$ đổi được bao nhiêu đơn vị tiền tệ $v$. Nếu thực hiện chuỗi giao dịch khép kín qua một vòng tiền tệ $C = \langle c_0, c_1, \dots, c_k \rangle$ với $c_k = c_0$, bắt đầu từ $1$ đơn vị tiền tệ $c_0$, số tiền thu về tính theo phép **nhân tích lũy**:

$$\prod_{i=1}^{k} R(c_{i-1} \to c_i) > 1 \quad \Longleftrightarrow \quad \text{Cơ hội Arbitrage Phi rủi ro!}$$

Các thuật toán đường đi ngắn nhất tối ưu **tổng cộng tính** chứ không tối ưu tích số! Bằng cách lấy logarit tự nhiên hai vế để biến phép nhân thành phép cộng, sau đó đổi dấu để biến $> 0$ thành $< 0$, ta thu được:

$$\prod_{i=1}^{k} R(c_{i-1} \to c_i) > 1 \iff \sum_{i=1}^{k} \ln R(c_{i-1} \to c_i) > 0 \iff \sum_{i=1}^{k} \underbrace{\bigl(-\ln R(c_{i-1} \to c_i)\bigr)}_{w(c_{i-1}, c_i)} < 0$$

> **Phép Biến đổi Toán học Cốt lõi:** Đặt trọng số cung có hướng $w(u, v) = -\ln R(u \to v)$. Khi đó, cơ hội kinh doanh chênh lệch tỷ giá (*FX Arbitrage*) tồn tại **khi và chỉ khi** đồ thị tiền tệ sau biến đổi chứa một **chu trình có tổng trọng số âm (*negative-weight cycle*)**!

Để đảm bảo phát hiện được chu trình âm ở bất kỳ đâu trên thị trường (kể cả khi bảng tỷ giá phân mảnh thành nhiều nhóm tiền tệ), ta khởi tạo đồng loạt `dist[c] = 0.0` cho **tất cả** các đồng tiền (tương đương việc thêm một siêu đỉnh nguồn ảo $s^*$ nối tới mọi đồng tiền với trọng số $0$). Nếu ở lượt thứ $|V|$ vẫn còn đỉnh được nới lỏng, việc lùi $|V|$ bước ngược theo con trỏ `parent` chắc chắn sẽ đưa ta lọt vào bên trong chu trình âm, cho phép trích xuất chính xác vòng giao dịch sinh lời!

```python
import math
from typing import Dict, List, Optional, Tuple


def detect_fx_arbitrage(
    rates: List[Tuple[str, str, float]]
) -> Tuple[bool, List[str], float]:
    """
    Phát hiện cơ hội FX Arbitrage bằng phép đặt w(u, v) = -ln(rate) và Bellman-Ford.
    Trả về (có_arbitrage, chu_trình_giao_dịch, hệ_số_nhân_lợi_nhuận).
    """
    currencies_set = set()
    edges: List[Tuple[str, str, float]] = []
    rate_lookup: Dict[Tuple[str, str], float] = {}

    for u, v, r in rates:
        if r <= 0:
            raise ValueError("Tỷ giá hối đoái bắt buộc phải là số thực dương.")
        currencies_set.add(u)
        currencies_set.add(v)
        edges.append((u, v, -math.log(r)))
        rate_lookup[(u, v)] = r

    currencies = sorted(currencies_set)
    n = len(currencies)

    # Kỹ thuật siêu nguồn ảo: khởi tạo dist[c] = 0.0 cho mọi đồng tiền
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

    # Lùi n bước theo parent để chắc chắn rơi vào một đỉnh nằm ngay trên chu trình âm
    curr: str = last_relaxed_vertex
    for _ in range(n):
        assert parent[curr] is not None
        curr = parent[curr]  # type: ignore[assignment]

    # Truy vết vòng lặp giao dịch khép kín theo chiều thuận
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


# Minh họa trên sổ lệnh báo giá ngoại hối 4 đồng tiền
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
print(f"Vòng giao dịch Arbitrage phát hiện được: {' -> '.join(loop)}")
print(f"Hệ số nhân vốn: {mult:.5f} (Lãi phi rủi ro +{(mult - 1) * 100:.2f}% mỗi vòng)")
```

---

## 8. Checklist Tổng kết & Câu hỏi Ôn tập Phân tích

### 8.1. Checklist Tự đánh giá Kiến thức Cốt lõi

- [ ] Tôi có thể phát biểu chính xác **Bổ đề Bắt tay (*Handshaking Lemma*)** cho cả đồ thị vô hướng ($\sum \deg(v) = 2|E|$) lẫn có hướng ($\sum \deg^-(v) = \sum \deg^+(v) = |E|$), và đặc trưng cây thông qua hệ thức $|E| = |V| - 1$?
- [ ] Tôi hiểu rõ vì sao **Danh sách kề** ($\Theta(|V| + |E|)$) vượt trội hoàn toàn so với **Ma trận kề** ($\Theta(|V|^2)$) trên các mạng lưới đồ thị thưa quy mô lớn?
- [ ] Tôi luôn sử dụng `collections.deque` khi cài đặt **BFS** ($O(|V| + |E|)$), biết cách truy vết đường đi ngắn nhất không trọng số qua bảng `parent` và kiểm tra đồ thị hai phía bằng tô 2 màu?
- [ ] Tôi giải thích được sự khác biệt bản chất giữa kiểm tra chu trình **vô hướng** (`v != parent[u]`) và kiểm tra chu trình **có hướng** bằng 3 trạng thái màu (`WHITE / GRAY / BLACK`) để bắt cung ngược trỏ vào đỉnh `GRAY`?
- [ ] Tôi có thể cài đặt thành thạo cả hai thuật toán **Sắp xếp Tô-pô** trên DAG (**Thuật toán Kahn** và **Đảo ngược hậu thứ tự DFS**) kèm cơ chế báo lỗi khi có chu trình?
- [ ] Tôi tự cài đặt được cấu trúc **Disjoint Set Union (Union-Find)** với Path Compression và Union by Rank ($O(\alpha(|V|))$), đồng thời vận dụng **Tính chất Lát cắt (*Cut Property*)** để so sánh hai thuật toán MST **Kruskal** và **Prim**?
- [ ] Tôi dựng được phản ví dụ DAG 3 đỉnh chứng minh **Dijkstra** thất bại khi có cạnh trọng số âm, và cài đặt được **Bellman-Ford** để tìm SSSP với trọng số âm cũng như phát hiện chu trình âm?

---

### 8.2. Câu hỏi Ôn tập Lý thuyết & Phân tích Độ phức tạp

1. **Biểu diễn Đồ thị & Quy mô Bộ nhớ (Đồ thị Thưa vs. Dày):**  
   Một hệ thống giám sát thanh toán liên ngân hàng theo dõi $|V| = 200{,}000$ tài khoản doanh nghiệp với $|E| = 1{,}200{,}000$ luồng chuyển tiền có hướng. Hãy so sánh độ phức tạp tiệm cận và ước tính dung lượng RAM thực tế giữa Ma trận kề và Danh sách kề, đồng thời xác định thời gian chạy tiệm cận của thuật toán BFS xuất phát từ một tài khoản bị cảnh báo dưới mỗi cách biểu diễn.

2. **Bẫy Phát hiện Chu trình trên Đồ thị Có hướng:**  
   Một sinh viên đem đoạn mã phát hiện chu trình vô hướng (`if v in visited and v != parent: return True`) áp dụng trực tiếp cho đồ thị có hướng. Hãy xây dựng một **DAG 4 đỉnh** cụ thể khiến đoạn mã trên kết luận nhầm là có chu trình, và giải thích cách mô hình 3 màu (`WHITE`, `GRAY`, `BLACK`) khắc phục triệt để lỗi này.

3. **Tính Duy nhất của Thứ tự Tô-pô & Đường đi Hamilton:**  
   Chứng minh rằng một DAG $G = (V, E)$ có thứ tự tô-pô **duy nhất** **khi và chỉ khi** $G$ chứa một đường đi có hướng đi qua tất cả $|V|$ đỉnh (đường đi Hamilton). Làm thế nào để kiểm tra tính duy nhất này ngay trong quá trình chạy **Thuật toán Kahn** với độ phức tạp $O(|V| + |E|)$? *(Gợi ý: quan sát kích thước `len(queue)` tại mỗi vòng lặp!)*

4. **Bất biến của MST vs. Sai lệch Đường đi Ngắn nhất khi Dịch chuyển Trọng số $+C$:**  
   Giả sử ta cộng thêm một hằng số $+100$ vào trọng số của **tất cả** các cạnh trên một đồ thị vô hướng liên thông $G$ có trọng số dương.  
   (a) Tập hợp các Cây khung nhỏ nhất (MST) của $G$ có thay đổi không? Hãy chứng minh dựa trên tính chất $|E_T| = |V| - 1$.  
   (b) Tập hợp các Đường đi ngắn nhất từ nguồn $s$ (SSSP) có giữ nguyên không? Hãy đưa ra phản ví dụ 3 đỉnh để giải thích vì sao thủ thuật cộng hằng số dương không thể dùng để "cứu" thuật toán Dijkstra trên đồ thị có cạnh âm.

5. **Điểm Giao cắt Độ phức tạp giữa Kruskal và Prim trên Đồ thị Đầy đủ:**  
   Giả sử $G$ là đồ thị đầy đủ rất dày với $|E| = \Theta(|V|^2)$ có trọng số thực tùy ý. Hãy so sánh độ phức tạp thời gian của Thuật toán Kruskal, Thuật toán Prim dùng Binary Min-Heap (`heapq`), và Thuật toán Prim dùng mảng 1 chiều kích thước $|V|$ (không dùng heap). Thuật toán nào nhanh nhất về mặt tiệm cận khi $|E| = \Theta(|V|^2)$?

6. **Phân tích Kỹ thuật Xóa lười (*Lazy Deletion*) trong Dijkstra với `heapq`:**  
   Vì sao cài đặt Dijkstra bằng `heapq` trong Python có thể đẩy tối đa tới $|E|$ bản sao đỉnh vào heap (thay vì giữ tối đa $|V|$ phần tử như khi có `decrease_key`), nhưng trên đơn đồ thị vẫn đạt độ phức tạp thời gian trường hợp xấu nhất là $O((|V| + |E|) \log |V|)$? Hãy biểu diễn $\log |E|$ theo $\log |V|$ để chứng minh chặt chẽ.

7. **Mở rộng Bài toán FX Arbitrage có Phí Giao dịch (*Transaction Fees*):**  
   Trong Tình huống 7.2, giả sử mỗi giao dịch đổi tiền $(u \to v)$ bị sàn thu mức phí hoa hồng theo tỷ lệ $\tau \in (0, 1)$ (ví dụ $\tau = 0.002$ ứng với phí $0.2\%$), nghĩa là $1$ đơn vị tiền $u$ thực nhận về $(1 - \tau) \cdot R(u \to v)$ đơn vị tiền $v$. Công thức trọng số cạnh $w(u, v)$ đưa vào thuật toán Bellman-Ford cần điều chỉnh như thế nào để chu trình âm tồn tại khi và chỉ khi vòng giao dịch vẫn sinh lời ròng **sau khi đã trừ mọi chi phí giao dịch**?
