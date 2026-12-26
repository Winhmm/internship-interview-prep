# Bài 12: Lưu câu truy vấn lại để dùng chung (Views)

> **Database · SQL · Bài 12/16**
>
> Câu truy vấn "doanh thu theo tháng" dài ba mươi dòng, được chép vào bảy chỗ trong dự án. Đổi cách tính một lần, sửa bảy nơi, quên mất một. View cho phép lưu câu đó **một lần** trong database và gọi như gọi một bảng.

**Sau bài này bạn sẽ nắm được:**

- [x] Tạo, sửa, xóa view
- [x] Hiểu view không chứa dữ liệu, chỉ chứa câu hỏi
- [x] Dùng view để giấu cột nhạy cảm và giấu độ phức tạp
- [x] Biết view nào sửa dữ liệu qua được, view nào không
- [x] Làm "view có lưu sẵn kết quả" trong MySQL cho báo cáo nặng

**Bản đồ bài học:**

```mermaid
mindmap
  root((View))
    Là gì
      Câu hỏi có tên
      Không chứa dữ liệu
    Để làm gì
      Gọn
      Giấu cột
      Giữ giao diện cũ
    Sửa qua view
      Được khi đơn giản
      WITH CHECK OPTION
    Tốc độ
      MERGE
      TEMPTABLE
      Bảng tổng hợp
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Tạo view xong, sửa bảng gốc, rồi hỏi lại view. Thấy kết quả đổi theo là hiểu ngay view là gì.
> 2. Khi dạy, chiếu qua cửa sổ kính: cùng một căn phòng, mỗi cửa sổ thấy một góc.
> 3. Mỗi lần định tạo view, hỏi: "có ít nhất hai nơi cần nó không?". Không thì `WITH` là đủ.

> [!NOTE]
> **Kiến thức cần có trước:** [JOIN](./05-joins.md), [GROUP BY](./04-sorting-and-grouping.md), [CTE](./11-common-table-expressions.md).
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuẩn bị dữ liệu](#1-chuẩn-bị-dữ-liệu)
2. [Tạo và dùng view](#2-tạo-và-dùng-view)
3. [Dùng view vào việc gì?](#3-dùng-view-vào-việc-gì)
4. [Sửa dữ liệu qua view](#4-sửa-dữ-liệu-qua-view)
5. [View trên view, và những cái bẫy](#5-view-trên-view-và-những-cái-bẫy)
6. [Tốc độ, và view có lưu sẵn kết quả](#6-tốc-độ-và-view-có-lưu-sẵn-kết-quả)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bếp của một nhà hàng ở Đà Lạt có ba ô cửa kính.

Khách ngồi trong sảnh nhìn qua ô thứ nhất, thấy đầu bếp nướng bánh. Họ **không thấy** tờ bảng lương dán trên tường bên cạnh, vì ô kính không mở tới đó.

Người giao hàng nhìn qua ô thứ hai, chỉ thấy quầy món đã xong.

Chủ quán có ô thứ ba, đặt chéo góc: một cái liếc là thấy cả bếp nướng, tủ lạnh lẫn quầy thu tiền.

Đầu bếp dời cái lò sang trái. Không ai phải làm lại cửa sổ: nhìn qua là thấy cái lò ở chỗ mới. Cửa kính **không chứa** cái bếp nào cả. Nó chỉ là **một cách nhìn**.

![Ba ô cửa kính cùng nhìn vào một căn bếp, mỗi ô thấy một phần](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/12-story.png)

Đối chiếu sang database:

- Căn bếp là các **bảng gốc**. Ô cửa kính là **view**.
- Tờ bảng lương là cột nhạy cảm, view không chọn thì người dùng view không thấy.
- Ô của chủ quán là view ghép nhiều bảng.
- Chụp ảnh căn bếp treo lên tường thì xem nhanh hơn, nhưng ảnh sẽ cũ: đó là **bảng tổng hợp** ở mục 6.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **View** | Câu `SELECT` được lưu lại và đặt tên | Ô cửa kính |
| **Bảng gốc (base table)** | Bảng thật chứa dữ liệu | Căn bếp |
| **Updatable view** | View cho phép sửa dữ liệu xuyên qua nó | Ô cửa có khe đưa đồ qua |
| **Materialized view** | View có lưu sẵn kết quả ra đĩa | Tấm ảnh chụp căn bếp |
| **DEFINER** | Người tạo view, quyền của họ được dùng khi chạy | Người lắp ô cửa |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Tạo view và biết dùng vào việc gì |
| **Lần hai** | 4, 5 | Sửa dữ liệu qua view, giữ giao diện cũ khi đổi bảng |
| **Khi ôn phỏng vấn** | 6, 7 | Tốc độ, bảng tổng hợp, câu hỏi phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuẩn bị dữ liệu

<details>
<summary><b>Bấm để mở script tạo dữ liệu</b> (chép toàn bộ và chạy một lần)</summary>

```sql
CREATE TABLE customers (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(30) NOT NULL,
    city VARCHAR(20) NOT NULL,
    phone VARCHAR(12) NOT NULL,
    credit_limit INT NOT NULL              -- nhạy cảm
);

