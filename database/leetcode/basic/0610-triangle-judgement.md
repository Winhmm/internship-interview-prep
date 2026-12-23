# 610. Triangle Judgement

> **Mức độ:** Easy · **Kiến thức:** `CASE WHEN` · [Đề gốc trên LeetCode](https://leetcode.com/problems/triangle-judgement/)

## Đề bài

Bảng `Triangle` lưu độ dài của ba đoạn thẳng trên mỗi dòng:

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `x` | `INT` | Độ dài đoạn thứ nhất |
| `y` | `INT` | Độ dài đoạn thứ hai |
| `z` | `INT` | Độ dài đoạn thứ ba |

Khóa chính là bộ ba `(x, y, z)`.

**Yêu cầu:** với mỗi dòng, cho biết ba đoạn thẳng có **ghép được thành tam giác** không. In thêm cột `triangle` với giá trị `Yes` hoặc `No`. Thứ tự kết quả tùy ý.

**Ví dụ:**

Bảng `Triangle`:

| x | y | z |
| ---: | ---: | ---: |
| 3 | 4 | 5 |
| 5 | 5 | 10 |
| 13 | 15 | 30 |
| 30 | 13 | 15 |

Kết quả cần in ra:

| x | y | z | triangle |
| ---: | ---: | ---: | :--- |
| 3 | 4 | 5 | Yes |
| 5 | 5 | 10 | No |
| 13 | 15 | 30 | No |
| 30 | 13 | 15 | No |

## Đáp án

```sql
SELECT
    x,
    y,
    z,
    CASE
        WHEN x + y > z AND x + z > y AND y + z > x THEN 'Yes'
        ELSE 'No'
    END AS triangle
FROM Triangle;
```

## Giải thích

**Kiến thức toán:** ba đoạn thẳng ghép được thành tam giác khi tổng hai đoạn **bất kỳ** luôn lớn hơn đoạn còn lại.

1. `CASE WHEN ... THEN ... ELSE ... END` giống `if ... else` trong lập trình: điều kiện đúng thì trả về `'Yes'`, còn lại trả về `'No'`.
2. "Bất kỳ" nghĩa là phải kiểm tra **cả ba** cặp, nối bằng `AND`.
3. `END AS triangle`: kết thúc `CASE` và đặt tên cho cột mới.

Bài này không có `WHERE`, vì đề muốn in mọi dòng, chỉ thêm một cột nhận xét.

Áp vào ví dụ:

| x, y, z | x + y > z | x + z > y | y + z > x | Kết luận |
| :--- | :---: | :---: | :---: | :---: |
| 3, 4, 5 | Đúng | Đúng | Đúng | `Yes` |
| 5, 5, 10 | Sai, 10 bằng 10 | Đúng | Đúng | `No` |
| 13, 15, 30 | Sai | Đúng | Đúng | `No` |
| 30, 13, 15 | Đúng | Đúng | Sai | `No` |

**Lỗi hay gặp:**

- Chỉ kiểm tra `x + y > z`: dòng `30, 13, 15` bị ghi nhầm là `Yes`.
- Dùng `>=` thay cho `>`: dòng `5, 5, 10` bị ghi nhầm là `Yes`. Khi tổng vừa bằng đoạn còn lại, ba đoạn nằm thẳng hàng.
- Quên chữ `END`: câu lệnh báo lỗi cú pháp.
