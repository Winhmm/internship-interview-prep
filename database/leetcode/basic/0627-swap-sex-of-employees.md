# 627. Swap Sex of Employees

> **Mức độ:** Easy · **Kiến thức:** `UPDATE`, `CASE WHEN` · [Đề gốc trên LeetCode](https://leetcode.com/problems/swap-sex-of-employees/)

## Đề bài

Bảng `Salary` lưu thông tin nhân viên:

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã nhân viên, khóa chính |
| `name` | `VARCHAR` | Tên nhân viên |
| `sex` | `ENUM('m', 'f')` | Giới tính, `'m'` là nam, `'f'` là nữ |
| `salary` | `INT` | Lương |

**Yêu cầu:** đổi mọi giá trị `'m'` thành `'f'` và mọi `'f'` thành `'m'`. Chỉ được dùng **một** câu `UPDATE`, không dùng `SELECT` và không tạo bảng tạm.

**Ví dụ:**

Bảng `Salary`:

| id | name | sex | salary |
| ---: | :--- | :--- | ---: |
| 1 | An | m | 2500 |
| 2 | Bình | f | 1500 |
| 3 | Chi | m | 5500 |
| 4 | Dũng | f | 500 |

Bảng `Salary` sau khi cập nhật:

| id | name | sex | salary |
| ---: | :--- | :--- | ---: |
| 1 | An | f | 2500 |
| 2 | Bình | m | 1500 |
| 3 | Chi | f | 5500 |
| 4 | Dũng | m | 500 |

## Đáp án

```sql
UPDATE Salary
SET sex = CASE
    WHEN sex = 'm' THEN 'f'
    ELSE 'm'
END;
```

## Giải thích

1. `UPDATE Salary SET sex = ...`: sửa cột `sex` của bảng `Salary`. Không có `WHERE` vì đề muốn đổi **mọi** dòng.
2. `CASE` quyết định giá trị mới cho từng dòng: đang là `'m'` thì thành `'f'`, còn lại thành `'m'`.
3. Mỗi dòng được đọc giá trị **cũ** rồi ghi giá trị mới **một lần**, nên không bị đổi qua đổi lại.

**Vì sao không tách thành hai câu `UPDATE`?**

```sql
UPDATE Salary SET sex = 'f' WHERE sex = 'm';   -- bây giờ mọi người đều là 'f'
UPDATE Salary SET sex = 'm' WHERE sex = 'f';   -- mọi người đều thành 'm'
```

Sau câu đầu tiên, không còn phân biệt được ai vốn là `'f'`, ai vừa được đổi. Kết quả là cả bảng thành `'m'`.

Áp vào ví dụ:

| Mã | Giới tính cũ | Nhánh được chọn | Giới tính mới |
| :---: | :---: | :--- | :---: |
| 1 | m | `WHEN sex = 'm'` | f |
| 2 | f | `ELSE` | m |
| 3 | m | `WHEN sex = 'm'` | f |
| 4 | f | `ELSE` | m |

**Lỗi hay gặp:**

- Quên `ELSE 'm'`: những người đang là `'f'` sẽ thành `NULL`.
- Chạy trên MySQL Workbench bị lỗi 1175: Workbench đang chặn câu `UPDATE` không có `WHERE`. Chạy `SET SQL_SAFE_UPDATES = 0;` trước. Trên LeetCode thì không gặp lỗi này.
- Chạy hai lần: mọi thứ đổi về như cũ.
