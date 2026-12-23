# 1873. Calculate Special Bonus

> **Mức độ:** Easy · **Kiến thức:** `CASE WHEN`, `MOD`, `NOT LIKE` · [Đề gốc trên LeetCode](https://leetcode.com/problems/calculate-special-bonus/)

## Đề bài

Bảng `Employees` lưu nhân viên của một công ty:

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `employee_id` | `INT` | Mã nhân viên, khóa chính |
| `name` | `VARCHAR` | Tên nhân viên |
| `salary` | `INT` | Lương |

Tiền thưởng được tính như sau:

- Nếu mã nhân viên là **số lẻ** và tên **không bắt đầu bằng chữ `M`** thì thưởng bằng 100% lương.
- Các trường hợp còn lại thì thưởng bằng 0.

**Yêu cầu:** in mã nhân viên và tiền thưởng (cột `bonus`), xếp theo mã nhân viên.

**Ví dụ:**

Bảng `Employees`:

| employee_id | name | salary |
| ---: | :--- | ---: |
| 2 | Minh | 3000 |
| 3 | Mai | 3800 |
| 7 | An | 7400 |
| 8 | Bình | 6100 |
| 9 | Kim | 7700 |

Kết quả cần in ra:

| employee_id | bonus |
| ---: | ---: |
| 2 | 0 |
| 3 | 0 |
| 7 | 7400 |
| 8 | 0 |
| 9 | 7700 |

## Đáp án

```sql
SELECT
    employee_id,
    CASE
        WHEN MOD(employee_id, 2) = 1 AND name NOT LIKE 'M%' THEN salary
        ELSE 0
    END AS bonus
FROM Employees
ORDER BY employee_id;
```

## Giải thích

1. `MOD(employee_id, 2) = 1`: mã chia 2 dư 1, tức là số lẻ.
2. `name NOT LIKE 'M%'`: `'M%'` là "chữ `M` rồi tới bất kỳ gì", thêm `NOT` thành "không bắt đầu bằng `M`".
3. Phải thỏa **cả hai** nên nối bằng `AND`. Thỏa thì thưởng là `salary`, không thì `ELSE 0`.
4. `ORDER BY employee_id`: xếp theo mã nhân viên.

**Vì sao không đưa điều kiện vào `WHERE`?** `WHERE` sẽ **bỏ hẳn** những người không được thưởng, trong khi đề muốn họ vẫn có mặt với số 0. Muốn giữ mọi dòng mà giá trị khác nhau tùy trường hợp thì dùng `CASE`.

Áp vào ví dụ:

| Mã | Tên | Mã lẻ? | Không bắt đầu bằng M? | Thưởng |
| :---: | :--- | :---: | :---: | ---: |
| 2 | Minh | Không | Không | 0 |
| 3 | Mai | Có | Không | 0 |
| 7 | An | Có | Có | 7400 |
| 8 | Bình | Không | Có | 0 |
| 9 | Kim | Có | Có | 7700 |

**Lỗi hay gặp:**

- Viết `NOT LIKE '%M%'`: Kim cũng mất thưởng, vì tên có chữ `m` ở cuối và MySQL mặc định không phân biệt hoa thường.
- Quên `ELSE 0`: người không được thưởng sẽ hiện `NULL` thay vì 0.
