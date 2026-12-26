# Bài 4: Lật tới trang năm nghìn (Pagination)

> **Database · Hiệu năng · Bài 4/5**
>
> Trang 1 mở tức thì. Trang 100 vẫn ổn. Trang 5000 quay vòng vòng. Cùng một câu lệnh, chỉ khác một con số. Tệ hơn, trong lúc bạn đang lật, có đơn mới, và một đơn cũ hiện ra **hai lần**. Bài này giải thích cả hai chuyện và cách sửa.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu vì sao `OFFSET` càng lớn càng chậm
- [x] Viết phân trang bằng con trỏ (keyset), nhanh như nhau ở mọi trang
- [x] Tránh trùng dòng, sót dòng khi dữ liệu thay đổi
- [x] Xử lý ba kiểu giao diện: số trang, "xem thêm", cuộn vô tận
- [x] Đếm tổng số trang mà không giết database

**Bản đồ bài học:**

```mermaid
mindmap
  root((Phân trang))
    OFFSET
      Dễ viết
      Càng sâu càng chậm
      Dễ trùng và sót
    Keyset
      Nhớ dòng cuối
      Luôn nhanh
      Không nhảy trang
    Đếm tổng
      Lấy dư một dòng
      Đếm có trần
      Ước lượng
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Chạy bảng đo ở mục 1 trước. Thấy con số tăng theo số trang rồi thì phần còn lại rất dễ hiểu.
> 2. Lấy một cuốn sách dày, làm đúng hai cách: "đếm từ đầu tới trang 500" và "mở chỗ kẹp thẻ".
> 3. Mở các trang bạn hay dùng, đoán xem họ phân trang kiểu nào, dựa vào địa chỉ trên trình duyệt.

> [!NOTE]
> **Kiến thức cần có trước:** [Index](../sql/07-indexes.md), [Tối ưu truy vấn](./03-query-optimization.md). Dữ liệu dùng lại từ [bài 2, mục 1](./02-execution-plans.md#1-dữ-liệu-đủ-lớn-để-thấy-khác-biệt).
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB. Thời gian là trung vị của vài lần chạy.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Vì sao OFFSET càng sâu càng chậm?](#1-vì-sao-offset-càng-sâu-càng-chậm)
2. [Keyset: dùng thẻ kẹp sách](#2-keyset-dùng-thẻ-kẹp-sách)
3. [Trùng dòng khi dữ liệu thay đổi](#3-trùng-dòng-khi-dữ-liệu-thay-đổi)
4. [Tổng cộng bao nhiêu trang?](#4-tổng-cộng-bao-nhiêu-trang)
5. [Chọn cách nào cho giao diện nào?](#5-chọn-cách-nào-cho-giao-diện-nào)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bà ngoại Vy đọc truyện kiếm hiệp, mỗi tối vài chục trang. Bà không dùng thẻ kẹp sách. Tối nào bà cũng **đếm lại từ trang một**: một, hai, ba... tới chỗ hôm qua.

Tuần đầu, đếm hai chục trang thì nhanh. Tới giữa cuốn, riêng việc đếm đã mất nửa tiếng.

Có hôm Vy nghịch, **chèn thêm** một tờ quảng cáo vào đầu sách. Tối đó bà đếm đúng số cũ, mở ra, đọc lại đúng trang hôm qua. Bà bảo: "Ủa, trang này đọc rồi mà ta?".

Hôm sau Vy tặng bà một cái **thẻ kẹp sách**. Mở ra là đúng chỗ, dù ai chèn thêm bao nhiêu tờ ở phía trước.

![Bà đếm từng trang từ đầu, và cái thẻ kẹp sách](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-performance/04-story.png)

Đối chiếu sang SQL:

- Đếm lại từ trang một là `OFFSET`: đọc rồi bỏ tất cả dòng phía trước.
- Tờ quảng cáo chèn đầu sách là **dòng mới** thêm vào trong lúc người dùng lật trang.
- Thẻ kẹp sách là **con trỏ** (cursor): nhớ dòng cuối cùng đã xem.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Pagination (phân trang)** | Chia kết quả dài thành từng phần | Sách chia thành trang |
| **OFFSET** | Bỏ qua N dòng đầu | Đếm lại từ trang một |
| **Keyset (seek)** | Lấy các dòng **sau** dòng cuối đã xem | Thẻ kẹp sách |
| **Cursor (con trỏ)** | Giá trị đánh dấu dòng cuối, gửi cho lần sau | Vị trí cái thẻ |
| **Tie-breaker** | Cột phụ để phân thứ tự khi bằng nhau | Hai trang cùng số thì xem thêm số chương |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Viết phân trang nhanh ở mọi trang |
| **Lần hai** | 4, 5 | Đếm tổng, chọn kiểu cho từng giao diện |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Vì sao OFFSET càng sâu càng chậm?

Trang đơn hàng, mới nhất trước, 20 đơn một trang. Cột `created_at` đã có index:

```sql
SELECT id, created_at         FROM orders ORDER BY created_at DESC, id DESC LIMIT 20 OFFSET ?;   -- câu A
SELECT id, created_at, total  FROM orders ORDER BY created_at DESC, id DESC LIMIT 20 OFFSET ?;   -- câu B
```

**Cùng một câu lệnh, chỉ đổi số trang:**

```text
trang      OFFSET        câu A        câu B
    1           0       0.3 ms       0.2 ms
   10         180       0.2 ms       0.3 ms
  100        1980       0.4 ms      98.9 ms
 1000       19980       2.9 ms      83.4 ms
 5000       99980      13.6 ms      77.4 ms
