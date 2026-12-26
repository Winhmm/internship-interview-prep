# Bài 3: Mười cách làm câu truy vấn nhanh hơn (Query Optimization)

> **Database · Hiệu năng · Bài 3/5**
>
> Đa số câu truy vấn chậm không cần máy chủ mạnh hơn, cũng không cần Redis. Chúng chỉ đang làm **việc thừa**: đọc dòng không dùng, sắp xếp thứ sẽ bỏ đi, hỏi năm nghìn lần thứ có thể hỏi một lần. Bài này đi qua mười kiểu thừa hay gặp, kiểu nào cũng đo trước và sau.

**Sau bài này bạn sẽ nắm được:**

- [x] Quy trình bốn bước để xử lý một câu chậm
- [x] Viết điều kiện để index dùng được
- [x] Chọn index gộp phục vụ cả lọc lẫn sắp xếp
- [x] Bỏ truy vấn con chạy lặp, bỏ `JOIN` thừa
- [x] Xóa, sửa hàng triệu dòng mà không làm nghẽn hệ thống

**Bản đồ bài học:**

```mermaid
mindmap
  root((Tối ưu))
    Quy trình
      Tìm
      Đo
      Sửa một chỗ
      Đo lại
    Đọc ít lại
      Điều kiện đúng cách
      Chỉ lấy cột cần
      Dừng sớm
    Đừng lặp
      Gom một lượt
      N cộng 1
    Ghi hàng loạt
      Gộp INSERT
      Xóa từng phần
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mỗi mục: đọc câu "trước", tự tìm chỗ thừa, rồi mới xem câu "sau".
> 2. Luôn ghi lại **hai con số**. "Nhanh hơn nhiều" không thuyết phục ai, "820 ms còn 3 ms" thì có.
> 3. Khi dạy, cho lớp thi: cùng một câu, nhóm nào giảm được nhiều nhất chỉ bằng một thay đổi.

> [!NOTE]
> **Kiến thức cần có trước:** [Index](../sql/07-indexes.md), [Đọc EXPLAIN](./02-execution-plans.md). Dữ liệu dùng lại từ [bài 2, mục 1](./02-execution-plans.md#1-dữ-liệu-đủ-lớn-để-thấy-khác-biệt).
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB. Thời gian là trung vị của vài lần chạy, máy bạn sẽ khác, hãy so **tỷ lệ**.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Quy trình bốn bước](#1-quy-trình-bốn-bước)
2. [Viết điều kiện cho index dùng được](#2-viết-điều-kiện-cho-index-dùng-được)
3. [Index phục vụ cả lọc lẫn sắp xếp](#3-index-phục-vụ-cả-lọc-lẫn-sắp-xếp)
4. [Lấy ít lại](#4-lấy-ít-lại)
5. [Bỏ truy vấn chạy lặp](#5-bỏ-truy-vấn-chạy-lặp)
6. [Lọc trước, nối sau](#6-lọc-trước-nối-sau)
7. [JOIN chỉ để lọc](#7-join-chỉ-để-lọc)
8. [Ghi và xóa hàng loạt](#8-ghi-và-xóa-hàng-loạt)
9. [Những chi tiết hay bị hỏi](#9-những-chi-tiết-hay-bị-hỏi)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán phở nhà Tâm sáng nào cũng đông, khách chờ hai mươi phút. Ba Tâm tính thuê thêm hai người.

Tâm đứng quan sát một buổi, ghi ra giấy:

- Bà bán rau ở cuối chợ. Mỗi tô phở, cô phụ chạy ra lấy **một nhúm** rau. Sáu mươi tô, sáu mươi lần.
- Tủ bát xếp theo **màu**. Cần tô lớn thì lục hết tủ.
- Ai gọi gì cũng dọn đủ sáu loại gia vị. Dọn lên rồi dọn xuống, chẳng ai đụng.

Hôm sau: mua một rổ rau đặt cạnh bếp, xếp bát theo **cỡ**, gia vị ai cần thì lấy. Không thuê thêm ai. Khách chờ sáu phút.

Không ai làm việc **chậm** cả. Họ chỉ làm rất nhiều việc **không cần làm**.

![Sáu mươi lần chạy ra chợ, tủ bát xếp theo màu, dọn đủ gia vị](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-performance/03-story.png)

Đối chiếu sang SQL:

- Chạy ra chợ sáu mươi lần là **truy vấn con lặp lại**, hoặc N+1.
- Tủ bát xếp theo màu là **index sai cột**.
- Dọn đủ sáu gia vị là `SELECT *`.
- Đứng ghi giấy là bước **đo**, bước hay bị bỏ qua nhất.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Slow query** | Câu truy vấn chạy lâu hơn mức cho phép | Khách chờ hai mươi phút |
| **SARGable** | Điều kiện viết theo cách index dùng được | Tủ xếp theo cỡ, hỏi theo cỡ |
| **N+1** | Một câu lấy danh sách, rồi mỗi dòng thêm một câu | Mỗi tô một lần chạy ra chợ |
| **Covering index** | Index chứa đủ mọi cột cần | Rổ rau cạnh bếp |
| **Chunk (lô)** | Chia việc lớn thành từng phần nhỏ | Rửa bát từng chồng |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4 | Bốn cách hiệu quả nhất, dùng được ngay |
| **Lần hai** | 5, 6, 7 | Viết lại truy vấn, tránh lặp |
| **Khi ôn phỏng vấn** | 8, 9 | Ghi hàng loạt, trả lời phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Quy trình bốn bước

| Bước | Làm gì | Công cụ |
| :---: | :--- | :--- |
| 1 | **Tìm** câu đáng sửa: chậm × chạy nhiều lần | [Slow query log](../administration/03-monitoring-and-troubleshooting.md) |
| 2 | **Xem** nó tốn ở bước nào | `EXPLAIN ANALYZE` |
| 3 | **Sửa một chỗ** | Viết lại, hoặc thêm index |
| 4 | **Đo lại** cùng dữ liệu | Không nhanh hơn thì **bỏ** thay đổi đó |

Câu 5 giây chạy mỗi tháng một lần thì kệ. Câu 50 ms chạy 200 lần mỗi giây mới là thủ phạm.

Trong phần bài tập của bài 2 bạn đã tạo index cho `order_items`. Xóa đi để đo lại từ đầu:

```sql
DROP INDEX idx_items_order ON order_items;
```

---

## 2. Viết điều kiện cho index dùng được

### 2.1. Đừng đặt hàm lên cột

Đơn trong ngày 1/9/2026. Cột `created_at` đã có index:

```sql
SELECT COUNT(*) FROM orders WHERE DATE(created_at) = '2026-09-01';
```

**Kết quả:**

```text
+----------+
| COUNT(*) |
+----------+
|      480 |
+----------+
1 row in set (34 ms)
```

```sql
SELECT COUNT(*) FROM orders WHERE created_at >= '2026-09-01' AND created_at < '2026-09-02';
```

**Kết quả:**

```text
+----------+
| COUNT(*) |
+----------+
|      480 |
+----------+
1 row in set (0.3 ms)
```

Index xếp theo `created_at`, không xếp theo `DATE(created_at)`. Để **cột đứng một mình** một bên, tính toán bên kia.

| Viết thế này | Đổi thành |
| :--- | :--- |
| `YEAR(created_at) = 2026` | `created_at >= '2026-01-01' AND created_at < '2027-01-01'` |
| `total * 1.1 > 1000` | `total > 1000 / 1.1` |
| `phone = 901234567` khi `phone` là chữ | `phone = '0901234567'` |
| `email LIKE '%@gmail.com'` | Cột tự sinh chứa tên miền, có index |

### 2.2. OR trên hai cột khác nhau

```sql
SELECT COUNT(*) FROM orders WHERE customer_id = 777 OR total = 4321;
```

**Kết quả:**

```text
+----------+
| COUNT(*) |
+----------+
|       88 |
+----------+
1 row in set (45 ms)
```

`total` không có index nên cả câu phải quét bảng, dù `customer_id` có. Một nhánh thiếu index là hỏng cả hai. Thêm index cho nhánh còn lại:

```sql
CREATE INDEX idx_orders_total ON orders (total);

