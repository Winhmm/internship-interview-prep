# 185. Department Top Three Salaries

> **Mức độ:** Hard · **Kiến thức:** `DENSE_RANK`, `PARTITION BY` · **Ôn lại:** [window function](../../sql/10-window-functions.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/department-top-three-salaries/)

## 1. Đề bài

### Bối cảnh

Vẫn hai bảng của [bài 184](./0184-department-highest-salary.md). Lần này cần **ba mức lương cao nhất** mỗi phòng.

### Bảng dữ liệu

**`Employee`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã nhân viên, **khóa chính** |
| `name` | `VARCHAR` | Tên |
| `salary` | `INT` | Lương |
| `departmentId` | `INT` | Mã phòng |

**`Department`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã phòng, **khóa chính** |
| `name` | `VARCHAR` | Tên phòng |

### Yêu cầu

In những người có lương nằm trong **ba mức khác nhau cao nhất** của phòng mình.

### Ví dụ

**Bảng `Employee`:**

| id | name | salary | departmentId |
| ---: | :--- | ---: | ---: |
| 1 | An | 85 | 1 |
| 2 | Bình | 80 | 2 |
| 3 | Chi | 60 | 2 |
| 4 | Dũng | 90 | 1 |
| 5 | Em | 69 | 1 |
| 6 | Hà | 85 | 1 |
| 7 | Khoa | 70 | 1 |

**Bảng `Department`:**

| id | name |
| ---: | :--- |
| 1 | Kỹ thuật |
| 2 | Kinh doanh |

**Kết quả cần in ra:**

| Department | Employee | Salary |
| :--- | :--- | ---: |
| Kỹ thuật | Dũng | 90 |
| Kỹ thuật | An | 85 |
| Kỹ thuật | Hà | 85 |
| Kỹ thuật | Khoa | 70 |
| Kinh doanh | Bình | 80 |
| Kinh doanh | Chi | 60 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Employee, Department;
CREATE TABLE Employee (id INT PRIMARY KEY, name VARCHAR(30), salary INT, departmentId INT);
CREATE TABLE Department (id INT PRIMARY KEY, name VARCHAR(30));

INSERT INTO Employee VALUES (1, 'An', 85, 1), (2, 'Bình', 80, 2), (3, 'Chi', 60, 2), (4, 'Dũng', 90, 1), (5, 'Em', 69, 1), (6, 'Hà', 85, 1), (7, 'Khoa', 70, 1);
INSERT INTO Department VALUES (1, 'Kỹ thuật'), (2, 'Kinh doanh');
```

</details>

## 2. Hiểu đề

Đề nói ba **mức**, không phải ba **người**. Phòng Kỹ thuật có các mức 90, 85, 70, 69. Ba mức đầu gồm **bốn** người, vì An và Hà cùng 85.

Đếm mức thì dùng `DENSE_RANK`.

## 3. Đáp án

```sql
SELECT d.name AS Department, t.name AS Employee, t.salary AS Salary
FROM (
    SELECT name, salary, departmentId,
           DENSE_RANK() OVER (PARTITION BY departmentId ORDER BY salary DESC) AS rk
    FROM Employee
) AS t
JOIN Department AS d ON d.id = t.departmentId
WHERE t.rk <= 3;
```

## 4. Giải thích đáp án

| phòng | tên | lương | DENSE_RANK | RANK |
| ---: | :--- | ---: | ---: | ---: |
| 1 | Dũng | 90 | 1 | 1 |
| 1 | An | 85 | 2 | 2 |
| 1 | Hà | 85 | 2 | 2 |
| 1 | Khoa | 70 | 3 | 4 |
| 1 | Em | 69 | 4 | 5 |
| 2 | Bình | 80 | 1 | 1 |
| 2 | Chi | 60 | 2 | 2 |

Nhìn Khoa: `DENSE_RANK` là 3 (được giữ), `RANK` là 4 (bị loại). Đó là toàn bộ sự khác nhau giữa đúng và sai ở bài này.

Mức "Hard" là do đề ra đời trước khi MySQL có window function. Giờ nó chỉ khác bài 184 hai chỗ. Đây là mẫu **"N cao nhất trong mỗi nhóm"**, câu hay gặp nhất khi phỏng vấn SQL.

### Lỗi hay gặp

**1. Dùng `RANK` hoặc `ROW_NUMBER`.** Mất Khoa.

**2. `ORDER BY salary DESC LIMIT 3`.** Lấy 3 dòng của **cả bảng**, không phải mỗi phòng.
