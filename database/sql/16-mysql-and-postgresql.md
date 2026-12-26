# Bài 16: Từ MySQL sang PostgreSQL và SQL Server (SQL Dialects)

> **Database · SQL · Bài 16/16**
>
> Bạn học bằng MySQL, công ty lại dùng PostgreSQL. Lo không? Chín phần mười câu lệnh chạy y nguyên. Một phần còn lại nằm gọn trong bài này: những chỗ gõ quen tay là lỗi, và những thứ bên kia có mà MySQL không có.

**Sau bài này bạn sẽ nắm được:**

- [x] Tra nhanh cách viết tương đương giữa MySQL, PostgreSQL, SQL Server
- [x] Tránh bốn lỗi đầu tiên khi chuyển sang PostgreSQL
- [x] Dùng vài thứ hay của PostgreSQL: `RETURNING`, `DISTINCT ON`, `FILTER`, DDL trong transaction
- [x] Trả lời "chọn MySQL hay PostgreSQL" có lý lẽ

**Bản đồ bài học:**

```mermaid
mindmap
  root((Tiếng địa phương của SQL))
    Giống nhau
      SELECT JOIN GROUP BY
      Window và CTE
      Transaction
    Khác cách viết
      Dấu nháy
      Tự tăng
      Nối chuỗi
      Ngày giờ
    Khác tính nết
      Hoa thường
      NULL khi sắp xếp
      DDL và transaction
    Chọn cái nào
      Dự án có sẵn
      Tính năng cần
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đừng học thuộc bảng tra. Đọc mục 2 một lần cho biết **chỗ nào hay vấp**, lúc làm thì mở ra tra.
> 2. Bật PostgreSQL bằng Docker rồi gõ lại vài bài cũ. Mỗi lỗi gặp phải dạy nhiều hơn mười dòng lý thuyết.
> 3. Khi dạy, chia lớp hai nhóm, một nhóm MySQL, một nhóm PostgreSQL, cùng làm một đề rồi so câu lệnh.

> [!NOTE]
> **Kiến thức cần có trước:** các bài SQL từ 1 tới 11.
>
> Phần MySQL chạy thật trên **MySQL 8.0.46**, phần PostgreSQL chạy thật trên **PostgreSQL 16**. Cột SQL Server viết theo tài liệu của Microsoft, chưa chạy lại.
>
> Thử nhanh PostgreSQL: `docker run -d --name pg -e POSTGRES_PASSWORD=secret -p 5432:5432 postgres:16`, rồi `docker exec -it pg psql -U postgres`.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Bảng tra nhanh](#1-bảng-tra-nhanh)
2. [Bốn chỗ hay vấp khi sang PostgreSQL](#2-bốn-chỗ-hay-vấp-khi-sang-postgresql)
3. [Những thứ hay của PostgreSQL](#3-những-thứ-hay-của-postgresql)
4. [Khác nhau ở bên trong](#4-khác-nhau-ở-bên-trong)
5. [Chọn cái nào?](#5-chọn-cái-nào)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Minh quê Huế, vào Sài Gòn học. Tuần đầu, cô bán xôi hỏi: "Lấy bịch hay lấy tô?". Minh đứng hình ba giây rồi mới hiểu "bịch" là cái túi ni lông.

Về phòng, bạn cùng phòng người Hà Nội bảo "cái thìa ở trong tủ". Minh mở tủ tìm mãi, hóa ra là cái muỗng.

Không ai phải học tiếng Việt lại từ đầu. Ngữ pháp như nhau, chín mươi phần trăm từ như nhau. Chỉ có vài chục từ địa phương, và một hai chỗ **cùng một từ mà khác nghĩa**, đó mới là chỗ dễ nhầm.

Sau một tháng, Minh có một cuốn sổ nhỏ ba cột: Huế, Sài Gòn, Hà Nội. Tới cuối năm thì không cần mở sổ nữa.

![Ba vùng ba cách gọi, cùng một cái muỗng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/16-story.png)

Đối chiếu sang SQL:

- Tiếng Việt chung là **chuẩn SQL**: `SELECT`, `JOIN`, `GROUP BY` ở đâu cũng vậy.
- Tiếng địa phương là **dialect** của từng hệ quản trị.
- Cùng từ khác nghĩa: dấu nháy kép `"` ở MySQL là chuỗi, ở PostgreSQL là **tên cột**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Dialect** | Biến thể cú pháp của từng hệ quản trị | Tiếng địa phương |
| **Identifier** | Tên bảng, tên cột | Tên riêng |
| **Upsert** | Chưa có thì thêm, có rồi thì sửa | "Chưa có tên trong sổ thì ghi, có rồi thì sửa số điện thoại" |
| **`RETURNING`** | Trả về dòng vừa ghi | Người bán đưa lại hóa đơn ngay |
| **Schema (PostgreSQL)** | Ngăn chia bên trong một database | Từng ngăn trong tủ |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2 | Viết được câu lệnh cơ bản trên cả hai |
| **Lần hai** | 3, 4 | Dùng những thứ hay của PostgreSQL |
| **Khi ôn phỏng vấn** | 5, 6 | Trả lời chọn hệ quản trị nào, chuyển đổi ra sao |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Bảng tra nhanh

