# Bài 5: Những tình huống lặp lại ở mọi dự án (Common Patterns)

> **Database · Thiết kế · Bài 5/6**
>
> Xóa mà vẫn muốn giữ. Xem lại ai đã sửa gì. Danh mục nhiều tầng. Gắn thẻ. Giá thay đổi theo mùa. Dự án nào rồi cũng gặp, và mỗi chuyện đều có vài cách làm quen thuộc. Biết sẵn thì đỡ phải tự nghĩ ra một cách sai.

**Sau bài này bạn sẽ nắm được:**

- [x] Xóa mềm mà không vướng `UNIQUE`
- [x] Quản lý trạng thái và lịch sử thay đổi
- [x] Lưu giá trị có hiệu lực theo thời gian
- [x] Chọn cách lưu cây nhiều tầng
- [x] Làm bình luận, đính kèm dùng chung cho nhiều loại đối tượng
- [x] Nhận ra mẫu EAV và lý do nên tránh

**Bản đồ bài học:**

```mermaid
mindmap
  root((Mẫu thiết kế))
    Vòng đời dòng
      Xóa mềm
      Trạng thái
      Lịch sử
    Thời gian
      Giá theo kỳ
      Đặt chỗ
    Cấu trúc
      Cây
      Gắn thẻ
      Dùng chung
    Nên tránh
      EAV
      Bảng vạn năng
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đọc lướt một lần cho biết **có những mẫu nào**. Gặp tình huống thì quay lại đọc kỹ mẫu đó.
> 2. Mỗi mẫu, chú ý cột "cái giá". Không mẫu nào miễn phí.
> 3. Khi dạy, mở một ứng dụng quen thuộc và hỏi: "nút này, bên dưới lưu thế nào?".

> [!NOTE]
> **Kiến thức cần có trước:** [Từ bản vẽ thành bảng](./02-relational-mapping.md), [CTE đệ quy](../sql/11-common-table-expressions.md).
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Xóa mềm](#1-xóa-mềm)
2. [Trạng thái và lịch sử](#2-trạng-thái-và-lịch-sử)
3. [Giá trị có hiệu lực theo thời gian](#3-giá-trị-có-hiệu-lực-theo-thời-gian)
4. [Cây nhiều tầng](#4-cây-nhiều-tầng)
5. [Quan hệ linh hoạt](#5-quan-hệ-linh-hoạt)
6. [Những mẫu nên tránh](#6-những-mẫu-nên-tránh)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Thư viện phường có cô Lành làm ba mươi năm. Người mới vào hỏi gì, cô cũng có sẵn câu trả lời.

"Bạn đọc nghỉ, xé thẻ luôn hả cô?" "Đừng. **Gạch chéo góc thẻ**, cất vào ngăn dưới. Tháng sau họ quay lại đó."

"Ai đổi hạn trả của cuốn này vậy cô?" "Lật mặt sau phiếu, ai sửa phải **ký tên, ghi ngày**."

"Phí phạt tăng từ mùng một, sách mượn tháng trước tính giá nào?" "Tra **bảng giá có ghi từ ngày, đến ngày**."

"Kệ này chia tầng, tầng chia ngăn, ngăn chia ô, ghi sao cho dễ tìm?" "Ghi luôn **đường đi**: K3-T2-N5."

Cô không thông minh hơn ai. Cô chỉ **gặp hết rồi**.

![Cô Lành và bốn cách làm quen thuộc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-design/05-story.png)

Đối chiếu sang database:

- Gạch chéo góc thẻ là **xóa mềm** (mục 1).
- Ký tên mặt sau phiếu là **bảng lịch sử** (mục 2).
- Bảng giá từ ngày tới ngày là **dữ liệu có hiệu lực** (mục 3).
- K3-T2-N5 là **materialized path** để lưu cây (mục 4).

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Soft delete** | Đánh dấu đã xóa, dòng vẫn còn | Gạch chéo góc thẻ |
| **Audit log** | Ghi ai sửa gì, lúc nào | Chữ ký mặt sau phiếu |
| **State machine** | Danh sách trạng thái và đường đi hợp lệ giữa chúng | Phiếu mượn: đang mượn, đã trả, quá hạn |
| **Closure table** | Bảng ghi mọi cặp tổ tiên và con cháu | Gia phả ghi đủ ông cháu, cụ chắt |
| **Polymorphic** | Một bảng trỏ tới nhiều loại đối tượng | Một xấp giấy ghi chú dán lên bất cứ thứ gì |
| **EAV** | Bảng ba cột: đối tượng, tên thuộc tính, giá trị | Danh sách "tên: giá trị" vô tận |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Xóa mềm, trạng thái, lịch sử, giá theo thời gian |
| **Lần hai** | 4, 5 | Lưu cây, gắn thẻ, bình luận dùng chung |
| **Khi ôn phỏng vấn** | 6, 7 | Nhận ra mẫu nên tránh, trả lời phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Xóa mềm

Thêm cột `deleted_at`. Còn trống nghĩa là đang sống:

```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(50) NOT NULL,
    deleted_at DATETIME NULL,
    alive_email VARCHAR(50) GENERATED ALWAYS AS (IF(deleted_at IS NULL, email, NULL)) VIRTUAL,
    CONSTRAINT uq_users_alive_email UNIQUE (alive_email)
);

