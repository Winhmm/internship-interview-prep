# 1741. Find Total Time Spent by Each Employee

> **Mức độ:** Easy · **Kiến thức:** `SUM` của một phép trừ, `GROUP BY` hai cột · **Ôn lại:** [GROUP BY](../../sql/04-sorting-and-grouping.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/find-total-time-spent-by-each-employee/)

## 1. Đề bài

### Bối cảnh

Cửa văn phòng có máy quẹt thẻ. Mỗi lần một người vào rồi ra được ghi thành một dòng. Giờ ghi bằng **số phút** tính từ nửa đêm (1 tới 1440). Trong một ngày có thể ra vào nhiều lần.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `emp_id` | `INT` | Mã nhân viên |
| `event_day` | `DATE` | Ngày |
| `in_time` | `INT` | Phút đi vào. Ba cột đầu cùng nhau là **khóa chính** |
| `out_time` | `INT` | Phút đi ra, luôn lớn hơn `in_time` |

### Yêu cầu

Tính **tổng số phút** ở văn phòng của mỗi người trong mỗi ngày. In ba cột `day`, `emp_id`, `total_time`.

### Ví dụ

**Bảng `Employees`:**

| emp_id | event_day | in_time | out_time |
| ---: | :--- | ---: | ---: |
| 1 | 2026-11-28 | 480 | 720 |
| 1 | 2026-11-28 | 780 | 1020 |
| 1 | 2026-12-03 | 540 | 600 |
| 2 | 2026-11-28 | 500 | 530 |

**Kết quả cần in ra:**

| day | emp_id | total_time |
| :--- | ---: | ---: |
| 2026-11-28 | 1 | 480 |
| 2026-12-03 | 1 | 60 |
| 2026-11-28 | 2 | 30 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Employees;
CREATE TABLE Employees (emp_id INT, event_day DATE, in_time INT, out_time INT, PRIMARY KEY (emp_id, event_day, in_time));

INSERT INTO Employees VALUES (1, '2026-11-28', 480, 720), (1, '2026-11-28', 780, 1020), (1, '2026-12-03', 540, 600), (2, '2026-11-28', 500, 530);
```

</details>

## 2. Hiểu đề

**Đọc một dòng trong bảng:** dòng `1, 2026-11-28, 480, 720` nghĩa là "ngày 28/11, nhân viên 1 vào lúc phút 480 (8 giờ sáng) và ra lúc phút 720 (12 giờ trưa)", tức là ở lại 240 phút.

Mỗi dòng là một **lượt** ở văn phòng, dài `out_time - in_time` phút. Một ngày có nhiều lượt thì cộng lại.

Nhân viên 1 ngày 28/11: (720 - 480) + (1020 - 780) = 240 + 240 = **480 phút**. Khoảng nghỉ trưa từ 720 tới 780 không được tính, và cách cộng này tự bỏ nó ra.

## 3. Đáp án

```sql
SELECT event_day AS day, emp_id, SUM(out_time - in_time) AS total_time
FROM Employees
GROUP BY event_day, emp_id;
```

## 4. Giải thích đáp án

### Từng phần trong câu lệnh

| Đoạn | Làm gì |
| :--- | :--- |
| `out_time - in_time` | Số phút của một lượt |
| `SUM(...)` | Cộng các lượt trong nhóm |
| `GROUP BY event_day, emp_id` | Mỗi người mỗi ngày là một nhóm |
| `event_day AS day` | Đổi tên cột đúng như đề đòi |

Đọc thành lời: "Với mỗi người mỗi ngày, cộng thời gian của từng lượt vào ra."

### Câu lệnh chạy từng bước

**Bước 1. `FROM Employees`:** 4 lượt ra vào.

**Bước 2. `GROUP BY`:** 3 nhóm.

**Bước 3. `SUM(out_time - in_time)`:** trừ từng dòng trước, rồi mới cộng.

| ngày | người | vào | ra | số phút |
| :--- | ---: | ---: | ---: | ---: |
| 2026-11-28 | 1 | 480 | 720 | 240 |
| 2026-11-28 | 1 | 780 | 1020 | 240 |
| 2026-11-28 | 2 | 500 | 530 | 30 |
| 2026-12-03 | 1 | 540 | 600 | 60 |

`SUM(out_time - in_time)` và `SUM(out_time) - SUM(in_time)` cho cùng kết quả. Cách nào cũng được.

### Lỗi hay gặp

**1. `MAX(out_time) - MIN(in_time)`.** Tính cả giờ nghỉ ở giữa. Nhân viên 1 ra 540 phút thay vì 480.

**2. Quên đổi tên thành `day`.** LeetCode chấm cả tên cột.

**3. Chỉ `GROUP BY emp_id`.** Các ngày bị cộng dồn vào nhau.
