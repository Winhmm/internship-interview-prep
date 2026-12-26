# 1174. Immediate Food Delivery II

> **Mức độ:** Medium · **Kiến thức:** Truy vấn con với hai cột, tỷ lệ · **Ôn lại:** [hàm tổng hợp](../../sql/03-functions-and-set-operations.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/immediate-food-delivery-ii/)

## 1. Đề bài

### Bối cảnh

Khách đặt đồ ăn và chọn ngày muốn nhận. Nếu ngày muốn nhận **trùng ngày đặt** thì gọi là đơn **giao ngay** (`immediate`), còn lại là đơn **hẹn trước**.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `delivery_id` | `INT` | Mã đơn, **khóa chính** |
| `customer_id` | `INT` | Khách nào |
| `order_date` | `DATE` | Ngày đặt |
| `customer_pref_delivery_date` | `DATE` | Ngày khách muốn nhận |

### Yêu cầu

Trong các **đơn đầu tiên** của mỗi khách, bao nhiêu **phần trăm** là đơn giao ngay? Làm tròn 2 chữ số. Mỗi khách chỉ có đúng một đơn đầu tiên.

### Ví dụ

**Bảng `Delivery`:**

| delivery_id | customer_id | order_date | customer_pref_delivery_date |
| ---: | ---: | :--- | :--- |
| 1 | 1 | 2026-08-01 | 2026-08-02 |
| 2 | 2 | 2026-08-02 | 2026-08-02 |
| 3 | 1 | 2026-08-11 | 2026-08-12 |
| 4 | 3 | 2026-08-24 | 2026-08-24 |
| 5 | 3 | 2026-08-21 | 2026-08-22 |
| 6 | 2 | 2026-08-11 | 2026-08-13 |
| 7 | 4 | 2026-08-09 | 2026-08-09 |

**Kết quả cần in ra:**

| immediate_percentage |
| ---: |
| 50.00 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Delivery;
CREATE TABLE Delivery (delivery_id INT PRIMARY KEY, customer_id INT, order_date DATE, customer_pref_delivery_date DATE);

INSERT INTO Delivery VALUES
(1, 1, '2026-08-01', '2026-08-02'), (2, 2, '2026-08-02', '2026-08-02'), (3, 1, '2026-08-11', '2026-08-12'),
(4, 3, '2026-08-24', '2026-08-24'), (5, 3, '2026-08-21', '2026-08-22'), (6, 2, '2026-08-11', '2026-08-13'), (7, 4, '2026-08-09', '2026-08-09');
```

</details>

## 2. Hiểu đề

Hai bước: tìm **đơn đầu tiên** của mỗi khách, rồi tính tỷ lệ trên những đơn đó thôi.

Làm sao lấy **cả dòng** của đơn đầu tiên? `MIN(order_date)` chỉ cho ngày. Mẹo: có cặp (khách, ngày đầu) rồi thì quay lại bảng, lấy những dòng khớp đúng **cặp** đó.

## 3. Đáp án

```sql
SELECT ROUND(100 * AVG(order_date = customer_pref_delivery_date), 2) AS immediate_percentage
FROM Delivery
WHERE (customer_id, order_date) IN (
    SELECT customer_id, MIN(order_date)
    FROM Delivery
    GROUP BY customer_id
);
```

## 4. Giải thích đáp án

`WHERE (a, b) IN (...)` so **hai cột cùng lúc**. Các dòng còn lại sau `WHERE`:

| khách | đơn | ngày đặt | ngày nhận | giao ngay |
| ---: | ---: | :--- | :--- | ---: |
| 1 | 1 | 2026-08-01 | 2026-08-02 | 0 |
| 2 | 2 | 2026-08-02 | 2026-08-02 | 1 |
| 3 | 5 | 2026-08-21 | 2026-08-22 | 0 |
| 4 | 7 | 2026-08-09 | 2026-08-09 | 1 |

Phép so sánh `=` trong MySQL trả về 1 hoặc 0, nên trung bình của nó chính là tỷ lệ: 2 / 4 = 0,5, nhân 100 là 50%.

### Lỗi hay gặp

**1. Chỉ so ngày:** `WHERE order_date IN (SELECT MIN(order_date) ...)`. Đơn thứ hai của khách này có thể trùng ngày với đơn đầu của khách khác, và lọt vào. Ở đây đơn số 6 của khách 2 và đơn số 3 của khách 1 cùng ngày 11/8, chỉ cần có một khách mới đặt ngày 11/8 là sai.

**2. Quên nhân 100.** Đề hỏi **phần trăm**, không phải tỷ lệ từ 0 tới 1.

**3. Tính trên mọi đơn.** Đơn 4 giao ngay nhưng là đơn **thứ hai** của khách 3, không được tính.
