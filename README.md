# 🐍 DSAI1002 – Cấu trúc dữ liệu và Giải thuật với Python (Data Structures and Algorithms in Python)

🌐 **Ngôn ngữ / Language:** 🇻🇳 **Tiếng Việt** | [🇬🇧 English Version (README-en.md)](README-en.md)

> **Giảng viên:** TS. Vũ Đức Minh (`minhvd@neu.edu.vn`)  
> **Đơn vị phụ trách:** Khoa Khoa học dữ liệu và Trí tuệ nhân tạo – Trường Đại học Kinh tế Quốc dân (NEU)  
> **Số tín chỉ:** 3 Tín chỉ (45h lý thuyết, 22.5h thực hành, 90h tự học)  
> **Đề cương chi tiết học phần:** Xem tệp [syllabus-vn.md](syllabus-vn.md)

---

## 📌 1. Giới thiệu Học phần & Mục tiêu

Học phần **Cấu trúc dữ liệu và Giải thuật với Python (DSAI1002)** cung cấp kiến thức nền tảng và chuyên sâu về các cấu trúc dữ liệu cơ bản (Mảng, Danh sách liên kết, Ngăn xếp, Hàng đợi, Cây, Bảng băm) và các thuật toán cốt lõi (Tìm kiếm, Sắp xếp, Duyệt cây, Quy hoạch động, Chia để trị). 

Sinh viên được hướng dẫn tự cài đặt (implement from scratch) các cấu trúc dữ liệu và giải thuật bằng **Python**, phân tích độ phức tạp thời gian/bộ nhớ (Big-O notation) và áp dụng vào bài toán thực tế trong Kinh doanh & Tài chính.

### 🎯 Mục tiêu & Chuẩn đầu ra (CLOs):
1. **Phân tích độ phức tạp (G1):** Sử dụng ký hiệu Big-O đánh giá độ phức tạp thời gian và bộ nhớ của thuật toán.
2. **Cấu trúc dữ liệu & Thuật toán (G2):** Thành thạo các ADT, cấu trúc dữ liệu cơ bản & nâng cao và cài đặt từ đầu.
3. **Ứng dụng giải bài toán (G3):** Lựa chọn và thiết kế giải thuật tối ưu cho các bài toán thực tế.
4. **Năng lực tự chủ (G4):** Nâng cao tư duy độc lập, tự học và kỹ năng làm việc nhóm.

---

## 📚 2. Ma trận Bài giảng, Tài liệu & Bài tập Thực hành (Course Matrix by Parts)

Bảng dưới đây tổng hợp chi tiết tài liệu học tập, bài giảng Markdown, slide, bài tập thực hành và lời giải được tổ chức theo các **Phần học (Part)**:

