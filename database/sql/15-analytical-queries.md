# Bài 15: Những câu hỏi mà sếp hay hỏi (Analytical Queries)

> **Database · SQL · Bài 15/16**
>
> "Cho anh bảng doanh thu, mỗi tháng một cột." "Bao nhiêu khách quay lại sau một tháng?" "Khách rớt ở bước nào khi thanh toán?" Mỗi câu nghe rất tự nhiên, mà viết SQL thì khựng lại. Bài này là một **bộ mẫu**: gặp câu hỏi dạng nào, dùng khuôn nào.

**Sau bài này bạn sẽ nắm được:**

- [x] Xoay dòng thành cột
- [x] Tìm chuỗi ngày liên tiếp và những khoảng trống
- [x] Tính trung vị, chia khoảng giá trị
- [x] Đo tỷ lệ khách quay lại và phễu chuyển đổi
- [x] Phát hiện lịch bị trùng giờ

**Bản đồ bài học:**

```mermaid
mindmap
  root((Truy vấn báo cáo))
    Hình dạng bảng
      Dòng thành cột
      Cột thành dòng
    Theo thời gian
      Chuỗi liên tiếp
      Khoảng trống
      Phiên truy cập
    Phân bố
      Trung vị
      Chia khoảng
    Khách hàng
      Quay lại
      Phễu
    Lịch
      Trùng giờ
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Với mỗi mẫu, **vẽ bảng kết quả mong muốn** ra giấy trước. Biết đích trông thế nào thì mới biết đi đường nào.
> 2. Đừng học thuộc câu lệnh. Nhớ **ý tưởng một dòng** ở đầu mỗi mục.
> 3. Khi dạy, đưa câu hỏi bằng lời nói bình thường, để lớp tự dịch sang "mỗi dòng là gì, mỗi cột là gì".

> [!NOTE]
> **Kiến thức cần có trước:** [Window function](./10-window-functions.md), [CTE](./11-common-table-expressions.md), [CASE](./03-functions-and-set-operations.md#2-điều-kiện-rẽ-nhánh).
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuẩn bị dữ liệu](#1-chuẩn-bị-dữ-liệu)
2. [Xoay bảng](#2-xoay-bảng)
3. [Chuỗi liên tiếp và khoảng trống](#3-chuỗi-liên-tiếp-và-khoảng-trống)
4. [Trung vị và chia khoảng](#4-trung-vị-và-chia-khoảng)
5. [Khách có quay lại không? (cohort)](#5-khách-có-quay-lại-không-cohort)
6. [Rớt ở bước nào? (phễu)](#6-rớt-ở-bước-nào-phễu)
7. [Lịch có bị trùng giờ không?](#7-lịch-có-bị-trùng-giờ-không)
8. [Những chi tiết hay bị hỏi](#8-những-chi-tiết-hay-bị-hỏi)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán trà sữa của chị Thư bán được sáu tháng. Chị có một cuốn sổ dày, mỗi dòng một lần bán: ngày, khách, món, tiền. Đủ hết. Mà cũng như không có gì.

Người đầu tư tới hỏi ba câu:

- "Tháng nào bán món nào nhiều?" Chị lật sổ, cộng tay, kẻ một **bảng có hàng có cột**: món ở bên trái, tháng ở trên đầu. Người ta nhìn một cái là hiểu.
- "Khách mới tháng Giêng, tháng Hai có quay lại không?" Chị phải tìm **lần đầu** của từng khách, rồi dò xem sau đó còn thấy tên không.
- "Có hôm nào quán nghỉ không?" Trong sổ **không có dòng nào** ghi "hôm nay nghỉ". Chị phải nhìn ra những ngày **bị thiếu**.

Sổ ghi **chuyện đã xảy ra**. Người ta hỏi **ý nghĩa** của chuyện đó. Khoảng cách giữa hai thứ là bài học hôm nay.

![Cuốn sổ từng dòng một, và ba câu hỏi cần ba cách sắp lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/15-story.png)

Đối chiếu sang SQL:

- Kẻ bảng có hàng có cột là **pivot**.
- Dò khách quay lại là phân tích **cohort**.
- Nhìn ra ngày bị thiếu là bài toán **gaps and islands**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Pivot** | Đổi giá trị trong một cột thành nhiều cột | Kẻ bảng tháng nằm ngang |
| **Cohort** | Nhóm khách bắt đầu cùng một thời điểm | Học sinh cùng khóa |
| **Retention** | Tỷ lệ khách còn quay lại sau một thời gian | Bao nhiêu bạn vẫn học tới lớp 12 |
| **Funnel (phễu)** | Số người còn lại sau từng bước | Vào quán, xem thực đơn, gọi món, trả tiền |
| **Median (trung vị)** | Giá trị đứng giữa khi xếp thứ tự | Bạn đứng giữa hàng |
| **Island, gap** | Đoạn liên tiếp, và khoảng trống giữa các đoạn | Đảo và biển |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Xoay bảng, tìm chuỗi liên tiếp |
| **Lần hai** | 4, 5, 6 | Trung vị, khách quay lại, phễu |
| **Khi ôn phỏng vấn** | 7, 8 | Lịch trùng giờ, dữ liệu mới nhất, câu hỏi khó |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuẩn bị dữ liệu

<details>
<summary><b>Bấm để mở script tạo dữ liệu</b> (chép toàn bộ và chạy một lần)</summary>

```sql
CREATE TABLE sales (
    id INT PRIMARY KEY AUTO_INCREMENT,
    sold_at DATE NOT NULL,
    customer VARCHAR(10) NOT NULL,
    product VARCHAR(20) NOT NULL,
    amount INT NOT NULL                    -- nghìn đồng
);

