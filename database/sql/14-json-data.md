# Bài 14: Lưu và hỏi dữ liệu JSON (JSON Data)

> **Database · SQL · Bài 14/16**
>
> Áo có màu và cỡ. Laptop có RAM và ổ cứng. Sách có số trang. Tạo cột cho mọi thuộc tính của mọi loại hàng thì bảng có hai trăm cột, dòng nào cũng trống một trăm chín mươi. MySQL cho phép một cột chứa cả một tờ ghi chú có cấu trúc: kiểu `JSON`.

**Sau bài này bạn sẽ nắm được:**

- [x] Lưu, đọc, sửa từng phần của cột JSON
- [x] Lọc theo giá trị nằm bên trong, và làm cho nó nhanh bằng index
- [x] Biến mảng JSON thành dòng, biến dòng thành JSON
- [x] Kiểm tra cấu trúc JSON ngay trong database
- [x] Biết khi nào dùng JSON, khi nào phải tạo cột

**Bản đồ bài học:**

```mermaid
mindmap
  root((JSON trong MySQL))
    Đọc
      Mũi tên
      Đường dẫn
    Sửa
      JSON_SET
      JSON_REMOVE
    Tìm
      Trong object
      Trong mảng
      Index
    Đổi qua lại
      JSON_TABLE
      JSON_OBJECT
      JSON_ARRAYAGG
    Chọn
      Cột hay JSON
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đọc đường dẫn `$.specs.ram` như đường vào nhà: `$` là cổng, mỗi dấu chấm là một cánh cửa.
> 2. Khi dạy, phát hai tờ: một tờ khai in sẵn từng ô, một tờ giấy trắng. Bảng thường là tờ khai, JSON là giấy trắng.
> 3. Làm xong bài, hãy tập nói **không** với JSON. Mục 6 quan trọng hơn mục 2.

> [!NOTE]
> **Kiến thức cần có trước:** [Index](./07-indexes.md), biết JSON trông thế nào ([bài HTTP và JSON](../../spring-boot/basics/02-http-and-json.md)).
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuẩn bị dữ liệu](#1-chuẩn-bị-dữ-liệu)
2. [Đọc bên trong JSON](#2-đọc-bên-trong-json)
3. [Sửa một phần](#3-sửa-một-phần)
4. [Tìm nhanh: đánh index](#4-tìm-nhanh-đánh-index)
5. [Đổi qua lại giữa JSON và dòng](#5-đổi-qua-lại-giữa-json-và-dòng)
6. [Cột hay JSON?](#6-cột-hay-json)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Phòng khám của bác sĩ Hòa có mẫu bệnh án in sẵn: họ tên, ngày sinh, chiều cao, cân nặng. Ô nào ra ô nấy, muốn tìm "bệnh nhân sinh năm 2015" thì lật cột ngày sinh là ra.

Rồi phòng khám mở thêm khoa mắt, khoa răng, khoa da liễu. Mỗi khoa cần ghi những thứ riêng: độ cận, số răng sâu, loại da. Thêm hết vào mẫu thì tờ bệnh án dài bốn trang, người đau răng cũng phải lật qua phần đo mắt.

Bác sĩ Hòa thêm **một ô lớn** cuối trang: "Ghi chú chuyên khoa". Khoa nào viết gì vào đó cũng được, miễn theo dạng *tên: giá trị*. Gọn hẳn.

Một năm sau, bác muốn biết có bao nhiêu người cận trên 3 độ. Cô y tá phải mở **từng** tờ, đọc ô ghi chú. Có tờ ghi "độ cận: 3.5", có tờ ghi "can_thi: 3,5", có tờ ghi "cận ba độ rưỡi".

![Tờ bệnh án có ô in sẵn, và một ô lớn ghi tự do](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/14-story.png)

Đối chiếu sang database:

- Ô in sẵn là **cột**. Ô ghi chú lớn là cột kiểu **JSON**.
- Mở từng tờ để đếm là **quét cả bảng**.
- Dán nhãn màu ngoài bìa cho những tờ cận nặng là **đánh index lên giá trị trong JSON**.
- Quy định cách ghi là **JSON Schema**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Object** | Các cặp tên và giá trị trong `{ }` | Danh sách "tên: giá trị" |
| **Array (mảng)** | Danh sách có thứ tự trong `[ ]` | Danh sách đi chợ |
| **Path (đường dẫn)** | Cách chỉ tới một chỗ bên trong JSON | Đường vào nhà |
| **Generated column** | Cột do MySQL tự tính từ cột khác | Nhãn dán ngoài bìa hồ sơ |
| **Multi-valued index** | Index trên từng phần tử của mảng | Mỗi từ khóa một thẻ trong thư viện |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 6 | Lưu, đọc, sửa JSON và biết lúc nào nên dùng |
| **Lần hai** | 4, 5 | Tìm nhanh bằng index, đổi qua lại giữa JSON và dòng |
| **Khi ôn phỏng vấn** | 7 | Trả lời câu hỏi phỏng vấn về JSON trong database |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuẩn bị dữ liệu

<details>
<summary><b>Bấm để mở script tạo dữ liệu</b> (chép toàn bộ và chạy một lần)</summary>

```sql
CREATE TABLE products (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(40) NOT NULL,
    price INT NOT NULL,
    attributes JSON NOT NULL
);