INSERT INTO users (email) VALUES ('an@x.com');
UPDATE users SET deleted_at = '2026-06-01 10:00:00' WHERE email = 'an@x.com';
INSERT INTO users (email) VALUES ('an@x.com');

SELECT id, email, deleted_at FROM users;
```

**Kết quả:**

```text
Query OK, 1 row affected

Query OK, 1 row affected

Query OK, 1 row affected

+----+----------+---------------------+
| id | email    | deleted_at          |
+----+----------+---------------------+
|  1 | an@x.com | 2026-06-01 10:00:00 |
|  2 | an@x.com | NULL                |
+----+----------+---------------------+
2 rows in set
```

An xóa tài khoản rồi đăng ký lại bằng email cũ, vẫn được. Đặt `UNIQUE (email)` bình thường thì dòng đã xóa sẽ **chiếm chỗ mãi mãi**. Cột tự sinh `alive_email` là `NULL` khi đã xóa, mà `UNIQUE` thì bỏ qua `NULL`. Vẫn chặn được hai người đang sống trùng nhau:

```sql
INSERT INTO users (email) VALUES ('an@x.com');
```

**Lỗi:**

```text
ERROR 1062 (23000): Duplicate entry 'an@x.com' for key 'users.uq_users_alive_email'
```

| Được | Cái giá |
| :--- | :--- |
| Khôi phục được, giữ lịch sử, khóa ngoại không gãy | **Mọi** câu truy vấn phải nhớ `WHERE deleted_at IS NULL` |
| | Bảng phình ra, index chứa cả dòng chết |
| | Luật bảo vệ dữ liệu cá nhân có thể đòi xóa **thật** |

**Cách khác:** chuyển dòng sang bảng `users_archive` rồi xóa thật. Bảng chính luôn sạch, không ai quên `WHERE`. Chọn cách này khi hiếm khi cần khôi phục.

---

## 2. Trạng thái và lịch sử

### 2.1. Trạng thái

```sql
CREATE TABLE orders (
    id INT PRIMARY KEY AUTO_INCREMENT,
    status VARCHAR(20) NOT NULL DEFAULT 'NEW',
    CONSTRAINT chk_orders_status CHECK (status IN ('NEW', 'PAID', 'SHIPPED', 'DONE', 'CANCELLED'))
);

CREATE TABLE order_status_history (
    id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    from_status VARCHAR(20) NULL,
    to_status VARCHAR(20) NOT NULL,
    changed_by VARCHAR(30) NOT NULL,
    changed_at DATETIME NOT NULL,
    CONSTRAINT fk_osh_order FOREIGN KEY (order_id) REFERENCES orders (id),
    KEY idx_osh_order (order_id, changed_at)
);

