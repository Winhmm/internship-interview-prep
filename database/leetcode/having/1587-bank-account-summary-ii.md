# 1587. Bank Account Summary II

> **Mức độ:** Easy · **Kiến thức:** `JOIN`, `SUM`, `HAVING` · **Ôn lại:** [HAVING](../../sql/04-sorting-and-grouping.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/bank-account-summary-ii/)

## 1. Đề bài

### Bối cảnh

Ngân hàng ghi mỗi lần tiền vào hoặc ra khỏi tài khoản thành một dòng. Số dương là nhận tiền, số âm là chuyển tiền đi. Tài khoản nào cũng bắt đầu từ 0.

### Bảng dữ liệu

**`Users`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `account` | `INT` | Số tài khoản, **khóa chính** |
| `name` | `VARCHAR` | Tên chủ tài khoản, không trùng nhau |

**`Transactions`**

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `trans_id` | `INT` | Mã giao dịch, **khóa chính** |
| `account` | `INT` | Tài khoản nào |
| `amount` | `INT` | Số tiền, dương là vào, âm là ra |
| `transacted_on` | `DATE` | Ngày giao dịch |

### Yêu cầu

In tên và số dư (`balance`) của những người có số dư **trên 10000**.

### Ví dụ

**Bảng `Users`:**

| account | name |
| ---: | :--- |
| 901 | An |
| 902 | Bình |
| 903 | Chi |

**Bảng `Transactions`:**

| trans_id | account | amount | transacted_on |
| ---: | ---: | ---: | :--- |
| 1 | 901 | 7000 | 2026-08-01 |
| 2 | 901 | 7000 | 2026-09-01 |
| 3 | 901 | -3000 | 2026-09-02 |
| 4 | 902 | 1000 | 2026-09-12 |
| 5 | 903 | 6000 | 2026-08-07 |
| 6 | 903 | 6000 | 2026-09-07 |
| 7 | 903 | -2000 | 2026-09-11 |

**Kết quả cần in ra:**

| name | balance |
| :--- | ---: |
| An | 11000 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Users, Transactions;
CREATE TABLE Users (account INT PRIMARY KEY, name VARCHAR(30));
CREATE TABLE Transactions (trans_id INT PRIMARY KEY, account INT, amount INT, transacted_on DATE);

INSERT INTO Users VALUES (901, 'An'), (902, 'Bình'), (903, 'Chi');
INSERT INTO Transactions VALUES (1, 901, 7000, '2026-08-01'), (2, 901, 7000, '2026-09-01'), (3, 901, -3000, '2026-09-02'), (4, 902, 1000, '2026-09-12'), (5, 903, 6000, '2026-08-07'), (6, 903, 6000, '2026-09-07'), (7, 903, -2000, '2026-09-11');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `3, 901, -3000, 2026-09-02` trong `Transactions` nghĩa là "ngày 2/9, tài khoản 901 chuyển đi 3000".

Số dư là **tổng** của mọi lần tiền vào và ra. Vì tiền ra đã mang sẵn dấu trừ, chỉ cần cộng hết lại.

- An: 7000 + 7000 - 3000 = 11000, trên 10000.
- Bình: 1000.
- Chi: 6000 + 6000 - 2000 = 10000. **Đúng bằng** 10000, không phải "trên", nên bị loại.

Điều kiện áp lên **tổng**, chỉ có sau khi gom nhóm, nên nằm ở `HAVING`.

## 3. Đáp án

```sql
SELECT u.name, SUM(t.amount) AS balance
FROM Users AS u
JOIN Transactions AS t ON t.account = u.account
GROUP BY u.account, u.name
HAVING SUM(t.amount) > 10000;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `JOIN ... ON t.account = u.account` | Ghép giao dịch với tên chủ tài khoản |
| `GROUP BY u.account, u.name` | Mỗi tài khoản một nhóm |
| `SUM(t.amount)` | Cộng mọi giao dịch, ra số dư |
| `HAVING SUM(t.amount) > 10000` | Chỉ giữ tài khoản có số dư trên 10000 |

Đọc thành lời: "Cộng mọi giao dịch của từng người, giữ lại ai có tổng trên 10000."

### Câu lệnh chạy từng bước

**Bước 1. `JOIN`:** 7 giao dịch, mỗi dòng có thêm tên chủ tài khoản.

**Bước 2. `GROUP BY`:** 3 nhóm.

**Bước 3. `HAVING`:** tính tổng từng nhóm và lọc.

**Bước 4. `SELECT`:** in tên và số dư.

| tên | các giao dịch | số dư | giữ lại? |
| :--- | :--- | ---: | :--- |
| An | 7000, 7000, -3000 | 11000 | Có |
| Bình | 1000 | 1000 | Không |
| Chi | 6000, 6000, -2000 | 10000 | Không |

Trong MySQL có thể viết gọn `HAVING balance > 10000`, dùng tên cột đã đặt ở `SELECT`. PostgreSQL thì không cho.

### Lỗi hay gặp

**1. `WHERE amount > 10000`.** Đó là lọc từng **giao dịch**, không phải số dư. Không giao dịch nào trên 10000 nên kết quả rỗng.

**2. Viết `>= 10000`.** Chi lọt vào.

**3. Lấy giá trị tuyệt đối của `amount`.** Tiền chuyển đi biến thành tiền nhận vào.