| Việc | MySQL | PostgreSQL | SQL Server |
| :--- | :--- | :--- | :--- |
| Khóa tự tăng | `INT AUTO_INCREMENT` | `INT GENERATED ALWAYS AS IDENTITY` | `INT IDENTITY(1,1)` |
| Chuỗi | `'An'` hoặc `"An"` | Chỉ `'An'` | Chỉ `'An'` |
| Bọc tên cột trùng từ khóa | `` `order` `` | `"order"` | `[order]` |
| Lấy 10 dòng | `LIMIT 10` | `LIMIT 10` | `SELECT TOP 10 ...` |
| Bỏ 20 lấy 10 | `LIMIT 10 OFFSET 20` | `LIMIT 10 OFFSET 20` | `OFFSET 20 ROWS FETCH NEXT 10 ROWS ONLY` |
| Nối chuỗi | `CONCAT(a, b)` | `a \|\| b` | `a + b`, `CONCAT(a, b)` |
| Thay `NULL` | `IFNULL`, `COALESCE` | `COALESCE` | `ISNULL`, `COALESCE` |
| Rẽ nhánh ngắn | `IF(dk, a, b)` | `CASE WHEN` | `IIF(dk, a, b)` |
| Bây giờ | `NOW()` | `now()` | `GETDATE()` |
| Cộng 7 ngày | `d + INTERVAL 7 DAY` | `d + INTERVAL '7 days'` | `DATEADD(day, 7, d)` |
| Số ngày giữa hai ngày | `DATEDIFF(b, a)` | `b - a` | `DATEDIFF(day, a, b)` |
| Định dạng ngày | `DATE_FORMAT(d, '%Y-%m')` | `to_char(d, 'YYYY-MM')` | `FORMAT(d, 'yyyy-MM')` |
| Gộp chuỗi trong nhóm | `GROUP_CONCAT(x)` | `string_agg(x, ',')` | `STRING_AGG(x, ',')` |
| Đúng sai | `TINYINT(1)` | `BOOLEAN` | `BIT` |
| Thêm hoặc sửa | `ON DUPLICATE KEY UPDATE` | `ON CONFLICT ... DO UPDATE` | `MERGE` |
| Nối ngoài hai phía | Không có, dùng `UNION` | `FULL JOIN` | `FULL JOIN` |
| Liệt kê bảng | `SHOW TABLES;` | `\dt` | `sys.tables` |
| Xem cấu trúc bảng | `DESCRIBE t;` | `\d t` | `sp_help t` |

---

## 2. Bốn chỗ hay vấp khi sang PostgreSQL

```sql
CREATE TABLE customers (
    id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(30) NOT NULL,
    city VARCHAR(20),
    vip BOOLEAN NOT NULL DEFAULT FALSE
);

INSERT INTO customers (name, city, vip) VALUES ('An', 'Huế', TRUE), ('bình', NULL, FALSE), ('Chi', 'Huế', FALSE);

SELECT * FROM customers;
```

**Kết quả:**

```text
 id | name | city | vip
----+------+------+-----
  1 | An   | Huế  | t
  2 | bình |      | f
  3 | Chi  | Huế  | f
(3 rows)
```

