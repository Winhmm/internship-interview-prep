# Bài 11: Chia câu truy vấn thành từng bước (Common Table Expressions)

> **Database · SQL · Bài 11/16**
>
> Một câu SQL lồng bốn tầng ngoặc: viết xong hôm nay, tuần sau chính bạn đọc cũng không hiểu. CTE cho bạn đặt tên từng bước và đọc từ trên xuống. Thêm một chữ `RECURSIVE`, nó còn đi được trên cây: sơ đồ công ty, danh mục nhiều cấp, bình luận lồng nhau.

**Sau bài này bạn sẽ nắm được:**

- [x] Viết lại truy vấn lồng nhau thành từng bước có tên
- [x] Dùng một bước nhiều lần mà không chép lại
- [x] Tạo dãy số, dãy ngày bằng CTE đệ quy, lấp những ngày bị thiếu
- [x] Đi trên cây: cấp dưới, cấp trên, đường đi từ gốc
- [x] Tránh lặp vô tận, và biết khi nào CTE làm chậm

**Bản đồ bài học:**

```mermaid
mindmap
  root((CTE))
    WITH
      Đặt tên từng bước
      Nhiều bước nối nhau
      Dùng lại
    RECURSIVE
      Điểm xuất phát
      Bước lặp
      Điều kiện dừng
    Ứng dụng
      Dãy ngày
      Sơ đồ công ty
      Danh mục nhiều cấp
    Cẩn thận
      Vòng lặp
      Tốc độ
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Lấy một câu truy vấn con cũ của bạn, viết lại bằng `WITH`. So hai bản, bản nào đọc được mà không cần đếm ngoặc?
> 2. Với CTE đệ quy, **vẽ từng vòng ra giấy**: vòng 0 có dòng nào, vòng 1 thêm dòng nào. Đừng cố hình dung trong đầu.
> 3. Khi dạy, dùng chính sơ đồ lớp học: lớp trưởng, tổ trưởng, tổ viên.

> [!NOTE]
> **Kiến thức cần có trước:** [Truy vấn con](./06-subqueries.md), [JOIN](./05-joins.md), [Window function](./10-window-functions.md).
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB. CTE có từ MySQL 8.0.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuẩn bị dữ liệu](#1-chuẩn-bị-dữ-liệu)
2. [WITH: đặt tên cho từng bước](#2-with-đặt-tên-cho-từng-bước)
3. [CTE, truy vấn con, view, bảng tạm: chọn cái nào?](#3-cte-truy-vấn-con-view-bảng-tạm-chọn-cái-nào)
4. [Đệ quy: tự sinh ra dòng](#4-đệ-quy-tự-sinh-ra-dòng)
5. [Đi trên cây](#5-đi-trên-cây)
6. [Khi cây có vòng lặp](#6-khi-cây-có-vòng-lặp)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bà ngoại dạy Lan nấu bún bò. Lần đầu, bà nói một hơi: "Lấy cái nước mà con đã hầm từ xương đã chần bằng nước sôi có bỏ gừng đập dập đã nướng, chan vào...". Lan nghe tới giữa câu là quên đầu câu.

Lần sau, bà ghi ra giấy:

1. **Gừng nướng**: nướng gừng, đập dập.
2. **Xương sạch**: chần xương với *gừng nướng*.
3. **Nước dùng**: hầm *xương sạch* bốn tiếng.
4. Chan *nước dùng* vào bún.

Cùng một món, cùng từng ấy việc. Nhưng mỗi bước có **tên**, và bước sau gọi tên bước trước.

Hôm khác, Lan hỏi: "Trong họ mình, ai là con cháu của cụ Tư?" Bà không có sẵn câu trả lời, nhưng có **cách làm**: viết tên cụ Tư ra giấy. Tìm con của những người vừa viết, viết thêm vào. Lại tìm con của những người **vừa thêm**. Làm tới khi không còn ai mới. Bốn đời, bốn lượt, xong.

![Công thức có tên từng bước, và cách tìm con cháu từng đời một](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/11-story.png)

Đối chiếu sang SQL:

- Tờ công thức có tên từng bước là `WITH ... AS (...)`.
- Cách tìm con cháu là `WITH RECURSIVE`: một **điểm xuất phát**, một **bước lặp**, và dừng khi **không có thêm dòng nào mới**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **CTE** | Kết quả tạm có tên, chỉ sống trong một câu lệnh | Một bước trong công thức nấu ăn |
| **Đệ quy (recursive)** | Dùng kết quả vừa có để tìm tiếp | Tìm con của những người vừa viết ra |
| **Anchor (phần neo)** | Dòng xuất phát của đệ quy | Tên cụ Tư |
| **Adjacency list** | Cách lưu cây: mỗi dòng ghi cha của nó | Mỗi người nhớ tên bố mình |
| **Vòng lặp (cycle)** | A là cha của B, B lại là cha của A | Gia phả ghi nhầm |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Viết truy vấn thành từng bước có tên |
| **Lần hai** | 4, 5 | Tạo dãy ngày, đi trên cây nhiều cấp |
| **Khi ôn phỏng vấn** | 6, 7 | Chống lặp vô tận, trả lời câu hỏi về tốc độ |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuẩn bị dữ liệu

<details>
<summary><b>Bấm để mở script tạo dữ liệu</b> (chép toàn bộ và chạy một lần)</summary>

```sql
CREATE TABLE staff (
    id INT PRIMARY KEY,
    name VARCHAR(20) NOT NULL,
    title VARCHAR(30) NOT NULL,
    manager_id INT NULL,
    CONSTRAINT fk_staff_manager FOREIGN KEY (manager_id) REFERENCES staff (id)
);

