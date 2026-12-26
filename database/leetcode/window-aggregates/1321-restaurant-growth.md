# 1321. Restaurant Growth

> **Mức độ:** Medium · **Kiến thức:** Trung bình trượt 7 ngày · **Ôn lại:** [window function](../../sql/10-window-functions.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/restaurant-growth/)

## 1. Đề bài

### Bối cảnh

Nhà hàng muốn xem doanh thu có tăng không. Nhìn từng ngày thì lên xuống thất thường, nên họ nhìn **trung bình 7 ngày gần nhất**.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `customer_id` | `INT` | Mã khách |
| `name` | `VARCHAR` | Tên |
| `visited_on` | `DATE` | Ngày ghé. Cùng với `customer_id` là **khóa chính** |
| `amount` | `INT` | Số tiền |

### Yêu cầu

Với mỗi ngày **có đủ 7 ngày** (ngày đó và 6 ngày trước), tính tổng tiền và trung bình mỗi ngày trong 7 ngày đó, làm tròn 2 chữ số. Xếp theo ngày. Đề bảo đảm ngày nào cũng có khách.

### Ví dụ

**Bảng `Customer`:**

| customer_id | name | visited_on | amount |
| ---: | :--- | :--- | ---: |
| 1 | An | 2026-01-01 | 100 |
| 1 | An | 2026-01-10 | 130 |
| 2 | Bình | 2026-01-02 | 110 |
| 3 | Chi | 2026-01-03 | 120 |
| 3 | Chi | 2026-01-10 | 150 |
| 4 | Dũng | 2026-01-04 | 130 |
| 5 | Em | 2026-01-05 | 110 |
| 6 | Hà | 2026-01-06 | 140 |
| 7 | Khoa | 2026-01-07 | 150 |
| 8 | Lan | 2026-01-08 | 80 |
| 9 | Minh | 2026-01-09 | 110 |

**Kết quả cần in ra:**

| visited_on | amount | average_amount |
| :--- | ---: | ---: |
| 2026-01-07 | 860 | 122.86 |
| 2026-01-08 | 840 | 120.00 |
| 2026-01-09 | 840 | 120.00 |
| 2026-01-10 | 1000 | 142.86 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Customer;
CREATE TABLE Customer (customer_id INT, name VARCHAR(30), visited_on DATE, amount INT, PRIMARY KEY (customer_id, visited_on));

INSERT INTO Customer VALUES
(1, 'An', '2026-01-01', 100), (2, 'Bình', '2026-01-02', 110), (3, 'Chi', '2026-01-03', 120), (4, 'Dũng', '2026-01-04', 130), (5, 'Em', '2026-01-05', 110),
(6, 'Hà', '2026-01-06', 140), (7, 'Khoa', '2026-01-07', 150), (8, 'Lan', '2026-01-08', 80), (9, 'Minh', '2026-01-09', 110), (1, 'An', '2026-01-10', 130), (3, 'Chi', '2026-01-10', 150);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `3, Chi, 2026-01-10, 150` nghĩa là "ngày 10/1, khách 3 tên Chi tới ăn hết 150".

Ngày 10/1 có **hai** khách. Cửa sổ "7 dòng gần nhất" sẽ sai nếu một ngày có nhiều dòng. Vì vậy:

1. Gom về mỗi ngày **một dòng**.
2. Trượt cửa sổ 7 dòng, giờ đúng là 7 ngày.
3. Bỏ 6 ngày đầu, vì chưa đủ 7.

## 3. Đáp án

```sql
SELECT visited_on, amount, ROUND(amount / 7, 2) AS average_amount
FROM (
    SELECT visited_on,
           SUM(SUM(amount)) OVER (ORDER BY visited_on ROWS BETWEEN 6 PRECEDING AND CURRENT ROW) AS amount,
           ROW_NUMBER() OVER (ORDER BY visited_on) AS day_no
    FROM Customer
    GROUP BY visited_on
) AS t
WHERE day_no >= 7
ORDER BY visited_on;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `GROUP BY visited_on` | Gom về mỗi ngày một dòng |
| `SUM(amount)` (bên trong) | Tổng tiền của **một ngày** |
| `SUM(...) OVER (ORDER BY visited_on ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)` | Cộng tổng của 6 ngày trước và ngày này |
| `ROW_NUMBER() OVER (ORDER BY visited_on)` | Ngày thứ mấy |
| `WHERE day_no >= 7` | Bỏ 6 ngày đầu vì chưa đủ 7 ngày |
| `amount / 7` | Trung bình mỗi ngày trong 7 ngày |

Đọc thành lời: "Tính tổng tiền từng ngày, rồi với mỗi ngày cộng 7 ngày gần nhất và chia 7, bỏ những ngày chưa đủ 7."

### Câu lệnh chạy từng bước

**Bước 1. `GROUP BY visited_on`:** 11 lượt khách thành 10 ngày.

**Bước 2. Hai window function:** mỗi ngày có thêm tổng 7 ngày và số thứ tự.

**Bước 3. `WHERE day_no >= 7`:** còn 4 ngày, từ 7/1 tới 10/1.

**Bước 4. `ROUND(amount / 7, 2)`:** tính trung bình.

**Bước 5. `ORDER BY`:** xếp theo ngày.

**`SUM(SUM(amount)) OVER (...)`** nhìn lạ, nhưng đọc từ trong ra: `SUM(amount)` là tổng của **một ngày** (do `GROUP BY`), rồi `SUM(...) OVER` cộng **7 ngày** đó lại. Window function chạy sau `GROUP BY` nên làm được vậy.

| ngày | tổng ngày | tổng 7 ngày | day_no |
| :--- | ---: | ---: | ---: |
| 2026-01-01 | 100 | 100 | 1 |
| 2026-01-02 | 110 | 210 | 2 |
| 2026-01-03 | 120 | 330 | 3 |
| 2026-01-04 | 130 | 460 | 4 |
| 2026-01-05 | 110 | 570 | 5 |
| 2026-01-06 | 140 | 710 | 6 |
| 2026-01-07 | 150 | 860 | 7 |
| 2026-01-08 | 80 | 840 | 8 |
| 2026-01-09 | 110 | 840 | 9 |
| 2026-01-10 | 280 | 1000 | 10 |

`ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`: từ 6 dòng trước tới dòng này, đủ 7.

### Lỗi hay gặp

**1. `7 PRECEDING`.** Thành cửa sổ 8 ngày.

**2. Không gom theo ngày trước.** Ngày 10/1 ra hai dòng, và cửa sổ của nó chỉ trải trên 6 ngày.

**3. Lọc `day_no` cùng cấp.** Window function chưa tính xong lúc `WHERE` chạy, nên phải bọc trong bảng con.