INSERT INTO orders () VALUES ();
```

**Kết quả:**

```text
Query OK, 1 row affected
```

Chuyển trạng thái **kèm điều kiện trạng thái cũ**:

```sql
UPDATE orders SET status = 'PAID' WHERE id = 1 AND status = 'NEW';

UPDATE orders SET status = 'PAID' WHERE id = 1 AND status = 'NEW';
```

**Kết quả:**

```text
Query OK, 1 row affected

Query OK, 0 rows affected
```

Cổng thanh toán báo hai lần, lần thứ hai không đụng dòng nào. Ứng dụng thấy 0 dòng thì biết đơn đã được xử lý, khỏi giao hàng hai lần. Đơn đã hủy cũng không thể nhảy sang đã trả.

![Các trạng thái của đơn hàng và đường đi hợp lệ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-design/05-states.png)

> **Đừng dùng nhiều cột đúng sai** thay cho trạng thái: `is_paid`, `is_shipped`, `is_cancelled` cho phép 8 tổ hợp, trong đó có "đã hủy **và** đã giao".

### 2.2. Lịch sử thay đổi (audit)

Muốn ghi lại **mọi** thay đổi của **mọi** bảng, một bảng chung là đủ:

```sql
CREATE TABLE audit_log (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    table_name VARCHAR(50) NOT NULL,
    row_id BIGINT NOT NULL,
    action ENUM('INSERT', 'UPDATE', 'DELETE') NOT NULL,
    changes JSON NOT NULL,                          -- {"price": [250, 270]}
    actor VARCHAR(50) NOT NULL,
    created_at DATETIME(3) NOT NULL DEFAULT CURRENT_TIMESTAMP(3),
    KEY idx_audit_row (table_name, row_id)
);
```

Ở đây JSON rất hợp: mỗi bảng một kiểu, chỉ để xem lại. Ghi từ ứng dụng thì biết **người dùng nào**. Ghi từ [trigger](../sql/13-stored-procedures-and-triggers.md#4-trigger) thì chỉ biết tài khoản database. Bảng này chỉ thêm, **không bao giờ sửa**.

---

## 3. Giá trị có hiệu lực theo thời gian

Học phí đổi theo từng đợt, cần biết giá **tại một ngày bất kỳ**, kể cả giá đã lên lịch cho tháng sau:

```sql
CREATE TABLE course_prices (
    course_id INT NOT NULL,
    price INT NOT NULL,
    valid_from DATE NOT NULL,
    valid_to DATE NULL,                             -- NULL: tới khi có giá mới
    PRIMARY KEY (course_id, valid_from),
    CHECK (valid_to IS NULL OR valid_to > valid_from)
);

INSERT INTO course_prices VALUES
    (1, 800, '2026-01-01', '2026-07-01'), (1, 900, '2026-07-01', NULL);

SELECT price FROM course_prices
WHERE course_id = 1 AND valid_from <= '2026-06-30' AND (valid_to > '2026-06-30' OR valid_to IS NULL);
```

**Kết quả:**

```text
Query OK, 2 rows affected

+-------+
| price |
+-------+
|   800 |
+-------+
1 row in set
```

Quy ước **đầu tính, cuối không tính**: `[từ, tới)`. Giá cũ kết thúc 01/07, giá mới bắt đầu 01/07, không hở cũng không chồng. Viết `valid_to = '2026-06-30'` thì phải nghĩ thêm về 23:59:59.

MySQL không tự chặn được hai khoảng chồng nhau. Kiểm tra trong transaction, khóa dòng khóa học trước. (PostgreSQL chặn được bằng `EXCLUDE`.)

---

## 4. Cây nhiều tầng

Danh mục, sơ đồ công ty, bình luận lồng nhau. Bốn cách:

| Cách | Lưu gì | Đọc cả nhánh | Chuyển nhánh |
| :--- | :--- | :--- | :--- |
| **Adjacency list** | `parent_id` | Đệ quy | Sửa **một** dòng |
| **Materialized path** | `path = '/1/3/8/'` | `LIKE '/1/3/%'`, dùng được index | Sửa `path` của cả nhánh |
| **Closure table** | Bảng `(ancestor, descendant, depth)` | `JOIN` một lần | Xóa và thêm nhiều dòng |
| **Nested set** | Hai số `left`, `right` | Rất nhanh | Đánh số lại gần **cả bảng** |

**Chọn thế nào?** Bắt đầu bằng `parent_id` và [CTE đệ quy](../sql/11-common-table-expressions.md#5-đi-trên-cây). Đọc nhiều, cây sâu, thì thêm `path`:

```sql
CREATE TABLE categories (
    id INT PRIMARY KEY,
    name VARCHAR(20) NOT NULL,
    parent_id INT NULL,
    path VARCHAR(200) NOT NULL,
    KEY idx_categories_path (path)
);