INSERT INTO staff VALUES
    (1, 'Vũ',   'Giám đốc',       NULL),
    (2, 'An',   'Trưởng phòng IT', 1),
    (3, 'Hà',   'Trưởng phòng KD', 1),
    (4, 'Bình', 'Lập trình viên',  2),
    (5, 'Chi',  'Lập trình viên',  2),
    (6, 'Lan',  'Bán hàng',        3),
    (7, 'Dũng', 'Thực tập sinh',   4);

CREATE TABLE orders (
    id INT PRIMARY KEY AUTO_INCREMENT,
    customer VARCHAR(20) NOT NULL,
    order_date DATE NOT NULL,
    amount INT NOT NULL                    -- nghìn đồng
);

INSERT INTO orders (customer, order_date, amount) VALUES
    ('Mai', '2026-06-01', 500), ('Mai', '2026-06-01', 300), ('Tú', '2026-06-02', 900),
    ('Mai', '2026-06-04', 700), ('Tú', '2026-06-04', 100), ('Nga', '2026-06-06', 400);
```

</details>

| Bảng | Chứa gì |
| :--- | :--- |
| `staff` | 7 người, cột `manager_id` trỏ tới sếp trực tiếp. Giám đốc không có sếp |
| `orders` | 6 đơn hàng. Ngày 3 và ngày 5 **không có đơn nào** |

---

## 2. WITH: đặt tên cho từng bước

Khách nào chi nhiều hơn **mức chi trung bình của một khách**? Viết bằng truy vấn con:

```sql
SELECT customer, total
FROM (SELECT customer, SUM(amount) AS total FROM orders GROUP BY customer) AS a
WHERE total > (SELECT AVG(total) FROM (SELECT customer, SUM(amount) AS total FROM orders GROUP BY customer) AS b);
```

Phải đọc từ trong ra ngoài, và phần tính tổng bị **chép hai lần**. Với `WITH`:

```sql
WITH customer_total AS (
    SELECT customer, SUM(amount) AS total
    FROM orders
    GROUP BY customer
), average AS (
    SELECT AVG(total) AS avg_total
    FROM customer_total                    -- dùng bước ở trên
)
SELECT c.customer, c.total, a.avg_total
FROM customer_total AS c
JOIN average AS a ON c.total > a.avg_total;
```

**Kết quả:**

```text
+----------+-------+-----------+
| customer | total | avg_total |
+----------+-------+-----------+
| Mai      |  1500 |  966.6667 |
| Tú       |  1000 |  966.6667 |
+----------+-------+-----------+
2 rows in set
```

- Mỗi bước là một bảng tạm có tên, chỉ tồn tại trong câu lệnh này.
- Bước sau dùng được bước trước. Không dùng được theo chiều ngược lại.
- Chỉ có **một** chữ `WITH`, các bước ngăn nhau bằng dấu phẩy.

> **Mẹo tìm lỗi:** kết quả cuối sai thì đổi câu `SELECT` cuối thành `SELECT * FROM customer_total` để xem từng bước ra gì. Truy vấn lồng nhau không cho bạn làm vậy.

`WITH` cũng đứng trước `UPDATE` và `DELETE` được. Với `INSERT` thì đặt ngay trước phần `SELECT`:

```sql
CREATE TABLE vip (customer VARCHAR(20) PRIMARY KEY, total INT);

