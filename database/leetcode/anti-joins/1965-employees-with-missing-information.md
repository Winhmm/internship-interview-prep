# 1965. Employees With Missing Information

> **Mức độ:** Easy · **Kiến thức:** Tìm phần thiếu ở **cả hai phía**, `UNION` · **Ôn lại:** [LEFT JOIN](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/employees-with-missing-information/)

## 1. Đề bài

### Bối cảnh

Thông tin nhân viên nằm ở hai bảng: tên và lương. Do nhập liệu thiếu sót, có người có tên mà chưa có lương, có người có lương mà chưa có tên.

### Bảng dữ liệu

**`Employees`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `employee_id` | `INT` | Mã nhân viên, không trùng nhau |
| `name` | `VARCHAR` | Tên |

**`Salaries`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `employee_id` | `INT` | Mã nhân viên, không trùng nhau |
| `salary` | `INT` | Lương |

### Yêu cầu

In mã những nhân viên bị **thiếu thông tin**: thiếu tên hoặc thiếu lương. Xếp theo mã tăng dần.

### Ví dụ

**Bảng `Employees`:**

| employee_id | name |
| ---: | :--- |
| 2 | An |
| 4 | Bình |
| 5 | Chi |

**Bảng `Salaries`:**

| employee_id | salary |
| ---: | ---: |
| 1 | 225 |
| 4 | 635 |
| 5 | 760 |

**Kết quả cần in ra:**

| employee_id |
| ---: |
| 1 |
| 2 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Employees, Salaries;
CREATE TABLE Employees (employee_id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE Salaries (employee_id INT PRIMARY KEY, salary INT);

INSERT INTO Employees VALUES (2, 'An'), (4, 'Bình'), (5, 'Chi');
INSERT INTO Salaries VALUES (5, 760), (1, 225), (4, 635);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `1, 225` trong `Salaries` nghĩa là "nhân viên số 1 có lương 225". Nhưng tìm số 1 trong `Employees` thì không thấy: người này **thiếu tên**.

| Mã | Có trong `Employees`? | Có trong `Salaries`? | Thiếu gì |
| :---: | :---: | :---: | :--- |
| 1 | Không | Có | Tên |
| 2 | Có | Không | Lương |
| 4 | Có | Có | |
| 5 | Có | Có | |

Thiếu có thể xảy ra ở **cả hai phía**. Một phép `LEFT JOIN` chỉ tìm được một phía. Vì vậy tìm hai lần, mỗi lần một phía, rồi gộp lại.

## 3. Đáp án

```sql
SELECT e.employee_id
FROM Employees AS e
LEFT JOIN Salaries AS s ON s.employee_id = e.employee_id
WHERE s.employee_id IS NULL
UNION
SELECT s.employee_id
FROM Salaries AS s
LEFT JOIN Employees AS e ON e.employee_id = s.employee_id
WHERE e.employee_id IS NULL
ORDER BY employee_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| Nửa trên: `Employees LEFT JOIN Salaries` | Giữ mọi người có tên, ghép lương nếu có |
| `WHERE s.employee_id IS NULL` | Chỉ giữ người không ghép được lương |
| Nửa dưới | Làm y hệt nhưng đổi vai hai bảng: tìm người có lương mà không có tên |
| `UNION` | Gộp hai danh sách |
| `ORDER BY employee_id` | Áp dụng cho **cả kết quả gộp**, không riêng nửa dưới |

Đọc thành lời: "Lấy những người có tên mà không có lương, thêm những người có lương mà không có tên, xếp theo mã."

### Câu lệnh chạy từng bước

**Bước 1. Nửa trên:** người 2 không ghép được với `Salaries`, còn lại.

**Bước 2. Nửa dưới:** người 1 không ghép được với `Employees`, còn lại.

**Bước 3. `UNION`:** gộp thành 1 và 2.

**Bước 4. `ORDER BY`:** xếp tăng dần.

**Cách khác, ngắn hơn:** đổ mã của cả hai bảng vào một chồng. Ai đủ thông tin thì mã xuất hiện **hai lần**, ai thiếu thì chỉ **một lần**.

```sql
SELECT employee_id
FROM (
    SELECT employee_id FROM Employees
    UNION ALL
    SELECT employee_id FROM Salaries
) AS all_ids
GROUP BY employee_id
HAVING COUNT(*) = 1
ORDER BY employee_id;
```

Ở cách này phải là `UNION ALL`. Dùng `UNION` thì mã trùng bị bỏ, ai cũng chỉ còn một lần.

Nhiều database có `FULL OUTER JOIN` giữ đủ cả hai phía trong một câu. **MySQL thì không có**, nên phải dùng `UNION`.

### Lỗi hay gặp

**1. Chỉ làm một phía.** Quên người 1 hoặc người 2.

**2. Đặt `ORDER BY` ở nửa trên, không có ngoặc.** Lỗi cú pháp. Muốn xếp cả kết quả thì để ở cuối cùng.

