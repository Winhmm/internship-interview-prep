# Bài 2: Thao tác và lọc dữ liệu (Data Manipulation)

> **Database · SQL · Bài 2/16**
>
> Bài này nối tiếp [SQL cơ bản](./01-fundamentals.md): bổ sung các ràng buộc `UNIQUE`, `DEFAULT`, `CHECK`, chỉ mục `INDEX`, các lệnh sửa và xóa dữ liệu `INSERT INTO ... SELECT`, `UPDATE`, `DELETE`, cách xử lý giá trị `NULL`, năm hàm gộp `MIN`, `MAX`, `COUNT`, `AVG`, `SUM`, và các toán tử lọc `LIKE`, `REGEXP`, `IN`, `BETWEEN`. Bài tiếp theo: [Rẽ nhánh, hàm có sẵn và phép toán tập hợp](./03-functions-and-set-operations.md).

**Sau bài này bạn sẽ nắm được:**

- [x] Thêm, đặt tên, xóa ràng buộc `PRIMARY KEY`, `UNIQUE`, `FOREIGN KEY`, `DEFAULT`, `CHECK` bằng `ALTER TABLE`, và tạo chỉ mục bằng `CREATE INDEX`
- [x] Sao chép dữ liệu bằng `INSERT INTO ... SELECT`, sửa bằng `UPDATE`, xóa bằng `DELETE` một cách an toàn
- [x] Đọc hiểu các lỗi vi phạm ràng buộc khi thay đổi dữ liệu, và ba chiến lược `RESTRICT`, `CASCADE`, `SET NULL` khi xóa dòng cha
- [x] Hiểu `NULL` và logic ba giá trị, tránh các bẫy `= NULL`, `NOT IN` có `NULL`
- [x] Dùng hàm gộp `MIN`, `MAX`, `COUNT`, `AVG`, `SUM` và hiểu cách chúng xử lý `NULL`
- [x] Tìm kiếm chuỗi bằng `LIKE` và `REGEXP`, lọc theo danh sách bằng `IN`, theo khoảng bằng `BETWEEN`

**Bản đồ bài học:**

```mermaid
mindmap
  root((SQL thao tác dữ liệu))
    Ràng buộc
      PRIMARY KEY, UNIQUE
      FOREIGN KEY
      DEFAULT, CHECK
      CREATE INDEX
    Thay đổi dữ liệu
      INSERT INTO SELECT
      UPDATE
      DELETE
      CASCADE, SET NULL
    NULL
      IS NULL
      Logic ba giá trị
      IFNULL, COALESCE
    Hàm gộp
      MIN, MAX
      COUNT
      AVG, SUM
    Toán tử lọc
      LIKE
      REGEXP
      IN
      BETWEEN
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Chạy hai script dữ liệu ở [mục 1](#1-chuẩn-bị-dữ-liệu) trước.
> 2. Mục 2 và 3 **thay đổi dữ liệu** (thêm, sửa, xóa). Học xong mục 3, **chạy lại hai script** để các mục 4 đến 9 cho đúng kết quả như tài liệu.
> 3. Đoán kết quả trước khi chạy, đặc biệt ở các phần về `NULL`, `NOT IN`, `BETWEEN` với ngày giờ, đây là các bẫy hay gặp khi phỏng vấn.

> [!NOTE]
> Mọi câu lệnh và kết quả trong bài đã được chạy thật trên **MySQL 8.0.46**. Nếu câu truy vấn không có `ORDER BY`, thứ tự dòng trên máy bạn có thể khác nhưng tập các dòng thì giống.

> [!NOTE]
> **Kiến thức cần có trước:** [bài 1](./01-fundamentals.md).
>
> **Cách làm theo:** chạy script dữ liệu ở [mục 1](#1-chuẩn-bị-dữ-liệu) **một lần** trước khi gõ các ví dụ. Khối lệnh nào có những tên chung chung như `table_name`, `column1`, `condition` thì đó là **khuôn mẫu cú pháp** để đọc, không phải để chạy.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuẩn bị dữ liệu](#1-chuẩn-bị-dữ-liệu)
2. [Bổ sung về ràng buộc trên bảng](#2-bổ-sung-về-ràng-buộc-trên-bảng)
3. [Thao tác dữ liệu: INSERT SELECT, UPDATE, DELETE](#3-thao-tác-dữ-liệu-insert-select-update-delete)
4. [Giá trị NULL](#4-giá-trị-null)
5. [Hàm gộp (Aggregation)](#5-hàm-gộp-aggregation)
6. [Toán tử LIKE](#6-toán-tử-like)
7. [Biểu thức chính quy REGEXP](#7-biểu-thức-chính-quy-regexp)
8. [Toán tử IN](#8-toán-tử-in)
9. [Toán tử BETWEEN](#9-toán-tử-between)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tổng hợp các câu lệnh](#11-tổng-hợp-các-câu-lệnh)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn phụ quán quần áo của chị họ, và mọi việc trong ngày đều đụng tới dữ liệu. Sáng có khách mới, phải **thêm**. Trưa tăng giá áo khoác, phải **sửa**. Chiều khách hủy đơn, phải **xóa**. Tối chị hỏi *"có khách nào tên Lan ở Hà Nội không, tháng này bán được bao nhiêu?"*, phải **tìm** và **tính**.

Một hôm bạn định sửa giá một chiếc áo, quên ghi điều kiện, và **cả cửa hàng** thành cùng một giá. Đây không phải chuyện đùa: quên `WHERE` khi `UPDATE` là tai nạn mà lập trình viên nào cũng nghe kể ít nhất một lần.

Bài này dạy bạn cả bốn việc trên, và cách để tai nạn đó không xảy ra với mình.

![Shop quần áo với bốn việc hằng ngày: thêm khách, sửa giá, xóa đơn hủy, tìm khách tên Lan](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/02-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| `INSERT` | Thêm dòng mới | Bỏ thêm hồ sơ vào tủ |
| `UPDATE` | Sửa dòng đang có | Gạch đi, ghi lại |
| `DELETE` | Xóa dòng | Rút hồ sơ ra, hủy |
| `WHERE` | Điều kiện chọn dòng | "Chỉ những ai ở Hà Nội" |
| **Hàm gộp (aggregate)** | Nhiều dòng vào, một con số ra: đếm, tính tổng, trung bình | Cộng hóa đơn cuối ngày |
| **Ký tự đại diện (wildcard)** | Ký hiệu thay cho chữ bất kỳ, như `%` | "Tên bắt đầu bằng chữ L..." |
| **Biểu thức chính quy (REGEXP)** | Mẫu mô tả hình dạng của chuỗi | "Bốn chữ số, gạch ngang, hai chữ số" |
| **Bảng cha, bảng con** | Bảng được trỏ tới và bảng chứa khóa ngoại | Khách hàng và đơn hàng của khách |
| **Chế độ an toàn (safe update)** | MySQL chặn `UPDATE`, `DELETE` thiếu điều kiện | Nút xóa phải bấm hai lần |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 3.1, 3.2, 3.5, 4, 5, 6, 8, 9.1 | Thêm, sửa, xóa, đếm, tìm theo tên |
| **Lần hai** | 2, 3.3, 3.4, 3.6, 3.7, 9.2, 9.3 | Đặt ràng buộc, xử lý khóa ngoại |
| **Khi ôn phỏng vấn** | 4.4, 7, 8.4, 9.4, 9.5 | Bẫy `NULL`, `NOT IN`, ngày giờ |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuẩn bị dữ liệu

Bài dùng lại CSDL `school` của [bài 1](./01-fundamentals.md#2-dữ-liệu-mẫu-dùng-trong-bài) (khoa, 13 giảng viên, 8 môn học, 12 phân công, 5 sinh viên). Chạy script đó trước, sau đó chạy thêm script dưới đây để có các bảng khách hàng, nhà cung cấp, sản phẩm, đơn hàng dùng cho các ví dụ `LIKE`, `REGEXP`, `IN`, `BETWEEN`:

```mermaid
erDiagram
    customers ||--o{ orders : "đặt"
    customers {
        INT id PK
        VARCHAR customer_name
        VARCHAR contact_name
        VARCHAR email
        VARCHAR city
        VARCHAR country
    }
    suppliers {
        INT id PK
        VARCHAR supplier_name
        VARCHAR contact_name
        VARCHAR city
        VARCHAR country
    }
    products {
        INT id PK
        VARCHAR product_name
        DECIMAL price
        INT category_id
    }
    orders {
        INT id PK
        INT customer_id FK
        DATETIME order_date
    }
```

```sql
USE school;

CREATE TABLE customers (
    id INT AUTO_INCREMENT,
    customer_name VARCHAR(100) NOT NULL,
    contact_name VARCHAR(50),
    email VARCHAR(100),
    city VARCHAR(50),
    country VARCHAR(50),
    PRIMARY KEY (id)
);

CREATE TABLE suppliers (
    id INT AUTO_INCREMENT,
    supplier_name VARCHAR(100) NOT NULL,
    contact_name VARCHAR(50),
    city VARCHAR(50),
    country VARCHAR(50),
    PRIMARY KEY (id)
);

CREATE TABLE products (
    id INT AUTO_INCREMENT,
    product_name VARCHAR(100) NOT NULL,
    price DECIMAL(10,2),
    category_id INT,
    PRIMARY KEY (id)
);

CREATE TABLE orders (
    id INT AUTO_INCREMENT,
    customer_id INT,
    order_date DATETIME,
    PRIMARY KEY (id),
    FOREIGN KEY (customer_id) REFERENCES customers(id)
);

INSERT INTO customers (customer_name, contact_name, email, city, country) VALUES
('Alfreds Futterkiste', 'Maria Anders', 'alfreds@futterkiste.de', 'Berlin', 'Germany'),
('Ana Trujillo Emparedados', 'Ana Trujillo', 'ana.trujillo@emparedados.mx', 'México D.F.', 'Mexico'),
('Antonio Moreno Taquería', 'Antonio Moreno', NULL, 'México D.F.', 'Mexico'),
('Around the Horn', 'Thomas Hardy', 'thomas.hardy@aroundthehorn.co.uk', 'London', 'UK'),
('Berglunds snabbköp', 'Christina Berglund', 'christina@berglunds', 'Luleå', 'Sweden'),
('Blauer See Delikatessen', 'Hanna Moos', 'hanna.moos@blauersee.de', 'Mannheim', 'Germany'),
('Bon app', 'Laurence Lebihans', 'laurence@bonapp.fr', 'Marseille', 'France'),
('Doran Books', 'Kevin Doran', 'kevin@doranbooks.ie', 'Dublin', 'Ireland'),
('Gameland', 'Paul Henriot', 'paul@gameland.fr', 'Lyon', 'France'),
('Hanson Trading', 'Peter Hanson', 'peter@hanson-trading.com', 'Seattle', 'USA'),
('Island Trader', 'Helen Bennett', 'helen@islandtrader.co.uk', 'Cowes', 'UK'),
('John Smith Ltd', 'John Smith', 'john.smith@smithltd.com', 'London', 'UK'),
('K2 Outdoor', 'Lê Minh', 'k2@outdoor.vn', 'Hà Nội', 'Vietnam'),
('Mart 24', 'Trần Mai', 'mart24@gmail.com', 'TP.HCM', 'Vietnam'),
('Mary Johnson Shop', 'Mary Johnson', 'mary.johnson@gmail.com', 'Portland', 'USA'),
('Angel', 'Nancy Davolio', NULL, 'New York', 'USA'),
('Phở Hà Nội', 'Nguyễn Hà', 'pho.hanoi@gmail', 'Hà Nội', 'Vietnam');

INSERT INTO suppliers (supplier_name, contact_name, city, country) VALUES
('Exotic Liquids', 'Charlotte Cooper', 'London', 'UK'),
('New Orleans Cajun Delights', 'Shelley Burke', 'New Orleans', 'USA'),
('Tokyo Traders', 'Yoshi Nagase', 'Tokyo', 'Japan'),
('Heli Süßwaren', 'Petra Winkler', 'Berlin', 'Germany'),
('Vinamilk', 'Nguyễn Lan', 'TP.HCM', 'Vietnam');

INSERT INTO products (product_name, price, category_id) VALUES
('Chai', 18.00, 1),
('Chang', 19.00, 1),
('Aniseed Syrup', 10.00, 2),
('Cajun Seasoning', 22.00, 2),
('Pavlova', 17.45, 3),
('Queso Cabrales', 21.00, 4),
('Gorgonzola', 12.50, 4),
('Sữa tươi Vinamilk', 20.00, 4),
('Tofu', 23.25, 7),
('Ikura', 31.00, 8),
('Konbu', 6.00, 8),
('Cranberry Sauce', NULL, 2);

INSERT INTO orders (customer_id, order_date) VALUES
(1, '1996-07-04 08:00:00'),
(4, '1996-07-16 10:30:00'),
(9, '1996-07-31 15:30:00'),
(2, '1996-08-01 09:00:00'),
(12, '1996-06-30 17:00:00'),
(14, '2024-12-15 20:15:00');
```

> [!NOTE]
> Tên bảng và cột được viết thường, nối bằng dấu gạch dưới (`customers`, `customer_name`, `order_date`) cho thống nhất với bài 1. Trên mạng bạn sẽ gặp cùng bộ dữ liệu này với tên viết kiểu `Customers`, `CustomerName`, `OrderDate`, ý nghĩa giống hệt.

---

## 2. Bổ sung về ràng buộc trên bảng

### 2.1. Tổng quan

Ràng buộc có thể khai báo **khi tạo bảng** bằng `CREATE TABLE`, hoặc **thêm sau khi bảng đã tồn tại** bằng `ALTER TABLE`. Khi một thao tác dữ liệu vi phạm ràng buộc, **thao tác đó bị hủy bỏ** và MySQL báo lỗi.

| Ràng buộc | Ý nghĩa | Lỗi khi vi phạm |
| :--- | :--- | :--- |
| `PRIMARY KEY` | Định danh duy nhất mỗi dòng: không trùng, không `NULL` | `1062 Duplicate entry ... for key 'PRIMARY'` |
| `UNIQUE` | Không trùng giá trị, nhưng **cho phép `NULL`**, một bảng có nhiều `UNIQUE` | `1062 Duplicate entry ... for key '<tên>'` |
| `FOREIGN KEY` | Giá trị phải tồn tại ở bảng được tham chiếu | `1452` khi thêm, sửa dòng con, `1451` khi xóa, sửa dòng cha |
| `NOT NULL` | Bắt buộc có giá trị | `1364` khi không nhập, `1048` khi gán `NULL` |
| `DEFAULT` | **Giá trị mặc định** khi không nhập cột đó | |
| `CHECK` | Giá trị phải **thỏa một điều kiện** | `3819 Check constraint ... is violated` |
| `CREATE INDEX` | Không phải ràng buộc dữ liệu, mà là **chỉ mục** giúp tìm kiếm nhanh | |

![Dòng mới đi qua các cổng NOT NULL, UNIQUE, CHECK, FOREIGN KEY rồi mới được ghi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/02-constraints.png)

Các ví dụ trong mục này dùng bảng `persons` và `person_orders` (người và đơn hàng của họ):

```sql
CREATE TABLE persons (
    id INT NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    first_name VARCHAR(50),
    age INT,
    city VARCHAR(50),
    email VARCHAR(100)
);
```

Bảng được tạo **chưa có ràng buộc nào** ngoài `NOT NULL`, các mục sau thêm dần ràng buộc bằng `ALTER TABLE`.

### 2.2. PRIMARY KEY

```sql
ALTER TABLE persons ADD PRIMARY KEY (id);     -- thêm khóa chính
ALTER TABLE persons DROP PRIMARY KEY;         -- xóa khóa chính
```

Thử nghiệm từng bước:

```sql
ALTER TABLE persons ADD PRIMARY KEY (id);
INSERT INTO persons VALUES (1, 'Hansen', 'Ola', 30, 'Sandnes', 'ola@mail.com');
INSERT INTO persons VALUES (1, 'Svendson', 'Tove', 23, 'Sandnes', 'tove@mail.com');
```

```text
Query OK, 1 row affected
ERROR 1062 (23000): Duplicate entry '1' for key 'persons.PRIMARY'
```

Xóa khóa chính thì thêm trùng `id` được:

```sql
ALTER TABLE persons DROP PRIMARY KEY;
INSERT INTO persons VALUES (1, 'Svendson', 'Tove', 23, 'Sandnes', 'tove@mail.com');
SELECT * FROM persons;
```

**Kết quả:**

```text
+----+-----------+------------+-----+---------+---------------+
| id | last_name | first_name | age | city    | email         |
+----+-----------+------------+-----+---------+---------------+
|  1 | Hansen    | Ola        |  30 | Sandnes | ola@mail.com  |
|  1 | Svendson  | Tove       |  23 | Sandnes | tove@mail.com |
+----+-----------+------------+-----+---------+---------------+
2 rows in set
```

Lúc này muốn thêm lại khóa chính sẽ **thất bại** vì dữ liệu đang có đã vi phạm:

```sql
ALTER TABLE persons ADD PRIMARY KEY (id);
```

```text
ERROR 1062 (23000): Duplicate entry '1' for key 'persons.PRIMARY'
```

Phải xử lý dữ liệu trùng trước rồi mới thêm được:

```sql
DELETE FROM persons WHERE last_name = 'Svendson';
ALTER TABLE persons ADD PRIMARY KEY (id);
```

```text
Query OK, 1 row affected
Query OK, 0 rows affected
```

> [!IMPORTANT]
> **Thêm ràng buộc vào bảng đã có dữ liệu**: MySQL kiểm tra **toàn bộ dữ liệu hiện có**. Chỉ cần một dòng vi phạm là câu `ALTER TABLE` thất bại. Điều này đúng với mọi loại ràng buộc: `PRIMARY KEY`, `UNIQUE`, `FOREIGN KEY`, `CHECK`.

### 2.3. UNIQUE

```sql
ALTER TABLE persons ADD UNIQUE (id);                          -- ràng buộc không tên, MySQL tự đặt tên
ALTER TABLE persons ADD CONSTRAINT uc_email UNIQUE (email);  -- đặt tên uc_email
```

Đặt tên ràng buộc bằng `ADD CONSTRAINT <tên>` giúp **thông báo lỗi dễ đọc** và **xóa ràng buộc dễ dàng** sau này (xóa `UNIQUE` bằng `ALTER TABLE persons DROP INDEX uc_email;`). Thử với ràng buộc `uc_email`:

```sql
ALTER TABLE persons ADD CONSTRAINT uc_email UNIQUE (email);
INSERT INTO persons VALUES (2, 'Pettersen', 'Kari', 20, 'Stavanger', 'ola@mail.com');
INSERT INTO persons VALUES (2, 'Pettersen', 'Kari', 20, 'Stavanger', NULL);
INSERT INTO persons VALUES (3, 'Nilsen', 'Tom', 19, 'Sandnes', NULL);
SELECT id, last_name, email FROM persons;
```

**Kết quả:**

```text
ERROR 1062 (23000): Duplicate entry 'ola@mail.com' for key 'persons.uc_email'
Query OK, 1 row affected
Query OK, 1 row affected
+----+-----------+--------------+
| id | last_name | email        |
+----+-----------+--------------+
|  1 | Hansen    | ola@mail.com |
|  2 | Pettersen | NULL         |
|  3 | Nilsen    | NULL         |
+----+-----------+--------------+
3 rows in set
```

**Giải thích:**

- Email `ola@mail.com` đã có nên bị chặn, thông báo lỗi ghi rõ tên ràng buộc `uc_email`.
- **Hai dòng cùng có email `NULL` vẫn hợp lệ**: `UNIQUE` chỉ cấm trùng các giá trị **khác `NULL`**, vì `NULL` là "không biết" nên không bị coi là bằng nhau. Đây là điểm khác lớn nhất giữa `UNIQUE` và `PRIMARY KEY`.

| Tiêu chí | `PRIMARY KEY` | `UNIQUE` |
| :--- | :---: | :---: |
| Không trùng | Có | Có |
| Cho phép `NULL` | Không | Có, nhiều dòng `NULL` cũng được |
| Số lượng trong một bảng | Một | Nhiều |
| Được khóa ngoại tham chiếu | Có | Có (MySQL cho phép), nhưng thường dùng khóa chính |

### 2.4. FOREIGN KEY

Ba cách viết, chỉ để đọc (bảng `person_orders` sẽ được tạo ngay bên dưới):

```sql
-- Khóa ngoại không tên (MySQL tự đặt tên dạng person_orders_ibfk_1)
ALTER TABLE person_orders
ADD FOREIGN KEY (person_id) REFERENCES persons(id);

-- Khóa ngoại có tên
ALTER TABLE person_orders
ADD CONSTRAINT fk_person_order
FOREIGN KEY (person_id) REFERENCES persons(id);

-- Xóa khóa ngoại theo tên
ALTER TABLE person_orders
DROP FOREIGN KEY fk_person_order;
```

Thử nghiệm:

```sql
CREATE TABLE person_orders (
    order_id INT NOT NULL,
    order_number INT,
    person_id INT,
    PRIMARY KEY (order_id)
);

ALTER TABLE person_orders
ADD CONSTRAINT fk_person_order FOREIGN KEY (person_id) REFERENCES persons(id);

INSERT INTO person_orders VALUES (1, 77895, 3);    -- person 3 có tồn tại
INSERT INTO person_orders VALUES (2, 44678, 99);   -- person 99 không tồn tại
```

```text
Query OK, 1 row affected
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`school`.`person_orders`, CONSTRAINT `fk_person_order` FOREIGN KEY (`person_id`) REFERENCES `persons` (`id`))
```

Xóa khóa ngoại thì không còn kiểm tra nữa, dòng tham chiếu tới người không tồn tại được thêm vào:

```sql
ALTER TABLE person_orders DROP FOREIGN KEY fk_person_order;
INSERT INTO person_orders VALUES (2, 44678, 99);
```

```text
Query OK, 0 rows affected
Query OK, 1 row affected
```

> [!WARNING]
> Xóa khóa ngoại là **mất lớp bảo vệ**: dữ liệu "mồ côi" (đơn hàng của người không tồn tại) lọt vào được. Chỉ xóa tạm khi thật cần, ví dụ để nạp dữ liệu lớn, rồi thêm lại ngay.

> [!NOTE]
> **Muốn xóa khóa ngoại phải biết tên.** Nếu khi tạo không đặt tên, xem tên MySQL tự sinh bằng `SHOW CREATE TABLE person_orders;` hoặc truy vấn bảng hệ thống (xem [mục 2.8](#28-xem-các-ràng-buộc-của-bảng)). Đây là lý do nên **luôn đặt tên** cho ràng buộc.

### 2.5. DEFAULT

`DEFAULT` đặt **giá trị mặc định** cho cột khi câu `INSERT` không nhập giá trị cho cột đó.

```sql
-- Khai báo khi tạo bảng
CREATE TABLE persons (
    ...
    age INT,
    city VARCHAR(255) DEFAULT 'Sandnes'
);

