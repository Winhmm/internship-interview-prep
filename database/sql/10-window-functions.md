# Bài 10: Tính toán trên từng nhóm mà không gộp dòng (Window Functions)

> **Database · SQL · Bài 10/16**
>
> "Lấy ba người lương cao nhất **mỗi phòng**." "Doanh thu tháng này tăng bao nhiêu so với tháng trước?" `GROUP BY` bó tay, vì nó gộp mất từng dòng. Window function trả lời được cả hai, và là phần được hỏi nhiều nhất trong các buổi phỏng vấn SQL.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt `GROUP BY` và window function
- [x] Xếp hạng với `ROW_NUMBER`, `RANK`, `DENSE_RANK`, và biết khi nào dùng cái nào
- [x] Lấy N dòng đứng đầu mỗi nhóm
- [x] So với dòng trước, dòng sau bằng `LAG`, `LEAD`
- [x] Tính lũy kế và trung bình trượt, tránh cái bẫy khung mặc định

**Bản đồ bài học:**

```mermaid
mindmap
  root((Window function))
    OVER
      PARTITION BY
      ORDER BY
      Khung dòng
    Xếp hạng
      ROW_NUMBER
      RANK
      DENSE_RANK
      NTILE
    So với dòng khác
      LAG và LEAD
      FIRST_VALUE
      LAST_VALUE
    Cộng dồn
      Lũy kế
      Trung bình trượt
      Tỷ trọng
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đọc `OVER (...)` thành tiếng: "tính trên **cửa sổ** gồm những dòng nào". Trả lời được câu đó là viết được cả câu lệnh.
> 2. Khi dạy, cho lớp đứng thành hàng theo chiều cao. Mỗi bạn tự nói hạng của mình. Không ai phải rời hàng: đó chính là khác biệt với `GROUP BY`.
> 3. Luôn chạy câu lệnh **chưa có** window function trước, nhìn từng dòng, rồi mới thêm cột tính toán.

> [!NOTE]
> **Kiến thức cần có trước:** [GROUP BY](./04-sorting-and-grouping.md), [Truy vấn con](./06-subqueries.md).
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB. Window function có từ MySQL 8.0. Bản 5.7 trở về trước không chạy được.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuẩn bị dữ liệu](#1-chuẩn-bị-dữ-liệu)
2. [OVER: mở một cửa sổ](#2-over-mở-một-cửa-sổ)
3. [Xếp hạng](#3-xếp-hạng)
4. [N dòng đứng đầu mỗi nhóm](#4-n-dòng-đứng-đầu-mỗi-nhóm)
5. [So với dòng trước, dòng sau](#5-so-với-dòng-trước-dòng-sau)
6. [Khung dòng: từ đâu tới đâu?](#6-khung-dòng-từ-đâu-tới-đâu)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Cuối kỳ, cô chủ nhiệm lớp 9A có hai việc.

Việc thứ nhất: báo cho hiệu trưởng **điểm trung bình** của từng tổ. Cô gom bài của tổ 1 lại, cộng, chia, ghi **một** con số. Rồi tổ 2, tổ 3. Ba mươi sáu bài kiểm tra thành ba dòng báo cáo. Tên từng bạn biến mất, và như vậy là đúng ý.

Việc thứ hai: ghi vào phiếu của **từng bạn** hạng trong tổ, và cách bạn đứng đầu tổ mấy điểm. Lần này cô không gom bài lại. Cô trải bài của cả tổ lên bàn, nhìn hết một lượt, rồi cầm **từng phiếu** lên viết: "hạng 2, kém bạn đầu tổ 0,5 điểm". Ba mươi sáu phiếu vẫn là ba mươi sáu phiếu, mỗi phiếu thêm một dòng chữ.

Khi viết phiếu cho Lan, ánh mắt cô chỉ lướt trên bài của **tổ Lan**. Phần bàn mà cô đang nhìn ấy chính là một **cửa sổ**.

![GROUP BY gộp nhiều bài thành một dòng, window function ghi thêm vào từng phiếu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/10-story.png)

Đối chiếu sang SQL:

- Việc thứ nhất là `GROUP BY`: nhiều dòng vào, **ít** dòng ra.
- Việc thứ hai là window function: bao nhiêu dòng vào, **bấy nhiêu** dòng ra, thêm cột mới.
- "Chỉ nhìn bài của tổ Lan" là `PARTITION BY`.
- "Xếp theo điểm từ cao xuống" là `ORDER BY` nằm **trong** `OVER`.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Window (cửa sổ)** | Những dòng được nhìn thấy khi tính cho một dòng | Phần bàn cô giáo đang nhìn |
| **Partition** | Cách chia dòng thành từng nhóm riêng | Chia theo tổ |
| **Frame (khung)** | Phần nhỏ hơn nữa trong nhóm: từ dòng nào tới dòng nào | "Chỉ tính từ đầu tới bài này" |
| **Lũy kế (running total)** | Cộng dồn từ đầu tới dòng hiện tại | Số tiền trong heo đất sau mỗi lần bỏ vào |
| **Trung bình trượt** | Trung bình của vài dòng gần nhất | Điểm trung bình ba bài gần đây |
| **Tie (đồng hạng)** | Hai dòng có giá trị xếp hạng bằng nhau | Hai bạn cùng 9 điểm |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4 | Viết được xếp hạng và lấy N dòng đầu mỗi nhóm |
| **Lần hai** | 5, 6 | So với dòng trước, cộng dồn, trung bình trượt |
| **Khi ôn phỏng vấn** | 7, 8 | Trả lời các câu hỏi khó về khung dòng và tốc độ |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuẩn bị dữ liệu

<details>
<summary><b>Bấm để mở script tạo dữ liệu</b> (chép toàn bộ và chạy một lần)</summary>

```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(30) NOT NULL,
    department VARCHAR(20) NOT NULL,
    salary INT NOT NULL                    -- nghìn đồng
);

