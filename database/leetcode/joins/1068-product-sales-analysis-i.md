# 1068. Product Sales Analysis I

> **Mức độ:** Easy · **Kiến thức:** `JOIN` · **Ôn lại:** [JOIN](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/product-sales-analysis-i/)

## 1. Đề bài

### Bối cảnh

Bảng `Sales` ghi mỗi năm bán một sản phẩm với giá nào. Tên sản phẩm nằm riêng ở bảng `Product`.

### Bảng dữ liệu

**`Sales`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `sale_id` | `INT` | Mã lần bán, cùng với `year` là **khóa chính** |
| `product_id` | `INT` | Mã sản phẩm |
| `year` | `INT` | Năm bán |
| `quantity` | `INT` | Số lượng |
| `price` | `INT` | Giá mỗi chiếc |

**`Product`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `product_id` | `INT` | Mã sản phẩm, **khóa chính** |
| `product_name` | `VARCHAR` | Tên sản phẩm |

### Yêu cầu

Với mỗi dòng trong `Sales`, in **tên sản phẩm, năm, giá**.

### Ví dụ

**Bảng `Sales`:**

| sale_id | product_id | year | quantity | price |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 100 | 2024 | 10 | 500 |
| 2 | 100 | 2025 | 12 | 520 |
| 7 | 200 | 2025 | 15 | 900 |

**Bảng `Product`:**

| product_id | product_name |
| ---: | :--- |
| 100 | Quạt |
| 200 | Nồi cơm |
| 300 | Ấm đun |

**Kết quả cần in ra:**

| product_name | year | price |
| :--- | ---: | ---: |
| Quạt | 2024 | 500 |
| Quạt | 2025 | 520 |
| Nồi cơm | 2025 | 900 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Sales, Product;
CREATE TABLE Sales (sale_id INT, product_id INT, year INT, quantity INT, price INT, PRIMARY KEY (sale_id, year));
CREATE TABLE Product (product_id INT PRIMARY KEY, product_name VARCHAR(30));

INSERT INTO Sales VALUES (1, 100, 2024, 10, 500), (2, 100, 2025, 12, 520), (7, 200, 2025, 15, 900);
INSERT INTO Product VALUES (100, 'Quạt'), (200, 'Nồi cơm'), (300, 'Ấm đun');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `1, 100, 2024, 10, 500` trong `Sales` nghĩa là "lần bán số 1, sản phẩm 100 (quạt), năm 2024, bán 10 cái, giá 500 mỗi cái".

Hai trong ba cột cần in (`year`, `price`) đã có sẵn ở `Sales`. Thiếu mỗi **tên**, phải sang `Product` lấy, dựa vào mã sản phẩm có ở cả hai bảng.

"Mỗi dòng trong `Sales`" nghĩa là kết quả có đúng 3 dòng, bằng số dòng của `Sales`. Ấm đun chưa bán lần nào nên không xuất hiện.

## 3. Đáp án

```sql
SELECT p.product_name, s.year, s.price
FROM Sales AS s
JOIN Product AS p ON p.product_id = s.product_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `FROM Sales AS s` | Bắt đầu từ bảng bán hàng, vì đề hỏi "mỗi dòng trong `Sales`" |
| `JOIN Product AS p` | Ghép thêm thông tin sản phẩm |
| `ON p.product_id = s.product_id` | Ghép theo mã sản phẩm |
| `p.product_name, s.year, s.price` | Tên lấy từ `Product`, năm và giá lấy từ `Sales` |

Đọc thành lời: "Với mỗi lần bán, tra tên sản phẩm rồi in tên, năm và giá."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Sales`:** 3 lần bán.

**Bước 2. `JOIN Product`:** mỗi lần bán tìm được đúng một sản phẩm.

**Bước 3. `SELECT`:** chọn 3 cột.

| Dòng `Sales` | `product_id` | Tìm trong `Product` | Tên |
| :---: | :---: | :--- | :--- |
| 1 | 100 | Dòng 100 | Quạt |
| 2 | 100 | Dòng 100 | Quạt |
| 7 | 200 | Dòng 200 | Nồi cơm |

Quạt bán hai lần nên tên quạt hiện hai lần. Bảng `Product` chỉ ghi tên một lần: đó là lý do người ta tách bảng.

Hai cột nối cùng tên nên có thể viết gọn: `JOIN Product USING (product_id)`.

### Lỗi hay gặp

**1. Quên `ON`.** MySQL ghép **mọi** dòng với **mọi** dòng: 3 × 3 = 9 dòng.

**2. Nối nhầm cột:** `ON p.product_id = s.sale_id`. Không báo lỗi gì, chỉ ra kết quả sai. Hai cột cùng kiểu số thì MySQL không biết bạn nhầm.

**3. Gom nhóm thừa.** Đề không hỏi tổng, không cần `GROUP BY`.