-- Hoặc thêm sau khi tạo bảng
ALTER TABLE persons ALTER city SET DEFAULT 'Sandnes';

-- Xóa giá trị mặc định
ALTER TABLE persons ALTER city DROP DEFAULT;
```

Thử nghiệm:

```sql
ALTER TABLE persons ALTER city SET DEFAULT 'Sandnes';
INSERT INTO persons (id, last_name, age) VALUES (4, 'Olsen', 25);
INSERT INTO persons (id, last_name, age, city) VALUES (5, 'Berg', 40, NULL);
SELECT id, last_name, age, city FROM persons WHERE id IN (4, 5);
```

**Kết quả:**

```text
+----+-----------+-----+---------+
| id | last_name | age | city    |
+----+-----------+-----+---------+
|  4 | Olsen     |  25 | Sandnes |
|  5 | Berg      |  40 | NULL    |
+----+-----------+-----+---------+
2 rows in set
```

**Giải thích:**

- Olsen không nhập `city` nên nhận giá trị mặc định `Sandnes`.
- Berg **ghi rõ `NULL`** nên nhận `NULL`, giá trị mặc định chỉ dùng khi **không nhập** cột đó, không thay thế giá trị `NULL` được nhập vào.

> [!WARNING]
> Sau khi `DROP DEFAULT`, cột **không còn giá trị mặc định nào**, kể cả `NULL`. Ở chế độ nghiêm ngặt (mặc định của MySQL 8), thêm dòng mà không nhập cột đó sẽ báo lỗi dù cột cho phép `NULL`:
>
> ```sql
> ALTER TABLE persons ALTER city DROP DEFAULT;
> INSERT INTO persons (id, last_name, age) VALUES (6, 'Moe', 33);
> ```
>
> ```text
> ERROR 1364 (HY000): Field 'city' doesn't have a default value
> ```

Một số giá trị mặc định hay dùng trong thực tế:

| Khai báo | Ý nghĩa |
| :--- | :--- |
| `status VARCHAR(10) DEFAULT 'active'` | Tài khoản mới mặc định đang hoạt động |
| `quantity INT DEFAULT 1` | Số lượng mặc định 1 |
| `created_at DATETIME DEFAULT CURRENT_TIMESTAMP` | Tự ghi thời điểm tạo dòng |
| `is_deleted BOOLEAN DEFAULT FALSE` | Mặc định chưa bị xóa |

### 2.6. CHECK

`CHECK` đảm bảo giá trị trong cột **thỏa một điều kiện**. MySQL chỉ thực sự kiểm tra `CHECK` từ phiên bản **8.0.16**, các bản cũ hơn chấp nhận cú pháp nhưng bỏ qua.

```sql
ALTER TABLE persons
ADD CONSTRAINT chk_person_age CHECK (age >= 18 AND city = 'Sandnes');

ALTER TABLE persons
DROP CHECK chk_person_age;
```

Thử thêm ràng buộc khi bảng đang có Pettersen (`Stavanger`) và Berg (`city` là `NULL`):

```sql
ALTER TABLE persons
ADD CONSTRAINT chk_person_age CHECK (age >= 18 AND city = 'Sandnes');
```

```text
ERROR 3819 (HY000): Check constraint 'chk_person_age' is violated.
```

Pettersen ở `Stavanger` vi phạm nên không thêm được. Xóa hai dòng đó rồi thêm lại:

```sql
DELETE FROM persons WHERE id IN (2, 5);
ALTER TABLE persons
ADD CONSTRAINT chk_person_age CHECK (age >= 18 AND city = 'Sandnes');

INSERT INTO persons VALUES (7, 'Lie', 'Anne', 16, 'Sandnes', NULL);   -- 16 tuổi
INSERT INTO persons VALUES (7, 'Lie', 'Anne', 20, 'Oslo', NULL);      -- không ở Sandnes
INSERT INTO persons VALUES (7, 'Lie', 'Anne', 20, 'Sandnes', NULL);   -- hợp lệ
INSERT INTO persons VALUES (8, 'Dahl', 'Per', NULL, NULL, NULL);      -- tuổi và thành phố NULL
SELECT * FROM persons;
```

**Kết quả:**

```text
Query OK, 2 rows affected
Query OK, 3 rows affected
ERROR 3819 (HY000): Check constraint 'chk_person_age' is violated.
ERROR 3819 (HY000): Check constraint 'chk_person_age' is violated.
Query OK, 1 row affected
Query OK, 1 row affected
+----+-----------+------------+------+---------+--------------+
| id | last_name | first_name | age  | city    | email        |
+----+-----------+------------+------+---------+--------------+
|  1 | Hansen    | Ola        |   30 | Sandnes | ola@mail.com |
|  3 | Nilsen    | Tom        |   19 | Sandnes | NULL         |
|  4 | Olsen     | NULL       |   25 | Sandnes | NULL         |
|  7 | Lie       | Anne       |   20 | Sandnes | NULL         |
|  8 | Dahl      | Per        | NULL | NULL    | NULL         |
+----+-----------+------------+------+---------+--------------+
5 rows in set
```

> [!CAUTION]
> **Dòng Dahl với `age` và `city` là `NULL` vẫn qua được `CHECK`!** Điều kiện `NULL >= 18` cho kết quả `NULL` (không biết), và `CHECK` **chỉ từ chối khi điều kiện là FALSE**, còn `NULL` thì cho qua (ngược với `WHERE` chỉ giữ dòng TRUE). Muốn bắt buộc phải có tuổi thì thêm `NOT NULL` cho cột `age`, hoặc viết `CHECK (age IS NOT NULL AND age >= 18)`. Xem thêm về `NULL` ở [mục 4](#4-giá-trị-null).

Xóa ràng buộc thì dữ liệu không thỏa điều kiện được thêm vào bình thường:

```sql
ALTER TABLE persons DROP CHECK chk_person_age;
INSERT INTO persons VALUES (9, 'Bakke', 'Bo', 16, 'Oslo', NULL);
```

```text
Query OK, 0 rows affected
Query OK, 1 row affected
```

### 2.7. CREATE INDEX

**Chỉ mục** (index) giống **mục lục của cuốn sách**: thay vì lật từng trang để tìm một từ, ta tra mục lục để nhảy thẳng tới trang cần đọc. Không có chỉ mục, MySQL phải đọc **toàn bộ bảng** (full table scan) để tìm dòng thỏa `WHERE`. Phần này chỉ giới thiệu, chỉ mục được học kỹ ở [bài 7](./07-indexes.md).

```sql
CREATE INDEX idx_customers_country ON customers (country);   -- tạo chỉ mục
SHOW INDEX FROM customers;                                    -- xem các chỉ mục
DROP INDEX idx_customers_country ON customers;               -- xóa chỉ mục
```

Dùng `EXPLAIN` đặt trước câu truy vấn để xem MySQL **định tìm dữ liệu thế nào**:

```sql
EXPLAIN SELECT customer_name FROM customers WHERE country = 'UK';
EXPLAIN SELECT customer_name FROM customers WHERE city = 'London';
```

**Kết quả** (rút gọn các cột quan trọng):

```text
+-----------+------+-----------------------+------+-------------+
| table     | type | key                   | rows | Extra       |
+-----------+------+-----------------------+------+-------------+
| customers | ref  | idx_customers_country |    3 | NULL        |
+-----------+------+-----------------------+------+-------------+

+-----------+------+------+------+-------------+
| table     | type | key  | rows | Extra       |
+-----------+------+------+------+-------------+
| customers | ALL  | NULL |   17 | Using where |
+-----------+------+------+------+-------------+
```

**Giải thích:**

- Lọc theo `country` có chỉ mục: `type = ref`, `key = idx_customers_country`, MySQL chỉ cần đọc **3 dòng** của nước Anh.
- Lọc theo `city` không có chỉ mục: `type = ALL` (đọc cả bảng), phải xét đủ **17 dòng**. Với bảng hàng triệu dòng, chênh lệch này là vài mili giây so với vài giây.

| Ưu điểm | Nhược điểm |
| :--- | :--- |
| Tìm kiếm, lọc `WHERE`, nối bảng, sắp xếp nhanh hơn rất nhiều | Tốn thêm dung lượng lưu trữ |
| MySQL tự tạo chỉ mục cho `PRIMARY KEY`, `UNIQUE`, `FOREIGN KEY` | `INSERT`, `UPDATE`, `DELETE` chậm hơn vì phải cập nhật cả chỉ mục |

> [!TIP]
> Chỉ tạo chỉ mục cho các cột **hay dùng để tìm kiếm, lọc, nối bảng**. Không tạo chỉ mục cho mọi cột, nhất là bảng ghi nhiều đọc ít.

### 2.8. Xem các ràng buộc của bảng

```sql
SELECT table_name, constraint_name, constraint_type
FROM information_schema.table_constraints
WHERE table_schema = 'school'
  AND table_name IN ('persons', 'person_orders')
ORDER BY table_name, constraint_type;
```

**Kết quả** (lúc khóa ngoại `fk_person_order` còn tồn tại):

```text
+---------------+-----------------+-----------------+
| TABLE_NAME    | CONSTRAINT_NAME | CONSTRAINT_TYPE |
+---------------+-----------------+-----------------+
| person_orders | fk_person_order | FOREIGN KEY     |
| person_orders | PRIMARY         | PRIMARY KEY     |
| persons       | PRIMARY         | PRIMARY KEY     |
| persons       | uc_email        | UNIQUE          |
+---------------+-----------------+-----------------+
4 rows in set
```

Nếu bạn làm theo bài từ trên xuống, kết quả của bạn có thể **khác một chút**, và đó là đúng: mục 2.4 đã xóa khóa ngoại nên không còn dòng `FOREIGN KEY`, và mục 2.3 có thể để lại thêm một ràng buộc `UNIQUE` tên `id`. Câu truy vấn này luôn phản ánh đúng những gì bảng **đang có**.

`information_schema` là CSDL hệ thống chứa thông tin về mọi CSDL, bảng, cột, ràng buộc trên máy chủ. Cách nhanh hơn để xem toàn bộ định nghĩa một bảng là `SHOW CREATE TABLE persons;`.

---

## 3. Thao tác dữ liệu: INSERT SELECT, UPDATE, DELETE

### 3.1. INSERT INTO SELECT

`INSERT INTO ... SELECT` **sao chép dữ liệu** từ bảng này và chèn vào bảng khác. Yêu cầu **số cột và kiểu dữ liệu** ở bảng nguồn và bảng đích phải khớp nhau.

```sql
-- Chép mọi cột (hai bảng phải cùng cấu trúc)
INSERT INTO table2
SELECT * FROM table1
WHERE condition;

