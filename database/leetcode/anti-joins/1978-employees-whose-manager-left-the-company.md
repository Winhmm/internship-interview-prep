# 1978. Employees Whose Manager Left the Company

> **Mức độ:** Easy · **Kiến thức:** `NOT IN`, `NOT EXISTS`, hoặc `LEFT JOIN` · **Ôn lại:** [LEFT JOIN](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/employees-whose-manager-left-the-company/)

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

### Cách 2: dùng `NOT EXISTS`

```sql
SELECT e.employee_id
FROM Employees AS e
WHERE e.salary < 30000
  AND e.manager_id IS NOT NULL
  AND NOT EXISTS (
      SELECT 1
      FROM Employees AS m
      WHERE m.employee_id = e.manager_id
  )
ORDER BY e.employee_id;
```

Cùng một bảng được dùng hai lần với hai vai: `e` là **nhân viên** đang xét, `m` là **quản lý** cần tìm.

| Đoạn | Làm gì |
| :--- | :--- |
| `e.manager_id IS NOT NULL` | Chỉ xét người **có** quản lý |
| `WHERE m.employee_id = e.manager_id` | Tìm dòng của người quản lý trong bảng |
| `NOT EXISTS (...)` | Giữ nhân viên lại khi **không tìm thấy** dòng nào |
| `SELECT 1` | Chỉ cần biết có dòng hay không, nên chọn gì cũng được |

Đọc thành lời: "Lấy những người lương dưới 30.000, có quản lý, mà trong bảng không tồn tại dòng nào của người quản lý đó."

Với mỗi nhân viên còn lại sau điều kiện lương, truy vấn con trả lời một câu hỏi:

| Nhân viên | Truy vấn con tìm | Tìm thấy? | `NOT EXISTS` | Giữ lại? |
| :--- | :--- | :---: | :---: | :---: |
| Khoa | `m.employee_id = 11` | Có (Lan) | Sai | Không |
| Lan | `m.employee_id = 6` | Không | Đúng | Có |

**Vì sao cách này cần thêm `IS NOT NULL`?** Hai cách xử lý `NULL` khác nhau. Giả sử có thêm Vy, lương 20.000, `manager_id` là `NULL`:

| Cách | Điều gì xảy ra với Vy | Kết quả |
| :--- | :--- | :--- |
| `NOT IN` | `NULL NOT IN (...)` ra `NULL`, không phải đúng | Tự bị loại |
| `NOT EXISTS`, quên `IS NOT NULL` | Không dòng nào khớp với `NULL`, nên `NOT EXISTS` đúng | Bị lấy nhầm |

Ví dụ của đề không có ai như Vy, nên quên `IS NOT NULL` thì chạy thử **vẫn ra đúng**. Đừng để điều đó đánh lừa.

### Lỗi hay gặp

**1. Quên điều kiện lương**, hoặc viết `<= 30000`.

**2. Lấy người không có quản lý:** `manager_id IS NULL`. Đó là sếp lớn, không phải người có quản lý đã nghỉ.

**3. Viết `NOT EXISTS` mà không đặt tên cho bảng bên ngoài.** Trong truy vấn con, `WHERE m.employee_id = manager_id` sẽ hiểu `manager_id` là cột của **chính `m`**, không phải của nhân viên đang xét. Câu lệnh không báo lỗi nhưng ra sai: với dữ liệu ví dụ, nó in cả 1 và 11. Luôn viết rõ `e.manager_id`.
