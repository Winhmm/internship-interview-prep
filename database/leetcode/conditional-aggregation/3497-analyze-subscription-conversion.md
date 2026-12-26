# 3497. Analyze Subscription Conversion

> **Mức độ:** Medium · **Kiến thức:** `AVG` với `IF`, `HAVING` · **Ôn lại:** [truy vấn báo cáo](../../sql/15-analytical-queries.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/analyze-subscription-conversion/)

## 1. Đề bài

### Bối cảnh

Một dịch vụ cho dùng thử miễn phí 7 ngày, sau đó người dùng có thể trả tiền hoặc hủy. Bảng `UserActivity` ghi mỗi ngày mỗi người dùng bao nhiêu phút, và lúc đó đang ở **giai đoạn** nào.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `user_id` | `INT` | Mã người dùng |
| `activity_date` | `DATE` | Ngày |
| `activity_type` | `VARCHAR` | `free_trial` (dùng thử), `paid` (trả tiền), `cancelled` (đã hủy). Ba cột đầu cùng nhau không trùng |
| `activity_duration` | `INT` | Số phút dùng trong ngày |

### Yêu cầu

Tìm những người đã **chuyển từ dùng thử sang trả tiền**. Với mỗi người, in số phút trung bình mỗi ngày trong lúc dùng thử (`trial_avg_duration`) và trong lúc trả tiền (`paid_avg_duration`), làm tròn 2 chữ số. Xếp theo `user_id`.

### Ví dụ

**Bảng `UserActivity`:**

| user_id | activity_date | activity_type | activity_duration |
| ---: | :--- | :--- | ---: |
| 1 | 2026-01-01 | free_trial | 45 |
| 1 | 2026-01-02 | free_trial | 30 |
| 1 | 2026-01-08 | paid | 75 |
| 1 | 2026-01-10 | paid | 90 |
| 1 | 2026-01-12 | paid | 65 |
| 2 | 2026-02-01 | free_trial | 55 |
| 2 | 2026-02-03 | free_trial | 25 |
| 2 | 2026-02-07 | cancelled | 0 |
| 3 | 2026-03-05 | free_trial | 70 |
| 3 | 2026-03-12 | paid | 50 |
| 3 | 2026-04-01 | cancelled | 0 |

**Kết quả cần in ra:**

| user_id | trial_avg_duration | paid_avg_duration |
| ---: | ---: | ---: |
| 1 | 37.50 | 76.67 |
| 3 | 70.00 | 50.00 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS UserActivity;
CREATE TABLE UserActivity (user_id INT, activity_date DATE, activity_type VARCHAR(20), activity_duration INT, PRIMARY KEY (user_id, activity_date, activity_type));

INSERT INTO UserActivity VALUES
(1, '2026-01-01', 'free_trial', 45), (1, '2026-01-02', 'free_trial', 30), (1, '2026-01-08', 'paid', 75), (1, '2026-01-10', 'paid', 90), (1, '2026-01-12', 'paid', 65),
(2, '2026-02-01', 'free_trial', 55), (2, '2026-02-03', 'free_trial', 25), (2, '2026-02-07', 'cancelled', 0),
(3, '2026-03-05', 'free_trial', 70), (3, '2026-03-12', 'paid', 50), (3, '2026-04-01', 'cancelled', 0);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `1, 2026-01-08, paid, 75` nghĩa là "ngày 8/1, người dùng 1 đang là khách trả tiền, dùng 75 phút".

Dịch chữ "đã chuyển đổi" ra dữ liệu: người đó có **ít nhất một dòng `free_trial`** và **ít nhất một dòng `paid`**.

- Người 1: có cả hai. Lấy.
- Người 2: dùng thử rồi hủy, không có `paid`. Bỏ.
- Người 3: có cả hai, dù sau này hủy. Vẫn lấy.

Mỗi người cần **hai** số trung bình tính trên hai nhóm dòng khác nhau, mà kết quả chỉ có **một** dòng. Cách làm: mỗi số trung bình chỉ nhìn những dòng của mình, dòng khác coi như không có (`NULL`), vì `AVG` bỏ qua `NULL`.

## 3. Đáp án

```sql
SELECT user_id,
       ROUND(AVG(IF(activity_type = 'free_trial', activity_duration, NULL)), 2) AS trial_avg_duration,
       ROUND(AVG(IF(activity_type = 'paid', activity_duration, NULL)), 2) AS paid_avg_duration
FROM UserActivity
GROUP BY user_id
HAVING SUM(activity_type = 'free_trial') > 0
   AND SUM(activity_type = 'paid') > 0
ORDER BY user_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `IF(activity_type = 'free_trial', activity_duration, NULL)` | Dòng dùng thử thì lấy số phút, dòng khác thì `NULL` |
| `AVG(...)` | Trung bình của các giá trị khác `NULL` |
| `ROUND(..., 2)` | Làm tròn 2 chữ số |
| `SUM(activity_type = 'paid') > 0` | Đếm số dòng `paid` của người đó, phải có ít nhất một |
| `HAVING ... AND ...` | Chỉ giữ người có đủ cả hai giai đoạn |

Đọc thành lời: "Với mỗi người có cả dùng thử lẫn trả tiền, tính riêng trung bình của từng giai đoạn."

### Câu lệnh chạy từng bước

**Bước 1. `FROM UserActivity`:** 11 dòng.

**Bước 2. `GROUP BY user_id`:** 3 nhóm.

**Bước 3. `HAVING`:** người 2 không có dòng `paid` nên bị loại.

**Bước 4. `SELECT`:** tính hai số trung bình cho hai người còn lại.

Xem người 1, mỗi dòng rơi vào đúng một cột:

| ngày | activity_type | tính cho dùng thử | tính cho trả tiền |
| :--- | :--- | ---: | ---: |
| 2026-01-01 | free_trial | 45 | `NULL` |
| 2026-01-02 | free_trial | 30 | `NULL` |
| 2026-01-08 | paid | `NULL` | 75 |
| 2026-01-10 | paid | `NULL` | 90 |
| 2026-01-12 | paid | `NULL` | 65 |

Dùng thử: (45 + 30) / 2 = 37,5. Trả tiền: (75 + 90 + 65) / 3 = 76,67.

### Lỗi hay gặp

**1. Dùng `0` thay cho `NULL`.** Số 0 vẫn được tính vào mẫu số. Người 1 ra 75 / 5 = 15 thay vì 37,5.

**2. Loại người có dòng `cancelled`.** Người 3 hủy **sau** khi đã trả tiền, vẫn là một lần chuyển đổi thành công.

**3. `WHERE activity_type IN ('free_trial', 'paid')` rồi quên `HAVING`.** Người 2 vẫn còn, với `paid_avg_duration` là `NULL`.