### 2.1. Dấu nháy kép không phải là chuỗi

```sql
SELECT * FROM customers WHERE name = "An";
```

**Lỗi:**

```text
ERROR:  column "An" does not exist
LINE 1: SELECT * FROM customers WHERE name = "An";
                                             ^
```

PostgreSQL hiểu `"An"` là **cột tên An**. Tập dùng nháy đơn ngay cả khi viết MySQL là tránh được luôn.

### 2.2. Tìm kiếm phân biệt hoa thường

```sql
SELECT name FROM customers WHERE name = 'an';

SELECT name FROM customers WHERE name ILIKE 'BÌNH';
```

**Kết quả:**

```text
 name
------
(0 rows)

 name
------
 bình
(1 row)
```

Câu đầu không ra ai. MySQL mặc định coi `an` và `An` như nhau, PostgreSQL thì **không**. Dùng `ILIKE`, hoặc so `lower(name) = lower(...)` kèm index trên `lower(name)`. Đăng nhập bằng email là chỗ hay dính nhất.

### 2.3. Tên bảng, tên cột viết hoa

PostgreSQL tự đổi mọi tên **không có nháy** thành chữ thường. `SELECT userName` thành `username`. Lỡ tạo cột `"userName"` có nháy thì cả đời phải gõ nháy. Quy ước: `snake_case`, chữ thường, không nháy.

### 2.4. Kiểu dữ liệu nghiêm hơn

```sql
SELECT * FROM customers WHERE id = 'abc';
```

**Lỗi:**

```text
ERROR:  invalid input syntax for type integer: "abc"
LINE 1: SELECT * FROM customers WHERE id = 'abc';
                                           ^
```

```sql
SELECT 'abc' = 0 AS mysql_says;
```

**Kết quả:**

```text
+------------+
| mysql_says |
+------------+
|          1 |
+------------+
1 row in set
```

MySQL lặng lẽ đổi `'abc'` thành 0 rồi bảo **đúng**. PostgreSQL từ chối. Khó tính, nhưng bắt được lỗi sớm.

Ngoài ra: khi sắp tăng dần, `NULL` đứng **đầu** ở MySQL và đứng **cuối** ở PostgreSQL. Cần rõ ràng thì PostgreSQL có `NULLS FIRST`, `NULLS LAST`.

---

## 3. Những thứ hay của PostgreSQL

### 3.1. RETURNING: ghi xong lấy lại luôn

```sql
INSERT INTO customers (name, city) VALUES ('Dũng', 'Đà Lạt') RETURNING id, name, vip;

UPDATE customers SET vip = TRUE WHERE city = 'Huế' RETURNING id, name;
```

**Kết quả:**

```text
 id | name | vip
----+------+-----
  4 | Dũng | f
(1 row)

 id | name
----+------
  1 | An
  3 | Chi
(2 rows)
```

MySQL phải hỏi thêm `LAST_INSERT_ID()`, và không có cách nào biết `UPDATE` vừa đụng tới dòng nào.

### 3.2. Upsert

```sql
ALTER TABLE customers ADD CONSTRAINT uq_customers_name UNIQUE (name);

INSERT INTO customers (name, city) VALUES ('An', 'Hà Nội')
ON CONFLICT (name) DO UPDATE SET city = EXCLUDED.city
RETURNING *;
```

**Kết quả:**

```text
 id | name |  city  | vip
----+------+--------+-----
  1 | An   | Hà Nội | t
(1 row)
```

Để ý `id` trong kết quả: thử thêm người mới sau đó, số sẽ bị **nhảy một nấc**, vì số tự tăng đã được lấy ra trước khi biết là trùng. MySQL cũng vậy.

### 3.3. DISTINCT ON: dòng đầu mỗi nhóm

```sql
CREATE TABLE orders (
    id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id INT NOT NULL REFERENCES customers (id),
    amount INT NOT NULL,
    created_at DATE NOT NULL
);
INSERT INTO orders (customer_id, amount, created_at) VALUES
    (1, 500, '2026-06-01'), (1, 900, '2026-06-20'), (3, 300, '2026-06-05'), (3, 100, '2026-06-08');

SELECT DISTINCT ON (customer_id) customer_id, amount, created_at
FROM orders
ORDER BY customer_id, created_at DESC;
```

