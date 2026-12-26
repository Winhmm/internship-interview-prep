# 586. Customer Placing the Largest Number of Orders

> **Mức độ:** Easy · **Kiến thức:** `GROUP BY`, `ORDER BY COUNT(*)`, `LIMIT` · **Ôn lại:** [GROUP BY](../../sql/04-sorting-and-grouping.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/customer-placing-the-largest-number-of-orders/)

## 1. Đề bài

### Bối cảnh

Cửa hàng ghi mỗi đơn hàng một dòng. Chủ quán muốn tặng quà cho **khách thân nhất**: người đặt nhiều đơn nhất.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `order_number` | `INT` | Mã đơn, **khóa chính** |
| `customer_number` | `INT` | Mã khách đã đặt đơn đó |

### Yêu cầu

In `customer_number` của người đặt **nhiều đơn nhất**. Đề bảo đảm chỉ có **đúng một** người như vậy, không có chuyện hai người bằng nhau.

### Ví dụ

**Bảng `Orders`:**

| order_number | customer_number |
| ---: | ---: |
| 1 | 10 |
| 2 | 20 |
| 3 | 30 |
| 4 | 30 |
| 5 | 20 |
| 6 | 30 |

**Kết quả cần in ra:**

| customer_number |
| ---: |
| 30 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Orders;
CREATE TABLE Orders (order_number INT PRIMARY KEY, customer_number INT);

INSERT INTO Orders VALUES (1, 10), (2, 20), (3, 30), (4, 30), (5, 20), (6, 30);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `4, 30` nghĩa là "đơn số 4 do khách số 30 đặt". Một khách đặt ba đơn thì mã của họ xuất hiện ở ba dòng.

Bảng không có cột "số đơn", phải tự đếm. Nếu làm bằng tay, bạn sẽ:

1. Gom các đơn của cùng một khách lại thành một chồng.
2. Đếm mỗi chồng có mấy đơn.
3. Xếp các chồng từ cao xuống thấp.
4. Lấy chồng đầu tiên.

Bốn việc đó ứng với `GROUP BY`, `COUNT(*)`, `ORDER BY ... DESC`, `LIMIT 1`.

## 3. Đáp án

```sql
SELECT customer_number
FROM Orders
GROUP BY customer_number
ORDER BY COUNT(*) DESC
LIMIT 1;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `SELECT customer_number` | Chỉ in mã khách, không in số đơn |
| `GROUP BY customer_number` | Gom các dòng cùng khách thành một nhóm |
| `COUNT(*)` | Đếm số dòng trong nhóm, tức là số đơn |
| `ORDER BY COUNT(*) DESC` | Xếp nhóm nhiều đơn lên đầu |
| `LIMIT 1` | Chỉ lấy dòng đầu tiên |

Đọc thành lời: "Gom đơn theo khách, xếp khách nhiều đơn lên trước, lấy người đứng đầu."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Orders`:** đọc 6 đơn hàng.

**Bước 2. `GROUP BY customer_number`:** 6 dòng gom thành 3 nhóm, mỗi khách một nhóm.

**Bước 3. `ORDER BY COUNT(*) DESC`:** đếm từng nhóm rồi xếp giảm dần.

**Bước 4. `LIMIT 1`:** giữ lại dòng đầu, là khách 30.

Bảng ngay trước khi `LIMIT` chạy:

| khách | số đơn |
| ---: | ---: |
| 30 | 3 |
| 20 | 2 |
| 10 | 1 |

Để ý: `COUNT(*)` được dùng để **xếp** mà không cần có mặt trong `SELECT`.

**Nếu có nhiều người cùng đứng đầu** (câu hỏi thêm của đề), `LIMIT 1` bỏ sót. Khi đó so số đơn của từng người với số lớn nhất:

```sql
SELECT customer_number
FROM Orders
GROUP BY customer_number
HAVING COUNT(*) = (
    SELECT COUNT(*) FROM Orders GROUP BY customer_number ORDER BY COUNT(*) DESC LIMIT 1
);
```

### Lỗi hay gặp

**1. Viết `MAX(customer_number)`.** Đó là **mã** khách lớn nhất, không phải khách nhiều đơn nhất. Với ví dụ này ra đúng 30 chỉ là tình cờ.

**2. Viết `MAX(COUNT(*))`.** MySQL không cho lồng hai hàm tổng hợp như vậy, báo lỗi `Invalid use of group function`.

**3. Quên `DESC`.** Mặc định xếp tăng dần, nên lấy ra người đặt **ít** nhất.