INSERT INTO employees VALUES
    (1, 'An',    'IT',    30000), (2, 'Bình',  'IT',    25000),
    (3, 'Chi',   'IT',    25000), (4, 'Dũng',  'IT',    18000),
    (5, 'Hà',    'Sales', 22000), (6, 'Khoa',  'Sales', 20000),
    (7, 'Lan',   'Sales', 15000), (8, 'Minh',  'HR',    17000);

CREATE TABLE monthly_sales (
    month DATE PRIMARY KEY,
    revenue INT NOT NULL                   -- triệu đồng
);

INSERT INTO monthly_sales VALUES
    ('2026-01-01', 100), ('2026-02-01', 80), ('2026-03-01', 120),
    ('2026-04-01', 120), ('2026-05-01', 90), ('2026-06-01', 150);
```

</details>

| Bảng | Chứa gì |
| :--- | :--- |
| `employees` | 8 nhân viên, 3 phòng. Bình và Chi **cùng lương**, cố ý để thử đồng hạng |
| `monthly_sales` | Doanh thu 6 tháng, mỗi tháng một dòng |

---

## 2. OVER: mở một cửa sổ

Câu hỏi: lương của mỗi người so với **trung bình phòng** mình thì sao? Với `GROUP BY` chỉ ra được trung bình, tên người thì mất:

```sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department;
```

**Kết quả:**

```text
+------------+------------+
| department | avg_salary |
+------------+------------+
| IT         | 24500.0000 |
| Sales      | 19000.0000 |
| HR         | 17000.0000 |
+------------+------------+
3 rows in set
```

Thêm `OVER` vào sau hàm gộp, bỏ `GROUP BY`:

```sql
SELECT name, department, salary,
       ROUND(AVG(salary) OVER (PARTITION BY department)) AS dept_avg,
       ROUND(salary - AVG(salary) OVER (PARTITION BY department)) AS diff
FROM employees
ORDER BY department, salary DESC;
```

**Kết quả:**

```text
+------+------------+--------+----------+-------+
| name | department | salary | dept_avg | diff  |
+------+------------+--------+----------+-------+
| Minh | HR         |  17000 |    17000 |     0 |
| An   | IT         |  30000 |    24500 |  5500 |
| Bình | IT         |  25000 |    24500 |   500 |
| Chi  | IT         |  25000 |    24500 |   500 |
| Dũng | IT         |  18000 |    24500 | -6500 |
| Hà   | Sales      |  22000 |    19000 |  3000 |
| Khoa | Sales      |  20000 |    19000 |  1000 |
| Lan  | Sales      |  15000 |    19000 | -4000 |
+------+------------+--------+----------+-------+
8 rows in set
```

Tám người vẫn là tám dòng. Mỗi dòng "nhìn" được cả phòng mình để tính trung bình.

![Mỗi dòng giữ nguyên, PARTITION BY quyết định nó nhìn thấy những dòng nào](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/10-partition.png)

| Viết | Cửa sổ là |
| :--- | :--- |
| `OVER ()` | Toàn bộ kết quả |
| `OVER (PARTITION BY department)` | Những dòng cùng phòng |
| `OVER (ORDER BY salary)` | Từ dòng đầu tới dòng hiện tại (mục 6 nói kỹ) |

**Tỷ trọng** là ứng dụng rất hay gặp của `OVER ()` rỗng:

```sql
SELECT department, SUM(salary) AS total,
       ROUND(100 * SUM(salary) / SUM(SUM(salary)) OVER (), 1) AS percent