INSERT INTO vip
WITH t AS (SELECT customer, SUM(amount) AS total FROM orders GROUP BY customer)
SELECT customer, total FROM t WHERE total >= 1000;

SELECT * FROM vip;
```

**Kết quả:**

```text
Query OK, 2 rows affected

+----------+-------+
| customer | total |
+----------+-------+
| Mai      |  1500 |
| Tú       |  1000 |
+----------+-------+
2 rows in set
```

---

## 3. CTE, truy vấn con, view, bảng tạm: chọn cái nào?

| | Sống bao lâu | Dùng lại được | Hợp với |
| :--- | :--- | :--- | :--- |
| Truy vấn con | Trong câu lệnh | Không | Một chỗ, ngắn |
| **CTE** | Trong câu lệnh | Nhiều lần trong **câu đó** | Truy vấn nhiều bước, đệ quy |
| [View](./12-views.md) | Mãi mãi, tới khi xóa | Mọi câu lệnh, mọi người | Câu hỏi nhiều nơi cùng cần |
| Bảng tạm (`CREATE TEMPORARY TABLE`) | Tới khi đóng kết nối | Nhiều câu lệnh, đánh index được | Dữ liệu trung gian lớn, dùng nhiều lần |

---

## 4. Đệ quy: tự sinh ra dòng

### 4.1. Đếm từ 1 tới 5

```sql
WITH RECURSIVE counter AS (
    SELECT 1 AS n                          -- phần neo: vòng 0
    UNION ALL
    SELECT n + 1 FROM counter WHERE n < 5  -- bước lặp: dùng dòng của vòng trước
)
SELECT n FROM counter;
```

**Kết quả:**

```text
+---+
| n |
+---+
| 1 |
| 2 |
| 3 |
| 4 |
| 5 |
+---+
5 rows in set
```

| Vòng | Dòng vào | Dòng mới |
| :---: | :--- | :--- |
| 0 | không có | 1 |
| 1 | 1 | 2 |
| 2 | 2 | 3 |
| ... | | |
| 5 | 5 | không có, vì `5 < 5` sai. **Dừng** |

Mỗi vòng chỉ nhìn thấy dòng **vừa sinh ra ở vòng trước**, không phải tất cả.

### 4.2. Lấp những ngày không có đơn

Báo cáo theo ngày với `GROUP BY` sẽ thiếu ngày 3 và ngày 5, vì không có đơn thì không có dòng để gom. Tạo đủ lịch trước rồi `LEFT JOIN`:

```sql
WITH RECURSIVE calendar AS (
    SELECT DATE('2026-06-01') AS day
    UNION ALL
    SELECT day + INTERVAL 1 DAY FROM calendar WHERE day < '2026-06-06'
)
SELECT c.day, COUNT(o.id) AS orders, COALESCE(SUM(o.amount), 0) AS revenue
FROM calendar AS c
LEFT JOIN orders AS o ON o.order_date = c.day
GROUP BY c.day
ORDER BY c.day;
```

**Kết quả:**

```text
+------------+--------+---------+
| day        | orders | revenue |
+------------+--------+---------+
| 2026-06-01 |      2 |     800 |
| 2026-06-02 |      1 |     900 |
| 2026-06-03 |      0 |       0 |
| 2026-06-04 |      2 |     800 |
| 2026-06-05 |      0 |       0 |
| 2026-06-06 |      1 |     400 |
+------------+--------+---------+
6 rows in set
```

Đây là cách dùng CTE đệ quy hay gặp nhất trong công việc. Đếm `COUNT(o.id)`, không phải `COUNT(*)`: ngày trống vẫn có một dòng từ `calendar`.

---

## 5. Đi trên cây

### 5.1. Mọi cấp dưới của một người

`JOIN` thường chỉ đi được số tầng **cố định**. Công ty có mấy tầng thì không biết trước:

```sql
WITH RECURSIVE team AS (
    SELECT id, name, title, 0 AS level
    FROM staff
    WHERE name = 'An'                                   -- bắt đầu từ An
    UNION ALL
    SELECT s.id, s.name, s.title, t.level + 1
    FROM staff AS s
    JOIN team AS t ON s.manager_id = t.id               -- người có sếp là người vừa tìm được
)
SELECT * FROM team;
```

**Kết quả:**

```text
+----+------+-----------------+-------+
| id | name | title           | level |
+----+------+-----------------+-------+
|  2 | An   | Trưởng phòng IT |     0 |
|  4 | Bình | Lập trình viên  |     1 |
|  5 | Chi  | Lập trình viên  |     1 |
|  7 | Dũng | Thực tập sinh   |     2 |
+----+------+-----------------+-------+
4 rows in set
```

![Vòng 0 là An, vòng 1 là Bình và Chi, vòng 2 là Dũng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/11-tree.png)

### 5.2. Đi ngược lên

Đổi chiều điều kiện nối: tìm **sếp** của người vừa tìm được.

```sql
WITH RECURSIVE chain AS (
    SELECT id, name, title, manager_id FROM staff WHERE name = 'Dũng'
    UNION ALL
    SELECT s.id, s.name, s.title, s.manager_id
    FROM staff AS s
    JOIN chain AS c ON s.id = c.manager_id
)
SELECT name, title FROM chain;
```

**Kết quả:**

```text
+------+-----------------+
| name | title           |
+------+-----------------+
| Dũng | Thực tập sinh   |
| Bình | Lập trình viên  |
| An   | Trưởng phòng IT |
| Vũ   | Giám đốc        |
+------+-----------------+
4 rows in set
```

### 5.3. Vẽ cả cây

Mang theo **đường đi** từ gốc, vừa để hiện ra, vừa để sắp xếp đúng thứ tự cha trước con sau:

```sql
WITH RECURSIVE tree AS (
    SELECT id, name, 0 AS level, CAST(id AS CHAR(200)) AS path
    FROM staff WHERE manager_id IS NULL
    UNION ALL
    SELECT s.id, s.name, t.level + 1, CONCAT(t.path, '/', s.id)
    FROM staff AS s JOIN tree AS t ON s.manager_id = t.id
)
SELECT CONCAT(REPEAT('    ', level), name) AS organization, path
FROM tree
ORDER BY path;
```

**Kết quả:**

```text
+------------------+---------+
| organization     | path    |
+------------------+---------+
| Vũ               | 1       |
|     An           | 1/2     |
|         Bình     | 1/2/4   |
|             Dũng | 1/2/4/7 |
|         Chi      | 1/2/5   |
|     Hà           | 1/3     |
|         Lan      | 1/3/6   |
+------------------+---------+
7 rows in set
```

> [!WARNING]
> **Kiểu dữ liệu của cột do phần neo quyết định.** Không có `CAST(... AS CHAR(200))` thì cột `path` chỉ rộng đủ cho giá trị đầu tiên, và vòng sau báo `Data too long for column 'path'`. Sắp theo `path` dạng chữ cũng cần cẩn thận: `1/10` đứng trước `1/2`. Nhiều dòng thì đệm số 0: `LPAD(id, 6, '0')`.

---

## 6. Khi cây có vòng lặp

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Ai đó sửa nhầm, sếp của Vũ thành Dũng. Giờ đi mãi không dừng:

```sql
UPDATE staff SET manager_id = 7 WHERE id = 1;