-- Chỉ định cột (an toàn hơn)
INSERT INTO table2 (column1, column2, column3, ...)
SELECT column1, column2, column3, ...
FROM table1
WHERE condition;
```

**Ví dụ:** thêm mọi nhà cung cấp vào bảng khách hàng.

```sql
INSERT INTO customers (customer_name, contact_name, city, country)
SELECT supplier_name, contact_name, city, country FROM suppliers;

SELECT id, customer_name, contact_name, email, city, country
FROM customers
WHERE id > 15;
```

**Kết quả:**

```text
Query OK, 5 rows affected
+----+----------------------------+------------------+-----------------+-------------+---------+
| id | customer_name              | contact_name     | email           | city        | country |
+----+----------------------------+------------------+-----------------+-------------+---------+
| 16 | Angel                      | Nancy Davolio    | NULL            | New York    | USA     |
| 17 | Phở Hà Nội                 | Nguyễn Hà        | pho.hanoi@gmail | Hà Nội      | Vietnam |
| 18 | Exotic Liquids             | Charlotte Cooper | NULL            | London      | UK      |
| 19 | New Orleans Cajun Delights | Shelley Burke    | NULL            | New Orleans | USA     |
| 20 | Tokyo Traders              | Yoshi Nagase     | NULL            | Tokyo       | Japan   |
| 21 | Heli Süßwaren              | Petra Winkler    | NULL            | Berlin      | Germany |
| 22 | Vinamilk                   | Nguyễn Lan       | NULL            | TP.HCM      | Vietnam |
+----+----------------------------+------------------+-----------------+-------------+---------+
7 rows in set
```

![INSERT INTO SELECT chép 5 dòng từ suppliers sang customers](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/02-insert-select.png)

- Cột được ghép **theo thứ tự**: `supplier_name` → `customer_name`, `contact_name` → `contact_name`... Tên cột hai bên không cần giống nhau.
- `id` tự tăng tiếp từ 18, `email` không có trong danh sách nên nhận `NULL`.

Dùng `SELECT *` khi hai bảng **khác cấu trúc** sẽ lỗi: `customers` có 6 cột, `suppliers` có 5 cột.

```sql
INSERT INTO customers SELECT * FROM suppliers;
```

```text
ERROR 1136 (21S01): Column count doesn't match value count at row 1
```

Có thể kèm `WHERE` để chỉ chép một phần, ví dụ chép khách hàng ở Anh sang bảng riêng:

```sql
CREATE TABLE uk_customers (name VARCHAR(100), city VARCHAR(50));

INSERT INTO uk_customers (name, city)
SELECT customer_name, city FROM customers WHERE country = 'UK';

SELECT * FROM uk_customers;
```

**Kết quả:**

```text
Query OK, 4 rows affected
+-----------------+--------+
| name            | city   |
+-----------------+--------+
| Around the Horn | London |
| Island Trader   | Cowes  |
| John Smith Ltd  | London |
| Exotic Liquids  | London |
+-----------------+--------+
4 rows in set
```

> [!TIP]
> `INSERT INTO ... SELECT` hay dùng để **sao lưu** dữ liệu trước khi sửa (chép ra bảng `_backup`), **lưu trữ** dữ liệu cũ sang bảng lịch sử, hoặc **chuyển dữ liệu** giữa các bảng khi thay đổi thiết kế CSDL.

### 3.2. UPDATE

`UPDATE` **sửa đổi các bản ghi đã có** trong bảng:

```sql
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;
```

**Ví dụ 1:** đổi người liên hệ và thành phố của khách hàng số 1 (sửa nhiều cột cùng lúc, cách nhau bởi dấu phẩy).

```sql
UPDATE customers
SET contact_name = 'Alfred Schmidt', city = 'Frankfurt'
WHERE id = 1;

SELECT id, customer_name, contact_name, city FROM customers WHERE id = 1;
```

**Kết quả:**

```text
Query OK, 1 row affected
+----+---------------------+----------------+-----------+
| id | customer_name       | contact_name   | city      |
+----+---------------------+----------------+-----------+
|  1 | Alfreds Futterkiste | Alfred Schmidt | Frankfurt |
+----+---------------------+----------------+-----------+
1 row in set
```

Trước khi sửa, khách hàng này có `contact_name = 'Maria Anders'` và `city = 'Berlin'`.

**Ví dụ 2:** tăng lương 50.000 cho giảng viên có `id > 10`. Giá trị mới có thể **tính từ giá trị cũ** của chính cột đó:

```sql
UPDATE instructor
SET salary = salary + 50000
WHERE id > 10;

SELECT id, full_name, salary FROM instructor WHERE id > 10;
```

**Kết quả:**

```text
Query OK, 3 rows affected
+----+----------------+-------------+
| id | full_name      | salary      |
+----+----------------+-------------+
| 11 | Lý Thanh Tùng  | 33050000.00 |
| 12 | Mai Thị Hoa    | 28550000.00 |
| 13 | Đinh Quốc Việt | 29550000.00 |
+----+----------------+-------------+
3 rows in set
```

![UPDATE chỉ sửa các dòng thỏa WHERE](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/02-update.png)

Để ý: sau câu `UPDATE` này, lương cao nhất trong bảng là **33,050,000** chứ không còn là 33,000,000. Dữ liệu đã thay đổi thì mọi câu truy vấn chạy sau đó đều cho kết quả mới. Muốn quay về dữ liệu gốc, chạy lại script ở bài 1.

Có thể vừa tính toán vừa sửa nhiều cột:

```sql
UPDATE instructor
SET salary = salary * 1.1, dept_name = 'Khoa Khoa học Máy tính'
WHERE id = 5;

SELECT id, full_name, dept_name, salary FROM instructor WHERE id = 5;
```

**Kết quả:**

```text
Query OK, 1 row affected
+----+---------------+------------------------+-------------+
| id | full_name     | dept_name              | salary      |
+----+---------------+------------------------+-------------+
|  5 | Hoàng Ngọc Em | Khoa Khoa học Máy tính | 28600000.00 |
+----+---------------+------------------------+-------------+
1 row in set
```

`Query OK, N rows affected` cho biết **số dòng thực sự bị thay đổi**. Nếu `WHERE` không khớp dòng nào (ví dụ `WHERE city = 'Hải Phòng'`), MySQL báo `0 rows affected` chứ không báo lỗi.

> [!CAUTION]
> **Luôn kiểm tra `WHERE` trước khi chạy `UPDATE`.** Quên `WHERE` thì **mọi dòng** trong bảng đều bị sửa, ví dụ `UPDATE instructor SET salary = 0;` đặt lương mọi giảng viên về 0. Thói quen an toàn: chạy `SELECT ... WHERE <điều kiện>` trước để xem những dòng nào sẽ bị sửa, đúng rồi mới đổi `SELECT` thành `UPDATE`.

### 3.3. Chế độ cập nhật an toàn (safe update mode)

MySQL Workbench bật sẵn **safe update mode** (`SQL_SAFE_UPDATES = 1`): chặn `UPDATE`, `DELETE` mà `WHERE` **không dùng cột có chỉ mục** (như khóa chính), để tránh lỡ tay sửa hay xóa cả bảng.

```sql
SET SQL_SAFE_UPDATES = 1;
UPDATE customers SET country = 'UK' WHERE country = 'United Kingdom';
DELETE FROM uk_customers;
```

```text
ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
ERROR 1175 (HY000): You are using safe update mode and you tried to update a table without a WHERE that uses a KEY column.
```

`UPDATE customers ... WHERE id = 1` thì vẫn chạy được vì `id` là khóa chính. Khi thật sự cần sửa theo cột khác, tắt tạm rồi bật lại:

```sql
SET SQL_SAFE_UPDATES = 0;
UPDATE customers SET country = 'UK' WHERE country = 'United Kingdom';
SET SQL_SAFE_UPDATES = 1;
```

**Đang làm theo bài từ trên xuống?** Hãy chạy thêm `SET SQL_SAFE_UPDATES = 0;` ngay bây giờ. Vài ví dụ ở mục 3.4 trở đi cố ý sửa, xóa theo cột thường, để chế độ này bật thì bạn sẽ gặp lỗi 1175 thay vì kết quả trong bài. Học xong mục 3 thì bật lại bằng `= 1`.

> [!NOTE]
> Trong Workbench, gặp lỗi **Error Code: 1175** là do chế độ này, không phải câu lệnh sai. Ví dụ `UPDATE instructor ... WHERE id > 10` vẫn chạy vì `WHERE` dùng khóa chính, `DELETE FROM course WHERE credit < 3` thì bị chặn, còn câu có thêm `LIMIT 5` thì **được phép** vì `LIMIT` đã giới hạn số dòng bị ảnh hưởng. Cũng có thể tắt vĩnh viễn trong **Edit → Preferences → SQL Editor**, bỏ chọn **Safe Updates**, rồi kết nối lại.

### 3.4. Những vấn đề hay gặp khi thay đổi dữ liệu

Mọi ràng buộc đều được kiểm tra **cả khi `INSERT` lẫn khi `UPDATE`**. Các câu sau đều bị từ chối, dữ liệu không đổi:

```sql
-- 1. Vi phạm PRIMARY KEY: id = 1 đã có
INSERT INTO instructor (id, full_name, dept_name, salary)
VALUES (1, 'Nguyễn Văn X', 'Khoa Công nghệ Thông tin', 25000000);

-- 2. Vi phạm UNIQUE: mã môn IT1001 đã có
INSERT INTO course (code, name, credit)
VALUES ('IT1001', 'Lập trình nâng cao', 4);

-- 3. Vi phạm FOREIGN KEY: giảng viên id = 100 không tồn tại
INSERT INTO teaches (instructor_id, course_id, term)
VALUES (100, 1, 'Học kỳ 1 2024-2025');
```

```text
ERROR 1062 (23000): Duplicate entry '1' for key 'instructor.PRIMARY'
ERROR 1062 (23000): Duplicate entry 'IT1001' for key 'course.code'
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`school`.`teaches`, CONSTRAINT `teaches_ibfk_1` FOREIGN KEY (`instructor_id`) REFERENCES `instructor` (`id`))
```

**Vi phạm `CHECK`**: tạo ràng buộc "lương phải lớn hơn 0" rồi thử vi phạm:

```sql
ALTER TABLE instructor
ADD CONSTRAINT chk_salary_positive CHECK (salary > 0);

INSERT INTO instructor (full_name, dept_name, salary)
VALUES ('Nguyễn Văn X', 'Khoa Công nghệ Thông tin', -25000000);

UPDATE instructor SET salary = -1 WHERE id = 1;
```

```text
Query OK, 13 rows affected
ERROR 3819 (HY000): Check constraint 'chk_salary_positive' is violated.
ERROR 3819 (HY000): Check constraint 'chk_salary_positive' is violated.
```

**Vi phạm khi `UPDATE`:**

```sql
UPDATE instructor SET full_name = NULL WHERE id = 1;                  -- NOT NULL
UPDATE instructor SET dept_name = 'Khoa Hóa học' WHERE id = 5;        -- khóa ngoại tới khoa không tồn tại
UPDATE instructor SET id = 2 WHERE id = 5;                            -- trùng khóa chính
UPDATE department SET dept_name = 'Khoa CNTT'
WHERE dept_name = 'Khoa Công nghệ Thông tin';                         -- đổi khóa của dòng cha đang được tham chiếu
```

```text
ERROR 1048 (23000): Column 'full_name' cannot be null
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`school`.`instructor`, CONSTRAINT `instructor_ibfk_1` FOREIGN KEY (`dept_name`) REFERENCES `department` (`dept_name`))
ERROR 1062 (23000): Duplicate entry '2' for key 'instructor.PRIMARY'
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`school`.`course`, CONSTRAINT `course_ibfk_1` FOREIGN KEY (`dept_name`) REFERENCES `department` (`dept_name`))
```

| Mã lỗi | Ý nghĩa | Ràng buộc | Xảy ra khi |
| :---: | :--- | :--- | :--- |
| `1062` | Duplicate entry | `PRIMARY KEY`, `UNIQUE` | Thêm, sửa thành giá trị đã có |
| `1452` | Cannot add or update a **child** row | `FOREIGN KEY` | Dòng **con** trỏ tới dòng cha không tồn tại |
| `1451` | Cannot delete or update a **parent** row | `FOREIGN KEY` | Xóa, đổi khóa của dòng **cha** đang được tham chiếu |
| `1364` | Field doesn't have a default value | `NOT NULL` | `INSERT` không nhập cột bắt buộc |
| `1048` | Column cannot be null | `NOT NULL` | Gán `NULL` trực tiếp |
| `3819` | Check constraint is violated | `CHECK` | Giá trị không thỏa điều kiện |

### 3.5. DELETE

`DELETE` **xóa các bản ghi đã có** trong bảng:

```sql
DELETE FROM table_name WHERE condition;   -- xóa các dòng thỏa điều kiện
DELETE FROM table_name;                   -- xóa HẾT dữ liệu của bảng, cẩn thận!
DELETE FROM course WHERE credit < 3
LIMIT 5;                                  -- giới hạn tối đa 5 dòng bị xóa (riêng MySQL)
```

Xóa 5 khách hàng vừa chép từ nhà cung cấp ở mục 3.1:

```sql
DELETE FROM customers WHERE id > 17;
SELECT COUNT(*) FROM customers;
```

```text
Query OK, 5 rows affected
+----------+
| COUNT(*) |
+----------+
|       17 |
+----------+
1 row in set
```

Xóa hết dữ liệu một bảng nhưng **giữ lại cấu trúc**:

```sql
DELETE FROM uk_customers;
SELECT COUNT(*) FROM uk_customers;
```

```text
Query OK, 4 rows affected
+----------+
| COUNT(*) |
+----------+
|        0 |
+----------+
1 row in set
```

> [!CAUTION]
> `DELETE FROM table_name;` không có `WHERE` **xóa sạch bảng** và không có thùng rác để khôi phục. Cũng như `UPDATE`, hãy chạy `SELECT` với cùng điều kiện trước để chắc chắn sẽ xóa đúng những dòng mong muốn.

### 3.6. Những vấn đề hay gặp khi DELETE: khóa ngoại

Chạy thử câu `DELETE` có `LIMIT` trên CSDL mẫu:

```sql
DELETE FROM course WHERE credit < 3 LIMIT 5;
```

```text
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`school`.`teaches`, CONSTRAINT `teaches_ibfk_2` FOREIGN KEY (`course_id`) REFERENCES `course` (`id`))
```

Hai môn 2 tín chỉ (`DS1001`, `SE1001`) đang có giảng viên được phân công trong `teaches`, nên **không xóa được**. Xóa một giảng viên đang có lớp cũng vậy:

```sql
DELETE FROM instructor WHERE id = 1;
```

```text
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`school`.`teaches`, CONSTRAINT `teaches_ibfk_1` FOREIGN KEY (`instructor_id`) REFERENCES `instructor` (`id`))
```

Lỗi này xảy ra vì `teaches` có khóa ngoại tham chiếu tới `instructor.id`. Mặc định MySQL dùng chiến lược **`RESTRICT`** (hay **`NO ACTION`**, trong MySQL hai cái như nhau):

- **Không cho xóa** dữ liệu ở bảng cha nếu còn dữ liệu tham chiếu ở bảng con.
- Phải **xóa dữ liệu ở bảng con trước**, sau đó mới xóa ở bảng cha:

```sql
DELETE FROM teaches WHERE instructor_id = 1;
DELETE FROM instructor WHERE id = 1;
SELECT id, full_name FROM instructor WHERE id <= 3;
```

**Kết quả:**

```text
Query OK, 2 rows affected
Query OK, 1 row affected
+----+---------------+
| id | full_name     |
+----+---------------+
|  2 | Trần Thị Bình |
|  3 | Lê Minh Cường |
+----+---------------+
2 rows in set
```

**Các chiến lược khác** được khai báo ngay trong khóa ngoại bằng `ON DELETE` (và tương tự `ON UPDATE` khi đổi khóa của dòng cha):

| Chiến lược | Khi xóa dòng cha | Dùng khi |
| :--- | :--- | :--- |
| `RESTRICT` / `NO ACTION` (mặc định) | **Chặn**, báo lỗi 1451 | Dữ liệu quan trọng, phải xử lý dòng con trước |
| `CASCADE` | **Xóa luôn** các dòng con | Dòng con không có ý nghĩa khi mất cha (chi tiết đơn hàng khi xóa đơn hàng) |
| `SET NULL` | Giữ dòng con, gán khóa ngoại = **`NULL`** | Dòng con vẫn có ý nghĩa riêng (nhân viên khi phòng ban bị giải thể) |

Ví dụ với tác giả, sách và người hâm mộ:

```sql
CREATE TABLE author (id INT PRIMARY KEY, name VARCHAR(50));

