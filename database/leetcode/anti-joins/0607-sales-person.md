# 607. Sales Person

> **Mức độ:** Easy · **Kiến thức:** `NOT IN`, truy vấn con, `JOIN` · **Ôn lại:** [LEFT JOIN](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/sales-person/)

## 1. Đề bài

### Bối cảnh

Công ty có nhân viên bán hàng, có các công ty khách hàng, và bảng đơn hàng ghi **ai bán cho công ty nào**. Cần tìm những người chưa từng làm việc với một khách hàng cụ thể.

### Bảng dữ liệu

**`SalesPerson`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `sales_id` | `INT` | Mã nhân viên bán hàng, **khóa chính** |
| `name` | `VARCHAR` | Tên |
| `salary` | `INT` | Lương |
| `commission_rate` | `INT` | Tỷ lệ hoa hồng |
| `hire_date` | `DATE` | Ngày vào làm |

**`Company`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `com_id` | `INT` | Mã công ty khách hàng, **khóa chính** |
| `name` | `VARCHAR` | Tên công ty |
| `city` | `VARCHAR` | Thành phố |

**`Orders`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `order_id` | `INT` | Mã đơn, **khóa chính** |
| `order_date` | `DATE` | Ngày đặt |
| `com_id` | `INT` | Công ty nào mua, trỏ tới `Company` |
| `sales_id` | `INT` | Ai bán, trỏ tới `SalesPerson` |
| `amount` | `INT` | Số tiền |

### Yêu cầu

In **tên** những nhân viên **không có đơn nào** với công ty tên `RED`. Người chưa bán được đơn nào cũng tính.

### Ví dụ

**Bảng `SalesPerson`:**

| sales_id | name | salary | commission_rate | hire_date |
| ---: | :--- | ---: | ---: | :--- |
| 1 | An | 1000 | 6 | 2020-04-01 |
| 2 | Bình | 1200 | 5 | 2021-05-01 |
| 3 | Chi | 650 | 12 | 2022-12-25 |
| 4 | Dũng | 900 | 25 | 2023-01-01 |

**Bảng `Company`:**

| com_id | name | city |
| ---: | :--- | :--- |
| 1 | RED | Huế |
| 2 | ORANGE | Đà Nẵng |
| 3 | GREEN | Hà Nội |

**Bảng `Orders`:**

| order_id | order_date | com_id | sales_id | amount |
| ---: | :--- | ---: | ---: | ---: |
| 1 | 2026-01-01 | 3 | 4 | 1000 |
| 2 | 2026-02-01 | 1 | 4 | 5000 |
| 3 | 2026-03-01 | 1 | 1 | 5000 |
| 4 | 2026-04-01 | 2 | 2 | 700 |

**Kết quả cần in ra:**

| name |
| :--- |
| Bình |
| Chi |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS SalesPerson, Company, Orders;
CREATE TABLE SalesPerson (sales_id INT PRIMARY KEY, name VARCHAR(30), salary INT, commission_rate INT, hire_date DATE);
CREATE TABLE Company (com_id INT PRIMARY KEY, name VARCHAR(30), city VARCHAR(30));
CREATE TABLE Orders (order_id INT PRIMARY KEY, order_date DATE, com_id INT, sales_id INT, amount INT);

INSERT INTO SalesPerson VALUES (1, 'An', 1000, 6, '2020-04-01'), (2, 'Bình', 1200, 5, '2021-05-01'), (3, 'Chi', 650, 12, '2022-12-25'), (4, 'Dũng', 900, 25, '2023-01-01');
INSERT INTO Company VALUES (1, 'RED', 'Huế'), (2, 'ORANGE', 'Đà Nẵng'), (3, 'GREEN', 'Hà Nội');
INSERT INTO Orders VALUES (1, '2026-01-01', 3, 4, 1000), (2, '2026-02-01', 1, 4, 5000), (3, '2026-03-01', 1, 1, 5000), (4, '2026-04-01', 2, 2, 700);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2, 2026-02-01, 1, 4, 5000` trong `Orders` nghĩa là "đơn số 2, bán cho công ty số 1 (RED), người bán là nhân viên số 4 (Dũng), 5000 đồng".

Câu hỏi có chữ **"không"**, nên đi vòng sẽ dễ hơn đi thẳng:

1. Tìm những người **đã** bán cho RED: An và Dũng.
2. Lấy danh sách nhân viên, **bỏ** những người đó ra: còn Bình và Chi.

Cái bẫy là Dũng: anh ta có một đơn với GREEN và một đơn với RED. Nếu chỉ lọc "đơn nào không phải của RED" thì đơn GREEN của Dũng vẫn còn, và Dũng lọt vào kết quả. Đề hỏi về **người**, không hỏi về **đơn**.

## 3. Đáp án

```sql
SELECT name
FROM SalesPerson
WHERE sales_id NOT IN (
    SELECT o.sales_id
    FROM Orders AS o
    JOIN Company AS c ON c.com_id = o.com_id
    WHERE c.name = 'RED'
);
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `SELECT o.sales_id ...` (trong ngoặc) | Danh sách mã những người đã bán cho RED |
| `JOIN Company AS c ON c.com_id = o.com_id` | `Orders` chỉ có mã công ty, phải nối sang `Company` mới biết tên |
| `WHERE c.name = 'RED'` | Chỉ giữ đơn của công ty RED |
| `WHERE sales_id NOT IN (...)` | Giữ nhân viên có mã **không nằm trong** danh sách đó |

Đọc thành lời: "Lấy tên những nhân viên mà mã của họ không nằm trong danh sách đã từng bán cho RED."

### Câu lệnh chạy từng bước

**Bước 1. Truy vấn trong ngoặc:** nối `Orders` với `Company`, giữ đơn của RED, được danh sách `4, 1`.

**Bước 2. `FROM SalesPerson`:** đọc 4 nhân viên.

**Bước 3. `WHERE ... NOT IN`:** người 1 và 4 có trong danh sách nên bị loại.

**Bước 4. `SELECT name`:** in tên hai người còn lại.

| sales_id | name | đã bán cho | giữ lại? |
| ---: | :--- | :--- | :--- |
| 1 | An | RED | Không |
| 2 | Bình | ORANGE | Có |
| 3 | Chi | (chưa có đơn) | Có |
| 4 | Dũng | GREEN,RED | Không |

**Cách khác, `NOT EXISTS`:** an toàn hơn khi cột `sales_id` của `Orders` có thể `NULL`.

```sql
SELECT name
FROM SalesPerson AS s
WHERE NOT EXISTS (
    SELECT 1
    FROM Orders AS o
    JOIN Company AS c ON c.com_id = o.com_id
    WHERE c.name = 'RED' AND o.sales_id = s.sales_id
);
```

### Lỗi hay gặp

**1. Nối ba bảng rồi `WHERE c.name <> 'RED'`.** Dũng lọt vào nhờ đơn GREEN, còn Chi bị mất vì không có đơn nào:

| name |
| :--- |
| Dũng |
| Bình |

**2. Ghi cứng `com_id = 1`.** Đề cho **tên** công ty. Ở bộ dữ liệu khác, RED có thể mang mã khác.
