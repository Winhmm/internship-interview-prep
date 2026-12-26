# 176. Second Highest Salary

> **Mức độ:** Medium · **Kiến thức:** `DISTINCT`, `LIMIT OFFSET`, truy vấn con trả về `NULL` · **Ôn lại:** [truy vấn con](../../sql/06-subqueries.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/second-highest-salary/)

## 1. Đề bài

### Bối cảnh

Câu hỏi phỏng vấn kinh điển: bảng `Employee` có lương của mọi người, hỏi mức lương **cao thứ hai**.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã nhân viên, **khóa chính** |
| `salary` | `INT` | Lương |

### Yêu cầu

Tìm **mức** lương cao thứ hai (các mức khác nhau). Không có mức thứ hai thì in `NULL`.

### Ví dụ

**Bảng `Employee`:**

| id | salary |
| ---: | ---: |
| 1 | 100 |
| 2 | 200 |
| 3 | 300 |
| 4 | 300 |

**Kết quả cần in ra:**

| SecondHighestSalary |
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

**Đọc một dòng trong bảng:** dòng `4, 300` nghĩa là "nhân viên 4 có lương 300", bằng với nhân viên 3.

Hai cái bẫy:

1. **Trùng lương.** Hai người cùng 300. Xếp giảm dần rồi lấy dòng thứ hai thì ra 300, sai. Phải bỏ trùng trước.
2. **Không có mức thứ hai.** Công ty chỉ có một người thì phải in ra một dòng `NULL`, không phải kết quả rỗng.

## 3. Đáp án

```sql
SELECT (
    SELECT DISTINCT salary
    FROM Employee
    ORDER BY salary DESC
    LIMIT 1 OFFSET 1
) AS SecondHighestSalary;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `SELECT DISTINCT salary` | Lấy các mức lương, bỏ trùng |
| `ORDER BY salary DESC` | Xếp từ cao xuống |
| `LIMIT 1 OFFSET 1` | Bỏ qua 1 dòng đầu, rồi lấy 1 dòng |
| `SELECT ( ... ) AS SecondHighestSalary` | Coi cả câu bên trong là **một giá trị**, đặt tên cho nó |

Đọc thành lời: "Bỏ các mức lương trùng, xếp giảm dần, bỏ mức đầu, lấy mức kế tiếp."

### Câu lệnh chạy từng bước

**Bước 1. `SELECT DISTINCT salary`:** 4 người còn 3 mức lương: 100, 200, 300.

**Bước 2. `ORDER BY salary DESC`:** 300, 200, 100.

**Bước 3. `LIMIT 1 OFFSET 1`:** bỏ 300, lấy 200.

**Bước 4. Câu bên ngoài:** in giá trị đó, hoặc `NULL` nếu bên trong rỗng.

**Câu bên ngoài** trông như thừa, nhưng nó giải quyết bẫy số 2. Truy vấn con đặt trong `SELECT` mà không trả về dòng nào thì giá trị của nó là `NULL`. Vì vậy luôn có đúng một dòng kết quả.

**Cách khác**, dễ nhớ: mức cao nhất trong những mức **nhỏ hơn mức cao nhất**.

```sql
SELECT MAX(salary) AS SecondHighestSalary
FROM Employee
WHERE salary < (SELECT MAX(salary) FROM Employee);
```

`MAX` trên tập rỗng cũng trả về `NULL`, nên bẫy số 2 tự được giải quyết.

### Lỗi hay gặp

**1. Quên `DISTINCT`.** Ra 300.

**2. Quên lớp `SELECT` bên ngoài.** Khi không có mức thứ hai, kết quả là 0 dòng. LeetCode chấm sai.

**3. `LIMIT 2`.** Lấy cả hai mức. Muốn chỉ mức thứ hai thì phải **bỏ qua** một dòng.
