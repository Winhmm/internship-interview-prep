# Bài 4: Cố ý lặp lại để chạy nhanh hơn (Denormalization)

> **Database · Thiết kế · Bài 4/6**
>
> Bài trước dạy đừng lặp dữ liệu. Bài này dạy khi nào nên lặp, một cách có tính toán. Trang chủ hiện 20 bài viết, mỗi bài kèm số lượt thích. Đếm từ bảng 50 triệu dòng mỗi lần mở trang, hay cất sẵn con số? Người chuyên nghiệp phá luật được, vì họ biết cái giá phải trả.

**Sau bài này bạn sẽ nắm được:**

- [x] Kể bốn kiểu phi chuẩn hóa hay dùng
- [x] Đo trước và sau để biết có đáng không
- [x] Giữ dữ liệu lặp luôn khớp với bản gốc
- [x] Phát hiện và sửa khi hai bên lệch nhau
- [x] Phân biệt lặp dữ liệu với lưu lại lịch sử

**Bản đồ bài học:**

```mermaid
mindmap
  root((Phi chuẩn hóa))
    Bốn kiểu
      Cột đếm sẵn
      Chép cột
      Bảng tổng hợp
      Gộp bảng
    Giữ cho khớp
      Cùng transaction
      Trigger
      Tính lại định kỳ
    Khi nào
      Đo thấy chậm
      Đọc nhiều hơn ghi
    Cẩn thận
      Dòng nóng
      Bản gốc là ai
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Chưa đo thì chưa được phi chuẩn hóa. Chạy mục 1 trên máy bạn, ghi lại con số.
> 2. Với mỗi cột lặp, viết ra giấy hai câu: "bản gốc ở đâu?" và "ai cập nhật nó?". Không trả lời được thì đừng thêm.
> 3. Khi dạy, hỏi lớp: "bảng điểm danh ghi sẵn *vắng 3 buổi* ở đầu trang có phải là lặp không?". Phải, và ai cũng thấy tiện.

> [!NOTE]
> **Kiến thức cần có trước:** [Chuẩn hóa](./03-normalization.md), [Index](../sql/07-indexes.md), [Transaction](../sql/08-transactions.md).
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB. Thời gian trên máy bạn sẽ khác, hãy so **tỷ lệ**.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Đo trước đã](#1-đo-trước-đã)
2. [Bốn kiểu hay dùng](#2-bốn-kiểu-hay-dùng)
3. [Có nên làm không?](#3-có-nên-làm-không)
4. [Giữ cho khớp](#4-giữ-cho-khớp)
5. [Dòng nóng: khi ai cũng sửa cùng một chỗ](#5-dòng-nóng-khi-ai-cũng-sửa-cùng-một-chỗ)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Tiệm tạp hóa của bà Năm có một cuốn sổ nợ. Mỗi lần ai mua chịu, bà ghi một dòng: ngày, tên, món, tiền. Muốn biết chú Tám nợ bao nhiêu thì lật cả sổ, cộng lại. Sổ mỏng thì không sao.

Ba năm sau, sổ dày 400 trang. Chú Tám hỏi "tui nợ nhiêu rồi chị?", bà lật mười phút.

Bà dán thêm một **tờ giấy** ở bìa: *Tám: 850. Bảy: 120.* Mỗi lần ghi nợ, bà **sửa luôn** con số trên bìa. Có ai hỏi là trả lời ngay.

Rồi có hôm đông khách, bà ghi vào sổ mà quên sửa bìa. Chú Tám cãi: "bìa ghi 850 mà?". Bà lật sổ, cộng lại, ra 900. Từ đó có hai luật:

- **Sổ là đúng.** Bìa chỉ để xem nhanh.
- Tối chủ nhật, bà cộng lại từ sổ và sửa bìa cho khớp.

![Cuốn sổ nợ dày, và tờ giấy ghi sẵn tổng nợ ở bìa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-design/04-story.png)

Đối chiếu sang database:

- Cuốn sổ là bảng gốc đã chuẩn hóa. Tờ giấy ở bìa là **cột đếm sẵn**.
- "Ghi sổ xong sửa bìa luôn" là làm trong **cùng transaction**.
- "Sổ là đúng" là chỉ rõ **bản gốc** (source of truth).
- Tối chủ nhật là việc **đối soát** định kỳ.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Denormalization** | Cố ý lưu lặp để đọc nhanh | Tờ giấy ghi sẵn ở bìa |
| **Counter cache** | Cột lưu sẵn số đếm | "Tám: 850" |
| **Source of truth** | Bản được coi là đúng khi hai bên lệch | Cuốn sổ |
| **Reconciliation (đối soát)** | So hai bên và sửa cho khớp | Tối chủ nhật cộng lại |
| **Hot row (dòng nóng)** | Dòng bị quá nhiều người cùng sửa | Mọi người cùng chen vào ghi một ô |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Biết bốn kiểu và khi nào dùng |
| **Lần hai** | 4, 5 | Giữ cho khớp, tránh dòng nóng |
| **Khi ôn phỏng vấn** | 6 | Phân biệt lặp với lịch sử, trả lời phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Đo trước đã

```sql
CREATE TABLE posts (
    id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(50) NOT NULL,
    created_at DATETIME NOT NULL,
    KEY idx_posts_created (created_at)
);