INSERT INTO sales (sold_at, customer, product, amount) VALUES
    ('2026-01-03', 'An',   'Trà sữa', 40), ('2026-01-10', 'Bình', 'Cà phê', 30), ('2026-01-20', 'Chi', 'Trà sữa', 45),
    ('2026-02-02', 'An',   'Cà phê',  30), ('2026-02-14', 'Dũng', 'Trà sữa', 80), ('2026-02-20', 'Chi', 'Bánh', 25),
    ('2026-03-05', 'An',   'Trà sữa', 50), ('2026-03-08', 'Dũng', 'Bánh', 60),  ('2026-03-30', 'Hà', 'Cà phê', 35);

CREATE TABLE logins (
    user_name VARCHAR(10) NOT NULL,
    login_date DATE NOT NULL,
    PRIMARY KEY (user_name, login_date)
);

INSERT INTO logins VALUES
    ('An', '2026-06-01'), ('An', '2026-06-02'), ('An', '2026-06-03'), ('An', '2026-06-06'), ('An', '2026-06-07'),
    ('Bình', '2026-06-02'), ('Bình', '2026-06-04');

CREATE TABLE events (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    step ENUM('VIEW', 'CART', 'PAY') NOT NULL
);

INSERT INTO events (user_id, step) VALUES
    (1,'VIEW'),(1,'CART'),(1,'PAY'),(2,'VIEW'),(2,'CART'),(3,'VIEW'),(4,'VIEW'),(4,'VIEW'),(4,'CART'),(4,'PAY'),(5,'VIEW');

CREATE TABLE bookings (
    id INT PRIMARY KEY AUTO_INCREMENT,
    room VARCHAR(5) NOT NULL,
    start_at DATETIME NOT NULL,
    end_at DATETIME NOT NULL
);

INSERT INTO bookings (room, start_at, end_at) VALUES
    ('P1', '2026-06-01 08:00', '2026-06-01 10:00'), ('P1', '2026-06-01 10:00', '2026-06-01 11:00'),
    ('P1', '2026-06-01 10:30', '2026-06-01 12:00'), ('P2', '2026-06-01 08:00', '2026-06-01 12:00');
```

</details>

---

## 2. Xoay bảng

### 2.1. Dòng thành cột (pivot)

> **Ý tưởng:** mỗi cột mới là một `SUM` chỉ cộng những dòng thuộc cột đó.

```sql
SELECT product,
       SUM(CASE WHEN MONTH(sold_at) = 1 THEN amount ELSE 0 END) AS jan,
       SUM(CASE WHEN MONTH(sold_at) = 2 THEN amount ELSE 0 END) AS feb,
       SUM(CASE WHEN MONTH(sold_at) = 3 THEN amount ELSE 0 END) AS mar,
       SUM(amount) AS total
