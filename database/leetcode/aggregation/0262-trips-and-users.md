# 262. Trips and Users

> **Mức độ:** Hard · **Kiến thức:** `JOIN` hai lần, tỷ lệ theo ngày · **Ôn lại:** [JOIN](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/trips-and-users/)

## 1. Đề bài

### Bối cảnh

Ứng dụng gọi xe. Mỗi chuyến có một khách và một tài xế, cả hai đều nằm trong bảng `Users`. Có tài khoản đã bị **cấm**, và chuyến của họ không được tính vào thống kê.

### Bảng dữ liệu

**`Trips`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã chuyến, **khóa chính** |
| `client_id` | `INT` | Khách, trỏ tới `Users` |
| `driver_id` | `INT` | Tài xế, trỏ tới `Users` |
| `status` | `ENUM` | `completed`, `cancelled_by_driver`, `cancelled_by_client` |
| `request_at` | `DATE` | Ngày gọi xe |

**`Users`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `users_id` | `INT` | Mã tài khoản, **khóa chính** |
| `banned` | `ENUM('Yes', 'No')` | Có bị cấm không |
| `role` | `ENUM('client', 'driver')` | Khách hay tài xế |

### Yêu cầu

Với mỗi ngày từ **01/10/2026 tới 03/10/2026** có chuyến, tính **tỷ lệ hủy** = số chuyến bị hủy (bởi ai cũng tính) chia tổng số chuyến, chỉ xét các chuyến mà **cả khách lẫn tài xế đều không bị cấm**. Làm tròn 2 chữ số.

### Ví dụ

**Bảng `Trips`:**

| id | client_id | driver_id | status | request_at |
| ---: | ---: | ---: | :--- | :--- |
| 1 | 1 | 10 | completed | 2026-10-01 |
| 2 | 2 | 11 | cancelled_by_driver | 2026-10-01 |
| 3 | 3 | 12 | completed | 2026-10-01 |
| 4 | 4 | 13 | cancelled_by_client | 2026-10-01 |
| 5 | 1 | 10 | completed | 2026-10-02 |
| 6 | 2 | 11 | completed | 2026-10-02 |
| 7 | 3 | 12 | completed | 2026-10-02 |
| 8 | 2 | 12 | completed | 2026-10-03 |
| 9 | 3 | 10 | completed | 2026-10-03 |
| 10 | 4 | 13 | cancelled_by_driver | 2026-10-03 |

**Bảng `Users`:**

| users_id | banned | role |
| ---: | :--- | :--- |
| 1 | No | client |
| 2 | Yes | client |
| 3 | No | client |
| 4 | No | client |
| 10 | No | driver |
| 11 | No | driver |
| 12 | No | driver |
| 13 | No | driver |

**Kết quả cần in ra:**

| Day | Cancellation Rate |
| :--- | ---: |
| 2026-10-01 | 0.33 |
| 2026-10-02 | 0.00 |
| 2026-10-03 | 0.50 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Trips, Users;
CREATE TABLE Trips (id INT PRIMARY KEY, client_id INT, driver_id INT, status ENUM('completed', 'cancelled_by_driver', 'cancelled_by_client'), request_at DATE);
CREATE TABLE Users (users_id INT PRIMARY KEY, banned ENUM('Yes', 'No'), role ENUM('client', 'driver'));

INSERT INTO Trips VALUES
(1, 1, 10, 'completed', '2026-10-01'), (2, 2, 11, 'cancelled_by_driver', '2026-10-01'), (3, 3, 12, 'completed', '2026-10-01'), (4, 4, 13, 'cancelled_by_client', '2026-10-01'),
(5, 1, 10, 'completed', '2026-10-02'), (6, 2, 11, 'completed', '2026-10-02'), (7, 3, 12, 'completed', '2026-10-02'),
(8, 2, 12, 'completed', '2026-10-03'), (9, 3, 10, 'completed', '2026-10-03'), (10, 4, 13, 'cancelled_by_driver', '2026-10-03');
INSERT INTO Users VALUES (1, 'No', 'client'), (2, 'Yes', 'client'), (3, 'No', 'client'), (4, 'No', 'client'), (10, 'No', 'driver'), (11, 'No', 'driver'), (12, 'No', 'driver'), (13, 'No', 'driver');
```

</details>

## 2. Hiểu đề

Đề dài, nhưng tách ra chỉ có ba việc quen thuộc:

1. Bỏ chuyến có người bị cấm: nối `Users` **hai lần**, một lần cho khách, một lần cho tài xế.
2. Lọc khoảng ngày.
3. Tỷ lệ theo ngày: trung bình của 1 và 0.

## 3. Đáp án

```sql
SELECT t.request_at AS Day,
       ROUND(AVG(t.status <> 'completed'), 2) AS `Cancellation Rate`
FROM Trips AS t
JOIN Users AS c ON c.users_id = t.client_id AND c.banned = 'No'
JOIN Users AS d ON d.users_id = t.driver_id AND d.banned = 'No'
WHERE t.request_at BETWEEN '2026-10-01' AND '2026-10-03'
GROUP BY t.request_at;
```

## 4. Giải thích đáp án

`c` và `d` là cùng một bảng `Users`, đóng hai vai. Điều kiện `banned = 'No'` nằm ngay trong `ON` nên chuyến của người bị cấm không ghép được, và tự rơi mất.

| ngày | chuyến | status | bị hủy |
| :--- | ---: | :--- | ---: |
| 2026-10-01 | 1 | completed | 0 |
| 2026-10-01 | 3 | completed | 0 |
| 2026-10-01 | 4 | cancelled_by_client | 1 |
| 2026-10-02 | 5 | completed | 0 |
| 2026-10-02 | 7 | completed | 0 |
| 2026-10-03 | 9 | completed | 0 |
| 2026-10-03 | 10 | cancelled_by_driver | 1 |

Các chuyến 2, 6, 8 của khách số 2 (bị cấm) đã biến mất. Ngày 1/10: 1 trên 3. Ngày 2/10: 0 trên 2. Ngày 3/10: 1 trên 2.

### Lỗi hay gặp

**1. Chỉ kiểm tra khách bị cấm.** Đề nói **cả** tài xế.

**2. So với một kiểu hủy.** Có hai kiểu: do khách và do tài xế. `<> 'completed'` gom cả hai.

**3. Tên cột có dấu cách** phải bọc trong dấu `` ` ``: `` `Cancellation Rate` ``.
