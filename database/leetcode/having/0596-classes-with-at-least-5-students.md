# 596. Classes With at Least 5 Students

> **Mức độ:** Easy · **Kiến thức:** `GROUP BY`, `HAVING` · **Ôn lại:** [HAVING](../../sql/04-sorting-and-grouping.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/classes-with-at-least-5-students/)

## 1. Đề bài

### Bối cảnh

Bảng `Courses` ghi học sinh nào học lớp nào. Lớp ít người quá thì sắp bị đóng.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `student` | `VARCHAR` | Tên học sinh |
| `class` | `VARCHAR` | Tên lớp. Hai cột cùng nhau là **khóa chính** |

### Yêu cầu

Tìm những lớp có **ít nhất 5 học sinh**.

### Ví dụ

**Bảng `Courses`:**

| student | class |
| :--- | :--- |
| An | Toán |
| Bình | Văn |
| Chi | Toán |
| Dũng | Sinh |
| Em | Toán |
| Giang | Toán |
| Hà | Toán |
| Khoa | Văn |

**Kết quả cần in ra:**

| class |
| :--- |
| Toán |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Courses;
CREATE TABLE Courses (student VARCHAR(20), class VARCHAR(20), PRIMARY KEY (student, class));

INSERT INTO Courses VALUES ('An', 'Toán'), ('Bình', 'Văn'), ('Chi', 'Toán'), ('Dũng', 'Sinh'), ('Em', 'Toán'), ('Giang', 'Toán'), ('Hà', 'Toán'), ('Khoa', 'Văn');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `An, Toán` nghĩa là "An học lớp Toán".

"Lớp" là thứ cần gom nhóm. "Ít nhất 5" là `>= 5`.

## 3. Đáp án

```sql
SELECT class
FROM Courses
GROUP BY class
HAVING COUNT(*) >= 5;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `GROUP BY class` | Mỗi lớp một nhóm |
| `COUNT(*)` | Số dòng của nhóm, tức là số học sinh |
| `HAVING COUNT(*) >= 5` | Chỉ giữ lớp có từ 5 học sinh |

Đọc thành lời: "Gom học sinh theo lớp, giữ lớp nào có từ 5 người."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Courses`:** 8 dòng.

**Bước 2. `GROUP BY class`:** 3 nhóm.

**Bước 3. `HAVING`:** chỉ lớp Toán đủ 5 người.

**Bước 4. `SELECT class`:** in tên lớp.

| lớp | số học sinh | giữ lại? |
| :--- | ---: | :--- |
| Toán | 5 | Có |
| Văn | 2 | Không |
| Sinh | 1 | Không |

Khóa chính `(student, class)` bảo đảm một người không bị ghi hai lần trong một lớp, nên đếm dòng cũng là đếm người. Nếu **không có** khóa đó thì phải viết `COUNT(DISTINCT student)`.

### Lỗi hay gặp

**1. `> 5`.** Lớp có đúng 5 người bị bỏ sót.

**2. In cả số học sinh.** Đề chỉ cần một cột `class`. Thừa cột thì LeetCode chấm sai.