FROM sales
GROUP BY product;
```

**Kết quả:**

```text
+---------+-----+-----+-----+-------+
| product | jan | feb | mar | total |
+---------+-----+-----+-----+-------+
| Trà sữa |  85 |  80 |  50 |   215 |
| Cà phê  |  30 |  30 |  35 |    95 |
| Bánh    |   0 |  25 |  60 |    85 |
+---------+-----+-----+-----+-------+
3 rows in set
```

MySQL không có lệnh `PIVOT` như SQL Server. Cách này chạy được ở mọi hệ quản trị.

**Đếm** thay vì cộng: `SUM(MONTH(sold_at) = 1)`. Trong MySQL, điều kiện đúng là 1, sai là 0, nên cộng lại chính là đếm.

> [!NOTE]
> Số cột phải biết **trước** khi viết. Báo cáo 24 tháng, tháng sau lại thêm tháng mới? Để SQL trả về dạng dòng (`month, product, amount`), rồi cho giao diện hoặc Excel xoay. Xoay là việc **trình bày**.

### 2.2. Cột thành dòng (unpivot)

Nhận một file Excel có cột `jan`, `feb`, `mar` và muốn cất cho đúng? Mỗi cột một câu `SELECT`, nối bằng `UNION ALL`:

```sql
WITH excel AS (SELECT 'Trà sữa' AS product, 85 AS jan, 80 AS feb, 50 AS mar)
SELECT product, 1 AS month, jan AS amount FROM excel
UNION ALL SELECT product, 2, feb FROM excel
UNION ALL SELECT product, 3, mar FROM excel;
```

**Kết quả:**

```text
+---------+-------+--------+
| product | month | amount |
+---------+-------+--------+
| Trà sữa |     1 |     85 |
| Trà sữa |     2 |     80 |
| Trà sữa |     3 |     50 |
+---------+-------+--------+
3 rows in set
```

---

## 3. Chuỗi liên tiếp và khoảng trống

### 3.1. Mỗi người đăng nhập liên tiếp dài nhất mấy ngày?

> **Ý tưởng:** với các ngày liên tiếp, **ngày trừ số thứ tự** ra cùng một kết quả.

```sql
SELECT user_name, login_date,
       ROW_NUMBER() OVER w AS rn,
       login_date - INTERVAL ROW_NUMBER() OVER w DAY AS island
FROM logins
WINDOW w AS (PARTITION BY user_name ORDER BY login_date);
```

**Kết quả:**

```text
+-----------+------------+----+------------+
| user_name | login_date | rn | island     |
+-----------+------------+----+------------+
| An        | 2026-06-01 |  1 | 2026-05-31 |
| An        | 2026-06-02 |  2 | 2026-05-31 |
| An        | 2026-06-03 |  3 | 2026-05-31 |
| An        | 2026-06-06 |  4 | 2026-06-02 |
| An        | 2026-06-07 |  5 | 2026-06-02 |
| Bình      | 2026-06-02 |  1 | 2026-06-01 |
| Bình      | 2026-06-04 |  2 | 2026-06-02 |
+-----------+------------+----+------------+
7 rows in set
```

Ngày 1, 2, 3 trừ đi 1, 2, 3 đều ra 31 tháng 5. Tới ngày 6, số thứ tự mới là 4, nên hiệu nhảy sang giá trị khác: **đảo mới**. Giờ chỉ việc gom nhóm theo `island`:

```sql
WITH marked AS (
    SELECT user_name, login_date,
           login_date - INTERVAL ROW_NUMBER() OVER (PARTITION BY user_name ORDER BY login_date) DAY AS island
    FROM logins
), streaks AS (
    SELECT user_name, MIN(login_date) AS from_date, MAX(login_date) AS to_date, COUNT(*) AS days
    FROM marked
    GROUP BY user_name, island
)
SELECT user_name, MAX(days) AS longest_streak
FROM streaks
GROUP BY user_name;
```

**Kết quả:**

```text
+-----------+----------------+
| user_name | longest_streak |
+-----------+----------------+
| An        |              3 |
| Bình      |              1 |
+-----------+----------------+
2 rows in set
```

![Ngày trừ số thứ tự: các ngày liên tiếp ra cùng một mốc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/15-islands.png)

Dữ liệu có thể trùng ngày thì bỏ trùng trước bằng `SELECT DISTINCT`.

### 3.2. Khoảng trống nằm ở đâu?

> **Ý tưởng:** nhìn sang dòng **kế tiếp**. Cách hơn một ngày là có khoảng trống.

```sql
WITH t AS (
    SELECT user_name, login_date, LEAD(login_date) OVER (PARTITION BY user_name ORDER BY login_date) AS next_date
    FROM logins
)
SELECT user_name, login_date + INTERVAL 1 DAY AS gap_from, next_date - INTERVAL 1 DAY AS gap_to,
       DATEDIFF(next_date, login_date) - 1 AS missing_days
