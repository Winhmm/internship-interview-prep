# 1193. Monthly Transactions I

> **Mức độ:** Medium · **Kiến thức:** `DATE_FORMAT`, `SUM` với `IF` · **Ôn lại:** [hàm tổng hợp](../../sql/03-functions-and-set-operations.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/monthly-transactions-i/)

## 1. Đề bài

### Bối cảnh

Bảng `Transactions` ghi giao dịch thẻ của nhiều nước. Mỗi giao dịch hoặc được duyệt (`approved`), hoặc bị từ chối (`declined`).

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã giao dịch, **khóa chính** |
| `country` | `VARCHAR` | Mã nước |
| `state` | `ENUM('approved', 'declined')` | Kết quả |
| `amount` | `INT` | Số tiền |
| `trans_date` | `DATE` | Ngày giao dịch |

### Yêu cầu

Với **mỗi tháng và mỗi nước**, tính: số giao dịch, số được duyệt, tổng tiền, tổng tiền được duyệt.

### Ví dụ

**Bảng `Transactions`:**

| id | country | state | amount | trans_date |
| ---: | :--- | :--- | ---: | :--- |
| 121 | US | approved | 1000 | 2026-10-18 |
| 122 | US | declined | 2000 | 2026-10-19 |
| 123 | US | approved | 2000 | 2026-11-01 |
| 124 | VN | approved | 3000 | 2026-11-07 |

**Kết quả cần in ra:**

| month | country | trans_count | approved_count | trans_total_amount | approved_total_amount |
| :--- | :--- | ---: | ---: | ---: | ---: |
| 2026-10 | US | 2 | 1 | 3000 | 1000 |
| 2026-11 | US | 1 | 1 | 2000 | 2000 |
| 2026-11 | VN | 1 | 1 | 3000 | 3000 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Transactions;
CREATE TABLE Transactions (id INT PRIMARY KEY, country VARCHAR(4), state ENUM('approved', 'declined'), amount INT, trans_date DATE);

INSERT INTO Transactions VALUES
(121, 'US', 'approved', 1000, '2026-10-18'), (122, 'US', 'declined', 2000, '2026-10-19'), (123, 'US', 'approved', 2000, '2026-11-01'), (124, 'VN', 'approved', 3000, '2026-11-07');
```

</details>

## 2. Hiểu đề

Bốn con số, trong đó hai con chỉ tính **đơn được duyệt**. Nếu dùng `WHERE state = 'approved'` thì hai con số kia bị mất phần bị từ chối.

Vì vậy giữ mọi dòng, và dùng **đếm có điều kiện**: dòng nào thỏa thì cộng 1, không thì cộng 0.

Tháng phải kèm **năm**: tháng 10/2026 khác tháng 10/2025. Định dạng `2026-10`.

## 3. Đáp án

```sql
SELECT DATE_FORMAT(trans_date, '%Y-%m') AS month,
       country,
       COUNT(*) AS trans_count,
       SUM(IF(state = 'approved', 1, 0)) AS approved_count,
       SUM(amount) AS trans_total_amount,
       SUM(IF(state = 'approved', amount, 0)) AS approved_total_amount
FROM Transactions
GROUP BY DATE_FORMAT(trans_date, '%Y-%m'), country;
```

## 4. Giải thích đáp án

- `DATE_FORMAT(ngày, '%Y-%m')`: `%Y` là năm 4 chữ số, `%m` là tháng 2 chữ số.
- `SUM(IF(điều kiện, 1, 0))`: đếm dòng thỏa.
- `SUM(IF(điều kiện, amount, 0))`: cộng tiền của dòng thỏa.

Nhóm (2026-10, US) có hai dòng:

| Giao dịch | `state` | Cộng vào `approved_count` | Cộng vào `approved_total_amount` |
| :---: | :--- | :---: | ---: |
| 121 | `approved` | 1 | 1000 |
| 122 | `declined` | 0 | 0 |

Kỹ thuật này (`SUM` với điều kiện) rất hay dùng trong [truy vấn báo cáo](../../sql/15-analytical-queries.md).

### Lỗi hay gặp

**1. Viết `%M` hoặc `%y`.** `%M` ra chữ `October`, `%y` ra `26`. Phân biệt hoa thường.

**2. Dùng `COUNT(IF(state = 'approved', 1, 0))`.** `COUNT` đếm mọi giá trị **khác `NULL`**, mà 0 cũng khác `NULL`. Kết quả bằng `COUNT(*)`. Muốn dùng `COUNT` thì bỏ số 0 đi: `COUNT(IF(state = 'approved', 1, NULL))`.

**3. `GROUP BY MONTH(trans_date)`.** Gộp chung tháng 10 của mọi năm.
