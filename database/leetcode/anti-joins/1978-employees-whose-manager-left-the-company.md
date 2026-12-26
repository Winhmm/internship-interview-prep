# 1978. Employees Whose Manager Left the Company

> **Mức độ:** Easy · **Kiến thức:** `NOT IN`, hoặc `LEFT JOIN` · **Ôn lại:** [LEFT JOIN](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/employees-whose-manager-left-the-company/)

## 1. Đề bài

### Bối cảnh

Khi một quản lý nghỉ việc, dòng của họ bị **xóa** khỏi bảng `Employees`. Nhưng cột `manager_id` của nhân viên cũ **vẫn giữ mã đó**.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `employee_id` | `INT` | Mã nhân viên, **khóa chính** |
| `name` | `VARCHAR` | Tên |
| `manager_id` | `INT` | Mã quản lý, `NULL` nếu không có |
| `salary` | `INT` | Lương |

### Yêu cầu

Tìm mã những nhân viên có lương **dưới 30.000** và **quản lý đã nghỉ việc**. Xếp theo mã.

### Ví dụ

**Bảng `Employees`:**

| employee_id | name | manager_id | salary |
| ---: | :--- | ---: | ---: |
| 1 | Khoa | 11 | 21241 |
| 3 | Mai | 9 | 60301 |
| 9 | Minh | `NULL` | 50937 |
| 11 | Lan | 6 | 28485 |
| 12 | An | `NULL` | 31000 |
| 13 | Em | `NULL` | 67084 |

**Kết quả cần in ra:**

| employee_id |
| ---: |
| 11 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Employees;
CREATE TABLE Employees (employee_id INT PRIMARY KEY, name VARCHAR(30), manager_id INT, salary INT);

INSERT INTO Employees VALUES (3, 'Mai', 9, 60301), (12, 'An', NULL, 31000), (13, 'Em', NULL, 67084), (1, 'Khoa', 11, 21241), (9, 'Minh', NULL, 50937), (11, 'Lan', 6, 28485);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `11, Lan, 6, 28485` nghĩa là "Lan có mã 11, quản lý là người mã 6, lương 28.485". Tìm mã 6 trong cột `employee_id` thì không thấy: người đó đã nghỉ.

"Quản lý đã nghỉ" nghĩa là: `manager_id` **có giá trị**, nhưng giá trị đó **không còn** trong cột `employee_id`.

| Người | `manager_id` | Mã đó còn trong bảng? | Lương |
| :--- | :---: | :---: | ---: |
| Khoa | 11 | Có (Lan) | 21.241 |
| Lan | 6 | **Không** | 28.485 |
| An | `NULL` | Vốn không có quản lý | 31.000 |

## 3. Đáp án

```sql
SELECT employee_id
FROM Employees
WHERE salary < 30000
  AND manager_id NOT IN (SELECT employee_id FROM Employees)
ORDER BY employee_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `WHERE salary < 30000` | Lương dưới 30.000 |
| `(SELECT employee_id FROM Employees)` | Danh sách mã của những người **còn** trong công ty |
| `manager_id NOT IN (...)` | Mã quản lý không nằm trong danh sách đó |
| `ORDER BY employee_id` | Xếp theo mã |

Đọc thành lời: "Lấy những người lương dưới 30.000 mà mã quản lý không còn trong danh sách nhân viên."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Employees`:** 6 người.

**Bước 2. `salary < 30000`:** còn Khoa và Lan.

**Bước 3. `manager_id NOT IN (...)`:** quản lý của Khoa vẫn còn, nên chỉ còn Lan.

**Bước 4. `ORDER BY`:** xếp theo mã.

Người có `manager_id` là `NULL`: `NULL NOT IN (...)` ra `NULL`, không phải đúng, nên tự bị loại. Đúng ý đề mà không phải viết thêm.

`NOT IN` ở đây **an toàn** vì danh sách bên trong là `employee_id`, khóa chính, không bao giờ `NULL`.

Tình trạng này xảy ra vì bảng **không có khóa ngoại**. Có `FOREIGN KEY (manager_id) REFERENCES Employees (employee_id)` thì MySQL sẽ không cho xóa quản lý khi còn nhân viên.

### Lỗi hay gặp

**1. Quên điều kiện lương**, hoặc viết `<= 30000`.

**2. Lấy người không có quản lý:** `manager_id IS NULL`. Đó là sếp lớn, không phải người có quản lý đã nghỉ.
