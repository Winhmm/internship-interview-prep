# Bài 2: Hỏi MySQL "anh định làm thế nào?" (Execution Plans)

> **Database · Hiệu năng · Bài 2/5**
>
> Câu truy vấn chậm. Bạn đoán: chắc thiếu index, thêm một cái, vẫn chậm. Thêm cái nữa. Đoán mò như vậy có thể mất cả ngày. `EXPLAIN` cho biết chính xác MySQL đi đường nào, và `EXPLAIN ANALYZE` cho biết nó **mất thời gian ở đâu**. Đọc được hai thứ này là hết phải đoán.

**Sau bài này bạn sẽ nắm được:**

- [x] Đọc bảng `EXPLAIN`: nhìn cột nào trước, cột nào sau
- [x] Xếp hạng các kiểu truy cập từ tốt tới tệ
- [x] Đọc cây `EXPLAIN ANALYZE` từ trong ra ngoài, tìm bước tốn nhất
- [x] Nhận ra khi MySQL ước lượng sai, và cách giúp nó
- [x] Hiểu MySQL nối bảng bằng cách nào

**Bản đồ bài học:**

```mermaid
mindmap
  root((EXPLAIN))
    Bảng EXPLAIN
      type
      key
      rows
      Extra
    EXPLAIN ANALYZE
      Thời gian thật
      Số dòng thật
      loops
    Nối bảng
      Nested loop
      Hash join
    Ước lượng sai
      ANALYZE TABLE
      Histogram
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Chạy script ở mục 1 rồi gõ lại **từng** câu. Đọc suông bài này thì quên ngay.
> 2. Trước khi chạy `EXPLAIN`, viết ra dự đoán: dùng index nào, bao nhiêu dòng. Sai ở đâu là học được ở đó.
> 3. Khi dạy, chiếu một kế hoạch và hỏi đúng một câu: "bước nào tốn nhất?".

> [!NOTE]
> **Kiến thức cần có trước:** [Index](../sql/07-indexes.md), nhất là mục 2.3 về `EXPLAIN` căn bản.
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB. Thời gian và số ước lượng trên máy bạn sẽ khác, hãy nhìn **tỷ lệ** và **hình dạng** của kế hoạch.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Dữ liệu đủ lớn để thấy khác biệt](#1-dữ-liệu-đủ-lớn-để-thấy-khác-biệt)
2. [Bảng EXPLAIN: nhìn đâu trước?](#2-bảng-explain-nhìn-đâu-trước)
3. [EXPLAIN ANALYZE: chạy thật, đo thật](#3-explain-analyze-chạy-thật-đo-thật)
4. [MySQL nối hai bảng bằng cách nào?](#4-mysql-nối-hai-bảng-bằng-cách-nào)
5. [Khi MySQL đoán sai](#5-khi-mysql-đoán-sai)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Chị Thảo giao hàng, mười hai điểm một buổi. Hôm nào cũng về muộn. Chị nghĩ tại xe yếu, định mua xe mới.

Anh trai chị bảo: "Khoan. Hôm nay em **ghi giờ** ở từng điểm đi". Tối về, tờ giấy ghi:

- Đi đường: 1 tiếng 40 phút.
- Chờ thang máy ở **một** chung cư: 55 phút, vì có 5 đơn ở đó mà mỗi đơn chị xuống xe lấy một lần, đi lên một lần.
- Còn lại: 30 phút.

Xe không có lỗi gì. Chỉ cần cầm cả 5 đơn lên một lượt.

Trước khi đi, chị cũng nhìn bản đồ: ứng dụng chỉ đường **dự tính** 2 tiếng. Nó không biết chung cư kia có thang máy chậm. Dự tính là một chuyện, giờ thật là chuyện khác.

![Tờ giấy ghi giờ từng điểm, một chỗ chiếm gần hết thời gian](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-performance/02-story.png)

Đối chiếu sang MySQL:

- Bản đồ dự tính là `EXPLAIN`: chưa chạy, chỉ **ước lượng**.
- Tờ giấy ghi giờ là `EXPLAIN ANALYZE`: chạy thật, đo từng bước.
- Lên xuống thang máy 5 lần là `loops=5`.
- Ứng dụng không biết thang máy chậm là **thống kê cũ hoặc thiếu**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Execution plan (kế hoạch)** | Các bước MySQL sẽ làm để trả lời | Lộ trình giao hàng |
| **Cost** | Điểm ước lượng độ tốn kém | "Dự tính 2 tiếng" |
| **Full table scan** | Đọc mọi dòng của bảng | Gõ cửa từng nhà trong phố |
| **Filesort** | Sắp xếp kết quả vì không có index đúng thứ tự | Xếp lại chồng đơn trước khi đi |
| **Nested loop** | Với mỗi dòng bảng này, đi tìm bên bảng kia | Mỗi đơn một lần lên thang máy |
| **Histogram** | Thống kê phân bố giá trị của một cột | Biết phố nào đông, phố nào vắng |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Đọc được `EXPLAIN` và `EXPLAIN ANALYZE` |
| **Lần hai** | 4, 5 | Hiểu cách nối bảng, sửa ước lượng sai |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi phỏng vấn về kế hoạch |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Dữ liệu đủ lớn để thấy khác biệt

Bảng vài dòng thì cách nào cũng nhanh. Script này tạo 50 nghìn khách, 400 nghìn đơn, 2 nghìn sản phẩm, 800 nghìn dòng chi tiết. Dùng chung cho bài 3 và bài 4:

<details>
<summary><b>Bấm để mở script tạo dữ liệu</b> (chép toàn bộ và chạy một lần)</summary>

```sql
SET SESSION cte_max_recursion_depth = 1000000;