INSERT INTO products (name, price, attributes) VALUES
    ('Laptop A', 18000, '{"brand": "Acer", "ram": 16, "ports": ["usb-c", "hdmi"], "screen": {"size": 14, "hz": 60}}'),
    ('Laptop B', 32000, '{"brand": "Dell", "ram": 32, "ports": ["usb-c"], "screen": {"size": 16, "hz": 120}}'),
    ('Áo thun', 150, '{"color": "đen", "sizes": ["M", "L"]}'),
    ('Tai nghe', 900, '{"brand": "Sony", "wireless": true, "color": null}');
```

</details>

Khác với cột `TEXT`, cột `JSON` **kiểm tra cú pháp** lúc ghi và lưu ở dạng đã phân tích sẵn, đọc một phần không phải đọc cả chuỗi:

```sql
INSERT INTO products (name, price, attributes) VALUES ('Hỏng', 1, '{"brand": "Acer"');
```

**Lỗi:**

```text
ERROR 3140 (HY000): Invalid JSON text: "Missing a comma or '}' after an object member." at position 16 in value for column 'products.attributes'.
```

---

## 2. Đọc bên trong JSON

```sql
SELECT name,
       attributes -> '$.brand' AS with_quotes,
       attributes ->> '$.brand' AS brand,
       attributes ->> '$.screen.hz' AS hz,
       attributes ->> '$.ports[0]' AS first_port
FROM products;
```

**Kết quả:**

```text
+----------+-------------+-------+------+------------+
| name     | with_quotes | brand | hz   | first_port |
+----------+-------------+-------+------+------------+
| Laptop A | "Acer"      | Acer  | 60   | usb-c      |
| Laptop B | "Dell"      | Dell  | 120  | usb-c      |
| Áo thun  | NULL        | NULL  | NULL | NULL       |
| Tai nghe | "Sony"      | Sony  | NULL | NULL       |
+----------+-------------+-------+------+------------+
4 rows in set
```

| Viết | Nghĩa |
| :--- | :--- |
| `->` | Lấy ra, **vẫn là JSON**: chuỗi còn dấu nháy kép |
| `->>` | Lấy ra thành **chữ thường**. Gần như luôn dùng cái này |
| `$.screen.hz` | Đi vào `screen`, rồi `hz` |
| `$.ports[0]` | Phần tử đầu của mảng |
| `$.ports[*]` | Mọi phần tử |

Lọc như bình thường:

```sql
SELECT name, attributes ->> '$.ram' AS ram
FROM products
WHERE attributes ->> '$.brand' = 'Dell' OR attributes -> '$.ram' >= 16;
```

**Kết quả:**

```text
+----------+-----+
| name     | ram |
+----------+-----+
| Laptop A | 16  |
| Laptop B | 32  |
+----------+-----+
2 rows in set
```

> [!WARNING]
> **`->>` luôn ra chữ, so sánh chữ thì `'9' > '16'`.** So sánh số thì dùng `->` như trên, hoặc đổi kiểu: `CAST(attributes ->> '$.ram' AS UNSIGNED) >= 16`.

**Không có, và có nhưng rỗng, là hai chuyện khác nhau:**

```sql
SELECT name,
       attributes -> '$.color' AS color,
       attributes -> '$.color' IS NULL AS missing,
       attributes ->> '$.color' AS as_text
