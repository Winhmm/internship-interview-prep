# 182. Duplicate Emails

> **Mức độ:** Easy · **Kiến thức:** `GROUP BY`, `HAVING` · **Ôn lại:** [HAVING](../../sql/04-sorting-and-grouping.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/duplicate-emails/)

## 1. Đề bài

### Bối cảnh

Bảng `Person` lưu email. Do lỗi nhập liệu, có email bị ghi nhiều lần.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã dòng, **khóa chính** |
| `email` | `VARCHAR` | Email, không có chữ hoa, không `NULL` |

### Yêu cầu

Tìm những email xuất hiện **từ 2 lần** trở lên. Mỗi email in một lần.

### Ví dụ

**Bảng `Person`:**

| id | email |
| ---: | :--- |
| 1 | an@mail.com |
| 2 | binh@mail.com |
| 3 | an@mail.com |

**Kết quả cần in ra:**

| Email |
| :--- |
| an@mail.com |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Person;
CREATE TABLE Person (id INT PRIMARY KEY, email VARCHAR(50));

INSERT INTO Person VALUES (1, 'an@mail.com'), (2, 'binh@mail.com'), (3, 'an@mail.com');
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `3, an@mail.com` nghĩa là "người có mã 3 dùng email an@mail.com". Email này đã có ở dòng 1, nên là email trùng.

Gom các dòng cùng email lại một nhóm, đếm mỗi nhóm có mấy dòng, giữ nhóm có nhiều hơn 1.

## 3. Đáp án

```sql
SELECT email AS Email
FROM Person
GROUP BY email
HAVING COUNT(*) > 1;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `GROUP BY email` | Các dòng cùng email vào một nhóm |
| `COUNT(*)` | Nhóm đó có mấy dòng |
| `HAVING COUNT(*) > 1` | Chỉ giữ nhóm có nhiều hơn một dòng |
| `email AS Email` | Đổi tên cột đúng như đề yêu cầu |

Đọc thành lời: "Gom các dòng theo email, giữ email nào xuất hiện hơn một lần."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Person`:** 3 dòng.

**Bước 2. `GROUP BY email`:** 2 nhóm.

**Bước 3. `HAVING`:** nhóm `binh@mail.com` chỉ có 1 dòng nên bị loại.

**Bước 4. `SELECT`:** in email còn lại.

| Nhóm | Các dòng | `COUNT(*)` | Giữ lại? |
| :--- | :--- | :---: | :---: |
| `an@mail.com` | 1, 3 | 2 | Có |
| `binh@mail.com` | 2 | 1 | Không |

`GROUP BY` làm mỗi email chỉ còn một dòng, nên không cần `DISTINCT`.

Tìm ra rồi, muốn **xóa** bớt thì xem [bài 196](../data-modification/0196-delete-duplicate-emails.md). Muốn không bao giờ xảy ra nữa thì đặt `UNIQUE (email)`.

### Lỗi hay gặp

**1. `WHERE COUNT(*) > 1`.** Lỗi, vì `WHERE` chạy trước khi đếm. Lọc nhóm phải dùng `HAVING`.

**2. Thêm `id` vào `SELECT`.** Một nhóm có nhiều `id`, MySQL báo lỗi `ONLY_FULL_GROUP_BY`.

