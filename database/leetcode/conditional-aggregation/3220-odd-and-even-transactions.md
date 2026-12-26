# 3220. Odd and Even Transactions

> **Mức độ:** Medium · **Kiến thức:** `SUM` với `CASE`, phép chia lấy dư · **Ôn lại:** [truy vấn báo cáo](../../sql/15-analytical-queries.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/odd-and-even-transactions/)

## 1. Đề bài

### Bối cảnh

Bảng `transactions` ghi các giao dịch theo ngày. Kế toán muốn tách mỗi ngày thành hai tổng: tổng các số tiền **lẻ** và tổng các số tiền **chẵn**.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `transaction_id` | `INT` | Mã giao dịch, không trùng nhau |
| `amount` | `INT` | Số tiền |
| `transaction_date` | `DATE` | Ngày |

### Yêu cầu

Với mỗi ngày, in `odd_sum` (tổng các `amount` lẻ) và `even_sum` (tổng các `amount` chẵn). Ngày nào không có số lẻ hoặc không có số chẵn thì ghi 0. Xếp theo ngày tăng dần.

### Ví dụ

**Bảng `transactions`:**

| transaction_id | amount | transaction_date |
| ---: | ---: | :--- |
| 1 | 150 | 2026-07-01 |
| 2 | 200 | 2026-07-01 |
| 3 | 75 | 2026-07-01 |
| 4 | 300 | 2026-07-02 |
| 5 | 50 | 2026-07-02 |
| 6 | 121 | 2026-07-03 |

**Kết quả cần in ra:**

| transaction_date | odd_sum | even_sum |
| :--- | ---: | ---: |
| 2026-07-01 | 75 | 350 |
| 2026-07-02 | 0 | 350 |
| 2026-07-03 | 121 | 0 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS transactions;
CREATE TABLE transactions (transaction_id INT PRIMARY KEY, amount INT, transaction_date DATE);

INSERT INTO transactions VALUES (1, 150, '2026-07-01'), (2, 200, '2026-07-01'), (3, 75, '2026-07-01'), (4, 300, '2026-07-02'), (5, 50, '2026-07-02'), (6, 121, '2026-07-03');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `3, 75, 2026-07-01` nghĩa là "giao dịch số 3, 75 đồng, ngày 1/7". 75 là số lẻ nên được cộng vào `odd_sum` của ngày 1/7.

Chẵn hay lẻ xét theo **số tiền** (`amount`), không phải theo mã giao dịch. Đây là chỗ nhiều người đọc nhầm.

Số lẻ là số chia 2 còn dư 1. Trong SQL viết `amount % 2 = 1`.

Mỗi ngày chỉ có **một dòng**, nhưng có **hai tổng** với hai điều kiện khác nhau. Dùng `WHERE` thì chỉ lọc được một điều kiện. Cách làm: đọc mọi dòng, dòng nào hợp điều kiện thì cộng số tiền, không hợp thì cộng 0.

## 3. Đáp án

```sql
SELECT transaction_date,
       SUM(CASE WHEN amount % 2 = 1 THEN amount ELSE 0 END) AS odd_sum,
       SUM(CASE WHEN amount % 2 = 0 THEN amount ELSE 0 END) AS even_sum
FROM transactions
GROUP BY transaction_date
ORDER BY transaction_date;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `amount % 2` | Phần dư khi chia cho 2: 1 là lẻ, 0 là chẵn |
| `CASE WHEN ... THEN amount ELSE 0 END` | Đúng điều kiện thì lấy số tiền, không thì lấy 0 |
| `SUM(CASE ...)` | Chỉ cộng những dòng đúng điều kiện |
| `GROUP BY transaction_date` | Mỗi ngày một nhóm |

Đọc thành lời: "Với mỗi ngày, cộng riêng các số tiền lẻ và cộng riêng các số tiền chẵn."

### Câu lệnh chạy từng bước

**Bước 1. `FROM transactions`:** 6 giao dịch.

**Bước 2. `GROUP BY transaction_date`:** 3 nhóm.

**Bước 3. Hai `CASE`:** mỗi dòng được chia vào đúng một trong hai cột, cột kia nhận 0.

**Bước 4. Hai `SUM`:** cộng từng cột.

**Bước 5. `ORDER BY`:** xếp theo ngày.

| ngày | amount | chia 2 dư | vào cột lẻ | vào cột chẵn |
| :--- | ---: | ---: | ---: | ---: |
| 2026-07-01 | 150 | 0 | 0 | 150 |
| 2026-07-01 | 200 | 0 | 0 | 200 |
| 2026-07-01 | 75 | 1 | 75 | 0 |
| 2026-07-02 | 300 | 0 | 0 | 300 |
| 2026-07-02 | 50 | 0 | 0 | 50 |
| 2026-07-03 | 121 | 1 | 121 | 0 |

Ngày 2/7 không có số lẻ: mọi dòng góp 0 vào cột lẻ, tổng là 0. Đúng yêu cầu mà không phải làm gì thêm.

### Lỗi hay gặp

**1. Bỏ `ELSE 0`.** Dòng không hợp điều kiện thành `NULL`. Ngày 2/7 toàn `NULL` nên `odd_sum` ra `NULL` thay vì 0.

**2. Xét `transaction_id % 2`.** Đọc lại đề: chẵn lẻ của **số tiền**.

**3. `GROUP BY transaction_date, amount % 2`.** Mỗi ngày bị tách thành hai dòng, và ngày thiếu một loại thì mất hẳn dòng đó.
