# 3626. Find Stores with Inventory Imbalance

> **Mức độ:** Medium · **Kiến thức:** `ROW_NUMBER` hai chiều, `COUNT(*) OVER` · **Ôn lại:** [window function](../../sql/10-window-functions.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-stores-with-inventory-imbalance/)

## 1. Đề bài

### Bối cảnh

Mỗi cửa hàng bán nhiều món với giá khác nhau. Có cửa hàng tồn rất ít món **đắt nhất** mà lại chất đống món **rẻ nhất**. Đề gọi đó là tồn kho mất cân bằng.

### Bảng dữ liệu

**`stores`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `store_id` | `INT` | Mã cửa hàng, không trùng nhau |
| `store_name` | `VARCHAR` | Tên |
| `location` | `VARCHAR` | Địa điểm |

**`inventory`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `inventory_id` | `INT` | Mã dòng tồn kho, không trùng nhau |
| `store_id` | `INT` | Cửa hàng nào |
| `product_name` | `VARCHAR` | Món gì |
| `quantity` | `INT` | Còn bao nhiêu |
| `price` | `DECIMAL` | Giá |

### Yêu cầu

Chỉ xét cửa hàng có **ít nhất 3 món**. Tìm cửa hàng mà số lượng của món **đắt nhất** nhỏ hơn số lượng của món **rẻ nhất**.

In tên món đắt nhất (`most_exp_product`), món rẻ nhất (`cheapest_product`), và `imbalance_ratio` = số lượng món rẻ nhất chia số lượng món đắt nhất, làm tròn 2 chữ số. Xếp tỷ lệ giảm dần, rồi tên cửa hàng tăng dần.

### Ví dụ

**Bảng `stores`:**

| store_id | store_name | location |
| ---: | :--- | :--- |
| 1 | Chợ Lớn | TP.HCM |
| 2 | Hồ Gươm | Hà Nội |
| 3 | Sông Hàn | Đà Nẵng |

**Bảng `inventory`:**

| inventory_id | store_id | product_name | quantity | price |
| ---: | ---: | :--- | ---: | ---: |
| 1 | 1 | Laptop | 5 | 999.00 |
| 2 | 1 | Chuột | 50 | 19.00 |
| 3 | 1 | Bàn phím | 25 | 79.00 |
| 4 | 2 | Tivi | 40 | 600.00 |
| 5 | 2 | Remote | 10 | 9.00 |
| 6 | 2 | Loa | 20 | 90.00 |
| 7 | 3 | Tủ lạnh | 2 | 800.00 |
| 8 | 3 | Quạt | 30 | 25.00 |

**Kết quả cần in ra:**

| store_id | store_name | location | most_exp_product | cheapest_product | imbalance_ratio |
| ---: | :--- | :--- | :--- | :--- | ---: |
| 1 | Chợ Lớn | TP.HCM | Laptop | Chuột | 10.00 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS stores, inventory;
CREATE TABLE stores (store_id INT PRIMARY KEY, store_name VARCHAR(30), location VARCHAR(20));
CREATE TABLE inventory (inventory_id INT PRIMARY KEY, store_id INT, product_name VARCHAR(30), quantity INT, price DECIMAL(10,2));

INSERT INTO stores VALUES (1, 'Chợ Lớn', 'TP.HCM'), (2, 'Hồ Gươm', 'Hà Nội'), (3, 'Sông Hàn', 'Đà Nẵng');
INSERT INTO inventory VALUES
(1, 1, 'Laptop', 5, 999), (2, 1, 'Chuột', 50, 19), (3, 1, 'Bàn phím', 25, 79),
(4, 2, 'Tivi', 40, 600), (5, 2, 'Remote', 10, 9), (6, 2, 'Loa', 20, 90),
(7, 3, 'Tủ lạnh', 2, 800), (8, 3, 'Quạt', 30, 25);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2, 1, Chuột, 50, 19` trong `inventory` nghĩa là "cửa hàng 1 còn 50 con chuột, giá 19".

| Cửa hàng | Món đắt nhất | Món rẻ nhất | Kết luận |
| :--- | :--- | :--- | :--- |
| Chợ Lớn | Laptop, còn **5** | Chuột, còn **50** | 5 nhỏ hơn 50: mất cân bằng, tỷ lệ 10 |
| Hồ Gươm | Tivi, còn 40 | Remote, còn 10 | Bình thường |
| Sông Hàn | | | Chỉ có 2 món, không xét |

Thứ cần tìm là **món** có giá cao nhất, rồi lấy tên và số lượng của món đó. `MAX(price)` chỉ cho biết giá, không cho biết món. Phải tìm ra cả **dòng**, nên dùng cách đánh số như [bài 3421](./3421-find-students-who-improved.md): một lượt từ đắt tới rẻ, một lượt từ rẻ tới đắt.

## 3. Đáp án

```sql
WITH ranked AS (
    SELECT store_id, product_name, quantity,
           ROW_NUMBER() OVER (PARTITION BY store_id ORDER BY price DESC, quantity DESC) AS exp_rank,
           ROW_NUMBER() OVER (PARTITION BY store_id ORDER BY price, quantity DESC) AS cheap_rank,
           COUNT(*) OVER (PARTITION BY store_id) AS product_count
    FROM inventory
)
SELECT s.store_id, s.store_name, s.location,
       e.product_name AS most_exp_product,
       c.product_name AS cheapest_product,
       ROUND(c.quantity / e.quantity, 2) AS imbalance_ratio