SELECT COUNT(*) FROM orders WHERE customer_id = 777 OR total = 4321;
```

**Kết quả:**

```text
+----------+
| COUNT(*) |
+----------+
|       88 |
+----------+
1 row in set (0.4 ms)
```

MySQL dùng cả hai index rồi gộp (`index_merge`). Khi nó không chịu gộp, viết lại thành hai câu nối bằng `UNION`.

---

## 3. Index phục vụ cả lọc lẫn sắp xếp

Mười đơn `NEW` có giá trị lớn nhất, dạng câu hỏi có ở mọi trang quản lý:

```sql
EXPLAIN SELECT id, total, created_at FROM orders
WHERE status = 'NEW' ORDER BY total DESC LIMIT 10;
```

**Kết quả:**

```text
+----+-------------+--------+------------+-------+---------------+------------------+---------+------+------+----------+----------------------------------+
| id | select_type | table  | partitions | type  | possible_keys | key              | key_len | ref  | rows | filtered | Extra                            |
+----+-------------+--------+------------+-------+---------------+------------------+---------+------+------+----------+----------------------------------+
|  1 | SIMPLE      | orders | NULL       | index | NULL          | idx_orders_total | 4       | NULL |   10 |        1 | Using where; Backward index scan |
+----+-------------+--------+------------+-------+---------------+------------------+---------+------+------+----------+----------------------------------+
1 row in set
```

MySQL chọn đi ngược index `total` từ lớn xuống, gặp đơn nào không phải `NEW` thì **bỏ**, tới khi đủ mười. Cột `filtered` là 1: cứ trăm đơn mới giữ được một. Không có index `total` thì còn tệ hơn: đọc cả bảng rồi sắp xếp.

Thời gian hiện tại:

```sql
SELECT id, total FROM orders WHERE status = 'NEW' ORDER BY total DESC LIMIT 10;
```

**Kết quả:**

```text
+--------+-------+
| id     | total |
+--------+-------+
| 397700 |  4950 |
| 392700 |  4950 |
| 387700 |  4950 |
...
+--------+-------+
10 rows in set (14 ms)
```

Thêm index gộp hai cột:

```sql
CREATE INDEX idx_orders_status_total ON orders (status, total);