FROM products
WHERE id >= 3 OR id = 1;
```

**Kết quả:**

```text
+----------+-------+---------+---------+
| name     | color | missing | as_text |
+----------+-------+---------+---------+
| Laptop A | NULL  |       1 | NULL    |
| Áo thun  | "đen" |       0 | đen     |
| Tai nghe | null  |       0 | null    |
+----------+-------+---------+---------+
3 rows in set
```

Laptop không có `color`: `NULL` của SQL. Tai nghe có `"color": null`: đó là **giá trị null của JSON**, `->>` biến nó thành chữ `null` bốn ký tự.

---

## 3. Sửa một phần

```sql
UPDATE products
SET attributes = JSON_SET(attributes, '$.ram', 24, '$.warranty', 12)
WHERE id = 1;

UPDATE products SET attributes = JSON_REMOVE(attributes, '$.screen.hz') WHERE id = 1;

UPDATE products SET attributes = JSON_ARRAY_APPEND(attributes, '$.sizes', 'XL') WHERE id = 3;

SELECT name, attributes FROM products WHERE id IN (1, 3);
```

**Kết quả:**

```text
+----------+--------------------------------------------------------------------------------------------------+
| name     | attributes                                                                                       |
+----------+--------------------------------------------------------------------------------------------------+
| Laptop A | {"ram": 24, "brand": "Acer", "ports": ["usb-c", "hdmi"], "screen": {"size": 14}, "warranty": 12} |
| Áo thun  | {"color": "đen", "sizes": ["M", "L", "XL"]}                                                      |
+----------+--------------------------------------------------------------------------------------------------+
2 rows in set
```

| Hàm | Đã có | Chưa có |
| :--- | :--- | :--- |
| `JSON_SET` | Thay | Thêm |
| `JSON_INSERT` | Giữ nguyên | Thêm |
| `JSON_REPLACE` | Thay | Bỏ qua |
| `JSON_REMOVE` | Xóa | Bỏ qua |

> **Đừng** đọc cả JSON ra Java, sửa, rồi ghi đè lại. Hai người cùng làm thì người sau xóa mất thay đổi của người trước. `JSON_SET` chỉ sửa đúng chỗ cần sửa, trong một câu lệnh.

---

## 4. Tìm nhanh: đánh index

`WHERE attributes ->> '$.brand' = 'Dell'` phải mở JSON của **từng dòng**. Thử với bảng lớn:

```sql
CREATE TABLE big_products (
    id INT PRIMARY KEY AUTO_INCREMENT,
    attributes JSON NOT NULL
);

SET SESSION cte_max_recursion_depth = 200000;

INSERT INTO big_products (attributes)
WITH RECURSIVE n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n WHERE i < 200000)
SELECT JSON_OBJECT('brand', CONCAT('brand', i % 2000), 'tags', JSON_ARRAY(CONCAT('t', i % 500), CONCAT('t', i % 700)))
FROM n;
```

```sql
SELECT COUNT(*) FROM big_products WHERE attributes ->> '$.brand' = 'brand77';
```

**Kết quả:**

```text
+----------+
| COUNT(*) |
+----------+
|      100 |
+----------+
1 row in set (67 ms)
```

### 4.1. Cột tự sinh rồi đánh index

```sql
ALTER TABLE big_products
    ADD COLUMN brand VARCHAR(30) GENERATED ALWAYS AS (attributes ->> '$.brand') VIRTUAL,
    ADD INDEX idx_big_products_brand (brand);
```

```sql
SELECT COUNT(*) FROM big_products WHERE attributes ->> '$.brand' = 'brand77';
```

**Kết quả:**

```text
+----------+
| COUNT(*) |
+----------+
|      100 |
+----------+
1 row in set (0.6 ms)
```

Câu lệnh **không đổi một chữ**. MySQL nhận ra biểu thức trùng với cột tự sinh nên dùng index. `VIRTUAL` nghĩa là không tốn chỗ trong bảng, chỉ index mới lưu giá trị.

![Giá trị nằm sâu trong JSON được kéo ra thành một cột tự sinh có index](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/14-index.png)

### 4.2. Tìm trong mảng

"Sản phẩm nào có thẻ `t77`?" Mảng có nhiều giá trị nên cần loại index riêng:

```sql
CREATE INDEX idx_big_products_tags ON big_products ((CAST(attributes -> '$.tags' AS CHAR(20) ARRAY)));

