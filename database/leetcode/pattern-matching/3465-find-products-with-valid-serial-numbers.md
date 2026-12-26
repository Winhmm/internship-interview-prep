# 3465. Find Products with Valid Serial Numbers

> **Mức độ:** Easy · **Kiến thức:** `REGEXP_LIKE` phân biệt hoa thường, ranh giới từ · **Ôn lại:** [LIKE](../../sql/02-data-manipulation.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-products-with-valid-serial-numbers/)

## 1. Đề bài

### Bối cảnh

Phần mô tả sản phẩm là văn bản tự do. Trong đó có thể có **số seri**, và nhân viên kho cần tìm những sản phẩm có số seri đúng quy cách.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `product_id` | `INT` | Mã sản phẩm, không trùng nhau |
| `product_name` | `VARCHAR` | Tên |
| `description` | `VARCHAR` | Mô tả tự do |

### Yêu cầu

Tìm sản phẩm có mô tả **chứa** một số seri hợp lệ, xếp theo `product_id`. Số seri hợp lệ gồm: chữ `SN` **viết hoa**, đúng 4 chữ số, dấu `-`, đúng 4 chữ số. Nó có thể nằm bất cứ đâu trong mô tả.

### Ví dụ

**Bảng `products`:**

| product_id | product_name | description |
| ---: | :--- | :--- |
| 1 | Quạt | Quạt để bàn, seri SN1234-5678 |
| 2 | Nồi | SN9876-1234 bảo hành 2 năm |
| 3 | Ấm | Mã SN1234-56789 in dưới đáy |
| 4 | Đèn | Seri sn1234-5678 |
| 5 | Loa | Kiểm tra SN4321-8765 trên tem |

**Kết quả cần in ra:**

| product_id | product_name | description |
| ---: | :--- | :--- |
| 1 | Quạt | Quạt để bàn, seri SN1234-5678 |
| 2 | Nồi | SN9876-1234 bảo hành 2 năm |
| 5 | Loa | Kiểm tra SN4321-8765 trên tem |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS products;
CREATE TABLE products (product_id INT PRIMARY KEY, product_name VARCHAR(30), description VARCHAR(100));

INSERT INTO products VALUES (1, 'Quạt', 'Quạt để bàn, seri SN1234-5678'), (2, 'Nồi', 'SN9876-1234 bảo hành 2 năm'), (3, 'Ấm', 'Mã SN1234-56789 in dưới đáy'), (4, 'Đèn', 'Seri sn1234-5678'), (5, 'Loa', 'Kiểm tra SN4321-8765 trên tem');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `3, Ấm, Mã SN1234-56789 in dưới đáy` nghĩa là "sản phẩm số 3 là ấm, mô tả có nhắc tới SN1234-56789". Nhóm sau có **5** chữ số nên không đúng quy cách.

Khác với các bài email, ở đây mẫu chỉ cần nằm **trong** mô tả, nên không neo bằng `^` và `$`.

Nhưng bỏ hẳn neo thì lại lỏng quá: `SN1234-56789` có chứa `SN1234-5678`, và ấm sẽ lọt vào. "Đúng 4 chữ số" nghĩa là chữ số thứ tư phải là **chỗ kết thúc**. Regex có ký hiệu riêng cho chỗ bắt đầu và kết thúc của một từ: `\b`.

Thêm một điều: `SN` phải viết hoa. Mặc định MySQL so chuỗi **không phân biệt** hoa thường, nên phải yêu cầu rõ.

## 3. Đáp án

```sql
SELECT product_id, product_name, description
FROM products
WHERE REGEXP_LIKE(description, '\\bSN[0-9]{4}-[0-9]{4}\\b', 'c')
ORDER BY product_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `REGEXP_LIKE(cột, mẫu, 'c')` | Kiểm tra cột có chứa mẫu không. `'c'` là phân biệt hoa thường |
| `\\b` | Ranh giới từ: một bên là chữ hoặc số, bên kia thì không |
| `SN` | Đúng hai chữ này, viết hoa |
| `[0-9]{4}` | Đúng 4 chữ số |
| `-` | Dấu gạch nối |

Đọc thành lời: "Trong mô tả có một từ bắt đầu bằng SN, theo sau là 4 số, gạch nối, 4 số, rồi hết từ."

### Câu lệnh chạy từng bước

**Bước 1. `FROM products`:** 5 sản phẩm.

**Bước 2. `WHERE REGEXP_LIKE`:** tìm mẫu trong từng mô tả.

**Bước 3. `ORDER BY product_id`:** xếp theo mã.

| Sản phẩm | Đoạn cần xét | Giữ lại? |
| :--- | :--- | :---: |
| Quạt | `SN1234-5678` | Có |
| Nồi | `SN9876-1234` | Có |
| Ấm | `SN1234-56789`: thừa một chữ số | Không |
| Đèn | `sn1234-5678`: viết thường | Không |
| Loa | `SN4321-8765` | Có |

Vì sao phải viết **hai** dấu gạch chéo? MySQL đọc chuỗi trước và coi `\` là ký tự đặc biệt, `\\` mới thành một dấu `\` thật để đưa cho regex.

### Lỗi hay gặp

**1. Quên `'c'`.** Đèn với `sn` viết thường cũng được chấp nhận.

**2. Quên `\\b` ở cuối.** Ấm lọt vào.

**3. Neo `^` và `$`.** Chỉ khớp khi cả mô tả **chỉ có** số seri. Kết quả rỗng.