SELECT id, total FROM orders WHERE status = 'NEW' ORDER BY total DESC LIMIT 10;
```

**Kết quả:**

```text
+--------+-------+
| id     | total |
+--------+-------+
| 397700 |  4950 |
| 392700 |  4950 |
| 387700 |  4950 |
...
+--------+-------+
10 rows in set (0.3 ms)
```

Trong index `(status, total)`, mọi đơn `NEW` nằm **liền nhau và đã xếp sẵn** theo `total`. MySQL chỉ việc đi từ cuối lên mười bước rồi dừng.

**Công thức xếp cột trong index gộp:**

1. Cột so sánh **bằng** (`=`) đứng trước.
2. Rồi cột **sắp xếp**.
3. Rồi cột so sánh **khoảng** (`>`, `BETWEEN`).
4. Cuối cùng, vài cột chỉ để **đọc** (thành covering index).

![Công thức xếp cột: bằng, sắp xếp, khoảng, đọc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-performance/03-index-order.png)

---

## 4. Lấy ít lại

### 4.1. Chỉ lấy cột cần

Lấy hết mọi cột:

```sql
SELECT * FROM orders WHERE created_at >= '2026-06-01' AND created_at < '2026-07-01';
```

**Kết quả:**

```text
+--------+-------------+--------+-------+---------------------+
| id     | customer_id | status | total | created_at          |
+--------+-------------+--------+-------+---------------------+
| 350400 |       17601 | NEW    |  4850 | 2026-06-01 00:00:00 |
...
+--------+-------------+--------+-------+---------------------+
14400 rows in set (54 ms)
```

Chỉ lấy cột cần dùng:

```sql
SELECT created_at FROM orders WHERE created_at >= '2026-06-01' AND created_at < '2026-07-01';
```

**Kết quả:**

```text
+---------------------+
| created_at          |
+---------------------+
| 2026-06-01 00:00:00 |
...
+---------------------+
14400 rows in set (32 ms)
```

Cùng số dòng. Câu dưới đọc trọn trong index, không phải nhảy về bảng lần nào, và gửi qua mạng ít hơn.

`SELECT *` còn hại ở chỗ: thêm một cột to vào bảng, mọi câu cũ tự nhiên chậm đi.

### 4.2. Kiểm tra tồn tại thì đừng đếm

"Khách này đã từng mua chưa?" Viết `SELECT COUNT(*) ... > 0` là đếm hết rồi mới so. Chỉ cần biết **có một** là đủ:

```sql
SELECT EXISTS (SELECT 1 FROM orders WHERE customer_id = 777);
```

Spring Data: `existsByCustomerId` thay cho `countByCustomerId(...) > 0`.

---

## 5. Bỏ truy vấn chạy lặp

### 5.1. Truy vấn con phụ thuộc

Năm khách đầu tiên, mỗi người đã mua tổng cộng bao nhiêu món:

```sql
SELECT c.id, (SELECT SUM(i.quantity) FROM orders AS o JOIN order_items AS i ON i.order_id = o.id
              WHERE o.customer_id = c.id) AS items
