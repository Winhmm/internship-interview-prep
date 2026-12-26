# 1873. Calculate Special Bonus

> **Mức độ:** Easy · **Kiến thức:** `CASE WHEN`, `MOD`, `NOT LIKE` · **Ôn lại:** [CASE, IF](../../sql/03-functions-and-set-operations.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/calculate-special-bonus/)

## 1. Đề bài

### Bối cảnh

Một công ty thưởng cho nhân viên theo một quy định hơi lạ, dựa vào mã nhân viên và chữ cái đầu của tên.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `employee_id` | `INT` (số nguyên) | Mã nhân viên. Là **khóa chính**, không trùng nhau |
| `name` | `VARCHAR` (chữ) | Tên nhân viên |
| `salary` | `INT` | Lương |

### Yêu cầu

Tính tiền thưởng cho **mỗi** nhân viên:

- Mã nhân viên là **số lẻ** **và** tên **không bắt đầu bằng chữ `M`**: thưởng bằng 100% lương.
- Các trường hợp còn lại: thưởng bằng 0.

In mã nhân viên và tiền thưởng (cột tên `bonus`), xếp theo mã nhân viên.

### Ví dụ

**Dữ liệu trong bảng `Employees`:**

| employee_id | name | salary |
| ---: | :--- | ---: |
| 2 | Minh | 3000 |
| 3 | Mai | 3800 |
| 7 | An | 7400 |
| 8 | Bình | 6100 |
| 9 | Kim | 7700 |

**Kết quả cần in ra:**

| employee_id | bonus |
| ---: | ---: |
| 2 | 0 |
| 3 | 0 |
| 7 | 7400 |
| 8 | 0 |
| 9 | 7700 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Employees;
CREATE TABLE Employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(30),
    salary INT
);

INSERT INTO Employees (employee_id, name, salary) VALUES
(2, 'Minh', 3000),
(3, 'Mai', 3800),
(7, 'An', 7400),
(8, 'Bình', 6100),
(9, 'Kim', 7700);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng đầu tiên nghĩa là "Nhân viên số 2 tên Minh, lương 3000".

**Đóng vai kế toán.** Với mỗi nhân viên, bạn hỏi hai câu:

1. Mã có phải số lẻ không? Máy kiểm tra bằng cách chia cho 2 và xem số dư: dư 1 là lẻ, dư 0 là chẵn.
2. Tên có bắt đầu bằng chữ khác `M` không?

Cả hai câu đều "có" thì ghi tiền thưởng bằng lương. Chỉ cần một câu "không" thì ghi 0.

**Đừng bỏ sót ai.** Đề nói "mỗi nhân viên", nên người không được thưởng **vẫn phải có mặt** trong kết quả, với số 0. Bảng có 5 người thì kết quả cũng có 5 dòng.

**Dịch từng phần của đề sang SQL:**

| Đề nói | SQL viết |
| :--- | :--- |
| Mã là số lẻ | `MOD(employee_id, 2) = 1` |
| Tên không bắt đầu bằng `M` | `name NOT LIKE 'M%'` |
| Và | `AND` |
| Thì thưởng bằng lương | `THEN salary` |
| Còn lại bằng 0 | `ELSE 0` |
| Xếp theo mã nhân viên | `ORDER BY employee_id` |

## 3. Đáp án

```sql
SELECT
    employee_id,
    CASE
        WHEN MOD(employee_id, 2) = 1 AND name NOT LIKE 'M%' THEN salary
        ELSE 0
    END AS bonus
FROM Employees
ORDER BY employee_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Từ | Nghĩa |
| :--- | :--- |
| `CASE ... END` | Chọn giá trị tùy trường hợp |
| `WHEN ... THEN ...` | **Khi** điều kiện đúng **thì** lấy giá trị này |
| `ELSE 0` | Các trường hợp **còn lại** thì lấy 0 |
| `MOD(a, b)` | Số dư khi chia `a` cho `b`. Ví dụ `MOD(7, 2)` là 1 |
| `LIKE 'M%'` | Bắt đầu bằng `M`. Dấu `%` nghĩa là "phía sau là gì cũng được" |
| `NOT` | Không. `NOT LIKE 'M%'` là **không** bắt đầu bằng `M` |
| `AS bonus` | Đặt tên cho cột vừa tính là `bonus` |
| `ORDER BY` | Sắp xếp, mặc định từ nhỏ tới lớn |

Đọc thành lời: "Người có mã lẻ và tên không bắt đầu bằng M thì thưởng bằng lương, còn lại thưởng 0."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Employees`:** mở bảng, có 5 dòng. Không có `WHERE` nên giữ cả 5.

**Bước 2. `CASE`:** tính tiền thưởng cho từng người:

| Mã | Tên | Lương | Mã lẻ? | Không bắt đầu bằng `M`? | `bonus` |
| :---: | :--- | ---: | :---: | :---: | ---: |
| 2 | Minh | 3000 | Không | Không | 0 |
| 3 | Mai | 3800 | Có | Không | 0 |
| 7 | An | 7400 | Có | Có | **7400** |
| 8 | Bình | 6100 | Không | Có | 0 |
| 9 | Kim | 7700 | Có | Có | **7700** |

Kim có chữ `m`, nhưng nằm ở **cuối** tên, nên vẫn được thưởng.

**Bước 3. `SELECT employee_id, ... AS bonus`:** in mã nhân viên và cột vừa tính.

**Bước 4. `ORDER BY employee_id`:** xếp theo mã từ nhỏ tới lớn.

### Lỗi hay gặp

**1. Đưa điều kiện vào `WHERE`.** `WHERE` **bỏ hẳn** những dòng không thỏa, nên chỉ còn 2 người thay vì 5:

| employee_id | bonus |
| ---: | ---: |
| 7 | 7400 |
| 9 | 7700 |

> **Dễ nhớ:** muốn **bỏ** dòng thì dùng `WHERE`. Muốn **giữ** mọi dòng nhưng ghi giá trị khác nhau thì dùng `CASE`.

**2. Quên `ELSE 0`.** Người không được thưởng sẽ hiện `NULL` (ô trống), không phải số 0:

| employee_id | bonus |
| ---: | ---: |
| 2 | `NULL` |
| 3 | `NULL` |
| 7 | 7400 |
| 8 | `NULL` |
| 9 | 7700 |

**3. Viết `NOT LIKE '%M%'`.** Mẫu này nghĩa là "không có chữ M ở **bất kỳ đâu**". Kim mất thưởng oan, vì MySQL thường không phân biệt chữ hoa với chữ thường.