CREATE TABLE likes (
    post_id INT NOT NULL,
    user_id INT NOT NULL,
    PRIMARY KEY (post_id, user_id)
);

SET SESSION cte_max_recursion_depth = 1000000;

INSERT INTO posts (title, created_at)
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 200)
SELECT CONCAT('Bài ', i), '2026-01-01' + INTERVAL i HOUR FROM n;

INSERT INTO likes
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 5000)
SELECT p.id, n.i FROM posts AS p JOIN n ON n.i <= p.id * 25;

ANALYZE TABLE posts, likes;
```

Trang chủ: 20 bài mới nhất kèm số lượt thích. Bảng `likes` có khoảng 500 nghìn dòng:

```sql
SELECT p.id, p.title, COUNT(l.user_id) AS likes
FROM posts AS p
LEFT JOIN likes AS l ON l.post_id = p.id
GROUP BY p.id, p.title, p.created_at
ORDER BY p.created_at DESC
LIMIT 20;
```

**Kết quả:**

```text
+-----+---------+-------+
| id  | title   | likes |
+-----+---------+-------+
| 200 | Bài 200 |  5000 |
| 199 | Bài 199 |  4975 |
| 198 | Bài 198 |  4950 |
...
+-----+---------+-------+
20 rows in set (806 ms)
```

Trước khi nghĩ tới lặp dữ liệu, **thử sửa câu lệnh**: chọn 20 bài trước, rồi mới đếm.

```sql
SELECT p.id, p.title, (SELECT COUNT(*) FROM likes AS l WHERE l.post_id = p.id) AS likes
FROM posts AS p
ORDER BY p.created_at DESC
LIMIT 20;
```

**Kết quả:**

```text
+-----+---------+-------+
| id  | title   | likes |
+-----+---------+-------+
| 200 | Bài 200 |  5000 |
| 199 | Bài 199 |  4975 |
| 198 | Bài 198 |  4950 |
...
+-----+---------+-------+
20 rows in set (8.3 ms)
```

Chỉ sửa cách viết mà đã nhanh hơn gần trăm lần, và **chưa phải lặp gì cả**. Nhiều dự án dừng ở đây là đủ. Nhưng vẫn phải đếm mỗi bài vài nghìn dòng. Bài nổi tiếng có một triệu lượt thích thì chậm. Giờ mới tới cách thứ ba, cất sẵn:

```sql
ALTER TABLE posts ADD COLUMN like_count INT NOT NULL DEFAULT 0;