15000      299980      39.7 ms      91.5 ms
```

`OFFSET 299980` không có nghĩa "nhảy tới dòng 299.981". Index không biết dòng thứ mấy nằm ở đâu. MySQL phải **đi qua từng dòng**, đếm, rồi vứt. Vì vậy **câu A tăng đều** theo số trang:

```sql
EXPLAIN ANALYZE SELECT id, created_at FROM orders ORDER BY created_at DESC, id DESC LIMIT 20 OFFSET 5000;
```

**Kết quả:**

```text
-> Limit/Offset: 20/5000 row(s)  (cost=9.84 rows=20) (actual time=0.942..0.944 rows=20 loops=1)
    -> Covering index scan on orders using idx_orders_created (reverse)  (cost=9.84 rows=5020) (actual
          time=0.0763..0.777 rows=5020 loops=1)
```

Bước trong cùng trả về 5020 dòng, bước ngoài cùng giữ lại 20.

**Câu B còn tệ hơn**, chỉ vì lấy thêm `total`. Cột đó không có trong index, nên mỗi dòng đi qua phải mở bảng ra xem. Tới một độ sâu nào đó, MySQL thấy mở từng dòng còn đắt hơn, nên **bỏ luôn index**, đọc cả bảng rồi sắp xếp:

```sql
EXPLAIN ANALYZE SELECT id, created_at, total FROM orders ORDER BY created_at DESC, id DESC LIMIT 20 OFFSET 5000;
```

**Kết quả:**

```text
-> Limit/Offset: 20/5000 row(s)  (cost=40196 rows=20) (actual time=138..138 rows=20 loops=1)
    -> Sort: orders.created_at DESC, orders.id DESC, limit input to 5020 row(s) per chunk  (cost=40196 rows=399156)
          (actual time=138..138 rows=5020 loops=1)
        -> Table scan on orders  (cost=40196 rows=399156) (actual time=0.282..58.6 rows=400000 loops=1)
```

Trên bảng 400 nghìn dòng thì việc đó mất chừng một phần mười giây. Trên bảng 40 triệu dòng thì mất cả chục giây.

---

## 2. Keyset: dùng thẻ kẹp sách

Trang đầu lấy bình thường. Nhớ lại **dòng cuối cùng**:

```sql
SELECT id, total, created_at FROM orders ORDER BY created_at DESC, id DESC LIMIT 3;
```

**Kết quả:**

```text
+--------+-------+---------------------+
| id     | total | created_at          |
+--------+-------+---------------------+
| 400000 |    50 | 2026-09-12 08:00:00 |
| 399999 |  5013 | 2026-09-12 07:57:00 |
| 399998 |  4976 | 2026-09-12 07:54:00 |
+--------+-------+---------------------+
3 rows in set
```

Trang sau: "cho tôi 3 dòng **nằm sau** dòng đó":

```sql
SELECT id, total, created_at
FROM orders
WHERE (created_at, id) < ('2026-09-12 07:54:00', 399998)
ORDER BY created_at DESC, id DESC
LIMIT 3;
```

**Kết quả:**

```text
+--------+-------+---------------------+
| id     | total | created_at          |
+--------+-------+---------------------+
| 399997 |  4939 | 2026-09-12 07:51:00 |
| 399996 |  4902 | 2026-09-12 07:48:00 |
| 399995 |  4865 | 2026-09-12 07:45:00 |
+--------+-------+---------------------+
3 rows in set
```

Không đếm gì cả. Index dẫn thẳng tới vị trí của dòng cuối, đi tiếp ba bước. Trang nào cũng nhanh như trang đầu.

### 2.1. Đo khi ở rất sâu

So sánh hai cặp cột viết gọn như trên, MySQL 8.0 **không tận dụng hết index**. Hãy viết tách ra:

```sql
SELECT id, total, created_at
FROM orders
WHERE (created_at, id) < ('2024-08-01 00:00:00', 20000)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

