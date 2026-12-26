# 2356. Number of Unique Subjects Taught by Each Teacher

> **Mức độ:** Easy · **Kiến thức:** `COUNT(DISTINCT)` · **Ôn lại:** [GROUP BY](../../sql/04-sorting-and-grouping.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/number-of-unique-subjects-taught-by-each-teacher/)

## 1. Đề bài

### Bối cảnh

Bảng `Teacher` ghi mỗi giáo viên dạy môn nào, ở khoa nào. Một môn có thể được dạy ở **nhiều khoa**.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `teacher_id` | `INT` | Mã giáo viên |
| `subject_id` | `INT` | Mã môn |
| `dept_id` | `INT` | Mã khoa. Cặp (môn, khoa) là **khóa chính** |

### Yêu cầu

Đếm số **môn khác nhau** mà mỗi giáo viên dạy. Cột kết quả tên `cnt`.

### Ví dụ

**Bảng `Teacher`:**

| teacher_id | subject_id | dept_id |
| ---: | ---: | ---: |
| 2 | 1 | 1 |
| 1 | 2 | 3 |
| 1 | 2 | 4 |
| 1 | 3 | 3 |
| 2 | 4 | 1 |

**Kết quả cần in ra:**

| teacher_id | cnt |
| ---: | ---: |
| 1 | 2 |
| 2 | 2 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Teacher;
CREATE TABLE Teacher (teacher_id INT, subject_id INT, dept_id INT, PRIMARY KEY (subject_id, dept_id));

INSERT INTO Teacher VALUES (1, 2, 3), (1, 2, 4), (1, 3, 3), (2, 1, 1), (2, 4, 1);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `1, 2, 4` nghĩa là "giáo viên 1 dạy môn 2 ở khoa 4".

Giáo viên 1 dạy môn 2 ở hai khoa. Có hai dòng, nhưng vẫn là **một** môn. Chữ "khác nhau" trong đề dịch thẳng thành `DISTINCT`.

## 3. Đáp án

```sql
SELECT teacher_id, COUNT(DISTINCT subject_id) AS cnt
FROM Teacher
GROUP BY teacher_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `GROUP BY teacher_id` | Mỗi giáo viên một nhóm |
| `COUNT(DISTINCT subject_id)` | Bỏ mã môn trùng trong nhóm rồi mới đếm |
| `AS cnt` | Tên cột đề yêu cầu |

Đọc thành lời: "Với mỗi giáo viên, đếm số môn khác nhau họ dạy."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Teacher`:** 5 dòng.

**Bước 2. `GROUP BY teacher_id`:** 2 nhóm.

**Bước 3. `COUNT(DISTINCT subject_id)`:** giáo viên 1 có các môn 2, 2, 3 nên đếm ra 2.

| giáo viên | các môn | COUNT | COUNT DISTINCT |
| ---: | :--- | ---: | ---: |
| 1 | 2,2,3 | 3 | 2 |
| 2 | 1,4 | 2 | 2 |

### Lỗi hay gặp

**1. Quên `DISTINCT`.** Giáo viên 1 ra 3 thay vì 2.

**2. Viết `DISTINCT COUNT(subject_id)`.** `DISTINCT` đặt ngoài thì áp lên **dòng kết quả**, không áp lên giá trị được đếm. Phải nằm **trong** dấu ngoặc.
