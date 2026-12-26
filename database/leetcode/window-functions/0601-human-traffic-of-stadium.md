# 601. Human Traffic of Stadium

> **Mức độ:** Hard · **Kiến thức:** `ROW_NUMBER`, tìm dãy liên tiếp · **Ôn lại:** [window function](../../sql/10-window-functions.md) · [Đề gốc trên LeetCode](https://leetcode.com/problems/human-traffic-of-stadium/)

## 1. Đề bài

### Bối cảnh

Sân vận động ghi số khách mỗi lần mở cửa, `id` và ngày cùng tăng dần. Không phải ngày nào cũng mở.

### Bảng dữ liệu

| Cột | Kiểu dữ liệu | Ý nghĩa |
| :--- | :--- | :--- |
| `id` | `INT` | Số thứ tự |
| `visit_date` | `DATE` | Ngày, không trùng nhau |
| `people` | `INT` | Số khách |

### Yêu cầu

In mọi dòng thuộc một dãy có **từ 3 `id` liên tiếp trở lên**, dòng nào cũng có **từ 100 khách**. Xếp theo ngày.

### Ví dụ

**Bảng `Stadium`:**

| id | visit_date | people |
| ---: | :--- | ---: |
| 1 | 2026-01-01 | 10 |
| 2 | 2026-01-02 | 109 |
| 3 | 2026-01-03 | 150 |
| 4 | 2026-01-04 | 99 |
| 5 | 2026-01-05 | 145 |
| 6 | 2026-01-06 | 1455 |
| 7 | 2026-01-07 | 199 |
| 8 | 2026-01-09 | 188 |

**Kết quả cần in ra:**

| id | visit_date | people |
| ---: | :--- | ---: |
| 5 | 2026-01-05 | 145 |
| 6 | 2026-01-06 | 1455 |
| 7 | 2026-01-07 | 199 |
| 8 | 2026-01-09 | 188 |

<details>
<summary><b>Script tạo bảng để chạy thử</b></summary>

```sql
CREATE DATABASE IF NOT EXISTS leetcode;
USE leetcode;

DROP TABLE IF EXISTS Stadium;
CREATE TABLE Stadium (id INT, visit_date DATE PRIMARY KEY, people INT);

INSERT INTO Stadium VALUES (1, '2026-01-01', 10), (2, '2026-01-02', 109), (3, '2026-01-03', 150), (4, '2026-01-04', 99), (5, '2026-01-05', 145), (6, '2026-01-06', 1455), (7, '2026-01-07', 199), (8, '2026-01-09', 188);
```

</details>

## 2. Hiểu đề

Bỏ các dòng dưới 100 khách, còn `id`: 2, 3, 5, 6, 7, 8. Mắt thường thấy ngay hai dãy: (2, 3) và (5, 6, 7, 8). Làm sao cho SQL thấy?

**Mẹo đảo và biển:** đánh số lại từ 1 cho các dòng còn lại, rồi lấy `id` **trừ** số đó. Trong một dãy liên tiếp, cả hai cùng tăng 1 nên **hiệu không đổi**.

## 3. Đáp án

```sql
WITH busy AS (
    SELECT id, visit_date, people,
           id - ROW_NUMBER() OVER (ORDER BY id) AS grp
    FROM Stadium
    WHERE people >= 100
)
SELECT id, visit_date, people
FROM busy
WHERE grp IN (SELECT grp FROM busy GROUP BY grp HAVING COUNT(*) >= 3)
ORDER BY visit_date;
```

## 4. Giải thích đáp án

| id | people | số mới | grp |
| ---: | ---: | ---: | ---: |
| 2 | 109 | 1 | 1 |
| 3 | 150 | 2 | 1 |
| 5 | 145 | 3 | 2 |
| 6 | 1455 | 4 | 2 |
| 7 | 199 | 5 | 2 |
| 8 | 188 | 6 | 2 |

Nhóm 1 có 2 dòng, loại. Nhóm 2 có 4 dòng, giữ.

Mẹo này được giải thích kỹ hơn ở bài [truy vấn báo cáo](../../sql/15-analytical-queries.md). Nó dùng được cho mọi câu kiểu "bao nhiêu ngày **liên tiếp**".

### Lỗi hay gặp

**1. Lọc sau khi đánh số.** Phải bỏ dòng dưới 100 khách **trước**, trong `WHERE` của bước đầu. Đánh số cả bảng thì `id` trừ số thứ tự luôn bằng 0.

**2. Dựa vào ngày.** Đề nói `id` liên tiếp. Ngày 7/1 và 9/1 cách nhau hai ngày nhưng `id` 7 và 8 vẫn liền nhau.

**3. Nối bảng ba lần như [bài 180](../advanced-select/0180-consecutive-numbers.md).** Làm được, nhưng phải xét dòng hiện tại là đầu, giữa, hay cuối của bộ ba, rất dễ sót.