**Kết quả:**

```text
+-------+-------+---------------------+
| id    | total | created_at          |
+-------+-------+---------------------+
| 29279 |  3373 | 2024-07-31 23:57:00 |
| 29278 |  3336 | 2024-07-31 23:54:00 |
...
+-------+-------+---------------------+
20 rows in set (369 ms)
```

```sql
SELECT id, total, created_at
FROM orders
WHERE created_at <= '2024-08-01 00:00:00'
  AND (created_at < '2024-08-01 00:00:00' OR id < 20000)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

**Kết quả:**

```text
+-------+-------+---------------------+
| id    | total | created_at          |
+-------+-------+---------------------+
| 29279 |  3373 | 2024-07-31 23:57:00 |
| 29278 |  3336 | 2024-07-31 23:54:00 |
...
+-------+-------+---------------------+
20 rows in set (1.9 ms)
```

Câu dưới có `created_at <= ...` đứng riêng, index dùng được ngay. Phần trong ngoặc chỉ để xử lý các dòng trùng thời điểm. PostgreSQL thì cách viết gọn đã đủ nhanh.

### 2.2. Vì sao phải có `id` ở cuối?

Hai đơn cùng `created_at` thì ai đứng trước? Không nói rõ thì MySQL trả về **tùy ý**, mỗi lần có thể một khác. Dòng nằm ngay ranh giới giữa hai trang sẽ bị lặp hoặc bị sót.

Quy tắc: **`ORDER BY` khi phân trang luôn kết thúc bằng một cột không trùng**, thường là `id`. Áp dụng cho cả `OFFSET`.

![OFFSET đi qua từng dòng rồi vứt, keyset nhảy thẳng tới vị trí](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-performance/04-keyset.png)

---

## 3. Trùng dòng khi dữ liệu thay đổi

Mỗi trang 2 đơn. Người dùng xem trang 1, rồi có một đơn mới, rồi họ bấm sang trang 2:

```sql
CREATE TABLE feed (id INT PRIMARY KEY AUTO_INCREMENT, title VARCHAR(20));
INSERT INTO feed (title) VALUES ('Bài A'), ('Bài B'), ('Bài C'), ('Bài D');

SELECT id, title FROM feed ORDER BY id DESC LIMIT 2 OFFSET 0;   -- trang 1

INSERT INTO feed (title) VALUES ('Bài E');                      -- có bài mới

SELECT id, title FROM feed ORDER BY id DESC LIMIT 2 OFFSET 2;   -- trang 2, kiểu OFFSET

SELECT id, title FROM feed WHERE id < 3 ORDER BY id DESC LIMIT 2;  -- trang 2, kiểu keyset
```

**Kết quả:**

```text
Query OK, 4 rows affected

+----+-------+
| id | title |
+----+-------+
|  4 | Bài D |
|  3 | Bài C |
+----+-------+
2 rows in set

Query OK, 1 row affected

+----+-------+
| id | title |
+----+-------+
|  3 | Bài C |
|  2 | Bài B |
+----+-------+
2 rows in set

