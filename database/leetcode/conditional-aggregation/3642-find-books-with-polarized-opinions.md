# 3642. Find Books with Polarized Opinions

> **Mức độ:** Medium · **Kiến thức:** `HAVING` nhiều điều kiện, tỷ lệ · **Ôn lại:** [truy vấn báo cáo](../../sql/15-analytical-queries.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-books-with-polarized-opinions/)

## 1. Đề bài

### Bối cảnh

Người đọc chấm sao cho sách sau mỗi lần đọc. Có những cuốn sách **người khen nức nở, người chê thậm tệ**. Đề gọi đó là sách gây tranh cãi.

### Bảng dữ liệu

**`books`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `book_id` | `INT` | Mã sách, không trùng nhau |
| `title` | `VARCHAR` | Tên sách |
| `author` | `VARCHAR` | Tác giả |
| `genre` | `VARCHAR` | Thể loại |
| `pages` | `INT` | Số trang |

**`reading_sessions`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `session_id` | `INT` | Mã lần đọc, không trùng nhau |
| `book_id` | `INT` | Đọc sách nào |
| `reader_name` | `VARCHAR` | Ai đọc |
| `pages_read` | `INT` | Đọc mấy trang |
| `session_rating` | `INT` | Chấm mấy sao, từ 1 tới 5 |

### Yêu cầu

Tìm sách thỏa **tất cả**: có ít nhất **5 lần đọc**, có ít nhất một lần chấm **từ 4 sao** và một lần chấm **từ 2 sao trở xuống**, và tỷ lệ chấm **cực đoan** (từ 4 trở lên hoặc từ 2 trở xuống) đạt **từ 0,6**.

In thông tin sách, `rating_spread` (điểm cao nhất trừ thấp nhất) và `polarization_score` (tỷ lệ cực đoan, làm tròn 2 chữ số). Xếp `polarization_score` giảm dần, rồi tên sách **giảm dần**.

### Ví dụ

**Bảng `books`:**

| book_id | title | author | genre | pages |
| ---: | :--- | :--- | :--- | ---: |
| 1 | Rừng xa | Lê An | Truyện | 180 |
| 2 | Bến cũ | Trần Bình | Truyện | 281 |
| 3 | Mưa đêm | Vũ Chi | Thơ | 90 |

**Bảng `reading_sessions`:**

| session_id | book_id | reader_name | pages_read | session_rating |
| ---: | ---: | :--- | ---: | ---: |
| 1 | 1 | Lan | 50 | 5 |
| 2 | 1 | Huy | 60 | 1 |
| 3 | 1 | Mai | 40 | 4 |
| 4 | 1 | Tú | 30 | 2 |
| 5 | 1 | Hà | 45 | 5 |
| 6 | 2 | Lan | 80 | 4 |
| 7 | 2 | Huy | 70 | 4 |
| 8 | 2 | Mai | 90 | 5 |
| 9 | 2 | Tú | 60 | 4 |
| 10 | 2 | Hà | 75 | 5 |
| 11 | 3 | Lan | 90 | 5 |
| 12 | 3 | Huy | 90 | 1 |
| 13 | 3 | Mai | 90 | 3 |
| 14 | 3 | Tú | 90 | 3 |
| 15 | 3 | Hà | 90 | 3 |

**Kết quả cần in ra:**

| book_id | title | author | genre | pages | rating_spread | polarization_score |
| ---: | :--- | :--- | :--- | ---: | ---: | ---: |
| 1 | Rừng xa | Lê An | Truyện | 180 | 4 | 1.00 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS books, reading_sessions;
CREATE TABLE books (book_id INT PRIMARY KEY, title VARCHAR(50), author VARCHAR(30), genre VARCHAR(20), pages INT);
CREATE TABLE reading_sessions (session_id INT PRIMARY KEY, book_id INT, reader_name VARCHAR(20), pages_read INT, session_rating INT);

