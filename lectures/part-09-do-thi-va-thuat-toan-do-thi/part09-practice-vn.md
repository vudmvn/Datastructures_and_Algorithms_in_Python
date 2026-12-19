# 📝 Hệ thống Bài tập Thực hành: Đồ thị và các Thuật toán Đồ thị Cốt lõi (Graphs & Core Graph Algorithms Practice Set)

**Cập nhật lần cuối:** 19 tháng 12 năm 2026

> **Học phần:** Cấu trúc Dữ liệu và Giải thuật với Python (DSAI1002)  
> **Giảng viên:** TS. Vũ Đức Minh (`minhvd@neu.edu.vn`) – Trường Đại học Kinh tế Quốc dân (NEU)  
> **Chủ đề:** Đồ thị và các Thuật toán Đồ thị Cốt lõi (Part 09: Graphs & Core Graph Algorithms)  
> **Tài liệu tham khảo:** Cormen et al. (*Introduction to Algorithms – CLRS*, 4th Ed., Part VI); Goodrich, Tamassia & Goldwasser (*Data Structures and Algorithms in Python*, Chapter 14); Narasimha Karumanchi (*Data Structures and Algorithmic Thinking with Python*, Chapter 9).  
> **Cấu trúc bộ tài liệu:**
> - **Phần 1:** Câu hỏi Trắc nghiệm & Lý thuyết Cốt lõi (12 câu Quiz trắc nghiệm `Quiz 01`–`Quiz 12` có đáp án và giải thích chi tiết)
> - **Phần 2:** Bài tập Tự luận, Phân tích Đồ thị & Mô phỏng Vết Thuật toán (5 bài toán chuyên sâu `T1`–`T5`)
> - **Phần 3:** Cài đặt Cấu trúc Đồ thị & Thuật toán Cốt lõi (`C01`–`C03`: Biểu diễn Đồ thị, BFS/DFS, Union-Find & MST, Dijkstra & Bellman-Ford)
> - **Phần 4:** Bài tập Lập trình Cơ bản – Easy / Foundational Level (6 bài toán chuẩn LeetCode & GeeksforGeeks `01`–`06`)
> - **Phần 5:** Bài tập Lập trình Trung bình – Medium Level (6 bài toán chuẩn LeetCode & GeeksforGeeks `07`–`12`)

---

## 📌 Bảng Tổng hợp Bài tập Luyện Code (LeetCode & GeeksforGeeks)

### Nhóm I: Cài đặt Cấu trúc Đồ thị & Thuật toán Cốt lõi (Core Graph Structures & Algorithms)

