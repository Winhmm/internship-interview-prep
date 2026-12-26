# Bài 13: Viết chương trình ngay trong database (Stored Procedures, Functions, Triggers, Events)

> **Database · SQL · Bài 13/16**
>
> Database không chỉ nằm im chờ câu lệnh. Nó có thể chứa cả một thủ tục nhiều bước, tự làm thêm việc mỗi khi có dòng bị sửa, tự chạy lúc hai giờ sáng. Mạnh, nhưng giấu logic vào chỗ ít người nhìn tới. Bài này dạy cả cách dùng lẫn lúc **không** nên dùng.

**Sau bài này bạn sẽ nắm được:**

- [x] Viết stored procedure có tham số, rẽ nhánh, vòng lặp, xử lý lỗi
- [x] Viết function và biết nó khác procedure ở đâu
- [x] Dùng trigger để ghi lịch sử thay đổi, và những cái bẫy của nó
- [x] Hẹn giờ công việc bằng event
- [x] Quyết định đặt logic ở database hay ở ứng dụng

**Bản đồ bài học:**

```mermaid
mindmap
  root((Chương trình trong database))
    Procedure
      Tham số IN OUT
      IF và vòng lặp
      Xử lý lỗi
    Function
      Trả một giá trị
      Dùng trong SELECT
    Trigger
      BEFORE và AFTER
      OLD và NEW
      Ghi lịch sử
    Event
      Hẹn giờ
      Lặp lại
    Nên hay không
      Khó kiểm thử
      Ẩn khỏi mắt
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Gõ `DELIMITER //` thành thói quen. Chín phần mười lỗi đầu tiên của người mới là quên nó.
> 2. Khi dạy trigger, đừng nói trước. Tạo trigger, bảo lớp chạy một câu `UPDATE` bình thường, rồi hỏi: "vì sao bảng kia có thêm dòng?". Cảm giác **không biết vì sao** chính là nhược điểm lớn nhất của nó.
> 3. Đọc kỹ mục 7 trước khi mang vào dự án thật.