UPDATE posts AS p SET like_count = (SELECT COUNT(*) FROM likes AS l WHERE l.post_id = p.id);
```

```sql
SELECT id, title, like_count FROM posts ORDER BY created_at DESC LIMIT 20;
```

**Kết quả:**

```text
+-----+---------+------------+
| id  | title   | like_count |
+-----+---------+------------+
| 200 | Bài 200 |       5000 |
| 199 | Bài 199 |       4975 |
| 198 | Bài 198 |       4950 |
...
+-----+---------+------------+
20 rows in set (0.4 ms)
```

**Thứ tự đúng:** sửa câu lệnh, thêm index, dùng cache, rồi mới phi chuẩn hóa.

---

## 2. Bốn kiểu hay dùng

| Kiểu | Ví dụ | Đỡ được gì |
| :--- | :--- | :--- |
| **Cột đếm sẵn** | `posts.like_count`, `products.rating_avg` | Đếm, tính trung bình mỗi lần đọc |
| **Chép cột từ bảng khác** | `order_items.category_id` chép từ `products` | Một lần `JOIN`, hoặc cho phép index gộp |
| **Bảng tổng hợp** | `daily_revenue(day, revenue)` | Quét hàng triệu dòng cho báo cáo |
| **Gộp bảng 1:1** | Đưa `profiles` vào `users` | `JOIN` cho thứ lúc nào cũng cần |

Kiểu thứ hai ít người để ý nhưng rất mạnh. "Đơn mới nhất của **thành phố** Huế": `city` ở `customers`, `created_at` ở `orders`. Một index không trải qua được hai bảng. Chép `city` vào `orders`, đánh index `(city, created_at)`, câu hỏi chạy tức thì.

![Bốn kiểu phi chuẩn hóa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-design/04-kinds.png)

---

## 3. Có nên làm không?

![Khi nào nên phi chuẩn hóa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-design/04-choose.png)

Ba điều kiện, cần **đủ cả ba**:

1. **Đo** thấy chậm, và đã thử sửa câu lệnh, thêm index.
2. **Đọc nhiều hơn ghi** rất nhiều lần. Lượt thích được xem hàng triệu lần, bấm vài nghìn lần.
3. **Lệch một chút không sao**, hoặc có cách giữ cho khớp tuyệt đối. Số lượt thích sai 1 thì không ai chết. **Số dư tài khoản** thì khác.

---

## 4. Giữ cho khớp

### 4.1. Cùng một transaction

```sql
START TRANSACTION;
INSERT INTO likes (post_id, user_id) VALUES (1, 9999);
UPDATE posts SET like_count = like_count + 1 WHERE id = 1;
COMMIT;

SELECT like_count, (SELECT COUNT(*) FROM likes WHERE post_id = 1) AS real_count FROM posts WHERE id = 1;
```

**Kết quả:**

```text
Query OK, 1 row affected

Query OK, 1 row affected

+------------+------------+
| like_count | real_count |
+------------+------------+
|         26 |         26 |
+------------+------------+
1 row in set
```

Viết `like_count = like_count + 1`, **đừng** đọc ra rồi ghi lại giá trị mới ([lost update](../sql/08-transactions.md#10-lost-update-lỗi-đọc-tính-ghi)). Và chỉ cộng khi thật sự thêm được dòng: bấm thích hai lần thì `INSERT` báo trùng, `UPDATE` không được chạy.

### 4.2. Ba cách, so sánh

| Cách | Khớp tới đâu | Nhược điểm |
| :--- | :--- | :--- |
| Trong transaction của ứng dụng | Luôn khớp | Mọi chỗ ghi đều phải nhớ |
| [Trigger](../sql/13-stored-procedures-and-triggers.md#4-trigger) | Luôn khớp, kể cả khi sửa tay | Chạy ngầm, khó thấy |
| Tính lại định kỳ | Trễ vài phút tới một ngày | Đơn giản nhất. Hợp với báo cáo |

### 4.3. Đối soát

Dù cách nào, vẫn phải có việc **tìm chỗ lệch**. Giả sử ai đó xóa thẳng trong Workbench:

```sql
DELETE FROM likes WHERE post_id = 2 AND user_id <= 5;