FROM ranked AS e
JOIN ranked AS c ON c.store_id = e.store_id AND c.cheap_rank = 1
JOIN stores AS s ON s.store_id = e.store_id
WHERE e.exp_rank = 1
  AND e.product_count >= 3
  AND e.quantity < c.quantity
ORDER BY imbalance_ratio DESC, s.store_name;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `ORDER BY price DESC` | Món đắt nhất mang số 1 ở cột `exp_rank` |
| `ORDER BY price` | Món rẻ nhất mang số 1 ở cột `cheap_rank` |
| `COUNT(*) OVER (PARTITION BY store_id)` | Số món của cửa hàng, ghi vào **mọi dòng** mà không gộp dòng |
| `ranked AS e JOIN ranked AS c` | `e` lấy món đắt nhất, `c` lấy món rẻ nhất, đặt cạnh nhau |
| `e.quantity < c.quantity` | Đúng định nghĩa mất cân bằng của đề |
| `c.quantity / e.quantity` | Tỷ lệ chênh lệch |

Đọc thành lời: "Ở mỗi cửa hàng có từ 3 món, đặt món đắt nhất cạnh món rẻ nhất, giữ lại nếu món đắt còn ít hơn."

### Câu lệnh chạy từng bước

**Bước 1. CTE `ranked`:** 8 món, mỗi món có hai thứ hạng và số món của cửa hàng.

**Bước 2. `JOIN ranked AS c`:** mỗi cửa hàng có một dòng gồm món đắt nhất và món rẻ nhất.

**Bước 3. `WHERE`:** loại Sông Hàn vì thiếu món, loại Hồ Gươm vì món đắt còn nhiều hơn.

**Bước 4. `SELECT`:** tính tỷ lệ 50 / 5 = 10.

Bảng `ranked`:

| store_id | product_name | price | quantity | exp_rank | cheap_rank | product_count |
| ---: | :--- | ---: | ---: | ---: | ---: | ---: |
| 1 | Laptop | 999.00 | 5 | 1 | 3 | 3 |
| 1 | Bàn phím | 79.00 | 25 | 2 | 2 | 3 |
| 1 | Chuột | 19.00 | 50 | 3 | 1 | 3 |
| 2 | Tivi | 600.00 | 40 | 1 | 3 | 3 |
| 2 | Loa | 90.00 | 20 | 2 | 2 | 3 |
| 2 | Remote | 9.00 | 10 | 3 | 1 | 3 |
| 3 | Tủ lạnh | 800.00 | 2 | 1 | 2 | 2 |
| 3 | Quạt | 25.00 | 30 | 2 | 1 | 2 |

`quantity DESC` trong `ORDER BY` chỉ dùng khi hai món cùng giá, để kết quả không đổi giữa các lần chạy. Đề không nói rõ trường hợp này.

### Lỗi hay gặp

**1. So `MIN(quantity)` với `MAX(quantity)`.** Đó là món **còn ít nhất** và **còn nhiều nhất**, không liên quan tới giá.

**2. Lọc số món bằng `WHERE COUNT(*) >= 3`.** Không dùng hàm tổng hợp trong `WHERE` được. Ở đây `COUNT(*) OVER` đã biến nó thành một cột bình thường của `ranked`, nên câu ngoài lọc được.

**3. Chia ngược.** Đề định nghĩa tỷ lệ là món rẻ chia món đắt, luôn lớn hơn 1.