FROM t
WHERE DATEDIFF(next_date, login_date) > 1;
```

**Kết quả:**

```text
+-----------+------------+------------+--------------+
| user_name | gap_from   | gap_to     | missing_days |
+-----------+------------+------------+--------------+
| An        | 2026-06-04 | 2026-06-05 |            2 |
| Bình      | 2026-06-03 | 2026-06-03 |            1 |
+-----------+------------+------------+--------------+
2 rows in set
```

Cùng ý tưởng để tìm số hóa đơn bị nhảy cóc, cảm biến mất tín hiệu. Đổi "hơn một ngày" thành "hơn 30 phút" là cắt được lượt xem thành từng **phiên truy cập**.

---

## 4. Trung vị và chia khoảng

### 4.1. Trung vị

Trung bình bị một đơn hàng khổng lồ kéo lệch. **Trung vị** thì không: một nửa cao hơn, một nửa thấp hơn. MySQL không có sẵn hàm này:

> **Ý tưởng:** đánh số thứ tự, lấy dòng đứng giữa. Số dòng chẵn thì lấy trung bình hai dòng giữa.

```sql
WITH ranked AS (
    SELECT amount,
           ROW_NUMBER() OVER (ORDER BY amount) AS rn,
           COUNT(*) OVER () AS n
    FROM sales
)
SELECT AVG(amount) AS median, (SELECT AVG(amount) FROM sales) AS average
FROM ranked
WHERE rn IN (FLOOR((n + 1) / 2), CEIL((n + 1) / 2));
```

**Kết quả:**

```text
+---------+---------+
| median  | average |
+---------+---------+
| 40.0000 | 43.8889 |
+---------+---------+
1 row in set
```

### 4.2. Chia khoảng (histogram)

```sql
SELECT FLOOR(amount / 20) * 20 AS from_amount,
       FLOOR(amount / 20) * 20 + 19 AS to_amount,
       COUNT(*) AS orders,
       REPEAT('#', COUNT(*)) AS chart
FROM sales
GROUP BY 1, 2
ORDER BY 1;
```

**Kết quả:**

```text
+-------------+-----------+--------+-------+
| from_amount | to_amount | orders | chart |
+-------------+-----------+--------+-------+
|          20 |        39 |      4 | ####  |
|          40 |        59 |      3 | ###   |
|          60 |        79 |      1 | #     |
|          80 |        99 |      1 | #     |
+-------------+-----------+--------+-------+
4 rows in set
```

Cột `chart` là mẹo nhỏ: nhìn được phân bố ngay trong cửa sổ dòng lệnh.

---

## 5. Khách có quay lại không? (cohort)

> **Ý tưởng:** tìm **tháng đầu tiên** của mỗi khách. Với mỗi lần mua, tính xem đã **mấy tháng** kể từ tháng đầu.

```sql
WITH first_buy AS (
    SELECT customer, MIN(DATE_FORMAT(sold_at, '%Y-%m-01')) AS cohort
    FROM sales
    GROUP BY customer
), activity AS (
    SELECT DISTINCT s.customer, f.cohort,
           TIMESTAMPDIFF(MONTH, f.cohort, DATE_FORMAT(s.sold_at, '%Y-%m-01')) AS month_no
    FROM sales AS s
    JOIN first_buy AS f ON f.customer = s.customer
)
SELECT LEFT(cohort, 7) AS cohort,
       COUNT(DISTINCT customer) AS new_customers,
       SUM(month_no = 1) AS after_1_month,
       SUM(month_no = 2) AS after_2_months,
       ROUND(100 * SUM(month_no = 1) / COUNT(DISTINCT customer)) AS percent_1_month
