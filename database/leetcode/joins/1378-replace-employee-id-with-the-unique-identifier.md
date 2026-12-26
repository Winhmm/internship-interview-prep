# 1378. Replace Employee ID With The Unique Identifier

> **Mức độ:** Easy · **Kiến thức:** `LEFT JOIN` · **Ôn lại:** [JOIN](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/replace-employee-id-with-the-unique-identifier/)

## 1. Đề bài

### Bối cảnh

Công ty cấp mã định danh mới cho nhân viên. Mới cấp được một phần, ai có rồi thì nằm trong bảng `EmployeeUNI`.

### Bảng dữ liệu

**`Employees`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã nhân viên cũ, **khóa chính** |
| `name` | `VARCHAR` | Tên |

**`EmployeeUNI`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã nhân viên cũ |
| `unique_id` | `INT` | Mã định danh mới |

### Yêu cầu

In **mã mới** và **tên** của mọi nhân viên. Ai chưa được cấp thì để `NULL`.

### Ví dụ

**Bảng `Employees`:**

| id | name |
| ---: | :--- |
| 1 | An |
| 7 | Bình |
| 11 | Chi |
| 90 | Dũng |

**Bảng `EmployeeUNI`:**

| id | unique_id |
| ---: | ---: |
| 3 | 1 |
| 11 | 2 |
| 90 | 3 |

**Kết quả cần in ra:**

| unique_id | name |
| ---: | :--- |
| `NULL` | An |
| `NULL` | Bình |
| 2 | Chi |
| 3 | Dũng |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Employees, EmployeeUNI;
CREATE TABLE Employees (id INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE EmployeeUNI (id INT, unique_id INT, PRIMARY KEY (id, unique_id));

INSERT INTO Employees VALUES (1, 'An'), (7, 'Bình'), (11, 'Chi'), (90, 'Dũng');
INSERT INTO EmployeeUNI VALUES (3, 1), (11, 2), (90, 3);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `11, 2` trong `EmployeeUNI` nghĩa là "nhân viên có mã cũ 11 (Chi) được cấp mã mới là 2".

Danh sách gốc là `Employees`, phải giữ đủ 4 người. Mã mới chỉ là thứ **thêm vào nếu có**. Đó là hình dáng của `LEFT JOIN`.

Người mã 3 có mã mới nhưng không có trong `Employees` (có thể đã nghỉ), bỏ qua.

## 3. Đáp án

```sql
SELECT u.unique_id, e.name
FROM Employees AS e
LEFT JOIN EmployeeUNI AS u ON u.id = e.id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `FROM Employees AS e` | Danh sách phải giữ đủ |
| `LEFT JOIN EmployeeUNI AS u` | Ghép mã mới nếu có |
| `ON u.id = e.id` | Khớp theo mã cũ, có ở cả hai bảng |
| `u.unique_id, e.name` | Mã mới và tên |

Đọc thành lời: "Lấy mọi nhân viên, ghép thêm mã mới nếu họ đã được cấp."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Employees`:** 4 nhân viên.

**Bước 2. `LEFT JOIN EmployeeUNI`:** Chi và Dũng tìm thấy mã mới, hai người kia là `NULL`.

**Bước 3. `SELECT`:** in mã mới và tên.

| Nhân viên | Có trong `EmployeeUNI` không? | `unique_id` |
| :--- | :--- | :---: |
| An (1) | Không | `NULL` |
| Bình (7) | Không | `NULL` |
| Chi (11) | Có | 2 |
| Dũng (90) | Có | 3 |

### Lỗi hay gặp

**1. `JOIN` thường.** Mất An và Bình.

**2. In nhầm `u.id`.** Bảng `EmployeeUNI` có hai cột mã: `id` là mã **cũ**, `unique_id` là mã **mới**. Đọc kỹ tên cột trước khi viết.