**Kết quả:**

```text
 customer_id | amount | created_at
-------------+--------+------------
           1 |    900 | 2026-06-20
           3 |    100 | 2026-06-08
(2 rows)
```

"Đơn mới nhất của mỗi khách" trong ba dòng, thay cho `ROW_NUMBER` bọc trong `WITH`.

### 3.4. FILTER: xoay bảng dễ đọc

```sql
SELECT customer_id,
       count(*) FILTER (WHERE amount >= 500) AS big,
       count(*) FILTER (WHERE amount < 500) AS small
FROM orders
GROUP BY customer_id
ORDER BY customer_id;
```

**Kết quả:**

```text
 customer_id | big | small
-------------+-----+-------
           1 |   2 |     0
           3 |   0 |     2
(2 rows)
```

### 3.5. DDL nằm trong transaction được

```sql
BEGIN;
ALTER TABLE orders ADD COLUMN note TEXT;
DROP TABLE orders;
ROLLBACK;

SELECT count(*) AS still_here FROM orders;
```

**Kết quả:**

```text
 still_here
------------
          4
(1 row)
```

Lỡ tay `DROP TABLE` trong transaction thì `ROLLBACK` là về như cũ. Ở MySQL, DDL **tự `COMMIT`** ngay ([bài 8, mục 4.2](./08-transactions.md#42-ddl-gây-commit-ngầm)). Nhờ vậy, một bước nâng cấp database gồm năm lệnh ở PostgreSQL hoặc xong hết, hoặc không gì cả.

---

## 4. Khác nhau ở bên trong

| | MySQL (InnoDB) | PostgreSQL |
| :--- | :--- | :--- |
| Dữ liệu nằm ở đâu | Trong cây của khóa chính (clustered index) | Trong một đống riêng (heap), mọi index đều trỏ tới đó |
| Bản cũ của dòng khi `UPDATE` | Cất trong undo log | Giữ ngay trong bảng, sau đó **VACUUM** dọn |
| Isolation mặc định | `REPEATABLE READ` | `READ COMMITTED` |
| Mỗi kết nối | Một thread, nhẹ | Một tiến trình, nặng hơn. Hay đi kèm PgBouncer |
| Kiểu index | B+ tree, full-text, spatial | Thêm GIN, GiST, BRIN, và partial index |
| Mở rộng | Ít | Rất nhiều: PostGIS cho bản đồ, `pgvector` cho AI |

**VACUUM** là từ khóa cần nhớ. Bảng bị `UPDATE` nhiều sẽ phình ra vì các bản cũ còn nằm đó. PostgreSQL tự dọn (autovacuum), nhưng một transaction bị bỏ quên hàng giờ sẽ chặn việc dọn.

---

## 5. Chọn cái nào?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

![Chọn MySQL hay PostgreSQL](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/16-choose.png)

- **Dự án đã có sẵn:** dùng cái đang có. Đổi database giữa chừng gần như không bao giờ đáng.
- **Dự án mới, cả nhóm chưa có thói quen:** PostgreSQL có nhiều tính năng hơn và nghiêm hơn.
- **Hosting rẻ, WordPress, hoặc nhóm rành MySQL:** MySQL, chạy tốt và rất phổ biến.
- **Công ty dùng .NET, hệ thống Microsoft:** SQL Server.

Ứng dụng cỡ sinh viên và công ty nhỏ: cả hai đều **thừa sức**. Thiết kế bảng và index quyết định tốc độ, không phải nhãn hiệu.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. JPA giúp đổi database không cần sửa code?

Phần lớn. Hibernate tự viết đúng dialect. Vướng ở: câu SQL viết tay, `@Column(columnDefinition = ...)`, file Flyway, và những chỗ dựa vào việc không phân biệt hoa thường.

### 6.2. Test bằng H2 rồi chạy thật trên MySQL có ổn không?

Rủi ro, vì H2 là dialect thứ ba. Dùng Testcontainers với đúng hệ quản trị.

### 6.3. MariaDB là gì?

Nhánh tách ra từ MySQL, do chính người viết MySQL lập ra. Cú pháp gần như giống, nhưng hai bên ngày càng xa nhau: JSON, window function, optimizer đều có chỗ khác.

### 6.4. Schema trong PostgreSQL là gì?

Ở MySQL, schema và database là một. PostgreSQL có thêm một tầng: một database chứa nhiều schema, mặc định là `public`. Gọi `sales.orders` để chỉ bảng trong schema `sales`.

### 6.5. SQLite thì sao?

Cả database là **một file**, không cần máy chủ. Hợp với ứng dụng điện thoại, chương trình nhỏ. Không hợp khi nhiều người ghi cùng lúc.

---

## 7. Đoán kết quả

### 7.1. Chạy ở đâu?

```sql
SELECT name, "Hà Nội" AS city FROM customers ORDER BY id LIMIT 3;
```

<details>
<summary><b>Xem đáp án</b></summary>

MySQL chạy, cột `city` toàn chữ `Hà Nội`. PostgreSQL báo `column "Hà Nội" does not exist`. SQL Server lỗi vì `LIMIT`.

</details>

### 7.2. Ai đứng đầu?

Cột `score` có 7, `NULL`, 9. `ORDER BY score DESC` ở MySQL và PostgreSQL ra dòng nào đầu tiên?

<details>
<summary><b>Xem đáp án</b></summary>

MySQL: **9**, vì nó coi `NULL` là nhỏ nhất. PostgreSQL: **`NULL`**, vì nó coi `NULL` là lớn nhất. Bảng xếp hạng chuyển sang PostgreSQL mà quên `NULLS LAST` thì người chưa thi đứng nhất.

</details>

---

## 8. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `column "An" does not exist` | Dùng nháy kép cho chuỗi | Đổi sang nháy đơn |
| Đăng nhập không được dù đúng email | PostgreSQL phân biệt hoa thường | Lưu email chữ thường, hoặc `lower()` |
| `relation "Users" does not exist` | Tên bảng tạo có nháy và chữ hoa | Đổi sang `snake_case` chữ thường |
| `operator does not exist: integer = text` | Không tự đổi kiểu | `CAST`, hoặc truyền đúng kiểu |
| `function ifnull(...) does not exist` | Hàm riêng của MySQL | `COALESCE` |
| Bảng PostgreSQL phình to dù số dòng không tăng | Bản cũ chưa được dọn | Kiểm tra autovacuum, transaction bị treo |

---

## 9. Tóm tắt nhanh

- Phần lớn SQL giống nhau. Dùng nháy đơn, `COALESCE`, `CASE`, `snake_case` thì ít phải sửa nhất.
- PostgreSQL phân biệt hoa thường khi so chuỗi, nghiêm về kiểu, `NULL` đứng cuối khi sắp tăng.
- PostgreSQL có `RETURNING`, `DISTINCT ON`, `FILTER`, `FULL JOIN`, DDL trong transaction.
- SQL Server: `TOP`, `IDENTITY`, `GETDATE()`, `[ten]`.
- Chọn theo dự án và con người. Thiết kế quan trọng hơn nhãn hiệu.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Dịch sang PostgreSQL

```sql
SELECT IFNULL(city, "chưa rõ") AS city, GROUP_CONCAT(name) AS names
FROM customers
GROUP BY city;
```

<details>
<summary><b>Lời giải</b></summary>

```sql
SELECT COALESCE(city, 'chưa rõ') AS city, string_agg(name, ',' ORDER BY id) AS names
FROM customers
GROUP BY city
ORDER BY 1;
```

**Kết quả:**

```text
  city   | names
---------+-------
 Huế     | Chi
 Hà Nội  | An
 chưa rõ | bình
 Đà Lạt  | Dũng
(4 rows)
```

</details>

### 10.2. Vừa: Một câu cho cả hai

Viết câu "đơn mới nhất của mỗi khách" chạy được **y nguyên** trên cả MySQL và PostgreSQL.

<details>
<summary><b>Lời giải</b></summary>

```sql
WITH t AS (
    SELECT customer_id, amount, created_at,
           ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY created_at DESC, id DESC) AS rn
    FROM orders
)
SELECT customer_id, amount, created_at FROM t WHERE rn = 1 ORDER BY customer_id;
```

**Kết quả:**

```text
 customer_id | amount | created_at
-------------+--------+------------
           1 |    900 | 2026-06-20
           3 |    100 | 2026-06-08
(2 rows)
```

Window function và `WITH` là chuẩn SQL nên chạy khắp nơi. `DISTINCT ON` ngắn hơn nhưng chỉ PostgreSQL có.

</details>

### 10.3. Khó: Lên kế hoạch chuyển đổi

Công ty muốn chuyển ứng dụng Spring Boot từ MySQL sang PostgreSQL, 80 bảng, 30 triệu dòng. Liệt kê những việc phải kiểm tra **trước khi** chép dữ liệu.

<details>
<summary><b>Lời giải</b></summary>

1. **Câu SQL viết tay:** tìm `nativeQuery`, `JdbcTemplate`, view, procedure. Đây là phần tốn công nhất.
2. **Kiểu dữ liệu:** `TINYINT(1)` thành `BOOLEAN`, `DATETIME` thành `TIMESTAMP`, `ENUM`, `UNSIGNED` (PostgreSQL không có).
3. **Hoa thường:** mọi chỗ tìm theo email, tên đăng nhập, mã giảm giá. Hai tài khoản `An@x.com` và `an@x.com` trước đây không thể cùng tồn tại, giờ thì có thể.
4. **Sắp xếp:** `NULL`, và thứ tự tiếng Việt theo collation mới.
5. **Số tự tăng:** sau khi chép phải đặt lại sequence bằng số lớn nhất, nếu không dòng mới sẽ trùng khóa.
6. **Isolation mặc định** khác nhau: xem lại những chỗ dựa vào `REPEATABLE READ`.
7. Chạy toàn bộ test với PostgreSQL thật bằng Testcontainers. Rồi mới tính chuyện chép dữ liệu, chạy song song, chọn giờ chuyển.

</details>

---

## 11. Câu hỏi ôn tập

### Cú pháp

<details>
<summary><b>Câu 1:</b> Khóa tự tăng trong PostgreSQL viết thế nào?</summary>

`GENERATED ALWAYS AS IDENTITY`. Kiểu cũ là `SERIAL`.

</details>

<details>
<summary><b>Câu 2:</b> Dấu nháy kép trong PostgreSQL dùng để làm gì?</summary>

Bọc tên bảng, tên cột, không phải chuỗi.

</details>

<details>
<summary><b>Câu 3:</b> SQL Server lấy 10 dòng đầu bằng gì?</summary>

`SELECT TOP 10 ...`.

</details>

<details>
<summary><b>Câu 4:</b> Nối chuỗi trong PostgreSQL bằng gì?</summary>

Toán tử `||`, hoặc `CONCAT`.

</details>

<details>
<summary><b>Câu 5:</b> <code>IFNULL</code> viết sao cho chạy mọi nơi?</summary>

`COALESCE`.

</details>

<details>
<summary><b>Câu 6:</b> <code>GROUP_CONCAT</code> tương đương với hàm nào?</summary>

`string_agg` trong PostgreSQL và SQL Server.

</details>

<details>
<summary><b>Câu 7:</b> Cộng 7 ngày trong PostgreSQL viết thế nào?</summary>

`d + INTERVAL '7 days'`.

</details>

<details>
<summary><b>Câu 8:</b> Xem cấu trúc bảng trong psql bằng lệnh nào?</summary>

`\d ten_bang`.

</details>

### Tính nết

<details>
<summary><b>Câu 9:</b> So sánh chuỗi ở PostgreSQL có phân biệt hoa thường không?</summary>

Có. MySQL mặc định thì không.

</details>

<details>
<summary><b>Câu 10:</b> Tìm không phân biệt hoa thường trong PostgreSQL thế nào?</summary>

`ILIKE`, hoặc `lower()` ở hai vế kèm index trên `lower(cot)`.

</details>

<details>
<summary><b>Câu 11:</b> PostgreSQL làm gì với tên cột viết hoa không có nháy?</summary>

Tự đổi thành chữ thường.

</details>

<details>
<summary><b>Câu 12:</b> <code>'abc' = 0</code> ở MySQL ra gì?</summary>

Đúng, vì `'abc'` bị đổi thành 0. PostgreSQL báo lỗi.

</details>

<details>
<summary><b>Câu 13:</b> <code>ORDER BY x</code> tăng dần thì <code>NULL</code> đứng đâu?</summary>

MySQL đứng đầu, PostgreSQL đứng cuối.

</details>

<details>
<summary><b>Câu 14:</b> Isolation mặc định của hai bên?</summary>

MySQL là `REPEATABLE READ`, PostgreSQL là `READ COMMITTED`.

</details>

### PostgreSQL có gì hay

<details>
<summary><b>Câu 15:</b> <code>RETURNING</code> làm gì?</summary>

Trả về dòng vừa thêm, sửa hoặc xóa trong cùng câu lệnh.

</details>

<details>
<summary><b>Câu 16:</b> Upsert trong PostgreSQL viết thế nào?</summary>

`INSERT ... ON CONFLICT (cot) DO UPDATE SET ... = EXCLUDED....`.

</details>

<details>
<summary><b>Câu 17:</b> <code>EXCLUDED</code> là gì?</summary>

Dòng định thêm vào nhưng bị trùng.

</details>

<details>
<summary><b>Câu 18:</b> <code>DISTINCT ON (customer_id)</code> làm gì?</summary>

Giữ dòng đầu tiên của mỗi khách theo `ORDER BY`.

</details>

<details>
<summary><b>Câu 19:</b> <code>count(*) FILTER (WHERE ...)</code> thay cho cách viết nào?</summary>

`SUM(CASE WHEN ... THEN 1 ELSE 0 END)`.

</details>

<details>
<summary><b>Câu 20:</b> <code>DROP TABLE</code> trong transaction của PostgreSQL có hủy được không?</summary>

Được bằng `ROLLBACK`. Ở MySQL thì không.

</details>

### Bên trong

<details>
<summary><b>Câu 21:</b> PostgreSQL giữ bản cũ của dòng ở đâu?</summary>

Ngay trong bảng, rồi `VACUUM` dọn đi.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao bảng PostgreSQL có thể phình to?</summary>

Bản cũ chưa được dọn, thường do transaction bị treo lâu.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao PostgreSQL hay đi kèm PgBouncer?</summary>

Mỗi kết nối là một tiến trình khá nặng, cần gom kết nối lại.

</details>

<details>
<summary><b>Câu 24:</b> Schema ở MySQL và PostgreSQL khác nhau thế nào?</summary>

MySQL: schema chính là database. PostgreSQL: một database chứa nhiều schema.

</details>

### Lựa chọn

<details>
<summary><b>Câu 25:</b> Dự án đang chạy MySQL tốt có nên đổi sang PostgreSQL không?</summary>

Thường là không, công sức và rủi ro lớn hơn lợi ích.

</details>

<details>
<summary><b>Câu 26:</b> Khi nào PostgreSQL có lợi thế rõ?</summary>

Cần bản đồ, vector, JSON nặng, kiểu index đặc biệt, hoặc luật dữ liệu chặt.

</details>

<details>
<summary><b>Câu 27:</b> MariaDB là gì?</summary>

Nhánh tách ra từ MySQL, cú pháp gần giống nhưng ngày càng khác.

</details>

<details>
<summary><b>Câu 28:</b> SQLite hợp với việc gì?</summary>

Ứng dụng nhỏ, điện thoại, một người ghi. Cả database là một file.

</details>

<details>
<summary><b>Câu 29:</b> JPA có giúp đổi database mà không sửa gì không?</summary>

Phần lớn, trừ SQL viết tay, file migration và chỗ dựa vào hoa thường.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao không nên test bằng H2 khi chạy thật trên MySQL?</summary>

Là hai dialect khác nhau, test xanh chưa chắc chạy thật được.

</details>

---

| [« Bài 15: Truy vấn báo cáo](./15-analytical-queries.md) | [Về đầu trang](#bài-16-từ-mysql-sang-postgresql-và-sql-server-sql-dialects) | [Thiết kế database, bài 1: Mô hình thực thể »](../design/01-entity-relationship-model.md) |
| :--- | :---: | ---: |