FROM activity
GROUP BY cohort
ORDER BY cohort;
```

**Kết quả:**

```text
+---------+---------------+---------------+----------------+-----------------+
| cohort  | new_customers | after_1_month | after_2_months | percent_1_month |
+---------+---------------+---------------+----------------+-----------------+
| 2026-01 |             3 |             2 |              1 |              67 |
| 2026-02 |             1 |             1 |              0 |             100 |
| 2026-03 |             1 |             0 |              0 |               0 |
+---------+---------------+---------------+----------------+-----------------+
3 rows in set
```

Đọc dòng đầu: tháng Giêng có 3 khách mới (An, Bình, Chi). Một tháng sau, 2 người quay lại. Hai tháng sau, chỉ còn 1. Nhóm tháng Ba chưa có tháng sau để đo, số 0 ở đó nghĩa là **chưa biết**, đừng kết luận là "không ai quay lại".

---

## 6. Rớt ở bước nào? (phễu)

> **Ý tưởng:** đếm số **người** khác nhau ở từng bước, rồi chia cho bước trước.

```sql
WITH steps AS (
    SELECT step, COUNT(DISTINCT user_id) AS users
    FROM events
    GROUP BY step
)
SELECT step, users,
       ROUND(100 * users / FIRST_VALUE(users) OVER w) AS percent_of_start,
       ROUND(100 * users / LAG(users) OVER w) AS percent_of_previous
FROM steps
WINDOW w AS (ORDER BY step);
```

**Kết quả:**

```text
+------+-------+------------------+---------------------+
| step | users | percent_of_start | percent_of_previous |
+------+-------+------------------+---------------------+
| VIEW |     5 |              100 |                NULL |
| CART |     3 |               60 |                  60 |
| PAY  |     2 |               40 |                  67 |
+------+-------+------------------+---------------------+
3 rows in set
```

- `COUNT(DISTINCT user_id)`: người số 4 xem hai lần vẫn chỉ là một người.
- `ORDER BY step` đúng thứ tự vì cột là `ENUM`, sắp theo thứ tự khai báo. Cột chữ thường thì phải tự ghi thứ tự bằng `CASE`.
- Mất nhiều nhất ở bước xem hàng tới bỏ vào giỏ. Biết chỗ rớt thì mới biết chỗ cần sửa.

---

## 7. Lịch có bị trùng giờ không?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

> **Ý tưởng:** hai khoảng thời gian **chồng nhau** khi mỗi cái bắt đầu **trước khi** cái kia kết thúc.

```sql
SELECT a.room, a.id AS booking_1, b.id AS booking_2,
       GREATEST(a.start_at, b.start_at) AS overlap_from,
       LEAST(a.end_at, b.end_at) AS overlap_to
FROM bookings AS a
JOIN bookings AS b
  ON  a.room = b.room
  AND a.id < b.id                          -- mỗi cặp chỉ xét một lần
  AND a.start_at < b.end_at
  AND b.start_at < a.end_at;