INSERT INTO categories VALUES
    (1, 'Điện tử', NULL, '/1/'), (2, 'Điện thoại', 1, '/1/2/'), (3, 'Phụ kiện', 2, '/1/2/3/'), (4, 'Sách', NULL, '/4/');

SELECT name, path FROM categories WHERE path LIKE '/1/%';
```

**Kết quả:**

```text
Query OK, 4 rows affected

+------------+---------+
| name       | path    |
+------------+---------+
| Điện tử    | /1/     |
| Điện thoại | /1/2/   |
| Phụ kiện   | /1/2/3/ |
+------------+---------+
3 rows in set
```

Giữ **cả** `parent_id` làm bản gốc, `path` chỉ là bản chép để đọc nhanh, tính lại được bất cứ lúc nào. Dấu `/` ở cuối rất quan trọng: thiếu nó thì `/1` khớp luôn cả `/10`, `/11`.

Bình luận kiểu Facebook chỉ hai tầng? Đừng dùng cây. `parent_id` với quy định "trả lời chỉ gắn vào bình luận gốc" là đủ.

---

## 5. Quan hệ linh hoạt

### 5.1. Gắn thẻ

Quan hệ nhiều nhiều bình thường: `tags(id, name UNIQUE)`, `post_tags(post_id, tag_id)`. Câu hỏi hay gặp: bài có **đủ cả** hai thẻ `sql` và `java`?

```sql
CREATE TABLE tags (id INT PRIMARY KEY, name VARCHAR(20) NOT NULL UNIQUE);
CREATE TABLE post_tags (post_id INT, tag_id INT, PRIMARY KEY (post_id, tag_id), KEY (tag_id));
INSERT INTO tags VALUES (1, 'sql'), (2, 'java'), (3, 'web');
INSERT INTO post_tags VALUES (100, 1), (100, 2), (200, 1), (300, 1), (300, 2), (300, 3);

SELECT pt.post_id
FROM post_tags AS pt JOIN tags AS t ON t.id = pt.tag_id
WHERE t.name IN ('sql', 'java')
GROUP BY pt.post_id
HAVING COUNT(*) = 2;
```

**Kết quả:**

```text
Query OK, 3 rows affected

Query OK, 6 rows affected

+---------+
| post_id |
+---------+
|     100 |
|     300 |
+---------+
2 rows in set
```

`IN` tìm bài có **một trong hai**, `HAVING COUNT(*) = 2` giữ lại bài có đủ. Tên của kỹ thuật này là phép chia quan hệ (relational division).

### 5.2. Một bảng dùng chung cho nhiều loại

Bình luận gắn được vào bài viết, video, sản phẩm. Ba cách:

| Cách | Cấu trúc | Khóa ngoại | Nhận xét |
| :--- | :--- | :--- | :--- |
| Cặp loại và mã | `target_type`, `target_id` | **Không có** | Gọn, nhưng xóa bài viết thì bình luận mồ côi |
| Nhiều cột khóa ngoại | `post_id`, `video_id`, `product_id`, đúng một cột có giá trị | Có | Tốt khi có ít loại |
| Mỗi loại một bảng | `post_comments`, `video_comments` | Có | Rõ ràng, lặp code |

Cách thứ hai giữ được luật bằng `CHECK`:

```sql
CREATE TABLE comments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    post_id INT NULL,
    video_id INT NULL,
    body VARCHAR(200) NOT NULL,
    CONSTRAINT chk_comments_one_target CHECK ((post_id IS NOT NULL) + (video_id IS NOT NULL) = 1)
);

