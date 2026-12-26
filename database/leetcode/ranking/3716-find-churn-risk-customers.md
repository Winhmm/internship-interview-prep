# 3716. Find Churn Risk Customers

> **Mức độ:** Medium · **Kiến thức:** `ROW_NUMBER` lấy sự kiện cuối, kết hợp `GROUP BY` · **Ôn lại:** [window function](../../sql/10-window-functions.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-churn-risk-customers/)

## 1. Đề bài

### Bối cảnh

Dịch vụ thuê bao hằng tháng có ba gói. Bảng `subscription_events` ghi mỗi lần khách bắt đầu, nâng gói, hạ gói hoặc hủy. Công ty muốn phát hiện khách **sắp bỏ đi** để giữ lại kịp.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `event_id` | `INT` | Mã sự kiện, không trùng nhau |
| `user_id` | `INT` | Khách nào |
| `event_date` | `DATE` | Ngày |
| `event_type` | `VARCHAR` | `start`, `upgrade`, `downgrade`, `cancel` |
| `plan_name` | `VARCHAR` | `basic`, `standard`, `premium`, hoặc `NULL` nếu hủy |
| `monthly_amount` | `DECIMAL` | Tiền mỗi tháng **sau** sự kiện này, 0 nếu hủy |

### Yêu cầu

Tìm khách thỏa **tất cả**:

- Còn đang dùng: sự kiện **cuối cùng** không phải `cancel`.
- Từng **hạ gói** ít nhất một lần.
- Tiền gói hiện tại **dưới 50%** mức cao nhất từng trả.
- Đã là khách ít nhất **60 ngày** (tính từ sự kiện đầu tới sự kiện cuối).

In `user_id`, `current_plan`, `current_monthly_amount`, `max_historical_amount`, `days_as_subscriber`. Xếp `days_as_subscriber` giảm dần, rồi `user_id` tăng dần.

### Ví dụ

**Bảng `subscription_events`:**

| event_id | user_id | event_date | event_type | plan_name | monthly_amount |
| ---: | ---: | :--- | :--- | :--- | ---: |
| 1 | 501 | 2026-01-01 | start | premium | 29.99 |
| 2 | 501 | 2026-02-15 | downgrade | standard | 19.99 |
| 3 | 501 | 2026-03-20 | downgrade | basic | 9.99 |
| 4 | 502 | 2026-01-10 | start | basic | 9.99 |
| 5 | 502 | 2026-03-25 | upgrade | premium | 29.99 |
| 6 | 503 | 2026-01-15 | start | premium | 29.99 |
| 7 | 503 | 2026-03-01 | downgrade | basic | 9.99 |
| 8 | 503 | 2026-03-30 | cancel | `NULL` | 0.00 |
| 9 | 504 | 2026-01-05 | start | premium | 29.99 |
| 10 | 504 | 2026-03-15 | downgrade | standard | 19.99 |

**Kết quả cần in ra:**

| user_id | current_plan | current_monthly_amount | max_historical_amount | days_as_subscriber |
| ---: | :--- | ---: | ---: | ---: |
| 501 | basic | 9.99 | 29.99 | 78 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS subscription_events;
CREATE TABLE subscription_events (event_id INT PRIMARY KEY, user_id INT, event_date DATE, event_type VARCHAR(20), plan_name VARCHAR(20), monthly_amount DECIMAL(6,2));