```

**Kết quả:**

```text
+------+-----------+-----------+---------------------+---------------------+
| room | booking_1 | booking_2 | overlap_from        | overlap_to          |
+------+-----------+-----------+---------------------+---------------------+
| P1   |         2 |         3 | 2026-06-01 10:30:00 | 2026-06-01 11:00:00 |
+------+-----------+-----------+---------------------+---------------------+
1 row in set
```

Lịch 1 kết thúc lúc 10:00, lịch 2 bắt đầu đúng 10:00: **không** trùng, vì dùng dấu `<`. Đừng cố liệt kê từng kiểu chồng nhau (bao trùm, lấn đầu, lấn đuôi): hai điều kiện trên đủ cho mọi trường hợp.

![Hai khoảng thời gian chồng nhau khi mỗi cái bắt đầu trước khi cái kia kết thúc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/15-overlap.png)

Kiểm tra khi **đặt mới** thì còn phải lo hai người đặt cùng lúc: xem [bài transaction, mục 13.4](./08-transactions.md#134-đặt-phòng-họp-kiểm-tra-chưa-có).

---

## 8. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. Nên tính trong SQL hay kéo ra Java, Python?

Lọc, gom, tính tổng: SQL, vì dữ liệu nằm sẵn ở đó. Xoay bảng, vẽ, định dạng: để phía ngoài. Kéo 5 triệu dòng về chỉ để cộng lại là lỗi hay gặp nhất.

### 8.2. Chạy báo cáo nặng trên database chính có sao không?

Có. Một câu quét cả bảng làm chậm khách đang mua hàng. Chạy trên [máy chủ bản sao](../scaling/01-replication.md), hoặc chuẩn bị sẵn [bảng tổng hợp](./12-views.md#62-bảng-tổng-hợp-thay-cho-materialized-view).

### 8.3. OLTP và OLAP là gì?

**OLTP** là hệ thống phục vụ từng giao dịch nhỏ: đặt hàng, đăng nhập. **OLAP** là hệ thống phân tích: ít câu hỏi, mỗi câu quét rất nhiều dòng. MySQL thuộc loại đầu. Dữ liệu phân tích lớn thì đưa sang kho riêng như ClickHouse, BigQuery, nơi lưu theo **cột** nên cộng một cột của một tỷ dòng rất nhanh.

### 8.4. Tháng trong báo cáo tính theo giờ nào?

Đơn lúc 23:30 giờ UTC ngày 31 tháng 1 là 6:30 sáng ngày 1 tháng 2 ở Việt Nam. Đổi múi giờ **trước** khi cắt tháng, và ghi rõ trong báo cáo.

---

## 9. Đoán kết quả

### 9.1. Trung bình của trung bình

Phòng A có 2 người, lương trung bình 10. Phòng B có 8 người, trung bình 20. Trung bình cả công ty là 15?

<details>
<summary><b>Xem đáp án</b></summary>

Không, là **18**: (2 × 10 + 8 × 20) / 10. Lấy trung bình của các số trung bình là coi hai phòng ngang nhau. Luôn giữ lại **tổng** và **số lượng**, chia ở bước cuối cùng.

</details>

### 9.2. Tăng trưởng 100%

Tháng trước tăng 50%, tháng này giảm 50%. Doanh thu trở về như cũ?

<details>
<summary><b>Xem đáp án</b></summary>

Không. 100 lên 150, rồi giảm một nửa còn **75**. Phần trăm tính trên hai nền khác nhau, không cộng trừ được với nhau.

</details>

---

## 10. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Tổng trong bảng xoay không khớp tổng thật | Có giá trị không rơi vào cột nào | Thêm cột "khác", hoặc cột tổng để đối chiếu |
| Chuỗi liên tiếp bị cắt vụn | Có hai dòng cùng ngày | `DISTINCT` theo người và ngày trước |
| Phễu có bước sau nhiều hơn bước trước | Đếm lượt thay vì người | `COUNT(DISTINCT user_id)` |
| Tỷ lệ quay lại của tháng mới nhất bằng 0 | Chưa đủ thời gian để đo | Bỏ các nhóm chưa đủ tháng khỏi báo cáo |
| Chia cho 0 ra `NULL` | Tháng không có đơn | `COALESCE`, hoặc để trống có chủ ý |
| Số liệu lệch một ngày | Múi giờ | Đổi giờ trước khi `GROUP BY` |

---

## 11. Tóm tắt nhanh

- Pivot: mỗi cột một `SUM(CASE WHEN ...)`. Unpivot: `UNION ALL`.
- Chuỗi liên tiếp: ngày trừ `ROW_NUMBER`, gom theo hiệu. Khoảng trống: so với `LEAD`.
- Trung vị: lấy dòng đứng giữa. Chia khoảng: `FLOOR(x / k) * k`.
- Cohort: tháng đầu tiên của mỗi khách, rồi đếm theo số tháng đã qua.
- Phễu: đếm **người** khác nhau từng bước.
- Trùng giờ: `a.start < b.end AND b.start < a.end`.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Khách theo món

Lập bảng: mỗi dòng một khách, ba cột là **số lần** mua trà sữa, cà phê, bánh.

<details>
<summary><b>Lời giải</b></summary>

```sql
SELECT customer,
       SUM(product = 'Trà sữa') AS milk_tea,
       SUM(product = 'Cà phê') AS coffee,
       SUM(product = 'Bánh') AS cake
