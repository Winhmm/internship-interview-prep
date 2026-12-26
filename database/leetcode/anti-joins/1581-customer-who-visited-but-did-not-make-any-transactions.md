# 1581. Customer Who Visited but Did Not Make Any Transactions

> **Mức độ:** Easy · **Kiến thức:** `LEFT JOIN`, `IS NULL`, `GROUP BY` · **Ôn lại:** [LEFT JOIN](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/)

## 1. Đề bài

### Bối cảnh

Trung tâm thương mại ghi mỗi **lượt ghé** của khách, và mỗi **giao dịch** thuộc về lượt ghé nào. Có lượt khách chỉ đi dạo rồi về.

### Bảng dữ liệu

**`Visits`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `visit_id` | `INT` | Mã lượt ghé, **khóa chính** |
| `customer_id` | `INT` | Khách nào |

**`Transactions`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `transaction_id` | `INT` | Mã giao dịch, **khóa chính** |
| `visit_id` | `INT` | Thuộc lượt ghé nào |
| `amount` | `INT` | Số tiền |

### Yêu cầu

Tìm những khách từng **ghé mà không mua gì**, và **số lượt** như vậy của mỗi người.

### Ví dụ

**Bảng `Visits`:**

| visit_id | customer_id |
| ---: | ---: |
| 1 | 23 |
| 2 | 9 |
| 4 | 30 |
| 5 | 54 |
| 6 | 96 |
| 7 | 54 |
| 8 | 54 |

**Bảng `Transactions`:**

| transaction_id | visit_id | amount |
| ---: | ---: | ---: |
| 2 | 5 | 310 |
| 3 | 5 | 300 |
| 9 | 5 | 200 |
| 12 | 1 | 910 |
| 13 | 2 | 970 |

**Kết quả cần in ra:**

| customer_id | count_no_trans |
| ---: | ---: |
| 30 | 1 |
| 96 | 1 |
| 54 | 2 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Visits, Transactions;
CREATE TABLE Visits (visit_id INT PRIMARY KEY, customer_id INT);
CREATE TABLE Transactions (transaction_id INT PRIMARY KEY, visit_id INT, amount INT);

INSERT INTO Visits VALUES (1, 23), (2, 9), (4, 30), (5, 54), (6, 96), (7, 54), (8, 54);
INSERT INTO Transactions VALUES (2, 5, 310), (3, 5, 300), (9, 5, 200), (12, 1, 910), (13, 2, 970);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `5, 54` trong `Visits` nghĩa là "lượt ghé số 5 là của khách 54". Dòng `2, 5, 310` trong `Transactions` nghĩa là "giao dịch số 2 diễn ra trong lượt ghé số 5, giá trị 310".

Hai bài ghép lại:

1. Tìm **lượt ghé** không có giao dịch: giống hệt bài [Khách chưa mua lần nào](./0183-customers-who-never-order.md).
2. Đếm số lượt đó **theo từng khách**: `GROUP BY`.

Khách 54 ghé ba lần: lượt 5 có mua, lượt 7 và 8 thì không. Vậy tính là **2**.

## 3. Đáp án

```sql
SELECT v.customer_id, COUNT(*) AS count_no_trans
FROM Visits AS v
LEFT JOIN Transactions AS t ON t.visit_id = v.visit_id
WHERE t.transaction_id IS NULL
GROUP BY v.customer_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `FROM Visits AS v` | Bắt đầu từ mọi lượt ghé |
| `LEFT JOIN Transactions AS t` | Ghép giao dịch nếu lượt đó có mua |
| `ON t.visit_id = v.visit_id` | Ghép theo **lượt ghé**, không theo khách |
| `WHERE t.transaction_id IS NULL` | Chỉ giữ lượt không có giao dịch |
| `GROUP BY v.customer_id` và `COUNT(*)` | Đếm số lượt như vậy của mỗi khách |

Đọc thành lời: "Lấy những lượt ghé không có giao dịch nào, rồi đếm theo từng khách."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Visits`:** 7 lượt ghé.

**Bước 2. `LEFT JOIN`:** lượt 5 có 3 giao dịch nên tách thành 3 dòng, tổng cộng 9 dòng.

**Bước 3. `WHERE ... IS NULL`:** còn 4 lượt không mua (4, 6, 7, 8).

**Bước 4. `GROUP BY` và `COUNT(*)`:** gom theo khách rồi đếm.

Bảng tạm sau `LEFT JOIN`:

| lượt | khách | giao dịch | giữ lại? |
| ---: | ---: | ---: | :--- |
| 1 | 23 | 12 | Không |
| 2 | 9 | 13 | Không |
| 4 | 30 | `NULL` | Có |
| 5 | 54 | 2 | Không |
| 5 | 54 | 3 | Không |
| 5 | 54 | 9 | Không |
| 6 | 96 | `NULL` | Có |
| 7 | 54 | `NULL` | Có |
| 8 | 54 | `NULL` | Có |

Ở đây `COUNT(*)` là đúng, vì sau `WHERE` mỗi dòng còn lại **chính là một lượt không mua**.

### Lỗi hay gặp

**1. Nối bằng khách thay vì lượt ghé.** Khách 54 đã từng mua, nên sẽ bị loại hẳn. Đề hỏi về **lượt**, không phải về người.

**2. Đếm trước, lọc sau.** Không có `WHERE` thì khách 54 đếm ra 5 dòng, vì lượt 5 bị nhân lên ba lần.
