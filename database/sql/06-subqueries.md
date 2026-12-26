# Bài 6: Truy vấn con (Subqueries)

> **Database · SQL · Bài 6/16**
>
> Bài này nối tiếp [bài 5 về JOIN](./05-joins.md). **Truy vấn con** là câu `SELECT` nằm bên trong một câu lệnh khác. Bài phân loại truy vấn con theo **kết quả trả về** (một giá trị, một cột, nhiều cột, bảng ảo) và theo **sự phụ thuộc** vào truy vấn cha, chỉ ra các lỗi hay gặp, và khi nào nên thay bằng `JOIN`. Bài tiếp theo: [Chỉ mục (Index)](./07-indexes.md).

**Sau bài này bạn sẽ nắm được:**

- [x] Biết đặt truy vấn con ở `WHERE`, `HAVING`, `FROM`, `SELECT`, và trong `INSERT`, `UPDATE`, `DELETE`
- [x] Chọn đúng toán tử theo kết quả: `=`, `>` cho một giá trị, `IN` cho nhiều giá trị
- [x] Tìm người có lương cao nhất **mỗi phòng ban** bằng hai cách, lấy đủ người đồng hạng
- [x] Phân biệt truy vấn con **độc lập** và **phụ thuộc**, hiểu vì sao loại phụ thuộc có thể rất chậm
- [x] Viết lại truy vấn con bằng `JOIN` mà không làm sai số liệu
- [x] Đọc hiểu các lỗi `1242`, `1241`, `1248`, `1093`, `1235`

**Bản đồ bài học:**

```mermaid
mindmap
  root((Truy vấn con))
    Theo kết quả
      Một giá trị
      Một cột nhiều dòng
      Nhiều cột
      Bảng ảo
    Theo phụ thuộc
      Độc lập
      Phụ thuộc truy vấn cha
    Vị trí
      WHERE, HAVING
      FROM
      SELECT
      INSERT, UPDATE, DELETE
    Lưu ý
      NOT IN với NULL
      Hiệu năng
      Thay bằng JOIN
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Chạy script ở [mục 1](#1-chuẩn-bị-dữ-liệu). Các ví dụ có sửa dữ liệu ở mục 9 đều được đặt trong `START TRANSACTION ... ROLLBACK` nên dữ liệu không bị thay đổi.
> 2. Gặp câu có truy vấn con, hãy **đọc từ trong ra ngoài**: bôi đen riêng phần trong ngoặc, chạy thử xem nó ra cái gì, rồi mới đọc phần ngoài.
> 3. Luôn tự hỏi hai câu: "truy vấn con trả về **bao nhiêu dòng, bao nhiêu cột**?" và "nó **chạy một mình được không**?". Trả lời được là biết ngay dùng toán tử nào và có nguy cơ chậm hay không.

> [!NOTE]
> Mọi câu lệnh và kết quả trong bài đã được chạy thật trên **MySQL 8.0.46**. Nếu câu truy vấn không có `ORDER BY`, thứ tự dòng trên máy bạn có thể khác nhưng tập các dòng thì giống.

> [!NOTE]
> **Kiến thức cần có trước:** [bài 5 về JOIN](./05-joins.md) và `GROUP BY` ở [bài 4](./04-sorting-and-grouping.md).
>
> **Cách làm theo:** chạy script dữ liệu ở [mục 1](#1-chuẩn-bị-dữ-liệu) **một lần** trước khi gõ các ví dụ. Khối lệnh nào có những tên chung chung như `table_name`, `column1`, `condition` thì đó là **khuôn mẫu cú pháp** để đọc, không phải để chạy.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuẩn bị dữ liệu](#1-chuẩn-bị-dữ-liệu)
2. [Truy vấn con là gì?](#2-truy-vấn-con-là-gì)
3. [Trả về một giá trị duy nhất](#3-trả-về-một-giá-trị-duy-nhất)
4. [Trả về một cột với nhiều dòng](#4-trả-về-một-cột-với-nhiều-dòng)
5. [Trả về nhiều dòng với nhiều cột](#5-trả-về-nhiều-dòng-với-nhiều-cột)
6. [Truy vấn con tạo bảng ảo](#6-truy-vấn-con-tạo-bảng-ảo)
7. [Truy vấn con phụ thuộc truy vấn cha](#7-truy-vấn-con-phụ-thuộc-truy-vấn-cha)
8. [Hiệu năng và thay thế bằng JOIN](#8-hiệu-năng-và-thay-thế-bằng-join)
9. [Truy vấn con trong INSERT, UPDATE, DELETE](#9-truy-vấn-con-trong-insert-update-delete)
10. [Ví dụ phỏng vấn: lương cao thứ hai](#10-ví-dụ-phỏng-vấn-lương-cao-thứ-hai)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tổng hợp cú pháp](#12-tổng-hợp-cú-pháp)
13. [Tóm tắt nhanh](#13-tóm-tắt-nhanh)
14. [Bài tập thực hành](#14-bài-tập-thực-hành)
15. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Thầy thể dục hỏi: *"Trong lớp, ai cao hơn mức trung bình?"* Bạn không trả lời ngay được, vì trong đầu phải làm **hai việc theo thứ tự**: tính chiều cao trung bình của cả lớp trước (ra 1m65), rồi mới so từng người với 1m65.

Câu hỏi thứ nhất nằm **bên trong** câu hỏi thứ hai. Trong SQL, câu hỏi nằm bên trong đó gọi là **truy vấn con**.

Mỗi khi đọc đề mà bạn tự nói *"khoan, muốn biết cái này thì phải biết cái kia trước đã"*, đó là lúc cần dùng truy vấn con.

![Muốn biết ai cao hơn trung bình thì phải tính chiều cao trung bình trước, rồi mới so từng người](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/06-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Truy vấn con (subquery)** | Câu `SELECT` nằm trong một câu lệnh khác | Câu hỏi phụ phải trả lời trước |
| **Truy vấn cha (outer query)** | Câu lệnh chứa truy vấn con | Câu hỏi chính |
| **Độc lập** | Truy vấn con chạy một mình được | Tính chiều cao trung bình cả lớp |
| **Phụ thuộc (correlated)** | Truy vấn con cần thông tin từ dòng đang xét | "Cao hơn trung bình của **tổ mình**" |
| **Bảng ảo (derived table)** | Kết quả của truy vấn con, dùng như một bảng tạm | Tờ nháp ghi kết quả trung gian |
| `WITH` (CTE) | Đặt tên cho tờ nháp để dùng lại | "Gọi kết quả này là bảng A" |
| `IN` | Có nằm trong danh sách không | Tên có trong danh sách mời không |
| **Hiệu năng (performance)** | Chạy nhanh hay chậm | Đi đường tắt hay đường vòng |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1, 3.2, 4.1, 4.2 | Viết truy vấn con trả về một giá trị và một danh sách |
| **Lần hai** | 3.3, 3.4, 5, 6, 7 | Dùng bảng ảo, `WITH`, truy vấn con phụ thuộc |
| **Khi ôn phỏng vấn** | 4.3, 4.4, 8, 9, 10 | Lương cao thứ hai, so với `JOIN` |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#14-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuẩn bị dữ liệu

Bài dùng một CSDL mới tên `subquery_demo`, gồm phòng ban, nhân viên, khách hàng, đơn hàng, thanh toán và bảng `sales_order` về phí vận chuyển.

<details>
<summary><b>Bấm để mở script tạo CSDL <code>subquery_demo</code></b> (chép toàn bộ và chạy một lần)</summary>

```sql
DROP DATABASE IF EXISTS subquery_demo;
CREATE DATABASE subquery_demo CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE subquery_demo;

CREATE TABLE departments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    department_name VARCHAR(100) NOT NULL
);

CREATE TABLE employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    salary DECIMAL(10,2) NOT NULL,
    department_id INT,
    FOREIGN KEY (department_id) REFERENCES departments(id)
);

CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(50)
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT,
    order_date DATE,
    total_amount INT,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE payments (
    payment_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT,
    amount INT,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE sales_order (
    order_id INT PRIMARY KEY,
    freight DECIMAL(10,2)
);

INSERT INTO departments (department_name) VALUES
('Nhân sự'),
('Công nghệ thông tin'),
('Tài chính'),
('Marketing');

INSERT INTO employees (name, salary, department_id) VALUES
('Nguyễn Văn An', 12000000, 1),
('Trần Thị Bình', 15000000, 2),
('Lê Quốc Cường', 13000000, 2),
('Phạm Hồng Đăng', 11000000, 3),
('Hoàng Văn Nam', 14000000, NULL),
('Đỗ Thị Mai', 15000000, 2),
('Vũ Minh Tú', 11000000, 3);

INSERT INTO customers (customer_id, customer_name) VALUES
(1, 'Khách A'), (2, 'Khách B'), (3, 'Khách C'), (4, 'Khách D');

INSERT INTO orders (customer_id, order_date, total_amount) VALUES
(1, '2024-01-05', 300),
(1, '2024-03-12', 450),
(2, '2024-02-20', 500),
(3, '2024-01-15', 200),
(3, '2024-02-01', 100),
(3, '2024-04-18', 250);

INSERT INTO payments (customer_id, amount) VALUES
(1, 300), (1, 200), (2, 500);

INSERT INTO sales_order (order_id, freight) VALUES
(10248, 32.38),
(10249, 11.61),
(10250, 65.83),
(10251, 41.34),
(10252, 51.30),
(10253, 58.17),
(10254, 22.98);
```

</details>

```sql
SELECT * FROM employees;
SELECT * FROM departments;
```

**Kết quả:**

```text
+----+----------------------+-------------+---------------+
| id | name                 | salary      | department_id |
+----+----------------------+-------------+---------------+
|  1 | Nguyễn Văn An        | 12000000.00 |             1 |
|  2 | Trần Thị Bình        | 15000000.00 |             2 |
|  3 | Lê Quốc Cường        | 13000000.00 |             2 |
|  4 | Phạm Hồng Đăng       | 11000000.00 |             3 |
|  5 | Hoàng Văn Nam        | 14000000.00 |          NULL |
|  6 | Đỗ Thị Mai           | 15000000.00 |             2 |
|  7 | Vũ Minh Tú           | 11000000.00 |             3 |
+----+----------------------+-------------+---------------+
+----+-------------------------+
| id | department_name         |
+----+-------------------------+
|  1 | Nhân sự                 |
|  2 | Công nghệ thông tin     |
|  3 | Tài chính               |
|  4 | Marketing               |
+----+-------------------------+
```

Ghi nhớ vài điểm để dễ theo dõi các ví dụ:

- Lương trung bình cả công ty **đúng 13 triệu**.
- Hai phòng có **hai người cùng lương cao nhất**: Bình và Mai (15 triệu, phòng 2), Đăng và Tú (11 triệu, phòng 3).
- Hoàng Văn Nam **chưa có phòng** (`department_id` là `NULL`), phòng Marketing **chưa có ai**.

> [!NOTE]
> Dữ liệu có vài chi tiết được cài sẵn: hai người **đồng hạng lương cao nhất** trong một phòng, một người **chưa thuộc phòng nào**, một phòng **chưa có ai**. Lương trung bình toàn công ty đúng bằng 13 triệu cho dễ nhẩm.

---

## 2. Truy vấn con là gì?

### 2.1. Khái niệm

**Truy vấn con** (subquery) là một câu `SELECT` được **lồng trong ngoặc** của một câu lệnh khác. Câu bên ngoài gọi là **truy vấn cha**.

Ta cần nó khi câu trả lời phải tìm qua **hai bước**. Ví dụ "ai có lương cao hơn mức trung bình?":

1. Mức trung bình là bao nhiêu? `SELECT AVG(salary) FROM employees;` ra 13 triệu.
2. Ai có lương hơn 13 triệu? `SELECT name FROM employees WHERE salary > 13000000;`

Làm hai lần thì phải chép tay con số, và lương thay đổi là sai. Truy vấn con gộp hai bước làm một: đặt thẳng câu ở bước 1 vào chỗ con số.

![Truy vấn con chạy trước ra 13 triệu, kết quả được thay vào truy vấn cha](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/06-subquery-steps.png)

### 2.2. Phân loại theo kết quả trả về

![Bốn dạng kết quả của truy vấn con: một ô, một cột, nhiều cột, và bảng ảo](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/06-subquery-types.png)

| Kết quả | Dùng với | Ví dụ |
| :--- | :--- | :--- |
| **Một giá trị** (1 dòng, 1 cột) | `=`, `<>`, `>`, `<`, `>=`, `<=`, hoặc đặt trong `SELECT` | `WHERE salary > (SELECT AVG(salary) ...)` |
| **Một cột, nhiều dòng** | `IN`, `NOT IN`, `ANY`, `ALL` | `WHERE id IN (SELECT department_id ...)` |
| **Nhiều cột** | So sánh theo cặp `(a, b) IN (...)` | `WHERE (department_id, salary) IN (SELECT ...)` |
| **Cả một bảng** | Đặt trong `FROM`, `JOIN`, **bắt buộc có bí danh** | `FROM (SELECT ...) AS t` |

Riêng `EXISTS` nhận truy vấn con bất kỳ, vì chỉ quan tâm có dòng hay không.

### 2.3. Phân loại theo sự phụ thuộc

- **Độc lập:** truy vấn con **chạy một mình được**. MySQL chỉ cần tính **một lần** rồi dùng kết quả cho mọi dòng của truy vấn cha.
- **Phụ thuộc** (correlated): truy vấn con **dùng cột của truy vấn cha**, tách riêng ra sẽ báo lỗi. Về mặt ý nghĩa, nó được tính lại **cho mỗi dòng** của truy vấn cha.

Các mục 3, 4, 5, 6 là loại độc lập, mục 7 là loại phụ thuộc.

---

## 3. Trả về một giá trị duy nhất

### 3.1. So sánh trong WHERE

**Ví dụ:** tìm nhân viên có lương cao hơn mức lương trung bình.

![Biểu đồ cột lương của bảy nhân viên với đường trung bình 13 triệu, Bình, Nam và Mai vượt lên trên đường này](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/06-scalar.png)

```sql
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```

**Kết quả:**

```text
+--------------------+-------------+
| name               | salary      |
+--------------------+-------------+
| Trần Thị Bình      | 15000000.00 |
| Hoàng Văn Nam      | 14000000.00 |
| Đỗ Thị Mai         | 15000000.00 |
+--------------------+-------------+
3 rows in set
```

- `(SELECT AVG(salary) FROM employees)` trả về **đúng một giá trị** nên so sánh được bằng `>`.
- Lê Quốc Cường lương đúng 13 triệu, bằng mức trung bình nên không được chọn.
- Không viết được `WHERE salary > AVG(salary)`, vì `WHERE` chạy trước khi có hàm gộp, báo `ERROR 1111` ([bài 4, mục 5](./04-sorting-and-grouping.md#5-thứ-tự-thực-thi-câu-lệnh-sql)). Truy vấn con chính là cách giải quyết.

### 3.2. Khi truy vấn con trả về nhiều hơn một dòng, hoặc không có dòng nào

Dùng `=` với truy vấn con ra nhiều dòng sẽ báo lỗi, vì một giá trị không thể so bằng với cả danh sách:

```sql
SELECT name
FROM employees
WHERE salary = (SELECT salary FROM employees WHERE department_id = 2);
```

```text
ERROR 1242 (21000): Subquery returns more than 1 row
```

Phòng 2 có ba người nên ra ba mức lương. Tùy ý định mà sửa thành `IN` (bằng một trong các mức) hoặc dùng `MAX`, `MIN` để còn một giá trị.

Ngược lại, truy vấn con **không có dòng nào** thì được coi là **`NULL`**, không báo lỗi, và so sánh với `NULL` thì không dòng nào được chọn:

```sql
SELECT name
FROM employees
WHERE salary > (SELECT salary FROM employees WHERE id = 999);
```

**Kết quả:**

```text
Empty set
```

> [!CAUTION]
> Câu dùng `=` có thể **chạy tốt hôm nay rồi lỗi vào ngày mai**, khi dữ liệu thêm một dòng. Chỉ dùng `=` khi chắc chắn chỉ có một dòng: lọc theo khóa chính, dùng hàm gộp không có `GROUP BY`, hoặc có `LIMIT 1`.

### 3.3. Tìm khách hàng có tổng giá trị đơn hàng lớn nhất

**Ví dụ:** truy vấn con tính tổng tiền của từng khách, sắp xếp giảm dần, lấy mã của người đứng đầu. Truy vấn cha dùng mã đó để lấy tên.

```sql
SELECT customer_id, customer_name
FROM customers
WHERE customer_id = (
    SELECT customer_id
    FROM orders
    GROUP BY customer_id
    ORDER BY SUM(total_amount) DESC
    LIMIT 1
);
```

**Kết quả:**

```text
+-------------+---------------+
| customer_id | customer_name |
+-------------+---------------+
|           1 | Khách A       |
+-------------+---------------+
1 row in set
```

Khách A có hai đơn 300 và 450, tổng 750, cao hơn khách B (500) và khách C (550). `LIMIT 1` bảo đảm truy vấn con chỉ ra một dòng.

> [!WARNING]
> Nếu có **hai khách cùng tổng cao nhất**, `LIMIT 1` chỉ lấy một người và âm thầm bỏ người kia. Cách lấy đủ là so tổng của từng khách với tổng lớn nhất. Thử thêm một đơn 200 cho khách C để tổng cũng thành 750:

```sql
START TRANSACTION;

INSERT INTO orders (customer_id, order_date, total_amount) VALUES (3, '2024-05-01', 200);

SELECT c.customer_id, c.customer_name, SUM(o.total_amount) AS total
FROM customers AS c
INNER JOIN orders AS o ON o.customer_id = c.customer_id
GROUP BY c.customer_id, c.customer_name
HAVING SUM(o.total_amount) = (
    SELECT MAX(t.total)
    FROM (SELECT SUM(total_amount) AS total FROM orders GROUP BY customer_id) AS t
);

ROLLBACK;
```

**Kết quả:**

```text
+-------------+---------------+-------+
| customer_id | customer_name | total |
+-------------+---------------+-------+
|           1 | Khách A       |   750 |
|           3 | Khách C       |   750 |
+-------------+---------------+-------+
2 rows in set
```

### 3.4. So sánh trong HAVING

**Ví dụ:** tìm phòng ban có lương trung bình lớn hơn mức trung bình của tất cả nhân viên trong công ty.

```sql
SELECT department_id, AVG(salary) AS avg_department
FROM employees
GROUP BY department_id
HAVING AVG(salary) > (SELECT AVG(salary) FROM employees);
```

**Kết quả:**

```text
+---------------+-----------------+
| department_id | avg_department  |
+---------------+-----------------+
|          NULL | 14000000.000000 |
|             2 | 14333333.333333 |
+---------------+-----------------+
2 rows in set
```

- `AVG(salary)` ở `SELECT` và `HAVING` tính cho **từng phòng**, vì có `GROUP BY`.
- `(SELECT AVG(salary) FROM employees)` không có `GROUP BY` nên tính cho **cả công ty**.
- Có một dòng `department_id` là `NULL`: đó là nhóm những người chưa có phòng (chỉ có Nam, 14 triệu). Nếu chỉ muốn phòng thật thì thêm `WHERE department_id IS NOT NULL` vào truy vấn **cha**.

---

## 4. Trả về một cột với nhiều dòng

### 4.1. Dùng IN

**Ví dụ:** một phòng ban có thể có từ 0 tới nhiều nhân viên. Lọc ra các phòng ban **đã có** nhân viên.

```sql
SELECT *
FROM departments
WHERE id IN (SELECT department_id FROM employees);
```

**Kết quả:**

```text
+----+-------------------------+
| id | department_name         |
+----+-------------------------+
|  1 | Nhân sự                 |
|  2 | Công nghệ thông tin     |
|  3 | Tài chính               |
+----+-------------------------+
3 rows in set
```

Truy vấn con ra danh sách `(1, 2, 2, 3, NULL, 2, 3)`. Phòng 4 (Marketing) không có trong danh sách nên bị loại.

> [!WARNING]
> Nhiều người viết thêm `DISTINCT` trong truy vấn con của `IN`. Điều đó **không cần thiết**, vì `IN` chỉ hỏi có hay không, danh sách trùng cũng ra cùng kết quả. Cũng để ý tên cột: ở `departments` là `id`, còn ở `employees` là `department_id`.

### 4.2. Tìm phòng chưa có nhân viên: bẫy NOT IN

Đổi `IN` thành `NOT IN` để tìm phòng **chưa có** nhân viên:

```sql
SELECT *
FROM departments
WHERE id NOT IN (SELECT department_id FROM employees);
```

**Kết quả:**

```text
Empty set
```

![4 khác 1, 2, 3 đều đúng nhưng 4 khác NULL là không biết nên cả điều kiện không đúng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/06-not-in-null.png)

Kết quả rỗng, dù rõ ràng Marketing chưa có ai. Thủ phạm là Nam: danh sách có một giá trị `NULL`, mà `4 NOT IN (..., NULL)` ra `NULL` chứ không phải đúng ([bài 2, mục 8.4](./02-data-manipulation.md#84-bẫy-not-in-khi-danh-sách-có-null)). Hai cách sửa:

```sql
-- Cách 1: loại NULL khỏi danh sách
SELECT * FROM departments
WHERE id NOT IN (SELECT department_id FROM employees WHERE department_id IS NOT NULL);

-- Cách 2: dùng NOT EXISTS, không bị ảnh hưởng bởi NULL
SELECT * FROM departments AS d
WHERE NOT EXISTS (SELECT 1 FROM employees AS e WHERE e.department_id = d.id);
```

**Kết quả:**

```text
+----+-----------------+
| id | department_name |
+----+-----------------+
|  4 | Marketing       |
+----+-----------------+
+----+-----------------+
| id | department_name |
+----+-----------------+
|  4 | Marketing       |
+----+-----------------+
```

### 4.3. Bẫy gõ nhầm tên cột trong truy vấn con

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Câu dưới muốn tìm nhân viên có phòng ban hợp lệ, nhưng gõ nhầm: bảng `departments` **không có** cột `department_id` (cột đúng là `id`). Ta mong đợi một lỗi, nhưng:

```sql
SELECT name
FROM employees
WHERE department_id IN (SELECT department_id FROM departments);
```

**Kết quả:**

```text
+----------------------+
| name                 |
+----------------------+
| Nguyễn Văn An        |
| Trần Thị Bình        |
| Lê Quốc Cường        |
| Phạm Hồng Đăng       |
| Đỗ Thị Mai           |
| Vũ Minh Tú           |
+----------------------+
6 rows in set
```

**Không báo lỗi gì.** Khi không tìm thấy cột ở bảng bên trong, MySQL **tìm tiếp ở truy vấn cha**, và `employees` có cột `department_id`. Điều kiện trở thành `department_id IN (department_id)`, luôn đúng với mọi người có phòng.

> [!CAUTION]
> Ở câu `SELECT` thì chỉ ra kết quả sai, còn ở câu `DELETE` thì có thể **xóa nhầm gần như cả bảng**. Cách phòng tránh: luôn ghi bí danh trong truy vấn con. Viết `(SELECT d.department_id FROM departments AS d)` thì MySQL báo `ERROR 1054` ngay.

### 4.4. Dùng ANY, ALL

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Ngoài `IN`, danh sách nhiều dòng còn dùng được với `ANY` và `ALL`. Ví dụ tìm người có lương cao hơn **tất cả** nhân viên phòng Tài chính:

```sql
SELECT name, salary
FROM employees
WHERE salary > ALL (SELECT salary FROM employees WHERE department_id = 3);
```

**Kết quả:**

```text
+---------------------+-------------+
| name                | salary      |
+---------------------+-------------+
| Nguyễn Văn An       | 12000000.00 |
| Trần Thị Bình       | 15000000.00 |
| Lê Quốc Cường       | 13000000.00 |
| Hoàng Văn Nam       | 14000000.00 |
| Đỗ Thị Mai          | 15000000.00 |
+---------------------+-------------+
5 rows in set
```

Chi tiết về `ANY`, `ALL` đã học ở [bài 3, mục 7](./03-functions-and-set-operations.md#7-so-sánh-với-any-và-all).

---

## 5. Trả về nhiều dòng với nhiều cột

### 5.1. Người có lương cao nhất mỗi phòng

**Ví dụ:** tìm những nhân viên có lương cao nhất của **mỗi phòng ban**. Trong một phòng có nhiều người cùng lương cao nhất thì liệt kê tất cả.

Bước một, tìm mức lương cao nhất của mỗi phòng:

```sql
SELECT department_id, MAX(salary) AS max_salary
FROM employees
GROUP BY department_id;
```

**Kết quả:**

```text
+---------------+-------------+
| department_id | max_salary  |
+---------------+-------------+
|          NULL | 14000000.00 |
|             1 | 12000000.00 |
|             2 | 15000000.00 |
|             3 | 11000000.00 |
+---------------+-------------+
4 rows in set
```

Bước hai, tìm nhân viên có **cặp** (phòng, lương) nằm trong danh sách trên:

```sql
SELECT *
FROM employees
WHERE (department_id, salary) IN (
    SELECT department_id, MAX(salary)
    FROM employees
    GROUP BY department_id
);
```

**Kết quả:**

```text
+----+----------------------+-------------+---------------+
| id | name                 | salary      | department_id |
+----+----------------------+-------------+---------------+
|  1 | Nguyễn Văn An        | 12000000.00 |             1 |
|  2 | Trần Thị Bình        | 15000000.00 |             2 |
|  4 | Phạm Hồng Đăng       | 11000000.00 |             3 |
|  6 | Đỗ Thị Mai           | 15000000.00 |             2 |
|  7 | Vũ Minh Tú           | 11000000.00 |             3 |
+----+----------------------+-------------+---------------+
5 rows in set
```

![So từng cặp phòng và lương của nhân viên với danh sách lương cao nhất mỗi phòng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/06-subquery-row.png)

**Giải thích:**

- `(department_id, salary)` gọi là **bộ giá trị** (row). Cả hai phần phải cùng khớp với **một dòng** của danh sách. Số cột hai bên phải bằng nhau, nếu không báo `ERROR 1241`.
- Bình và Mai cùng 15 triệu ở phòng 2 nên **đều được lấy**, đúng yêu cầu của đề.
- Nam không có mặt, vì cặp `(NULL, 14000000)` so với chính nó vẫn ra `NULL`.

**Vì sao không so riêng cột lương?** Viết `WHERE salary IN (SELECT MAX(salary) ... GROUP BY department_id)` thì nếu phòng 2 có người lương 12 triệu, người đó cũng được chọn, chỉ vì 12 triệu tình cờ là mức cao nhất của phòng 1. Phải so **cả cặp** mới đúng.

> [!NOTE]
> Dấu `=` chỉ dùng được khi truy vấn con trả về **đúng một dòng**. Ở đây truy vấn con trả về **nhiều dòng** (mỗi phòng một dòng), nên phải dùng `IN`.

### 5.2. Dùng = thay cho IN thì sao?

Thử thay `IN` bằng dấu `=`:

```sql
SELECT name, department_id, salary
FROM employees
WHERE (department_id, salary) = (
    SELECT department_id, MAX(salary)
    FROM employees
    GROUP BY department_id
);
```

```text
ERROR 1242 (21000): Subquery returns more than 1 row
```

> [!WARNING]
> Có nhiều phòng nên truy vấn con ra nhiều dòng, dấu `=` không biết so với dòng nào. Phải dùng `IN` như mục 5.1.

---

## 6. Truy vấn con tạo bảng ảo

### 6.1. Đặt truy vấn con trong FROM hoặc JOIN

Kết quả của `SELECT` cũng có dòng, có cột, nên dùng được **như một bảng**. Bảng này chỉ tồn tại trong lúc câu lệnh chạy, gọi là **bảng dẫn xuất** (derived table), tài liệu này còn gọi là **bảng ảo**.

**Ví dụ:** cũng bài toán lương cao nhất mỗi phòng, giải bằng cách nối với bảng ảo.

```sql
SELECT e.name, e.department_id, e.salary, sub.max_salary
FROM employees AS e
INNER JOIN (
    SELECT department_id, MAX(salary) AS max_salary
    FROM employees
    GROUP BY department_id
) AS sub ON e.department_id = sub.department_id AND e.salary = sub.max_salary;
```

**Kết quả:**

```text
+----------------------+---------------+-------------+-------------+
| name                 | department_id | salary      | max_salary  |
+----------------------+---------------+-------------+-------------+
| Nguyễn Văn An        |             1 | 12000000.00 | 12000000.00 |
| Trần Thị Bình        |             2 | 15000000.00 | 15000000.00 |
| Phạm Hồng Đăng       |             3 | 11000000.00 | 11000000.00 |
| Đỗ Thị Mai           |             2 | 15000000.00 | 15000000.00 |
| Vũ Minh Tú           |             3 | 11000000.00 | 11000000.00 |
+----------------------+---------------+-------------+-------------+
5 rows in set
```

Ưu điểm so với cách dùng `IN`: lấy thêm được các cột của bảng ảo, ví dụ `max_salary`. Có `max_salary` rồi thì dễ tính chênh lệch của từng người so với mức cao nhất phòng.

> [!IMPORTANT]
> Bảng ảo **bắt buộc có bí danh**, dù không dùng tới. Thiếu `AS sub` sẽ báo `ERROR 1248: Every derived table must have its own alias`. Cột tính bằng hàm cũng nên đặt tên (`AS max_salary`) để bên ngoài gọi được.

### 6.2. Tính hàm gộp của hàm gộp

Không viết được `AVG(COUNT(*))`, vì hàm gộp không lồng nhau. Bảng ảo giải quyết được: đếm trước, rồi lấy trung bình của các số đếm. Trung bình mỗi phòng (có người) có bao nhiêu nhân viên?

```sql
SELECT AVG(t.employee_count) AS avg_per_department
FROM (
    SELECT department_id, COUNT(*) AS employee_count
    FROM employees
    WHERE department_id IS NOT NULL
    GROUP BY department_id
) AS t;
```

**Kết quả:**

```text
+--------------------+
| avg_per_department |
+--------------------+
|             2.0000 |
+--------------------+
1 row in set
```

Ba phòng có 1, 3 và 2 người, trung bình là 2.

### 6.3. Viết gọn bằng WITH

Từ MySQL 8, có thể tách truy vấn con ra phía trước và đặt tên bằng `WITH`, gọi là **CTE** (common table expression):

```sql
WITH dept_max AS (
    SELECT department_id, MAX(salary) AS max_salary
    FROM employees
    GROUP BY department_id
)
SELECT e.name, e.salary
FROM employees AS e
INNER JOIN dept_max AS m
        ON e.department_id = m.department_id AND e.salary = m.max_salary;
```

**Kết quả:**

```text
+----------------------+-------------+
| name                 | salary      |
+----------------------+-------------+
| Nguyễn Văn An        | 12000000.00 |
| Trần Thị Bình        | 15000000.00 |
| Phạm Hồng Đăng       | 11000000.00 |
| Đỗ Thị Mai           | 15000000.00 |
| Vũ Minh Tú           | 11000000.00 |
+----------------------+-------------+
5 rows in set
```

![Bước 1 tạo tờ nháp dept_max, bước 2 ghép nhân viên với tờ nháp ra 5 người](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/06-cte.png)

Kết quả giống mục 6.1, nhưng đọc được **từ trên xuống** thay vì từ trong ra ngoài, và dùng lại `dept_max` nhiều lần trong câu được. Câu có từ hai tầng truy vấn con trở lên thì nên dùng cách này.

---

## 7. Truy vấn con phụ thuộc truy vấn cha

### 7.1. So với trung bình của chính phòng mình

**Ví dụ:** tìm các nhân viên có lương thấp hơn lương trung bình **theo phòng ban của họ**.

Khác với mục 3.1, mốc so sánh **thay đổi theo từng người**: người phòng 2 so với trung bình phòng 2, người phòng 3 so với trung bình phòng 3. Truy vấn con phải biết đang xét ai, nên nó dùng cột của truy vấn cha:

```sql
SELECT a.id, a.name, a.salary
FROM employees AS a
WHERE a.salary < (
    SELECT AVG(b.salary)
    FROM employees AS b
    WHERE b.department_id = a.department_id
);
```

**Kết quả:**

```text
+----+---------------------+-------------+
| id | name                | salary      |
+----+---------------------+-------------+
|  3 | Lê Quốc Cường       | 13000000.00 |
+----+---------------------+-------------+
1 row in set
```

![Với mỗi nhân viên, truy vấn con tính lại lương trung bình của phòng người đó](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/06-subquery-correlated.png)

**MySQL làm như vòng lặp:**

| Đang xét `a` | Truy vấn con tính | So sánh | Chọn? |
| :--- | :--- | :--- | :---: |
| An, phòng 1, 12 triệu | Trung bình phòng 1 = 12 | 12 < 12 sai | Không |
| Bình, phòng 2, 15 triệu | Trung bình phòng 2 = 14,33 | 15 < 14,33 sai | Không |
| Cường, phòng 2, 13 triệu | Trung bình phòng 2 = 14,33 | 13 < 14,33 đúng | **Có** |
| Đăng, phòng 3, 11 triệu | Trung bình phòng 3 = 11 | 11 < 11 sai | Không |
| Nam, chưa có phòng | Không có dòng nào khớp, ra `NULL` | `NULL` | Không |
| Mai, phòng 2, 15 triệu | Trung bình phòng 2 = 14,33 (tính lại) | 15 < 14,33 sai | Không |
| Tú, phòng 3, 11 triệu | Trung bình phòng 3 = 11 (tính lại) | 11 < 11 sai | Không |

Hai bí danh `a` và `b` là bắt buộc vì cả trong lẫn ngoài đều dùng bảng `employees`. Dấu hiệu nhận biết truy vấn con phụ thuộc: bên trong có nhắc tới bí danh của **bên ngoài** (`a.department_id`), tách riêng ra chạy sẽ báo lỗi.

### 7.2. Truy vấn con trong SELECT

**Ví dụ:** hiển thị ngày đặt hàng gần nhất của mỗi khách hàng.

```sql
SELECT c.customer_id, c.customer_name,
       (SELECT MAX(o.order_date)
        FROM orders AS o
        WHERE o.customer_id = c.customer_id) AS last_order_date
FROM customers AS c;
```

**Kết quả:**

```text
+-------------+---------------+-----------------+
| customer_id | customer_name | last_order_date |
+-------------+---------------+-----------------+
|           1 | Khách A       | 2024-03-12      |
|           2 | Khách B       | 2024-02-20      |
|           3 | Khách C       | 2024-04-18      |
|           4 | Khách D       | NULL            |
+-------------+---------------+-----------------+
4 rows in set
```

- Với mỗi khách, truy vấn con tìm ngày lớn nhất trong các đơn **của khách đó**.
- Khách D chưa có đơn nào, `MAX` trên tập rỗng ra `NULL`, nhưng khách D **vẫn xuất hiện**. Truy vấn con trong `SELECT` không làm mất dòng của truy vấn cha, giống như `LEFT JOIN`.

> [!NOTE]
> Truy vấn con trong `SELECT` phải trả về **tối đa một dòng**, một cột. Không có dòng nào thì được `NULL`, không lỗi. Có từ hai dòng trở lên thì báo `ERROR 1242`.

```sql
SELECT c.customer_name,
       (SELECT o.order_date FROM orders AS o WHERE o.customer_id = c.customer_id) AS order_date
FROM customers AS c;
```

```text
ERROR 1242 (21000): Subquery returns more than 1 row
```

---

## 8. Hiệu năng và thay thế bằng JOIN

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. Vì sao truy vấn con phụ thuộc có thể chậm?

Truy vấn con độc lập chỉ tính **một lần**. Truy vấn con phụ thuộc phải tính lại cho **mỗi dòng** của truy vấn cha. Bảng 20.000 nhân viên thì tính 20.000 lần, mỗi lần lại đọc bảng để lấy trung bình.

Thử đo ở ví dụ mục 7.1 với một bảng 20.000 dòng, 200 phòng ban (trên máy của người viết, số của bạn sẽ khác nhưng tỷ lệ tương tự):

| Cách viết | Không có chỉ mục ở cột phòng ban | Có chỉ mục ở cột phòng ban |
| :--- | ---: | ---: |
| Truy vấn con phụ thuộc | **2 phút 10 giây** | 1,48 giây |
| `JOIN` với bảng ảo đã tính sẵn trung bình | **0,02 giây** | 0,02 giây |

Viết lại bằng `JOIN`: tính trung bình của **mọi phòng một lần** vào bảng ảo, rồi nối.

```sql
SELECT a.id, a.name, a.salary
FROM employees AS a
INNER JOIN (
    SELECT department_id, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department_id
) AS t ON t.department_id = a.department_id
WHERE a.salary < t.avg_salary;
```

**Kết quả:**

```text
+----+---------------------+-------------+
| id | name                | salary      |
+----+---------------------+-------------+
|  3 | Lê Quốc Cường       | 13000000.00 |
+----+---------------------+-------------+
1 row in set
```

![Truy vấn con phụ thuộc tính lại cho từng dòng, JOIN với bảng ảo chỉ tính một lần cho mỗi phòng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/06-subquery-vs-join.png)

### 8.2. Không phải lúc nào JOIN cũng nhanh hơn

> [!NOTE]
> Hay có người nói "truy vấn con luôn chạy lặp cho mỗi dòng, `JOIN` thì chỉ chạy một lần". Điều này đúng với truy vấn con **phụ thuộc**, nhưng không đúng cho **mọi** truy vấn con trên MySQL 8:
> - `IN (SELECT ...)` và `EXISTS (...)` thường được MySQL **tự chuyển** thành phép nối, nên nhanh tương đương ([bài 5, mục 11.2](./05-joins.md#112-khách-hàng-từng-đặt-hàng-trong-năm-khác-2007)).
> - Truy vấn con **độc lập** ra một giá trị thì chỉ tính một lần, không có lý do gì để đổi.
> - Loại đáng lo là truy vấn con **phụ thuộc** có hàm gộp, chạy trên nhiều dòng, nhất là khi thiếu chỉ mục.
>
> Đừng đoán, hãy dùng `EXPLAIN`: thấy chữ **`DEPENDENT SUBQUERY`** ở cột `select_type` nghĩa là truy vấn con bị chạy lặp lại.

### 8.3. Đếm số đơn hàng của mỗi khách: hai cách viết

**Cách 1: truy vấn con trong `SELECT`**

```sql
SELECT c.customer_id, c.customer_name,
       (SELECT COUNT(*) FROM orders AS o WHERE o.customer_id = c.customer_id) AS order_count
FROM customers AS c;
```

**Kết quả:**

```text
+-------------+---------------+-------------+
| customer_id | customer_name | order_count |
+-------------+---------------+-------------+
|           1 | Khách A       |           2 |
|           2 | Khách B       |           1 |
|           3 | Khách C       |           3 |
|           4 | Khách D       |           0 |
+-------------+---------------+-------------+
4 rows in set
```

**Cách 2: thay bằng `JOIN`**

```sql
SELECT c.customer_id, c.customer_name, COUNT(o.order_id) AS order_count
FROM customers AS c
LEFT JOIN orders AS o ON o.customer_id = c.customer_id
GROUP BY c.customer_id, c.customer_name;
```

**Kết quả:**

```text
+-------------+---------------+-------------+
| customer_id | customer_name | order_count |
+-------------+---------------+-------------+
|           1 | Khách A       |           2 |
|           2 | Khách B       |           1 |
|           3 | Khách C       |           3 |
|           4 | Khách D       |           0 |
+-------------+---------------+-------------+
4 rows in set
```

Khi chuyển từ truy vấn con sang `JOIN`, có **hai điều dễ sai**:

- Phải dùng **`LEFT JOIN`**, nếu dùng `INNER JOIN` thì khách D biến mất.
- Phải dùng **`COUNT(o.order_id)`**, nếu dùng `COUNT(*)` thì khách D ra 1 thay vì 0 ([bài 5, mục 4.3](./05-joins.md#43-đếm-với-left-join-count-hay-countcột)).

> [!NOTE]
> Không cần bọc bảng vào truy vấn con nếu không lọc hay tính gì thêm. Viết `LEFT JOIN (SELECT customer_id, order_id FROM orders) AS o` cho cùng kết quả với `LEFT JOIN orders AS o`, chỉ dài hơn.

### 8.4. Bẫy cộng thừa khi JOIN nhiều bảng

Giờ cần **hai** con số cho mỗi khách: tổng tiền đơn hàng và tổng tiền đã trả. Nối cả hai bảng rồi `SUM`:

```sql
SELECT c.customer_name, SUM(o.total_amount) AS ordered, SUM(p.amount) AS paid
FROM customers AS c
LEFT JOIN orders AS o ON o.customer_id = c.customer_id
LEFT JOIN payments AS p ON p.customer_id = c.customer_id
GROUP BY c.customer_id, c.customer_name;
```

**Kết quả:**

```text
+---------------+---------+------+
| customer_name | ordered | paid |
+---------------+---------+------+
| Khách A       |    1500 | 1000 |
| Khách B       |     500 |  500 |
| Khách C       |     550 | NULL |
| Khách D       |    NULL | NULL |
+---------------+---------+------+
4 rows in set
```

Khách A thực ra chỉ đặt 750 và trả 500, nhưng kết quả ra **1500** và **1000**, gấp đôi. Lý do: khách A có 2 đơn hàng và 2 lần trả tiền, nối lại thành 2 x 2 = 4 dòng, mỗi số bị cộng hai lần.

![2 đơn hàng nối với 2 lần trả tiền thành 4 dòng, mỗi số bị cộng hai lần](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/06-join-fanout.png)

Cách đúng là **tính tổng riêng từng bảng trước** bằng bảng ảo, rồi mới nối:

```sql
SELECT c.customer_name,
       IFNULL(o.ordered, 0) AS ordered,
       IFNULL(p.paid, 0) AS paid
FROM customers AS c
LEFT JOIN (SELECT customer_id, SUM(total_amount) AS ordered FROM orders GROUP BY customer_id) AS o
       ON o.customer_id = c.customer_id
LEFT JOIN (SELECT customer_id, SUM(amount) AS paid FROM payments GROUP BY customer_id) AS p
       ON p.customer_id = c.customer_id;
```

**Kết quả:**

```text
+---------------+---------+------+
| customer_name | ordered | paid |
+---------------+---------+------+
| Khách A       |     750 |  500 |
| Khách B       |     500 |  500 |
| Khách C       |     550 |    0 |
| Khách D       |       0 |    0 |
+---------------+---------+------+
4 rows in set
```

> [!CAUTION]
> Đây là lỗi rất nguy hiểm trong báo cáo doanh thu, vì câu lệnh không báo lỗi và con số trông vẫn hợp lý. Dấu hiệu: nối từ **hai bảng "nhiều"** trở lên vào cùng một bảng rồi dùng `SUM` hoặc `COUNT`.

### 8.5. Lưu kết quả vào biến

**Ví dụ:** liệt kê đơn có phí vận chuyển cao hơn trung bình, kèm mức chênh lệch. Giá trị trung bình cần dùng hai chỗ, nên lưu vào **biến** `@a`:

```sql
SET @a = (SELECT ROUND(AVG(freight), 2) FROM sales_order);

SELECT order_id, freight, ROUND(freight - @a, 2) AS diff_freight
FROM sales_order
WHERE freight > (SELECT AVG(freight) FROM sales_order);
```

**Kết quả:**

```text
+----------+---------+--------------+
| order_id | freight | diff_freight |
+----------+---------+--------------+
|    10250 |   65.83 |        25.31 |
|    10251 |   41.34 |         0.82 |
|    10252 |   51.30 |        10.78 |
|    10253 |   58.17 |        17.65 |
+----------+---------+--------------+
4 rows in set
```

Biến bắt đầu bằng `@` tồn tại trong phiên kết nối hiện tại. Tuy nhiên cách này cần **hai câu lệnh**, nên không dùng được ở nơi chỉ nhận một câu truy vấn. Viết trong một câu bằng cách nối với bảng ảo chỉ có một dòng:

```sql
SELECT s.order_id, s.freight, ROUND(s.freight - t.avg_freight, 2) AS diff_freight
FROM sales_order AS s
CROSS JOIN (SELECT AVG(freight) AS avg_freight FROM sales_order) AS t
WHERE s.freight > t.avg_freight;
```

**Kết quả:**

```text
+----------+---------+--------------+
| order_id | freight | diff_freight |
+----------+---------+--------------+
|    10250 |   65.83 |        25.31 |
|    10251 |   41.34 |         0.82 |
|    10252 |   51.30 |        10.78 |
|    10253 |   58.17 |        17.65 |
+----------+---------+--------------+
4 rows in set
```

Bảng ảo `t` chỉ có một dòng nên `CROSS JOIN` không làm tăng số dòng, chỉ gắn thêm cột trung bình vào mỗi đơn.

---

## 9. Truy vấn con trong INSERT, UPDATE, DELETE

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Truy vấn con không chỉ dùng trong `SELECT`. `INSERT INTO ... SELECT` đã học ở [bài 2, mục 3.1](./02-data-manipulation.md#31-insert-into-select). Dưới đây là `UPDATE` và `DELETE`.

**`UPDATE`:** tăng 10% lương cho nhân viên phòng "Tài chính", chỉ biết tên phòng chứ không biết mã.

```sql
START TRANSACTION;

UPDATE employees
SET salary = salary * 1.10
WHERE department_id = (SELECT id FROM departments WHERE department_name = 'Tài chính');

SELECT name, salary FROM employees WHERE department_id = 3;

ROLLBACK;
```

**Kết quả:**

```text
+----------------------+-------------+
| name                 | salary      |
+----------------------+-------------+
| Phạm Hồng Đăng       | 12100000.00 |
| Vũ Minh Tú           | 12100000.00 |
+----------------------+-------------+
2 rows in set
```

**`DELETE`:** xóa các khách hàng chưa từng đặt hàng.

```sql
START TRANSACTION;

DELETE FROM customers
WHERE customer_id NOT IN (SELECT customer_id FROM orders WHERE customer_id IS NOT NULL);

SELECT * FROM customers;

ROLLBACK;
```

**Kết quả:**

```text
+-------------+---------------+
| customer_id | customer_name |
+-------------+---------------+
|           1 | Khách A       |
|           2 | Khách B       |
|           3 | Khách C       |
+-------------+---------------+
3 rows in set
```

**Giới hạn riêng của MySQL:** không được vừa sửa một bảng, vừa đọc chính bảng đó trong truy vấn con. Ví dụ tăng lương cho người dưới mức trung bình:

```sql
UPDATE employees
SET salary = salary * 1.10
WHERE salary < (SELECT AVG(salary) FROM employees);
```

```text
ERROR 1093 (HY000): You can't specify target table 'employees' for update in FROM clause
```

Cách vượt qua là bọc thêm một lớp bảng ảo, để MySQL tính xong giá trị trung bình và **cất vào bảng tạm** trước khi sửa:

```sql
START TRANSACTION;

UPDATE employees
SET salary = salary * 1.10
WHERE salary < (SELECT t.avg_salary FROM (SELECT AVG(salary) AS avg_salary FROM employees) AS t);

SELECT name, salary FROM employees;

ROLLBACK;
```

**Kết quả:**

```text
+----------------------+-------------+
| name                 | salary      |
+----------------------+-------------+
| Nguyễn Văn An        | 13200000.00 |
| Trần Thị Bình        | 15000000.00 |
| Lê Quốc Cường        | 13000000.00 |
| Phạm Hồng Đăng       | 12100000.00 |
| Hoàng Văn Nam        | 14000000.00 |
| Đỗ Thị Mai           | 15000000.00 |
| Vũ Minh Tú           | 12100000.00 |
+----------------------+-------------+
7 rows in set
```

An, Đăng và Tú (dưới 13 triệu) được tăng 10%. Nếu chạy trong MySQL Workbench mà gặp `Error 1175`, đó là safe update mode vì điều kiện không dùng khóa, xem cách xử lý ở [bài 2, mục 3.3](./02-data-manipulation.md#33-chế-độ-cập-nhật-an-toàn-safe-update-mode).

> [!TIP]
> Trước khi chạy `UPDATE`, `DELETE` có truy vấn con, hãy đổi thành `SELECT` với **cùng điều kiện** để xem những dòng nào sẽ bị tác động. Bẫy gõ nhầm tên cột ở [mục 4.3](#43-bẫy-gõ-nhầm-tên-cột-trong-truy-vấn-con) nguy hiểm nhất chính là ở đây.

---

## 10. Ví dụ phỏng vấn: lương cao thứ hai

*Phần nâng cao, lần đầu học có thể bỏ qua.*

> Tìm **mức lương cao thứ hai** trong bảng `employees`. Nếu không có thì trả về `NULL`.

**Cách sai hay gặp:** `ORDER BY salary DESC LIMIT 1 OFFSET 1`. Có hai người cùng 15 triệu nên dòng thứ hai **vẫn là 15 triệu**:

```sql
SELECT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;
```

**Kết quả:**

```text
+-------------+
| salary      |
+-------------+
| 15000000.00 |
+-------------+
1 row in set
```

![Bảy mức lương giảm dần, dòng thứ hai vẫn là 15, mức thứ hai là 14](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/06-second-highest.png)

**Cách 1:** mức cao nhất trong số các mức **nhỏ hơn mức cao nhất**.

```sql
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```

**Kết quả:**

```text
+----------------+
| second_highest |
+----------------+
|    14000000.00 |
+----------------+
1 row in set
```

Nếu mọi người cùng một mức lương, `MAX` trên tập rỗng ra `NULL`, đúng yêu cầu của đề.

**Cách 2:** bỏ trùng bằng `DISTINCT` rồi bỏ qua mức đầu tiên. Cách này dễ mở rộng thành "cao thứ N" bằng cách đổi `OFFSET` thành N trừ 1:

```sql
SELECT (
    SELECT DISTINCT salary
    FROM employees
    ORDER BY salary DESC
    LIMIT 1 OFFSET 1
) AS second_highest;
```

**Kết quả:**

```text
+----------------+
| second_highest |
+----------------+
|    14000000.00 |
+----------------+
1 row in set
```

Bọc thêm một lớp `SELECT (...)` để khi không có mức thứ hai thì ra một dòng `NULL`, thay vì không có dòng nào.

---

## 11. Lỗi thường gặp

| # | Lỗi | Hậu quả | Cách đúng |
| :---: | :--- | :--- | :--- |
| 1 | Dùng `=`, `>` với truy vấn con ra nhiều dòng | `ERROR 1242: Subquery returns more than 1 row` | `IN`, `ANY`, `ALL`, hoặc `MAX`, `MIN`, `LIMIT 1` |
| 2 | Truy vấn con lấy nhiều cột nhưng vế trái chỉ có một | `ERROR 1241: Operand should contain 1 column(s)` | Chỉ lấy đúng số cột cần so |
| 3 | Bảng ảo không có bí danh | `ERROR 1248` | `(SELECT ...) AS t` |
| 4 | `UPDATE`, `DELETE` đọc lại chính bảng đang sửa | `ERROR 1093` | Bọc thêm một lớp bảng ảo |
| 5 | `LIMIT` trong truy vấn con của `IN` | `ERROR 1235`, MySQL chưa hỗ trợ | Đưa vào bảng ảo rồi `JOIN`, hoặc dùng `=` với `LIMIT 1` |
| 6 | `NOT IN` với danh sách có `NULL` | Luôn rỗng | `IS NOT NULL` trong truy vấn con, hoặc `NOT EXISTS` |
| 7 | Gõ nhầm tên cột trong truy vấn con | Không báo lỗi, MySQL lấy cột của truy vấn cha | Luôn ghi bí danh `d.id` |
| 8 | `WHERE salary > AVG(salary)` | `ERROR 1111` | `WHERE salary > (SELECT AVG(salary) FROM ...)` |
| 9 | Tìm lương cao nhất mỗi phòng mà chỉ so cột lương | Lẫn người của phòng khác | So cả cặp `(department_id, salary)` |
| 10 | `LIMIT 1` để tìm người đứng đầu | Bỏ sót người đồng hạng | So với giá trị `MAX` |
| 11 | Truy vấn con phụ thuộc trên bảng lớn | Rất chậm | `JOIN` với bảng ảo đã tính sẵn, thêm chỉ mục |
| 12 | Đổi sang `INNER JOIN` khi thay truy vấn con trong `SELECT` | Mất dòng không khớp | `LEFT JOIN` |
| 13 | Nối hai bảng "nhiều" rồi `SUM` | Số tiền bị nhân lên | Tính tổng riêng từng bảng trước khi nối |
| 14 | Quên điều kiện liên hệ với bảng ngoài | Mọi dòng nhận cùng một giá trị | Thêm `WHERE b.x = a.x` |

---

## 12. Tổng hợp cú pháp

| Mục đích | Cú pháp |
| :--- | :--- |
| So với một giá trị | `WHERE a > (SELECT AVG(a) FROM t)` |
| Nằm trong danh sách | `WHERE a IN (SELECT b FROM t)` |
| Không nằm trong danh sách | `WHERE a NOT IN (SELECT b FROM t WHERE b IS NOT NULL)` |
| So nhiều cột | `WHERE (a, b) IN (SELECT x, MAX(y) FROM t GROUP BY x)` |
| So nhóm với toàn bộ | `GROUP BY a HAVING AVG(b) > (SELECT AVG(b) FROM t)` |
| Bảng ảo | `FROM (SELECT ...) AS t` |
| CTE (MySQL 8) | `WITH t AS (SELECT ...) SELECT ... FROM t` |
| Phụ thuộc truy vấn cha | `WHERE a.x < (SELECT AVG(b.x) FROM t AS b WHERE b.g = a.g)` |
| Trong `SELECT` | `SELECT a.id, (SELECT COUNT(*) FROM b WHERE b.a_id = a.id) AS n FROM a` |
| Kiểm tra tồn tại | `WHERE EXISTS (SELECT 1 FROM b WHERE b.a_id = a.id)` |
| Lưu vào biến | `SET @v = (SELECT AVG(a) FROM t);` |

---

## 13. Tóm tắt nhanh

> [!NOTE]
> - Truy vấn con là câu `SELECT` trong ngoặc, nằm trong câu lệnh khác. **Đọc từ trong ra ngoài**.
> - **Số dòng, số cột** trả về quyết định cách dùng: một giá trị thì `=`, `>`; nhiều dòng thì `IN`, `ANY`, `ALL`; nhiều cột thì so theo cặp; cả bảng thì đặt trong `FROM` và **phải có bí danh**.
> - Truy vấn con ra một giá trị mà không có dòng nào thì là `NULL`, có nhiều dòng thì `ERROR 1242`.
> - `NOT IN` gặp `NULL` thì rỗng, ưu tiên `NOT EXISTS`. **Luôn ghi bí danh** trong truy vấn con để không bị lấy nhầm cột của truy vấn cha.
> - **Độc lập** thì tính một lần. **Phụ thuộc** thì tính lại cho mỗi dòng, có thể rất chậm trên bảng lớn.
> - Thay truy vấn con phụ thuộc bằng `JOIN` với bảng ảo đã tính sẵn. Nhớ `LEFT JOIN` để không mất dòng, `COUNT(cột)` thay cho `COUNT(*)`.
> - Không nối nhiều bảng "nhiều" rồi mới `SUM`, hãy tính tổng từng bảng trước.
> - MySQL không cho sửa một bảng trong khi truy vấn con đọc chính bảng đó, phải bọc thêm một lớp bảng ảo.

---

## 14. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.
>
> Các ví dụ trong bài đã thêm và sửa dữ liệu, nên hãy chạy lại script ở [mục 1](#1-chuẩn-bị-dữ-liệu) trước khi làm để kết quả giống lời giải.

### 14.1. Dễ: Dùng = hay IN?

Chọn `=`, `IN` hoặc `EXISTS` cho từng chỗ trống, và nói vì sao:

1. `WHERE salary ___ (SELECT MAX(salary) FROM employees)`
2. `WHERE department_id ___ (SELECT id FROM departments WHERE department_name LIKE '%n%')`
3. `WHERE ___ (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id)`

<details>
<summary><b>Gợi ý</b></summary>

Hỏi: truy vấn con có thể trả về nhiều nhất mấy dòng, mấy cột?

</details>

<details>
<summary><b>Lời giải</b></summary>

1. **`=`**: `MAX` không có `GROUP BY` luôn cho đúng một dòng.
2. **`IN`**: có thể nhiều phòng thỏa điều kiện. Dùng `=` thì hôm nay may ra chạy, mai thêm phòng mới là lỗi 1242.
3. **`EXISTS`**: chỉ hỏi có hay không, không so giá trị nào.

</details>

### 14.2. Vừa: Ba câu hỏi, ba kiểu truy vấn con

Viết câu lệnh:

1. Nhân viên có lương thấp hơn mức trung bình của **toàn công ty**.
2. Khách hàng có tổng tiền đặt hàng từ 600 trở lên: in tên và tổng tiền.
3. Với mỗi khách có đơn hàng: ngày đặt đơn **gần nhất**, và số tiền của đơn đó.

<details>
<summary><b>Gợi ý</b></summary>

Câu 2: tính tổng theo khách trong `FROM` rồi nối lại lấy tên. Câu 3: truy vấn con trả về cặp (khách, ngày lớn nhất), so bằng `(customer_id, order_date) IN (...)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
SELECT name, salary FROM employees
WHERE salary < (SELECT AVG(salary) FROM employees);
```

**Kết quả:**

```text
+----------------+-------------+
| name           | salary      |
+----------------+-------------+
| Nguyễn Văn An  | 12000000.00 |
| Phạm Hồng Đăng | 11000000.00 |
| Vũ Minh Tú     | 11000000.00 |
+----------------+-------------+
3 rows in set
```

```sql
SELECT c.customer_name, t.total
FROM customers AS c
JOIN (
    SELECT customer_id, SUM(total_amount) AS total
    FROM orders
    GROUP BY customer_id
) AS t ON t.customer_id = c.customer_id
WHERE t.total >= 600;
```

**Kết quả:**

```text
+---------------+-------+
| customer_name | total |
+---------------+-------+
| Khách A       |   750 |
+---------------+-------+
1 row in set
```

```sql
SELECT customer_id, order_date, total_amount
FROM orders
WHERE (customer_id, order_date) IN (
    SELECT customer_id, MAX(order_date) FROM orders GROUP BY customer_id
);
```

**Kết quả:**

```text
+-------------+------------+--------------+
| customer_id | order_date | total_amount |
+-------------+------------+--------------+
|           1 | 2024-03-12 |          450 |
|           2 | 2024-02-20 |          500 |
|           3 | 2024-04-18 |          250 |
+-------------+------------+--------------+
3 rows in set
```

Câu 3 không thể viết gọn thành `SELECT customer_id, MAX(order_date), total_amount ... GROUP BY customer_id`: với mỗi nhóm, MySQL không biết `total_amount` lấy của đơn nào, nên báo lỗi 1055.

</details>

### 14.3. Khó: Người lương cao nhất từng phòng

In tên phòng, tên nhân viên, mức lương của người lương **cao nhất** mỗi phòng. Bằng nhau thì in hết. Phòng không có ai thì không in. Viết theo hai cách: truy vấn con phụ thuộc, và hàm cửa sổ.

<details>
<summary><b>Gợi ý</b></summary>

Cách 1: giữ nhân viên có lương bằng `MAX(salary)` của **chính phòng đó**. Cách 2: `RANK() OVER (PARTITION BY department_id ORDER BY salary DESC)` rồi lọc hạng 1. Hàm cửa sổ không đặt trong `WHERE` được, nên phải bọc thêm một tầng.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
SELECT d.department_name, e.name, e.salary
FROM employees AS e
JOIN departments AS d ON d.id = e.department_id
WHERE e.salary = (SELECT MAX(x.salary) FROM employees AS x WHERE x.department_id = e.department_id)
ORDER BY d.id, e.name;
```

**Kết quả:**

```text
+---------------------+----------------+-------------+
| department_name     | name           | salary      |
+---------------------+----------------+-------------+
| Nhân sự             | Nguyễn Văn An  | 12000000.00 |
| Công nghệ thông tin | Đỗ Thị Mai     | 15000000.00 |
| Công nghệ thông tin | Trần Thị Bình  | 15000000.00 |
| Tài chính           | Phạm Hồng Đăng | 11000000.00 |
| Tài chính           | Vũ Minh Tú     | 11000000.00 |
+---------------------+----------------+-------------+
5 rows in set
```

```sql
WITH ranked AS (
    SELECT name, salary, department_id,
           RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS salary_rank
    FROM employees
    WHERE department_id IS NOT NULL
)
SELECT d.department_name, r.name, r.salary
FROM ranked AS r
JOIN departments AS d ON d.id = r.department_id
WHERE r.salary_rank = 1
ORDER BY d.id, r.name;
```

**Kết quả:**

```text
+---------------------+----------------+-------------+
| department_name     | name           | salary      |
+---------------------+----------------+-------------+
| Nhân sự             | Nguyễn Văn An  | 12000000.00 |
| Công nghệ thông tin | Đỗ Thị Mai     | 15000000.00 |
| Công nghệ thông tin | Trần Thị Bình  | 15000000.00 |
| Tài chính           | Phạm Hồng Đăng | 11000000.00 |
| Tài chính           | Vũ Minh Tú     | 11000000.00 |
+---------------------+----------------+-------------+
5 rows in set
```

Hai cách ra cùng kết quả, có cả hai người đồng hạng. Đổi `RANK` thành `ROW_NUMBER` thì mỗi phòng chỉ còn một người, và ai được chọn khi đồng hạng là không chắc chắn. Đây là câu hỏi phỏng vấn rất phổ biến, nên thuộc cả hai cách.

</details>

### 14.4. Luyện thêm: năm câu đoán kết quả

Che đáp án lại, viết kết quả ra giấy rồi mới mở. Mỗi câu gài đúng một chỗ hay nhầm.

**Câu 1.**

```sql
SELECT name
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees)
ORDER BY id;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+---------------+
| name          |
+---------------+
| Trần Thị Bình |
| Hoàng Văn Nam |
| Đỗ Thị Mai    |
+---------------+
3 rows in set
```

Lương trung bình đúng 13 triệu. Lê Quốc Cường lương **bằng** 13 triệu nên không thỏa dấu `>`. Còn lại Bình, Nam và Mai.

</details>

**Câu 2.**

```sql
SELECT department_name
FROM departments
WHERE id NOT IN (SELECT department_id FROM employees);
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
Empty set
```

Không có dòng nào, dù rõ ràng Marketing chưa có ai. Trong danh sách có `NULL` của Hoàng Văn Nam, và `4 NOT IN (1, 2, 3, NULL)` cho ra `NULL` chứ không phải đúng. Thêm `WHERE department_id IS NOT NULL` vào truy vấn con, hoặc dùng `NOT EXISTS`.

</details>

**Câu 3.**

```sql
SELECT customer_name,
       (SELECT COUNT(*) FROM orders o WHERE o.customer_id = c.customer_id) AS orders_count
FROM customers c
ORDER BY customer_id;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+---------------+--------------+
| customer_name | orders_count |
+---------------+--------------+
| Khách A       |            2 |
| Khách B       |            1 |
| Khách C       |            3 |
| Khách D       |            0 |
+---------------+--------------+
4 rows in set
```

Truy vấn con chạy lại cho từng khách. Khách D không có đơn nào nhưng vẫn có mặt với số 0, vì `COUNT` trên không dòng nào thì ra 0. Đổi `COUNT(*)` thành `SUM(total_amount)` thì khách D sẽ là `NULL`.

</details>

**Câu 4.**

```sql
SELECT name
FROM employees
WHERE salary = (SELECT salary FROM employees WHERE department_id = 2);
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
ERROR 1242 (21000): Subquery returns more than 1 row
```

Lỗi 1242: phòng 2 có ba người nên truy vấn con trả về ba dòng, trong khi dấu `=` chỉ so được với một giá trị. Dùng `IN` nếu muốn so với bất kỳ giá trị nào trong đó.

</details>

**Câu 5.**

```sql
SELECT customer_name
FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id AND o.total_amount >= 450)
ORDER BY customer_id;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+---------------+
| customer_name |
+---------------+
| Khách A       |
| Khách B       |
+---------------+
2 rows in set
```

`EXISTS` chỉ hỏi "có hay không", nên mỗi khách hiện nhiều nhất một lần dù có bao nhiêu đơn thỏa điều kiện. Khách A có đơn 450, khách B có đơn 500. `SELECT 1` hay `SELECT *` bên trong đều cho kết quả như nhau.

</details>

---

## 15. Câu hỏi ôn tập

> Tự trả lời trước rồi bấm vào từng câu để xem đáp án.

### Khái niệm và kết quả trả về

<details>
<summary><b>Câu 1:</b> Truy vấn con là gì? Có thể đặt ở những vị trí nào?</summary>

Là một câu `SELECT` lồng trong ngoặc của một câu lệnh khác. Đặt được trong `WHERE`, `HAVING`, `FROM`, `JOIN`, `SELECT`, và trong các lệnh `INSERT`, `UPDATE`, `DELETE`.

</details>

<details>
<summary><b>Câu 2:</b> Truy vấn con độc lập khác truy vấn con phụ thuộc thế nào? Làm sao nhận biết nhanh?</summary>

Truy vấn con độc lập chạy một mình được, chỉ tính một lần. Truy vấn con phụ thuộc dùng cột của truy vấn cha nên không chạy riêng được, và về ý nghĩa thì tính lại cho mỗi dòng của truy vấn cha. Nhận biết: bên trong có nhắc tới bí danh của bảng bên ngoài.

</details>

<details>
<summary><b>Câu 3:</b> Tìm nhân viên có lương cao hơn lương trung bình. Vì sao không viết <code>WHERE salary &gt; AVG(salary)</code>?</summary>

`WHERE` chạy trước khi tính hàm gộp nên báo `ERROR 1111`. Viết đúng: `WHERE salary > (SELECT AVG(salary) FROM employees)`.

</details>

<details>
<summary><b>Câu 4:</b> Khi nào gặp lỗi <code>Subquery returns more than 1 row</code>? Sửa thế nào?</summary>

Khi dùng `=`, `>`, `<`... hoặc đặt trong `SELECT` một truy vấn con trả về nhiều dòng. Sửa tùy ý định: dùng `IN` nếu muốn so với cả danh sách, dùng `MAX`, `MIN` hoặc `LIMIT 1` nếu chỉ cần một giá trị.

</details>

<details>
<summary><b>Câu 5:</b> Truy vấn con dùng với dấu <code>=</code> mà không trả về dòng nào thì sao?</summary>

Được coi là `NULL`, không báo lỗi. So sánh với `NULL` không bao giờ đúng nên truy vấn cha không chọn dòng nào.

</details>

<details>
<summary><b>Câu 6:</b> Tìm phòng ban có lương trung bình cao hơn trung bình toàn công ty.</summary>

```sql
SELECT department_id, AVG(salary) AS avg_department
FROM employees
GROUP BY department_id
HAVING AVG(salary) > (SELECT AVG(salary) FROM employees);
```

`AVG` ngoài tính theo từng nhóm, `AVG` trong truy vấn con tính cho cả bảng vì không có `GROUP BY`.

</details>

<details>
<summary><b>Câu 7:</b> Tìm khách có tổng đơn hàng lớn nhất bằng <code>ORDER BY SUM(...) DESC LIMIT 1</code> có nhược điểm gì?</summary>

Nếu có nhiều khách cùng tổng cao nhất thì chỉ lấy được một người. Muốn lấy đủ thì dùng `HAVING SUM(total_amount) = (tổng lớn nhất)`, với tổng lớn nhất được tính từ một bảng ảo.

</details>

<details>
<summary><b>Câu 8:</b> <code>DISTINCT</code> trong <code>IN (SELECT DISTINCT ...)</code> có cần không?</summary>

Không. `IN` chỉ kiểm tra có nằm trong danh sách hay không, danh sách có giá trị trùng cũng cho cùng kết quả.

</details>

<details>
<summary><b>Câu 9:</b> Tìm phòng ban chưa có nhân viên bằng <code>NOT IN (SELECT department_id FROM employees)</code> ra rỗng. Vì sao?</summary>

Vì có nhân viên chưa có phòng, danh sách chứa `NULL`. `x NOT IN (..., NULL)` không bao giờ là đúng nên mọi dòng bị loại. Sửa bằng `WHERE department_id IS NOT NULL` trong truy vấn con, hoặc dùng `NOT EXISTS`.

</details>

<details>
<summary><b>Câu 10:</b> Truy vấn con dùng một cột không tồn tại trong bảng của nó, nhưng có trong bảng của truy vấn cha. Chuyện gì xảy ra?</summary>

Không báo lỗi. MySQL lấy cột của truy vấn cha, nên điều kiện như `a.x IN (SELECT x FROM b)` thành luôn đúng với `x` khác `NULL`, miễn là `b` có dòng. Rất nguy hiểm trong `DELETE`. Phòng tránh bằng cách ghi bí danh: `SELECT b.x`.

</details>

### Nhiều cột và bảng ảo

<details>
<summary><b>Câu 11:</b> Lỗi <code>Operand should contain 1 column(s)</code> nghĩa là gì?</summary>

Số cột hai vế không bằng nhau, thường do truy vấn con lấy nhiều cột (hoặc `SELECT *`) trong khi vế trái chỉ có một cột. Sửa bằng cách chỉ lấy đúng cột cần so, hoặc viết vế trái thành bộ giá trị `(a, b)`.

</details>

<details>
<summary><b>Câu 12:</b> Tìm nhân viên có lương cao nhất mỗi phòng, lấy đủ người đồng hạng.</summary>

```sql
SELECT *
FROM employees
WHERE (department_id, salary) IN (
    SELECT department_id, MAX(salary) FROM employees GROUP BY department_id
);
```

Hoặc `JOIN` với bảng ảo chứa `department_id` và `MAX(salary)`.

</details>

<details>
<summary><b>Câu 13:</b> Ở câu trên, vì sao phải so cả cặp <code>(department_id, salary)</code> chứ không chỉ <code>salary</code>?</summary>

Vì chỉ so lương thì một người có lương trùng với mức cao nhất của **phòng khác** cũng được chọn. So cả cặp mới bảo đảm lương đó là cao nhất của chính phòng họ.

</details>

<details>
<summary><b>Câu 14:</b> Thay <code>IN</code> bằng <code>=</code> ở câu trên có được không?</summary>

Không, khi có từ hai phòng trở lên. Truy vấn con trả về mỗi phòng một dòng nên báo `ERROR 1242`. Dấu `=` chỉ dùng được khi truy vấn con ra đúng một dòng.

</details>

<details>
<summary><b>Câu 15:</b> Bảng ảo (derived table) là gì? Yêu cầu bắt buộc khi viết là gì?</summary>

Là truy vấn con đặt trong `FROM` hoặc `JOIN`, kết quả được dùng như một bảng tạm trong lúc câu lệnh chạy. Bắt buộc phải có bí danh, thiếu thì báo `ERROR 1248`.

</details>

<details>
<summary><b>Câu 16:</b> Tính trung bình số nhân viên của các phòng. Vì sao không viết <code>AVG(COUNT(*))</code>?</summary>

Hàm gộp không lồng nhau được. Phải đếm từng phòng trong một bảng ảo, rồi tính `AVG` của cột đếm ở bên ngoài.

</details>

<details>
<summary><b>Câu 17:</b> <code>WITH ... AS (...)</code> dùng để làm gì? Có từ phiên bản nào?</summary>

Đặt tên cho một truy vấn con và viết nó ra phía trước (gọi là CTE), giúp câu dài đọc từ trên xuống và dùng lại được nhiều lần. MySQL hỗ trợ từ phiên bản 8.0.

</details>

### Phụ thuộc và hiệu năng

<details>
<summary><b>Câu 18:</b> Viết câu tìm phòng ban chưa có nhân viên bằng <code>NOT EXISTS</code>. Đây là truy vấn con độc lập hay phụ thuộc?</summary>

```sql
SELECT *
FROM departments AS d
WHERE NOT EXISTS (SELECT 1 FROM employees AS e WHERE e.department_id = d.id);
```

Là truy vấn con phụ thuộc, vì bên trong dùng `d.id` của truy vấn cha. Cách này không bị ảnh hưởng bởi `NULL` như `NOT IN`.

</details>

<details>
<summary><b>Câu 19:</b> Hiển thị ngày đặt hàng gần nhất của mỗi khách, kể cả khách chưa đặt lần nào.</summary>

```sql
SELECT c.customer_id, c.customer_name,
       (SELECT MAX(o.order_date) FROM orders AS o
        WHERE o.customer_id = c.customer_id) AS last_order_date
FROM customers AS c;
```

Khách chưa đặt hàng có giá trị `NULL`. Viết bằng `LEFT JOIN` kèm `GROUP BY` và `MAX(o.order_date)` cũng ra cùng kết quả.

</details>

<details>
<summary><b>Câu 20:</b> Tìm nhân viên có lương thấp hơn trung bình của chính phòng họ.</summary>

```sql
SELECT a.id, a.name
FROM employees AS a
WHERE a.salary < (
    SELECT AVG(b.salary) FROM employees AS b
    WHERE b.department_id = a.department_id
);
```

</details>

<details>
<summary><b>Câu 21:</b> Viết lại câu trên bằng <code>JOIN</code>. Vì sao thường nhanh hơn trên bảng lớn?</summary>

```sql
SELECT a.id, a.name
FROM employees AS a
INNER JOIN (
    SELECT department_id, AVG(salary) AS avg_salary
    FROM employees GROUP BY department_id
) AS t ON t.department_id = a.department_id
WHERE a.salary < t.avg_salary;
```

Bảng ảo tính trung bình mỗi phòng đúng một lần, còn truy vấn con phụ thuộc tính lại cho từng nhân viên.

</details>

<details>
<summary><b>Câu 22:</b> <code>JOIN</code> có luôn nhanh hơn truy vấn con không?</summary>

Không. MySQL 8 thường tự chuyển `IN` và `EXISTS` thành phép nối, và truy vấn con độc lập chỉ tính một lần. Loại dễ chậm là truy vấn con phụ thuộc có hàm gộp trên nhiều dòng. Nên kiểm tra bằng `EXPLAIN`, tìm chữ `DEPENDENT SUBQUERY`.

</details>

<details>
<summary><b>Câu 23:</b> Truy vấn con trong <code>SELECT</code> phải thỏa điều kiện gì?</summary>

Trả về một cột và tối đa một dòng cho mỗi dòng của truy vấn cha. Không có dòng nào thì ra `NULL`, có nhiều dòng thì báo `ERROR 1242`.

</details>

<details>
<summary><b>Câu 24:</b> Chuyển <code>(SELECT COUNT(*) FROM orders o WHERE o.customer_id = c.customer_id)</code> sang <code>JOIN</code> cần lưu ý gì?</summary>

Dùng `LEFT JOIN` để giữ khách chưa có đơn, và dùng `COUNT(o.order_id)` thay cho `COUNT(*)` để khách đó ra 0 thay vì 1. Nhớ `GROUP BY` theo khách.

</details>

<details>
<summary><b>Câu 25:</b> Nối <code>customers</code> với cả <code>orders</code> và <code>payments</code> rồi <code>SUM</code> thì ra số sai. Vì sao? Sửa thế nào?</summary>

Khách có 2 đơn và 2 lần trả tiền sẽ thành 4 dòng sau khi nối, mỗi số tiền bị cộng 2 lần. Sửa bằng cách tính tổng từng bảng trong bảng ảo riêng (mỗi khách một dòng), rồi mới nối.

</details>

### Sửa dữ liệu và câu hỏi phỏng vấn

<details>
<summary><b>Câu 26:</b> Vì sao <code>UPDATE employees SET ... WHERE salary &lt; (SELECT AVG(salary) FROM employees)</code> báo lỗi trên MySQL?</summary>

MySQL không cho đọc lại chính bảng đang sửa trong truy vấn con, báo `ERROR 1093`. Bọc thêm một lớp bảng ảo: `(SELECT t.a FROM (SELECT AVG(salary) AS a FROM employees) AS t)`, khi đó giá trị được tính xong và cất vào bảng tạm trước khi sửa.

</details>

<details>
<summary><b>Câu 27:</b> Lỗi <code>This version of MySQL doesn't yet support 'LIMIT &amp; IN/ALL/ANY/SOME subquery'</code> xử lý thế nào?</summary>

MySQL không cho dùng `LIMIT` trực tiếp trong truy vấn con của `IN`. Đưa truy vấn con có `LIMIT` thành bảng ảo rồi `JOIN`, hoặc nếu chỉ cần một dòng thì dùng `=` với `LIMIT 1`.

</details>

<details>
<summary><b>Câu 28:</b> Tìm mức lương cao thứ hai. Vì sao <code>ORDER BY salary DESC LIMIT 1 OFFSET 1</code> có thể sai?</summary>

Nếu hai người cùng lương cao nhất thì dòng thứ hai vẫn là mức cao nhất. Cách đúng:

```sql
SELECT MAX(salary)
FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);
```

Hoặc thêm `DISTINCT` trước khi dùng `OFFSET`.

</details>

<details>
<summary><b>Câu 29:</b> Trước khi chạy một câu <code>DELETE</code> có truy vấn con, nên kiểm tra thế nào?</summary>

Đổi `DELETE FROM` thành `SELECT * FROM` với cùng điều kiện để xem đúng những dòng sẽ bị xóa. Có thể chạy trong `START TRANSACTION`, kiểm tra lại, rồi mới `COMMIT` hoặc `ROLLBACK`.

</details>

<details>
<summary><b>Câu 30:</b> Khi nào nên dùng biến <code>@a</code>, khi nào nên dùng bảng ảo để dùng lại một giá trị nhiều lần?</summary>

Biến cần một câu `SET` riêng nên chỉ hợp khi chạy nhiều lệnh trong cùng phiên. Bảng ảo một dòng kết hợp `CROSS JOIN`, hoặc `WITH`, làm được trong một câu duy nhất nên dùng được ở mọi nơi.

</details>

> [!TIP]
> **Muốn đi sâu hơn:** luyện với nhóm LeetCode [truy vấn con](../leetcode/subqueries/0176-second-highest-salary.md). [CTE](./11-common-table-expressions.md) giúp câu dài dễ đọc và duyệt được cây thư mục, [window function](./10-window-functions.md) thay được nhiều truy vấn con chạy lặp.

---

| [« Bài 5: Kết hợp nhiều bảng](./05-joins.md) | [Về đầu trang](#bài-6-truy-vấn-con-subqueries) | [Bài 7: Chỉ mục »](./07-indexes.md) |
| :--- | :---: | ---: |
