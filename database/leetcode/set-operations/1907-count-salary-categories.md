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

**Đọc một dòng trong bảng:** dòng `2, 12747` nghĩa là "tài khoản số 2 có thu nhập 12.747 mỗi tháng", thuộc nhóm Low.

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

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `SELECT 'Low Salary' AS category` | In ra đúng chữ đó, không lấy từ cột nào |
| `COUNT(*)` không có `GROUP BY` | **Luôn** trả về một dòng, không có ai thì là 0 |
| `WHERE income < 20000` | Điều kiện của từng nhóm |
| `income BETWEEN 20000 AND 50000` | Tính cả hai đầu |
| `UNION ALL` | Xếp chồng ba dòng kết quả |

Đọc thành lời: "Đếm riêng từng nhóm thu nhập bằng ba câu, rồi đặt ba kết quả chồng lên nhau."

### Câu lệnh chạy từng bước

**Bước 1. Câu thứ nhất:** đếm được 1 tài khoản dưới 20.000.

**Bước 2. Câu thứ hai:** không có ai, vẫn in ra 0.

**Bước 3. Câu thứ ba:** đếm được 3 tài khoản trên 50.000.

**Bước 4. `UNION ALL`:** ghép thành ba dòng.

Mấu chốt của bài nằm ở chỗ `COUNT(*)` không có `GROUP BY` thì luôn trả về đúng một dòng, kể cả khi không dòng nào thỏa `WHERE`. Có `GROUP BY` thì ngược lại: không có dòng nào là không có nhóm nào.

| đếm không GROUP BY |
| ---: |
| 0 |

Tên cột của kết quả lấy theo câu **đầu tiên**.

### Lỗi hay gặp

**1. `CASE` rồi `GROUP BY`.** Thiếu nhóm Average:

| category | accounts_count |
| :--- | ---: |
| Low Salary | 1 |
| High Salary | 3 |

**2. Sai biên.** 20.000 và 50.000 đều thuộc Average. `BETWEEN` tính cả hai đầu nên vừa khớp.

**3. Dùng `UNION`.** Ở đây vẫn đúng vì ba tên khác nhau, nhưng `UNION` tốn thêm công tìm dòng trùng. Biết chắc không trùng thì dùng `UNION ALL`.
