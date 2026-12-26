# 1789. Primary Department for Each Employee

> **Mức độ:** Easy · **Kiến thức:** `UNION`, `GROUP BY` · **Ôn lại:** [UNION](../../sql/03-functions-and-set-operations.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/primary-department-for-each-employee/)

## 1. Đề bài

### Bối cảnh

Một nhân viên có thể thuộc nhiều phòng ban, và chọn một phòng làm **phòng chính** (`primary_flag = 'Y'`). Ai chỉ thuộc **một** phòng thì cột này ghi `'N'`, dù phòng đó đương nhiên là chính.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `employee_id` | `INT` | Mã nhân viên |
| `department_id` | `INT` | Mã phòng. Hai cột cùng nhau là **khóa chính** |
| `primary_flag` | `ENUM('Y', 'N')` | Có phải phòng chính không |

### Yêu cầu

In phòng chính của mỗi nhân viên. Ai chỉ có một phòng thì in phòng đó.

### Ví dụ

**Bảng `Employee`:**

| employee_id | department_id | primary_flag |
| ---: | ---: | :--- |
| 1 | 1 | N |
| 2 | 1 | Y |
| 2 | 2 | N |
| 3 | 3 | N |
| 4 | 2 | N |
| 4 | 3 | Y |
| 4 | 4 | N |

**Kết quả cần in ra:**

| employee_id | department_id |
| ---: | ---: |
| 2 | 1 |
| 4 | 3 |
| 1 | 1 |
| 3 | 3 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Employee;
CREATE TABLE Employee (employee_id INT, department_id INT, primary_flag ENUM('Y', 'N'), PRIMARY KEY (employee_id, department_id));

INSERT INTO Employee VALUES (1, 1, 'N'), (2, 1, 'Y'), (2, 2, 'N'), (3, 3, 'N'), (4, 2, 'N'), (4, 3, 'Y'), (4, 4, 'N');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2, 1, Y` nghĩa là "nhân viên 2 thuộc phòng 1, và đây là phòng chính".

Có hai nhóm người, mỗi nhóm một cách tìm:

1. Có dòng ghi `'Y'`: lấy dòng đó.
2. Chỉ có đúng một dòng: lấy dòng duy nhất.

Hai câu truy vấn riêng, rồi gộp lại bằng `UNION`.

## 3. Đáp án

```sql
SELECT employee_id, department_id
FROM Employee
WHERE primary_flag = 'Y'
UNION
SELECT employee_id, MIN(department_id)
FROM Employee
GROUP BY employee_id
HAVING COUNT(*) = 1;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `WHERE primary_flag = 'Y'` | Nửa trên: những dòng được đánh dấu là phòng chính |
| `GROUP BY employee_id HAVING COUNT(*) = 1` | Nửa dưới: những người chỉ thuộc một phòng |
| `MIN(department_id)` | Lấy mã của phòng duy nhất đó |
| `UNION` | Gộp hai nửa |

Đọc thành lời: "Lấy phòng được đánh dấu chính, thêm phòng duy nhất của những người chỉ có một phòng."

### Câu lệnh chạy từng bước

**Bước 1. Nửa trên:** 2 dòng, của người 2 và người 4.

**Bước 2. Nửa dưới:** gom theo người, chỉ người 1 và người 3 có đúng một phòng.

**Bước 3. `UNION`:** ghép thành 4 dòng, mỗi người một dòng.

| Nửa trên (`'Y'`) | Nửa dưới (chỉ một phòng) |
| :--- | :--- |
| Người 2 phòng 1, người 4 phòng 3 | Người 1 phòng 1, người 3 phòng 3 |

Vì sao `MIN(department_id)`? Nhóm chỉ có một dòng nên lấy nhỏ nhất hay lớn nhất đều là dòng đó. Dùng hàm tổng hợp để MySQL không báo lỗi `ONLY_FULL_GROUP_BY`.

**Cách một câu, không cần `UNION`:**

```sql
SELECT employee_id, department_id
FROM Employee
WHERE primary_flag = 'Y'
   OR employee_id IN (SELECT employee_id FROM Employee GROUP BY employee_id HAVING COUNT(*) = 1);
```

### Lỗi hay gặp

**1. Chỉ lấy `'Y'`.** Mất người 1 và 3.

**2. Lấy mọi dòng `'N'` cho người không có `'Y'`** mà không kiểm tra số phòng. Đọc lại đề: chỉ người có **đúng một** phòng.
