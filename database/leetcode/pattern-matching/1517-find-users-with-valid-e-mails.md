# 1517. Find Users With Valid E-Mails

> **Mức độ:** Easy · **Kiến thức:** Biểu thức chính quy, `REGEXP` · **Ôn lại:** [LIKE](../../sql/02-data-manipulation.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-users-with-valid-e-mails/)

## 1. Đề bài

### Bối cảnh

Người dùng tự gõ email lúc đăng ký, nên có nhiều cái sai định dạng.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `user_id` | `INT` | Mã người dùng, **khóa chính** |
| `name` | `VARCHAR` | Tên |
| `mail` | `VARCHAR` | Email |

### Yêu cầu

Tìm những người có email **hợp lệ**:

- Phần trước `@`: chữ cái, số, `_`, `.`, `-`, và **ký tự đầu tiên phải là chữ cái**.
- Phần sau đúng bằng `@leetcode.com`.

### Ví dụ

**Bảng `Users`:**

| user_id | name | mail |
| ---: | :--- | :--- |
| 1 | An | an@leetcode.com |
| 2 | Bình | binhisgreat |
| 3 | Chi | chi-@leetcode.com |
| 4 | Dũng | dung.star@leetcode.com |
| 5 | Em | em#2026@leetcode.com |
| 6 | Hà | .ha@leetcode.com |
| 7 | Khoa | khoa@leetcode?com |
| 8 | Lan | lan@LEETCODE.COM |

**Kết quả cần in ra:**

| user_id | name | mail |
| ---: | :--- | :--- |
| 1 | An | an@leetcode.com |
| 3 | Chi | chi-@leetcode.com |
| 4 | Dũng | dung.star@leetcode.com |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Users;
CREATE TABLE Users (user_id INT PRIMARY KEY, name VARCHAR(30), mail VARCHAR(50));

INSERT INTO Users VALUES
(1, 'An', 'an@leetcode.com'), (2, 'Bình', 'binhisgreat'), (3, 'Chi', 'chi-@leetcode.com'), (4, 'Dũng', 'dung.star@leetcode.com'),
(5, 'Em', 'em#2026@leetcode.com'), (6, 'Hà', '.ha@leetcode.com'), (7, 'Khoa', 'khoa@leetcode?com'), (8, 'Lan', 'lan@LEETCODE.COM');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `4, Dũng, dung.star@leetcode.com` nghĩa là "người dùng 4 tên Dũng, khai email dung.star@leetcode.com".

`LIKE` chỉ có `%` và `_`, không diễn tả được "chỉ gồm chữ, số và vài dấu". Cần **biểu thức chính quy** (regex).

Dịch từng yêu cầu:

| Yêu cầu | Regex |
| :--- | :--- |
| Bắt đầu chuỗi | `^` |
| Ký tự đầu là chữ cái | `[a-zA-Z]` |
| Sau đó là chữ, số, `_`, `.`, `-`, bao nhiêu cũng được | `[a-zA-Z0-9_.-]*` |
| Đúng `@leetcode.com` | `@leetcode[.]com` |
| Hết chuỗi | `$` |

## 3. Đáp án

```sql
SELECT user_id, name, mail
FROM Users
WHERE REGEXP_LIKE(mail, '^[a-zA-Z][a-zA-Z0-9_.-]*@leetcode[.]com$', 'c');
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `REGEXP_LIKE(mail, mẫu, 'c')` | Email có khớp mẫu không. `'c'` là phân biệt chữ hoa thường |
| `^[a-zA-Z]` | Ký tự đầu tiên phải là chữ cái |
| `[a-zA-Z0-9_.-]*` | Rồi tới chữ, số, `_`, `.`, `-`, bao nhiêu cũng được, kể cả không có |
| `@leetcode[.]com$` | Kết thúc đúng bằng `@leetcode.com` |

Đọc thành lời: "Email bắt đầu bằng chữ cái, theo sau là các ký tự được phép, rồi đúng đuôi @leetcode.com và hết."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Users`:** 8 người.

**Bước 2. `WHERE REGEXP_LIKE`:** so từng email với mẫu, còn 3 người.

**Bước 3. `SELECT`:** in ba cột.

| Email | Vì sao bị loại |
| :--- | :--- |
| `binhisgreat` | Không có `@leetcode.com` |
| `em#2026@...` | Có dấu `#` |
| `.ha@...` | Bắt đầu bằng dấu chấm |
| `khoa@leetcode?com` | Dấu `?` thay cho dấu chấm |
| `lan@LEETCODE.COM` | Đề đòi đúng `@leetcode.com`, chữ thường |

- `[.]` là **dấu chấm thật**. Dấu `.` đứng một mình trong regex nghĩa là "ký tự nào cũng được", và `leetcode?com` sẽ lọt.
- `'c'` là phân biệt chữ hoa thường. Mặc định MySQL **không** phân biệt, và Lan sẽ lọt vào.
- Dấu `-` đặt cuối trong `[...]` để không bị hiểu là "từ ... tới ...".

### Lỗi hay gặp

**1. Quên `^` hoặc `$`.** Regex chỉ cần khớp **một đoạn** ở giữa, nên `!!an@leetcode.com.vn` cũng qua.

**2. Dùng `\.` với một dấu gạch chéo.** MySQL xử lý `\` trong chuỗi trước, nên `'\.'` chỉ còn là `.`. Phải viết `'\\.'`, hoặc dùng `[.]` cho dễ đọc.

**3. Dùng `REGEXP` không có `'c'`.** Email viết hoa vẫn được chấp nhận.
