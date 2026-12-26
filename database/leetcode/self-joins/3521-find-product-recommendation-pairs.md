# 3521. Find Product Recommendation Pairs

> **Mức độ:** Medium · **Kiến thức:** Tự nối bảng tạo cặp, `HAVING` · **Ôn lại:** [self join](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-product-recommendation-pairs/)

## 1. Đề bài

### Bối cảnh

Trang bán hàng muốn làm mục **"khách mua món này cũng mua món kia"**. Muốn vậy phải biết những cặp sản phẩm nào hay được cùng một người mua.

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
| `product_id` | `INT` | Mã sản phẩm, **khóa chính** |
| `category` | `VARCHAR` | Nhóm hàng |
| `price` | `DECIMAL` | Giá |

### Yêu cầu

Tìm các **cặp sản phẩm** được **ít nhất 3 khách** cùng mua cả hai. In mã hai sản phẩm (mã nhỏ trước), nhóm hàng của từng sản phẩm, và số khách (`customer_count`). Xếp `customer_count` giảm dần, rồi `product1_id`, `product2_id` tăng dần.

### Ví dụ

**Bảng `ProductPurchases`:**

| user_id | product_id | quantity |
| ---: | ---: | ---: |
| 1 | 101 | 2 |
| 1 | 102 | 1 |
| 1 | 103 | 3 |
| 2 | 101 | 1 |
| 2 | 102 | 5 |
| 3 | 101 | 2 |
| 3 | 102 | 1 |
| 3 | 103 | 1 |
| 4 | 103 | 2 |

**Bảng `ProductInfo`:**

| product_id | category | price |
| ---: | :--- | ---: |
| 101 | Điện tử | 100.00 |
| 102 | Sách | 20.00 |
| 103 | Quần áo | 35.00 |

**Kết quả cần in ra:**

| product1_id | product2_id | product1_category | product2_category | customer_count |
| ---: | ---: | :--- | :--- | ---: |
| 101 | 102 | Điện tử | Sách | 3 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS ProductPurchases, ProductInfo;
CREATE TABLE ProductPurchases (user_id INT, product_id INT, quantity INT, PRIMARY KEY (user_id, product_id));
CREATE TABLE ProductInfo (product_id INT PRIMARY KEY, category VARCHAR(20), price DECIMAL(10,2));

INSERT INTO ProductPurchases VALUES (1, 101, 2), (1, 102, 1), (1, 103, 3), (2, 101, 1), (2, 102, 5), (3, 101, 2), (3, 102, 1), (3, 103, 1), (4, 103, 2);
INSERT INTO ProductInfo VALUES (101, 'Điện tử', 100), (102, 'Sách', 20), (103, 'Quần áo', 35);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2, 102, 5` trong `ProductPurchases` nghĩa là "khách số 2 mua 5 cái sản phẩm 102".

Khách 1 mua 101, 102, 103. Từ ba món đó tạo ra ba **cặp**: (101, 102), (101, 103), (102, 103). Làm vậy với mọi khách, rồi đếm mỗi cặp xuất hiện bao nhiêu lần.

Làm sao SQL tạo ra được cặp? Đặt hai bản của cùng một bảng cạnh nhau: bản `a` cho món thứ nhất, bản `b` cho món thứ hai, với điều kiện **cùng một khách**.

Nếu chỉ nối theo khách thì thừa rất nhiều:

- (101, 101): ghép một món với chính nó.
- (101, 102) và (102, 101): cùng một cặp, đếm hai lần.

Một điều kiện duy nhất `a.product_id < b.product_id` loại cả hai loại thừa đó.

## 3. Đáp án

```sql
SELECT a.product_id AS product1_id,
       b.product_id AS product2_id,
       i1.category AS product1_category,
       i2.category AS product2_category,
       COUNT(*) AS customer_count
FROM ProductPurchases AS a
JOIN ProductPurchases AS b
  ON b.user_id = a.user_id
 AND a.product_id < b.product_id
JOIN ProductInfo AS i1 ON i1.product_id = a.product_id
JOIN ProductInfo AS i2 ON i2.product_id = b.product_id
GROUP BY a.product_id, b.product_id, i1.category, i2.category
HAVING COUNT(*) >= 3
ORDER BY customer_count DESC, product1_id, product2_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `ProductPurchases AS a JOIN ProductPurchases AS b` | Cùng một bảng dùng hai lần, `a` là món thứ nhất, `b` là món thứ hai |
| `b.user_id = a.user_id` | Hai món do **cùng một khách** mua |
| `a.product_id < b.product_id` | Mỗi cặp chỉ xuất hiện một lần, mã nhỏ đứng trước |
| `ProductInfo AS i1`, `AS i2` | Tra nhóm hàng hai lần, mỗi món một lần |
| `HAVING COUNT(*) >= 3` | Giữ cặp có từ 3 khách |

Đọc thành lời: "Với mỗi khách, tạo mọi cặp món họ đã mua, rồi đếm mỗi cặp có bao nhiêu khách."

### Câu lệnh chạy từng bước

**Bước 1. `JOIN` lần một:** 9 lần mua tạo thành 7 dòng cặp.

**Bước 2. Hai lần `JOIN ProductInfo`:** thêm nhóm hàng cho từng món.

**Bước 3. `GROUP BY`:** gom 7 dòng thành 3 cặp.

**Bước 4. `HAVING`:** giữ cặp có từ 3 khách.

**Bước 5. `ORDER BY`:** xếp kết quả.

Các cặp trước khi gom nhóm:

| khách | món 1 | món 2 |
| ---: | ---: | ---: |
| 1 | 101 | 102 |
| 2 | 101 | 102 |
| 3 | 101 | 102 |
| 1 | 101 | 103 |
| 3 | 101 | 103 |
| 1 | 102 | 103 |
| 3 | 102 | 103 |

`COUNT(*)` ở đây chính là số khách, vì mỗi khách chỉ có **một** dòng cho mỗi sản phẩm nên mỗi khách góp đúng một dòng vào mỗi cặp.

### Lỗi hay gặp

**1. Viết `a.product_id <> b.product_id`.** Mỗi cặp ra hai lần, một lần xuôi một lần ngược.

**2. Quên `b.user_id = a.user_id`.** Món của khách này ghép với món của khách khác, số liệu vô nghĩa.

**3. Cộng `quantity`.** Đề đếm số **khách**, không phải số món.
