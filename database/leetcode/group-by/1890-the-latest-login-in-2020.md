# 1890. The Latest Login in 2020

> **Mức độ:** Easy · **Kiến thức:** `MAX`, `WHERE` theo khoảng thời gian · **Ôn lại:** [GROUP BY](../../sql/04-sorting-and-grouping.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/the-latest-login-in-2020/)

## 1. Đề bài

### Bối cảnh

Bảng `Logins` ghi mọi lần đăng nhập của người dùng, qua nhiều năm.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `user_id` | `INT` | Mã người dùng |
| `time_stamp` | `DATETIME` | Thời điểm đăng nhập. Hai cột cùng nhau là **khóa chính** |

### Yêu cầu

Với mỗi người, tìm lần đăng nhập **muộn nhất trong năm 2020**. Ai không đăng nhập trong năm 2020 thì không in.

### Ví dụ

**Bảng `Logins`:**

| user_id | time_stamp |
| ---: | :--- |
| 6 | 2019-03-07 00:18:15 |
| 6 | 2020-06-30 15:06:07 |
| 6 | 2021-04-21 14:06:06 |
| 8 | 2020-02-01 05:10:53 |
| 8 | 2020-12-31 23:46:50 |
| 14 | 2019-07-14 09:00:00 |

**Kết quả cần in ra:**

| user_id | last_stamp |
| ---: | :--- |
| 6 | 2020-06-30 15:06:07 |
| 8 | 2020-12-31 23:46:50 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Logins;
CREATE TABLE Logins (user_id INT, time_stamp DATETIME, PRIMARY KEY (user_id, time_stamp));

INSERT INTO Logins VALUES (6, '2020-06-30 15:06:07'), (6, '2021-04-21 14:06:06'), (6, '2019-03-07 00:18:15'), (8, '2020-02-01 05:10:53'), (8, '2020-12-31 23:46:50'), (14, '2019-07-14 09:00:00');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `8, 2020-02-01 05:10:53` nghĩa là "người dùng 8 đăng nhập lúc 5 giờ 10 phút 53 giây, ngày 1/2/2020".

Hai việc theo đúng thứ tự: **lọc** năm 2020 trước, rồi mới lấy lần **muộn nhất** của mỗi người.

Làm ngược lại là sai: lần muộn nhất của người 6 là năm 2021. Lọc sau thì người 6 biến mất, dù họ có đăng nhập năm 2020.

Người 14 chỉ đăng nhập năm 2019, sau khi lọc không còn dòng nào, nên tự động không được in.

## 3. Đáp án

```sql
SELECT user_id, MAX(time_stamp) AS last_stamp
FROM Logins
WHERE time_stamp >= '2020-01-01' AND time_stamp < '2021-01-01'
GROUP BY user_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `WHERE time_stamp >= '2020-01-01'` | Từ đầu năm 2020 |
| `AND time_stamp < '2021-01-01'` | Tới trước giây đầu tiên của năm 2021 |
| `GROUP BY user_id` | Mỗi người một nhóm |
| `MAX(time_stamp)` | Thời điểm lớn nhất, tức là muộn nhất |

Đọc thành lời: "Chỉ xét năm 2020, với mỗi người lấy lần đăng nhập muộn nhất."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Logins`:** 6 lần đăng nhập.

**Bước 2. `WHERE`:** còn 3 lần trong năm 2020.

**Bước 3. `GROUP BY user_id`:** 2 nhóm, người 6 và người 8.

**Bước 4. `MAX(time_stamp)`:** lấy thời điểm muộn nhất của mỗi nhóm.

| người | thời điểm | trong năm 2020? |
| ---: | :--- | :--- |
| 6 | 2019-03-07 00:18:15 | Không |
| 6 | 2020-06-30 15:06:07 | Có |
| 6 | 2021-04-21 14:06:06 | Không |
| 8 | 2020-02-01 05:10:53 | Có |
| 8 | 2020-12-31 23:46:50 | Có |
| 14 | 2019-07-14 09:00:00 | Không |

Viết `WHERE YEAR(time_stamp) = 2020` cũng cho kết quả đúng và ngắn hơn. Đáp án dùng khoảng vì khi bảng lớn, cách đó mới [tận dụng được index](../../performance/03-query-optimization.md#21-đừng-đặt-hàm-lên-cột).

### Lỗi hay gặp

**1. Viết `BETWEEN '2020-01-01' AND '2020-12-31'`.** Cột có cả giờ, và `'2020-12-31'` được hiểu là **0 giờ** ngày 31. Lần đăng nhập lúc 23:46 ngày 31/12 bị bỏ sót, người 8 ra sai:

| user_id | last_stamp |
| ---: | :--- |
| 6 | 2020-06-30 15:06:07 |
| 8 | 2020-02-01 05:10:53 |

**2. Lấy `MAX` trước, lọc năm ở `HAVING`.** Người 6 biến mất vì lần muộn nhất của họ là năm 2021.