+----+-------+
| id | title |
+----+-------+
|  2 | Bài B |
|  1 | Bài A |
+----+-------+
2 rows in set
```

Trang 2 kiểu `OFFSET`: **Bài C hiện lại lần nữa**, vì bài E đẩy mọi thứ xuống một bậc. Nếu thay vì thêm mà là **xóa** thì ngược lại: có bài bị nhảy qua, không bao giờ hiện.

Kiểu keyset: bài B, bài A. Đúng.

---

## 4. Tổng cộng bao nhiêu trang?

Câu đếm thường **chậm hơn** câu lấy dữ liệu, vì phải đi qua mọi dòng thỏa điều kiện:

```sql
SELECT COUNT(*) FROM orders WHERE status = 'DONE';
```

**Kết quả:**

```text
+----------+
| COUNT(*) |
+----------+
|   376000 |
+----------+
1 row in set (40 ms)
```

Trước khi tối ưu nó, hỏi: có ai cần biết chính xác là 376.000 không?

| Cách | Làm thế nào | Dùng khi |
| :--- | :--- | :--- |
| **Lấy dư một dòng** | `LIMIT 21`, có dòng thứ 21 thì còn trang sau | "Xem thêm", cuộn vô tận |
| **Đếm có trần** | Đếm tối đa 1000, hiện "hơn 1000 kết quả" | Trang tìm kiếm |
| **Nhớ kết quả** | Đếm một lần, dùng lại vài phút | Trang quản trị |
| **Ước lượng** | Đọc `TABLE_ROWS` trong `information_schema` | Con số trang trí |

Đếm có trần:

```sql
SELECT COUNT(*) FROM (SELECT 1 FROM orders WHERE status = 'DONE' LIMIT 1000) AS t;
```

**Kết quả:**

```text
+----------+
| COUNT(*) |
+----------+
|     1000 |
+----------+
1 row in set (0.6 ms)
```

Trong Spring Data: `Slice` là "lấy dư một dòng", còn `Page` chạy thêm câu `COUNT`. Không cần tổng số trang thì trả về `Slice`.

---

## 5. Chọn cách nào cho giao diện nào?

| Giao diện | Cách | Vì sao |
| :--- | :--- | :--- |
| Cuộn vô tận, "xem thêm" | **Keyset** | Luôn đi tới, không ai đòi nhảy tới trang 57 |
| API cho hệ thống khác lấy hết dữ liệu | **Keyset** | Đi từ đầu tới cuối, không được trùng hay sót |
| Trang quản trị có số trang, ít dữ liệu | `OFFSET` | Đơn giản, đủ nhanh dưới vài chục nghìn dòng |
| Có số trang, nhiều dữ liệu | `OFFSET` + **giới hạn độ sâu** | Trang 200 rồi thì mời lọc thêm |
| Lật tới, lật lui | Keyset hai chiều | Đảo dấu so sánh và thứ tự, rồi đảo lại kết quả |

Mất gì khi dùng keyset? Không nhảy thẳng tới trang bất kỳ được, và đổi cách sắp xếp là phải bắt đầu lại từ đầu.

### 5.1. Vẫn phải dùng OFFSET sâu?

**Deferred join**: lật trên index gọn trước, chỉ lấy `id`, rồi mới đọc 20 dòng đầy đủ:

```sql
SELECT id, customer_id, total, status, created_at
FROM orders ORDER BY created_at DESC, id DESC LIMIT 20 OFFSET 200000;
```

**Kết quả:**

```text
+--------+-------------+-------+--------+---------------------+
| id     | customer_id | total | status | created_at          |
+--------+-------------+-------+--------+---------------------+
| 200000 |           1 |    50 | NEW    | 2025-07-22 16:00:00 |
| 199999 |       42082 |  5013 | DONE   | 2025-07-22 15:57:00 |
...
+--------+-------------+-------+--------+---------------------+
20 rows in set (105 ms)
```

```sql
SELECT o.id, o.customer_id, o.total, o.status, o.created_at
FROM (SELECT id FROM orders ORDER BY created_at DESC, id DESC LIMIT 20 OFFSET 200000) AS t
JOIN orders AS o ON o.id = t.id
ORDER BY o.created_at DESC, o.id DESC;
```

**Kết quả:**

```text
+--------+-------------+-------+--------+---------------------+
| id     | customer_id | total | status | created_at          |
+--------+-------------+-------+--------+---------------------+
| 200000 |           1 |    50 | NEW    | 2025-07-22 16:00:00 |
| 199999 |       42082 |  5013 | DONE   | 2025-07-22 15:57:00 |
...
+--------+-------------+-------+--------+---------------------+
20 rows in set (28 ms)
```

Vẫn đếm 200 nghìn dòng, nhưng đếm trên index, không phải mở từng dòng của bảng.

### 5.2. Con trỏ gửi cho trình duyệt thế nào?

Đừng để lộ `created_at` và `id` thành hai tham số rời. Gói lại thành một chuỗi, mã hóa Base64, trả về trong `nextCursor`. Client gửi lại y nguyên. Sau này bạn đổi cách sắp xếp thì client không phải sửa gì.

Base64 **không phải bảo mật**, ai cũng giải ra được. Máy chủ vẫn phải kiểm tra quyền và kiểm tra dữ liệu như thường.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Có index rồi mà `OFFSET` vẫn chậm?

Đúng. Index giúp khỏi sắp xếp, không giúp nhảy tới dòng thứ N. Vẫn phải đi qua từng mục, và nếu câu lệnh cần cột ngoài index thì MySQL có thể bỏ hẳn index khi `OFFSET` đủ lớn.

### 6.2. Cột sắp xếp có `NULL` thì sao?

So sánh với `NULL` không bao giờ đúng, nên các dòng đó biến mất khỏi trang sau. Dùng cột `NOT NULL`, hoặc `COALESCE` về một giá trị cố định trong cột tự sinh.

### 6.3. Sắp theo giá tăng dần, ngày giảm dần thì viết sao?

Hai chiều khác nhau không gom được vào một phép so sánh cặp. Viết tách: `price > ? OR (price = ? AND id < ?)`, kèm `price >= ?` để index dùng được. Index tạo đúng chiều: `(price ASC, id DESC)`.

### 6.4. Người dùng gõ `?page=999999` thì sao?

Chặn. Giới hạn số trang và số dòng mỗi trang ở máy chủ. Không chặn thì một người rảnh rỗi cũng đủ làm chậm cả hệ thống.

---

## 7. Đoán kết quả

### 7.1. Mấy dòng được đọc?

`LIMIT 10 OFFSET 90000`, có index đúng thứ tự. MySQL đi qua bao nhiêu mục của index?

<details>
<summary><b>Xem đáp án</b></summary>

90.010. Vứt 90.000, giữ 10.

</details>

### 7.2. Sót hay trùng?

Danh sách sắp theo `id` giảm dần, 10 dòng một trang, dùng `OFFSET`. Người dùng đang ở trang 1 thì ai đó **xóa 3 dòng** trong trang 1. Bấm sang trang 2 thì sao?

<details>
<summary><b>Xem đáp án</b></summary>

**Sót 3 dòng.** Mọi thứ dồn lên ba bậc, ba dòng đáng lẽ đầu trang 2 giờ nằm cuối trang 1, mà người dùng thì đã rời trang 1.

</details>

---

## 8. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Trang càng sâu càng chậm | `OFFSET` | Keyset, hoặc giới hạn độ sâu |
| Cùng một dòng hiện ở hai trang | Dữ liệu thay đổi giữa hai lần gọi | Keyset |
| Chạy lại trang 3 ra thứ tự khác | `ORDER BY` cột có giá trị trùng | Thêm `id` vào cuối |
| Keyset mà vẫn chậm | So sánh cặp cột trên MySQL 8.0 | Viết tách, có điều kiện đứng riêng cho cột đầu |
| Lấy dữ liệu nhanh, API vẫn chậm | Câu `COUNT(*)` đi kèm | `Slice`, đếm có trần, hoặc nhớ kết quả |

---

## 9. Tóm tắt nhanh

- `OFFSET N` là đọc và vứt N dòng.
- Keyset nhớ dòng cuối, nhảy thẳng tới đó. Nhanh ở mọi độ sâu.
- Luôn thêm một cột không trùng vào cuối `ORDER BY`.
- `OFFSET` bị trùng khi thêm dòng, bị sót khi xóa dòng.
- Đếm tổng thường đắt hơn lấy dữ liệu. Hỏi xem có thật cần không.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Còn trang sau không?

Mỗi trang 20 dòng. Viết câu lệnh cho biết còn trang sau hay không, không dùng `COUNT`.

<details>
<summary><b>Xem đáp án</b></summary>

`LIMIT 21`. Có 21 dòng thì còn trang sau: hiện 20 dòng, bỏ dòng thứ 21. Ít hơn thì hết.

</details>

### 10.2. Vừa: Keyset theo giá

Danh sách sản phẩm sắp theo giá **giảm dần**, 5 sản phẩm một trang. Trang trước kết thúc ở sản phẩm `price = 509, id = 1499`. Viết câu lấy trang tiếp theo.

<details>
<summary><b>Gợi ý</b></summary>

Nhiều sản phẩm trùng giá. `price < 509` sẽ bỏ sót những ai?

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
SELECT id, name, price
FROM products
WHERE price <= 509
  AND (price < 509 OR id < 1499)
ORDER BY price DESC, id DESC
LIMIT 5;
```

