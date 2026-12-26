# 3570. Find Books with No Available Copies

> **Mức độ:** Easy · **Kiến thức:** `JOIN`, `HAVING` so với một cột · **Ôn lại:** [HAVING](../../sql/04-sorting-and-grouping.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-books-with-no-available-copies/)

## 1. Đề bài

### Bối cảnh

Thư viện có nhiều **bản** cho mỗi đầu sách. Mỗi lần có người mượn thì ghi một dòng, chưa trả thì cột ngày trả để trống.

### Bảng dữ liệu

**`library_books`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `book_id` | `INT` | Mã sách, không trùng nhau |
| `title` | `VARCHAR` | Tên sách |
| `author` | `VARCHAR` | Tác giả |
| `genre` | `VARCHAR` | Thể loại |
| `publication_year` | `INT` | Năm xuất bản |
| `total_copies` | `INT` | Thư viện có tất cả mấy bản |

**`borrowing_records`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `record_id` | `INT` | Mã lần mượn, không trùng nhau |
| `book_id` | `INT` | Mượn sách nào |
| `borrower_name` | `VARCHAR` | Ai mượn |
| `borrow_date` | `DATE` | Ngày mượn |
| `return_date` | `DATE` | Ngày trả, `NULL` nếu **chưa trả** |

### Yêu cầu

Tìm những sách **đang được mượn hết**, không còn bản nào trong kho. In thông tin sách và số người đang mượn (`current_borrowers`). Xếp `current_borrowers` giảm dần, rồi tên sách tăng dần.

### Ví dụ

**Bảng `library_books`:**

| book_id | title | author | genre | publication_year | total_copies |
| ---: | :--- | :--- | :--- | ---: | ---: |
| 1 | Rừng xa | Lê An | Truyện | 2015 | 2 |
| 2 | Bến cũ | Trần Bình | Truyện | 2010 | 3 |
| 3 | Mưa đêm | Vũ Chi | Thơ | 2020 | 1 |

**Bảng `borrowing_records`:**

| record_id | book_id | borrower_name | borrow_date | return_date |
| ---: | ---: | :--- | :--- | :--- |
| 1 | 1 | Lan | 2026-01-15 | `NULL` |
| 2 | 1 | Huy | 2026-01-20 | `NULL` |
| 3 | 1 | Mai | 2026-01-02 | 2026-01-10 |
| 4 | 2 | Tú | 2026-01-10 | `NULL` |
| 5 | 3 | Hà | 2026-02-01 | `NULL` |

**Kết quả cần in ra:**

| book_id | title | author | genre | publication_year | current_borrowers |
| ---: | :--- | :--- | :--- | ---: | ---: |
| 1 | Rừng xa | Lê An | Truyện | 2015 | 2 |
| 3 | Mưa đêm | Vũ Chi | Thơ | 2020 | 1 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS library_books, borrowing_records;
CREATE TABLE library_books (book_id INT PRIMARY KEY, title VARCHAR(50), author VARCHAR(30), genre VARCHAR(20), publication_year INT, total_copies INT);
CREATE TABLE borrowing_records (record_id INT PRIMARY KEY, book_id INT, borrower_name VARCHAR(30), borrow_date DATE, return_date DATE);

INSERT INTO library_books VALUES (1, 'Rừng xa', 'Lê An', 'Truyện', 2015, 2), (2, 'Bến cũ', 'Trần Bình', 'Truyện', 2010, 3), (3, 'Mưa đêm', 'Vũ Chi', 'Thơ', 2020, 1);
INSERT INTO borrowing_records VALUES
(1, 1, 'Lan', '2026-01-15', NULL), (2, 1, 'Huy', '2026-01-20', NULL), (3, 1, 'Mai', '2026-01-02', '2026-01-10'),
(4, 2, 'Tú', '2026-01-10', NULL), (5, 3, 'Hà', '2026-02-01', NULL);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `3, 1, Mai, 2026-01-02, 2026-01-10` nghĩa là "Mai mượn cuốn số 1 ngày 2/1 và **đã trả** ngày 10/1".

Số bản còn trong kho = tổng số bản trừ số bản **đang** được mượn. "Không còn bản nào" nghĩa là hai số đó bằng nhau.

| Sách | Tổng số bản | Đang mượn | Còn lại |
| :--- | :---: | :---: | :---: |
| Rừng xa | 2 | 2 (Lan, Huy). Mai đã trả nên không tính | 0 |
| Bến cũ | 3 | 1 | 2 |
| Mưa đêm | 1 | 1 | 0 |

"Đang mượn" dịch ra SQL là `return_date IS NULL`.

## 3. Đáp án

```sql
SELECT b.book_id, b.title, b.author, b.genre, b.publication_year,
       COUNT(*) AS current_borrowers
FROM library_books AS b
JOIN borrowing_records AS r ON r.book_id = b.book_id
WHERE r.return_date IS NULL
GROUP BY b.book_id, b.title, b.author, b.genre, b.publication_year, b.total_copies
HAVING COUNT(*) = b.total_copies
ORDER BY current_borrowers DESC, b.title;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `JOIN borrowing_records AS r` | Ghép sách với các lần mượn |
| `WHERE r.return_date IS NULL` | Chỉ giữ những lần mượn chưa trả |
| `GROUP BY b.book_id, ...` | Mỗi đầu sách một nhóm |
| `COUNT(*)` | Số người đang giữ sách |
| `HAVING COUNT(*) = b.total_copies` | Số đang mượn bằng tổng số bản, tức là hết sạch |

Đọc thành lời: "Đếm số lượt đang mượn của mỗi cuốn sách, giữ cuốn nào có số đang mượn bằng tổng số bản."

### Câu lệnh chạy từng bước

**Bước 1. `JOIN`:** 5 lần mượn, mỗi dòng kèm thông tin sách.

**Bước 2. `WHERE r.return_date IS NULL`:** bỏ lần mượn của Mai, còn 4 dòng.

**Bước 3. `GROUP BY`:** 3 nhóm.

**Bước 4. `HAVING`:** Bến cũ mới có 1 trên 3 bản được mượn nên bị loại.

**Bước 5. `ORDER BY`:** xếp theo số người mượn.

| sách | tổng số bản | đang mượn | còn lại |
| :--- | ---: | ---: | ---: |
| Rừng xa | 2 | 2 | 0 |
| Bến cũ | 3 | 1 | 2 |
| Mưa đêm | 1 | 1 | 0 |

Vì sao có `b.total_copies` trong `GROUP BY` dù không in ra? Vì `HAVING` dùng tới nó. MySQL cho bỏ, do `book_id` là khóa chính và đã xác định mọi cột khác của sách. Viết đủ thì chạy được ở mọi database.

### Lỗi hay gặp

**1. Viết `return_date = NULL`.** So sánh bằng với `NULL` không bao giờ đúng, kết quả rỗng.

**2. Quên lọc sách đã trả.** Rừng xa đếm ra 3, không bằng 2, nên bị mất khỏi kết quả.
