# 577. Employee Bonus

> **Mức độ:** Easy · **Kiến thức:** `LEFT JOIN`, `IS NULL`, `OR` · **Ôn lại:** [JOIN](../../sql/05-joins.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/employee-bonus/)

## 1. Đề bài

### Bối cảnh

Bảng `Employee` có mọi nhân viên. Bảng `Bonus` chỉ có những người **được thưởng**.

### Bảng dữ liệu

**`Employee`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `empId` | `INT` | Mã nhân viên, **khóa chính** |
| `name` | `VARCHAR` | Tên |
| `supervisor` | `INT` | Mã người giám sát |
| `salary` | `INT` | Lương |

**`Bonus`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `empId` | `INT` | Mã nhân viên, **khóa chính** |
| `bonus` | `INT` | Tiền thưởng |

### Yêu cầu

In tên và tiền thưởng của những người có thưởng **dưới 1000**. Người **không có thưởng** cũng tính.

### Ví dụ

**Bảng `Employee`:**

| empId | name | supervisor | salary |
| ---: | :--- | ---: | ---: |
| 1 | An | 3 | 1000 |
| 2 | Bình | 3 | 2000 |
| 3 | Chi | `NULL` | 4000 |
| 4 | Dũng | 3 | 4000 |

**Bảng `Bonus`:**

| empId | bonus |
| ---: | ---: |
| 2 | 500 |
| 4 | 2000 |

**Kết quả cần in ra:**

| name | bonus |
| :--- | ---: |
| An | `NULL` |
| Bình | 500 |
| Chi | `NULL` |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Employee, Bonus;
CREATE TABLE Employee (empId INT PRIMARY KEY, name VARCHAR(30), supervisor INT, salary INT);
CREATE TABLE Bonus (empId INT PRIMARY KEY, bonus INT);

INSERT INTO Employee VALUES (1, 'An', 3, 1000), (2, 'Bình', 3, 2000), (3, 'Chi', NULL, 4000), (4, 'Dũng', 3, 4000);
INSERT INTO Bonus VALUES (2, 500), (4, 2000);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `2, 500` trong `Bonus` nghĩa là "nhân viên mã 2 (Bình) được thưởng 500".

Có hai nhóm cần lấy: thưởng dưới 1000, **và** không có dòng nào trong `Bonus`. Nhóm sau chỉ thấy được nhờ `LEFT JOIN`, và cột `bonus` của họ là `NULL`.

`NULL < 1000` là gì? Không phải đúng, cũng không phải sai, mà là **không biết**. `WHERE` chỉ giữ dòng nào **đúng**. Vì vậy phải hỏi riêng về `NULL`.

## 3. Đáp án

```sql
SELECT e.name, b.bonus
FROM Employee AS e
LEFT JOIN Bonus AS b ON b.empId = e.empId
WHERE b.bonus < 1000 OR b.bonus IS NULL;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `FROM Employee AS e` | Giữ đủ mọi nhân viên |
| `LEFT JOIN Bonus AS b` | Ghép tiền thưởng nếu có, không có thì `NULL` |
| `b.bonus < 1000` | Có thưởng, nhưng dưới 1000 |
| `OR b.bonus IS NULL` | Hoặc không có thưởng |

Đọc thành lời: "Lấy mọi nhân viên kèm tiền thưởng, giữ người được thưởng dưới 1000 hoặc không được thưởng."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Employee`:** 4 người.

**Bước 2. `LEFT JOIN Bonus`:** Bình và Dũng có tiền thưởng, An và Chi là `NULL`.

**Bước 3. `WHERE`:** xét hai vế, chỉ cần một vế đúng là giữ.

**Bước 4. `SELECT`:** in tên và tiền thưởng.

| tên | thưởng | bonus < 1000 | giữ lại? |
| :--- | ---: | :--- | :--- |
| An | `NULL` | `NULL`, không biết | Có |
| Bình | 500 | Đúng | Có |
| Chi | `NULL` | `NULL`, không biết | Có |
| Dũng | 2000 | Sai | Không |

An và Chi được giữ nhờ vế `IS NULL`.

### Lỗi hay gặp

**1. Quên `OR b.bonus IS NULL`.** Chỉ còn Bình. Đây là lỗi gần như ai cũng mắc lần đầu.

**2. Đặt `b.bonus < 1000` vào `ON`.** Dũng (thưởng 2000) không khớp `ON` nên được giữ lại với `bonus` là `NULL`: sai.

**3. Dùng `COALESCE(b.bonus, 0) < 1000`.** Kết quả đúng, viết gọn, nhưng nhớ in ra `b.bonus` gốc: đề muốn `NULL`, không phải `0`.
