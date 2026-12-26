# 1164. Product Price at a Given Date

> **Mức độ:** Medium · **Kiến thức:** Window function, `COALESCE` · **Ôn lại:** [window function](../../sql/10-window-functions.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/product-price-at-a-given-date/)

## 1. Đề bài

### Bối cảnh

Mỗi lần sản phẩm đổi giá, cửa hàng ghi một dòng. Trước lần đổi đầu tiên, sản phẩm nào cũng có giá **10**.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `product_id` | `INT` | Mã sản phẩm |
| `new_price` | `INT` | Giá mới |
| `change_date` | `DATE` | Ngày đổi. Cùng với `product_id` là **khóa chính** |

### Yêu cầu

Tìm giá của **mọi** sản phẩm vào ngày **16/08/2026**.

### Ví dụ

**Bảng `Products`:**

| product_id | new_price | change_date |
| ---: | ---: | :--- |
| 1 | 20 | 2026-08-14 |
| 1 | 30 | 2026-08-15 |
| 1 | 35 | 2026-08-16 |
| 2 | 50 | 2026-08-14 |
| 2 | 65 | 2026-08-17 |
| 3 | 20 | 2026-08-18 |

**Kết quả cần in ra:**

| product_id | price |
| ---: | ---: |
| 1 | 35 |
| 2 | 50 |
| 3 | 10 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Products;
CREATE TABLE Products (product_id INT, new_price INT, change_date DATE, PRIMARY KEY (product_id, change_date));

INSERT INTO Products VALUES (1, 20, '2026-08-14'), (2, 50, '2026-08-14'), (1, 30, '2026-08-15'), (1, 35, '2026-08-16'), (2, 65, '2026-08-17'), (3, 20, '2026-08-18');
```

</details>

## 2. Hiểu đề

Giá vào một ngày là giá của **lần đổi gần nhất tính tới ngày đó**.

| Sản phẩm | Các lần đổi tới hết 16/8 | Giá ngày 16/8 |
| :---: | :--- | :---: |
| 1 | 14/8: 20, 15/8: 30, 16/8: 35 | 35 |
| 2 | 14/8: 50 | 50 |
| 3 | Chưa đổi lần nào | 10 |

Sản phẩm 3 là cái bẫy: lọc theo ngày thì nó **biến mất**. Phải bắt đầu từ danh sách **mọi** sản phẩm.

## 3. Đáp án

```sql
SELECT p.product_id, COALESCE(t.new_price, 10) AS price
FROM (SELECT DISTINCT product_id FROM Products) AS p
LEFT JOIN (
    SELECT product_id, new_price,
           ROW_NUMBER() OVER (PARTITION BY product_id ORDER BY change_date DESC) AS rn
    FROM Products
    WHERE change_date <= '2026-08-16'
) AS t ON t.product_id = p.product_id AND t.rn = 1;
```

## 4. Giải thích đáp án

**Bảng `t`**, các lần đổi tới hết ngày 16/8, đánh số từ mới nhất:

| product_id | new_price | change_date | rn |
| ---: | ---: | :--- | ---: |
| 1 | 35 | 2026-08-16 | 1 |
| 1 | 30 | 2026-08-15 | 2 |
| 1 | 20 | 2026-08-14 | 3 |
| 2 | 50 | 2026-08-14 | 1 |

- `rn = 1` là lần đổi gần nhất.
- `LEFT JOIN` giữ sản phẩm 3, `COALESCE` điền giá mặc định 10.

Để `t.rn = 1` trong `ON`, không để ở `WHERE`: để ở `WHERE` thì sản phẩm 3 (có `rn` là `NULL`) bị loại.

### Lỗi hay gặp

**1. Lấy `MAX(new_price)`.** Giá mới nhất không phải lúc nào cũng cao nhất: sản phẩm có thể giảm giá.

**2. Quên sản phẩm chưa đổi giá.** Kết quả thiếu dòng.

**3. Dùng `<` thay vì `<=`.** Giá đổi đúng ngày 16/8 có hiệu lực ngay trong ngày đó.
