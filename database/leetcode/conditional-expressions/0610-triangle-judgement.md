# 610. Triangle Judgement

> **Mức độ:** Easy · **Kiến thức:** `CASE WHEN`, `AND` · **Ôn lại:** [CASE, IF](../../sql/03-functions-and-set-operations.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/triangle-judgement/)

## 1. Đề bài

### Bối cảnh

Mỗi dòng trong bảng `Triangle` là độ dài của **ba đoạn thẳng**. Ta cần biết ba đoạn đó có ghép lại thành một hình tam giác được không.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `x` | `INT` (số nguyên) | Độ dài đoạn thứ nhất |
| `y` | `INT` | Độ dài đoạn thứ hai |
| `z` | `INT` | Độ dài đoạn thứ ba |

**Khóa chính** là cả bộ ba `(x, y, z)`: không có hai dòng nào giống nhau ở cả ba số.

### Yêu cầu

Với **mỗi dòng**, cho biết ba đoạn thẳng có ghép được thành tam giác không. In ba cột `x`, `y`, `z` và thêm một cột tên `triangle`, ghi `Yes` nếu được, `No` nếu không. In theo thứ tự nào cũng được.

### Ví dụ

**Dữ liệu trong bảng `Triangle`:**

| x | y | z |
| ---: | ---: | ---: |
| 3 | 4 | 5 |
| 5 | 5 | 10 |
| 13 | 15 | 30 |
| 30 | 13 | 15 |

**Kết quả cần in ra:**

| x | y | z | triangle |
| ---: | ---: | ---: | :--- |
| 3 | 4 | 5 | Yes |
| 5 | 5 | 10 | No |
| 13 | 15 | 30 | No |
| 30 | 13 | 15 | No |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Triangle;
CREATE TABLE Triangle (
    x INT,
    y INT,
    z INT,
    PRIMARY KEY (x, y, z)
);

INSERT INTO Triangle (x, y, z) VALUES
(3, 4, 5),
(5, 5, 10),
(13, 15, 30),
(30, 13, 15);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `3, 4, 5` nghĩa là "có ba đoạn thẳng dài 3, 4 và 5".

**Khi nào ghép được tam giác?** Hãy thử với ba chiếc que dài 13, 15 và 30. Đặt que 30 nằm ngang, hai que kia dựng ở hai đầu rồi ngả vào nhau. Vì 13 + 15 = 28, ngắn hơn 30, hai que **không chạm tới nhau**, không khép kín được.

Vậy quy tắc là: tổng hai đoạn **bất kỳ** phải **lớn hơn** đoạn còn lại. "Bất kỳ" nghĩa là phải thử đủ ba cách:

1. `x + y` có lớn hơn `z` không?
2. `x + z` có lớn hơn `y` không?
3. `y + z` có lớn hơn `x` không?

Cả ba đều "có" thì mới ghi `Yes`.

**Bài này khác những bài lọc dữ liệu ở chỗ nào?** Đề không bảo bỏ dòng nào. Mọi dòng đều được in ra, chỉ thêm một cột **nhận xét**. Vì vậy không dùng `WHERE`.

## 3. Đáp án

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

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Từ | Nghĩa |
| :--- | :--- |
| `SELECT x, y, z, ...` | In ba cột có sẵn, rồi thêm một cột tự tính |
| `CASE ... END` | Chọn giá trị tùy trường hợp. `CASE` mở đầu, `END` kết thúc |
| `WHEN ... THEN ...` | **Khi** điều kiện đúng **thì** lấy giá trị này |
| `ELSE` | Các trường hợp **còn lại** thì lấy giá trị này |
| `AND` | Và: **mọi** điều kiện phải đúng |
| `AS triangle` | Đặt tên cho cột mới là `triangle` |

Phần `CASE` đọc thành lời: "**Khi** cả ba tổng đều lớn hơn đoạn còn lại **thì** ghi Yes, **không thì** ghi No. Hết. Đặt tên cột này là triangle."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Triangle`:** mở bảng, có 4 dòng. Không có `WHERE` nên giữ cả 4.

**Bước 2. `CASE`:** với từng dòng, kiểm tra ba điều kiện:

| x, y, z | x + y > z | x + z > y | y + z > x | `triangle` |
| :--- | :--- | :--- | :--- | :---: |
| 3, 4, 5 | 7 > 5, đúng | 8 > 4, đúng | 9 > 3, đúng | `Yes` |
| 5, 5, 10 | 10 > 10, **sai** | 15 > 5, đúng | 15 > 5, đúng | `No` |
| 13, 15, 30 | 28 > 30, **sai** | 43 > 15, đúng | 45 > 13, đúng | `No` |
| 30, 13, 15 | 43 > 15, đúng | 45 > 13, đúng | 28 > 30, **sai** | `No` |

**Bước 3. `SELECT`:** in ba cột cũ và cột `triangle` vừa tính.

Cột `triangle` chỉ có trong **kết quả in ra**, bảng gốc không thay đổi.

### Lỗi hay gặp

**1. Chỉ kiểm tra `x + y > z`.** Dòng `30, 13, 15` bị ghi nhầm là `Yes`, vì đoạn dài nhất nằm ở cột `x`:

| x | y | z | triangle |
| ---: | ---: | ---: | :--- |
| 3 | 4 | 5 | Yes |
| 5 | 5 | 10 | No |
| 13 | 15 | 30 | No |
| 30 | 13 | 15 | Yes |

**2. Dùng `>=` thay cho `>`.** Dòng `5, 5, 10` bị ghi nhầm là `Yes`. Hai que 5 và 5 vừa đủ chạm nhau khi nằm thẳng trên que 10, thành một đường thẳng chứ không phải tam giác.

**3. Quên chữ `END`.** Câu lệnh báo lỗi cú pháp. Có `CASE` thì phải có `END`.
