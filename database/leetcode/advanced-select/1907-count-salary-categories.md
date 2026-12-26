# 1907. Count Salary Categories

> **Mức độ:** Medium · **Kiến thức:** `UNION ALL`, đếm có điều kiện · **Ôn lại:** [UNION](../../sql/03-functions-and-set-operations.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/count-salary-categories/)

## 1. Đề bài

### Bối cảnh

Ngân hàng chia tài khoản thành ba nhóm theo thu nhập: **Low** (dưới 20.000), **Average** (từ 20.000 tới 50.000, tính cả hai đầu), **High** (trên 50.000).

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `account_id` | `INT` | Mã tài khoản, **khóa chính** |
| `income` | `INT` | Thu nhập tháng |

### Yêu cầu

Đếm số tài khoản mỗi nhóm. Kết quả phải có **đủ cả ba nhóm**, nhóm không có ai thì ghi 0.

### Ví dụ

**Bảng `Accounts`:**

| account_id | income |
| ---: | ---: |
| 2 | 12747 |
| 3 | 108939 |
| 6 | 91796 |
| 8 | 87709 |

**Kết quả cần in ra:**

| category | accounts_count |
| :--- | ---: |
| Low Salary | 1 |
| Average Salary | 0 |
| High Salary | 3 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Accounts;
CREATE TABLE Accounts (account_id INT PRIMARY KEY, income INT);

INSERT INTO Accounts VALUES (3, 108939), (2, 12747), (8, 87709), (6, 91796);
```

</details>

## 2. Hiểu đề

Phản xạ đầu tiên: `CASE` để đặt tên nhóm rồi `GROUP BY`. Nhưng `GROUP BY` chỉ tạo nhóm từ dữ liệu **có thật**. Không ai thuộc Average thì nhóm đó **không tồn tại** trong kết quả.

Muốn đủ ba dòng thì phải tự viết ra ba dòng: ba câu đếm, mỗi câu một nhóm.

## 3. Đáp án

```sql
SELECT 'Low Salary' AS category, COUNT(*) AS accounts_count
FROM Accounts
WHERE income < 20000
UNION ALL
SELECT 'Average Salary', COUNT(*)
FROM Accounts
WHERE income BETWEEN 20000 AND 50000
UNION ALL
SELECT 'High Salary', COUNT(*)
FROM Accounts
WHERE income > 50000;
```

## 4. Giải thích đáp án

- `SELECT 'Low Salary'`: in ra đúng chữ đó, không lấy từ cột nào.
- `COUNT(*)` không có `GROUP BY` thì **luôn** trả về một dòng, kể cả khi không có dòng nào thỏa `WHERE`: khi đó là 0. Đây là mấu chốt của bài.
- `UNION ALL` ghép ba dòng lại. Tên cột lấy từ câu **đầu tiên**.

### Lỗi hay gặp

**1. `CASE` rồi `GROUP BY`.** Thiếu nhóm Average:

| category | accounts_count |
| :--- | ---: |
| Low Salary | 1 |
| High Salary | 3 |

**2. Sai biên.** 20.000 và 50.000 đều thuộc Average. `BETWEEN` tính cả hai đầu nên vừa khớp.

**3. Dùng `UNION`.** Ở đây vẫn đúng vì ba tên khác nhau, nhưng `UNION` tốn thêm công tìm dòng trùng. Biết chắc không trùng thì dùng `UNION ALL`.