CREATE TABLE orders (
    id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    status ENUM('NEW', 'PAID', 'CANCELLED') NOT NULL,
    amount INT NOT NULL,
    created_at DATE NOT NULL,
    CONSTRAINT fk_orders_customer FOREIGN KEY (customer_id) REFERENCES customers (id)
);

INSERT INTO customers (name, city, phone, credit_limit) VALUES
    ('An', 'Huế', '0901234567', 5000), ('Bình', 'Đà Nẵng', '0912345678', 9000), ('Chi', 'Huế', '0987654321', 2000);

INSERT INTO orders (customer_id, status, amount, created_at) VALUES
    (1, 'PAID', 500, '2026-05-03'), (1, 'PAID', 700, '2026-06-10'), (2, 'PAID', 900, '2026-06-12'),
    (2, 'CANCELLED', 400, '2026-06-15'), (3, 'NEW', 300, '2026-06-20');
```

</details>

---

## 2. Tạo và dùng view

```sql
CREATE VIEW customer_revenue AS
SELECT c.id, c.name, c.city, COUNT(o.id) AS paid_orders, COALESCE(SUM(o.amount), 0) AS revenue
FROM customers AS c
LEFT JOIN orders AS o ON o.customer_id = c.id AND o.status = 'PAID'
GROUP BY c.id, c.name, c.city;

SELECT * FROM customer_revenue;
```

**Kết quả:**

```text
+----+------+---------+-------------+---------+
| id | name | city    | paid_orders | revenue |
+----+------+---------+-------------+---------+
|  1 | An   | Huế     |           2 |    1200 |
|  2 | Bình | Đà Nẵng |           1 |     900 |
|  3 | Chi  | Huế     |           0 |       0 |
+----+------+---------+-------------+---------+
3 rows in set
```

Từ giờ dùng nó như một bảng: `WHERE`, `ORDER BY`, `JOIN` đều được.

```sql
SELECT name, revenue FROM customer_revenue WHERE city = 'Huế' ORDER BY revenue DESC;
```

**Kết quả:**

```text
+------+---------+
| name | revenue |
+------+---------+
| An   |    1200 |
| Chi  |       0 |
+------+---------+
2 rows in set
```

**View không chứa dữ liệu.** Thêm một đơn vào bảng gốc rồi hỏi lại:

```sql
INSERT INTO orders (customer_id, status, amount, created_at) VALUES (3, 'PAID', 1500, '2026-06-25');

SELECT name, revenue FROM customer_revenue WHERE name = 'Chi';
```

**Kết quả:**

```text
+------+---------+
| name | revenue |
+------+---------+
| Chi  |    1500 |
+------+---------+
1 row in set
```

Không ai cập nhật view cả. Mỗi lần gọi, MySQL chạy lại câu `SELECT` đã lưu.

| Lệnh | Để làm gì |
| :--- | :--- |
| `CREATE OR REPLACE VIEW ten AS ...` | Tạo, hoặc thay nếu đã có |
| `SHOW CREATE VIEW ten` | Xem câu lệnh bên trong |
| `DROP VIEW ten` | Xóa view. **Dữ liệu gốc còn nguyên** |
| `SHOW FULL TABLES WHERE Table_type = 'VIEW'` | Liệt kê các view |

---

## 3. Dùng view vào việc gì?

### 3.1. Gom luật tính vào một chỗ

"Doanh thu chỉ tính đơn **đã trả tiền**." Luật đó nằm trong view. Bảy báo cáo cùng dùng, sửa một nơi là đổi cả bảy.

### 3.2. Giấu cột nhạy cảm

Bộ phận chăm sóc khách cần tên và thành phố, không cần hạn mức tín dụng, và chỉ nên thấy bốn số cuối điện thoại:

```sql
CREATE VIEW customer_public AS
SELECT id, name, city, CONCAT('******', RIGHT(phone, 4)) AS phone
FROM customers;

