# 3564. Seasonal Sales Analysis

> **Mức độ:** Medium · **Kiến thức:** `CASE` đổi tháng ra mùa, `ROW_NUMBER` trên kết quả đã gom nhóm · **Ôn lại:** [window function](../../sql/10-window-functions.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/seasonal-sales-analysis/)

## 1. Đề bài

### Bối cảnh

Cửa hàng bán quanh năm. Để chuẩn bị hàng, họ muốn biết **mỗi mùa** nhóm hàng nào bán chạy nhất.

### Bảng dữ liệu

**`sales`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `sale_id` | `INT` | Mã lần bán, không trùng nhau |
| `product_id` | `INT` | Bán gì |
| `sale_date` | `DATE` | Ngày |
| `quantity` | `INT` | Số lượng |
| `price` | `DECIMAL` | Giá **một** món |

**`products`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `product_id` | `INT` | Mã sản phẩm, không trùng nhau |
| `product_name` | `VARCHAR` | Tên |
| `category` | `VARCHAR` | Nhóm hàng |

### Yêu cầu

Mùa chia theo tháng: `Winter` (12, 1, 2), `Spring` (3, 4, 5), `Summer` (6, 7, 8), `Fall` (9, 10, 11).

Với mỗi mùa, tìm nhóm hàng có **tổng số lượng** lớn nhất. Bằng nhau thì chọn nhóm có **doanh thu** cao hơn. Vẫn bằng thì chọn tên nhóm đứng trước theo bảng chữ cái. In `season`, `category`, `total_quantity`, `total_revenue`, xếp theo `season`.

### Ví dụ

**Bảng `sales`:**

| sale_id | product_id | sale_date | quantity | price |
| ---: | ---: | :--- | ---: | ---: |
| 1 | 1 | 2026-01-15 | 5 | 10.00 |
| 2 | 2 | 2026-02-20 | 4 | 15.00 |
| 3 | 3 | 2026-12-05 | 6 | 18.00 |
| 4 | 3 | 2026-03-10 | 3 | 18.00 |
| 5 | 1 | 2026-05-20 | 2 | 10.00 |
| 6 | 2 | 2026-06-12 | 5 | 15.00 |
| 7 | 4 | 2026-08-01 | 5 | 20.00 |
| 8 | 1 | 2026-09-25 | 6 | 10.00 |

**Bảng `products`:**

| product_id | product_name | category |
| ---: | :--- | :--- |
| 1 | Áo ấm | Apparel |
| 2 | Quần jean | Apparel |
| 3 | Thớt | Kitchen |
| 4 | Loa | Tech |

**Kết quả cần in ra:**

| season | category | total_quantity | total_revenue |
| :--- | :--- | ---: | ---: |
| Fall | Apparel | 6 | 60.00 |
| Spring | Kitchen | 3 | 54.00 |
| Summer | Tech | 5 | 100.00 |
| Winter | Apparel | 9 | 110.00 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS sales, products;
CREATE TABLE sales (sale_id INT PRIMARY KEY, product_id INT, sale_date DATE, quantity INT, price DECIMAL(10,2));
CREATE TABLE products (product_id INT PRIMARY KEY, product_name VARCHAR(30), category VARCHAR(20));

INSERT INTO products VALUES (1, 'Áo ấm', 'Apparel'), (2, 'Quần jean', 'Apparel'), (3, 'Thớt', 'Kitchen'), (4, 'Loa', 'Tech');
INSERT INTO sales VALUES
(1, 1, '2026-01-15', 5, 10), (2, 2, '2026-02-20', 4, 15), (3, 3, '2026-12-05', 6, 18),
(4, 3, '2026-03-10', 3, 18), (5, 1, '2026-05-20', 2, 10),
(6, 2, '2026-06-12', 5, 15), (7, 4, '2026-08-01', 5, 20),
(8, 1, '2026-09-25', 6, 10);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `3, 3, 2026-12-05, 6, 18` trong `sales` nghĩa là "ngày 5/12 bán 6 cái thớt, mỗi cái 18", doanh thu là 6 × 18 = 108.

Bài toán có ba tầng, làm lần lượt từng tầng:

1. **Đổi ngày thành mùa.** Tháng 12, 1, 2 là mùa đông. Để ý tháng 12 đi cùng tháng 1 và 2, không liền số.
2. **Tính tổng cho mỗi cặp (mùa, nhóm hàng)**: số lượng và doanh thu.
3. **Chọn một nhóm đứng đầu trong mỗi mùa**, với luật phân định khi bằng nhau.

Mùa hè là chỗ thử luật: Apparel bán 5 món thu 75, Tech bán 5 món thu 100. Số lượng bằng nhau nên xét doanh thu, Tech thắng.

## 3. Đáp án

```sql
WITH totals AS (
    SELECT CASE
               WHEN MONTH(s.sale_date) IN (12, 1, 2) THEN 'Winter'
               WHEN MONTH(s.sale_date) IN (3, 4, 5) THEN 'Spring'
               WHEN MONTH(s.sale_date) IN (6, 7, 8) THEN 'Summer'
               ELSE 'Fall'
           END AS season,
           p.category,
           SUM(s.quantity) AS total_quantity,
           SUM(s.quantity * s.price) AS total_revenue
    FROM sales AS s
    JOIN products AS p ON p.product_id = s.product_id
    GROUP BY season, p.category
),
ranked AS (
    SELECT season, category, total_quantity, total_revenue,
           ROW_NUMBER() OVER (
               PARTITION BY season
               ORDER BY total_quantity DESC, total_revenue DESC, category
           ) AS rn
    FROM totals
)
SELECT season, category, total_quantity, total_revenue
FROM ranked
WHERE rn = 1
ORDER BY season;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `MONTH(s.sale_date) IN (12, 1, 2)` | Tháng nằm trong danh sách thì là mùa đông |
| `GROUP BY season, p.category` | Mỗi cặp mùa và nhóm hàng một dòng |
| `SUM(s.quantity * s.price)` | Nhân từng dòng trước rồi mới cộng, ra doanh thu |
| `PARTITION BY season` | Xếp hạng riêng trong từng mùa |
| `ORDER BY total_quantity DESC, total_revenue DESC, category` | Đúng ba luật của đề, theo thứ tự ưu tiên |
| `WHERE rn = 1` | Lấy nhóm đứng đầu mỗi mùa |

Đọc thành lời: "Đổi ngày thành mùa, cộng số lượng và doanh thu theo mùa và nhóm hàng, rồi lấy nhóm đứng đầu của mỗi mùa."

### Câu lệnh chạy từng bước

**Bước 1. CTE `totals`:** 8 lần bán gom thành 7 dòng (mùa, nhóm).

**Bước 2. CTE `ranked`:** đánh số trong từng mùa theo ba luật.

**Bước 3. `WHERE rn = 1`:** mỗi mùa còn một dòng.

**Bước 4. `ORDER BY season`:** xếp theo **tên** mùa, nên Fall đứng đầu.

Bảng `ranked`:

| season | category | total_quantity | total_revenue | rn |
| :--- | :--- | ---: | ---: | ---: |
| Fall | Apparel | 6 | 60.00 | 1 |
| Spring | Kitchen | 3 | 54.00 | 1 |
| Spring | Apparel | 2 | 20.00 | 2 |
| Summer | Tech | 5 | 100.00 | 1 |
| Summer | Apparel | 5 | 75.00 | 2 |
| Winter | Apparel | 9 | 110.00 | 1 |
| Winter | Kitchen | 6 | 108.00 | 2 |

### Lỗi hay gặp

**1. Viết `MONTH(sale_date) BETWEEN 12 AND 2`.** `BETWEEN` cần số nhỏ đứng trước, viết vậy thì không dòng nào khớp. Mùa đông biến mất.

**2. `SUM(quantity) * SUM(price)`.** Tổng số lượng nhân tổng đơn giá, ra con số vô nghĩa. Phải nhân **từng dòng** trước.

**3. Dùng `RANK()` thay `ROW_NUMBER()`.** Ở bài này vẫn đúng, vì trong một mùa tên nhóm hàng không trùng nên không bao giờ có hai dòng cùng hạng. Nhưng nếu bỏ `category` khỏi `ORDER BY` thì có thể ra hai dòng cho một mùa.