CREATE TABLE customers (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(30) NOT NULL,
    email VARCHAR(50) NOT NULL,
    city VARCHAR(20) NOT NULL,
    created_at DATETIME NOT NULL
);

CREATE TABLE products (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(30) NOT NULL,
    category_id INT NOT NULL,
    price INT NOT NULL
);

CREATE TABLE orders (
    id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    status VARCHAR(10) NOT NULL,
    total INT NOT NULL,
    created_at DATETIME NOT NULL
);

CREATE TABLE order_items (
    id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL
);

INSERT INTO customers (name, email, city, created_at)
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 50000)
SELECT CONCAT('user', i), CONCAT('user', i, '@mail.com'), ELT(1 + i % 5, 'Huế', 'Hà Nội', 'Đà Nẵng', 'Cần Thơ', 'TP.HCM'), '2024-01-01' + INTERVAL i * 20 MINUTE FROM n;

INSERT INTO products (name, category_id, price)
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 2000)
SELECT CONCAT('product', i), 1 + i % 40, 10 + i % 500 FROM n;

INSERT INTO orders (customer_id, status, total, created_at)
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 400000)
SELECT 1 + (i * 7919) % 50000, IF(i % 100 = 0, 'NEW', IF(i % 20 = 1, 'CANCELLED', 'DONE')), 50 + (i * 37) % 5000, '2024-06-01' + INTERVAL i * 3 MINUTE FROM n;

INSERT INTO order_items (order_id, product_id, quantity)
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 800000)
SELECT 1 + i % 400000, 1 + (i * 31) % 2000, 1 + i % 3 FROM n;

ANALYZE TABLE customers, products, orders, order_items;
```

</details>

Chưa có index nào ngoài khóa chính. Đó là chủ ý.

---

## 2. Bảng EXPLAIN: nhìn đâu trước?

```sql
EXPLAIN SELECT id, total FROM orders WHERE customer_id = 777;
```

**Kết quả:**

```text
+----+-------------+--------+------------+------+---------------+------+---------+------+--------+----------+-------------+
| id | select_type | table  | partitions | type | possible_keys | key  | key_len | ref  | rows   | filtered | Extra       |
+----+-------------+--------+------------+------+---------------+------+---------+------+--------+----------+-------------+
|  1 | SIMPLE      | orders | NULL       | ALL  | NULL          | NULL | NULL    | NULL | 399156 |       10 | Using where |
+----+-------------+--------+------------+------+---------------+------+---------+------+--------+----------+-------------+
1 row in set
```

Đọc theo thứ tự này:

| Cột | Hỏi gì | Ở trên |
| :--- | :--- | :--- |
| `type` | Đi tìm bằng **kiểu** nào? | `ALL`: đọc cả bảng |
| `key` | **Thật sự** dùng index nào? | `NULL`: không có |
| `rows` | Ước lượng phải đọc bao nhiêu dòng? | Gần 400 nghìn |
| `filtered` | Bao nhiêu phần trăm còn lại sau khi lọc? | 10%: chỉ là **đoán** |
| `Extra` | Có việc gì thêm? | `Using where`: đọc lên rồi mới lọc |

Thêm index, hỏi lại:

```sql
CREATE INDEX idx_orders_customer ON orders (customer_id);