SELECT * FROM customer_public;
```

**Kết quả:**

```text
+----+------+---------+------------+
| id | name | city    | phone      |
+----+------+---------+------------+
|  1 | An   | Huế     | ******4567 |
|  2 | Bình | Đà Nẵng | ******5678 |
|  3 | Chi  | Huế     | ******4321 |
+----+------+---------+------------+
3 rows in set
```

Rồi cấp quyền **chỉ trên view**, không cấp trên bảng: `GRANT SELECT ON view_demo.customer_public TO 'support'@'%';`. Cách cấp quyền học ở [bài riêng](../administration/01-users-and-permissions.md).

### 3.3. Giữ giao diện cũ khi đổi bảng

Tách cột `name` thành `last_name`, `first_name` mà ứng dụng cũ vẫn đang hỏi `name`? Đổi tên bảng, rồi tạo view **mang tên bảng cũ**, bên trong ghép hai cột lại. Ứng dụng cũ không biết gì đã xảy ra.

![Bảng đổi cấu trúc, view giữ nguyên hình dạng cũ cho ứng dụng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/12-compat.png)

---

## 4. Sửa dữ liệu qua view

View **đơn giản** (một bảng, mỗi dòng view ứng với đúng một dòng bảng) thì sửa được:

```sql
CREATE VIEW hue_customers AS
SELECT id, name, city FROM customers WHERE city = 'Huế';

UPDATE hue_customers SET name = 'Chi Nguyễn' WHERE id = 3;

SELECT id, name, city FROM customers;
```

**Kết quả:**

```text
Query OK, 1 row affected

+----+------------+---------+
| id | name       | city    |
+----+------------+---------+
|  1 | An         | Huế     |
|  2 | Bình       | Đà Nẵng |
|  3 | Chi Nguyễn | Huế     |
+----+------------+---------+
3 rows in set
```

View có gộp thì không, vì MySQL không biết phải sửa dòng nào:

```sql
UPDATE customer_revenue SET revenue = 9999 WHERE id = 1;
```

**Lỗi:**

```text
ERROR 1288 (HY000): The target table customer_revenue of the UPDATE is not updatable
```

Không sửa được khi có: `GROUP BY`, `DISTINCT`, hàm gộp, window function, `UNION`, `LIMIT`. Còn cột tính ra (như `phone` đã che) thì riêng cột đó không sửa được.

**Dòng tự biến mất.** Đổi thành phố của một khách qua chính view "khách Huế":

```sql
UPDATE hue_customers SET city = 'Hà Nội' WHERE id = 1;

SELECT * FROM hue_customers;
```

**Kết quả:**

```text
Query OK, 1 row affected

+----+------------+------+
| id | name       | city |
+----+------------+------+
|  3 | Chi Nguyễn | Huế  |
+----+------------+------+
1 row in set
```

Khách An vẫn còn trong bảng, chỉ là không lọt vào ô kính này nữa. Muốn cấm chuyện đó, thêm `WITH CHECK OPTION`:

```sql
CREATE OR REPLACE VIEW hue_customers AS
SELECT id, name, city FROM customers WHERE city = 'Huế'
WITH CHECK OPTION;