FROM employees
GROUP BY department;
```

**Kết quả:**

```text
+------------+-------+---------+
| department | total | percent |
+------------+-------+---------+
| IT         | 98000 |    57.0 |
| Sales      | 57000 |    33.1 |
| HR         | 17000 |     9.9 |
+------------+-------+---------+
3 rows in set
```

`SUM(SUM(salary)) OVER ()` nhìn lạ nhưng đọc từ trong ra: `GROUP BY` tính tổng từng phòng trước, rồi window function cộng ba tổng đó lại.

---

## 3. Xếp hạng

### 3.1. Ba hàm, ba cách xử lý đồng hạng

```sql
SELECT name, salary,
       ROW_NUMBER() OVER (ORDER BY salary DESC) AS rn,
       RANK()       OVER (ORDER BY salary DESC) AS rnk,
       DENSE_RANK() OVER (ORDER BY salary DESC) AS dense
FROM employees
WHERE department = 'IT';
```

**Kết quả:**

```text
+------+--------+----+-----+-------+
| name | salary | rn | rnk | dense |
+------+--------+----+-----+-------+
| An   |  30000 |  1 |   1 |     1 |
| Bình |  25000 |  2 |   2 |     2 |
| Chi  |  25000 |  3 |   2 |     2 |
| Dũng |  18000 |  4 |   4 |     3 |
+------+--------+----+-----+-------+
4 rows in set
```

Bình và Chi cùng 25 triệu:

| Hàm | Đồng hạng | Hạng tiếp theo | Dùng khi |
| :--- | :--- | :--- | :--- |
| `ROW_NUMBER` | Vẫn đánh số khác nhau | Tăng đều | Cần **đúng một** dòng, xóa dòng trùng, phân trang |
| `RANK` | Cùng hạng | **Nhảy số** | Xếp hạng thi đấu: hai huy chương bạc thì không có đồng |
| `DENSE_RANK` | Cùng hạng | Không nhảy | "Mức lương cao thứ hai", "ba mức giá cao nhất" |

> [!WARNING]
> **`ROW_NUMBER` với giá trị bằng nhau là ngẫu nhiên.** Hôm nay Bình đứng trước Chi, mai có thể ngược lại. Luôn thêm một cột **không trùng** vào cuối: `ORDER BY salary DESC, id`.

### 3.2. Chia thành các phần đều nhau

`NTILE(4)` chia danh sách thành bốn phần gần bằng nhau, hay dùng để tìm "nhóm 25% khách chi nhiều nhất":

```sql
SELECT name, salary, NTILE(4) OVER (ORDER BY salary DESC, id) AS quarter
FROM employees;
```

**Kết quả:**

```text
+------+--------+---------+
| name | salary | quarter |
+------+--------+---------+
| An   |  30000 |       1 |
| Bình |  25000 |       1 |
| Chi  |  25000 |       2 |
| Hà   |  22000 |       2 |
| Khoa |  20000 |       3 |
| Dũng |  18000 |       3 |
| Minh |  17000 |       4 |
| Lan  |  15000 |       4 |
+------+--------+---------+
8 rows in set
```

---

## 4. N dòng đứng đầu mỗi nhóm

Bài phỏng vấn kinh điển: hai mức lương cao nhất **mỗi phòng**. Cách tự nhiên nhất lại sai:

```sql
SELECT name, department, salary, DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS r
FROM employees
WHERE r <= 2;
```

**Lỗi:**

```text
ERROR 1054 (42S22): Unknown column 'r' in 'where clause'
```

`WHERE` chạy **trước** `SELECT`, lúc đó cột `r` chưa tồn tại. Thứ tự đầy đủ:

```text
FROM → WHERE → GROUP BY → HAVING → window function → SELECT → DISTINCT → ORDER BY → LIMIT
```

Vậy thì tính hạng trước, bọc lại, rồi lọc ở lớp ngoài:

```sql
WITH ranked AS (
    SELECT name, department, salary,
           DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS r
    FROM employees
)
SELECT department, name, salary, r
FROM ranked
WHERE r <= 2
ORDER BY department, r, name;
```

**Kết quả:**

```text
+------------+------+--------+---+
| department | name | salary | r |
+------------+------+--------+---+
| HR         | Minh |  17000 | 1 |
| IT         | An   |  30000 | 1 |
| IT         | Bình |  25000 | 2 |
| IT         | Chi  |  25000 | 2 |
| Sales      | Hà   |  22000 | 1 |
| Sales      | Khoa |  20000 | 2 |
+------------+------+--------+---+
6 rows in set
```

(`WITH` đặt tên cho một truy vấn con, học kỹ ở [bài 11](./11-common-table-expressions.md).) Phòng IT có **ba** người vì Bình và Chi cùng mức thứ hai. Đề bảo "hai **người**" chứ không phải "hai mức lương" thì đổi sang `ROW_NUMBER`. **Hỏi lại người ra đề** câu này là một điểm cộng.

> **Mẫu để nhớ:** đánh số trong `WITH`, lọc ở ngoài. Dùng được cho: đơn hàng mới nhất của mỗi khách, bình luận đầu tiên của mỗi bài, sản phẩm bán chạy nhất mỗi loại.

**Xóa dòng trùng, giữ lại một** cũng là mẫu này. Mỗi email chỉ giữ dòng có `id` nhỏ nhất:

```sql
DELETE FROM users
WHERE id IN (
    SELECT id FROM (
        SELECT id, ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn FROM users
    ) AS t
    WHERE rn > 1
);
```

---

## 5. So với dòng trước, dòng sau

### 5.1. LAG và LEAD

Doanh thu tháng này so với tháng trước:

```sql
SELECT month, revenue,
       LAG(revenue) OVER (ORDER BY month) AS prev,
       revenue - LAG(revenue) OVER (ORDER BY month) AS diff,
       ROUND(100 * (revenue / LAG(revenue) OVER (ORDER BY month) - 1), 1) AS percent
