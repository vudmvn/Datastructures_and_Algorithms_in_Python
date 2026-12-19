# 📝 Hệ thống Bài tập Thực hành: Hàm Băm, Bảng Băm và Xử lý Xung đột (Hash Tables Practice Set)

**Cập nhật lần cuối:** 19 tháng 12 năm 2026

> **Học phần:** Cấu trúc dữ liệu và Giải thuật với Python (DSAI1002)  
> **Giảng viên:** TS. Vũ Đức Minh (`minhvd@neu.edu.vn`) – Khoa Khoa học Dữ liệu & Trí tuệ Nhân tạo, Trường Đại học Kinh tế Quốc dân (NEU)  
> **Chủ đề:** Hàm Băm, Bảng Băm và Xử lý Xung đột (Hash Functions, Hash Tables & Collision Resolution)  
> **Tài liệu tham khảo:** Cormen et al. (*Introduction to Algorithms – CLRS*, Chapter 11); Goodrich, Tamassia & Goldwasser (*Data Structures and Algorithms in Python*, Chapter 10); Narasimha Karumanchi (*Data Structures and Algorithmic Thinking with Python*, Chapter 11).  
> **Cấu trúc bộ tài liệu:**
> - **Phần 1:** Câu hỏi Trắc nghiệm & Lý thuyết Cốt lõi (12 câu Quiz `Quiz 01`–`Quiz 12` có đáp án và giải thích chi tiết)
> - **Phần 2:** Bài tập Tự luận, Mô phỏng Vết & Phân tích Kiến trúc (5 bài toán chuyên sâu `T1`–`T5`)
> - **Phần 3:** Cài đặt Cấu trúc Dữ liệu & Thao tác Cốt lõi – Chaining, Open Addressing & Rolling Hash (3 bài toán lớn `C01`–`C03`)
> - **Phần 4:** Bài tập Lập trình Cơ bản – Easy Level (6 bài toán chuẩn LeetCode & GeeksforGeeks `01`–`06`)
> - **Phần 5:** Bài tập Lập trình Trung bình – Medium Level (6 bài toán chuẩn LeetCode & GeeksforGeeks `07`–`12`)

---

## 📌 Bảng Tổng hợp Bài tập Luyện Code (LeetCode & GeeksforGeeks)

### Nhóm I: Cài đặt Cấu trúc Dữ liệu & Thao tác Cốt lõi (Core ADT Operations)

