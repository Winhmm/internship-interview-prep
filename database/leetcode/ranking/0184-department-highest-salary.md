# 184. Department Highest Salary

> **Mức độ:** Medium · **Kiến thức:** `RANK`, `PARTITION BY` · **Ôn lại:** [window function](../../sql/10-window-functions.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/department-highest-salary/)

## 1. Đề bài

### Bối cảnh

Mỗi phòng ban muốn vinh danh người có lương cao nhất.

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

Với mỗi phòng, in tên phòng, tên và lương của người có lương **cao nhất**. Nhiều người cùng cao nhất thì **in hết**.

### Ví dụ

**Bảng `Employee`:**

| id | name | salary | departmentId |
| ---: | :--- | ---: | ---: |
| 1 | An | 70 | 1 |
| 2 | Bình | 90 | 1 |
| 3 | Chi | 80 | 2 |
| 4 | Dũng | 60 | 2 |
| 5 | Em | 90 | 1 |

**Bảng `Department`:**

| id | name |
| ---: | :--- |
| 1 | Kỹ thuật |
| 2 | Kinh doanh |

**Kết quả cần in ra:**

| Department | Employee | Salary |
| :--- | :--- | ---: |
| Kỹ thuật | Bình | 90 |
| Kỹ thuật | Em | 90 |
| Kinh doanh | Chi | 80 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Employee, Department;
CREATE TABLE Employee (id INT PRIMARY KEY, name VARCHAR(30), salary INT, departmentId INT);
CREATE TABLE Department (id INT PRIMARY KEY, name VARCHAR(30));

INSERT INTO Employee VALUES (1, 'An', 70, 1), (2, 'Bình', 90, 1), (3, 'Chi', 80, 2), (4, 'Dũng', 60, 2), (5, 'Em', 90, 1);
INSERT INTO Department VALUES (1, 'Kỹ thuật'), (2, 'Kinh doanh');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2, Bình, 90, 1` trong `Employee` nghĩa là "Bình có mã 2, lương 90, làm ở phòng số 1 (Kỹ thuật)".

"Cao nhất **trong từng phòng**" chính là `PARTITION BY departmentId`: chia thành từng phòng, xếp hạng riêng trong mỗi phòng.

Bình và Em cùng 90, phải in cả hai. `ROW_NUMBER` sẽ bỏ mất một người, nên dùng `RANK`.

## 3. Đáp án

```sql
SELECT d.name AS Department, t.name AS Employee, t.salary AS Salary
FROM (
    SELECT name, salary, departmentId,
           RANK() OVER (PARTITION BY departmentId ORDER BY salary DESC) AS rk
    FROM Employee
) AS t
JOIN Department AS d ON d.id = t.departmentId
WHERE t.rk = 1;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `PARTITION BY departmentId` | Chia nhân viên theo phòng, xếp hạng riêng từng phòng |
| `ORDER BY salary DESC` | Lương cao nhất hạng 1 |
| `RANK()` | Bằng lương thì cùng hạng |
| `JOIN Department AS d` | Lấy tên phòng |
| `WHERE t.rk = 1` | Giữ mọi người hạng 1 của phòng mình |

Đọc thành lời: "Xếp hạng lương trong từng phòng, lấy những người hạng 1, kèm tên phòng."

### Câu lệnh chạy từng bước

**Bước 1. Bảng con `t`:** 5 nhân viên, mỗi người có thêm hạng trong phòng.

**Bước 2. `JOIN Department`:** thêm tên phòng.

**Bước 3. `WHERE t.rk = 1`:** còn 3 người, vì phòng Kỹ thuật có hai người cùng hạng 1.

**Bước 4. `SELECT`:** in ba cột.

| phòng | tên | lương | hạng trong phòng |
| ---: | :--- | ---: | ---: |
| 1 | Bình | 90 | 1 |
| 1 | Em | 90 | 1 |
| 1 | An | 70 | 3 |
| 2 | Chi | 80 | 1 |
| 2 | Dũng | 60 | 2 |

**Không dùng window function:**

```sql
SELECT d.name AS Department, e.name AS Employee, e.salary AS Salary
FROM Employee AS e
JOIN Department AS d ON d.id = e.departmentId
WHERE (e.departmentId, e.salary) IN (SELECT departmentId, MAX(salary) FROM Employee GROUP BY departmentId);
```

### Lỗi hay gặp

**1. `SELECT d.name, e.name, MAX(e.salary) ... GROUP BY d.name`.** Lỗi `ONLY_FULL_GROUP_BY`. Tắt chế độ đó thì tên người là **đại một người**, không phải người lương cao nhất.

**2. `WHERE salary IN (SELECT MAX(salary) ... GROUP BY departmentId)`.** Người phòng A có lương bằng mức cao nhất của phòng B cũng lọt vào.