UPDATE hue_customers SET city = 'Hà Nội' WHERE id = 3;
```

**Lỗi:**

```text
ERROR 1369 (HY000): CHECK OPTION failed 'view_demo.hue_customers'
```

> **Lời khuyên:** trong ứng dụng, dùng view để **đọc**. Ghi thì ghi thẳng vào bảng, người đọc code sau này đỡ phải đoán.

---

## 5. View trên view, và những cái bẫy

- **Chồng nhiều tầng.** View A gọi view B, B gọi C. Nhìn câu `SELECT` ba chữ mà bên dưới nối mười hai bảng. Giữ tối đa hai tầng.
- **`SELECT *` trong view bị đóng băng.** Danh sách cột được ghi lại lúc tạo. Thêm cột vào bảng thì view **không** có cột đó:

```sql
CREATE VIEW all_customers AS SELECT * FROM customers;

ALTER TABLE customers ADD COLUMN email VARCHAR(50);

SELECT * FROM all_customers LIMIT 1;
```

**Kết quả:**

```text
+----+------+--------+------------+--------------+
| id | name | city   | phone      | credit_limit |
+----+------+--------+------------+--------------+
|  1 | An   | Hà Nội | 0901234567 |         5000 |
+----+------+--------+------------+--------------+
1 row in set
```

- **Xóa cột mà view đang dùng** thì `ALTER TABLE` vẫn chạy bình thường. Lỗi chỉ hiện ra khi có người gọi view:

```sql
ALTER TABLE customers DROP COLUMN credit_limit;

SELECT * FROM all_customers;
```

**Lỗi:**

```text
ERROR 1356 (HY000): View 'view_demo.all_customers' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them
```

---

## 6. Tốc độ, và view có lưu sẵn kết quả

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. View có nhanh hơn không?

Không. Nó là câu `SELECT` được viết hộ. MySQL xử lý theo hai cách:

| Cách | MySQL làm gì | Khi nào |
| :--- | :--- | :--- |
| **MERGE** | Ghép câu của bạn với câu trong view thành một, dùng index như thường | View đơn giản |
| **TEMPTABLE** | Chạy hết câu trong view, cất vào bảng tạm, rồi mới lọc | View có `GROUP BY`, `DISTINCT`, `UNION`... |

Vì vậy `SELECT * FROM customer_revenue WHERE id = 1` có thể vẫn phải tính cho rất nhiều khách trước khi lấy ra một người. Đo bằng `EXPLAIN` ([bài về EXPLAIN](../performance/02-execution-plans.md)).

### 6.2. Bảng tổng hợp thay cho materialized view

PostgreSQL và Oracle có `CREATE MATERIALIZED VIEW`: chạy một lần, cất kết quả, hỏi lại thì trả ngay. **MySQL không có.** Ta tự làm bằng một bảng thường:

```sql
CREATE TABLE monthly_revenue (
    month CHAR(7) PRIMARY KEY,
    revenue INT NOT NULL,
    refreshed_at DATETIME NOT NULL
);

REPLACE INTO monthly_revenue
SELECT DATE_FORMAT(created_at, '%Y-%m'), SUM(amount), '2026-06-30 02:00:00'
FROM orders
WHERE status = 'PAID'
GROUP BY 1;