FROM monthly_sales;
```

**Kết quả:**

```text
+------------+---------+------+------+---------+
| month      | revenue | prev | diff | percent |
+------------+---------+------+------+---------+
| 2026-01-01 |     100 | NULL | NULL |    NULL |
| 2026-02-01 |      80 |  100 |  -20 |   -20.0 |
| 2026-03-01 |     120 |   80 |   40 |    50.0 |
| 2026-04-01 |     120 |  120 |    0 |     0.0 |
| 2026-05-01 |      90 |  120 |  -30 |   -25.0 |
| 2026-06-01 |     150 |   90 |   60 |    66.7 |
+------------+---------+------+------+---------+
6 rows in set
```

`LAG(cột, số bước, mặc định)`: `LAG(revenue, 12)` là cùng kỳ năm ngoái. `LAG(revenue, 1, 0)` cho 0 thay vì `NULL` ở dòng đầu. `LEAD` nhìn về phía sau.

> [!CAUTION]
> **`LAG` lấy dòng trước, không phải tháng trước.** Thiếu tháng 3 thì tháng 4 được so với tháng 2, và không ai báo cho bạn. Dữ liệu có thể thiếu ngày thì phải tạo đủ lịch trước ([bài 11, mục 4](./11-common-table-expressions.md)).

### 5.2. FIRST_VALUE và LAST_VALUE

Mỗi người kém người lương cao nhất phòng bao nhiêu?

```sql
SELECT department, name, salary,
       FIRST_VALUE(name) OVER w AS top_name,
       FIRST_VALUE(salary) OVER w - salary AS gap,
       LAST_VALUE(name) OVER w AS last_name
FROM employees
WINDOW w AS (PARTITION BY department ORDER BY salary DESC, id);
```

**Kết quả:**

```text
+------------+------+--------+----------+-------+-----------+
| department | name | salary | top_name | gap   | last_name |
+------------+------+--------+----------+-------+-----------+
| HR         | Minh |  17000 | Minh     |     0 | Minh      |
| IT         | An   |  30000 | An       |     0 | An        |
| IT         | Bình |  25000 | An       |  5000 | Bình      |
| IT         | Chi  |  25000 | An       |  5000 | Chi       |
| IT         | Dũng |  18000 | An       | 12000 | Dũng      |
| Sales      | Hà   |  22000 | Hà       |     0 | Hà        |
| Sales      | Khoa |  20000 | Hà       |  2000 | Khoa      |
| Sales      | Lan  |  15000 | Hà       |  7000 | Lan       |
+------------+------+--------+----------+-------+-----------+
8 rows in set
```

(`WINDOW w AS (...)` đặt tên cho cửa sổ để khỏi chép lại ba lần.)

`FIRST_VALUE` đúng. Còn `LAST_VALUE` thì **sai**: ai cũng là người cuối cùng của phòng mình? Lý do nằm ở mục 6.

---

## 6. Khung dòng: từ đâu tới đâu?

### 6.1. Lũy kế

```sql
SELECT month, revenue,
       SUM(revenue) OVER (ORDER BY month) AS running_total
