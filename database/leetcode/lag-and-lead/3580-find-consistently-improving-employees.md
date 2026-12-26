# 3580. Find Consistently Improving Employees

> **Mức độ:** Medium · **Kiến thức:** `LAG` hai bậc, `ROW_NUMBER` · **Ôn lại:** [window function](../../sql/10-window-functions.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-consistently-improving-employees/)

## 1. Đề bài

### Bối cảnh

Mỗi nhân viên được đánh giá định kỳ, chấm từ 1 tới 5. Phòng nhân sự muốn tìm những người **đi lên đều đặn** trong thời gian gần đây.

### Bảng dữ liệu

**`employees`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `employee_id` | `INT` | Mã nhân viên, không trùng nhau |
| `name` | `VARCHAR` | Tên |

**`performance_reviews`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `review_id` | `INT` | Mã lần đánh giá, không trùng nhau |
| `employee_id` | `INT` | Đánh giá ai |
| `review_date` | `DATE` | Ngày |
| `rating` | `INT` | Điểm từ 1 tới 5 |

### Yêu cầu

Tìm người có **3 lần đánh giá gần nhất tăng dần nghiêm ngặt** (lần sau cao hơn hẳn lần trước). Phải có ít nhất 3 lần đánh giá. In thêm `improvement_score` = điểm lần mới nhất trừ điểm lần cũ nhất trong ba lần đó. Xếp `improvement_score` giảm dần, rồi tên tăng dần.

### Ví dụ

**Bảng `employees`:**

| employee_id | name |
| ---: | :--- |
| 1 | An |
| 2 | Bình |
| 3 | Chi |
| 4 | Dũng |

**Bảng `performance_reviews`:**

| review_id | employee_id | review_date | rating |
| ---: | ---: | :--- | ---: |
| 1 | 1 | 2025-01-15 | 5 |
| 2 | 1 | 2025-04-15 | 2 |
| 3 | 1 | 2025-07-15 | 3 |
| 4 | 1 | 2025-10-15 | 5 |
| 5 | 2 | 2025-02-01 | 3 |
| 6 | 2 | 2025-05-01 | 4 |
| 7 | 2 | 2025-08-01 | 4 |
| 8 | 3 | 2025-03-10 | 1 |
| 9 | 3 | 2025-06-10 | 2 |
| 10 | 4 | 2025-01-20 | 2 |
| 11 | 4 | 2025-04-20 | 3 |
| 12 | 4 | 2025-07-20 | 4 |

**Kết quả cần in ra:**