SELECT * FROM monthly_revenue;
```

**Kết quả:**

```text
+---------+---------+---------------------+
| month   | revenue | refreshed_at        |
+---------+---------+---------------------+
| 2026-05 |     500 | 2026-06-30 02:00:00 |
| 2026-06 |    3100 | 2026-06-30 02:00:00 |
+---------+---------+---------------------+
2 rows in set
```

Chạy lại câu `REPLACE` mỗi đêm, bằng [EVENT](./13-stored-procedures-and-triggers.md#6-event-hẹn-giờ-trong-database) hoặc bằng ứng dụng. Trang báo cáo hỏi bảng này: vài mili giây thay vì vài giây. Luôn lưu và **hiện** cột `refreshed_at` để người xem biết số liệu tính tới lúc nào.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. View có giúp bảo mật không?

Có, nếu cấp quyền trên view và **không** cấp trên bảng. Mặc định view chạy bằng quyền của **người tạo** (`SQL SECURITY DEFINER`), nên người dùng view không cần quyền trên bảng gốc. Đổi thành `SQL SECURITY INVOKER` thì dùng quyền của người gọi.

### 7.2. Có đánh index trên view được không?

Trong MySQL thì không. View không có dữ liệu để đánh. Đánh index trên bảng gốc.

### 7.3. `ORDER BY` trong view có tác dụng không?

Câu gọi view có `ORDER BY` riêng thì cái trong view bị bỏ qua. Đừng dựa vào nó, hãy sắp xếp ở câu ngoài cùng.

### 7.4. View có nhận tham số không?

Không. Cần tham số thì lọc bằng `WHERE` ở ngoài, hoặc dùng [stored procedure](./13-stored-procedures-and-triggers.md).

### 7.5. JPA dùng với view được không?

Được. Ánh xạ như bảng với `@Entity`, `@Immutable`, và phải có một cột làm `@Id`.

---

## 8. Đoán kết quả

### 8.1. Xóa view

`DROP VIEW customer_revenue;` thì các đơn hàng có mất không?

<details>
<summary><b>Xem đáp án</b></summary>

Không. Chỉ mất câu truy vấn đã lưu. Ngược lại, `DROP TABLE orders` thì view vẫn còn tên trong danh sách, nhưng gọi vào là lỗi.

</details>

### 8.2. Thêm qua view

`INSERT INTO hue_customers (id, name, city) VALUES (9, 'Dũng', 'Huế');` với view ở mục 4, khi cột `phone` của bảng là `NOT NULL` và không có mặc định.

<details>
<summary><b>Xem đáp án</b></summary>

Lỗi: `Field of view ... underlying table doesn't have a default value`. View không có cột `phone`, nên không có cách nào đưa giá trị vào. Muốn `INSERT` được qua view thì mọi cột bắt buộc phải nằm trong view hoặc có giá trị mặc định.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `The target table ... of the UPDATE is not updatable` | View có gộp, `DISTINCT`, `UNION` | Sửa thẳng bảng gốc |
| `CHECK OPTION failed` | Dòng sau khi sửa không còn thỏa điều kiện của view | Sửa qua bảng gốc nếu thật sự muốn |
| `View ... references invalid table(s) or column(s)` | Bảng hoặc cột bên dưới đã bị xóa, đổi tên | `CREATE OR REPLACE VIEW` lại |
| Thêm cột mà view không thấy | `SELECT *` được ghi cố định lúc tạo | Tạo lại view, và liệt kê cột rõ ràng |
| Câu hỏi đơn giản qua view mà rất chậm | View chạy kiểu `TEMPTABLE`, hoặc chồng nhiều tầng | Hỏi thẳng bảng gốc, hoặc dùng bảng tổng hợp |

---

## 10. Tóm tắt nhanh

- View là **câu hỏi được lưu**, không phải dữ liệu được lưu.
- Dùng để gom luật tính, giấu cột, giữ giao diện cũ khi đổi bảng.
- View đơn giản thì sửa được, view có gộp thì không. `WITH CHECK OPTION` chặn dòng đi ra ngoài điều kiện.
- View không làm câu lệnh nhanh hơn. Cần nhanh thì làm bảng tổng hợp và ghi rõ thời điểm cập nhật.
- Liệt kê cột rõ ràng, không dùng `SELECT *`, không chồng quá hai tầng.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Đơn đang chờ

Tạo view `pending_orders` gồm mã đơn, tên khách, số tiền của những đơn `NEW`.

<details>
<summary><b>Lời giải</b></summary>

```sql
CREATE VIEW pending_orders AS
SELECT o.id, c.name, o.amount
FROM orders AS o
JOIN customers AS c ON c.id = o.customer_id
WHERE o.status = 'NEW';

SELECT * FROM pending_orders;
```

**Kết quả:**

```text
+----+------------+--------+
| id | name       | amount |
+----+------------+--------+
|  5 | Chi Nguyễn |    300 |
+----+------------+--------+
1 row in set
```

</details>

### 11.2. Vừa: Đổi cấu trúc mà không ai hay

Ứng dụng cũ đọc `customers(id, name, city)`. Nhóm muốn tách thành phố ra bảng `cities(id, name)` và `customers` chỉ còn `city_id`. Viết các bước sao cho ứng dụng cũ vẫn **đọc** được như trước.

<details>
<summary><b>Gợi ý</b></summary>

