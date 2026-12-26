# 3764. Most Common Course Pairs

> **Mức độ:** Hard · **Kiến thức:** `LEAD` lấy dòng tiếp theo, `GROUP BY` theo cặp · **Ôn lại:** [window function](../../sql/10-window-functions.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/most-common-course-pairs/)

## 1. Đề bài

### Bối cảnh

Trang học trực tuyến ghi mỗi khóa học mà học viên hoàn thành, kèm điểm họ chấm. Họ muốn biết **học viên giỏi** thường học khóa nào xong rồi tới khóa nào.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `user_id` | `INT` | Học viên nào |
| `course_id` | `INT` | Khóa nào. Hai cột đầu cùng nhau không trùng |
| `course_name` | `VARCHAR` | Tên khóa |
| `completion_date` | `DATE` | Ngày học xong |
| `course_rating` | `INT` | Điểm chấm từ 1 tới 5 |

### Yêu cầu

Chỉ xét **học viên giỏi**: hoàn thành ít nhất **5 khóa** với điểm trung bình **từ 4 trở lên**.

Xếp các khóa của từng người theo thời gian, lấy mọi **cặp khóa liền nhau** (học xong A thì tới B). Đếm mỗi cặp xuất hiện bao nhiêu lần (`transition_count`). Xếp số lần giảm dần, rồi `first_course`, `second_course` tăng dần.

### Ví dụ

**Bảng `course_completions`:**

| user_id | course_id | course_name | completion_date | course_rating |
| ---: | ---: | :--- | :--- | ---: |
| 1 | 101 | Python | 2026-01-05 | 5 |
| 1 | 102 | SQL | 2026-02-10 | 4 |
| 1 | 103 | React | 2026-03-15 | 5 |
| 1 | 104 | Node.js | 2026-04-20 | 4 |
| 1 | 105 | Docker | 2026-05-25 | 5 |
| 2 | 101 | Python | 2026-01-08 | 4 |
| 2 | 103 | React | 2026-02-14 | 5 |
| 2 | 104 | Node.js | 2026-03-20 | 4 |
| 2 | 105 | Docker | 2026-04-25 | 5 |
| 2 | 106 | AWS | 2026-05-30 | 4 |
| 3 | 101 | Python | 2026-01-10 | 3 |
| 3 | 102 | SQL | 2026-02-12 | 3 |
| 3 | 103 | React | 2026-03-18 | 3 |
| 3 | 104 | Node.js | 2026-04-22 | 2 |
| 3 | 105 | Docker | 2026-05-28 | 3 |

**Kết quả cần in ra:**

| first_course | second_course | transition_count |
| :--- | :--- | ---: |
| Node.js | Docker | 2 |
| React | Node.js | 2 |
| Docker | AWS | 1 |
| Python | React | 1 |
| Python | SQL | 1 |
| SQL | React | 1 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS course_completions;
CREATE TABLE course_completions (user_id INT, course_id INT, course_name VARCHAR(30), completion_date DATE, course_rating INT, PRIMARY KEY (user_id, course_id));