| employee_id | name | improvement_score |
| ---: | :--- | ---: |
| 1 | An | 3 |
| 4 | Dũng | 2 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS employees, performance_reviews;
CREATE TABLE employees (employee_id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE performance_reviews (review_id INT PRIMARY KEY, employee_id INT, review_date DATE, rating INT);

INSERT INTO employees VALUES (1, 'An'), (2, 'Bình'), (3, 'Chi'), (4, 'Dũng');
INSERT INTO performance_reviews VALUES
(1, 1, '2025-01-15', 5), (2, 1, '2025-04-15', 2), (3, 1, '2025-07-15', 3), (4, 1, '2025-10-15', 5),
(5, 2, '2025-02-01', 3), (6, 2, '2025-05-01', 4), (7, 2, '2025-08-01', 4),
(8, 3, '2025-03-10', 1), (9, 3, '2025-06-10', 2),
(10, 4, '2025-01-20', 2), (11, 4, '2025-04-20', 3), (12, 4, '2025-07-20', 4);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `4, 1, 2025-10-15, 5` trong `performance_reviews` nghĩa là "lần đánh giá số 4, nhân viên 1 (An), ngày 15/10, được 5 điểm".

| Nhân viên | Các lần đánh giá | 3 lần gần nhất | Kết quả |
| :--- | :--- | :--- | :--- |
| An | 5, 2, 3, 5 | 2, 3, 5 | Tăng đều, điểm 5 - 2 = 3 |
| Bình | 3, 4, 4 | 3, 4, 4 | 4 và 4 bằng nhau, không tính |
| Chi | 1, 2 | Chưa đủ 3 | Bỏ |
| Dũng | 2, 3, 4 | 2, 3, 4 | Tăng đều, điểm 2 |

Chỉ cần đứng ở lần đánh giá **mới nhất** của mỗi người và nhìn lại: lần ngay trước bao nhiêu điểm, lần trước nữa bao nhiêu điểm. Hàm `LAG` làm đúng việc "nhìn lại" đó: `LAG(rating, 1)` lùi một dòng, `LAG(rating, 2)` lùi hai dòng.

## 3. Đáp án

```sql
WITH reviews AS (
    SELECT employee_id,
           rating,
           LAG(rating, 1) OVER (PARTITION BY employee_id ORDER BY review_date) AS prev1,
           LAG(rating, 2) OVER (PARTITION BY employee_id ORDER BY review_date) AS prev2,
           ROW_NUMBER() OVER (PARTITION BY employee_id ORDER BY review_date DESC) AS rn
    FROM performance_reviews
)
SELECT e.employee_id, e.name, r.rating - r.prev2 AS improvement_score
FROM reviews AS r
JOIN employees AS e ON e.employee_id = r.employee_id
WHERE r.rn = 1
  AND r.rating > r.prev1
  AND r.prev1 > r.prev2
ORDER BY improvement_score DESC, e.name;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `LAG(rating, 1) OVER (...)` | Điểm của lần đánh giá ngay trước |
| `LAG(rating, 2) OVER (...)` | Điểm của lần trước nữa |
| `PARTITION BY employee_id ORDER BY review_date` | Nhìn lại trong phạm vi một người, theo thời gian |
| `ROW_NUMBER() ... DESC` | Lần mới nhất mang số 1 |
| `WHERE r.rn = 1` | Chỉ đứng ở lần mới nhất |
| `rating > prev1 AND prev1 > prev2` | Ba lần tăng dần |

Đọc thành lời: "Ở lần đánh giá mới nhất của mỗi người, nhìn lại hai lần trước đó, giữ lại nếu điểm tăng dần cả hai bước."

### Câu lệnh chạy từng bước

**Bước 1. CTE `reviews`:** mỗi lần đánh giá có thêm điểm của hai lần trước và số thứ tự tính từ mới nhất.

**Bước 2. `JOIN employees`:** lấy tên.

**Bước 3. `WHERE r.rn = 1`:** mỗi người còn một dòng, là lần mới nhất.

**Bước 4. Hai điều kiện so sánh:** giữ người tăng đều.

**Bước 5. `ORDER BY`:** xếp theo mức cải thiện.

Bảng `reviews`, chỉ in dòng mới nhất của mỗi người:

| tên | prev2 | prev1 | rating | tăng đều? |
| :--- | ---: | ---: | ---: | :--- |
| An | 2 | 3 | 5 | Có |
| Bình | 3 | 4 | 4 | Không |
| Chi | `NULL` | 1 | 2 | Không |
| Dũng | 2 | 3 | 4 | Có |

Chi mới có hai lần nên `prev2` là `NULL`. So sánh với `NULL` không đúng, nên Chi tự bị loại, không cần viết thêm `COUNT(*) >= 3`.

### Lỗi hay gặp

**1. Đòi mọi lần đều tăng.** An từng tụt từ 5 xuống 2, nhưng đó là chuyện cũ. Đề chỉ xét **3 lần gần nhất**.

**2. Quên `r.rn = 1`.** Người có ba lần tăng liên tiếp ở **giữa** quá trình cũng lọt vào, và một người có thể ra nhiều dòng.

**3. Dùng `>=`.** "Nghiêm ngặt" nghĩa là phải cao hơn hẳn, bằng nhau không tính.