EXPLAIN SELECT id, total FROM orders WHERE customer_id = 777;
```

**Kết quả:**

```text
+----+-------------+--------+------------+------+---------------------+---------------------+---------+-------+------+----------+-------+
| id | select_type | table  | partitions | type | possible_keys       | key                 | key_len | ref   | rows | filtered | Extra |
+----+-------------+--------+------------+------+---------------------+---------------------+---------+-------+------+----------+-------+
|  1 | SIMPLE      | orders | NULL       | ref  | idx_orders_customer | idx_orders_customer | 4       | const |    8 |      100 | NULL  |
+----+-------------+--------+------------+------+---------------------+---------------------+---------+-------+------+----------+-------+
1 row in set
```

### 2.1. Cột type, xếp từ tốt tới tệ

| `type` | Nghĩa | Ví dụ |
| :--- | :--- | :--- |
| `const` | Đúng một dòng, tìm bằng khóa chính hoặc `UNIQUE` | `WHERE id = 5` |
| `eq_ref` | Khi nối: mỗi dòng bên này khớp đúng một dòng bên kia | `JOIN customers ON customers.id = ...` |
| `ref` | Vài dòng, qua index thường | `WHERE customer_id = 777` |
| `range` | Một khoảng trên index | `BETWEEN`, `>`, `IN (...)`, `LIKE 'an%'` |
| `index` | Đọc **cả index** | `COUNT(*)`, hoặc sắp xếp theo index |
| `ALL` | Đọc **cả bảng** | Không có index dùng được |

`index` nghe hay nhưng gần tệ như `ALL`: vẫn là đọc hết, chỉ là đọc thứ nhỏ hơn.

> **`ALL` không phải lúc nào cũng xấu.** Bảng 50 dòng thì đọc hết là nhanh nhất. Câu cần 60% số dòng cũng vậy, tra index rồi nhảy qua nhảy lại còn chậm hơn.

### 2.2. Cột Extra

| `Extra` | Nghĩa | Tốt hay xấu |
| :--- | :--- | :--- |
| `Using index` | Mọi cột cần đã có trong index | Rất tốt |
| `Using index condition` | Lọc bớt ngay trong index trước khi đọc dòng | Tốt |
| `Using where` | Lọc sau khi đọc dòng | Bình thường, xem kèm `rows` |
| `Using filesort` | Phải sắp xếp | Đáng lo khi nhiều dòng |
| `Using temporary` | Phải tạo bảng tạm | Đáng lo khi nhiều dòng |

![Thang xếp hạng các kiểu truy cập](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-performance/02-types.png)

---

## 3. EXPLAIN ANALYZE: chạy thật, đo thật

```sql
EXPLAIN ANALYZE
SELECT c.city, COUNT(*) AS orders
FROM customers AS c
JOIN orders AS o ON o.customer_id = c.id
WHERE o.created_at >= '2026-09-01'
GROUP BY c.city;
```

**Kết quả:**

```text
-> Table scan on <temporary>  (actual time=88.3..88.3 rows=5 loops=1)
    -> Aggregate using temporary table  (actual time=88.3..88.3 rows=5 loops=1)
        -> Nested loop inner join  (cost=86759 rows=133039) (actual time=75.8..86.8 rows=5441 loops=1)
            -> Filter: (o.created_at >= TIMESTAMP'2026-09-01 00:00:00')  (cost=40196 rows=133039) (actual
                  time=75.8..77.2 rows=5441 loops=1)
                -> Table scan on o  (cost=40196 rows=399156) (actual time=0.175..60.7 rows=400000 loops=1)
            -> Single-row index lookup on c using PRIMARY (id=o.customer_id)  (cost=0.25 rows=1) (actual
                  time=0.00161..0.00164 rows=1 loops=5441)