FROM customers AS c
WHERE c.id <= 5;
```

**Kết quả:**

```text
+----+-------+
| id | items |
+----+-------+
|  1 |    32 |
...
+----+-------+
5 rows in set (3345 ms)
```

Năm khách mà đã lâu như vậy, vì mỗi khách một lần quét `order_items`. Thiếu index cho `order_id`. Thêm index:

```sql
CREATE INDEX idx_items_order ON order_items (order_id, product_id, quantity);
```

Chạy lại đúng câu đó:

```sql
SELECT c.id, (SELECT SUM(i.quantity) FROM orders AS o JOIN order_items AS i ON i.order_id = o.id
              WHERE o.customer_id = c.id) AS items
FROM customers AS c
WHERE c.id <= 5;
```

**Kết quả:**

```text
+----+-------+
| id | items |
+----+-------+
|  1 |    32 |
...
+----+-------+
5 rows in set (0.7 ms)
```

Bài học: **thấy truy vấn con chạy lặp thì trước hết xem bên trong có index chưa**. Có index rồi mà số vòng vẫn quá nhiều thì mới viết lại bằng `JOIN` và `GROUP BY`.

### 5.2. N+1 từ ứng dụng

Trong code Java, vòng lặp gọi `findById` 100 lần là 100 câu, mỗi câu một lượt đi về qua mạng. Lấy một lần: `WHERE id IN (...)`. Với JPA, xem [lỗi N+1](../../spring-boot/data/05-fetching-and-projections.md#1-nhìn-tận-mắt-n1).

---

## 6. Lọc trước, nối sau

Mười sản phẩm bán chạy nhất từ đầu tháng 6/2026, kèm tên:

```sql
SELECT p.name, SUM(i.quantity) AS sold
FROM orders AS o
JOIN order_items AS i ON i.order_id = o.id
JOIN products AS p ON p.id = i.product_id
WHERE o.created_at >= '2026-06-01'
GROUP BY p.id, p.name
ORDER BY sold DESC
LIMIT 10;
```

**Kết quả:**

```text
+------------+------+
| name       | sold |
+------------+------+
| product990 |  101 |
| product804 |  101 |
...
+------------+------+
10 rows in set (131 ms)
```

Tên sản phẩm được nối vào **mọi** dòng chi tiết, dù cuối cùng chỉ cần mười tên. Gom và cắt trước, nối tên sau:

```sql
SELECT p.name, t.sold
FROM (
    SELECT i.product_id, SUM(i.quantity) AS sold
    FROM orders AS o
    JOIN order_items AS i ON i.order_id = o.id
    WHERE o.created_at >= '2026-06-01'
    GROUP BY i.product_id
    ORDER BY sold DESC
    LIMIT 10
) AS t
JOIN products AS p ON p.id = t.product_id
ORDER BY t.sold DESC;
```

**Kết quả:**

```text
+------------+------+
| name       | sold |
+------------+------+
| product990 |  101 |
| product804 |  101 |
...
+------------+------+
10 rows in set (75 ms)
```

![Nối tên cho trăm nghìn dòng rồi bỏ, và gom xong mới nối mười tên](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-performance/03-join-late.png)

---

## 7. JOIN chỉ để lọc

"Khách ở Hà Nội có ít nhất một đơn đang `NEW`." Cách hay thấy:

```sql
SELECT COUNT(DISTINCT c.id) FROM customers AS c JOIN orders AS o ON o.customer_id = c.id
WHERE c.city = 'Hà Nội' AND o.status = 'NEW';
```

**Kết quả:**

```text
+----------------------+
| COUNT(DISTINCT c.id) |
+----------------------+
|                  500 |
+----------------------+
1 row in set (10 ms)
```

`JOIN` nhân dòng ra, rồi `DISTINCT` gộp lại. Hai việc triệt tiêu nhau. `EXISTS` nói đúng ý: chỉ cần **có**, gặp một là dừng.

```sql
SELECT COUNT(*) FROM customers AS c
WHERE c.city = 'Hà Nội' AND EXISTS (SELECT 1 FROM orders AS o WHERE o.customer_id = c.id AND o.status = 'NEW');
```

**Kết quả:**

```text
+----------+
| COUNT(*) |
+----------+
|      500 |
+----------+
1 row in set (8.8 ms)
```

Ở đây thời gian xấp xỉ nhau, vì optimizer của MySQL 8 thường tự đổi qua lại giữa hai dạng. Lý do chọn `EXISTS` là **đúng nghĩa** và không bao giờ nhân dòng, chứ không phải luôn nhanh hơn. Thấy `DISTINCT` mà không giải thích được vì sao cần nó, thì thường có một `JOIN` thừa ở đâu đó.

---

## 8. Ghi và xóa hàng loạt

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. Gộp INSERT

**Thêm 5000 dòng, ba cách:**

```text
5000 câu, mỗi câu tự COMMIT                   2886 ms
5000 câu trong một transaction                 340 ms
5 câu, mỗi câu 1000 dòng                        19 ms
```

Mỗi `COMMIT` phải đợi redo log xuống đĩa. Gộp nhiều dòng vào một câu thì bớt cả `COMMIT` lẫn số lượt đi về. Nạp file lớn thì dùng `LOAD DATA`.

### 8.2. Xóa từng phần

Xóa 3 triệu dòng log cũ bằng một câu `DELETE`: khóa rất lâu, undo log phình to, máy bản sao bị trễ theo. Chia nhỏ:

```sql
DELETE FROM logs WHERE created_at < '2025-01-01' ORDER BY id LIMIT 5000;
-- lặp lại tới khi xóa 0 dòng, nghỉ vài chục mili giây giữa các lần
```

Cần xóa định kỳ theo thời gian thì [partition](./05-partitioning.md) cho phép bỏ cả tháng trong tích tắc.

---

## 9. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 9.1. Thêm index cho mọi cột hay lọc?

Không. Mỗi index là thêm việc cho **mọi** lần ghi, và tốn bộ nhớ của buffer pool. Vài index gộp khớp với câu truy vấn thật tốt hơn mười index một cột.

### 9.2. `COUNT(1)` nhanh hơn `COUNT(*)`?

Không. MySQL xử lý hai cách y như nhau. `COUNT(cot)` thì khác nghĩa: bỏ qua `NULL`.

### 9.3. `JOIN` hay truy vấn con nhanh hơn?

Không có câu trả lời chung. Optimizer thường biến cái này thành cái kia. Viết cái dễ đọc, rồi đo.

### 9.4. Khi nào thì mới nghĩ tới cache?

Khi câu lệnh đã tối ưu mà vẫn bị hỏi quá nhiều lần. Cache một câu chưa tối ưu là giấu bụi dưới thảm: lúc cache hết hạn, nghìn người cùng gọi câu chậm đó.

### 9.5. Câu lệnh nhanh khi chạy riêng, chậm khi ứng dụng chạy?

Nghi: chờ khóa, chờ kết nối trong pool, tham số khác (khách có 5 đơn và khách có 50 nghìn đơn), hoặc gọi lặp nhiều lần.

---

## 10. Đoán kết quả

### 10.1. Index nào phục vụ?

Index `(customer_id, created_at)`. Câu nào dùng tốt? (a) `WHERE customer_id = 5 ORDER BY created_at DESC`. (b) `WHERE created_at > '2026-01-01'`. (c) `WHERE customer_id IN (5, 6) ORDER BY created_at`.

<details>
<summary><b>Xem đáp án</b></summary>

(a) Rất tốt, cả lọc lẫn sắp xếp. (b) Không, thiếu cột đầu. (c) Lọc thì được, **sắp xếp thì không**: trong từng khách đã có thứ tự, nhưng hai khách gộp lại thì phải sắp lại.

</details>

### 10.2. Có đáng không?

Câu A: 2 giây, chạy 10 lần một ngày. Câu B: 20 ms, chạy 100 lần một giây. Sửa câu nào trước?

<details>
<summary><b>Xem đáp án</b></summary>

**B.** A tốn 20 giây một ngày. B tốn 2 giây **mỗi giây**, tức hai nhân CPU chạy hết công suất cả ngày. Giảm B còn 5 ms là trả lại một nhân rưỡi cho máy.

</details>

---

## 11. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Có index theo ngày mà vẫn quét bảng | Đặt `DATE()`, `YEAR()` lên cột | Viết thành khoảng |
| Tìm theo số điện thoại chậm | So chữ với số, cột bị đổi kiểu từng dòng | Truyền đúng kiểu chuỗi |
| Trang danh sách chậm dần khi dữ liệu nhiều | Sắp xếp không có index | Index gộp lọc và sắp xếp |
| `DISTINCT` chạy lâu | `JOIN` thừa làm nhân dòng | `EXISTS` |
| Xóa dữ liệu cũ làm treo hệ thống | Một câu xóa triệu dòng | Xóa từng lô |
| Thêm index xong vẫn chậm, để nguyên đó | Không đo lại | Bỏ index không giúp gì |

---

## 12. Tóm tắt nhanh

- Tìm, đo, sửa một chỗ, đo lại. Ưu tiên chậm × số lần chạy.
- Cột đứng một mình, tính toán để bên kia.
- Index gộp: bằng, sắp xếp, khoảng, đọc.
- Chỉ lấy cột cần. Tồn tại thì `EXISTS`, đừng đếm.
- Gom và cắt trước, nối sau.
- Ghi theo lô, xóa theo lô.

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 13.1. Dễ: Sửa điều kiện

Viết lại cho index dùng được: (a) `WHERE DATE_FORMAT(created_at, '%Y-%m') = '2026-06'`, (b) `WHERE customer_id + 1 = 778`, (c) `WHERE SUBSTRING(name, 1, 4) = 'user'`.

<details>
<summary><b>Xem đáp án</b></summary>

(a) `created_at >= '2026-06-01' AND created_at < '2026-07-01'`. (b) `customer_id = 777`. (c) `name LIKE 'user%'`.

</details>

### 13.2. Vừa: Trang quản lý đơn

Trang có bộ lọc `status`, sắp theo mới nhất, 20 đơn, kèm tên khách. Viết câu lệnh và chọn index.

<details>
<summary><b>Lời giải</b></summary>

```sql
CREATE INDEX idx_orders_status_created ON orders (status, created_at);