SELECT p.id, p.like_count AS saved, COUNT(l.user_id) AS actual
FROM posts AS p
LEFT JOIN likes AS l ON l.post_id = p.id
GROUP BY p.id, p.like_count
HAVING saved <> actual;
```

**Kết quả:**

```text
Query OK, 5 rows affected

+----+-------+--------+
| id | saved | actual |
+----+-------+--------+
|  2 |    50 |     45 |
+----+-------+--------+
1 row in set
```

Chạy câu này mỗi đêm. Ra dòng nào thì **ghi log** trước rồi mới sửa. Đêm nào cũng lệch nghĩa là có chỗ trong code quên cập nhật.

---

## 5. Dòng nóng: khi ai cũng sửa cùng một chỗ

Ca sĩ nổi tiếng đăng bài, mười nghìn người bấm thích trong một giây. Mười nghìn câu `UPDATE` cùng muốn khóa **một dòng** `posts`, và phải xếp hàng. Trước khi có `like_count`, họ chỉ thêm dòng vào `likes`, không ai chờ ai.

Hai cách:

**Chia ngăn.** Mỗi bài có nhiều ô đếm, mỗi lượt thích cộng vào một ô ngẫu nhiên. Đọc thì cộng các ô lại:

```sql
CREATE TABLE post_counters (
    post_id INT NOT NULL,
    slot TINYINT NOT NULL,
    likes INT NOT NULL DEFAULT 0,
    PRIMARY KEY (post_id, slot)
);

INSERT INTO post_counters (post_id, slot, likes) VALUES (1, FLOOR(RAND(1) * 10), 1)
ON DUPLICATE KEY UPDATE likes = likes + 1;

SELECT SUM(likes) AS likes FROM post_counters WHERE post_id = 1;
```

**Kết quả:**

```text
Query OK, 1 row affected

