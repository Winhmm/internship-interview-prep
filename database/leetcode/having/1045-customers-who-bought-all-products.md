# 1045. Customers Who Bought All Products

> **Mức độ:** Medium · **Kiến thức:** `COUNT(DISTINCT)`, `HAVING` với truy vấn con · **Ôn lại:** [HAVING](../../sql/04-sorting-and-grouping.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/customers-who-bought-all-products/)

## 1. Đề bài

### Bối cảnh

Cửa hàng muốn tặng quà cho khách đã mua **đủ mọi** sản phẩm đang bán.

### Bảng dữ liệu

**`Customer`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `customer_id` | `INT` | Mã khách |
| `product_key` | `INT` | Đã mua sản phẩm nào. Bảng này **có thể có dòng trùng** |

**`Product`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `product_key` | `INT` | Mã sản phẩm, **khóa chính** |

### Yêu cầu

Tìm mã những khách đã mua **tất cả** sản phẩm trong bảng `Product`.

### Ví dụ

**Bảng `Customer`:**

| customer_id | product_key |
| ---: | ---: |
| 1 | 5 |
| 2 | 6 |
| 3 | 5 |
| 3 | 6 |
| 1 | 6 |
| 2 | 6 |

**Bảng `Product`:**

| product_key |
| ---: |
| 5 |
| 6 |

**Kết quả cần in ra:**

| customer_id |
| ---: |
| 1 |
| 3 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Customer, Product;
CREATE TABLE Customer (customer_id INT NOT NULL, product_key INT);
CREATE TABLE Product (product_key INT PRIMARY KEY);

INSERT INTO Customer VALUES (1, 5), (2, 6), (3, 5), (3, 6), (1, 6), (2, 6);
INSERT INTO Product VALUES (5), (6);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `3, 5` trong `Customer` nghĩa là "khách 3 đã mua sản phẩm 5".

Kiểm tra "đủ tất cả" từng món thì dài. Cách gọn: đếm khách đó đã mua **mấy loại khác nhau**, rồi so với **tổng số loại**. Bằng nhau là đủ.

Khách 2 mua món 6 **hai lần**: có 2 dòng nhưng chỉ 1 loại. Vì vậy phải đếm `DISTINCT`.

## 3. Đáp án

```sql
SELECT customer_id
FROM Customer
GROUP BY customer_id
HAVING COUNT(DISTINCT product_key) = (SELECT COUNT(*) FROM Product);
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `GROUP BY customer_id` | Mỗi khách một nhóm |
| `COUNT(DISTINCT product_key)` | Khách đó đã mua mấy **loại** khác nhau |
| `(SELECT COUNT(*) FROM Product)` | Cửa hàng có tất cả mấy loại |
| `HAVING ... = (...)` | Hai con số bằng nhau nghĩa là đã mua đủ |

Đọc thành lời: "Đếm số loại mỗi khách đã mua, giữ khách có số đó bằng tổng số loại của cửa hàng."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Customer`:** 6 lần mua.

**Bước 2. `GROUP BY`:** 3 khách.

**Bước 3. Truy vấn con:** cửa hàng có 2 loại.

**Bước 4. `HAVING`:** khách 2 chỉ mua 1 loại nên bị loại.

| khách | số dòng | số loại | đủ 2 loại? |
| ---: | ---: | ---: | :--- |
| 1 | 2 | 2 | Có |
| 2 | 2 | 1 | Không |
| 3 | 2 | 2 | Có |

`HAVING` so được với một truy vấn con, miễn là truy vấn đó trả về đúng một giá trị.

Cách này đúng vì `product_key` trong `Customer` luôn là sản phẩm có thật (khóa ngoại). Nếu có thể mua thứ đã ngừng bán thì phải `JOIN` với `Product` trước khi đếm.

### Lỗi hay gặp

**1. `COUNT(product_key)`** không có `DISTINCT`. Khách 2 đếm ra 2 và được tặng quà nhầm.

**2. Ghi cứng `= 2`.** Chạy đúng với ví dụ, sai ngay khi cửa hàng thêm sản phẩm.