SELECT o.id, c.name, o.total, o.created_at
FROM orders AS o
JOIN customers AS c ON c.id = o.customer_id
WHERE o.status = 'DONE'
ORDER BY o.created_at DESC
LIMIT 20;
```

**Kết quả:**

```text
+--------+-----------+-------+---------------------+
| id     | name      | total | created_at          |
+--------+-----------+-------+---------------------+
| 399999 | user42082 |  5013 | 2026-09-12 07:57:00 |
| 399998 | user34163 |  4976 | 2026-09-12 07:54:00 |
| 399997 | user26244 |  4939 | 2026-09-12 07:51:00 |
...
+--------+-----------+-------+---------------------+
20 rows in set (4.8 ms)
```

Vào `DONE`, đi ngược từ mới nhất, lấy 20 dòng, tra 20 tên. Có 376 nghìn đơn `DONE` mà chỉ đụng tới 20. Lật sang trang 5000 thì lại là chuyện khác: [bài phân trang](./04-pagination.md).

</details>

### 13.3. Khó: Bảng điều khiển sáu con số

Trang chủ quản trị hiện: số đơn hôm nay, doanh thu hôm nay, đơn đang chờ, khách mới tháng này, sản phẩm bán chạy nhất tuần, tỷ lệ hủy tháng này. Mỗi con số một câu, tổng cộng 4 giây, ba mươi người mở suốt ngày, tự làm mới mỗi 10 giây. Đề xuất cách sửa, theo thứ tự.

<details>
<summary><b>Lời giải</b></summary>

1. **Hỏi lại yêu cầu:** có thật cần 10 giây không? Bán chạy nhất **tuần** không đổi theo từng giây. Chuyển sang 1 phút là giảm sáu lần.
2. **Đo từng câu.** Thường một hai câu chiếm gần hết 4 giây.
3. **Gộp câu cùng phạm vi:** đơn hôm nay và doanh thu hôm nay là một câu, `SUM(CASE ...)` cho tỷ lệ hủy.
4. **Index** cho từng khoảng: `(created_at, status, total)`, `(status, created_at)`.
5. **Tính một lần cho cả ba mươi người:** kết quả giống nhau cho mọi người, nên cache 30 giây ở ứng dụng. Từ 180 lượt một phút còn 2.
6. Bán chạy nhất tuần: bảng tổng hợp theo ngày, cộng 7 dòng.

Bước 1 và 5 không đụng tới SQL, mà giảm tải nhiều nhất.

</details>

---

## 14. Câu hỏi ôn tập

### Quy trình

<details>
<summary><b>Câu 1:</b> Bốn bước tối ưu một câu truy vấn?</summary>

Tìm câu đáng sửa, xem tốn ở bước nào, sửa một chỗ, đo lại.

</details>

<details>
<summary><b>Câu 2:</b> Chọn câu nào để sửa trước?</summary>

Câu có thời gian nhân số lần chạy lớn nhất.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao mỗi lần chỉ nên sửa một chỗ?</summary>

Để biết chính xác thay đổi nào có tác dụng.

</details>

<details>
<summary><b>Câu 4:</b> Thêm index mà không nhanh hơn thì làm gì?</summary>

Bỏ nó đi, vì nó làm chậm việc ghi.

</details>

### Điều kiện

<details>
<summary><b>Câu 5:</b> SARGable nghĩa là gì?</summary>

Điều kiện viết theo cách mà index dùng được.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao <code>DATE(created_at) = ...</code> không dùng được index?</summary>

Index xếp theo giá trị gốc của cột, không theo kết quả của hàm.

</details>

<details>
<summary><b>Câu 7:</b> Viết lại điều kiện theo ngày thế nào?</summary>

`cot >= ngày AND cot < ngày hôm sau`.

</details>

<details>
<summary><b>Câu 8:</b> So cột chữ với một con số thì sao?</summary>

Mỗi dòng bị đổi kiểu, index không dùng được.

</details>

<details>
<summary><b>Câu 9:</b> <code>OR</code> giữa hai cột, một cột không có index thì sao?</summary>

Cả câu phải quét bảng.

</details>

### Index gộp

<details>
<summary><b>Câu 10:</b> Thứ tự cột trong index gộp?</summary>

Cột so bằng, cột sắp xếp, cột so khoảng, rồi cột chỉ để đọc.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao index <code>(status, total)</code> giúp <code>WHERE status = ? ORDER BY total</code>?</summary>

Các dòng cùng `status` nằm liền nhau và đã xếp sẵn theo `total`.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao có <code>LIMIT 10</code> mà vẫn chậm?</summary>

Không có index đúng thứ tự thì phải sắp xếp tất cả rồi mới lấy 10.

</details>

<details>
<summary><b>Câu 13:</b> <code>IN (5, 6)</code> rồi <code>ORDER BY</code> cột tiếp theo có tận dụng thứ tự của index không?</summary>

Không, hai nhóm gộp lại phải sắp xếp.

</details>

### Đọc ít

<details>
<summary><b>Câu 14:</b> <code>SELECT *</code> hại ở đâu?</summary>

Không dùng được covering index, đọc và gửi nhiều hơn, chậm dần khi thêm cột.

</details>

<details>
<summary><b>Câu 15:</b> Kiểm tra tồn tại nên viết thế nào?</summary>

`EXISTS`, gặp một dòng là dừng.

</details>

<details>
<summary><b>Câu 16:</b> <code>COUNT(*)</code> và <code>COUNT(1)</code> cái nào nhanh hơn?</summary>

Như nhau.

</details>

<details>
<summary><b>Câu 17:</b> Thấy <code>DISTINCT</code> nên nghi ngờ điều gì?</summary>

Có một `JOIN` thừa làm nhân dòng.

</details>

<details>
<summary><b>Câu 18:</b> Gom trước nối sau có lợi gì?</summary>

Chỉ nối cho số dòng cuối cùng thay vì mọi dòng trung gian.

</details>

### Lặp

<details>
<summary><b>Câu 19:</b> N+1 là gì?</summary>

Một câu lấy danh sách, rồi mỗi dòng thêm một câu nữa.

</details>

<details>
<summary><b>Câu 20:</b> Truy vấn con phụ thuộc chậm thì kiểm tra gì trước?</summary>

Bên trong có index cho cột nối chưa.

</details>

<details>
<summary><b>Câu 21:</b> Sửa N+1 bằng cách nào?</summary>

Lấy một lần bằng `JOIN` hoặc `IN (...)`.

</details>

### Ghi

<details>
<summary><b>Câu 22:</b> Vì sao 5000 câu <code>INSERT</code> tự <code>COMMIT</code> rất chậm?</summary>

Mỗi lần `COMMIT` phải chờ ghi log xuống đĩa, và mỗi câu một lượt đi về.

</details>

<details>
<summary><b>Câu 23:</b> Cách thêm nhiều dòng nhanh nhất từ ứng dụng?</summary>

Gộp nhiều dòng vào một câu `INSERT`, hoặc dùng `LOAD DATA`.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao không xóa 3 triệu dòng bằng một câu?</summary>

Khóa lâu, undo log phình to, máy bản sao bị trễ.

</details>

<details>
<summary><b>Câu 25:</b> Xóa từng lô viết thế nào?</summary>

`DELETE ... LIMIT 5000`, lặp tới khi không còn dòng nào.

</details>

### Thực tế

<details>
<summary><b>Câu 26:</b> Có nên đánh index mọi cột hay lọc?</summary>

Không, mỗi index làm chậm ghi và tốn bộ nhớ.

</details>

<details>
<summary><b>Câu 27:</b> Khi nào mới nên dùng cache?</summary>

Khi câu lệnh đã tối ưu mà vẫn bị gọi quá nhiều.

</details>

<details>
<summary><b>Câu 28:</b> Cache một câu chậm có rủi ro gì?</summary>

Khi cache hết hạn, rất nhiều người cùng chạy câu chậm đó.

</details>

<details>
<summary><b>Câu 29:</b> Câu nhanh khi chạy riêng, chậm trong ứng dụng, nghi gì?</summary>

Chờ khóa, chờ kết nối, tham số khác, hoặc gọi lặp.

</details>

<details>
<summary><b>Câu 30:</b> <code>JOIN</code> hay truy vấn con nhanh hơn?</summary>

Tùy trường hợp, optimizer thường tự chuyển đổi. Phải đo.

</details>

---

| [« Bài 2: Đọc EXPLAIN](./02-execution-plans.md) | [Về đầu trang](#bài-3-mười-cách-làm-câu-truy-vấn-nhanh-hơn-query-optimization) | [Bài 4: Phân trang »](./04-pagination.md) |
| :--- | :---: | ---: |