FROM sales
GROUP BY customer;
```

**Kết quả:**

```text
+----------+----------+--------+------+
| customer | milk_tea | coffee | cake |
+----------+----------+--------+------+
| An       |        2 |      1 |    0 |
| Bình     |        0 |      1 |    0 |
| Chi      |        1 |      0 |    1 |
| Dũng     |        1 |      0 |    1 |
| Hà       |        0 |      1 |    0 |
+----------+----------+--------+------+
5 rows in set
```

</details>

### 12.2. Vừa: Khách đã bỏ đi

Khách nào từng mua nhưng **không mua gì** trong 30 ngày tính tới 31/03/2026? Kèm ngày mua cuối và số ngày đã vắng.

<details>
<summary><b>Gợi ý</b></summary>

`MAX(sold_at)` của từng khách, lọc nhóm bằng `HAVING`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
SELECT customer, MAX(sold_at) AS last_buy, DATEDIFF('2026-03-31', MAX(sold_at)) AS days_away
FROM sales
GROUP BY customer
HAVING last_buy < DATE('2026-03-31') - INTERVAL 30 DAY
ORDER BY days_away DESC;
```

**Kết quả:**

```text
+----------+------------+-----------+
| customer | last_buy   | days_away |
+----------+------------+-----------+
| Bình     | 2026-01-10 |        80 |
| Chi      | 2026-02-20 |        39 |
+----------+------------+-----------+
2 rows in set
```

</details>

### 12.3. Khó: Quy tắc 80/20

Những sản phẩm nào, xếp từ bán chạy nhất, cộng dồn vừa đủ **80%** doanh thu? Bao gồm cả sản phẩm làm tổng vượt qua mốc 80%.

<details>
<summary><b>Gợi ý</b></summary>