INSERT INTO comments (post_id, video_id, body) VALUES (1, 5, 'gắn vào hai nơi');
```

**Lỗi:**

```text
ERROR 3819 (HY000): Check constraint 'chk_comments_one_target' is violated.
```

---

## 6. Những mẫu nên tránh

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. EAV: bảng ba cột chứa cả thế giới

`product_attributes(product_id, name, value)`: mỗi thuộc tính một dòng. Nghe rất linh hoạt. Rồi thử hỏi "laptop RAM từ 16, màn hình dưới 15 inch, giá dưới 20 triệu":

```sql
SELECT p.id FROM products AS p
JOIN product_attributes AS ram    ON ram.product_id = p.id    AND ram.name = 'ram'    AND CAST(ram.value AS UNSIGNED) >= 16
JOIN product_attributes AS screen ON screen.product_id = p.id AND screen.name = 'screen' AND CAST(screen.value AS DECIMAL(4,1)) < 15
WHERE p.price < 20000;
```

Mỗi điều kiện một lần `JOIN`. Mọi giá trị là chữ, nên `ram` có thể là `mười sáu`. Không `NOT NULL`, không `CHECK`. Dùng cột [JSON](../sql/14-json-data.md) cho phần linh hoạt.

### 6.2. Bảng danh mục vạn năng

`lookup(type, code, name)` chứa chung trạng thái đơn, giới tính, tỉnh thành, loại xe. Khóa ngoại không ngăn được "giới tính của An là Hà Nội". Mỗi loại một bảng nhỏ, hoặc `CHECK`.

### 6.3. Danh sách trong một ô, cột đánh số

`tag_ids = '1,5,9'` hay `image1`, `image2`, `image3`. Đã nói ở [bài chuẩn hóa](./03-normalization.md#3-1nf-mỗi-ô-một-giá-trị).

### 6.4. Mỗi khách hàng một bộ bảng

`orders_company_a`, `orders_company_b`. Có 500 khách là 500 lần `ALTER TABLE`. Dùng một bảng với cột `company_id`, và đặt nó ở **đầu** mọi index. Khách rất lớn cần tách hẳn thì cho database riêng.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Bảng cấu hình của hệ thống lưu thế nào?

Mỗi cấu hình một dòng `settings(name PRIMARY KEY, value)` là chấp nhận được, dù trông giống EAV: ít dòng, không ai lọc theo giá trị. Có kiểu rõ ràng thì tốt hơn: một bảng **một dòng**, mỗi cấu hình một cột.

### 7.2. Lưu file ảnh vào database?

Không. Lưu ở kho file, database chỉ giữ đường dẫn, kích thước, loại file.

### 7.3. Đa ngôn ngữ cho dữ liệu?

Bảng `course_translations(course_id, lang, title, description)`, khóa chính `(course_id, lang)`. Đừng tạo cột `title_vi`, `title_en`.

### 7.4. Chặn đặt chỗ trùng giờ?

Khung giờ **cố định** (ca 1, ca 2): `UNIQUE (room_id, date, slot)`, đơn giản và chắc chắn. Giờ **tự do**: khóa dòng phòng rồi kiểm tra chồng giờ, xem [bài transaction](../sql/08-transactions.md#134-đặt-phòng-họp-kiểm-tra-chưa-có). Thiết kế theo khung cố định được thì nên chọn.

### 7.5. Số hóa đơn phải liên tục, không nhảy cóc?

`AUTO_INCREMENT` **không** đảm bảo điều đó, vì transaction hủy vẫn tiêu mất số. Dùng một bảng đếm riêng, khóa dòng khi lấy số, trong cùng transaction với hóa đơn. Chậm hơn, nên chỉ dùng khi luật bắt buộc.

---

## 8. Đoán kết quả

### 8.1. Thiếu gì?

```sql
SELECT COUNT(*) FROM users;
```

Báo cáo ghi "10.000 người dùng", trong khi trang quản lý hiện 7.200. Dự án dùng xóa mềm.

<details>
<summary><b>Xem đáp án</b></summary>

Quên `WHERE deleted_at IS NULL`. Đây là lỗi **chắc chắn** sẽ xảy ra với xóa mềm. Giảm rủi ro bằng một view `active_users`, hoặc `@SoftDelete` của Hibernate.

</details>

### 8.2. Bài nào hiện ra?

Mục 5.1, đổi thành `HAVING COUNT(*) = 2` nhưng bỏ `WHERE`. Bài 300 có ba thẻ.

<details>
<summary><b>Xem đáp án</b></summary>

Chỉ bài **100**: bài có **đúng hai thẻ bất kỳ**, không phải bài có `sql` và `java`. `WHERE` lọc theo thẻ cần tìm mới làm `COUNT` có ý nghĩa.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Đăng ký lại bằng email cũ báo trùng | `UNIQUE` tính cả dòng đã xóa mềm | Cột tự sinh cho dòng còn sống |
| Đơn vừa hủy vừa đã giao | Nhiều cột đúng sai | Một cột trạng thái |
| Xử lý thanh toán hai lần | Đổi trạng thái không kèm trạng thái cũ | `WHERE status = 'NEW'` và xem số dòng |
| Hai mức giá cùng hiệu lực một ngày | Khoảng thời gian chồng nhau | Quy ước `[từ, tới)`, kiểm tra khi ghi |
| Bình luận trỏ tới bài đã xóa | `target_type`, `target_id` không có khóa ngoại | Nhiều cột khóa ngoại, hoặc dọn định kỳ |
| `/1` khớp cả danh mục 10, 11 | Thiếu dấu `/` ở cuối `path` | `/1/` |

---

## 10. Tóm tắt nhanh

- Xóa mềm: `deleted_at`, `UNIQUE` qua cột tự sinh, nhớ `WHERE`. Hoặc bảng lưu trữ.
- Trạng thái: một cột, đổi kèm điều kiện trạng thái cũ, có bảng lịch sử.
- Giá theo thời gian: khoảng `[từ, tới)`.
- Cây: `parent_id` trước, thêm `path` khi cần đọc nhanh.
- Dùng chung nhiều loại: nhiều cột khóa ngoại cộng `CHECK`.
- Tránh EAV, bảng danh mục vạn năng, danh sách trong một ô.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Chọn mẫu

(a) Bài viết lưu nháp, chờ duyệt, đã đăng. (b) Xem lại hợp đồng đã sửa những gì. (c) Địa chỉ: tỉnh, huyện, xã. (d) Lương nhân viên từng thời kỳ.

<details>
<summary><b>Xem đáp án</b></summary>

(a) Cột trạng thái. (b) Bảng lịch sử, hoặc lưu từng **phiên bản** của hợp đồng. (c) Ba tầng cố định, không cần cây: ba bảng, hoặc một bảng có `parent_id`. (d) Giá trị có hiệu lực: `salaries(employee_id, amount, valid_from, valid_to)`.

</details>

### 11.2. Vừa: Giá mới có hiệu lực

Khóa 1 tăng lên 1000 từ 01/10/2026. Viết các câu lệnh cập nhật `course_prices`, trong một transaction.

<details>
<summary><b>Lời giải</b></summary>

```sql
START TRANSACTION;
UPDATE course_prices SET valid_to = '2026-10-01' WHERE course_id = 1 AND valid_to IS NULL;
INSERT INTO course_prices VALUES (1, 1000, '2026-10-01', NULL);
COMMIT;