CREATE TABLE book (
    id INT PRIMARY KEY,
    title VARCHAR(100),
    author_id INT,
    FOREIGN KEY (author_id) REFERENCES author(id) ON DELETE CASCADE
);

CREATE TABLE fan (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    favorite_author_id INT,
    FOREIGN KEY (favorite_author_id) REFERENCES author(id) ON DELETE SET NULL
);

INSERT INTO author VALUES (1, 'Nguyễn Nhật Ánh'), (2, 'Tô Hoài');
INSERT INTO book VALUES (1, 'Mắt biếc', 1), (2, 'Cho tôi xin một vé đi tuổi thơ', 1), (3, 'Dế Mèn phiêu lưu ký', 2);
INSERT INTO fan VALUES (1, 'Lan', 1), (2, 'Hùng', 2);

DELETE FROM author WHERE id = 1;
SELECT * FROM book;
SELECT * FROM fan;
```

**Kết quả:**

```text
Query OK, 1 row affected
+----+---------------------+-----------+
| id | title               | author_id |
+----+---------------------+-----------+
|  3 | Dế Mèn phiêu lưu ký |         2 |
+----+---------------------+-----------+
1 row in set
+----+------+--------------------+
| id | name | favorite_author_id |
+----+------+--------------------+
|  1 | Lan  | NULL               |
|  2 | Hùng |                  2 |
+----+------+--------------------+
2 rows in set
```

![Ba chiến lược khi xóa dòng cha: RESTRICT, CASCADE, SET NULL](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/02-fk-delete.png)

- Xóa tác giả Nguyễn Nhật Ánh thành công (không bị chặn như `RESTRICT`).
- `book` có `ON DELETE CASCADE` nên hai cuốn của ông **bị xóa theo**.
- `fan` có `ON DELETE SET NULL` nên Lan **vẫn còn** nhưng `favorite_author_id` thành `NULL`. Cột này phải cho phép `NULL` thì mới dùng được `SET NULL`.

> [!WARNING]
> `CASCADE` rất tiện nhưng **nguy hiểm**: xóa một dòng có thể kéo theo xóa hàng nghìn dòng ở nhiều bảng (bảng con lại có bảng cháu cũng `CASCADE`). Chỉ dùng khi chắc chắn dòng con không còn giá trị khi mất dòng cha.

### 3.7. DELETE, TRUNCATE và DROP

![DELETE rút vài dòng, TRUNCATE đổ hết nhưng giữ bảng, DROP bỏ cả bảng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/02-delete-truncate-drop.png)

| Lệnh | Xóa gì | Có `WHERE` | `AUTO_INCREMENT` | Với bảng được khóa ngoại tham chiếu |
| :--- | :--- | :---: | :--- | :--- |
| `DELETE FROM r WHERE ...` | Các dòng thỏa điều kiện | Có | Giữ nguyên bộ đếm | Theo chiến lược `ON DELETE` |
| `DELETE FROM r` | Mọi dòng, giữ bảng | Không | Giữ nguyên bộ đếm | Theo chiến lược `ON DELETE` |
| `TRUNCATE TABLE r` | Mọi dòng, giữ bảng, nhanh hơn `DELETE` | Không | **Đặt lại về 1** | **Báo lỗi 1701**, kể cả khi bảng con rỗng |
| `DROP TABLE r` | Cả bảng lẫn dữ liệu | Không | Mất cùng bảng | Báo lỗi 3730 |

```sql
TRUNCATE TABLE department;
```

```text
ERROR 1701 (42000): Cannot truncate a table referenced in a foreign key constraint (`school`.`instructor`, CONSTRAINT `instructor_ibfk_1`)
```

> [!IMPORTANT]
> **Học xong mục 3, chạy lại hai script dữ liệu ở [mục 1](#1-chuẩn-bị-dữ-liệu)** để đưa CSDL về trạng thái ban đầu. Các kết quả từ mục 4 trở đi được tính trên dữ liệu gốc.

---

## 4. Giá trị NULL

### 4.1. NULL là gì?

Một số thuộc tính của bản ghi có thể nhận giá trị `NULL`. **`NULL` biểu thị một giá trị không xác định hoặc không tồn tại**: giảng viên mới chưa có lương, khách hàng chưa cung cấp email. `NULL` **không phải** số 0, **không phải** chuỗi rỗng `''`.

Để có ví dụ, thêm một giảng viên chưa có lương (sau khi đã chạy lại script dữ liệu):

```sql
INSERT INTO instructor (full_name, dept_name) VALUES ('Phan Văn Khoa', 'Khoa Khoa học Dữ liệu');
```

Giảng viên mới có `id = 14` và `salary` là `NULL`. Bảng `instructor` giờ có **14 dòng**, các ví dụ ở mục 4 và 5 dùng dữ liệu này.

### 4.2. Phép toán với NULL trả về NULL

Mọi phép toán số học, nối chuỗi, so sánh có `NULL` đều cho ra `NULL`:

```sql
SELECT 5 + NULL, NULL * 0, CONCAT('An', NULL), NULL = NULL, NULL <> 1;
```

**Kết quả:**

```text
+----------+----------+--------------------+-------------+-----------+
| 5 + NULL | NULL * 0 | CONCAT('An', NULL) | NULL = NULL | NULL <> 1 |
+----------+----------+--------------------+-------------+-----------+
| NULL     | NULL     | NULL               | NULL        | NULL      |
+----------+----------+--------------------+-------------+-----------+
1 row in set
```

Hãy đọc `NULL` là **"không biết"**: 5 cộng một số không biết thì không biết bằng bao nhiêu, hai giá trị không biết thì không biết có bằng nhau không. Vì vậy tính lương năm của người chưa có lương cũng ra `NULL`:

```sql
SELECT full_name, salary * 12 AS yearly FROM instructor WHERE id IN (1, 14);
```

**Kết quả:**

```text
+---------------+--------------+
| full_name     | yearly       |
+---------------+--------------+
| Nguyễn Văn An | 300000000.00 |
| Phan Văn Khoa | NULL         |
+---------------+--------------+
2 rows in set
```

### 4.3. Kiểm tra NULL bằng IS NULL và IS NOT NULL

**Ví dụ:** tìm giảng viên chưa có lương.

```sql
SELECT full_name FROM instructor WHERE salary IS NULL;
```

**Kết quả:**

```text
+---------------+
| full_name     |
+---------------+
| Phan Văn Khoa |
+---------------+
1 row in set
```

Viết `= NULL` thì **không báo lỗi** nhưng **không bao giờ trả về dòng nào**, vì `salary = NULL` luôn cho ra `NULL` chứ không phải đúng:

```sql
SELECT full_name FROM instructor WHERE salary = NULL;
```

```text
Empty set
```

Ngược lại, `IS NOT NULL` lấy các dòng có giá trị: `SELECT COUNT(*) FROM instructor WHERE salary IS NOT NULL;` cho ra 13. Tìm khách hàng chưa có email:

```sql
SELECT customer_name, email FROM customers WHERE email IS NULL;
```

**Kết quả:**

```text
+-------------------------+-------+
| customer_name           | email |
+-------------------------+-------+
| Antonio Moreno Taquería | NULL  |
| Angel                   | NULL  |
+-------------------------+-------+
2 rows in set
```

### 4.4. Logic ba giá trị

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Với `NULL`, điều kiện không chỉ có **đúng** (TRUE) và **sai** (FALSE) mà còn **không biết** (NULL):

```sql
SELECT TRUE AND NULL, FALSE AND NULL, TRUE OR NULL, FALSE OR NULL, NOT NULL;
```

**Kết quả:**

```text
+---------------+----------------+--------------+---------------+----------+
| TRUE AND NULL | FALSE AND NULL | TRUE OR NULL | FALSE OR NULL | NOT NULL |
+---------------+----------------+--------------+---------------+----------+
| NULL          |              0 |            1 | NULL          | NULL     |
+---------------+----------------+--------------+---------------+----------+
1 row in set
```

![Bảng chân trị AND, OR, NOT với TRUE, FALSE, NULL](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/02-null-logic.png)

**Hệ quả quan trọng:** `WHERE` chỉ giữ dòng có điều kiện **TRUE**, nên dòng có `NULL` bị loại **ở cả điều kiện lẫn phủ định của điều kiện**:

```sql
SELECT COUNT(*) FROM instructor WHERE salary > 30000000;
SELECT COUNT(*) FROM instructor WHERE NOT (salary > 30000000);
```

**Kết quả:**

```text
+----------+
| COUNT(*) |
+----------+
|        3 |
+----------+
+----------+
| COUNT(*) |
+----------+
|       10 |
+----------+
```

3 + 10 = 13 chứ không phải 14: Phan Văn Khoa **không thuộc** nhóm nào, vì `NULL > 30000000` là `NULL` và `NOT NULL` vẫn là `NULL`.

### 4.5. Thay NULL bằng giá trị khác: IFNULL và COALESCE

```sql
SELECT full_name,
       IFNULL(salary, 0) AS salary_or_zero,
       COALESCE(salary, 0) * 12 AS yearly
FROM instructor
WHERE id IN (1, 14);
```

**Kết quả:**

```text
+---------------+----------------+--------------+
| full_name     | salary_or_zero | yearly       |
+---------------+----------------+--------------+
| Nguyễn Văn An |    25000000.00 | 300000000.00 |
| Phan Văn Khoa |           0.00 |         0.00 |
+---------------+----------------+--------------+
2 rows in set
```

| Hàm | Ý nghĩa |
| :--- | :--- |
| `IFNULL(a, b)` | Trả về `a` nếu `a` khác `NULL`, ngược lại trả về `b` (riêng MySQL) |
| `COALESCE(a, b, c, ...)` | Trả về giá trị **đầu tiên khác `NULL`** trong danh sách (chuẩn SQL, dùng được mọi hệ quản trị) |

> [!TIP]
> Tổng hợp các quy tắc với `NULL`: so sánh dùng `IS NULL`, `IS NOT NULL`. Tính toán với `NULL` ra `NULL`, muốn coi là 0 thì dùng `COALESCE`. Hàm gộp **bỏ qua `NULL`** (mục 5). `NOT IN` gặp `NULL` thì trả về rỗng (mục 8). `CHECK` cho qua giá trị `NULL` ([mục 2.6](#26-check)). `UNIQUE` cho phép nhiều `NULL` ([mục 2.3](#23-unique)).

---

## 5. Hàm gộp (Aggregation)

### 5.1. Khái niệm

**Hàm gộp** (aggregate function) hoạt động trên **tập nhiều giá trị của một cột** và trả về **một giá trị** duy nhất.

| Hàm | Trả về | Áp dụng cho |
| :--- | :--- | :--- |
| `AVG(cột)` | Giá trị trung bình | Cột số |
| `MIN(cột)` | Giá trị nhỏ nhất | Số, chuỗi, ngày |
| `MAX(cột)` | Giá trị lớn nhất | Số, chuỗi, ngày |
| `SUM(cột)` | Tổng các giá trị | Cột số |
| `COUNT(...)` | Số lượng giá trị (số dòng) | Mọi kiểu |

![Năm hàm gộp biến cột salary 14 dòng thành một giá trị](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/02-aggregate.png)

Cú pháp chung, có thể kèm `WHERE` để chỉ gộp các dòng thỏa điều kiện:

```sql
SELECT MIN(column_name)
FROM table_name
WHERE condition;
```

### 5.2. MIN() và MAX()

`MIN()` trả về **giá trị nhỏ nhất**, `MAX()` trả về **giá trị lớn nhất** của cột được chọn. Ví dụ: tìm lương cao nhất.

```sql
SELECT MAX(salary) AS max_salary
FROM instructor;
```

**Kết quả:**

```text
+-------------+
| max_salary  |
+-------------+
| 33000000.00 |
+-------------+
1 row in set
```

> [!NOTE]
> Nếu bạn ra **33050000.00** thì cũng đừng lo: đó là do đã chạy câu `UPDATE instructor SET salary = salary + 50000 WHERE id > 10` ở mục 3.2, làm lương của Lý Thanh Tùng tăng từ 33 triệu lên 33,05 triệu. Kết quả truy vấn luôn phụ thuộc vào dữ liệu **đang có** trong bảng.

Dùng nhiều hàm gộp trong một câu, và gộp có điều kiện:

```sql
SELECT MIN(salary) AS min_salary, MAX(salary) AS max_salary FROM instructor;
SELECT MIN(salary) FROM instructor WHERE dept_name = 'Khoa Công nghệ Thông tin';
```

**Kết quả:**

```text
+-------------+-------------+
| min_salary  | max_salary  |
+-------------+-------------+
| 25000000.00 | 33000000.00 |
+-------------+-------------+
+-------------+
| MIN(salary) |
+-------------+
| 25000000.00 |
+-------------+
```

`MIN`, `MAX` dùng được cả với **chuỗi** (theo thứ tự từ điển) và **ngày** (ngày sớm nhất, muộn nhất):

```sql
SELECT MIN(full_name), MAX(full_name) FROM instructor;
```

**Kết quả:**

```text
+----------------+----------------+
| MIN(full_name) | MAX(full_name) |
+----------------+----------------+
| Bùi Quang Tuấn | Vũ Thị Phương  |
+----------------+----------------+
1 row in set
```

### 5.3. COUNT()

`COUNT()` trả về **số dòng** khớp với tiêu chí. Có ba dạng, khác nhau ở cách xử lý `NULL` và trùng lặp:

| Dạng | Đếm |
| :--- | :--- |
| `COUNT(*)` | **Mọi dòng**, kể cả dòng có `NULL` |
| `COUNT(cột)` | Các dòng mà cột đó **khác `NULL`** |
| `COUNT(DISTINCT cột)` | Số **giá trị khác nhau** (khác `NULL`) của cột |

**Ví dụ:** đếm số khóa học.

```sql
SELECT COUNT(*) FROM course;
```

```text
+----------+
| COUNT(*) |
+----------+
|        8 |
+----------+
```

So sánh ba dạng trên bảng `instructor` (14 giảng viên, một người chưa có lương, 6 khoa):

```sql
SELECT COUNT(*) AS row_total,
       COUNT(salary) AS paid_count,
       COUNT(DISTINCT dept_name) AS department_count