SELECT COUNT(*) FROM big_products WHERE 't77' MEMBER OF (attributes -> '$.tags');

EXPLAIN FORMAT=TREE SELECT COUNT(*) FROM big_products WHERE 't77' MEMBER OF (attributes -> '$.tags');
```

**Kết quả:**

```text
+----------+
| COUNT(*) |
+----------+
|      628 |
+----------+
1 row in set

-> Aggregate: count(0)  (cost=283 rows=1)
    -> Filter: json'"t77"' member of (cast(json_extract(attributes,_utf8mb4'$.tags') as char(20) array))  (cost=220
          rows=628)
        -> Index lookup on big_products using idx_big_products_tags (cast(json_extract(attributes,_utf8mb4'$.tags')
              as char(20) array)=json'"t77"')  (cost=220 rows=628)
```

`MEMBER OF` tìm một giá trị, `JSON_CONTAINS` đòi có **đủ** một nhóm, `JSON_OVERLAPS` chỉ cần **một** trong nhóm. Cả ba dùng được index này.

---

## 5. Đổi qua lại giữa JSON và dòng

### 5.1. JSON thành dòng: JSON_TABLE

Ứng dụng gửi lên cả giỏ hàng trong một chuỗi JSON. Biến nó thành bảng để `JOIN`, `INSERT`:

```sql
SET @cart = '[{"product_id": 1, "quantity": 1}, {"product_id": 3, "quantity": 4}]';

SELECT p.name, c.quantity, p.price * c.quantity AS total
FROM JSON_TABLE(@cart, '$[*]' COLUMNS (
         product_id INT PATH '$.product_id',
         quantity   INT PATH '$.quantity'
     )) AS c
JOIN products AS p ON p.id = c.product_id;
```

**Kết quả:**

```text
+----------+----------+-------+
| name     | quantity | total |
+----------+----------+-------+
| Laptop A |        1 | 18000 |
| Áo thun  |        4 |   600 |
+----------+----------+-------+
2 rows in set
```

### 5.2. Dòng thành JSON

```sql
SELECT JSON_OBJECT('id', id, 'name', name) AS item FROM products LIMIT 2;

SELECT JSON_ARRAYAGG(name) AS names FROM products WHERE price > 500;
```

**Kết quả:**

```text
+-------------------------------+
| item                          |
+-------------------------------+
| {"id": 1, "name": "Laptop A"} |
| {"id": 2, "name": "Laptop B"} |
+-------------------------------+
2 rows in set

+--------------------------------------+
| names                                |
+--------------------------------------+
| ["Laptop A", "Laptop B", "Tai nghe"] |
+--------------------------------------+
1 row in set
```

Hữu ích khi muốn lấy một đơn hàng kèm mọi món trong **một** dòng, khỏi phải ghép lại ở ứng dụng.

---

## 6. Cột hay JSON?

![Chọn cột hay JSON](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/14-choose.png)

| Dùng **cột** khi | Dùng **JSON** khi |
| :--- | :--- |
| Dòng nào cũng có | Mỗi loại một khác |
| Hay lọc, sắp xếp, gom nhóm | Hầu như chỉ hiện ra |
| Cần `NOT NULL`, `UNIQUE`, khóa ngoại | Không có luật chặt |
| Nhiều người cùng sửa | Ghi một lần, đọc nhiều lần |

Ví dụ hợp: thuộc tính sản phẩm, cấu hình cá nhân, bản sao câu trả lời của API bên ngoài, chi tiết của một dòng lịch sử.

Ví dụ **không** hợp:

- Danh sách mã sản phẩm trong đơn hàng `[1, 5, 9]`: mất khóa ngoại, xóa sản phẩm không ai hay, thống kê thì khổ. Đó là quan hệ nhiều nhiều, cần bảng riêng.
- Tiền, trạng thái, ngày tháng của nghiệp vụ chính.

**Đã dùng JSON thì vẫn giữ luật được**, bằng JSON Schema:

```sql
ALTER TABLE products ADD CONSTRAINT chk_products_attributes CHECK (
    JSON_SCHEMA_VALID('{
        "type": "object",
        "properties": { "ram": { "type": "integer", "minimum": 1 } }
    }', attributes)
);