SELECT * FROM course_prices WHERE course_id = 1;
```

**Kết quả:**

```text
Query OK, 1 row affected

Query OK, 1 row affected

+-----------+-------+------------+------------+
| course_id | price | valid_from | valid_to   |
+-----------+-------+------------+------------+
|         1 |   800 | 2026-01-01 | 2026-07-01 |
|         1 |   900 | 2026-07-01 | 2026-10-01 |
|         1 |  1000 | 2026-10-01 | NULL       |
+-----------+-------+------------+------------+
3 rows in set
```

Đóng khoảng cũ trước, mở khoảng mới sau. Thiếu transaction mà hỏng giữa chừng thì từ tháng 10 khóa học **không có giá**.

</details>

### 11.3. Khó: Danh bạ gia đình

Ứng dụng gia phả: mỗi người có cha, mẹ, vợ chồng (có thể nhiều lần kết hôn), con nuôi. Cần hỏi: tổ tiên của một người, con cháu của một người, hai người có họ hàng không. Thiết kế.

<details>
<summary><b>Gợi ý</b></summary>

Mỗi người có **hai** cha mẹ, nên đây không còn là cây.

</details>

<details>
<summary><b>Lời giải</b></summary>

```text
people        (id, full_name, birth_date, death_date)
parent_child  (parent_id, child_id, type)   type: BIOLOGICAL, ADOPTED, khóa chính (parent_id, child_id)
marriages     (id, person1_id, person2_id, from_date, to_date), CHECK (person1_id < person2_id)
```

- Dùng bảng `parent_child` thay cho hai cột `father_id`, `mother_id`: chứa được con nuôi có cả cha mẹ ruột lẫn cha mẹ nuôi.
- `CHECK (person1_id < person2_id)` để không ghi một cuộc hôn nhân hai lần theo hai chiều.
- Tổ tiên, con cháu: CTE đệ quy. Có họ hàng: tập tổ tiên của hai người có phần chung.
- Mang theo `path` hoặc dùng `UNION`: đi lên theo cả cha và mẹ có thể **gặp lại** cùng một người qua hai đường.
- Luật không thể viết bằng `CHECK`: con không được là tổ tiên của chính cha mẹ mình. Kiểm tra trong ứng dụng khi thêm.

</details>

---

## 12. Câu hỏi ôn tập

### Xóa mềm

<details>
<summary><b>Câu 1:</b> Xóa mềm là gì?</summary>

Đánh dấu dòng là đã xóa, thường bằng cột `deleted_at`, thay vì xóa hẳn.

</details>

<details>
<summary><b>Câu 2:</b> Nhược điểm lớn nhất?</summary>

Mọi truy vấn phải nhớ lọc dòng đã xóa.

</details>

<details>
<summary><b>Câu 3:</b> Xóa mềm làm hỏng <code>UNIQUE</code> thế nào?</summary>

Dòng đã xóa vẫn chiếm giá trị, không thêm lại được.

</details>

<details>
<summary><b>Câu 4:</b> Cách giữ <code>UNIQUE</code> chỉ cho dòng còn sống trong MySQL?</summary>

Cột tự sinh bằng `NULL` khi đã xóa, rồi đặt `UNIQUE` lên cột đó.

</details>

<details>
<summary><b>Câu 5:</b> Có cách nào khác thay cho xóa mềm?</summary>

Chuyển dòng sang bảng lưu trữ rồi xóa thật ở bảng chính.

</details>

### Trạng thái và lịch sử

<details>
<summary><b>Câu 6:</b> Vì sao một cột trạng thái tốt hơn nhiều cột đúng sai?</summary>

Tránh những tổ hợp vô lý như vừa hủy vừa đã giao.

</details>

<details>
<summary><b>Câu 7:</b> Đổi trạng thái an toàn viết thế nào?</summary>

`UPDATE ... SET status = 'PAID' WHERE id = ? AND status = 'NEW'` rồi kiểm tra số dòng.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao cách đó chống được xử lý hai lần?</summary>

Lần thứ hai không còn dòng nào khớp trạng thái cũ.

</details>

<details>
<summary><b>Câu 9:</b> Audit log ghi những gì?</summary>

Bảng nào, dòng nào, đổi gì, ai, lúc nào.

</details>

<details>
<summary><b>Câu 10:</b> Audit log có được sửa không?</summary>

Không, chỉ thêm.

</details>

<details>
<summary><b>Câu 11:</b> Ghi audit bằng trigger thiếu thông tin gì?</summary>

Người dùng thật của ứng dụng, vì trigger chỉ biết tài khoản database.

</details>

### Thời gian

<details>
<summary><b>Câu 12:</b> Lưu giá thay đổi theo thời gian thế nào?</summary>

Mỗi mức giá một dòng có `valid_from` và `valid_to`.

</details>

<details>
<summary><b>Câu 13:</b> Quy ước <code>[từ, tới)</code> có lợi gì?</summary>

Khoảng sau nối liền khoảng trước, không hở, không chồng, khỏi lo 23:59:59.

</details>

<details>
<summary><b>Câu 14:</b> Lấy giá tại một ngày bằng điều kiện nào?</summary>

`valid_from <= ngày AND (valid_to > ngày OR valid_to IS NULL)`.

</details>

<details>
<summary><b>Câu 15:</b> Khung giờ cố định thì chặn đặt trùng bằng gì?</summary>

`UNIQUE (room_id, date, slot)`.

</details>

<details>
<summary><b>Câu 16:</b> <code>AUTO_INCREMENT</code> có đảm bảo số liên tục không?</summary>

Không, transaction bị hủy vẫn làm mất số.

</details>

### Cây

<details>
<summary><b>Câu 17:</b> Bốn cách lưu cây?</summary>

Adjacency list, materialized path, closure table, nested set.

</details>

<details>
<summary><b>Câu 18:</b> Nên bắt đầu bằng cách nào?</summary>

Cột `parent_id` và CTE đệ quy.

</details>

<details>
<summary><b>Câu 19:</b> Materialized path đọc cả nhánh thế nào?</summary>

`WHERE path LIKE '/1/3/%'`.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao <code>path</code> cần dấu <code>/</code> ở cuối?</summary>

Để `/1/` không khớp nhầm `/10/`.

</details>

<details>
<summary><b>Câu 21:</b> Nested set yếu ở đâu?</summary>

Thêm hoặc chuyển nhánh phải đánh số lại gần cả bảng.

</details>

### Quan hệ linh hoạt

<details>
<summary><b>Câu 22:</b> Tìm bài có đủ hai thẻ viết thế nào?</summary>

Lọc `IN` hai thẻ, `GROUP BY` bài, `HAVING COUNT(*) = 2`.

</details>

<details>
<summary><b>Câu 23:</b> Cặp <code>target_type</code>, <code>target_id</code> có nhược điểm gì?</summary>

Không đặt được khóa ngoại, dễ có dữ liệu mồ côi.

</details>

<details>
<summary><b>Câu 24:</b> Giữ luật "chỉ gắn vào đúng một nơi" bằng gì?</summary>

Nhiều cột khóa ngoại và một `CHECK` đếm số cột có giá trị.

</details>

<details>
<summary><b>Câu 25:</b> Dữ liệu nhiều ngôn ngữ nên lưu thế nào?</summary>

Bảng bản dịch với khóa `(id, lang)`.

</details>

### Nên tránh

<details>
<summary><b>Câu 26:</b> EAV là gì, vì sao nên tránh?</summary>

Bảng ba cột đối tượng, tên, giá trị. Mất kiểu dữ liệu, mất ràng buộc, truy vấn phải `JOIN` nhiều lần.

</details>

<details>
<summary><b>Câu 27:</b> Thay EAV bằng gì?</summary>

Cột thật cho phần chung, cột JSON cho phần linh hoạt.

</details>

<details>
<summary><b>Câu 28:</b> Bảng danh mục vạn năng có hại gì?</summary>

Khóa ngoại không ngăn được giá trị sai loại.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao không nên tạo bộ bảng riêng cho từng khách hàng?</summary>

Mỗi lần đổi cấu trúc phải làm lại hàng trăm lần. Dùng cột `company_id`.

</details>

<details>
<summary><b>Câu 30:</b> Có nên lưu file ảnh trong database không?</summary>

Không, lưu ở kho file và giữ đường dẫn trong database.

</details>

---

| [« Bài 4: Phi chuẩn hóa](./04-denormalization.md) | [Về đầu trang](#bài-5-những-tình-huống-lặp-lại-ở-mọi-dự-án-common-patterns) | [Bài 6: Bài toán tổng hợp »](./06-case-study.md) |
| :--- | :---: | ---: |