INSERT INTO books VALUES (1, 'Rừng xa', 'Lê An', 'Truyện', 180), (2, 'Bến cũ', 'Trần Bình', 'Truyện', 281), (3, 'Mưa đêm', 'Vũ Chi', 'Thơ', 90);
INSERT INTO reading_sessions VALUES
(1, 1, 'Lan', 50, 5), (2, 1, 'Huy', 60, 1), (3, 1, 'Mai', 40, 4), (4, 1, 'Tú', 30, 2), (5, 1, 'Hà', 45, 5),
(6, 2, 'Lan', 80, 4), (7, 2, 'Huy', 70, 4), (8, 2, 'Mai', 90, 5), (9, 2, 'Tú', 60, 4), (10, 2, 'Hà', 75, 5),
(11, 3, 'Lan', 90, 5), (12, 3, 'Huy', 90, 1), (13, 3, 'Mai', 90, 3), (14, 3, 'Tú', 90, 3), (15, 3, 'Hà', 90, 3);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2, 1, Huy, 60, 1` trong `reading_sessions` nghĩa là "lần đọc số 2, Huy đọc 60 trang của cuốn số 1, chấm 1 sao".

Đề dài vì có nhiều điều kiện, nhưng mỗi điều kiện chỉ là một phép tính trên **nhóm các lần đọc của một cuốn sách**:

| Điều kiện trong đề | Viết bằng SQL |
| :--- | :--- |
| Ít nhất 5 lần đọc | `COUNT(*) >= 5` |
| Có lần chấm từ 4 sao | `MAX(session_rating) >= 4` |
| Có lần chấm từ 2 sao trở xuống | `MIN(session_rating) <= 2` |
| Tỷ lệ cực đoan từ 0,6 | trung bình của "có cực đoan không" `>= 0.6` |

Rừng xa: điểm 5, 1, 4, 2, 5, cả 5 lần đều cực đoan. Bến cũ: toàn khen, không ai chê. Mưa đêm: có khen có chê nhưng ba lần chấm 3 sao, tỷ lệ chỉ 2 trên 5.

## 3. Đáp án

```sql
SELECT b.book_id, b.title, b.author, b.genre, b.pages,
       MAX(r.session_rating) - MIN(r.session_rating) AS rating_spread,
       ROUND(AVG(r.session_rating <= 2 OR r.session_rating >= 4), 2) AS polarization_score
FROM books AS b
JOIN reading_sessions AS r ON r.book_id = b.book_id
GROUP BY b.book_id, b.title, b.author, b.genre, b.pages
HAVING COUNT(*) >= 5
   AND MAX(r.session_rating) >= 4
   AND MIN(r.session_rating) <= 2
   AND AVG(r.session_rating <= 2 OR r.session_rating >= 4) >= 0.6
ORDER BY polarization_score DESC, b.title DESC;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `MAX(...) - MIN(...)` | Khoảng cách giữa điểm cao nhất và thấp nhất |
| `r.session_rating <= 2 OR r.session_rating >= 4` | Lần chấm này có cực đoan không: 1 là có, 0 là không |
| `AVG(...)` của biểu thức đó | Trung bình của các số 1 và 0, chính là tỷ lệ |
| `HAVING ... AND ... AND ...` | Cả bốn điều kiện đều phải đúng |
| `b.title DESC` | Đề đòi tên sách cũng giảm dần, khác với đa số bài |

Đọc thành lời: "Với mỗi cuốn sách, tính số lần đọc, điểm cao nhất, thấp nhất và tỷ lệ cực đoan, giữ cuốn nào đạt cả bốn điều kiện."

### Câu lệnh chạy từng bước

**Bước 1. `JOIN`:** 15 lần đọc, mỗi dòng kèm thông tin sách.

**Bước 2. `GROUP BY`:** 3 nhóm.

**Bước 3. `HAVING`:** loại hai cuốn không đủ điều kiện.

**Bước 4. `SELECT`:** tính `rating_spread` và `polarization_score`.

**Bước 5. `ORDER BY`:** xếp giảm dần theo cả hai cột.

| sách | lần đọc | cao nhất | thấp nhất | tỷ lệ cực đoan | giữ lại? |
| :--- | ---: | ---: | ---: | ---: | :--- |
| Rừng xa | 5 | 5 | 1 | 1.00 | Có |
| Bến cũ | 5 | 5 | 4 | 1.00 | Không |
| Mưa đêm | 5 | 5 | 1 | 0.40 | Không |

### Lỗi hay gặp

**1. Thiếu điều kiện `MIN <= 2`.** Bến cũ có tỷ lệ cực đoan 1,00 vì toàn 4 và 5 sao, nhưng không ai chê. Cực đoan về **một phía** không phải là tranh cãi.

**2. So `polarization_score` đã làm tròn với 0,6.** Tỷ lệ 0,596 làm tròn thành 0,60 và lọt vào. Ở `HAVING` hãy dùng số chưa làm tròn.

**3. Xếp tên sách tăng dần theo thói quen.** Đọc kỹ phần cuối của đề.
