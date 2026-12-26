# 570. Managers with at Least 5 Direct Reports

> **Mức độ:** Medium · **Kiến thức:** Self join, `GROUP BY`, `HAVING` · **Ôn lại:** [self join](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/managers-with-at-least-5-direct-reports/)

## 1. Đề bài

### Bối cảnh

Công ty muốn biết ai đang quản lý quá nhiều người. Bảng `Employee` ghi mỗi nhân viên và mã người quản lý trực tiếp.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã nhân viên, **khóa chính** |
| `name` | `VARCHAR` | Tên |
| `department` | `VARCHAR` | Phòng ban |
| `managerId` | `INT` | Mã quản lý, `NULL` nếu không có |

### Yêu cầu

Tìm tên những người có **từ 5 nhân viên trực tiếp** trở lên.

### Ví dụ

**Bảng `Employee`:**

| id | name | department | managerId |
| ---: | :--- | :--- | ---: |
| 101 | An | A | `NULL` |
| 102 | Bình | A | 101 |
| 103 | Chi | A | 101 |
| 104 | Dũng | A | 101 |
| 105 | Em | A | 101 |
| 106 | Phúc | B | 101 |
| 107 | An | B | 102 |
| 108 | Hà | B | 102 |

**Kết quả cần in ra:**

| name |
| :--- |
| An |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Employee;
CREATE TABLE Employee (id INT PRIMARY KEY, name VARCHAR(30), department VARCHAR(10), managerId INT);

INSERT INTO Employee VALUES
(101, 'An', 'A', NULL), (102, 'Bình', 'A', 101), (103, 'Chi', 'A', 101), (104, 'Dũng', 'A', 101),
(105, 'Em', 'A', 101), (106, 'Phúc', 'B', 101), (107, 'An', 'B', 102), (108, 'Hà', 'B', 102);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `102, Bình, A, 101` nghĩa là "Bình có mã 102, thuộc phòng A, quản lý là người mã 101 (An)".

Tách làm hai việc:

1. Đếm xem mỗi mã quản lý xuất hiện mấy lần trong cột `managerId`.
2. Lấy **tên** của những mã có từ 5 lần.

Để ý: có **hai người cùng tên An** (101 và 107). Nên phải gom nhóm theo **mã**, không theo tên.

## 3. Đáp án

```sql
SELECT m.name
FROM Employee AS m
JOIN Employee AS e ON e.managerId = m.id
GROUP BY m.id, m.name
HAVING COUNT(*) >= 5;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `Employee AS m` | Bản thứ nhất, vai **quản lý** |
| `Employee AS e` | Bản thứ hai, vai **nhân viên** |
| `ON e.managerId = m.id` | Nhân viên `e` do `m` quản lý |
| `GROUP BY m.id, m.name` | Mỗi quản lý một nhóm, phân biệt bằng mã |
| `HAVING COUNT(*) >= 5` | Chỉ giữ nhóm có từ 5 dòng, tức là từ 5 nhân viên |

Đọc thành lời: "Ghép mỗi quản lý với các nhân viên của họ, đếm, giữ ai có từ 5 người."

### Câu lệnh chạy từng bước

**Bước 1. `FROM` và `JOIN`:** 7 cặp quản lý và nhân viên.

**Bước 2. `GROUP BY`:** 2 nhóm, ứng với hai người có nhân viên.

**Bước 3. `HAVING`:** Bình chỉ có 2 nhân viên nên bị loại.

**Bước 4. `SELECT`:** in tên quản lý còn lại.

Sau khi ghép và gom nhóm theo quản lý:

| mã quản lý | tên | số nhân viên | giữ lại? |
| ---: | :--- | ---: | :--- |
| 101 | An | 5 | Có |
| 102 | Bình | 2 | Không |

`HAVING` lọc **nhóm**, chạy sau khi đã đếm. `WHERE` chạy trước khi gom nên chưa biết số đếm.

### Lỗi hay gặp

**1. Viết `WHERE COUNT(*) >= 5`.** Lỗi `Invalid use of group function`. Điều kiện trên số đếm phải nằm trong `HAVING`.

**2. `GROUP BY m.name`.** Hai người trùng tên bị cộng chung số nhân viên. Mỗi người 3 nhân viên thành ra một người 6 nhân viên.

**3. Viết `> 5`.** "Ít nhất 5" là `>= 5`.
