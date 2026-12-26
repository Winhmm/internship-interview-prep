# 619. Biggest Single Number

> **Mức độ:** Easy · **Kiến thức:** `HAVING`, truy vấn con, `MAX` · **Ôn lại:** [HAVING](../../sql/04-sorting-and-grouping.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/biggest-single-number/)

## 1. Đề bài

### Bối cảnh

Bảng `MyNumbers` chỉ có một cột số, và các số **có thể lặp lại**.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `num` | `INT` | Một số nguyên |

### Yêu cầu

Tìm số **lớn nhất** trong các số chỉ xuất hiện **đúng một lần**. Không có số nào như vậy thì in `NULL`.

### Ví dụ

**Bảng `MyNumbers`:**

| num |
| ---: |
| 8 |
| 8 |
| 3 |
| 3 |
| 1 |
| 4 |
| 5 |
| 6 |

**Kết quả cần in ra:**

| num |
| ---: |
| 6 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS MyNumbers;
CREATE TABLE MyNumbers (num INT);

INSERT INTO MyNumbers VALUES (8), (8), (3), (3), (1), (4), (5), (6);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** mỗi dòng chỉ là một con số. Số 8 nằm ở hai dòng, nghĩa là nó xuất hiện hai lần.

Hai bước, không gộp được:

1. Lọc ra các số xuất hiện một lần: 1, 4, 5, 6.
2. Lấy số lớn nhất: 6.

Số 8 lớn hơn nhưng xuất hiện hai lần, bị loại từ bước 1.

## 3. Đáp án

```sql
SELECT MAX(num) AS num
FROM (
    SELECT num
    FROM MyNumbers
    GROUP BY num
    HAVING COUNT(*) = 1
) AS singles;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| Bảng con `singles` | Danh sách những số chỉ xuất hiện một lần |
| `GROUP BY num HAVING COUNT(*) = 1` | Gom các số giống nhau, giữ nhóm có đúng một dòng |
| `MAX(num)` | Số lớn nhất trong danh sách, hoặc `NULL` nếu danh sách rỗng |
| `AS singles` | Bảng con bắt buộc phải có tên |

Đọc thành lời: "Trong những số chỉ xuất hiện một lần, lấy số lớn nhất."

### Câu lệnh chạy từng bước

**Bước 1. Bảng con:** 8 dòng gom thành 6 nhóm.

**Bước 2. `HAVING`:** bỏ số 8 và số 3 vì xuất hiện hai lần, còn 1, 4, 5, 6.

**Bước 3. `MAX`:** lấy 6.

Bảng con `singles`:

| num |
| ---: |
| 1 |
| 4 |
| 5 |
| 6 |

`MAX` bên ngoài còn có một việc quan trọng: khi bảng con **rỗng**, nó trả về một dòng `NULL`, đúng như đề đòi.

### Lỗi hay gặp

**1. Dùng `ORDER BY num DESC LIMIT 1`.** Ra đúng khi có kết quả. Nhưng khi không có số nào, nó trả về **không dòng nào**, khác với một dòng `NULL`.

**2. Viết `MAX(num)` chung với `GROUP BY num HAVING COUNT(*) = 1`.** `MAX` tính **trong từng nhóm**, nên ra cả 4 số.

**3. Quên đặt tên bảng con.** Lỗi `Every derived table must have its own alias`.

