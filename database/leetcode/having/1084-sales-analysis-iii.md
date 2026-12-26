# 1084. Sales Analysis III

> **Mức độ:** Easy · **Kiến thức:** `HAVING` với `MIN` và `MAX` · **Ôn lại:** [HAVING](../../sql/04-sorting-and-grouping.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/sales-analysis-iii/)

## 1. Đề bài

### Bối cảnh

Cửa hàng có danh sách sản phẩm và nhật ký bán hàng. Quản lý muốn biết sản phẩm nào **chỉ bán được trong quý 1 năm 2019**, còn trước và sau đó thì không.

### Bảng dữ liệu

**`Product`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `product_id` | `INT` | Mã sản phẩm, **khóa chính** |
| `product_name` | `VARCHAR` | Tên sản phẩm |
| `unit_price` | `INT` | Đơn giá |

**`Sales`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `seller_id` | `INT` | Ai bán |
| `product_id` | `INT` | Sản phẩm nào, trỏ tới `Product` |
| `buyer_id` | `INT` | Ai mua |
| `sale_date` | `DATE` | Ngày bán |
| `quantity` | `INT` | Số lượng |
| `price` | `INT` | Thành tiền. Bảng này **có thể có dòng trùng** |

### Yêu cầu

In mã và tên những sản phẩm **chỉ** được bán từ `2019-01-01` tới `2019-03-31` (tính cả hai ngày).

### Ví dụ

**Bảng `Product`:**

| product_id | product_name | unit_price |
| ---: | :--- | ---: |
| 1 | Quạt | 100 |
| 2 | Nồi cơm | 80 |
| 3 | Ấm đun | 40 |
| 4 | Bàn ủi | 60 |

**Bảng `Sales`:**

| seller_id | product_id | buyer_id | sale_date | quantity | price |
| ---: | ---: | ---: | :--- | ---: | ---: |
| 1 | 1 | 1 | 2019-01-21 | 2 | 200 |
| 1 | 1 | 5 | 2019-03-31 | 1 | 100 |
| 1 | 2 | 2 | 2019-02-17 | 1 | 80 |
| 2 | 2 | 3 | 2019-06-02 | 1 | 80 |
| 3 | 3 | 4 | 2019-05-13 | 2 | 80 |

**Kết quả cần in ra:**

| product_id | product_name |
| ---: | :--- |
| 1 | Quạt |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Product, Sales;
CREATE TABLE Product (product_id INT PRIMARY KEY, product_name VARCHAR(30), unit_price INT);
CREATE TABLE Sales (seller_id INT, product_id INT, buyer_id INT, sale_date DATE, quantity INT, price INT);

INSERT INTO Product VALUES (1, 'Quạt', 100), (2, 'Nồi cơm', 80), (3, 'Ấm đun', 40), (4, 'Bàn ủi', 60);
INSERT INTO Sales VALUES (1, 1, 1, '2019-01-21', 2, 200), (1, 1, 5, '2019-03-31', 1, 100), (1, 2, 2, '2019-02-17', 1, 80), (2, 2, 3, '2019-06-02', 1, 80), (3, 3, 4, '2019-05-13', 2, 80);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2, 2, 3, 2019-06-02, 1, 80` trong `Sales` nghĩa là "người bán 2 bán một cái nồi cơm cho khách 3 vào ngày 2/6/2019".

Chữ quan trọng nhất là **"chỉ"**. Nồi cơm có bán trong quý 1, nhưng **còn bán cả tháng 6**, nên bị loại.

| Sản phẩm | Các ngày bán | Chỉ trong quý 1? |
| :--- | :--- | :---: |
| Quạt | 21/01, 31/03 | Có |
| Nồi cơm | 17/02, **02/06** | Không |
| Ấm đun | **13/05** | Không |
| Bàn ủi | Chưa bán lần nào | Không |

Làm sao biết **mọi** ngày bán đều nằm trong quý 1 mà không phải xem từng ngày? Chỉ cần xem hai đầu: ngày bán **sớm nhất** không trước 1/1 và ngày bán **muộn nhất** không sau 31/3. Hai đầu nằm trong khoảng thì những ngày ở giữa cũng vậy.

## 3. Đáp án

```sql
SELECT p.product_id, p.product_name
FROM Product AS p
JOIN Sales AS s ON s.product_id = p.product_id
GROUP BY p.product_id, p.product_name
HAVING MIN(s.sale_date) >= '2019-01-01'
   AND MAX(s.sale_date) <= '2019-03-31';
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `JOIN Sales AS s ON ...` | Ghép mỗi sản phẩm với các lần bán của nó. Sản phẩm chưa bán thì rơi mất |
| `GROUP BY p.product_id, p.product_name` | Mỗi sản phẩm một nhóm |
| `MIN(s.sale_date) >= '2019-01-01'` | Lần bán đầu tiên không sớm hơn quý 1 |
| `MAX(s.sale_date) <= '2019-03-31'` | Lần bán cuối cùng không muộn hơn quý 1 |

Đọc thành lời: "Với mỗi sản phẩm, nếu cả lần bán đầu lẫn lần bán cuối đều nằm trong quý 1 thì giữ lại."

### Câu lệnh chạy từng bước

**Bước 1. `JOIN`:** 5 lần bán ghép với tên sản phẩm, bàn ủi không có dòng nào nên biến mất.

**Bước 2. `GROUP BY`:** 5 dòng thành 3 nhóm.

**Bước 3. `HAVING`:** xét ngày nhỏ nhất và lớn nhất của từng nhóm.

**Bước 4. `SELECT`:** in mã và tên.

| sản phẩm | bán lần đầu | bán lần cuối | giữ lại? |
| :--- | :--- | :--- | :--- |
| Quạt | 2019-01-21 | 2019-03-31 | Có |
| Nồi cơm | 2019-02-17 | 2019-06-02 | Không |
| Ấm đun | 2019-05-13 | 2019-05-13 | Không |

### Lỗi hay gặp

**1. Lọc bằng `WHERE sale_date BETWEEN '2019-01-01' AND '2019-03-31'`.** Lần bán tháng 6 của nồi cơm bị bỏ đi **trước**, và nồi cơm lọt vào kết quả. `WHERE` trả lời "**có** bán trong quý 1 không", còn đề hỏi "**chỉ** bán trong quý 1".

**2. Dùng `LEFT JOIN`.** Bàn ủi có `MIN` là `NULL`, so sánh với `NULL` không đúng nên vẫn bị loại. Kết quả không sai nhưng thừa công.
