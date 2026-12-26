# 1667. Fix Names in a Table

> **Mức độ:** Easy · **Kiến thức:** `SUBSTRING`, `UPPER`, `LOWER`, `CONCAT` · **Ôn lại:** [hàm chuỗi](../../sql/03-functions-and-set-operations.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/fix-names-in-a-table/)

## 1. Đề bài

### Bối cảnh

Người dùng tự gõ tên khi đăng ký, nên tên trong bảng `Users` viết hoa viết thường lộn xộn. Ta cần in lại cho đẹp.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `user_id` | `INT` (số nguyên) | Mã người dùng. Là **khóa chính**, không trùng nhau |
| `name` | `VARCHAR` (chữ) | Tên, chỉ gồm chữ cái viết hoa và viết thường |

### Yêu cầu

Sửa tên sao cho **chỉ chữ cái đầu tiên viết hoa**, các chữ còn lại viết thường. In mã người dùng và tên đã sửa (cột vẫn tên là `name`), xếp theo `user_id`.

### Ví dụ

**Dữ liệu trong bảng `Users`:**

| user_id | name |
| ---: | :--- |
| 1 | aLice |
| 2 | bOB |
| 3 | CHI |

**Kết quả cần in ra:**

| user_id | name |
| ---: | :--- |
| 1 | Alice |
| 2 | Bob |
| 3 | Chi |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Users;
CREATE TABLE Users (
    user_id INT PRIMARY KEY,
    name VARCHAR(30)
);

INSERT INTO Users (user_id, name) VALUES
(1, 'aLice'),
(2, 'bOB'),
(3, 'CHI');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng đầu tiên nghĩa là "Người dùng số 1 đã gõ tên mình là `aLice`".

**Làm bằng tay trước.** Lấy tên `aLice`:

1. **Cắt** tên thành hai mảnh: chữ đầu `a`, và phần còn lại `Lice`.
2. **Sửa** từng mảnh: `a` viết hoa thành `A`, `Lice` viết thường thành `lice`.
3. **Dán** hai mảnh lại: `A` và `lice` thành `Alice`.

SQL không có sẵn một hàm "viết hoa chữ đầu", nên ta ghép ba việc nhỏ này lại.

| Việc | Hàm trong SQL |
| :--- | :--- |
| Cắt | `SUBSTRING` |
| Viết hoa | `UPPER` |
| Viết thường | `LOWER` |
| Dán | `CONCAT` |

## 3. Đáp án

```sql
SELECT
    user_id,
    CONCAT(
        UPPER(SUBSTRING(name, 1, 1)),
        LOWER(SUBSTRING(name, 2))
    ) AS name
FROM Users
ORDER BY user_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

**Hàm** giống một cái máy: đưa vào một thứ, nhận lại một kết quả. Thứ đưa vào viết trong ngoặc tròn, nhiều thứ thì cách nhau bằng dấu phẩy.

| Hàm | Việc nó làm | Ví dụ | Kết quả |
| :--- | :--- | :--- | :--- |
| `SUBSTRING(chữ, bắt đầu, số ký tự)` | Cắt lấy một đoạn | `SUBSTRING('aLice', 1, 1)` | `a` |
| `SUBSTRING(chữ, bắt đầu)` | Cắt từ đó **tới hết** | `SUBSTRING('aLice', 2)` | `Lice` |
| `UPPER(chữ)` | Đổi thành viết hoa | `UPPER('a')` | `A` |
| `LOWER(chữ)` | Đổi thành viết thường | `LOWER('Lice')` | `lice` |
| `CONCAT(chữ 1, chữ 2)` | Dán lại với nhau | `CONCAT('A', 'lice')` | `Alice` |

Trong SQL, ký tự đầu tiên ở vị trí **1**:

| a | L | i | c | e |
| :---: | :---: | :---: | :---: | :---: |
| 1 | 2 | 3 | 4 | 5 |

Hai từ khác: `AS name` đặt tên cho cột kết quả, `ORDER BY user_id` xếp theo mã từ nhỏ tới lớn.

Đọc thành lời: "Với mỗi người, viết hoa chữ đầu của tên, viết thường phần còn lại, rồi xếp theo mã."

### Đọc các hàm lồng nhau

Khi hàm này nằm trong hàm kia, đọc **từ trong ra ngoài**. Với tên `aLice`:

```text
CONCAT( UPPER( SUBSTRING('aLice', 1, 1) ),  LOWER( SUBSTRING('aLice', 2) ) )
CONCAT( UPPER( 'a'                      ),  LOWER( 'Lice'                ) )
CONCAT( 'A'                              ,  'lice'                         )
'Alice'
```

### Câu lệnh chạy từng bước

**Bước 1. `FROM Users`:** mở bảng, có 3 dòng.

**Bước 2. `SELECT`:** tính tên mới cho từng dòng:

| Tên gốc | Chữ đầu | Viết hoa | Phần còn lại | Viết thường | Dán lại |
| :--- | :---: | :---: | :--- | :--- | :--- |
| `aLice` | `a` | `A` | `Lice` | `lice` | `Alice` |
| `bOB` | `b` | `B` | `OB` | `ob` | `Bob` |
| `CHI` | `C` | `C` | `HI` | `hi` | `Chi` |

**Bước 3. `ORDER BY user_id`:** xếp theo mã người dùng.

Câu này chỉ **in ra** tên đẹp, dữ liệu trong bảng vẫn như cũ.

### Lỗi hay gặp

**1. Quên `LOWER`.** Chữ đầu đã đúng nhưng phần sau vẫn lộn xộn:

| user_id | name |
| ---: | :--- |
| 1 | ALice |
| 2 | BOB |
| 3 | CHI |

**2. Bắt đầu từ vị trí 0**, viết `SUBSTRING(name, 0, 1)`. Nhiều ngôn ngữ lập trình đếm từ 0, nhưng SQL đếm từ 1. MySQL trả về chuỗi rỗng, tên mất chữ đầu:

| user_id | name |
| ---: | :--- |
| 1 | lice |
| 2 | ob |
| 3 | hi |

**3. Thiếu dấu ngoặc.** Bài này có nhiều ngoặc lồng nhau. Đếm lại: có bao nhiêu dấu `(` thì phải có bấy nhiêu dấu `)`.