| STT | Tên bài toán | Cấu trúc / Cơ chế | Thao tác trọng tâm | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| C01 | **Design HashSet & HashMap (Separate Chaining)** (Thiết kế Tập băm & Bảng băm Nối kết riêng biệt) | Separate Chaining | `add`/`put`, `get`, `remove`, `contains`, băm lại động (*dynamic resizing*) khi $\alpha > 0.75$ | [#705](https://leetcode.com/problems/design-hashset/) \| [#706](https://leetcode.com/problems/design-hashmap/) | [GfG Hashing Chaining](https://www.geeksforgeeks.org/problems/separate-chaining-in-hashing-1587115621/1) |
| C02 | **Design Open-Addressing HashMap** (Thiết kế Bảng băm Địa chỉ mở & Xóa lười) | Linear Probing + `_TOMBSTONE` | `put` (tái sử dụng bia mộ), `get`, `remove` (`_TOMBSTONE`), nén dọn bia mộ | [#706](https://leetcode.com/problems/design-hashmap/) | [GfG Linear Probing](https://www.geeksforgeeks.org/problems/linear-probing-in-hashing-1587115620/1) |
| C03 | **Polynomial Rolling Hash & Rabin-Karp Search** (Hàm băm đa thức cuốn & Đối sánh chuỗi Rabin-Karp) | Horner's Rule Rolling Hash | Băm cửa sổ trượt $O(1)$, kiểm chứng chính xác Las Vegas trong $O(n + m)$ kỳ vọng | [#28](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/) | [GfG Rabin-Karp](https://www.geeksforgeeks.org/problems/search-pattern-rabin-karp-algorithm--141631/1) |

### Nhóm II: Bài tập Lập trình Thuật toán – Mức độ Cơ bản (Easy Level)

| STT | Tên bài toán | Cấp độ | Kỹ thuật trọng tâm | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| 01 | **Two Sum** (Tìm cặp số có tổng bằng đích) | 🟢 Easy | Tra cứu phần bù `target - x` một lượt với Hash Map | [#1](https://leetcode.com/problems/two-sum/) | [GfG Practice](https://www.geeksforgeeks.org/problems/key-pair5616/1) |
| 02 | **Contains Duplicate I & II** (Kiểm tra phần tử trùng lặp & trùng trong cửa sổ $k$) | 🟢 Easy | Hash Set toàn cục & Hash Set cửa sổ trượt kích thước $k$ | [#217](https://leetcode.com/problems/contains-duplicate/) \| [#219](https://leetcode.com/problems/contains-duplicate-ii/) | [GfG Practice](https://www.geeksforgeeks.org/problems/k-distance-from-root/1) |
| 03 | **Valid Anagram** (Kiểm tra từ đảo chữ) | 🟢 Easy | Bảng đếm tần suất ký tự (*Frequency Counter*) | [#242](https://leetcode.com/problems/valid-anagram/) | [GfG Practice](https://www.geeksforgeeks.org/problems/anagram-1587115620/1) |
| 04 | **Isomorphic Strings** (Chuỗi đẳng cấu) | 🟢 Easy | Ánh xạ song ánh hai chiều (`s_to_t` & `t_to_s`) | [#205](https://leetcode.com/problems/isomorphic-strings/) | [GfG Practice](https://www.geeksforgeeks.org/problems/isomorphic-strings-1587115620/1) |
| 05 | **First Unique Character in a String** (Ký tự không lặp đầu tiên) | 🟢 Easy | Quét hai lượt với Hash Map tần suất | [#387](https://leetcode.com/problems/first-unique-character-in-a-string/) | [GfG Practice](https://www.geeksforgeeks.org/problems/non-repeating-character-1587115620/1) |
| 06 | **Intersection of Two Arrays** (Giao của hai mảng) | 🟢 Easy | Tra cứu thành viên $O(1)$ và khử trùng trên Hash Set | [#349](https://leetcode.com/problems/intersection-of-two-arrays/) | [GfG Practice](https://www.geeksforgeeks.org/problems/intersection-of-two-arrays2404/1) |

### Nhóm III: Bài tập Lập trình Thuật toán – Mức độ Trung bình (Medium Level)

| STT | Tên bài toán | Cấp độ | Kỹ thuật trọng tâm | LeetCode | GeeksforGeeks |
|:---:|:---|:---:|:---|:---:|:---:|
| 07 | **Group Anagrams** (Gom nhóm các chuỗi đảo chữ) | 🟡 Medium | Khóa chuẩn hóa `tuple` vector tần suất 26 ký tự $O(N \cdot K)$ | [#49](https://leetcode.com/problems/group-anagrams/) | [GfG Practice](https://www.geeksforgeeks.org/problems/print-anagrams-together/1) |
| 08 | **Subarray Sum Equals K** (Đếm mảng con liên tiếp có tổng bằng $K$) | 🟡 Medium | Tổng tiền tố (*Prefix Sum*) + Hash Map đếm tần suất `{0: 1}` | [#560](https://leetcode.com/problems/subarray-sum-equals-k/) | [GfG Practice](https://www.geeksforgeeks.org/problems/subarrays-with-sum-k/1) |
| 09 | **Longest Consecutive Sequence** (Dãy số liên tiếp dài nhất) | 🟡 Medium | Hash Set + Chỉ mở rộng từ điểm khởi đầu dãy (`x - 1 not in S`) $O(n)$ | [#128](https://leetcode.com/problems/longest-consecutive-sequence/) | [GfG Practice](https://www.geeksforgeeks.org/problems/longest-consecutive-subsequence2449/1) |
| 10 | **Longest Substring Without Repeating Characters** (Chuỗi con dài nhất không lặp ký tự) | 🟡 Medium | Cửa sổ trượt + Hash Map lưu vị trí xuất hiện gần nhất | [#3](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | [GfG Practice](https://www.geeksforgeeks.org/problems/length-of-the-longest-substring3036/1) |
| 11 | **Contiguous Array** (Mảng con cân bằng số lượng bit 0 và 1 dài nhất) | 🟡 Medium | Chuẩn hóa `0 -> -1, 1 -> +1` + Hash Map lưu chỉ số đầu tiên của tổng cân bằng | [#525](https://leetcode.com/problems/contiguous-array/) | [GfG Practice](https://www.geeksforgeeks.org/problems/largest-subarray-of-0s-and-1s/1) |
| 12 | **LRU Cache** (Bộ nhớ đệm thay thế phần tử ít dùng gần nhất) | 🟡 Medium | Kết hợp Hash Map + Danh sách liên kết đôi có Sentinel đạt $O(1)$ tuyệt đối | [#146](https://leetcode.com/problems/lru-cache/) | [GfG Practice](https://www.geeksforgeeks.org/problems/lru-cache/1) |

---

# Phần 1: Câu hỏi Trắc nghiệm & Lý thuyết Cốt lõi (Conceptual Quizzes)

### Quiz 01. Kiến trúc Hai Giai đoạn của Hàm Băm (Hash Code Map vs. Compression Map)
Trong kiến trúc chuẩn của một bảng băm có kích thước mảng vật lý là $m$, việc phân tách hàm băm thành hai giai đoạn $h(k) = h_2(h_1(k))$ có vai trò chính xác là gì?

- [ ] A. Giai đoạn $h_1$ dùng để sắp xếp các khóa theo thứ tự từ điển, còn giai đoạn $h_2$ dùng để tìm kiếm nhị phân trên mảng kích thước $m$.
- [ ] B. Ánh xạ mã băm (*Hash Code Map*) $h_1: U \to \mathbb{Z}$ chuyển đổi một khóa bất kỳ (chuỗi, bộ giá trị, đối tượng) thành một số nguyên độc lập với kích thước bảng; còn ánh xạ nén (*Compression Map*) $h_2: \mathbb{Z} \to \{0, 1, \dots, m-1\}$ co số nguyên đó về đúng miền chỉ số hợp lệ của mảng ngăn chứa.
- [ ] C. Giai đoạn $h_1$ chỉ chạy khi chèn phần tử, còn giai đoạn $h_2$ chỉ chạy khi xóa phần tử.
- [ ] D. Hai giai đoạn $h_1$ và $h_2$ đảm bảo triệt tiêu hoàn toàn $100\%$ khả năng xảy ra xung đột (*collision*) cho mọi tập dữ liệu đầu vào.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- **Giai đoạn 1 – Ánh xạ mã băm ($h_1: U \to \mathbb{Z}$):** Đảm nhận trách nhiệm biểu diễn mọi kiểu dữ liệu khóa khả băm sang tập số nguyên lớn (trong Python chính là phương thức `__hash__()`). Thiết kế của $h_1$ hoàn toàn độc lập với kích thước hiện tại của bảng băm.
- **Giai đoạn 2 – Ánh xạ nén ($h_2: \mathbb{Z} \to \{0, \dots, m-1\}$):** Thuộc về cài đặt nội bộ của bảng băm (ví dụ phép chia lấy dư $z \bmod m$ hoặc hàm nén phổ quát MAD). Khi bảng băm thay đổi kích thước lên $m'$, đối tượng khóa có thể tái sử dụng giá trị $h_1(k)$ và chỉ cần tính lại $h_2$ theo $m'$.
- Lưu ý: Do không gian khóa $|U| \gg m$, theo Nguyên lý Chuồng bồ câu, không một hàm băm tất định nào có thể loại bỏ $100\%$ xung đột cho mọi tập đầu vào.

</details>

---

### Quiz 02. Vai trò của Kích thước Nguyên tố $m$ trong Phương pháp Chia lấy dư
Khi sử dụng ánh xạ nén dạng chia lấy dư $h_2(z) = z \bmod m$, tại sao ta nên chọn $m$ là một **số nguyên tố** (không quá gần lũy thừa của $2$ hoặc $10$) thay vì chọn một hợp số chẵn như $m = 1000$ hay $m = 2^p$?

- [ ] A. Vì CPU thực hiện phép chia modulo cho số nguyên tố nhanh hơn phép dịch bit với $2^p$.
- [ ] B. Vì nếu các mã băm trong dữ liệu thực tế có chung ước số $d > 1$ với $m$ ($\gcd(d, m) = c > 1$), thì mọi khóa dạng $z = q \cdot d$ sẽ chỉ rơi vào các ngăn là bội của $c$, làm bỏ hoang $(1 - 1/c)$ tổng số ngăn; chọn $m$ nguyên tố giúp $\gcd(d, m) = 1$ với hầu hết chu kỳ dữ liệu tự nhiên.
- [ ] C. Vì Python bắt buộc kích thước của mọi danh sách `list` phải là số nguyên tố.
- [ ] D. Vì chọn $m$ nguyên tố cho phép hệ số tải $\alpha$ trong Địa chỉ mở vượt quá $2.0$.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- Giả sử các khóa đầu vào đều là bội của $25$ (ví dụ mã hóa đơn `2500, 2525, 2550, ...`) và ta chọn $m = 1000$. Vì $\gcd(25, 1000) = 25$, giá trị $z \bmod 1000$ luôn chia hết cho $25$, nghĩa là dữ liệu chỉ dồn vào đúng $1000 / 25 = 40$ ngăn ($96\%$ bảng bị bỏ trống hoàn toàn!).
- Tương tự, nếu chọn $m = 2^p$ với một hàm mã băm yếu, phép $z \bmod 2^p$ chỉ giữ lại đúng $p$ bit thấp nhất và vứt bỏ toàn bộ thông tin ở các bit bậc cao.
- Khi $m$ là số nguyên tố (ví dụ $m = 1009$), $\gcd(d, 1009) = 1$ với mọi $d$ không chia hết cho $1009$, giúp phân tán đều các chuỗi khóa tuần hoàn trên toàn bộ $m$ ngăn và làm mọi bit của $z$ đều đóng góp vào chỉ số ngăn.

</details>

---

### Quiz 03. Hàm Băm Đa thức Cuốn (Polynomial Rolling Hash) vs. Tổng Mã Ký tự
Xét hai cách tính mã băm cho chuỗi ký tự $s = s_0 s_1 \dots s_{L-1}$:
1. Tổng mã Unicode: $h_{\text{sum}}(s) = \sum_{i=0}^{L-1} \text{ord}(s_i)$.
2. Đa thức cuốn theo Quy tắc Horner với cơ số $a = 31$: $h_{\text{poly}}(s) = \sum_{i=0}^{L-1} \text{ord}(s_i) \cdot a^{L-1-i}$.

Nhận định nào dưới đây giải thích đúng nhất sự vượt trội của Hàm băm đa thức cuốn?

- [ ] A. $h_{\text{sum}}$ có độ phức tạp $O(L^2)$, trong khi $h_{\text{poly}}$ có độ phức tạp $O(1)$.
- [ ] B. Phép cộng giao hoán khiến $h_{\text{sum}}$ sinh ra cùng một mã băm cho mọi chuỗi đảo chữ (*anagrams* như `"stop"`, `"tops"`, `"pots"`, `"spot"`) và tập giá trị đầu ra rất hẹp; trong khi $h_{\text{poly}}$ gắn trọng số lũy thừa $a^{L-1-i}$ cho từng vị trí ký tự, vừa phân biệt chính xác thứ tự ký tự vừa tính được trong $O(L)$ nhờ Quy tắc Horner.
- [ ] C. $h_{\text{poly}}$ không bao giờ gặp hiện tượng xung đột với bất kỳ hai chuỗi khác nhau nào.
- [ ] D. $h_{\text{sum}}$ không thể tính được cho các chuỗi chứa chữ cái viết hoa.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- Với $h_{\text{sum}}$, phép cộng có tính giao hoán nên mọi hoán vị ký tự của cùng một từ đều va chạm $100\%$. Hơn nữa, một chuỗi ASCII dài $10$ ký tự chỉ có tổng nằm trong đoạn hẹp $[0, 1270]$, làm hầu hết bảng băm kích thước lớn bị bỏ trống.
- Hàm băm đa thức cuốn gán trọng số vị trí $a^{L-1-i}$ (thường chọn $a \in \{31, 33, 37, 257\}$), phá vỡ hoàn toàn tính đối xứng hoán vị: $h_{\text{poly}}(\text{"NEU"}) \neq h_{\text{poly}}(\text{"UEN"})$. Nhờ Quy tắc Horner $h \leftarrow h \cdot a + \text{ord}(s_i)$, toàn bộ đa thức vẫn được tính chỉ với $L$ phép nhân và $L$ phép cộng ($O(L)$).

</details>

---

### Quiz 04. Hợp đồng Khả băm (`__hash__` & `__eq__`) và Tính Khả biến trong Python
Trong ngôn ngữ Python, khẳng định nào dưới đây mô tả **chính xác** hợp đồng khả băm (*hashability contract*) và lý do các kiểu khả biến như `list`, `dict`, `set` không thể dùng làm khóa của `dict`?

- [ ] A. Hợp đồng yêu cầu hai đối tượng có cùng mã băm (`hash(a) == hash(b)`) thì bắt buộc phải bằng nhau (`a == b`).
- [ ] B. Hợp đồng yêu cầu nếu `a == b` thì bắt buộc `hash(a) == hash(b)`, đồng thời giá trị `hash(a)` phải bất biến trong suốt vòng đời đối tượng; nếu một đối tượng khả biến thay đổi nội dung sau khi chèn vào `dict`, mã băm của nó bị đổi khiến thao tác tra cứu tìm nhầm sang ngăn khác và không thể tìm lại chính đối tượng đó.
- [ ] C. `list` không làm khóa được chỉ vì `list` tốn nhiều bộ nhớ hơn `tuple`.
- [ ] D. Một `tuple` luôn luôn khả băm (*hashable*) ngay cả khi bên trong nó chứa một phần tử kiểu `list` (ví dụ `([1, 2], "NEU")`).

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- **Chiều kéo theo của hợp đồng băm:** $a == b \implies \text{hash}(a) == \text{hash}(b)$. Chiều ngược lại **không** bắt buộc đúng: hai đối tượng khác nhau ($a \neq b$) vẫn có thể có cùng mã băm — đó chính là hiện tượng xung đột băm bình thường.
- **Tính bất biến của mã băm:** Bảng băm định vị phần tử dựa trên ngăn $h(k) \bmod m$ tại thời điểm chèn. Nếu khóa bị sửa đổi trạng thái làm `hash(k)` thay đổi, lần gọi `dict[k]` tiếp theo sẽ nhảy tới một ngăn hoàn toàn khác, gây lỗi thất lạc dữ liệu âm thầm. Do đó Python gán `__hash__ = None` cho `list`, `dict`, `set`.
- Một `tuple` chỉ khả băm **khi và chỉ khi tất cả các phần tử bên trong nó đều khả băm** (`hash(([1, 2], "NEU"))` sẽ lập tức ném `TypeError: unhashable type: 'list'`).

</details>

---

### Quiz 05. Hệ số Tải $\alpha = n / m$ giữa Nối kết Riêng biệt và Địa chỉ Mở
Gọi $n$ là số phần tử đang lưu trữ và $m$ là số ngăn (*slots / buckets*) của mảng bảng băm. Nhận định nào sau đây là **đúng** về hệ số tải $\alpha = n / m$?

- [ ] A. Trong cả hai chiến lược Separate Chaining và Open Addressing, hệ số tải $\alpha$ không bao giờ được vượt quá $1.0$.
- [ ] B. Trong Separate Chaining, $\alpha$ biểu diễn độ dài trung bình của mỗi chuỗi liên kết và hoàn toàn có thể lớn hơn $1$ ($\alpha > 1$, hiệu năng suy giảm tuyến tính theo $O(1 + \alpha)$); ngược lại, trong Open Addressing mỗi ngăn chỉ chứa tối đa 1 phần tử nên bắt buộc $\alpha \le 1$ (thực tế phải duy trì $\alpha < 1$, thường $\le 0.66$, để luôn còn ô trống kết thúc chuỗi dò).
- [ ] C. Trong Open Addressing, hệ số tải $\alpha$ càng tiến sát $1.0$ thì tốc độ tìm kiếm càng nhanh nhờ tận dụng tối đa RAM.
- [ ] D. Hệ số tải $\alpha$ chỉ phụ thuộc vào tốc độ xung nhịp CPU chứ không phụ thuộc vào $n$ và $m$.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- **Separate Chaining:** Mỗi ngăn `buckets[i]` trỏ tới một danh sách liên kết bên ngoài mảng chính, nên bảng có $m = 10$ ngăn vẫn lưu được $n = 30$ phần tử ($\alpha = 3.0$). Dưới giả thiết SUHA, thời gian tìm kiếm kỳ vọng là $\Theta(1 + \alpha)$.
- **Open Addressing:** Toàn bộ phần tử nằm trực tiếp bên trong $m$ ô của mảng phẳng nên bất đẳng thức vật lý $n \le m \iff \alpha \le 1$ luôn phải thỏa mãn. Hơn nữa, khi $\alpha \to 1$, số bước dò kỳ vọng $\approx \frac{1}{1 - \alpha}$ (hoặc $\frac{1}{2}\left(1 + \frac{1}{(1-\alpha)^2}\right)$ với Dò tuyến tính) tăng vọt theo hàm phân thức, và phép tìm kiếm không thành công bắt buộc phải chạm được ít nhất một ô `None` để dừng lại, nên thực tế luôn phải băm lại trước khi bảng đầy (ngưỡng $\alpha_{\max} \approx 0.5 - 0.66$).

</details>

---

### Quiz 06. Nghịch lý Ngày sinh (Birthday Paradox) và Xác suất Xung đột
Nếu chèn ngẫu nhiên đồng nhất các khóa vào một bảng băm có $m = 365$ ngăn, cần chèn tối thiểu khoảng bao nhiêu khóa $n$ để xác suất xảy ra **ít nhất một vụ xung đột** vượt ngưỡng $50\%$?

- [ ] A. $n = 183$ khóa (xấp xỉ $m / 2$).
- [ ] B. $n = 366$ khóa (theo Nguyên lý Chuồng bồ câu).
- [ ] C. Chỉ cần $n = 23$ khóa (tương ứng hệ số tải cực nhỏ $\alpha \approx 6.3\%$, tuân theo quy luật tiệm cận $n \approx 1.18\sqrt{m}$).
- [ ] D. $n = 100$ khóa.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: C**

**Giải thích:**
- Nguyên lý Chuồng bồ câu cho biết ngưỡng chắc chắn $100\%$ xảy ra xung đột là $n = m + 1 = 366$.
- Tuy nhiên, Nghịch lý Ngày sinh chứng minh xác suất có ít nhất một cặp khóa va chạm đạt $50\%$ sớm hơn rất nhiều, ngay tại:
  $$n \approx \sqrt{2m \ln 2} \approx 1.177\sqrt{m}$$
  Với $m = 365$, chỉ cần $n = 23$ khóa thì xác suất xảy ra xung đột đã đạt $50.73\%$! Điều này khẳng định rằng trong mọi bảng băm thực tế, **ta không thể né tránh xung đột bằng cách chỉ cấp phát mảng vừa phải, mà bắt buộc phải thiết kế cơ chế xử lý xung đột hiệu quả**.

</details>

---

### Quiz 07. Hiện tượng Gom cụm Sơ cấp (Primary Clustering) vs. Gom cụm Thứ cấp (Secondary Clustering)
Sự khác biệt bản chất giữa **Gom cụm sơ cấp** trong Dò tuyến tính (*Linear Probing*) và **Gom cụm thứ cấp** trong Dò bậc hai (*Quadratic Probing*) là gì?

- [ ] A. Gom cụm sơ cấp chỉ xảy ra khi $m$ là số nguyên tố, còn gom cụm thứ cấp chỉ xảy ra khi $m$ là số chẵn.
- [ ] B. Trong Gom cụm sơ cấp, các ô bận liên tiếp dính liền thành những khối đặc kéo dài — bất kỳ khóa nào rơi vào **bất cứ vị trí nào** bên trong khối đều phải trượt đến tận cuối khối và nối dài khối đó thêm 1 ô (*hiệu ứng đám đông càng lớn càng hút thêm va chạm*); còn trong Gom cụm thứ cấp, chỉ những khóa có **cùng chính xác ngăn băm gốc** $h_1(k_1) = h_1(k_2)$ mới đi theo cùng một quỹ đạo nhảy bậc hai.
- [ ] C. Gom cụm thứ cấp nghiêm trọng hơn và gây ra nhiều bước dò hơn gom cụm sơ cấp.
- [ ] D. Cả Dò tuyến tính và Băm kép (*Double Hashing*) đều bị gom cụm sơ cấp giống hệt nhau.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- **Primary Clustering (Dò tuyến tính $h(k, i) = (h_1(k) + i) \bmod m$):** Nếu một khối liên tiếp gồm $L$ ô từ chỉ số $a$ đến $a + L - 1$ đã đầy, xác suất để khóa ngẫu nhiên mới chiếm ngay ô trống kế tiếp $a + L$ vọt lên thành $\frac{L + 1}{m}$ (thay vì $\frac{1}{m}$), đồng thời có thể hàn gắn hai cụm rời nhau thành một siêu cụm khổng lồ.
- **Secondary Clustering (Dò bậc hai $h(k, i) = (h_1(k) + i^2) \bmod m$):** Bước nhảy tăng theo bình phương $+1, +4, +9, \dots$ giúp nhảy vọt qua các khối liền kề, xóa bỏ gom cụm sơ cấp. Tuy nhiên vì bước nhảy $i^2$ chỉ phụ thuộc vào số thứ tự bước dò $i$ chứ không phụ thuộc vào giá trị khóa $k$, các khóa trùng ngăn gốc $h_1$ vẫn dẫm chân lên nhau (gom cụm thứ cấp — nhẹ hơn nhiều và được khắc phục triệt để bởi Băm kép).

</details>

---

### Quiz 08. Vì sao Xóa trong Dò Tuyến tính Bắt buộc Dùng Lính canh `_TOMBSTONE`?
Trong bảng băm Địa chỉ mở dùng Dò tuyến tính, giả sử ba khóa $k_1, k_2, k_3$ có cùng mã băm gốc $h_1 = 4$ được chèn lần lượt vào các ô `4`, `5`, `6`. Nếu khi thực hiện `remove(k_2)`, lập trình viên gán trực tiếp ô `5` về `None` (`table[5] = None`), hậu quả nghiêm trọng nào sẽ xảy ra?

- [ ] A. Ô số `4` chứa $k_1$ cũng sẽ bị trình thu gom rác xóa mất.
- [ ] B. Khi gọi `get(k_3)`, thuật toán bắt đầu từ ô `4` (thấy $k_1 \neq k_3$), tiến sang ô `5` gặp `None` nên kết luận sai lầm rằng chuỗi dò đã kết thúc và trả về **không tìm thấy $k_3$** (*false negative*), đồng thời nếu gọi `put(k_3, v_new)` sẽ chèn thêm một bản sao trùng lặp của $k_3$ vào ô `5`!
- [ ] C. Chương trình sẽ lập tức ném lỗi `ZeroDivisionError`.
- [ ] D. Không có bất kỳ lỗi nào xảy ra, việc gán `None` là hoàn toàn chính xác và tối ưu bộ nhớ.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- Trong Địa chỉ mở, mỗi ô đang bận đóng vai trò là một "mắt xích cầu nối" dẫn đường cho các khóa va chạm nằm phía sau nó trên chuỗi dò.
- Gán thẳng `table[5] = None` chặt đứt cầu nối này:
  1. `get(k_3)` dừng sớm tại ô `5` và báo không tồn tại dù $k_3$ vẫn nằm nguyên ở ô `6`.
  2. `put(k_3, v_new)` dừng sớm tại ô `5` và chèn mới thay vì ghi đè ô `6`, phá vỡ tiên đề khóa duy nhất của Map ADT!
- Đặt lính canh bia mộ `_TOMBSTONE` tại ô `5` bảo đảm: **`get` bước tiếp qua `_TOMBSTONE`** để tìm thấy $k_3$ ở ô `6`, còn **`put` ghi nhớ vị trí `_TOMBSTONE` đầu tiên để tái chế** sau khi đã kiểm tra hết chuỗi dò xác nhận khóa mới chưa tồn tại.

</details>

---

### Quiz 09. Điều kiện Nguyên tố Cùng nhau trong Băm Kép (Double Hashing)
Xét bảng băm Địa chỉ mở kích thước $m$ sử dụng Băm kép với công thức dò:
$$h(k, i) = (h_1(k) + i \cdot h_2(k)) \bmod m \quad (i = 0, 1, \dots, m - 1)$$
Hai điều kiện toán học bắt buộc đối với hàm băm bước nhảy $h_2(k)$ để dãy dò có khả năng đi qua **đầy đủ cả $m$ ngăn khác nhau** của bảng là gì?

- [ ] A. $h_2(k) = 0$ và $m$ phải là bội của $10$.
- [ ] B. $h_2(k) \neq 0$ với mọi khóa $k$, và $\gcd(h_2(k), m) = 1$ (bước nhảy $h_2(k)$ nguyên tố cùng nhau với kích thước bảng $m$).
- [ ] C. $h_2(k)$ bắt buộc phải luôn bằng $h_1(k)$ với mọi khóa $k$.
- [ ] D. $h_2(k) > m$ và $h_2(k)$ phải là số chẵn.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
1. **Khác không ($h_2(k) \neq 0$):** Nếu $h_2(k) = 0$, mọi bước dò $i \ge 0$ đều dậm chân vĩnh viễn tại đúng một ô $h_1(k)$!
2. **Nguyên tố cùng nhau ($\gcd(h_2(k), m) = 1$):** Trong nhóm cộng modulo $\mathbb{Z}_m$, phần tử $d = h_2(k)$ sinh ra một chu trình con có kích thước đúng bằng $\frac{m}{\gcd(d, m)}$. Nếu $\gcd(h_2(k), m) = c > 1$ (ví dụ $m = 12, h_2(k) = 4 \implies c = 4$), chuỗi dò chỉ lặp đi lặp lại trên đúng $12 / 4 = 3$ ô rồi bế tắc dù $9$ ô còn lại hoàn toàn trống!
- Hai cách thiết kế chuẩn đảm bảo $\gcd(h_2(k), m) = 1$:
  - Chọn **$m$ là số nguyên tố** và đặt $h_2(k) = q - (k \bmod q) \in \{1, \dots, q\}$ với số nguyên tố $q < m$.
  - Chọn **$m = 2^p$** và ép $h_2(k)$ luôn trả về một **số nguyên lẻ**.

</details>

---

### Quiz 10. Định lý Đảm bảo Tìm thấy Ô trống của Dò Bậc hai (Quadratic Probing Guarantee)
Với phương pháp Dò bậc hai thuần túy $h(k, i) = (h_1(k) + i^2) \bmod m$, điều kiện đủ để thuật toán **luôn chắc chắn tìm được ít nhất một ô trống** khi chèn khóa mới là gì?

- [ ] A. Chỉ cần bảng còn ít nhất $1$ ô trống ($\alpha < 1.0$) với mọi kích thước $m$ bất kỳ.
- [ ] B. Kích thước bảng $m$ là một **số nguyên tố** và bảng còn trống hơn một nửa (**hệ số tải $\alpha < 0.5$**, tức $n < m / 2$).
- [ ] C. Kích thước bảng $m$ là hợp số chia hết cho $4$ và $\alpha = 0.9$.
- [ ] D. Dò bậc hai không bao giờ tìm được ô trống nếu xảy ra từ $2$ lần va chạm trở lên.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- **Định lý Dò bậc hai:** Nếu $m$ là số nguyên tố lẻ, thì $\lceil m/2 \rceil$ bước dò đầu tiên $i \in \{0, 1, \dots, \lfloor m/2 \rfloor\}$ luôn thăm tới $\lceil m/2 \rceil$ **ngăn đôi một phân biệt**.
- *Chứng minh phản chứng ngắn gọn:* Giả sử có $0 \le i < j \le \lfloor m/2 \rfloor$ sao cho $(h_1(k) + i^2) \equiv (h_1(k) + j^2) \pmod m \iff (j - i)(j + i) \equiv 0 \pmod m$. Vì $m$ nguyên tố nên $m \mid (j - i)$ hoặc $m \mid (j + i)$, điều này vô lý do $0 < j - i \le j + i < m$.
- Hệ quả: Khi bảng có ít hơn $m / 2$ phần tử ($\alpha < 0.5$), theo Nguyên lý Chuồng bồ câu, trong số $\lceil m/2 \rceil$ ngăn phân biệt mà dãy dò ghé thăm bắt buộc phải tồn tại ít nhất $1$ ngăn còn trống! Ngược lại, nếu $m$ là hợp số hoặc $\alpha \ge 0.5$, Dò bậc hai có thể rơi vào chu trình lặp vô tận không chạm được ô trống dù bảng chưa đầy.

</details>

---

### Quiz 11. Độ phức tạp Khấu hao (Amortized Complexity) của Cơ chế Băm lại Động (Dynamic Rehashing)
Khi số lượng phần tử chèn vào bảng băm vượt ngưỡng hệ số tải tối đa ($\alpha > \alpha_{\max}$), bảng băm tự động cấp phát mảng mới kích thước xấp xỉ $2m$ và băm lại toàn bộ $n$ phần tử hiện có. Phát biểu nào sau đây là **chính xác** về độ phức tạp thời gian của thao tác chèn `put(k, v)`?

- [ ] A. Mọi thao tác `put` đơn lẻ đều chạy trong $O(1)$ trường hợp xấu nhất (*worst-case*), kể cả thao tác kích hoạt băm lại.
- [ ] B. Thao tác `put` kích hoạt sự kiện băm lại tốn thời gian **$O(n)$ trong trường hợp xấu nhất**, nhưng do sự kiện này chỉ xảy ra sau ít nhất $\Omega(n)$ phép chèn thông thường kể từ lần nhân đôi trước, chi phí trung bình **khấu hao (*amortized*) trên mỗi phép chèn vẫn là $O(1)$** (kỳ vọng).
- [ ] C. Băm lại có thể thực hiện trong $O(1)$ bằng cách sao chép nguyên khối bộ nhớ (`memcpy`) mảng cũ sang nửa đầu của mảng mới kích thước $2m$.
- [ ] D. Cơ chế nhân đôi kích thước làm độ phức tạp khấu hao của `put` bị suy thoái thành $O(\log n)$.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- **Không thể dùng `memcpy`:** Vì chỉ số ngăn phụ thuộc vào kích thước bảng mới ($h_1(k) \bmod m' \neq h_1(k) \bmod m$), một khóa nằm ở ngăn $3$ của bảng kích thước $11$ có thể chuyển sang ngăn $14$ trong bảng kích thước $23$. Bắt buộc phải duyệt qua từng phần tử sống và định vị lại vào mảng mới, tốn $\Theta(n)$ tại thời điểm mở rộng.
- **Chi phí khấu hao $O(1)$:** Để chạm ngưỡng băm lại ở kích thước $n$, đã có ít nhất $n/2$ phép chèn giá rẻ $O(1)$ diễn ra trước đó. San đều chi phí $\Theta(n)$ của lần băm lại cho $n/2$ phép chèn vừa qua chỉ cộng thêm một hằng số $O(1)$ vào mỗi thao tác $\implies O(1)$ amortized expected time.

</details>

---

### Quiz 12. Kiến trúc Compact `dict` và Bảo toàn Thứ tự Chèn trong CPython Hiện đại
Từ Python 3.6 (tối ưu CPython) và chính thức trở thành đặc tả ngôn ngữ từ **Python 3.7+**, kiểu từ điển `dict` đảm bảo tính chất nào về thứ tự duyệt các phần tử và kiến trúc bộ nhớ nội bộ?

- [ ] A. `dict` tự động sắp xếp các khóa theo thứ tự tăng dần giống Cây Đỏ-Đen (`std::map` trong C++).
- [ ] B. `dict` tách cấu trúc lưu trữ thành **hai mảng**: mảng chỉ mục thưa `dk_indices` (chỉ tốn 1, 2, 4 hoặc 8 byte mỗi ô) và mảng bản ghi đặc `dk_entries` nối tiếp nhau theo đúng trình tự thời gian thêm mới — nhờ đó vừa **bảo toàn tất định thứ tự chèn (*insertion order*)**, vừa tiết kiệm 30%–40% RAM và tăng tốc độ duyệt nhờ tính cục bộ bộ nhớ đệm CPU (*cache locality*).
- [ ] C. `dict` trong CPython được cài đặt bằng danh sách liên kết đơn nối kết riêng biệt (*Separate Chaining*).
- [ ] D. Khi ghi đè giá trị của một khóa đã tồn tại (`d[existing_key] = new_val`), khóa đó sẽ bị đẩy xuống vị trí cuối cùng của thứ tự duyệt.

<details>
<summary><strong>Đáp án & Giải thích chi tiết</strong></summary>

**Đáp án đúng: B**

**Giải thích:**
- Trước Python 3.6, CPython `dict` dùng một mảng thưa duy nhất gồm các cấu trúc `PyDictKeyEntry` 24-byte (trên máy 64-bit), bỏ trống tối thiểu $1/3$ số ô và làm thứ tự duyệt bị xáo trộn theo mã băm.
- Kiến trúc **Compact `dict`** (Raymond Hettinger đề xuất, triển khai từ Python 3.6):
  1. `dk_indices`: Bảng băm địa chỉ mở siêu nhỏ chỉ lưu chỉ số số nguyên (1 byte khi $m \le 128$) trỏ sang `dk_entries`.
  2. `dk_entries`: Mảng đặc chỉ đẩy các bộ `(me_hash, me_key, me_value)` nối đuôi nhau theo đúng thứ tự chèn.
- Lưu ý tinh tế: Ghi đè giá trị lên khóa đã có sẵn (`d[k] = v2`) giữ nguyên vị trí ban đầu của `k` trong `dk_entries` (chỉ khi `del d[k]` rồi chèn lại thì `k` mới xếp vào cuối).

</details>

---

---

# Phần 2: Bài tập Tự luận, Mô phỏng Vết & Phân tích Kiến trúc (Theoretical & Analytical Problems)

## Bài T1. Mô phỏng Chi tiết 4 Chiến lược Xử lý Xung đột và Thống kê Số Bước Dò

### Đề bài
Cho một bảng băm ban đầu hoàn toàn rỗng có kích thước nguyên tố $m = 11$ và hàm băm cơ sở $h_1(k) = k \bmod 11$. Ta chèn tuần tự dãy gồm $n = 8$ khóa sau vào bảng:
$$K = [22,\; 1,\; 13,\; 11,\; 24,\; 33,\; 18,\; 42]$$

Hãy mô phỏng từng bước chèn, vẽ trạng thái bảng cuối cùng và tính **tổng số bước dò (*total probes*)** (quy ước mỗi lần kiểm tra một ngăn mảng trong Địa chỉ mở, hoặc 1 lần truy cập đầu ngăn + số nút phải duyệt qua để kiểm tra trùng khóa trong Nối kết riêng biệt, được tính là 1 bước dò) đối với cả 4 phương pháp:
1. **Nối kết riêng biệt (*Separate Chaining*)** — nối khóa mới vào cuối danh sách liên kết của ngăn sau khi quét kiểm tra khóa chưa tồn tại.
2. **Dò tuyến tính (*Linear Probing*):** $h(k, i) = (h_1(k) + i) \bmod 11$.
3. **Dò bậc hai (*Quadratic Probing*):** $h(k, i) = (h_1(k) + i^2) \bmod 11$.
4. **Băm kép (*Double Hashing*):** $h(k, i) = (h_1(k) + i \cdot h_2(k)) \bmod 11$ với hàm băm phụ $h_2(k) = 7 - (k \bmod 7)$.

Cuối cùng, hãy đối chiếu số bước dò va chạm của 4 phương pháp để rút ra nhận xét về hiện tượng gom cụm.

<details>
<summary><strong>Lời giải chi tiết</strong></summary>

### Bước chuẩn bị: Bảng giá trị hàm băm của 8 khóa

| Thứ tự | Khóa $k$ | $h_1(k) = k \bmod 11$ | $k \bmod 7$ | $h_2(k) = 7 - (k \bmod 7)$ |
|:---:|:---:|:---:|:---:|:---:|
| 1 | `22` | `0` | `1` | `6` |
| 2 | `1` | `1` | `1` | `6` |
| 3 | `13` | `2` | `6` | `1` |
| 4 | `11` | `0` | `4` | `3` |
| 5 | `24` | `2` | `3` | `4` |
| 6 | `33` | `0` | `5` | `2` |
| 7 | `18` | `7` | `4` | `3` |
| 8 | `42` | `9` | `0` | `7` |

---

### 1. Nối kết riêng biệt (Separate Chaining)
Mỗi thao tác `put(k)` truy cập ngăn `buckets[h1(k)]` (1 bước truy cập ngăn) và duyệt qua toàn bộ các nút đang có sẵn trong chuỗi liên kết của ngăn đó để kiểm tra khóa trùng trước khi nối nút mới:
- Chèn `22` ($h_1 = 0$): ngăn `0` rỗng $\to$ 1 truy cập ngăn + 0 so sánh nút = **1 bước**. `B[0]: [22]`.
- Chèn `1` ($h_1 = 1$): ngăn `1` rỗng $\to$ **1 bước**. `B[1]: [1]`.
- Chèn `13` ($h_1 = 2$): ngăn `2` rỗng $\to$ **1 bước**. `B[2]: [13]`.
- Chèn `11` ($h_1 = 0$): ngăn `0` đang có `[22]` $\to$ 1 truy cập ngăn + 1 so sánh nút (`22`) = **2 bước**. `B[0]: [22 -> 11]`.
- Chèn `24` ($h_1 = 2$): ngăn `2` đang có `[13]` $\to$ 1 truy cập ngăn + 1 so sánh nút (`13`) = **2 bước**. `B[2]: [13 -> 24]`.
- Chèn `33` ($h_1 = 0$): ngăn `0` đang có `[22, 11]` $\to$ 1 truy cập ngăn + 2 so sánh nút (`22, 11`) = **3 bước**. `B[0]: [22 -> 11 -> 33]`.
- Chèn `18` ($h_1 = 7$): ngăn `7` rỗng $\to$ **1 bước**. `B[7]: [18]`.
- Chèn `42` ($h_1 = 9$): ngăn `9` rỗng $\to$ **1 bước**. `B[9]: [42]`.

**Trạng thái cuối cùng (Separate Chaining):**
```text
Ngăn 0: [22] -> [11] -> [33] -> None
Ngăn 1: [1]  -> None
Ngăn 2: [13] -> [24] -> None
Ngăn 7: [18] -> None
Ngăn 9: [42] -> None
(Các ngăn 3, 4, 5, 6, 8, 10: None)
```
- **Tổng số bước kiểm tra:** $1 + 1 + 1 + 2 + 2 + 3 + 1 + 1 = \mathbf{12}$ bước (trong đó có **4 lần so sánh va chạm** trên danh sách liên kết).

---

### 2. Dò tuyến tính (Linear Probing): $h(k, i) = (h_1(k) + i) \bmod 11$

| Khóa $k$ | $h_1(k)$ | Dãy chỉ số dò thực tế | Ô đích | Số bước dò (Probes) | Số va chạm ($i$) |
|:---:|:---:|:---|:---:|:---:|:---:|
| `22` | `0` | `0` (trống) | `0` | 1 | 0 |
| `1` | `1` | `1` (trống) | `1` | 1 | 0 |
| `13` | `2` | `2` (trống) | `2` | 1 | 0 |
| `11` | `0` | `0` (bận: 22) $\to$ `1` (bận: 1) $\to$ `2` (bận: 13) $\to$ `3` (trống) | `3` | 4 | 3 |
| `24` | `2` | `2` (bận: 13) $\to$ `3` (bận: 11) $\to$ `4` (trống) | `4` | 3 | 2 |
| `33` | `0` | `0` $\to$ `1` $\to$ `2` $\to$ `3` $\to$ `4` (đều bận) $\to$ `5` (trống) | `5` | 6 | 5 |
| `18` | `7` | `7` (trống) | `7` | 1 | 0 |
| `42` | `9` | `9` (trống) | `9` | 1 | 0 |

**Trạng thái mảng cuối cùng (Linear Probing):**
```text
Chỉ số: |  0 |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 | 10 |
Giá trị:| 22 |  1 | 13 | 11 | 24 | 33 | -- | 18 | -- | 42 | -- |
```
- **Tổng số bước dò:** $1 + 1 + 1 + 4 + 3 + 6 + 1 + 1 = \mathbf{18}$ bước (gồm **10 bước va chạm**).

---

### 3. Dò bậc hai (Quadratic Probing): $h(k, i) = (h_1(k) + i^2) \bmod 11$

| Khóa $k$ | $h_1(k)$ | Dãy chỉ số dò thực tế ($+0, +1, +4, +9, \dots$) | Ô đích | Số bước dò (Probes) | Số va chạm ($i$) |
|:---:|:---:|:---|:---:|:---:|:---:|
| `22` | `0` | `0` (trống) | `0` | 1 | 0 |
| `1` | `1` | `1` (trống) | `1` | 1 | 0 |
| `13` | `2` | `2` (trống) | `2` | 1 | 0 |
| `11` | `0` | `0` (bận: 22) $\to$ `(0+1)=1` (bận: 1) $\to$ `(0+4)=4` (trống) | `4` | 3 | 2 |
| `24` | `2` | `2` (bận: 13) $\to$ `(2+1)=3` (trống) | `3` | 2 | 1 |
| `33` | `0` | `0` (bận: 22) $\to$ `1` (bận: 1) $\to$ `4` (bận: 11) $\to$ `(0+9)=9` (trống) | `9` | 4 | 3 |
| `18` | `7` | `7` (trống) | `7` | 1 | 0 |
| `42` | `9` | `9` (bận: 33) $\to$ `(9+1)=10` (trống) | `10` | 2 | 1 |

**Trạng thái mảng cuối cùng (Quadratic Probing):**
```text
Chỉ số: |  0 |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 | 10 |
Giá trị:| 22 |  1 | 13 | 24 | 11 | -- | -- | 18 | -- | 33 | 42 |
```
- **Tổng số bước dò:** $1 + 1 + 1 + 3 + 2 + 4 + 1 + 2 = \mathbf{15}$ bước (gồm **7 bước va chạm**).

---

### 4. Băm kép (Double Hashing): $h(k, i) = (h_1(k) + i \cdot h_2(k)) \bmod 11$

| Khóa $k$ | $h_1(k)$ | $h_2(k)$ | Dãy chỉ số dò thực tế | Ô đích | Số bước dò (Probes) | Số va chạm ($i$) |
|:---:|:---:|:---:|:---|:---:|:---:|:---:|
| `22` | `0` | `6` | `0` (trống) | `0` | 1 | 0 |
| `1` | `1` | `6` | `1` (trống) | `1` | 1 | 0 |
| `13` | `2` | `1` | `2` (trống) | `2` | 1 | 0 |
| `11` | `0` | `3` | `0` (bận: 22) $\to$ `(0+3)=3` (trống) | `3` | 2 | 1 |
| `24` | `2` | `4` | `2` (bận: 13) $\to$ `(2+4)=6` (trống) | `6` | 2 | 1 |
| `33` | `0` | `2` | `0` (bận: 22) $\to$ `(0+2)=2` (bận: 13) $\to$ `(0+4)=4` (trống) | `4` | 3 | 2 |
| `18` | `7` | `3` | `7` (trống) | `7` | 1 | 0 |
| `42` | `9` | `7` | `9` (trống) | `9` | 1 | 0 |

**Trạng thái mảng cuối cùng (Double Hashing):**
```text
Chỉ số: |  0 |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 | 10 |
Giá trị:| 22 |  1 | 13 | 11 | 33 | -- | 24 | 18 | -- | 42 | -- |
```
- **Tổng số bước dò:** $1 + 1 + 1 + 2 + 2 + 3 + 1 + 1 = \mathbf{12}$ bước (chỉ gồm **4 bước va chạm**!).

---

### 5. Tổng kết & Nhận xét Kiến trúc
- **Dò tuyến tính (18 bước / 10 va chạm):** Minh họa rõ rệt **Gom cụm sơ cấp** — các khóa `22, 1, 13` ban đầu ở ngăn `0, 1, 2` hoàn toàn không cùng mã băm gốc nhưng dính thành một cụm; khi `11`, `24`, `33` đến, khối đặc phình to liên tục thành `0..5` (6 ô liền nhau), đẩy khóa `33` phải dò tới 6 bước.
- **Dò bậc hai (15 bước / 7 va chạm):** Xóa bỏ gom cụm sơ cấp nhờ bước nhảy $+1, +4, +9$, nhưng ba khóa cùng $h_1 = 0$ (`22, 11, 33`) vẫn đi chung một đường ray `0 -> 1 -> 4 -> 9` (**Gom cụm thứ cấp**).
- **Băm kép (12 bước / 4 va chạm):** Dù `22, 11, 33` đều xuất phát tại ngăn `0`, các bước nhảy riêng biệt $h_2(22) = 6, h_2(11) = 3, h_2(33) = 2$ lập tức tách chúng đi theo ba quỹ đạo độc lập, giảm số va chạm trong Địa chỉ mở xuống mức tối thiểu ngang bằng với Nối kết riêng biệt!

</details>

---

## Bài T2. Phân tích Cơ chế Xóa Lười bằng Lính canh `_TOMBSTONE` trong Dò Tuyến tính

### Đề bài
Xét bảng băm Dò tuyến tính kích thước $m = 11$ ($h_1(k) = k \bmod 11$) sau khi đã chèn 6 cặp khóa–giá trị `(22, "A")`, `(1, "B")`, `(13, "C")`, `(11, "D")`, `(24, "E")`, `(33, "F")`, tạo thành trạng thái mảng khóa:
```text
Chỉ số: |  0 |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 | 10 |
Khóa:   | 22 |  1 | 13 | 11 | 24 | 33 |None|None|None|None|None|
```

1. **Chứng minh sự cố của phép xóa ngây thơ (`None`):** Nếu thực hiện `remove(11)` bằng cách gán thẳng `table[3] = None`, hãy truy vết chuyện gì xảy ra khi gọi tiếp: (a) `get(33)` và (b) `put(33, "F_MOI")`. Hai tiên đề cốt lõi nào của Map ADT đã bị phá vỡ?
2. **Mô phỏng cơ chế `_TOMBSTONE` chuẩn xác:** Bắt đầu lại từ bảng 6 phần tử trên, thực hiện tuần tự 4 thao tác:
   - Thao tác 1: `remove(11)`
   - Thao tác 2: `remove(24)`
   - Thao tác 3: `put(33, "F_CAP_NHAT")`
   - Thao tác 4: `put(44, "G_MOI")` *(chú ý $44 \bmod 11 = 0$)*  
   Hãy giải thích vì sao ở Thao tác 3, thuật toán **không được phép** chèn đè ngay tại ô `_TOMBSTONE` đầu tiên (ô `3`), trong khi ở Thao tác 4 thuật toán lại **tái chế thành công** ô `3`! Viết trạng thái mảng cuối cùng và đếm số bước dò của Thao tác 3 và Thao tác 4.

<details>
<summary><strong>Lời giải chi tiết</strong></summary>

### 1. Chứng minh hai lỗi chí mạng khi xóa ngây thơ bằng `None`
Nếu `remove(11)` gán `table[3] = None`, mảng trở thành `[22, 1, 13, None, 24, 33, None, ...]`.
- **(a) Lỗi Âm tính giả (*False Negative Lookup*) khi gọi `get(33)`:**
  - $h_1(33) = 33 \bmod 11 = 0$.
  - Thuật toán dò ô `0` (`22 != 33`) $\to$ ô `1` (`1 != 33`) $\to$ ô `2` (`13 != 33`) $\to$ ô `3` gặp `None`.
  - Theo quy tắc Địa chỉ mở, gặp `None` đồng nghĩa kết thúc chuỗi dò nên `get(33)` trả về `KeyError` / không tìm thấy, mặc dù cặp `(33, "F")` vẫn nằm nguyên ở ô `5`! **Vi phạm tiên đề bảo toàn dữ liệu hiện hữu.**
- **(b) Lỗi Nhân bản khóa trùng (*Duplicate Key Corruption*) khi gọi `put(33, "F_MOI")`:**
  - Dò từ ô `0` đến ô `3` gặp `None` và dừng lại chèn mới `(33, "F_MOI")` vào ô `3`!
  - Lúc này bảng chứa **hai bản ghi cùng mang khóa `33`** tại ô `3` (giá trị `"F_MOI"`) và ô `5` (giá trị `"F"`). Nếu sau đó gọi `remove(33)`, ô `3` bị xóa thì giá trị cũ `"F"` ở ô `5` bỗng dưng "sống dậy"! **Vi phạm tiên đề tính duy nhất của khóa (*Key Uniqueness Invariant*) trong Map ADT.**

---

### 2. Mô phỏng Chuẩn xác với Lính canh `_TOMBSTONE` (Ký hiệu `TOMB`)

- **Sau Thao tác 1 (`remove(11)`) và Thao tác 2 (`remove(24)`):**
  - `11` tại ô `3` và `24` tại ô `4` được thay bằng lính canh `TOMB`:
  ```text
  Chỉ số: |  0 |  1 |  2 |  3   |  4   |  5 |  6   | ...
  Khóa:   | 22 |  1 | 13 | TOMB | TOMB | 33 | None | ...
  ```

- **Thao tác 3: `put(33, "F_CAP_NHAT")` ($h_1(33) = 0$)**
  - Khởi tạo biến nhớ `first_tombstone = -1`.
  - Bước dò 1 (ô `0`): gặp `22 != 33` $\to$ đi tiếp.
  - Bước dò 2 (ô `1`): gặp `1 != 33` $\to$ đi tiếp.
  - Bước dò 3 (ô `2`): gặp `13 != 33` $\to$ đi tiếp.
  - Bước dò 4 (ô `3`): gặp `TOMB`. Vì `first_tombstone == -1`, ghi nhớ `first_tombstone = 3`, **nhưng KHÔNG dừng lại mà bắt buộc dò tiếp** để kiểm tra xem khóa `33` đã tồn tại phía sau hay chưa!
  - Bước dò 5 (ô `4`): gặp `TOMB` (đã có `first_tombstone = 3` nên giữ nguyên `3`, đi tiếp).
  - Bước dò 6 (ô `5`): gặp đúng khóa `33`! Lập tức **ghi đè giá trị tại ô `5`** thành `"F_CAP_NHAT"` và kết thúc (bỏ qua `first_tombstone`).
  - $\implies$ Tốn **6 bước dò**, bảo toàn tuyệt đối tính duy nhất của khóa `33` tại ô `5`.

- **Thao tác 4: `put(44, "G_MOI")` ($h_1(44) = 44 \bmod 11 = 0$)**
  - Khởi tạo `first_tombstone = -1`.
  - Dò qua ô `0` (`22`), ô `1` (`1`), ô `2` (`13`).
  - Bước dò 4 (ô `3`): gặp `TOMB` $\to$ ghi nhớ `first_tombstone = 3`, dò tiếp.
  - Bước dò 5 (ô `4`): gặp `TOMB` $\to$ dò tiếp.
  - Bước dò 6 (ô `5`): gặp `33 != 44` $\to$ dò tiếp.
  - Bước dò 7 (ô `6`): gặp **`None`** (ô trinh nguyên chưa từng dùng). Điều này chứng minh $100\%$ rằng khóa `44` chưa hề tồn tại ở bất kỳ đâu trong bảng!
  - Thay vì chèn vào ô `6` làm kéo dài cụm, thuật toán **quay lại tái chế ô `first_tombstone = 3`**, đặt `(44, "G_MOI")` vào ô `3` và giảm bộ đếm bia mộ đi $1$!
  - $\implies$ Tốn **7 bước dò**.

- **Trạng thái mảng cuối cùng sau cả 4 thao tác:**
  ```text
  Chỉ số: |  0 |  1 |  2 |  3 |  4   |  5 |  6   |  7   |  8   |  9   | 10   |
  Khóa:   | 22 |  1 | 13 | 44 | TOMB | 33 | None | None | None | None | None |
  Giá trị:|"A" |"B" |"C" |"G_MOI"|None|"F_CAP_NHAT"|None| None | None | None | None |
  ```

</details>

---

## Bài T3. Thiết kế Lớp Khả băm Tùy chỉnh trong Python và Sự cố Hỏng Dữ liệu Âm thầm khi Đột biến Khóa

### Đề bài
1. Trong Python 3, chuyện gì xảy ra nếu một lớp định nghĩa phương thức so sánh bằng `__eq__` nhưng **không** định nghĩa phương thức `__hash__`? Vì sao Python lại áp đặt hành vi mặc định đó?
2. Xét đoạn mã dưới đây của một hệ thống quản lý tài khoản ngân hàng:
   ```python
   class BrokenAccountKey:
       def __init__(self, account_id: int) -> None:
           self.account_id = account_id

       def __eq__(self, other: object) -> bool:
           return isinstance(other, BrokenAccountKey) and self.account_id == other.account_id

       def __hash__(self) -> int:
           return hash(self.account_id)

   key = BrokenAccountKey(1001)
   vip_registry = {key: "Diamond Tier"}
   key.account_id = 1002
   ```
   Hãy giải thích chính xác kết quả trả về của 3 biểu thức sau ngay sau dòng `key.account_id = 1002` (với bảng `dict` mới tạo có sức chứa mặc định $m = 8$ ngăn):
   - Biểu thức (i): `key in vip_registry`
   - Biểu thức (ii): `BrokenAccountKey(1001) in vip_registry`
   - Biểu thức (iii): `key in list(vip_registry.keys())`
3. Hãy viết lại lớp khóa định danh `AccountKey` hoàn chỉnh, an toàn tuyệt đối theo chuẩn thiết kế Python chuyên nghiệp (đảm bảo tính bất biến các thuộc tính tham gia vào `__hash__`, chuẩn hóa dữ liệu ngay khi khởi tạo và tiết kiệm bộ nhớ với `__slots__`).

<details>
<summary><strong>Lời giải chi tiết</strong></summary>

### 1. Hành vi của Python 3 khi chỉ định nghĩa `__eq__` mà bỏ qua `__hash__`
- Khi một lớp tự định nghĩa `__eq__` nhưng không khai báo `__hash__`, trình thông dịch Python 3 tự động gán **`__hash__ = None`**, biến mọi thực thể của lớp đó thành **không khả băm (*unhashable*)** (ném `TypeError: unhashable type` nếu đưa vào `dict` hoặc `set`).
- **Lý do an toàn:** Phương thức `__hash__` mặc định kế thừa từ lớp gốc `object` tính mã băm dựa trên **địa chỉ ô nhớ (identity `id(self)`)**. Nếu Python giữ lại `__hash__` theo địa chỉ ô nhớ trong khi lớp con đã đổi `__eq__` sang so sánh theo giá trị nội dung, hai đối tượng độc lập `a` và `b` có cùng nội dung sẽ thỏa `a == b` nhưng lại có `hash(a) != hash(b)` — **vi phạm trực tiếp hợp đồng khả băm!**

---

### 2. Giải thích hiện tượng "Bóng ma dữ liệu" sau khi sửa `key.account_id = 1002`
Trong CPython, một `dict` mới khởi tạo có bảng chỉ mục `dk_indices` kích thước $m = 8$ (mặt nạ bit `mask = 7`, chỉ số ngăn ban đầu là `hash(k) & 7`):
- Khi chèn `key` với `account_id = 1001`: `hash(1001) = 1001`, ngăn lưu trữ là `1001 & 7 = 1`. Bản ghi trong `dk_entries[0]` lưu cứng `(me_hash = 1001, me_key = <tham chiếu tới key>, me_value = "Diamond Tier")` và `dk_indices[1] = 0`.
- Sau khi sửa trực tiếp `key.account_id = 1002` trên đối tượng đang nằm trong bảng:
  - **(i) `key in vip_registry` $\to$ trả về `False`!**  
    Vì `hash(key)` lúc này được tính lại thành `1002`, Python tra cứu tại ngăn `1002 & 7 = 2`. Ngăn số `2` trong `dk_indices` đang trống (`DKIX_EMPTY`), nên `dict` kết luận ngay lập tức là không có `key`!
  - **(ii) `BrokenAccountKey(1001) in vip_registry` $\to$ cũng trả về `False`!**  
    Khóa mới có mã băm `1001` nên tìm đúng vào ngăn `1`, tìm thấy bản ghi `dk_entries[0]` có `me_hash == 1001`. Tiếp theo Python gọi phép kiểm tra bằng nhau `me_key == BrokenAccountKey(1001)`. Nhưng đối tượng `me_key` chính là biến `key` vốn đã bị đổi `account_id` thành `1002` (`1002 != 1001`) $\implies$ so sánh thất bại và trả về `False`!
  - **(iii) `key in list(vip_registry.keys())` $\to$ trả về `True`!**  
    Vì phép duyệt tuần tự `keys()` quét thẳng mảng `dk_entries` không dùng hàm băm, phần tử đầu tiên chính là tham chiếu `key` (`key is key` $\implies$ `True`).  
  $\implies$ Bản ghi đã rơi vào trạng thái **hỏng cấu trúc âm thầm (*zombie entry*)**: chiếm bộ nhớ trong `dict` nhưng không thể truy xuất hay xóa bằng cả khóa cũ lẫn khóa mới thông qua giao thức băm!

---

### 3. Thiết kế Lớp Khóa Bất biến Chuẩn mực (`AccountKey`)

```python
class AccountKey:
    """Khóa định danh tài khoản bất biến, tuân thủ nghiêm ngặt hợp đồng __hash__ & __eq__."""
    __slots__ = ("_branch_code", "_account_id")

    def __init__(self, branch_code: str, account_id: int) -> None:
        # Chuẩn hóa dữ liệu ngay tại thời điểm khởi tạo
        object.__setattr__(self, "_branch_code", branch_code.strip().upper())
        object.__setattr__(self, "_account_id", int(account_id))

    @property
    def branch_code(self) -> str:
        return self._branch_code

    @property
    def account_id(self) -> int:
        return self._account_id

    def __setattr__(self, name: str, value: object) -> None:
        raise AttributeError("AccountKey là đối tượng khóa bất biến (immutable)!")

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, AccountKey):
            return NotImplemented
        return (
            self._branch_code == other._branch_code
            and self._account_id == other._account_id
        )

    def __hash__(self) -> int:
        # Kết hợp đúng và chỉ đúng các trường dùng trong __eq__
        return hash((self._branch_code, self._account_id))

    def __repr__(self) -> str:
        return f"AccountKey({self._branch_code!r}, {self._account_id})"
```
*(Ghi chú thực tế: Trong Python hiện đại, ta cũng có thể dùng `@dataclass(frozen=True, slots=True)` để trình biên dịch tự động sinh `__eq__`, `__hash__` và khóa quyền ghi thuộc tính).*

</details>

---

## Bài T4. Chứng minh Độ phức tạp Khấu hao $O(1)$ của Cơ chế Nhân đôi Kích thước và Băm lại Động

### Đề bài
Xét một bảng băm khởi tạo với sức chứa ban đầu $m_0 = 1$ (để đơn giản hóa đại số) và chính sách mở rộng hình học: mỗi khi số phần tử $n$ chuẩn bị vượt quá ngưỡng $\alpha_{\max}$ (giả sử nhân đôi kích thước $m \leftarrow 2m$ ngay khi $n > m$, tức tại các thời điểm bảng đã đầy $1, 2, 4, 8, \dots, 2^k$ phần tử), hệ thống cấp phát mảng mới kích thước $2m$ và băm lại toàn bộ các phần tử hiện có.

Giả sử dưới Giả thiết Băm Đồng nhất Đơn giản (SUHA), mỗi phép ghi trực tiếp một phần tử vào mảng có hệ số tải bị chặn trên $\alpha \le 1$ tốn chi phí kỳ vọng chuẩn hóa là $1$ đơn vị thời gian.
1. Sử dụng **Phương pháp Tổng hợp (*Aggregate Method*)**, hãy tính tổng chi phí kỳ vọng $T(N)$ để thực hiện một chuỗi $N$ phép chèn liên tiếp vào bảng rỗng và suy ra chi phí khấu hao trên mỗi phép chèn.
2. Sử dụng **Phương pháp Kế toán (*Accounting / Banker's Method*)**, hãy chỉ ra mức "phí tín dụng" (*amortized charge*) cố định cần thu cho mỗi phép chèn để quỹ tích lũy luôn đủ chi trả cho mọi đợt băm lại trong tương lai mà không bao giờ bị âm.
3. Nếu thay chính sách **nhân đôi kích thước** ($m \leftarrow 2m$) bằng chính sách **cộng thêm hằng số** ($m \leftarrow m + C$ với hằng số cố định $C = 100$), độ phức tạp khấu hao của mỗi phép chèn sẽ suy thoái thành bao nhiêu? Chứng minh bằng tổng cấp số cộng.

<details>
<summary><strong>Lời giải chi tiết</strong></summary>

### 1. Chứng minh bằng Phương pháp Tổng hợp (Aggregate Method)
Xét chuỗi $N$ phép chèn phần tử phân biệt đánh số từ $i = 1$ đến $N$:
- **Chi phí chèn thường:** Mỗi phép chèn thứ $i$ luôn tốn $1$ đơn vị chi phí để ghi phần tử thứ $i$ vào bảng $\implies$ tổng chi phí chèn cơ sở của $N$ phần tử là $N$.
- **Chi phí băm lại (*Rehashing Cost*):** Sự kiện nhân đôi bảng và di chuyển dữ liệu chỉ kích hoạt khi phép chèn thứ $i$ gặp bảng vừa đầy ở kích thước lũy thừa của $2$, tức tại $i = 2^0 + 1, 2^1 + 1, 2^2 + 1, \dots, 2^k + 1$ với $k = \lfloor \log_2(N - 1) \rfloor$ (khi $N \ge 2$). Tại lần mở rộng thứ $j$ ($0 \le j \le k$), có đúng $2^j$ phần tử cũ phải tính lại chỉ số và chèn sang bảng mới kích thước $2^{j+1}$, tốn $2^j$ đơn vị chi phí.
- Tổng chi phí của toàn bộ $N$ phép chèn được chặn trên bởi tổng cấp số nhân:
  $$T(N) = N + \sum_{j=0}^{\lfloor \log_2(N-1) \rfloor} 2^j = N + \left(2^{\lfloor \log_2(N-1) \rfloor + 1} - 1\right) < N + 2N = 3N$$
- Chia tổng chi phí cho số thao tác $N$:
  $$T_{\text{amortized}} = \frac{T(N)}{N} < \frac{3N}{N} = 3 = O(1)$$

---

### 2. Chứng minh bằng Phương pháp Kế toán (Accounting / Banker's Method)
Ta quy định thu đồng giá mỗi thao tác `put` một khoản chi phí khấu hao cố định là **$\hat{c} = 3$ đồng xu (*tokens*)**:
- **1 đồng** dùng ngay lập tức để chi trả cho việc chèn phần tử mới hiện tại vào bảng.
- **2 đồng** gửi tiết kiệm trực tiếp trên chính phần tử vừa mới được chèn vào nửa sau của bảng.

**Kiểm chứng số dư không âm tại thời điểm băm lại:**
- Ngay sau khi một đợt băm lại hoàn tất lên kích thước $m$, bảng đang chứa đúng $m / 2$ phần tử cũ (có $0$ đồng tiết kiệm vì vừa tiêu hết cho đợt băm lại đó) và còn trống $m / 2$ chỗ.
- Trước khi đợt băm lại kế tiếp xảy ra (khi bảng chạm $m$ phần tử để nhân đôi lên $2m$), bắt buộc phải có đúng **$m / 2$ phần tử mới** được chèn thêm vào.
- Mỗi phần tử mới này mang theo $2$ đồng tiết kiệm $\implies$ tổng quỹ tín dụng tích lũy được trong ngân hàng là:
  $$\text{Quỹ tiết kiệm} = \frac{m}{2} \times 2 = m \text{ đồng}$$
- Khoản quỹ $m$ đồng này **vừa khít đủ $100\%$** để trả chi phí băm lại cho toàn bộ $m$ phần tử (cả $m/2$ phần tử cũ lẫn $m/2$ phần tử mới) sang mảng mới kích thước $2m$! Quỹ tín dụng không bao giờ âm $\implies$ chi phí khấu hao là $\hat{c} = 3 = O(1)$.

---

### 3. Sự sụp đổ Hiệu năng nếu Mở rộng Tuyến tính ($m \leftarrow m + C$)
Nếu mỗi lần đầy chỉ tăng kích thước thêm hằng số $C$ ($m = C, 2C, 3C, \dots, kC$ với $k = \lfloor (N-1)/C \rfloor$), các đợt băm lại xảy ra dày đặc với chi phí tạo thành một **cấp số cộng**:
$$T_{\text{linear}}(N) = N + \sum_{j=1}^{k} (j \cdot C) = N + C \cdot \frac{k(k + 1)}{2} = \Theta\left(N + \frac{N^2}{C}\right) = \Theta(N^2)$$
Chia cho $N$ thao tác, chi phí khấu hao mỗi phép chèn bị suy thoái nghiêm trọng từ $O(1)$ thành:
$$T_{\text{amortized}} = \frac{\Theta(N^2)}{N} = \Theta(N)$$
Đó là lý do mọi cài đặt bảng băm công nghiệp (CPython `dict`, Java `HashMap`, Rust `HashMap`) đều bắt buộc mở rộng kích thước theo **cấp số nhân (geometric growth)**.

</details>

---

## Bài T5. So sánh Kiến trúc Bảng Băm (Hash Table) vs. Cây BST Tự cân bằng (AVL / Red-Black Tree)

### Đề bài
Trong thiết kế hệ thống phần mềm quy mô lớn, cả **Bảng băm (*Hash Table*)** và **Cây Tìm kiếm Nhị phân Tự cân bằng (*Balanced BST*: AVL Tree / Red-Black Tree)** đều là hai trụ cột cài đặt Kiểu dữ liệu trừu tượng Ánh xạ (*Map / Dictionary ADT*).

1. Lập bảng so sánh toàn diện hai cấu trúc trên theo 6 tiêu chí kỹ thuật: (i) Độ phức tạp trung bình của `get`/`put`/`remove`, (ii) Độ phức tạp trường hợp xấu nhất (*worst-case*), (iii) Yêu cầu toán học đối với kiểu dữ liệu khóa $k$, (iv) Duyệt có thứ tự & Tìm `min`/`max`, (v) Truy vấn theo khoảng giá trị `range_query(k1, k2)`, và (vi) Khả năng chống chịu tấn công *Hash-Flooding DoS* & độ trễ đuôi thời gian thực (*tail-latency SLA*).
2. **Bài toán Thiết kế Kiến trúc Lai (*Hybrid System Design*):** Bạn đang kiến trúc bộ máy quản lý sổ lệnh chứng khoán trong bộ nhớ (*In-Memory Limit Order Book*) cho phép xử lý $500{,}000$ sự kiện/giây với 3 nghiệp vụ cốt lõi:
   - **Nghiệp vụ A:** Hủy hoặc sửa khối lượng lệnh ngay lập tức khi nhận được mã định danh `order_id` (ví dụ `"ORD-9823412"`).
   - **Nghiệp vụ B:** Liên tục lấy mức giá Đặt mua cao nhất (*Best Bid* — `max`) và Đặt bán thấp nhất (*Best Ask* — `min`) để khớp lệnh.
   - **Nghiệp vụ C:** Xuất bảng độ sâu thị trường (*Market Depth*) gồm tất cả các mức giá nằm trong biên độ `[P_low, P_high]`.  
   Hãy đề xuất kiến trúc kết hợp Hash Table và Balanced BST (kèm cấu trúc hàng đợi tại mỗi mức giá) để tối ưu hóa đồng thời cả 3 nghiệp vụ và nêu rõ độ phức tạp thời gian của từng nghiệp vụ.

<details>
<summary><strong>Lời giải chi tiết</strong></summary>

### 1. Bảng Đối chiếu Kiến trúc: Hash Table vs. Balanced BST (AVL / Red-Black Tree)

| Tiêu chí Kỹ thuật | Bảng Băm (Hash Table) | Cây BST Tự cân bằng (AVL / Đỏ-Đen) |
|:---|:---|:---|
| **1. Thời gian kỳ vọng (`get`/`put`/`remove`)** | **$O(1)$** (khấu hao với `put`) — nhanh nhất cho tra cứu khớp chính xác. | **$O(\log n)$** — chậm hơn hằng số và phải duyệt $\Theta(\log n)$ mức con trỏ. |
| **2. Thời gian trường hợp xấu nhất (*Worst-case*)** | **$O(n)$** khi mọi khóa va chạm vào cùng một ngăn hoặc đúng vào nhịp băm lại toàn bảng (*rehash spike*). | **$O(\log n)$ tất định (*deterministic*)** cho mọi thao tác đơn lẻ, không bao giờ có nhịp khựng băm lại toàn cục. |
| **3. Yêu cầu đối với Khóa $k$** | Chỉ cần **Khả băm & So sánh bằng** (`__hash__` và `==`). Hỗ trợ tốt các khóa không có thứ tự tự nhiên (UUID, đối tượng phức hợp). | Bắt buộc tồn tại **Quan hệ thứ tự toàn phần** (`<`, `>`). |
| **4. Duyệt sắp xếp & Tìm `min`/`max`** | Không hỗ trợ tự nhiên: tìm `min`/`max` phải quét toàn bảng **$O(n + m)$**; xuất danh sách sắp xếp tốn **$O(n \log n)$**. | Hỗ trợ tự nhiên: duyệt trung thứ tự (*In-order Traversal*) xuất dãy tăng dần trong **$O(n)$**; tìm `min`/`max` chỉ tốn **$O(\log n)$** (hoặc $O(1)$ nếu lưu con trỏ cực trị). |
| **5. Truy vấn khoảng `[k1, k2]`** | Rất kém hiệu quả: buộc phải quét mù toàn bộ bảng tốn **$O(n + m)$** (trừ khi biết trước miền số nguyên hẹp rất nhỏ). | Tối ưu tuyệt đối: định vị `k1` rồi duyệt kế tiếp đúng $s$ phần tử thỏa mãn trong **$O(\log n + s)$**. |
| **6. Bảo mật Hash-DoS & Cam kết SLA thời gian thực** | Dễ bị tấn công *Hash-Flooding DoS* đẩy về $O(n^2)$ nếu dùng hàm băm cố định không có khóa bí mật (Python khắc phục bằng **SipHash-1-3** kết hợp hạt giống ngẫu nhiên mỗi tiến trình). | Miễn nhiễm hoàn toàn với tấn công xung đột băm; độ trễ đuôi P99.99 ổn định tuyệt đối ở ngưỡng $O(\log n)$. |

---

### 2. Thiết kế Kiến trúc Lai cho Sổ lệnh Chứng khoán (Hybrid Limit Order Book)

Không một cấu trúc đơn lẻ nào có thể tối ưu đồng thời cả 3 nghiệp vụ: nếu chỉ dùng Hash Table thì không thể tìm *Best Bid/Ask* hay quét khoảng giá nhanh; nếu chỉ dùng Cây Đỏ-Đen khóa theo `price` thì khi nhận yêu cầu hủy lệnh chỉ có `order_id` (không kèm giá hoặc có hàng nghìn lệnh cùng mức giá) sẽ phải tìm kiếm tốn $O(n)$.

**Kiến trúc chuẩn công nghiệp kết hợp 3 tầng liên kết chéo:**
1. **Hai Cây BST Tự cân bằng quản lý các Mức giá (`bid_tree` và `ask_tree`):**
   - Mỗi nút trên cây đại diện cho một mức giá `price`, bên trong nút chứa tổng khối lượng tích lũy tại mức giá đó và một **Danh sách liên kết đôi (*Doubly Linked List*)** xếp hàng các lệnh (`OrderNode`) theo đúng ưu tiên thời gian đến trước khớp trước (*Price-Time Priority / FIFO*).
   - Duy trì thêm con trỏ trực tiếp tới nút cực đại của `bid_tree` (*Best Bid*) và nút cực tiểu của `ask_tree` (*Best Ask*).
2. **Một Bảng Băm Tra cứu Lệnh theo Mã định danh (`order_map: HashMap[order_id -> OrderNode]`):**
   - Ánh xạ trực tiếp từ khóa `order_id` tới đúng địa chỉ bộ nhớ của đối tượng `OrderNode` đang nằm bên trong Doubly Linked List của một nút mức giá trên cây BST!

```text
order_map (Hash Table)                  ask_tree / bid_tree (Balanced BST theo price)
+--------------------+                  +-------------------+
| "ORD-982"  --------+-----+            | Price: 24,800 VND |
| "ORD-985"  --+     |     |            | FIFO Doubly LL:   |
+--------------+-----+     +----------> | [Head] <-> [Order 982] <-> [Order 985] <-> [Tail]
               +----------------------> |                     ^                  |
                                        +---------------------+------------------+
```

**Độ phức tạp đạt được cho 3 nghiệp vụ:**
- **Nghiệp vụ A — Hủy / sửa lệnh theo `order_id`:**
  1. Tra `node = order_map.get(order_id)` trong **$O(1)$ kỳ vọng**.
  2. Tháo `node` khỏi Doubly Linked List của mức giá tương ứng bằng con trỏ `prev`/`next` trong **$O(1)$**.
  3. Nếu danh sách lệnh tại mức giá đó cạn rỗng hoàn toàn, xóa nút mức giá khỏi cây BST trong **$O(\log P)$** (với $P$ là số mức giá khác nhau, thường $P \ll N$ tổng số lệnh!).
- **Nghiệp vụ B — Lấy *Best Bid / Best Ask* & Khớp lệnh đầu hàng đợi:** **$O(1)$** khi đọc con trỏ cực trị (và $O(\log P)$ chỉ khi một mức giá vừa được khớp cạn sạch phải chuyển sang mức giá tốt kế tiếp).
- **Nghiệp vụ C — Truy vấn độ sâu thị trường trong khoảng `[P_low, P_high]`:** Duyệt khoảng trên cây BST trong **$O(\log P + s)$** với $s$ là số mức giá nằm trong biên độ yêu cầu.

</details>

---

---

# Phần 3: Cài đặt Cấu trúc Dữ liệu & Thao tác Cốt lõi (Core ADT Operations)

Bộ bài tập nền tảng này rèn luyện năng lực cốt lõi nhất của chủ đề Bảng băm: **tự tay cài đặt từ đầu (*from scratch*) hai kiến trúc bảng băm kinh điển và thuật toán băm đa thức cuốn**, không dựa dẫm vào kiểu `dict`/`set` có sẵn của Python.

---

## Bài C01. Thiết kế HashSet & HashMap bằng Nối kết Riêng biệt có Mở rộng Động (Design HashSet & HashMap – Separate Chaining)

- **Mức độ:** 🟢 Easy / 🟡 Medium (Cài đặt cốt lõi toàn diện)
- **Mã bài:** LeetCode 705 & LeetCode 706 | GfG: Separate Chaining in Hashing
- **Đường dẫn thực hành:**
  - [LeetCode #705 – Design HashSet](https://leetcode.com/problems/design-hashset/)
  - [LeetCode #706 – Design HashMap](https://leetcode.com/problems/design-hashmap/)
  - [GeeksforGeeks – Separate Chaining in Hashing](https://www.geeksforgeeks.org/problems/separate-chaining-in-hashing-1587115621/1)

### Mô tả bài toán
Không sử dụng các thư viện bảng băm có sẵn (`dict`, `set`), hãy tự cài đặt từ đầu bằng kỹ thuật **Nối kết riêng biệt (*Separate Chaining*)** dùng danh sách liên kết đơn kết hợp **băm lại động (*dynamic resizing*)** khi hệ số tải $\alpha = n / m > 0.75$:
1. Lớp `MyHashSet`: hỗ trợ `add(key)`, `remove(key)` và `contains(key) -> bool`.
2. Lớp `MyHashMap`: hỗ trợ `put(key, value)` (thêm mới hoặc ghi đè nếu `key` đã tồn tại), `get(key) -> int` (trả về `-1` nếu không tồn tại khóa) và `remove(key)`.

**Ví dụ:**
```text
hashMap = MyHashMap()
hashMap.put(1, 10)
hashMap.put(2, 20)
hashMap.get(1)      -> 10
hashMap.get(3)      -> -1
hashMap.put(2, 200) -> cập nhật khóa 2
hashMap.get(2)      -> 200
hashMap.remove(2)
hashMap.get(2)      -> -1
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích thiết kế
- Mỗi ngăn `self._buckets[idx]` lưu con trỏ đầu của một danh sách liên kết đơn gồm các nút tối ưu bộ nhớ bằng `__slots__`.
- Khi thêm mới: trước hết phải quét hết danh sách liên kết tại ngăn `idx = hash(key) % capacity` để kiểm tra trùng khóa (cập nhật giá trị nếu đã có). Chỉ khi chưa tồn tại mới chèn nút mới vào **đầu danh sách liên kết** trong $O(1)$.
- Khi $\alpha = \text{size} / \text{capacity} > 0.75$: nhân đôi `capacity` và **nối lại trực tiếp các nút hiện hữu (*in-place node relinking*)** sang mảng ngăn mới mà không cần cấp phát đối tượng nút mới trên Heap!

```python
class _SetNode:
    __slots__ = ("key", "next")

    def __init__(self, key: int, next_node=None) -> None:
        self.key = key
        self.next = next_node


class MyHashSet:
    """Cài đặt HashSet bằng Nối kết riêng biệt và băm lại động O(1) khấu hao."""

    def __init__(self, initial_capacity: int = 16, max_load_factor: float = 0.75) -> None:
        self._capacity = initial_capacity
        self._size = 0
        self._max_load = max_load_factor
        self._buckets: list[_SetNode | None] = [None] * self._capacity

    def _hash(self, key: int) -> int:
        return hash(key) % self._capacity

    def _rehash(self) -> None:
        old_buckets = self._buckets
        self._capacity *= 2
        self._buckets = [None] * self._capacity

        # Tái liên kết trực tiếp các nút sang mảng ngăn mới (không cấp phát lại Node)
        for head in old_buckets:
            curr = head
            while curr is not None:
                nxt = curr.next
                new_idx = self._hash(curr.key)
                curr.next = self._buckets[new_idx]
                self._buckets[new_idx] = curr
                curr = nxt

    def add(self, key: int) -> None:
        idx = self._hash(key)
        curr = self._buckets[idx]
        while curr is not None:
            if curr.key == key:
                return  # Khóa đã tồn tại, bảo toàn tính tập hợp
            curr = curr.next

        self._buckets[idx] = _SetNode(key, self._buckets[idx])
        self._size += 1
        if self._size / self._capacity > self._max_load:
            self._rehash()

    def remove(self, key: int) -> None:
        idx = self._hash(key)
        curr = self._buckets[idx]
        prev = None
        while curr is not None:
            if curr.key == key:
                if prev is None:
                    self._buckets[idx] = curr.next
                else:
                    prev.next = curr.next
                self._size -= 1
                return
            prev = curr
            curr = curr.next

    def contains(self, key: int) -> bool:
        idx = self._hash(key)
        curr = self._buckets[idx]
        while curr is not None:
            if curr.key == key:
                return True
            curr = curr.next
        return False


class _MapNode:
    __slots__ = ("key", "val", "next")

    def __init__(self, key: int, val: int, next_node=None) -> None:
        self.key = key
        self.val = val
        self.next = next_node


class MyHashMap:
    """Cài đặt HashMap bằng Nối kết riêng biệt và băm lại động O(1) khấu hao."""

    def __init__(self, initial_capacity: int = 16, max_load_factor: float = 0.75) -> None:
        self._capacity = initial_capacity
        self._size = 0
        self._max_load = max_load_factor
        self._buckets: list[_MapNode | None] = [None] * self._capacity

    def _hash(self, key: int) -> int:
        return hash(key) % self._capacity

    def _rehash(self) -> None:
        old_buckets = self._buckets
        self._capacity *= 2
        self._buckets = [None] * self._capacity

        for head in old_buckets:
            curr = head
            while curr is not None:
                nxt = curr.next
                new_idx = self._hash(curr.key)
                curr.next = self._buckets[new_idx]
                self._buckets[new_idx] = curr
                curr = nxt

    def put(self, key: int, value: int) -> None:
        idx = self._hash(key)
        curr = self._buckets[idx]
        while curr is not None:
            if curr.key == key:
                curr.val = value  # Ghi đè giá trị nếu khóa đã có mặt
                return
            curr = curr.next

        self._buckets[idx] = _MapNode(key, value, self._buckets[idx])
        self._size += 1
        if self._size / self._capacity > self._max_load:
            self._rehash()

    def get(self, key: int) -> int:
        idx = self._hash(key)
        curr = self._buckets[idx]
        while curr is not None:
            if curr.key == key:
                return curr.val
            curr = curr.next
        return -1

    def remove(self, key: int) -> None:
        idx = self._hash(key)
        curr = self._buckets[idx]
        prev = None
        while curr is not None:
            if curr.key == key:
                if prev is None:
                    self._buckets[idx] = curr.next
                else:
                    prev.next = curr.next
                self._size -= 1
                return
            prev = curr
            curr = curr.next
```

- **Độ phức tạp thời gian:** Dưới giả thiết SUHA với $\alpha \le 0.75$, `get`, `contains`, `remove` đạt **$O(1)$ kỳ vọng**; `add` và `put` đạt **$O(1)$ khấu hao kỳ vọng** ($O(n)$ ở nhịp băm lại).
- **Không gian bộ nhớ:** $\Theta(n + m) = \Theta(n)$ nhờ hệ số tải được duy trì ổn định.

</details>

---

## Bài C02. Thiết kế Bảng Băm Địa chỉ Mở với Dò Tuyến tính & Xóa Bia mộ (Design Open-Addressing HashMap with Linear Probing & Tombstones)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 706 (Open Addressing Variant) | GfG: Linear Probing in Hashing
- **Đường dẫn thực hành:**
  - [LeetCode #706 – Design HashMap](https://leetcode.com/problems/design-hashmap/)
  - [GeeksforGeeks – Linear Probing in Hashing](https://www.geeksforgeeks.org/problems/linear-probing-in-hashing-1587115620/1)

### Mô tả bài toán
Hãy thiết kế lớp `OpenAddressingHashMap` cài đặt bảng băm trên hai mảng phẳng song song (`_keys` và `_vals`, không dùng bất kỳ danh sách liên kết nào) sử dụng chiến lược **Dò tuyến tính (*Linear Probing*)** $h(k, i) = (h_1(k) + i) \bmod m$ và cơ chế **Xóa lười bằng lính canh `_TOMBSTONE`**:
1. `put(key, value)`: Chèn cặp `(key, value)` hoặc ghi đè nếu `key` đã tồn tại. Nếu trên đường dò gặp các ô `_TOMBSTONE`, thuật toán phải tiếp tục dò cho tới khi gặp `key` hoặc `None`, và nếu `key` chưa tồn tại thì **tái sử dụng ô `_TOMBSTONE` đầu tiên** gặp trên đường đi.
2. `get(key, default=-1)`: Trả về giá trị gắn với `key` (bước qua `_TOMBSTONE`, dừng ngay khi gặp `None`).
3. `remove(key) -> bool`: Đánh dấu ô chứa `key` thành `_TOMBSTONE`, trả về `True` nếu xóa thành công và `False` nếu không có `key`.
4. `contains(key) -> bool` và `__len__() -> int`.
5. **Tự động băm lại & Dọn sạch bia mộ (*Tombstone Compaction*):** Khi tỷ lệ lấp đầy hiệu dụng `(size + tombstones) / capacity > 0.66`, tự động băm lại toàn bộ phần tử đang sống sang mảng sạch không còn bia mộ (mở rộng kích thước lên `2 * capacity + 1` nếu `size / capacity > 0.5`, hoặc giữ nguyên kích thước để dọn rác bia mộ nếu bảng có nhiều phép xóa).

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích kỹ thuật cốt lõi
1. **Đối tượng lính canh duy nhất:** Khai báo `_TOMBSTONE = object()` ở cấp độ lớp và kiểm tra bằng toán tử định danh `is` (`slot_key is self._TOMBSTONE`), cho phép bảng lưu trữ hợp lệ mọi khóa thông thường và cực nhanh ở mức so sánh con trỏ C.
2. **Quản trị sự tích tụ bia mộ (*Tombstone Buildup*):** Nếu một hệ thống chạy xen kẽ hàng triệu cặp `put` rồi `remove`, số phần tử sống `_size` vẫn nhỏ nhưng mảng dần ngập đầy `_TOMBSTONE`, biến mọi phép tìm kiếm thất bại thành $O(m)$! Do đó điều kiện kích hoạt `_rehash` bắt buộc phải tính trên tổng `(self._size + self._tombstones + 1) / self._capacity > self._max_fill`.

```python
class OpenAddressingHashMap:
    """Bảng băm Địa chỉ mở dùng Dò tuyến tính, tái chế _TOMBSTONE và tự động nén rác."""

    _TOMBSTONE = object()

    def __init__(self, initial_capacity: int = 11, max_fill_factor: float = 0.66) -> None:
        self._capacity = initial_capacity
        self._size = 0
        self._tombstones = 0
        self._max_fill = max_fill_factor
        self._keys: list[object] = [None] * self._capacity
        self._vals: list[object] = [None] * self._capacity

    def _hash(self, key: object) -> int:
        return hash(key) % self._capacity

    def _rehash(self, new_capacity: int) -> None:
        old_keys = self._keys
        old_vals = self._vals
        self._capacity = new_capacity
        self._keys = [None] * self._capacity
        self._vals = [None] * self._capacity
        self._size = 0
        self._tombstones = 0

        for k, v in zip(old_keys, old_vals):
            if k is not None and k is not self._TOMBSTONE:
                self.put(k, v)

    def put(self, key: object, value: object) -> None:
        # Băm lại mở rộng hoặc dọn sạch bia mộ khi tổng ô bận + bia mộ vượt ngưỡng 0.66
        if (self._size + self._tombstones + 1) / self._capacity > self._max_fill:
            new_cap = (
                self._capacity * 2 + 1
                if self._size / self._capacity > 0.5
                else self._capacity
            )
            self._rehash(new_cap)

        start = self._hash(key)
        first_tombstone = -1

        for i in range(self._capacity):
            idx = (start + i) % self._capacity
            slot_key = self._keys[idx]

            if slot_key is None:
                # Khóa chắc chắn chưa tồn tại -> tái chế bia mộ đầu tiên nếu có
                target = first_tombstone if first_tombstone != -1 else idx
                if first_tombstone != -1:
                    self._tombstones -= 1
                self._keys[target] = key
                self._vals[target] = value
                self._size += 1
                return

            if slot_key is self._TOMBSTONE:
                if first_tombstone == -1:
                    first_tombstone = idx
            elif slot_key == key:
                # Tìm thấy khóa hiện hữu phía sau -> ghi đè tại chỗ, KHÔNG chèn vào bia mộ
                self._vals[idx] = value
                return

        if first_tombstone != -1:
            self._tombstones -= 1
            self._keys[first_tombstone] = key
            self._vals[first_tombstone] = value
            self._size += 1

    def get(self, key: object, default: object = -1) -> object:
        start = self._hash(key)
        for i in range(self._capacity):
            idx = (start + i) % self._capacity
            slot_key = self._keys[idx]
            if slot_key is None:
                return default
            if slot_key is not self._TOMBSTONE and slot_key == key:
                return self._vals[idx]
        return default

    def remove(self, key: object) -> bool:
        start = self._hash(key)
        for i in range(self._capacity):
            idx = (start + i) % self._capacity
            slot_key = self._keys[idx]
            if slot_key is None:
                return False
            if slot_key is not self._TOMBSTONE and slot_key == key:
                self._keys[idx] = self._TOMBSTONE
                self._vals[idx] = None  # Giải phóng tham chiếu giúp Garbage Collector thu hồi
                self._size -= 1
                self._tombstones += 1
                return True
        return False

    def contains(self, key: object) -> bool:
        start = self._hash(key)
        for i in range(self._capacity):
            idx = (start + i) % self._capacity
            slot_key = self._keys[idx]
            if slot_key is None:
                return False
            if slot_key is not self._TOMBSTONE and slot_key == key:
                return True
        return False

    def __len__(self) -> int:
        return self._size
```

- **Độ phức tạp thời gian:** Khi duy trì hệ số lấp đầy $\le 0.66$, số bước dò kỳ vọng bị chặn bởi hằng số nhỏ $\implies$ `get`, `remove`, `contains` đạt **$O(1)$ kỳ vọng** và `put` đạt **$O(1)$ khấu hao kỳ vọng**, đồng thời hưởng lợi lớn từ tính định vị không gian trên L1/L2 CPU Cache.
- **Không gian bộ nhớ:** $\Theta(m) = \Theta(n)$, không tốn bất kỳ chi phí con trỏ `next` hay đối tượng nút phụ nào.

</details>

---

## Bài C03. Hàm Băm Đa thức Cuốn & Thuật toán Đối sánh Chuỗi Rabin-Karp (Polynomial Rolling Hash & Rabin-Karp Substring Search)

- **Mức độ:** 🟡 Medium
- **Mã bài:** GfG: Search Pattern (Rabin-Karp Algorithm) | LeetCode 28
- **Đường dẫn thực hành:**
  - [GeeksforGeeks – Search Pattern (Rabin-Karp Algorithm)](https://www.geeksforgeeks.org/problems/search-pattern-rabin-karp-algorithm--141631/1)
  - [LeetCode #28 – Find the Index of the First Occurrence in a String](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/)

### Mô tả bài toán
Cho chuỗi văn bản `text` độ dài $n$ và chuỗi mẫu `pattern` độ dài $m$ ($1 \le m \le n$). Hãy cài đặt:
1. Hàm `polynomial_hash(s, base, mod)`: Tính mã băm đa thức của chuỗi $s$ theo Quy tắc Horner modulo số nguyên tố lớn `mod` ($q = 10^9 + 7$).
2. Hàm `rabin_karp_search(text, pattern)`: Tìm và trả về danh sách **tất cả các chỉ số bắt đầu** $i$ ($0$-indexed) mà tại đó `pattern` xuất hiện trong `text` bằng kỹ thuật **băm cuốn cửa sổ trượt $O(1)$ (*Rolling Hash*)** của thuật toán Rabin-Karp.

**Ví dụ:**
```text
Đầu vào: text = "ABABDABACDABABCABAB", pattern = "ABAB"
Đầu ra:  [0, 10, 15]
```

<details>
<summary><strong>Lời giải & Mã nguồn Python</strong></summary>

### Phân tích Toán học của Phép Trượt Băm Cuốn $O(1)$
Gọi mã băm của cửa sổ độ dài $m$ bắt đầu tại vị trí $i$ là:
$$H_i = \left(\sum_{j=0}^{m-1} \text{ord}(T[i + j]) \cdot b^{m - 1 - j}\right) \bmod q$$
Khi dịch cửa sổ sang phải $1$ ký tự (từ vị trí $i$ sang $i + 1$):
1. **Gỡ bỏ ký tự đầu cũ** $T[i]$ mang trọng số cao nhất $b^{m-1}$: $(H_i - \text{ord}(T[i]) \cdot b^{m-1}) \bmod q$.
2. **Đẩy bậc toàn bộ $m-1$ ký tự còn lại** lên $1$ lũy thừa bằng cách nhân với cơ số $b$.
3. **Cộng ký tự đuôi mới** $T[i + m]$ mang trọng số $b^0 = 1$:
$$H_{i+1} = \Big(\big(H_i - \text{ord}(T[i]) \cdot b^{m-1}\big) \cdot b + \text{ord}(T[i + m])\Big) \bmod q$$

Toàn bộ phép cập nhật $H_i \to H_{i+1}$ chỉ tốn đúng **$O(1)$ phép toán số học** độc lập với độ dài mẫu $m$!  
Để loại bỏ hoàn toàn các cú khớp giả do xung đột modulo (*spurious hits*), chỉ khi nào `win_hash == pat_hash` ta mới thực hiện phép đối chiếu ký tự chính xác `text[i : i + m] == pattern` (biến thể **Las Vegas** đảm bảo đúng $100\%$).

```python
def polynomial_hash(s: str, base: int = 256, mod: int = 1_000_000_007) -> int:
    """Tính mã băm đa thức theo Quy tắc Horner trong O(|s|) phép toán."""
    h = 0
    for ch in s:
        h = (h * base + ord(ch)) % mod
    return h


def rabin_karp_search(
    text: str,
    pattern: str,
    base: int = 256,
    mod: int = 1_000_000_007,
) -> list[int]:
    """Tìm mọi vị trí xuất hiện của pattern trong text bằng Rabin-Karp Rolling Hash."""
    n, m = len(text), len(pattern)
    if m == 0 or m > n:
        return []

    # Tiền tính lũy thừa bậc cao nhất: base^(m - 1) % mod trong O(log m)
    high_pow = pow(base, m - 1, mod)

    # Tính mã băm cho pattern và cửa sổ đầu tiên text[0 .. m-1]
    pat_hash = 0
    win_hash = 0
    for i in range(m):
        pat_hash = (pat_hash * base + ord(pattern[i])) % mod
        win_hash = (win_hash * base + ord(text[i])) % mod

    matches: list[int] = []
    for i in range(n - m + 1):
        # Chỉ kiểm tra từng ký tự khi mã băm hai chuỗi khớp nhau
        if win_hash == pat_hash:
            if text[i : i + m] == pattern:
                matches.append(i)

        # Trượt cửa sổ sang vị trí i + 1 trong O(1)
        if i < n - m:
            leading_removed = (win_hash - ord(text[i]) * high_pow) % mod
            win_hash = (leading_removed * base + ord(text[i + m])) % mod

    return matches
```

- **Độ phức tạp thời gian:**
  - **Kỳ vọng / Thực tế:** **$O(n + m)$** vì xác suất xảy ra xung đột giả với $q = 10^9 + 7$ chỉ xấp xỉ $1/q \approx 10^{-9}$.
  - **Trường hợp xấu nhất:** $O(n \cdot m)$ khi mọi vị trí trong văn bản đều là kết quả khớp thật sự (ví dụ `text = "aaaa..."`, `pattern = "aa..."` có $n - m + 1$ vị trí khớp).
- **Không gian bộ nhớ phụ:** $S(n, m) = O(1)$ (không tính danh sách lưu kết quả trả về).

</details>

---

---

# Phần 4: Bài tập Lập trình Cơ bản – Easy Level (6 Bài toán Chuẩn LeetCode & GeeksforGeeks)

## Bài 01. Tìm Cặp Số có Tổng bằng Đích (Two Sum)

- **Mức độ:** 🟢 Easy
- **Mã bài:** LeetCode 1 | GfG: Two Sum – Pair with Given Sum
- **Đường dẫn thực hành:** [LeetCode #1](https://leetcode.com/problems/two-sum/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/key-pair5616/1)

### Mô tả bài toán
Cho mảng số nguyên `nums` và một số nguyên `target`. Hãy trả về chỉ số của hai phần tử phân biệt trong mảng sao cho tổng của chúng đúng bằng `target`. Đề bài đảm bảo luôn tồn tại duy nhất một cặp nghiệm và không được dùng cùng một phần tử hai lần.

**Ví dụ:**
```text
Đầu vào: nums = [2, 7, 11, 15], target = 9
Đầu ra:  [0, 1]  (vì nums[0] + nums[1] = 2 + 7 = 9)
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (One-Pass Hash Map)</strong></summary>

### Phân tích thuật toán
- Thuật toán vét cạn hai vòng lặp lồng nhau tốn $O(n^2)$.
- Bằng cách dùng một bảng băm `seen` ánh xạ `giá_trị -> chỉ_số_đã_gặp`, khi đang đứng tại phần tử `nums[i]`, ta chỉ cần hỏi bảng băm trong $O(1)$: *"Phần bù `complement = target - nums[i]` đã xuất hiện ở phía trước chưa?"*
- Nếu đã có mặt trong `seen`, trả về ngay `[seen[complement], i]`. Nếu chưa, ghi nhận `seen[nums[i]] = i` và đi tiếp. Chỉ cần duyệt mảng đúng **một lượt duy nhất**!

```python
def twoSum(nums: list[int], target: int) -> list[int]:
    seen: dict[int, int] = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []
```

- **Độ phức tạp thời gian:** $T(n) = O(n)$ kỳ vọng (duyệt 1 lượt với $n$ phép tra cứu/chèn bảng băm $O(1)$).
- **Bộ nhớ phụ:** $S(n) = O(n)$ để lưu tối đa $n$ phần tử trong bảng băm `seen`.

</details>

---

## Bài 02. Kiểm tra Phần tử Trùng lặp & Trùng lặp trong Cửa sổ $k$ (Contains Duplicate I & II)

- **Mức độ:** 🟢 Easy
- **Mã bài:** LeetCode 217 & LeetCode 219
- **Đường dẫn thực hành:** [LeetCode #217](https://leetcode.com/problems/contains-duplicate/) \| [LeetCode #219](https://leetcode.com/problems/contains-duplicate-ii/)

### Mô tả bài toán
Hãy cài đặt hai hàm lọc trùng lặp kinh điển sử dụng cấu trúc băm:
1. `containsDuplicate(nums)` *(LeetCode #217)*: Trả về `True` nếu có bất kỳ giá trị nào xuất hiện ít nhất hai lần trong mảng `nums`, ngược lại trả về `False`.
2. `containsNearbyDuplicate(nums, k)` *(LeetCode #219)*: Trả về `True` nếu tồn tại hai chỉ số phân biệt `i` và `j` trong mảng sao cho `nums[i] == nums[j]` và khoảng cách giữa chúng thỏa mãn `|i - j| <= k`.

**Ví dụ:**
```text
nums = [1, 2, 3, 1], k = 3       -> containsNearbyDuplicate trả về True  (|0 - 3| = 3 <= 3)
nums = [1, 2, 3, 1, 2, 3], k = 2 -> containsNearbyDuplicate trả về False (khoảng cách gần nhất là 3 > 2)
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Sliding-Window Hash Set)</strong></summary>

### Phân tích thuật toán
1. **Bài #217:** Duyệt từng số và kiểm tra sự tồn tại trong tập băm `seen` ($O(1)$), phát hiện trùng trả về `True` ngay lập tức (dừng sớm mà không cần ép toàn bộ mảng thành `set` khi phần tử trùng nằm ngay ở đầu mảng).
2. **Bài #219 (Tối ưu bộ nhớ $O(\min(n, k))$ bằng Sliding-Window Hash Set):** Thay vì lưu mọi phần tử đã gặp từ đầu mảng tốn $O(n)$ RAM, ta chỉ duy trì một `window = set()` chứa tối đa **$k$ phần tử liền trước** chỉ số hiện tại `i`:
   - Nếu `nums[i] in window`: chắc chắn tồn tại phần tử trùng trong phạm vi khoảng cách $\le k$ $\implies$ trả về `True`.
   - Thêm `nums[i]` vào `window`. Nếu `len(window) > k`, loại bỏ phần tử vừa trượt ra khỏi rìa trái của cửa sổ là `nums[i - k]`.

```python
def containsDuplicate(nums: list[int]) -> bool:
    seen: set[int] = set()
    for num in nums:
        if num in seen:
            return True
        seen.add(num)
    return False


def containsNearbyDuplicate(nums: list[int], k: int) -> bool:
    window: set[int] = set()
    for i, num in enumerate(nums):
        if num in window:
            return True
        window.add(num)
        if len(window) > k:
            window.remove(nums[i - k])
    return False
```

- **Độ phức tạp thời gian:** $T(n) = O(n)$ kỳ vọng cho cả hai hàm.
- **Bộ nhớ phụ:** $O(n)$ cho `containsDuplicate`, và tối ưu chỉ tốn **$O(\min(n, k))$** cho `containsNearbyDuplicate` (cực kỳ hiệu quả trên luồng dữ liệu thời gian thực dài vô hạn nhưng cửa sổ kiểm tra $k$ nhỏ!).

</details>

---

## Bài 03. Kiểm tra Từ Đảo chữ Hợp lệ (Valid Anagram)

- **Mức độ:** 🟢 Easy
- **Mã bài:** LeetCode 242 | GfG: Anagram
- **Đường dẫn thực hành:** [LeetCode #242](https://leetcode.com/problems/valid-anagram/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/anagram-1587115620/1)

### Mô tả bài toán
Cho hai chuỗi `s` và `t`, hãy trả về `True` nếu `t` là một từ đảo chữ (*anagram* — được tạo thành bằng cách hoán vị đúng toàn bộ các ký tự của `s` với cùng số lần xuất hiện), ngược lại trả về `False`. Giải pháp cần tổng quát hóa được cho cả bộ ký tự Unicode bất kỳ.

**Ví dụ:**
```text
Đầu vào: s = "anagram", t = "nagaram" -> Đầu ra: True
Đầu vào: s = "rat",     t = "car"     -> Đầu ra: False
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Hash Map Frequency Counter)</strong></summary>

### Phân tích thuật toán
- Nếu `len(s) != len(t)` thì chắc chắn trả về `False` ngay trong $O(1)$.
- Sắp xếp hai chuỗi (`sorted(s) == sorted(t)`) tốn $O(n \log n)$ thời gian và $O(n)$ bộ nhớ tạo bản sao.
- Sử dụng một bảng băm đếm tần suất `freq`: tăng bộ đếm cho từng ký tự trong `s`, sau đó giảm bộ đếm cho từng ký tự trong `t`. Nếu tại bất kỳ bước nào gặp ký tự không có trong `freq` hoặc bộ đếm đã về `0` mà vẫn bị trừ tiếp, lập tức kết luận `False`! (Vì hai chuỗi đã có cùng độ dài $n$, nếu vượt qua hết lượt trừ của `t` mà không âm lần nào thì mọi bộ đếm chắc chắn bằng `0`).

```python
def isAnagram(s: str, t: str) -> bool:
    if len(s) != len(t):
        return False

    freq: dict[str, int] = {}
    for ch in s:
        freq[ch] = freq.get(ch, 0) + 1

    for ch in t:
        if ch not in freq or freq[ch] == 0:
            return False
        freq[ch] -= 1

    return True
```

- **Độ phức tạp thời gian:** $T(n) = O(n)$ kỳ vọng.
- **Bộ nhớ phụ:** $S(n) = O(\Sigma)$ với $\Sigma$ là số lượng ký tự phân biệt trong bảng chữ cái ($O(1)$ nếu chỉ gồm 26 chữ cái tiếng Anh thường, $O(n)$ với Unicode tổng quát).

</details>

---

## Bài 04. Chuỗi Đẳng cấu (Isomorphic Strings)

- **Mức độ:** 🟢 Easy
- **Mã bài:** LeetCode 205 | GfG: Isomorphic Strings
- **Đường dẫn thực hành:** [LeetCode #205](https://leetcode.com/problems/isomorphic-strings/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/isomorphic-strings-1587115620/1)

### Mô tả bài toán
Hai chuỗi `s` và `t` cùng độ dài được gọi là **đẳng cấu (*isomorphic*)** nếu các ký tự trong `s` có thể được thay thế để thu được `t` theo một phép **song ánh (*bijection* 1-1)**: mỗi ký tự của `s` phải ánh xạ nhất quán sang duy nhất một ký tự của `t`, và **không có hai ký tự khác nhau nào cùng ánh xạ vào chung một ký tự** (một ký tự có thể ánh xạ vào chính nó).

**Ví dụ:**
```text
s = "egg",   t = "add"   -> True  ('e' <-> 'a', 'g' <-> 'd')
s = "foo",   t = "bar"   -> False ('o' không thể vừa thành 'a' vừa thành 'r')
s = "badc",  t = "baba"  -> False ('b' -> 'b' và 'd' -> 'b': hai ký tự khác nhau chụm vào 'b')
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Bidirectional Hash Mapping)</strong></summary>

### Phân tích thuật toán
Cạm bẫy phổ biến nhất ở bài toán này là chỉ dùng một bảng băm chiều xuôi `s_to_t` — khi đó ca kiểm thử `s = "badc", t = "baba"` sẽ bị lọt lưới vì `'b' -> 'b'` và `'d' -> 'b'` không mâu thuẫn chiều xuôi nhưng vi phạm tính đơn ánh chiều ngược!  
Giải pháp chuẩn là duy trì đồng thời **hai bảng băm ánh xạ ngược chiều nhau** `s_to_t` và `t_to_s` để kiểm chứng tính song ánh $1 \leftrightarrow 1$ trong một lượt quét duy nhất.

```python
def isIsomorphic(s: str, t: str) -> bool:
    if len(s) != len(t):
        return False

    s_to_t: dict[str, str] = {}
    t_to_s: dict[str, str] = {}

    for c1, c2 in zip(s, t):
        if c1 in s_to_t and s_to_t[c1] != c2:
            return False
        if c2 in t_to_s and t_to_s[c2] != c1:
            return False
        s_to_t[c1] = c2
        t_to_s[c2] = c1

    return True
```

- **Độ phức tạp thời gian:** $T(n) = O(n)$ kỳ vọng.
- **Bộ nhớ phụ:** $S(n) = O(\Sigma)$ với $\Sigma$ là kích thước bảng ký tự (tối đa $256$ với ASCII $\implies O(1)$).

</details>

---

## Bài 05. Ký tự Không lặp Đầu tiên trong Chuỗi (First Unique Character in a String)

- **Mức độ:** 🟢 Easy
- **Mã bài:** LeetCode 387 | GfG: Non Repeating Character
- **Đường dẫn thực hành:** [LeetCode #387](https://leetcode.com/problems/first-unique-character-in-a-string/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/non-repeating-character-1587115620/1)

### Mô tả bài toán
Cho một chuỗi `s`, hãy tìm ký tự đầu tiên xuất hiện đúng duy nhất $1$ lần trong chuỗi và trả về chỉ số (`index`) của nó. Nếu không tồn tại ký tự nào như vậy, trả về `-1`.

**Ví dụ:**
```text
Đầu vào: s = "leetcode"     -> Đầu ra: 0  ('l' tại vị trí 0 chỉ xuất hiện 1 lần)
Đầu vào: s = "loveleetcode" -> Đầu ra: 2  ('v' tại vị trí 2 là ký tự đơn nhất đầu tiên)
Đầu vào: s = "aabb"         -> Đầu ra: -1
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Two-Pass Frequency Hash Map)</strong></summary>

### Phân tích thuật toán
- **Lượt 1:** Quét toàn bộ chuỗi `s` để lập bảng băm thống kê tổng số lần xuất hiện `freq[ch]` của từng ký tự.
- **Lượt 2:** Quét lại chuỗi `s` theo đúng thứ tự chỉ số `0 .. n-1`, ký tự đầu tiên thỏa mãn `freq[ch] == 1` chính là đáp án cần tìm!

```python
def firstUniqChar(s: str) -> int:
    freq: dict[str, int] = {}
    for ch in s:
        freq[ch] = freq.get(ch, 0) + 1

    for i, ch in enumerate(s):
        if freq[ch] == 1:
            return i

    return -1
```

- **Độ phức tạp thời gian:** $T(n) = O(n)$ kỳ vọng (hai lượt duyệt tuyến tính độc lập).
- **Bộ nhớ phụ:** $S(n) = O(\Sigma)$ ($O(1)$ với bảng chữ cái cố định 26 ký tự tiếng Anh thường).

</details>

---

## Bài 06. Giao của Hai Mảng (Intersection of Two Arrays)

- **Mức độ:** 🟢 Easy
- **Mã bài:** LeetCode 349 | GfG: Intersection of Two Arrays
- **Đường dẫn thực hành:** [LeetCode #349](https://leetcode.com/problems/intersection-of-two-arrays/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/intersection-of-two-arrays2404/1)

### Mô tả bài toán
Cho hai mảng số nguyên `nums1` và `nums2`, hãy trả về một mảng chứa các phần tử thuộc phần giao của chúng. Mỗi phần tử trong kết quả đầu ra phải là **duy nhất** (không trùng lặp) và có thể trả về theo bất kỳ thứ tự nào.

**Ví dụ:**
```text
Đầu vào: nums1 = [4, 9, 5], nums2 = [9, 4, 9, 8, 4]
Đầu ra:  [9, 4]  (hoặc [4, 9])
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Space-Optimized Hash Set)</strong></summary>

### Phân tích thuật toán
- Để tối ưu bộ nhớ phụ xuống $O(\min(n, m))$, ta luôn hoán đổi để xây dựng `set1` trên **mảng ngắn hơn**!
- Sau đó duyệt qua từng phần tử `num` của mảng thứ hai: nếu `num in set1`, ta đẩy `num` vào danh sách kết quả và **lập tức xóa `set1.remove(num)`**. Kỹ thuật xóa ngay sau khi khớp này giúp ta không cần cấp phát thêm một `result_set` thứ hai mà vẫn đảm bảo tuyệt đối không bao giờ đẩy phần tử trùng lặp vào `result`!

```python
def intersection(nums1: list[int], nums2: list[int]) -> list[int]:
    # Luôn đưa mảng ngắn hơn vào Hash Set để tiết kiệm RAM tối đa
    if len(nums1) > len(nums2):
        nums1, nums2 = nums2, nums1

    set1 = set(nums1)
    result: list[int] = []

    for num in nums2:
        if num in set1:
            result.append(num)
            set1.remove(num)  # Khử trùng ngay tại chỗ, không cần Hash Set thứ 2

    return result
```

- **Độ phức tạp thời gian:** $T(n, m) = O(n + m)$ kỳ vọng.
- **Bộ nhớ phụ:** $S(n, m) = O(\min(n, m))$.

</details>

---

---

# Phần 5: Bài tập Lập trình Trung bình – Medium Level (6 Bài toán Chuẩn LeetCode & GeeksforGeeks)

## Bài 07. Gom nhóm các Chuỗi Đảo chữ (Group Anagrams)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 49 | GfG: Print Anagrams Together
- **Đường dẫn thực hành:** [LeetCode #49](https://leetcode.com/problems/group-anagrams/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/print-anagrams-together/1)

### Mô tả bài toán
Cho một mảng gồm $N$ chuỗi chữ cái tiếng Anh thường `strs`, hãy gom tất cả các chuỗi là từ đảo chữ (*anagrams*) của nhau vào chung từng nhóm danh sách con. Bạn có thể trả về các nhóm theo bất kỳ thứ tự nào.

**Ví dụ:**
```text
Đầu vào: strs = ["eat", "tea", "tan", "ate", "nat", "bat"]
Đầu ra:  [["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Khóa chuẩn hóa Tuple Tần suất $O(N \cdot K)$)</strong></summary>

### Phân tích thuật toán: Nghệ thuật Thiết kế Khóa Đại diện Chuẩn tắc (Canonical Hash Key)
- **Cách 1 (Sắp xếp từng từ):** Dùng `tuple(sorted(word))` hoặc `"".join(sorted(word))` làm khóa của bảng băm, tốn $O(N \cdot K \log K)$ với $K$ là độ dài tối đa của mỗi từ.
- **Cách 2 (Tối ưu tiệm cận $O(N \cdot K)$ bằng Vector Tần suất Bất biến):** Hai chuỗi là đảo chữ của nhau **khi và chỉ khi** chúng có cùng vector đếm số lần xuất hiện của 26 chữ cái `'a'..'z'`.
  - Lưu ý quan trọng từ Hợp đồng Khả băm Python: Một danh sách `counts = [0] * 26` là kiểu khả biến (`list`) nên **không thể** dùng trực tiếp làm khóa `dict` (`TypeError: unhashable type: 'list'`).
  - Ta chỉ cần đóng băng nó thành bộ bất biến **`key = tuple(counts)`** (26 số nguyên cố định $\implies$ chuyển đổi và tính mã băm trong $O(26) = O(1)$!), đạt độ phức tạp tuyến tính tối ưu theo tổng số ký tự đầu vào!

```python
from collections import defaultdict


def groupAnagrams(strs: list[str]) -> list[list[str]]:
    groups: dict[tuple[int, ...], list[str]] = defaultdict(list)

    for word in strs:
        counts = [0] * 26
        for ch in word:
            counts[ord(ch) - ord("a")] += 1
        # Chuyển list khả biến thành tuple bất biến để làm khóa hợp lệ cho bảng băm
        groups[tuple(counts)].append(word)

    return list(groups.values())
```

- **Độ phức tạp thời gian:** $T(N, K) = O(N \cdot K)$ kỳ vọng (với $N$ là số lượng chuỗi và $K$ là độ dài chuỗi dài nhất — loại bỏ hoàn toàn thừa số $\log K$).
- **Bộ nhớ phụ:** $S(N, K) = O(N \cdot K)$ để lưu trữ bảng băm gom nhóm toàn bộ các chuỗi.

</details>

---

## Bài 08. Đếm Số Mảng con Liên tiếp có Tổng bằng $K$ (Subarray Sum Equals K)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 560 | GfG: Subarrays with sum K
- **Đường dẫn thực hành:** [LeetCode #560](https://leetcode.com/problems/subarray-sum-equals-k/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/subarrays-with-sum-k/1)

### Mô tả bài toán
Cho mảng số nguyên `nums` (**có thể chứa cả số dương, số $0$ và số âm**) và một số nguyên `k`. Hãy trả về tổng số lượng các mảng con liên tiếp (*contiguous subarrays*) có tổng các phần tử đúng bằng `k`.

**Ví dụ:**
```text
Đầu vào: nums = [1, -1, 0], k = 0
Đầu ra:  3  (các mảng con hợp lệ là [1, -1], [0], và [1, -1, 0])
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Prefix Sum + Hash Map Frequency)</strong></summary>

### Phân tích thuật toán
- **Vì sao Cửa sổ trượt hai con trỏ thất bại?** Khi mảng có chứa **số âm** và số `0`, việc mở rộng cửa sổ sang phải không đảm bảo làm tổng tăng đơn điệu, nên kỹ thuật hai con trỏ hoàn toàn không áp dụng được!
- **Biến đổi Đại số Tổng tiền tố (*Prefix Sum*):**  
  Gọi $P[i] = \sum_{t=0}^{i} \text{nums}[t]$ là tổng tiền tố tính đến chỉ số $i$ (với quy ước tiền tố rỗng ban đầu $P[-1] = 0$). Tổng của mảng con liên tiếp `nums[j .. i]` ($0 \le j \le i$) bằng $k$ khi và chỉ khi:
  $$P[i] - P[j - 1] = k \iff P[j - 1] = P[i] - k$$
- Như vậy, khi đang đứng tại vị trí $i$ với tổng tích lũy hiện tại `curr_sum` ($= P[i]$), số lượng mảng con kết thúc tại $i$ có tổng bằng $k$ **chính bằng số lần giá trị tổng tiền tố `curr_sum - k` đã từng xuất hiện trước đó**!
- Ta khởi tạo bảng băm tần suất `prefix_counts = {0: 1}` (đại diện cho tiền tố rỗng $P[-1] = 0$, giúp đếm chính xác các mảng con bắt đầu ngay từ chỉ số $0$ khi `curr_sum == k`).

```python
def subarraySum(nums: list[int], k: int) -> int:
    # Khởi tạo {0: 1} đại diện cho tổng tiền tố rỗng trước chỉ số 0
    prefix_counts: dict[int, int] = {0: 1}
    curr_sum = 0
    total_subarrays = 0

    for num in nums:
        curr_sum += num
        # Cộng số lượng tiền tố trước đó có tổng bằng (curr_sum - k)
        total_subarrays += prefix_counts.get(curr_sum - k, 0)
        # Ghi nhận tổng tiền tố hiện tại vào bảng băm
        prefix_counts[curr_sum] = prefix_counts.get(curr_sum, 0) + 1

    return total_subarrays
```

- **Độ phức tạp thời gian:** $T(n) = O(n)$ kỳ vọng (giảm từ $O(n^2)$ xuống đúng 1 lượt duyệt).
- **Bộ nhớ phụ:** $S(n) = O(n)$ lưu tối đa $n + 1$ giá trị tổng tiền tố phân biệt trong bảng băm.

</details>

---

## Bài 09. Dãy Số Nguyên Liên tiếp Dài nhất (Longest Consecutive Sequence)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 128 | GfG: Longest Consecutive Subsequence
- **Đường dẫn thực hành:** [LeetCode #128](https://leetcode.com/problems/longest-consecutive-sequence/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/longest-consecutive-subsequence2449/1)

### Mô tả bài toán
Cho một mảng số nguyên chưa được sắp xếp `nums`, hãy tìm độ dài của dãy các số nguyên liên tiếp dài nhất (ví dụ `[1, 2, 3, 4]`) có thể trích xuất được từ mảng (các phần tử không cần nằm cạnh nhau trong mảng ban đầu). **Yêu cầu bắt buộc:** Thuật toán phải chạy trong thời gian **$O(n)$** (không được dùng thuật toán sắp xếp $O(n \log n)$).

**Ví dụ:**
```text
Đầu vào: nums = [100, 4, 200, 1, 3, 2]
Đầu ra:  4  (dãy liên tiếp dài nhất là [1, 2, 3, 4] có độ dài 4)
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Chốt chặn Điểm Khởi đầu Dãy trên Hash Set)</strong></summary>

### Phân tích thuật toán & Chứng minh Độ phức tạp $O(n)$
1. Đưa toàn bộ các số vào một tập băm `num_set = set(nums)` để vừa khử trùng lặp, vừa hỗ trợ kiểm tra sự tồn tại của bất kỳ giá trị nào trong $O(1)$.
2. Nếu với mọi phần tử `num` ta đều chạy vòng lặp `while (num + 1) in num_set`, các phần tử của dãy `[1, 2, 3, ..., n]` sẽ bị đếm đi đếm lại từ `1`, từ `2`, từ `3`..., dẫn tới suy thoái $O(n^2)$!
3. **Ý tưởng đột phá:** Một số `num` chỉ là **điểm khởi đầu thực sự của một dãy liên tiếp** khi và chỉ khi **`(num - 1) not in num_set`**!
   - Nếu `(num - 1) in num_set`, ta bỏ qua ngay lập tức trong $O(1)$ vì `num` sẽ được đếm tự động khi thuật toán xuất phát từ đầu mối thật sự của dãy đó.
   - Nhờ chốt chặn này, mỗi phần tử trong `num_set` chỉ được vòng lặp `while` bên trong chạm tới **đúng tối đa $1$ lần duy nhất** trên toàn bộ quá trình thực thi! Tổng số bước kiểm tra của cả hai vòng lặp gộp lại chỉ là $\le 2n = O(n)$.

```python
def longestConsecutive(nums: list[int]) -> int:
    num_set = set(nums)
    best = 0

    for num in num_set:
        # Chỉ bắt đầu mở rộng chuỗi nếu num là phần tử nhỏ nhất (đầu chuỗi)
        if (num - 1) not in num_set:
            curr = num
            streak = 1
            while (curr + 1) in num_set:
                curr += 1
                streak += 1
            if streak > best:
                best = streak

    return best
```

- **Độ phức tạp thời gian:** $T(n) = O(n)$ kỳ vọng (mỗi phần tử chỉ được mở rộng đúng 1 lần trong vòng `while`).
- **Bộ nhớ phụ:** $S(n) = O(n)$ cho `num_set`.

</details>

---

## Bài 10. Chuỗi Con Dài nhất Không Lặp Ký tự (Longest Substring Without Repeating Characters)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 3 | GfG: Length of the longest substring
- **Đường dẫn thực hành:** [LeetCode #3](https://leetcode.com/problems/longest-substring-without-repeating-characters/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/length-of-the-longest-substring3036/1)

### Mô tả bài toán
Cho một chuỗi ký tự `s`, hãy tìm độ dài của **chuỗi con liên tiếp (*substring*)** dài nhất không chứa bất kỳ ký tự nào bị lặp lại.

**Ví dụ:**
```text
Đầu vào: s = "abcabcbb" -> Đầu ra: 3 ("abc")
Đầu vào: s = "pwwkew"   -> Đầu ra: 3 ("wke")
Đầu vào: s = "abba"     -> Đầu ra: 2 ("ab" hoặc "ba")
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Cửa sổ trượt Nhảy Trực tiếp với Last-Seen Hash Map)</strong></summary>

### Phân tích thuật toán
- Duy trì cửa sổ trượt hợp lệ `[left .. right]` không chứa ký tự trùng và một bảng băm `last_seen` lưu **chỉ số xuất hiện gần nhất** của từng ký tự.
- Khi biên phải `right` gặp ký tự `ch` đã có trong `last_seen`:
  - **Cạm bẫy kinh điển với ca kiểm thử `"abba"`:** Khi `right = 3` (ký tự `'a'` thứ hai), `left` đang đứng ở vị trí `2` (sau khi nhảy qua cặp `'bb'`), trong khi `last_seen['a'] = 0 < left`. Ký tự `'a'` cũ ở vị trí `0` nằm **ngoài bên trái cửa sổ hiện tại**, nên ta tuyệt đối **không được kéo lùi `left` về `0 + 1 = 1`**!
  - Quy tắc chuẩn xác: Chỉ nhảy biên trái lên `last_seen[ch] + 1` khi **`last_seen[ch] >= left`** (tức vị trí trùng thực sự nằm bên trong cửa sổ đang xét). Nhờ bảng băm lưu chỉ số, con trỏ `left` nhảy vọt một bước duy nhất thay vì phải nhích từng ô một!

```python
def lengthOfLongestSubstring(s: str) -> int:
    last_seen: dict[str, int] = {}
    left = 0
    max_len = 0

    for right, ch in enumerate(s):
        # Chỉ dời biên trái tiến lên nếu lần xuất hiện trước của ch nằm trong cửa sổ [left..right]
        if ch in last_seen and last_seen[ch] >= left:
            left = last_seen[ch] + 1

        last_seen[ch] = right
        curr_len = right - left + 1
        if curr_len > max_len:
            max_len = curr_len

    return max_len
```

- **Độ phức tạp thời gian:** $T(n) = O(n)$ kỳ vọng (duyệt chuỗi đúng một lượt duy nhất).
- **Bộ nhớ phụ:** $S(n) = O(\min(n, \Sigma))$ với $\Sigma$ là kích thước bảng mã ký tự.

</details>

---

## Bài 11. Mảng Con Cân bằng Bit 0 và Bit 1 Dài nhất (Contiguous Array)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 525 | GfG: Largest subarray of 0's and 1's
- **Đường dẫn thực hành:** [LeetCode #525](https://leetcode.com/problems/contiguous-array/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/largest-subarray-of-0s-and-1s/1)

### Mô tả bài toán
Cho một mảng nhị phân `nums` chỉ gồm các phần tử `0` và `1`. Hãy tìm độ dài lớn nhất của một mảng con liên tiếp chứa **số lượng số `0` bằng đúng số lượng số `1`**.

**Ví dụ:**
```text
Đầu vào: nums = [0, 1, 0]                -> Đầu ra: 2 (mảng con [0, 1] hoặc [1, 0])
Đầu vào: nums = [0, 0, 1, 0, 0, 0, 1, 1] -> Đầu ra: 6 (mảng con [1, 0, 0, 0, 1, 1] từ chỉ số 2..7 gồm ba số 0 và ba số 1)
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Ánh xạ Cân bằng Tiền tố `0 -> -1, 1 -> +1`)</strong></summary>

### Phân tích thuật toán
- **Phép quy đổi thông minh:** Nếu ta quy ước mỗi bit `1` cộng `+1` và mỗi bit `0` cộng `-1` vào biến tổng cân bằng tích lũy `balance`, thì một đoạn mảng con `nums[j + 1 .. i]` có số lượng bit `0` bằng đúng số lượng bit `1` **khi và chỉ khi độ biến thiên của `balance` trên đoạn đó bằng $0$**, tức là:
  $$\text{balance}[i] = \text{balance}[j]$$
- Để **cực đại hóa độ dài** $i - j$, với mỗi mức giá trị `balance` khác nhau, bảng băm `first_seen` chỉ lưu giữ **chỉ số xuất hiện sớm nhất (nhỏ nhất)** của mức cân bằng đó (không ghi đè khi gặp lại cùng mức `balance` ở các chỉ số sau!).
- Khởi tạo `first_seen = {0: -1}` biểu diễn trạng thái cân bằng $0$ ngay tại vị trí trước phần tử đầu tiên (chỉ số `-1`), giúp công thức độ dài $i - (-1) = i + 1$ luôn chính xác cho các tiền tố cân bằng từ đầu mảng.

```python
def findMaxLength(nums: list[int]) -> int:
    # Lưu chỉ số xuất hiện ĐẦU TIÊN của mỗi giá trị cân bằng; mức 0 khởi đầu tại -1
    first_seen: dict[int, int] = {0: -1}
    balance = 0
    max_len = 0

    for i, bit in enumerate(nums):
        balance += 1 if bit == 1 else -1
        if balance in first_seen:
            curr_len = i - first_seen[balance]
            if curr_len > max_len:
                max_len = curr_len
        else:
            # Chỉ ghi nhận lần xuất hiện đầu tiên để cực đại hóa khoảng cách (i - j)
            first_seen[balance] = i

    return max_len
```

- **Độ phức tạp thời gian:** $T(n) = O(n)$ kỳ vọng.
- **Bộ nhớ phụ:** $S(n) = O(n)$ (giá trị `balance` nằm trong đoạn $[-n, n]$).

</details>

---

## Bài 12. Thiết kế Bộ nhớ Đệm LRU Tối ưu $O(1)$ (LRU Cache)

- **Mức độ:** 🟡 Medium
- **Mã bài:** LeetCode 146 | GfG: LRU Cache
- **Đường dẫn thực hành:** [LeetCode #146](https://leetcode.com/problems/lru-cache/) \| [GeeksforGeeks](https://www.geeksforgeeks.org/problems/lru-cache/1)

### Mô tả bài toán
Thiết kế cấu trúc dữ liệu mô phỏng **Bộ nhớ đệm Thay thế Phần tử Ít dùng Gần nhất (*Least Recently Used – LRU Cache*)** với sức chứa tối đa `capacity` dương:
1. `get(key) -> int`: Trả về giá trị gắn với `key` nếu khóa đang có trong cache (đồng thời đánh dấu `key` vừa được truy cập gần nhất), ngược lại trả về `-1`.
2. `put(key, value) -> None`: Cập nhật giá trị của `key` nếu đã tồn tại, hoặc chèn cặp `(key, value)` mới vào cache (và đánh dấu là vừa dùng gần nhất). Nếu sau khi chèn số lượng khóa vượt quá `capacity`, hãy **trục xuất (*evict*) khóa ít được sử dụng gần đây nhất**.

**Yêu cầu hiệu năng bắt buộc:** Cả hai phương thức `get` và `put` đều phải chạy trong thời gian trung bình **$O(1)$**.

**Ví dụ:**
```text
lru = LRUCache(2)
lru.put(1, 1)   # cache: [1=1] (mới -> cũ)
lru.put(2, 2)   # cache: [2=2, 1=1]
lru.get(1)      # trả về 1; khóa 1 lên đầu -> cache: [1=1, 2=2]
lru.put(3, 3)   # đầy (capacity=2) -> trục xuất LRU là khóa 2 -> cache: [3=3, 1=1]
lru.get(2)      # trả về -1 (đã bị trục xuất)
```

<details>
<summary><strong>Lời giải & Mã nguồn Python (Kiến trúc Lai: Hash Map + Doubly Linked List có Sentinel)</strong></summary>

### Phân tích Kiến trúc Kết hợp Cấu trúc Dữ liệu
Tại sao phải kết hợp đồng thời **Hash Map** và **Danh sách Liên kết Đôi (*Doubly Linked List*)**?
- Một mình **Hash Map** cho phép tra cứu khóa trong $O(1)$, nhưng không duy trì và không thể bốc một phần tử bất kỳ ở giữa đẩy lên đầu thứ tự thời gian trong $O(1)$.
- Một mình **Doubly Linked List** cho phép tháo rời một nút đã biết con trỏ (`_remove_node`), chèn nút lên đầu (`_add_to_front`, ngay sau `head` giả — vị trí *Most Recently Used*) và cắt bỏ nút già nhất ở cuối (`tail.prev`, ngay trước `tail` giả — vị trí *Least Recently Used*) hoàn toàn trong **$O(1)$**, nhưng tìm kiếm theo `key` lại tốn $O(n)$.
- **Kết hợp hoàn hảo:** Dùng bảng băm `self.cache: dict[int, _DLinkedNode]` ánh xạ trực tiếp từ `key` tới đúng đối tượng `_DLinkedNode` trên Doubly Linked List!
- **Chi tiết sống còn:** Mỗi nút `_DLinkedNode` bắt buộc phải lưu cả thuộc tính **`node.key`** (không chỉ `node.val`), bởi khi trục xuất nút già nhất `lru_node = self.tail.prev`, ta cần biết `lru_node.key` để xóa đồng bộ `del self.cache[lru_node.key]` trong $O(1)$!

```python
class _DLinkedNode:
    __slots__ = ("key", "val", "prev", "next")

    def __init__(self, key: int = 0, val: int = 0) -> None:
        self.key = key
        self.val = val
        self.prev: _DLinkedNode | None = None
        self.next: _DLinkedNode | None = None


class LRUCache:
    """Bộ nhớ đệm LRU chuẩn công nghiệp: Hash Map + Doubly Linked List với 2 Sentinel Nodes."""

    def __init__(self, capacity: int) -> None:
        self.capacity = capacity
        self.cache: dict[int, _DLinkedNode] = {}

        # Hai nút lính canh cố định: head (phía mới nhất - MRU) & tail (phía cũ nhất - LRU)
        self.head = _DLinkedNode()
        self.tail = _DLinkedNode()
        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove_node(self, node: _DLinkedNode) -> None:
        """Tháo một nút đã biết tham chiếu khỏi Doubly Linked List trong O(1)."""
        prev_node = node.prev
        next_node = node.next
        prev_node.next = next_node
        next_node.prev = prev_node

    def _add_to_front(self, node: _DLinkedNode) -> None:
        """Chèn nút ngay sau dummy head (đánh dấu vừa sử dụng gần nhất - MRU) trong O(1)."""
        first = self.head.next
        node.prev = self.head
        node.next = first
        self.head.next = node
        first.prev = node

    def _move_to_front(self, node: _DLinkedNode) -> None:
        """Đưa một nút hiện hữu lên vị trí MRU đầu danh sách trong O(1)."""
        self._remove_node(node)
        self._add_to_front(node)

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        node = self.cache[key]
        self._move_to_front(node)
        return node.val

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            node = self.cache[key]
            node.val = value
            self._move_to_front(node)
            return

        new_node = _DLinkedNode(key, value)
        self.cache[key] = new_node
        self._add_to_front(new_node)

        if len(self.cache) > self.capacity:
            # Trục xuất phần tử ít dùng gần nhất nằm ngay trước dummy tail
            lru_node = self.tail.prev
            self._remove_node(lru_node)
            del self.cache[lru_node.key]
```

- **Độ phức tạp thời gian:** Cả `get(key)` và `put(key, value)` đều đạt **$O(1)$ kỳ vọng** (mọi thao tác nối con trỏ danh sách đôi là $O(1)$ chặt, cộng 1–2 phép truy cập bảng băm $O(1)$).
- **Không gian bộ nhớ:** $S(\text{capacity}) = O(\text{capacity})$ cho tối đa `capacity` bản ghi trong bảng băm và `capacity + 2` nút danh sách liên kết đôi.

</details>

---

> © 2026 TS. Vũ Đức Minh – Khoa Khoa học Dữ liệu & Trí tuệ Nhân tạo, Trường Đại học Kinh tế Quốc dân (NEU).