| Phần | Chủ đề chính (Tiếng Việt) | Bài giảng & Bài đọc (.md) | Slide bài giảng | Bài tập Thực hành | Trạng thái |
|:---:|:---|:---|:---:|:---:|:---:|
| **Part 1** | **Giới thiệu Môn học** | • [Bài giảng: Giới thiệu Học phần & Phân tích Tổng quan](lectures/part-01-gioi-thieu-mon-hoc/introduction-1-vn.md) | • [Slide: Giới thiệu Môn học](lectures/part-01-gioi-thieu-mon-hoc/part-01-slide-course-introduction.pdf) | • [Bài tập: Practice Set 1](lectures/part-01-gioi-thieu-mon-hoc/part-01-practice-set-1.pdf) | ✅ *Đã sẵn sàng* |
| **Part 2** | **ADT & Lập trình Hướng đối tượng (OOP)** | • [Bài giảng: Lập trình Hướng đối tượng (OOP)](lectures/part-02-adt-va-oop/oop-vn.md) | • [Slide: OOP 1](lectures/part-02-adt-va-oop/part-02-slide-oop-1.pdf)<br>• [Slide: OOP 2](lectures/part-02-adt-va-oop/part-02-slide-oop-2.pdf) | • [Bài tập: OOP & ADT Exercise](lectures/part-02-adt-va-oop/part_02_oop_adt_exercise.pdf) | ✅ *Đã sẵn sàng* |
| **Part 3** | **Thuật toán & Phân tích Độ phức tạp** | • [Bài giảng: Thuật toán là gì? Nhập môn Phân tích Thuật toán](lectures/part-03-thuat-toan-va-do-phuc-tap/introduction-to-algorithm-1-vn.md)<br>• [Bài giảng: Độ phức tạp thuật toán và Ký hiệu tiệm cận](lectures/part-03-thuat-toan-va-do-phuc-tap/complexity-analysis-2-vn.md)<br>• [Bài giảng: Master Theorem, Phương trình truy hồi và Phân tích khấu hao](lectures/part-03-thuat-toan-va-do-phuc-tap/master-theorem-vn.md)<br>• [Bài giảng (PDF - EN)](lectures/part-03-thuat-toan-va-do-phuc-tap/part03-lecture-notes-en.pdf) \| [(PDF - VN)](lectures/part-03-thuat-toan-va-do-phuc-tap/part03-lecture-notes-vn.pdf) | • [Slide: Thuật toán & Mã giả](lectures/part-03-thuat-toan-va-do-phuc-tap/part03-algorithm-pseudocode-en.pdf)<br>• [Slide: Độ phức tạp & Big-O](lectures/part-03-thuat-toan-va-do-phuc-tap/part03-complexity-bigOnotations-en.pdf)<br>• [Slide: Đệ quy & Định lý Master](lectures/part-03-thuat-toan-va-do-phuc-tap/part03-master-theorem-en.pdf) | • [Bài tập: Phân tích độ phức tạp (.md)](lectures/part-03-thuat-toan-va-do-phuc-tap/part03-practice-problems-vn.md)<br>• [Bài tập: Practice Exercises (.pdf)](lectures/part-03-thuat-toan-va-do-phuc-tap/part03-pseudocode-basic-counting-en.pdf) | ✅ *Đã sẵn sàng* |
| **Part 4** | **Thuật toán Tìm kiếm, Chọn lọc & Sắp xếp** | • [Bài giảng (PDF)](lectures/part-04-tim-kiem-va-sap-xep/part04-lecture-notes-en.pdf) | • [Slide: Thuật toán Sắp xếp](lectures/part-04-tim-kiem-va-sap-xep/part04-sorting-en.pdf)<br>• [Slide: Tìm kiếm & Chọn lọc](lectures/part-04-tim-kiem-va-sap-xep/part04-selection-searching.pdf) | • [Bài tập: Thực hành Tìm kiếm & Sắp xếp (.md)](lectures/part-04-tim-kiem-va-sap-xep/part04-practice-vn.md) | ✅ *Đã sẵn sàng* |
| **Part 5** | **Cấu trúc Dữ liệu Tuyến tính** | • [Bài giảng: Danh sách liên kết (Linked Lists)](lectures/part-05-cau-truc-du-lieu-tuyen-tinh/part05-linked-list-vn.md) | • [Slide: Tổng quan CTDL & ADT](lectures/part-05-cau-truc-du-lieu-tuyen-tinh/part05-data-structures-review-slide-en.pdf)<br>• [Slide: Mảng & Danh sách liên kết](lectures/part-05-cau-truc-du-lieu-tuyen-tinh/part05-array-linked-lists-slide-en.pdf)<br>• [Slide: Stack, Queue & Deque](lectures/part-05-cau-truc-du-lieu-tuyen-tinh/part06-stack-queue-deque-slide-en.pdf) | • [Bài tập: Thực hành Danh sách liên kết (.md)](lectures/part-05-cau-truc-du-lieu-tuyen-tinh/part05-practice-vn.md) | ✅ *Đã sẵn sàng* |
| **Part 6** | **Cây & Cây Tìm kiếm Nhị phân (Trees, BST & AVL)** | • [Bài giảng: Cây, Cây Tìm kiếm Nhị phân (BST) & Cây Cân bằng AVL](lectures/part-06-cay-va-cay-tim-kiem-nhi-phan/part06-trees-bst-avl-vn.md) | - | • [Bài tập: Thực hành Cây, BST & AVL (.md)](lectures/part-06-cay-va-cay-tim-kiem-nhi-phan/part06-practice-vn.md) | ✅ *Đã sẵn sàng* |
| **Part 7** | **Hàng đợi Ưu tiên & Cấu trúc Heap** | • [Bài giảng: Hàng đợi Ưu tiên, Cấu trúc Heap & Heap Sort](lectures/part-07-hang-doi-uu-tien-va-heap/part07-priority-queue-heap-vn.md) | - | • [Bài tập: Thực hành Hàng đợi ưu tiên & Heap (.md)](lectures/part-07-hang-doi-uu-tien-va-heap/part07-practice-vn.md) | ✅ *Đã sẵn sàng* |
| **Part 8** | **Hàm băm & Bảng băm (Hash Tables)** | • [Bài giảng: Hàm băm, Bảng băm & Chiến lược Xử lý Đụng độ](lectures/part-08-ham-bam-va-bang-bam/part08-hash-tables-vn.md) | - | • [Bài tập: Thực hành Hàm băm & Bảng băm (.md)](lectures/part-08-ham-bam-va-bang-bam/part08-practice-vn.md) | ✅ *Đã sẵn sàng* |
| **Part 9** | **Đồ thị & Thuật toán Đồ thị (Graphs)** | • [Bài giảng: Đồ thị & Các Thuật toán Đồ thị Cốt lõi](lectures/part-09-do-thi-va-thuat-toan-do-thi/part09-graphs-algorithms-vn.md) | - | • [Bài tập: Thực hành Thuật toán Đồ thị (.md)](lectures/part-09-do-thi-va-thuat-toan-do-thi/part09-practice-vn.md) | ✅ *Đã sẵn sàng* |

