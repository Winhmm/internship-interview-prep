# 1179. Reformat Department Table

> **Mức độ:** Easy · **Kiến thức:** Xoay bảng, `SUM` với `IF` · **Ôn lại:** [truy vấn báo cáo](../../sql/15-analytical-queries.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/reformat-department-table/)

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

Xoay bảng thành `id, Jan_Revenue, Feb_Revenue, ..., Dec_Revenue`. Tháng không có dữ liệu thì `NULL`.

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

| id | Jan_Revenue | Feb_Revenue | Mar_Revenue | Apr_Revenue | May_Revenue | Jun_Revenue | Jul_Revenue | Aug_Revenue | Sep_Revenue | Oct_Revenue | Nov_Revenue | Dec_Revenue |
| ---: | ---: | ---: | ---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 8000 | 7000 | 6000 | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` |
| 2 | 9000 | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` |
| 3 | `NULL` | 10000 | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` |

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

**Đọc một dòng trong bảng:** dòng `1, 7000, Feb` nghĩa là "phòng 1 có doanh thu 7000 trong tháng 2".

Phòng 1 đang có ba dòng, cần dồn về **một** dòng: `GROUP BY id`. Còn mỗi cột tháng thì chỉ nhặt đúng dòng của tháng đó, các dòng khác coi như không có.

## 3. Đáp án

```sql
SELECT id,
       SUM(IF(month = 'Jan', revenue, NULL)) AS Jan_Revenue,
       SUM(IF(month = 'Feb', revenue, NULL)) AS Feb_Revenue,
       SUM(IF(month = 'Mar', revenue, NULL)) AS Mar_Revenue,
       SUM(IF(month = 'Apr', revenue, NULL)) AS Apr_Revenue,
       SUM(IF(month = 'May', revenue, NULL)) AS May_Revenue,
       SUM(IF(month = 'Jun', revenue, NULL)) AS Jun_Revenue,
       SUM(IF(month = 'Jul', revenue, NULL)) AS Jul_Revenue,
       SUM(IF(month = 'Aug', revenue, NULL)) AS Aug_Revenue,
       SUM(IF(month = 'Sep', revenue, NULL)) AS Sep_Revenue,
       SUM(IF(month = 'Oct', revenue, NULL)) AS Oct_Revenue,
       SUM(IF(month = 'Nov', revenue, NULL)) AS Nov_Revenue,
       SUM(IF(month = 'Dec', revenue, NULL)) AS Dec_Revenue
FROM Department
GROUP BY id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `GROUP BY id` | Dồn mọi dòng của một phòng về một dòng |
| `IF(month = 'Jan', revenue, NULL)` | Dòng của tháng 1 thì lấy doanh thu, dòng tháng khác thì bỏ trống |
| `SUM(...)` | Cộng lại, bỏ qua các ô trống, nên còn đúng một số |
| `AS Jan_Revenue` | Tên cột theo đề. Mười một cột sau viết tương tự |

Đọc thành lời: "Với mỗi phòng, nhặt doanh thu của từng tháng đặt vào đúng cột của tháng đó."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Department`:** 5 dòng.

**Bước 2. `GROUP BY id`:** 3 nhóm, mỗi phòng một nhóm.

**Bước 3. Mười hai `SUM(IF(...))`:** mỗi biểu thức lo một cột.

**Bước 4. `SELECT`:** in 13 cột.

Trước khi gom, mỗi dòng chỉ có giá trị ở một cột. Xem ba tháng đầu:

| id | month | Jan | Feb | Mar |
| ---: | :--- | ---: | ---: | ---: |
| 1 | Jan | 8000 | `NULL` | `NULL` |
| 1 | Feb | `NULL` | 7000 | `NULL` |
| 1 | Mar | `NULL` | `NULL` | 6000 |
| 2 | Jan | 9000 | `NULL` | `NULL` |
| 3 | Feb | `NULL` | 10000 | `NULL` |

Nhóm toàn `NULL` thì `SUM` ra `NULL`, đúng yêu cầu. Dùng `MAX` thay `SUM` cũng được, vì mỗi ô chỉ có một giá trị.

MySQL không có lệnh `PIVOT`, nên phải viết tay từng cột. Số cột phải **biết trước**.

### Lỗi hay gặp

**1. Quên `SUM`.** Lỗi `ONLY_FULL_GROUP_BY`.

**2. Viết `IF(month = 'Jan', revenue, 0)`.** Tháng không có dữ liệu thành 0 thay vì `NULL`. Doanh thu bằng 0 và **chưa có số liệu** là hai chuyện khác nhau.
