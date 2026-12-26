# 183. Customers Who Never Order

> **Mức độ:** Easy · **Kiến thức:** `LEFT JOIN`, `IS NULL` · **Ôn lại:** [LEFT JOIN](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/customers-who-never-order/)

## 1. Đề bài

### Bối cảnh

Cửa hàng có danh sách khách và danh sách đơn. Cần gửi mã giảm giá cho những người đã đăng ký mà **chưa mua lần nào**.

### Bảng dữ liệu

**`Customers`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã khách, **khóa chính** |
| `name` | `VARCHAR` | Tên khách |

**`Orders`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã đơn, **khóa chính** |
| `customerId` | `INT` | Đơn này của khách nào |

### Yêu cầu

In tên các khách **không có đơn nào**. Cột kết quả tên `Customers`.

### Ví dụ

**Bảng `Customers`:**

| id | name |
| ---: | :--- |
| 1 | An |
| 2 | Bình |
| 3 | Chi |
| 4 | Dũng |

**Bảng `Orders`:**

| id | customerId |
| ---: | ---: |
| 1 | 3 |
| 2 | 1 |
| 3 | 3 |

**Kết quả cần in ra:**

| Customers |
| :--- |
| Bình |
| Dũng |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Customers, Orders;
CREATE TABLE Customers (id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE Orders (id INT PRIMARY KEY, customerId INT);

INSERT INTO Customers VALUES (1, 'An'), (2, 'Bình'), (3, 'Chi'), (4, 'Dũng');
INSERT INTO Orders VALUES (1, 3), (2, 1), (3, 3);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `1, 3` trong `Orders` nghĩa là "đơn số 1 do khách mã 3 (Chi) đặt".

Tìm thứ **không tồn tại** nghe hơi lạ: bảng `Orders` không hề ghi "Bình chưa mua gì". Mẹo: ghép tất cả khách với đơn của họ bằng `LEFT JOIN`. Ai không có đơn thì phần đơn sẽ trống (`NULL`). Rồi lọc lấy đúng những dòng trống đó.

## 3. Đáp án

```sql
SELECT c.name AS Customers
FROM Customers AS c
LEFT JOIN Orders AS o ON o.customerId = c.id
WHERE o.id IS NULL;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `FROM Customers AS c` | Bắt đầu từ danh sách đầy đủ khách hàng |
| `LEFT JOIN Orders AS o` | Ghép đơn vào, khách không có đơn vẫn ở lại |
| `ON o.customerId = c.id` | Đơn thuộc về khách nào |
| `WHERE o.id IS NULL` | Chỉ giữ dòng mà phần đơn bị trống |

Đọc thành lời: "Lấy mọi khách, ghép với đơn của họ, giữ những người không ghép được đơn nào."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Customers`:** 4 khách.

**Bước 2. `LEFT JOIN Orders`:** thành 5 dòng, vì Chi có hai đơn.

**Bước 3. `WHERE o.id IS NULL`:** còn Bình và Dũng.

**Bước 4. `SELECT`:** in tên.

Bảng tạm ngay sau `LEFT JOIN`:

| id | name | mã đơn | giữ lại? |
| ---: | :--- | ---: | :--- |
| 1 | An | 2 | Không |
| 2 | Bình | `NULL` | Có |
| 3 | Chi | 1 | Không |
| 3 | Chi | 3 | Không |
| 4 | Dũng | `NULL` | Có |

Chi có hai đơn nên có hai dòng, không sao vì cả hai đều bị loại.

Kiểm tra `NULL` trên cột nào? Chọn cột **không bao giờ** `NULL` ở bảng bên phải, tốt nhất là khóa chính `o.id`.

**Cách viết khác**, đọc gần với lời nói hơn:

```sql
SELECT name AS Customers
FROM Customers AS c
WHERE NOT EXISTS (SELECT 1 FROM Orders AS o WHERE o.customerId = c.id);
```

### Lỗi hay gặp

**1. Viết `o.id = NULL`.** So sánh với `NULL` bằng dấu `=` không bao giờ đúng, kết quả rỗng. Phải là `IS NULL`.

**2. Dùng `NOT IN` khi cột có `NULL`.** `WHERE id NOT IN (SELECT customerId FROM Orders)` chạy đúng ở đây. Nhưng chỉ cần **một** đơn có `customerId` là `NULL` thì kết quả rỗng hoàn toàn. `NOT EXISTS` không bị như vậy.

