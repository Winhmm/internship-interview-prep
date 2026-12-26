# 1075. Project Employees I

> **Mức độ:** Easy · **Kiến thức:** `JOIN`, `AVG`, `ROUND` · **Ôn lại:** [hàm tổng hợp](../../sql/03-functions-and-set-operations.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/project-employees-i/)

## 1. Đề bài

### Bối cảnh

Bảng `Project` ghi ai làm dự án nào. Bảng `Employee` ghi số năm kinh nghiệm của từng người.

### Bảng dữ liệu

**`Project`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `project_id` | `INT` | Mã dự án |
| `employee_id` | `INT` | Mã nhân viên. Hai cột cùng nhau là **khóa chính** |

**`Employee`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `employee_id` | `INT` | Mã nhân viên, **khóa chính** |
| `name` | `VARCHAR` | Tên |
| `experience_years` | `INT` | Số năm kinh nghiệm |

### Yêu cầu

Tính **số năm kinh nghiệm trung bình** của từng dự án, làm tròn 2 chữ số.

### Ví dụ

**Bảng `Project`:**

| project_id | employee_id |
| ---: | ---: |
| 1 | 1 |
| 1 | 2 |
| 1 | 3 |
| 2 | 1 |
| 2 | 4 |

**Bảng `Employee`:**

| employee_id | name | experience_years |
| ---: | :--- | ---: |
| 1 | An | 3 |
| 2 | Bình | 2 |
| 3 | Chi | 1 |
| 4 | Dũng | 2 |

**Kết quả cần in ra:**

| project_id | average_years |
| ---: | ---: |
| 1 | 2.00 |
| 2 | 2.50 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Project, Employee;
CREATE TABLE Project (project_id INT, employee_id INT, PRIMARY KEY (project_id, employee_id));
CREATE TABLE Employee (employee_id INT PRIMARY KEY, name VARCHAR(30), experience_years INT NOT NULL);

INSERT INTO Project VALUES (1, 1), (1, 2), (1, 3), (2, 1), (2, 4);
INSERT INTO Employee VALUES (1, 'An', 3), (2, 'Bình', 2), (3, 'Chi', 1), (4, 'Dũng', 2);
```

</details>

## 2. Hiểu đề

Số năm nằm ở `Employee`, còn "dự án nào" nằm ở `Project`. Phải **nối trước**, rồi mới **gom theo dự án** và lấy trung bình.

## 3. Đáp án

```sql
SELECT p.project_id, ROUND(AVG(e.experience_years), 2) AS average_years
FROM Project AS p
JOIN Employee AS e ON e.employee_id = p.employee_id
GROUP BY p.project_id;
```

## 4. Giải thích đáp án

| dự án | người | số năm |
| ---: | :--- | ---: |
| 1 | An | 3 |
| 1 | Bình | 2 |
| 1 | Chi | 1 |
| 2 | An | 3 |
| 2 | Dũng | 2 |

- Dự án 1: (3 + 2 + 1) / 3 = 2.
- Dự án 2: (3 + 2) / 2 = 2,5.

An làm cả hai dự án nên được tính ở cả hai nhóm.

### Lỗi hay gặp

**1. Quên `ROUND`.** Với những số chia không hết, kết quả lệch so với đề ở chữ số thứ ba.

**2. `GROUP BY e.name`.** Ra trung bình của từng **người**, không phải từng dự án. Gom theo thứ đứng sau chữ "từng", "mỗi" trong đề.
