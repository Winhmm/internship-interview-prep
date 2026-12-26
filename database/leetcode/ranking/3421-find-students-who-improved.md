# 3421. Find Students Who Improved

> **Mức độ:** Medium · **Kiến thức:** `ROW_NUMBER` hai chiều, lấy lần đầu và lần cuối · **Ôn lại:** [window function](../../sql/10-window-functions.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-students-who-improved/)

## 1. Đề bài

### Bối cảnh

Bảng `Scores` lưu điểm mỗi lần thi. Một học sinh có thể thi cùng một môn nhiều lần vào những ngày khác nhau.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `student_id` | `INT` | Mã học sinh |
| `subject` | `VARCHAR` | Môn |
| `score` | `INT` | Điểm, từ 0 tới 100 |
| `exam_date` | `VARCHAR` | Ngày thi, viết dạng năm-tháng-ngày. Ba cột `student_id`, `subject`, `exam_date` cùng nhau là **khóa chính** |

### Yêu cầu

Tìm những học sinh **tiến bộ** trong một môn: đã thi môn đó vào **ít nhất hai ngày**, và điểm lần **cuối** cao hơn điểm lần **đầu**. In thêm điểm lần đầu (`first_score`) và lần cuối (`latest_score`). Xếp theo `student_id`, rồi `subject`.

### Ví dụ

**Bảng `Scores`:**

| student_id | subject | score | exam_date |
| ---: | :--- | ---: | :--- |
| 101 | Lý | 65 | 2026-01-15 |
| 101 | Lý | 60 | 2026-02-15 |
| 101 | Toán | 70 | 2026-01-15 |
| 101 | Toán | 60 | 2026-02-15 |
| 101 | Toán | 85 | 2026-03-15 |
| 102 | Toán | 80 | 2026-01-15 |
| 102 | Toán | 85 | 2026-02-15 |
| 103 | Toán | 90 | 2026-01-15 |

**Kết quả cần in ra:**

| student_id | subject | first_score | latest_score |
| ---: | :--- | ---: | ---: |
| 101 | Toán | 70 | 85 |
| 102 | Toán | 80 | 85 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Scores;
CREATE TABLE Scores (student_id INT, subject VARCHAR(20), score INT, exam_date VARCHAR(10), PRIMARY KEY (student_id, subject, exam_date));

INSERT INTO Scores VALUES
(101, 'Toán', 70, '2026-01-15'), (101, 'Toán', 60, '2026-02-15'), (101, 'Toán', 85, '2026-03-15'),
(101, 'Lý', 65, '2026-01-15'), (101, 'Lý', 60, '2026-02-15'),
(102, 'Toán', 80, '2026-01-15'), (102, 'Toán', 85, '2026-02-15'),
(103, 'Toán', 90, '2026-01-15');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `101, Lý, 60, 2026-02-15` nghĩa là "học sinh 101 thi môn Lý ngày 15/2, được 60 điểm".

Xét từng cặp **(học sinh, môn)**, không phải từng học sinh:

| Học sinh, môn | Các lần thi theo thời gian | Tiến bộ? |
| :--- | :--- | :--- |
| 101, Toán | 70, 60, 85 | Có: 85 hơn 70. Lần tụt xuống 60 ở giữa không quan trọng |
| 101, Lý | 65, 60 | Không |
| 102, Toán | 80, 85 | Có |
| 103, Toán | 90 | Không: mới thi một lần |

Khó ở chỗ: "điểm lần đầu" không phải là điểm **thấp nhất**, mà là điểm của ngày **sớm nhất**. Phải tìm ra **dòng** sớm nhất rồi mới lấy điểm của dòng đó. `MIN(score)` không làm được.

Cách làm: đánh số các lần thi hai lượt, một lượt từ sớm tới muộn, một lượt từ muộn về sớm. Dòng số 1 của lượt đầu là lần đầu, dòng số 1 của lượt sau là lần cuối.

## 3. Đáp án

```sql
WITH ranked AS (
    SELECT student_id, subject, score,
           ROW_NUMBER() OVER (PARTITION BY student_id, subject ORDER BY exam_date) AS from_start,
           ROW_NUMBER() OVER (PARTITION BY student_id, subject ORDER BY exam_date DESC) AS from_end
    FROM Scores
)
SELECT f.student_id, f.subject, f.score AS first_score, l.score AS latest_score
FROM ranked AS f
JOIN ranked AS l
  ON l.student_id = f.student_id
 AND l.subject = f.subject
WHERE f.from_start = 1
  AND l.from_end = 1
  AND l.score > f.score
ORDER BY f.student_id, f.subject;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `PARTITION BY student_id, subject` | Đánh số riêng cho từng cặp học sinh và môn |
| `ORDER BY exam_date` | Số 1 là lần thi sớm nhất |
| `ORDER BY exam_date DESC` | Số 1 là lần thi muộn nhất |
| `ranked AS f JOIN ranked AS l` | Dùng cùng một bảng hai lần: `f` lấy lần đầu, `l` lấy lần cuối |
| `l.score > f.score` | Điểm lần cuối cao hơn |

Đọc thành lời: "Với mỗi học sinh và mỗi môn, đặt lần thi đầu cạnh lần thi cuối, giữ lại nếu điểm cuối cao hơn."

### Câu lệnh chạy từng bước

**Bước 1. CTE `ranked`:** 8 lần thi, mỗi dòng có thêm hai số thứ tự.

**Bước 2. `JOIN`:** ghép các lần thi của cùng học sinh, cùng môn với nhau.

**Bước 3. `WHERE`:** chỉ giữ cặp gồm lần đầu và lần cuối, với điểm cuối cao hơn.

**Bước 4. `ORDER BY`:** xếp theo học sinh rồi theo môn.

Bảng `ranked`:

| student_id | subject | exam_date | score | from_start | from_end |
| ---: | :--- | :--- | ---: | ---: | ---: |
| 101 | Lý | 2026-01-15 | 65 | 1 | 2 |
| 101 | Lý | 2026-02-15 | 60 | 2 | 1 |
| 101 | Toán | 2026-01-15 | 70 | 1 | 3 |
| 101 | Toán | 2026-02-15 | 60 | 2 | 2 |
| 101 | Toán | 2026-03-15 | 85 | 3 | 1 |
| 102 | Toán | 2026-01-15 | 80 | 1 | 2 |
| 102 | Toán | 2026-02-15 | 85 | 2 | 1 |
| 103 | Toán | 2026-01-15 | 90 | 1 | 1 |

Người mới thi một lần (103) có dòng vừa là đầu vừa là cuối. Khi đó `90 > 90` là sai, nên tự bị loại. Không cần viết riêng điều kiện "ít nhất hai ngày".

`exam_date` là kiểu chữ, nhưng vì viết dạng năm-tháng-ngày nên xếp theo chữ cũng đúng thứ tự thời gian.

### Lỗi hay gặp

**1. Dùng `MIN(score)` và `MAX(score)`.** Môn Lý của 101 có điểm thấp nhất 60 và cao nhất 65, nên bị coi là tiến bộ, trong khi thật ra là tụt điểm.

**2. Chỉ `PARTITION BY student_id`.** Lần đầu của môn này bị so với lần cuối của môn khác.