INSERT INTO subscription_events VALUES
(1, 501, '2026-01-01', 'start', 'premium', 29.99), (2, 501, '2026-02-15', 'downgrade', 'standard', 19.99), (3, 501, '2026-03-20', 'downgrade', 'basic', 9.99),
(4, 502, '2026-01-10', 'start', 'basic', 9.99), (5, 502, '2026-03-25', 'upgrade', 'premium', 29.99),
(6, 503, '2026-01-15', 'start', 'premium', 29.99), (7, 503, '2026-03-01', 'downgrade', 'basic', 9.99), (8, 503, '2026-03-30', 'cancel', NULL, 0),
(9, 504, '2026-01-05', 'start', 'premium', 29.99), (10, 504, '2026-03-15', 'downgrade', 'standard', 19.99);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2, 501, 2026-02-15, downgrade, standard, 19.99` nghĩa là "ngày 15/2, khách 501 hạ xuống gói standard, từ đó trả 19,99 mỗi tháng".

Trong bốn điều kiện có **hai loại**:

- Loại nhìn vào **một dòng cụ thể**: sự kiện cuối cùng là gì, gói hiện tại bao nhiêu tiền.
- Loại nhìn vào **cả nhóm**: có lần hạ gói nào không, mức cao nhất, số ngày.

Vì vậy tính riêng hai phần rồi nối lại:

| Khách | Sự kiện cuối | Hạ gói? | Hiện tại so với cao nhất | Kết luận |
| :---: | :--- | :---: | :--- | :--- |
| 501 | downgrade | Có | 9,99 / 29,99 = 33% | Có nguy cơ |
| 502 | upgrade | Không | 100% | Không |
| 503 | **cancel** | Có | 0% | Đã bỏ đi rồi, không còn là "sắp" |
| 504 | downgrade | Có | 19,99 / 29,99 = **67%** | Không |

## 3. Đáp án

```sql
WITH last_event AS (
    SELECT user_id, event_type, plan_name, monthly_amount,
           ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY event_date DESC, event_id DESC) AS rn
    FROM subscription_events
),
history AS (
    SELECT user_id,
           MAX(monthly_amount) AS max_amount,
           SUM(event_type = 'downgrade') AS downgrades,
           DATEDIFF(MAX(event_date), MIN(event_date)) AS days
    FROM subscription_events
    GROUP BY user_id
)
SELECT l.user_id,
       l.plan_name AS current_plan,
       l.monthly_amount AS current_monthly_amount,
       h.max_amount AS max_historical_amount,
       h.days AS days_as_subscriber
FROM last_event AS l
JOIN history AS h ON h.user_id = l.user_id
WHERE l.rn = 1
  AND l.event_type <> 'cancel'
  AND h.downgrades >= 1
  AND l.monthly_amount < 0.5 * h.max_amount
  AND h.days >= 60
ORDER BY days_as_subscriber DESC, l.user_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| CTE `last_event` | Đánh số sự kiện từ mới tới cũ, số 1 là tình trạng hiện tại |
| `event_date DESC, event_id DESC` | Hai sự kiện cùng ngày thì sự kiện có mã lớn hơn là sau |
| CTE `history` | Mỗi khách một dòng tổng kết cả quá trình |
| `SUM(event_type = 'downgrade')` | Đếm số lần hạ gói |
| `l.monthly_amount < 0.5 * h.max_amount` | Tiền hiện tại chưa bằng nửa mức cao nhất |

Đọc thành lời: "Lấy tình trạng hiện tại của từng khách, đặt cạnh tổng kết cả quá trình, rồi lọc theo bốn điều kiện."

### Câu lệnh chạy từng bước

**Bước 1. CTE `last_event`:** đánh số 10 sự kiện.

**Bước 2. CTE `history`:** 4 dòng, mỗi khách một dòng.

**Bước 3. `JOIN` và `l.rn = 1`:** mỗi khách còn một dòng có đủ hai loại thông tin.

**Bước 4. `WHERE`:** lọc theo bốn điều kiện, chỉ 501 đạt.

| khách | sự kiện cuối | lần hạ gói | hiện tại | cao nhất | số ngày |
| ---: | :--- | ---: | ---: | ---: | ---: |
| 501 | downgrade | 2 | 9.99 | 29.99 | 78 |
| 502 | upgrade | 0 | 29.99 | 29.99 | 74 |
| 503 | cancel | 1 | 0.00 | 29.99 | 74 |
| 504 | downgrade | 1 | 19.99 | 29.99 | 69 |

### Lỗi hay gặp

**1. Loại mọi khách từng có `cancel`.** Khách có thể hủy rồi đăng ký lại. Đề chỉ xét sự kiện **cuối cùng**.

**2. Lấy `MIN(monthly_amount)` làm mức hiện tại.** Khách hạ gói rồi nâng lại thì mức thấp nhất không phải mức hiện tại.
