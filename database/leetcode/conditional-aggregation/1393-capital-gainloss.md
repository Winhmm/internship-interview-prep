# 1393. Capital Gain/Loss

> **Mức độ:** Medium · **Kiến thức:** `SUM` với `IF` · **Ôn lại:** [truy vấn báo cáo](../../sql/15-analytical-queries.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/capital-gainloss/)

## 1. Đề bài

### Bối cảnh

Bảng `Stocks` ghi từng lần mua và bán cổ phiếu. Đề bảo đảm mỗi lần bán đều có một lần mua trước đó, và mua rồi thì chắc chắn có bán.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `stock_name` | `VARCHAR` | Tên cổ phiếu |
| `operation` | `ENUM('Sell', 'Buy')` | Bán hay mua |
| `operation_day` | `INT` | Ngày thứ mấy. Cùng với `stock_name` là **khóa chính** |
| `price` | `INT` | Giá lúc đó |

### Yêu cầu

Tính **lãi hoặc lỗ** của từng cổ phiếu sau tất cả các lần mua bán. Cột kết quả tên `capital_gain_loss`.

### Ví dụ

**Bảng `Stocks`:**

| stock_name | operation | operation_day | price |
| :--- | :--- | ---: | ---: |
| Cà phê | Buy | 2 | 10 |
| Cà phê | Sell | 3 | 60 |
| Cà phê | Buy | 4 | 100 |
| Cà phê | Sell | 6 | 70 |
| Trà | Buy | 1 | 1000 |
| Trà | Sell | 5 | 9000 |

**Kết quả cần in ra:**

| stock_name | capital_gain_loss |
| :--- | ---: |
| Cà phê | 20 |
| Trà | 8000 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Stocks;
CREATE TABLE Stocks (stock_name VARCHAR(20), operation ENUM('Sell', 'Buy'), operation_day INT, price INT, PRIMARY KEY (stock_name, operation_day));

INSERT INTO Stocks VALUES ('Trà', 'Buy', 1, 1000), ('Cà phê', 'Buy', 2, 10), ('Trà', 'Sell', 5, 9000), ('Cà phê', 'Sell', 3, 60), ('Cà phê', 'Buy', 4, 100), ('Cà phê', 'Sell', 6, 70);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `Trà, Buy, 1, 1000` nghĩa là "ngày 1, bỏ ra 1000 để mua cổ phiếu Trà".

Hãy nhìn theo **túi tiền**:

- **Mua**: tiền đi ra, ghi dấu **trừ**.
- **Bán**: tiền đi vào, ghi dấu **cộng**.

Cộng hết lại là ra lãi hay lỗ. Không cần biết lần bán nào ứng với lần mua nào.

Cà phê: -10 + 60 - 100 + 70 = **20**. Trà: -1000 + 9000 = **8000**.

## 3. Đáp án

```sql
SELECT stock_name,
       SUM(IF(operation = 'Buy', -price, price)) AS capital_gain_loss
FROM Stocks
GROUP BY stock_name;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `IF(operation = 'Buy', -price, price)` | Mua thì lấy giá mang dấu trừ, không phải mua (tức là bán) thì lấy giá dương |
| `SUM(...)` | Cộng tất cả các số đó lại |
| `GROUP BY stock_name` | Tính riêng cho từng cổ phiếu |

Đọc thành lời: "Với mỗi cổ phiếu, cộng tiền thu về và trừ tiền bỏ ra."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Stocks`:** 6 lần giao dịch.

**Bước 2. `GROUP BY stock_name`:** chia thành 2 nhóm.

**Bước 3. `IF(...)`:** đổi dấu các lần mua.

**Bước 4. `SUM(...)`:** cộng từng nhóm.

| cổ phiếu | ngày | operation | price | tiền vào túi |
| :--- | ---: | :--- | ---: | ---: |
| Cà phê | 2 | Buy | 10 | -10 |
| Cà phê | 3 | Sell | 60 | 60 |
| Cà phê | 4 | Buy | 100 | -100 |
| Cà phê | 6 | Sell | 70 | 70 |
| Trà | 1 | Buy | 1000 | -1000 |
| Trà | 5 | Sell | 9000 | 9000 |

Kỹ thuật "đổi dấu trước khi cộng" này cũng dùng được cho số dư tài khoản (nạp, rút) và tồn kho (nhập, xuất).

### Lỗi hay gặp

**1. Lấy giá bán cuối trừ giá mua đầu.** Bỏ sót các lần mua bán ở giữa. Cà phê sẽ ra 70 - 10 = 60 thay vì 20.

**2. Đảo dấu.** Viết `IF(operation = 'Buy', price, -price)` thì lãi thành lỗ, lỗ thành lãi.

**3. Tính bằng hai truy vấn con rồi trừ nhau.** Đúng nhưng đọc bảng hai lần, và dài gấp ba.