+-------+
| likes |
+-------+
|     1 |
+-------+
1 row in set
```

**Gom lại.** Đếm tạm trong [Redis](../nosql/02-redis.md), vài giây một lần cộng dồn vào MySQL bằng một câu.

![Mười nghìn người xếp hàng ở một ô, và chia ra mười ô](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-design/04-hot-row.png)

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Lưu giá vào chi tiết đơn hàng có phải phi chuẩn hóa không?

**Không.** Đó là ghi lại lịch sử. Cách phân biệt: khi bản gốc đổi, cột này **có phải đổi theo không**? Phải đổi thì là dữ liệu lặp. Không được đổi thì là một thông tin khác.

| Cột | Bản gốc đổi thì | Loại |
| :--- | :--- | :--- |
| `posts.like_count` | Phải đổi theo | Dữ liệu lặp |
| `order_items.price_at_sale` | **Không được** đổi | Lịch sử |
| `orders.shipping_address` | Không được đổi, đơn đã giao rồi | Lịch sử |

### 6.2. Cột tổng tiền trong đơn hàng?

`orders.total` tính được từ `order_items`. Vẫn nên lưu: đơn đã chốt thì các dòng không đổi nữa, nên không bao giờ lệch, và gần như màn hình nào cũng cần. Lưu ở thời điểm chốt đơn.

### 6.3. Khác gì cache?

Cache nằm **ngoài** database, mất cũng không sao, tự hết hạn. Cột lặp nằm trong database, tham gia được vào transaction, index và `ORDER BY`. Cần **sắp xếp theo** số lượt thích thì phải là cột.

### 6.4. NoSQL khuyến khích lặp dữ liệu, sao lại thế?

Vì nhiều hệ NoSQL không có `JOIN`. Mỗi màn hình một bản sao đã ghép sẵn. Đổi lại, ứng dụng phải tự lo cập nhật mọi bản sao.

---

## 7. Đoán kết quả

### 7.1. Lệch ở đâu?

```sql
INSERT IGNORE INTO likes (post_id, user_id) VALUES (1, 7);
UPDATE posts SET like_count = like_count + 1 WHERE id = 1;
```

<details>
<summary><b>Xem đáp án</b></summary>

Người số 7 bấm thích lần hai: `INSERT IGNORE` bỏ qua lặng lẽ, nhưng `UPDATE` vẫn cộng. Phải xem số dòng vừa thêm (`ROW_COUNT()`, hoặc giá trị trả về trong Java) rồi mới cộng.

</details>

### 7.2. Có nên không?

Ví điện tử thêm cột `balance` vào `users`, tính từ bảng `transactions`.

<details>
<summary><b>Xem đáp án</b></summary>

**Nên**, nhưng phải khớp tuyệt đối. Cộng lại hàng nghìn giao dịch mỗi lần xem số dư là không ổn, và cột này còn giúp `CHECK (balance >= 0)`. Điều kiện: mọi thay đổi số dư nằm cùng transaction với dòng giao dịch, khóa dòng khi trừ, đối soát mỗi đêm, và `transactions` là bản gốc, **không bao giờ** sửa hay xóa.

</details>

---

## 8. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Số đếm lệch dần theo thời gian | Có chỗ ghi mà quên cập nhật | Gom vào một phương thức, thêm đối soát |
| Số đếm lệch khi đông người | Đọc ra, cộng ở Java, ghi lại | `SET x = x + 1` |
| Ghi chậm hẳn sau khi thêm cột đếm | Dòng nóng | Chia ngăn, hoặc gom qua Redis |
| Không ai biết cột nào mới đúng | Không ghi rõ bản gốc | Ghi chú bằng `COMMENT` ngay trên cột |
| Thêm cột lặp rồi mà vẫn chậm | Vấn đề nằm chỗ khác | Đo trước bằng `EXPLAIN ANALYZE` |

---

## 9. Tóm tắt nhanh

- Chuẩn hóa trước, phi chuẩn hóa sau, chỉ khi đã **đo**.
- Bốn kiểu: cột đếm, chép cột, bảng tổng hợp, gộp bảng.
- Cần đủ: đọc nhiều hơn ghi, đã thử cách khác, chịu được lệch hoặc giữ khớp được.
- Cập nhật trong cùng transaction, bằng `x = x + 1`. Đối soát định kỳ.
- Luôn chỉ rõ bản gốc. Coi chừng dòng nóng.
- Giá lúc bán là lịch sử, không phải lặp.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Lặp hay lịch sử?

Phân loại: (a) `employees.department_name`, (b) `invoices.customer_tax_code`, (c) `playlists.song_count`, (d) `exam_results.passing_score_at_exam`.

<details>
<summary><b>Xem đáp án</b></summary>

(a) Lặp: phòng đổi tên thì phải đổi theo. (b) Lịch sử: hóa đơn đã xuất phải giữ mã số thuế lúc đó. (c) Lặp: cột đếm. (d) Lịch sử: điểm chuẩn của đúng kỳ thi đó.

</details>

### 10.2. Vừa: Điểm đánh giá

`reviews(id, product_id, stars)`. Trang danh sách cần điểm trung bình và số đánh giá. Nên lưu những cột nào ở `products`? Viết câu cập nhật khi có một đánh giá 4 sao mới.

<details>
<summary><b>Gợi ý</b></summary>

Chỉ lưu trung bình thì thêm đánh giá mới có tính lại được không?

</details>

<details>
<summary><b>Lời giải</b></summary>

Lưu **tổng** và **số lượng**, đừng chỉ lưu trung bình (làm tròn nhiều lần sẽ sai dần):

```sql
CREATE TABLE products (
    id INT PRIMARY KEY,
    review_count INT NOT NULL DEFAULT 0,
    star_sum INT NOT NULL DEFAULT 0,
    rating DECIMAL(3, 2) GENERATED ALWAYS AS (star_sum / NULLIF(review_count, 0)) STORED
);
INSERT INTO products (id, review_count, star_sum) VALUES (1, 2, 9);

UPDATE products SET review_count = review_count + 1, star_sum = star_sum + 4 WHERE id = 1;

SELECT * FROM products;
```

**Kết quả:**

```text
Query OK, 1 row affected

Query OK, 1 row affected

