# 3657. Find Loyal Customers

> **Mức độ:** Medium · **Kiến thức:** `HAVING` nhiều điều kiện, đếm bằng `SUM` · **Ôn lại:** [HAVING](../../sql/04-sorting-and-grouping.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-loyal-customers/)

## 1. Đề bài

### Bối cảnh

Bảng `customer_transactions` ghi mỗi lần khách mua hàng hoặc trả hàng lấy lại tiền. Cửa hàng muốn tìm **khách trung thành**.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `transaction_id` | `INT` | Mã giao dịch, không trùng nhau |
| `customer_id` | `INT` | Khách nào |
| `transaction_date` | `DATE` | Ngày |
| `amount` | `DECIMAL` | Số tiền |
| `transaction_type` | `VARCHAR` | `purchase` (mua) hoặc `refund` (hoàn tiền) |

### Yêu cầu

Tìm khách thỏa **tất cả**: có ít nhất **3 lần mua**, hoạt động ít nhất **30 ngày**, và tỷ lệ hoàn tiền **dưới 20%** (số lần hoàn chia tổng số giao dịch). In `customer_id`, xếp tăng dần.

### Ví dụ

**Bảng `customer_transactions`:**

| transaction_id | customer_id | transaction_date | amount | transaction_type |
| ---: | ---: | :--- | ---: | :--- |
| 1 | 101 | 2026-01-05 | 150.00 | purchase |
| 2 | 101 | 2026-01-15 | 200.00 | purchase |
| 3 | 101 | 2026-02-10 | 180.00 | purchase |
| 4 | 102 | 2026-01-10 | 100.00 | purchase |
| 5 | 102 | 2026-01-12 | 120.00 | purchase |
| 6 | 102 | 2026-01-15 | 80.00 | refund |
| 7 | 102 | 2026-02-15 | 130.00 | purchase |
| 8 | 103 | 2026-01-01 | 500.00 | purchase |
| 9 | 103 | 2026-01-02 | 450.00 | purchase |
| 10 | 103 | 2026-01-03 | 400.00 | purchase |

**Kết quả cần in ra:**

| customer_id |
| ---: |
| 101 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS customer_transactions;
CREATE TABLE customer_transactions (transaction_id INT PRIMARY KEY, customer_id INT, transaction_date DATE, amount DECIMAL(10,2), transaction_type VARCHAR(20));

INSERT INTO customer_transactions VALUES
(1, 101, '2026-01-05', 150, 'purchase'), (2, 101, '2026-01-15', 200, 'purchase'), (3, 101, '2026-02-10', 180, 'purchase'),
(4, 102, '2026-01-10', 100, 'purchase'), (5, 102, '2026-01-12', 120, 'purchase'), (6, 102, '2026-01-15', 80, 'refund'), (7, 102, '2026-02-15', 130, 'purchase'),
(8, 103, '2026-01-01', 500, 'purchase'), (9, 103, '2026-01-02', 450, 'purchase'), (10, 103, '2026-01-03', 400, 'purchase');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `6, 102, 2026-01-15, 80, refund` nghĩa là "ngày 15/1, khách 102 được hoàn lại 80".

"Hoạt động ít nhất 30 ngày" nghĩa là từ giao dịch **đầu tiên** tới giao dịch **cuối cùng** cách nhau ít nhất 30 ngày.

| Khách | Lần mua | Số ngày hoạt động | Tỷ lệ hoàn | Trung thành? |
| :---: | :---: | :---: | :---: | :---: |
| 101 | 3 | 36 | 0 / 3 = 0% | Có |
| 102 | 3 | 36 | 1 / 4 = **25%** | Không |
| 103 | 3 | **2** | 0% | Không |

Cả ba điều kiện đều tính trên cả nhóm giao dịch của một khách, nên đều nằm trong `HAVING`.

## 3. Đáp án

```sql
SELECT customer_id
FROM customer_transactions
GROUP BY customer_id
HAVING SUM(transaction_type = 'purchase') >= 3
   AND DATEDIFF(MAX(transaction_date), MIN(transaction_date)) >= 30
   AND SUM(transaction_type = 'refund') / COUNT(*) < 0.2
ORDER BY customer_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `SUM(transaction_type = 'purchase')` | Đếm số lần mua: lần mua góp 1, lần hoàn góp 0 |
| `DATEDIFF(MAX(...), MIN(...))` | Số ngày từ giao dịch đầu tới giao dịch cuối |
| `SUM(transaction_type = 'refund') / COUNT(*)` | Số lần hoàn chia tổng số giao dịch |
| `HAVING ... AND ... AND ...` | Phải đạt cả ba điều kiện |

Đọc thành lời: "Với mỗi khách, đếm số lần mua, tính số ngày hoạt động và tỷ lệ hoàn, giữ khách đạt cả ba ngưỡng."

### Câu lệnh chạy từng bước

**Bước 1. `FROM`:** 10 giao dịch.

**Bước 2. `GROUP BY customer_id`:** 3 khách.

**Bước 3. `HAVING`:** kiểm tra ba điều kiện, chỉ 101 đạt cả ba.

**Bước 4. `ORDER BY`:** xếp theo mã khách.

| khách | lần mua | số ngày | tỷ lệ hoàn |
| ---: | ---: | ---: | ---: |
| 101 | 3 | 36 | 0.00 |
| 102 | 3 | 36 | 0.25 |
| 103 | 3 | 2 | 0.00 |

### Lỗi hay gặp

**1. Dùng `COUNT(*) >= 3`.** Đếm cả lần hoàn tiền. Khách mua 2 lần, hoàn 1 lần cũng lọt.

**2. `WHERE transaction_type = 'purchase'`.** Lọc mất các lần hoàn tiền trước khi đếm, tỷ lệ hoàn luôn bằng 0.

**3. Chia cho số lần mua.** Đề định nghĩa mẫu số là **tổng** giao dịch, gồm cả mua lẫn hoàn.
