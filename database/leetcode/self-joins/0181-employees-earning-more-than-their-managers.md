# 181. Employees Earning More Than Their Managers

> **Mức độ:** Easy · **Kiến thức:** Self join · **Ôn lại:** [self join](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/employees-earning-more-than-their-managers/)

## 1. Đề bài

### Bối cảnh

Bảng `Employee` có cả nhân viên lẫn quản lý. Cột `managerId` ghi mã của người quản lý, mà người đó cũng nằm **trong chính bảng này**.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã nhân viên, **khóa chính** |
| `name` | `VARCHAR` | Tên |
| `salary` | `INT` | Lương |
| `managerId` | `INT` | Mã người quản lý, `NULL` nếu không có |

### Yêu cầu

Tìm những nhân viên có lương **cao hơn quản lý trực tiếp** của mình. Cột kết quả tên `Employee`.

### Ví dụ

**Bảng `Employee`:**

| id | name | salary | managerId |
| ---: | :--- | ---: | ---: |
| 1 | An | 70 | 3 |
| 2 | Bình | 80 | 4 |
| 3 | Chi | 60 | `NULL` |
| 4 | Dũng | 90 | `NULL` |
| 5 | Em | 90 | 4 |

**Kết quả cần in ra:**

| Employee |
| :--- |
| An |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Employee;
CREATE TABLE Employee (id INT PRIMARY KEY, name VARCHAR(30), salary INT, managerId INT);

INSERT INTO Employee VALUES
(1, 'An', 70, 3), (2, 'Bình', 80, 4), (3, 'Chi', 60, NULL), (4, 'Dũng', 90, NULL), (5, 'Em', 90, 4);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `1, An, 70, 3` nghĩa là "An có mã 1, lương 70, quản lý là người mã 3 (Chi)".

Muốn biết An có lương cao hơn quản lý không, bạn làm gì? Tìm dòng của An, thấy quản lý là số 3, rồi **quay lại chính bảng đó** tìm dòng số 3 để xem lương.

Trong SQL, "nhìn cùng một bảng hai lần" là **self join**: coi như có hai bản sao của bảng, một bản đóng vai nhân viên, một bản đóng vai quản lý.

## 3. Đáp án

```sql
SELECT e.name AS Employee
FROM Employee AS e
JOIN Employee AS m ON m.id = e.managerId
WHERE e.salary > m.salary;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `FROM Employee AS e` | Bản thứ nhất của bảng, đóng vai **nhân viên** |
| `JOIN Employee AS m` | Bản thứ hai của **cùng bảng đó**, đóng vai **quản lý** |
| `ON m.id = e.managerId` | Mã của quản lý bằng mã mà nhân viên ghi ở cột `managerId` |
| `WHERE e.salary > m.salary` | Lương nhân viên cao hơn lương quản lý |
| `e.name AS Employee` | In tên nhân viên, đổi tên cột theo yêu cầu |

Đọc thành lời: "Ghép mỗi nhân viên với quản lý của họ, giữ người có lương cao hơn quản lý."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Employee AS e`:** đọc 5 người trong vai nhân viên.

**Bước 2. `JOIN Employee AS m`:** 3 người có quản lý nên còn 3 cặp.

**Bước 3. `WHERE`:** so lương trong từng cặp.

**Bước 4. `SELECT`:** in tên nhân viên.

Hai bí danh `e` (employee) và `m` (manager) là hai vai. Đặt tên theo **vai** thì đọc không bị rối.

Sau bước `JOIN`, mỗi dòng là một cặp nhân viên và quản lý:

| nhân viên | lương | quản lý | lương quản lý | giữ lại? |
| :--- | ---: | :--- | ---: | :--- |
| An | 70 | Chi | 60 | Có |
| Bình | 80 | Dũng | 90 | Không |
| Em | 90 | Dũng | 90 | Không |

Chi và Dũng không có quản lý, `managerId` là `NULL`, không khớp với ai nên tự biến mất. Đúng ý đề.

### Lỗi hay gặp

**1. Đảo ngược điều kiện nối:** `ON e.id = m.managerId` thì `m` lại là nhân viên của `e`. Kiểm tra bằng cách đọc thành lời: "mã của **quản lý** bằng mã quản lý ghi ở **nhân viên**".

**2. Quên bí danh ở cột.** `SELECT name` báo lỗi `Column 'name' in field list is ambiguous`, vì cả hai vai đều có cột `name`.

**3. Dùng `>=`.** Em lương 90, quản lý Dũng cũng 90. Đề nói **cao hơn**, bằng thì không tính.