```

Đọc **từ trong ra ngoài**: dòng thụt vào sâu nhất chạy trước. Mỗi dòng có hai phần:

```text
(cost=... rows=...)                                    ước lượng, trước khi chạy
(actual time=ĐẦU..CUỐI rows=... loops=...)             đo được, khi chạy
```

- `actual time=0.05..95`: dòng đầu tiên ra sau 0,05 ms, dòng cuối sau 95 ms.
- `rows` là số dòng **mỗi vòng**, `loops` là số vòng. Tổng thời gian của một bước là **thời gian cuối × loops**.
- Tìm bước có tổng lớn nhất. Đó là chỗ cần sửa. Những chỗ khác, kệ.

Ở trên, phần lớn thời gian nằm ở **quét cả bảng `orders`** để lọc theo ngày. Bước tra `customers` lặp nhiều vòng, nhưng mỗi vòng chỉ một chút.

Sửa đúng chỗ đó:

```sql
CREATE INDEX idx_orders_created ON orders (created_at);

EXPLAIN ANALYZE
SELECT c.city, COUNT(*) AS orders
FROM customers AS c
JOIN orders AS o ON o.customer_id = c.id
WHERE o.created_at >= '2026-09-01'
GROUP BY c.city;
```

**Kết quả:**

```text
-> Table scan on <temporary>  (actual time=11.2..11.2 rows=5 loops=1)
    -> Aggregate using temporary table  (actual time=11.2..11.2 rows=5 loops=1)
        -> Nested loop inner join  (cost=4353 rows=5441) (actual time=0.399..9.75 rows=5441 loops=1)
            -> Index range scan on o using idx_orders_created over ('2026-09-01 00:00:00' <= created_at), with index
                  condition: (o.created_at >= TIMESTAMP'2026-09-01 00:00:00')  (cost=2449 rows=5441) (actual
                  time=0.391..3.93 rows=5441 loops=1)
            -> Single-row index lookup on c using PRIMARY (id=o.customer_id)  (cost=0.25 rows=1) (actual
                  time=0.0009..0.0009 rows=1 loops=5441)
```

> [!CAUTION]
> `EXPLAIN ANALYZE` **chạy thật** câu lệnh. Câu mất 10 phút thì nó cũng mất 10 phút. Với câu nặng, xem `EXPLAIN` thường trước.

![Đọc cây từ trong ra ngoài, nhân thời gian với số vòng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-performance/02-tree.png)

---

## 4. MySQL nối hai bảng bằng cách nào?

**Nested loop**: lấy từng dòng bảng này, tra index ở bảng kia. Rất nhanh khi bên ngoài ít dòng và bên trong **có index**.

**Hash join** (từ 8.0.18): đọc hết bảng nhỏ, dựng một bảng băm trong bộ nhớ, rồi đọc bảng lớn và dò. Dùng khi không có index để nối:

```sql
EXPLAIN FORMAT=TREE
SELECT COUNT(*)
FROM order_items AS i
JOIN orders AS o ON o.id = i.order_id
WHERE o.status = 'NEW';

EXPLAIN FORMAT=TREE
SELECT COUNT(*)
FROM order_items AS i
JOIN products AS p ON p.price = i.quantity;
```

**Kết quả:**

```text
-> Aggregate: count(0)  (cost=367813 rows=1)
    -> Nested loop inner join  (cost=359827 rows=79860)
        -> Table scan on i  (cost=80317 rows=798600)
        -> Filter: (o.`status` = 'NEW')  (cost=0.25 rows=0.1)
            -> Single-row index lookup on o using PRIMARY (id=i.order_id)  (cost=0.25 rows=1)

