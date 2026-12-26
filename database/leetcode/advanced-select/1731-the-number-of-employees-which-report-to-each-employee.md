# 1731. The Number of Employees Which Report to Each Employee

> **Mức độ:** Easy · **Kiến thức:** Self join, `COUNT`, `AVG` · **Ôn lại:** [JOIN](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/the-number-of-employees-which-report-to-each-employee/)

## 1. Đề bài

### Bối cảnh

Bảng `Employees` có cả nhân viên lẫn quản lý. Cột `reports_to` ghi mã người quản lý trực tiếp.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `employee_id` | `INT` | Mã nhân viên, **khóa chính** |
| `name` | `VARCHAR` | Tên |
| `reports_to` | `INT` | Mã quản lý, `NULL` nếu không có |
| `age` | `INT` | Tuổi |

### Yêu cầu

Với mỗi **quản lý** (người có ít nhất một nhân viên), in mã, tên, **số nhân viên** trực tiếp, và **tuổi trung bình** của các nhân viên đó, làm tròn tới số nguyên. Xếp theo mã.

### Ví dụ

**Bảng `Employees`:**

| employee_id | name | reports_to | age |
| ---: | :--- | ---: | ---: |
| 2 | Chi | `NULL` | 37 |
| 4 | Bình | 9 | 36 |
| 6 | An | 9 | 41 |
| 7 | Dũng | 6 | 25 |
| 9 | Hà | `NULL` | 43 |

**Kết quả cần in ra:**

| employee_id | name | reports_count | average_age |
| ---: | :--- | ---: | ---: |
| 6 | An | 1 | 25 |
| 9 | Hà | 2 | 39 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Employees;
CREATE TABLE Employees (employee_id INT PRIMARY KEY, name VARCHAR(30), reports_to INT, age INT);

INSERT INTO Employees VALUES (9, 'Hà', NULL, 43), (6, 'An', 9, 41), (4, 'Bình', 9, 36), (2, 'Chi', NULL, 37), (7, 'Dũng', 6, 25);
```

</details>

## 2. Hiểu đề

Self join với hai vai: `m` là quản lý, `e` là nhân viên. Mã và tên lấy từ `m`, còn đếm và tuổi lấy từ `e`.

Chi không quản lý ai nên không xuất hiện. An vừa là nhân viên của Hà, vừa là quản lý của Dũng.

## 3. Đáp án

```sql
SELECT m.employee_id, m.name, COUNT(*) AS reports_count, ROUND(AVG(e.age)) AS average_age
FROM Employees AS m
JOIN Employees AS e ON e.reports_to = m.employee_id
GROUP BY m.employee_id, m.name
ORDER BY m.employee_id;
```

## 4. Giải thích đáp án

| quản lý | nhân viên | tuổi nhân viên |
| :--- | :--- | ---: |
| An | Dũng | 25 |
| Hà | Bình | 36 |
| Hà | An | 41 |

Hà: (41 + 36) / 2 = 38,5, làm tròn thành 39. `ROUND(x)` không có số thứ hai nghĩa là làm tròn tới hàng đơn vị.

### Lỗi hay gặp

**1. Lấy nhầm vai:** `AVG(m.age)` ra tuổi của chính quản lý.

**2. Đếm cả cấp dưới của cấp dưới.** Đề hỏi nhân viên **trực tiếp**. Muốn đếm cả cây thì cần [CTE đệ quy](../../sql/11-common-table-expressions.md).