**Kết quả:**

```text
+------+-------------+-------+
| id   | name        | price |
+------+-------------+-------+
|  999 | product999  |   509 |
|  499 | product499  |   509 |
| 1998 | product1998 |   508 |
| 1498 | product1498 |   508 |
|  998 | product998  |   508 |
+------+-------------+-------+
5 rows in set
```

Chỉ viết `price < 509` thì các sản phẩm giá 509 có `id` nhỏ hơn 1499 bị bỏ qua, không bao giờ hiện ra.

</details>

### 10.3. Khó: Xuất 5 triệu đơn hàng

Đối tác cần lấy toàn bộ đơn hàng qua API, mỗi lần 1000 đơn. Trong lúc họ lấy, đơn mới vẫn vào, đơn cũ vẫn có thể đổi trạng thái. Thiết kế API sao cho không trùng, không sót, và hôm sau chỉ cần lấy phần **thay đổi**.

<details>
<summary><b>Lời giải</b></summary>

**Lần đầu:** đi theo khóa chính tăng dần, `WHERE id > ? ORDER BY id LIMIT 1000`. Đơn mới có `id` lớn hơn nên nằm ở cuối, không làm xáo trộn phần đã lấy.

**Các lần sau:** cần cột `updated_at` có index `(updated_at, id)`, lấy `WHERE updated_at >= ? AND (updated_at > ? OR id > ?) ORDER BY updated_at, id`.