WITH RECURSIVE team AS (
    SELECT id, name FROM staff WHERE name = 'An'
    UNION ALL
    SELECT s.id, s.name FROM staff AS s JOIN team AS t ON s.manager_id = t.id
)
SELECT COUNT(*) FROM team;
```

**Lỗi:**

```text
Query OK, 1 row affected

ERROR 3636 (HY000): Recursive query aborted after 1001 iterations. Try increasing @@cte_max_recursion_depth to a larger value.
```

MySQL tự ngắt sau 1000 vòng. Hai cách tự bảo vệ:

```sql
WITH RECURSIVE team AS (
    SELECT id, name, CAST(CONCAT('/', id, '/') AS CHAR(500)) AS path
    FROM staff WHERE name = 'An'
    UNION ALL
    SELECT s.id, s.name, CONCAT(t.path, s.id, '/')
    FROM staff AS s JOIN team AS t ON s.manager_id = t.id
    WHERE t.path NOT LIKE CONCAT('%/', s.id, '/%')      -- đã đi qua rồi thì thôi
)
SELECT name, path FROM team;
```

**Kết quả:**

```text
+------+---------------+
| name | path          |
+------+---------------+
| An   | /2/           |
| Bình | /2/4/         |
| Chi  | /2/5/         |
| Dũng | /2/4/7/       |
| Vũ   | /2/4/7/1/     |
| Hà   | /2/4/7/1/3/   |
| Lan  | /2/4/7/1/3/6/ |
+------+---------------+
7 rows in set
```

Cách ngắn hơn: dùng `UNION` thay cho `UNION ALL`. Nó bỏ dòng **giống hệt** dòng đã có nên tự dừng, miễn là bạn không mang theo `level` hay `path` (hai cột này làm dòng nào cũng khác nhau).

Dãy cần hơn 1000 vòng, ví dụ lịch ba năm? `SET SESSION cte_max_recursion_depth = 5000;` trước khi chạy.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. CTE có làm truy vấn nhanh hơn không?

Bản thân nó thì không. MySQL xử lý theo một trong hai cách: **gộp** vào câu ngoài như thể bạn viết liền, hoặc **chạy trước rồi cất tạm**. CTE được dùng **hai lần** thì được cất tạm và chỉ tính một lần, khi đó mới có lợi so với chép lại truy vấn con.

### 7.2. Lưu cây kiểu nào khác không?

`manager_id` (adjacency list) đơn giản, dễ sửa, đọc cả nhánh thì cần đệ quy. Cây rất lớn, đọc nhiều hơn sửa thì có thể lưu sẵn cột `path`, hoặc một bảng riêng ghi mọi cặp tổ tiên và con cháu. So sánh ở [các mẫu thiết kế hay gặp](../design/05-common-patterns.md).

### 7.3. Trong bước lặp có dùng `GROUP BY`, `LIMIT`, `ORDER BY` được không?

Hàm gộp, `GROUP BY`, window function: không. `LEFT JOIN` với chính CTE ở phía phải: cũng không. Tính toán gộp thì làm ở câu `SELECT` cuối.

### 7.4. Hệ quản trị khác viết có giống không?

PostgreSQL giống hệt. SQL Server và Oracle không ghi chữ `RECURSIVE`, chỉ `WITH`.

---

## 8. Đoán kết quả

### 8.1. Mấy dòng?

```sql
WITH RECURSIVE t AS (SELECT 1 AS n UNION ALL SELECT n * 2 FROM t WHERE n < 100) SELECT n FROM t;
```

<details>
<summary><b>Xem đáp án</b></summary>

**8 dòng**: 1, 2, 4, 8, 16, 32, 64, 128. Số 64 vẫn nhỏ hơn 100 nên còn sinh ra 128. Điều kiện xét dòng **vào**, không xét dòng ra. Muốn dừng trước 100 thì viết `WHERE n * 2 < 100`.

</details>

### 8.2. Ai có trong kết quả?

Đổi phần neo ở mục 5.1 thành `WHERE manager_id = 1`.

<details>
<summary><b>Xem đáp án</b></summary>

Sáu người, tất cả trừ Vũ. Phần neo cho ra **hai** dòng (An, Hà), đệ quy đi tiếp trên cả hai nhánh cùng lúc. Phần neo không nhất thiết là một dòng.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `Table 'x' doesn't exist` ngay câu sau | CTE chỉ sống trong một câu lệnh | Dùng bảng tạm hoặc view |
| `Recursive query aborted after 1001 iterations` | Thiếu điều kiện dừng, hoặc dữ liệu có vòng | Thêm điều kiện, kiểm tra `path`, hoặc tăng giới hạn |
| `Data too long for column 'path'` | Cột trong phần neo quá hẹp | `CAST(... AS CHAR(500))` |
| `Table 't' doesn't exist` trong CTE đệ quy | Quên chữ `RECURSIVE` | Thêm vào sau `WITH` |
| Báo cáo thiếu ngày | Ngày không có dữ liệu thì không có dòng | Tạo lịch rồi `LEFT JOIN` |

