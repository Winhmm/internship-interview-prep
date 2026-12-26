# 1280. Students and Examinations

> **Mức độ:** Easy · **Kiến thức:** `CROSS JOIN`, `LEFT JOIN`, `COUNT` · **Ôn lại:** [JOIN](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/students-and-examinations/)

## 1. Đề bài

### Bối cảnh

Trường có danh sách học sinh, danh sách môn, và danh sách các lượt đi thi. Một học sinh có thể thi một môn **nhiều lần**, hoặc **không thi** lần nào.

### Bảng dữ liệu

**`Students`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `student_id` | `INT` | Mã học sinh, **khóa chính** |
| `student_name` | `VARCHAR` | Tên |

**`Subjects`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `subject_name` | `VARCHAR` | Tên môn, **khóa chính** |

**`Examinations`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `student_id` | `INT` | Ai đi thi |
| `subject_name` | `VARCHAR` | Thi môn gì. Bảng này **có thể có dòng trùng** |

### Yêu cầu

Với **mỗi** học sinh và **mỗi** môn, đếm số lần đi thi, kể cả **0 lần**. Xếp theo mã học sinh, rồi tên môn.

### Ví dụ

**Bảng `Students`:**

| student_id | student_name |
| ---: | :--- |
| 1 | An |
| 2 | Bình |

**Bảng `Subjects`:**

| subject_name |
| :--- |
| Lý |
| Toán |
| Văn |

**Bảng `Examinations`:**

| student_id | subject_name |
| ---: | :--- |
| 1 | Toán |
| 1 | Toán |
| 1 | Văn |
| 2 | Lý |

**Kết quả cần in ra:**

| student_id | student_name | subject_name | attended_exams |
| ---: | :--- | :--- | ---: |
| 1 | An | Lý | 0 |
| 1 | An | Toán | 2 |
| 1 | An | Văn | 1 |
| 2 | Bình | Lý | 1 |
| 2 | Bình | Toán | 0 |
| 2 | Bình | Văn | 0 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Students, Subjects, Examinations;
CREATE TABLE Students (student_id INT PRIMARY KEY, student_name VARCHAR(30));
CREATE TABLE Subjects (subject_name VARCHAR(20) PRIMARY KEY);
CREATE TABLE Examinations (student_id INT, subject_name VARCHAR(20));

INSERT INTO Students VALUES (1, 'An'), (2, 'Bình');
INSERT INTO Subjects VALUES ('Lý'), ('Toán'), ('Văn');
INSERT INTO Examinations VALUES (1, 'Toán'), (1, 'Toán'), (1, 'Văn'), (2, 'Lý');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `1, Toán` trong `Examinations` nghĩa là "học sinh 1 (An) có đi thi môn Toán một lần". Dòng này xuất hiện hai lần, tức là An thi Toán hai lần.

Kết quả phải có **2 học sinh × 3 môn = 6 dòng**. Nhưng bảng `Examinations` chỉ nhắc tới 3 cặp. Ba cặp còn lại (An với Lý, Bình với Toán, Bình với Văn) lấy ở đâu ra?

Phải **tự tạo** đủ 6 cặp trước, rồi mới ghép lượt thi vào. Tạo mọi cặp có thể chính là việc của `CROSS JOIN`.

## 3. Đáp án

```sql
SELECT st.student_id, st.student_name, su.subject_name, COUNT(e.student_id) AS attended_exams
FROM Students AS st
CROSS JOIN Subjects AS su
LEFT JOIN Examinations AS e
       ON e.student_id = st.student_id AND e.subject_name = su.subject_name
GROUP BY st.student_id, st.student_name, su.subject_name
ORDER BY st.student_id, su.subject_name;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `Students AS st CROSS JOIN Subjects AS su` | Tạo mọi cặp học sinh và môn, không cần điều kiện `ON` |
| `LEFT JOIN Examinations AS e` | Ghép lượt thi vào từng cặp, cặp nào không thi thì `NULL` |
| `ON e.student_id = ... AND e.subject_name = ...` | Phải khớp **cả hai**: đúng học sinh và đúng môn |
| `COUNT(e.student_id)` | Đếm lượt thi, bỏ qua `NULL` |
| `GROUP BY ...` | Mỗi cặp học sinh và môn một dòng |

Đọc thành lời: "Tạo đủ mọi cặp học sinh và môn, rồi đếm số lượt thi của từng cặp."

### Câu lệnh chạy từng bước

**Bước 1. `CROSS JOIN`:** mỗi học sinh đi với mỗi môn, ra 6 dòng.

**Bước 2. `LEFT JOIN`:** ghép lượt thi vào. An thi Toán hai lần nên thành 7 dòng.

**Bước 3. `GROUP BY`:** gom lại còn 6 nhóm.

**Bước 4. `COUNT(e.student_id)`:** đếm từng nhóm.

**Bước 5. `ORDER BY`:** xếp theo mã học sinh rồi tên môn.

Bảng tạm sau bước 2:

| học sinh | môn | lượt thi |
| :--- | :--- | :--- |
| An | Lý | `NULL` |
| An | Toán | Toán |
| An | Toán | Toán |
| An | Văn | Văn |
| Bình | Lý | Lý |
| Bình | Toán | `NULL` |
| Bình | Văn | `NULL` |

Vì sao đếm ra được 0? `COUNT(cột)` **bỏ qua `NULL`**, nên cặp không có lượt thi nào ra đúng số 0.

### Lỗi hay gặp

**1. Viết `COUNT(*)`.** Nó đếm **dòng**, mà dòng toàn `NULL` vẫn là một dòng. Các số 0 biến thành 1.

**2. Nối chỉ bằng `student_id`.** Mỗi môn sẽ được tính mọi lượt thi của học sinh đó. Phải khớp **cả hai**: đúng người và đúng môn.

**3. Bỏ `CROSS JOIN`.** Mất hết các cặp 0 lần, đúng thứ đề nhấn mạnh.
