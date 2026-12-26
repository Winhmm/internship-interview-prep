# 1934. Confirmation Rate

> **Mức độ:** Medium · **Kiến thức:** `LEFT JOIN`, `AVG`, `IF` · **Ôn lại:** [JOIN](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/confirmation-rate/)

## 1. Đề bài

### Bối cảnh

Người dùng đăng ký xong thì yêu cầu gửi tin nhắn xác nhận. Mỗi yêu cầu có kết quả: `confirmed` (đã xác nhận) hoặc `timeout` (quá hạn).

### Bảng dữ liệu

**`Signups`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `user_id` | `INT` | Mã người dùng, **khóa chính** |
| `time_stamp` | `DATETIME` | Lúc đăng ký |

**`Confirmations`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `user_id` | `INT` | Ai yêu cầu |
| `time_stamp` | `DATETIME` | Lúc yêu cầu |
| `action` | `ENUM('confirmed', 'timeout')` | Kết quả |

### Yêu cầu

**Tỷ lệ xác nhận** = số yêu cầu `confirmed` chia cho tổng số yêu cầu. Ai chưa yêu cầu lần nào thì tính là 0. In tỷ lệ của mọi người, làm tròn 2 chữ số.

### Ví dụ

**Bảng `Signups`:**

| user_id | time_stamp |
| ---: | :--- |
| 2 | 2026-01-01 07:00:00 |
| 3 | 2026-01-02 08:00:00 |
| 6 | 2026-01-03 09:00:00 |
| 7 | 2026-01-04 10:00:00 |

**Bảng `Confirmations`:**

| user_id | time_stamp | action |
| ---: | :--- | :--- |
| 2 | 2026-01-11 10:00:00 | confirmed |
| 2 | 2026-01-12 10:00:00 | timeout |
| 3 | 2026-01-06 03:30:00 | timeout |
| 3 | 2026-01-07 03:30:00 | timeout |
| 7 | 2026-01-08 10:00:00 | confirmed |
| 7 | 2026-01-09 10:00:00 | confirmed |
| 7 | 2026-01-10 10:00:00 | confirmed |

**Kết quả cần in ra:**

| user_id | confirmation_rate |
| ---: | ---: |
| 2 | 0.50 |
| 3 | 0.00 |
| 6 | 0.00 |
| 7 | 1.00 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Signups, Confirmations;
CREATE TABLE Signups (user_id INT PRIMARY KEY, time_stamp DATETIME);
CREATE TABLE Confirmations (user_id INT, time_stamp DATETIME, action ENUM('confirmed', 'timeout'), PRIMARY KEY (user_id, time_stamp));

INSERT INTO Signups VALUES (2, '2026-01-01 07:00'), (3, '2026-01-02 08:00'), (6, '2026-01-03 09:00'), (7, '2026-01-04 10:00');
INSERT INTO Confirmations VALUES
(3, '2026-01-06 03:30', 'timeout'), (3, '2026-01-07 03:30', 'timeout'),
(7, '2026-01-08 10:00', 'confirmed'), (7, '2026-01-09 10:00', 'confirmed'), (7, '2026-01-10 10:00', 'confirmed'),
(2, '2026-01-11 10:00', 'confirmed'), (2, '2026-01-12 10:00', 'timeout');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `3, 2026-01-06 03:30, timeout` trong `Confirmations` nghĩa là "người 3 yêu cầu mã xác nhận lúc 3 giờ 30 ngày 6/1, nhưng để **hết hạn** không bấm".

Mẹo cho mọi bài tính tỷ lệ: đổi mỗi dòng thành **1** (thỏa) hoặc **0** (không thỏa), rồi lấy **trung bình**. Ba số 1, 0, 1 có trung bình 0,67, đúng bằng 2 trên 3.

"Mọi người", kể cả người 6 chưa yêu cầu lần nào: `LEFT JOIN` từ `Signups`.

## 3. Đáp án

```sql
SELECT s.user_id, ROUND(AVG(IF(c.action = 'confirmed', 1, 0)), 2) AS confirmation_rate
FROM Signups AS s
LEFT JOIN Confirmations AS c ON c.user_id = s.user_id
GROUP BY s.user_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `FROM Signups AS s` | Danh sách đủ mọi người đăng ký |
| `LEFT JOIN Confirmations AS c` | Ghép các lần yêu cầu, ai chưa yêu cầu thì `NULL` |
| `IF(c.action = 'confirmed', 1, 0)` | Xác nhận thì 1, còn lại (hết hạn hoặc `NULL`) thì 0 |
| `AVG(...)` | Trung bình của các số 1 và 0, chính là tỷ lệ |
| `ROUND(..., 2)` | Làm tròn 2 chữ số |

Đọc thành lời: "Với mỗi người, đổi từng lần yêu cầu thành 1 hoặc 0 rồi lấy trung bình."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Signups`:** 4 người.

**Bước 2. `LEFT JOIN`:** thành 8 dòng, trong đó người 6 có một dòng `NULL`.

**Bước 3. `GROUP BY s.user_id`:** 4 nhóm.

**Bước 4. `AVG(IF(...))` và `ROUND`:** ra tỷ lệ của từng người.

| người | kết quả | điểm |
| ---: | :--- | ---: |
| 2 | confirmed | 1 |
| 2 | timeout | 0 |
| 3 | timeout | 0 |
| 3 | timeout | 0 |
| 6 | `NULL` | 0 |
| 7 | confirmed | 1 |
| 7 | confirmed | 1 |
| 7 | confirmed | 1 |

Người 6 có một dòng toàn `NULL`. `NULL = 'confirmed'` không đúng, nên `IF` trả về 0, và trung bình là 0. Vừa khéo đúng yêu cầu, không phải xử lý riêng.

### Lỗi hay gặp

**1. Viết `AVG(c.action = 'confirmed')`.** Trong MySQL, phép so sánh trả về 1 hoặc 0 nên cách này gọn hơn. Nhưng với người 6 nó trả về `NULL`, và trung bình ra `NULL` thay vì 0. Phải bọc thêm `COALESCE(..., 0)`.

**2. Lọc `WHERE c.action = 'confirmed'`.** Mẫu số mất hết các lần `timeout`, tỷ lệ ai cũng thành 1.