FROM monthly_sales;
```

**Kết quả:**

```text
+------------+---------+---------------+
| month      | revenue | running_total |
+------------+---------+---------------+
| 2026-01-01 |     100 |           100 |
| 2026-02-01 |      80 |           180 |
| 2026-03-01 |     120 |           300 |
| 2026-04-01 |     120 |           420 |
| 2026-05-01 |      90 |           510 |
| 2026-06-01 |     150 |           660 |
+------------+---------+---------------+
6 rows in set
```

Chỉ thêm `ORDER BY` vào `OVER` mà `SUM` đổi từ "tổng tất cả" thành "tổng tới đây". Vì khi có `ORDER BY`, cửa sổ có thêm một **khung mặc định**: từ đầu nhóm **tới dòng hiện tại**.

Đó là lý do `LAST_VALUE` ở trên ra chính nó: khung dừng ở dòng hiện tại, dòng cuối của khung là chính nó. Phải nói rõ khung kéo tới hết:

```sql
SELECT name, salary,
       LAST_VALUE(name) OVER (ORDER BY salary DESC, id
                              ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS lowest
FROM employees
WHERE department = 'IT';
```

**Kết quả:**

```text
+------+--------+--------+
| name | salary | lowest |
+------+--------+--------+
| An   |  30000 | Dũng   |
| Bình |  25000 | Dũng   |
| Chi  |  25000 | Dũng   |
| Dũng |  18000 | Dũng   |
+------+--------+--------+
4 rows in set
```

![Khung mặc định dừng ở dòng hiện tại, khung ba dòng trượt theo, khung đầy đủ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/10-frame.png)

### 6.2. Trung bình trượt

```sql
SELECT month, revenue,
       ROUND(AVG(revenue) OVER (ORDER BY month ROWS BETWEEN 2 PRECEDING AND CURRENT ROW), 1) AS avg_3_months
FROM monthly_sales;
```

**Kết quả:**

```text
+------------+---------+--------------+
| month      | revenue | avg_3_months |
+------------+---------+--------------+
| 2026-01-01 |     100 |        100.0 |
| 2026-02-01 |      80 |         90.0 |
| 2026-03-01 |     120 |        100.0 |
| 2026-04-01 |     120 |        106.7 |
| 2026-05-01 |      90 |        110.0 |
| 2026-06-01 |     150 |        120.0 |
+------------+---------+--------------+
6 rows in set
```

Đường doanh thu nhảy lên xuống, đường trung bình ba tháng thì mượt hơn, dễ thấy xu hướng. Hai dòng đầu chưa đủ ba tháng, chỉ tính những gì đang có.

### 6.3. ROWS và RANGE khác nhau ở đâu?

Khung mặc định là `RANGE`, không phải `ROWS`. Khác nhau khi có giá trị **bằng nhau**:

```sql
SELECT name, salary,
       SUM(salary) OVER (ORDER BY salary DESC) AS by_range,
       SUM(salary) OVER (ORDER BY salary DESC ROWS UNBOUNDED PRECEDING) AS by_rows
FROM employees
WHERE department = 'IT';
```

**Kết quả:**

```text
+------+--------+----------+---------+
| name | salary | by_range | by_rows |
+------+--------+----------+---------+
| An   |  30000 |    30000 |   30000 |
| Bình |  25000 |    80000 |   55000 |
| Chi  |  25000 |    80000 |   80000 |
| Dũng |  18000 |    98000 |   98000 |
+------+--------+----------+---------+
4 rows in set
```

`RANGE` coi các dòng bằng nhau là **một khối**: Bình và Chi cùng nhận tổng của cả hai. `ROWS` đếm từng dòng một. Tính lũy kế thì gần như luôn muốn `ROWS`, hoặc sắp xếp theo cột không trùng.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Window function nhanh hay chậm?

Mỗi cửa sổ khác nhau thường cần một lần **sắp xếp**. Bảng triệu dòng mà không có index phù hợp thì chậm. Hai cách giúp: lọc bớt bằng `WHERE` **trước**, và dùng chung một `WINDOW` cho nhiều hàm.

So với truy vấn con phụ thuộc ([bài 6, mục 7](./06-subqueries.md#7-truy-vấn-con-phụ-thuộc-truy-vấn-cha)), window function gần như luôn nhanh hơn: đi qua dữ liệu một lượt thay vì mỗi dòng một câu hỏi.

### 7.2. Dùng window function trong WHERE, GROUP BY, HAVING được không?

Không. Chỉ dùng trong `SELECT` và `ORDER BY`. Cần lọc thì bọc lại như mục 4.

### 7.3. `PARTITION BY` ở đây có liên quan tới chia nhỏ bảng không?

Không. Chia bảng lớn thành nhiều phần trên đĩa cũng gọi là partition, học ở [bài riêng](../performance/05-partitioning.md). Trùng chữ, khác việc.

### 7.4. Đếm số giá trị khác nhau trong cửa sổ?

`COUNT(DISTINCT x) OVER (...)` **không** chạy được trong MySQL. Thay bằng `MAX` của `DENSE_RANK`, hoặc tính trước trong một `WITH`.

### 7.5. Máy cũ chạy MySQL 5.7 thì sao?

Truy vấn con phụ thuộc, hoặc tự nối bảng: đếm xem có bao nhiêu mức lương cao hơn mình. Dài và chậm hơn, nhưng ra cùng kết quả.

---

## 8. Đoán kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. Mấy dòng?

```sql
SELECT DISTINCT department, COUNT(*) OVER (PARTITION BY department) AS n FROM employees;
```

<details>
<summary><b>Xem đáp án</b></summary>

**3 dòng**: `IT 4`, `Sales 3`, `HR 1`. Window function cho 8 dòng, trong đó các dòng cùng phòng giống hệt nhau, rồi `DISTINCT` bỏ trùng. Đúng kết quả nhưng phí công, `GROUP BY` là đủ.

</details>

### 8.2. Hạng mấy?

Điểm thi: 9, 9, 8, 8, 8, 7. Bạn được 7 điểm có `RANK` và `DENSE_RANK` là bao nhiêu?

<details>
<summary><b>Xem đáp án</b></summary>

`RANK` là **6**: có năm người điểm cao hơn. `DENSE_RANK` là **3**: có hai **mức điểm** cao hơn.

</details>

### 8.3. Vì sao tổng không tăng?

```sql
SELECT day, amount, SUM(amount) OVER (PARTITION BY day ORDER BY day) AS total FROM payments;
```

Người viết muốn lũy kế theo ngày, nhưng tổng ngày nào cũng chỉ là của ngày đó.

<details>
<summary><b>Xem đáp án</b></summary>

`PARTITION BY day` chia mỗi ngày thành một cửa sổ riêng, sang ngày mới là tính lại từ đầu. Muốn cộng dồn qua các ngày thì bỏ `PARTITION BY`, chỉ giữ `ORDER BY day`.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `Unknown column 'r' in 'where clause'` | Lọc theo cột window ngay trong `WHERE` | Bọc bằng `WITH` rồi lọc ở ngoài |
| `You cannot use the window function ... in this context` | Đặt window function trong `WHERE` hoặc `HAVING` | Như trên |
| `LAST_VALUE` luôn ra chính dòng đó | Khung mặc định dừng ở dòng hiện tại | `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` |
| Kết quả `ROW_NUMBER` mỗi lần một khác | Có giá trị bằng nhau | Thêm cột không trùng vào `ORDER BY` |
| Lũy kế nhảy cục ở các dòng bằng nhau | Khung mặc định là `RANGE` | Ghi rõ `ROWS UNBOUNDED PRECEDING` |
| Tăng trưởng tháng bị sai | Thiếu tháng, `LAG` lấy nhầm | Tạo đủ lịch rồi `LEFT JOIN` |

---

## 10. Tóm tắt nhanh

- `GROUP BY` gộp dòng. Window function **giữ nguyên số dòng**, thêm cột.
- `PARTITION BY` chia nhóm, `ORDER BY` trong `OVER` sắp thứ tự, khung quyết định từ đâu tới đâu.
- `ROW_NUMBER` không trùng số, `RANK` nhảy số, `DENSE_RANK` không nhảy.
- N dòng đầu mỗi nhóm: đánh số trong `WITH`, lọc ở ngoài.
- `LAG`, `LEAD` để so với dòng trước, dòng sau.
- Có `ORDER BY` thì khung mặc định chỉ tới dòng hiện tại, và là `RANGE`.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Người lương cao nhất mỗi phòng

Mỗi phòng lấy **đúng một** người lương cao nhất. Bằng lương thì lấy người có `id` nhỏ hơn.

<details>
<summary><b>Gợi ý</b></summary>

"Đúng một" thì dùng hàm xếp hạng nào?

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
WITH t AS (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC, id) AS rn
    FROM employees
)
SELECT department, name, salary FROM t WHERE rn = 1;
```

**Kết quả:**

```text
+------------+------+--------+
| department | name | salary |
+------------+------+--------+
| HR         | Minh |  17000 |
| IT         | An   |  30000 |
| Sales      | Hà   |  22000 |
+------------+------+--------+
3 rows in set
```

</details>

### 11.2. Vừa: Tháng kỷ lục

Liệt kê những tháng có doanh thu **cao hơn mọi tháng trước đó**. Tháng đầu tiên cũng tính là kỷ lục.

<details>
<summary><b>Gợi ý</b></summary>

Cần "lớn nhất của các dòng **trước** dòng này". Khung có thể kết thúc ở `1 PRECEDING`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
WITH t AS (
    SELECT month, revenue,
           MAX(revenue) OVER (ORDER BY month ROWS BETWEEN UNBOUNDED PRECEDING AND 1 PRECEDING) AS best_before
    FROM monthly_sales
)
SELECT month, revenue, best_before
FROM t
WHERE best_before IS NULL OR revenue > best_before;
```

**Kết quả:**

```text
+------------+---------+-------------+
| month      | revenue | best_before |
+------------+---------+-------------+
| 2026-01-01 |     100 |        NULL |
| 2026-03-01 |     120 |         100 |
| 2026-06-01 |     150 |         120 |
+------------+---------+-------------+
3 rows in set
```

Tháng 4 bằng tháng 3 nên không phải kỷ lục. Tháng đầu có khung **rỗng** nên `best_before` là `NULL`, phải xét riêng: `150 > NULL` không phải là đúng.

</details>

### 11.3. Khó: Những tháng tăng liên tiếp

Tìm chuỗi **dài nhất** gồm các tháng liên tiếp có doanh thu **không giảm** so với tháng trước.

<details>
<summary><b>Gợi ý</b></summary>

Đánh dấu 1 ở những tháng **giảm** (bắt đầu một chuỗi mới). Cộng dồn các dấu đó, ta được số hiệu của chuỗi.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
WITH marked AS (
    SELECT month, revenue,
           CASE WHEN revenue < LAG(revenue) OVER (ORDER BY month) THEN 1 ELSE 0 END AS new_streak
    FROM monthly_sales
), numbered AS (
    SELECT month, SUM(new_streak) OVER (ORDER BY month) AS streak
    FROM marked
)
SELECT streak, MIN(month) AS from_month, MAX(month) AS to_month, COUNT(*) AS months
FROM numbered
GROUP BY streak
ORDER BY months DESC, from_month
LIMIT 1;
```

**Kết quả:**

```text
+--------+------------+------------+--------+
| streak | from_month | to_month   | months |
+--------+------------+------------+--------+
|      1 | 2026-02-01 | 2026-04-01 |      3 |
+--------+------------+------------+--------+
1 row in set
```

Kỹ thuật **đánh dấu rồi cộng dồn** này gọi là gaps and islands, dùng cho: chuỗi ngày đăng nhập liên tiếp, phiên truy cập, máy hỏng bao lâu. [Bài 15](./15-analytical-queries.md) có thêm nhiều ví dụ.

</details>

---

## 12. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Window function khác <code>GROUP BY</code> ở điểm nào?</summary>

`GROUP BY` gộp nhiều dòng thành một. Window function giữ nguyên số dòng và thêm cột tính toán.

</details>

<details>
<summary><b>Câu 2:</b> <code>OVER ()</code> rỗng nghĩa là gì?</summary>

Cửa sổ là toàn bộ các dòng của kết quả.

</details>

<details>
<summary><b>Câu 3:</b> <code>PARTITION BY</code> làm gì?</summary>

Chia các dòng thành nhóm, mỗi nhóm được tính riêng.

</details>

<details>
<summary><b>Câu 4:</b> Hàm gộp như <code>SUM</code>, <code>AVG</code> dùng làm window function được không?</summary>

Được, chỉ cần thêm `OVER (...)` phía sau.

</details>

<details>
<summary><b>Câu 5:</b> Window function chạy trước hay sau <code>WHERE</code>?</summary>

Sau `WHERE`, `GROUP BY`, `HAVING`, và trước `ORDER BY`, `LIMIT` của câu lệnh.

</details>

<details>
<summary><b>Câu 6:</b> Tính tỷ trọng của mỗi phòng trong tổng lương thế nào?</summary>

`SUM(salary) / SUM(SUM(salary)) OVER ()` kèm `GROUP BY department`.

</details>

### Xếp hạng

<details>
<summary><b>Câu 7:</b> <code>ROW_NUMBER</code>, <code>RANK</code>, <code>DENSE_RANK</code> khác nhau thế nào khi đồng hạng?</summary>

`ROW_NUMBER` vẫn đánh số khác nhau, `RANK` cùng hạng rồi nhảy số, `DENSE_RANK` cùng hạng không nhảy số.

</details>

<details>
<summary><b>Câu 8:</b> Lương 30, 25, 25, 18 thì <code>RANK</code> cho dãy nào?</summary>

1, 2, 2, 4.

</details>

<details>
<summary><b>Câu 9:</b> Cùng dãy đó, <code>DENSE_RANK</code> cho gì?</summary>

1, 2, 2, 3.

</details>

<details>
<summary><b>Câu 10:</b> "Mức lương cao thứ hai" nên dùng hàm nào?</summary>

`DENSE_RANK`, vì hỏi về **mức**, không phải về người.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao nên thêm <code>id</code> vào cuối <code>ORDER BY</code> của <code>ROW_NUMBER</code>?</summary>

Để các dòng bằng nhau có thứ tự cố định, kết quả không đổi giữa các lần chạy.

</details>

<details>
<summary><b>Câu 12:</b> <code>NTILE(4)</code> làm gì?</summary>

Chia các dòng thành bốn phần gần đều nhau và cho biết dòng thuộc phần nào.

</details>

### N dòng đầu mỗi nhóm

<details>
<summary><b>Câu 13:</b> Vì sao <code>WHERE rn &lt;= 3</code> ngay trong câu có <code>ROW_NUMBER</code> bị lỗi?</summary>

`WHERE` chạy trước khi `rn` được tính.

</details>

<details>
<summary><b>Câu 14:</b> Cách viết đúng?</summary>

Tính trong `WITH` hoặc truy vấn con, rồi lọc ở câu bên ngoài.

</details>

<details>
<summary><b>Câu 15:</b> Lấy đơn hàng mới nhất của mỗi khách thế nào?</summary>

`ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY created_at DESC, id DESC)` rồi lấy số 1.

</details>

<details>
<summary><b>Câu 16:</b> Xóa dòng trùng email, giữ dòng cũ nhất, dùng ý tưởng nào?</summary>

Đánh số theo `PARTITION BY email ORDER BY id`, xóa những dòng có số lớn hơn 1.

</details>

### Dòng trước, dòng sau

<details>
<summary><b>Câu 17:</b> <code>LAG(x)</code> trả về gì ở dòng đầu tiên?</summary>

`NULL`, trừ khi cho giá trị mặc định ở tham số thứ ba.

</details>

<details>
<summary><b>Câu 18:</b> So với cùng kỳ năm ngoái khi mỗi tháng một dòng, viết thế nào?</summary>

`LAG(revenue, 12) OVER (ORDER BY month)`.

</details>

<details>
<summary><b>Câu 19:</b> <code>LAG</code> có hiểu "tháng trước" không?</summary>

Không. Nó lấy **dòng** trước. Thiếu tháng thì so nhầm.

</details>

<details>
<summary><b>Câu 20:</b> <code>LEAD</code> khác <code>LAG</code> thế nào?</summary>

`LEAD` lấy dòng phía sau.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao <code>LAST_VALUE</code> hay ra chính dòng hiện tại?</summary>

Khung mặc định dừng ở dòng hiện tại nên dòng cuối của khung là chính nó.

</details>

### Khung

<details>
<summary><b>Câu 22:</b> Có <code>ORDER BY</code> trong <code>OVER</code> mà không ghi khung thì khung là gì?</summary>

Từ đầu nhóm tới dòng hiện tại, theo kiểu `RANGE`.

</details>

<details>
<summary><b>Câu 23:</b> <code>ROWS BETWEEN 2 PRECEDING AND CURRENT ROW</code> gồm mấy dòng?</summary>

Ba dòng: hai dòng trước và dòng hiện tại.

</details>

<details>
<summary><b>Câu 24:</b> <code>RANGE</code> khác <code>ROWS</code> khi nào?</summary>

Khi có giá trị bằng nhau: `RANGE` tính cả khối bằng nhau, `ROWS` tính từng dòng.

</details>

<details>
<summary><b>Câu 25:</b> Tính lũy kế nên dùng <code>ROWS</code> hay <code>RANGE</code>?</summary>

`ROWS`, để mỗi dòng cộng thêm đúng phần của nó.

</details>

<details>
<summary><b>Câu 26:</b> <code>WINDOW w AS (...)</code> dùng để làm gì?</summary>

Đặt tên cho cửa sổ, dùng lại cho nhiều hàm.

</details>

### Thực tế

<details>
<summary><b>Câu 27:</b> Window function dùng được ở những mệnh đề nào?</summary>

`SELECT` và `ORDER BY`.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao window function thường nhanh hơn truy vấn con phụ thuộc?</summary>

Nó đi qua dữ liệu một lượt, còn truy vấn con phụ thuộc phải chạy lại cho từng dòng.

</details>

<details>
<summary><b>Câu 29:</b> Ý tưởng tìm chuỗi liên tiếp (gaps and islands) là gì?</summary>

Đánh dấu chỗ bắt đầu chuỗi mới, rồi cộng dồn dấu để có số hiệu từng chuỗi.

</details>

<details>
<summary><b>Câu 30:</b> MySQL bản nào mới có window function?</summary>

Từ 8.0.

</details>

> [!TIP]
> **Muốn đi sâu hơn:** luyện với nhóm LeetCode [xếp hạng, N dòng đầu mỗi nhóm](../leetcode/ranking/0177-nth-highest-salary.md), [cộng dồn, trượt cửa sổ](../leetcode/window-aggregates/0585-investments-in-2016.md), [so với dòng trước, dòng sau](../leetcode/lag-and-lead/3580-find-consistently-improving-employees.md) và [dãy liên tiếp](../leetcode/consecutive-rows/0180-consecutive-numbers.md).

---

| [« Bài 9: ACID](./09-acid.md) | [Về đầu trang](#bài-10-tính-toán-trên-từng-nhóm-mà-không-gộp-dòng-window-functions) | [Bài 11: CTE »](./11-common-table-expressions.md) |
| :--- | :---: | ---: |