---

## 📝 3. Đề thi, Đánh giá & Tài liệu Ôn tập (Exams & Assessments)

| Tài liệu Ôn tập | Phiếu bài tập / Worksheet (PDF) |
|:---|:---|
| **Bộ bài tập ôn tập: Danh sách liên kết** | • [Phiếu bài tập (PDF)](lectures/exams/sample-exercise-linked-list-worksheet-en.pdf) |
| **Bộ bài tập ôn tập: Stack, Queue & Deque** | • [Phiếu bài tập (PDF)](lectures/exams/sample-exercise-stack-queue-deque-worksheet-en.pdf) |
| **Bộ bài tập ôn tập: Master Theorem, Tìm kiếm & Sắp xếp** | • [Phiếu bài tập (PDF)](lectures/exams/sample-exercise-introductory-worksheet-en.pdf) |

---

## 📖 4. Sách tham khảo (References & Textbooks)

| Bìa sách | Tài liệu | Tác giả | Nhà xuất bản | ISBN | Liên kết |
|:---:|:---|:---|:---|:---:|:---:|
| <img src="assets/images/data-structure-algorithmic-thinking-karumanchi-cover.jpg" alt="Data Structure and Algorithmic Thinking with Python" width="90" /> | **Data Structure and Algorithmic Thinking with Python** | Narasimha Karumanchi | CareerMonk Publications, 2020 | 9788194254003 | [Thông tin sách](https://careermonk.com/) |
| <img src="assets/images/fundamentals-python-data-structures-lambert-cover.jpg" alt="Fundamentals of Python: Data Structures" width="90" /> | **Fundamentals of Python: Data Structures**, 2nd Edition | Kenneth A. Lambert | Cengage Learning, 2019 | 9780357122754 | [Thông tin sách](https://www.cengage.com/c/fundamentals-of-python-data-structures-2e-lambert/9780357122754) |
| <img src="assets/images/data-structures-algorithms-goodrich-cover.jpg" alt="Data Structures and Algorithms in Python" width="90" /> | **Data Structures and Algorithms in Python** | Michael T. Goodrich, Roberto Tamassia, Michael H. Goldwasser | Wiley, 2013 | 9781118290279 | [Thông tin sách](https://www.wiley.com/en-us/Data+Structures+and+Algorithms+in+Python-p-9781118290279) |
| <img src="assets/images/data-structures-algorithms-necaise-cover.jpg" alt="Data Structures and Algorithms Using Python" width="90" /> | **Data Structures and Algorithms Using Python** | Rance D. Necaise | Wiley, 2011 | 9780470618295 | [Thông tin sách](https://www.wiley.com/en-us/Data+Structures+and+Algorithms+Using+Python-p-9780470618295) |

---

> © 2026 TS. Vũ Đức Minh - Khoa Khoa học dữ liệu & Trí tuệ nhân tạo (NEU).