INSERT INTO products (name, price, attributes) VALUES ('Laptop C', 9000, '{"ram": "mười sáu"}');
```

**Lỗi:**

```text
ERROR 3819 (HY000): Check constraint 'chk_products_attributes' is violated.
```

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Khác gì so với lưu JSON vào cột TEXT?

`TEXT` chỉ là chữ: ghi sai cú pháp cũng nhận, đọc phần nào cũng phải phân tích lại từ đầu, không sửa từng phần được. Kiểu `JSON` làm được cả ba. Nó cũng **không giữ** thứ tự khóa và khoảng trắng bạn đã ghi.

### 7.2. Có JSON rồi thì cần gì MongoDB nữa?

Phần lớn ứng dụng: không cần. MySQL và PostgreSQL xử lý tốt phần "linh hoạt" bên cạnh phần có cấu trúc. MongoDB hợp khi **hầu hết** dữ liệu là tài liệu lồng nhau và cần chia ra nhiều máy. Xem [SQL hay NoSQL](../nosql/01-sql-vs-nosql.md).

### 7.3. PostgreSQL có khác không?

Có kiểu `jsonb`, toán tử `->`, `->>` giống nhau, và index `GIN` đánh được cho **mọi** khóa cùng lúc. Phần JSON của PostgreSQL mạnh hơn MySQL.

### 7.4. Kích thước tối đa?

Bằng `max_allowed_packet`, mặc định 64 MB. Nhưng dòng càng to thì mỗi lần đọc càng chậm. Trên vài chục KB là nên nghĩ lại.

### 7.5. Dùng với Spring Data JPA?

`@JdbcTypeCode(SqlTypes.JSON)`, có ví dụ ở [bài ánh xạ entity](../../spring-boot/data/13-entity-mapping.md#4-cột-json).

---

## 8. Đoán kết quả

### 8.1. Có ra không?

```sql
SELECT name FROM products WHERE attributes -> '$.brand' = 'Sony';
```

<details>
<summary><b>Xem đáp án</b></summary>

**Có**, MySQL tự đổi chữ `'Sony'` thành JSON khi so với một giá trị JSON. Nhưng `attributes -> '$.brand' LIKE 'S%'` thì không: `LIKE` làm việc trên chữ, và chữ ở đây là `"Sony"` có dấu nháy ở đầu. Dùng `->>` cho khỏi phải nhớ.

</details>

### 8.2. Bao nhiêu dòng?

`SELECT COUNT(*) FROM products WHERE attributes ->> '$.color' <> 'đen';` với bốn sản phẩm ban đầu.

<details>
<summary><b>Xem đáp án</b></summary>

**1**: tai nghe, vì `->>` cho ra chữ `null`, khác `đen`. Hai laptop không có `color` nên là `NULL` của SQL, so sánh ra `NULL`, bị loại.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `Invalid JSON text` | Sai cú pháp, hay gặp: dấu nháy đơn, dấu phẩy thừa | Kiểm tra bằng `JSON_VALID(...)` |
| Kết quả có dấu nháy kép | Dùng `->` | Dùng `->>` |
| So sánh số ra kết quả lạ | `->>` cho ra chữ | `CAST`, hoặc dùng `->` |
| Lọc theo thuộc tính rất chậm | Quét cả bảng | Cột tự sinh và index |
| Gõ sai tên khóa mà không báo lỗi | `$.colour` không tồn tại thì ra `NULL` | JSON Schema, hoặc tạo cột |
| Thay đổi của người khác bị mất | Đọc ra, sửa, ghi đè cả JSON | `JSON_SET` từng phần |

---

## 10. Tóm tắt nhanh

- Kiểu `JSON` kiểm tra cú pháp, đọc và sửa từng phần được.
- `->>` lấy ra chữ, `->` lấy ra JSON. Đường dẫn bắt đầu bằng `$`.
- `JSON_SET` sửa một chỗ mà không đụng phần còn lại.
- Tìm nhanh: cột tự sinh có index, hoặc multi-valued index cho mảng.
- `JSON_TABLE` biến mảng thành dòng, `JSON_ARRAYAGG` làm ngược lại.
- Cần lọc, cần luật, dòng nào cũng có: tạo **cột**. JSON dành cho phần mỗi loại một khác.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Đọc màn hình

Liệt kê tên và cỡ màn hình của các sản phẩm **có** thông tin màn hình, cỡ lớn trước.

<details>
<summary><b>Lời giải</b></summary>

```sql
SELECT name, attributes -> '$.screen.size' AS size
FROM products
WHERE attributes -> '$.screen.size' IS NOT NULL
ORDER BY attributes -> '$.screen.size' DESC;
```

**Kết quả:**

```text
+----------+------+
| name     | size |
+----------+------+
| Laptop B | 16   |
| Laptop A | 14   |
+----------+------+
2 rows in set
```

</details>

### 11.2. Vừa: Đếm theo cổng kết nối

Mỗi loại cổng (`usb-c`, `hdmi`...) có trên bao nhiêu sản phẩm?

<details>
<summary><b>Gợi ý</b></summary>

Biến mảng thành dòng rồi `GROUP BY`. `JSON_TABLE` tham chiếu được cột của bảng đứng trước nó.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
SELECT t.port, COUNT(*) AS products
FROM products AS p
JOIN JSON_TABLE(p.attributes, '$.ports[*]' COLUMNS (port VARCHAR(20) PATH '$')) AS t
GROUP BY t.port
ORDER BY products DESC, t.port;
```

