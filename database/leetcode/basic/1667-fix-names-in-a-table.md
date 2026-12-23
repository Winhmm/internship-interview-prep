# 1667. Fix Names in a Table

> **Mức độ:** Easy · **Kiến thức:** `CONCAT`, `UPPER`, `LOWER`, `SUBSTRING` · [Đề gốc trên LeetCode](https://leetcode.com/problems/fix-names-in-a-table/)

## Đề bài

Bảng `Users` lưu người dùng. Tên chỉ gồm chữ cái, nhưng viết hoa viết thường lộn xộn:

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `user_id` | `INT` | Mã người dùng, khóa chính |
| `name` | `VARCHAR` | Tên người dùng |

**Yêu cầu:** sửa tên sao cho **chỉ chữ cái đầu viết hoa**, các chữ còn lại viết thường. Xếp theo `user_id`.

**Ví dụ:**

Bảng `Users`:

| user_id | name |
| ---: | :--- |
| 1 | aLice |
| 2 | bOB |
| 3 | CHI |

Kết quả cần in ra:

| user_id | name |
| ---: | :--- |
| 1 | Alice |
| 2 | Bob |
| 3 | Chi |

## Đáp án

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

## Giải thích

Ý tưởng: **cắt** tên làm hai phần, sửa từng phần, rồi **nối** lại.

1. `SUBSTRING(name, 1, 1)`: lấy 1 ký tự, bắt đầu từ vị trí 1. Trong SQL, vị trí đầu tiên là **1**, không phải 0 như Java.
2. `SUBSTRING(name, 2)`: lấy từ vị trí 2 tới hết, vì không ghi độ dài.
3. `UPPER(...)` đổi thành chữ hoa, `LOWER(...)` đổi thành chữ thường.
4. `CONCAT(a, b)`: nối hai phần lại.
5. `AS name`: đặt tên cột kết quả là `name` như đề yêu cầu.

Áp vào ví dụ:

| Tên gốc | Chữ đầu, viết hoa | Phần còn lại, viết thường | Kết quả |
| :--- | :---: | :--- | :--- |
| `aLice` | `A` | `lice` | `Alice` |
| `bOB` | `B` | `ob` | `Bob` |
| `CHI` | `C` | `hi` | `Chi` |

**Lỗi hay gặp:**

- Viết `SUBSTRING(name, 0, 1)`: trả về chuỗi rỗng, tên bị mất chữ đầu.
- Quên `LOWER`: `bOB` thành `BOB`.
- Nối bằng dấu `+`: trong MySQL, `+` là phép cộng số, phải dùng `CONCAT`.
