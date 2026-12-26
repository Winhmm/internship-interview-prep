# 3673. Find Zombie Sessions

> **Mức độ:** Hard · **Kiến thức:** Nhiều phép đếm có điều kiện, `TIMESTAMPDIFF` · **Ôn lại:** [truy vấn báo cáo](../../sql/15-analytical-queries.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-zombie-sessions/)

## 1. Đề bài

### Bối cảnh

Ứng dụng ghi mọi thao tác của người dùng, gom theo **phiên**. Có những phiên trông như đang hoạt động (mở rất lâu, cuộn liên tục) nhưng người dùng gần như không bấm gì. Đề gọi đó là phiên **zombie**.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `event_id` | `INT` | Mã sự kiện, không trùng nhau |
| `user_id` | `INT` | Ai |
| `event_timestamp` | `DATETIME` | Lúc nào |
| `event_type` | `VARCHAR` | `app_open`, `click`, `scroll`, `purchase`, `app_close` |
| `session_id` | `VARCHAR` | Thuộc phiên nào |
| `event_value` | `INT` | Số tiền nếu là mua, số điểm ảnh nếu là cuộn, còn lại là `NULL` |

### Yêu cầu

Tìm các phiên thỏa **tất cả**:

- Kéo dài **hơn 30 phút**.
- Có **ít nhất 5** lần cuộn (`scroll`).
- Số lần bấm (`click`) chia số lần cuộn **nhỏ hơn 0,20**.
- **Không mua** gì.

In `session_id`, `user_id`, `session_duration_minutes`, `scroll_count`. Xếp `scroll_count` giảm dần, rồi `session_id` tăng dần.

### Ví dụ

**Bảng `app_events`:**

| event_id | user_id | event_timestamp | event_type | session_id | event_value |
| ---: | ---: | :--- | :--- | :--- | ---: |
| 1 | 201 | 2026-03-01 10:00:00 | app_open | S1 | `NULL` |
| 2 | 201 | 2026-03-01 10:05:00 | scroll | S1 | 500 |
| 3 | 201 | 2026-03-01 10:10:00 | scroll | S1 | 750 |
| 4 | 201 | 2026-03-01 10:15:00 | scroll | S1 | 600 |
| 5 | 201 | 2026-03-01 10:20:00 | scroll | S1 | 800 |
| 6 | 201 | 2026-03-01 10:25:00 | scroll | S1 | 550 |
| 7 | 201 | 2026-03-01 10:35:00 | app_close | S1 | `NULL` |
| 8 | 202 | 2026-03-01 11:00:00 | app_open | S2 | `NULL` |
| 9 | 202 | 2026-03-01 11:02:00 | click | S2 | `NULL` |
| 10 | 202 | 2026-03-01 11:05:00 | scroll | S2 | 400 |
| 11 | 202 | 2026-03-01 11:40:00 | purchase | S2 | 50 |
| 12 | 202 | 2026-03-01 11:45:00 | app_close | S2 | `NULL` |
| 13 | 203 | 2026-03-01 12:00:00 | app_open | S3 | `NULL` |
| 14 | 203 | 2026-03-01 12:05:00 | scroll | S3 | 1000 |
| 15 | 203 | 2026-03-01 12:12:00 | app_close | S3 | `NULL` |

**Kết quả cần in ra:**

| session_id | user_id | session_duration_minutes | scroll_count |
| :--- | ---: | ---: | ---: |
| S1 | 201 | 35 | 5 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS app_events;
CREATE TABLE app_events (event_id INT PRIMARY KEY, user_id INT, event_timestamp DATETIME, event_type VARCHAR(20), session_id VARCHAR(10), event_value INT);

INSERT INTO app_events VALUES
(1, 201, '2026-03-01 10:00', 'app_open', 'S1', NULL), (2, 201, '2026-03-01 10:05', 'scroll', 'S1', 500), (3, 201, '2026-03-01 10:10', 'scroll', 'S1', 750), (4, 201, '2026-03-01 10:15', 'scroll', 'S1', 600), (5, 201, '2026-03-01 10:20', 'scroll', 'S1', 800), (6, 201, '2026-03-01 10:25', 'scroll', 'S1', 550), (7, 201, '2026-03-01 10:35', 'app_close', 'S1', NULL),
(8, 202, '2026-03-01 11:00', 'app_open', 'S2', NULL), (9, 202, '2026-03-01 11:02', 'click', 'S2', NULL), (10, 202, '2026-03-01 11:05', 'scroll', 'S2', 400), (11, 202, '2026-03-01 11:40', 'purchase', 'S2', 50), (12, 202, '2026-03-01 11:45', 'app_close', 'S2', NULL),
(13, 203, '2026-03-01 12:00', 'app_open', 'S3', NULL), (14, 203, '2026-03-01 12:05', 'scroll', 'S3', 1000), (15, 203, '2026-03-01 12:12', 'app_close', 'S3', NULL);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `9, 202, 2026-03-01 11:02, click, S2, NULL` nghĩa là "lúc 11 giờ 02, người dùng 202 bấm một cái, thuộc phiên S2".