---

## 10. Tóm tắt nhanh

- `WITH ten AS (...)` đặt tên cho một bước. Nhiều bước ngăn bằng dấu phẩy.
- Đệ quy gồm phần neo, `UNION ALL`, bước lặp. Dừng khi không còn dòng mới.
- Mỗi vòng chỉ thấy dòng của vòng ngay trước.
- Dùng để tạo dãy ngày, đi xuống cấp dưới, đi lên cấp trên.
- Dữ liệu có thể có vòng thì mang theo `path` để kiểm tra.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Viết lại cho dễ đọc

Viết lại bằng `WITH`: ngày nào có doanh thu cao hơn doanh thu trung bình của những ngày **có bán**?

<details>
<summary><b>Gợi ý</b></summary>

Bước 1: doanh thu từng ngày. Bước 2: so với trung bình của bước 1.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
WITH daily AS (
    SELECT order_date, SUM(amount) AS revenue
    FROM orders
    GROUP BY order_date
)
SELECT order_date, revenue
FROM daily
WHERE revenue > (SELECT AVG(revenue) FROM daily);
```

**Kết quả:**

```text
+------------+---------+
| order_date | revenue |
+------------+---------+
| 2026-06-01 |     800 |
| 2026-06-02 |     900 |
| 2026-06-04 |     800 |
+------------+---------+
3 rows in set
```

</details>

### 11.2. Vừa: Đếm cấp dưới

Với **mỗi** nhân viên, đếm tổng số cấp dưới ở mọi tầng, nhiều nhất lên đầu.

<details>
<summary><b>Gợi ý</b></summary>

Cho phần neo là **mọi** người, mang theo cột `boss_id` là người xuất phát.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
WITH RECURSIVE pairs AS (
    SELECT id AS boss_id, id AS member_id FROM staff
    UNION ALL
    SELECT p.boss_id, s.id
    FROM pairs AS p JOIN staff AS s ON s.manager_id = p.member_id
)
SELECT s.name, COUNT(*) - 1 AS members
FROM pairs AS p JOIN staff AS s ON s.id = p.boss_id
GROUP BY s.id, s.name
ORDER BY members DESC, s.id;
```

