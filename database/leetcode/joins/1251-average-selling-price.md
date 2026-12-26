# 1251. Average Selling Price

> **Mức độ:** Easy · **Kiến thức:** `LEFT JOIN` theo khoảng, `COALESCE` · **Ôn lại:** [JOIN](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/average-selling-price/)

## 1. Đề bài

### Bối cảnh

Giá mỗi sản phẩm thay đổi theo thời gian: mỗi khoảng ngày một giá. Bảng `UnitsSold` ghi bán được bao nhiêu chiếc, ngày nào.

### Bảng dữ liệu

**`Prices`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `product_id` | `INT` | Mã sản phẩm |
| `start_date` | `DATE` | Giá có hiệu lực từ ngày |
| `end_date` | `DATE` | Tới hết ngày. Ba cột đầu cùng nhau là **khóa chính** |
| `price` | `INT` | Giá trong khoảng đó |

**`UnitsSold`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `product_id` | `INT` | Mã sản phẩm |
| `purchase_date` | `DATE` | Ngày bán |
| `units` | `INT` | Số chiếc |

### Yêu cầu

Tính **giá bán trung bình** của mỗi sản phẩm: tổng tiền thu được chia tổng số chiếc, làm tròn 2 chữ số. Sản phẩm chưa bán chiếc nào thì tính là 0.

### Ví dụ

**Bảng `Prices`:**

| product_id | start_date | end_date | price |
| ---: | :--- | :--- | ---: |
| 1 | 2026-02-17 | 2026-02-28 | 5 |
| 1 | 2026-03-01 | 2026-03-22 | 20 |
| 2 | 2026-02-01 | 2026-02-20 | 15 |
| 3 | 2026-02-21 | 2026-03-31 | 30 |

**Bảng `UnitsSold`:**

| product_id | purchase_date | units |
| ---: | :--- | ---: |
| 1 | 2026-02-25 | 100 |
| 1 | 2026-03-01 | 15 |
| 2 | 2026-02-10 | 200 |

**Kết quả cần in ra:**

| product_id | average_price |
| ---: | ---: |
| 1 | 6.96 |
| 2 | 15.00 |
| 3 | 0.00 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Prices, UnitsSold;
CREATE TABLE Prices (product_id INT, start_date DATE, end_date DATE, price INT, PRIMARY KEY (product_id, start_date, end_date));
CREATE TABLE UnitsSold (product_id INT, purchase_date DATE, units INT);

INSERT INTO Prices VALUES (1, '2026-02-17', '2026-02-28', 5), (1, '2026-03-01', '2026-03-22', 20), (2, '2026-02-01', '2026-02-20', 15), (3, '2026-02-21', '2026-03-31', 30);
INSERT INTO UnitsSold VALUES (1, '2026-02-25', 100), (1, '2026-03-01', 15), (2, '2026-02-10', 200);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `1, 2026-02-17, 2026-02-28, 5` trong `Prices` nghĩa là "sản phẩm 1 có giá 5 từ ngày 17/2 tới hết ngày 28/2".

Sản phẩm 1 bán 100 chiếc giá 5 và 15 chiếc giá 20. Giá trung bình **không phải** (5 + 20) / 2 = 12,5. Phần lớn bán giá 5, nên trung bình phải gần 5. Đây là **trung bình có trọng số**:

> (100 × 5 + 15 × 20) / (100 + 15) = 800 / 115 = 6,96

Để biết mỗi lần bán ứng với giá nào, nối theo hai điều kiện: đúng sản phẩm, và ngày bán **nằm trong khoảng** hiệu lực.

## 3. Đáp án

```sql
SELECT p.product_id,
       ROUND(COALESCE(SUM(p.price * u.units) / SUM(u.units), 0), 2) AS average_price
FROM Prices AS p
LEFT JOIN UnitsSold AS u
       ON u.product_id = p.product_id
      AND u.purchase_date BETWEEN p.start_date AND p.end_date
GROUP BY p.product_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `FROM Prices AS p` | Bắt đầu từ bảng giá để giữ đủ mọi sản phẩm |
| `LEFT JOIN UnitsSold AS u` | Ghép các lần bán, không bán được thì `NULL` |
| `u.purchase_date BETWEEN p.start_date AND p.end_date` | Ngày bán nằm trong khoảng giá đó có hiệu lực |
| `SUM(p.price * u.units)` | Tổng tiền thu được |
| `/ SUM(u.units)` | Chia cho tổng số chiếc |
| `COALESCE(..., 0)` | Chưa bán chiếc nào thì ra 0 thay vì `NULL` |

Đọc thành lời: "Ghép mỗi lần bán với giá đang có hiệu lực hôm đó, rồi lấy tổng tiền chia tổng số chiếc của từng sản phẩm."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Prices`:** 4 khoảng giá.

**Bước 2. `LEFT JOIN UnitsSold`:** 3 khoảng giá tìm được lần bán, khoảng của sản phẩm 3 thì không.

**Bước 3. `GROUP BY p.product_id`:** 3 nhóm.

**Bước 4. Hai `SUM` và phép chia:** ra giá trung bình có trọng số.

**Bước 5. `COALESCE` và `ROUND`:** xử lý `NULL` rồi làm tròn.

| sản phẩm | giá | ngày bán | số chiếc | tiền |
| ---: | ---: | :--- | ---: | ---: |
| 1 | 5 | 2026-02-25 | 100 | 500 |
| 1 | 20 | 2026-03-01 | 15 | 300 |
| 2 | 15 | 2026-02-10 | 200 | 3000 |
| 3 | 30 | `NULL` | `NULL` | `NULL` |

Điểm mới của bài này là điều kiện nối dùng `BETWEEN`: nối theo **khoảng**, không chỉ theo dấu bằng.

### Lỗi hay gặp

**1. `AVG(price)`.** Bỏ qua số lượng bán. Sản phẩm 1 ra 12,5 thay vì 6,96.

**2. Quên điều kiện ngày.** Mỗi lần bán ghép với **mọi** mức giá của sản phẩm đó.

**3. Dùng `JOIN` thường.** Mất sản phẩm 3.