**Kết quả:**

```text
+-------+----------+
| port  | products |
+-------+----------+
| usb-c |        2 |
| hdmi  |        1 |
+-------+----------+
2 rows in set
```

</details>

### 11.3. Khó: Sửa một thiết kế

Bảng `users` có cột `data JSON` chứa: `email`, `full_name`, `birthday`, `addresses` (mảng), `theme`, `notification_settings`. Đăng nhập tìm theo `data ->> '$.email'`. Bạn tách lại thế nào?

<details>
<summary><b>Lời giải</b></summary>

| Phần | Chuyển thành | Vì sao |
| :--- | :--- | :--- |
| `email` | Cột `VARCHAR`, `NOT NULL UNIQUE` | Dùng để tìm, không được trùng |
| `full_name`, `birthday` | Cột | Ai cũng có, cần sắp xếp, cần đúng kiểu ngày |
| `addresses` | Bảng `addresses(id, user_id, ...)` | Quan hệ một nhiều, đơn hàng cần trỏ tới |
| `theme`, `notification_settings` | Giữ trong cột `preferences JSON` | Chỉ đọc ra để hiện, hay thêm mục mới |

Chuyển dữ liệu: thêm cột, `UPDATE users SET email = data ->> '$.email'`, kiểm tra trùng và thiếu, thêm `UNIQUE`, đổi code sang cột mới, cuối cùng mới xóa phần cũ bằng `JSON_REMOVE`.

</details>

---

## 12. Câu hỏi ôn tập

### Căn bản

<details>
<summary><b>Câu 1:</b> Kiểu <code>JSON</code> khác <code>TEXT</code> ở điểm nào?</summary>

Kiểm tra cú pháp lúc ghi, đọc và sửa được từng phần, lưu ở dạng đã phân tích.

</details>

<details>
<summary><b>Câu 2:</b> <code>-&gt;</code> và <code>-&gt;&gt;</code> khác nhau thế nào?</summary>

`->` trả về JSON, chuỗi còn dấu nháy kép. `->>` trả về chữ thường.

</details>

<details>
<summary><b>Câu 3:</b> <code>$</code> trong đường dẫn là gì?</summary>

Gốc của tài liệu JSON.

</details>

<details>
<summary><b>Câu 4:</b> Lấy phần tử đầu của mảng <code>ports</code> thế nào?</summary>

`$.ports[0]`.

</details>

<details>
<summary><b>Câu 5:</b> Khóa không tồn tại thì trả về gì?</summary>

`NULL` của SQL, không báo lỗi.

</details>

<details>
<summary><b>Câu 6:</b> <code>"color": null</code> qua <code>-&gt;&gt;</code> ra gì?</summary>

Chữ `null`, không phải `NULL` của SQL.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao so sánh số bằng <code>-&gt;&gt;</code> dễ sai?</summary>

Nó là chữ, so theo từng ký tự nên `'9' > '16'`.

</details>

### Sửa

<details>
<summary><b>Câu 8:</b> <code>JSON_SET</code> làm gì nếu khóa chưa có?</summary>

Thêm mới.

</details>

<details>
<summary><b>Câu 9:</b> <code>JSON_REPLACE</code> làm gì nếu khóa chưa có?</summary>

Bỏ qua.

</details>

<details>
<summary><b>Câu 10:</b> Xóa một khóa bằng hàm nào?</summary>