**Cạm bẫy:** một transaction bắt đầu lúc 10:00:00, tới 10:00:05 mới `COMMIT`, nhưng `updated_at` ghi 10:00:00. Nếu đối tác đã đi qua mốc 10:00:03 thì dòng đó bị sót vĩnh viễn. Vì vậy chỉ trả dữ liệu cũ hơn hiện tại một khoảng an toàn, ví dụ `updated_at < NOW() - INTERVAL 1 MINUTE`.

**Phía đối tác:** ghi theo kiểu "có thì sửa, chưa có thì thêm" ([upsert](../sql/02-data-manipulation.md)), để nhận trùng một đơn cũng không sao.

</details>

---

## 11. Câu hỏi ôn tập

### OFFSET

<details>
<summary><b>Câu 1:</b> Phân trang để làm gì?</summary>

Không tải và gửi một lúc toàn bộ kết quả.

</details>

<details>
<summary><b>Câu 2:</b> <code>LIMIT 20 OFFSET 40</code> lấy những dòng nào?</summary>

Dòng 41 tới 60, tức trang 3.

</details>

<details>
<summary><b>Câu 3:</b> Công thức tính <code>OFFSET</code> từ số trang?</summary>

`(trang - 1) * số dòng mỗi trang`.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao <code>OFFSET</code> lớn thì chậm?</summary>

Phải đi qua và vứt bỏ mọi dòng phía trước.

</details>

<details>
<summary><b>Câu 5:</b> Có index đúng thứ tự thì <code>OFFSET</code> lớn có nhanh không?</summary>

Vẫn chậm, chỉ khỏi phải sắp xếp.

</details>

<details>
<summary><b>Câu 6:</b> Điều gì xảy ra khi có dòng mới thêm vào giữa hai lần lật trang?</summary>

Dòng cuối trang trước hiện lại ở trang sau.

</details>

<details>
<summary><b>Câu 7:</b> Còn khi có dòng bị xóa?</summary>

Vài dòng bị nhảy qua, không hiện.

</details>

<details>
<summary><b>Câu 8:</b> Deferred join là gì?</summary>

Lật trang trên index để lấy `id`, rồi mới đọc các dòng đầy đủ.

</details>

### Keyset

<details>
<summary><b>Câu 9:</b> Phân trang keyset hoạt động thế nào?</summary>

