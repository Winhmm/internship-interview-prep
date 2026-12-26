# 1070. Product Sales Analysis III

> **Mức độ:** Medium · **Kiến thức:** Truy vấn con với hai cột · **Ôn lại:** [truy vấn con](../../sql/06-subqueries.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/product-sales-analysis-iii/)

## 1. Đề bài

### Bối cảnh

Vẫn là bảng bán hàng theo năm như [bài 1068](../joins/1068-product-sales-analysis-i.md). Lần này ta quan tâm **năm đầu tiên** mỗi sản phẩm lên kệ.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `sale_id` | `INT` | Mã lần bán, cùng với `year` là **khóa chính** |
| `product_id` | `INT` | Mã sản phẩm |
| `year` | `INT` | Năm bán |
| `quantity` | `INT` | Số lượng |
| `price` | `INT` | Giá mỗi chiếc |

### Yêu cầu

Với mỗi sản phẩm, in **mọi lần bán của năm đầu tiên**: mã sản phẩm, năm đó, số lượng, giá.

### Ví dụ

**Bảng `Sales`:**

| sale_id | product_id | year | quantity | price |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 100 | 2024 | 10 | 500 |
| 2 | 100 | 2025 | 12 | 520 |
| 3 | 100 | 2024 | 4 | 480 |
| 7 | 200 | 2025 | 15 | 900 |

**Kết quả cần in ra:**

| product_id | first_year | quantity | price |
| ---: | ---: | ---: | ---: |
| 100 | 2024 | 10 | 500 |
| 100 | 2024 | 4 | 480 |
| 200 | 2025 | 15 | 900 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Sales;
CREATE TABLE Sales (sale_id INT, product_id INT, year INT, quantity INT, price INT, PRIMARY KEY (sale_id, year));

INSERT INTO Sales VALUES (1, 100, 2024, 10, 500), (2, 100, 2025, 12, 520), (3, 100, 2024, 4, 480), (7, 200, 2025, 15, 900);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `3, 100, 2024, 4, 480` nghĩa là "lần bán số 3, sản phẩm 100, năm 2024, bán 4 chiếc, giá 480 mỗi chiếc".

Chú ý chữ **"mọi lần bán"**: năm 2024, sản phẩm 100 có **hai** lần bán (sale 1 và 3), phải in cả hai. Vì vậy không thể chỉ `GROUP BY product_id` rồi in ra, vì mỗi nhóm chỉ ra được một dòng.

Làm hai bước: tìm năm đầu của từng sản phẩm, rồi quay lại lấy mọi dòng khớp **(sản phẩm, năm)** đó.

## 3. Đáp án

```sql
SELECT product_id, year AS first_year, quantity, price
FROM Sales
WHERE (product_id, year) IN (
    SELECT product_id, MIN(year)
    FROM Sales
    GROUP BY product_id
);
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| Truy vấn con | Với mỗi sản phẩm, tìm năm bán sớm nhất |
| `WHERE (product_id, year) IN (...)` | So hai cột cùng lúc: đúng sản phẩm **và** đúng năm đầu của sản phẩm đó |
| `year AS first_year` | Đổi tên cột theo đề |

Đọc thành lời: "Tìm năm đầu tiên của từng sản phẩm, rồi lấy mọi lần bán của sản phẩm đó trong năm đó."

### Câu lệnh chạy từng bước

**Bước 1. Truy vấn con:** ra 2 cặp (100, 2024) và (200, 2025).

**Bước 2. `WHERE ... IN`:** kiểm tra từng lần bán có cặp nằm trong danh sách không.

**Bước 3. `SELECT`:** in 3 dòng còn lại.

Truy vấn con cho danh sách cặp cần tìm:

| product_id | năm đầu |
| ---: | ---: |
| 100 | 2024 |
| 200 | 2025 |

Rồi giữ mọi dòng có cặp nằm trong danh sách: sale 1, sale 3, sale 7.

**Cách khác, bằng window function:** `RANK() OVER (PARTITION BY product_id ORDER BY year)` rồi lấy hạng 1. `RANK` cho các dòng cùng năm **cùng hạng**, nên cũng ra đủ hai dòng. Dùng `ROW_NUMBER` thì sẽ mất một.

### Lỗi hay gặp

**1. `SELECT product_id, MIN(year), quantity, price ... GROUP BY product_id`.** Lỗi `ONLY_FULL_GROUP_BY`. Nếu tắt chế độ đó đi, MySQL lấy **đại** một dòng: số lượng và giá có thể là của năm khác.

**2. So mỗi `year`:** `WHERE year IN (SELECT MIN(year) ...)`. Sản phẩm 100 bán năm 2025 lọt vào, vì 2025 là năm đầu của sản phẩm **200**.

