# Bài giảng: Hàm Băm, Bảng Băm và Xử lý Xung đột (Hash Functions, Hash Tables & Collision Resolution)

**Cập nhật lần cuối:** 19 tháng 12 năm 2026

> **Học phần:** Cấu trúc dữ liệu và Giải thuật với Python (DSAI1002)  
> **Giảng viên:** TS. Vũ Đức Minh (`minhvd@neu.edu.vn`)  
> **Đơn vị:** Khoa Khoa học Dữ liệu & Trí tuệ Nhân tạo – Trường Đại học Kinh tế Quốc dân (NEU)

---

## 1. Mục tiêu Học tập & Kiểu Dữ liệu Trừu tượng Ánh xạ / Từ điển (Map / Dictionary ADT)

### 1.1. Mục tiêu học tập (Learning Objectives)

Sau khi hoàn thành bài giảng này, sinh viên có khả năng:

- Phát biểu chính xác đặc tả của **Kiểu dữ liệu trừu tượng Ánh xạ / Từ điển (*Map / Dictionary ADT*)** và phân tích giới hạn của các cấu trúc sơ cấp (danh sách không sắp thứ tự, mảng sắp xếp, cây tìm kiếm nhị phân tự cân bằng và bảng địa chỉ trực tiếp).
- Phân rã **hàm băm (*hash function*)** thành quy trình hai giai đoạn chuẩn — **ánh xạ mã băm (*hash code map*)** $h_1: U \to \mathbb{Z}$ và **ánh xạ nén (*compression map*)** $h_2: \mathbb{Z} \to \{0, \dots, m-1\}$ — đồng thời cài đặt được **Hàm băm đa thức cuốn theo Quy tắc Horner (*Polynomial Rolling Hash via Horner's Rule*)**, phương pháp **Chia lấy dư (*Division Method*)** và **MAD (*Multiply-Add-and-Divide*)**.
- Giải thích **hợp đồng băm (*hashability contract*)** giữa `__hash__` và `__eq__` trong Python và chứng minh vì sao các đối tượng khả biến (*mutable objects* như `list`, `dict`, `set`) không thể làm khóa (*key*) của bảng băm.
- Vận dụng **Nguyên lý Chuồng bồ câu (*Pigeonhole Principle*)** và **Nghịch lý Ngày sinh (*Birthday Paradox*)** để định lượng tính tất yếu của xung đột (*collision*) và ý nghĩa của **hệ số tải (*load factor*)** $\alpha = n / m$.
- Thiết kế, mô phỏng và cài đặt hoàn chỉnh chiến lược **Nối kết riêng biệt (*Separate Chaining*)** từ đầu bằng Python, chứng minh độ phức tạp kỳ vọng $O(1 + \alpha)$ dưới **Giả thiết Băm Đồng nhất Đơn giản (*Simple Uniform Hashing Assumption – SUHA*)**.
- Thiết kế, mô phỏng và cài đặt các kỹ thuật **Địa chỉ mở (*Open Addressing*)** gồm **Dò tuyến tính (*Linear Probing*)**, **Dò bậc hai (*Quadratic Probing*)** và **Băm kép (*Double Hashing*)**; phân tích hiện tượng **gom cụm sơ cấp / thứ cấp (*primary / secondary clustering*)** và cơ chế **Xóa lười bằng lính canh bia mộ (*Lazy Deletion với `_TOMBSTONE`*)**.
- Chứng minh độ phức tạp **khấu hao $O(1)$ (*amortized $O(1)$*)** khi **băm lại động (*dynamic rehashing*)** và giải thích kiến trúc hai mảng nén hiện đại của kiểu `dict` trong CPython (Python 3.6+).
- Xây dựng hệ thống thực tế trong Tài chính số & Thương mại điện tử: **Bộ lọc chống thanh toán trùng lặp thời gian thực & Bộ tổng hợp rủi ro gian lận theo cửa sổ trượt (*Real-Time Duplicate Payment Deduplicator & Rolling-Window Fraud Velocity Aggregator*)**.

---

### 1.2. Kiểu Dữ liệu Trừu tượng Ánh xạ / Từ điển (Map / Dictionary ADT)

Trong phần lớn các hệ thống phần mềm thực tế, ta không truy xuất dữ liệu theo chỉ số nguyên tuần tự $0, 1, \dots, n-1$, mà tra cứu thông qua một **khóa định danh duy nhất (*unique key*)** $k$ thuộc không gian khóa $U$:

- Hệ thống sổ cái ngân hàng: `so_tai_khoan -> ThongTinSoDu`
- Danh mục thương mại điện tử: `ma_SKU -> BanGhiSanPham`
- Hệ thống phân giải tên miền (DNS): `ten_mien -> dia_chi_IP`
- Bảng ký hiệu trình biên dịch (*Symbol Table*): `ten_bien -> KieuVaDiaChi`

Một **Map** (còn gọi là **Dictionary** hoặc **Associative Container** — cấu trúc lưu trữ kết hợp) quản lý tập hợp động $M$ gồm các cặp khóa–giá trị $(k, v)$ với các khóa **đôi một phân biệt**, hỗ trợ 4 thao tác cốt lõi:

| Thao tác ADT | Cú pháp `dict` trong Python | Ngữ nghĩa (Semantics) |
| :--- | :--- | :--- |
| `put(k, v)` | `M[k] = v` | Chèn cặp $(k, v)$ vào $M$; nếu khóa $k$ đã tồn tại thì ghi đè (*overwrite*) giá trị cũ bằng $v$. |
| `get(k)` | `M[k]` / `M.get(k)` | Trả về giá trị $v$ gắn với khóa $k$ (ném `KeyError` hoặc trả về giá trị mặc định nếu không tìm thấy). |
| `remove(k)` | `del M[k]` / `M.pop(k)` | Xóa cặp có khóa $k$ khỏi $M$ và trả về giá trị tương ứng (ném `KeyError` nếu $k \notin M$). |
| `contains(k)` | `k in M` | Trả về `True` nếu khóa $k$ đang có mặt trong $M$, ngược lại trả về `False`. |

Các thao tác bổ trợ gồm `len(M)` (trả về số lượng phần tử hiện chứa $n$), `is_empty()`, và duyệt qua các tập `keys()`, `values()`, `items()`.

---

### 1.3. Hạn chế của các Cấu trúc Dữ liệu Cơ bản & Động lực cho Bảng Băm

Trước khi xây dựng bảng băm, hãy đánh giá hiệu năng của các cấu trúc dữ liệu đã học khi dùng để cài đặt Map ADT chứa $n$ phần tử với khóa lấy từ vũ trụ khóa $U$:

1. **Danh sách không sắp thứ tự (*Unsorted List / Array* chứa các cặp `(k, v)`):**
   - Tìm kiếm (`get`, `contains`) và xóa (`remove`) buộc phải duyệt tuần tự tối đa $n$ phần tử $\implies$ tốn $\Theta(n)$ ở trường hợp xấu nhất.
   - Ngay cả thao tác chèn `put(k, v)` cũng tốn $O(n)$ vì phải quét toàn bộ danh sách để kiểm tra xem khóa $k$ đã tồn tại hay chưa nhằm đảm bảo tính duy nhất của khóa!

2. **Mảng đã sắp xếp theo khóa (*Sorted Array*):**
   - Tìm kiếm nhị phân (*Binary Search*) giúp giảm `get(k)` và `contains(k)` xuống $O(\log n)$ (đòi hỏi khóa phải có quan hệ thứ tự toàn phần $<$).
   - Tuy nhiên, `put(k, v)` và `remove(k)` phải dịch chuyển (*shift*) tới $n$ phần tử trong bộ nhớ liên tiếp để duy trì thứ tự $\implies$ vẫn tốn $O(n)$.

3. **Cây Tìm kiếm Nhị phân Tự cân bằng (*Balanced BST*: Cây AVL / Cây Đỏ-Đen):**
   - Đảm bảo độ phức tạp $O(\log n)$ trong trường hợp xấu nhất cho cả `get`, `put`, `remove` và hỗ trợ tự nhiên các truy vấn có thứ tự (`min`, `max`, tìm kiếm theo khoảng `[k1, k2]`).
   - Giới hạn: Bắt buộc các khóa phải so sánh lớn-nhỏ được với nhau ($k_1 < k_2$), tốn bộ nhớ lưu con trỏ ở mỗi nút và phải nhảy qua $\Theta(\log n)$ địa chỉ bộ nhớ rời rạc (kém thân thiện với bộ nhớ đệm CPU — *poor cache locality*). Với các bài toán chỉ cần tra cứu khớp chính xác (*exact-match lookup*), liệu ta có thể vượt qua ngưỡng $O(\log n)$ để đạt tới **$O(1)$**?

4. **Bảng Địa chỉ Trực tiếp (*Direct-Address Table – DAT*):**
   - Giả sử mọi khóa đều là số nguyên nhỏ thuộc vũ trụ hữu hạn $U = \{0, 1, \dots, |U|-1\}$. Ta cấp phát một mảng tĩnh `T[0 .. |U|-1]` kích thước $|U|$ và lưu trực tiếp cặp $(k, v)$ tại ô nhớ `T[k]`.
   - Khi đó, `get(k)`, `put(k, v)`, `remove(k)` và `contains(k)` đều đạt **$O(1)$ tuyệt đối trong trường hợp xấu nhất** chỉ bằng một phép truy cập chỉ số mảng!
   - **Hai nhược điểm chí mạng của Bảng Địa chỉ Trực tiếp:**
     - **Lãng phí bộ nhớ khổng lồ $\Theta(|U|)$:** Nếu khóa là số Căn cước công dân 12 chữ số ($|U| = 10^{12}$) hoặc mã giao dịch 64-bit ($|U| = 2^{64} \approx 1.84 \times 10^{19}$), việc cấp phát mảng kích thước $|U|$ đòi hỏi hàng Terabyte đến Exabyte RAM dù hệ thống thực tế chỉ lưu $n = 10{,}000$ khách hàng đang hoạt động!
     - **Không hỗ trợ khóa phi số nguyên:** Chuỗi ký tự (`"CUST-2026-VN"`), bộ giá trị (`tuple`) hay đối tượng nghiệp vụ không thể dùng trực tiếp làm chỉ số mảng.

| Cấu trúc cài đặt Map ADT | `get(k)` | `put(k, v)` | `remove(k)` | Không gian nhớ | Yêu cầu đối với Khóa $k$ |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Mảng / DSLK không sắp xếp | $O(n)$ | $O(n)$* | $O(n)$ | $\Theta(n)$ | Phép so sánh bằng (`==`) |
| Mảng sắp xếp (Binary Search) | $O(\log n)$ | $O(n)$ | $O(n)$ | $\Theta(n)$ | Thứ tự toàn phần (`<`) |
| Cây BST cân bằng (AVL / Đỏ-Đen) | $O(\log n)$ | $O(\log n)$ | $O(\log n)$ | $\Theta(n)$ | Thứ tự toàn phần (`<`) |
| Bảng Địa chỉ Trực tiếp (DAT) | $O(1)$ | $O(1)$ | $O(1)$ | $\Theta(\|U\|)$ | Số nguyên thuộc $[0, \|U\|-1]$ |
| **Bảng Băm (Kỳ vọng / Trung bình)** | **$O(1)$** | **$O(1)$**† | **$O(1)$**† | **$\Theta(n + m)$** | **Khả băm (`hash`, `==`)** |

*\*Phải quét $O(n)$ kiểm tra trùng khóa trước khi chèn. †Kỳ vọng & khấu hao khi co giãn kích thước động ($m = \Theta(n)$).*

> **Động lực cốt lõi của Kỹ thuật Băm (*Hashing*):** **Bảng băm (*Hash Table*)** kết hợp tốc độ truy xuất $O(1)$ của bảng địa chỉ trực tiếp với mức tiêu thụ bộ nhớ gọn nhẹ $\Theta(n)$ bằng cách thiết kế một hàm toán học $h: U \to \{0, 1, \dots, m-1\}$ ánh xạ các khóa bất kỳ từ không gian khổng lồ $U$ về một mảng các ngăn chứa (*bucket array*) kích thước nhỏ gọn $m = \Theta(n)$.

---

## 2. Hàm Băm: Quy trình Hai Giai đoạn (Hash Code + Compression Map)

### 2.1. Kiến trúc Hai Giai đoạn

Nếu viết một hàm băm nguyên khối biến đổi trực tiếp mọi kiểu dữ liệu (chuỗi, số thực, `tuple`, đối tượng tự định nghĩa) sang chỉ số $\{0, \dots, m-1\}$, logic biểu diễn kiểu dữ liệu sẽ bị trói chặt vào kích thước bảng hiện tại $m$. Thay vào đó, các hệ thống bảng băm chuẩn công nghiệp tách $h(k) = h_2(h_1(k))$ thành **quy trình hai giai đoạn độc lập (*two-stage pipeline*)**:

```text
    Khóa bất kỳ k in U           Mã băm nguyên z in Z        Chỉ số ngăn i in [0, m-1]
+----------------------+   h1: Hash Code   +-----------+   h2: Compression   +---------+
|  "TX-2026-NEU-9981"  | ----------------> | 841902371 | ------------------> |   i=4   |
|  ("VCB", 100245)     |  (Phụ thuộc kiểu  |  -9283741 |  (Phụ thuộc bảng,   |   i=11  |
|  3.141592653589793   |   dữ liệu, độc    | 329481723 |   phụ thuộc m)      |   i=0   |
+----------------------+   lập với m)      +-----------+                     +---------+
```

1. **Giai đoạn 1 — Ánh xạ Mã băm (*Hash Code Map*, $h_1: U \to \mathbb{Z}$):** Chuyển đổi khóa $k$ thuộc bất kỳ kiểu dữ liệu khả băm nào thành một số nguyên $z$ (có thể âm hoặc dương), hoàn toàn độc lập với kích thước bảng $m$. Trong Python, giai đoạn này do hàm tích hợp `hash(k)` (gọi tới `k.__hash__()`) đảm nhiệm.
2. **Giai đoạn 2 — Hàm Nén (*Compression Map*, $h_2: \mathbb{Z} \to \{0, 1, \dots, m-1\}$):** Thu gọn số nguyên $z$ về một chỉ số hợp lệ nằm trong phạm vi mảng ngăn chứa `table[0 .. m-1]`.

---

### 2.2. Giai đoạn 1: Các Kỹ thuật Tạo Mã băm ($h_1$)

#### (a) Ép kiểu số nguyên trực tiếp (*Integer Cast & Bit Reinterpretation*)
Với các kiểu nguyên thủy có biểu diễn bit nằm gọn trong một từ máy (*machine word* 64-bit) như `bool`, `int` nhỏ, mã Unicode của ký tự (`ord(c)`), hoặc mẫu bit IEEE-754 của số thực `float`, ta có thể dùng trực tiếp giá trị số nguyên đó làm mã băm ($h_1(x) = x$).

#### (b) Tổng thành phần (*Component Sum*) — Vì sao xảy ra Xung đột Đảo chữ (*Anagram Collisions*)?
Với đối tượng gồm nhiều phần tử hoặc chuỗi ký tự $s = c_0 c_1 \dots c_{L-1}$ độ dài $L$, cách tiếp cận ngây thơ là cộng mã số nguyên của từng ký tự:

$$h_1(s) = \sum_{i=0}^{L-1} \operatorname{ord}(c_i)$$

Dù đơn giản và chạy trong $O(L)$, phương pháp cộng thành phần mắc **hai khuyết điểm nghiêm trọng**:
1. **Bất biến với thứ tự — Xung đột đảo chữ (*Anagram Collisions*):** Phép cộng có tính giao hoán ($a + b = b + a$), dẫn đến mọi hoán vị của cùng một tập ký tự đều sinh ra **cùng một mã băm duy nhất**! Ví dụ: `"stop"`, `"tops"`, `"pots"` và `"spot"` đều cho tổng $115 + 116 + 111 + 112 = 454$. Tương tự, hai giao dịch chuyển khoản ngược chiều `("USER_A", "USER_B")` và `("USER_B", "USER_A")` sẽ va chạm 100% nếu chỉ lấy tổng mã băm các thành phần.
2. **Phổ giá trị bị co cụm hẹp:** Một chuỗi mã chứng khoán 8 ký tự in hoa (`'A'=65` đến `'Z'=90`) chỉ có thể tạo ra tổng nằm trong đoạn $[520, 720]$ — tức chỉ phủ tối đa $201$ giá trị dù bảng băm có tới $m = 100{,}000$ ngăn chứa!

#### (c) Hàm băm Đa thức Cuốn (*Polynomial Rolling Hash*) & Quy tắc Horner (*Horner's Rule*)
Để đưa **thông tin vị trí** của từng thành phần vào mã băm, ta xem chuỗi $s = c_0 c_1 \dots c_{L-1}$ như các hệ số của một đa thức tính tại cơ số nguyên $a \notin \{0, 1\}$ (thực nghiệm thường chọn các số nguyên tố $a \in \{31, 33, 37, 41, 257\}$):

$$h_1(s) = c_0 a^{L-1} + c_1 a^{L-2} + \dots + c_{L-2} a + c_{L-1} = \sum_{i=0}^{L-1} c_i \, a^{L-1-i}$$

Nếu tính riêng rẽ từng lũy thừa $a^{L-1-i}$, thuật toán có thể tốn $O(L^2)$ phép nhân, đồng thời số nguyên lớn trong Python sẽ phình ra hàng nghìn chữ số với chuỗi dài. Thay vào đó, ta đặt nhân tử chung lồng nhau theo **Quy tắc Horner (*Horner's Rule*)** kết hợp lấy dư theo một số nguyên tố Mersenne lớn $M = 2^{61} - 1$:

$$h_1(s) = \Big(\cdots\big((c_0 \cdot a + c_1) \cdot a + c_2\big)\cdots\Big) \cdot a + c_{L-1} \pmod{M}$$

Quy tắc Horner tính toàn bộ mã băm trong **thời gian chính xác $\Theta(L)$** với đúng **1 phép nhân và 1 phép cộng cho mỗi ký tự**, đồng thời cho phép trượt cửa sổ trong $O(1)$ (nền tảng của thuật toán tìm kiếm xâu con **Rabin–Karp**!).

```python
def component_sum_hash(s: str) -> int:
    """Tổng mã Unicode ngây thơ: O(L) nhưng mù thứ tự ký tự (xung đột đảo chữ)."""
    return sum(ord(ch) for ch in s)


def polynomial_rolling_hash(s: str, base: int = 31, mod: int = (1 << 61) - 1) -> int:
    """
    Tính sum_{i=0}^{L-1} ord(s[i]) * base^(L-1-i) mod M trong thời gian O(L)
    bằng Quy tắc Horner (Horner's Rule). Triệt tiêu xung đột đảo chữ (anagrams).
    """
    h = 0
    for ch in s:
        h = (h * base + ord(ch)) % mod
    return h


anagrams = ["stop", "tops", "pots", "spot"]
for word in anagrams:
    print(f"{word!r:6s} -> sum={component_sum_hash(word)}, poly={polynomial_rolling_hash(word)}")
# Kết quả:
# 'stop' -> sum=454, poly=3540994
# 'tops' -> sum=454, poly=3566014
# 'pots' -> sum=454, poly=3446974
# 'spot' -> sum=454, poly=3537154
```

---

### 2.3. Giai đoạn 2: Các Hàm Nén ($h_2$ — Compression Functions)

Sau khi thu được số nguyên $z = h_1(k) \in \mathbb{Z}$, hàm nén ánh xạ $z$ về chỉ số mảng $\{0, 1, \dots, m-1\}$.

#### (a) Phương pháp Chia lấy dư (*Division Method*)
$$h_2(z) = z \bmod m$$

*(Lưu ý kỹ thuật: Trong Python, phép toán `z % m` với `m > 0` luôn trả về kết quả không âm trong đoạn `[0, m - 1]` ngay cả khi `z < 0`, ví dụ `-10 % 7 == 4`. Ngược lại, trong C/C++/Java phép `%` có thể trả về số âm nên phải viết `((z % m) + m) % m`.)*

Vì sao việc chọn kích thước bảng $m$ quyết định sống còn đến tỷ lệ xung đột?
- **Bẫy 1 — Chọn $m = 2^p$ (Lũy thừa của 2):** Phép chia `z % (2**p)` thực chất chỉ trích xuất đúng **$p$ bit thấp nhất** của $z$ (`z & (2**p - 1)`) và vứt bỏ hoàn toàn $64 - p$ bit bậc cao! Mọi cặp khóa có cùng $p$ bit cuối đều va chạm chắc chắn 100%.
- **Bẫy 2 — Hiện tượng Gom cụm do Ước chung (*Common-Factor Clustering*, $\gcd(r, m) = d > 1$):** Dữ liệu thực tế rất hay tuân theo cấp số cộng có bước nhảy $r$ (ví dụ: địa chỉ bộ nhớ căn lề bội của 8, hoặc mã hóa đơn tự tăng bội của $10$). Nếu khóa có dạng $z = 10k$ và ta chọn $m = 100$, vì $\gcd(10, 100) = 10$, mọi khóa chỉ có thể rơi vào 10 ngăn $\{0, 10, 20, \dots, 90\}$ — bỏ trống vĩnh viễn **$90\%$ bảng băm** và làm mật độ xung đột tăng gấp $10$ lần!
- **Nguyên tắc vàng cho Phương pháp Chia:** Chọn $m$ là một **số nguyên tố không nằm gần lũy thừa của 2 hoặc 10** (ví dụ: $m = 101, 1009, 10007$). Khi $m$ nguyên tố, $\gcd(r, m) = 1$ với mọi bước nhảy $r$ không chia hết cho $m$, giúp dữ liệu trải đều trên toàn bộ $m$ ngăn.

#### (b) Phương pháp MAD (*Multiply-Add-and-Divide*)
Ngay cả khi $m$ là số nguyên tố, nếu tập khóa đầu vào vô tình có quy luật $z \in \{m, 2m, 3m, \dots\}$ thì phép chia đơn thuần vẫn dồn toàn bộ vào ngăn $0$. Phương pháp **Nhân–Cộng–Chia (*MAD — Multiply-Add-and-Divide*)** phá vỡ mọi quy luật tuyến tính trước khi lấy dư theo $m$:

$$h_2(z) = \big[(a \cdot z + b) \bmod p\big] \bmod m$$

trong đó:
- $p$ là một số nguyên tố lớn hơn hẳn $m$ (thường chọn số nguyên tố lớn cố định như $10^9 + 7$ hoặc $2^{61} - 1$),
- $a \in \{1, 2, \dots, p-1\}$ là hệ số nhân ngẫu nhiên khác $0$, và
- $b \in \{0, 1, \dots, p-1\}$ là độ lệch cộng ngẫu nhiên được chọn một lần khi khởi tạo bảng băm.

Khi cặp $(a, b)$ được chọn ngẫu nhiên đồng nhất lúc tạo bảng, họ hàm MAD tạo thành một **Họ Băm Phổ quát bậc 2 (*2-Universal Hash Family*)**: với hai mã băm phân biệt bất kỳ $z_1 \neq z_2 \pmod p$, xác suất xảy ra va chạm tính trên lựa chọn ngẫu nhiên của $(a, b)$ luôn bị chặn bởi:

$$\Pr_{a, b}\big[h_2(z_1) = h_2(z_2)\big] \le \frac{1}{m}$$

Nhờ đó, bảng băm đảm bảo thời gian kỳ vọng $O(1)$ **ngay cả khi dữ liệu đầu vào bị cố tình chọn lựa bất lợi (*adversarial inputs*)**!

---

### 2.4. Tiêu chuẩn của Hàm Băm Tốt & Hợp đồng Khả băm trong Python

Một hàm băm $h(k)$ đạt chuẩn kỹ thuật phải thỏa mãn 3 tính chất:
1. **Tính tất định (*Deterministic*):** Trong cùng một phiên hoạt động của bảng băm, hai khóa bằng nhau bắt buộc phải sinh ra cùng một chỉ số ngăn ($k_1 = k_2 \implies h(k_1) = h(k_2)$).
2. **Phân phối đồng đều (*Uniform Distribution / Avalanche Effect*):** Một thay đổi rất nhỏ ở khóa đầu vào (như `"ACC-1001"` và `"ACC-1002"`) phải phân tán kết quả ngẫu nhiên, đồng đều trên toàn miền $\{0, \dots, m-1\}$.
3. **Tính toán nhanh (*Fast $O(1)$ Computation*):** Thời gian tính $h(k)$ phải đạt $O(1)$ với khóa kích thước cố định (hoặc $O(L)$ tuyến tính theo độ dài $L$ của chuỗi), không trở thành nút thắt cổ chai khi tra cứu.

#### Hợp đồng Bất biến giữa `__hash__` và `__eq__` trong Python
Trong Python, mọi đối tượng dùng làm khóa của `dict` hoặc phần tử của `set` bắt buộc phải tuân thủ **Hợp đồng Khả băm (*Hashability Contract*)**:

> **Tiên đề Bất biến:** Nếu `x == y` là `True` thì `hash(x) == hash(y)` **BẮT BUỘC** phải là `True`.
>
> *(Hệ quả phản đảo: Nếu `hash(x) != hash(y)` thì chắc chắn `x != y`, giúp loại trừ nhanh. Ngược lại, `hash(x) == hash(y)` **không** suy ra `x == y` — đó chính là hiện tượng xung đột băm và Python sẽ gọi tiếp `x == y` để phân xử!)*

Ví dụ kinh điển trong Python: vì `1 == 1.0 == True`, Python thiết kế `hash(1) == hash(1.0) == hash(True) == 1`. Do đó, biểu thức `{1: "a", 1.0: "b", True: "c"}` tạo ra một `dict` chỉ có duy nhất **1 phần tử**: `{1: "c"}`!

#### Vì sao các Đối tượng Khả biến (`list`, `dict`, `set`) Không thể Băm (*Unhashable*)?
Khi chạy `{[1, 2]: "gia_tri"}` trong Python, trình thông dịch lập tức báo lỗi `TypeError: unhashable type: 'list'` (do `list.__hash__` được gán bằng `None`). Lý do là gì?

Giả sử Python cho phép dùng một danh sách khả biến `k = [10, 20]` làm khóa trong bảng băm kích thước $m = 11$, và ban đầu $h([10, 20]) = 3$ nên cặp dữ liệu được đặt vào ngăn số `3`. Sau đó, lập trình viên thay đổi nội dung tại chỗ `k.append(30)` khiến mã băm mới đổi thành $h([10, 20, 30]) = 8$:
1. Khi tra cứu `M[k]`, bảng băm tìm ở ngăn số `8`, không thấy phần tử nào và ném lỗi `KeyError` dù đối tượng `k` vẫn đang nằm trong bảng!
2. Ngay cả khi tìm khóa `[10, 20]` ở ngăn số `3`, phép so sánh `==` cũng thất bại vì đối tượng lưu tại đó đã bị biến thành `[10, 20, 30]`. Toàn bộ bất biến cấu trúc của bảng băm bị phá hủy hoàn toàn!

Vì vậy, **chỉ các đối tượng bất biến về mặt logic (*immutable*)** (`int`, `float`, `str`, `bytes`, `frozenset`, `tuple` chỉ chứa các phần tử khả băm, hoặc lớp tự định nghĩa có trạng thái khóa bất biến) mới được phép cài đặt `__hash__`.

> **Góc Bảo mật (`PYTHONHASHSEED` & Chống Tấn công Hash-Flooding DoS):** Từ Python 3.3 (PEP 456), CPython băm chuỗi `str` và `bytes` bằng thuật toán mật mã **SipHash-2-4** khởi tạo cùng một khóa bí mật ngẫu nhiên riêng cho từng tiến trình. Nếu hàm băm cố định giữa mọi lần chạy, kẻ tấn công có thể gửi hàng chục nghìn tham số HTTP POST được tính toán trước để cùng va chạm vào đúng 1 ngăn, làm thời gian nạp `dict` của máy chủ web suy biến từ $O(n)$ thành $O(n^2)$ và gây treo CPU! Nhờ muối ngẫu nhiên (*random seed*), `hash("NEU")` luôn cố định *bên trong* một lần chạy Python nhưng chủ đích thay đổi *giữa* các lần khởi động tiến trình khác nhau.

```python
class TransactionKey:
    """Khóa phức hợp bất biến tuân thủ nghiêm ngặt hợp đồng __eq__ và __hash__."""

    def __init__(self, bank_code: str, tx_id: int) -> None:
        # Lưu dữ liệu đã chuẩn hóa vào thuộc tính private chỉ đọc (read-only)
        self._bank_code: str = bank_code.strip().upper()
        self._tx_id: int = int(tx_id)

    @property
    def bank_code(self) -> str:
        return self._bank_code

    @property
    def tx_id(self) -> int:
        return self._tx_id

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, TransactionKey):
            return NotImplemented
        return (self._bank_code, self._tx_id) == (other._bank_code, other._tx_id)

    def __hash__(self) -> int:
        # Băm trên tuple chứa ĐÚNG các trường tham gia vào __eq__!
        return hash((self._bank_code, self._tx_id))

    def __repr__(self) -> str:
        return f"TransactionKey({self._bank_code!r}, {self._tx_id})"


k1 = TransactionKey("vcb", 100245)
k2 = TransactionKey("VCB", 100245)
ledger = {k1: "DA_DOI_SOAT"}
assert k1 == k2 and hash(k1) == hash(k2)
assert ledger[k2] == "DA_DOI_SOAT"
```

---

## 3. Xung đột (Collisions) & Hệ số Tải ($\alpha = n / m$)

### 3.1. Nguyên lý Chuồng bồ câu & Nghịch lý Ngày sinh

**Xung đột (*Collision*)** xảy ra khi hai khóa phân biệt $k_1 \neq k_2$ cùng ánh xạ vào một ngăn chứa duy nhất:

$$k_1 \neq k_2 \quad \text{nhưng} \quad h(k_1) = h(k_2)$$

Liệu ta có thể thiết kế một hàm băm "hoàn hảo" không bao giờ va chạm? Ngoại trừ trường hợp tập khóa tĩnh đã biết trước toàn bộ tại thời điểm biên dịch (*Static Perfect Hashing*), với dữ liệu động câu trả lời về mặt toán học là **KHÔNG THỂ**, xuất phát từ hai định lý nền tảng:

1. **Nguyên lý Chuồng bồ câu (*Pigeonhole Principle* / Nguyên lý Dirichlet):** Vì không gian khóa tiềm năng $|U|$ (chẳng hạn tập mọi chuỗi ký tự UTF-8) lớn hơn gấp bội số lượng ngăn $m$ ($|U| \gg m$), chắc chắn tồn tại ít nhất $\lceil |U| / m \rceil$ khóa khác nhau cùng rơi vào một ngăn. Hơn nữa, ngay khi số phần tử thực tế $n > m$, bắt buộc có ít nhất một ngăn chứa từ 2 khóa trở lên.
2. **Trực giác từ Nghịch lý Ngày sinh (*Birthday Paradox* — Va chạm xuất hiện rất sớm ngay khi $n \ll m$!):** Ngay cả khi bảng băm còn trống phần lớn và hàm băm phân phối ngẫu nhiên đồng đều lý tưởng, xác suất xuất hiện *ít nhất một xung đột* tăng nhanh theo hàm bậc hai của $n$:

$$P(\text{có ít nhất 1 xung đột}) = 1 - \prod_{i=0}^{n-1} \left(1 - \frac{i}{m}\right) \approx 1 - \exp\!\left(-\frac{n(n-1)}{2m}\right)$$

Xét bảng băm có $m = 365$ ngăn (tương tự 365 ngày trong năm):
- Chỉ mới chèn **$n = 23$ phần tử** (bảng mới đầy **$6.3\%$**!), xác suất xảy ra xung đột đã vượt ngưỡng **$50.7\%$**!
- Khi chèn **$n = 50$ phần tử** (bảng mới đầy $13.7\%$), xác suất xung đột đã lên tới **$97.0\%$**!
- Tổng quát, xung đột vượt xác suất $50\%$ ngay khi $n \approx 1.18\sqrt{m}$. Nghĩa là với một bảng băm lớn có $m = 1{,}000{,}000$ ngăn, va chạm đầu tiên thường xuất hiện ngay ở khoảng **phần tử thứ $n \approx 1{,}177$** (khi bảng mới lấp đầy chưa tới $0.12\%$!).

> **Kết luận kiến trúc:** Hàm băm tốt giúp *giảm thiểu và phân tán* xung đột chứ không thể *triệt tiêu* xung đột. Mọi bảng băm thực tế đều bắt buộc phải trang bị một **Chiến lược Xử lý Xung đột (*Collision Resolution Strategy*)** chặt chẽ.

---

### 3.2. Hệ số Tải (Load Factor $\alpha$)

Với bảng băm đang lưu trữ $n$ phần tử trên mảng gồm $m$ ngăn chứa, **hệ số tải (*load factor*)** $\alpha$ được định nghĩa là:

$$\alpha = \frac{n}{m}$$

- $\alpha$ phản ánh **số lượng phần tử trung bình trên mỗi ngăn chứa**.
- Tùy thuộc vào chiến lược xử lý xung đột:
  - Với **Nối kết riêng biệt (*Separate Chaining*)**, các phần tử va chạm được móc nối ra danh sách phụ bên ngoài nên $\alpha$ về lý thuyết có thể lớn hơn $1$ ($\alpha \ge 0$), dù thực tế ta thường giữ $\alpha \le 0.75$.
  - Với **Địa chỉ mở (*Open Addressing*)**, mọi phần tử đều nằm trực tiếp trong $m$ ô của mảng chính nên bắt buộc $n \le m$, suy ra **$0 \le \alpha \le 1$** (thực tế luôn duy trì $\alpha \le 0.50\text{--}0.66$).

---

## 4. Chiến lược Xử lý Xung đột 1 — Nối kết Riêng biệt (Separate Chaining)

### 4.1. Kiến trúc & Sơ đồ Bộ nhớ

Trong kỹ thuật **Nối kết riêng biệt (*Separate Chaining*)**, mỗi ô `buckets[i]` ($0 \le i < m$) của mảng băm không lưu trực tiếp một cặp khóa–giá trị duy nhất, mà trỏ tới một cấu trúc chứa phụ trợ (kinh điển là một **danh sách liên kết đơn/đôi**, hoặc trong Python là một `list` động nhỏ gọn) lưu toàn bộ các cặp $(k, v)$ có cùng chỉ số băm $h(k) = i$.

Ví dụ với $m = 7$, $h(k) = k \bmod 7$ khi chèn lần lượt các khóa `14, 24, 17, 9, 31, 16`:
- $14 \bmod 7 = 0$
- $24 \bmod 7 = 3$, $17 \bmod 7 = 3$, $31 \bmod 7 = 3$ (va chạm 3 phần tử cùng vào ngăn `3`!)
- $9 \bmod 7 = 2$, $16 \bmod 7 = 2$ (va chạm 2 phần tử cùng vào ngăn `2`!)

```text
Mảng Ngăn chứa (m = 7)    Các Chuỗi Va chạm Phụ trợ (n = 6, alpha = 6/7 ≈ 0.857)
+---+
| 0 | ------------------> [ (14, "V1") ] -> None
+---+
| 1 | ------------------> None   (Ngăn trống)
+---+
| 2 | ------------------> [ ( 9, "V4") ] -> [ (16, "V6") ] -> None
+---+
| 3 | ------------------> [ (24, "V2") ] -> [ (17, "V3") ] -> [ (31, "V5") ] -> None
+---+
| 4 | ------------------> None
+---+
| 5 | ------------------> None
+---+
| 6 | ------------------> None
+---+
```

Quy tắc thực thi các thao tác tại ngăn $i = h(k)$:
- **`get(k)` / `contains(k)`:** Tính $i = h(k)$, duyệt tuần tự trên chuỗi `buckets[i]` để đối chiếu `entry.key == k`. Nếu khớp thì trả về giá trị; nếu hết chuỗi thì kết luận không tồn tại.
- **`put(k, v)`:** Tính $i = h(k)$, quét chuỗi `buckets[i]`. Nếu khóa $k$ đã tồn tại thì cập nhật giá trị mới tại chỗ; nếu chưa có thì nối $(k, v)$ vào cuối chuỗi và tăng $n$ thêm 1.
- **`remove(k)`:** Tính $i = h(k)$, tìm và gỡ nút chứa khóa $k$ khỏi `buckets[i]`, giảm $n$ đi 1 (hoàn toàn không cần đánh dấu bia mộ!).

---

### 4.2. Phân tích Độ phức tạp dưới Giả thiết SUHA

Để phân tích toán học thời gian chạy trung bình, ta sử dụng **Giả thiết Băm Đồng nhất Đơn giản (*Simple Uniform Hashing Assumption – SUHA*)**: mỗi khóa $k$ bất kỳ có xác suất rơi vào mỗi ngăn trong $m$ ngăn là hoàn toàn như nhau và độc lập, tức $\Pr[h(k) = j] = \frac{1}{m}$ với mọi $j \in \{0, \dots, m-1\}$.

Gọi $N_j$ là biến ngẫu nhiên biểu thị độ dài của chuỗi tại ngăn `buckets[j]`. Vì mỗi phần tử trong $n$ phần tử rơi vào ngăn $j$ với xác suất $1/m$, theo tính chất tuyến tính của kỳ vọng:

$$\mathbb{E}[N_j] = \sum_{r=1}^{n} \frac{1}{m} = \frac{n}{m} = \alpha$$

Giả sử thời gian tính hàm băm $h(k)$ là $O(1)$:
1. **Tìm kiếm thất bại (*Unsuccessful Search*, `k not in M`):** Tốn $\Theta(1)$ tính chỉ số ngăn $j$, sau đó phải duyệt hết toàn bộ $N_j$ phần tử trong chuỗi `buckets[j]` mới khẳng định được $k$ vắng mặt. Số phép so sánh kỳ vọng $= \mathbb{E}[N_j] = \alpha \implies$ Thời gian kỳ vọng là **$\mathbf{\Theta(1 + \alpha)}$**.
2. **Tìm kiếm thành công (*Successful Search*, `k in M`):** Giả sử khóa cần tìm có khả năng là bất kỳ phần tử nào trong $n$ phần tử đang lưu. Số phần tử trung bình đứng trước nó trong cùng chuỗi có kỳ vọng bằng $\frac{n - 1}{2m} = \frac{\alpha}{2} - \frac{1}{2m}$. Cộng thêm chi phí băm $O(1)$ và phép so sánh chính khóa đó, ta thu được $1 + \frac{\alpha}{2} - \frac{1}{2m} \implies$ Thời gian kỳ vọng là **$\mathbf{\Theta(1 + \alpha)}$**.
3. **Trường hợp xấu nhất (*Worst-Case*):** Nếu toàn bộ $n$ khóa đều va chạm vào đúng 1 ngăn duy nhất, chuỗi tại ngăn đó suy biến thành danh sách dài $n$, làm `get`, `put`, `remove` tốn **$\Theta(n)$**. *(Trong thực tế, Java 8+ `HashMap` khắc phục bằng kỹ thuật **Treeification**: tự động chuyển chuỗi dài $\ge 8$ thành Cây Đỏ-Đen để chặn trần trường hợp xấu nhất ở $O(\log n)$ khi khóa so sánh được.)*

> **Hệ quả cốt lõi:** Khi ta duy trì kích thước bảng $m = \Theta(n)$ thông qua cơ chế nhân đôi bảng động sao cho $\alpha \le \alpha_{\max} = O(1)$ (ví dụ $\alpha_{\max} = 0.75$), ta có $\Theta(1 + \alpha) = \Theta(1)$: **Mọi thao tác tìm kiếm, chèn và xóa của Separate Chaining đều đạt thời gian kỳ vọng $O(1)$!**

---

### 4.3. Cài đặt Hoàn chỉnh từ Đầu bằng Python: `ChainingHashTable`

```python
import random
from typing import Any, Iterator, List, Tuple


def _is_prime(num: int) -> bool:
    if num < 2:
        return False
    if num in (2, 3):
        return True
    if num % 2 == 0 or num % 3 == 0:
        return False
    d = 5
    while d * d <= num:
        if num % d == 0 or num % (d + 2) == 0:
            return False
        d += 6
    return True


def _next_prime(at_least: int) -> int:
    candidate = max(2, at_least)
    if candidate > 2 and candidate % 2 == 0:
        candidate += 1
    while not _is_prime(candidate):
        candidate += 2 if candidate > 2 else 1
    return candidate


class ChainingHashTable:
    """Bảng băm Nối kết riêng biệt sử dụng hàm nén MAD và mở rộng kích thước nguyên tố động."""

    def __init__(
        self,
        initial_capacity: int = 11,
        max_load_factor: float = 0.75,
        seed: int = 42,
    ) -> None:
        self._m: int = _next_prime(initial_capacity)
        self._n: int = 0
        self._max_load: float = max_load_factor
        self._buckets: List[List[Tuple[Any, Any]]] = [[] for _ in range(self._m)]

        # Tham số hàm nén MAD: h2(z) = ((a * z + b) mod p) mod m
        self._p: int = 1_000_000_007
        rng = random.Random(seed)
        self._a: int = rng.randint(1, self._p - 1)
        self._b: int = rng.randint(0, self._p - 1)

    def _bucket_index(self, key: Any) -> int:
        z = hash(key)
        return ((self._a * z + self._b) % self._p) % self._m

    @property
    def load_factor(self) -> float:
        return self._n / self._m

    def __len__(self) -> int:
        return self._n

    def contains(self, key: Any) -> bool:
        idx = self._bucket_index(key)
        return any(k == key for k, _ in self._buckets[idx])

    __contains__ = contains

    def get(self, key: Any, default: Any = None) -> Any:
        idx = self._bucket_index(key)
        for k, v in self._buckets[idx]:
            if k == key:
                return v
        return default

    def __getitem__(self, key: Any) -> Any:
        idx = self._bucket_index(key)
        for k, v in self._buckets[idx]:
            if k == key:
                return v
        raise KeyError(key)

    def put(self, key: Any, value: Any) -> None:
        idx = self._bucket_index(key)
        chain = self._buckets[idx]
        for i, (k, _) in enumerate(chain):
            if k == key:
                chain[i] = (key, value)  # Ghi đè giá trị nếu khóa đã tồn tại
                return
        chain.append((key, value))
        self._n += 1
        if self.load_factor > self._max_load:
            self._resize(_next_prime(2 * self._m))

    __setitem__ = put

    def remove(self, key: Any) -> Any:
        idx = self._bucket_index(key)
        chain = self._buckets[idx]
        for i, (k, v) in enumerate(chain):
            if k == key:
                chain.pop(i)
                self._n -= 1
                return v
        raise KeyError(key)

    __delitem__ = remove

    def _resize(self, new_capacity: int) -> None:
        old_items = [(k, v) for chain in self._buckets for k, v in chain]
        self._m = new_capacity
        self._buckets = [[] for _ in range(self._m)]
        self._n = 0
        for k, v in old_items:
            self.put(k, v)

    def items(self) -> Iterator[Tuple[Any, Any]]:
        for chain in self._buckets:
            for pair in chain:
                yield pair


# Kiểm thử nhanh
cht = ChainingHashTable(initial_capacity=7)
for idx in range(25):
    cht.put(f"SKU-{idx:03d}", idx * 1000)
assert len(cht) == 25 and cht["SKU-010"] == 10000
cht["SKU-010"] = 99999
assert cht.get("SKU-010") == 99999
assert cht.remove("SKU-000") == 0 and "SKU-000" not in cht
```

---

## 5. Chiến lược Xử lý Xung đột 2 — Địa chỉ Mở (Open Addressing)

### 5.1. Nguyên lý Cốt lõi & Dãy Dò tìm (Probe Sequences)

Nối kết riêng biệt phải cấp phát thêm các danh sách/nút phụ nằm rải rác trên bộ nhớ Heap, gây tốn bộ nhớ con trỏ và dễ trượt bộ nhớ đệm CPU (*cache miss*). **Địa chỉ mở (*Open Addressing*)** loại bỏ hoàn toàn các danh sách phụ bên ngoài: **toàn bộ các cặp khóa–giá trị được lưu trực tiếp ngay bên trong các ô của mảng phẳng `slots[0 .. m-1]`** (suy ra số phần tử luôn bị chặn bởi $n \le m$, hay $\alpha \le 1$).

Khi cần chèn khóa $k$ mà ngăn gốc $h(k, 0)$ đã bị chiếm chỗ, thuật toán lần lượt kiểm tra một **dãy vị trí dò tìm (*probe sequence*)** tất định:

$$\big\langle h(k, 0),\; h(k, 1),\; h(k, 2),\; \dots,\; h(k, m-1) \big\rangle$$

với $i \in \{0, 1, \dots, m-1\}$ là **chỉ số bước dò**, tiếp tục cho tới khi tìm được ô trống hợp lệ (khi chèn) hoặc gặp đúng khóa $k$ / gặp ô trống nguyên thủy `None` (khi tra cứu). Lý tưởng nhất, dãy dò của mọi khóa $k$ phải tạo thành một hoán vị đầy đủ của $\{0, 1, \dots, m-1\}$ để không bỏ sót ô trống nào trước khi bảng thực sự đầy.

---

### 5.2. Dò Tuyến tính (Linear Probing), Gom cụm Sơ cấp & Xóa Lười (`_TOMBSTONE`)

#### (a) Công thức & Hiện tượng Gom cụm Sơ cấp (*Primary Clustering*)
Cho hàm băm cơ sở $h'(k) \in \{0, \dots, m-1\}$, **Dò tuyến tính (*Linear Probing*)** kiểm tra lần lượt các ô liền kề ngay sau ngăn gốc (quay vòng theo modulo $m$):

$$h(k, i) = \big(h'(k) + i\big) \bmod m, \qquad i = 0, 1, \dots, m-1$$

- **Ưu điểm:** **Tính cục bộ bộ nhớ đệm CPU (*CPU L1/L2 cache locality*) cực cao** — các bước dò liên tiếp `h'(k), h'(k)+1, h'(k)+2` nằm sát cạnh nhau trên cùng một dòng cache 64-byte của phần cứng!
- **Nhược điểm — Gom cụm sơ cấp (*Primary Clustering*):** Các ô đã bị chiếm có xu hướng dính liền nhau tạo thành từng dải đặc dài (*clusters*). Nếu một cụm liên tiếp đã dài $c$ ô, **bất kỳ** khóa mới nào băm rơi vào một trong $c$ ô đó (hoặc ô ngay sát đuôi cụm) đều bị trượt dài tới tận cuối cụm và nối dài cụm thành $c + 1$ với xác suất $\frac{c + 1}{m}$! Nghiêm trọng hơn, chỉ cần 1 phần tử lấp vào khe trống nằm giữa hai cụm dài $c_1$ và $c_2$, chúng lập tức sáp nhập thành một siêu cụm dài $c_1 + c_2 + 1$. Theo phân tích kinh điển của Donald Knuth, số bước dò kỳ vọng tăng vọt khi $\alpha \to 1$:

$$\mathbb{E}[\text{số bước dò thành công}] \approx \frac{1}{2}\!\left(1 + \frac{1}{1 - \alpha}\right), \qquad \mathbb{E}[\text{số bước dò thất bại}] \approx \frac{1}{2}\!\left(1 + \frac{1}{(1 - \alpha)^2}\right)$$

Khi $\alpha = 0.5$, tìm kiếm thất bại chỉ tốn trung bình $2.5$ bước dò; nhưng khi $\alpha = 0.9$, con số này vọt lên tới **$50.5$ bước dò**!

#### (b) Vì sao Xóa Ngây thơ (`None`) Làm Đứt Gãy Dãy Dò? — Cơ chế Lính canh `_TOMBSTONE`
Thao tác xóa (`remove`) trong Địa chỉ mở ẩn chứa một **cạm bẫy kinh điển**: ta **TUYỆT ĐỐI KHÔNG ĐƯỢC** gán trực tiếp ô vừa xóa về `None`!

Hãy theo dõi vết thực thi cụ thể trên bảng kích thước $m = 7$ dùng Dò tuyến tính $h(k, i) = ((k \bmod 7) + i) \bmod 7$:
1. `put(10, "A")`: $10 \bmod 7 = 3 \implies$ đặt tại `slots[3]`.
2. `put(17, "B")`: $17 \bmod 7 = 3$ (vướng `10`) $\to$ dò sang $i=1 \implies$ đặt tại `slots[4]`.
3. `put(24, "C")`: $24 \bmod 7 = 3$ (vướng) $\to 4$ (vướng) $\to$ dò sang $i=2 \implies$ đặt tại `slots[5]`.
4. Bây giờ thực hiện **`remove(17)`** tại `slots[4]`, rồi gọi **`get(24)`**:

```text
Bước 3: Sau khi chèn 10, 17, 24 (cả 3 khóa đều có cùng ngăn gốc h'(k) = 3):
Chỉ số:    0      1      2        3          4          5        6
        +------+------+------+----------+----------+----------+------+
Mảng:   | None | None | None | (10,"A") | (17,"B") | (24,"C") | None |
        +------+------+------+----------+----------+----------+------+

XÓA NGÂY THƠ BỊ LỖI: Gán thẳng slots[4] = None khi xóa khóa 17
Chỉ số:    0      1      2        3          4          5        6
        +------+------+------+----------+----------+----------+------+
Mảng:   | None | None | None | (10,"A") |   None   | (24,"C") | None |
        +------+------+------+----------+----------+----------+------+
Dò tìm get(24):
  i=0 -> idx=3: gặp (10,"A") != 24 -> tiếp tục dò
  i=1 -> idx=4: gặp None! Thuật toán tưởng chuỗi dò đã kết thúc và BÁO SAI KeyError(24)!

XÓA LƯỜI ĐÚNG ĐẮN (LAZY DELETION): Đánh dấu slots[4] = _TOMBSTONE (hay _AVAIL / DUMMY)
Chỉ số:    0      1      2        3           4           5        6
        +------+------+------+----------+------------+----------+------+
Mảng:   | None | None | None | (10,"A") | _TOMBSTONE | (24,"C") | None |
        +------+------+------+----------+------------+----------+------+
Dò tìm get(24):
  i=0 -> idx=3: gặp (10,"A") != 24 -> tiếp tục dò
  i=1 -> idx=4: gặp _TOMBSTONE     -> cầu nối vẫn liền mạch! Tiếp tục bước qua!
  i=2 -> idx=5: gặp (24,"C") == 24 -> TÌM THẤY CHÍNH XÁC "C"!
```

**Quy tắc Vận hành Chuẩn xác của Lính canh `_TOMBSTONE` (*Lazy Deletion*):**
- **Khi xóa `remove(k)`:** Tìm ô `idx` chứa khóa `k`, thay thế `slots[idx]` bằng đối tượng lính canh đặc biệt `_TOMBSTONE` và giảm số phần tử sống `n` đi 1.
- **Khi tra cứu `get(k)` / `contains(k)`:** Xem `_TOMBSTONE` như một ô **"từng có dữ liệu — phải dò tiếp"**; chỉ dừng lại khi tìm khớp `k` hoặc chạm tới một ô trống nguyên thủy `None`.
- **Khi chèn `put(k, v)` (Quy tắc chống nhân bản khóa cực kỳ quan trọng!):** Trên đường dò tìm khóa `k`, nếu bắt gặp một ô `_TOMBSTONE` tại vị trí `t`, **KHÔNG ĐƯỢC chèn ngay lập tức rồi dừng lại**! Lý do là khóa `k` rất có thể đang nằm sống ở phía sau bia mộ đó (giống như khóa `24` nằm tại `slots[5]` ở ví dụ trên). Thay vào đó:
  1. Ghi nhớ vị trí bia mộ **đầu tiên** bắt gặp `first_tombstone = t` rồi **tiếp tục dò về phía trước**.
  2. Nếu bắt gặp khóa `k` đang tồn tại ở ô `idx` phía sau, cập nhật đè `slots[idx] = (k, v)` tại chỗ (ngăn chặn lỗi tạo 2 bản sao của cùng một khóa!).
  3. Chỉ khi dò tới tận ô `None` (chứng tỏ `k` thực sự chưa có trong bảng), ta mới đặt `(k, v)` vào ô `first_tombstone` để tái sử dụng ô nhớ (hoặc đặt vào ô `None` nếu suốt đường đi không gặp bia mộ nào).

---

### 5.3. Dò Bậc hai (Quadratic Probing) & Gom cụm Thứ cấp

Để phá vỡ các dải gom cụm liên tiếp của dò tuyến tính, **Dò bậc hai (*Quadratic Probing*)** tăng bước nhảy theo hàm bậc hai của số lần thử $i$:

$$h(k, i) = \big(h'(k) + c_1 i + c_2 i^2\big) \bmod m \qquad (c_2 \neq 0)$$

Với lựa chọn chuẩn phổ biến nhất $c_1 = 0, c_2 = 1$:

$$h(k, i) = \big(h'(k) + i^2\big) \bmod m \implies h'(k),\; h'(k)+1,\; h'(k)+4,\; h'(k)+9,\; \dots \pmod m$$

- **Triệt tiêu Gom cụm sơ cấp:** Hai khóa rơi vào hai ngăn gốc kề nhau $h'(k_1) = 3$ và $h'(k_2) = 4$ không còn bị cuốn chung vào một dòng kẹt xe tuyến tính; quỹ đạo nhảy của chúng tách rời ngay lập tức ($3, 4, 7, 12\dots$ so với $4, 5, 8, 13\dots$).
- **Vẫn còn Gom cụm thứ cấp (*Secondary Clustering*):** Mọi cặp khóa có **cùng ngăn gốc ban đầu** ($h'(k_1) = h'(k_2)$) vẫn đi qua **cùng một dãy vị trí nhảy bậc hai y hệt nhau**, tạo ra hiện tượng gom cụm nhẹ hơn gọi là *gom cụm thứ cấp* (toàn bảng chỉ có đúng $m$ quỹ đạo dò khác nhau trên tổng số $m!$ hoán vị).
- **Định lý Đảm bảo Tìm thấy Ô trống với $m$ Nguyên tố và $\alpha < 0.5$:** Khác với Dò tuyến tính, các số chính phương $i^2 \bmod m$ chỉ phủ khoảng một nửa số ngăn của bảng! Vậy liệu `put(k, v)` có nguy cơ lặp vô hạn không tìm thấy ô trống dù bảng vẫn còn chỗ?
  - **Định lý:** *Nếu kích thước bảng $m$ là **số nguyên tố** và bảng **chưa đầy quá một nửa** ($\alpha = n/m < 0.5$, tính cả bia mộ), thì phép Dò bậc hai $h(k, i) = (h'(k) + i^2) \bmod m$ **chắc chắn 100%** đi qua $\lceil m/2 \rceil$ ngăn đôi một phân biệt trong $\lfloor m/2 \rfloor + 1$ bước đầu tiên ($0 \le i \le \lfloor m/2 \rfloor$), do đó **luôn tìm được ô trống**!*
  - **Chứng minh gọn (Phản chứng):** Giả sử tồn tại hai bước dò $0 \le i < j \le \lfloor m/2 \rfloor$ trùng vị trí nhau: $h'(k) + i^2 \equiv h'(k) + j^2 \pmod m \implies (j - i)(j + i) \equiv 0 \pmod m$. Vì $m$ là số nguyên tố nên $m$ phải là ước của $(j - i)$ hoặc $(j + i)$. Tuy nhiên $0 < j - i \le \lfloor m/2 \rfloor < m$ và $0 < j + i < 2\lfloor m/2 \rfloor < m$ — không thừa số nào chia hết được cho $m$ (mâu thuẫn!). Vì số ô đang bận nhỏ hơn $m/2$, trong số $\lfloor m/2 \rfloor + 1 > m/2$ ngăn phân biệt được thăm chắc chắn phải có ít nhất 1 ô trống. $\blacksquare$

---

### 5.4. Băm Kép (Double Hashing)

**Băm kép (*Double Hashing*)** triệt tiêu **cả** gom cụm sơ cấp lẫn gom cụm thứ cấp bằng cách dùng thêm một **hàm băm độc lập thứ hai** $h_2(k)$ để quyết định độ lớn bước nhảy riêng cho từng khóa $k$:

$$h(k, i) = \big(h_1(k) + i \cdot h_2(k)\big) \bmod m, \qquad i = 0, 1, \dots, m-1$$

Nhờ đó, hai khóa dù va chạm ở cùng ngăn đầu tiên $h_1(k_1) = h_1(k_2)$ vẫn có bước nhảy khác nhau $h_2(k_1) \neq h_2(k_2)$, tạo ra tới $\Theta(m^2)$ quỹ đạo dò phân biệt — tiệm cận sát nhất với mô hình **Băm Đồng nhất Lý tưởng (*Ideal Uniform Hashing*)** có số bước dò kỳ vọng chỉ khoảng $\frac{1}{1 - \alpha}$.

Để Băm kép hoạt động đúng đắn và có khả năng duyệt hết mọi ô trong $\{0, \dots, m-1\}$, hàm bước nhảy $h_2(k)$ **bắt buộc phải thỏa mãn 2 điều kiện toán học**:
1. **Khác không tuyệt đối ($h_2(k) \neq 0$):** Nếu $h_2(k) = 0$, ta có $h(k, i) = h_1(k)$ với mọi $i \ge 0$ — thuật toán dậm chân tại chỗ vĩnh viễn ở ô đầu tiên!
2. **Nguyên tố cùng nhau với $m$ ($\gcd(h_2(k), m) = 1$):** Theo số học đồng dư, dãy $i \cdot h_2(k) \bmod m$ sinh ra đủ hoán vị của tất cả $m$ ngăn khi và chỉ khi $\gcd(h_2(k), m) = 1$.

**Công thức Thiết kế Chuẩn:** Chọn kích thước bảng $m$ là **số nguyên tố**, chọn một số nguyên tố nhỏ hơn $q < m$ (thường lấy số nguyên tố lớn nhất nhỏ hơn $m$), và định nghĩa:

$$h_1(k) = k \bmod m, \qquad h_2(k) = q - (k \bmod q)$$

Dễ thấy $k \bmod q \in \{0, 1, \dots, q-1\} \implies h_2(k) \in \{1, 2, \dots, q\} \subseteq \{1, \dots, m-1\}$. Vì $m$ nguyên tố nên mọi giá trị thuộc $\{1, \dots, m-1\}$ đều tự động thỏa mãn $\gcd(h_2(k), m) = 1$! *(Biến thể lũy thừa của 2: chọn $m = 2^p$ và ép $h_2(k)$ luôn trả về một **số lẻ** $2r + 1$, vì mọi số lẻ đều nguyên tố cùng nhau với $2^p$.)*

---

### 5.5. Cài đặt Hoàn chỉnh từ Đầu bằng Python: `OpenAddressingHashTable`

Điểm tinh tế chuẩn công nghiệp trong cài đặt dưới đây là cơ chế phân biệt giữa **mở rộng bảng** và **dọn rác bia mộ tại chỗ (*in-place tombstone compaction*)**: khi tỷ lệ ô đã dùng `_used / _m` vượt ngưỡng `max_load_factor` chủ yếu do tích tụ nhiều `_TOMBSTONE` (trong khi số khóa sống `_n` vẫn ít), bảng sẽ băm lại trên *giữ nguyên kích thước hiện tại* để quét sạch toàn bộ bia mộ mà không làm phình bộ nhớ vô ích!

```python
from typing import Any, List, Optional, Tuple


def _is_prime(num: int) -> bool:
    if num < 2:
        return False
    if num in (2, 3):
        return True
    if num % 2 == 0 or num % 3 == 0:
        return False
    d = 5
    while d * d <= num:
        if num % d == 0 or num % (d + 2) == 0:
            return False
        d += 6
    return True


def _next_prime(at_least: int) -> int:
    candidate = max(2, at_least)
    if candidate > 2 and candidate % 2 == 0:
        candidate += 1
    while not _is_prime(candidate):
        candidate += 2 if candidate > 2 else 1
    return candidate


def _prev_prime(below: int) -> int:
    candidate = below - 1
    while candidate >= 2:
        if _is_prime(candidate):
            return candidate
        candidate -= 1
    raise ValueError("Không tồn tại số nguyên tố nhỏ hơn cận đã cho.")


class _Tombstone:
    """Đối tượng lính canh đánh dấu ô đã xóa lười trong Địa chỉ mở."""

    def __repr__(self) -> str:
        return "<TOMBSTONE>"


_TOMBSTONE = _Tombstone()


class OpenAddressingHashTable:
    """
    Bảng băm Địa chỉ mở hỗ trợ Dò tuyến tính ('linear') và Băm kép ('double'),
    tích hợp cơ chế Xóa lười (_TOMBSTONE) và Băm lại động (Dynamic Rehashing).
    """

    def __init__(
        self,
        initial_capacity: int = 11,
        mode: str = "double",
        max_load_factor: float = 0.66,
    ) -> None:
        if mode not in ("linear", "double"):
            raise ValueError("mode phải là 'linear' hoặc 'double'")
        self._mode: str = mode
        self._m: int = _next_prime(max(5, initial_capacity))
        self._q: int = _prev_prime(self._m)  # Số nguyên tố phụ q < m cho Băm kép
        self._max_load: float = max_load_factor
        self._slots: List[Any] = [None] * self._m
        self._n: int = 0     # Số lượng cặp (key, value) đang sống
        self._used: int = 0  # Tổng số ô khác None (phần tử sống + _TOMBSTONE)

    def _h1(self, key: Any) -> int:
        return hash(key) % self._m

    def _step(self, key: Any) -> int:
        if self._mode == "linear":
            return 1
        # Băm kép: h2(k) = q - (hash(k) mod q) thuộc [1 .. q], nguyên tố cùng nhau với m
        return self._q - (hash(key) % self._q)

    def __len__(self) -> int:
        return self._n

    @property
    def load_factor(self) -> float:
        return self._n / self._m

    @property
    def effective_load(self) -> float:
        """Tỷ lệ ô khác None (gồm cả bia mộ) quyết định trực tiếp độ dài chuỗi dò."""
        return self._used / self._m

    def _find_slot(self, key: Any) -> Tuple[bool, int]:
        """
        Dò tìm `key`. Trả về `(True, index)` nếu tìm thấy; ngược lại trả về
        `(False, insert_index)` là vị trí _TOMBSTONE đầu tiên gặp trên đường đi
        (nếu có) hoặc vị trí ô None kết thúc chuỗi dò.
        """
        first_tombstone: Optional[int] = None
        h1 = self._h1(key)
        step = self._step(key)
        for i in range(self._m):
            idx = (h1 + i * step) % self._m
            entry = self._slots[idx]
            if entry is None:
                target = first_tombstone if first_tombstone is not None else idx
                return False, target
            if entry is _TOMBSTONE:
                if first_tombstone is None:
                    first_tombstone = idx
            elif entry[0] == key:
                return True, idx
        if first_tombstone is not None:
            return False, first_tombstone
        raise RuntimeError("Bảng băm đã tràn (Hash table overflow)")

    def contains(self, key: Any) -> bool:
        found, _ = self._find_slot(key)
        return found

    __contains__ = contains

    def get(self, key: Any, default: Any = None) -> Any:
        found, idx = self._find_slot(key)
        return self._slots[idx][1] if found else default

    def __getitem__(self, key: Any) -> Any:
        found, idx = self._find_slot(key)
        if not found:
            raise KeyError(key)
        return self._slots[idx][1]

    def put(self, key: Any, value: Any) -> None:
        if (self._used + 1) / self._m > self._max_load:
            # Mở rộng gấp đôi nếu mật độ khóa sống cao; ngược lại chỉ dọn bia mộ tại chỗ!
            next_m = (
                _next_prime(2 * self._m)
                if (self._n + 1) / self._m > (self._max_load / 2)
                else self._m
            )
            self._rehash(next_m)

        found, idx = self._find_slot(key)
        if found:
            self._slots[idx] = (key, value)
            return
        if self._slots[idx] is None:
            self._used += 1  # Nếu tái sử dụng ô _TOMBSTONE thì _used không tăng!
        self._slots[idx] = (key, value)
        self._n += 1

    __setitem__ = put

    def remove(self, key: Any) -> Any:
        found, idx = self._find_slot(key)
        if not found:
            raise KeyError(key)
        _, old_val = self._slots[idx]
        self._slots[idx] = _TOMBSTONE  # Giữ nguyên cầu nối cho các khóa phía sau!
        self._n -= 1
        return old_val

    __delitem__ = remove

    def _rehash(self, new_capacity: int) -> None:
        active_pairs = [
            slot for slot in self._slots
            if slot is not None and slot is not _TOMBSTONE
        ]
        self._m = new_capacity
        self._q = _prev_prime(self._m)
        self._slots = [None] * self._m
        self._n = 0
        self._used = 0  # Xóa sạch 100% các bia mộ _TOMBSTONE cũ!
        for k, v in active_pairs:
            self.put(k, v)


# Kiểm thử đúng kịch bản va chạm + bia mộ (10, 17, 24 mod 7 == 3)
oa = OpenAddressingHashTable(initial_capacity=7, mode="linear", max_load_factor=0.90)
oa.put(10, "A")
oa.put(17, "B")
oa.put(24, "C")
assert oa.remove(17) == "B"
assert oa[24] == "C"              # Dò xuyên qua _TOMBSTONE tại ô 4 thành công!
oa.put(24, "C_MOI")               # Cập nhật tại ô 5, không bị nhân bản ở ô 4!
assert len(oa) == 2 and oa[24] == "C_MOI"
oa.put(31, "D")                   # Tái sử dụng đúng ô _TOMBSTONE số 4!
assert len(oa) == 3 and oa[31] == "D"
```

---

## 6. Băm lại Động (Dynamic Rehashing), Phân tích Khấu hao $O(1)$ & Kiến trúc `dict` của CPython

### 6.1. Ngưỡng Hệ số Tải & Vì sao Không thể Sao chép Mảng Trực tiếp (`memcpy`)

Khi số lượng phần tử $n$ tăng liên tục trên bảng kích thước cố định $m$, hệ số tải $\alpha = n / m$ tăng dần khiến chuỗi va chạm dài ra. Để bảo toàn hiệu năng $O(1)$, bảng băm giám sát $\alpha$ và kích hoạt **Băm lại động (*Dynamic Rehashing*)** ngay khi vượt ngưỡng trần $\alpha_{\max}$:

- **Ngưỡng cho Nối kết riêng biệt (*Separate Chaining*):** Thường chọn $\alpha_{\max} = 0.75$ (chuẩn của Java `HashMap`) hoặc $1.0$.
- **Ngưỡng cho Địa chỉ mở (*Open Addressing*):** Vì chi phí dò tăng vọt theo $\frac{1}{1 - \alpha}$ (hoặc $\frac{1}{(1-\alpha)^2}$ với Dò tuyến tính), ngưỡng bắt buộc chặt hơn: $\alpha_{\max} < 0.50$ cho Dò bậc hai và **$\alpha_{\max} = \frac{2}{3} \approx 0.66$** trong `dict` của CPython (tính trên tổng số ô đang sống + bia mộ).

> **Vì sao Rehashing không thể chỉ copy nguyên khối vùng nhớ (`memcpy`) như mảng động `list`?**  
> Trong mảng động `list`, phần tử ở chỉ số `i` vẫn nằm nguyên ở chỉ số `i` khi mảng nhân đôi từ $m$ lên $2m$. Ngược lại, trong bảng băm vị trí ngăn chứa phụ thuộc vào phép chia lấy dư theo $m$: một khóa có $z \bmod 7 = 3$ khi chuyển sang bảng mới kích thước $m' = 17$ có thể nhảy sang $z \bmod 17 = 10$! Do đó, quá trình băm lại **bắt buộc phải cấp phát mảng mới kích thước $m' \approx 2m$ và tính lại hàm nén để chèn lại từng khóa đang sống** (đồng thời nhân cơ hội này quét sạch mọi bia mộ `_TOMBSTONE`).

---

### 6.2. Chứng minh Chi phí Chèn Khấu hao $O(1)$ (Amortized $O(1)$ Insertion Proof)

Một lần gọi `_rehash` phải chèn lại toàn bộ $n$ phần tử, tốn thời gian **$\Theta(n)$ ở bước chèn kích hoạt mở rộng đó**. Vậy tại sao chi phí trung bình của thao tác `put` trên một chuỗi thao tác dài vẫn đạt **$O(1)$ khấu hao (*amortized expected time*)**?

**Chứng minh bằng Phương pháp Kế toán (*Accounting / Banker's Method*):**
Giả sử bảng nhân đôi sức chứa ($m' \ge 2m$) mỗi khi số phần tử đạt ngưỡng $n = \alpha_{\max} m$. Ngay sau khi vừa băm lại sang kích thước mới $m'$, bảng chỉ mới chứa $n = \alpha_{\max} m \le \frac{1}{2} \alpha_{\max} m'$ phần tử — nghĩa là **bắt buộc phải diễn ra ít nhất $\frac{1}{2}\alpha_{\max} m' = \Theta(n)$ lượt chèn mới nữa** thì lần băm lại kế tiếp lên $2m'$ mới có thể xảy ra!

Ta thu phí cố định **3 tín chỉ tính toán (*3 credits*)** cho mỗi lệnh `put(k, v)` (quy ước 1 tín chỉ đủ chi trả cho 1 lần băm và đặt phần tử vào ngăn trong $O(1)$ kỳ vọng):
1. **1 tín chỉ** dùng ngay lập tức để băm và đặt cặp $(k, v)$ mới vào bảng hiện tại.
2. **1 tín chỉ** gửi tiết kiệm gắn kèm chính phần tử mới này để trả trước cho lần nó phải băm lại khi bảng nhân đôi sắp tới.
3. **1 tín chỉ** tặng vào quỹ tiết kiệm của một trong $\le n_{\text{cũ}}$ phần tử kỳ cựu đã nằm sẵn trong bảng từ đợt băm lại trước (những phần tử đã tiêu hết tiền tiết kiệm ở đợt mở rộng vừa rồi).

Khi bảng chạm ngưỡng đầy $\alpha_{\max} m'$ (tức đạt $2 n_{\text{cũ}}$ phần tử), $n_{\text{cũ}}$ phần tử mới vào đã tích lũy được đúng $2 \cdot n_{\text{cũ}}$ tín chỉ dự trữ — **vừa đủ 100% chi phí để băm lại toàn bộ $2 n_{\text{cũ}}$ phần tử sang bảng gấp đôi mới** mà không bao giờ thâm hụt! Tương đương theo **Phương pháp Tổng hợp (*Aggregate Method*)** cho chuỗi $N$ phép chèn liên tiếp:

$$T_{\text{tổng}}(N) = \underbrace{\sum_{i=1}^{N} O(1)}_{\text{các lượt chèn thường}} + \underbrace{\sum_{k=0}^{\lfloor \log_2 N \rfloor} O(2^k)}_{\text{các đợt rehash cấp số nhân}} = O(N) + O(2N) = O(N) \implies \frac{T_{\text{tổng}}(N)}{N} = \mathbf{O(1)} \text{ khấu hao.}$$

---

### 6.3. Bên trong Kiến trúc Compact `dict` Hiện đại của CPython (Python 3.6+)

Kiểu `dict` tích hợp sẵn là cấu trúc dữ liệu nền tảng vận hành gần như toàn bộ ngôn ngữ Python (từ biến toàn cục, không gian tên module đến thuộc tính đối tượng `obj.__dict__`). Trước Python 3.6, CPython lưu bảng địa chỉ mở dưới dạng **một mảng thưa duy nhất** gồm $m = 2^k$ bản ghi `PyDictKeyEntry` nặng 24 byte `(hash, key_ptr, value_ptr)` (trên kiến trúc 64-bit). Do hệ số tải $\alpha \le 2/3$, luôn có từ $33\%\text{--}66\%$ số dòng 24-byte nằm trống không, vừa tốn RAM vừa làm thứ tự duyệt khóa bị xáo trộn ngẫu nhiên.

Từ Python 3.6 (do Raymond Hettinger thiết kế và trở thành chuẩn ngôn ngữ chính thức từ Python 3.7), CPython cải tiến đột phá bằng cách tách `dict` thành **hai mảng phối hợp**:

1. **`dk_indices` (Mảng Chỉ mục Băm Thưa kích thước $m = 2^k$):** Chỉ lưu các **số nguyên có dấu kích thước siêu nhỏ** trỏ sang vị trí thực trong `dk_entries` (quy ước `-1` là ô trống `DKIX_EMPTY`, `-2` là bia mộ `DKIX_DUMMY`). Đặc biệt, độ rộng mỗi ô tự động co giãn theo $m$: chỉ tốn **1 byte (`int8_t`)** khi $m \le 128$, **2 byte (`int16_t`)** khi $m \le 32{,}768$, **4 byte (`int32_t`)** tới $2^{31}$, và chỉ dùng 8 byte cho bảng cực lớn!
2. **`dk_entries` (Mảng Dữ liệu Đặc kích thước $\lfloor \frac{2}{3} m \rfloor$):** Lưu các bản ghi 24-byte `(me_hash, me_key, me_value)` nối đuôi nhau liên tiếp **theo đúng thứ tự thời gian chèn vào (`insertion order`)**!

Ví dụ khi thực thi `d = {"VND": 25400, "USD": 1, "EUR": 0.92}` trên bảng `dict` kích thước $m = 8$, giả sử `"VND"` băm vào ngăn `5`, `"USD"` vào ngăn `1`, còn `"EUR"` va chạm ở ngăn `5` và dò sang ngăn `6`:

```text
1) Mảng Chỉ mục Băm Thưa: dk_indices (m = 8 ô x 1 byte = CHỈ TỐN ĐÚNG 8 BYTES!)
   Ngăn:     0     1     2     3     4     5     6     7
          +-----+-----+-----+-----+-----+-----+-----+-----+
   Giá trị| -1  |  1  | -1  | -1  | -1  |  0  |  2  | -1  |  (-1 = TRỐNG, -2 = BIA MỘ)
          +-----+--+--+-----+-----+-----+--+--+--+--+-----+
                   |                       |     |
      +------------+      +----------------+     |
      |                   |                      |
      v                   v                      v
2) Mảng Bản ghi Đặc theo Thứ tự Chèn: dk_entries (24 bytes mỗi phần tử)
   Idx   me_hash (8B)         me_key (8B)   me_value (8B)
  +---+--------------------+-------------+---------------+
  | 0 | 0x61a8f9102b3c4d15 |   ->"VND"   |   -> 25400    |  <-- Chèn thứ 1
  +---+--------------------+-------------+---------------+
  | 1 | 0x29f10c847e11ab01 |   ->"USD"   |   -> 1        |  <-- Chèn thứ 2
  +---+--------------------+-------------+---------------+
  | 2 | 0x9c04e2318fa70045 |   ->"EUR"   |   -> 0.92     |  <-- Chèn thứ 3
  +---+--------------------+-------------+---------------+
```

**Ba Lợi ích Kỹ thuật Vượt trội của Compact `dict` trong CPython:**
- **Tiết kiệm 25%–30% bộ nhớ RAM:** Mỗi ngăn băm trống giờ chỉ tốn **1 đến 4 byte** trong `dk_indices` thay vì lãng phí **24 byte** như kiến trúc cũ!
- **Bảo toàn Thứ tự Chèn & Tốc độ Duyệt Siêu nhanh:** Vòng lặp `for k, v in d.items():` không cần nhảy qua các ô trống của mảng băm mà quét thẳng tuần tự trên mảng đặc `dk_entries` (`0, 1, 2, ...`), tối ưu tuyệt đối bộ nạp trước (*hardware prefetcher*) của CPU!
- **Dò Nhiễu loạn Bit (*Bit-Perturbation Probing*) trên Bảng $m = 2^k$:** Vì sao CPython dùng kích thước lũy thừa của 2 ($m = 2^k$, lấy dư cực nhanh bằng phép `& (m - 1)`) mà không dính bẫy trùng bit thấp? Bởi vì CPython lưu lại trọn vẹn 64-bit `me_hash` (giúp bỏ qua phép gọi `__eq__` đắt đỏ ngay khi `me_hash` khác nhau!) và trộn **toàn bộ các bit bậc cao** vào công thức nhảy bước dò thông qua biến `perturb`:
  ```python
  m, hash_val = 8, hash("NEU")
  mask = m - 1
  j = hash_val & mask
  perturb = abs(hash_val)
  # Mỗi lần đụng độ (collision):
  perturb >>= 5
  j = (5 * j + 1 + perturb) & mask
  ```
  Nhờ dịch dần `perturb >>= 5`, dù hai khóa có trùng khít $k$ bit cuối thì các bit cao khác nhau của chúng vẫn lái hai khóa rẽ sang hai quỹ đạo dò hoàn toàn tách biệt!

---

### 6.4. Bảng So sánh Toàn diện: Separate Chaining vs Open Addressing vs Cây AVL / Đỏ-Đen

| Tiêu chí Đánh giá | Bảng băm (Separate Chaining) | Bảng băm (Open Addressing) | Cây BST Cân bằng (AVL / Đỏ-Đen) |
| :--- | :--- | :--- | :--- |
| **Tìm / Chèn / Xóa (Kỳ vọng)** | **$O(1)$** (khi $\alpha = O(1)$) | **$O(1)$** (khi $\alpha \le 0.66$) | $O(\log n)$ |
| **Tìm / Chèn / Xóa (Xấu nhất)** | $\Theta(n)$ *(hoặc $O(\log n)$ nếu cây hóa)* | $\Theta(n)$ (khi mọi khóa va chạm) | **$O(\log n)$ tất định tuyệt đối** |
| **Yêu cầu đối với Khóa** | So sánh bằng (`==`) + `hash()` | So sánh bằng (`==`) + `hash()` | Thứ tự toàn phần (`<`, `==`) |
| **Duyệt có Thứ tự & Truy vấn Khoảng** | Không hỗ trợ (phải sort ngoài $O(n \log n)$) | Không hỗ trợ (phải sort ngoài $O(n \log n)$) | **Tự nhiên: duyệt $O(n)$, khoảng $O(\log n + k)$** |
| **Tìm Min / Max / Liền trước / Liền sau** | $O(n)$ (phải quét toàn bảng) | $O(n)$ (phải quét toàn bảng) | **$O(\log n)$** (hoặc $O(1)$ nếu cache) |
| **Độ nhạy với Hệ số Tải $\alpha$** | Suy giảm mượt mà ngay cả khi $\alpha > 1$ | **Suy giảm dựng đứng khi $\alpha \to 1$** | Không phụ thuộc hệ số tải |
| **Cơ chế Xóa Phần tử** | Gỡ nút trực tiếp (không cần bia mộ) | **Bắt buộc dùng xóa lười `_TOMBSTONE`** | Xóa nút cây + phép xoay cân bằng |
| **Thân thiện Cache CPU & Bộ nhớ** | Trung bình/Thấp (nhảy con trỏ danh sách) | **Rất xuất sắc** (mảng phẳng / compact `dict`) | Thấp (mỗi nút chứa 3 con trỏ + hệ số cân bằng) |
| **Kịch bản Ứng dụng Lý tưởng** | Hệ thống chèn/xóa biến động mạnh, tải khó đoán trước | Bộ nhớ đệm tốc độ cao, `dict` của Python, bảng ký hiệu | Chỉ mục có thứ tự, sổ lệnh chứng khoán, hệ thống thời gian thực nghiêm ngặt không chấp nhận trễ rehash |

---

## 7. Ứng dụng Thực tiễn Tài chính & Thương mại Điện tử: Chống Thanh toán Trùng lặp & Tổng hợp Rủi ro Gian lận theo Cửa sổ Trượt

### 7.1. Bối cảnh Nghiệp vụ (Fintech & E-Commerce)

Tại các cổng thanh toán ngân hàng số và sàn thương mại điện tử xử lý hàng chục nghìn giao dịch QR/thẻ mỗi giây, hệ thống kiểm soát rủi ro thời gian thực phải giải quyết đồng thời hai bài toán sống còn:
1. **Chống Thanh toán Trùng lặp (*Idempotent Duplicate Payment Guard*):** Khi mạng di động chập chờn hoặc khách hàng bấm nút *"Thanh toán"* hai lần liên tiếp, ứng dụng có thể gửi lặp cùng một `idempotency_key` hoặc gửi trùng gói tin `(customer_id, merchant_id, amount_vnd)` trong vòng **60 giây**. Nếu trừ tiền hai lần sẽ gây sự cố đối soát và khiếu nại hoàn tiền nghiêm trọng.
2. **Giám sát Tần suất Gian lận Chiếm đoạt Tài khoản (*Rolling-Window Fraud Velocity Aggregator*):** Kẻ gian đánh cắp thẻ/ví thường thực hiện hành vi quẹt thử thẻ liên hoàn (*card testing / merchant spraying*) qua nhiều gian hàng khác nhau trong một **cửa sổ trượt 5 phút (300 giây)**.

Nếu mỗi giao dịch đi tới đều phải truy vấn quét lại $W$ bản ghi lịch sử gần nhất thì độ phức tạp $O(W)$ mỗi sự kiện sẽ làm sập cổng thanh toán vào khung giờ Flash Sale. Bằng cách kết hợp **Bảng băm (`dict`)** để tra cứu/cập nhật trạng thái theo khóa trong $O(1)$ với **Hàng đợi hai đầu (`collections.deque`)** để đuổi các giao dịch hết hạn theo thứ tự thời gian, mọi giao dịch được kiểm tra trùng lặp và chấm điểm rủi ro trong **thời gian kỳ vọng khấu hao $O(1)$**!

---

### 7.2. Cài đặt Python Hoàn chỉnh Chuẩn Thực tiễn

```python
from collections import deque
from dataclasses import dataclass, field
from typing import Deque, Dict, List, Tuple


@dataclass(frozen=True)
class PaymentEvent:
    """Sự kiện giao dịch thanh toán bất biến (khả băm an toàn)."""
    tx_id: str
    timestamp: float          # Thời điểm giao dịch (UNIX epoch seconds)
    customer_id: str
    merchant_id: str
    amount_vnd: int
    idempotency_key: str


@dataclass
class CustomerWindowStats:
    """Thống kê rủi ro 5 phút gần nhất của từng khách hàng lưu trong Bảng băm."""
    tx_count: int = 0
    total_amount_vnd: int = 0
    # Bảng băm đếm tham chiếu (reference-counted map): merchant_id -> số giao dịch trong cửa sổ
    merchant_counts: Dict[str, int] = field(default_factory=dict)

    @property
    def distinct_merchants(self) -> int:
        return len(self.merchant_counts)


class FraudAndDedupEngine:
    """
    Bộ xử lý chống thanh toán trùng lặp và tổng hợp rủi ro gian lận cửa sổ trượt
    đạt độ phức tạp O(1) khấu hao nhờ kết hợp Hash Table (dict) + Deque.
    """

    def __init__(
        self,
        dedup_ttl_sec: float = 60.0,
        session_window_sec: float = 300.0,
        max_tx_per_window: int = 5,
        max_amount_vnd: int = 50_000_000,
        max_distinct_merchants: int = 3,
    ) -> None:
        self.dedup_ttl = dedup_ttl_sec
        self.window_sec = session_window_sec
        self.max_tx = max_tx_per_window
        self.max_amount = max_amount_vnd
        self.max_merchants = max_distinct_merchants

        # Các bảng băm tra cứu O(1) phục vụ chống thanh toán trùng lặp
        self._seen_idem_keys: Dict[str, Tuple[str, float]] = {}
        self._seen_payloads: Dict[Tuple[str, str, int], Tuple[str, float]] = {}
        self._dedup_queue: Deque[Tuple[float, str, Tuple[str, str, int]]] = deque()

        # Bảng băm + hàng đợi trượt phục vụ tổng hợp vận tốc giao dịch O(1)
        self._customer_stats: Dict[str, CustomerWindowStats] = {}
        self._window_queue: Deque[PaymentEvent] = deque()

    def _evict_expired(self, now: float) -> None:
        """Đuổi sự kiện hết hạn trong O(1) khấu hao: mỗi giao dịch chỉ vào/ra deque đúng 1 lần."""
        while self._dedup_queue and (now - self._dedup_queue[0][0]) > self.dedup_ttl:
            ts, idem_k, payload_k = self._dedup_queue.popleft()
            if self._seen_idem_keys.get(idem_k, ("", -1.0))[1] == ts:
                del self._seen_idem_keys[idem_k]
            if self._seen_payloads.get(payload_k, ("", -1.0))[1] == ts:
                del self._seen_payloads[payload_k]

        while self._window_queue and (now - self._window_queue[0].timestamp) > self.window_sec:
            old_ev = self._window_queue.popleft()
            stats = self._customer_stats[old_ev.customer_id]
            stats.tx_count -= 1
            stats.total_amount_vnd -= old_ev.amount_vnd

            # Giảm bộ đếm tham chiếu gian hàng; xóa khóa khi chạm 0!
            remaining = stats.merchant_counts[old_ev.merchant_id] - 1
            if remaining == 0:
                del stats.merchant_counts[old_ev.merchant_id]
            else:
                stats.merchant_counts[old_ev.merchant_id] = remaining

            if stats.tx_count == 0:
                del self._customer_stats[old_ev.customer_id]

    def process_payment(self, event: PaymentEvent) -> Dict[str, object]:
        self._evict_expired(event.timestamp)
        # Khóa phức hợp kiểu tuple (bất biến -> dùng trực tiếp làm khóa bảng băm!)
        payload_sig = (event.customer_id, event.merchant_id, event.amount_vnd)

        # 1. Kiểm tra trùng lặp O(1) kỳ vọng
        if event.idempotency_key in self._seen_idem_keys:
            orig_tx, _ = self._seen_idem_keys[event.idempotency_key]
            return {
                "tx_id": event.tx_id,
                "status": "REJECTED_DUPLICATE_IDEMPOTENCY_KEY",
                "original_tx": orig_tx,
            }

        if payload_sig in self._seen_payloads:
            orig_tx, _ = self._seen_payloads[payload_sig]
            return {
                "tx_id": event.tx_id,
                "status": "REJECTED_DUPLICATE_PAYLOAD",
                "original_tx": orig_tx,
            }

        # Ghi nhận dấu vân tay giao dịch vào bảng băm
        self._seen_idem_keys[event.idempotency_key] = (event.tx_id, event.timestamp)
        self._seen_payloads[payload_sig] = (event.tx_id, event.timestamp)
        self._dedup_queue.append((event.timestamp, event.idempotency_key, payload_sig))

        # 2. Cập nhật thống kê phiên khách hàng O(1)
        stats = self._customer_stats.setdefault(event.customer_id, CustomerWindowStats())
        stats.tx_count += 1
        stats.total_amount_vnd += event.amount_vnd
        stats.merchant_counts[event.merchant_id] = (
            stats.merchant_counts.get(event.merchant_id, 0) + 1
        )
        self._window_queue.append(event)

        # 3. Đánh giá luật cảnh báo gian lận thời gian thực O(1)
        alerts: List[str] = []
        if stats.tx_count > self.max_tx:
            alerts.append(f"HIGH_VELOCITY({stats.tx_count} tx/5min)")
        if stats.total_amount_vnd > self.max_amount:
            alerts.append(f"SPEND_SPIKE({stats.total_amount_vnd:,} VND)")
        if stats.distinct_merchants > self.max_merchants:
            alerts.append(f"MERCHANT_SPRAY({stats.distinct_merchants} merchants)")

        return {
            "tx_id": event.tx_id,
            "status": "FLAGGED_FRAUD_REVIEW" if alerts else "APPROVED",
            "window_tx_count": stats.tx_count,
            "window_spend_vnd": stats.total_amount_vnd,
            "distinct_merchants": stats.distinct_merchants,
            "alerts": alerts,
        }


if __name__ == "__main__":
    engine = FraudAndDedupEngine()
    events = [
        PaymentEvent("TX-101", 1000.0, "CUST-01", "SHOPEE_VN", 12_000_000, "IDEM-1"),
        # 2.5 giây sau: bấm đúp chuột gửi kèm mã idempotency mới nhưng trùng hệt nội dung!
        PaymentEvent("TX-102", 1002.5, "CUST-01", "SHOPEE_VN", 12_000_000, "IDEM-2"),
        PaymentEvent("TX-103", 1015.0, "CUST-01", "LAZADA_VN", 18_000_000, "IDEM-3"),
        PaymentEvent("TX-104", 1030.0, "CUST-01", "TRAVELOKA", 15_000_000, "IDEM-4"),
        # Giao dịch thứ 4 ở gian hàng thứ 4 đẩy tổng chi 5 phút lên 53,000,000 > 50,000,000!
        PaymentEvent("TX-105", 1045.0, "CUST-01", "GRAB_VN",    8_000_000, "IDEM-5"),
        # 400 giây sau TX-101: cả cửa sổ chống trùng 60s và cửa sổ rủi ro 300s đều đã trôi qua!
        PaymentEvent("TX-106", 1400.0, "CUST-01", "SHOPEE_VN", 12_000_000, "IDEM-6"),
    ]
    for ev in events:
        res = engine.process_payment(ev)
        print(f"{res['tx_id']}: {res['status']} | alerts={res.get('alerts', [])}")
```

**Điểm nhấn thiết kế cấu trúc dữ liệu:** Vì sao trong `CustomerWindowStats` ta dùng bảng băm đếm số lần xuất hiện `merchant_counts: Dict[str, int]` thay vì chỉ dùng một tập hợp `set`? Bởi nếu khách hàng `"CUST-01"` mua hàng tại `"SHOPEE_VN"` lúc $t = 1000$ và mua lần nữa tại `"SHOPEE_VN"` lúc $t = 1100$, khi giao dịch đầu tiên rời khỏi cửa sổ 300 giây ở thời điểm $t = 1301$, gian hàng `"SHOPEE_VN"` **vẫn còn hiệu lực** do giao dịch lúc $t = 1100$ chưa hết hạn! Kỹ thuật đếm tham chiếu trên bảng băm giúp duy trì chính xác số lượng gian hàng phân biệt `len(stats.merchant_counts)` trong **$O(1)$ thời gian kỳ vọng** cho cả chiều thêm vào lẫn chiều trượt ra.

---

## 8. Checklist Ôn tập & Câu hỏi Tự luận Phân tích

### 8.1. Checklist Tự đánh giá Kiến thức

- [ ] Tôi có thể lập bảng so sánh độ phức tạp các thao tác của Map ADT trên danh sách chưa sắp xếp, mảng sắp xếp, cây AVL/Đỏ-Đen, bảng địa chỉ trực tiếp và bảng băm.
- [ ] Tôi giải thích được kiến trúc hàm băm hai giai đoạn ($h_1$ Hash Code + $h_2$ Compression) và tính được **Polynomial Rolling Hash theo Quy tắc Horner** trong $\Theta(L)$.
- [ ] Tôi hiểu vì sao kích thước bảng nguyên tố giúp tránh gom cụm ước chung trong phương pháp Chia lấy dư, cũng như cách hàm nén **MAD** đảm bảo xác suất va chạm $\le 1/m$.
- [ ] Tôi phát biểu được bất biến giữa `__eq__` và `__hash__` trong Python và chứng minh được vì sao thay đổi giá trị khóa khả biến sẽ làm hỏng bảng băm.
- [ ] Tôi vận dụng được **Nghịch lý Ngày sinh** để giải thích vì sao xung đột xuất hiện ngay từ $n \approx 1.18\sqrt{m}$ và chứng minh được chi phí kỳ vọng $\Theta(1 + \alpha)$ của **Separate Chaining** dưới giả thiết SUHA.
- [ ] Tôi mô phỏng chính xác từng bước **Linear Probing**, **Quadratic Probing**, **Double Hashing**, phân biệt được gom cụm sơ cấp và thứ cấp, đồng thời giải thích tường tận cơ chế **xóa lười `_TOMBSTONE`** (kể cả quy tắc chống nhân bản khóa khi `put`).
- [ ] Tôi chứng minh được chi phí chèn **khấu hao $O(1)$** khi băm lại động và vẽ được sơ đồ hai mảng (`dk_indices` + `dk_entries`) của `dict` hiện đại trong CPython.

---

### 8.2. Câu hỏi Tự luận & Bài tập Phân tích Chuyên sâu

1. **Mô phỏng Va chạm Đa chiến lược & Vết Xóa lười `_TOMBSTONE`:**  
   Cho bảng băm địa chỉ mở ban đầu rỗng có kích thước nguyên tố $m = 11$ với hàm băm cơ sở $h_1(k) = k \bmod 11$.  
   *(a)* Chèn lần lượt dãy khóa `[22, 1, 13, 11, 24, 33, 18, 42]` bằng **Dò tuyến tính** $h(k, i) = (h_1(k) + i) \bmod 11$, sau đó thực hiện liên tiếp `remove(11)`, `remove(24)`, `get(33)` và `put(33, "CAP_NHAT")`. Hãy vẽ trạng thái mảng cuối cùng với vị trí chính xác của từng `_TOMBSTONE` và đếm số ô phải kiểm tra trong hai lệnh `get(33)` và `put(33, "CAP_NHAT")`.  
   *(b)* Lặp lại 8 phép chèn ban đầu với **Dò bậc hai** $h(k, i) = (h_1(k) + i^2) \bmod 11$ và **Băm kép** dùng $h_2(k) = 7 - (k \bmod 7)$. So sánh tổng số bước dò va chạm giữa 3 phương pháp.

2. **Quy tắc Horner & Bẫy Ước chung của Hàm Nén:**  
   *(a)* Tính tay giá trị Polynomial Rolling Hash của chuỗi `"NEU"` với cơ số $a = 31$ (`'N'=78, 'E'=69, 'U'=85`) theo Quy tắc Horner và kiểm chứng giá trị này khác hẳn với chuỗi đảo `"UEN"`.  
   *(b)* Một hệ thống kế toán ERP sinh mã chứng từ số nguyên luôn là bội của `25` (`2500, 2525, 2550, ...`) và dùng hàm nén $h(k) = k \bmod 1000$. Hỏi tối đa bao nhiêu phần trăm số ngăn của bảng băm có thể nhận dữ liệu? Giải thích vì sao đổi kích thước sang số nguyên tố $m = 1009$ hoặc dùng hàm nén MAD sẽ khắc phục triệt để lỗi này.

3. **Gỡ lỗi Vi phạm Hợp đồng Khả băm trong Python:**  
   Một lập trình viên viết lớp `Account` dưới đây để đưa các tài khoản vào cấu trúc `set`:
   ```python
   class Account:
       def __init__(self, code: str, balance: int) -> None:
           self.code = code.upper()
           self.balance = balance

       def __eq__(self, other: object) -> bool:
           return isinstance(other, Account) and self.code == other.code

       def __hash__(self) -> int:
           return hash((self.code, self.balance))
   ```
   Hãy chỉ ra **hai lỗi nghiêm trọng** vi phạm hợp đồng `__eq__` / `__hash__` của lớp trên (một lỗi xảy ra ngay lập tức dù không sửa dữ liệu, và lỗi thứ hai xảy ra khi gọi `acc.balance += 500` sau khi đã thêm `acc` vào `set`), đồng thời viết lại phiên bản chuẩn xác.

4. **Nghịch lý Ngày sinh & Quy hoạch Dung lượng Bảng băm:**  
   Một cổng chuyển mạch thanh toán cần lưu đồng thời $n = 50{,}000$ mã phiên giao dịch đang hoạt động.  
   *(a)* Dựa vào công thức xấp xỉ $P(\text{xung đột}) \approx 1 - e^{-n(n-1)/(2m)}$, kích thước bảng $m$ phải lớn tới mức nào nếu muốn ép xác suất xảy ra **dù chỉ 1 xung đột** xuống dưới $1\%$? Vì sao cách cấp phát đó phi thực tế và không cần thiết?  
   *(b)* Thay vào đó, nếu dùng Địa chỉ mở với Băm kép và giữ ngưỡng $\alpha \le 0.66$, bạn nên cấp phát kích thước nguyên tố $m$ khoảng bao nhiêu và số bước dò kỳ vọng $\approx \frac{1}{1-\alpha}$ khi đó chỉ bằng bao nhiêu?

5. **Điểm Gãy của Dò Bậc hai khi $m$ là Hợp số hoặc $\alpha \ge 0.5$:**  
   Xét bảng băm có kích thước hợp số $m = 12$ sử dụng Dò bậc hai $h(k, i) = (h'(k) + i^2) \bmod 12$. Hãy liệt kê toàn bộ tập hợp các chỉ số ngăn khác nhau mà một khóa có ngăn gốc $h'(k) = 0$ có thể chạm tới với mọi $i \ge 0$. Từ đó chỉ ra một trạng thái bảng mới chỉ chứa **4 phần tử** ($\alpha = 4/12 = 0.33 < 0.5$, còn trống tới 8 ô!) nhưng thao tác chèn khóa thứ 5 có $h'(k) = 0$ lại thất bại hoàn toàn! Giả thiết nào của Định lý Dò bậc hai đã bị vi phạm?

6. **Bài toán Định lượng Bộ nhớ Compact `dict` của CPython:**  
   Tính và so sánh dung lượng RAM thực tế cấp phát cho cấu trúc bảng băm (chưa tính bản thân các đối tượng khóa/giá trị trên Heap) trên máy 64-bit khi lưu $n = 80$ phần tử trong bảng có sức chứa $m = 128$:  
   *(a)* Kiến trúc bảng thưa cổ điển trước Python 3.6 (`128` ô $\times$ `24` byte mỗi bản ghi).  
   *(b)* Kiến trúc Compact `dict` từ Python 3.6+ (`dk_indices` gồm `128` ô kiểu `int8_t` 1-byte + `dk_entries` cấp phát tối đa $\lfloor \frac{2}{3} \times 128 \rfloor = 85$ bản ghi đặc `24`-byte). Tính tỷ lệ phần trăm bộ nhớ bảng băm tiết kiệm được!

7. **Thiết kế Kiến trúc Lai — Bảng Băm vs Cây BST Cân bằng dưới Cam kết Độ trễ Thời gian thực (SLA):**  
   Bạn đang thiết kế lõi khớp lệnh trong bộ nhớ (*in-memory order matching engine*) cho sở giao dịch chứng khoán với 3 yêu cầu: (i) liên tục lấy ra mức giá đặt mua cao nhất / đặt bán thấp nhất (*best bid / best ask*), (ii) truy vấn danh sách mọi mức giá nằm trong biên độ từ `24,500 VND` đến `25,000 VND`, và (iii) cam kết độ trễ đuôi xấu nhất (*worst-case tail latency*) **dưới $5\,\mu\text{s}$ cho mọi lệnh đơn lẻ** (không chấp nhận hiện tượng khựng vài mili-giây do băm lại toàn bảng) đồng thời vẫn cần hủy lệnh theo mã `order_id` cực nhanh. Bạn sẽ kết hợp Cây AVL / Đỏ-Đen và Bảng băm như thế nào để tối ưu cả hai nhóm thao tác?

---

> © 2026 TS. Vũ Đức Minh – Khoa Khoa học Dữ liệu & Trí tuệ Nhân tạo, Trường Đại học Kinh tế Quốc dân (NEU).