**Kết quả:**

```text
+------+---------+
| name | members |
+------+---------+
| Vũ   |       6 |
| An   |       3 |
| Hà   |       1 |
| Bình |       1 |
| Chi  |       0 |
| Lan  |       0 |
| Dũng |       0 |
+------+---------+
7 rows in set
```

Trừ 1 vì mỗi người được tính là "cấp dưới của chính mình" ở vòng 0. Bảng `pairs` này chính là cách lưu "mọi cặp tổ tiên và con cháu" nhắc tới ở mục 7.2.

</details>

### 11.3. Khó: Danh mục nhiều cấp kèm số sản phẩm

Bảng `categories(id, name, parent_id)` và `products(id, name, category_id)`. Bấm vào "Đồ điện tử" phải thấy cả sản phẩm của "Điện thoại", "Tai nghe" nằm bên dưới. Viết câu đếm sản phẩm của **mỗi danh mục gốc**, gồm mọi danh mục con cháu.

<details>
<summary><b>Lời giải</b></summary>

```sql
CREATE TABLE categories (id INT PRIMARY KEY, name VARCHAR(20), parent_id INT);
CREATE TABLE products (id INT PRIMARY KEY, name VARCHAR(20), category_id INT);
INSERT INTO categories VALUES (1,'Điện tử',NULL),(2,'Sách',NULL),(3,'Điện thoại',1),(4,'Phụ kiện',3),(5,'Truyện tranh',2);
INSERT INTO products VALUES (1,'iPhone',3),(2,'Ốp lưng',4),(3,'Tai nghe',4),(4,'Tivi',1),(5,'Doraemon',5);

WITH RECURSIVE branch AS (
    SELECT id AS root_id, name AS root_name, id FROM categories WHERE parent_id IS NULL
    UNION ALL
    SELECT b.root_id, b.root_name, c.id
    FROM branch AS b JOIN categories AS c ON c.parent_id = b.id
)
SELECT b.root_name, COUNT(p.id) AS products
FROM branch AS b LEFT JOIN products AS p ON p.category_id = b.id
GROUP BY b.root_id, b.root_name;
```