Lấy sản phẩm mà tổng của những sản phẩm **đứng trước nó** chưa tới 80%.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
WITH by_product AS (
    SELECT product, SUM(amount) AS revenue FROM sales GROUP BY product
), running AS (
    SELECT product, revenue,
           SUM(revenue) OVER (ORDER BY revenue DESC, product ROWS UNBOUNDED PRECEDING) AS running_total,
           SUM(revenue) OVER () AS total
    FROM by_product
)
SELECT product, revenue, ROUND(100 * running_total / total) AS running_percent
FROM running
WHERE running_total - revenue < 0.8 * total;
```

**Kết quả:**

```text
+---------+---------+-----------------+
| product | revenue | running_percent |
+---------+---------+-----------------+
| Trà sữa |     215 |              54 |
| Cà phê  |      95 |              78 |
| Bánh    |      85 |             100 |
+---------+---------+-----------------+
3 rows in set
```

`running_total - revenue` chính là tổng của những món đứng trước. Ghi rõ `ROWS` để hai món bằng doanh thu không bị cộng dồn cùng lúc.

</details>

---

## 13. Câu hỏi ôn tập

### Xoay bảng

<details>
<summary><b>Câu 1:</b> Pivot là gì?</summary>

Đổi các giá trị của một cột thành nhiều cột.

</details>

<details>
<summary><b>Câu 2:</b> Viết pivot trong MySQL bằng cách nào?</summary>

Mỗi cột một `SUM(CASE WHEN ... THEN ... ELSE 0 END)` kèm `GROUP BY`.

</details>

<details>
<summary><b>Câu 3:</b> <code>SUM(status = 'PAID')</code> tính gì?</summary>

Đếm số dòng có trạng thái `PAID`, vì điều kiện đúng là 1, sai là 0.

</details>

<details>
<summary><b>Câu 4:</b> Số cột thay đổi theo thời gian thì nên xoay ở đâu?</summary>

Ở giao diện hoặc Excel, SQL chỉ trả dữ liệu dạng dòng.

</details>

<details>
<summary><b>Câu 5:</b> Đổi cột thành dòng bằng gì?</summary>

Nhiều câu `SELECT` nối bằng `UNION ALL`.

</details>

### Chuỗi liên tiếp

<details>
<summary><b>Câu 6:</b> Mẹo tìm các ngày liên tiếp là gì?</summary>

Lấy ngày trừ `ROW_NUMBER`, các ngày liên tiếp cho cùng một kết quả.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao phải bỏ trùng ngày trước?</summary>

Hai dòng cùng ngày làm số thứ tự tăng thêm, chuỗi bị cắt sai.

</details>

<details>
<summary><b>Câu 8:</b> Tìm khoảng trống bằng hàm nào?</summary>

`LEAD` hoặc `LAG`, so khoảng cách với dòng kề.

</details>

<details>
<summary><b>Câu 9:</b> Cắt lượt xem thành phiên truy cập theo quy tắc nào?</summary>

Cách lượt trước quá lâu, ví dụ 30 phút, thì tính là phiên mới.

</details>

### Phân bố

<details>
<summary><b>Câu 10:</b> Trung vị khác trung bình thế nào?</summary>

Trung vị là giá trị đứng giữa, không bị vài giá trị quá lớn kéo lệch.

</details>

<details>
<summary><b>Câu 11:</b> Số dòng chẵn thì trung vị tính sao?</summary>

Trung bình của hai dòng đứng giữa.

</details>

<details>
<summary><b>Câu 12:</b> MySQL có hàm <code>MEDIAN</code> không?</summary>

Không, phải tự tính bằng `ROW_NUMBER` và `COUNT(*) OVER ()`.

</details>

<details>
<summary><b>Câu 13:</b> Chia số tiền thành từng khoảng 50 bằng biểu thức nào?</summary>

`FLOOR(amount / 50) * 50`.

</details>

### Khách hàng

<details>
<summary><b>Câu 14:</b> Cohort là gì?</summary>

Nhóm khách có cùng thời điểm bắt đầu.

</details>

<details>
<summary><b>Câu 15:</b> Bước đầu tiên của phân tích cohort?</summary>

Tìm lần đầu tiên của từng khách bằng `MIN`.

</details>

<details>
<summary><b>Câu 16:</b> Tỷ lệ quay lại tính thế nào?</summary>

Số khách của nhóm còn hoạt động ở tháng thứ n chia cho số khách ban đầu của nhóm.

</details>

<details>
<summary><b>Câu 17:</b> Nhóm mới nhất có tỷ lệ 0 thì kết luận gì?</summary>

Chưa kết luận được, vì chưa đủ thời gian.

</details>

<details>
<summary><b>Câu 18:</b> Phễu đo điều gì?</summary>

Số người còn lại sau từng bước của một quy trình.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao phải <code>COUNT(DISTINCT user_id)</code> trong phễu?</summary>

Một người có thể làm một bước nhiều lần.

</details>

<details>
<summary><b>Câu 20:</b> Sắp theo cột <code>ENUM</code> thì theo thứ tự nào?</summary>

Thứ tự khai báo các giá trị, không phải bảng chữ cái.

</details>

### Lịch

<details>
<summary><b>Câu 21:</b> Điều kiện để hai khoảng thời gian chồng nhau?</summary>

`a.start < b.end AND b.start < a.end`.

</details>

<details>
<summary><b>Câu 22:</b> Họp 8 tới 10 giờ và 10 tới 11 giờ có trùng không?</summary>

Không, khi dùng dấu `<`.

</details>

<details>
<summary><b>Câu 23:</b> <code>a.id &lt; b.id</code> trong câu tự nối để làm gì?</summary>

Mỗi cặp chỉ xét một lần và không so một dòng với chính nó.

</details>

### Thực tế

<details>
<summary><b>Câu 24:</b> OLTP khác OLAP thế nào?</summary>

OLTP xử lý nhiều giao dịch nhỏ, OLAP phân tích ít câu hỏi nhưng quét rất nhiều dòng.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao kho phân tích lưu theo cột?</summary>

Tính trên một cột chỉ cần đọc cột đó, không đọc cả dòng.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao không nên chạy báo cáo nặng trên database chính?</summary>

Làm chậm người dùng đang thao tác. Dùng máy bản sao hoặc bảng tổng hợp.

</details>

<details>
<summary><b>Câu 27:</b> Trung bình của các số trung bình có đúng không?</summary>

Thường là sai, vì các nhóm có số lượng khác nhau.

</details>

<details>
<summary><b>Câu 28:</b> Tăng 50% rồi giảm 50% thì còn bao nhiêu?</summary>

75% so với ban đầu.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao phải để ý múi giờ khi báo cáo theo tháng?</summary>

Giao dịch gần nửa đêm có thể rơi vào ngày, tháng khác nhau tùy múi giờ.

</details>

<details>
<summary><b>Câu 30:</b> Quy tắc 80/20 trong SQL dùng kỹ thuật nào?</summary>

Cộng dồn doanh thu từ cao xuống bằng `SUM() OVER` rồi so với tổng.

</details>

---

| [« Bài 14: Dữ liệu JSON](./14-json-data.md) | [Về đầu trang](#bài-15-những-câu-hỏi-mà-sếp-hay-hỏi-analytical-queries) | [Bài 16: MySQL và PostgreSQL »](./16-mysql-and-postgresql.md) |
| :--- | :---: | ---: |