`JSON_REMOVE`.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao không nên đọc cả JSON ra, sửa, rồi ghi đè?</summary>

Hai người cùng sửa thì mất thay đổi của người trước.

</details>

<details>
<summary><b>Câu 12:</b> Thêm phần tử vào mảng bằng gì?</summary>

`JSON_ARRAY_APPEND`.

</details>

### Tìm

<details>
<summary><b>Câu 13:</b> Vì sao lọc theo giá trị trong JSON thường chậm?</summary>

Không có index nên phải mở JSON của từng dòng.

</details>

<details>
<summary><b>Câu 14:</b> Làm nhanh bằng cách nào?</summary>

Tạo cột tự sinh lấy giá trị đó ra rồi đánh index.

</details>

<details>
<summary><b>Câu 15:</b> Cột <code>VIRTUAL</code> có tốn chỗ trong bảng không?</summary>

Không, chỉ index mới lưu giá trị.

</details>

<details>
<summary><b>Câu 16:</b> Phải sửa câu truy vấn để dùng cột tự sinh không?</summary>

Không bắt buộc, MySQL nhận ra biểu thức giống hệt.

</details>

<details>
<summary><b>Câu 17:</b> Đánh index cho mảng gọi là gì?</summary>

Multi-valued index.

</details>

<details>
<summary><b>Câu 18:</b> <code>MEMBER OF</code> dùng để làm gì?</summary>

Kiểm tra một giá trị có nằm trong mảng JSON không.

</details>

<details>
<summary><b>Câu 19:</b> <code>JSON_CONTAINS</code> khác <code>JSON_OVERLAPS</code> thế nào?</summary>

`JSON_CONTAINS` đòi có đủ, `JSON_OVERLAPS` chỉ cần có chung ít nhất một.

</details>

### Đổi qua lại

<details>
<summary><b>Câu 20:</b> <code>JSON_TABLE</code> làm gì?</summary>

Biến mảng JSON thành các dòng để `JOIN` và `INSERT`.

</details>

<details>
<summary><b>Câu 21:</b> Gom nhiều dòng thành một mảng JSON bằng hàm nào?</summary>

`JSON_ARRAYAGG`.

</details>

<details>
<summary><b>Câu 22:</b> Tạo một object từ các cột bằng hàm nào?</summary>

`JSON_OBJECT`.

</details>

<details>
<summary><b>Câu 23:</b> Một giỏ hàng gửi lên dạng JSON, ghi vào bảng thế nào cho gọn?</summary>

`INSERT ... SELECT` từ `JSON_TABLE`.

</details>

### Lựa chọn

<details>
<summary><b>Câu 24:</b> Khi nào nên tạo cột thay vì dùng JSON?</summary>

Khi dòng nào cũng có, cần lọc, sắp xếp, hoặc cần ràng buộc.

</details>

<details>
<summary><b>Câu 25:</b> Khi nào JSON hợp lý?</summary>

Thuộc tính mỗi loại một khác, chủ yếu để hiện ra.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao không nên lưu danh sách mã sản phẩm của đơn hàng trong JSON?</summary>

Mất khóa ngoại, khó thống kê. Đó là quan hệ nhiều nhiều.

</details>

<details>
<summary><b>Câu 27:</b> Kiểm tra cấu trúc JSON trong database bằng gì?</summary>

`CHECK` với `JSON_SCHEMA_VALID`.

</details>

<details>
<summary><b>Câu 28:</b> Có kiểu JSON rồi thì còn cần MongoDB không?</summary>

Phần lớn ứng dụng không cần. MongoDB hợp khi hầu hết dữ liệu là tài liệu và cần chia nhiều máy.

</details>

<details>
<summary><b>Câu 29:</b> PostgreSQL có gì tương đương?</summary>

Kiểu `jsonb` và index `GIN`.

</details>

<details>
<summary><b>Câu 30:</b> Ánh xạ cột JSON trong JPA bằng gì?</summary>

`@JdbcTypeCode(SqlTypes.JSON)`.

</details>

---

| [« Bài 13: Stored procedure và trigger](./13-stored-procedures-and-triggers.md) | [Về đầu trang](#bài-14-lưu-và-hỏi-dữ-liệu-json-json-data) | [Bài 15: Truy vấn báo cáo »](./15-analytical-queries.md) |
| :--- | :---: | ---: |