**Kết quả:**

```text
Query OK, 5 rows affected

Query OK, 5 rows affected

+-----------+----------+
| root_name | products |
+-----------+----------+
| Điện tử   |        4 |
| Sách      |        1 |
+-----------+----------+
2 rows in set
```

Mang `root_id` xuyên suốt các vòng là mẹo chính: tới tầng nào cũng biết mình thuộc gốc nào.

</details>

---

## 12. Câu hỏi ôn tập

### WITH

<details>
<summary><b>Câu 1:</b> CTE là gì?</summary>

Kết quả tạm có tên, khai báo bằng `WITH`, chỉ tồn tại trong một câu lệnh.

</details>

<details>
<summary><b>Câu 2:</b> CTE có lợi gì so với truy vấn con lồng nhau?</summary>

Đọc từ trên xuống, mỗi bước có tên, và dùng lại được mà không chép.

</details>

<details>
<summary><b>Câu 3:</b> Khai báo ba CTE thì viết mấy chữ <code>WITH</code>?</summary>

Một. Các CTE ngăn nhau bằng dấu phẩy.

</details>

<details>
<summary><b>Câu 4:</b> CTE thứ nhất có dùng được CTE thứ hai không?</summary>

Không, chỉ dùng được những CTE đứng trước nó.

</details>

<details>
<summary><b>Câu 5:</b> Câu lệnh sau có dùng lại CTE của câu trước được không?</summary>

Không. Cần dùng lại thì tạo view hoặc bảng tạm.

</details>

<details>
<summary><b>Câu 6:</b> CTE khác view thế nào?</summary>

View được lưu trong database và mọi câu lệnh dùng được, CTE thì không.

</details>

<details>
<summary><b>Câu 7:</b> Khi nào bảng tạm tốt hơn CTE?</summary>

Dữ liệu trung gian lớn, dùng trong nhiều câu lệnh, cần đánh index.

</details>

<details>
<summary><b>Câu 8:</b> Cách tìm lỗi trong một câu có nhiều CTE?</summary>

Đổi câu `SELECT` cuối để xem kết quả của từng bước.

</details>

### Đệ quy

<details>
<summary><b>Câu 9:</b> CTE đệ quy gồm mấy phần?</summary>

Phần neo, `UNION ALL`, và bước lặp tham chiếu tới chính nó.

</details>

<details>
<summary><b>Câu 10:</b> Đệ quy dừng khi nào?</summary>

Khi một vòng không sinh thêm dòng nào.

</details>

<details>
<summary><b>Câu 11:</b> Trong bước lặp, tên CTE đại diện cho dòng nào?</summary>

Chỉ những dòng sinh ra ở vòng ngay trước.

</details>

<details>
<summary><b>Câu 12:</b> <code>SELECT 1 UNION ALL SELECT n+1 FROM t WHERE n &lt; 5</code> cho mấy dòng?</summary>

