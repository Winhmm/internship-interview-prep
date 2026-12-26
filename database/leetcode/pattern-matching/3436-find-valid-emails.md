# 3436. Find Valid Emails

> **Mức độ:** Easy · **Kiến thức:** `REGEXP` · **Ôn lại:** [LIKE](../../sql/02-data-manipulation.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-valid-emails/)

## 1. Đề bài

### Bối cảnh

Bảng `Users` chứa email người dùng tự gõ. Cần lọc ra những email đúng định dạng.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `user_id` | `INT` | Mã người dùng, không trùng nhau |
| `email` | `VARCHAR` | Email |

### Yêu cầu

Tìm những email **hợp lệ**, xếp theo `user_id` tăng dần. Email hợp lệ khi:

- Có đúng **một** ký tự `@`.
- Kết thúc bằng `.com`.
- Phần trước `@` chỉ gồm chữ cái, chữ số và dấu gạch dưới.
- Phần giữa `@` và `.com` chỉ gồm **chữ cái**.

### Ví dụ

**Bảng `Users`:**

| user_id | email |
| ---: | :--- |
| 1 | an_01@example.com |
| 2 | binh_at_example.com |
| 3 | chi@example.net |
| 4 | dung@domain.com |
| 5 | em@mail24.com |
| 6 | ha.le@mail.com |

**Kết quả cần in ra:**

| user_id | email |
| ---: | :--- |
| 1 | an_01@example.com |
| 4 | dung@domain.com |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Users;
CREATE TABLE Users (user_id INT PRIMARY KEY, email VARCHAR(50));

INSERT INTO Users VALUES (1, 'an_01@example.com'), (2, 'binh_at_example.com'), (3, 'chi@example.net'), (4, 'dung@domain.com'), (5, 'em@mail24.com'), (6, 'ha.le@mail.com');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `5, em@mail24.com` nghĩa là "người dùng 5 khai email là em@mail24.com". Tên miền `mail24` có chữ số nên không hợp lệ.

Khi phải kiểm tra **hình dạng** của cả một chuỗi, dùng biểu thức chính quy (regex). Dịch từng yêu cầu thành một mảnh, rồi ghép lại theo đúng thứ tự từ trái qua phải:

| Phần của email | Yêu cầu | Mảnh regex |
| :--- | :--- | :--- |
| Đầu chuỗi | | `^` |
| Trước `@` | Chữ, số, `_`, ít nhất một ký tự | `[A-Za-z0-9_]+` |
| `@` | Đúng một | `@` |
| Tên miền | Chỉ chữ cái, ít nhất một | `[A-Za-z]+` |
| Đuôi | `.com` | `[.]com` |
| Hết chuỗi | | `$` |

"Đúng một `@`" không cần kiểm tra riêng: hai phần kia không cho phép ký tự `@`, nên cả chuỗi chỉ có thể có một.

## 3. Đáp án

```sql
SELECT user_id, email
FROM Users
WHERE email REGEXP '^[A-Za-z0-9_]+@[A-Za-z]+[.]com$'
ORDER BY user_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `REGEXP '...'` | Giữ dòng nào có email khớp mẫu |
| `[A-Za-z0-9_]` | Một ký tự nằm trong nhóm: chữ, số, gạch dưới |
| `+` | Lặp lại **một lần trở lên** |
| `[.]` | Đúng dấu chấm. Dấu `.` đứng một mình nghĩa là "ký tự nào cũng được" |
| `^` và `$` | Neo vào đầu và cuối, bắt **cả chuỗi** phải khớp |

Đọc thành lời: "Từ đầu tới cuối: vài chữ, số hoặc gạch dưới, rồi `@`, rồi vài chữ cái, rồi `.com`, và hết."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Users`:** 6 người.

**Bước 2. `WHERE ... REGEXP`:** so từng email với mẫu.

**Bước 3. `ORDER BY user_id`:** xếp theo mã.

| Email | Vì sao bị loại |
| :--- | :--- |
| `binh_at_example.com` | Không có `@` |
| `chi@example.net` | Không kết thúc bằng `.com` |
| `em@mail24.com` | Tên miền có chữ số |
| `ha.le@mail.com` | Trước `@` có dấu chấm |

So với [bài 1517](./1517-find-users-with-valid-e-mails.md): bài đó cho phép dấu chấm và gạch nối ở phần trước `@`, và ký tự đầu phải là chữ cái. Hai đề gần giống nhau nên rất dễ lẫn.

### Lỗi hay gặp

**1. Quên `^` và `$`.** Chỉ cần một đoạn ở giữa khớp là được giữ. `ha.le@mail.com` lọt vào, vì đoạn `le@mail.com` khớp mẫu:

| user_id | email |
| ---: | :--- |
| 1 | an_01@example.com |
| 4 | dung@domain.com |
| 6 | ha.le@mail.com |

**2. Dùng `*` thay cho `+`.** `*` cho phép **không có** ký tự nào, nên `@.com` cũng được coi là hợp lệ.

**3. Viết `.com` thay vì `[.]com`.** `an@examplexcom` cũng khớp.