FROM instructor;
```

**Kết quả:**

```text
+-----------+------------+------------------+
| row_total | paid_count | department_count |
+-----------+------------+------------------+
|        14 |         13 |                6 |
+-----------+------------+------------------+
1 row in set
```

**Ví dụ: đếm số kỳ học khác nhau đã được đăng ký dạy học.** Cột `term` của `teaches` có 12 dòng nhưng chỉ có hai giá trị `Học kỳ 1 2024-2025` và `Học kỳ 2 2024-2025` lặp lại:

```sql
SELECT COUNT(term) AS all_term, COUNT(DISTINCT term) AS total_term
FROM teaches;
```

**Kết quả:**

```text
+----------+------------+
| all_term | total_term |
+----------+------------+
|       12 |          2 |
+----------+------------+
1 row in set
```

`COUNT(DISTINCT term)` cho ra **2**, đúng bằng số học kỳ khác nhau.

> [!WARNING]
> **Đừng viết khoảng trắng** giữa tên hàm và dấu `(`, ví dụ `COUNT (*)`. Trên MySQL với cấu hình mặc định, khoảng trắng này làm MySQL **không nhận ra hàm** và báo lỗi cú pháp `ERROR 1064`. Luôn viết liền: `COUNT(*)`.

### 5.4. AVG() và SUM()

`AVG()` trả về **giá trị trung bình**, `SUM()` trả về **tổng** của một cột số.

```sql
SELECT AVG(salary) AS avg_salary, SUM(salary) AS total_salary FROM instructor;
```

**Kết quả:**

```text
+-----------------+--------------+
| avg_salary      | total_salary |
+-----------------+--------------+
| 28715384.615385 | 373300000.00 |
+-----------------+--------------+
1 row in set
```

**Hàm gộp bỏ qua `NULL`.** `AVG` chia tổng cho **13 người có lương**, không phải 14:

```sql
SELECT SUM(salary) / COUNT(*) AS divided_by_all,
       SUM(salary) / COUNT(salary) AS divided_by_paid
FROM instructor;
```

**Kết quả:**

```text
+-----------------+-----------------+
| divided_by_all  | divided_by_paid |
+-----------------+-----------------+
| 26664285.714286 | 28715384.615385 |
+-----------------+-----------------+
1 row in set
```

`AVG(salary)` bằng cột `divided_by_paid`. Nếu muốn coi người chưa có lương là 0 đồng thì viết `AVG(COALESCE(salary, 0))`, kết quả sẽ bằng `divided_by_all`.

Làm tròn kết quả bằng `ROUND(giá_trị, số_chữ_số)`:

```sql
SELECT ROUND(AVG(salary), 0) AS avg_rounded FROM instructor;
```

```text
+-------------+
| avg_rounded |
+-------------+
|    28715385 |
+-------------+
```

**Khi không có dòng nào thỏa `WHERE`:** `COUNT` trả về 0, các hàm còn lại trả về `NULL`:

```sql
SELECT SUM(salary), MAX(salary), COUNT(salary), COUNT(*)
FROM instructor
WHERE dept_name = 'Khoa Hóa học';
```

**Kết quả:**

```text
+-------------+-------------+---------------+----------+
| SUM(salary) | MAX(salary) | COUNT(salary) | COUNT(*) |
+-------------+-------------+---------------+----------+
| NULL        | NULL        |             0 |        0 |
+-------------+-------------+---------------+----------+
1 row in set
```

### 5.5. Lỗi hay gặp với hàm gộp

**Lỗi 1: lấy cột thường cùng hàm gộp.** Muốn biết **ai** có lương cao nhất, nhiều người viết:

```sql
SELECT full_name, MAX(salary) FROM instructor;
```

```text
ERROR 1140 (42000): In aggregated query without GROUP BY, expression #1 of SELECT list contains nonaggregated column 'school.instructor.full_name'; this is incompatible with sql_mode=only_full_group_by
```

Hàm gộp biến 14 dòng thành **1 dòng**, còn `full_name` có 14 giá trị, MySQL không biết lấy tên nào nên báo lỗi. Cách đúng là tìm lương lớn nhất bằng một **truy vấn con** rồi so sánh:

```sql
SELECT full_name, salary
FROM instructor
WHERE salary = (SELECT MAX(salary) FROM instructor);
```

**Kết quả:**

```text
+---------------+-------------+
| full_name     | salary      |
+---------------+-------------+
| Lý Thanh Tùng | 33000000.00 |
+---------------+-------------+
1 row in set
```

**Lỗi 2: dùng hàm gộp trong `WHERE`.**

```sql
SELECT full_name FROM instructor WHERE salary > AVG(salary);
```

```text
ERROR 1111 (HY000): Invalid use of group function
```

`WHERE` xét **từng dòng một**, lúc đó chưa có "trung bình" để so sánh. Cách đúng cũng là truy vấn con: `WHERE salary > (SELECT AVG(salary) FROM instructor)`.

> [!NOTE]
> Muốn tính hàm gộp **theo từng nhóm** (lương trung bình của **mỗi khoa**, số môn của **mỗi giảng viên**) cần mệnh đề `GROUP BY` và lọc nhóm bằng `HAVING`, học ở [bài 4](./04-sorting-and-grouping.md#3-gom-nhóm-với-group-by).

---

## 6. Toán tử LIKE

### 6.1. Cú pháp

`LIKE` dùng trong `WHERE` để **tìm kiếm theo mẫu** (pattern) trong một cột chuỗi:

```sql
SELECT column1, column2, ...
FROM table_name
WHERE columnN LIKE pattern;
```

| Ký tự đại diện | Ý nghĩa | Ví dụ | Khớp với |
| :---: | :--- | :--- | :--- |
| `%` | **0, 1 hoặc nhiều** ký tự bất kỳ | `'A%'` | `A`, `An`, `Angel` |
| `_` | **Đúng 1** ký tự bất kỳ | `'_a%'` | `Hanson`, `Mart 24` |

![Cách % và _ khớp với từng ký tự](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/02-like.png)

### 6.2. Dấu phần trăm %

```sql
-- Tên bắt đầu bằng 'A'
SELECT customer_name FROM customers WHERE customer_name LIKE 'A%';
```

**Kết quả:**

```text
+--------------------------+
| customer_name            |
+--------------------------+
| Alfreds Futterkiste      |
| Ana Trujillo Emparedados |
| Antonio Moreno Taquería  |
| Around the Horn          |
| Angel                    |
+--------------------------+
5 rows in set
```

```sql
-- Tên kết thúc bằng 'er'
SELECT customer_name FROM customers WHERE customer_name LIKE '%er';

-- Tên chứa chuỗi 'mar' ở bất kỳ vị trí nào
SELECT customer_name FROM customers WHERE customer_name LIKE '%mar%';
```

**Kết quả:**

```text
+---------------+
| customer_name |
+---------------+
| Island Trader |
+---------------+
+-------------------+
| customer_name     |
+-------------------+
| Mart 24           |
| Mary Johnson Shop |
+-------------------+
```

`'%mar%'` khớp cả `Mart` và `Mary` dù viết hoa chữ `M`, vì so sánh **không phân biệt hoa thường** (xem mục 6.5).

### 6.3. Dấu gạch dưới _

```sql
-- Ký tự thứ hai là 'a'
SELECT customer_name FROM customers WHERE customer_name LIKE '_a%';
```

**Kết quả:**

```text
+-------------------+
| customer_name     |
+-------------------+
| Gameland          |
| Hanson Trading    |
| Mart 24           |
| Mary Johnson Shop |
+-------------------+
4 rows in set
```

```sql
-- Đúng 5 ký tự (5 dấu gạch dưới)
SELECT customer_name FROM customers WHERE customer_name LIKE '_____';

-- Ký tự thứ 3 là 'r' và ký tự thứ 5 là 'n'
SELECT customer_name FROM customers WHERE customer_name LIKE '__r_n%';
```

**Kết quả:**

```text
+---------------+
| customer_name |
+---------------+
| Angel         |
+---------------+
+---------------+
| customer_name |
+---------------+
| Doran Books   |
+---------------+
```

Ví dụ thực tế: mã môn dạng `IT`, một chữ số bất kỳ, `00`, một chữ số bất kỳ:

```sql
SELECT code, name FROM course WHERE code LIKE 'IT_00_';
```

**Kết quả:**

```text
+--------+--------------------------------+
| code   | name                           |
+--------+--------------------------------+
| IT1001 | Nhập môn lập trình             |
| IT1002 | Cấu trúc dữ liệu và giải thuật |
| IT2001 | Cơ sở dữ liệu                  |
| IT2002 | Lập trình hướng đối tượng      |
+--------+--------------------------------+
4 rows in set
```

**Cách đếm:** mỗi `_` đứng thay cho **đúng một** ký tự, không hơn không kém. `_a%` đọc là "một ký tự bất kỳ, rồi chữ a, rồi gì cũng được". `__r_n%` là "hai ký tự bất kỳ, chữ r, một ký tự bất kỳ, chữ n, rồi gì cũng được", khớp với `Doran Books`: `Do` + `r` + `a` + `n`. Còn `%` thì thay cho **bao nhiêu** ký tự cũng được, kể cả không có ký tự nào.

### 6.4. Kết hợp nhiều ký tự đại diện, NOT LIKE

| Mẫu | Ý nghĩa | Kết quả |
| :--- | :--- | :--- |
| `LIKE 'Ang%'` | 3 ký tự đầu là `Ang` | `Angel` |
| `LIKE '___son%'` | 3 ký tự bất kỳ, sau đó là `son` | `Hanson Trading` |
| `LIKE '_A_e%'` | Ký tự thứ 2 là `a`, thứ 4 là `e` | `Gameland` |
| `NOT LIKE '%a%'` | Tên **không chứa** chữ `a` | `John Smith Ltd`, `K2 Outdoor` |

> [!NOTE]
> Với `NOT LIKE '%a%'`, khách hàng `Phở Hà Nội` **cũng bị loại** dù không có chữ `a` thường, vì chữ `à` được coi là bằng `a` (xem mục 6.5).

### 6.5. Không phân biệt hoa thường, không phân biệt dấu

Với collation `utf8mb4_unicode_ci` (hay `utf8mb4_0900_ai_ci` mặc định của MySQL 8), `LIKE` **không phân biệt hoa thường** và **không phân biệt dấu tiếng Việt**:

```sql
SELECT customer_name FROM customers WHERE customer_name LIKE 'pho%';
SELECT full_name FROM instructor WHERE full_name LIKE 'nguyen%';
SELECT full_name FROM instructor WHERE full_name LIKE '%Thị%';
```

**Kết quả:**

```text
+---------------+
| customer_name |
+---------------+
| Phở Hà Nội    |
+---------------+
+---------------+
| full_name     |
+---------------+
| Nguyễn Văn An |
+---------------+
+---------------+
| full_name     |
+---------------+
| Trần Thị Bình |
| Vũ Thị Phương |
| Mai Thị Hoa   |
+---------------+
```

Gõ `nguyen` không dấu vẫn tìm ra `Nguyễn Văn An`, rất tiện cho ô tìm kiếm. Mặt trái là không phân biệt được `Lê` với `Le` hay `Hà` với `Hạ`, muốn phân biệt phải dùng collation khác (ví dụ `utf8mb4_bin`).

### 6.6. Tìm chính ký tự % hoặc _

Muốn tìm dấu `%` hoặc `_` thật sự trong chuỗi, đặt dấu `\` phía trước (**escape**), hoặc tự chọn ký tự escape bằng `ESCAPE`:

```sql
SELECT 'Giảm 50%' LIKE '%50\%' AS has_percent,
       'Giảm 500' LIKE '%50\%' AS missing,
       'Giảm 500' LIKE '%50%' AS without_escape;

SELECT 'Giảm 50%' LIKE '%50!%' ESCAPE '!' AS custom_escape;
```

**Kết quả:**

```text
+-------------+---------+----------------+
| has_percent | missing | without_escape |
+-------------+---------+----------------+
|           1 |       0 |              1 |
+-------------+---------+----------------+
+---------------+
| custom_escape |
+---------------+
|             1 |
+---------------+
```

`'%50%'` không escape thì `%` cuối là ký tự đại diện, nên `Giảm 500` cũng khớp.

### 6.7. Dấu ngoặc vuông [] không dùng được trong MySQL

Nhiều tài liệu trên mạng giới thiệu `[ ]` (một ký tự trong tập) và `[^ ]` (một ký tự không thuộc tập). Đây là cú pháp của **SQL Server**, MySQL **không hỗ trợ**. Trên MySQL, `[` và `]` trong `LIKE` chỉ là ký tự thường:

```sql
SELECT customer_name FROM customers WHERE customer_name LIKE '[ABC]%';
```

```text
Empty set
```

MySQL hiểu câu trên là "tên bắt đầu bằng 5 ký tự `[ABC]`", không ai có tên như vậy. Trên MySQL, các mẫu này viết bằng **`REGEXP`** (mục 7):

| Ý nghĩa | SQL Server: `LIKE` | MySQL: `REGEXP` | Kết quả trên dữ liệu mẫu |
| :--- | :--- | :--- | :--- |
| Bắt đầu bằng A, B hoặc C | `LIKE '[ABC]%'` | `REGEXP '^[ABC]'` | 8 khách hàng |
| Bắt đầu bằng chữ từ A đến F | `LIKE '[A-F]%'` | `REGEXP '^[A-F]'` | 9 khách hàng |
| Ký tự thứ 2 là số | `LIKE '_[0-9]%'` | `REGEXP '^.[0-9]'` | `K2 Outdoor` |
| Ký tự cuối là số chẵn | `LIKE '%[02468]'` | `REGEXP '[02468]$'` | `Mart 24` |
| Không bắt đầu bằng A, B, C | `LIKE '[^ABC]%'` | `REGEXP '^[^ABC]'` | 9 khách hàng |
| Không kết thúc bằng số | `LIKE '%[^0-9]'` | `REGEXP '[^0-9]$'` | 16 khách hàng |

---

## 7. Biểu thức chính quy REGEXP

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. REGEXP là gì?

**REGEXP** (Regular Expression, biểu thức chính quy) **mạnh hơn `LIKE`**, cho phép tìm kiếm và đối sánh chuỗi phức tạp. Đổi lại, biểu thức chính quy thường **chậm hơn** `LIKE` với mẫu đơn giản.

```sql
-- REGEXP (hoặc tên khác RLIKE) để tìm chuỗi khớp mẫu
SELECT * FROM customers WHERE customer_name REGEXP 'pattern';

-- NOT REGEXP để tìm chuỗi không khớp mẫu
SELECT * FROM customers WHERE customer_name NOT REGEXP 'pattern';
```

> [!IMPORTANT]
> **Khác biệt lớn nhất với `LIKE`:** `LIKE` khớp với **toàn bộ chuỗi** (vì vậy phải viết `'%John%'` để tìm "chứa John"). `REGEXP` khớp với **một phần bất kỳ** của chuỗi (viết `'John'` là đủ), muốn neo vào đầu hay cuối chuỗi thì dùng `^` và `$`.

### 7.2. Các ký hiệu thường dùng

![Chuỗi John Smith Ltd được tách từng ký tự, dấu mũ ở đầu và dấu đô la ở cuối, bốn mẫu REGEXP với kết quả khớp hoặc không khớp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/02-regexp-anchors.png)

| Ký hiệu | Ý nghĩa | Ví dụ | Khớp |
| :---: | :--- | :--- | :--- |
| `^` | Đầu chuỗi | `'^A'` | Bắt đầu bằng A |
| `$` | Cuối chuỗi | `'Ltd$'` | Kết thúc bằng Ltd |
| `.` | Một ký tự bất kỳ (giống `_` của `LIKE`) | `'^.[0-9]'` | Ký tự thứ 2 là số |
| `\|` | Hoặc | `'John\|Mary'` | Chứa John hoặc Mary |
| `[abc]` | Một ký tự trong tập | `'^[ABC]'` | Bắt đầu bằng A, B hoặc C |
| `[a-z]` | Một ký tự trong khoảng | `'[0-9]'` | Có chữ số |
| `[^abc]` | Một ký tự **không** thuộc tập | `'[^0-9]$'` | Cuối không phải số |
| `*` | Lặp 0 lần trở lên | `'ab*c'` | `ac`, `abc`, `abbc` |
| `+` | Lặp 1 lần trở lên | `'[0-9]+'` | Một hoặc nhiều chữ số |
| `?` | 0 hoặc 1 lần | `'colou?r'` | `color`, `colour` |
| `{n}`, `{n,}`, `{n,m}` | Lặp đúng n lần, ít nhất n lần, từ n đến m lần | `'[0-9]{4}'` | Đúng 4 chữ số |

### 7.3. Các mẫu hay dùng

```sql
-- Chứa từ 'John'
SELECT customer_name FROM customers WHERE customer_name REGEXP 'John';

-- Chứa 'Mary' hoặc 'Angel'
SELECT customer_name FROM customers WHERE customer_name REGEXP 'Mary|Angel';
```

**Kết quả:**

```text
+-------------------+
| customer_name     |
+-------------------+
| John Smith Ltd    |
| Mary Johnson Shop |
+-------------------+
+-------------------+
| customer_name     |
+-------------------+
| Mary Johnson Shop |
| Angel             |
+-------------------+
```

`'John'` khớp cả `Mary Johnson Shop` vì chuỗi có chứa `John` bên trong `Johnson`. Câu `REGEXP 'John|Mary'` cũng cho ra đúng hai khách hàng này.

```sql
-- Bắt đầu bằng 'A' (giống LIKE 'A%', ra 5 khách hàng như mục 6.2)
SELECT customer_name FROM customers WHERE customer_name REGEXP '^A';

-- Kết thúc bằng 'Ltd'
SELECT customer_name FROM customers WHERE customer_name REGEXP 'Ltd$';
```

**Kết quả của câu thứ hai:**

```text
+----------------+
| customer_name  |
+----------------+
| John Smith Ltd |
+----------------+
```

Các mẫu thay thế cho `[ ]` của `LIKE`:

```sql
SELECT customer_name FROM customers WHERE customer_name REGEXP '^[ABC]';
SELECT customer_name FROM customers WHERE customer_name REGEXP '^.[0-9]';
SELECT customer_name FROM customers WHERE customer_name REGEXP '[02468]$';
```

**Kết quả:**

```text
+--------------------------+
| customer_name            |
+--------------------------+
| Alfreds Futterkiste      |
| Ana Trujillo Emparedados |
| Antonio Moreno Taquería  |
| Around the Horn          |
| Berglunds snabbköp       |
| Blauer See Delikatessen  |
| Bon app                  |
| Angel                    |
+--------------------------+
+---------------+
| customer_name |
+---------------+
| K2 Outdoor    |
+---------------+
+---------------+
| customer_name |
+---------------+
| Mart 24       |
+---------------+
```

`Mart 24` kết thúc bằng `4` (số chẵn) nên khớp `[02468]$`, một tên kết thúc bằng `7` thì không khớp.

### 7.4. Các mẫu thực tế: email và ngày

**Tìm email hợp lệ** (định dạng đơn giản: phần tên, `@`, tên miền, dấu chấm, đuôi ít nhất 2 chữ cái):

```sql
SELECT customer_name, email
FROM customers
WHERE email NOT REGEXP '^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$';
```

**Kết quả** (các email **không** hợp lệ):

```text
+--------------------+---------------------+
| customer_name      | email               |
+--------------------+---------------------+
| Berglunds snabbköp | christina@berglunds |
| Phở Hà Nội         | pho.hanoi@gmail     |
+--------------------+---------------------+
2 rows in set
```

Đổi `NOT REGEXP` thành `REGEXP` thì ra 13 khách hàng có email hợp lệ. Hai khách hàng có email `NULL` không xuất hiện ở cả hai câu (so khớp với `NULL` cho ra `NULL`).

**Phân tích mẫu email:**

| Phần | Ý nghĩa |
| :--- | :--- |
| `^[a-zA-Z0-9._%+-]+` | Từ đầu chuỗi, một hoặc nhiều chữ, số, hoặc `. _ % + -` |
| `@` | Đúng một ký tự `@` |
| `[a-zA-Z0-9.-]+` | Tên miền: chữ, số, dấu chấm, gạch ngang |
| `\\.` | Một **dấu chấm thật** (dấu `.` đứng riêng nghĩa là "ký tự bất kỳ" nên phải escape, trong chuỗi SQL viết `\\.`) |
| `[a-zA-Z]{2,}$` | Đuôi ít nhất 2 chữ cái, rồi hết chuỗi |

**Kiểm tra định dạng ngày `YYYY-MM-DD`:**

```sql
SELECT '1996-07-04' REGEXP '^[0-9]{4}-[0-9]{2}-[0-9]{2}$' AS good_format,
       '04/07/1996' REGEXP '^[0-9]{4}-[0-9]{2}-[0-9]{2}$' AS bad_format,
       '1996-7-4'   REGEXP '^[0-9]{4}-[0-9]{2}-[0-9]{2}$' AS missing_digit;
```

**Kết quả:**

```text
+-------------+------------+---------------+
| good_format | bad_format | missing_digit |
+-------------+------------+---------------+
|           1 |          0 |             0 |
+-------------+------------+---------------+
```

> [!NOTE]
> Mẫu này chỉ có ý nghĩa với cột **kiểu chuỗi** chứa ngày (ví dụ dữ liệu nhập từ file Excel chưa chuẩn hóa). Với cột kiểu `DATE`, `DATETIME` thì MySQL đã đảm bảo đúng định dạng, không cần kiểm tra.

### 7.5. Một số lưu ý và hàm REGEXP khác

```sql
SELECT 'Mary' REGEXP 'mary' AS default_match,
       REGEXP_LIKE('Mary', 'mary', 'c') AS case_sensitive;

SELECT REGEXP_REPLACE('0901-234-567', '[^0-9]', '') AS digits_only;

SELECT code FROM course WHERE code REGEXP '^IT[0-9]{4}$';
```

**Kết quả:**

```text
+---------------+----------------+
| default_match | case_sensitive |
+---------------+----------------+
|             1 |              0 |
+---------------+----------------+
+-------------+
| digits_only |
+-------------+
|  0901234567 |
+-------------+
+--------+
| code   |
+--------+
| IT1001 |
| IT1002 |
| IT2001 |
| IT2002 |
+--------+
```

- `REGEXP` cũng **không phân biệt hoa thường** theo collation của cột. Muốn phân biệt, dùng hàm `REGEXP_LIKE(chuỗi, mẫu, 'c')`, chữ `c` là case-sensitive.
- `REGEXP_REPLACE` (MySQL 8) thay các đoạn khớp mẫu, ví dụ bỏ mọi ký tự không phải số để chuẩn hóa số điện thoại.
- `'^IT[0-9]{4}$'` kiểm tra mã môn đúng dạng `IT` + 4 chữ số.

| Tiêu chí | `LIKE` | `REGEXP` |
| :--- | :--- | :--- |
| Khớp | Toàn bộ chuỗi | Một phần chuỗi, neo bằng `^`, `$` |
| Ký tự đại diện | Chỉ `%` và `_` | Tập ký tự, lặp, hoặc, nhóm... |
| Tốc độ | Nhanh, `LIKE 'abc%'` dùng được chỉ mục | Chậm hơn, không dùng được chỉ mục |
| Dùng khi | Tìm đầu, cuối, chứa chuỗi | Kiểm tra định dạng phức tạp (email, số điện thoại, mã) |

---

## 8. Toán tử IN

### 8.1. Cú pháp

`IN` cho phép chỉ định **nhiều giá trị** trong `WHERE`, là **cách viết tắt của nhiều điều kiện `OR`**:

```sql
SELECT column_name(s)
FROM table_name
WHERE column_name IN (value1, value2, ...);
```

```mermaid
flowchart LR
    A["country IN ('Germany', 'France', 'UK')"] -- "tương đương" --> B["country = 'Germany'<br/>OR country = 'France'<br/>OR country = 'UK'"]
```

```sql
SELECT customer_name, country
FROM customers
WHERE country IN ('Germany', 'France', 'UK');
```

**Kết quả:**

```text
+-------------------------+---------+
| customer_name           | country |
+-------------------------+---------+
| Alfreds Futterkiste     | Germany |
| Around the Horn         | UK      |
| Blauer See Delikatessen | Germany |
| Bon app                 | France  |
| Gameland                | France  |
| Island Trader           | UK      |
| John Smith Ltd          | UK      |
+-------------------------+---------+
7 rows in set
```

![IN giữ lại những dòng có country nằm trong danh sách](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/02-in.png)

### 8.2. NOT IN

**Ví dụ:** khách hàng **không** đến từ Đức, Pháp, Anh.

```sql
SELECT customer_name, country
FROM customers
WHERE country NOT IN ('Germany', 'France', 'UK');
```

**Kết quả:**

```text
+--------------------------+---------+
| customer_name            | country |
+--------------------------+---------+
| Ana Trujillo Emparedados | Mexico  |
| Antonio Moreno Taquería  | Mexico  |
| Berglunds snabbköp       | Sweden  |
| Doran Books              | Ireland |
| Hanson Trading           | USA     |
| K2 Outdoor               | Vietnam |
| Mart 24                  | Vietnam |
| Mary Johnson Shop        | USA     |
| Angel                    | USA     |
| Phở Hà Nội               | Vietnam |
+--------------------------+---------+
10 rows in set
```

7 + 10 = 17, đúng bằng tổng số khách hàng vì cột `country` không có `NULL`.

### 8.3. IN với truy vấn con

Danh sách trong `IN` có thể là **kết quả của một câu `SELECT` khác** (truy vấn con). Ví dụ: tìm tất cả khách hàng đến từ cùng quốc gia với một nhà cung cấp nào đó. Các quốc gia của nhà cung cấp là `UK`, `USA`, `Japan`, `Germany`, `Vietnam`:

```sql
SELECT customer_name, country
FROM customers
WHERE country IN (SELECT country FROM suppliers);
```

**Kết quả:**

```text
+-------------------------+---------+
| customer_name           | country |
+-------------------------+---------+
| Alfreds Futterkiste     | Germany |
| Around the Horn         | UK      |
| Blauer See Delikatessen | Germany |
| Hanson Trading          | USA     |
| Island Trader           | UK      |
| John Smith Ltd          | UK      |
| K2 Outdoor              | Vietnam |
| Mart 24                 | Vietnam |
| Mary Johnson Shop       | USA     |
| Angel                   | USA     |
| Phở Hà Nội              | Vietnam |
+-------------------------+---------+
11 rows in set
```

Về mặt ý nghĩa, truy vấn con trong ngoặc cho ra danh sách quốc gia, rồi danh sách đó được dùng cho `IN`. Một ví dụ hay dùng khác: giảng viên **chưa được phân công** dạy môn nào.

```sql
SELECT full_name
FROM instructor
WHERE id NOT IN (SELECT instructor_id FROM teaches);
```

**Kết quả:**

```text
+---------------+
| full_name     |
+---------------+
| Hoàng Ngọc Em |
| Ngô Lan Hương |
| Mai Thị Hoa   |
| Phan Văn Khoa |
+---------------+
4 rows in set
```

Đổi `NOT IN` thành `IN` thì ra 10 giảng viên đã được phân công.

### 8.4. Bẫy NOT IN khi danh sách có NULL

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```sql
SELECT 3 IN (1, 2, 3), 4 IN (1, 2, 3), 4 IN (1, 2, NULL), 4 NOT IN (1, 2, NULL);
```

**Kết quả:**

```text
+----------------+----------------+-------------------+-----------------------+
| 3 IN (1, 2, 3) | 4 IN (1, 2, 3) | 4 IN (1, 2, NULL) | 4 NOT IN (1, 2, NULL) |
+----------------+----------------+-------------------+-----------------------+
|              1 |              0 | NULL              | NULL                  |
+----------------+----------------+-------------------+-----------------------+
```

`4 NOT IN (1, 2, NULL)` nghĩa là `4 <> 1 AND 4 <> 2 AND 4 <> NULL` = `TRUE AND TRUE AND NULL` = **`NULL`**, nên dòng bị loại. Hậu quả: **chỉ cần danh sách có một `NULL`, `NOT IN` trả về rỗng**. Ví dụ tìm khách hàng chưa từng đặt hàng, sau khi lỡ có một đơn hàng không gắn khách hàng (`customer_id` là `NULL`):

```sql
INSERT INTO orders (customer_id, order_date) VALUES (NULL, '2024-12-20 10:00:00');

SELECT customer_name FROM customers
WHERE id NOT IN (SELECT customer_id FROM orders);
```

```text
Empty set
```

Trước khi thêm đơn hàng đó, câu trên trả về 11 khách hàng. Cách sửa là loại `NULL` khỏi truy vấn con:

```sql
SELECT customer_name FROM customers
WHERE id NOT IN (SELECT customer_id FROM orders WHERE customer_id IS NOT NULL);
```

Câu này trả về lại đúng **11 khách hàng** chưa đặt hàng. Xóa đơn hàng thử nghiệm trước khi sang mục 9: `DELETE FROM orders WHERE customer_id IS NULL;`.

> [!CAUTION]
> Đây là câu hỏi phỏng vấn SQL kinh điển. Khi dùng `NOT IN (truy vấn con)`, luôn đảm bảo truy vấn con **không trả về `NULL`**, hoặc dùng `NOT EXISTS` (học ở [bài 3](./03-functions-and-set-operations.md#8-kiểm-tra-tồn-tại-với-exists)).

---

## 9. Toán tử BETWEEN

### 9.1. Cú pháp

`BETWEEN` chọn các giá trị **trong một khoảng**, giá trị có thể là **số, chuỗi hoặc ngày tháng**. Khoảng này **bao gồm cả hai đầu mút**:

```sql
SELECT column_name(s)
FROM table_name
WHERE column_name BETWEEN start_value AND end_value;
```

`price BETWEEN 10 AND 20` tương đương `price >= 10 AND price <= 20`.

```sql
SELECT product_name, price, category_id
FROM products
WHERE price BETWEEN 10 AND 20;
```

**Kết quả:**

```text
+-------------------+-------+-------------+
| product_name      | price | category_id |
+-------------------+-------+-------------+
| Chai              | 18.00 |           1 |
| Chang             | 19.00 |           1 |
| Aniseed Syrup     | 10.00 |           2 |
| Pavlova           | 17.45 |           3 |
| Gorgonzola        | 12.50 |           4 |
| Sữa tươi Vinamilk | 20.00 |           4 |
+-------------------+-------+-------------+
6 rows in set
```

![BETWEEN 10 AND 20 trên trục số, hai đầu mút được tính](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/02-between.png)

`Aniseed Syrup` (đúng 10) và `Sữa tươi Vinamilk` (đúng 20) **vẫn được lấy**. `Cranberry Sauce` có giá `NULL` không thuộc khoảng nào.

### 9.2. Kết hợp với điều kiện khác

```sql
SELECT product_name, price, category_id
FROM products
WHERE price BETWEEN 10 AND 20
  AND category_id NOT IN (1, 2, 3);
```

**Kết quả:**

```text
+-------------------+-------+-------------+
| product_name      | price | category_id |
+-------------------+-------+-------------+
| Gorgonzola        | 12.50 |           4 |
| Sữa tươi Vinamilk | 20.00 |           4 |
+-------------------+-------+-------------+
2 rows in set
```

> [!TIP]
> `AND` trong `BETWEEN 10 AND 20` là một phần của cú pháp `BETWEEN`, còn `AND` phía sau mới là toán tử logic. MySQL tự phân biệt được, nhưng khi đọc nên xuống dòng như trên cho rõ.

### 9.3. NOT BETWEEN và thứ tự hai đầu mút

```sql
SELECT product_name, price FROM products WHERE price NOT BETWEEN 10 AND 20;
SELECT product_name, price FROM products WHERE price BETWEEN 20 AND 10;
```

**Kết quả:**

```text
+-----------------+-------+
| product_name    | price |
+-----------------+-------+
| Cajun Seasoning | 22.00 |
| Queso Cabrales  | 21.00 |
| Tofu            | 23.25 |
| Ikura           | 31.00 |
| Konbu           |  6.00 |
+-----------------+-------+
5 rows in set
Empty set
```

- `NOT BETWEEN 10 AND 20` nghĩa là `price < 10 OR price > 20`.
- `BETWEEN 20 AND 10` (đầu nhỏ đặt sau) **luôn rỗng** vì không có số nào vừa `>= 20` vừa `<= 10`. Luôn viết giá trị nhỏ trước.

### 9.4. BETWEEN với ngày giờ: bẫy giờ cuối ngày

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Bảng `orders` có cột `order_date` kiểu `DATETIME`:

```text
+----+-------------+---------------------+
| id | customer_id | order_date          |
+----+-------------+---------------------+
|  1 |           1 | 1996-07-04 08:00:00 |
|  2 |           4 | 1996-07-16 10:30:00 |
|  3 |           9 | 1996-07-31 15:30:00 |
|  4 |           2 | 1996-08-01 09:00:00 |
|  5 |          12 | 1996-06-30 17:00:00 |
|  6 |          14 | 2024-12-15 20:15:00 |
+----+-------------+---------------------+
```

**Ví dụ:** lấy các đơn hàng trong tháng 7 năm 1996.

```sql
SELECT id, customer_id, order_date
FROM orders
WHERE order_date BETWEEN '1996-07-01' AND '1996-07-31';
```

**Kết quả:**

```text
+----+-------------+---------------------+
| id | customer_id | order_date          |
+----+-------------+---------------------+
|  1 |           1 | 1996-07-04 08:00:00 |
|  2 |           4 | 1996-07-16 10:30:00 |
+----+-------------+---------------------+
2 rows in set
```

**Thiếu đơn số 3** đặt lúc `1996-07-31 15:30:00`! Với cột `DATETIME`, `'1996-07-31'` được hiểu là `'1996-07-31 00:00:00'`, mọi đơn hàng sau 0 giờ ngày 31 đều nằm ngoài khoảng. Hai cách viết đúng:

```sql
-- Cách 1 (nên dùng): từ đầu ngày 1 tới trước đầu tháng sau
SELECT id, customer_id, order_date
FROM orders
WHERE order_date >= '1996-07-01' AND order_date < '1996-08-01';

-- Cách 2: so sánh phần ngày
SELECT id, customer_id, order_date
FROM orders
WHERE DATE(order_date) BETWEEN '1996-07-01' AND '1996-07-31';
```

Cả hai đều trả về **3 đơn hàng** (số 1, 2, 3). Cách 1 tốt hơn vì không bọc cột trong hàm, MySQL vẫn dùng được chỉ mục trên `order_date`.

> [!CAUTION]
> Với cột **`DATE`** thì `BETWEEN '1996-07-01' AND '1996-07-31'` đúng. Với cột **`DATETIME`, `TIMESTAMP`** thì phải dùng `>= ngày đầu AND < ngày sau ngày cuối`. Lỗi này rất hay gặp trong báo cáo doanh thu theo tháng.

### 9.5. BETWEEN với chuỗi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

```sql
SELECT product_name FROM products WHERE product_name BETWEEN 'C' AND 'K';
```

**Kết quả:**

```text
+-----------------+
| product_name    |
+-----------------+
| Chai            |
| Chang           |
| Cajun Seasoning |
| Gorgonzola      |
| Ikura           |
| Cranberry Sauce |
+-----------------+
6 rows in set
```

`Konbu` **không** được lấy dù bắt đầu bằng `K`: theo thứ tự từ điển `'Konbu'` lớn hơn `'K'` (dài hơn), nên nằm ngoài khoảng. Muốn lấy mọi tên bắt đầu từ C đến K thì viết `product_name >= 'C' AND product_name < 'L'`.

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả | Cách đúng |
| :---: | :--- | :--- | :--- |
| 1 | `UPDATE`, `DELETE` quên `WHERE` | Sửa hoặc xóa **mọi dòng** | Chạy `SELECT` với cùng điều kiện trước, bật safe update mode |
| 2 | Gặp `Error 1175` trong Workbench và nghĩ câu lệnh sai | Không chạy được `UPDATE`, `DELETE` | Do safe update mode, dùng khóa chính trong `WHERE` hoặc tắt tạm `SQL_SAFE_UPDATES` |
| 3 | Xóa dòng cha còn dòng con tham chiếu | `ERROR 1451` | Xóa dòng con trước, hoặc khai báo `ON DELETE CASCADE` / `SET NULL` |
| 4 | Dùng `ON DELETE CASCADE` bừa bãi | Xóa một dòng kéo theo xóa dữ liệu ở nhiều bảng | Chỉ dùng khi dòng con vô nghĩa khi mất dòng cha |
| 5 | Thêm ràng buộc khi dữ liệu cũ đã vi phạm | `ALTER TABLE` thất bại (`1062`, `3819`, `1452`) | Dọn dữ liệu vi phạm trước |
| 6 | Không đặt tên ràng buộc | Khó đọc lỗi, khó xóa ràng buộc | `ADD CONSTRAINT <tên> ...` |
| 7 | Nghĩ `CHECK` chặn được `NULL` | Giá trị `NULL` vẫn qua `CHECK` | Kết hợp `NOT NULL` hoặc `CHECK (cột IS NOT NULL AND ...)` |
| 8 | `INSERT INTO a SELECT * FROM b` khi hai bảng khác cấu trúc | `ERROR 1136` | Ghi rõ danh sách cột ở cả hai bên |
| 9 | Viết `WHERE cột = NULL` | Luôn rỗng | `WHERE cột IS NULL` |
| 10 | Quên `NULL` khi tính toán | `salary * 12` ra `NULL` | `COALESCE(salary, 0) * 12` |
| 11 | Nghĩ `AVG` chia cho mọi dòng | Sai khi cột có `NULL` | `AVG` bỏ qua `NULL`, cần thì dùng `AVG(COALESCE(cột, 0))` |
| 12 | `SELECT full_name, MAX(salary) FROM ...` | `ERROR 1140` | Dùng truy vấn con: `WHERE salary = (SELECT MAX(salary) ...)` |
| 13 | Dùng hàm gộp trong `WHERE` | `ERROR 1111: Invalid use of group function` | Dùng truy vấn con, hoặc `HAVING` khi có `GROUP BY` |
| 14 | Viết `COUNT (*)` có khoảng trắng | `ERROR 1064` | Viết liền `COUNT(*)` |
| 15 | Dùng `LIKE '[ABC]%'` trên MySQL | Không báo lỗi nhưng luôn rỗng | `REGEXP '^[ABC]'` |
| 16 | Quên `%` trong `LIKE`: `LIKE 'John'` | Chỉ khớp chuỗi đúng bằng `John` | `LIKE '%John%'` để tìm "chứa" |
| 17 | Tìm ký tự `%`, `_` thật bằng `LIKE '%50%'` | Khớp cả những chuỗi không có `%` | Escape: `LIKE '%50\%'` |
| 18 | `NOT IN (truy vấn con)` mà truy vấn con có `NULL` | Luôn rỗng | Lọc `WHERE cột IS NOT NULL` trong truy vấn con, hoặc dùng `NOT EXISTS` |
| 19 | `BETWEEN '...-01' AND '...-31'` trên cột `DATETIME` | Bỏ sót dữ liệu ngày cuối sau 0 giờ | `>= ngày đầu AND < ngày đầu kỳ sau` |
| 20 | Viết `BETWEEN 20 AND 10` | Luôn rỗng | Giá trị nhỏ đặt trước |

---

## 11. Tổng hợp các câu lệnh

| Câu lệnh | Cú pháp | Công dụng |
| :--- | :--- | :--- |
| Thêm khóa chính | `ALTER TABLE r ADD PRIMARY KEY (A);` | Đặt `A` làm khóa chính |
| Xóa khóa chính | `ALTER TABLE r DROP PRIMARY KEY;` | |
| Thêm `UNIQUE` | `ALTER TABLE r ADD CONSTRAINT uc UNIQUE (A);` | Cấm trùng giá trị khác `NULL` |
| Thêm khóa ngoại | `ALTER TABLE r ADD CONSTRAINT fk FOREIGN KEY (A) REFERENCES s(B);` | |
| Xóa khóa ngoại | `ALTER TABLE r DROP FOREIGN KEY fk;` | |
| Đặt `DEFAULT` | `ALTER TABLE r ALTER A SET DEFAULT v;` | Giá trị mặc định khi không nhập |
| Xóa `DEFAULT` | `ALTER TABLE r ALTER A DROP DEFAULT;` | |
| Thêm `CHECK` | `ALTER TABLE r ADD CONSTRAINT chk CHECK (điều_kiện);` | Từ MySQL 8.0.16 |
| Xóa `CHECK` | `ALTER TABLE r DROP CHECK chk;` | |
| Tạo chỉ mục | `CREATE INDEX idx ON r (A);` | Tìm kiếm nhanh hơn |
| Xóa chỉ mục | `DROP INDEX idx ON r;` | |
| Sao chép dữ liệu | `INSERT INTO r2 (A, B) SELECT X, Y FROM r1 WHERE ...;` | |
| Sửa dữ liệu | `UPDATE r SET A = v, B = w WHERE ...;` | |
| Xóa dữ liệu | `DELETE FROM r WHERE ... [LIMIT n];` | |
| Xóa sạch bảng | `TRUNCATE TABLE r;` | Nhanh, đặt lại `AUTO_INCREMENT` |
| Kiểm tra `NULL` | `A IS NULL`, `A IS NOT NULL` | |
| Thay `NULL` | `IFNULL(A, v)`, `COALESCE(A, v, ...)` | |
| Hàm gộp | `MIN(A)`, `MAX(A)`, `SUM(A)`, `AVG(A)`, `COUNT(*)`, `COUNT(A)`, `COUNT(DISTINCT A)` | Nhiều giá trị thành một |
| Tìm theo mẫu | `A LIKE 'mẫu'` với `%`, `_` | |
| Biểu thức chính quy | `A REGEXP 'mẫu'`, `A NOT REGEXP 'mẫu'` | |
| Danh sách | `A IN (v1, v2, ...)`, `A IN (SELECT ...)` | Viết tắt của nhiều `OR` |
| Khoảng | `A BETWEEN x AND y` | Gồm cả hai đầu mút |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - Ràng buộc khai báo khi `CREATE TABLE` hoặc thêm sau bằng `ALTER TABLE`. **Vi phạm thì thao tác bị hủy**. Thêm ràng buộc vào bảng có dữ liệu thì dữ liệu cũ cũng phải thỏa.
> - `UNIQUE` cho phép **nhiều `NULL`**. `DEFAULT` chỉ dùng khi **không nhập** cột. `CHECK` (MySQL 8.0.16+) **cho qua `NULL`**. **Đặt tên** ràng buộc để dễ đọc lỗi và dễ xóa.
> - **Chỉ mục** giúp tìm nhanh (`EXPLAIN` để kiểm tra), đổi lại ghi chậm hơn và tốn chỗ.
> - `INSERT INTO ... SELECT` chép dữ liệu, số cột và kiểu phải khớp. `UPDATE ... SET ... WHERE` sửa, `DELETE FROM ... WHERE` xóa. **Không có `WHERE` là tác động cả bảng**.
> - Lỗi khóa ngoại: **`1452`** khi dòng con trỏ tới cha không tồn tại, **`1451`** khi xóa hay sửa dòng cha đang được tham chiếu. Chiến lược: **`RESTRICT`** (mặc định, chặn), **`CASCADE`** (xóa theo), **`SET NULL`** (gán `NULL`).
> - `NULL` là "không biết": phép toán với `NULL` ra `NULL`, kiểm tra bằng **`IS NULL`**, logic ba giá trị, `WHERE` chỉ giữ dòng **TRUE**.
> - Hàm gộp **bỏ qua `NULL`**: `COUNT(*)` đếm mọi dòng, `COUNT(cột)` đếm giá trị khác `NULL`, `COUNT(DISTINCT cột)` đếm giá trị khác nhau. Không trộn cột thường với hàm gộp khi không có `GROUP BY`.
> - `LIKE`: **`%`** là 0 hoặc nhiều ký tự, **`_`** là đúng 1 ký tự, **không phân biệt hoa thường và dấu** với collation `_ci`. **`[ ]` không dùng được trên MySQL**, thay bằng `REGEXP`.
> - `REGEXP` khớp **một phần chuỗi**, dùng `^`, `$`, `|`, `[...]`, `{n}`... mạnh hơn nhưng chậm hơn `LIKE`.
> - `IN` là viết tắt của nhiều `OR`, nhận cả truy vấn con. **`NOT IN` gặp `NULL` thì rỗng**.
> - `BETWEEN x AND y` **gồm cả hai đầu**. Với `DATETIME` dùng **`>= đầu AND < sau cuối`**.

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.
>
> Các ví dụ trong bài đã thêm và sửa dữ liệu, nên hãy chạy lại script của [bài 1, mục 2](./01-fundamentals.md#2-dữ-liệu-mẫu-dùng-trong-bài), rồi script ở [mục 1](#1-chuẩn-bị-dữ-liệu) của bài này trước khi làm để kết quả giống lời giải.

### 13.1. Dễ: NULL biến mất ở đâu?

Bảng `products` có 12 sản phẩm, trong đó `Cranberry Sauce` có giá `NULL`. Đoán kết quả của từng câu trước khi mở lời giải:

```sql
SELECT COUNT(*), COUNT(price) FROM products;
SELECT COUNT(*) FROM products WHERE price > 20;
SELECT COUNT(*) FROM products WHERE NOT (price > 20);
SELECT COUNT(*) FROM products WHERE price = NULL;
```

Câu 2 và câu 3 cộng lại có bằng 12 không?

<details>
<summary><b>Gợi ý</b></summary>

So sánh với `NULL` cho ra `UNKNOWN`, không phải `FALSE`. `NOT UNKNOWN` cũng vẫn là `UNKNOWN`, và `WHERE` chỉ giữ dòng nào là `TRUE`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
SELECT COUNT(*) AS all_rows, COUNT(price) AS with_price,
       SUM(price > 20) AS over_20, SUM(NOT (price > 20)) AS not_over_20, SUM(price = NULL) AS equals_null
FROM products;
```

**Kết quả:**

```text
+----------+------------+---------+-------------+-------------+
| all_rows | with_price | over_20 | not_over_20 | equals_null |
+----------+------------+---------+-------------+-------------+
|       12 |         11 |       4 |           7 | NULL        |
+----------+------------+---------+-------------+-------------+
1 row in set
```

4 cộng 7 là 11, thiếu đúng một sản phẩm: cái có giá `NULL` không thuộc nhóm nào. Câu 4 trả về 0 dòng (ở bảng trên hiện `NULL`, vì không có giá trị nào để cộng). Muốn tìm nó phải viết `price IS NULL`.

</details>

### 13.2. Vừa: Lọc khách hàng

Viết câu lệnh:

1. Khách ở Germany, France hoặc UK, có email.
2. Khách có email **không** kết thúc bằng một tên miền, tức là sau dấu `@` không có dấu chấm nào.
3. Đơn hàng đặt trong **cả** tháng 7 năm 1996, kể cả đơn vào chiều ngày 31.

<details>
<summary><b>Gợi ý</b></summary>

Câu 1 dùng `IN` và `IS NOT NULL`. Câu 2: email đúng có dạng `'%@%.%'`. Câu 3: `order_date` có cả giờ, nên `BETWEEN '1996-07-01' AND '1996-07-31'` sẽ bỏ sót.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
SELECT customer_name, country FROM customers
WHERE country IN ('Germany', 'France', 'UK') AND email IS NOT NULL;
```

**Kết quả:**

```text
+-------------------------+---------+
| customer_name           | country |
+-------------------------+---------+
| Alfreds Futterkiste     | Germany |
| Around the Horn         | UK      |
| Blauer See Delikatessen | Germany |
| Bon app                 | France  |
| Gameland                | France  |
| Island Trader           | UK      |
| John Smith Ltd          | UK      |
+-------------------------+---------+
7 rows in set
```

```sql
SELECT customer_name, email FROM customers
WHERE email NOT LIKE '%@%.%';
```

**Kết quả:**

```text
+--------------------+---------------------+
| customer_name      | email               |
+--------------------+---------------------+
| Berglunds snabbköp | christina@berglunds |
| Phở Hà Nội         | pho.hanoi@gmail     |
+--------------------+---------------------+
2 rows in set
```

```sql
SELECT id, order_date FROM orders
WHERE order_date >= '1996-07-01' AND order_date < '1996-08-01';
```

**Kết quả:**

```text
+----+---------------------+
| id | order_date          |
+----+---------------------+
|  1 | 1996-07-04 08:00:00 |
|  2 | 1996-07-16 10:30:00 |
|  3 | 1996-07-31 15:30:00 |
+----+---------------------+
3 rows in set
```

Ở câu 2, hai khách có email `NULL` không xuất hiện: `NULL NOT LIKE ...` cũng là `UNKNOWN`. Ở câu 3, cách viết "từ đầu tháng này tới **trước** đầu tháng sau" không cần nhớ tháng có 30 hay 31 ngày, và không bao giờ sót giờ cuối ngày.

</details>

### 13.3. Khó: Sửa dữ liệu mà không run tay

Cửa hàng tăng giá 10% cho các sản phẩm thuộc nhóm 4, nhưng muốn **xem trước** rồi mới quyết. Hãy viết quy trình an toàn: xem trước, sửa trong transaction, kiểm tra, rồi hoàn tác.

<details>
<summary><b>Gợi ý</b></summary>

Bước xem trước dùng đúng điều kiện `WHERE` của câu `UPDATE`. `START TRANSACTION` mở ra khoảng thời gian mà `ROLLBACK` còn cứu được.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
SELECT id, product_name, price, ROUND(price * 1.1, 2) AS new_price
FROM products
WHERE category_id = 4;
```

**Kết quả:**

```text
+----+-------------------+-------+-----------+
| id | product_name      | price | new_price |
+----+-------------------+-------+-----------+
|  6 | Queso Cabrales    | 21.00 |     23.10 |
|  7 | Gorgonzola        | 12.50 |     13.75 |
|  8 | Sữa tươi Vinamilk | 20.00 |     22.00 |
+----+-------------------+-------+-----------+
3 rows in set
```

Đúng những dòng cần sửa rồi mới chạy thật:

```sql
SET SQL_SAFE_UPDATES = 0;
START TRANSACTION;
UPDATE products SET price = ROUND(price * 1.1, 2) WHERE category_id = 4;
-- → 3 rows
SELECT product_name, price FROM products WHERE category_id = 4;
-- → (Queso Cabrales, 23.10); (Gorgonzola, 13.75); (Sữa tươi Vinamilk, 22.00)
ROLLBACK;
SELECT price FROM products WHERE product_name = 'Gorgonzola';
-- → 12.50
```

Số dòng mà `UPDATE` báo phải khớp với số dòng ở bước xem trước. Lệch là có vấn đề, `ROLLBACK` ngay. Dùng thói quen này thì cú trượt tay kinh điển "quên `WHERE`" không còn là thảm họa. Transaction được học kỹ ở [bài 8](./08-transactions.md).

</details>

---

## 14. Câu hỏi ôn tập

> Tự trả lời trước rồi bấm vào từng câu để xem đáp án.

### Ràng buộc

<details>
<summary><b>Câu 1:</b> Ràng buộc có thể được khai báo vào những thời điểm nào? Chuyện gì xảy ra khi một thao tác vi phạm ràng buộc?</summary>

Khai báo khi tạo bảng bằng `CREATE TABLE` hoặc thêm sau khi bảng đã tồn tại bằng `ALTER TABLE`. Khi thao tác dữ liệu vi phạm ràng buộc, thao tác đó bị hủy bỏ, MySQL báo lỗi và dữ liệu không thay đổi.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao <code>ALTER TABLE persons ADD PRIMARY KEY (id)</code> có thể thất bại trên một bảng đã có dữ liệu?</summary>

Vì MySQL kiểm tra toàn bộ dữ liệu hiện có. Nếu cột `id` đang có giá trị trùng hoặc `NULL` thì không thể làm khóa chính, câu lệnh báo `ERROR 1062`. Phải xử lý dữ liệu vi phạm trước rồi mới thêm được.

</details>

<details>
<summary><b>Câu 3:</b> <code>UNIQUE</code> khác <code>PRIMARY KEY</code> thế nào? Một cột <code>UNIQUE</code> có thể có hai dòng <code>NULL</code> không?</summary>

Cả hai cấm trùng giá trị, nhưng `PRIMARY KEY` không cho `NULL` và mỗi bảng chỉ có một, còn `UNIQUE` cho phép `NULL` và một bảng có nhiều `UNIQUE`. Hai dòng cùng `NULL` trong cột `UNIQUE` vẫn hợp lệ vì `NULL` không được coi là bằng nhau.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao nên đặt tên cho ràng buộc bằng <code>ADD CONSTRAINT</code>?</summary>

Tên ràng buộc xuất hiện trong thông báo lỗi nên dễ biết vi phạm ràng buộc nào (ví dụ `persons.uc_email`), và cần tên để xóa ràng buộc sau này (`DROP FOREIGN KEY fk_person_order`, `DROP CHECK chk_person_age`). Không đặt tên thì MySQL tự sinh tên khó nhớ như `person_orders_ibfk_1`.

</details>

<details>
<summary><b>Câu 5:</b> Cột <code>city</code> có <code>DEFAULT 'Sandnes'</code>. Thêm dòng không nhập <code>city</code> và thêm dòng ghi rõ <code>city = NULL</code> thì mỗi dòng có <code>city</code> là gì?</summary>

Dòng không nhập `city` nhận giá trị mặc định `Sandnes`. Dòng ghi rõ `NULL` nhận `NULL`, vì giá trị mặc định chỉ dùng khi không nhập cột đó.

</details>

<details>
<summary><b>Câu 6:</b> Có ràng buộc <code>CHECK (age &gt;= 18)</code>. Thêm dòng có <code>age</code> là <code>NULL</code> thì có bị chặn không?</summary>

Không. `NULL >= 18` cho ra `NULL`, và `CHECK` chỉ từ chối khi điều kiện là FALSE. Muốn bắt buộc có tuổi phải thêm `NOT NULL` hoặc viết `CHECK (age IS NOT NULL AND age >= 18)`. Lưu ý MySQL chỉ thực sự kiểm tra `CHECK` từ phiên bản 8.0.16.

</details>

<details>
<summary><b>Câu 7:</b> Chỉ mục (index) là gì? Có nên tạo chỉ mục cho mọi cột không?</summary>

Chỉ mục giống mục lục của sách, giúp MySQL tìm dòng thỏa điều kiện mà không phải đọc cả bảng. Không nên tạo cho mọi cột vì chỉ mục tốn dung lượng và làm `INSERT`, `UPDATE`, `DELETE` chậm hơn, chỉ tạo cho các cột hay dùng để lọc, nối bảng, sắp xếp. `EXPLAIN` cho biết câu truy vấn có dùng chỉ mục hay không.

</details>

### Thao tác dữ liệu

<details>
<summary><b>Câu 8:</b> <code>INSERT INTO ... SELECT</code> dùng để làm gì? Điều kiện để câu lệnh chạy được là gì?</summary>

Dùng để sao chép dữ liệu từ bảng này sang bảng khác (sao lưu, lưu trữ, chuyển dữ liệu). Số cột trong `SELECT` phải bằng số cột được chèn và kiểu dữ liệu phải tương thích. Nên ghi rõ danh sách cột ở cả hai bên, dùng `SELECT *` khi hai bảng khác cấu trúc sẽ báo `ERROR 1136`.

</details>

<details>
<summary><b>Câu 9:</b> Viết câu tăng lương thêm 50.000 cho các giảng viên có <code>id &gt; 10</code>. Chuyện gì xảy ra nếu quên <code>WHERE</code>?</summary>

`UPDATE instructor SET salary = salary + 50000 WHERE id > 10;`. Quên `WHERE` thì mọi giảng viên trong bảng đều được tăng lương.

</details>

<details>
<summary><b>Câu 10:</b> Lỗi <code>Error Code: 1175</code> trong MySQL Workbench là gì và xử lý thế nào?</summary>

Là lỗi của safe update mode: Workbench chặn `UPDATE`, `DELETE` mà `WHERE` không dùng cột có chỉ mục (như khóa chính) và không có `LIMIT`, để tránh sửa, xóa cả bảng. Xử lý bằng cách lọc theo khóa chính, hoặc tắt tạm bằng `SET SQL_SAFE_UPDATES = 0;` rồi bật lại sau khi chạy.

</details>

<details>
<summary><b>Câu 11:</b> Phân biệt lỗi <code>1452</code> và <code>1451</code>.</summary>

`1452 Cannot add or update a child row` xảy ra khi thêm hoặc sửa dòng **con** để trỏ tới dòng cha không tồn tại. `1451 Cannot delete or update a parent row` xảy ra khi xóa hoặc đổi khóa của dòng **cha** đang được dòng con tham chiếu.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao <code>DELETE FROM instructor WHERE id = 1</code> báo lỗi 1451? Làm sao để xóa được?</summary>

Vì bảng `teaches` có khóa ngoại tham chiếu `instructor.id` và đang có dòng của giảng viên 1, mặc định MySQL dùng `RESTRICT` nên không cho xóa dòng cha. Phải xóa dòng con trước (`DELETE FROM teaches WHERE instructor_id = 1;`) rồi mới xóa giảng viên, hoặc khai báo khóa ngoại với `ON DELETE CASCADE`.

</details>

<details>
<summary><b>Câu 13:</b> So sánh ba chiến lược <code>RESTRICT</code>, <code>CASCADE</code>, <code>SET NULL</code> khi xóa dòng cha.</summary>

`RESTRICT` (hay `NO ACTION`, mặc định) chặn lệnh xóa và báo lỗi. `CASCADE` xóa luôn các dòng con tham chiếu tới dòng cha. `SET NULL` giữ dòng con nhưng gán khóa ngoại thành `NULL`, cột khóa ngoại phải cho phép `NULL`.

</details>

<details>
<summary><b>Câu 14:</b> <code>DELETE FROM r</code>, <code>TRUNCATE TABLE r</code> và <code>DROP TABLE r</code> khác nhau thế nào?</summary>

`DELETE FROM r` xóa từng dòng (có thể kèm `WHERE`), giữ bảng và giữ bộ đếm `AUTO_INCREMENT`. `TRUNCATE` xóa mọi dòng nhanh hơn, giữ bảng, đặt lại `AUTO_INCREMENT` về 1, nhưng không dùng được với bảng đang được khóa ngoại tham chiếu (lỗi 1701). `DROP TABLE` xóa cả bảng lẫn dữ liệu.

</details>

<details>
<summary><b>Câu 15:</b> <code>DELETE FROM course WHERE credit &lt; 3 LIMIT 5</code> có ý nghĩa gì?</summary>

Xóa các môn có số tín chỉ nhỏ hơn 3, nhưng tối đa 5 dòng. `LIMIT` trong `DELETE` là cú pháp riêng của MySQL. Trên CSDL mẫu câu này vẫn báo lỗi 1451 vì các môn 2 tín chỉ đang được phân công trong `teaches`.

</details>

### NULL và hàm gộp

<details>
<summary><b>Câu 16:</b> <code>5 + NULL</code>, <code>NULL = NULL</code> và <code>CONCAT('An', NULL)</code> cho kết quả gì? Vì sao?</summary>

Cả ba đều ra `NULL`, vì `NULL` là giá trị không biết, mọi phép toán và so sánh với giá trị không biết đều cho kết quả không biết.

</details>

<details>
<summary><b>Câu 17:</b> Có 14 giảng viên, một người lương <code>NULL</code>, 3 người lương trên 30 triệu. <code>WHERE NOT (salary &gt; 30000000)</code> trả về bao nhiêu dòng?</summary>

10 dòng chứ không phải 11. Với người lương `NULL`, `salary > 30000000` là `NULL` và `NOT NULL` vẫn là `NULL`, nên dòng đó bị loại ở cả điều kiện lẫn phủ định của điều kiện.

</details>

<details>
<summary><b>Câu 18:</b> <code>IFNULL</code> và <code>COALESCE</code> khác nhau thế nào?</summary>

`IFNULL(a, b)` nhận đúng hai tham số, trả về `b` khi `a` là `NULL`, là hàm riêng của MySQL. `COALESCE(a, b, c, ...)` nhận nhiều tham số, trả về giá trị đầu tiên khác `NULL`, là hàm chuẩn SQL dùng được mọi hệ quản trị.

</details>

<details>
<summary><b>Câu 19:</b> Kể tên năm hàm gộp và cho biết điểm chung của chúng.</summary>

`AVG` (trung bình), `MIN` (nhỏ nhất), `MAX` (lớn nhất), `SUM` (tổng), `COUNT` (đếm). Điểm chung: hoạt động trên tập nhiều giá trị của một cột và trả về một giá trị, và đều bỏ qua `NULL` (trừ `COUNT(*)`).

</details>

<details>
<summary><b>Câu 20:</b> Phân biệt <code>COUNT(*)</code>, <code>COUNT(salary)</code> và <code>COUNT(DISTINCT dept_name)</code>.</summary>

`COUNT(*)` đếm mọi dòng kể cả dòng có `NULL` (14). `COUNT(salary)` chỉ đếm các dòng có `salary` khác `NULL` (13). `COUNT(DISTINCT dept_name)` đếm số giá trị khác nhau của `dept_name` (6 khoa).

</details>

<details>
<summary><b>Câu 21:</b> Cột <code>term</code> của <code>teaches</code> có 12 dòng với hai học kỳ. <code>COUNT(term)</code> và <code>COUNT(DISTINCT term)</code> cho kết quả gì?</summary>

`COUNT(term)` cho 12 (đếm mọi giá trị khác `NULL`), `COUNT(DISTINCT term)` cho 2 (số học kỳ khác nhau).

</details>

<details>
<summary><b>Câu 22:</b> Bảng có 14 giảng viên, một người lương <code>NULL</code>. <code>AVG(salary)</code> chia tổng cho 13 hay 14? Muốn chia cho 14 thì viết thế nào?</summary>

Chia cho 13 vì `AVG` bỏ qua `NULL`. Muốn coi người chưa có lương là 0 và chia cho 14 thì viết `AVG(COALESCE(salary, 0))`.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao <code>SELECT full_name, MAX(salary) FROM instructor</code> báo lỗi? Viết lại để tìm người có lương cao nhất.</summary>

Hàm gộp biến cả bảng thành một dòng, còn `full_name` có nhiều giá trị nên MySQL không biết lấy tên nào, báo `ERROR 1140` (chế độ `ONLY_FULL_GROUP_BY`). Viết lại: `SELECT full_name, salary FROM instructor WHERE salary = (SELECT MAX(salary) FROM instructor);`.

</details>

<details>
<summary><b>Câu 24:</b> Bạn A chạy <code>MAX(salary)</code> ra 33050000.00, bạn B chạy ra 33000000.00 trên cùng một script dữ liệu. Vì sao có thể khác nhau?</summary>

Vì bạn A đã chạy trước đó câu `UPDATE instructor SET salary = salary + 50000 WHERE id > 10`, lương của Lý Thanh Tùng (id 11) tăng từ 33 triệu lên 33,05 triệu. Kết quả của hàm gộp phụ thuộc vào dữ liệu tại thời điểm chạy.

</details>

### LIKE, REGEXP, IN, BETWEEN

<details>
<summary><b>Câu 25:</b> Ký tự đại diện <code>%</code> và <code>_</code> trong <code>LIKE</code> khác nhau thế nào? Viết mẫu tìm tên có ký tự thứ 2 là <code>a</code> và mẫu tìm tên có đúng 5 ký tự.</summary>

`%` đại diện cho 0, 1 hoặc nhiều ký tự bất kỳ, `_` đại diện cho đúng 1 ký tự bất kỳ. Ký tự thứ 2 là `a`: `LIKE '_a%'`. Đúng 5 ký tự: `LIKE '_____'` (5 dấu gạch dưới).

</details>

<details>
<summary><b>Câu 26:</b> <code>LIKE '[ABC]%'</code> có chạy đúng trên MySQL không? Viết lại thế nào?</summary>

Không. `[ ]` là cú pháp của SQL Server, trên MySQL dấu ngoặc vuông chỉ là ký tự thường nên câu lệnh không báo lỗi nhưng luôn trả về rỗng. Trên MySQL viết bằng biểu thức chính quy: `REGEXP '^[ABC]'`.

</details>

<details>
<summary><b>Câu 27:</b> <code>LIKE 'John'</code> và <code>REGEXP 'John'</code> khác nhau thế nào?</summary>

`LIKE` khớp với toàn bộ chuỗi nên `LIKE 'John'` chỉ khớp chuỗi đúng bằng `John`, muốn tìm "chứa John" phải viết `LIKE '%John%'`. `REGEXP` khớp với một phần chuỗi nên `REGEXP 'John'` đã khớp mọi chuỗi chứa `John`, kể cả `Mary Johnson Shop`. Muốn neo đầu, cuối chuỗi thì dùng `^`, `$`.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao tìm <code>LIKE 'nguyen%'</code> vẫn ra <code>Nguyễn Văn An</code>?</summary>

Vì collation của cột (`utf8mb4_unicode_ci` hay `utf8mb4_0900_ai_ci`) không phân biệt hoa thường và không phân biệt dấu, nên `nguyen` được coi là bằng `Nguyễn`.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao <code>WHERE id NOT IN (SELECT customer_id FROM orders)</code> trả về rỗng khi bảng <code>orders</code> có một dòng <code>customer_id</code> là <code>NULL</code>? Sửa thế nào?</summary>

`x NOT IN (a, b, NULL)` tương đương `x <> a AND x <> b AND x <> NULL`, vế cuối luôn là `NULL` nên cả điều kiện không bao giờ là TRUE, mọi dòng bị loại. Sửa bằng cách loại `NULL` trong truy vấn con: `SELECT customer_id FROM orders WHERE customer_id IS NOT NULL`, hoặc dùng `NOT EXISTS`.

</details>

<details>
<summary><b>Câu 30:</b> <code>BETWEEN</code> có lấy hai đầu mút không? Vì sao <code>order_date BETWEEN '1996-07-01' AND '1996-07-31'</code> bỏ sót đơn lúc <code>1996-07-31 15:30:00</code>?</summary>

Có, `BETWEEN x AND y` tương đương `>= x AND <= y`. Với cột `DATETIME`, `'1996-07-31'` được hiểu là `1996-07-31 00:00:00`, nên đơn hàng sau 0 giờ ngày 31 nằm ngoài khoảng. Cách đúng: `order_date >= '1996-07-01' AND order_date < '1996-08-01'`.

</details>

> [!TIP]
> **Muốn đi sâu hơn:** luyện với nhóm LeetCode [so khớp mẫu chữ](../leetcode/pattern-matching/1517-find-users-with-valid-e-mails.md) và [sửa và xóa dữ liệu](../leetcode/data-modification/0196-delete-duplicate-emails.md). Thêm xóa sửa với tài khoản không phải `root` ở bài [phân quyền và SQL injection](../administration/01-users-and-permissions.md), xóa nhầm thì đọc [sao lưu và khôi phục](../administration/02-backup-and-recovery.md).

---

| [« Bài 1: Làm quen với SQL](./01-fundamentals.md) | [Về đầu trang](#bài-2-thao-tác-và-lọc-dữ-liệu-data-manipulation) | [Bài 3: Hàm và phép toán tập hợp »](./03-functions-and-set-operations.md) |
| :--- | :---: | ---: |
