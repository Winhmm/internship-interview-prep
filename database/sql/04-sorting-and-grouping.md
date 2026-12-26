# Bài 4: Sắp xếp và gom nhóm dữ liệu (Sorting and Grouping)

> **Database · SQL · Bài 4/16**
>
> Bài này nối tiếp [bài 3 về hàm và phép toán tập hợp](./03-functions-and-set-operations.md). Nội dung gồm: sắp xếp kết quả bằng `ORDER BY`, lấy một phần kết quả bằng `LIMIT`, `OFFSET`, gom dữ liệu thành nhóm để thống kê bằng `GROUP BY`, lọc nhóm bằng `HAVING`, và **thứ tự thực thi** của câu lệnh SQL, chìa khóa để hiểu vì sao câu này chạy được còn câu kia báo lỗi. Bài tiếp theo: [Kết hợp nhiều bảng với JOIN](./05-joins.md).

**Sau bài này bạn sẽ nắm được:**

- [x] Sắp xếp theo một hoặc nhiều cột, theo biểu thức, theo bí danh, theo thứ tự ưu tiên tự đặt bằng `CASE`
- [x] Lấy top N và phân trang bằng `LIMIT`, `OFFSET`, tránh lỗi trùng dòng giữa các trang
- [x] Gom nhóm bằng `GROUP BY` rồi đếm, tính tổng, tính trung bình **cho từng nhóm**
- [x] Hiểu lỗi `1055 ... only_full_group_by` và cách sửa đúng
- [x] Phân biệt `WHERE` với `HAVING`, biết khi nào dùng cái nào, khi nào dùng cả hai
- [x] Thuộc thứ tự thực thi `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `ORDER BY`, `LIMIT`
- [x] Giải bài toán "lần cuối cùng mỗi xe được sử dụng"

**Bản đồ bài học:**

```mermaid
mindmap
  root((Sắp xếp và nhóm))
    ORDER BY
      ASC, DESC
      Nhiều cột
      Biểu thức, bí danh
      CASE
      Vị trí cột
      NULL
    LIMIT
      Top N
      OFFSET, phân trang
    GROUP BY
      Hàm gộp theo nhóm
      Nhiều cột
      only_full_group_by
    HAVING
      Lọc nhóm
      Khác với WHERE
    Thứ tự thực thi
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Chạy script ở [mục 1](#1-chuẩn-bị-dữ-liệu). Bài này chỉ đọc dữ liệu, không sửa gì, nên chạy script một lần là đủ.
> 2. Phần khó nhất là `GROUP BY`. Khi dạy, hãy viết 5 dòng của bảng `employees` ra giấy, **xếp chung các dòng cùng phòng ban thành từng chồng**, rồi hỏi "mỗi chồng còn lại một dòng thì cột lương ghi số nào?". Tự trả lời được câu đó là hiểu lỗi `1055`.
> 3. Học thuộc [thứ tự thực thi ở mục 5](#5-thứ-tự-thực-thi-câu-lệnh-sql). Hầu hết câu hỏi "vì sao báo lỗi" trong bài đều trả lời được từ thứ tự này.

> [!NOTE]
> Mọi câu lệnh và kết quả trong bài đã được chạy thật trên **MySQL 8.0.46** với cấu hình mặc định. Nếu câu truy vấn không có `ORDER BY`, thứ tự dòng trên máy bạn có thể khác nhưng tập các dòng thì giống.

> [!NOTE]
> **Kiến thức cần có trước:** [bài 2, mục 5 về hàm gộp](./02-data-manipulation.md#5-hàm-gộp-aggregation).
>
> **Cách làm theo:** chạy script dữ liệu ở [mục 1](#1-chuẩn-bị-dữ-liệu) **một lần** trước khi gõ các ví dụ. Khối lệnh nào có những tên chung chung như `table_name`, `column1`, `condition` thì đó là **khuôn mẫu cú pháp** để đọc, không phải để chạy.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuẩn bị dữ liệu](#1-chuẩn-bị-dữ-liệu)
2. [Sắp xếp với ORDER BY](#2-sắp-xếp-với-order-by)
3. [Gom nhóm với GROUP BY](#3-gom-nhóm-với-group-by)
4. [Lọc nhóm với HAVING](#4-lọc-nhóm-với-having)
5. [Thứ tự thực thi câu lệnh SQL](#5-thứ-tự-thực-thi-câu-lệnh-sql)
6. [Ví dụ thực tế: lần cuối mỗi xe được sử dụng](#6-ví-dụ-thực-tế-lần-cuối-mỗi-xe-được-sử-dụng)
7. [Lỗi thường gặp](#7-lỗi-thường-gặp)
8. [Tổng hợp cú pháp](#8-tổng-hợp-cú-pháp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Cuối tháng, chị chủ ba chi nhánh đưa bạn một xấp 300 tờ hóa đơn và hỏi: *"Mỗi chi nhánh bán được bao nhiêu? Chi nhánh nào trên 50 triệu? Xếp từ cao xuống thấp giúp chị."*

Bạn sẽ làm gì? Chắc chắn là **chia hóa đơn thành ba chồng** theo chi nhánh, **cộng** từng chồng, **bỏ** chồng nào dưới 50 triệu, rồi **xếp** các con số theo thứ tự.

Bốn việc đó chính là `GROUP BY`, `SUM`, `HAVING` và `ORDER BY`. Bạn vốn đã biết làm, bài này chỉ dạy cách nói cho MySQL hiểu.

![Xấp hóa đơn lộn xộn được chia vào ba khay theo chi nhánh rồi cộng từng khay](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/04-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Sắp xếp (`ORDER BY`)** | Quyết định dòng nào đứng trước | Xếp hàng theo chiều cao |
| **Tăng dần / giảm dần (`ASC` / `DESC`)** | Từ nhỏ tới lớn / từ lớn tới nhỏ | Bảng xếp hạng là giảm dần |
| **Gom nhóm (`GROUP BY`)** | Chia các dòng thành từng chồng theo một tiêu chí | Chia hóa đơn theo chi nhánh |
| **Lọc nhóm (`HAVING`)** | Bỏ những **chồng** không đạt | Bỏ chi nhánh dưới 50 triệu |
| **Lọc dòng (`WHERE`)** | Bỏ những **tờ** không đạt, trước khi chia chồng | Bỏ hóa đơn đã hủy |
| **Phân trang (`LIMIT`, `OFFSET`)** | Mỗi lần chỉ lấy một phần | Trang 1, trang 2 của Google |
| **Thứ tự thực thi** | Thứ tự MySQL làm việc, khác thứ tự bạn viết | Công thức ghi món, bếp nấu theo trình tự riêng |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 2.2, 2.7, 3.1 đến 3.3, 4.1, 4.2 | Sắp xếp, đếm theo nhóm, lọc nhóm |
| **Lần hai** | 2.3 đến 2.6, 3.4 đến 3.6, 4.3, 4.4, 5 | Hiểu thứ tự thực thi, hết sợ lỗi 1055 |
| **Khi ôn phỏng vấn** | 2.8, 2.9, 3.7, 3.8, 4.5, 6 | Bài toán thực tế |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuẩn bị dữ liệu

Bài dùng một CSDL mới tên `company`, gồm sáu bảng. Trừ `orders` có khóa ngoại tới `customers`, các bảng còn lại độc lập với nhau, mỗi bảng phục vụ một nhóm ví dụ:

| Bảng | Số dòng | Dùng cho |
| :--- | :---: | :--- |
| `customers` | 9 | Sắp xếp theo cột, theo `CASE` |
| `orders` | 8 | Sắp xếp và gom nhóm theo ngày |
| `products` | 12 | Sắp xếp theo giá sau giảm, `LIMIT`, `OFFSET` |
| `instructor` | 13 | `GROUP BY` cơ bản (cùng dữ liệu giảng viên của [bài 1](./01-fundamentals.md#2-dữ-liệu-mẫu-dùng-trong-bài)) |
| `employees` | 39 | `GROUP BY` nhiều cột, `HAVING`, thứ tự thực thi |
| `bikes` | 8 | Ví dụ tổng hợp cuối bài |

<details>
<summary><b>Bấm để mở script tạo CSDL <code>company</code></b> (chép toàn bộ và chạy một lần)</summary>

```sql
DROP DATABASE IF EXISTS company;
CREATE DATABASE company CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE company;

CREATE TABLE customers (
    customer_id INT AUTO_INCREMENT,
    customer_name VARCHAR(100),
    city VARCHAR(50),
    country VARCHAR(50),
    customer_type VARCHAR(20),
    PRIMARY KEY (customer_id)
);

CREATE TABLE orders (
    order_id INT AUTO_INCREMENT,
    customer_id INT,
    order_date DATE,
    amount INT,
    PRIMARY KEY (order_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

CREATE TABLE products (
    id INT AUTO_INCREMENT,
    name VARCHAR(100),
    price INT,
    discount INT,
    PRIMARY KEY (id)
);

CREATE TABLE instructor (
    id INT AUTO_INCREMENT,
    full_name VARCHAR(50) NOT NULL,
    dept_name VARCHAR(50),
    salary DECIMAL(12,2),
    PRIMARY KEY (id)
);

CREATE TABLE employees (
    id INT AUTO_INCREMENT,
    employee_name VARCHAR(50),
    department VARCHAR(50),
    position VARCHAR(50),
    salary INT,
    PRIMARY KEY (id)
);

CREATE TABLE bikes (
    trip_id INT AUTO_INCREMENT,
    bike_number VARCHAR(10),
    start_time DATETIME,
    end_time DATETIME,
    PRIMARY KEY (trip_id)
);

INSERT INTO customers (customer_name, city, country, customer_type) VALUES
('Alfreds Futterkiste', 'Berlin', 'Germany', 'Regular'),
('Ana Trujillo', 'México D.F.', 'Mexico', 'VIP'),
('Around the Horn', 'London', 'UK', 'Regular'),
('Blauer See', 'Mannheim', 'Germany', 'VIP'),
('Bon app', 'Marseille', 'France', 'New'),
('Island Trader', 'Cowes', 'UK', 'VIP'),
('K2 Outdoor', NULL, 'Vietnam', NULL),
('Phở Hà Nội', 'Hà Nội', 'Vietnam', 'Regular'),
('Hanson Trading', 'Seattle', 'USA', 'New');

INSERT INTO orders (customer_id, order_date, amount) VALUES
(1, '2024-03-05', 500),
(2, '2024-03-28', 1200),
(3, '2023-11-20', 300),
(2, '2025-01-10', 800),
(4, '2023-02-14', 450),
(6, '2024-12-01', 950),
(1, '2025-01-03', 700),
(8, '2024-03-15', 250);

INSERT INTO products (name, price, discount) VALUES
('Laptop', 1200, 10),
('Điện thoại', 900, 0),
('Máy tính bảng', 600, 25),
('Màn hình', 300, 5),
('Bàn phím cơ', 90, 0),
('Chuột', 25, 0),
('Tai nghe', 150, 50),
('Loa', 200, 10),
('Webcam', 80, NULL),
('Ổ cứng SSD', 120, 20),
('USB', 15, 0),
('Cáp sạc', 15, 0);

INSERT INTO instructor (full_name, dept_name, salary) VALUES
('Nguyễn Văn An', 'Khoa Công nghệ Thông tin', 25000000),
('Trần Thị Bình', 'Khoa Điện tử Viễn thông', 28000000),
('Lê Minh Cường', 'Khoa Công nghệ Thông tin', 30000000),
('Phạm Thanh Dung', 'Khoa Khoa học Máy tính', 27000000),
('Hoàng Ngọc Em', 'Khoa Kỹ thuật Máy tính', 26000000),
('Vũ Thị Phương', 'Khoa Điện tử Viễn thông', 29000000),
('Đỗ Minh Quân', 'Khoa Khoa học Dữ liệu', 32000000),
('Ngô Lan Hương', 'Khoa Khoa học Máy tính', 27500000),
('Bùi Quang Tuấn', 'Khoa Kỹ thuật Máy tính', 26800000),
('Trịnh Mai Linh', 'Khoa Công nghệ Thông tin', 31000000),
('Lý Thanh Tùng', 'Khoa Khoa học Dữ liệu', 33000000),
('Mai Thị Hoa', 'Khoa An toàn Thông tin', 28500000),
('Đinh Quốc Việt', 'Khoa An toàn Thông tin', 29500000);

INSERT INTO employees (employee_name, department, position, salary) VALUES
('Alice', 'HR', 'Manager', 7000),
('Bob', 'HR', 'Staff', 5000),
('Charlie', 'IT', 'Manager', 8000),
('David', 'IT', 'Staff', 6000),
('Emma', 'IT', 'Staff', 6200),
('Hannah', 'HR', 'Staff', 2800),
('Nina', 'HR', 'Staff', NULL),
('Frank', 'IT', 'Staff', 5500),
('Grace', 'IT', 'Staff', 7200),
('Henry', 'IT', 'Staff', 6800),
('Ivy', 'IT', 'Intern', 2500),
('Jack', 'IT', 'Staff', 9000),
('Kevin', 'Sales', 'Manager', 7500),
('Laura', 'Sales', 'Staff', 3200),
('Mike', 'Sales', 'Staff', 3500),
('Oscar', 'Sales', 'Staff', 3000),
('Paula', 'Sales', 'Staff', 4200),
('Quinn', 'Sales', 'Staff', 4800),
('Rita', 'Sales', 'Staff', 2900),
('Sam', 'Sales', 'Staff', 5100),
('Tina', 'Sales', 'Staff', 3800),
('Umar', 'Sales', 'Staff', 3300),
('Victor', 'Operations', 'Manager', 7000),
('Wendy', 'Operations', 'Staff', 6500),
('Xavier', 'Operations', 'Staff', 6300),
('Yara', 'Operations', 'Staff', 6000),
('Zack', 'Operations', 'Staff', 5800),
('Adam', 'Operations', 'Staff', 5600),
('Bella', 'Operations', 'Staff', 5400),
('Carl', 'Operations', 'Staff', 5200),
('Diana', 'Operations', 'Staff', 5000),
('Eric', 'Marketing', 'Manager', 7000),
('Fiona', 'Marketing', 'Staff', 4500),
('George', 'Marketing', 'Staff', 4300),
('Helen', 'Marketing', 'Staff', 4100),
('Ian', 'Marketing', 'Staff', 3900),
('Kevin', 'Marketing', 'Staff', 3600),
('Lily', 'Marketing', 'Intern', 2700),
('Max', NULL, 'Intern', 3500);

INSERT INTO bikes (bike_number, start_time, end_time) VALUES
('W001', '2024-08-01 07:10:00', '2024-08-01 07:35:00'),
('W002', '2024-08-01 08:00:00', '2024-08-01 08:20:00'),
('W001', '2024-08-02 17:30:00', '2024-08-02 18:05:00'),
('W003', '2024-08-02 09:15:00', '2024-08-02 09:40:00'),
('W002', '2024-08-03 06:50:00', '2024-08-03 07:15:00'),
('W001', '2024-08-03 12:00:00', '2024-08-03 12:25:00'),
('W003', '2024-08-03 21:00:00', NULL),
('W004', '2024-08-03 21:30:00', NULL);
```

</details>

> [!NOTE]
> Dữ liệu được chọn để **mọi ví dụ đều có kết quả** và đủ nhỏ để bạn tự nhẩm được. Vài chi tiết được cài sẵn vì hay gây nhầm: hai người lương bằng nhau (Alice, Victor), một người chưa có lương (Nina, `NULL`).

---

## 2. Sắp xếp với ORDER BY

### 2.1. Vì sao cần ORDER BY?

Một bảng trong cơ sở dữ liệu là **tập hợp các dòng, không có thứ tự**. Khi không viết `ORDER BY`, MySQL trả về theo thứ tự nào thuận tiện nhất cho nó. Thường thì trông giống thứ tự khóa chính, nhưng đó **không phải lời hứa**: thêm chỉ mục, thêm điều kiện, đổi phiên bản đều có thể làm thứ tự thay đổi.

> [!IMPORTANT]
> Cần thứ tự thì phải viết `ORDER BY`. Không viết nghĩa là "thứ tự nào cũng được".

```sql
SELECT column1, column2, ...
FROM table_name
ORDER BY column1 [ASC|DESC], column2 [ASC|DESC], ...;
```

| Từ khóa | Ý nghĩa | Số | Chuỗi | Ngày |
| :--- | :--- | :--- | :--- | :--- |
| `ASC` | Tăng dần, **mặc định** nếu không ghi | 1, 2, 3 | A tới Z | Cũ tới mới |
| `DESC` | Giảm dần | 3, 2, 1 | Z tới A | Mới tới cũ |

`ORDER BY` chỉ ảnh hưởng tới **kết quả hiển thị**, không làm thay đổi cách dữ liệu nằm trong bảng.

**Ví dụ:** sắp xếp khách hàng theo tên, tăng dần.

```sql
SELECT customer_id, customer_name, country
FROM customers
ORDER BY customer_name;
```

**Kết quả:**

```text
+-------------+---------------------+---------+
| customer_id | customer_name       | country |
+-------------+---------------------+---------+
|           1 | Alfreds Futterkiste | Germany |
|           2 | Ana Trujillo        | Mexico  |
|           3 | Around the Horn     | UK      |
|           4 | Blauer See          | Germany |
|           5 | Bon app             | France  |
|           9 | Hanson Trading      | USA     |
|           6 | Island Trader       | UK      |
|           7 | K2 Outdoor          | Vietnam |
|           8 | Phở Hà Nội          | Vietnam |
+-------------+---------------------+---------+
9 rows in set
```

### 2.2. Sắp xếp theo nhiều cột

**Ví dụ:** sắp xếp theo quốc gia tăng dần, trong cùng quốc gia thì theo tên giảm dần.

```sql
SELECT customer_name, country
FROM customers
ORDER BY country ASC, customer_name DESC;
```

**Kết quả:**

```text
+---------------------+---------+
| customer_name       | country |
+---------------------+---------+
| Bon app             | France  |
| Blauer See          | Germany |
| Alfreds Futterkiste | Germany |
| Ana Trujillo        | Mexico  |
| Island Trader       | UK      |
| Around the Horn     | UK      |
| Hanson Trading      | USA     |
| Phở Hà Nội          | Vietnam |
| K2 Outdoor          | Vietnam |
+---------------------+---------+
9 rows in set
```

![Cột thứ hai chỉ quyết định thứ tự của các dòng bằng nhau ở cột thứ nhất](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/04-order-by-multi.png)

**Giải thích:**

- MySQL xếp theo cột **đầu tiên** trước. Cột thứ hai chỉ được dùng để **phân định các dòng bằng nhau** ở cột thứ nhất, giống như tra danh bạ: xếp theo họ, trùng họ mới xét tới tên.
- Đổi thứ tự hai cột trong `ORDER BY` thì ra kết quả hoàn toàn khác.
- `ASC`, `DESC` có tác dụng với **từng cột một**. `ORDER BY country, customer_name DESC` nghĩa là `country` **tăng dần**, chỉ `customer_name` giảm dần. Muốn cả hai giảm dần phải ghi `DESC` hai lần.

Cột dùng để sắp xếp **không bắt buộc phải có trong `SELECT`**: `SELECT customer_name FROM customers ORDER BY country;` vẫn chạy.

### 2.3. Sắp xếp theo biểu thức

Sau `ORDER BY` có thể là một biểu thức hoặc một hàm. MySQL tính giá trị đó cho từng dòng rồi xếp theo.

**Ví dụ:** sắp xếp theo chiều dài tên.

```sql
SELECT customer_name, city,
       CHAR_LENGTH(customer_name) AS characters,
       LENGTH(customer_name) AS bytes
FROM customers
ORDER BY CHAR_LENGTH(customer_name), customer_id;
```

**Kết quả:**

```text
+---------------------+--------------+------------+-------+
| customer_name       | city         | characters | bytes |
+---------------------+--------------+------------+-------+
| Bon app             | Marseille    |          7 |     7 |
| Blauer See          | Mannheim     |         10 |    10 |
| K2 Outdoor          | NULL         |         10 |    10 |
| Phở Hà Nội          | Hà Nội       |         10 |    15 |
| Ana Trujillo        | México D.F.  |         12 |    12 |
| Island Trader       | Cowes        |         13 |    13 |
| Hanson Trading      | Seattle      |         14 |    14 |
| Around the Horn     | London       |         15 |    15 |
| Alfreds Futterkiste | Berlin       |         19 |    19 |
+---------------------+--------------+------------+-------+
9 rows in set
```

> [!NOTE]
> `ORDER BY LENGTH(customer_name)` là lỗi dễ mắc với dữ liệu tiếng Việt. `LENGTH` đếm **byte**, nên với `Phở Hà Nội` (10 ký tự nhưng 15 byte) nó sẽ xếp ngang hàng với `Around the Horn` (15 ký tự). Phải dùng `CHAR_LENGTH`, xem lại ở [bài 3, mục 4.3](./03-functions-and-set-operations.md#43-length-đếm-byte-char_length-đếm-ký-tự).

**Ví dụ:** sắp xếp đơn hàng theo năm rồi theo tháng của ngày đặt.

```sql
SELECT order_id, customer_id, order_date
FROM orders
ORDER BY YEAR(order_date), MONTH(order_date);
```

**Kết quả:**

```text
+----------+-------------+------------+
| order_id | customer_id | order_date |
+----------+-------------+------------+
|        5 |           4 | 2023-02-14 |
|        3 |           3 | 2023-11-20 |
|        1 |           1 | 2024-03-05 |
|        2 |           2 | 2024-03-28 |
|        8 |           8 | 2024-03-15 |
|        6 |           6 | 2024-12-01 |
|        4 |           2 | 2025-01-10 |
|        7 |           1 | 2025-01-03 |
+----------+-------------+------------+
8 rows in set
```

Để ý ba đơn của tháng 3/2024: ngày 05, 28, 15 **không theo thứ tự**, vì ta chỉ yêu cầu xếp tới tháng, còn ngày thì MySQL không quan tâm. Nếu muốn theo đúng thời gian, viết đơn giản là `ORDER BY order_date`, vừa đủ cả năm, tháng, ngày, vừa tận dụng được chỉ mục. `YEAR(...)`, `MONTH(...)` hữu ích khi muốn thứ tự khác lịch, ví dụ `ORDER BY MONTH(birth_date), DAY(birth_date)` để xếp danh sách **sinh nhật trong năm** không kể năm sinh.

### 2.4. Sắp xếp theo bí danh

**Ví dụ:** sắp xếp sản phẩm theo giá sau khi giảm. Cột `discount` là phần trăm giảm, nên giá cuối bằng `price * (1 - discount / 100)`. Laptop giá 1200 giảm 10% còn `1200 * 0.9 = 1080`.

```sql
SELECT id, name, price, discount,
       price * (1 - discount / 100) AS final_price
FROM products
ORDER BY final_price ASC;
```

**Kết quả:**

```text
+----+-------------------+-------+----------+-------------+
| id | name              | price | discount | final_price |
+----+-------------------+-------+----------+-------------+
|  9 | Webcam            |    80 |     NULL |        NULL |
| 11 | USB               |    15 |        0 |     15.0000 |
| 12 | Cáp sạc           |    15 |        0 |     15.0000 |
|  6 | Chuột             |    25 |        0 |     25.0000 |
|  7 | Tai nghe          |   150 |       50 |     75.0000 |
|  5 | Bàn phím cơ       |    90 |        0 |     90.0000 |
| 10 | Ổ cứng SSD        |   120 |       20 |     96.0000 |
|  8 | Loa               |   200 |       10 |    180.0000 |
|  4 | Màn hình          |   300 |        5 |    285.0000 |
|  3 | Máy tính bảng     |   600 |       25 |    450.0000 |
|  2 | Điện thoại        |   900 |        0 |    900.0000 |
|  1 | Laptop            |  1200 |       10 |   1080.0000 |
+----+-------------------+-------+----------+-------------+
12 rows in set
```

**Giải thích:**

- `ORDER BY` **dùng được bí danh** đặt trong `SELECT`, không phải viết lại cả công thức. Lý do là `ORDER BY` chạy **sau** `SELECT` ([mục 5](#5-thứ-tự-thực-thi-câu-lệnh-sql)).
- `Webcam` có `discount` là `NULL` nên giá cuối cũng là `NULL` và đứng đầu danh sách. Nếu `NULL` nghĩa là "không giảm giá" thì phải viết `price * (1 - IFNULL(discount, 0) / 100)`, khi đó Webcam có giá cuối là 80.

### 2.5. NULL đứng ở đâu?

Khi sắp xếp, MySQL coi `NULL` là **nhỏ hơn mọi giá trị**: đứng **đầu** khi `ASC`, đứng **cuối** khi `DESC`. (PostgreSQL và Oracle thì ngược lại, coi `NULL` là lớn nhất.)

Thường ta muốn dòng thiếu dữ liệu nằm cuối, kể cả khi xếp tăng dần. Mẹo là thêm một điều kiện `IS NULL` ở phía trước:

```sql
SELECT customer_name, city
FROM customers
ORDER BY city IS NULL, city;
```

**Kết quả:**

```text
+---------------------+--------------+
| customer_name       | city         |
+---------------------+--------------+
| Alfreds Futterkiste | Berlin       |
| Island Trader       | Cowes        |
| Phở Hà Nội          | Hà Nội       |
| Around the Horn     | London       |
| Blauer See          | Mannheim     |
| Bon app             | Marseille    |
| Ana Trujillo        | México D.F.  |
| Hanson Trading      | Seattle      |
| K2 Outdoor          | NULL         |
+---------------------+--------------+
9 rows in set
```

`city IS NULL` cho ra `0` với dòng có dữ liệu và `1` với dòng `NULL`. Xếp tăng dần thì nhóm `0` đứng trước nhóm `1`, trong mỗi nhóm mới xếp theo `city`.

### 2.6. Sắp xếp theo thứ tự ưu tiên với CASE

Có những thứ tự không theo bảng chữ cái, cũng không theo số, ví dụ khách VIP trước, khách thường sau, còn lại cuối cùng. Ta dùng `CASE` để **đổi mỗi loại thành một con số**, rồi sắp xếp theo con số đó.

**Ví dụ:**

```sql
SELECT customer_name, customer_type,
       CASE
           WHEN customer_type = 'VIP' THEN 1
           WHEN customer_type = 'Regular' THEN 2
           ELSE 3
       END AS customer_rank
FROM customers
ORDER BY customer_rank, customer_name;
```

**Kết quả:**

```text
+---------------------+---------------+---------------+
| customer_name       | customer_type | customer_rank |
+---------------------+---------------+---------------+
| Ana Trujillo        | VIP           |             1 |
| Blauer See          | VIP           |             1 |
| Island Trader       | VIP           |             1 |
| Alfreds Futterkiste | Regular       |             2 |
| Around the Horn     | Regular       |             2 |
| Phở Hà Nội          | Regular       |             2 |
| Bon app             | New           |             3 |
| Hanson Trading      | New           |             3 |
| K2 Outdoor          | NULL          |             3 |
+---------------------+---------------+---------------+
9 rows in set
```

![CASE đổi loại khách thành số thứ hạng, ORDER BY xếp theo số đó](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/04-order-by-case.png)

- Trong cùng một hạng, khách được xếp theo tên nhờ cột thứ hai `customer_name`.
- `K2 Outdoor` có `customer_type` là `NULL`, không bằng `VIP` cũng không bằng `Regular` nên rơi vào `ELSE`, hạng 3.
- Không muốn hiện cột `customer_rank` thì đưa thẳng `CASE ... END` vào sau `ORDER BY`.
- Trong MySQL còn cách viết ngắn là `ORDER BY FIELD(customer_type, 'VIP', 'Regular', 'New')`. Lưu ý giá trị **không có** trong danh sách được `FIELD` trả về `0`, nên đứng **đầu tiên** chứ không phải cuối.

### 2.7. LIMIT và OFFSET

`LIMIT n` chỉ lấy `n` dòng đầu của kết quả. Kết hợp với `ORDER BY` thì được **top N**.

**Ví dụ:** lấy 5 sản phẩm có giá cao nhất.

```sql
SELECT id, name, price
FROM products
ORDER BY price DESC
LIMIT 5;
```

**Kết quả:**

```text
+----+-------------------+-------+
| id | name              | price |
+----+-------------------+-------+
|  1 | Laptop            |  1200 |
|  2 | Điện thoại        |   900 |
|  3 | Máy tính bảng     |   600 |
|  4 | Màn hình          |   300 |
|  8 | Loa               |   200 |
+----+-------------------+-------+
5 rows in set
```

`OFFSET m` nghĩa là **bỏ qua `m` dòng đầu** rồi mới lấy. **Ví dụ:** lấy sản phẩm có giá cao thứ 6 đến thứ 10.

```sql
SELECT id, name, price
FROM products
ORDER BY price DESC
LIMIT 5 OFFSET 5;
```

**Kết quả:**

```text
+----+----------------+-------+
| id | name           | price |
+----+----------------+-------+
|  7 | Tai nghe       |   150 |
| 10 | Ổ cứng SSD     |   120 |
|  5 | Bàn phím cơ    |    90 |
|  9 | Webcam         |    80 |
|  6 | Chuột          |    25 |
+----+----------------+-------+
5 rows in set
```

![LIMIT 5 lấy năm dòng đầu, LIMIT 5 OFFSET 5 bỏ năm dòng đầu rồi lấy năm dòng tiếp theo](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/04-limit-offset.png)

**Phân trang** trên web chính là cách này. Trang thứ `page` (tính từ 1), mỗi trang `size` dòng:

```text
LIMIT size OFFSET (page - 1) * size
```

| Trang | Câu lệnh với `size = 5` | Lấy dòng |
| :---: | :--- | :--- |
| 1 | `LIMIT 5 OFFSET 0` | 1 đến 5 |
| 2 | `LIMIT 5 OFFSET 5` | 6 đến 10 |
| 3 | `LIMIT 5 OFFSET 10` | 11 đến 15 (ở đây chỉ còn 2 dòng, không báo lỗi) |

> [!WARNING]
> MySQL có cách viết ngắn `LIMIT 5, 10` nhưng thứ tự **ngược lại**: số đầu là số dòng **bỏ qua**, số sau là số dòng **lấy**. Câu này tương đương `LIMIT 10 OFFSET 5`. Nên viết rõ `OFFSET` để khỏi nhầm.

**Ba điều cần nhớ về `LIMIT`:**

**1. Không có `ORDER BY` thì `LIMIT` vô nghĩa.** `LIMIT 5` không kèm `ORDER BY` trả về 5 dòng **bất kỳ**, không phải 5 dòng "đầu tiên".

**2. Giá trị trùng nhau làm phân trang bị lặp hoặc sót.** `USB` và `Cáp sạc` cùng giá 15. Xếp theo mỗi `price` thì MySQL được quyền đặt món nào trước cũng được, và mỗi lần chạy với `LIMIT` khác nhau có thể đặt khác nhau. Hậu quả là một sản phẩm xuất hiện ở cả hai trang, còn món kia không xuất hiện ở đâu. Cách sửa là thêm một cột **không bao giờ trùng** (thường là khóa chính) vào cuối:

```sql
SELECT id, name, price
FROM products
ORDER BY price DESC, id
LIMIT 5 OFFSET 10;
```

**Kết quả:**

```text
+----+------------+-------+
| id | name       | price |
+----+------------+-------+
| 11 | USB        |    15 |
| 12 | Cáp sạc    |    15 |
+----+------------+-------+
2 rows in set
```

**3. `LIMIT 1` không lấy hết người đứng đầu.** Tìm sản phẩm rẻ nhất bằng `ORDER BY price LIMIT 1` chỉ ra **một** món, trong khi có hai món cùng giá 15. Muốn lấy đủ thì dùng truy vấn con:

```sql
SELECT id, name, price
FROM products
WHERE price = (SELECT MIN(price) FROM products);
```

**Kết quả:**

```text
+----+------------+-------+
| id | name       | price |
+----+------------+-------+
| 11 | USB        |    15 |
| 12 | Cáp sạc    |    15 |
+----+------------+-------+
2 rows in set
```

### 2.8. Sắp xếp theo vị trí cột

*Phần nâng cao, lần đầu học có thể bỏ qua.*

**Ví dụ:** `ORDER BY 3` nghĩa là sắp xếp theo **cột thứ 3 trong `SELECT`**, ở đây là `country`.

```sql
SELECT customer_id, customer_name, country
FROM customers
ORDER BY 3;
```

**Kết quả:**

```text
+-------------+---------------------+---------+
| customer_id | customer_name       | country |
+-------------+---------------------+---------+
|           5 | Bon app             | France  |
|           1 | Alfreds Futterkiste | Germany |
|           4 | Blauer See          | Germany |
|           2 | Ana Trujillo        | Mexico  |
|           3 | Around the Horn     | UK      |
|           6 | Island Trader       | UK      |
|           9 | Hanson Trading      | USA     |
|           7 | K2 Outdoor          | Vietnam |
|           8 | Phở Hà Nội          | Vietnam |
+-------------+---------------------+---------+
9 rows in set
```

- Số thứ tự tính theo danh sách cột trong `SELECT`, **đếm từ 1**, không phải thứ tự cột trong bảng.
- Dùng số lớn hơn số cột thì báo lỗi:

```sql
SELECT customer_id, customer_name, country
FROM customers
ORDER BY 4;
```

```text
ERROR 1054 (42S22): Unknown column '4' in 'order clause'
```

> [!CAUTION]
> Cách này tiện khi gõ nhanh để xem thử, nhưng **không nên dùng trong code thật**. Ai đó thêm một cột vào giữa `SELECT` là thứ tự sắp xếp âm thầm đổi sang cột khác mà không có lỗi nào. Hãy viết tên cột.

### 2.9. Sắp xếp chuỗi: hai điều dễ bất ngờ

*Phần nâng cao, lần đầu học có thể bỏ qua.*

**1. Số lưu dưới dạng chuỗi bị xếp sai.** Nếu cột kiểu `VARCHAR` chứa `'9'`, `'10'`, `'100'`, MySQL so từng ký tự từ trái qua, nên `'10'` đứng trước `'9'` (vì `1` nhỏ hơn `9`):

```sql
SELECT v
FROM (SELECT '9' AS v UNION SELECT '10' UNION SELECT '100' UNION SELECT '25') AS t
ORDER BY v;
```

**Kết quả:**

```text
+-----+
| v   |
+-----+
| 10  |
| 100 |
| 25  |
| 9   |
+-----+
4 rows in set
```

Muốn xếp theo giá trị số thì đổi kiểu: `ORDER BY CAST(v AS SIGNED)`. Cách tốt hơn là chọn đúng kiểu số ngay khi tạo bảng.

**2. Chữ Đ tiếng Việt.** Collation `utf8mb4_unicode_ci` của bài coi `Đ` như `D`, nên `Đạt` đứng trước `Dung`. Theo bảng chữ cái tiếng Việt, `Đ` phải đứng **sau** toàn bộ chữ `D`. MySQL 8 có sẵn collation tiếng Việt cho việc này:

```sql
SELECT n
FROM (SELECT 'Dung' AS n UNION SELECT 'Đạt' UNION SELECT 'Em' UNION SELECT 'An' UNION SELECT 'Duy') AS t
ORDER BY n;

SELECT n
FROM (SELECT 'Dung' AS n UNION SELECT 'Đạt' UNION SELECT 'Em' UNION SELECT 'An' UNION SELECT 'Duy') AS t
ORDER BY n COLLATE utf8mb4_vi_0900_ai_ci;
```

**Kết quả:**

```text
+--------+
| n      |
+--------+
| An     |
| Đạt    |
| Dung   |
| Duy    |
| Em     |
+--------+
+--------+
| n      |
+--------+
| An     |
| Dung   |
| Duy    |
| Đạt    |
| Em     |
+--------+
```

Bảng thứ hai mới đúng thứ tự tiếng Việt: `Dung`, `Duy` rồi mới tới `Đạt`.

---

## 3. Gom nhóm với GROUP BY

### 3.1. GROUP BY giải quyết vấn đề gì?

Ở [bài 2](./02-data-manipulation.md#5-hàm-gộp-aggregation), hàm gộp biến **cả bảng** thành một con số: `SELECT COUNT(*) FROM instructor;` cho biết trường có 13 giảng viên. Nhưng câu hỏi thực tế thường là "**mỗi khoa** có bao nhiêu giảng viên?". Chữ "mỗi" chính là dấu hiệu cần `GROUP BY`.

`GROUP BY` **gom các dòng có cùng giá trị vào một nhóm**, rồi hàm gộp tính riêng cho từng nhóm. **Mỗi nhóm cho ra đúng một dòng** kết quả.

**Ví dụ:** đếm số giảng viên của mỗi khoa.

```sql
SELECT dept_name, COUNT(*) AS counter
FROM instructor
GROUP BY dept_name;
```

**Kết quả:**

```text
+---------------------------------+---------+
| dept_name                       | counter |
+---------------------------------+---------+
| Khoa Công nghệ Thông tin        |       3 |
| Khoa Điện tử Viễn thông         |       2 |
| Khoa Khoa học Máy tính          |       2 |
| Khoa Kỹ thuật Máy tính          |       2 |
| Khoa Khoa học Dữ liệu           |       2 |
| Khoa An toàn Thông tin          |       2 |
+---------------------------------+---------+
6 rows in set
```

**Ví dụ:** tính tổng lương giảng viên của mỗi khoa.

```sql
SELECT dept_name, SUM(salary) AS total
FROM instructor
GROUP BY dept_name
ORDER BY total DESC;
```

**Kết quả:**

```text
+---------------------------------+-------------+
| dept_name                       | total       |
+---------------------------------+-------------+
| Khoa Công nghệ Thông tin        | 86000000.00 |
| Khoa Khoa học Dữ liệu           | 65000000.00 |
| Khoa An toàn Thông tin          | 58000000.00 |
| Khoa Điện tử Viễn thông         | 57000000.00 |
| Khoa Khoa học Máy tính          | 54500000.00 |
| Khoa Kỹ thuật Máy tính          | 52800000.00 |
+---------------------------------+-------------+
6 rows in set
```

![GROUP BY gom 13 giảng viên thành 6 nhóm theo khoa, mỗi nhóm còn một dòng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/04-group-by.png)

**MySQL làm hai bước:**

1. **Gom:** đọc 13 dòng, dòng nào cùng `dept_name` thì xếp chung một nhóm. Có 6 khoa khác nhau nên có 6 nhóm.
2. **Tính:** với mỗi nhóm, `COUNT(*)` đếm số dòng, `SUM(salary)` cộng cột lương của riêng nhóm đó.

> [!NOTE]
> **Hai điều cần để ý:**
> - `GROUP BY` **không sắp xếp** kết quả. Muốn chắc chắn khoa có tổng lương cao đứng trước thì phải thêm `ORDER BY total DESC` như trên. MySQL 5.7 trở về trước tự sắp xếp theo cột `GROUP BY`, nhưng **MySQL 8 đã bỏ hành vi này**.
> - Nếu bạn ra số hơi khác (65050000 và 58100000), đó là do đã chạy câu `UPDATE` tăng 50.000 cho các giảng viên có `id > 10` ở [bài 2, mục 3.2](./02-data-manipulation.md#32-update). Chạy lại script bài 1 để về dữ liệu gốc.

### 3.2. Dùng nhiều hàm gộp cùng lúc

Một câu `GROUP BY` có thể tính nhiều thống kê, mỗi hàm gộp là một cột:

```sql
SELECT department,
       COUNT(*) AS employees,
       COUNT(salary) AS has_salary,
       MIN(salary) AS min_salary,
       MAX(salary) AS max_salary,
       ROUND(AVG(salary), 2) AS avg_salary
FROM employees
GROUP BY department;
```

**Kết quả:**

```text
+------------+-----------+------------+------------+------------+------------+
| department | employees | has_salary | min_salary | max_salary | avg_salary |
+------------+-----------+------------+------------+------------+------------+
| HR         |         4 |          3 |       2800 |       7000 |    4933.33 |
| IT         |         8 |          8 |       2500 |       9000 |    6400.00 |
| Sales      |        10 |         10 |       2900 |       7500 |    4130.00 |
| Operations |         9 |          9 |       5000 |       7000 |    5866.67 |
| Marketing  |         7 |          7 |       2700 |       7000 |    4300.00 |
| NULL       |         1 |          1 |       3500 |       3500 |    3500.00 |
+------------+-----------+------------+------------+------------+------------+
6 rows in set
```

**Giải thích:**

- Phòng `HR` có 4 người nhưng `COUNT(salary)` chỉ ra 3, vì Nina chưa có lương (`NULL`). `COUNT(*)` đếm **dòng**, `COUNT(cột)` đếm **giá trị khác `NULL`**. Lương trung bình của HR cũng chia cho 3, không chia cho 4.
- Có một nhóm tên `NULL`: Max chưa được xếp phòng. `GROUP BY` coi **mọi `NULL` là cùng một nhóm**, khác với phép so sánh `NULL = NULL` vốn không đúng. Không muốn nhóm này thì thêm `WHERE department IS NOT NULL`.

### 3.3. Cú pháp và vị trí các mệnh đề

```sql
SELECT column1, column2, aggregate_function(column3)
FROM table_name
WHERE condition
GROUP BY column1, column2
ORDER BY column1;
```

`GROUP BY` viết **sau `WHERE`** và **trước `ORDER BY`**. Viết sai chỗ sẽ báo `ERROR 1064`.

Khi có `WHERE`, các dòng bị loại **trước khi gom**. Ví dụ đếm số người có lương trên 5000 của mỗi phòng:

```sql
SELECT department, COUNT(*) AS high_paid
FROM employees
WHERE salary > 5000
GROUP BY department;
```

**Kết quả:**

```text
+------------+-----------+
| department | high_paid |
+------------+-----------+
| HR         |         1 |
| IT         |         7 |
| Sales      |         2 |
| Operations |         8 |
| Marketing  |         1 |
+------------+-----------+
5 rows in set
```

Phòng `Marketing` chỉ còn đếm được một người. Nếu một phòng **không còn dòng nào** sau `WHERE` thì phòng đó **biến mất hẳn** khỏi kết quả, chứ không hiện với số 0, vì không có dòng nào để tạo nên nhóm. (Ở đây nhóm `NULL` đã biến mất vì Max chỉ có lương 3500.) Muốn giữ lại phòng có số 0, chuyển điều kiện vào trong hàm gộp bằng `SUM(CASE WHEN ...)` như ở [bài 3, mục 2.4](./03-functions-and-set-operations.md#24-case-không-chỉ-nằm-trong-select):

```sql
SELECT department,
       COUNT(*) AS total,
       SUM(CASE WHEN salary > 8000 THEN 1 ELSE 0 END) AS above_8000
FROM employees
GROUP BY department;
```

**Kết quả:**

```text
+------------+-------+------------+
| department | total | above_8000 |
+------------+-------+------------+
| HR         |     4 |          0 |
| IT         |     8 |          1 |
| Sales      |    10 |          0 |
| Operations |     9 |          0 |
| Marketing  |     7 |          0 |
| NULL       |     1 |          0 |
+------------+-------+------------+
6 rows in set
```

Nếu dùng `WHERE salary > 8000` thì chỉ còn lại mỗi dòng `IT`.

### 3.4. Gom nhóm theo nhiều cột

Khi `GROUP BY` có nhiều cột, hai dòng chỉ vào cùng một nhóm nếu **tất cả** các cột đó đều giống nhau.

**Ví dụ:** đếm số nhân viên theo từng phòng ban **và** từng chức vụ. Chỉ lấy năm nhân viên đầu tiên cho dễ nhìn:

```sql
SELECT department, position, COUNT(*) AS total_employees
FROM employees
WHERE id <= 5
GROUP BY department, position
ORDER BY department ASC, total_employees DESC;
```

**Kết quả:**

```text
+------------+----------+-----------------+
| department | position | total_employees |
+------------+----------+-----------------+
| HR         | Manager  |               1 |
| HR         | Staff    |               1 |
| IT         | Staff    |               2 |
| IT         | Manager  |               1 |
+------------+----------+-----------------+
4 rows in set
```

![Gom theo cặp department và position: 5 dòng thành 4 nhóm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/04-group-by-multi.png)

**Giải thích:**

- Các nhóm là những **cặp** giá trị khác nhau: `(HR, Manager)`, `(HR, Staff)`, `(IT, Manager)`, `(IT, Staff)`. Chỉ David và Emma giống nhau ở cả hai cột nên cùng nhóm.
- Thêm cột vào `GROUP BY` thì nhóm bị **chia nhỏ hơn**, số dòng kết quả tăng lên hoặc giữ nguyên, không bao giờ giảm.
- Thứ tự cột trong `GROUP BY` **không ảnh hưởng** tới kết quả: `GROUP BY position, department` cho cùng các nhóm. Muốn đổi thứ tự hiển thị thì dùng `ORDER BY`.
- Trong cùng phòng, `ORDER BY` xếp nhóm đông người trước: ở phòng `IT`, `Staff` có 2 người nên đứng trước `Manager`.

### 3.5. Gom nhóm theo biểu thức

Giống `ORDER BY`, `GROUP BY` cũng nhận biểu thức. Hay gặp nhất là thống kê theo tháng, theo năm:

```sql
SELECT YEAR(order_date) AS y, MONTH(order_date) AS m,
       COUNT(*) AS orders, SUM(amount) AS revenue
FROM orders
GROUP BY YEAR(order_date), MONTH(order_date)
ORDER BY y, m;
```

**Kết quả:**

```text
+------+------+--------+---------+
| y    | m    | orders | revenue |
+------+------+--------+---------+
| 2023 |    2 |      1 |     450 |
| 2023 |   11 |      1 |     300 |
| 2024 |    3 |      3 |    1950 |
| 2024 |   12 |      1 |     950 |
| 2025 |    1 |      2 |    1500 |
+------+------+--------+---------+
5 rows in set
```

> [!WARNING]
> Thống kê theo tháng thì **phải gom cả năm lẫn tháng**. Nếu chỉ `GROUP BY MONTH(order_date)`, tháng 1 của mọi năm bị cộng dồn vào nhau.

### 3.6. Lỗi only_full_group_by

Đây là lỗi mà hầu như ai học `GROUP BY` cũng gặp. **Ví dụ:** lấy phòng ban kèm lương.

```sql
SELECT department, salary
FROM employees
GROUP BY department;
```

```text
ERROR 1055 (42000): Expression #2 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'company.employees.salary' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
```

**Vì sao lỗi?** Mỗi nhóm chỉ còn **một dòng**. Phòng `HR` có các mức lương 7000, 5000, 2800 và `NULL`. Cột `salary` của dòng `HR` phải ghi số nào? Không có câu trả lời, nên MySQL từ chối.

![Một nhóm có nhiều mức lương, không biết ghi số nào vào một dòng kết quả](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/04-group-by-error.png)

> [!IMPORTANT]
> **Quy tắc:** khi có `GROUP BY`, mỗi cột trong `SELECT` phải **nằm trong `GROUP BY`**, hoặc **nằm trong một hàm gộp** (`SUM`, `COUNT`, `AVG`, `MIN`, `MAX`...).

Cách sửa tùy vào điều bạn thật sự muốn hỏi:

| Muốn biết | Viết |
| :--- | :--- |
| Lương trung bình mỗi phòng | `SELECT department, AVG(salary) ... GROUP BY department` |
| Lương cao nhất mỗi phòng | `SELECT department, MAX(salary) ... GROUP BY department` |
| Các mức lương khác nhau trong mỗi phòng | `SELECT department, salary ... GROUP BY department, salary` |
| Danh sách tên trong mỗi phòng | `SELECT department, GROUP_CONCAT(employee_name) ... GROUP BY department` |

**Cách đúng:**

```sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department;
```

**Kết quả:**

```text
+------------+------------+
| department | avg_salary |
+------------+------------+
| HR         |  4933.3333 |
| IT         |  6400.0000 |
| Sales      |  4130.0000 |
| Operations |  5866.6667 |
| Marketing  |  4300.0000 |
| NULL       |  3500.0000 |
+------------+------------+
6 rows in set
```

**`GROUP_CONCAT`** nối các giá trị trong nhóm thành một chuỗi, rất tiện khi muốn xem trong nhóm có những ai:

```sql
SELECT department,
       GROUP_CONCAT(employee_name ORDER BY employee_name SEPARATOR ', ') AS members
FROM employees
WHERE department IN ('HR', 'IT')
GROUP BY department;
```

**Kết quả:**

```text
+------------+------------------------------------------------------+
| department | members                                              |
+------------+------------------------------------------------------+
| HR         | Alice, Bob, Hannah, Nina                             |
| IT         | Charlie, David, Emma, Frank, Grace, Henry, Ivy, Jack |
+------------+------------------------------------------------------+
2 rows in set
```

> [!NOTE]
> Quy tắc này có một ngoại lệ. Nếu gom theo **khóa chính** thì được phép lấy các cột khác của bảng đó, vì mỗi khóa chính chỉ ứng với một dòng nên giá trị là duy nhất. `SELECT id, employee_name, COUNT(*) FROM employees GROUP BY id;` chạy bình thường. Trường hợp này hay gặp khi nối hai bảng.

> [!CAUTION]
> Trên mạng có nhiều hướng dẫn "sửa" lỗi này bằng cách **tắt chế độ `ONLY_FULL_GROUP_BY`** trong `sql_mode`. Đừng làm vậy: câu lệnh hết báo lỗi nhưng MySQL sẽ lấy **đại một giá trị** trong nhóm, tức là đổi lỗi rõ ràng thành số liệu sai âm thầm. Hãy sửa câu truy vấn.

### 3.7. GROUP BY khác DISTINCT và ORDER BY thế nào?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

| | `DISTINCT` | `GROUP BY` | `ORDER BY` |
| :--- | :--- | :--- | :--- |
| Công dụng | Bỏ dòng trùng | Gom nhóm **để thống kê** | Sắp xếp dòng |
| Số dòng kết quả | Giảm hoặc giữ nguyên | Bằng số nhóm | **Không đổi** |
| Đi với hàm gộp cho từng nhóm | Không | Có | Không |

`SELECT DISTINCT department FROM employees;` và `SELECT department FROM employees GROUP BY department;` cho cùng danh sách. Chỉ cần bỏ trùng thì dùng `DISTINCT` cho rõ ý, cần đếm hay tính tổng thì dùng `GROUP BY`.

### 3.8. Thêm dòng tổng cộng bằng WITH ROLLUP

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Báo cáo thường có dòng "Tổng cộng" ở cuối. Thêm `WITH ROLLUP` sau `GROUP BY`:

```sql
SELECT IF(GROUPING(department) = 1, 'Tổng cộng', department) AS department,
       COUNT(*) AS employees, SUM(salary) AS total_salary
FROM employees
WHERE department IN ('HR', 'IT')
GROUP BY department WITH ROLLUP;
```

**Kết quả:**

```text
+---------------+-----------+--------------+
| department    | employees | total_salary |
+---------------+-----------+--------------+
| HR            |         4 |        14800 |
| IT            |         8 |        51200 |
| Tổng cộng     |        12 |        66000 |
+---------------+-----------+--------------+
3 rows in set
```

Ở dòng tổng, cột `department` có giá trị `NULL`. Hàm `GROUPING(department)` trả về `1` ở đúng dòng tổng, nhờ đó phân biệt được với nhóm `NULL` có thật trong dữ liệu.

---

## 4. Lọc nhóm với HAVING

### 4.1. Vì sao cần HAVING?

Hỏi "phòng nào có **trên 5 nhân viên**", ta nghĩ ngay tới `WHERE COUNT(*) > 5`. Nhưng câu này báo lỗi:

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
WHERE COUNT(*) > 5
GROUP BY department;
```

```text
ERROR 1111 (HY000): Invalid use of group function
```

`WHERE` xét **từng dòng, trước khi gom nhóm**. Lúc đó chưa có nhóm nào, nên chưa có `COUNT(*)` để so sánh. Cần một bước lọc **sau khi gom**, đó là `HAVING`.

```sql
SELECT column1, column2, aggregate_function(column3)
FROM table_name
GROUP BY column1, column2
HAVING condition;
```

### 4.2. Các ví dụ

**Ví dụ:** đếm số nhân viên từng phòng ban, chỉ lấy phòng có trên 5 nhân viên.

```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department
HAVING employee_count > 5;
```

**Kết quả:**

```text
+------------+----------------+
| department | employee_count |
+------------+----------------+
| IT         |              8 |
| Sales      |             10 |
| Operations |              9 |
| Marketing  |              7 |
+------------+----------------+
4 rows in set
```

`HR` (4 người) và nhóm `NULL` (1 người) bị loại.

**Ví dụ:** tính tổng lương từng phòng ban, lọc ra phòng có tổng lương trên 50.000.

```sql
SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department
HAVING total_salary > 50000;
```

**Kết quả:**

```text
+------------+--------------+
| department | total_salary |
+------------+--------------+
| IT         |        51200 |
| Operations |        52800 |
+------------+--------------+
2 rows in set
```

Để ý `Sales` đông người nhất (10 người) nhưng không có mặt, vì tổng lương chỉ 41.300.

`HAVING` dùng được hàm gộp **không xuất hiện trong `SELECT`**, và kết hợp nhiều điều kiện bằng `AND`, `OR`:

```sql
SELECT department
FROM employees
GROUP BY department
HAVING COUNT(*) > 5 AND MIN(salary) >= 5000;
```

**Kết quả:**

```text
+------------+
| department |
+------------+
| Operations |
+------------+
1 row in set
```

> [!NOTE]
> MySQL cho phép dùng **bí danh** trong `HAVING` (`HAVING total_salary > 50000`), nhưng đây là **phần mở rộng của MySQL**, PostgreSQL và SQL Server sẽ báo lỗi. Viết `HAVING SUM(salary) > 50000` thì chạy được ở mọi hệ quản trị, nên dùng cách này khi đi phỏng vấn.

### 4.3. Kết hợp WHERE và HAVING

**Ví dụ:** tính lương trung bình của những nhân viên có lương trên 3000, chỉ giữ phòng ban có lương trung bình trên 5000. Câu này có **hai điều kiện ở hai tầng khác nhau**:

- "Nhân viên có lương trên 3000" nói về **từng người**, dùng `WHERE`.
- "Phòng ban có lương trung bình trên 5000" nói về **cả nhóm**, dùng `HAVING`.

```sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
WHERE salary > 3000            -- 1. Bỏ nhân viên có lương từ 3000 trở xuống, trước khi nhóm
GROUP BY department
HAVING AVG(salary) > 5000;     -- 2. Chỉ giữ nhóm có lương trung bình trên 5000
```

**Kết quả:**

```text
+------------+------------+
| department | avg_salary |
+------------+------------+
| HR         |  6000.0000 |
| IT         |  6957.1429 |
| Operations |  5866.6667 |
+------------+------------+
3 rows in set
```

Bỏ dòng `WHERE` đi thì kết quả khác hẳn, phòng `HR` biến mất:

```sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 5000;
```

**Kết quả:**

```text
+------------+------------+
| department | avg_salary |
+------------+------------+
| IT         |  6400.0000 |
| Operations |  5866.6667 |
+------------+------------+
2 rows in set
```

![Phòng HR: có WHERE thì trung bình 6000 được giữ, không có WHERE thì trung bình 4933 bị loại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/04-where-vs-having.png)

Với `HR`, `WHERE` loại Hannah (2800) và Nina (`NULL`) trước, còn lại 7000 và 5000 nên trung bình là 6000. Không có `WHERE` thì trung bình là (7000 + 5000 + 2800) / 3, khoảng 4933, không đạt.

> [!NOTE]
> `salary > 3000` loại cả người có lương **đúng bằng** 3000 (như Oscar ở phòng Sales) và người có lương `NULL`. Muốn giữ người lương đúng 3000 thì viết `>= 3000`.

### 4.4. So sánh WHERE và HAVING

| | `WHERE` | `HAVING` |
| :--- | :--- | :--- |
| Lọc cái gì | Từng **dòng** | Từng **nhóm** |
| Chạy khi nào | **Trước** `GROUP BY` | **Sau** `GROUP BY` |
| Dùng hàm gộp (`COUNT`, `SUM`...) | **Không** (`ERROR 1111`) | Có |
| Dùng bí danh của `SELECT` | Không (`ERROR 1054`) | Có, riêng MySQL |
| Tận dụng chỉ mục | Có | Không |
| Vị trí viết | Trước `GROUP BY` | Sau `GROUP BY`, trước `ORDER BY` |

**Điều kiện không cần hàm gộp thì đặt ở đâu?** Hai câu sau cho cùng kết quả:

```sql
-- Nên dùng
SELECT department, COUNT(*) AS total FROM employees
WHERE department IN ('HR', 'IT') GROUP BY department;

-- Không nên
SELECT department, COUNT(*) AS total FROM employees
GROUP BY department HAVING department IN ('HR', 'IT');
```

**Kết quả:**

```text
+------------+-------+
| department | total |
+------------+-------+
| HR         |     4 |
| IT         |     8 |
+------------+-------+
+------------+-------+
| department | total |
+------------+-------+
| HR         |     4 |
| IT         |     8 |
+------------+-------+
```

Câu đầu tốt hơn: loại bớt dòng **trước** nên MySQL chỉ phải gom 12 dòng thay vì cả 39 dòng rồi mới bỏ đi.

> [!TIP]
> Quy tắc chọn nhanh: đọc điều kiện lên. Nói về **một dòng** (lương của nhân viên, ngày của đơn hàng) thì `WHERE`. Nói về **cả nhóm** (tổng, trung bình, số lượng) thì `HAVING`.

### 4.5. Ứng dụng: tìm dữ liệu bị trùng

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Câu hỏi phỏng vấn rất phổ biến: tìm các giá trị xuất hiện nhiều hơn một lần. Gom theo cột cần kiểm tra, rồi giữ nhóm có trên một dòng:

```sql
SELECT employee_name, COUNT(*) AS times
FROM employees
GROUP BY employee_name
HAVING COUNT(*) > 1;
```

**Kết quả:**

```text
+---------------+-------+
| employee_name | times |
+---------------+-------+
| Kevin         |     2 |
+---------------+-------+
1 row in set
```

Có hai người tên Kevin, một ở `Sales`, một ở `Marketing`. Cùng mẫu này dùng để tìm email đăng ký trùng, mã đơn hàng trùng, trước khi thêm ràng buộc `UNIQUE`.

---

## 5. Thứ tự thực thi câu lệnh SQL

### 5.1. Viết một đằng, chạy một nẻo

Ta **viết** `SELECT` đầu tiên, nhưng về mặt logic MySQL **xử lý** nó gần cuối. Hiểu thứ tự này là hiểu được phần lớn lỗi khi viết SQL.

**Ví dụ:** trong các nhân viên có lương trên 3000, tìm 3 phòng ban đông người nhất, chỉ xét phòng có trên 5 người.

```sql
SELECT department, COUNT(*) AS total_employees
FROM employees
WHERE salary > 3000
GROUP BY department
HAVING total_employees > 5
ORDER BY total_employees DESC
LIMIT 3;
```

**Kết quả:**

```text
+------------+-----------------+
| department | total_employees |
+------------+-----------------+
| Operations |               9 |
| Sales      |               8 |
| IT         |               7 |
+------------+-----------------+
3 rows in set
```

![Dữ liệu đi qua từng bước: 39 dòng, 33 dòng, 6 nhóm, 4 nhóm, 3 dòng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/04-execution-order.png)

| Bước | Mệnh đề | Làm gì | Còn lại |
| :---: | :--- | :--- | :--- |
| 1 | `FROM employees` | Lấy dữ liệu từ bảng | 39 dòng |
| 2 | `WHERE salary > 3000` | Loại từng **dòng** không thỏa | 33 dòng |
| 3 | `GROUP BY department` | Gom các dòng cùng phòng ban | 6 nhóm |
| 4 | `COUNT(*)` | Tính hàm gộp cho từng nhóm | 6 nhóm: 9, 8, 7, 6, 2, 1 người |
| 5 | `HAVING total_employees > 5` | Loại từng **nhóm** không thỏa | 4 nhóm |
| 6 | `SELECT department, ...` | Chọn cột, đặt bí danh | 4 dòng |
| 7 | `ORDER BY total_employees DESC` | Sắp xếp | 4 dòng, có thứ tự |
| 8 | `LIMIT 3` | Lấy 3 dòng đầu | **3 dòng** |

`Marketing` có 6 người thỏa điều kiện, qua được `HAVING` nhưng đứng thứ tư nên bị `LIMIT` cắt.

> [!TIP]
> Câu để nhớ thứ tự: **F**ROM, **W**HERE, **G**ROUP BY, **H**AVING, **S**ELECT, **O**RDER BY, **L**IMIT. Diễn thành lời: *lấy bảng, lọc dòng, gom nhóm, lọc nhóm, chọn cột, sắp xếp, cắt bớt*. Nếu có `DISTINCT` thì nó chạy ngay sau `SELECT`, trước `ORDER BY`.

Đây là thứ tự **logic**, dùng để suy ra kết quả. Bên trong, bộ tối ưu của MySQL có thể làm theo cách khác cho nhanh, miễn là ra cùng kết quả.

### 5.2. Dùng thứ tự để giải thích các lỗi

**Vì sao `WHERE` không dùng được bí danh?** Vì `WHERE` (bước 2) chạy trước `SELECT` (bước 6), lúc đó bí danh chưa được đặt:

```sql
SELECT name, price * (1 - discount / 100) AS final_price
FROM products
WHERE final_price > 100;
```

```text
ERROR 1054 (42S22): Unknown column 'final_price' in 'where clause'
```

Cách sửa là viết lại biểu thức trong `WHERE`:

```sql
SELECT name, price * (1 - discount / 100) AS final_price
FROM products
WHERE price * (1 - discount / 100) > 100
ORDER BY final_price;
```

**Kết quả:**

```text
+-------------------+-------------+
| name              | final_price |
+-------------------+-------------+
| Loa               |    180.0000 |
| Màn hình          |    285.0000 |
| Máy tính bảng     |    450.0000 |
| Điện thoại        |    900.0000 |
| Laptop            |   1080.0000 |
+-------------------+-------------+
5 rows in set
```

Cùng bí danh `final_price`, `ORDER BY` lại dùng được vì chạy **sau** `SELECT`.

| Câu hỏi | Trả lời từ thứ tự thực thi |
| :--- | :--- |
| Vì sao `WHERE` không dùng được hàm gộp? | `WHERE` (2) chạy trước `GROUP BY` (3), chưa có nhóm để tính |
| Vì sao `WHERE` không dùng được bí danh? | `WHERE` (2) chạy trước `SELECT` (6) |
| Vì sao `ORDER BY` dùng được bí danh? | `ORDER BY` (7) chạy sau `SELECT` (6) |
| Vì sao `ORDER BY` dùng được hàm gộp? | `ORDER BY` (7) chạy sau `GROUP BY` (3) |
| Vì sao `LIMIT` lấy đúng top N? | `LIMIT` (8) chạy sau `ORDER BY` (7) |
| Vì sao `HAVING` dùng được bí danh dù chạy trước `SELECT`? | Ngoại lệ do MySQL mở rộng, chuẩn SQL không cho |

`GROUP BY` cũng được MySQL mở rộng tương tự: `GROUP BY y, m` với `y`, `m` là bí danh vẫn chạy.

---

## 6. Ví dụ thực tế: lần cuối mỗi xe được sử dụng

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Đề bài

> Tìm **lần cuối cùng mỗi xe được sử dụng**, tức là `end_time` lớn nhất của từng `bike_number`. Kết quả sắp xếp theo thứ tự xe được sử dụng gần nhất.

Bảng `bikes` ghi lại từng chuyến đi. Một xe có nhiều chuyến, chuyến chưa trả xe thì `end_time` là `NULL`:

```sql
SELECT * FROM bikes;
```

**Kết quả:**

```text
+---------+-------------+---------------------+---------------------+
| trip_id | bike_number | start_time          | end_time            |
+---------+-------------+---------------------+---------------------+
|       1 | W001        | 2024-08-01 07:10:00 | 2024-08-01 07:35:00 |
|       2 | W002        | 2024-08-01 08:00:00 | 2024-08-01 08:20:00 |
|       3 | W001        | 2024-08-02 17:30:00 | 2024-08-02 18:05:00 |
|       4 | W003        | 2024-08-02 09:15:00 | 2024-08-02 09:40:00 |
|       5 | W002        | 2024-08-03 06:50:00 | 2024-08-03 07:15:00 |
|       6 | W001        | 2024-08-03 12:00:00 | 2024-08-03 12:25:00 |
|       7 | W003        | 2024-08-03 21:00:00 | NULL                |
|       8 | W004        | 2024-08-03 21:30:00 | NULL                |
+---------+-------------+---------------------+---------------------+
8 rows in set
```

**Phân tích đề thành từng mảnh:**

| Cụm từ trong đề | Chuyển thành SQL |
| :--- | :--- |
| "**mỗi** xe" | `GROUP BY bike_number` |
| "lần **cuối cùng**" | `MAX(end_time)` |
| "sắp xếp theo xe sử dụng **gần nhất**" | `ORDER BY ... DESC` (thời gian lớn hơn là gần hơn) |

### 6.2. Lời giải

```sql
SELECT bike_number, MAX(end_time) AS end_time
FROM bikes
GROUP BY bike_number
ORDER BY end_time DESC;
```

**Kết quả:**

```text
+-------------+---------------------+
| bike_number | end_time            |
+-------------+---------------------+
| W001        | 2024-08-03 12:25:00 |
| W002        | 2024-08-03 07:15:00 |
| W003        | 2024-08-02 09:40:00 |
| W004        | NULL                |
+-------------+---------------------+
4 rows in set
```

![Gom các chuyến theo xe, lấy end_time lớn nhất, rồi xếp giảm dần](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/04-bikes-last-use.png)

**Giải thích:**

- `MAX` dùng được với ngày giờ, thời điểm **muộn nhất** là giá trị lớn nhất.
- `W003` có chuyến ngày 03/08 chưa trả xe (`NULL`). `MAX` bỏ qua `NULL` nên lấy chuyến ngày 02/08.
- `W004` chỉ có một chuyến và chưa trả, nên `MAX` của nhóm toàn `NULL` là `NULL`, xếp giảm dần thì đứng cuối. Đề chỉ muốn các xe đã có lần trả thì thêm `WHERE end_time IS NOT NULL`.

> [!NOTE]
> Đừng đặt bí danh **trùng tên** cột gốc, ví dụ `MAX(end_time) AS end_time`. Câu lệnh vẫn chạy được, nhưng đọc câu dài rất dễ nhầm đang nói về cột nào. Đặt tên khác như `last_used_at` thì rõ hơn.

### 6.3. Mở rộng: lấy cả thông tin của chuyến cuối

Nếu cần thêm `trip_id` và `start_time` của chuyến cuối, thêm thẳng vào `SELECT` sẽ gặp lỗi `1055` ở [mục 3.6](#36-lỗi-only_full_group_by). Cách làm là coi kết quả nhóm như **một bảng tạm**, rồi nối lại với bảng gốc:

```sql
SELECT b.bike_number, b.trip_id, b.start_time, b.end_time
FROM bikes AS b
INNER JOIN (
    SELECT bike_number, MAX(end_time) AS last_end
    FROM bikes
    GROUP BY bike_number
) AS t ON t.bike_number = b.bike_number AND t.last_end = b.end_time
ORDER BY b.end_time DESC;
```

**Kết quả:**

```text
+-------------+---------+---------------------+---------------------+
| bike_number | trip_id | start_time          | end_time            |
+-------------+---------+---------------------+---------------------+
| W001        |       6 | 2024-08-03 12:00:00 | 2024-08-03 12:25:00 |
| W002        |       5 | 2024-08-03 06:50:00 | 2024-08-03 07:15:00 |
| W003        |       4 | 2024-08-02 09:15:00 | 2024-08-02 09:40:00 |
+-------------+---------+---------------------+---------------------+
3 rows in set
```

- Truy vấn con trong `FROM` cho biết **mỗi xe trả lần cuối lúc nào**. Nối theo cả hai cột `bike_number` và thời gian để tìm lại đúng dòng của chuyến đó.
- `W004` không còn xuất hiện vì `NULL = NULL` không đúng, nên không nối được.
- Mẫu "tìm **dòng** có giá trị lớn nhất của **mỗi nhóm**" (greatest per group) rất hay gặp khi phỏng vấn: nhân viên lương cao nhất mỗi phòng, đơn hàng mới nhất của mỗi khách. `JOIN` được học kỹ ở [bài 5](./05-joins.md), còn truy vấn con ở [bài 6](./06-subqueries.md).

---

## 7. Lỗi thường gặp

| # | Lỗi | Hậu quả | Cách đúng |
| :---: | :--- | :--- | :--- |
| 1 | Tin rằng kết quả luôn theo thứ tự khóa chính | Thứ tự thay đổi bất ngờ | Cần thứ tự thì viết `ORDER BY` |
| 2 | Nghĩ `ORDER BY a, b DESC` là cả hai giảm dần | Cột `a` vẫn tăng dần | `ORDER BY a DESC, b DESC` |
| 3 | `ORDER BY LENGTH(tên)` với tiếng Việt | Xếp theo số byte | `CHAR_LENGTH` |
| 4 | `LIMIT` không kèm `ORDER BY` | Lấy các dòng bất kỳ | Luôn đi kèm `ORDER BY` |
| 5 | Phân trang theo cột có giá trị trùng | Dòng bị lặp hoặc bị sót giữa các trang | Thêm khóa chính vào cuối `ORDER BY` |
| 6 | `LIMIT 1` để tìm giá trị lớn nhất | Bỏ sót các dòng đồng hạng | `WHERE cột = (SELECT MAX(cột) ...)` |
| 7 | Nhầm thứ tự trong `LIMIT 5, 10` | Lấy sai đoạn | `LIMIT 10 OFFSET 5` |
| 8 | Viết `OFFSET` mà không có `LIMIT` | `ERROR 1064` | MySQL bắt buộc có `LIMIT` đi trước |
| 9 | `ORDER BY 3` trong code thật | Đổi thứ tự cột là xếp sai | Viết tên cột |
| 10 | `ORDER BY '3'` hoặc `ORDER BY 'price'` | Không báo lỗi, **không sắp xếp gì** vì là chuỗi hằng | Bỏ dấu nháy |
| 11 | Lưu số trong cột `VARCHAR` | `'100'` đứng trước `'9'` | Dùng kiểu số, hoặc `CAST(... AS SIGNED)` |
| 12 | `SELECT DISTINCT a ... ORDER BY b` | `ERROR 3065` | Cột sắp xếp phải có trong `SELECT DISTINCT` |
| 13 | Cột trong `SELECT` không nằm trong `GROUP BY` hay hàm gộp | `ERROR 1055` | Gom thêm cột đó hoặc bọc bằng hàm gộp |
| 14 | Tắt `ONLY_FULL_GROUP_BY` cho hết lỗi | Số liệu sai âm thầm | Sửa câu truy vấn |
| 15 | `WHERE COUNT(*) > 5` | `ERROR 1111` | `HAVING COUNT(*) > 5` |
| 16 | Dùng bí danh trong `WHERE` | `ERROR 1054` | Viết lại biểu thức |
| 17 | Dùng `HAVING` cho điều kiện của từng dòng | Chậm, hoặc báo `ERROR 1054` | Đưa vào `WHERE` |
| 18 | Viết `HAVING` trước `GROUP BY` | `ERROR 1064` | `GROUP BY` trước, `HAVING` sau |
| 19 | Chỉ `GROUP BY MONTH(ngày)` | Gộp chung cùng tháng của nhiều năm | Gom cả `YEAR` và `MONTH` |
| 20 | Mong nhóm có số lượng 0 xuất hiện | Nhóm không có dòng nào thì không hiện | `SUM(CASE WHEN ...)`, hoặc nối với bảng danh mục |
| 21 | `AVG(salary)` khi có `NULL` và nghĩ chia cho mọi người | Mẫu số chỉ tính người có lương | Biết rõ, hoặc `AVG(IFNULL(salary, 0))` |
| 22 | `MAX(AVG(salary))` | `ERROR 1111`, không lồng hàm gộp được | `ORDER BY AVG(salary) DESC LIMIT 1` hoặc truy vấn con |

---

## 8. Tổng hợp cú pháp

**Khung đầy đủ của một câu truy vấn** (thứ tự viết bắt buộc):

```sql
SELECT department, COUNT(*) AS total   -- 5. chọn cột
FROM employees                         -- 1. lấy bảng
WHERE salary > 3000                    -- 2. lọc dòng
GROUP BY department                    -- 3. gom nhóm
HAVING COUNT(*) > 5                    -- 4. lọc nhóm
ORDER BY total DESC                    -- 6. sắp xếp
LIMIT 3 OFFSET 0;                      -- 7. cắt bớt
```

| Cú pháp | Công dụng |
| :--- | :--- |
| `ORDER BY a` | Tăng dần theo `a` |
| `ORDER BY a DESC, b` | Giảm theo `a`, bằng nhau thì tăng theo `b` |
| `ORDER BY CHAR_LENGTH(a)`, `ORDER BY YEAR(d)` | Theo biểu thức |
| `ORDER BY bí_danh` | Theo cột tính toán trong `SELECT` |
| `ORDER BY CASE WHEN ... THEN 1 ... ELSE 3 END` | Theo thứ tự ưu tiên tự đặt |
| `ORDER BY a IS NULL, a` | Đưa `NULL` xuống cuối |
| `ORDER BY a COLLATE utf8mb4_vi_0900_ai_ci` | Theo bảng chữ cái tiếng Việt |
| `ORDER BY a DESC LIMIT n` | Top N |
| `LIMIT size OFFSET (page - 1) * size` | Phân trang |
| `GROUP BY a` | Mỗi giá trị của `a` một nhóm |
| `GROUP BY a, b` | Mỗi **cặp** giá trị một nhóm |
| `GROUP BY YEAR(d), MONTH(d)` | Thống kê theo tháng |
| `GROUP BY a WITH ROLLUP` | Thêm dòng tổng cộng |
| `GROUP_CONCAT(a ORDER BY a SEPARATOR ', ')` | Nối các giá trị trong nhóm thành chuỗi |
| `HAVING COUNT(*) > n` | Lọc nhóm theo số lượng |
| `GROUP BY a HAVING COUNT(*) > 1` | Tìm giá trị bị trùng |

---

## 9. Tóm tắt nhanh

> [!NOTE]
> - Không có `ORDER BY` thì **không có gì bảo đảm về thứ tự**. Mặc định `ASC`, `DESC` chỉ tác dụng với **cột đứng ngay trước nó**.
> - Nhiều cột: cột sau chỉ dùng để phân định các dòng **bằng nhau** ở cột trước.
> - Sắp xếp được theo biểu thức, bí danh, `CASE`. Tránh dùng số thứ tự cột trong code thật. MySQL xếp `NULL` **đầu tiên khi `ASC`**.
> - `LIMIT` phải đi với `ORDER BY`. Phân trang: `OFFSET (page - 1) * size`, thêm **khóa chính** vào cuối `ORDER BY` để không lặp dòng.
> - `GROUP BY` gom các dòng cùng giá trị, **mỗi nhóm ra một dòng**. Thấy chữ "**mỗi**" trong đề là nghĩ tới `GROUP BY`.
> - Cột trong `SELECT` phải nằm trong `GROUP BY` hoặc trong hàm gộp, nếu không gặp `ERROR 1055`.
> - Mọi `NULL` vào chung một nhóm. Nhóm không có dòng nào thì **không xuất hiện**.
> - **`WHERE` lọc dòng trước khi gom, `HAVING` lọc nhóm sau khi gom**. Có hàm gộp thì `HAVING`, còn lại dùng `WHERE`.
> - Thứ tự thực thi: **`FROM`, `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `ORDER BY`, `LIMIT`**.
> - Tìm giá trị trùng: `GROUP BY cột HAVING COUNT(*) > 1`.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.
>
> Các ví dụ trong bài đã thêm và sửa dữ liệu, nên hãy chạy lại script ở [mục 1](#1-chuẩn-bị-dữ-liệu) trước khi làm để kết quả giống lời giải.

### 10.1. Dễ: Câu nào chạy được?

Không chạy, hãy cho biết câu nào lỗi và sửa lại:

```sql
SELECT department, employee_name, COUNT(*) FROM employees GROUP BY department;   -- câu 1
SELECT department, COUNT(*) FROM employees WHERE COUNT(*) > 5 GROUP BY department; -- câu 2
SELECT department, AVG(salary) AS avg_salary FROM employees GROUP BY department ORDER BY avg_salary; -- câu 3
```

<details>
<summary><b>Gợi ý</b></summary>

Mỗi phòng chỉ còn một dòng, vậy `employee_name` lấy tên ai? `WHERE` chạy trước hay sau khi gom nhóm?

</details>

<details>
<summary><b>Lời giải</b></summary>

- **Câu 1 lỗi 1055.** Một phòng có nhiều người, MySQL không biết in tên nào. Bỏ `employee_name`, hoặc dùng `MIN(employee_name)`, hoặc gom thêm theo tên.
- **Câu 2 lỗi 1111.** `WHERE` chạy khi chưa có nhóm nào để đếm. Phải viết `HAVING COUNT(*) > 5`.
- **Câu 3 chạy được.** `ORDER BY` chạy sau `SELECT` nên nhìn thấy tên `avg_salary`.

```sql
SELECT department, COUNT(*) AS members
FROM employees
GROUP BY department
HAVING COUNT(*) > 5;
```

**Kết quả:**

```text
+------------+---------+
| department | members |
+------------+---------+
| IT         |       8 |
| Sales      |      10 |
| Operations |       9 |
| Marketing  |       7 |
+------------+---------+
4 rows in set
```

</details>

### 10.2. Vừa: Báo cáo bán hàng

Từ `customers` và `orders`, viết:

1. Ba đơn hàng có số tiền lớn nhất.
2. Tổng tiền của từng **năm**, năm mới nhất ở trên.
3. Mỗi quốc gia có bao nhiêu khách, chỉ lấy nước có từ 2 khách, nhiều nhất ở trên, bằng nhau thì xếp theo tên nước.

<details>
<summary><b>Gợi ý</b></summary>

Câu 2 gom theo `YEAR(order_date)`. Câu 3 cần `HAVING` và hai tiêu chí trong `ORDER BY`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
SELECT order_id, amount FROM orders ORDER BY amount DESC LIMIT 3;
```

**Kết quả:**

```text
+----------+--------+
| order_id | amount |
+----------+--------+
|        2 |   1200 |
|        6 |    950 |
|        4 |    800 |
+----------+--------+
3 rows in set
```

```sql
SELECT YEAR(order_date) AS order_year, SUM(amount) AS revenue
FROM orders
GROUP BY YEAR(order_date)
ORDER BY order_year DESC;
```

**Kết quả:**

```text
+------------+---------+
| order_year | revenue |
+------------+---------+
|       2025 |    1500 |
|       2024 |    2900 |
|       2023 |     750 |
+------------+---------+
3 rows in set
```

```sql
SELECT country, COUNT(*) AS customers
FROM customers
GROUP BY country
HAVING COUNT(*) >= 2
ORDER BY customers DESC, country;
```

**Kết quả:**

```text
+---------+-----------+
| country | customers |
+---------+-----------+
| Germany |         2 |
| UK      |         2 |
| Vietnam |         2 |
+---------+-----------+
3 rows in set
```

Ở câu 3, ba nước cùng có 2 khách. Không có tiêu chí thứ hai thì thứ tự của chúng không được đảm bảo, hôm nay thế này, mai có thể thế khác.

</details>

### 10.3. Khó: Phòng nào trả lương chênh lệch nhất?

Với mỗi phòng ban (bỏ người chưa có phòng), tính: số người, số người **có lương**, lương thấp nhất, cao nhất, và mức chênh lệch. Chỉ lấy phòng chênh lệch từ 4.000 trở lên, xếp từ lớn tới nhỏ.

<details>
<summary><b>Gợi ý</b></summary>

Lọc `department IS NOT NULL` ở `WHERE` (lọc từng dòng), lọc mức chênh lệch ở `HAVING` (lọc nhóm). `COUNT(*)` và `COUNT(salary)` khác nhau ở những dòng `NULL`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
SELECT department,
       COUNT(*) AS members,
       COUNT(salary) AS paid,
       MIN(salary) AS lowest,
       MAX(salary) AS highest,
       MAX(salary) - MIN(salary) AS gap
FROM employees
WHERE department IS NOT NULL
GROUP BY department
HAVING gap >= 4000
ORDER BY gap DESC;
```

**Kết quả:**

```text
+------------+---------+------+--------+---------+------+
| department | members | paid | lowest | highest | gap  |
+------------+---------+------+--------+---------+------+
| IT         |       8 |    8 |   2500 |    9000 | 6500 |
| Sales      |      10 |   10 |   2900 |    7500 | 4600 |
| Marketing  |       7 |    7 |   2700 |    7000 | 4300 |
| HR         |       4 |    3 |   2800 |    7000 | 4200 |
+------------+---------+------+--------+---------+------+
4 rows in set
```

Phòng HR có 4 người nhưng chỉ 3 người có lương: Nina đang là `NULL`. Báo cáo mà chỉ ghi `COUNT(*)` rồi nói "lương trung bình của 4 người" là sai. MySQL cho dùng bí danh `gap` trong `HAVING`, nhưng SQL Server và Oracle thì không, ở đó phải viết lại `MAX(salary) - MIN(salary)`.

</details>

### 10.4. Luyện thêm: năm câu đoán kết quả

Che đáp án lại, viết kết quả ra giấy rồi mới mở. Mỗi câu gài đúng một chỗ hay nhầm.

**Câu 1.**

```sql
SELECT customer_name, customer_type
FROM customers
ORDER BY customer_type, customer_name
LIMIT 3;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+----------------+---------------+
| customer_name  | customer_type |
+----------------+---------------+
| K2 Outdoor     | NULL          |
| Bon app        | New           |
| Hanson Trading | New           |
+----------------+---------------+
3 rows in set
```

`NULL` được coi là nhỏ nhất, nên khi xếp tăng dần K2 Outdoor đứng **đầu tiên**. Tiếp theo là loại `New`, trong đó Bon app đứng trước Hanson Trading theo tên.

</details>

**Câu 2.**

```sql
SELECT COUNT(*) AS a, COUNT(salary) AS b, COUNT(DISTINCT position) AS c
FROM employees
WHERE department = 'HR';
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+---+---+---+
| a | b | c |
+---+---+---+
| 4 | 3 | 2 |
+---+---+---+
1 row in set
```

Phòng HR có 4 người nhưng Nina chưa có lương. `COUNT(*)` đếm dòng nên ra 4, `COUNT(salary)` bỏ qua `NULL` nên ra 3, còn chức vụ chỉ có hai loại khác nhau.

</details>

**Câu 3.**

```sql
SELECT department, COUNT(*) AS people
FROM employees
WHERE salary > 6900
GROUP BY department
HAVING COUNT(*) >= 2;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+------------+--------+
| department | people |
+------------+--------+
| IT         |      3 |
+------------+--------+
1 row in set
```

`WHERE` lọc từng người trước: chỉ còn những ai lương trên 6.900. Sau đó mới đếm. Phòng IT còn ba người (Charlie, Grace, Jack), các phòng khác mỗi phòng chỉ còn một nên bị `HAVING` loại.

</details>

**Câu 4.**

```sql
SELECT name, price
FROM products
ORDER BY price DESC
LIMIT 2 OFFSET 2;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+---------------+-------+
| name          | price |
+---------------+-------+
| Máy tính bảng |   600 |
| Màn hình      |   300 |
+---------------+-------+
2 rows in set
```

Xếp giảm dần rồi bỏ 2 dòng đầu (Laptop, Điện thoại), lấy 2 dòng tiếp theo. `OFFSET` là số dòng **bỏ qua**, không phải số thứ tự của dòng đầu tiên muốn lấy.

</details>

**Câu 5.**

```sql
SELECT department, position, MAX(salary) AS top
FROM employees
GROUP BY department;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
ERROR 1055 (42000): Expression #2 of SELECT list is not in GROUP BY clause and contains nonaggregated column 'company.employees.position' which is not functionally dependent on columns in GROUP BY clause; this is incompatible with sql_mode=only_full_group_by
```

Lỗi 1055. Mỗi phòng có nhiều chức vụ, MySQL không biết nên in chức vụ nào. Cột nào đứng ngoài hàm gộp thì phải có trong `GROUP BY`. Muốn biết chức vụ của người lương cao nhất thì phải dùng [truy vấn con](./06-subqueries.md) hoặc nối bảng.

</details>

---

## 11. Câu hỏi ôn tập

> Tự trả lời trước rồi bấm vào từng câu để xem đáp án.

### ORDER BY và LIMIT

<details>
<summary><b>Câu 1:</b> Không viết <code>ORDER BY</code> thì kết quả có theo thứ tự khóa chính không?</summary>

Không có gì bảo đảm. Thực tế thường trông giống thứ tự khóa chính, nhưng MySQL được quyền trả về theo thứ tự bất kỳ, và thứ tự có thể đổi khi thêm chỉ mục, thêm điều kiện hoặc đổi phiên bản. Cần thứ tự thì phải viết `ORDER BY`.

</details>

<details>
<summary><b>Câu 2:</b> <code>ORDER BY country, customer_name DESC</code> sắp xếp thế nào?</summary>

`country` tăng dần (mặc định), trong cùng quốc gia thì `customer_name` giảm dần. `DESC` chỉ tác dụng với cột đứng ngay trước nó. Muốn cả hai giảm dần phải viết `ORDER BY country DESC, customer_name DESC`.

</details>

<details>
<summary><b>Câu 3:</b> Có thể sắp xếp theo một cột không có trong <code>SELECT</code> không?</summary>

Có, ví dụ `SELECT customer_name FROM customers ORDER BY country;`. Ngoại lệ là khi dùng `SELECT DISTINCT`: cột sắp xếp phải nằm trong danh sách `SELECT`, nếu không báo `ERROR 3065`.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao nên dùng <code>CHAR_LENGTH</code> thay cho <code>LENGTH</code> khi sắp xếp theo độ dài tên?</summary>

`LENGTH` đếm byte, chữ tiếng Việt có dấu chiếm 2 đến 3 byte nên bị tính dài hơn thực tế. `CHAR_LENGTH` đếm đúng số ký tự. Ví dụ `Phở Hà Nội` có 10 ký tự nhưng 15 byte.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao <code>ORDER BY</code> dùng được bí danh còn <code>WHERE</code> thì không?</summary>

Vì `ORDER BY` chạy sau `SELECT`, lúc đó bí danh đã được đặt. `WHERE` chạy trước `SELECT` nên bí danh chưa tồn tại, MySQL báo `ERROR 1054: Unknown column`.

</details>

<details>
<summary><b>Câu 6:</b> Viết <code>ORDER BY</code> để khách <code>VIP</code> lên đầu, rồi tới <code>Regular</code>, rồi các loại khác, trong mỗi loại xếp theo tên.</summary>

```sql
SELECT customer_name, customer_type
FROM customers
ORDER BY CASE customer_type WHEN 'VIP' THEN 1 WHEN 'Regular' THEN 2 ELSE 3 END,
         customer_name;
```

`CASE` đổi mỗi loại thành một con số, rồi sắp xếp theo con số đó.

</details>

<details>
<summary><b>Câu 7:</b> Trong MySQL, <code>NULL</code> đứng ở đâu khi sắp xếp tăng dần? Làm sao đưa <code>NULL</code> xuống cuối?</summary>

MySQL coi `NULL` nhỏ hơn mọi giá trị nên đứng đầu khi `ASC`, đứng cuối khi `DESC`. Muốn xếp tăng dần mà `NULL` ở cuối thì viết `ORDER BY city IS NULL, city`.

</details>

<details>
<summary><b>Câu 8:</b> Viết câu lấy trang 4 của danh sách sản phẩm, mỗi trang 20 dòng, giá giảm dần.</summary>

```sql
SELECT * FROM products
ORDER BY price DESC, id
LIMIT 20 OFFSET 60;
```

`OFFSET` bằng `(4 - 1) * 20 = 60`. Thêm `id` để thứ tự luôn cố định khi có sản phẩm cùng giá.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao phân trang chỉ theo <code>ORDER BY price</code> có thể làm một sản phẩm xuất hiện ở hai trang?</summary>

Vì các sản phẩm cùng giá không có thứ tự xác định giữa chúng, mỗi lần chạy với `LIMIT`, `OFFSET` khác nhau MySQL có thể xếp khác nhau. Thêm một cột không trùng như khóa chính vào cuối `ORDER BY` thì thứ tự luôn cố định.

</details>

<details>
<summary><b>Câu 10:</b> <code>LIMIT 5, 10</code> nghĩa là gì?</summary>

Bỏ qua 5 dòng đầu rồi lấy 10 dòng, tương đương `LIMIT 10 OFFSET 5`. Dễ nhầm vì số dòng bỏ qua được viết trước.

</details>

<details>
<summary><b>Câu 11:</b> <code>ORDER BY 2</code> nghĩa là gì? Vì sao không nên dùng trong code thật?</summary>

Là sắp xếp theo cột thứ hai trong danh sách `SELECT`. Không nên dùng vì khi có người thêm hoặc đổi chỗ cột trong `SELECT`, câu lệnh âm thầm sắp xếp theo cột khác mà không báo lỗi.

</details>

<details>
<summary><b>Câu 12:</b> Cột <code>VARCHAR</code> chứa <code>'9'</code>, <code>'10'</code>, <code>'100'</code>. Sắp xếp tăng dần ra thứ tự nào? Sửa thế nào?</summary>

Ra `'10'`, `'100'`, `'9'` vì chuỗi được so từng ký tự từ trái qua. Sửa bằng `ORDER BY CAST(v AS SIGNED)`, hoặc tốt hơn là đổi cột sang kiểu số.

</details>

### GROUP BY

<details>
<summary><b>Câu 13:</b> <code>GROUP BY</code> dùng để làm gì? Kết quả có bao nhiêu dòng?</summary>

Gom các dòng có cùng giá trị vào một nhóm để tính hàm gộp riêng cho từng nhóm. Mỗi nhóm ra đúng một dòng, nên số dòng kết quả bằng số giá trị khác nhau của cột (hoặc tổ hợp cột) được gom.

</details>

<details>
<summary><b>Câu 14:</b> Viết câu cho biết mỗi khoa có bao nhiêu giảng viên và tổng lương bao nhiêu, khoa có tổng lương cao nhất đứng đầu.</summary>

```sql
SELECT dept_name, COUNT(*) AS counter, SUM(salary) AS total
FROM instructor
GROUP BY dept_name
ORDER BY total DESC;
```

</details>

<details>
<summary><b>Câu 15:</b> Vì sao <code>SELECT department, salary FROM employees GROUP BY department</code> báo lỗi? Nêu hai cách sửa.</summary>

Vì mỗi phòng ban chỉ còn một dòng, trong khi phòng có nhiều mức lương khác nhau, MySQL không biết ghi số nào nên báo `ERROR 1055`. Cách sửa: bọc bằng hàm gộp như `AVG(salary)`, hoặc gom thêm cột `GROUP BY department, salary` nếu muốn xem từng mức lương.

</details>

<details>
<summary><b>Câu 16:</b> <code>GROUP BY department, position</code> gom các dòng thế nào? Đổi chỗ hai cột có làm kết quả khác đi không?</summary>

Hai dòng chỉ cùng nhóm khi giống nhau ở cả hai cột, tức là mỗi cặp (phòng ban, chức vụ) là một nhóm. Đổi chỗ hai cột vẫn ra cùng các nhóm và cùng số liệu, chỉ có thể khác thứ tự dòng.

</details>

<details>
<summary><b>Câu 17:</b> <code>COUNT(*)</code> và <code>COUNT(salary)</code> trong cùng một nhóm khi nào khác nhau?</summary>

Khi nhóm có dòng mà `salary` là `NULL`. `COUNT(*)` đếm mọi dòng, `COUNT(salary)` chỉ đếm dòng có lương khác `NULL`.

</details>

<details>
<summary><b>Câu 18:</b> Các dòng có <code>department</code> là <code>NULL</code> được gom thế nào?</summary>

Tất cả vào chung một nhóm `NULL`. Đây là điểm khác với phép so sánh `NULL = NULL` vốn không cho kết quả đúng. Muốn bỏ nhóm này thì thêm `WHERE department IS NOT NULL`.

</details>

<details>
<summary><b>Câu 19:</b> Thống kê doanh thu theo tháng của nhiều năm. Vì sao <code>GROUP BY MONTH(order_date)</code> là sai?</summary>

Vì tháng 1/2024 và tháng 1/2025 đều có `MONTH` bằng 1 nên bị cộng chung. Phải viết `GROUP BY YEAR(order_date), MONTH(order_date)`.

</details>

<details>
<summary><b>Câu 20:</b> Đếm số nhân viên lương trên 8000 của mỗi phòng. Vì sao dùng <code>WHERE salary &gt; 8000</code> thì một số phòng không hiện ra? Làm sao để hiện số 0?</summary>

`WHERE` loại dòng trước khi gom, phòng không còn dòng nào thì không tạo được nhóm nên biến mất. Muốn hiện số 0 thì bỏ `WHERE` và đếm bằng `SUM(CASE WHEN salary > 8000 THEN 1 ELSE 0 END)`.

</details>

<details>
<summary><b>Câu 21:</b> <code>DISTINCT</code> và <code>GROUP BY</code> khác nhau thế nào?</summary>

`DISTINCT` chỉ bỏ dòng trùng. `GROUP BY` gom nhóm để tính hàm gộp cho từng nhóm. Khi không có hàm gộp, hai cách cho cùng danh sách giá trị, nhưng nên dùng `DISTINCT` cho rõ ý.

</details>

### HAVING và thứ tự thực thi

<details>
<summary><b>Câu 22:</b> <code>WHERE</code> và <code>HAVING</code> khác nhau thế nào?</summary>

`WHERE` lọc từng dòng trước khi gom nhóm, không dùng được hàm gộp. `HAVING` lọc từng nhóm sau khi gom, dùng được hàm gộp. Điều kiện không cần hàm gộp nên đặt ở `WHERE` để giảm số dòng phải gom.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao <code>WHERE COUNT(*) &gt; 5</code> báo lỗi?</summary>

Vì `WHERE` chạy trước `GROUP BY`, lúc đó chưa có nhóm nên chưa có `COUNT(*)` cho từng nhóm. MySQL báo `ERROR 1111: Invalid use of group function`. Phải viết `HAVING COUNT(*) > 5`.

</details>

<details>
<summary><b>Câu 24:</b> <code>HAVING total_salary &gt; 50000</code> với <code>total_salary</code> là bí danh có chạy trên mọi hệ quản trị không?</summary>

Không. MySQL cho phép dùng bí danh trong `HAVING`, còn PostgreSQL và SQL Server thì báo lỗi. Viết `HAVING SUM(salary) > 50000` chạy được ở mọi nơi.

</details>

<details>
<summary><b>Câu 25:</b> Lấy các phòng ban có lương trung bình trên 5000, chỉ tính nhân viên có lương trên 3000. Điều kiện nào đặt ở đâu?</summary>

```sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
WHERE salary > 3000
GROUP BY department
HAVING AVG(salary) > 5000;
```

"Lương trên 3000" nói về từng nhân viên nên ở `WHERE`. "Trung bình trên 5000" nói về cả nhóm nên ở `HAVING`.

</details>

<details>
<summary><b>Câu 26:</b> Nêu thứ tự thực thi logic của câu <code>SELECT</code> đầy đủ các mệnh đề.</summary>

`FROM`, `WHERE`, `GROUP BY`, tính hàm gộp, `HAVING`, `SELECT`, `ORDER BY`, `LIMIT`. Thứ tự này khác thứ tự viết, vì `SELECT` viết đầu tiên nhưng chạy gần cuối.

</details>

<details>
<summary><b>Câu 27:</b> Viết câu tìm các email bị đăng ký trùng trong bảng <code>users</code>.</summary>

```sql
SELECT email, COUNT(*) AS times
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
```

</details>

<details>
<summary><b>Câu 28:</b> Tìm phòng ban có lương trung bình cao nhất. Vì sao không viết được <code>MAX(AVG(salary))</code>?</summary>

Hàm gộp không lồng nhau được, MySQL báo `ERROR 1111`. Cách đơn giản:

```sql
SELECT department, AVG(salary) AS avg_salary
FROM employees
GROUP BY department
ORDER BY avg_salary DESC
LIMIT 1;
```

Nếu có thể có nhiều phòng đồng hạng thì dùng truy vấn con để so sánh với giá trị lớn nhất.

</details>

<details>
<summary><b>Câu 29:</b> Tìm lần cuối cùng mỗi xe được sử dụng, xe dùng gần nhất đứng đầu.</summary>

```sql
SELECT bike_number, MAX(end_time) AS last_used_at
FROM bikes
GROUP BY bike_number
ORDER BY last_used_at DESC;
```

"Mỗi xe" là `GROUP BY bike_number`, "lần cuối cùng" là `MAX(end_time)`, "gần nhất đứng đầu" là `ORDER BY ... DESC`.

</details>

<details>
<summary><b>Câu 30:</b> Ở câu trên, vì sao không thêm thẳng <code>start_time</code> vào <code>SELECT</code> để biết giờ bắt đầu của chuyến cuối?</summary>

Vì `start_time` không nằm trong `GROUP BY` cũng không trong hàm gộp nên báo `ERROR 1055`. Dùng `MAX(start_time)` cũng không chắc đúng vì có thể lấy giờ của một chuyến khác, ví dụ chuyến chưa trả xe. Cách đúng là lấy kết quả nhóm làm bảng tạm rồi nối lại với bảng gốc theo `bike_number` và `end_time`.

</details>

> [!TIP]
> **Muốn đi sâu hơn:** luyện với nhóm LeetCode [gom nhóm](../leetcode/group-by/0511-game-play-analysis-i.md), [lọc nhóm](../leetcode/having/0182-duplicate-emails.md) và [đếm và cộng có điều kiện](../leetcode/conditional-aggregation/1179-reformat-department-table.md). Muốn xếp hạng, cộng dồn mà vẫn giữ từng dòng thì đọc [window function](./10-window-functions.md).

---

| [« Bài 3: Hàm và phép toán tập hợp](./03-functions-and-set-operations.md) | [Về đầu trang](#bài-4-sắp-xếp-và-gom-nhóm-dữ-liệu-sorting-and-grouping) | [Bài 5: Kết hợp nhiều bảng »](./05-joins.md) |
| :--- | :---: | ---: |