-> Aggregate: count(0)  (cost=176e+6 rows=1)
    -> Inner hash join (i.quantity = p.price)  (cost=160e+6 rows=160e+6)
        -> Table scan on i  (cost=4.23 rows=798600)
        -> Hash
            -> Table scan on p  (cost=202 rows=2000)
```

Câu đầu nối theo khóa chính của `orders`. Câu sau nối hai cột không có index: `hash join`. Thấy `hash join` trong một câu phải chạy thường xuyên trên bảng lớn thì hỏi ngay: có thiếu index cho cột nối không?

**Thứ tự nối** do optimizer chọn, không theo thứ tự bạn viết. Nó cố bắt đầu từ bảng còn **ít dòng nhất sau khi lọc**. Vì vậy index cho cột lọc và cột nối quan trọng như nhau.

---

## 5. Khi MySQL đoán sai

Optimizer chọn đường dựa trên **thống kê**, không phải dữ liệu thật. So hai con số `rows`: ước lượng và thực tế. Lệch gấp mười, gấp trăm thì kế hoạch dễ sai.

`status = 'NEW'` chỉ có 1% số đơn. MySQL có biết không?

```sql
EXPLAIN ANALYZE SELECT COUNT(*) FROM orders WHERE status = 'NEW';
```

**Kết quả:**

```text
    -> Filter: (orders.`status` = 'NEW')  (cost=40196 rows=39916) (actual time=0.172..58.9 rows=4000 loops=1)
```

Nó đoán 10%, vì cột không có index nên không có thống kê gì. Tạo **histogram** cho cột đó:

```sql
ANALYZE TABLE orders UPDATE HISTOGRAM ON status;

EXPLAIN ANALYZE SELECT COUNT(*) FROM orders WHERE status = 'NEW';
```

**Kết quả:**

```text
| shop_big.orders | histogram | status   | Histogram statistics created for column 'status'. |
    -> Filter: (orders.`status` = 'NEW')  (cost=40196 rows=3972) (actual time=0.176..57.6 rows=4000 loops=1)
```

Giờ ước lượng gần khớp thực tế. Câu này không nhanh hơn, vì vẫn phải quét, nhưng trong một câu nối năm bảng, biết đúng "chỉ còn 4 nghìn dòng" sẽ làm optimizer chọn thứ tự nối khác hẳn.

| Dấu hiệu | Việc cần làm |
| :--- | :--- |
| Vừa nạp, vừa xóa rất nhiều dữ liệu | `ANALYZE TABLE t;` |
| Cột lọc có phân bố lệch, không có index | Tạo histogram |
| Đã đúng thống kê mà vẫn chọn dở | Gợi ý: `/*+ INDEX(o idx_ten) */`, và ghi chú lý do |

Gợi ý là cách cuối cùng. Dữ liệu thay đổi, đường tốt hôm nay có thể là đường tệ năm sau, mà gợi ý thì không tự đổi.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. `possible_keys` có mà `key` là `NULL`?

Optimizer thấy index nhưng tính ra quét cả bảng rẻ hơn. Thường vì điều kiện giữ lại quá nhiều dòng.

### 6.2. `key_len` để làm gì?

Cho biết dùng được **mấy cột** của index gộp. Index `(customer_id, status)` mà `key_len` là 4 thì chỉ phần `customer_id` (INT, 4 byte) được dùng.

### 6.3. Kế hoạch trên máy mình khác trên máy chủ?

Dữ liệu khác thì kế hoạch khác. Bảng 100 dòng trên máy bạn không nói lên điều gì về bảng 10 triệu dòng. Thử với dữ liệu có **kích thước và phân bố** gần thật.

### 6.4. `rows` nhân nhau nghĩa là gì?

Trong `EXPLAIN` dạng bảng, mỗi dòng là một bảng được nối. Nhân `rows` của chúng ra **xấp xỉ** số lần phải đụng tới dữ liệu. 1000 × 1000 là một triệu, dù kết quả chỉ có 5 dòng.

### 6.5. PostgreSQL có giống không?

Có `EXPLAIN ANALYZE`, đọc cũng từ trong ra ngoài. Thêm `BUFFERS` thì biết đọc bao nhiêu trang từ bộ nhớ, từ đĩa. Từ hay gặp: `Seq Scan` là quét cả bảng, `Index Only Scan` là covering index.

---

## 7. Đoán kết quả

### 7.1. Bước nào tốn nhất?

```text
-> Nested loop inner join           (actual time=0.1..950 rows=20000 loops=1)
    -> Table scan on a              (actual time=0.05..40 rows=20000 loops=1)
    -> Index lookup on b            (actual time=0.04..0.045 rows=1 loops=20000)