+----+--------------+----------+--------+
| id | review_count | star_sum | rating |
+----+--------------+----------+--------+
|  1 |            3 |       13 |   4.33 |
+----+--------------+----------+--------+
1 row in set
```

`rating` là cột tự sinh nên không bao giờ lệch với hai cột kia, và đánh index để sắp xếp được. Sửa đánh giá từ 4 xuống 2 sao: `star_sum = star_sum - 2`, số lượng giữ nguyên.

</details>

### 10.3. Khó: Bảng tin

Mạng xã hội 1 triệu người dùng. Mở ứng dụng là thấy bài mới của những người mình theo dõi, mới nhất trước. Hai cách: (A) lúc **đọc** thì tìm bài của mọi người mình theo dõi. (B) lúc **đăng** thì chép mã bài vào bảng tin của từng người theo dõi. So sánh, rồi chọn.

<details>
<summary><b>Lời giải</b></summary>

| | A: tính lúc đọc | B: chép lúc ghi |
| :--- | :--- | :--- |
| Đăng bài | Một dòng | Một dòng cho **mỗi** người theo dõi |
| Mở bảng tin | Gộp bài của hàng trăm người, sắp xếp | Đọc thẳng, rất nhanh |
| Người có 5 triệu người theo dõi | Không sao | Một bài đăng thành 5 triệu lần ghi |
| Hủy theo dõi, xóa bài | Đúng ngay | Phải dọn |

Thực tế người ta **kết hợp**: người thường thì B, vì đọc nhiều hơn đăng. Người nổi tiếng thì A: không chép, lúc đọc mới trộn thêm vào. Với 1 triệu người dùng và bảng tin giới hạn vài trăm bài gần nhất, cách A có index tốt và cache có thể **đã đủ**. Bắt đầu bằng A, đo, rồi mới sang B.

</details>

---

## 11. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Phi chuẩn hóa là gì?</summary>

Cố ý lưu lặp dữ liệu để đọc nhanh hơn.

</details>

<details>
<summary><b>Câu 2:</b> Khác gì với thiết kế dở?</summary>

Có chủ ý, đã đo, biết rõ bản gốc và cách giữ cho khớp.

</details>

<details>
<summary><b>Câu 3:</b> Trước khi phi chuẩn hóa nên thử những gì?</summary>

Sửa câu lệnh, thêm index, dùng cache.

</details>

<details>
<summary><b>Câu 4:</b> Kể bốn kiểu phi chuẩn hóa.</summary>

Cột đếm sẵn, chép cột từ bảng khác, bảng tổng hợp, gộp bảng một một.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao chép <code>city</code> vào <code>orders</code> lại giúp được index?</summary>

Một index chỉ nằm trên một bảng, chép sang thì có thể đánh index `(city, created_at)`.

</details>

<details>
<summary><b>Câu 6:</b> Điều kiện về tỷ lệ đọc và ghi?</summary>

Đọc nhiều hơn ghi rất nhiều lần.

</details>

### Giữ cho khớp

<details>
<summary><b>Câu 7:</b> Source of truth là gì?</summary>

Bản được coi là đúng khi hai nơi lệch nhau.

</details>

<details>
<summary><b>Câu 8:</b> Cách chắc chắn nhất để hai nơi luôn khớp?</summary>

Cập nhật cả hai trong cùng một transaction, hoặc dùng trigger.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao viết <code>x = x + 1</code> thay vì đọc ra rồi ghi lại?</summary>

Tránh mất cập nhật khi nhiều người cùng làm.

</details>

<details>
<summary><b>Câu 10:</b> Người dùng bấm thích hai lần thì đề phòng thế nào?</summary>

Khóa chính trên cặp bài và người, và chỉ cộng khi thật sự thêm được dòng.

</details>

<details>
<summary><b>Câu 11:</b> Đối soát là gì?</summary>

Định kỳ tính lại từ bản gốc và so với số đã lưu.

</details>

<details>
<summary><b>Câu 12:</b> Phát hiện lệch thì nên làm gì trước khi sửa?</summary>

Ghi lại để tìm nguyên nhân, vì lệch thường do code quên cập nhật.

</details>

<details>
<summary><b>Câu 13:</b> Khi nào tính lại định kỳ là đủ?</summary>

Khi số liệu trễ một chút không sao, như báo cáo.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao nên lưu tổng và số lượng thay vì trung bình?</summary>

Cập nhật được chính xác khi thêm, sửa, xóa, không bị sai số làm tròn.

</details>

### Dòng nóng

<details>
<summary><b>Câu 15:</b> Dòng nóng là gì?</summary>

Một dòng bị rất nhiều transaction cùng muốn sửa nên phải xếp hàng.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao thêm cột đếm lại sinh ra dòng nóng?</summary>

Trước đó mỗi người thêm một dòng riêng, giờ ai cũng sửa cùng một dòng.

</details>

<details>
<summary><b>Câu 17:</b> Chia ngăn bộ đếm hoạt động thế nào?</summary>

Cộng vào một ô ngẫu nhiên trong nhiều ô, đọc thì cộng tất cả các ô.

</details>

<details>
<summary><b>Câu 18:</b> Redis giúp gì cho bộ đếm?</summary>

Đếm rất nhanh trong bộ nhớ, rồi gom lại ghi vào MySQL theo từng đợt.

</details>

### Lặp hay lịch sử

<details>
<summary><b>Câu 19:</b> Câu hỏi để phân biệt dữ liệu lặp và lịch sử?</summary>

Bản gốc đổi thì cột này có phải đổi theo không?

</details>

<details>
<summary><b>Câu 20:</b> Giá trong chi tiết đơn hàng thuộc loại nào?</summary>

Lịch sử: giá lúc bán, không được đổi theo giá hiện tại.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao địa chỉ giao hàng phải chép vào đơn?</summary>

Khách đổi địa chỉ sau này thì đơn cũ vẫn phải ghi nơi đã giao.

</details>

<details>
<summary><b>Câu 22:</b> <code>orders.total</code> có nên lưu không?</summary>

Nên, lưu lúc chốt đơn, vì các dòng của đơn không đổi nữa.

</details>

<details>
<summary><b>Câu 23:</b> Lưu <code>balance</code> của ví cần điều kiện gì?</summary>

Cập nhật cùng transaction với dòng giao dịch, có khóa, có đối soát.

</details>

<details>
<summary><b>Câu 24:</b> Bảng giao dịch tiền có được sửa hoặc xóa dòng không?</summary>

Không. Sai thì thêm một dòng điều chỉnh.

</details>

### So sánh

<details>
<summary><b>Câu 25:</b> Cột lặp khác cache ở đâu?</summary>

Cột nằm trong database, dùng được với transaction, index, `ORDER BY`. Cache nằm ngoài và mất cũng không sao.

</details>

<details>
<summary><b>Câu 26:</b> Cần sắp xếp theo số lượt thích thì chọn cột hay cache?</summary>

Cột, để đánh index được.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao NoSQL hay lặp dữ liệu?</summary>

Nhiều hệ không có `JOIN`, nên ghép sẵn theo từng màn hình.

</details>

<details>
<summary><b>Câu 28:</b> Bảng tin chép lúc ghi có nhược điểm gì với người nổi tiếng?</summary>

Một bài đăng thành hàng triệu lần ghi.

</details>

<details>
<summary><b>Câu 29:</b> Cột tự sinh giúp gì khi phi chuẩn hóa?</summary>

Giá trị luôn khớp với các cột trong cùng dòng mà không phải tự cập nhật.

</details>

<details>
<summary><b>Câu 30:</b> Ghi chú bản gốc của một cột ở đâu cho tiện?</summary>

Ngay trên cột bằng `COMMENT`, và trong tài liệu thiết kế.

</details>

---

| [« Bài 3: Chuẩn hóa](./03-normalization.md) | [Về đầu trang](#bài-4-cố-ý-lặp-lại-để-chạy-nhanh-hơn-denormalization) | [Bài 5: Các mẫu thiết kế »](./05-common-patterns.md) |
| :--- | :---: | ---: |