| STT | Tên bài toán | Cấu trúc | Thao tác & Thuật toán trọng tâm | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| C01 | **Graph Representation, BFS & DFS Cycle Suite** (Biểu diễn Đồ thị, BFS & Chu trình DFS) | Graph / Digraph | Danh sách kề, BFS đường đi ngắn nhất không trọng số, chu trình vô hướng & có hướng 3 màu | — | [GfG BFS](https://www.geeksforgeeks.org/problems/bfs-traversal-of-graph/1) \| [GfG Undirected Cycle](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1) \| [GfG Directed Cycle](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1) |
| C02 | **Disjoint Set Union & Minimum Spanning Tree** (Union-Find, Kruskal & Prim MST) | DSU + Min-Heap | Nén đường đi, Hợp theo hạng $O(\alpha(V))$, Kruskal $O(E \log E)$ & Prim $O(E \log V)$ | — | [GfG Disjoint Set](https://www.geeksforgeeks.org/problems/disjoint-set-union-find/1) \| [GfG Minimum Spanning Tree](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1) |
| C03 | **Single-Source Shortest Paths Suite** (Đường đi ngắn nhất: Dijkstra & Bellman-Ford) | Min-Heap / Edge List | Nới lỏng cạnh, Dijkstra xóa lười (`heapq`), Bellman-Ford & phát hiện chu trình âm | — | [GfG Dijkstra](https://www.geeksforgeeks.org/problems/implementing-dijkstra-set-1-adjacency-matrix/1) \| [GfG Bellman-Ford](https://www.geeksforgeeks.org/problems/distance-from-the-source-bellman-ford-algorithm/1) |

### Nhóm II: Bài tập Lập trình Thuật toán – Mức độ Cơ bản / Nền tảng (Easy / Foundational Level)

| STT | Tên bài toán | Cấp độ | Kỹ thuật trọng tâm | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| 01 | **Find if Path Exists in Graph** (Kiểm tra liên thông hai đỉnh) | 🟢 Easy | BFS Queue $O(V + E)$ / Disjoint Set Union | [#1971](https://leetcode.com/problems/find-if-path-exists-in-graph/) | [GfG Practice](https://www.geeksforgeeks.org/problems/find-whether-path-exist5238/1) |
| 02 | **Find the Town Judge** (Tìm thẩm phán thị trấn) | 🟢 Easy | Cân bằng Bậc vào & Bậc ra ($\deg^-(v) - \deg^+(v) = n - 1$) | [#997](https://leetcode.com/problems/find-the-town-judge/) | [GfG Practice](https://www.geeksforgeeks.org/problems/the-celebrity-problem/1) |
| 03 | **Flood Fill** (Tô màu lan truyền trên lưới) | 🟢 Easy | Duyệt lưới ẩn 2D bằng BFS / DFS + Chốt chặn trùng màu | [#733](https://leetcode.com/problems/flood-fill/) | [GfG Practice](https://www.geeksforgeeks.org/problems/flood-fill-algorithm1856/1) |
| 04 | **Number of Islands** (Đếm số lượng hòn đảo) | 🟢 Foundational | Đếm thành phần liên thông trên đồ thị lưới 2D | [#200](https://leetcode.com/problems/number-of-islands/) | [GfG Practice](https://www.geeksforgeeks.org/problems/find-the-number-of-islands/1) |
| 05 | **Clone Graph** (Sao chép sâu đồ thị liên thông) | 🟢 Foundational | BFS / DFS kết hợp Bảng băm ánh xạ `old_to_clone` | [#133](https://leetcode.com/problems/clone-graph/) | [GfG Practice](https://www.geeksforgeeks.org/problems/clone-graph/1) |
| 06 | **Number of Provinces** (Đếm số tỉnh / Thành phần liên thông) | 🟢 Foundational | DFS trên Ma trận kề / Gom cụm bằng Union-Find | [#547](https://leetcode.com/problems/number-of-provinces/) | [GfG Practice](https://www.geeksforgeeks.org/problems/number-of-provinces/1) |

### Nhóm III: Bài tập Lập trình Thuật toán – Mức độ Trung bình (Medium Level)

| STT | Tên bài toán | Cấp độ | Kỹ thuật trọng tâm | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| 07 | **Course Schedule I & II** (Lập lịch môn học tiên quyết) | 🟡 Medium | Sắp xếp Tô-pô bằng Thuật toán Bậc vào của Kahn | [#207](https://leetcode.com/problems/course-schedule/) \| [#210](https://leetcode.com/problems/course-schedule-ii/) | [GfG Practice](https://www.geeksforgeeks.org/problems/prerequisite-tasks/1) |
| 08 | **Is Graph Bipartite?** (Kiểm tra đồ thị hai phía) | 🟡 Medium | Tô 2 màu bằng BFS qua mọi thành phần liên thông | [#785](https://leetcode.com/problems/is-graph-bipartite/) | [GfG Practice](https://www.geeksforgeeks.org/problems/bipartite-graph/1) |
| 09 | **Rotting Oranges** (Cam hỏng lan truyền đồng thời) | 🟡 Medium | Duyệt BFS Đa nguồn theo từng lớp thời gian (*Multi-Source BFS*) | [#994](https://leetcode.com/problems/rotting-oranges/) | [GfG Practice](https://www.geeksforgeeks.org/problems/rotten-oranges2536/1) |
| 10 | **Redundant Connection** (Tìm cạnh dư thừa tạo chu trình) | 🟡 Medium | Phát hiện chu trình tăng dần bằng Union-Find | [#684](https://leetcode.com/problems/redundant-connection/) | [GfG Practice](https://www.geeksforgeeks.org/problems/redundant-connection/1) |
| 11 | **Min Cost to Connect All Points** (Chi phí tối thiểu nối các điểm) | 🟡 Medium | Cây khung nhỏ nhất Prim tối ưu đồ thị dày $O(V^2)$ / Kruskal | [#1584](https://leetcode.com/problems/min-cost-to-connect-all-points/) | [GfG Practice](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1) |
| 12 | **Network Delay Time & Cheapest Flights Within K Stops** | 🟡 Medium | Dijkstra (`heapq`) & Bellman-Ford giới hạn $K+1$ vòng | [#743](https://leetcode.com/problems/network-delay-time/) \| [#787](https://leetcode.com/problems/cheapest-flights-within-k-stops/) | [GfG Practice](https://www.geeksforgeeks.org/problems/cheapest-flights-within-k-stops/1) |

---

# Phần 1: Câu hỏi Trắc nghiệm & Lý thuyết Cốt lõi (Conceptual Quizzes)

### Quiz 01. Bổ đề Bắt tay (Handshaking Lemma) và tính chẵn lẻ của bậc đỉnh
Cho một đồ thị vô hướng đơn $G = (V, E)$ gồm $|V| = 9$ đỉnh. Nếu có $6$ đỉnh có bậc bằng $3$ và $2$ đỉnh có bậc bằng $4$, thì khẳng định nào sau đây là **chính xác** về bậc của đỉnh thứ $9$ và tổng số cạnh $|E|$?

- [ ] A. Đỉnh thứ $9$ có thể có bậc bằng $3$, khi đó $|E| = 14.5$.
- [ ] B. Đỉnh thứ $9$ bắt buộc phải có bậc **chẵn** (ví dụ $\deg(v_9) = 2 \implies |E| = 14$), vì theo Bổ đề Bắt tay $\sum_{v \in V} \deg(v) = 2|E|$ nên số lượng đỉnh bậc lẻ trong mọi đồ thị vô hướng luôn là một số chẵn.
- [ ] C. Đỉnh thứ $9$ bắt buộc phải có bậc **lẻ** để tổng bậc chia hết cho $2$.
- [ ] D. Tổng bậc của các đỉnh trong đồ thị vô hướng luôn bằng $|E|$.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- Theo **Bổ đề Bắt tay (*Handshaking Lemma*)**, mỗi cạnh vô hướng $\{u, v\} \in E$ đóng góp đúng $2$ đơn vị vào tổng bậc của toàn đồ thị ($1$ cho $u$ và $1$ cho $v$):
  $$\sum_{v \in V} \deg(v) = 2|E|$$
- Tổng của $8$ đỉnh đã biết là $6 \times 3 + 2 \times 4 = 18 + 8 = 26$ (số chẵn). Để $26 + \deg(v_9) = 2|E|$ là một số chẵn, $\deg(v_9)$ bắt buộc phải là **số chẵn** (ví dụ $0, 2, 4, 6, 8$). Chẳng hạn nếu $\deg(v_9) = 2$ thì tổng bậc là $28 \implies |E| = 14$ cạnh.
- Hệ quả tổng quát: Trong mọi đồ thị vô hướng, **số lượng các đỉnh có bậc lẻ luôn là một số chẵn**. (Với đồ thị có hướng, bất biến tương ứng là $\sum_{v \in V} \deg^-(v) = \sum_{v \in V} \deg^+(v) = |E|$).

</details>

---

### Quiz 02. So sánh Ma trận kề (Adjacency Matrix) và Danh sách kề (Adjacency List) trên đồ thị thưa
Xét một đồ thị thưa (*sparse graph*) có $|V|$ đỉnh và $|E| = \Theta(|V|)$ cạnh. Nhận định nào sau đây đánh giá **đúng nhất** chi phí không gian lưu trữ và thời gian duyệt toàn bộ các đỉnh kề của một đỉnh $u$?

- [ ] A. Ma trận kề tốn $\Theta(|V| + |E|)$ bộ nhớ và duyệt các đỉnh kề của $u$ trong $\Theta(\deg(u))$.
- [ ] B. Danh sách kề tốn $\Theta(|V|^2)$ bộ nhớ nhưng kiểm tra sự tồn tại của cạnh $(u, v)$ trong $O(1)$.
- [ ] C. Ma trận kề tốn $\Theta(|V|^2)$ bộ nhớ và mất $\Theta(|V|)$ thời gian để tìm các đỉnh kề của $u$; trong khi Danh sách kề chỉ tốn $\Theta(|V| + |E|)$ bộ nhớ và duyệt trực tiếp các đỉnh kề của $u$ trong $\Theta(\deg(u))$ thời gian.
- [ ] D. Hai cách biểu diễn có cùng độ phức tạp thời gian $\Theta(|V| + |E|)$ khi chạy thuật toán BFS.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: C**

**Giải thích:**
- **Ma trận kề** cấp phát mảng 2 chiều $|V| \times |V|$, luôn tiêu tốn $\Theta(|V|^2)$ bộ nhớ bất kể đồ thị có ít cạnh đến đâu. Để liệt kê các đỉnh kề của $u$, ta buộc phải quét hết hàng thứ $u$ gồm $|V|$ cột $\implies \Theta(|V|)$ mỗi đỉnh, khiến BFS/DFS trên ma trận kề tốn $\Theta(|V|^2)$.
- **Danh sách kề** chỉ lưu mảng $|V|$ danh sách và đúng các cạnh thực sự tồn tại ($|E|$ phần tử cho đồ thị có hướng, $2|E|$ cho đồ thị vô hướng) $\implies$ không gian $\Theta(|V| + |E|)$, duyệt đỉnh kề của $u$ tốn đúng $\Theta(\deg(u))$, và BFS/DFS toàn đồ thị đạt tối ưu tuyến tính $\Theta(|V| + |E|)$.

</details>

---

### Quiz 03. Tại sao BFS đảm bảo Đường đi ngắn nhất trên đồ thị không trọng số còn DFS thì không?
Trên một đồ thị không trọng số (hoặc mọi cạnh đều có cùng trọng số dương bằng $1$), tại sao **Tìm kiếm theo chiều rộng (BFS)** từ đỉnh nguồn $s$ luôn tìm được đường đi có ít cạnh nhất tới mọi đỉnh $v$ khả đạt, trong khi **Tìm kiếm theo chiều sâu (DFS)** không có bảo chứng này?

- [ ] A. Vì BFS sử dụng ngăn xếp LIFO ưu tiên các đỉnh mới nhất.
- [ ] B. Vì BFS sử dụng hàng đợi FIFO (`collections.deque`), duy trì bất biến duyệt theo từng lớp khoảng cách tăng dần $d = 0, 1, 2, \dots$: mọi đỉnh ở khoảng cách $k$ đều được thăm và đưa vào hàng đợi trước bất kỳ đỉnh nào ở khoảng cách $k + 1$; ngược lại DFS có thể đào sâu theo một nhánh vòng vèo dài nhiều cạnh trước khi chạm tới cạnh trực tiếp.
- [ ] C. Vì BFS sắp xếp các cạnh theo thứ tự trọng số tăng dần trước khi duyệt.
- [ ] D. Vì DFS không thể thăm hết tất cả các đỉnh trong thành phần liên thông chứa $s$.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- Hàng đợi FIFO của **BFS** thỏa mãn *Bất biến hai mức khoảng cách*: tại mọi thời điểm, hàng đợi chỉ chứa các đỉnh thuộc tối đa hai lớp liên tiếp $[k, k+1]$ theo thứ tự không giảm. Ngay lần đầu tiên một đỉnh $v$ được khám phá từ $u$, giá trị `dist[v] = dist[u] + 1` chắc chắn là số cạnh tối thiểu từ $s$ đến $v$.
- Ngược lại, **DFS** đi sâu tối đa theo nhánh đầu tiên gặp được. Ví dụ với tam giác có cạnh $s \to a \to t$ và cạnh trực tiếp $s \to t$: nếu DFS xét nhánh $a$ trước, nó sẽ ghi nhận đường đi $s \to a \to t$ (dài $2$ cạnh) thay vì đường đi tối ưu $s \to t$ (dài $1$ cạnh).

</details>

---

### Quiz 04. Phát hiện chu trình trên Đồ thị vô hướng vs. Đồ thị có hướng (DFS 3 màu)
Tại sao thuật toán kiểm tra chu trình dùng tập `visited` đơn giản (báo có chu trình ngay khi gặp lại một đỉnh đã `visited` khác đỉnh cha trực tiếp) hoạt động đúng trên **đồ thị vô hướng**, nhưng lại gây ra **báo động giả (*false positive*)** trên **đồ thị có hướng**?

- [ ] A. Vì đồ thị có hướng không thể chứa chu trình độ dài lớn hơn $3$.
- [ ] B. Vì trên đồ thị có hướng không chu trình dạng hình thoi (*Diamond DAG*: $A \to B \to D$ và $A \to C \to D$), đỉnh $D$ được thăm và kết thúc hoàn toàn ở nhánh thứ nhất; khi nhánh thứ hai duyệt cạnh chéo $C \to D$, $D$ đã nằm trong `visited` dù không hề có đường quay ngược lên tổ tiên. Do đó, đồ thị có hướng bắt buộc dùng **DFS 3 màu** (`WHITE`, `GRAY`, `BLACK`) và chỉ kết luận có chu trình khi gặp cạnh ngược (*back edge*) nối tới một đỉnh đang mang màu **`GRAY`** (đang nằm trên ngăn xếp đệ quy hiện hành).
- [ ] C. Vì trên đồ thị có hướng cần dùng BFS thay vì DFS mới tìm được chu trình.
- [ ] D. Vì đồ thị vô hướng luôn có ít cạnh hơn đồ thị có hướng cùng số đỉnh.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- Trên **đồ thị vô hướng**, cây DFS chỉ tạo ra *cạnh cây (tree edges)* và *cạnh ngược (back edges)* — không bao giờ tồn tại *cạnh chéo (cross edges)* giữa hai nhánh đã hoàn tất. Vì vậy, hễ gặp đỉnh `visited` không phải `parent` trực tiếp thì chắc chắn đó là cạnh ngược khép kín chu trình.
- Trên **đồ thị có hướng**, ngoài cạnh cây và cạnh ngược còn tồn tại **cạnh xuôi (*forward edge*)** và **cạnh chéo (*cross edge*)** trỏ sang các đỉnh đã kết thúc duyệt (**`BLACK`**). Một chu trình có hướng xuất hiện **khi và chỉ khi** tồn tại một cạnh $(u \to v)$ trỏ tới đỉnh $v$ đang ở trạng thái **`GRAY`** (tức $v$ là tổ tiên đang hoạt động của $u$ trên ngăn xếp đệ quy).

</details>

---

### Quiz 05. Điều kiện cần và đủ để tồn tại Thứ tự Tô-pô (Topological Sort)
Cho đồ thị có hướng $G = (V, E)$. Một phép sắp xếp tuyến tính các đỉnh $v_1, v_2, \dots, v_{|V|}$ sao cho mọi cạnh có hướng $(u \to v) \in E$ đều có $u$ đứng trước $v$ tồn tại **khi và chỉ khi**:

- [ ] A. $G$ là đồ thị liên thông mạnh (*Strongly Connected*).
- [ ] B. $G$ là đồ thị hai phía (*Bipartite Graph*).
- [ ] C. $G$ là **Đồ thị có hướng không chu trình (DAG – Directed Acyclic Graph)**.
- [ ] D. $G$ có đúng một đỉnh có bậc vào bằng $0$ và một đỉnh có bậc ra bằng $0$.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: C**

**Giải thích:**
- **Chiều thuận ($\implies$):** Nếu tồn tại chu trình $c_1 \to c_2 \to \dots \to c_k \to c_1$, thì trong mọi thứ tự tuyến tính sẽ có một đỉnh xuất hiện đầu tiên trong chu trình đó, giả sử $c_1$. Nhưng cạnh $c_k \to c_1$ đòi hỏi $c_k$ phải đứng trước $c_1$ — mâu thuẫn!
- **Chiều đảo ($\Longleftarrow$):** Mọi DAG hữu hạn khác rỗng luôn có ít nhất một đỉnh bậc vào $\deg^-(u) = 0$. Khi loại bỏ $u$ và các cạnh đi ra từ $u$, phần còn lại vẫn là một DAG. Quy nạp theo $|V|$ chứng minh luôn xây dựng được thứ tự Tô-pô hợp lệ (chính là cơ sở của **Thuật toán Kahn**; nếu số đỉnh lấy ra khỏi hàng đợi Kahn $< |V|$, đồ thị chắc chắn chứa chu trình).

</details>

---

### Quiz 06. Độ phức tạp của Cấu trúc Các tập hợp rời nhau (Union-Find / DSU)
Khi cài đặt cấu trúc **Disjoint Set Union (Union-Find)** quản lý $V$ phần tử bằng cách kết hợp đồng thời cả hai kỹ thuật tối ưu: **Nén đường đi (*Path Compression*)** trong hàm `find(x)` và **Hợp theo hạng / kích thước (*Union by Rank / Size*)** trong hàm `union(x, y)`, độ phức tạp thời gian khấu hao (*amortized*) cho mỗi thao tác là:

- [ ] A. $O(V)$
- [ ] B. $O(\log V)$ chặt không thể giảm hơn
- [ ] C. $O(\alpha(V))$ — trong đó $\alpha(V)$ là hàm nghịch đảo Ackermann tăng cực chậm ($\alpha(V) \le 4$ với mọi quy mô dữ liệu thực tế, gần như hằng số $O(1)$).
- [ ] D. $O(V \log V)$

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: C**

**Giải thích:**
- Nếu không tối ưu, cây đại diện tập hợp có thể suy biến thành chuỗi thẳng cao $O(V)$.
- Chỉ dùng *Union by Rank* giới hạn chiều cao cây ở mức $O(\log V)$.
- Khi kết hợp cả **Union by Rank** lẫn **Path Compression** (`parent[x] = find(parent[x])`, gắn trực tiếp mọi nút trên đường truy vấn vào gốc), định lý Tarjan (1975) chứng minh $m$ thao tác trên $V$ phần tử chỉ tốn $O((m + V)\,\alpha(V))$, tức $O(\alpha(V)) \approx O(1)$ khấu hao cho mỗi lệnh `find` hoặc `union`.

</details>

---

### Quiz 07. So sánh Thuật toán Kruskal và Prim tìm Cây khung nhỏ nhất (MST)
Xét đồ thị vô hướng liên thông có trọng số $G = (V, E)$. Nhận định nào sau đây là **chính xác nhất** khi lựa chọn giữa thuật toán **Kruskal** và **Prim** trên đồ thị thưa (*sparse*, $|E| = \Theta(|V|)$) so với đồ thị dày (*dense*, $|E| = \Theta(|V|^2)$)?

- [ ] A. Kruskal luôn nhanh hơn Prim trên đồ thị dày $|E| = \Theta(|V|^2)$ vì việc sắp xếp $|V|^2$ cạnh chỉ tốn $O(|V|)$.
- [ ] B. Trên đồ thị thưa, cả Kruskal $O(|E| \log |E|)$ và Prim dùng Binary Heap $O(|E| \log |V|)$ đều đạt $O(|V| \log |V|)$; nhưng trên **đồ thị dày** ($|E| \approx |V|^2$, ví dụ đồ thị đầy đủ nối mọi cặp điểm trên mặt phẳng), cài đặt **Prim dùng mảng khoảng cách không dùng Heap** đạt $O(|V|^2)$ tối ưu hơn hẳn $O(|V|^2 \log |V|)$ của Kruskal và Heap-Prim.
- [ ] C. Kruskal và Prim luôn tạo ra hai cây khung có tổng trọng số khác nhau.
- [ ] D. Thuật toán Prim không thể áp dụng nếu đồ thị có cạnh mang trọng số âm.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- **Kruskal** phải sắp xếp toàn bộ danh sách cạnh nên mất $O(|E| \log |E|) = O(|E| \log |V|)$. Khi $|E| = \Theta(|V|^2)$, chi phí này là $\Theta(|V|^2 \log |V|)$ và tốn $\Theta(|V|^2)$ bộ nhớ nếu sinh trước toàn bộ danh sách cạnh.
- **Prim không dùng Heap** (duyệt mảng `min_dist` kích thước $|V|$ trong mỗi bước của $|V|$ bước) tốn đúng $|V| \times O(|V|) + O(|E|) = O(|V|^2)$ thời gian và chỉ $O(|V|)$ bộ nhớ phụ — tối ưu tuyệt đối cho đồ thị dày/đầy đủ (như Bài 11 – LeetCode #1584). *(Lưu ý: Cả Kruskal lẫn Prim đều hoạt động hoàn toàn đúng ngay cả khi đồ thị có cạnh trọng số âm, miễn là đồ thị vô hướng liên thông!).*

</details>

---

### Quiz 08. Vì sao Thuật toán Dijkstra thất bại khi có cạnh trọng số âm?
Nguyên nhân toán học cốt lõi khiến **Thuật toán Dijkstra** chuẩn (đánh dấu mỗi đỉnh lấy ra khỏi Min-Heap là đã chốt vĩnh viễn) tính sai đường đi ngắn nhất trên đồ thị có cạnh trọng số âm — ngay cả khi đồ thị không có chu trình âm — là gì?

- [ ] A. Vì cấu trúc dữ liệu `heapq` trong Python không cho phép đẩy số âm vào hàng đợi ưu tiên.
- [ ] B. Vì bất biến tham lam của Dijkstra giả định rằng khi đỉnh $u$ có `dist[u]` nhỏ nhất trong tập chưa chốt được lấy ra, không một đường đi nào đi vòng qua đỉnh chưa chốt $v$ (`dist[v] >= dist[u]`) có thể tạo ra đường đi ngắn hơn tới $u$; giả định này sụp đổ khi tồn tại cạnh âm $w(v \to u) < 0$ làm cho `dist[v] + w(v, u) < dist[u]`.
- [ ] C. Ta chỉ cần cộng một hằng số dương $+C$ đủ lớn vào tất cả các cạnh để biến mọi trọng số thành không âm rồi chạy Dijkstra là luôn ra đúng đường đi ngắn nhất ban đầu.
- [ ] D. Vì cạnh âm làm số đỉnh của đồ thị tăng lên vô hạn.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- Tính đúng đắn của Dijkstra dựa hoàn toàn vào tính đơn điệu không giảm của độ dài đường đi khi nối thêm cạnh ($w(e) \ge 0 \implies d[v] + w(v, u) \ge d[v] \ge d[u]$). Khi có cạnh $w(v, u) < 0$, một đỉnh $v$ có khoảng cách ban đầu lớn hơn vẫn có thể "kéo giảm" khoảng cách của đỉnh $u$ đã bị chốt trước đó!
- **Bác bỏ phương án C (Bẫy kinh điển):** Việc cộng thêm hằng số $+C$ vào mọi cạnh làm thay đổi thứ tự ưu tiên giữa các đường đi có **số lượng cạnh khác nhau**: một đường đi gồm $k$ cạnh bị cộng thêm $k \cdot C$, trong khi đường đi trực tiếp $1$ cạnh chỉ bị cộng thêm $1 \cdot C$, dẫn đến kết quả đường đi tối ưu bị sai lệch hoàn toàn!

</details>

---

### Quiz 09. Số vòng nới lỏng cạnh và Phát hiện chu trình âm trong Bellman-Ford
Trong thuật toán **Bellman-Ford** tìm đường đi ngắn nhất từ nguồn $s$ trên đồ thị có hướng $G = (V, E)$, tại sao thuật toán thực hiện tối đa $|V| - 1$ vòng nới lỏng toàn bộ tập cạnh $E$, và điều gì được kết luận nếu ở vòng kiểm tra thứ $|V|$ vẫn còn ít nhất một cạnh $(u, v)$ thỏa mãn `dist[u] + w(u, v) < dist[v]`?

- [ ] A. Cần $|V| - 1$ vòng vì mỗi đỉnh có bậc tối đa $|V| - 1$; nếu vòng thứ $|V|$ còn giảm được thì đồ thị không liên thông.
- [ ] B. Mọi đường đi đơn (*simple path* không lặp đỉnh) trong đồ thị $|V|$ đỉnh chứa tối đa $|V| - 1$ cạnh, nên sau $|V| - 1$ vòng nới lỏng, mọi khoảng cách ngắn nhất hữu hạn đều đã hội tụ; nếu vòng thứ $|V|$ vẫn còn cạnh giảm được khoảng cách thì đồ thị chắc chắn chứa **chu trình trọng số âm (*negative-weight cycle*)** khả đạt từ $s$.
- [ ] C. Nếu vòng thứ $|V|$ còn giảm được thì chỉ cần chạy thêm $1$ vòng nữa là hội tụ.
- [ ] D. Độ phức tạp thời gian trường hợp xấu nhất của Bellman-Ford là $O(|E| \log |V|)$.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- Theo *Bổ đề Nới lỏng Đường đi (Path-Relaxation Property)*, nếu đường đi ngắn nhất từ $s$ đến $v$ là $\langle s = v_0, v_1, \dots, v_k = v \rangle$ với $k \le |V| - 1$ cạnh, thì sau vòng lặp thứ $i$, `dist[v_i]` đã đạt giá trị ngắn nhất thực sự. Do đó $|V| - 1$ vòng (chi phí $O(|V| \cdot |E|)$) là đủ cho mọi đường đi đơn.
- Nếu ở vòng thứ $|V|$, một đường đi dài $|V|$ cạnh vẫn làm giảm `dist[v]`, theo Nguyên lý Chuồng bồ câu đường đi có $|V| + 1$ đỉnh này bắt buộc lặp lại ít nhất một đỉnh — và chu trình lặp đó phải có tổng trọng số $< 0$ (nếu $\ge 0$ thì việc đi thêm chu trình không thể làm giảm khoảng cách nghiêm ngặt).

</details>

---

### Quiz 10. Điều kiện đặc trưng của Đồ thị hai phía (Bipartite Graph)
Một đồ thị vô hướng $G = (V, E)$ là **Đồ thị hai phía (*Bipartite Graph*)** — tức tập đỉnh $V$ có thể phân hoạch thành hai tập rời nhau $V_1 \cup V_2$ sao cho không có cạnh nào nối hai đỉnh cùng tập (khả tô 2 màu) — **khi và chỉ khi**:

- [ ] A. Đồ thị $G$ không chứa bất kỳ chu trình nào (phải là một cây hoặc rừng).
- [ ] B. Mọi đỉnh trong $G$ đều có bậc chẵn.
- [ ] C. Đồ thị $G$ **không chứa bất kỳ chu trình nào có độ dài lẻ (*no odd-length cycle*)**.
- [ ] D. Số lượng đỉnh $|V|$ của đồ thị là một số chẵn.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: C**

**Giải thích:**
- **Định lý König (1916):** Một đồ thị là hai phía khi và chỉ khi nó không chứa chu trình độ dài lẻ.
- Khi tô 2 màu xen kẽ $0$ và $1$ theo từng lớp BFS từ một đỉnh gốc, các đỉnh ở lớp chẵn nhận màu $0$ và lớp lẻ nhận màu $1$. Một chu trình chẵn (như hình vuông $C_4$) luôn đổi màu chẵn lần và khớp hoàn hảo; ngược lại một chu trình lẻ (như tam giác $C_3$ hay ngũ giác $C_5$) bắt buộc có một cạnh nối hai đỉnh cùng lớp khoảng cách (cùng màu), làm phát sinh xung đột màu!

</details>

---

### Quiz 11. Bất biến Số cạnh của Cây và Rừng Thành phần Liên thông
Cho đồ thị vô hướng $G = (V, E)$ có $|V| = 12$ đỉnh và không chứa bất kỳ chu trình nào (*acyclic*). Nếu đồ thị này gồm đúng $k = 3$ thành phần liên thông rời nhau (tạo thành một rừng gồm $3$ cây), thì số cạnh $|E|$ của đồ thị là bao nhiêu?

- [ ] A. $|E| = 11$
- [ ] B. $|E| = 9$
- [ ] C. $|E| = 12$
- [ ] D. $|E| = 8$

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- Một cây liên thông có $n_i$ đỉnh luôn có đúng $n_i - 1$ cạnh.
- Nếu một rừng không chu trình gồm $k$ thành phần liên thông có số đỉnh lần lượt là $n_1, n_2, \dots, n_k$ (với $\sum_{i=1}^k n_i = |V|$), thì tổng số cạnh là:
  $$|E| = \sum_{i=1}^k (n_i - 1) = \left(\sum_{i=1}^k n_i\right) - k = |V| - k$$
- Thay $|V| = 12$ và $k = 3$, ta được $|E| = 12 - 3 = 9$ cạnh.

</details>

---

### Quiz 12. Kỹ thuật Xóa lười (Lazy Deletion) khi cài đặt Dijkstra bằng `heapq` trong Python
Thư viện chuẩn `heapq` của Python không cung cấp hàm `decrease_key` trong $O(\log |V|)$ cho một phần tử đang nằm bên trong heap. Khi cài đặt thuật toán Dijkstra bằng `heapq`, kỹ thuật chuẩn mực nhất để giữ nguyên độ phức tạp $O((|V| + |E|) \log |V|)$ là gì?

- [ ] A. Sau mỗi lần cập nhật `dist[v]`, gọi `heapq.heapify(min_heap)` để xây lại heap.
- [ ] B. Dùng `min_heap.remove((old_dist, v))` để xóa bản ghi cũ trước khi đẩy bản ghi mới.
- [ ] C. Cứ đẩy trực tiếp cặp mới `(new_dist, v)` vào `min_heap`, và khi `d, u = heapq.heappop(min_heap)` lấy một phần tử ra, kiểm tra ngay `if d > dist[u]: continue` để bỏ qua các bản ghi cũ đã lỗi thời trong $O(1)$.
- [ ] D. Sắp xếp lại danh sách `min_heap.sort()` sau mỗi lần nới lỏng cạnh.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: C**

**Giải thích:**
- Các phương án A, B và D đều làm tốn $O(|V|)$ hoặc $O(|E| \log |E|)$ cho mỗi lần nới lỏng cạnh, đẩy tổng thời gian lên $O(|E| \cdot |V|)$!
- Với kỹ thuật **Xóa lười (*Lazy Deletion*)** ở phương án C: mỗi cạnh $(u, v) \in E$ chỉ được nới lỏng thành công tối đa một lần sau khi $u$ được chốt lần đầu, nên kích thước tối đa của `min_heap` không vượt quá $|E| + 1 \le |V|^2$. Vì $\log(|V|^2) = 2 \log |V| = O(\log |V|)$, mỗi thao tác `heappush`/`heappop` vẫn tốn $O(\log |V|)$, và lệnh `if d > dist[u]: continue` lọc bỏ mọi bản sao lỗi thời trong $O(1)$, bảo toàn trọn vẹn độ phức tạp $O((|V| + |E|) \log |V|)$!

</details>

---

---

# Phần 2: Bài tập Tự luận, Phân tích Đồ thị & Mô phỏng Vết Thuật toán (Theoretical & Analytical Problems)

## Bài T1. Phân tích Bộ nhớ & Thời gian: Ma trận kề vs. Danh sách kề trên Mạng Thanh toán Quy mô lớn

### Đề bài
Một nền tảng ví điện tử quốc gia vận hành mạng lưới chuyển tiền ngang hàng (*P2P Payment Network*) gồm $|V| = 10^6$ tài khoản người dùng. Quan hệ giao dịch thường xuyên được mô hình hóa thành đồ thị vô hướng đơn $G = (V, E)$, trong đó bậc trung bình của mỗi người dùng là $\bar{d} = 20$ người nhận/gửi quen thuộc.

1. Áp dụng **Bổ đề Bắt tay**, hãy tính tổng số cạnh $|E|$ và mật độ đồ thị $\rho = \frac{2|E|}{|V|(|V| - 1)}$. Nhận xét tính thưa/dày của mạng lưới.
2. Tính dung lượng RAM tối thiểu để lưu trữ đồ thị này bằng:
   - **Ma trận kề (*Adjacency Matrix*)** nếu mỗi ô chỉ dùng đúng $1\text{ byte}$ (`uint8`). Bao nhiêu phần trăm bộ nhớ chỉ chứa số $0$?
   - **Danh sách kề (*Adjacency List*)** ở dạng mảng nén các số nguyên 64-bit ($8\text{ bytes}$ mỗi số nguyên: gồm $|V|$ con trỏ đầu danh sách và $2|E|$ định danh đỉnh kề). Tính tỷ lệ tiết kiệm bộ nhớ.
3. So sánh số lượng phép toán cơ bản giữa hai cấu trúc khi thực hiện: (a) liệt kê toàn bộ bạn giao dịch trực tiếp của 1 người dùng $u$, và (b) chạy một lượt duyệt BFS toàn mạng để truy vết rửa tiền.

<details>
<summary><strong>Lời giải chi tiết</strong></summary>

### 1. Số lượng cạnh $|E|$ và Mật độ đồ thị $\rho$
- Theo Bổ đề Bắt tay:
  $$2|E| = \sum_{v \in V} \deg(v) = |V| \cdot \bar{d} = 10^6 \times 20 = 2 \times 10^7 \implies |E| = 10^7 \text{ cạnh}$$
- Mật độ đồ thị:
  $$\rho = \frac{2|E|}{|V|(|V| - 1)} = \frac{2 \times 10^7}{10^6 \times (10^6 - 1)} \approx 2 \times 10^{-5} = 0.002\%$$
- **Nhận xét:** Đây là một **đồ thị cực thưa (*ultra-sparse graph*)** điển hình trong tài chính và mạng xã hội ($|E| = 10|V| \ll |V|^2$).

### 2. Đối sánh Dung lượng Bộ nhớ RAM
- **Ma trận kề ($1\text{ byte/ô}$):**
  $$\text{Memory}_{\text{Matrix}} = |V|^2 \times 1\text{ byte} = (10^6)^2\text{ bytes} = 10^{12}\text{ bytes} = 1,000\text{ GB} = 1\text{ TB} \; (\approx 931.32\text{ GiB})$$
  Số ô khác $0$ chỉ là $2|E| = 2 \times 10^7$ trên tổng số $10^{12}$ ô $\implies$ **$99.998\%$ dung lượng $1\text{ TB}$ RAM bị lãng phí hoàn toàn chỉ để lưu số $0$!** (Nếu lưu con trỏ 8-byte trong Python, ma trận này đòi hỏi tới $8\text{ TB}$ RAM — bất khả thi trên máy chủ thông thường).
- **Danh sách kề ($8\text{ bytes/số nguyên}$):**
  $$\text{Memory}_{\text{AdjList}} = (|V| + 2|E|) \times 8\text{ bytes} = (10^6 + 2 \times 10^7) \times 8\text{ bytes} = 1.68 \times 10^8\text{ bytes} = 168\text{ MB}$$
  *(Ngay cả khi cài bằng `list[list[int]]` thuần CPython 64-bit với overhead đối tượng list ~64 bytes/đỉnh, tổng bộ nhớ cũng chỉ khoảng $\approx 250\text{–}300\text{ MB}$, nằm gọn trong RAM một chiếc laptop cá nhân!)*
- **Tỷ lệ tiết kiệm bộ nhớ:** $\frac{10^{12}}{1.68 \times 10^8} \approx \mathbf{5,952 \text{ lần}}$.

### 3. Đối sánh Số phép toán Thời gian chạy

| Tác vụ thuật toán | Ma trận kề | Danh sách kề | Chênh lệch tốc độ |
|---|---|---|---|
| **(a) Duyệt láng giềng 1-hop của đỉnh $u$** | Quét cả hàng $\|V\| = 10^6$ ô | Quét đúng $\deg(u) \approx 20$ phần tử | Nhanh hơn **$50,000\times$** |
| **(b) Duyệt BFS toàn mạng lưới** | $\Theta(\|V\|^2) = 10^{12}$ phép kiểm tra | $\Theta(\|V\| + 2\|E\|) \approx 2.1 \times 10^7$ phép kiểm tra | Nhanh hơn **$\approx 47,600\times$** (từ hàng giờ xuống $< 0.1$ giây) |

</details>

---

## Bài T2. Mô phỏng Vết Sắp xếp Tô-pô (Thuật toán Kahn) và Phát hiện Chu trình DFS 3 Màu

### Đề bài
Một pipeline xử lý dữ liệu ETL gồm $6$ tác vụ $V = \{0, 1, 2, 3, 4, 5\}$ với các cạnh phụ thuộc có hướng $(u \to v)$ nghĩa là tác vụ $u$ phải hoàn tất trước khi tác vụ $v$ bắt đầu:
$$E_1 = \{(0 \to 2),\; (0 \to 3),\; (1 \to 3),\; (1 \to 4),\; (2 \to 5),\; (3 \to 2),\; (3 \to 5),\; (4 \to 5)\}$$

1. **Phần A (Đồ thị $G_1 = (V, E_1)$):** Lập mảng bậc vào `in_degree` ban đầu và lập bảng mô phỏng từng bước hàng đợi FIFO của **Thuật toán Kahn** (khi khởi tạo và khi duyệt các đỉnh kề, xét theo thứ tự chỉ số đỉnh tăng dần) để xuất thứ tự thực thi Tô-pô hợp lệ.
2. **Phần B (Đồ thị $G_2$ khi thêm cạnh phản hồi $(5 \to 3)$):**
   - Giải thích trạng thái bế tắc (*deadlock*) của thuật toán Kahn trên $G_2$.
   - Mô phỏng từng bước thuật toán **DFS 3 màu (`WHITE=0`, `GRAY=1`, `BLACK=2`)** xuất phát từ đỉnh `0` (duyệt danh sách kề theo thứ tự tăng dần) để chỉ ra chính xác cạnh ngược (*back edge*) và khôi phục chu trình có hướng. Giải thích vì sao trên $G_1$ ban đầu, cạnh $(3 \to 2)$ không bị báo nhầm là chu trình.

<details>
<summary><strong>Lời giải chi tiết</strong></summary>

### 1. Phần A: Mô phỏng Vết Thuật toán Kahn trên $G_1$
- **Danh sách kề (sắp tăng dần):** `0: [2, 3]`, `1: [3, 4]`, `2: [5]`, `3: [2, 5]`, `4: [5]`, `5: []`.
- **Mảng bậc vào ban đầu `in_degree`:**
  $$\deg^-(0) = 0,\quad \deg^-(1) = 0,\quad \deg^-(2) = 2,\quad \deg^-(3) = 2,\quad \deg^-(4) = 1,\quad \deg^-(5) = 3$$

| Bước | Đỉnh lấy ra (`popleft`) | Các cạnh xóa & Bậc vào giảm | Mảng `in_degree` sau cập nhật `[0..5]` | Hàng đợi `queue` | Danh sách `topo_order` |
|:---:|:---:|:---|:---:|:---:|:---|
| Khởi tạo | — | Đưa mọi đỉnh có $\deg^- = 0$ vào queue | `[0, 0, 2, 2, 1, 3]` | `[0, 1]` | `[]` |
| **1** | `0` | $0 \to 2$ ($\deg^-(2): 2 \to 1$), $0 \to 3$ ($\deg^-(3): 2 \to 1$) | `[0, 0, 1, 1, 1, 3]` | `[1]` | `[0]` |
| **2** | `1` | $1 \to 3$ ($\deg^-(3): 1 \to 0 \Rightarrow$ push `3`), $1 \to 4$ ($\deg^-(4): 1 \to 0 \Rightarrow$ push `4`) | `[0, 0, 1, 0, 0, 3]` | `[3, 4]` | `[0, 1]` |
| **3** | `3` | $3 \to 2$ ($\deg^-(2): 1 \to 0 \Rightarrow$ push `2`), $3 \to 5$ ($\deg^-(5): 3 \to 2$) | `[0, 0, 0, 0, 0, 2]` | `[4, 2]` | `[0, 1, 3]` |
| **4** | `4` | $4 \to 5$ ($\deg^-(5): 2 \to 1$) | `[0, 0, 0, 0, 0, 1]` | `[2]` | `[0, 1, 3, 4]` |
| **5** | `2` | $2 \to 5$ ($\deg^-(5): 1 \to 0 \Rightarrow$ push `5`) | `[0, 0, 0, 0, 0, 0]` | `[5]` | `[0, 1, 3, 4, 2]` |
| **6** | `5` | Không có cạnh ra | `[0, 0, 0, 0, 0, 0]` | `[]` | `[0, 1, 3, 4, 2, 5]` |

- Đã lấy ra đủ $6 = |V|$ đỉnh $\implies G_1$ là một **DAG** hợp lệ với thứ tự Tô-pô: **`[0, 1, 3, 4, 2, 5]`**.

### 2. Phần B: Phân tích Đồ thị $G_2 = G_1 \cup \{(5 \to 3)\}$
- **Hành vi của Kahn trên $G_2$:** Do thêm cạnh $(5 \to 3)$, bậc vào ban đầu của đỉnh `3` tăng lên $\deg^-(3) = 3$, mảng bậc vào là `[0, 0, 2, 3, 1, 3]`.
  - Hàng đợi lần lượt lấy ra `0`, `1`, rồi `4` (`topo_order = [0, 1, 4]`).
  - Lúc này hàng đợi **rỗng**, trong khi bậc vào còn lại là `[0, 0, 1, 1, 0, 2]`: ba đỉnh `{2, 3, 5}` khóa chéo nhau ($\deg^- > 0$). Vì `len(topo_order) = 3 < 6`, Kahn kết luận chính xác **$G_2$ chứa chu trình**!
- **Mô phỏng Vết DFS 3 Màu trên $G_2$ từ đỉnh `0`:**
  1. Gọi `dfs(0)`: Tô `color[0] = GRAY`. Ngăn xếp đệ quy hiện hành: `[0]`.
  2. Xét cạnh `0 -> 2` (`color[2] == WHITE`) $\implies$ gọi `dfs(2)`: Tô `color[2] = GRAY`. Ngăn xếp: `[0, 2]`.
  3. Xét cạnh `2 -> 5` (`color[5] == WHITE`) $\implies$ gọi `dfs(5)`: Tô `color[5] = GRAY`. Ngăn xếp: `[0, 2, 5]`.
  4. Xét cạnh `5 -> 3` (`color[3] == WHITE`) $\implies$ gọi `dfs(3)`: Tô `color[3] = GRAY`. Ngăn xếp: `[0, 2, 5, 3]`.
  5. Từ `3`, xét cạnh đầu tiên `3 -> 2`: Kiểm tra thấy **`color[2] == GRAY`**! Đỉnh `2` đang là tổ tiên trực tiếp trên ngăn xếp đệ quy `[0, 2, 5, 3]`.
  - **Kết luận:** Cạnh `(3 -> 2)` là một **Cạnh ngược (*Back Edge*)**, khép kín chu trình có hướng **`2 -> 5 -> 3 -> 2`**.
  - *(Đối chiếu với $G_1$ không có cạnh $5 \to 3$: nhánh `0 -> 2 -> 5` sẽ chạy xong hoàn toàn và tô cả `5` lẫn `2` thành **`BLACK`** trước khi `0` quay lui sang nhánh `0 -> 3 -> 2`. Khi `3` nhìn thấy `2` mang màu `BLACK`, DFS hiểu đây chỉ là **Cạnh chéo (Cross Edge)** hội tụ an toàn trong DAG, không phải chu trình!).*

</details>

---

## Bài T3. Mô phỏng Vết Thuật toán Kruskal (Union-Find) và Prim (Min-Heap) tìm Cây khung nhỏ nhất

### Đề bài
Một tập đoàn bán lẻ cần kết nối cáp quang nội bộ giữa $6$ trung tâm phân phối $V = \{A, B, C, D, E, F\}$ với chi phí lắp đặt (tỷ VNĐ) trên $9$ tuyến khả thi vô hướng sau:
$$(A, B, 4),\; (A, C, 2),\; (B, C, 1),\; (B, D, 5),\; (C, D, 8),\; (C, E, 10),\; (D, E, 2),\; (D, F, 6),\; (E, F, 3)$$

1. Thực hiện từng bước **Thuật toán Kruskal**: sắp xếp danh sách cạnh, theo dõi các tập hợp rời nhau (Union-Find) tại mỗi bước, chỉ rõ cạnh nào được chọn / bị loại (và vì sao bị loại).
2. Thực hiện từng bước **Thuật toán Prim** bắt đầu từ đỉnh nguồn $A$, ghi rõ trạng thái Min-Heap và tập đỉnh đã thuộc cây khung tại mỗi bước.
3. Đối chiếu tổng chi phí MST của hai thuật toán và giải thích ngắn gọn bằng **Tính chất Lát cắt (*Cut Property*)**.

<details>
<summary><strong>Lời giải chi tiết</strong></summary>

### 1. Mô phỏng Vết Thuật toán Kruskal
Sắp xếp $9$ cạnh theo trọng số không giảm:
$(B, C, 1),\; (A, C, 2),\; (D, E, 2),\; (E, F, 3),\; (A, B, 4),\; (B, D, 5),\; (D, F, 6),\; (C, D, 8),\; (C, E, 10)$.  
Khởi tạo $6$ tập rời nhau: $\{A\}, \{B\}, \{C\}, \{D\}, \{E\}, \{F\}$.

| Bước | Cạnh đang xét | Trọng số | Kiểm tra `find(u)` vs `find(v)` | Quyết định | Các tập liên thông trong DSU sau bước này |
|:---:|:---:|:---:|:---|:---:|:---|
| **1** | $(B, C)$ | $1$ | `find(B) != find(C)` | ✅ **Chọn** | $\{B, C\}, \{A\}, \{D\}, \{E\}, \{F\}$ |
| **2** | $(A, C)$ | $2$ | `find(A) != find(C)` | ✅ **Chọn** | $\{A, B, C\}, \{D\}, \{E\}, \{F\}$ |
| **3** | $(D, E)$ | $2$ | `find(D) != find(E)` | ✅ **Chọn** | $\{A, B, C\}, \{D, E\}, \{F\}$ |
| **4** | $(E, F)$ | $3$ | `find(E) != find(F)` | ✅ **Chọn** | $\{A, B, C\}, \{D, E, F\}$ |
| **5** | $(A, B)$ | $4$ | `find(A) == find(B)` (cùng tập $\{A, B, C\}$) | ❌ **Loại** (tạo chu trình $A\text{–}C\text{–}B$) | $\{A, B, C\}, \{D, E, F\}$ |
| **6** | $(B, D)$ | $5$ | `find(B) != find(D)` | ✅ **Chọn** (Đủ $\|V\|-1 = 5$ cạnh $\implies$ Dừng!) | $\{A, B, C, D, E, F\}$ |

- **Tập cạnh MST (Kruskal):** $\{(B, C, 1),\; (A, C, 2),\; (D, E, 2),\; (E, F, 3),\; (B, D, 5)\}$.
- **Tổng trọng số MST:** $1 + 2 + 2 + 3 + 5 = \mathbf{13}$ (tỷ VNĐ).

### 2. Mô phỏng Vết Thuật toán Prim (Xuất phát từ $A$)

| Bước | Phần tử lấy từ Min-Heap `(w, từ, đến)` | Hành động | Tập đỉnh đã vào MST `visited` | Các cạnh biên mới đẩy vào Min-Heap |
|:---:|:---:|:---|:---:|:---|
| Khởi tạo | `(0, -, A)` | Đưa đỉnh nguồn $A$ vào MST | $\{A\}$ | `(2, A, C), (4, A, B)` |
| **1** | `(2, A, C)` | Chọn cạnh $(A, C, 2)$ | $\{A, C\}$ | `(1, C, B), (8, C, D), (10, C, E)` |
| **2** | `(1, C, B)` | Chọn cạnh $(C, B, 1)$ | $\{A, C, B\}$ | `(5, B, D)` |
| *(Lọc lười)* | `(4, A, B)` | $B \in \text{visited} \implies$ **Bỏ qua** bản ghi cũ | $\{A, C, B\}$ | — |
| **3** | `(5, B, D)` | Chọn cạnh $(B, D, 5)$ | $\{A, C, B, D\}$ | `(2, D, E), (6, D, F)` |
| **4** | `(2, D, E)` | Chọn cạnh $(D, E, 2)$ | $\{A, C, B, D, E\}$ | `(3, E, F)` |
| **5** | `(3, E, F)` | Chọn cạnh $(E, F, 3)$ (Đủ $6$ đỉnh $\implies$ Dừng!) | $\{A, C, B, D, E, F\}$ | — |

- **Tổng trọng số MST (Prim):** $2 + 1 + 5 + 2 + 3 = \mathbf{13}$ (tỷ VNĐ).

### 3. Đối chiếu theo Tính chất Lát cắt (Cut Property)
Tại mỗi bước, dù Kruskal hợp nhất hai cây con rời nhau bằng cạnh nhẹ nhất toàn cục hay Prim mở rộng một cây duy nhất từ $A$ qua cạnh biên nhẹ nhất cắt ngang lát cắt $(S, V \setminus S)$, cạnh được chọn luôn là **cạnh nhẹ nhất duy nhất** đi qua một lát cắt không chứa cạnh nào đã chọn trước đó. Theo *Định lý Tính chất Lát cắt*, mọi cạnh như vậy đều an toàn và cả hai thuật toán hội tụ về cùng một cây khung nhỏ nhất có tổng chi phí tối ưu bằng **$13$**.

</details>

---

## Bài T4. Mô phỏng Vết Thuật toán Dijkstra & Xây dựng Phản ví dụ Cạnh Trọng số Âm

### Đề bài
1. **Phần A (Mô phỏng Dijkstra):** Cho đồ thị có hướng trọng số không âm gồm $5$ đỉnh $V = \{A, B, C, D, E\}$ và $8$ cạnh có hướng:
   $$A \to B\;(10),\quad A \to C\;(3),\quad C \to B\;(4),\quad C \to D\;(8),\quad C \to E\;(2),\quad B \to D\;(2),\quad E \to D\;(5),\quad D \to E\;(1)$$
   Hãy lập bảng mô phỏng từng bước thuật toán **Dijkstra** xuất phát từ nguồn $A$, ghi rõ đỉnh được chốt ở mỗi bước, mảng khoảng cách `dist[A..E]` và vết `parent` để tìm đường đi ngắn nhất từ $A$ tới $D$.
2. **Phần B (Phản ví dụ Cạnh âm trên DAG 3 đỉnh):** Hãy tự thiết kế một đồ thị có hướng không chu trình (**DAG**) chỉ gồm đúng $3$ đỉnh $\{S, U, T\}$ và $3$ cạnh (trong đó có đúng $1$ cạnh mang trọng số âm, **hoàn toàn không có chu trình âm**) sao cho thuật toán Dijkstra chuẩn (đánh dấu chốt vĩnh viễn đỉnh vừa lấy ra khỏi Min-Heap) trả về kết quả **sai** cho đường đi ngắn nhất từ $S$ đến $T$, trong khi thuật toán **Bellman-Ford** trả về kết quả **đúng**.

<details>
<summary><strong>Lời giải chi tiết</strong></summary>

### 1. Phần A: Bảng Mô phỏng Vết Dijkstra từ nguồn $A$

| Bước | Đỉnh chốt `(u, dist[u])` | Các phép Nới lỏng cạnh (*Edge Relaxations*) từ `u` | `dist[A]` | `dist[B]` | `dist[C]` | `dist[D]` | `dist[E]` | `parent[B, C, D, E]` |
|:---:|:---:|:---|:---:|:---:|:---:|:---:|:---:|:---|
| Khởi tạo | — | — | `0` | `∞` | `∞` | `∞` | `∞` | `[-, -, -, -]` |
| **1** | `(A, 0)` | $A \to B: 10 < \infty$; $A \to C: 3 < \infty$ | **`0`** | `10` | `3` | `∞` | `∞` | `[A, A, -, -]` |
| **2** | `(C, 3)` | $C \to B: 3+4=7 < 10$; $C \to D: 3+8=11$; $C \to E: 3+2=5$ | `0` | `7` | **`3`** | `11` | `5` | `[C, A, C, C]` |
| **3** | `(E, 5)` | $E \to D: 5+5=10 < 11$ | `0` | `7` | `3` | `10` | **`5`** | `[C, A, E, C]` |
| **4** | `(B, 7)` | $B \to D: 7+2=9 < 10$ *(bản ghi cũ `(10, B)` trong heap sẽ bị bỏ qua)* | `0` | **`7`** | `3` | `9` | `5` | `[C, A, B, C]` |
| **5** | `(D, 9)` | $D \to E: 9+1=10 \not< 5$ (không đổi) | `0` | `7` | `3` | **`9`** | `5` | `[C, A, B, C]` |

- **Khoảng cách ngắn nhất từ $A$:** `dist = {A: 0, C: 3, E: 5, B: 7, D: 9}`.
- **Đường đi ngắn nhất từ $A$ đến $D$** (truy vết ngược qua `parent[D]=B`, `parent[B]=C`, `parent[C]=A`): **`A -> C -> B -> D`** với tổng chi phí bằng **`9`**.

### 2. Phần B: Phản ví dụ DAG 3 đỉnh làm Dijkstra thất bại
Xét DAG gồm $V = \{S, U, T\}$ với $3$ cạnh có hướng:
$$S \to U \text{ (trọng số } +5\text{)}, \qquad S \to T \text{ (trọng số } +2\text{)}, \qquad U \to T \text{ (trọng số } -4\text{)}$$
- Đồ thị này là một **DAG** (không có bất kỳ chu trình nào, càng không có chu trình âm). Đường đi ngắn nhất thực sự từ $S$ tới $T$ là $S \to U \to T$ có tổng trọng số $5 + (-4) = \mathbf{1} < 2$.
- **Vết chạy của Dijkstra chuẩn (chốt cứng tập `settled`):**
  1. Khởi tạo `dist = {S: 0, U: ∞, T: ∞}`. Lấy `(0, S)`, chốt $S$. Nới lỏng được `dist[T] = 2`, `dist[U] = 5`. Heap: `[(2, T), (5, U)]`.
  2. Lấy phần tử nhỏ nhất trong Heap là **`(2, T)`** (vì $2 < 5$)! Đánh dấu đỉnh **$T$ đã chốt vĩnh viễn** với `dist[T] = 2` ($T$ không có cạnh đi ra).
  3. Lấy `(5, U)`, chốt $U$. Dù cạnh $U \to T$ có $5 + (-4) = 1 < 2$, thuật toán chuẩn **không cập nhật lại đỉnh $T$ đã chốt** (hoặc trong bài toán tìm đường đến đích $T$, Dijkstra đã dừng và trả kết quả ngay từ Bước 2!). Kết quả trả về: `dist[T] = 2` (**SAI!**).
- **Vết chạy của Bellman-Ford ($|V| - 1 = 2$ vòng nới lỏng trên danh sách cạnh):**
  - **Vòng 1:** Nới lỏng $(S, U, 5) \implies d[U]=5$; nới lỏng $(S, T, 2) \implies d[T]=2$; nới lỏng $(U, T, -4) \implies d[T] = \min(2, 5 - 4) = \mathbf{1}$.
  - **Vòng 2 & Vòng kiểm tra chu trình âm (Vòng 3):** Không còn cạnh nào giảm thêm $\implies$ kết luận không có chu trình âm và trả về chính xác `dist[T] = 1` qua đường đi $S \to U \to T$!

</details>

---

## Bài T5. Mô hình hóa Kinh doanh Chênh lệch Tỷ giá Ngoại hối (FX Currency Arbitrage) bằng Chu trình Âm

### Đề bài
Trên bảng điện tử giao dịch ngoại hối giao ngay (*Spot FX Market*) gồm $4$ đồng tiền $V = \{\text{USD}, \text{EUR}, \text{GBP}, \text{JPY}\}$, tỷ giá chuyển đổi trực tiếp $R_{u \to v}$ (số đơn vị tiền tệ $v$ nhận được khi bán $1$ đơn vị tiền tệ $u$) tại một thời điểm được niêm yết như sau:
- $\text{USD} \to \text{EUR}: 0.92$
- $\text{EUR} \to \text{GBP}: 0.86$
- $\text{GBP} \to \text{USD}: 1.28$
- $\text{USD} \to \text{JPY}: 150.0$
- $\text{JPY} \to \text{GBP}: 0.0052$

1. Chứng minh bằng biến đổi toán học rằng một vòng giao dịch khép kín $c_0 \to c_1 \to \dots \to c_k = c_0$ sinh lời phi rủi ro (*arbitrage*, tức tích tỷ giá $\prod_{i=0}^{k-1} R_{c_i \to c_{i+1}} > 1$) **tương đương hoàn toàn** với việc tồn tại một **chu trình tổng trọng số âm** trên đồ thị có trọng số biến đổi $w(u \to v) = -\ln(R_{u \to v})$.
2. Tính bảng trọng số $w(u \to v) = -\ln(R_{u \to v})$ (làm tròn $6$ chữ số thập phân) cho tất cả $5$ cạnh trên. Kiểm tra hai vòng khép kín $(\text{USD} \to \text{EUR} \to \text{GBP} \to \text{USD})$ và $(\text{USD} \to \text{JPY} \to \text{GBP} \to \text{USD})$ bằng Bellman-Ford để xác định vòng nào tạo cơ hội *arbitrage* và tính lợi nhuận ròng bằng USD nếu nhà giao dịch khởi đầu với vốn gốc $\$1,000,000\text{ USD}$.

<details>
<summary><strong>Lời giải chi tiết</strong></summary>

### 1. Chứng minh Phép biến đổi Logarit Âm
Xét một chu trình tiền tệ bất kỳ $C = \langle c_0, c_1, \dots, c_k \rangle$ với $c_k = c_0$ và mọi $R_{c_i \to c_{i+1}} > 0$. Khởi đầu với $1$ đơn vị đồng tiền $c_0$, số tiền thu về sau khi quy đổi hết chu trình là tích các tỷ giá. Điều kiện sinh lời *arbitrage* là:
$$\prod_{i=0}^{k-1} R_{c_i \to c_{i+1}} > 1$$
Do hàm logarit tự nhiên $\ln(x)$ đồng biến nghiêm ngặt trên $(0, +\infty)$ và $\ln(1) = 0$:
$$\ln\!\left(\prod_{i=0}^{k-1} R_{c_i \to c_{i+1}}\right) > \ln(1) \iff \sum_{i=0}^{k-1} \ln(R_{c_i \to c_{i+1}}) > 0$$
Nhân cả hai vế của bất đẳng thức với $-1$ (đổi chiều bất đẳng thức):
$$\sum_{i=0}^{k-1} \bigl(-\ln(R_{c_i \to c_{i+1}})\bigr) < 0$$
Đặt trọng số cạnh $w(u \to v) = -\ln(R_{u \to v})$, các thuật toán đường đi ngắn nhất chuẩn vốn cộng tổng trọng số cạnh nay có thể phát hiện cơ hội nhân tích tỷ giá $> 1$ thông qua việc **phát hiện chu trình có tổng trọng số âm** bằng **Bellman-Ford**!

### 2. Tính Trọng số Biến đổi & Xác định Vòng Arbitrage

| Cạnh giao dịch $(u \to v)$ | Tỷ giá $R_{u \to v}$ | Trọng số $w(u \to v) = -\ln(R_{u \to v})$ |
|:---:|:---:|:---:|
| $\text{USD} \to \text{EUR}$ | $0.92$ | $-\ln(0.92) \approx +0.083382$ |
| $\text{EUR} \to \text{GBP}$ | $0.86$ | $-\ln(0.86) \approx +0.150823$ |
| $\text{GBP} \to \text{USD}$ | $1.28$ | $-\ln(1.28) \approx -0.246860$ |
| $\text{USD} \to \text{JPY}$ | $150.0$ | $-\ln(150.0) \approx -5.010635$ |
| $\text{JPY} \to \text{GBP}$ | $0.0052$ | $-\ln(0.0052) \approx +5.259097$ |

- **Kiểm tra Chu trình 1 ($\text{USD} \to \text{EUR} \to \text{GBP} \to \text{USD}$):**
  - Tổng trọng số logarit âm: $W_1 = 0.083382 + 0.150823 + (-0.246860) = \mathbf{-0.012655 < 0}$ $\implies$ **Chu trình âm!**
  - Tích tỷ giá thực tế: $e^{-W_1} = 0.92 \times 0.86 \times 1.28 = \mathbf{1.012736 > 1}$.
  - Khi chạy Bellman-Ford từ nguồn `USD` ($|V|-1 = 3$ vòng), ở vòng kiểm tra thứ $4$, cạnh $\text{GBP} \to \text{USD}$ tiếp tục làm giảm `dist[USD]` từ $0$ xuống $-0.012655$ (và lần theo mảng `parent` ngược $|V|$ bước thu được đúng chu trình $\text{USD} \to \text{EUR} \to \text{GBP} \to \text{USD}$).
- **Kiểm tra Chu trình 2 ($\text{USD} \to \text{JPY} \to \text{GBP} \to \text{USD}$):**
  - Tổng trọng số: $W_2 = -5.010635 + 5.259097 + (-0.246860) = \mathbf{+0.001602 > 0}$ (Tích tỷ giá $= 150.0 \times 0.0052 \times 1.28 = 0.9984 < 1 \implies$ lỗ $-0.16\%$, không phải arbitrage).
- **Lợi nhuận ròng với vốn gốc $\$1,000,000\text{ USD}$ qua Chu trình 1:**
  1. $\$1,000,000\text{ USD} \times 0.92 = €920,000\text{ EUR}$
  2. $€920,000\text{ EUR} \times 0.86 = £791,200\text{ GBP}$
  3. $£791,200\text{ GBP} \times 1.28 = \mathbf{\$1,012,736.00\text{ USD}}$  
  $\implies$ Lợi nhuận phi rủi ro thu được ngay lập tức trong một vòng khớp lệnh: **$\$12,736.00\text{ USD}$** ($+1.2736\%$).

</details>

---

---

# Phần 3: Cài đặt Cấu trúc Đồ thị & Thuật toán Cốt lõi (Core Graph Structures & Algorithms)

Bộ $3$ bài toán lớn dưới đây xây dựng trọn vẹn bộ khung thư viện thuật toán đồ thị chuẩn mực từ đầu (*from scratch*) bằng Python: từ biểu diễn Danh sách kề, duyệt BFS/DFS, phát hiện chu trình vô hướng & có hướng 3 màu (`C01`), đến cấu trúc Union-Find và Cây khung nhỏ nhất Kruskal/Prim (`C02`), cùng bộ đôi Đường đi ngắn nhất từ một nguồn Dijkstra & Bellman-Ford (`C03`).

---

## Bài C01. Biểu diễn Đồ thị, Đường đi Ngắn nhất BFS & Phát hiện Chu trình DFS (Graph Representation, BFS & DFS Cycle Suite)

- **Mức độ:** 🟢 Easy / 🟡 Medium (Toàn diện)
- **Nền tảng:** GeeksforGeeks Core Graph Track
- **Đường dẫn thực hành:**
  - [GeeksforGeeks – BFS of Graph](https://www.geeksforgeeks.org/problems/bfs-traversal-of-graph/1)
  - [GeeksforGeeks – Detect Cycle in an Undirected Graph](https://www.geeksforgeeks.org/problems/detect-cycle-in-an-undirected-graph/1)
  - [GeeksforGeeks – Detect Cycle in a Directed Graph](https://www.geeksforgeeks.org/problems/detect-cycle-in-a-directed-graph/1)

### Mô tả bài toán
Hãy thiết kế lớp hướng đối tượng `GraphSuite` sử dụng **Danh sách kề (*Adjacency List*)** cho đồ thị gồm $V$ đỉnh đánh số từ $0$ đến $V - 1$ (hỗ trợ cả chế độ vô hướng `directed=False` và có hướng `directed=True`) với các phương thức cốt lõi sau:
1. `add_edge(u, v)`: Thêm cạnh nối từ `u` sang `v` (và ngược lại nếu đồ thị vô hướng).
2. `bfs_traversal(start)`: Duyệt đồ thị theo chiều rộng từ đỉnh `start` bằng `collections.deque` trong thời gian $O(V + E)$.
3. `bfs_shortest_path(start, target)`: Trả về danh sách các đỉnh trên đường đi có ít cạnh nhất từ `start` đến `target` (trả về `[]` nếu không tồn tại đường đi).
4. `has_cycle_undirected()`: Phát hiện chu trình trên đồ thị vô hướng (xét qua mọi thành phần liên thông) bằng DFS kết hợp kiểm tra đỉnh cha trực tiếp `v != parent`.
5. `has_cycle_directed()`: Phát hiện chu trình trên đồ thị có hướng bằng **DFS 3 màu (`WHITE=0`, `GRAY=1`, `BLACK=2`)**, đảm bảo không báo nhầm trên các đồ thị DAG hình thoi.

<details>
<summary><strong>Lời giải & Mã nguồn Python Chuẩn mực</strong></summary>

### Phân tích thiết kế
- **Đánh dấu sớm khi đưa vào hàng đợi BFS:** Luôn gán `visited[v] = True` ngay tại thời điểm `queue.append(v)` (thay vì đợi lúc `popleft()`), giúp mỗi đỉnh chỉ được đẩy vào hàng đợi đúng $1$ lần duy nhất và tránh tràn bộ nhớ trên đồ thị nhiều cạnh.
- **Khôi phục đường đi ngắn nhất:** Mảng `parent[v] = u` ghi nhận đỉnh cha khám phá ra `v` đầu tiên trong sóng BFS; lật ngược vết từ `target` về `start` cho ta đường đi ngắn nhất chính xác.
- **Tách biệt rõ chu trình vô hướng và có hướng:** Đồ thị vô hướng loại trừ cạnh quay ngay lại đỉnh cha trực tiếp (`v != parent`); đồ thị có hướng kiểm tra cạnh ngược chạm vào tổ tiên đang hoạt động trên ngăn xếp đệ quy (`color[v] == GRAY`).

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
        """Duyệt BFS từ đỉnh start trong O(V + E)."""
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
        """Tìm đường đi ngắn nhất không trọng số từ start tới target."""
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
        """Phát hiện chu trình trên đồ thị vô hướng qua mọi thành phần liên thông."""
        if self.directed:
            raise ValueError("Hãy dùng has_cycle_directed() cho đồ thị có hướng.")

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
        """Phát hiện chu trình có hướng bằng DFS 3 màu (WHITE=0, GRAY=1, BLACK=2)."""
        if not self.directed:
            raise ValueError("Hãy dùng has_cycle_undirected() cho đồ thị vô hướng.")

        WHITE, GRAY, BLACK = 0, 1, 2
        color = [WHITE] * self.V

        def dfs(u: int) -> bool:
            color[u] = GRAY
            for v in self.adj[u]:
                if color[v] == GRAY:
                    return True  # Gặp cạnh ngược (back edge) nối lên tổ tiên đang mở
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

- **Độ phức tạp thời gian:** $O(V + E)$ cho tất cả các phương thức duyệt, tìm đường đi ngắn nhất và phát hiện chu trình.
- **Không gian bộ nhớ:** $O(V + E)$ cho danh sách kề; $O(V)$ bộ nhớ phụ cho hàng đợi / mảng trạng thái và ngăn xếp đệ quy.

</details>

---

## Bài C02. Cấu trúc Disjoint Set Union (Union-Find) & Cây Khung Nhỏ Nhất Kruskal / Prim

- **Mức độ:** 🟡 Medium
- **Nền tảng:** GeeksforGeeks Core Graph Track
- **Đường dẫn thực hành:**
  - [GeeksforGeeks – Disjoint Set (Union-Find)](https://www.geeksforgeeks.org/problems/disjoint-set-union-find/1)
  - [GeeksforGeeks – Minimum Spanning Tree](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1)

### Mô tả bài toán
1. Cài đặt lớp `DisjointSetUnion` từ đầu hỗ trợ `find(x)` có **Nén đường đi (*Path Compression*)** và `union(x, y)` có **Hợp theo hạng (*Union by Rank*)**, trả về `True` nếu hai tập thực sự được gộp và `False` nếu `x, y` đã thuộc cùng một tập liên thông.
2. Cài đặt hàm `kruskal_mst(n, edges)` nhận số đỉnh `n` và danh sách cạnh vô hướng `(u, v, w)`, trả về `(total_weight, mst_edges)` (hoặc `(-1, [])` nếu đồ thị không liên thông).
3. Cài đặt hàm `prim_mst(n, adj, start=0)` sử dụng `heapq` trên danh sách kề có trọng số `adj[u] = [(v, w), ...]`, trả về `(total_weight, mst_edges)`.

<details>
<summary><strong>Lời giải & Mã nguồn Python Chuẩn mực</strong></summary>

### Phân tích thiết kế
- **Kruskal + DSU:** Sắp xếp cạnh theo trọng số tăng dần trong $O(E \log E)$, sau đó duyệt từng cạnh và gộp bằng `dsu.union(u, v)`. Ngắt vòng lặp sớm (*early stop*) ngay khi thu đủ `n - 1` cạnh.
- **Prim + Min-Heap:** Mỗi phần tử trong `min_heap` là bộ ba `(weight, u, parent)`. Khi lấy đỉnh `u` chưa thăm có cạnh nối vào cây nhẹ nhất ra khỏi heap, cộng `weight` vào tổng chi phí và đẩy các cạnh kề `(edge_w, v, u)` với `v` chưa thăm vào heap.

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
    """Tìm MST bằng thuật toán Kruskal. Trả về (-1, []) nếu đồ thị không liên thông."""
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
    """Tìm MST bằng thuật toán Prim với Min-Heap (heapq)."""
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

- **Độ phức tạp thời gian:**
  - `DisjointSetUnion`: $O(\alpha(V))$ khấu hao mỗi thao tác `find` / `union`.
  - `kruskal_mst`: $O(E \log E) = O(E \log V)$.
  - `prim_mst` (dùng Binary Heap): $O((V + E) \log V)$.
- **Bộ nhớ phụ:** $O(V)$ cho DSU; $O(E)$ tối đa cho Min-Heap của Prim với xóa lười.

</details>

---

## Bài C03. Đường đi Ngắn nhất từ Một nguồn: Dijkstra (`heapq`) & Bellman-Ford Phát hiện Chu trình Âm

- **Mức độ:** 🟡 Medium
- **Nền tảng:** GeeksforGeeks Core Graph Track
- **Đường dẫn thực hành:**
  - [GeeksforGeeks – Implementing Dijkstra Algorithm](https://www.geeksforgeeks.org/problems/implementing-dijkstra-set-1-adjacency-matrix/1)
  - [GeeksforGeeks – Distance from the Source (Bellman-Ford Algorithm)](https://www.geeksforgeeks.org/problems/distance-from-the-source-bellman-ford-algorithm/1)

### Mô tả bài toán
1. Cài đặt `dijkstra_sssp(n, adj, src)` trên đồ thị có trọng số **không âm** ($w(u, v) \ge 0$), sử dụng `heapq` kết hợp kỹ thuật xóa lười (`if d > dist[u]: continue`), trả về mảng khoảng cách ngắn nhất `dist` và mảng truy vết `parent` kèm hàm `reconstruct_path(parent, target)`.
2. Cài đặt `bellman_ford_sssp(n, edges, src)` trên đồ thị tổng quát có thể chứa cạnh trọng số âm:
   - Thực hiện tối đa $n - 1$ vòng nới lỏng cạnh có cờ dừng sớm `updated`.
   - Thực hiện vòng kiểm tra thứ $n$ để phát hiện **chu trình trọng số âm khả đạt từ `src`**, trả về `(dist, parent, has_negative_cycle)`.

<details>
<summary><strong>Lời giải & Mã nguồn Python Chuẩn mực</strong></summary>

### Phân tích kỹ thuật
- **Dijkstra:** Khác với Prim (đẩy trọng số cạnh đơn lẻ `edge_w` vào heap), Dijkstra đẩy **tổng khoảng cách tích lũy từ nguồn** `dist[u] + w` vào `min_heap`!
- **Bellman-Ford:** Phải kiểm tra `dist[u] != float('inf')` trước khi tính `dist[u] + w` để tránh các cạnh âm thuộc thành phần không khả đạt từ `src` làm nhiễu kết quả, đồng thời sử dụng cờ `updated` để thoát sớm ngay khi một vòng quét không còn thay đổi khoảng cách nào (trường hợp thực tế thường hội tụ chỉ sau vài vòng!).

```python
import heapq
from typing import List, Optional, Tuple


def dijkstra_sssp(
    n: int, adj: List[List[Tuple[int, float]]], src: int
) -> Tuple[List[float], List[int]]:
    """Thuật toán Dijkstra với heapq lazy deletion cho đồ thị trọng số không âm."""
    dist = [float("inf")] * n
    parent = [-1] * n
    dist[src] = 0.0
    min_heap: List[Tuple[float, int]] = [(0.0, src)]

    while min_heap:
        d, u = heapq.heappop(min_heap)
        if d > dist[u]:
            continue  # Bỏ qua bản ghi khoảng cách cũ đã lỗi thời

        for v, w in adj[u]:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                parent[v] = u
                heapq.heappush(min_heap, (dist[v], v))

    return dist, parent


def reconstruct_path(parent: List[int], target: int) -> List[int]:
    """Khôi phục đường đi ngắn nhất từ nguồn tới target thông qua mảng parent."""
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
    Thuật toán Bellman-Ford hỗ trợ cạnh trọng số âm & phát hiện chu trình âm.
    Trả về (dist, parent, has_negative_cycle). Nếu có chu trình âm, dist là None.
    """
    dist = [float("inf")] * n
    parent = [-1] * n
    dist[src] = 0.0

    # Tối đa n - 1 vòng nới lỏng toàn bộ tập cạnh
    for _ in range(n - 1):
        updated = False
        for u, v, w in edges:
            if dist[u] != float("inf") and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                parent[v] = u
                updated = True
        if not updated:
            break  # Hội tụ sớm

    # Vòng thứ n: Kiểm tra chu trình trọng số âm khả đạt từ src
    for u, v, w in edges:
        if dist[u] != float("inf") and dist[u] + w < dist[v]:
            return None, parent, True

    return dist, parent, False
```

- **Độ phức tạp thời gian:**
  - `dijkstra_sssp`: $O((V + E) \log V)$.
  - `bellman_ford_sssp`: $O(V \cdot E)$ trong trường hợp xấu nhất; $O(k \cdot E)$ nếu hội tụ sớm sau $k$ vòng.
- **Bộ nhớ phụ:** $O(V + E)$ cho Dijkstra; $O(V)$ cho Bellman-Ford trên danh sách cạnh có sẵn.

</details>

---

# Phần 4: Bài tập Lập trình Cơ bản – Nền tảng (Easy / Foundational Level)

## Bài 01. Kiểm tra Tồn tại Đường đi trong Đồ thị (Find if Path Exists in Graph)

- **Mức độ:** 🟢 Easy
- **Mã bài:** LeetCode 1971 | GfG: Find whether path exist
- **Đường dẫn thực hành:** [LeetCode #1971](https://leetcode.com/problems/find-if-path-exists-in-graph/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/find-whether-path-exist5238/1)

### Mô tả bài toán
Cho đồ thị vô hướng hai chiều gồm `n` đỉnh được đánh số từ `0` đến `n - 1`. Các cạnh được biểu diễn bởi mảng 2 chiều `edges`, trong đó `edges[i] = [u_i, v_i]` biểu thị một cạnh hai chiều nối đỉnh `u_i` và đỉnh `v_i`. Hãy xác định xem có tồn tại một đường đi hợp lệ nào từ đỉnh `source` đến đỉnh `destination` hay không.

**Ví dụ:**
```text
Đầu vào: n = 6, edges = [[0,1],[0,2],[3,5],[5,4],[4,3]], source = 0, destination = 5
Đầu ra:  False
Giải thích: Đỉnh 0 thuộc thành phần liên thông {0, 1, 2}, còn đỉnh 5 thuộc {3, 4, 5}.
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (BFS & Union-Find)</strong></summary>

### Phân tích thuật toán
- **Cách 1 (Duyệt BFS trên Danh sách kề):** Dựng danh sách kề trong $O(V + E)$, sau đó duyệt BFS từ `source`. Ngay khi chạm tới `destination`, trả về `True` lập tức mà không cần duyệt nốt phần còn lại.
- **Cách 2 (Disjoint Set Union):** Không cần cấp phát danh sách kề $O(E)$, chỉ cần gộp hai đầu mút của từng cạnh vào các tập hợp rời nhau rồi kiểm tra `find(source) == find(destination)`.

```python
from collections import deque
from typing import List


def validPath(n: int, edges: List[List[int]], source: int, destination: int) -> bool:
    """Cách 1: Duyệt BFS dừng sớm trong O(V + E)."""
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
    """Cách 2: Union-Find tiết kiệm bộ nhớ O(V)."""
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

- **Độ phức tạp thời gian:** BFS đạt $O(V + E)$; Union-Find đạt $O((V + E)\,\alpha(V))$.
- **Bộ nhớ phụ:** BFS tốn $O(V + E)$ cho danh sách kề; Union-Find chỉ tốn $O(V)$.

</details>

---

## Bài 02. Tìm Thẩm phán Thị trấn (Find the Town Judge)

- **Mức độ:** 🟢 Easy
- **Mã bài:** LeetCode 997 | GfG: The Celebrity Problem
- **Đường dẫn thực hành:** [LeetCode #997](https://leetcode.com/problems/find-the-town-judge/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/the-celebrity-problem/1)

### Mô tả bài toán
Trong một thị trấn có `n` người được đánh số từ `1` đến `n`. Có tin đồn rằng một trong số họ là thẩm phán bí mật. Nếu thẩm phán thực sự tồn tại, người đó phải thỏa mãn đồng thời hai điều kiện:
1. Thẩm phán **không tin tưởng bất kỳ ai**.
2. **Tất cả mọi người khác** (trừ chính thẩm phán) đều tin tưởng thẩm phán.

Cho mảng các cặp có hướng `trust[i] = [a_i, b_i]` biểu thị người `a_i` tin tưởng người `b_i`. Hãy trả về nhãn của thẩm phán nếu tồn tại duy nhất, ngược lại trả về `-1`.

**Ví dụ:**
```text
Đầu vào: n = 3, trust = [[1,3],[2,3]]
Đầu ra:  3

Đầu vào: n = 3, trust = [[1,3],[2,3],[3,1]]
Đầu ra:  -1  (vì người 3 tin người 1 nên vi phạm điều kiện 1)
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
Mô hình hóa mỗi quan hệ tin tưởng `[a, b]` thành một cạnh có hướng $a \to b$:
- Điều kiện 1 $\iff$ Bậc ra của thẩm phán bằng $0$: $\deg^+(v) = 0$.
- Điều kiện 2 $\iff$ Bậc vào của thẩm phán bằng $n - 1$: $\deg^-(v) = n - 1$ (do đồ thị không có cạnh lặp).
- Gộp cả hai vào một mảng điểm tín nhiệm ròng duy nhất `net_trust[v] = in_degree[v] - out_degree[v]`: bởi vì $\deg^-(v) \le n - 1$ và $\deg^+(v) \ge 0$, đẳng thức $\deg^-(v) - \deg^+(v) = n - 1$ xảy ra **khi và chỉ khi** $\deg^-(v) = n - 1$ và $\deg^+(v) = 0$!

```python
from typing import List


def findJudge(n: int, trust: List[List[int]]) -> int:
    # Điều kiện cần tối thiểu: phải có ít nhất n - 1 cạnh tin tưởng
    if len(trust) < n - 1:
        return -1

    net_trust = [0] * (n + 1)
    for a, b in trust:
        net_trust[a] -= 1  # Tin người khác làm tăng bậc ra -> mất tư cách thẩm phán
        net_trust[b] += 1  # Được người khác tin làm tăng bậc vào

    for person in range(1, n + 1):
        if net_trust[person] == n - 1:
            return person

    return -1
```

- **Độ phức tạp thời gian:** $O(V + E)$ với $V = n, E = |\text{trust}|$.
- **Bộ nhớ phụ:** $O(V)$ cho mảng một chiều `net_trust`.

</details>

---

## Bài 03. Tô màu Lan truyền trên Lưới (Flood Fill)

- **Mức độ:** 🟢 Easy
- **Mã bài:** LeetCode 733 | GfG: Flood fill Algorithm
- **Đường dẫn thực hành:** [LeetCode #733](https://leetcode.com/problems/flood-fill/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/flood-fill-algorithm1856/1)

### Mô tả bài toán
Một bức ảnh được biểu diễn bởi ma trận số nguyên `image` kích thước `m x n`, trong đó `image[i][j]` là giá trị màu của điểm ảnh tại hàng `i`, cột `j`. Cho tọa độ điểm bắt đầu `(sr, sc)` và màu mới `color`, hãy thực hiện thao tác **Flood Fill**: đổi màu điểm ảnh `(sr, sc)` và toàn bộ các điểm ảnh kết nối 4 hướng (trên, dưới, trái, phải) có **cùng màu gốc** với `image[sr][sc]` sang màu mới `color`.

**Ví dụ:**
```text
Đầu vào: image = [[1,1,1],[1,1,0],[1,0,1]], sr = 1, sc = 1, color = 2
Đầu ra:  [[2,2,2],[2,2,0],[2,0,1]]
Giải thích: Điểm góc dưới phải (2, 2) mang màu 1 nhưng chỉ nối chéo nên không bị đổi màu.
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
- Ma trận 2D chính là một **đồ thị lưới ẩn (*implicit grid graph*)**: mỗi ô `(r, c)` là một đỉnh có tối đa $4$ cạnh nối tới `(r ± 1, c)` và `(r, c ± 1)`.
- **Cạm bẫy quan trọng nhất:** Nếu màu gốc `orig_color == color`, ta **bắt buộc phải trả về ngay `image`**! Nếu không có chốt chặn này và ta không dùng mảng `visited` riêng, việc tô đè cùng một màu sẽ khiến hai ô kề nhau gọi qua lại vô tận (*Infinite Loop* trong BFS hoặc `RecursionError` trong DFS).

```python
from collections import deque
from typing import List


def floodFill(
    image: List[List[int]], sr: int, sc: int, color: int
) -> List[List[int]]:
    orig_color = image[sr][sc]
    if orig_color == color:
        return image  # Chốt chặn bắt buộc tránh lặp vô hạn!

    rows, cols = len(image), len(image[0])
    queue = deque([(sr, sc)])
    image[sr][sc] = color
    directions = [(-1, 0), (1, 0), (0, -1), (0, 1)]

    while queue:
        r, c = queue.popleft()
        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and image[nr][nc] == orig_color:
                image[nr][nc] = color  # Đổi màu ngay khi đẩy vào queue đóng vai trò visited
                queue.append((nr, nc))

    return image
```

- **Độ phức tạp thời gian:** $O(m \cdot n)$ — mỗi điểm ảnh được thăm tối đa $1$ lần.
- **Bộ nhớ phụ:** $O(\min(m, n))$ đến $O(m \cdot n)$ cho hàng đợi BFS (không cần mảng `visited` phụ).

</details>

---

## Bài 04. Đếm Số lượng Hòn đảo (Number of Islands)

- **Mức độ:** 🟢 / 🟡 Foundational (Bài toán nền tảng kinh điển nhất về Thành phần Liên thông trên Lưới)
- **Mã bài:** LeetCode 200 | GfG: Find the number of islands
- **Đường dẫn thực hành:** [LeetCode #200](https://leetcode.com/problems/number-of-islands/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/find-the-number-of-islands/1)

### Mô tả bài toán
Cho bản đồ lưới nhị phân 2 chiều `grid` kích thước `m x n` gồm các ký tự `'1'` (đất liền) và `'0'` (mặt nước). Một **hòn đảo** được tạo thành bởi các ô đất liền kết nối với nhau theo $4$ hướng ngang hoặc dọc và được bao quanh hoàn toàn bởi nước. Hãy đếm tổng số hòn đảo trên bản đồ.

**Ví dụ:**
```text
Đầu vào:
grid = [
  ["1","1","0","0","0"],
  ["1","1","0","0","0"],
  ["0","0","1","0","0"],
  ["0","0","0","1","1"]
]
Đầu ra: 3
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
- Bài toán quy về **đếm số thành phần liên thông (*Connected Components*)** của tập các đỉnh có giá trị `'1'`.
- Quét tuần tự từng ô `(r, c)` của lưới: mỗi khi bắt gặp một ô `'1'` chưa được thăm, ta tăng biến đếm `islands += 1` và kích hoạt một đợt **BFS khử đệ quy** (tránh giới hạn độ sâu đệ quy mặc định `1000` của Python trên lưới lớn $300 \times 300 = 90,000$ ô!) để "nhấn chìm" toàn bộ các ô đất liền thuộc hòn đảo đó thành `'0'`.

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
                grid[r][c] = "0"  # Đánh dấu đã thăm ngay tại chỗ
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

- **Độ phức tạp thời gian:** $O(m \cdot n)$ — mỗi ô được quét ngoài $1$ lần và đưa vào hàng đợi BFS tối đa $1$ lần.
- **Bộ nhớ phụ:** $O(\min(m, n))$ — biên sóng tối đa của hàng đợi BFS trên lưới chữ nhật! *(Nếu không được phép sửa `grid` gốc, chỉ cần dùng mảng `visited` kích thước $O(m \cdot n)$).*

</details>

---

## Bài 05. Sao chép Sâu Đồ thị Liên thông (Clone Graph)

- **Mức độ:** 🟢 / 🟡 Foundational
- **Mã bài:** LeetCode 133 | GfG: Clone Graph
- **Đường dẫn thực hành:** [LeetCode #133](https://leetcode.com/problems/clone-graph/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/clone-graph/1)

### Mô tả bài toán
Cho tham chiếu tới một đỉnh `node` trong một đồ thị vô hướng liên thông, trong đó mỗi đỉnh chứa giá trị số nguyên `val` và danh sách các đỉnh kề `neighbors: List[Node]`. Hãy trả về một **bản sao sâu (*deep copy / clone*)** hoàn toàn độc lập của đồ thị đó (không một đối tượng `Node` nào trong đồ thị mới được trỏ chung vùng nhớ với đồ thị gốc).

**Ví dụ:**
```text
Đầu vào: adjList = [[2,4],[1,3],[2,4],[1,3]] (chu trình hình vuông 1 - 2 - 3 - 4 - 1)
Đầu ra:  Bản sao sâu mới có cấu trúc kề y hệt [[2,4],[1,3],[2,4],[1,3]]
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
- Khác với sao chép cây nhị phân, đồ thị có thể chứa **chu trình**: nếu chỉ tạo `Node(curr.val)` đệ quy ngây thơ mà không lưu vết, thuật toán sẽ sinh vô hạn bản sao trên chu trình $1 \leftrightarrow 2$!
- Giải pháp chuẩn mực là dùng một bảng băm `old_to_clone: Dict[Node, Node]` đóng hai vai trò cùng lúc:
  1. Tập `visited`: kiểm tra xem đỉnh gốc `nb` đã từng được nhân bản hay chưa trong $O(1)$.
  2. Bảng tra cứu tham chiếu: nếu `nb` đã có bản sao, lấy ngay `old_to_clone[nb]` nối vào danh sách `neighbors` của bản sao hiện tại để khép kín đúng cấu trúc liên kết và chu trình!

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

    # Ánh xạ 1-1 từ đối tượng Node gốc sang đối tượng Node bản sao
    old_to_clone: Dict[Node, Node] = {node: Node(node.val)}
    queue = deque([node])

    while queue:
        curr = queue.popleft()
        for nb in curr.neighbors:
            if nb not in old_to_clone:
                old_to_clone[nb] = Node(nb.val)
                queue.append(nb)
            # Nối bản sao của curr với bản sao tương ứng của nb
            old_to_clone[curr].neighbors.append(old_to_clone[nb])

    return old_to_clone[node]
```

- **Độ phức tạp thời gian:** $O(V + E)$ — mỗi đỉnh và mỗi cạnh được xử lý đúng $1$ lần.
- **Bộ nhớ phụ:** $O(V)$ cho bảng băm `old_to_clone` và hàng đợi BFS (không tính không gian đồ thị đầu ra).

</details>

---

## Bài 06. Đếm Số Tỉnh / Thành phần Liên thông trên Ma trận Kề (Number of Provinces)

- **Mức độ:** 🟢 / 🟡 Foundational
- **Mã bài:** LeetCode 547 | GfG: Number of Provinces
- **Đường dẫn thực hành:** [LeetCode #547](https://leetcode.com/problems/number-of-provinces/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/number-of-provinces/1)

### Mô tả bài toán
Có `n` thành phố. Một số thành phố kết nối trực tiếp với nhau, một số khác kết nối gián tiếp. Một **tỉnh (*province*)** là một nhóm các thành phố kết nối trực tiếp hoặc gián tiếp với nhau và không kết nối với bất kỳ thành phố nào bên ngoài nhóm. Cho ma trận kề đối xứng `isConnected` kích thước `n x n`, trong đó `isConnected[i][j] = 1` nếu thành phố `i` và `j` có đường nối trực tiếp, ngược lại bằng `0`. Hãy trả về tổng số tỉnh.

**Ví dụ:**
```text
Đầu vào: isConnected = [[1,1,0],[1,1,0],[0,0,1]]
Đầu ra:  2  (Tỉnh 1 gồm {0, 1}, Tỉnh 2 gồm {2})
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thuật toán
- Vì đầu vào đã được cho sẵn dưới dạng **Ma trận kề** $n \times n$, không cần tốn thêm bộ nhớ chuyển đổi sang danh sách kề.
- Duyệt qua từng thành phố `city` từ `0` đến `n - 1`: nếu chưa thăm, tăng `provinces += 1` và chạy DFS bằng ngăn xếp tường minh (`stack`) quét hàng thứ `u` của ma trận (`for v in range(n)`) để đánh dấu toàn bộ các thành phố trong cùng thành phần liên thông.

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

- **Độ phức tạp thời gian:** $O(n^2)$ — tối ưu vì bắt buộc phải đọc các phần tử của ma trận kề $n \times n$.
- **Bộ nhớ phụ:** $O(n)$ cho mảng `visited` và ngăn xếp `stack`.

</details>

---

---

# Phần 5: Bài tập Lập trình Trung bình (Medium Level)

## Bài 07. Lập lịch Môn học Tiên quyết I & II (Course Schedule & Course Schedule II)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 207 & LeetCode 210 | GfG: Prerequisite Tasks
- **Đường dẫn thực hành:** [LeetCode #207](https://leetcode.com/problems/course-schedule/) \| [LeetCode #210](https://leetcode.com/problems/course-schedule-ii/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/prerequisite-tasks/1)

### Mô tả bài toán
Bạn cần hoàn thành tổng cộng `numCourses` học phần được đánh số từ `0` đến `numCourses - 1`. Mảng `prerequisites` chứa các cặp `[a, b]` cho biết muốn học môn `a` thì bạn bắt buộc phải hoàn thành môn tiên quyết `b` trước (cạnh có hướng $b \to a$).
1. **Course Schedule I (#207):** Trả về `True` nếu bạn có thể hoàn thành tất cả các môn học, ngược lại trả về `False`.
2. **Course Schedule II (#210):** Trả về một thứ tự đăng ký học hợp lệ gồm đủ `numCourses` môn; nếu không thể hoàn thành (do phụ thuộc vòng tròn), trả về mảng rỗng `[]`.

**Ví dụ:**
```text
Đầu vào: numCourses = 4, prerequisites = [[1,0],[2,0],[3,1],[3,2]]
Đầu ra (#207): True
Đầu ra (#210): [0, 1, 2, 3] (hoặc [0, 2, 1, 3])
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Thuật toán Bậc vào của Kahn)</strong></summary>

### Phân tích thuật toán
- Sử dụng **Thuật toán Kahn (BFS theo Bậc vào)** giải quyết đồng thời cả hai bài #207 và #210 chỉ trong một hàm gọn sạch mà không lo tràn ngăn xếp đệ quy:
  1. Mỗi cặp `[course, prereq]` tạo cạnh có hướng `prereq -> course` và tăng `in_degree[course] += 1`.
  2. Đưa tất cả các môn không cần điều kiện tiên quyết (`in_degree[u] == 0`) vào hàng đợi `deque`.
  3. Lần lượt lấy `u` ra đưa vào `topo_order`, giảm bậc vào của các môn phụ thuộc vào `u`; môn nào giảm về `0` thì đã đủ điều kiện học và được đẩy tiếp vào hàng đợi.
  4. Cuối cùng, nếu `len(topo_order) == numCourses` thì đồ thị là DAG hợp lệ; nếu nhỏ hơn thì tồn tại chu trình phụ thuộc khóa chéo!

```python
from collections import deque
from typing import List


def findOrder(numCourses: int, prerequisites: List[List[int]]) -> List[int]:
    """LeetCode #210: Trả về thứ tự Tô-pô hợp lệ hoặc [] nếu có chu trình."""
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
    """LeetCode #207: Kiểm tra xem đồ thị môn học có phải là DAG hay không."""
    return len(findOrder(numCourses, prerequisites)) == numCourses
```

- **Độ phức tạp thời gian:** $O(V + E)$ với $V = \text{numCourses}$ và $E = |\text{prerequisites}|$.
- **Bộ nhớ phụ:** $O(V + E)$ cho danh sách kề và mảng bậc vào.

</details>

---

## Bài 08. Kiểm tra Đồ thị Hai phía (Is Graph Bipartite?)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 785 | GfG: Bipartite Graph
- **Đường dẫn thực hành:** [LeetCode #785](https://leetcode.com/problems/is-graph-bipartite/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/bipartite-graph/1)

### Mô tả bài toán
Cho đồ thị vô hướng gồm `n` đỉnh dưới dạng danh sách kề `graph`, trong đó `graph[u]` là danh sách các đỉnh kề trực tiếp với đỉnh `u` (đồ thị có thể **không liên thông**). Hãy trả về `True` nếu đồ thị là **Đồ thị hai phía (*Bipartite*)** — tức có thể chia tập đỉnh thành hai tập độc lập $A$ và $B$ sao cho mọi cạnh đều nối một đỉnh thuộc $A$ với một đỉnh thuộc $B$.

**Ví dụ:**
```text
Đầu vào: graph = [[1,2,3],[0,2],[0,1,3],[0,2]]
Đầu ra:  False (tồn tại chu trình lẻ 0 - 1 - 2 - 0)

Đầu vào: graph = [[1,3],[0,2],[1,3],[0,2]]
Đầu ra:  True  (tập A = {0, 2}, tập B = {1, 3})
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Tô 2 màu bằng BFS)</strong></summary>

### Phân tích thuật toán
- Khởi tạo mảng `color = [-1] * n` (`-1` là chưa tô màu; hai màu là `0` và `1`).
- **Lưu ý quan trọng:** Vì đồ thị có thể gồm nhiều thành phần liên thông rời nhau, ta bắt buộc phải lặp `for start in range(n)` và phát động BFS từ mọi đỉnh có `color[start] == -1`!
- Trong quá trình duyệt cạnh `(u, v)`:
  - Nếu `v` chưa tô màu: gán màu đối lập `color[v] = 1 - color[u]` rồi đẩy vào hàng đợi.
  - Nếu `v` đã tô màu mà `color[v] == color[u]`: phát hiện chu trình độ dài lẻ $\implies$ trả về `False` ngay lập tức!

```python
from collections import deque
from typing import List


def isBipartite(graph: List[List[int]]) -> bool:
    n = len(graph)
    color = [-1] * n  # -1: chưa tô, 0: nhóm A, 1: nhóm B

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
                    return False  # Xung đột màu -> chứa chu trình độ dài lẻ

    return True
```

- **Độ phức tạp thời gian:** $O(V + E)$.
- **Bộ nhớ phụ:** $O(V)$ cho mảng `color` và hàng đợi BFS.

</details>

---

## Bài 09. Cam Hỏng Lan truyền Đồng thời (Rotting Oranges – Multi-Source BFS)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 994 | GfG: Rotten Oranges
- **Đường dẫn thực hành:** [LeetCode #994](https://leetcode.com/problems/rotting-oranges/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/rotten-oranges2536/1)

### Mô tả bài toán
Cho lưới `grid` kích thước `m x n`, trong đó mỗi ô nhận một trong ba giá trị: `0` (ô trống), `1` (quả cam tươi), hoặc `2` (quả cam đã hỏng). Sau mỗi phút, **tất cả** các quả cam tươi nằm kề 4 hướng với bất kỳ quả cam hỏng nào đều sẽ bị lây hỏng đồng thời. Hãy trả về số phút tối thiểu để không còn quả cam tươi nào trên lưới; nếu có quả cam tươi không bao giờ bị lây tới, trả về `-1`.

**Ví dụ:**
```text
Đầu vào: grid = [[2,1,1],[1,1,0],[0,1,1]]
Đầu ra:  4
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Multi-Source BFS)</strong></summary>

### Phân tích thuật toán
- Nếu chạy BFS riêng lẻ từ từng quả cam hỏng thì sẽ tốn $O((m \cdot n)^2)$ không cần thiết.
- Thay vào đó, ta tưởng tượng một **Siêu đỉnh nguồn ảo (*Virtual Super-Source*)** nối với tất cả các ô có giá trị `2` tại thời điểm $t = 0$: chỉ cần **đẩy đồng loạt tất cả các tọa độ cam hỏng ban đầu vào cùng một hàng đợi `deque` trước khi bắt đầu vòng lặp**!
- Mỗi bước thời gian (1 phút), ta lấy cố định `level_size = len(queue)` phần tử của lớp hiện tại ra xử lý để lan sang lớp kế tiếp, giảm biến đếm `fresh -= 1`.

```python
from collections import deque
from typing import List


def orangesRotting(grid: List[List[int]]) -> int:
    rows, cols = len(grid), len(grid[0])
    queue = deque()
    fresh = 0

    # Bước 1: Đưa toàn bộ nguồn cam hỏng ban đầu vào hàng đợi & đếm cam tươi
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

    # Bước 2: Lan truyền sóng BFS đa nguồn theo từng phút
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

- **Độ phức tạp thời gian:** $O(m \cdot n)$ — mỗi ô chỉ vào hàng đợi tối đa $1$ lần.
- **Bộ nhớ phụ:** $O(m \cdot n)$ trong trường hợp xấu nhất khi hầu hết các ô đều chứa cam hỏng ban đầu.

</details>

---

## Bài 10. Tìm Cạnh Dư thừa Tạo Chu trình (Redundant Connection)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 684 | GfG: Redundant Connection
- **Đường dẫn thực hành:** [LeetCode #684](https://leetcode.com/problems/redundant-connection/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/redundant-connection/1)

### Mô tả bài toán
Một cây vô hướng ban đầu gồm `n` đỉnh được đánh số từ `1` đến `n` (có $n - 1$ cạnh). Người ta đã thêm đúng **một cạnh vô hướng dư thừa** nối hai đỉnh khác nhau vào cây, làm xuất hiện đúng một chu trình. Cho danh sách `n` cạnh `edges`, hãy trả về cạnh có thể xóa đi để đồ thị còn lại trở lại thành một cây `n` đỉnh. Nếu có nhiều đáp án, hãy trả về **cạnh xuất hiện cuối cùng** trong mảng đầu vào `edges`.

**Ví dụ:**
```text
Đầu vào: edges = [[1,2],[2,3],[3,4],[1,4],[1,5]]
Đầu ra:  [1,4]
Giải thích: Các cạnh [1,2], [2,3], [3,4] đã nối thông 1 với 4; cạnh [1,4] là cạnh khép kín chu trình cuối cùng.
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Union-Find)</strong></summary>

### Phân tích thuật toán
- Nếu dùng DFS kiểm tra liên thông lại từ đầu cho từng cạnh thì mất $O(n^2)$.
- Với **Union-Find (Disjoint Set Union)**, ta duyệt tuần tự từng cạnh `[u, v]` theo đúng thứ tự xuất hiện trong `edges`:
  - Nếu `find(u) != find(v)`, hai đỉnh thuộc hai cây con rời nhau $\implies$ gộp chúng lại (chưa tạo chu trình).
  - Vì đồ thị chỉ có đúng $n$ cạnh trên $n$ đỉnh (tức chỉ dư đúng $1$ cạnh so với cây $n - 1$ cạnh), **cạnh đầu tiên và duy nhất** thỏa mãn `find(u) == find(v)` khi thêm dần chính là **cạnh thuộc chu trình xuất hiện cuối cùng** trong danh sách `edges`!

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
            return [u, v]  # Hai đầu mút đã liên thông -> cạnh này khép kín chu trình!

        if rank[ru] < rank[rv]:
            parent[ru] = rv
        elif rank[ru] > rank[rv]:
            parent[rv] = ru
        else:
            parent[rv] = ru
            rank[ru] += 1

    return []
```

- **Độ phức tạp thời gian:** $O(n \cdot \alpha(n)) \approx O(n)$ tuyến tính!
- **Bộ nhớ phụ:** $O(n)$ cho hai mảng `parent` và `rank`.

</details>

---

## Bài 11. Chi phí Tối thiểu Kết nối Tất cả các Điểm (Min Cost to Connect All Points)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 1584 | GfG: Minimum Spanning Tree
- **Đường dẫn thực hành:** [LeetCode #1584](https://leetcode.com/problems/min-cost-to-connect-all-points/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/minimum-spanning-tree/1)

### Mô tả bài toán
Cho mảng `points` biểu diễn tọa độ nguyên của `n` điểm trên mặt phẳng 2D: `points[i] = [x_i, y_i]`. Chi phí nối trực tiếp hai điểm `i` và `j` được tính bằng **khoảng cách Manhattan**:
$$d(i, j) = |x_i - x_j| + |y_i - y_j|$$
Hãy trả về tổng chi phí nhỏ nhất để kết nối toàn bộ `n` điểm sao cho giữa hai điểm bất kỳ luôn có đường đi (tức tìm trọng số Cây khung nhỏ nhất – MST).

**Ví dụ:**
```text
Đầu vào: points = [[0,0],[2,2],[3,10],[5,2],[7,0]]
Đầu ra:  20
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Prim Đồ thị Dày tối ưu $O(n^2)$)</strong></summary>

### Phân tích thuật toán & Lựa chọn Cấu trúc Dữ liệu
- Đây là một **Đồ thị đầy đủ (*Complete / Dense Graph*)** $K_n$ vì bất kỳ cặp điểm nào cũng có thể nối với nhau, tức số cạnh là $|E| = \frac{n(n - 1)}{2} = \Theta(n^2)$.
- Nếu dùng Kruskal hoặc Prim với Binary Heap, ta phải tạo/đẩy tới $\Theta(n^2)$ cạnh, tốn $O(n^2 \log n)$ thời gian và $O(n^2)$ bộ nhớ RAM (với $n = 1000$, phải tạo ~500,000 tuple cạnh).
- Ngược lại, dùng **Thuật toán Prim dạng mảng cho đồ thị dày** (không dùng Heap): chỉ cần duy trì mảng 1 chiều `min_dist[v]` lưu khoảng cách ngắn nhất từ điểm `v` chưa vào cây tới tập đỉnh đã vào MST. Trong mỗi vòng của $n$ vòng, tìm đỉnh `u` có `min_dist[u]` nhỏ nhất mất $O(n)$ và cập nhật khoảng cách tới các đỉnh còn lại mất $O(n)$ $\implies$ đạt thời gian tối ưu tuyệt đối **$O(n^2)$** và bộ nhớ chỉ **$O(n)$**!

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
        # Bước 1: Chọn đỉnh u chưa thuộc MST có khoảng cách kết nối nhỏ nhất trong O(n)
        u = -1
        for i in range(n):
            if not in_mst[i] and (u == -1 or min_dist[i] < min_dist[u]):
                u = i

        in_mst[u] = True
        total_cost += min_dist[u]

        # Bước 2: Cập nhật khoảng cách Manhattan từ u tới các đỉnh chưa thuộc MST
        ux, uy = points[u]
        for v in range(n):
            if not in_mst[v]:
                manhattan = abs(ux - points[v][0]) + abs(uy - points[v][1])
                if manhattan < min_dist[v]:
                    min_dist[v] = manhattan

    return int(total_cost)
```

- **Độ phức tạp thời gian:** $O(n^2)$ — nhanh hơn hẳn $O(n^2 \log n)$ của Kruskal / Heap-Prim trên đồ thị đầy đủ $K_n$.
- **Bộ nhớ phụ:** $O(n)$ — không cần cấp phát danh sách $\Theta(n^2)$ cạnh!

</details>

---

## Bài 12. Thời gian Trễ Mạng & Chuyến bay Rẻ nhất tối đa K Điểm dừng (Network Delay Time & Cheapest Flights Within K Stops)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 743 & LeetCode 787 | GfG: Cheapest Flights Within K Stops
- **Đường dẫn thực hành:** [LeetCode #743](https://leetcode.com/problems/network-delay-time/) \| [LeetCode #787](https://leetcode.com/problems/cheapest-flights-within-k-stops/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/cheapest-flights-within-k-stops/1)

### Mô tả bài toán
Bộ đôi bài toán đối sánh trực tiếp hai thuật toán SSSP kinh điển:
1. **Network Delay Time (#743):** Cho mạng gồm `n` nút (`1..n`) và danh sách cạnh truyền tin có hướng `times[i] = (u_i, v_i, w_i)` với thời gian truyền không âm `w_i`. Xuất phát một tín hiệu từ nút `k`, hãy trả về thời gian ngắn nhất để **tất cả `n` nút** đều nhận được tín hiệu (trả về `-1` nếu có nút không thể nhận).
2. **Cheapest Flights Within K Stops (#787):** Cho `n` sân bay (`0..n-1`) và các chuyến bay `flights[i] = [from_i, to_i, price_i]`. Hãy tìm tổng giá vé rẻ nhất từ `src` đến `dst` với **tối đa `k` điểm dừng trung gian** (tức đường đi gồm **tối đa `k + 1` chặng bay**); trả về `-1` nếu không có hành trình thỏa mãn.

**Ví dụ (#787):**
```text
Đầu vào: n = 3, flights = [[0,1,100],[1,2,100],[0,2,500]], src = 0, dst = 2, k = 1
Đầu ra:  200 (0 -> 1 -> 2 có 1 điểm dừng trung gian là sân bay 1)
Nếu k = 0 (bay thẳng không dừng): Đầu ra là 500!
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Dijkstra vs. Bellman-Ford Giới hạn $K+1$ Vòng)</strong></summary>

### Phân tích thuật toán
- **Bài #743 (Không ràng buộc số cạnh, trọng số $\ge 0$):** Áp dụng trực tiếp **Thuật toán Dijkstra** từ nguồn `k`. Thời gian để toàn mạng nhận tín hiệu chính là $\max_{1 \le v \le n} \text{dist}[v]$ (nếu bằng $\infty$ thì trả về `-1`).
- **Bài #787 (Ràng buộc tối đa `k` điểm dừng $\iff$ tối đa `k + 1` cạnh):** Dijkstra thông thường chỉ lưu một `dist[u]` nên sẽ chốt nhầm một đường đi rẻ nhưng tốn quá nhiều điểm dừng và chặn mất đường đi đắt hơn một chút ở đầu nhưng đủ điểm dừng về đích! Ngược lại, **Bellman-Ford sửa đổi chạy đúng `k + 1` vòng** kèm **mảng bản chụp `next_dist = dist[:]`** bảo đảm tuyệt đối rằng sau vòng thứ $r$ ($1 \le r \le k + 1$), `dist[v]` là chi phí nhỏ nhất đến `v` sử dụng **tối đa $r$ cạnh** (việc đọc từ `dist` cũ và ghi sang `next_dist` ngăn không cho nhiều cạnh nối đuôi nhau trong cùng một vòng lặp!).

```python
import heapq
from typing import List, Tuple


def networkDelayTime(times: List[List[int]], n: int, k: int) -> int:
    """LeetCode #743: Dijkstra với heapq lazy deletion trong O((V + E) log V)."""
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
    """LeetCode #787: Bellman-Ford giới hạn k + 1 vòng với mảng snapshot trong O(k * E)."""
    dist = [float("inf")] * n
    dist[src] = 0

    # Tối đa k điểm dừng trung gian <=> tối đa k + 1 cạnh (chặng bay)
    for _ in range(k + 1):
        next_dist = dist[:]  # Bản chụp ngăn cập nhật dây chuyền nhiều cạnh trong 1 vòng!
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

- **Độ phức tạp thời gian:**
  - `networkDelayTime` (Dijkstra): $O((V + E) \log V)$.
  - `findCheapestPrice` (Modified Bellman-Ford): $O((k + 1) \cdot E)$.
- **Bộ nhớ phụ:** $O(V + E)$ cho Dijkstra; chỉ $O(V)$ cho Bellman-Ford giới hạn $k + 1$ vòng.

</details>

---

> © 2026 TS. Vũ Đức Minh – Khoa Khoa học Dữ liệu & Trí tuệ Nhân tạo, Trường Đại học Kinh tế Quốc dân (NEU).
