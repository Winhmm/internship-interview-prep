# 1795. Rearrange Products Table

> **Mức độ:** Easy · **Kiến thức:** `UNION ALL`, xoay cột thành hàng · **Ôn lại:** [UNION](../../sql/03-functions-and-set-operations.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/rearrange-products-table/)

## 1. Đề bài

### Bối cảnh

Bảng `Products` ghi giá của mỗi sản phẩm ở **ba cửa hàng**, mỗi cửa hàng một cột. Kiểu bảng này dễ nhìn cho người, nhưng khó hỏi cho máy: thêm cửa hàng thứ tư là phải thêm cột.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `product_id` | `INT` | Mã sản phẩm, **khóa chính** |
| `store1` | `INT` | Giá ở cửa hàng 1, `NULL` nếu không bán |
| `store2` | `INT` | Giá ở cửa hàng 2 |
| `store3` | `INT` | Giá ở cửa hàng 3 |

### Yêu cầu

Xếp lại thành ba cột `product_id`, `store`, `price`: mỗi dòng là **một sản phẩm ở một cửa hàng**. Cửa hàng không bán sản phẩm đó thì không in dòng nào.

### Ví dụ

**Bảng `Products`:**

| product_id | store1 | store2 | store3 |
| ---: | ---: | ---: | ---: |
| 0 | 95 | 100 | 105 |
| 1 | 70 | `NULL` | 80 |

**Kết quả cần in ra:**

| product_id | store | price |
| ---: | :--- | ---: |
| 0 | store1 | 95 |
| 1 | store1 | 70 |
| 0 | store2 | 100 |
| 0 | store3 | 105 |
| 1 | store3 | 80 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Products;
CREATE TABLE Products (product_id INT PRIMARY KEY, store1 INT, store2 INT, store3 INT);

INSERT INTO Products VALUES (0, 95, 100, 105), (1, 70, NULL, 80);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `1, 70, NULL, 80` nghĩa là "sản phẩm 1 giá 70 ở cửa hàng 1, không bán ở cửa hàng 2, giá 80 ở cửa hàng 3".

Một dòng ngang phải tách thành tối đa ba dòng dọc:

| Trước | Sau |
| :--- | :--- |
| `1, 70, NULL, 80` | `1, store1, 70` và `1, store3, 80` |

Cách nghĩ: viết ba câu truy vấn, mỗi câu lo **một** cửa hàng, rồi xếp chồng ba kết quả lên nhau. Chữ `store1` không nằm trong dữ liệu mà là **tên cột**, nên phải tự viết ra trong dấu nháy.

Bài này ngược với [bài 1179](../conditional-aggregation/1179-reformat-department-table.md), nơi các dòng được xoay thành cột.

## 3. Đáp án

```sql
SELECT product_id, 'store1' AS store, store1 AS price FROM Products WHERE store1 IS NOT NULL
UNION ALL
SELECT product_id, 'store2', store2 FROM Products WHERE store2 IS NOT NULL
UNION ALL
SELECT product_id, 'store3', store3 FROM Products WHERE store3 IS NOT NULL;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `'store1' AS store` | In ra đúng chữ `store1` ở mọi dòng, đặt tên cột là `store` |
| `store1 AS price` | Lấy giá trị trong cột `store1`, đặt tên cột là `price` |
| `WHERE store1 IS NOT NULL` | Bỏ sản phẩm mà cửa hàng này không bán |
| `UNION ALL` | Xếp chồng kết quả của ba câu |

Đọc thành lời: "Lấy giá ở cửa hàng 1, rồi cửa hàng 2, rồi cửa hàng 3, bỏ chỗ trống, và ghép nối tiếp nhau."

### Câu lệnh chạy từng bước

**Bước 1. Câu thứ nhất:** 2 dòng, giá ở cửa hàng 1.

**Bước 2. Câu thứ hai:** 1 dòng, vì sản phẩm 1 không bán ở cửa hàng 2.

**Bước 3. Câu thứ ba:** 2 dòng.

**Bước 4. `UNION ALL`:** xếp chồng thành 5 dòng. Tên cột lấy theo câu đầu tiên.

Để ý hai thứ trông giống nhau mà khác hẳn: `'store1'` có dấu nháy là **một chuỗi chữ**, còn `store1` không có dấu nháy là **tên cột**.

### Lỗi hay gặp

**1. Quên `IS NOT NULL`.** Thừa dòng `1, store2, NULL`.

**2. Viết `store1 <> NULL`.** So sánh với `NULL` không bao giờ đúng, kết quả rỗng.

**3. Dùng `UNION`.** Vẫn đúng, vì các dòng vốn đã khác nhau ở cột `store`. Nhưng `UNION` tốn thêm công đi tìm dòng trùng.