INSERT INTO course_completions VALUES
(1, 101, 'Python', '2026-01-05', 5), (1, 102, 'SQL', '2026-02-10', 4), (1, 103, 'React', '2026-03-15', 5), (1, 104, 'Node.js', '2026-04-20', 4), (1, 105, 'Docker', '2026-05-25', 5),
(2, 101, 'Python', '2026-01-08', 4), (2, 103, 'React', '2026-02-14', 5), (2, 104, 'Node.js', '2026-03-20', 4), (2, 105, 'Docker', '2026-04-25', 5), (2, 106, 'AWS', '2026-05-30', 4),
(3, 101, 'Python', '2026-01-10', 3), (3, 102, 'SQL', '2026-02-12', 3), (3, 103, 'React', '2026-03-18', 3), (3, 104, 'Node.js', '2026-04-22', 2), (3, 105, 'Docker', '2026-05-28', 3);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2, 103, React, 2026-02-14, 5` nghĩa là "học viên 2 học xong khóa React ngày 14/2, chấm 5 điểm".

Chia bài thành ba bước nhỏ:

1. **Chọn học viên giỏi**: 1 và 2 đạt. Học viên 3 đủ 5 khóa nhưng điểm trung bình chỉ 2,8.
2. **Tạo cặp liền nhau** cho từng người. Học viên 2: Python → React → Node.js → Docker → AWS, tạo ra 4 cặp.
3. **Đếm** mỗi cặp.

Bước 2 là chỗ mới: đang đứng ở một dòng, muốn biết **dòng tiếp theo** là gì. Đó là việc của `LEAD`, ngược chiều với `LAG`.

## 3. Đáp án

```sql
WITH top_students AS (
    SELECT user_id
    FROM course_completions
    GROUP BY user_id
    HAVING COUNT(*) >= 5
       AND AVG(course_rating) >= 4
),
transitions AS (
    SELECT course_name AS first_course,
           LEAD(course_name) OVER (PARTITION BY user_id ORDER BY completion_date, course_id) AS second_course
    FROM course_completions
    WHERE user_id IN (SELECT user_id FROM top_students)
)
SELECT first_course, second_course, COUNT(*) AS transition_count
FROM transitions
WHERE second_course IS NOT NULL
GROUP BY first_course, second_course
ORDER BY transition_count DESC, first_course, second_course;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| CTE `top_students` | Mã những học viên giỏi |
| `LEAD(course_name) OVER (...)` | Tên khóa ở dòng **ngay sau** |
| `PARTITION BY user_id` | Chỉ nhìn trong các khóa của cùng một người |
| `ORDER BY completion_date, course_id` | "Ngay sau" tính theo ngày học xong |
| `WHERE second_course IS NOT NULL` | Khóa cuối cùng không có khóa nào theo sau, bỏ đi |
| `GROUP BY first_course, second_course` | Mỗi cặp có thứ tự là một nhóm |

Đọc thành lời: "Chọn học viên giỏi, ghép mỗi khóa với khóa họ học ngay sau đó, rồi đếm từng cặp."

### Câu lệnh chạy từng bước

**Bước 1. CTE `top_students`:** học viên 1 và 2.

**Bước 2. CTE `transitions`:** 10 khóa của hai người, mỗi khóa đi kèm khóa tiếp theo.

**Bước 3. `WHERE second_course IS NOT NULL`:** bỏ 2 dòng là khóa cuối, còn 8 dòng.

**Bước 4. `GROUP BY` và `COUNT(*)`:** 8 dòng gom thành 6 cặp.

**Bước 5. `ORDER BY`:** xếp theo số lần.

Bảng `transitions`, có thêm mã học viên cho dễ theo dõi:

| user_id | first_course | second_course |
| ---: | :--- | :--- |
| 1 | Python | SQL |
| 1 | SQL | React |
| 1 | React | Node.js |
| 1 | Node.js | Docker |
| 1 | Docker | `NULL` |
| 2 | Python | React |
| 2 | React | Node.js |
| 2 | Node.js | Docker |
| 2 | Docker | AWS |
| 2 | AWS | `NULL` |

Để ý thứ tự trong cặp có ý nghĩa: (React, Node.js) và (Node.js, React) là hai cặp khác nhau.

### Lỗi hay gặp

**1. Quên `PARTITION BY user_id`.** Khóa cuối của học viên 1 bị ghép với khóa đầu của học viên 2.

**2. Tự nối bảng với `a.completion_date < b.completion_date`.** Ra **mọi** cặp trước sau, không chỉ cặp liền nhau. Python đi với cả SQL, React, Node.js và Docker.

**3. Lọc học viên giỏi bằng `WHERE course_rating >= 4`.** Đó là lọc từng khóa. Đề nói điểm **trung bình**.
