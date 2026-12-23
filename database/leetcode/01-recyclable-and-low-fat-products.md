# Bài 1: Sản phẩm ít béo và tái chế được (Recyclable and Low Fat Products)

> **Database · LeetCode · Bài 1**

| Đề gốc | Mức độ | Kiến thức | Học trước |
| :--- | :---: | :--- | :--- |
| [LeetCode 1757](https://leetcode.com/problems/recyclable-and-low-fat-products/) | Easy | `WHERE`, `AND` | [Toán tử logic AND, OR, NOT](../sql/01-fundamentals.md#42-toán-tử-logic-and-or-not) |

---

## 1. Đề bài

Bảng `Products` ghi thông tin sản phẩm. Tìm **mã** các sản phẩm vừa **ít béo**, vừa **tái chế được**.

| Cột | Kiểu | Ý nghĩa |
| :--- | :--- | :--- |
| `product_id` | `INT` | Mã sản phẩm, khóa chính |
| `low_fats` | `ENUM('Y', 'N')` | `Y` là ít béo |
| `recyclable` | `ENUM('Y', 'N')` | `Y` là tái chế được |

Thứ tự kết quả tùy ý.

## 2. Phân tích

Gạch chân từ khóa trong đề rồi dịch từng phần sang SQL:

| Đề nói | SQL |
| :--- | :--- |
| Tìm **mã** sản phẩm | `SELECT product_id` |
| Trong bảng `Products` | `FROM Products` |
| **Ít béo** | `low_fats = 'Y'` |
| **vừa ... vừa ...** | `AND` |
| **Tái chế được** | `recyclable = 'Y'` |

Chữ "vừa ... vừa ..." nghĩa là **cả hai** điều kiện phải đúng, nên dùng `AND`.

## 3. Lời giải

```sql
SELECT product_id
FROM Products
WHERE low_fats = 'Y' AND recyclable = 'Y';
```

## 4. Chạy thử

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Products;
CREATE TABLE Products (
    product_id INT PRIMARY KEY,
    low_fats ENUM('Y', 'N'),
    recyclable ENUM('Y', 'N')
);

INSERT INTO Products (product_id, low_fats, recyclable) VALUES
(1, 'Y', 'N'),
(2, 'Y', 'Y'),
(3, 'N', 'Y'),
(4, 'Y', 'Y'),
(5, 'N', 'N');
```

```sql
SELECT product_id
FROM Products
WHERE low_fats = 'Y' AND recyclable = 'Y';
```

**Kết quả:**

```text
+------------+
| product_id |
+------------+
|          2 |
|          4 |
+------------+
2 rows in set
```

Đi từng dòng: 1 không tái chế được, 3 không ít béo, 5 không được điều kiện nào. Chỉ 2 và 4 qua được cả hai.

## 5. Lỗi hay gặp

**Dùng `OR` thay cho `AND`.** Khi đó chỉ cần đúng một điều kiện là được nhận:

```sql
SELECT product_id
FROM Products
WHERE low_fats = 'Y' OR recyclable = 'Y';
```

**Kết quả:**

```text
+------------+
| product_id |
+------------+
|          1 |
|          2 |
|          3 |
|          4 |
+------------+
4 rows in set
```

Ra bốn sản phẩm, thừa 1 và 3. Mẹo thử nhanh: lấy một dòng chỉ thỏa **một** điều kiện, hỏi "đề có muốn dòng này không?".

**Lấy thừa cột.** Đề chỉ hỏi mã, viết `SELECT *` thì LeetCode chấm sai dù lọc đúng dòng.

## 6. Tự hỏi thêm

<details>
<summary><b>Đổi thứ tự hai điều kiện quanh AND thì kết quả có đổi không?</b></summary>

Không. `A AND B` giống `B AND A`.

</details>

<details>
<summary><b>Tìm sản phẩm ít béo nhưng KHÔNG tái chế được thì viết thế nào?</b></summary>

`WHERE low_fats = 'Y' AND recyclable = 'N'`. Với dữ liệu mẫu, kết quả là sản phẩm 1.

</details>

---

|   | [Về đầu trang](#bài-1-sản-phẩm-ít-béo-và-tái-chế-được-recyclable-and-low-fat-products) | [Bài 2: Khách không do người số 2 giới thiệu »](./02-find-customer-referee.md) |
| :--- | :---: | ---: |