Nhớ giá trị sắp xếp của dòng cuối, lấy các dòng nằm sau nó.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao keyset nhanh ở mọi trang?</summary>

Index dẫn thẳng tới vị trí, không đọc dòng thừa.

</details>

<details>
<summary><b>Câu 11:</b> Nhược điểm của keyset?</summary>

Không nhảy thẳng tới một trang bất kỳ.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao cần thêm <code>id</code> vào cuối <code>ORDER BY</code>?</summary>

Để thứ tự luôn xác định khi các cột trước bằng nhau.

</details>

<details>
<summary><b>Câu 13:</b> Thiếu cột phân định thì có thể gặp gì?</summary>

Dòng bị lặp hoặc bị sót ở ranh giới hai trang.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao <code>(a, b) &lt; (x, y)</code> chưa tốt trên MySQL 8.0?</summary>

Nó không tận dụng hết index, nên viết tách với điều kiện riêng cho cột đầu.

</details>

<details>
<summary><b>Câu 15:</b> Viết điều kiện keyset tách ra thế nào?</summary>

`a <= x AND (a < x OR b < y)`.

</details>

<details>
<summary><b>Câu 16:</b> Cột sắp xếp có <code>NULL</code> gây chuyện gì?</summary>

Các dòng đó bị mất, vì so sánh với `NULL` không đúng.

</details>

<details>
<summary><b>Câu 17:</b> Muốn lật lui bằng keyset thì làm sao?</summary>

Đảo dấu so sánh và thứ tự, lấy kết quả rồi đảo lại.

</details>

### Đếm

<details>
<summary><b>Câu 18:</b> Vì sao đếm tổng số dòng thường chậm?</summary>

Phải đi qua mọi dòng thỏa điều kiện.

</details>

<details>
<summary><b>Câu 19:</b> Biết còn trang sau mà không đếm bằng cách nào?</summary>

Lấy dư một dòng.

</details>

<details>
<summary><b>Câu 20:</b> Đếm có trần là gì?</summary>

Chỉ đếm tối đa một số, ví dụ 1000, rồi hiện "hơn 1000".

</details>

<details>
<summary><b>Câu 21:</b> <code>Page</code> và <code>Slice</code> trong Spring Data khác nhau thế nào?</summary>

`Page` chạy thêm câu đếm tổng, `Slice` chỉ biết còn trang sau hay không.

</details>

<details>
<summary><b>Câu 22:</b> Con số ước lượng số dòng của bảng lấy ở đâu?</summary>

`TABLE_ROWS` trong `information_schema.TABLES`.

</details>

### Chọn cách

<details>
<summary><b>Câu 23:</b> Cuộn vô tận nên dùng cách nào?</summary>

Keyset.

</details>

<details>
<summary><b>Câu 24:</b> Trang quản trị vài nghìn dòng nên dùng cách nào?</summary>

`OFFSET`, đơn giản và đủ nhanh.

</details>

<details>
<summary><b>Câu 25:</b> API cho đối tác lấy hết dữ liệu nên dùng cách nào?</summary>

Keyset, vì không được trùng hay sót.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao nên gói con trỏ thành một chuỗi?</summary>

Client không phụ thuộc cách sắp xếp bên trong.

</details>

<details>
<summary><b>Câu 27:</b> Mã hóa Base64 có bảo mật con trỏ không?</summary>

Không, ai cũng giải mã được. Vẫn phải kiểm tra quyền.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao cần giới hạn số trang và số dòng mỗi trang?</summary>

Để một yêu cầu quá lớn không làm chậm cả hệ thống.

</details>

<details>
<summary><b>Câu 29:</b> Đồng bộ theo <code>updated_at</code> có thể sót dòng vì sao?</summary>

Transaction ghi thời điểm sớm nhưng `COMMIT` muộn hơn mốc đã lấy.

</details>

<details>
<summary><b>Câu 30:</b> Đổi cách sắp xếp khi đang lật bằng keyset thì sao?</summary>

Phải bắt đầu lại từ đầu, con trỏ cũ không còn ý nghĩa.

</details>

---

| [« Bài 3: Tối ưu truy vấn](./03-query-optimization.md) | [Về đầu trang](#bài-4-lật-tới-trang-năm-nghìn-pagination) | [Bài 5: Partition »](./05-partitioning.md) |
| :--- | :---: | ---: |