`RENAME TABLE`, rồi dùng tên cũ cho view.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
CREATE TABLE cities (id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(20) NOT NULL UNIQUE);
INSERT INTO cities (name) SELECT DISTINCT city FROM customers;

ALTER TABLE customers ADD COLUMN city_id INT;
UPDATE customers AS c JOIN cities AS t ON t.name = c.city SET c.city_id = t.id;

RENAME TABLE customers TO customers_v2;
CREATE VIEW customers AS
SELECT c.id, c.name, t.name AS city
FROM customers_v2 AS c JOIN cities AS t ON t.id = c.city_id;

SELECT * FROM customers;
```

**Kết quả:**

```text
+----+------------+---------+
| id | name       | city    |
+----+------------+---------+
|  1 | An         | Hà Nội  |
|  2 | Bình       | Đà Nẵng |
|  3 | Chi Nguyễn | Huế     |
+----+------------+---------+
3 rows in set
```

Khi mọi ứng dụng đã chuyển sang bảng mới thì xóa view và cột `city` cũ. View ở đây là **cây cầu tạm**, đừng để nó sống mãi.

</details>

### 11.3. Khó: Báo cáo cho giám đốc

Trang tổng quan hiện doanh thu 24 tháng gần nhất, tính từ bảng 40 triệu dòng, mất 9 giây. Giám đốc mở trang này mỗi 5 phút và muốn thấy **cả hôm nay**. Thiết kế thế nào?

<details>
<summary><b>Lời giải</b></summary>

Tháng cũ **không đổi nữa**, chỉ tháng này còn thay đổi:

1. Bảng `monthly_revenue` chứa các tháng đã khép, tính một lần vào đầu tháng.
2. Tháng hiện tại tính trực tiếp từ bảng gốc, lọc theo `created_at >= đầu tháng` có index: chỉ quét phần nhỏ.
3. Một view ghép hai phần bằng `UNION ALL`. Trang báo cáo chỉ gọi view.
4. Đơn cũ bị hoàn tiền thì sao? Mỗi đêm tính lại tháng có thay đổi, dựa theo `updated_at`.

Nguyên tắc: tách phần **không đổi** (tính sẵn) khỏi phần **đang đổi** (tính trực tiếp).

</details>

---

## 12. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> View là gì?</summary>

Một câu `SELECT` được lưu trong database và gọi như một bảng.

</details>

<details>
<summary><b>Câu 2:</b> View có chứa dữ liệu không?</summary>

Không. Mỗi lần gọi, câu lệnh bên trong chạy lại trên bảng gốc.

</details>

<details>
<summary><b>Câu 3:</b> Sửa bảng gốc xong có phải cập nhật view không?</summary>

Không, view thấy dữ liệu mới ngay.

</details>

<details>
<summary><b>Câu 4:</b> Xóa view có mất dữ liệu không?</summary>

Không.

</details>

<details>
<summary><b>Câu 5:</b> Thay nội dung một view đã có bằng lệnh nào?</summary>

`CREATE OR REPLACE VIEW`.

</details>

<details>
<summary><b>Câu 6:</b> Xem câu lệnh bên trong view bằng gì?</summary>

`SHOW CREATE VIEW`.

</details>

### Công dụng

<details>
<summary><b>Câu 7:</b> Kể ba lý do dùng view.</summary>

Gom luật tính vào một chỗ, giấu cột nhạy cảm, giữ giao diện cũ khi đổi cấu trúc bảng.

</details>

<details>
<summary><b>Câu 8:</b> Dùng view để giấu số điện thoại thế nào?</summary>

Tạo view chỉ có cột đã che, cấp quyền trên view và không cấp trên bảng.

</details>

<details>
<summary><b>Câu 9:</b> View khác CTE thế nào?</summary>

View được lưu và dùng ở mọi câu lệnh, CTE chỉ sống trong một câu.

</details>

<details>
<summary><b>Câu 10:</b> Một câu chỉ dùng ở một nơi thì nên tạo view không?</summary>

Không cần, dùng `WITH`.

</details>

<details>
<summary><b>Câu 11:</b> Đổi tên bảng mà ứng dụng cũ vẫn chạy được bằng cách nào?</summary>

Tạo view mang tên bảng cũ.

</details>

### Sửa qua view

<details>
<summary><b>Câu 12:</b> View nào sửa dữ liệu được?</summary>

View mà mỗi dòng ứng với đúng một dòng của bảng gốc, không có gộp.

</details>

<details>
<summary><b>Câu 13:</b> Kể ba thứ làm view không sửa được.</summary>

`GROUP BY`, `DISTINCT`, `UNION`. Ngoài ra có hàm gộp, window function, `LIMIT`.

</details>

<details>
<summary><b>Câu 14:</b> <code>WITH CHECK OPTION</code> làm gì?</summary>

Chặn thao tác làm cho dòng không còn thỏa điều kiện của view.

</details>

<details>
<summary><b>Câu 15:</b> Sửa một dòng qua view rồi dòng đó biến mất khỏi view, vì sao?</summary>

Giá trị mới không thỏa `WHERE` của view. Dòng vẫn còn trong bảng gốc.

</details>

<details>
<summary><b>Câu 16:</b> <code>INSERT</code> qua view bị báo thiếu giá trị mặc định, vì sao?</summary>

Bảng gốc có cột bắt buộc mà view không có.

</details>

### Tốc độ

<details>
<summary><b>Câu 17:</b> View có làm truy vấn nhanh hơn không?</summary>

Không, nó chỉ là câu lệnh được viết hộ.

</details>

<details>
<summary><b>Câu 18:</b> <code>MERGE</code> và <code>TEMPTABLE</code> khác nhau thế nào?</summary>

`MERGE` gộp câu của view vào câu ngoài. `TEMPTABLE` chạy hết view ra bảng tạm rồi mới lọc.

</details>

<details>
<summary><b>Câu 19:</b> View có <code>GROUP BY</code> thường chạy theo cách nào?</summary>

`TEMPTABLE`.

</details>

<details>
<summary><b>Câu 20:</b> Materialized view là gì?</summary>

View có lưu sẵn kết quả, phải làm mới định kỳ.

</details>

<details>
<summary><b>Câu 21:</b> MySQL có materialized view không?</summary>

Không. Tự làm bằng bảng tổng hợp và cập nhật định kỳ.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao bảng tổng hợp nên có cột <code>refreshed_at</code>?</summary>

Để người xem biết số liệu tính tới thời điểm nào.

</details>

<details>
<summary><b>Câu 23:</b> Đánh index trên view được không?</summary>

MySQL không cho. Đánh trên bảng gốc.

</details>

### Cẩn thận

<details>
<summary><b>Câu 24:</b> Vì sao không nên <code>SELECT *</code> trong view?</summary>

Danh sách cột bị ghi cố định lúc tạo, thêm cột sau này không thấy.

</details>

<details>
<summary><b>Câu 25:</b> Xóa một cột đang được view dùng thì lỗi hiện lúc nào?</summary>

Lúc gọi view, không phải lúc `ALTER TABLE`.

</details>

<details>
<summary><b>Câu 26:</b> Chồng nhiều tầng view có hại gì?</summary>

Khó hiểu, khó tìm lỗi, dễ chậm mà không ai biết vì sao.

</details>

<details>
<summary><b>Câu 27:</b> <code>ORDER BY</code> trong view có đáng tin không?</summary>

Không. Sắp xếp ở câu ngoài cùng.

</details>

<details>
<summary><b>Câu 28:</b> View nhận tham số được không?</summary>

Không. Lọc bằng `WHERE` bên ngoài hoặc dùng stored procedure.

</details>

<details>
<summary><b>Câu 29:</b> <code>SQL SECURITY DEFINER</code> nghĩa là gì?</summary>

View chạy bằng quyền của người tạo, người gọi không cần quyền trên bảng gốc.

</details>

<details>
<summary><b>Câu 30:</b> JPA dùng được với view không?</summary>

Được, ánh xạ như bảng, thường thêm `@Immutable`.

</details>

---

| [« Bài 11: CTE](./11-common-table-expressions.md) | [Về đầu trang](#bài-12-lưu-câu-truy-vấn-lại-để-dùng-chung-views) | [Bài 13: Stored procedure và trigger »](./13-stored-procedures-and-triggers.md) |
| :--- | :---: | ---: |
