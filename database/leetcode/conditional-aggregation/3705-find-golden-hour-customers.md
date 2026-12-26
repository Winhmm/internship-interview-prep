# 3705. Find Golden Hour Customers

> **Mức độ:** Medium · **Kiến thức:** `AVG` của điều kiện, `COUNT(cột)`, `HAVING` · **Ôn lại:** [truy vấn báo cáo](../../sql/15-analytical-queries.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-golden-hour-customers/)

## 1. Đề bài

### Bối cảnh

Nhà hàng muốn tìm những khách **vừa hay ghé giờ cao điểm, vừa hài lòng**, để mời làm khách VIP. Không phải đơn nào khách cũng chấm điểm.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `order_id` | `INT` | Mã đơn, không trùng nhau |
| `customer_id` | `INT` | Khách nào |
| `order_timestamp` | `DATETIME` | Thời điểm đặt |
| `order_amount` | `DECIMAL` | Số tiền |
| `payment_method` | `VARCHAR` | `cash`, `card` hoặc `app` |
| `order_rating` | `INT` | Điểm từ 1 tới 5, `NULL` nếu không chấm |

### Yêu cầu

Tìm khách thỏa **tất cả**:

- Có ít nhất **3 đơn**.
- Ít nhất **60%** số đơn vào giờ cao điểm (11:00 tới 14:00 hoặc 18:00 tới 21:00).
- Điểm trung bình của các đơn **có chấm** ít nhất 4,0.
- Đã chấm điểm ít nhất **50%** số đơn.

In `customer_id`, `total_orders`, `peak_hour_percentage` (làm tròn tới số nguyên), `average_rating` (2 chữ số). Xếp `average_rating` giảm dần, rồi `customer_id` **giảm dần**.

### Ví dụ

**Bảng `restaurant_orders`:**

| order_id | customer_id | order_timestamp | order_amount | payment_method | order_rating |
| ---: | ---: | :--- | ---: | :--- | ---: |
| 1 | 101 | 2026-03-01 12:30:00 | 25.00 | card | 5 |
| 2 | 101 | 2026-03-02 19:15:00 | 32.00 | app | 4 |
| 3 | 101 | 2026-03-03 13:45:00 | 28.00 | card | `NULL` |
| 4 | 102 | 2026-03-01 11:30:00 | 15.00 | cash | 5 |
| 5 | 102 | 2026-03-02 12:00:00 | 22.00 | card | `NULL` |
| 6 | 102 | 2026-03-03 19:00:00 | 19.00 | cash | `NULL` |
| 7 | 103 | 2026-03-01 09:00:00 | 45.00 | app | 5 |
| 8 | 103 | 2026-03-02 15:30:00 | 38.00 | app | 5 |
| 9 | 103 | 2026-03-03 12:10:00 | 40.00 | app | 5 |

**Kết quả cần in ra:**

| customer_id | total_orders | peak_hour_percentage | average_rating |
| ---: | ---: | ---: | ---: |
| 101 | 3 | 100 | 4.50 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS restaurant_orders;
CREATE TABLE restaurant_orders (order_id INT PRIMARY KEY, customer_id INT, order_timestamp DATETIME, order_amount DECIMAL(8,2), payment_method VARCHAR(10), order_rating INT);

INSERT INTO restaurant_orders VALUES
(1, 101, '2026-03-01 12:30', 25, 'card', 5), (2, 101, '2026-03-02 19:15', 32, 'app', 4), (3, 101, '2026-03-03 13:45', 28, 'card', NULL),
(4, 102, '2026-03-01 11:30', 15, 'cash', 5), (5, 102, '2026-03-02 12:00', 22, 'card', NULL), (6, 102, '2026-03-03 19:00', 19, 'cash', NULL),
(7, 103, '2026-03-01 09:00', 45, 'app', 5), (8, 103, '2026-03-02 15:30', 38, 'app', 5), (9, 103, '2026-03-03 12:10', 40, 'app', 5);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `3, 101, 2026-03-03 13:45, 28, card, NULL` nghĩa là "đơn số 3, khách 101 đặt lúc 13 giờ 45 (giờ cao điểm), 28 đồng, trả thẻ, không chấm điểm".

