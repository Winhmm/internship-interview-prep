# 177. Nth Highest Salary

> **Mức độ:** Medium · **Kiến thức:** `CREATE FUNCTION`, `DENSE_RANK` hoặc `LIMIT OFFSET` · **Ôn lại:** [window function](../../sql/10-window-functions.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/nth-highest-salary/)

## 1. Đề bài

### Bối cảnh

Mở rộng của [bài 176](../subqueries/0176-second-highest-salary.md): không phải thứ hai, mà là thứ **N** bất kỳ. Đề cho sẵn khung một **hàm**, bạn viết phần ruột.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã nhân viên, **khóa chính** |
| `salary` | `INT` | Lương |

### Yêu cầu

Viết hàm `getNthHighestSalary(N)` trả về mức lương cao thứ `N` (các mức khác nhau). Không có thì trả về `NULL`.

### Ví dụ

**Bảng `Employee`:**

| id | salary |
| ---: | ---: |
| 1 | 100 |
| 2 | 200 |
| 3 | 300 |
| 4 | 300 |

**Kết quả cần in ra:**

| getNthHighestSalary(2) |
| ---: |
| 200 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Employee;
CREATE TABLE Employee (id INT PRIMARY KEY, salary INT);

INSERT INTO Employee VALUES (1, 100), (2, 200), (3, 300), (4, 300);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2, 200` nghĩa là "nhân viên 2 có lương 200".

Hạng của một mức lương: cao nhất hạng 1, kế tiếp hạng 2, **không nhảy số** khi trùng. Đó là `DENSE_RANK`.

| Hàm | 300, 300, 200, 100 được xếp |
| :--- | :--- |
| `ROW_NUMBER` | 1, 2, 3, 4 |
| `RANK` | 1, 1, **3**, 4 |
| `DENSE_RANK` | 1, 1, **2**, 3 |

## 3. Đáp án

```sql
DELIMITER //
CREATE FUNCTION getNthHighestSalary(N INT) RETURNS INT
READS SQL DATA
BEGIN
  RETURN (
      SELECT DISTINCT salary
      FROM (SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rk FROM Employee) AS t
      WHERE rk = N
  );
END//
DELIMITER ;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `CREATE FUNCTION getNthHighestSalary(N INT) RETURNS INT` | Tạo hàm nhận một số `N`, trả về một số nguyên |
| `READS SQL DATA` | Khai báo rằng hàm chỉ đọc dữ liệu, không sửa |
| `DENSE_RANK() OVER (ORDER BY salary DESC)` | Xếp hạng lương từ cao xuống, bằng nhau thì cùng hạng |
| `WHERE rk = N` | Lấy đúng hạng cần tìm |
| `SELECT DISTINCT salary` | Nhiều người cùng hạng thì chỉ trả về một giá trị |

Đọc thành lời: "Xếp hạng các mức lương, trả về mức có hạng bằng N."

### Câu lệnh chạy từng bước

**Bước 1. Gọi hàm với `N = 2`:** MySQL chạy phần thân hàm.

**Bước 2. Bảng con `t`:** gắn hạng cho 4 người, hai người lương 300 cùng hạng 1.

**Bước 3. `WHERE rk = N`:** còn người lương 200.

**Bước 4. `RETURN`:** trả về 200. Nếu không có dòng nào thì trả về `NULL`.

Bảng con `t`:

| salary | rk |
| ---: | ---: |
| 300 | 1 |
| 300 | 1 |
| 200 | 2 |
| 100 | 3 |

Trên LeetCode chỉ nộp từ `CREATE FUNCTION` tới `END`, không có `DELIMITER` (nó là lệnh của chương trình dòng lệnh, để dấu `;` bên trong thân hàm không bị hiểu là hết câu).

**Cách dùng `LIMIT`:** `OFFSET` không nhận biểu thức `N - 1`, nên phải tính trước:

```sql
BEGIN
  SET N = N - 1;
  RETURN (SELECT DISTINCT salary FROM Employee ORDER BY salary DESC LIMIT 1 OFFSET N);
END
```

### Lỗi hay gặp

**1. `LIMIT 1 OFFSET N - 1`.** Lỗi cú pháp.

**2. Dùng `RANK`.** Hỏi hạng 2 thì ra `NULL`, vì sau hai người hạng 1 là hạng 3.

**3. Quên `DISTINCT`.** Hỏi hạng 1: `Subquery returns more than 1 row`.