Mỗi phiên có nhiều dòng, nhưng kết luận thì cho **cả phiên**. Vậy gom theo phiên trước.

"Phiên kéo dài bao lâu" không có sẵn cột nào ghi. Tự tính: thời điểm **muộn nhất** trừ thời điểm **sớm nhất**.

| Phiên | Kéo dài | Cuộn | Bấm | Mua | Zombie? |
| :---: | :---: | :---: | :---: | :---: | :--- |
| S1 | 35 phút | 5 | 0 | 0 | Đủ cả bốn điều kiện |
| S2 | 45 phút | 1 | 1 | 1 | Không: ít cuộn, có mua |
| S3 | 12 phút | 1 | 0 | 0 | Không: quá ngắn |

## 3. Đáp án

```sql
SELECT session_id,
       user_id,
       TIMESTAMPDIFF(MINUTE, MIN(event_timestamp), MAX(event_timestamp)) AS session_duration_minutes,
       SUM(event_type = 'scroll') AS scroll_count
FROM app_events
GROUP BY session_id, user_id
HAVING session_duration_minutes > 30
   AND scroll_count >= 5
   AND SUM(event_type = 'click') / scroll_count < 0.20
   AND SUM(event_type = 'purchase') = 0
ORDER BY scroll_count DESC, session_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `TIMESTAMPDIFF(MINUTE, a, b)` | Số phút từ `a` tới `b` |
| `MIN(event_timestamp)`, `MAX(event_timestamp)` | Sự kiện đầu tiên và cuối cùng của phiên |
| `SUM(event_type = 'scroll')` | Đếm số lần cuộn: mỗi lần cuộn góp 1, việc khác góp 0 |
| `SUM(event_type = 'click') / scroll_count` | Tỷ lệ bấm trên cuộn |
| `SUM(event_type = 'purchase') = 0` | Không có lần mua nào |

Đọc thành lời: "Gom theo phiên, tính độ dài và đếm từng loại thao tác, giữ phiên dài, cuộn nhiều, bấm ít, không mua."

### Câu lệnh chạy từng bước

**Bước 1. `FROM app_events`:** 15 sự kiện.

**Bước 2. `GROUP BY session_id, user_id`:** 3 phiên.

**Bước 3. `HAVING`:** kiểm tra bốn điều kiện trên từng phiên, chỉ S1 đạt.

**Bước 4. `ORDER BY`:** xếp theo số lần cuộn.

| phiên | phút | cuộn | bấm | bấm / cuộn | mua |
| :--- | ---: | ---: | ---: | ---: | ---: |
| S1 | 35 | 5 | 0 | 0.0000 | 0 |
| S2 | 45 | 1 | 1 | 1.0000 | 1 |
| S3 | 12 | 1 | 0 | 0.0000 | 0 |

Điều kiện `scroll_count >= 5` còn có tác dụng phụ tốt: bảo đảm mẫu số của phép chia không bằng 0.

`HAVING session_duration_minutes > 30` dùng tên cột đặt ở `SELECT`. MySQL cho phép, PostgreSQL và SQL Server thì phải viết lại cả biểu thức.

### Lỗi hay gặp

**1. Đếm bằng `COUNT(event_type = 'scroll')`.** `COUNT` đếm mọi giá trị khác `NULL`, mà 0 cũng khác `NULL`. Kết quả bằng tổng số sự kiện của phiên. Phải dùng `SUM`.

**2. Lọc `WHERE event_type <> 'purchase'`.** Chỉ bỏ **dòng** mua hàng, còn phiên có mua vẫn ở lại. Muốn loại cả phiên thì phải dùng `HAVING`.

**3. Trừ thẳng hai `DATETIME`.** MySQL đổi thành số như `20260301103500` rồi trừ, ra kết quả vô nghĩa. Luôn dùng `TIMESTAMPDIFF`.
