# 626. Exchange Seats

> **Mức độ:** Medium · **Kiến thức:** `CASE`, `MOD`, truy vấn con · **Ôn lại:** [truy vấn con](../../sql/06-subqueries.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/exchange-seats/)

## 1. Đề bài

### Bối cảnh

Lớp học có dãy ghế đánh số liên tục từ 1. Cô giáo muốn **đổi chỗ từng cặp** ngồi cạnh nhau: 1 với 2, 3 với 4...

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Số ghế, **khóa chính**, liên tục từ 1 |
| `student` | `VARCHAR` | Tên học sinh |

### Yêu cầu

In danh sách sau khi đổi chỗ, xếp theo số ghế. Nếu số học sinh **lẻ** thì người cuối ngồi yên.

### Ví dụ

**Bảng `Seat`:**

| id | student |
| ---: | :--- |
| 1 | An |
| 2 | Bình |
| 3 | Chi |
| 4 | Dũng |
| 5 | Em |

**Kết quả cần in ra:**

| id | student |
| ---: | :--- |
| 1 | Bình |
| 2 | An |
| 3 | Dũng |
| 4 | Chi |
| 5 | Em |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Seat;
CREATE TABLE Seat (id INT PRIMARY KEY, student VARCHAR(30));

INSERT INTO Seat VALUES (1, 'An'), (2, 'Bình'), (3, 'Chi'), (4, 'Dũng'), (5, 'Em');
```

</details>

## 2. Hiểu đề

Thay vì đổi **tên**, hãy đổi **số ghế**: cho mỗi người một số ghế mới rồi xếp lại.

| Ghế hiện tại | Ghế mới |
| :--- | :--- |
| Chẵn | Lùi 1 |
| Lẻ | Tiến 1 |
| Lẻ **và** là ghế cuối | Giữ nguyên |

## 3. Đáp án

```sql
SELECT CASE
           WHEN MOD(id, 2) = 0 THEN id - 1
           WHEN id = (SELECT MAX(id) FROM Seat) THEN id
           ELSE id + 1
       END AS id,
       student
FROM Seat
ORDER BY id;
```

## 4. Giải thích đáp án

| học sinh | ghế cũ | nhánh | ghế mới |
| :--- | ---: | :--- | ---: |
| An | 1 | Lẻ, tiến 1 | 2 |
| Bình | 2 | Chẵn, lùi 1 | 1 |
| Chi | 3 | Lẻ, tiến 1 | 4 |
| Dũng | 4 | Chẵn, lùi 1 | 3 |
| Em | 5 | Lẻ, ghế cuối | 5 |

`ORDER BY id` ở đây xếp theo `id` **mới**: khi tên cột kết quả trùng tên cột của bảng, `ORDER BY` ưu tiên cột **kết quả**.

### Lỗi hay gặp

**1. Quên người cuối.** Em được chuyển sang ghế 6, không tồn tại.

**2. Kiểm tra ghế cuối trước, không xét lẻ.** Khi số học sinh **chẵn**, ghế cuối là ghế chẵn và vẫn phải đổi. Ở đáp án, nhánh chẵn đứng trước nên không bị sai.
