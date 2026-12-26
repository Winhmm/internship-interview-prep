# 1148. Article Views I

> **Mức độ:** Easy · **Kiến thức:** `DISTINCT`, `AS`, `ORDER BY` · **Ôn lại:** [WHERE, ORDER BY](../../sql/01-fundamentals.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/article-views-i/)

## 1. Đề bài

### Bối cảnh

Một trang web ghi lại mỗi lần có người đọc bài viết. Mỗi lượt đọc là một dòng trong bảng `Views`: bài nào, ai viết, ai đọc, ngày nào. Tác giả cũng có thể tự vào đọc bài của mình.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `article_id` | `INT` (số nguyên) | Mã bài viết |
| `author_id` | `INT` | Mã **tác giả**, người viết bài |
| `viewer_id` | `INT` | Mã **người đọc** |
| `view_date` | `DATE` (ngày) | Ngày đọc |

Bảng này **không có khóa chính**, nên có thể có những dòng giống hệt nhau.

Nếu `author_id` và `viewer_id` trong cùng một dòng **bằng nhau** thì đó là cùng một người.

### Yêu cầu

Tìm mã của những tác giả đã **tự đọc ít nhất một bài viết của chính mình**.

- Cột kết quả phải tên là `id`.
- Xếp theo `id` **tăng dần**.

### Ví dụ

**Dữ liệu trong bảng `Views`:**

| article_id | author_id | viewer_id | view_date |
| ---: | ---: | ---: | :--- |
| 1 | 7 | 3 | 2024-05-01 |
| 2 | 7 | 7 | 2024-05-01 |
| 2 | 7 | 7 | 2024-05-02 |
| 3 | 4 | 4 | 2024-05-03 |
| 4 | 5 | 6 | 2024-05-03 |

**Kết quả cần in ra:**

| id |
| ---: |
| 4 |
| 7 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Views;
CREATE TABLE Views (
    article_id INT,
    author_id INT,
    viewer_id INT,
    view_date DATE
);

INSERT INTO Views (article_id, author_id, viewer_id, view_date) VALUES
(1, 7, 3, '2024-05-01'),
(2, 7, 7, '2024-05-01'),
(2, 7, 7, '2024-05-02'),
(3, 4, 4, '2024-05-03'),
(4, 5, 6, '2024-05-03');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:**

- Dòng 1, `1, 7, 3`: "Bài số 1 do người số 7 viết, người số 3 đọc." Hai người khác nhau.
- Dòng 2, `2, 7, 7`: "Bài số 2 do người số 7 viết, và **chính người số 7** đọc."

**Dịch câu "tự đọc bài của chính mình" sang dữ liệu:** người viết và người đọc là một, tức là hai ô `author_id` và `viewer_id` trên **cùng một dòng** bằng nhau.

**Chữ "ít nhất một"** nghĩa là đọc một lần hay nhiều lần đều tính, nhưng mỗi tác giả chỉ cần nêu tên **một lần**. Người số 7 tự đọc hai lần, vẫn chỉ in số 7 một lần.

**Dịch từng phần của đề sang SQL:**

| Đề nói | SQL viết |
| :--- | :--- |
| Mã tác giả | `author_id` |
| Tự đọc bài của mình | `WHERE author_id = viewer_id` |
| Mỗi người một lần | `DISTINCT` |
| Cột tên là `id` | `AS id` |
| Xếp tăng dần | `ORDER BY` |

## 3. Đáp án

```sql
SELECT
    DISTINCT author_id AS id
FROM Views
WHERE author_id = viewer_id
ORDER BY author_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Từ | Nghĩa |
| :--- | :--- |
| `SELECT` | Chọn cột muốn in |
| `DISTINCT` | Bỏ những dòng kết quả bị trùng, mỗi giá trị chỉ in một lần |
| `AS id` | Đặt tên cho cột kết quả là `id`. Bảng gốc không bị đổi tên |
| `FROM Views` | Lấy dữ liệu từ bảng `Views` |
| `WHERE` | Điều kiện để giữ lại một dòng |
| `ORDER BY` | Sắp xếp kết quả. Mặc định là **từ nhỏ tới lớn** |

Đọc thành lời: "Lấy mã những tác giả từng xem bài của chính mình, mỗi người in một lần, xếp tăng dần."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Views`:** mở bảng, có 5 dòng.

**Bước 2. `WHERE author_id = viewer_id`:** với từng dòng, so hai ô với nhau:

| Bài viết | Tác giả | Người đọc | Bằng nhau? | Kết luận |
| :---: | :---: | :---: | :---: | :--- |
| 1 | 7 | 3 | Không | Loại |
| 2 | 7 | 7 | Có | **Giữ** |
| 2 | 7 | 7 | Có | **Giữ** |
| 3 | 4 | 4 | Có | **Giữ** |
| 4 | 5 | 6 | Không | Loại |

**Bước 3. `SELECT author_id AS id`:** chỉ lấy cột tác giả. Lúc này có ba giá trị: 7, 7, 4.

**Bước 4. `DISTINCT`:** số 7 xuất hiện hai lần, bỏ bớt một. Còn 7 và 4.

**Bước 5. `ORDER BY author_id`:** xếp từ nhỏ tới lớn, thành 4 rồi 7.

### Lỗi hay gặp

**1. Quên `DISTINCT`.** Số 7 bị in hai lần:

| id |
| ---: |
| 4 |
| 7 |
| 7 |

**2. Quên `AS id`.** Số liệu đúng nhưng cột mang tên `author_id`, không đúng yêu cầu của đề.

**3. Quên `ORDER BY`.** Khi đó SQL không hứa in theo thứ tự nào. Có lúc tình cờ đúng, có lúc không.

**4. Viết `WHERE author_id = 'viewer_id'`.** Đặt trong nháy thì `viewer_id` thành một **chữ**, không còn là tên cột nữa.