Mỗi điều kiện là một con số tính trên các đơn của **một khách**:

| Khách | Số đơn | Giờ cao điểm | Đã chấm | Điểm trung bình |
| :---: | :---: | :---: | :---: | :---: |
| 101 | 3 | 3 trên 3 | 2 trên 3 | (5 + 4) / 2 = 4,5 |
| 102 | 3 | 3 trên 3 | **1 trên 3** | 5 |
| 103 | 3 | **1 trên 3** | 3 trên 3 | 5 |

Chỉ khách 101 đạt cả bốn.

Chỗ tinh tế: điểm trung bình chỉ tính các đơn **có chấm**. May là `AVG` tự bỏ qua `NULL`, không phải làm gì thêm.

## 3. Đáp án

```sql
SELECT customer_id,
       COUNT(*) AS total_orders,
       ROUND(100 * AVG(TIME(order_timestamp) BETWEEN '11:00:00' AND '14:00:00'
                    OR TIME(order_timestamp) BETWEEN '18:00:00' AND '21:00:00')) AS peak_hour_percentage,
       ROUND(AVG(order_rating), 2) AS average_rating
FROM restaurant_orders
GROUP BY customer_id
HAVING COUNT(*) >= 3
   AND AVG(TIME(order_timestamp) BETWEEN '11:00:00' AND '14:00:00'
        OR TIME(order_timestamp) BETWEEN '18:00:00' AND '21:00:00') >= 0.6
   AND AVG(order_rating) >= 4.0
   AND COUNT(order_rating) >= 0.5 * COUNT(*)
ORDER BY average_rating DESC, customer_id DESC;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `TIME(order_timestamp)` | Lấy phần giờ, bỏ phần ngày |
| `... BETWEEN '11:00:00' AND '14:00:00' OR ...` | Đơn này có vào giờ cao điểm không: 1 hoặc 0 |
| `AVG(...)` của điều kiện đó | Tỷ lệ đơn vào giờ cao điểm |
| `AVG(order_rating)` | Trung bình các điểm khác `NULL` |
| `COUNT(order_rating)` | Đếm số đơn **có** chấm điểm, bỏ qua `NULL` |
| `COUNT(*)` | Đếm mọi đơn |

Đọc thành lời: "Với mỗi khách, tính số đơn, tỷ lệ giờ cao điểm, tỷ lệ có chấm và điểm trung bình, giữ khách đạt cả bốn ngưỡng."

### Câu lệnh chạy từng bước

**Bước 1. `FROM restaurant_orders`:** 9 đơn.

**Bước 2. `GROUP BY customer_id`:** 3 khách.

**Bước 3. `HAVING`:** 102 trượt vì chấm quá ít, 103 trượt vì ít đi giờ cao điểm.

**Bước 4. `SELECT`:** tính và làm tròn các con số.

**Bước 5. `ORDER BY`:** xếp cả hai cột giảm dần.

| khách | số đơn | % giờ cao điểm | đơn có chấm | điểm trung bình |
| ---: | ---: | ---: | ---: | ---: |
| 101 | 3 | 100 | 2 | 4.5000 |
| 102 | 3 | 100 | 1 | 5.0000 |
| 103 | 3 | 33 | 3 | 5.0000 |

Sự khác nhau giữa `COUNT(*)` và `COUNT(order_rating)` là điểm mấu chốt để viết điều kiện "đã chấm ít nhất một nửa".

### Lỗi hay gặp

**1. Đổi `NULL` thành 0 rồi mới lấy trung bình.** `AVG(COALESCE(order_rating, 0))` tính đơn không chấm là 0 điểm. Khách 101 tụt xuống 3,0.

**2. So `order_timestamp BETWEEN '11:00:00' AND '14:00:00'`.** Cột có cả ngày, phải lấy phần giờ bằng `TIME(...)` trước.

**3. Dùng `HOUR(...) BETWEEN 11 AND 14`.** Đơn lúc 14:59 cũng có `HOUR` là 14 nên bị tính nhầm vào giờ cao điểm.

