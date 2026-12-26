# 1633. Percentage of Users Attended a Contest

> **Mức độ:** Easy · **Kiến thức:** Truy vấn con trong `SELECT`, `ORDER BY` nhiều cột · **Ôn lại:** [GROUP BY](../../sql/04-sorting-and-grouping.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/percentage-of-users-attended-a-contest/)

## 1. Đề bài

### Bối cảnh

Trang web có danh sách người dùng, và danh sách ai đăng ký cuộc thi nào.

### Bảng dữ liệu

**`Users`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `user_id` | `INT` | Mã người dùng, **khóa chính** |
| `user_name` | `VARCHAR` | Tên |

**`Register`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `contest_id` | `INT` | Mã cuộc thi |
| `user_id` | `INT` | Ai đăng ký. Hai cột cùng nhau là **khóa chính** |

### Yêu cầu

Với mỗi cuộc thi, tính **phần trăm người dùng** đã đăng ký, làm tròn 2 chữ số. Xếp phần trăm giảm dần, bằng nhau thì mã cuộc thi tăng dần.

### Ví dụ

**Bảng `Users`:**

| user_id | user_name |
| ---: | :--- |
| 2 | Bình |
| 6 | An |
| 7 | Chi |

**Bảng `Register`:**

| contest_id | user_id |
| ---: | ---: |
| 208 | 2 |
| 208 | 6 |
| 208 | 7 |
| 209 | 2 |
| 209 | 6 |
| 209 | 7 |
| 210 | 2 |
| 210 | 6 |
| 215 | 6 |
| 215 | 7 |

**Kết quả cần in ra:**

| contest_id | percentage |
| ---: | ---: |
| 208 | 100.00 |
| 209 | 100.00 |
| 210 | 66.67 |
| 215 | 66.67 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Users, Register;
CREATE TABLE Users (user_id INT PRIMARY KEY, user_name VARCHAR(30));
CREATE TABLE Register (contest_id INT, user_id INT, PRIMARY KEY (contest_id, user_id));

INSERT INTO Users VALUES (6, 'An'), (2, 'Bình'), (7, 'Chi');
INSERT INTO Register VALUES (215, 6), (209, 2), (208, 2), (210, 6), (208, 6), (209, 7), (209, 6), (215, 7), (208, 7), (210, 2);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `215, 6` trong `Register` nghĩa là "người dùng 6 (An) đăng ký cuộc thi 215".

Tử số: số người đăng ký **từng** cuộc thi, có từ `GROUP BY contest_id`.

Mẫu số: tổng số người dùng, là **một con số chung** cho mọi dòng, lấy từ bảng khác. Đặt một truy vấn con ngay trong `SELECT` là được.

## 3. Đáp án

```sql
SELECT contest_id,
       ROUND(100 * COUNT(*) / (SELECT COUNT(*) FROM Users), 2) AS percentage
FROM Register
GROUP BY contest_id
ORDER BY percentage DESC, contest_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `GROUP BY contest_id` | Mỗi cuộc thi một nhóm |
| `COUNT(*)` | Số người đăng ký cuộc thi đó |
| `(SELECT COUNT(*) FROM Users)` | Tổng số người dùng, một con số chung cho mọi dòng |
| `100 * ... / ...` | Đổi ra phần trăm |
| `ORDER BY percentage DESC, contest_id` | Phần trăm cao lên trước, bằng nhau thì mã nhỏ lên trước |

Đọc thành lời: "Đếm số người đăng ký từng cuộc thi, chia cho tổng số người dùng, đổi ra phần trăm rồi xếp."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Register`:** 10 lượt đăng ký.

**Bước 2. `GROUP BY contest_id`:** 4 nhóm.

**Bước 3. Truy vấn con:** đếm được 3 người dùng.

**Bước 4. Phép tính:** mỗi nhóm chia cho 3 rồi nhân 100, làm tròn.

**Bước 5. `ORDER BY`:** xếp hai cấp.

`(SELECT COUNT(*) FROM Users)` trả về đúng một số: 3. MySQL chỉ tính nó **một lần**, không phải mỗi nhóm một lần, vì nó không phụ thuộc gì vào dòng bên ngoài.

| Cuộc thi | Số người | Phép tính | Phần trăm |
| :---: | :---: | :--- | ---: |
| 208 | 3 | 100 × 3 / 3 | 100 |
| 209 | 3 | 100 × 3 / 3 | 100 |
| 210 | 2 | 100 × 2 / 3 | 66,67 |
| 215 | 2 | 100 × 2 / 3 | 66,67 |

`ORDER BY percentage DESC, contest_id`: so phần trăm trước, **bằng nhau** mới so tới mã.

### Lỗi hay gặp

**1. Lấy tổng từ `Register`.** Người chưa đăng ký cuộc thi nào không có mặt ở đó, mẫu số bị thiếu.

**2. Viết `ORDER BY percentage, contest_id DESC`.** `DESC` chỉ áp dụng cho cột **ngay trước** nó.

**3. Làm tròn trước khi nhân:** `100 * ROUND(COUNT(*) / 3, 2)` ra 67 thay vì 66,67.
