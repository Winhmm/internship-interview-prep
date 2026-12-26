# 1327. List the Products Ordered in a Period

> **Mức độ:** Easy · **Kiến thức:** Khoảng ngày, `SUM`, `HAVING` · **Ôn lại:** [HAVING](../../sql/04-sorting-and-grouping.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/list-the-products-ordered-in-a-period/)

## 1. Đề bài

### Bối cảnh

Cửa hàng muốn biết trong tháng 2/2020, sản phẩm nào bán chạy.

### Bảng dữ liệu

**`Products`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `product_id` | `INT` | Mã sản phẩm, **khóa chính** |
| `product_name` | `VARCHAR` | Tên |
| `product_category` | `VARCHAR` | Loại |

**`Orders`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `product_id` | `INT` | Mã sản phẩm |
| `order_date` | `DATE` | Ngày đặt |
| `unit` | `INT` | Số lượng. Bảng **có thể có dòng trùng** |

### Yêu cầu

In tên và tổng số lượng của những sản phẩm được đặt **từ 100 cái trở lên trong tháng 2/2020**.

### Ví dụ

**Bảng `Products`:**

| product_id | product_name | product_category |
| ---: | :--- | :--- |
| 1 | Sách Java | Sách |
| 2 | Sách SQL | Sách |
| 3 | Tai nghe | Điện tử |

**Bảng `Orders`:**

| product_id | order_date | unit |
| ---: | :--- | ---: |
| 1 | 2020-02-05 | 60 |
| 1 | 2020-02-10 | 70 |
| 2 | 2020-01-18 | 90 |
| 2 | 2020-02-11 | 80 |
| 3 | 2020-02-17 | 20 |
| 3 | 2020-02-28 | 80 |
| 3 | 2020-03-01 | 50 |

**Kết quả cần in ra:**

| product_name | unit |
| :--- | ---: |
| Sách Java | 130 |
| Tai nghe | 100 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Products, Orders;
CREATE TABLE Products (product_id INT PRIMARY KEY, product_name VARCHAR(50), product_category VARCHAR(30));
CREATE TABLE Orders (product_id INT, order_date DATE, unit INT);

INSERT INTO Products VALUES (1, 'Sách Java', 'Sách'), (2, 'Sách SQL', 'Sách'), (3, 'Tai nghe', 'Điện tử');
INSERT INTO Orders VALUES (1, '2020-02-05', 60), (1, '2020-02-10', 70), (2, '2020-01-18', 90), (2, '2020-02-11', 80), (3, '2020-02-17', 20), (3, '2020-02-28', 80), (3, '2020-03-01', 50);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `1, 2020-02-05, 60` trong `Orders` nghĩa là "ngày 5/2/2020 có đơn đặt 60 cái sản phẩm 1".

Hai lần lọc ở hai chỗ khác nhau:

| Điều kiện | Lọc cái gì | Đặt ở |
| :--- | :--- | :--- |
| Trong tháng 2/2020 | Từng **dòng** | `WHERE` |
| Tổng từ 100 cái | Từng **nhóm** | `HAVING` |

## 3. Đáp án

```sql
SELECT p.product_name, SUM(o.unit) AS unit
FROM Orders AS o
JOIN Products AS p ON p.product_id = o.product_id
WHERE o.order_date >= '2020-02-01' AND o.order_date < '2020-03-01'
GROUP BY p.product_id, p.product_name
HAVING SUM(o.unit) >= 100;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `JOIN Products AS p` | Lấy tên sản phẩm |
| `WHERE o.order_date >= '2020-02-01' AND o.order_date < '2020-03-01'` | Chỉ giữ đơn trong tháng 2 năm 2020 |
| `GROUP BY p.product_id, p.product_name` | Mỗi sản phẩm một nhóm |
| `SUM(o.unit)` | Tổng số lượng của tháng đó |
| `HAVING SUM(o.unit) >= 100` | Chỉ giữ sản phẩm đạt từ 100 cái |

Đọc thành lời: "Trong tháng 2/2020, cộng số lượng của từng sản phẩm, giữ sản phẩm nào đạt từ 100."

### Câu lệnh chạy từng bước

**Bước 1. `JOIN`:** 7 đơn kèm tên sản phẩm.

**Bước 2. `WHERE`:** bỏ đơn tháng 1 và tháng 3, còn 5 đơn.

**Bước 3. `GROUP BY`:** 3 nhóm.

**Bước 4. `HAVING`:** sách SQL chỉ được 80 nên bị loại.

**Bước 5. `SELECT`:** in tên và tổng.

| sản phẩm | tổng tháng 2 | giữ lại? |
| :--- | ---: | :--- |
| Sách Java | 130 | Có |
| Sách SQL | 80 | Không |
| Tai nghe | 100 | Có |

Viết khoảng `>= ngày đầu tháng AND < ngày đầu tháng sau` thì không cần nhớ tháng 2 có 28 hay 29 ngày.

### Lỗi hay gặp

**1. `MONTH(order_date) = 2`.** Lấy tháng 2 của **mọi năm**.

**2. `BETWEEN '2020-02-01' AND '2020-02-28'`.** Năm nhuận thì sót ngày 29. Và nếu cột là `DATETIME` thì sót cả ngày 28 sau nửa đêm.

**3. Đặt điều kiện tháng vào `HAVING`.** Lúc đó các dòng đã gom, không còn từng ngày để xét.