```

<details>
<summary><b>Xem đáp án</b></summary>

Bước tra `b`: 0,045 ms × 20.000 vòng = **900 ms**. Nhìn con số 0,045 tưởng nhỏ. Cách giảm: bớt số dòng của `a` **trước khi** nối, không phải làm nhanh từng lần tra.

</details>

### 7.2. Dùng index nào?

Có hai index: `(status)` và `(created_at)`. Câu: `WHERE status = 'DONE' AND created_at >= hôm qua`. `DONE` chiếm 94%.

<details>
<summary><b>Xem đáp án</b></summary>

`(created_at)`. Nó thu hẹp từ 400 nghìn xuống vài trăm dòng, còn `status` gần như không loại được ai. Tốt hơn nữa là index gộp `(status, created_at)`: vào đúng `DONE`, rồi đi theo khoảng ngày.

</details>

---

## 8. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `type: ALL` trên bảng lớn | Thiếu index, hoặc [cách viết làm mất index](../sql/07-indexes.md#10-functional-index-và-những-cách-viết-làm-mất-index) | Thêm index, sửa điều kiện |
| Thêm index mà `key` không đổi | Index không khớp điều kiện, hoặc lọc được quá ít | Xem lại thứ tự cột, độ chọn lọc |
| Ước lượng `rows` sai xa thực tế | Thống kê cũ | `ANALYZE TABLE`, histogram |
| `Using temporary; Using filesort` | `GROUP BY` và `ORDER BY` khác cột | Đánh index theo cột gom nhóm, sắp theo cùng cột |
| `EXPLAIN` đẹp mà vẫn chậm | Đang chờ khóa, hoặc trả về quá nhiều dòng | Xem [theo dõi và tìm lỗi](../administration/03-monitoring-and-troubleshooting.md) |

---

## 9. Tóm tắt nhanh

- `EXPLAIN` là dự tính, `EXPLAIN ANALYZE` là đo thật (và chạy thật).
- Nhìn `type`, `key`, `rows`, rồi `Extra`.
- `const`, `eq_ref`, `ref`, `range` là tốt. `index`, `ALL` là đọc hết.
- Đọc cây từ trong ra ngoài. Tổng của một bước là thời gian cuối × `loops`.
- Ước lượng lệch xa thì cập nhật thống kê, tạo histogram.
- Sửa **bước tốn nhất**, rồi đo lại.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Đoán type

Đoán `type` cho: (a) `WHERE id = 10`, (b) `WHERE id > 399000`, (c) `WHERE total = 500`, (d) `SELECT COUNT(*) FROM orders`.

<details>
<summary><b>Lời giải</b></summary>

(a) `const`. (b) `range`. (c) `ALL`, vì `total` không có index. (d) `index`: đọc hết một index, MySQL chọn cái nhỏ nhất.

</details>

### 10.2. Vừa: Tìm và sửa

Mười sản phẩm bán được nhiều nhất trong tháng 6/2026. Chạy `EXPLAIN ANALYZE`, tìm bước tốn nhất, thêm **một** index để nhanh hơn rõ rệt.

```sql
SELECT i.product_id, SUM(i.quantity) AS sold
FROM orders AS o
JOIN order_items AS i ON i.order_id = o.id
WHERE o.created_at >= '2026-06-01' AND o.created_at < '2026-07-01'
GROUP BY i.product_id
ORDER BY sold DESC
LIMIT 10;
```

<details>
<summary><b>Gợi ý</b></summary>

Lọc ngày đã có index. Từ đơn đi tìm chi tiết thì dựa vào cột nào?

</details>

<details>
<summary><b>Lời giải</b></summary>

Trước khi có index:

**Kết quả:**

```text
+------------+------+
| product_id | sold |
+------------+------+
|        370 |   33 |
|        928 |   33 |
...
+------------+------+
10 rows in set (623 ms)
```

`order_items` không có index theo `order_id`, nên phải đọc cả 800 nghìn dòng. Thêm:

```sql
CREATE INDEX idx_items_order ON order_items (order_id, product_id, quantity);
```

**Kết quả:**

```text
+------------+------+
| product_id | sold |
+------------+------+
|        370 |   33 |
|        928 |   33 |
...
+------------+------+
10 rows in set (28 ms)
```

Thêm `product_id` và `quantity` vào index để thành covering index: không phải quay về bảng lấy hai cột đó.

</details>

### 10.3. Khó: Giải thích một nghịch lý

Bảng `orders` có index `(created_at)`. Câu lọc **7 ngày** gần nhất dùng index. Đổi thành **300 ngày** thì `EXPLAIN` hiện `ALL`. Đồng nghiệp nói MySQL bị lỗi và muốn ép dùng index. Bạn trả lời sao?

<details>
<summary><b>Lời giải</b></summary>

Không phải lỗi. Index `(created_at)` chỉ chứa ngày và khóa chính. Với mỗi dòng tìm được, MySQL phải nhảy về bảng lấy các cột khác, và các lần nhảy đó nằm **rải rác**. Vài nghìn lần thì rẻ hơn đọc cả bảng. Một phần ba bảng thì đọc tuần tự từ đầu tới cuối rẻ hơn.

Chứng minh bằng số: chạy `EXPLAIN ANALYZE` hai lần, một lần bình thường, một lần có `/*+ INDEX(orders idx_orders_created) */`, so thời gian thật.

Nếu câu 300 ngày thật sự cần nhanh: covering index chứa đủ cột cần, hoặc bảng tổng hợp theo ngày.

</details>

---

## 11. Câu hỏi ôn tập

### EXPLAIN

<details>
<summary><b>Câu 1:</b> <code>EXPLAIN</code> và <code>EXPLAIN ANALYZE</code> khác nhau thế nào?</summary>

`EXPLAIN` chỉ ước lượng, không chạy. `EXPLAIN ANALYZE` chạy thật và đo từng bước.

</details>

<details>
<summary><b>Câu 2:</b> Nên nhìn cột nào trước?</summary>

`type`, `key`, `rows`, rồi `Extra`.

</details>

<details>
<summary><b>Câu 3:</b> <code>type: ALL</code> nghĩa là gì?</summary>

Đọc cả bảng.

</details>

<details>
<summary><b>Câu 4:</b> <code>type: const</code> nghĩa là gì?</summary>

Tìm đúng một dòng bằng khóa chính hoặc `UNIQUE`.

</details>

<details>
<summary><b>Câu 5:</b> <code>ref</code> và <code>eq_ref</code> khác nhau thế nào?</summary>

`eq_ref` khớp đúng một dòng khi nối, `ref` có thể khớp nhiều dòng.

</details>

<details>
<summary><b>Câu 6:</b> <code>type: index</code> có tốt không?</summary>

Không hẳn. Nó đọc hết index, chỉ đỡ hơn đọc cả bảng.

</details>

<details>
<summary><b>Câu 7:</b> <code>possible_keys</code> khác <code>key</code> thế nào?</summary>

Index có thể dùng, và index thật sự được chọn.

</details>

<details>
<summary><b>Câu 8:</b> <code>Using index</code> nghĩa là gì?</summary>

Mọi cột cần thiết có sẵn trong index, không phải đọc bảng.

</details>

<details>
<summary><b>Câu 9:</b> <code>Using filesort</code> có nghĩa là sắp xếp trên đĩa không?</summary>

Không nhất thiết. Nó nghĩa là phải sắp xếp, trong bộ nhớ nếu đủ chỗ.

</details>

<details>
<summary><b>Câu 10:</b> <code>key_len</code> cho biết gì?</summary>

Dùng được bao nhiêu phần của index gộp.

</details>

<details>
<summary><b>Câu 11:</b> <code>ALL</code> có phải lúc nào cũng xấu không?</summary>

Không. Bảng nhỏ hoặc cần phần lớn số dòng thì đọc hết là nhanh nhất.

</details>

### EXPLAIN ANALYZE

<details>
<summary><b>Câu 12:</b> Đọc cây kế hoạch theo chiều nào?</summary>

Từ trong ra ngoài, dòng thụt sâu nhất chạy trước.

</details>

<details>
<summary><b>Câu 13:</b> <code>loops=5000</code> nghĩa là gì?</summary>

Bước đó được lặp lại 5000 lần.

</details>

<details>
<summary><b>Câu 14:</b> Tính tổng thời gian của một bước thế nào?</summary>

Thời gian cuối của mỗi vòng nhân với số vòng.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao phải cẩn thận khi chạy <code>EXPLAIN ANALYZE</code>?</summary>

Nó chạy thật câu lệnh, câu nặng thì cũng nặng y như vậy.

</details>

<details>
<summary><b>Câu 16:</b> Tìm chỗ cần sửa bằng cách nào?</summary>

Bước có tổng thời gian lớn nhất.

</details>

### Nối bảng

<details>
<summary><b>Câu 17:</b> Nested loop hoạt động thế nào?</summary>

Với mỗi dòng bảng ngoài, tra bảng trong qua index.

</details>

<details>
<summary><b>Câu 18:</b> Hash join dùng khi nào?</summary>

Khi cột nối không có index phù hợp.

</details>

<details>
<summary><b>Câu 19:</b> Hash join hoạt động thế nào?</summary>

Dựng bảng băm từ bảng nhỏ, rồi đọc bảng lớn và dò.

</details>

<details>
<summary><b>Câu 20:</b> Thứ tự nối do ai quyết định?</summary>

Optimizer, thường bắt đầu từ bảng còn ít dòng nhất sau khi lọc.

</details>

<details>
<summary><b>Câu 21:</b> Cột nào cần index khi <code>JOIN</code>?</summary>

Cột nối của bảng bên trong, và cột lọc.

</details>

### Thống kê

<details>
<summary><b>Câu 22:</b> Optimizer dựa vào đâu để ước lượng?</summary>

Thống kê của bảng, index và histogram.

</details>

<details>
<summary><b>Câu 23:</b> Khi nào nên chạy <code>ANALYZE TABLE</code>?</summary>

Sau khi nạp hoặc xóa nhiều dữ liệu, hoặc khi ước lượng lệch xa thực tế.

</details>

<details>
<summary><b>Câu 24:</b> Histogram giúp gì?</summary>

Cho biết phân bố giá trị của cột không có index.

</details>

<details>
<summary><b>Câu 25:</b> Cột lọc không có index và histogram thì MySQL đoán thế nào?</summary>

Dùng tỷ lệ mặc định, như 10% cho phép so sánh bằng.

</details>

<details>
<summary><b>Câu 26:</b> Có nên ép MySQL dùng index bằng gợi ý không?</summary>

Chỉ là cách cuối cùng, vì dữ liệu đổi mà gợi ý không tự đổi.

</details>

### Thực tế

<details>
<summary><b>Câu 27:</b> Có index mà không dùng, lý do hay gặp nhất?</summary>

Điều kiện giữ lại quá nhiều dòng, hoặc cách viết làm mất index.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao kế hoạch trên máy mình khác máy chủ?</summary>

Kích thước và phân bố dữ liệu khác nhau.

</details>

<details>
<summary><b>Câu 29:</b> Tương đương của quét cả bảng trong PostgreSQL tên gì?</summary>

`Seq Scan`.

</details>

<details>
<summary><b>Câu 30:</b> <code>EXPLAIN</code> đẹp mà câu lệnh vẫn chậm thì nghi gì?</summary>

Đang chờ khóa, máy quá tải, hoặc trả về quá nhiều dòng.

</details>

---

| [« Bài 1: Bên trong InnoDB](./01-innodb-architecture.md) | [Về đầu trang](#bài-2-hỏi-mysql-anh-định-làm-thế-nào-execution-plans) | [Bài 3: Tối ưu truy vấn »](./03-query-optimization.md) |
| :--- | :---: | ---: |
