# 3554. Find Category Recommendation Pairs

> **Mức độ:** Hard · **Kiến thức:** CTE với `DISTINCT`, tự nối bảng · **Ôn lại:** [self join](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-category-recommendation-pairs/)

## 1. Đề bài

### Bối cảnh

Vẫn hai bảng của [bài 3521](./3521-find-product-recommendation-pairs.md), nhưng lần này hỏi về **nhóm hàng**: khách mua nhóm này có hay mua cả nhóm kia không.

### Bảng dữ liệu

**`ProductPurchases`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `user_id` | `INT` | Ai mua |
| `product_id` | `INT` | Mua gì. Hai cột đầu cùng nhau không trùng |
| `quantity` | `INT` | Số lượng |

**`ProductInfo`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `product_id` | `INT` | Mã sản phẩm, không trùng nhau |
| `category` | `VARCHAR` | Nhóm hàng |
| `price` | `DECIMAL` | Giá |

### Yêu cầu

Tìm các **cặp nhóm hàng** (tên nhóm nhỏ đứng trước theo bảng chữ cái) được **ít nhất 3 khách khác nhau** mua cả hai. Xếp `customer_count` giảm dần, rồi `category1`, `category2` tăng dần.

### Ví dụ

**Bảng `ProductPurchases`:**

| user_id | product_id | quantity |
| ---: | ---: | ---: |
| 1 | 101 | 2 |
| 1 | 102 | 1 |
| 1 | 201 | 3 |
| 2 | 101 | 1 |
| 2 | 201 | 5 |
| 3 | 102 | 2 |
| 3 | 201 | 4 |
| 3 | 301 | 2 |
| 4 | 101 | 1 |
| 4 | 102 | 3 |
| 4 | 301 | 1 |

**Bảng `ProductInfo`:**

| product_id | category | price |
| ---: | :--- | ---: |
| 101 | Books | 100.00 |
| 102 | Books | 20.00 |
| 201 | Clothing | 35.00 |
| 301 | Sports | 50.00 |

**Kết quả cần in ra:**

| category1 | category2 | customer_count |
| :--- | :--- | ---: |
| Books | Clothing | 3 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS ProductPurchases, ProductInfo;
CREATE TABLE ProductPurchases (user_id INT, product_id INT, quantity INT, PRIMARY KEY (user_id, product_id));
CREATE TABLE ProductInfo (product_id INT PRIMARY KEY, category VARCHAR(20), price DECIMAL(10,2));

INSERT INTO ProductPurchases VALUES (1, 101, 2), (1, 102, 1), (1, 201, 3), (2, 101, 1), (2, 201, 5), (3, 102, 2), (3, 201, 4), (3, 301, 2), (4, 101, 1), (4, 102, 3), (4, 301, 1);
INSERT INTO ProductInfo VALUES (101, 'Books', 100), (102, 'Books', 20), (201, 'Clothing', 35), (301, 'Sports', 50);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `1, 102, 1` trong `ProductPurchases` nghĩa là "khách 1 mua 1 cái sản phẩm 102", mà 102 thuộc nhóm `Books`.

Khác biệt so với bài 3521: một khách có thể mua **nhiều món cùng một nhóm**. Khách 1 mua hai cuốn sách (101, 102) và một món quần áo (201).

Nếu cứ ghép món với món như bài trước, khách 1 tạo ra **hai** dòng cặp (Books, Clothing), và bị đếm thành hai khách.

Cách chữa: trước khi ghép, rút gọn dữ liệu thành "khách nào đã mua **nhóm** nào", mỗi cặp (khách, nhóm) chỉ một dòng. Xong bước đó thì phần còn lại y hệt bài 3521.

## 3. Đáp án

```sql
WITH user_category AS (
    SELECT DISTINCT p.user_id, i.category
    FROM ProductPurchases AS p
    JOIN ProductInfo AS i ON i.product_id = p.product_id
)
SELECT a.category AS category1,
       b.category AS category2,
       COUNT(*) AS customer_count
FROM user_category AS a
JOIN user_category AS b
  ON b.user_id = a.user_id
 AND a.category < b.category
GROUP BY a.category, b.category
HAVING COUNT(*) >= 3
ORDER BY customer_count DESC, category1, category2;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| CTE `user_category` | Danh sách "khách nào đã mua nhóm nào" |
| `SELECT DISTINCT` | Mua nhiều món cùng nhóm thì chỉ còn một dòng |
| `user_category AS a JOIN user_category AS b` | Ghép các nhóm của cùng một khách với nhau |
| `a.category < b.category` | So sánh theo bảng chữ cái, mỗi cặp nhóm chỉ một lần |
| `COUNT(*)` | Số khách, vì mỗi khách góp đúng một dòng |

Đọc thành lời: "Rút gọn thành khách nào mua nhóm nào, tạo mọi cặp nhóm của từng khách, rồi đếm khách cho mỗi cặp."

### Câu lệnh chạy từng bước

**Bước 1. CTE `user_category`:** 11 lần mua rút lại còn 9 dòng (khách, nhóm).

**Bước 2. `JOIN`:** tạo cặp nhóm trong từng khách.

**Bước 3. `GROUP BY` và `HAVING`:** đếm và giữ cặp có từ 3 khách.

**Bước 4. `ORDER BY`:** xếp kết quả.

Bảng `user_category`:

| user_id | category |
| ---: | :--- |
| 1 | Books |
| 1 | Clothing |
| 2 | Books |
| 2 | Clothing |
| 3 | Books |
| 3 | Clothing |
| 3 | Sports |
| 4 | Books |
| 4 | Sports |

Mọi cặp trước khi lọc bằng `HAVING`:

| category1 | category2 | các khách | số khách |
| :--- | :--- | :--- | ---: |
| Books | Clothing | 1,2,3 | 3 |
| Books | Sports | 3,4 | 2 |
| Clothing | Sports | 3 | 1 |

### Lỗi hay gặp

**1. Quên `DISTINCT`.** Khách 1 và 4 mua hai cuốn sách nên bị đếm hai lần. Cặp (Books, Sports) có 2 khách lại ra 3, lọt vào kết quả:

| category1 | category2 | đếm sai |
| :--- | :--- | ---: |
| Books | Clothing | 4 |
| Books | Sports | 3 |
| Clothing | Sports | 1 |

**2. So sánh `product_id` thay vì `category`.** Điều kiện của đề là `category1 < category2`, theo tên nhóm.