> [!NOTE]
> **Kiến thức cần có trước:** [Transaction](./08-transactions.md), [View](./12-views.md).
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuẩn bị dữ liệu](#1-chuẩn-bị-dữ-liệu)
2. [Stored procedure](#2-stored-procedure)
3. [Function](#3-function)
4. [Trigger](#4-trigger)
5. [Quản lý những thứ đã tạo](#5-quản-lý-những-thứ-đã-tạo)
6. [Event: hẹn giờ trong database](#6-event-hẹn-giờ-trong-database)
7. [Nên đặt logic ở database hay ở ứng dụng?](#7-nên-đặt-logic-ở-database-hay-ở-ứng-dụng)
8. [Những chi tiết hay bị hỏi](#8-những-chi-tiết-hay-bị-hỏi)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Chung cư nhà Hà có bốn thứ làm việc thay người.

**Tờ quy trình ở quầy bảo vệ**: "Khi có người chuyển đến: 1. ghi tên, 2. thu cọc, 3. đưa thẻ. Thiếu bước nào thì hủy hết." Bảo vệ nào trực cũng làm y như nhau. Muốn chạy quy trình thì phải có người **gọi**: "có khách chuyển đến, phòng 502".

**Cái máy tính tiền điện**: bỏ số ký vào, ra số tiền. Không ghi sổ, không thu tiền. Chỉ trả về **một con số**.

**Cảm biến ở cửa kho**: cửa mở là tự ghi giờ vào sổ. Không ai bấm gì cả. Có lần sổ đầy, cảm biến không ghi được, thế là cửa **cũng không mở được**. Người đứng ngoài đẩy mãi, không hiểu vì sao: chẳng ai nhớ là có cái cảm biến.

**Đèn hành lang** hẹn giờ: sáu giờ tối bật, sáu giờ sáng tắt.

![Tờ quy trình, máy tính tiền, cảm biến cửa, đèn hẹn giờ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/13-story.png)

Đối chiếu sang database:

- Tờ quy trình là **stored procedure**: phải gọi bằng `CALL`.
- Máy tính tiền là **function**: trả một giá trị, dùng được trong `SELECT`.
- Cảm biến là **trigger**: tự chạy khi có `INSERT`, `UPDATE`, `DELETE`. Hỏng thì chặn luôn việc chính.
- Đèn hẹn giờ là **event**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Stored procedure** | Nhóm câu lệnh có tên, lưu trong database, gọi bằng `CALL` | Tờ quy trình |
| **Function** | Tính và trả về một giá trị | Máy tính tiền điện |
| **Trigger** | Đoạn lệnh tự chạy khi dòng thay đổi | Cảm biến cửa |
| **Event** | Việc hẹn giờ trong database | Đèn hẹn giờ |
| **`DELIMITER`** | Đổi dấu kết thúc câu lệnh tạm thời | Quy ước "đọc tới chữ HẾT mới dừng" |
| **Handler** | Đoạn xử lý khi có lỗi | "Gặp sự cố thì làm thế này" |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4 | Viết được procedure và trigger đơn giản |
| **Lần hai** | 3, 5, 6 | Viết function, vòng lặp, việc hẹn giờ |
| **Khi ôn phỏng vấn** | 7, 8 | Trả lời "nên đặt logic ở đâu" và các câu hỏi khó |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuẩn bị dữ liệu

<details>
<summary><b>Bấm để mở script tạo dữ liệu</b> (chép toàn bộ và chạy một lần)</summary>

```sql
CREATE TABLE products (
    id INT PRIMARY KEY,
    name VARCHAR(30) NOT NULL,
    price INT NOT NULL,
    stock INT NOT NULL,
    CONSTRAINT chk_products_stock CHECK (stock >= 0)
);

CREATE TABLE sales (
    id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    total INT NOT NULL,
    CONSTRAINT fk_sales_product FOREIGN KEY (product_id) REFERENCES products (id)
);

CREATE TABLE price_history (
    id INT PRIMARY KEY AUTO_INCREMENT,
    product_id INT NOT NULL,
    old_price INT NOT NULL,
    new_price INT NOT NULL,
    changed_by VARCHAR(50) NOT NULL
);

INSERT INTO products VALUES (1, 'Bút bi', 5, 100), (2, 'Vở', 12, 40), (3, 'Cặp sách', 250, 3);
```

</details>

---

## 2. Stored procedure

### 2.1. Procedure đầu tiên

Bán hàng gồm hai việc: trừ kho, ghi đơn. Gói lại thành một:

```sql
DELIMITER //
CREATE PROCEDURE sell(IN p_product_id INT, IN p_quantity INT, OUT p_total INT)
BEGIN
    SELECT price * p_quantity INTO p_total FROM products WHERE id = p_product_id;

    UPDATE products SET stock = stock - p_quantity WHERE id = p_product_id;
    INSERT INTO sales (product_id, quantity, total) VALUES (p_product_id, p_quantity, p_total);
END //
DELIMITER ;

CALL sell(2, 3, @total);
SELECT @total, (SELECT stock FROM products WHERE id = 2) AS stock_left;
```

**Kết quả:**

```text
+--------+------------+
| @total | stock_left |
+--------+------------+
|     36 |         37 |
+--------+------------+
1 row in set
```

- **`DELIMITER //`**: bên trong procedure có nhiều dấu `;`. Nếu không đổi, chương trình gõ lệnh sẽ cắt ở dấu `;` **đầu tiên** và gửi đi một mẩu dở dang.
- `IN` là tham số đưa vào, `OUT` là kết quả trả ra. `@total` là biến của phiên kết nối.
- Đặt tiền tố `p_` cho tham số. Trùng tên cột (`WHERE id = id`) thì điều kiện luôn đúng, và bạn vừa sửa **cả bảng**.

### 2.2. Có lỗi thì hủy hết

Bán 10 cái cặp trong khi kho còn 3. Procedure ở trên dừng giữa chừng, nhưng nếu thứ tự hai câu đảo lại thì đơn đã được ghi. Thêm transaction và **handler**:

```sql
DROP PROCEDURE sell;

DELIMITER //
CREATE PROCEDURE sell(IN p_product_id INT, IN p_quantity INT)
BEGIN
    DECLARE v_price INT;
    DECLARE v_stock INT;

    DECLARE EXIT HANDLER FOR SQLEXCEPTION          -- có lỗi bất kỳ
    BEGIN
        ROLLBACK;
        RESIGNAL;                                  -- báo lại lỗi cho người gọi
    END;

    START TRANSACTION;

    SELECT price, stock INTO v_price, v_stock
    FROM products WHERE id = p_product_id FOR UPDATE;

    IF v_price IS NULL THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Không có sản phẩm này';
    ELSEIF v_stock < p_quantity THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Không đủ hàng trong kho';
    END IF;

    INSERT INTO sales (product_id, quantity, total) VALUES (p_product_id, p_quantity, v_price * p_quantity);
    UPDATE products SET stock = stock - p_quantity WHERE id = p_product_id;

    COMMIT;
END //
DELIMITER ;
```

```sql
CALL sell(3, 10);
```

**Lỗi:**

```text
ERROR 1644 (45000): Không đủ hàng trong kho
```

```sql
CALL sell(3, 2);

SELECT * FROM products WHERE id = 3;
```

**Kết quả:**

```text
+----+----------+-------+-------+
| id | name     | price | stock |
+----+----------+-------+-------+
|  3 | Cặp sách |   250 |     1 |
+----+----------+-------+-------+
1 row in set
```

| Viết | Nghĩa |
| :--- | :--- |
| `DECLARE v_x INT` | Khai báo biến. Phải nằm **đầu** khối `BEGIN` |
| `SELECT ... INTO v_x` | Lấy giá trị vào biến |
| `SIGNAL SQLSTATE '45000'` | Tự ném lỗi, `45000` dành cho lỗi của người viết |
| `RESIGNAL` | Ném lại lỗi vừa bắt |

> [!WARNING]
> **Bắt lỗi rồi im lặng là tệ nhất.** Handler chỉ có `ROLLBACK` mà không `RESIGNAL` thì `CALL` báo thành công, đơn hàng thì không có. Người gọi không bao giờ biết.

### 2.3. Vòng lặp

```sql
DELIMITER //
CREATE PROCEDURE add_test_products(IN p_count INT)
BEGIN
    DECLARE i INT DEFAULT 1;
    WHILE i <= p_count DO
        INSERT INTO products VALUES (100 + i, CONCAT('Thử ', i), i * 10, 5);
        SET i = i + 1;
    END WHILE;
END //
DELIMITER ;

CALL add_test_products(3);
SELECT id, name, price FROM products WHERE id > 100;
```

**Kết quả:**

```text
+-----+-------+-------+
| id  | name  | price |
+-----+-------+-------+
| 101 | Thử 1 |    10 |
| 102 | Thử 2 |    20 |
| 103 | Thử 3 |    30 |
+-----+-------+-------+
3 rows in set
```

Vòng lặp hợp để tạo dữ liệu thử. Để **xử lý** dữ liệu thì nghĩ theo tập hợp trước: một câu `UPDATE` cho 100 nghìn dòng nhanh hơn nhiều lần 100 nghìn vòng lặp.

---

## 3. Function

```sql
DELIMITER //
CREATE FUNCTION price_with_tax(p_price INT) RETURNS INT
DETERMINISTIC
BEGIN
    RETURN ROUND(p_price * 1.1);
END //
DELIMITER ;

SELECT name, price, price_with_tax(price) AS after_tax FROM products WHERE id <= 3;
```

**Kết quả:**

```text
+----------+-------+-----------+
| name     | price | after_tax |
+----------+-------+-----------+
| Bút bi   |     5 |         6 |
| Vở       |    12 |        13 |
| Cặp sách |   250 |       275 |
+----------+-------+-----------+
3 rows in set
```

`DETERMINISTIC` nghĩa là cùng đầu vào luôn cho cùng đầu ra. Function có đọc bảng thì ghi `READS SQL DATA`.

| | Procedure | Function |
| :--- | :--- | :--- |
| Gọi bằng | `CALL ten(...)` | Đặt trong `SELECT`, `WHERE` |
| Trả về | Không, một, hoặc nhiều kết quả | Đúng **một** giá trị |
| Dùng transaction | Được | Không |
| Sửa dữ liệu | Được | Nên tránh |

> [!CAUTION]
> **Function đọc bảng, đặt trong `SELECT`, là lỗi N+1 phiên bản SQL.** `SELECT id, count_orders(id) FROM customers` với 50 nghìn khách là 50 nghìn lần chạy câu bên trong. Viết bằng `JOIN`.

---

## 4. Trigger

### 4.1. Ghi lịch sử giá

Kế toán hỏi: "Ai đổi giá cặp sách, từ bao nhiêu thành bao nhiêu?" Ghi tự động, dù sửa từ ứng dụng hay từ Workbench:

```sql
DELIMITER //
CREATE TRIGGER trg_products_price_history
AFTER UPDATE ON products
FOR EACH ROW
BEGIN
    IF NEW.price <> OLD.price THEN
        INSERT INTO price_history (product_id, old_price, new_price, changed_by)
        VALUES (OLD.id, OLD.price, NEW.price, CURRENT_USER());
    END IF;
END //
DELIMITER ;

UPDATE products SET price = price + 20 WHERE id IN (1, 3);
UPDATE products SET stock = 99 WHERE id = 1;

SELECT product_id, old_price, new_price, changed_by FROM price_history;
```

**Kết quả:**

```text
Query OK, 2 rows affected

Query OK, 1 row affected

+------------+-----------+-----------+----------------+
| product_id | old_price | new_price | changed_by     |
+------------+-----------+-----------+----------------+
|          1 |         5 |        25 | root@localhost |
|          3 |       250 |       270 | root@localhost |
+------------+-----------+-----------+----------------+
2 rows in set
```

Câu `UPDATE` thứ hai chỉ đổi số lượng, `IF` chặn lại nên không sinh dòng thừa.

- `OLD` là dòng **trước** khi sửa, `NEW` là dòng **sau** khi sửa. `INSERT` chỉ có `NEW`, `DELETE` chỉ có `OLD`.
- `FOR EACH ROW`: sửa một nghìn dòng thì trigger chạy một nghìn lần.

### 4.2. BEFORE: sửa hoặc chặn trước khi ghi

```sql
DELIMITER //
CREATE TRIGGER trg_products_clean_name
BEFORE INSERT ON products
FOR EACH ROW
BEGIN
    SET NEW.name = TRIM(NEW.name);
    IF NEW.price > 100000 THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Giá cao bất thường, kiểm tra lại đơn vị';
    END IF;
END //
DELIMITER ;

INSERT INTO products VALUES (4, '   Thước kẻ  ', 8, 60);
SELECT id, CONCAT('[', name, ']') AS name FROM products WHERE id = 4;
```

**Kết quả:**

```text
Query OK, 1 row affected

+----+------------+
| id | name       |
+----+------------+
|  4 | [Thước kẻ] |
+----+------------+
1 row in set
```

```sql
INSERT INTO products VALUES (5, 'Tẩy', 3000000, 10);
```

**Lỗi:**

```text
ERROR 1644 (45000): Giá cao bất thường, kiểm tra lại đơn vị
```

| | `BEFORE` | `AFTER` |
| :--- | :--- | :--- |
| Sửa được `NEW` | Có | Không |
| Dùng để | Làm sạch, kiểm tra, điền giá trị | Ghi lịch sử, cập nhật bảng khác |

### 4.3. Những cái bẫy

- **Trigger hỏng thì việc chính hỏng theo.** Bảng lịch sử bị xóa mất, từ đó mọi câu đổi giá đều lỗi:

```sql
RENAME TABLE price_history TO price_history_old;

UPDATE products SET price = 6 WHERE id = 1;
```

**Lỗi:**

```text
ERROR 1146 (42S02): Table 'routine_demo.price_history' doesn't exist
```

- **Trigger chạy trong cùng transaction.** `ROLLBACK` việc chính thì dòng lịch sử cũng mất. Đa số trường hợp đó là điều tốt.
- **`TRUNCATE` không kích hoạt trigger.** Xóa dây chuyền qua khóa ngoại (`ON DELETE CASCADE`) cũng không.
- **Trigger gọi trigger.** Sửa bảng A làm sửa bảng B, bảng B lại có trigger. Tới tầng thứ ba thì không ai lần ra nổi.
- MySQL **không cho** trigger sửa chính bảng đang được sửa.

![Một câu UPDATE kéo theo những việc không nhìn thấy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/13-trigger.png)

---

## 5. Quản lý những thứ đã tạo

```sql
SELECT routine_type, routine_name FROM information_schema.routines
WHERE routine_schema = 'routine_demo' ORDER BY 1, 2;

SELECT trigger_name, event_object_table AS table_name, action_timing, event_manipulation AS event
FROM information_schema.triggers WHERE trigger_schema = 'routine_demo';
```

**Kết quả:**

```text
+--------------+-------------------+
| ROUTINE_TYPE | ROUTINE_NAME      |
+--------------+-------------------+
| FUNCTION     | price_with_tax    |
| PROCEDURE    | add_test_products |
| PROCEDURE    | sell              |
+--------------+-------------------+
3 rows in set

+----------------------------+------------+---------------+--------+
| TRIGGER_NAME               | table_name | ACTION_TIMING | event  |
+----------------------------+------------+---------------+--------+
| trg_products_price_history | products   | AFTER         | UPDATE |
| trg_products_clean_name    | products   | BEFORE        | INSERT |
+----------------------------+------------+---------------+--------+
2 rows in set
```

Xem code: `SHOW CREATE PROCEDURE sell;`. Xóa: `DROP PROCEDURE sell;`, `DROP TRIGGER ...;`. Muốn sửa thì xóa rồi tạo lại.

Các file `CREATE` phải nằm trong **Git** và chạy bằng công cụ như [Flyway](../../spring-boot/data/10-flyway-migrations.md), giống hệt code Java. Sửa thẳng trên máy chủ là không ai biết phiên bản nào đang chạy.

---

## 6. Event: hẹn giờ trong database

```sql
CREATE TABLE heartbeat (id INT PRIMARY KEY AUTO_INCREMENT, note VARCHAR(20));

CREATE EVENT ev_heartbeat
ON SCHEDULE EVERY 1 SECOND
DO INSERT INTO heartbeat (note) VALUES ('tick');

DO SLEEP(2.5);
DROP EVENT ev_heartbeat;

SELECT * FROM heartbeat;
```

**Kết quả:**

```text
+----+------+
| id | note |
+----+------+
|  1 | tick |
|  2 | tick |
|  3 | tick |
+----+------+
3 rows in set
```

Việc hay gặp hơn: mỗi đêm lúc hai giờ xóa mã OTP cũ.

```sql
CREATE EVENT ev_delete_old_otp
ON SCHEDULE EVERY 1 DAY STARTS '2027-01-01 02:00:00'
DO DELETE FROM otp_codes WHERE created_at < NOW() - INTERVAL 1 DAY LIMIT 10000;
```

Event lỗi thì không ai được báo, chỉ có một dòng trong log lỗi của MySQL. Việc quan trọng nên hẹn giờ ở ứng dụng, nơi có log, có cảnh báo.

---

## 7. Nên đặt logic ở database hay ở ứng dụng?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

| | Trong database | Trong ứng dụng (Java...) |
| :--- | :--- | :--- |
| Đi lại qua mạng | Một lần `CALL` | Nhiều câu lệnh |
| Kiểm thử tự động | Khó | Dễ |
| Xem lịch sử, xem lại code | Phải tự kỷ luật mới có | Có sẵn |
| Tìm lỗi, đặt điểm dừng | Rất khó | Dễ |
| Tăng sức chịu tải | Database là chỗ khó tăng nhất | Thêm máy là được |
| Đổi sang PostgreSQL | Viết lại hết | Gần như không đổi |

**Phần lớn dự án mới:** luật nghiệp vụ ở **ứng dụng**, ràng buộc (`NOT NULL`, `UNIQUE`, khóa ngoại, `CHECK`) ở **database**.

**Vẫn hợp với database:**

- Ghi lịch sử thay đổi khi có **nhiều** ứng dụng cùng sửa một bảng.
- Dọn dẹp, tính bảng tổng hợp ban đêm.
- Xử lý hàng triệu dòng mà kéo ra ngoài rồi đẩy vào lại thì phí.
- Hệ thống cũ đã viết như vậy. Ngân hàng, bệnh viện còn rất nhiều, nên **đọc hiểu** được là bắt buộc.

---

## 8. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. Stored procedure có chống được SQL injection không?

Có, khi dùng tham số như trong bài. **Không**, nếu bên trong ghép chuỗi rồi chạy bằng `PREPARE`. Xem [bài về bảo mật](../administration/01-users-and-permissions.md).

### 8.2. Nó có nhanh hơn không?

Nhanh hơn ở chỗ bớt đi lại qua mạng: mười câu lệnh gộp thành một lần gọi. Bản thân mỗi câu thì chạy như nhau.

### 8.3. Gọi từ Java thế nào?

JDBC: `connection.prepareCall("{call sell(?, ?)}")`. Spring Data JPA: `@Procedure`.

### 8.4. Trigger và ràng buộc `CHECK`, chọn cái nào?

`CHECK` trước. Nó khai báo rõ trong bảng, ai cũng thấy. Trigger chỉ khi luật phải nhìn sang **bảng khác**.

### 8.5. Con trỏ (cursor) là gì?

Cách đi qua từng dòng của kết quả trong procedure. Chậm. Chín trên mười lần có thể thay bằng một câu `UPDATE ... JOIN` hoặc window function.

---

## 9. Đoán kết quả

### 9.1. Mấy dòng lịch sử?

Với trigger ở mục 4.1: `UPDATE products SET price = 12 WHERE id = 2;` khi giá đang là 12.

<details>
<summary><b>Xem đáp án</b></summary>

**Không** dòng nào. `NEW.price <> OLD.price` sai. Thật ra MySQL báo `0 rows changed`, nhưng trigger `AFTER UPDATE` **vẫn chạy** cho dòng đó, chỉ là `IF` chặn lại.

</details>

### 9.2. Điều kiện gì lạ?

```sql
CREATE PROCEDURE delete_product(IN id INT)
BEGIN
    DELETE FROM products WHERE id = id;
END
```

<details>
<summary><b>Xem đáp án</b></summary>

Xóa **sạch** bảng. Trong thân procedure, `id` là tham số, không phải cột. `id = id` luôn đúng. Đó là lý do đặt tên `p_id`.

</details>

---

## 10. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `You have an error in your SQL syntax ... near ''` khi tạo | Quên `DELIMITER` | Thêm `DELIMITER //` ở trước, trả lại `;` ở sau |
| `This function has none of DETERMINISTIC, NO SQL, or READS SQL DATA` | Chưa khai báo tính chất của function | Thêm từ khóa phù hợp |
| `Can't update table ... in stored function/trigger` | Trigger sửa chính bảng đang sửa | Dùng `BEFORE` và `SET NEW.cot` |
| `CALL` thành công mà dữ liệu không đổi | Handler nuốt lỗi | Thêm `RESIGNAL` |
| `UPDATE` báo lỗi về một bảng không liên quan | Có trigger ẩn | Xem `information_schema.triggers` |
| Event không chạy | `event_scheduler` đang tắt | `SET GLOBAL event_scheduler = ON;` |

---

## 11. Tóm tắt nhanh

- Procedure gọi bằng `CALL`, làm nhiều việc. Function trả một giá trị, dùng trong `SELECT`.
- `DELIMITER` trước khi tạo. Tham số có tiền tố `p_`, biến có `v_`.
- Có `EXIT HANDLER` thì phải có `RESIGNAL`.
- Trigger chạy ngầm theo từng dòng, trong cùng transaction. Hỏng thì chặn việc chính.
- Luật nghiệp vụ nên để ở ứng dụng. Database giữ ràng buộc và lịch sử thay đổi.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Hàm xếp loại

Viết function `stock_label(p_stock)` trả về `Hết`, `Sắp hết` (dưới 10) hoặc `Còn hàng`.

<details>
<summary><b>Lời giải</b></summary>

```sql
DELIMITER //
CREATE FUNCTION stock_label(p_stock INT) RETURNS VARCHAR(10)
DETERMINISTIC
BEGIN
    IF p_stock = 0 THEN RETURN 'Hết';
    ELSEIF p_stock < 10 THEN RETURN 'Sắp hết';
    END IF;
    RETURN 'Còn hàng';
END //
DELIMITER ;

SELECT name, stock, stock_label(stock) AS label FROM products WHERE id <= 3;
```

**Kết quả:**

```text
+----------+-------+----------+
| name     | stock | label    |
+----------+-------+----------+
| Bút bi   |    99 | Còn hàng |
| Vở       |    37 | Còn hàng |
| Cặp sách |     1 | Sắp hết  |
+----------+-------+----------+
3 rows in set
```

</details>

### 12.2. Vừa: Đếm sẵn số bình luận

Bảng `posts(id, title, comment_count)` và `comments(id, post_id, body)`. Dùng trigger giữ `comment_count` luôn đúng khi thêm và xóa bình luận. Sau đó nêu một điểm yếu của cách này.

<details>
<summary><b>Lời giải</b></summary>

```sql
CREATE TABLE posts (id INT PRIMARY KEY, title VARCHAR(30), comment_count INT NOT NULL DEFAULT 0);
CREATE TABLE comments (id INT PRIMARY KEY AUTO_INCREMENT, post_id INT NOT NULL, body VARCHAR(50));

CREATE TRIGGER trg_comments_insert AFTER INSERT ON comments FOR EACH ROW
UPDATE posts SET comment_count = comment_count + 1 WHERE id = NEW.post_id;

CREATE TRIGGER trg_comments_delete AFTER DELETE ON comments FOR EACH ROW
UPDATE posts SET comment_count = comment_count - 1 WHERE id = OLD.post_id;

INSERT INTO posts (id, title) VALUES (1, 'Mẹo học SQL');
INSERT INTO comments (post_id, body) VALUES (1, 'Hay quá'), (1, 'Cảm ơn'), (1, 'Hóng phần sau');
DELETE FROM comments WHERE id = 2;

SELECT * FROM posts;
```

**Kết quả:**

```text
+----+-------------+---------------+
| id | title       | comment_count |
+----+-------------+---------------+
|  1 | Mẹo học SQL |             2 |
+----+-------------+---------------+
1 row in set
```

(Thân chỉ có một câu lệnh thì không cần `BEGIN` và `DELIMITER`.)

Điểm yếu: một bài đang rất nóng, nghìn người bình luận cùng lúc thì tất cả **xếp hàng khóa cùng một dòng** trong `posts`. Thêm nữa, đổi `post_id` của một bình luận bằng `UPDATE` thì số đếm sai vì chưa có trigger cho `UPDATE`.

</details>

### 12.3. Khó: Bạn là người xem lại code

Một bạn trong nhóm viết trigger `AFTER INSERT ON orders` để: trừ kho, cộng điểm thưởng, ghi lịch sử, và chèn một dòng vào `email_queue`. Bạn góp ý gì?

<details>
<summary><b>Lời giải</b></summary>

1. **Trừ kho, cộng điểm là luật nghiệp vụ.** Người đọc `OrderService` sẽ tưởng code quên trừ kho, rồi viết thêm, thành trừ hai lần. Chuyển lên service, trong cùng transaction.
2. **Mỗi việc thêm vào là thêm một chỗ có thể chặn việc đặt hàng.** Bảng `email_queue` bị khóa thì không ai đặt hàng được.
3. **Nhập dữ liệu hàng loạt** từ hệ thống cũ sẽ kích hoạt email cho hàng nghìn đơn từ năm ngoái.
4. Ghi lịch sử thì giữ trong trigger được, nếu có nhiều ứng dụng cùng ghi vào `orders`.

Chèn vào `email_queue` trong cùng transaction là ý tưởng tốt (gọi là outbox, [bài ACID, mục 9.2](./09-acid.md#92-outbox-biến-email-thành-một-dòng-dữ-liệu)), chỉ nên viết ở service cho mọi người nhìn thấy.

</details>

---

## 13. Câu hỏi ôn tập

### Procedure

<details>
<summary><b>Câu 1:</b> Stored procedure là gì?</summary>

Nhóm câu lệnh có tên, lưu trong database, gọi bằng `CALL`.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao cần <code>DELIMITER //</code>?</summary>

Trong thân có nhiều dấu `;`, phải đổi dấu kết thúc để chương trình gõ lệnh không cắt giữa chừng.

</details>

<details>
<summary><b>Câu 3:</b> <code>IN</code>, <code>OUT</code>, <code>INOUT</code> khác nhau thế nào?</summary>

`IN` đưa vào, `OUT` trả ra, `INOUT` vừa vào vừa ra.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao nên đặt tiền tố <code>p_</code> cho tham số?</summary>

Trùng tên cột thì `WHERE id = id` luôn đúng, sửa hoặc xóa cả bảng.

</details>

<details>
<summary><b>Câu 5:</b> <code>SIGNAL SQLSTATE '45000'</code> làm gì?</summary>

Tự ném lỗi với thông báo do mình viết.

</details>

<details>
<summary><b>Câu 6:</b> <code>RESIGNAL</code> để làm gì?</summary>

Ném lại lỗi vừa bắt để người gọi biết.

</details>

<details>
<summary><b>Câu 7:</b> <code>EXIT HANDLER</code> chỉ có <code>ROLLBACK</code> thì sao?</summary>

Lỗi bị nuốt, `CALL` báo thành công dù không làm gì.

</details>

<details>
<summary><b>Câu 8:</b> Dùng transaction trong procedure được không?</summary>

Được.

</details>

### Function

<details>
<summary><b>Câu 9:</b> Function khác procedure ở điểm nào?</summary>

Function trả đúng một giá trị và dùng được trong `SELECT`. Procedure gọi bằng `CALL`.

</details>

<details>
<summary><b>Câu 10:</b> <code>DETERMINISTIC</code> nghĩa là gì?</summary>

Cùng đầu vào luôn cho cùng kết quả.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao function có đọc bảng, đặt trong <code>SELECT</code>, hay bị chậm?</summary>

Nó chạy lại cho từng dòng, giống lỗi N+1.

</details>

<details>
<summary><b>Câu 12:</b> Function có mở transaction được không?</summary>

Không.

</details>

### Trigger

<details>
<summary><b>Câu 13:</b> Trigger chạy khi nào?</summary>

Tự động, trước hoặc sau `INSERT`, `UPDATE`, `DELETE` trên bảng.

</details>

<details>
<summary><b>Câu 14:</b> <code>OLD</code> và <code>NEW</code> là gì?</summary>

Dòng trước và sau khi thay đổi.

</details>

<details>
<summary><b>Câu 15:</b> <code>DELETE</code> có <code>NEW</code> không?</summary>

Không, chỉ có `OLD`.

</details>

<details>
<summary><b>Câu 16:</b> Muốn sửa giá trị trước khi ghi thì dùng loại nào?</summary>

`BEFORE`, rồi `SET NEW.cot = ...`.

</details>

<details>
<summary><b>Câu 17:</b> Sửa 500 dòng thì trigger chạy mấy lần?</summary>

500 lần, vì `FOR EACH ROW`.

</details>

<details>
<summary><b>Câu 18:</b> Trigger bị lỗi thì câu lệnh chính ra sao?</summary>

Lỗi theo và bị hủy.

</details>

<details>
<summary><b>Câu 19:</b> <code>ROLLBACK</code> việc chính thì dòng trigger đã ghi có còn không?</summary>

Không, chúng cùng một transaction.

</details>

<details>
<summary><b>Câu 20:</b> <code>TRUNCATE</code> có kích hoạt trigger <code>DELETE</code> không?</summary>

Không.

</details>

<details>
<summary><b>Câu 21:</b> Công dụng hợp lý nhất của trigger?</summary>

Ghi lịch sử thay đổi khi nhiều ứng dụng cùng sửa một bảng.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao trigger khó bảo trì?</summary>

Nó chạy ngầm, người đọc code ứng dụng không thấy.

</details>

### Event và lựa chọn

<details>
<summary><b>Câu 23:</b> Event là gì?</summary>

Việc hẹn giờ chạy trong database.

</details>

<details>
<summary><b>Câu 24:</b> Event không chạy thì kiểm tra gì đầu tiên?</summary>

Biến `event_scheduler` có đang bật không.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao việc quan trọng không nên đặt trong event?</summary>

Lỗi không báo cho ai, chỉ nằm trong log của MySQL.

</details>

<details>
<summary><b>Câu 26:</b> Luật nghiệp vụ nên đặt ở đâu?</summary>

Ở ứng dụng, nơi dễ kiểm thử, xem lại và tìm lỗi.

</details>

<details>
<summary><b>Câu 27:</b> Ràng buộc dữ liệu nên đặt ở đâu?</summary>

Ở database, bằng `NOT NULL`, `UNIQUE`, khóa ngoại, `CHECK`.

</details>

<details>
<summary><b>Câu 28:</b> Stored procedure nhanh hơn ở điểm nào?</summary>

Bớt số lần đi lại qua mạng.

</details>

<details>
<summary><b>Câu 29:</b> Procedure có tự chống SQL injection không?</summary>

Có khi dùng tham số, không khi ghép chuỗi rồi chạy bằng `PREPARE`.

</details>

<details>
<summary><b>Câu 30:</b> Code procedure và trigger nên lưu ở đâu?</summary>

Trong Git, chạy bằng công cụ như Flyway.

</details>

---

| [« Bài 12: View](./12-views.md) | [Về đầu trang](#bài-13-viết-chương-trình-ngay-trong-database-stored-procedures-functions-triggers-events) | [Bài 14: Dữ liệu JSON »](./14-json-data.md) |
| :--- | :---: | ---: |
