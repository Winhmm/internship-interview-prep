# 3617. Find Students with Study Spiral Pattern

> **Mức độ:** Hard · **Kiến thức:** `ROW_NUMBER`, `LAG`, so sánh dòng cách nhau một chu kỳ · **Ôn lại:** [window function](../../sql/10-window-functions.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-students-with-study-spiral-pattern/)

## 1. Đề bài

### Bối cảnh

Bảng `study_sessions` ghi mỗi buổi học của mỗi sinh viên. Có người học kiểu **xoay vòng**: Toán, Lý, Hóa, rồi lại Toán, Lý, Hóa. Đề gọi đó là kiểu học xoắn ốc.

### Bảng dữ liệu

**`students`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `student_id` | `INT` | Mã sinh viên, không trùng nhau |
| `student_name` | `VARCHAR` | Tên |
| `major` | `VARCHAR` | Ngành |

**`study_sessions`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `session_id` | `INT` | Mã buổi học, không trùng nhau |
| `student_id` | `INT` | Ai học |
| `subject` | `VARCHAR` | Môn |
| `session_date` | `DATE` | Ngày |
| `hours_studied` | `DECIMAL` | Học mấy giờ |

### Yêu cầu

Tìm sinh viên học theo vòng lặp, thỏa **tất cả**:

- Có ít nhất **3 môn** khác nhau, học theo một thứ tự lặp lại.
- Lặp ít nhất **2 vòng trọn vẹn** (tức là ít nhất 6 buổi).
- Hai buổi liền nhau cách nhau **không quá 2 ngày**.

In thêm `cycle_length` (số môn trong một vòng) và `total_study_hours` (tổng giờ học). Xếp `cycle_length` giảm dần, rồi `total_study_hours` giảm dần.

### Ví dụ

**Bảng `students`:**

| student_id | student_name | major |
| ---: | :--- | :--- |
| 1 | An | Tin học |
| 2 | Bình | Toán |
| 3 | Chi | Vật lý |

**Bảng `study_sessions`:**

| session_id | student_id | subject | session_date | hours_studied |
| ---: | ---: | :--- | :--- | ---: |
| 1 | 1 | Toán | 2026-10-01 | 2.5 |
| 2 | 1 | Lý | 2026-10-02 | 3.0 |
| 3 | 1 | Hóa | 2026-10-03 | 2.0 |
| 4 | 1 | Toán | 2026-10-04 | 2.5 |
| 5 | 1 | Lý | 2026-10-05 | 3.0 |
| 6 | 1 | Hóa | 2026-10-06 | 2.0 |
| 7 | 2 | Toán | 2026-10-01 | 2.0 |
| 8 | 2 | Lý | 2026-10-02 | 2.0 |
| 9 | 2 | Hóa | 2026-10-03 | 2.0 |
| 10 | 2 | Lý | 2026-10-04 | 2.0 |
| 11 | 2 | Toán | 2026-10-05 | 2.0 |
| 12 | 2 | Hóa | 2026-10-06 | 2.0 |
| 13 | 3 | Toán | 2026-10-01 | 1.0 |
| 14 | 3 | Lý | 2026-10-02 | 1.0 |
| 15 | 3 | Hóa | 2026-10-03 | 1.0 |
| 16 | 3 | Toán | 2026-10-09 | 1.0 |
| 17 | 3 | Lý | 2026-10-10 | 1.0 |
| 18 | 3 | Hóa | 2026-10-11 | 1.0 |

**Kết quả cần in ra:**

| student_id | student_name | major | cycle_length | total_study_hours |
| ---: | :--- | :--- | ---: | ---: |
| 1 | An | Tin học | 3 | 15.0 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS students, study_sessions;
CREATE TABLE students (student_id INT PRIMARY KEY, student_name VARCHAR(30), major VARCHAR(30));
CREATE TABLE study_sessions (session_id INT PRIMARY KEY, student_id INT, subject VARCHAR(20), session_date DATE, hours_studied DECIMAL(4,1));

INSERT INTO students VALUES (1, 'An', 'Tin học'), (2, 'Bình', 'Toán'), (3, 'Chi', 'Vật lý');
INSERT INTO study_sessions VALUES
(1, 1, 'Toán', '2026-10-01', 2.5), (2, 1, 'Lý', '2026-10-02', 3), (3, 1, 'Hóa', '2026-10-03', 2), (4, 1, 'Toán', '2026-10-04', 2.5), (5, 1, 'Lý', '2026-10-05', 3), (6, 1, 'Hóa', '2026-10-06', 2),
(7, 2, 'Toán', '2026-10-01', 2), (8, 2, 'Lý', '2026-10-02', 2), (9, 2, 'Hóa', '2026-10-03', 2), (10, 2, 'Lý', '2026-10-04', 2), (11, 2, 'Toán', '2026-10-05', 2), (12, 2, 'Hóa', '2026-10-06', 2),
(13, 3, 'Toán', '2026-10-01', 1), (14, 3, 'Lý', '2026-10-02', 1), (15, 3, 'Hóa', '2026-10-03', 1), (16, 3, 'Toán', '2026-10-09', 1), (17, 3, 'Lý', '2026-10-10', 1), (18, 3, 'Hóa', '2026-10-11', 1);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `4, 1, Toán, 2026-10-04, 2.5` trong `study_sessions` nghĩa là "buổi số 4, An học Toán hai tiếng rưỡi, ngày 4/10".

Xếp các buổi học của mỗi người theo thời gian:

| Sinh viên | Các buổi | Xoay vòng? |
| :--- | :--- | :--- |
| An | Toán, Lý, Hóa, Toán, Lý, Hóa | Có: vòng 3 môn, lặp 2 lần, 15 giờ |
| Bình | Toán, Lý, Hóa, **Lý, Toán**, Hóa | Không: vòng hai sai thứ tự |
| Chi | Toán, Lý, Hóa, (nghỉ 6 ngày), Toán, Lý, Hóa | Không: nghỉ quá 2 ngày |

Làm sao diễn đạt "lặp lại" bằng SQL? Nếu vòng có 3 môn, thì buổi số 4 phải giống buổi số 1, buổi 5 giống buổi 2, buổi 6 giống buổi 3. Nói gọn: **mỗi buổi phải giống buổi đứng trước nó đúng một vòng**.

Độ dài vòng là bao nhiêu? Trong một vòng mỗi môn xuất hiện một lần, nên nó bằng **số môn khác nhau** của người đó.

## 3. Đáp án

```sql
WITH ordered AS (
    SELECT student_id, subject, hours_studied,
           ROW_NUMBER() OVER w AS rn,
           DATEDIFF(session_date, LAG(session_date) OVER w) AS gap
    FROM study_sessions
    WINDOW w AS (PARTITION BY student_id ORDER BY session_date, session_id)
),
totals AS (
    SELECT student_id,
           COUNT(DISTINCT subject) AS cycle_length,
           SUM(hours_studied) AS total_study_hours
    FROM ordered
    GROUP BY student_id
    HAVING COUNT(DISTINCT subject) >= 3
       AND COUNT(*) >= 2 * COUNT(DISTINCT subject)
       AND COUNT(*) % COUNT(DISTINCT subject) = 0
       AND MAX(gap) <= 2
)
SELECT s.student_id, s.student_name, s.major, t.cycle_length, t.total_study_hours
FROM totals AS t
JOIN students AS s ON s.student_id = t.student_id
WHERE NOT EXISTS (
    SELECT 1
    FROM ordered AS a
    JOIN ordered AS b
      ON b.student_id = a.student_id
     AND b.rn = a.rn + t.cycle_length
    WHERE a.student_id = t.student_id
      AND a.subject <> b.subject
)
ORDER BY t.cycle_length DESC, t.total_study_hours DESC;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `WINDOW w AS (...)` | Đặt tên cho một cửa sổ để dùng lại nhiều lần, khỏi chép |
| `ROW_NUMBER() OVER w AS rn` | Buổi thứ mấy của người đó |
| `DATEDIFF(session_date, LAG(session_date) OVER w)` | Cách buổi trước mấy ngày |
| `COUNT(DISTINCT subject)` | Số môn khác nhau, chính là độ dài một vòng |
| `COUNT(*) % COUNT(DISTINCT subject) = 0` | Số buổi chia hết cho độ dài vòng, tức là các vòng đều trọn vẹn |
| `MAX(gap) <= 2` | Khoảng nghỉ dài nhất cũng không quá 2 ngày |
| `b.rn = a.rn + t.cycle_length` | Buổi `b` đứng sau buổi `a` đúng một vòng |
| `NOT EXISTS (... a.subject <> b.subject)` | Không có cặp nào khác môn, tức là lặp hoàn hảo |

Đọc thành lời: "Đánh số các buổi học, giữ người có đủ số môn, đủ vòng, không nghỉ lâu, và mọi buổi đều giống buổi trước đó một vòng."

### Câu lệnh chạy từng bước

**Bước 1. CTE `ordered`:** đánh số buổi và tính khoảng cách ngày.

**Bước 2. CTE `totals`:** tính độ dài vòng, loại Chi vì có lần nghỉ 6 ngày.

**Bước 3. `NOT EXISTS`:** với Bình, buổi 1 là Toán còn buổi 4 là Lý, khác nhau nên bị loại.

**Bước 4. `JOIN students`:** lấy tên và ngành.

**Bước 5. `ORDER BY`:** xếp kết quả.

Kiểm tra vòng lặp của An và Bình, đặt mỗi buổi cạnh buổi cách nó 3 buổi:

| sinh viên | buổi | môn | buổi sau 3 buổi | môn đó | giống nhau? |
| :--- | ---: | :--- | ---: | :--- | :--- |
| An | 1 | Toán | 4 | Toán | Có |
| An | 2 | Lý | 5 | Lý | Có |
| An | 3 | Hóa | 6 | Hóa | Có |
| Bình | 1 | Toán | 4 | Lý | Không |
| Bình | 2 | Lý | 5 | Toán | Không |
| Bình | 3 | Hóa | 6 | Hóa | Có |

Đề không nói rõ phải làm gì khi chỉ **một phần** lịch sử học là xoay vòng. Đáp án này hiểu theo cách đơn giản: xét **toàn bộ** các buổi học của mỗi người.

### Lỗi hay gặp

**1. Chỉ đếm môn và số buổi.** Bình có 3 môn, 6 buổi, đủ cả hai con số nhưng thứ tự lộn xộn. Phải so sánh thứ tự.

**2. Ghi cứng vòng dài 3.** Đề cho phép vòng dài hơn. Phải dùng `cycle_length` của từng người.

**3. Dùng thẳng `LAG(subject, cycle_length)`.** MySQL chỉ cho số lùi là một hằng số, không cho lấy từ cột. Vì vậy phải nối bảng theo `rn`.