5 dòng, từ 1 tới 5.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao báo cáo theo ngày hay bị thiếu ngày?</summary>

Ngày không có dữ liệu thì `GROUP BY` không có gì để gom.

</details>

<details>
<summary><b>Câu 14:</b> Lấp ngày thiếu bằng cách nào?</summary>

Tạo dãy ngày bằng CTE đệ quy rồi `LEFT JOIN` với bảng dữ liệu.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao dùng <code>COUNT(o.id)</code> mà không <code>COUNT(*)</code> khi lấp ngày?</summary>

Ngày trống vẫn có một dòng từ lịch, `COUNT(*)` sẽ đếm thành 1.

</details>

### Cây

<details>
<summary><b>Câu 16:</b> Lưu sơ đồ công ty trong một bảng thế nào?</summary>

Mỗi dòng có cột `manager_id` trỏ tới dòng của sếp.

</details>

<details>
<summary><b>Câu 17:</b> Tìm mọi cấp dưới thì điều kiện nối là gì?</summary>

`staff.manager_id = team.id`.

</details>

<details>
<summary><b>Câu 18:</b> Tìm mọi cấp trên thì điều kiện nối là gì?</summary>

`staff.id = chain.manager_id`.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao <code>JOIN</code> thường không đủ cho cây?</summary>

Số tầng không biết trước, mà mỗi `JOIN` chỉ đi thêm một tầng.

</details>

<details>
<summary><b>Câu 20:</b> Cột <code>level</code> tính thế nào?</summary>

Phần neo cho 0, bước lặp cộng 1.

</details>

<details>
<summary><b>Câu 21:</b> Cột <code>path</code> dùng để làm gì?</summary>

Hiện đường đi, sắp cha trước con sau, và phát hiện vòng lặp.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao cần <code>CAST(... AS CHAR(200))</code> ở phần neo?</summary>

Kiểu và độ rộng của cột do phần neo quyết định, hẹp quá thì vòng sau bị tràn.

</details>

### Cẩn thận

<details>
<summary><b>Câu 23:</b> Dữ liệu có vòng A, B, A thì chuyện gì xảy ra?</summary>

Đệ quy không dừng, MySQL ngắt với lỗi quá số vòng cho phép.

</details>

<details>
<summary><b>Câu 24:</b> Giới hạn mặc định là bao nhiêu vòng?</summary>

1000, chỉnh bằng `cte_max_recursion_depth`.

</details>

<details>
<summary><b>Câu 25:</b> Hai cách chống vòng lặp?</summary>

Mang theo `path` và bỏ dòng đã đi qua, hoặc dùng `UNION` thay `UNION ALL`.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao <code>UNION</code> không cứu được khi có cột <code>level</code>?</summary>

`level` tăng mỗi vòng nên dòng nào cũng khác nhau, không bị coi là trùng.

</details>

<details>
<summary><b>Câu 27:</b> CTE có tự làm câu lệnh nhanh hơn không?</summary>

Không. Có lợi khi được dùng nhiều lần vì chỉ tính một lần.

</details>

<details>
<summary><b>Câu 28:</b> Có dùng <code>GROUP BY</code> trong bước lặp được không?</summary>

Không. Gộp ở câu `SELECT` bên ngoài.

</details>

<details>
<summary><b>Câu 29:</b> <code>WITH</code> có dùng với <code>DELETE</code>, <code>UPDATE</code> được không?</summary>

Có, đặt trước câu lệnh.

</details>

<details>
<summary><b>Câu 30:</b> SQL Server viết CTE đệ quy khác gì MySQL?</summary>

Không có chữ `RECURSIVE`.

</details>

> [!TIP]
> **Muốn đi sâu hơn:** luyện với nhóm LeetCode [duyệt cây](../leetcode/recursive-queries/3482-analyze-organization-hierarchy.md).

---

| [« Bài 10: Window function](./10-window-functions.md) | [Về đầu trang](#bài-11-chia-câu-truy-vấn-thành-từng-bước-common-table-expressions) | [Bài 12: View »](./12-views.md) |
| :--- | :---: | ---: |
