# 1158. Market Analysis I

> **Mức độ:** Medium · **Kiến thức:** `LEFT JOIN` với điều kiện trong `ON`, `COUNT(cột)` · **Ôn lại:** [JOIN](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/market-analysis-i/)

## 1. Đề bài

### Bối cảnh

Trang mua bán đồ cũ: một người vừa có thể mua, vừa có thể bán. Bảng `Orders` ghi mỗi đơn có người mua (`buyer_id`) và người bán (`seller_id`).

### Bảng dữ liệu

**`Users`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `user_id` | `INT` | Mã người dùng, **khóa chính** |
| `join_date` | `DATE` | Ngày tham gia |
| `favorite_brand` | `VARCHAR` | Hãng yêu thích |

**`Orders`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `order_id` | `INT` | Mã đơn, **khóa chính** |
| `order_date` | `DATE` | Ngày đặt |
| `item_id` | `INT` | Món hàng, trỏ tới `Items` |
| `buyer_id` | `INT` | Người mua, trỏ tới `Users` |
| `seller_id` | `INT` | Người bán, trỏ tới `Users` |

**`Items`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `item_id` | `INT` | Mã món hàng, **khóa chính** |
| `item_brand` | `VARCHAR` | Hãng |

### Yêu cầu

Với **mỗi** người dùng, in mã, ngày tham gia, và **số đơn họ đã mua trong năm 2019** (cột `orders_in_2019`). Ai không mua đơn nào thì ghi 0.

### Ví dụ

**Bảng `Users`:**

| user_id | join_date | favorite_brand |
| ---: | :--- | :--- |
| 1 | 2018-01-01 | Lenovo |
| 2 | 2018-02-09 | Samsung |
| 3 | 2018-01-19 | LG |

**Bảng `Orders`:**

| order_id | order_date | item_id | buyer_id | seller_id |
| ---: | :--- | ---: | ---: | ---: |
| 1 | 2019-08-01 | 3 | 1 | 2 |
| 2 | 2018-08-02 | 2 | 1 | 3 |
| 3 | 2019-08-03 | 3 | 2 | 3 |
| 4 | 2019-08-05 | 2 | 2 | 1 |
| 5 | 2018-08-04 | 1 | 3 | 2 |

**Bảng `Items`:**

| item_id | item_brand |
| ---: | :--- |
| 1 | Samsung |
| 2 | Lenovo |
| 3 | LG |

**Kết quả cần in ra:**

| buyer_id | join_date | orders_in_2019 |
| ---: | :--- | ---: |
| 1 | 2018-01-01 | 1 |
| 2 | 2018-02-09 | 2 |
| 3 | 2018-01-19 | 0 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Users, Orders, Items;
CREATE TABLE Users (user_id INT PRIMARY KEY, join_date DATE, favorite_brand VARCHAR(20));
CREATE TABLE Orders (order_id INT PRIMARY KEY, order_date DATE, item_id INT, buyer_id INT, seller_id INT);
CREATE TABLE Items (item_id INT PRIMARY KEY, item_brand VARCHAR(20));

INSERT INTO Users VALUES (1, '2018-01-01', 'Lenovo'), (2, '2018-02-09', 'Samsung'), (3, '2018-01-19', 'LG');
INSERT INTO Orders VALUES (1, '2019-08-01', 3, 1, 2), (2, '2018-08-02', 2, 1, 3), (3, '2019-08-03', 3, 2, 3), (4, '2019-08-05', 2, 2, 1), (5, '2018-08-04', 1, 3, 2);
INSERT INTO Items VALUES (1, 'Samsung'), (2, 'Lenovo'), (3, 'LG');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `1, 2019-08-01, 3, 1, 2` trong `Orders` nghĩa là "đơn số 1, ngày 1/8/2019, món hàng số 3, người mua là 1, người bán là 2".

Bỏ bớt thứ gây nhiễu trước: bảng `Items` và cột `favorite_brand` **không dùng tới**. Đề LeetCode hay cho thừa dữ liệu như vậy.

Còn lại ba điều phải làm đúng:

1. **Mỗi người dùng** đều phải có mặt, kể cả người 3 (chỉ mua năm 2018). Vậy phải `LEFT JOIN` từ `Users`.
2. Đếm đơn họ **mua**: nối theo `buyer_id`, không phải `seller_id`.
3. Chỉ tính năm 2019, nhưng không được làm mất người 3. Vì vậy điều kiện về năm phải đặt trong **`ON`**, không đặt ở `WHERE`.

## 3. Đáp án

```sql
SELECT u.user_id AS buyer_id, u.join_date, COUNT(o.order_id) AS orders_in_2019
FROM Users AS u
LEFT JOIN Orders AS o
       ON o.buyer_id = u.user_id
      AND o.order_date BETWEEN '2019-01-01' AND '2019-12-31'
GROUP BY u.user_id, u.join_date;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `FROM Users AS u LEFT JOIN Orders AS o` | Giữ đủ mọi người dùng, ghép thêm đơn nếu có |
| `ON o.buyer_id = u.user_id` | Đơn mà người này là người **mua** |
| `AND o.order_date BETWEEN ...` | Chỉ ghép những đơn của năm 2019 |
| `COUNT(o.order_id)` | Đếm số đơn ghép được, bỏ qua `NULL` |
| `GROUP BY u.user_id, u.join_date` | Mỗi người một dòng |

Đọc thành lời: "Lấy mọi người dùng, ghép với những đơn họ mua trong năm 2019, rồi đếm số đơn của từng người."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Users`:** 3 người.

**Bước 2. `LEFT JOIN`:** người 1 ghép được 1 đơn, người 2 ghép được 2 đơn, người 3 không ghép được đơn nào nên phần đơn là `NULL`.

**Bước 3. `GROUP BY`:** gom theo người.

**Bước 4. `COUNT(o.order_id)`:** lần lượt là 1, 2, 0.

Bảng ngay sau khi nối:

| người | đơn mua năm 2019 | ngày |
| ---: | ---: | :--- |
| 1 | 1 | 2019-08-01 |
| 2 | 3 | 2019-08-03 |
| 2 | 4 | 2019-08-05 |
| 3 | `NULL` | `NULL` |

### Lỗi hay gặp

**1. Đưa điều kiện năm xuống `WHERE`.** Người 3 có dòng `NULL` hoặc dòng năm 2018, cả hai đều bị loại, thế là mất luôn người 3:

| buyer_id | orders_in_2019 |
| ---: | ---: |
| 1 | 1 |
| 2 | 2 |

**2. Dùng `COUNT(*)`.** Người 3 vẫn có một dòng (toàn `NULL`), nên đếm ra 1 thay vì 0.

**3. Nối nhầm `seller_id`.** Ra số đơn đã **bán**.
