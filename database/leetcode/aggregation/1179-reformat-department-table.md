# 1179. Reformat Department Table

> **Mức độ:** Easy · **Kiến thức:** Xoay bảng, `SUM` với `IF` · **Ôn lại:** [hàm tổng hợp](../../sql/03-functions-and-set-operations.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/reformat-department-table/)

## 1. Đề bài

### Bối cảnh

Bảng `Department` ghi doanh thu mỗi phòng mỗi tháng, **mỗi tháng một dòng**. Sếp muốn xem mỗi phòng **một dòng**, mỗi tháng **một cột**.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Mã phòng |
| `revenue` | `INT` | Doanh thu |
| `month` | `VARCHAR(3)` | `Jan`, `Feb`, ... `Dec`. Cùng với `id` là **khóa chính** |

### Yêu cầu

Xoay bảng thành `id, Jan_Revenue, Feb_Revenue, ..., Dec_Revenue`. Tháng không có dữ liệu thì `NULL`. (Dưới đây viết ba tháng đầu cho gọn, khi nộp thì viết đủ mười hai.)

### Ví dụ

**Bảng `Department`:**

| id | revenue | month |
| ---: | ---: | :--- |
| 1 | 7000 | Feb |
| 1 | 8000 | Jan |
| 1 | 6000 | Mar |
| 2 | 9000 | Jan |
| 3 | 10000 | Feb |

**Kết quả cần in ra:**

| id | Jan_Revenue | Feb_Revenue | Mar_Revenue |
| ---: | ---: | ---: | ---: |
| 1 | 8000 | 7000 | 6000 |
| 2 | 9000 | `NULL` | `NULL` |
| 3 | `NULL` | 10000 | `NULL` |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Department;
CREATE TABLE Department (id INT, revenue INT, month VARCHAR(3), PRIMARY KEY (id, month));

INSERT INTO Department VALUES (1, 8000, 'Jan'), (2, 9000, 'Jan'), (3, 10000, 'Feb'), (1, 7000, 'Feb'), (1, 6000, 'Mar');
```

</details>

## 2. Hiểu đề

Phòng 1 đang có ba dòng, cần dồn về **một** dòng: `GROUP BY id`. Còn mỗi cột tháng thì chỉ nhặt đúng dòng của tháng đó, các dòng khác coi như không có.

## 3. Đáp án

```sql
SELECT id,
       SUM(IF(month = 'Jan', revenue, NULL)) AS Jan_Revenue,
       SUM(IF(month = 'Feb', revenue, NULL)) AS Feb_Revenue,
       SUM(IF(month = 'Mar', revenue, NULL)) AS Mar_Revenue
FROM Department
GROUP BY id;
```

## 4. Giải thích đáp án

Trước khi gom, mỗi dòng chỉ có giá trị ở một cột:

| id | month | Jan | Feb | Mar |
| ---: | :--- | ---: | ---: | ---: |
| 1 | Jan | 8000 | `NULL` | `NULL` |
| 1 | Feb | `NULL` | 7000 | `NULL` |
| 1 | Mar | `NULL` | `NULL` | 6000 |
| 2 | Jan | 9000 | `NULL` | `NULL` |
| 3 | Feb | `NULL` | 10000 | `NULL` |

`SUM` bỏ qua `NULL`, nên mỗi cột còn đúng một số. Nhóm toàn `NULL` thì `SUM` ra `NULL`, đúng yêu cầu. Dùng `MAX` cũng được, vì mỗi ô chỉ có một giá trị.

MySQL không có lệnh `PIVOT`, nên phải viết tay từng cột. Số cột phải **biết trước**.

### Lỗi hay gặp

**1. Quên `SUM`.** Lỗi `ONLY_FULL_GROUP_BY`.

**2. Viết `IF(month = 'Jan', revenue, 0)`.** Tháng không có dữ liệu thành 0 thay vì `NULL`. Doanh thu bằng 0 và **chưa có số liệu** là hai chuyện khác nhau.
