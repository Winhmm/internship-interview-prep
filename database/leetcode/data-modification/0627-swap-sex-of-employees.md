# 627. Swap Sex of Employees

> **Mức độ:** Easy · **Kiến thức:** `UPDATE`, `SET`, `CASE WHEN` · **Ôn lại:** [UPDATE, DELETE](../../sql/02-data-manipulation.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/swap-sex-of-employees/)

## 1. Đề bài

### Bối cảnh

Bảng `Salary` lưu nhân viên của một công ty. Lúc nhập liệu có người ghi **ngược** cột giới tính: nam ghi thành nữ, nữ ghi thành nam. Ta cần đổi lại cho cả bảng.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` (số nguyên) | Mã nhân viên. Là **khóa chính**, không trùng nhau |
| `name` | `VARCHAR` (chữ) | Tên nhân viên |
| `sex` | `ENUM('m', 'f')` (chỉ nhận `m` hoặc `f`) | Giới tính: `m` (male) là nam, `f` (female) là nữ |
| `salary` | `INT` | Lương |

### Yêu cầu

Đổi mọi `'m'` thành `'f'`, và mọi `'f'` thành `'m'`.

Đề có ba ràng buộc:

- Chỉ dùng **một** câu `UPDATE`.
- Không dùng `SELECT`.
- Không tạo bảng tạm.

### Ví dụ

**Dữ liệu trong bảng `Salary`:**

| id | name | sex | salary |
| ---: | :--- | :--- | ---: |
| 1 | An | m | 2500 |
| 2 | Bình | f | 1500 |
| 3 | Chi | m | 5500 |
| 4 | Dũng | f | 500 |

**Bảng `Salary` sau khi sửa:**

| id | name | sex | salary |
| ---: | :--- | :--- | ---: |
| 1 | An | f | 2500 |
| 2 | Bình | m | 1500 |
| 3 | Chi | f | 5500 |
| 4 | Dũng | m | 500 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Salary;
CREATE TABLE Salary (
    id INT PRIMARY KEY,
    name VARCHAR(30),
    sex ENUM('m', 'f'),
    salary INT
);

INSERT INTO Salary (id, name, sex, salary) VALUES
(1, 'An', 'm', 2500),
(2, 'Bình', 'f', 1500),
(3, 'Chi', 'm', 5500),
(4, 'Dũng', 'f', 500);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng đầu tiên nghĩa là "Nhân viên số 1 tên An, giới tính đang ghi là `m`, lương 2500".

**Bài này khác các bài khác:** những bài dùng `SELECT` chỉ **xem** dữ liệu, xem xong bảng vẫn như cũ. Bài này **sửa** dữ liệu thật trong bảng, nên dùng `UPDATE`.

**Vì sao đề bắt làm trong một câu?** Thử nghĩ tới hai chiếc ly, một ly nước cam và một ly sữa, muốn đổi chỗ hai thứ cho nhau. Đổ cam sang ly sữa trước là hỏng, hai thứ trộn vào nhau, không tách ra được nữa.

Ở đây cũng vậy. Nếu đổi hết `m` thành `f` trước, cả bảng đều là `f`, và không còn biết ai vốn là `f` từ đầu. Vì vậy phải quyết định cho từng người **trong một lượt**: nhìn giá trị cũ của người đó, rồi ghi giá trị mới.

| Đang là | Đổi thành |
| :---: | :---: |
| `m` | `f` |
| `f` | `m` |

## 3. Đáp án

```sql
UPDATE Salary
SET sex = CASE
    WHEN sex = 'm' THEN 'f'
    ELSE 'm'
END;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Từ | Nghĩa |
| :--- | :--- |
| `UPDATE Salary` | Sửa dữ liệu trong bảng `Salary` |
| `SET sex = ...` | Ghi giá trị mới vào cột `sex` |
| `CASE ... END` | Chọn giá trị tùy trường hợp |
| `WHEN sex = 'm' THEN 'f'` | **Khi** đang là `m` **thì** lấy `f` |
| `ELSE 'm'` | **Còn lại** (đang là `f`) thì lấy `m` |

Đọc cả câu thành lời: "Sửa bảng Salary, ghi lại cột giới tính: ai đang là m thì thành f, còn lại thành m."

**Dấu `=` có hai nghĩa ở đây.** Trong `SET sex = ...`, nó là **ghi vào**. Trong `WHEN sex = 'm'`, nó là **so sánh**.

**Không có `WHERE`** nghĩa là sửa **mọi** dòng. Ở bài này đúng là đề muốn vậy.

### Câu lệnh chạy từng bước

MySQL đi qua từng dòng. Mỗi dòng: đọc giá trị cũ, chọn giá trị mới, ghi vào, rồi sang dòng kế tiếp:

| Mã | Tên | `sex` cũ | Rơi vào nhánh nào? | `sex` mới |
| :---: | :--- | :---: | :--- | :---: |
| 1 | An | `m` | `WHEN sex = 'm'` | `f` |
| 2 | Bình | `f` | `ELSE` | `m` |
| 3 | Chi | `m` | `WHEN sex = 'm'` | `f` |
| 4 | Dũng | `f` | `ELSE` | `m` |

Mỗi dòng chỉ được xử lý **một lần**, nên An đổi thành `f` rồi thì không bị đổi ngược lại.

Cột `name` và `salary` không đổi, vì câu lệnh không nhắc tới.

### Lỗi hay gặp

**1. Tách thành hai câu `UPDATE`.** Ngoài việc trái luật của đề, kết quả còn sai:

```sql
UPDATE Salary SET sex = 'f' WHERE sex = 'm';   -- bây giờ cả 4 người đều là 'f'
UPDATE Salary SET sex = 'm' WHERE sex = 'f';   -- cả 4 người đều thành 'm'
```

**2. Quên `ELSE 'm'`.** Những người đang là `f` không rơi vào nhánh nào, nên cột `sex` của họ thành `NULL` (ô trống). Dữ liệu cũ mất luôn.

**3. Chạy câu lệnh hai lần.** Lần hai đổi ngược lại như ban đầu. Đây là khác biệt lớn với `SELECT`, thứ chạy bao nhiêu lần cũng không sao.

**4. Gặp lỗi 1175 trên MySQL Workbench.** Workbench mặc định chặn `UPDATE` không có `WHERE`, để tránh sửa nhầm cả bảng. Chạy dòng này trước:

```sql
SET SQL_SAFE_UPDATES = 0;
```

Trên LeetCode thì không gặp lỗi này.
