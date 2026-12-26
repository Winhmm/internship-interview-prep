# Bài 5: Kết hợp nhiều bảng (Joins)

> **Database · SQL · Bài 5/16**
>
> Bài này nối tiếp [bài 4 về sắp xếp và nhóm dữ liệu](./04-sorting-and-grouping.md). Dữ liệu thực tế luôn nằm rải ở nhiều bảng, `JOIN` là cách ghép chúng lại. Nội dung gồm các loại `INNER`, `LEFT`, `RIGHT`, `FULL OUTER`, `CROSS`, `SELF JOIN`, câu hỏi kinh điển "điều kiện đặt ở `ON` hay `WHERE`", nối ba bảng, và bài toán tìm kiếm tồn tại. Bài tiếp theo: [Truy vấn con](./06-subqueries.md).

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu `JOIN` ghép các dòng thế nào, vì sao kết quả có thể nhiều dòng hơn bảng gốc
- [x] Chọn đúng giữa `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `CROSS JOIN`
- [x] Tự viết `FULL OUTER JOIN` trên MySQL, vốn không có sẵn lệnh này
- [x] Nối một bảng với chính nó để so sánh các dòng cùng bảng
- [x] Phân biệt điều kiện trong `ON` với điều kiện trong `WHERE`, tránh biến `LEFT JOIN` thành `INNER JOIN`
- [x] Tìm dòng "không có" ở bảng kia bằng `LEFT JOIN ... IS NULL`
- [x] Chọn giữa `JOIN`, `IN`, `EXISTS` cho bài toán kiểm tra tồn tại

**Bản đồ bài học:**

```mermaid
mindmap
  root((JOIN))
    Cách hoạt động
      Ghép từng cặp dòng
      Điều kiện ON
    Các loại
      INNER JOIN
      LEFT JOIN
      RIGHT JOIN
      FULL OUTER JOIN
      CROSS JOIN
      SELF JOIN
    ON hay WHERE
    Nối nhiều bảng
    Ứng dụng
      Tìm dòng không khớp
      Tìm kiếm tồn tại
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Chạy script ở [mục 1](#1-chuẩn-bị-dữ-liệu), chỉ cần một lần vì bài này không sửa dữ liệu.
> 2. Ghi nhớ hai nhân vật đặc biệt: **Hoàng Văn Nam** (nhân viên chưa có phòng) và **Marketing** (phòng chưa có nhân viên). Với mỗi loại `JOIN`, hãy tự hỏi "Nam có xuất hiện không? Marketing có xuất hiện không?". Trả lời được hai câu đó là hiểu loại `JOIN` ấy.
> 3. Trước khi chạy câu nào, hãy **đoán số dòng** của kết quả.

> [!NOTE]
> Mọi câu lệnh và kết quả trong bài đã được chạy thật trên **MySQL 8.0.46**. Nếu câu truy vấn không có `ORDER BY`, thứ tự dòng trên máy bạn có thể khác nhưng tập các dòng thì giống.

> [!NOTE]
> **Kiến thức cần có trước:** khóa chính, khóa ngoại ở [bài 1](./01-fundamentals.md#5-ràng-buộc-toàn-vẹn-trong-bảng) và `GROUP BY` ở [bài 4](./04-sorting-and-grouping.md).
>
> **Cách làm theo:** chạy script dữ liệu ở [mục 1](#1-chuẩn-bị-dữ-liệu) **một lần** trước khi gõ các ví dụ. Khối lệnh nào có những tên chung chung như `table_name`, `column1`, `condition` thì đó là **khuôn mẫu cú pháp** để đọc, không phải để chạy.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuẩn bị dữ liệu](#1-chuẩn-bị-dữ-liệu)
2. [JOIN là gì và hoạt động thế nào?](#2-join-là-gì-và-hoạt-động-thế-nào)
3. [INNER JOIN](#3-inner-join)
4. [LEFT JOIN](#4-left-join)
5. [RIGHT JOIN](#5-right-join)
6. [FULL OUTER JOIN](#6-full-outer-join)
7. [CROSS JOIN](#7-cross-join)
8. [SELF JOIN](#8-self-join)
9. [Điều kiện đặt ở ON hay WHERE?](#9-điều-kiện-đặt-ở-on-hay-where)
10. [Nối nhiều bảng](#10-nối-nhiều-bảng)
11. [Bài toán tìm kiếm tồn tại](#11-bài-toán-tìm-kiếm-tồn-tại)
12. [Lỗi thường gặp](#12-lỗi-thường-gặp)
13. [Tổng hợp cú pháp](#13-tổng-hợp-cú-pháp)
14. [Tóm tắt nhanh](#14-tóm-tắt-nhanh)
15. [Bài tập thực hành](#15-bài-tập-thực-hành)
16. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn phụ đón khách ở đám cưới. Tờ thứ nhất ghi *tên khách* và *số bàn*. Tờ thứ hai ghi *số bàn* và *tầng*. Khách hỏi: "Tôi ngồi ở tầng mấy?"

Không tờ nào trả lời được một mình. Bạn dò tên khách ở tờ một, thấy "bàn 5", rồi dò "bàn 5" ở tờ hai, thấy "tầng 2". Bạn vừa **nối hai bảng** bằng thông tin chung là số bàn.

Rồi có những chuyện rắc rối: một khách chưa được xếp bàn, một bàn chưa có khách nào. Họ có xuất hiện trong danh sách cuối cùng không? Các loại `JOIN` khác nhau chính là các câu trả lời khác nhau cho câu hỏi này.

![Danh sách khách ghi số bàn, sơ đồ ghi số bàn ở tầng nào, ghép theo số bàn để biết khách ngồi tầng nào](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/05-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| `JOIN` (nối, kết hợp) | Ghép dòng của hai bảng theo thông tin chung | Dò hai tờ giấy theo số bàn |
| **Điều kiện nối (`ON`)** | Hai dòng nào thì được ghép với nhau | "Cùng số bàn" |
| **Khớp (match)** | Tìm được dòng tương ứng ở bảng kia | Bàn 5 có ở cả hai tờ |
| `INNER JOIN` | Chỉ giữ những cặp khớp | Chỉ khách đã có bàn |
| `LEFT JOIN` | Giữ hết bảng bên trái, thiếu thì để trống | Mọi khách, ai chưa có bàn thì ghi trống |
| **Bí danh bảng** | Tên ngắn đặt cho bảng trong câu lệnh | Gọi tắt "e" cho `employees` |
| **Tự nối (`SELF JOIN`)** | Ghép một bảng với chính nó | Trong một danh sách, tìm ai là sếp của ai |
| **Tích Đề-các (`CROSS JOIN`)** | Ghép mọi dòng với mọi dòng | 3 áo và 2 quần ra 6 bộ |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4.1, 4.2 | Ghép được hai bảng, biết khi nào dùng `LEFT JOIN` |
| **Lần hai** | 4.3, 5, 7, 9, 10 | Phân biệt `ON` với `WHERE`, nối ba bảng |
| **Khi ôn phỏng vấn** | 6, 8, 11 | `FULL OUTER JOIN`, `SELF JOIN`, ghế liền nhau |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#15-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuẩn bị dữ liệu

Bài dùng một CSDL mới tên `join_demo`:

```mermaid
erDiagram
    departments |o--o{ employees : "có"
    salesperson |o--o{ orders : "bán"
    company |o--o{ orders : "mua"
    customer |o--o{ sales_order : "đặt"
    staff |o--o{ staff : "quản lý"
    departments {
        INT id PK
        VARCHAR department_name
    }
    employees {
        INT id PK
        VARCHAR name
        DECIMAL salary
        INT department_id FK
    }
    orders {
        INT order_id PK
        INT sales_id FK
        INT com_id FK
        VARCHAR region
    }
    salesperson {
        INT sales_id PK
        VARCHAR name
    }
    company {
        INT com_id PK
        VARCHAR name
        VARCHAR city
    }
    staff {
        INT id PK
        VARCHAR name
        INT manager_id FK
    }
    customer {
        INT cust_id PK
        VARCHAR contact_name
    }
    sales_order {
        INT order_id PK
        INT cust_id FK
        DATE order_date
    }
```

Ngoài ra còn bảng `cinema` đứng riêng (ghế trong rạp chiếu phim).

<details>
<summary><b>Bấm để mở script tạo CSDL <code>join_demo</code></b> (chép toàn bộ và chạy một lần)</summary>

```sql
DROP DATABASE IF EXISTS join_demo;
CREATE DATABASE join_demo CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE join_demo;

-- Nhân viên và phòng ban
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
('Hoàng Văn Nam', 14000000, NULL);

-- Nhân viên bán hàng, công ty khách hàng và đơn hàng
CREATE TABLE salesperson (
    sales_id INT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE company (
    com_id INT PRIMARY KEY,
    name VARCHAR(100),
    city VARCHAR(100)
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    sales_id INT,
    com_id INT,
    region VARCHAR(50),
    FOREIGN KEY (sales_id) REFERENCES salesperson(sales_id),
    FOREIGN KEY (com_id) REFERENCES company(com_id)
);

INSERT INTO salesperson (sales_id, name) VALUES
(1, 'Alice'), (2, 'Bob'), (3, 'Charlie'), (4, 'Diana');

INSERT INTO company (com_id, name, city) VALUES
(1, 'RED', 'Boston'), (2, 'ORANGE', 'New York'), (3, 'YELLOW', 'Austin');

INSERT INTO orders (order_id, sales_id, com_id, region) VALUES
(101, 1, 1, 'North'),
(102, 1, 2, 'South'),
(103, 2, 3, 'North'),
(104, 2, 1, 'East'),
(105, 3, 3, 'South');

-- Nhân viên và người quản lý (cùng nằm trong một bảng)
CREATE TABLE staff (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    manager_id INT,
    FOREIGN KEY (manager_id) REFERENCES staff(id)
);

INSERT INTO staff (id, name, manager_id) VALUES
(1, 'Lan', NULL),
(2, 'Minh', 1),
(3, 'Hoa', 1),
(4, 'Tuấn', 2);

-- Ghế trong rạp chiếu phim: free = 1 là còn trống
CREATE TABLE cinema (
    seat_id INT PRIMARY KEY,
    free INT
);

INSERT INTO cinema (seat_id, free) VALUES
(1, 1), (2, 0), (3, 1), (4, 1), (5, 1), (6, 0), (7, 1), (8, 1);

-- Khách hàng và đơn hàng theo năm
CREATE TABLE customer (
    cust_id INT PRIMARY KEY,
    contact_name VARCHAR(50)
);

CREATE TABLE sales_order (
    order_id INT PRIMARY KEY,
    cust_id INT,
    order_date DATE,
    FOREIGN KEY (cust_id) REFERENCES customer(cust_id)
);

INSERT INTO customer (cust_id, contact_name) VALUES
(1, 'Khách A'), (2, 'Khách B'), (3, 'Khách C'), (4, 'Khách D');

INSERT INTO sales_order (order_id, cust_id, order_date) VALUES
(1, 1, '2006-07-04'),
(2, 1, '2007-03-15'),
(3, 2, '2007-05-20'),
(4, 3, '2008-01-10'),
(5, 3, '2008-02-18');
```

</details>

Hai bảng dùng nhiều nhất là `employees` và `departments`:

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

> [!NOTE]
> Dữ liệu có hai "nhân vật" đặc biệt được cài sẵn: một nhân viên **chưa thuộc phòng nào** và một phòng **chưa có ai**. Hãy để mắt tới họ, vì mỗi loại `JOIN` đối xử với họ một kiểu.

---

## 2. JOIN là gì và hoạt động thế nào?

### 2.1. Vì sao phải tách bảng rồi lại ghép?

Thử tưởng tượng chỉ có một bảng, mỗi dòng nhân viên ghi luôn tên phòng ban. Phòng có 100 người thì tên phòng lặp lại 100 lần, đổi tên phòng phải sửa 100 dòng, và phòng chưa có ai thì không ghi vào đâu được. Vì vậy ta **tách** thành hai bảng, nhân viên chỉ giữ **mã phòng** (`department_id`, khóa ngoại).

Đổi lại, muốn hiển thị "nhân viên này thuộc phòng **tên gì**" thì phải **ghép** hai bảng. Đó là việc của `JOIN`.

```sql
SELECT cột_cần_lấy
FROM bảng_1
JOIN bảng_2 ON điều_kiện_ghép;
```

### 2.2. JOIN ghép các dòng như thế nào?

Hãy hình dung như hai vòng lặp lồng nhau trong Java:

```text
với mỗi dòng e trong employees:
    với mỗi dòng d trong departments:
        nếu e.department_id = d.id  thì ghép e và d thành một dòng kết quả
```

![JOIN so từng nhân viên với từng phòng ban, cặp nào thỏa điều kiện ON thì được ghép](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/05-join-how.png)

Từ cách hoạt động này rút ra ba điều quan trọng:

1. **Một dòng có thể được ghép nhiều lần.** Phòng Công nghệ thông tin có 2 nhân viên nên xuất hiện ở 2 dòng kết quả.
2. **Dòng không ghép được với ai** (Nam, Marketing) thì bị bỏ hay được giữ là tùy **loại `JOIN`**.
3. **`NULL` không ghép được với gì cả**, vì `NULL = 1` hay `NULL = NULL` đều không cho kết quả đúng ([bài 2, mục 4](./02-data-manipulation.md#4-giá-trị-null)).

Đây là cách hiểu về mặt ý nghĩa. Bên trong, MySQL dùng chỉ mục và nhiều kỹ thuật khác để không phải so từng cặp.

### 2.3. Các loại JOIN

| Loại | Lấy những dòng | Có Nam? | Có Marketing? |
| :--- | :--- | :---: | :---: |
| `INNER JOIN` | Chỉ các dòng **khớp ở cả hai** bảng | Không | Không |
| `LEFT JOIN` | **Mọi** dòng bảng trái, không khớp thì phần bảng phải là `NULL` | Có | Không |
| `RIGHT JOIN` | **Mọi** dòng bảng phải, không khớp thì phần bảng trái là `NULL` | Không | Có |
| `FULL OUTER JOIN` | Mọi dòng của **cả hai** bảng (MySQL không có sẵn) | Có | Có |
| `CROSS JOIN` | **Mọi cặp** có thể, không cần điều kiện | Có, 4 lần | Có, 5 lần |

(Cột "Có Nam?", "Có Marketing?" tính với `employees` là bảng trái, `departments` là bảng phải.)

![Bốn loại JOIN minh họa bằng nhân viên và phòng ban, vùng tô màu là phần được giữ lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/05-join-types.png)

Còn đây là các dòng thật mà mỗi loại trả về, bạn có thể đối chiếu khi học các mục sau:

![INNER JOIN ra 4 dòng, LEFT JOIN 5 dòng, RIGHT JOIN 5 dòng, FULL OUTER JOIN 6 dòng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/05-join-results.png)

> [!NOTE]
> Hình tròn giao nhau giúp dễ nhớ **dòng nào được giữ lại**, nhưng không thể hiện được việc một dòng bị ghép nhiều lần. Muốn biết chính xác kết quả có bao nhiêu dòng, hãy quay lại cách hiểu "hai vòng lặp" ở mục 2.2.

### 2.4. Bí danh bảng và tên cột trùng nhau

Cả hai bảng đều có cột `id`. Viết trống không thì MySQL không biết lấy cột nào:

```sql
SELECT id, name, department_name
FROM employees
INNER JOIN departments ON employees.department_id = departments.id;
```

```text
ERROR 1052 (23000): Column 'id' in field list is ambiguous
```

Phải ghi rõ `tên_bảng.tên_cột`. Để khỏi gõ dài, đặt **bí danh** cho bảng, chữ `AS` có thể bỏ:

```sql
SELECT e.id, e.name, d.department_name
FROM employees AS e
INNER JOIN departments AS d ON e.department_id = d.id;
```

**Kết quả:**

```text
+----+----------------------+-------------------------+
| id | name                 | department_name         |
+----+----------------------+-------------------------+
|  1 | Nguyễn Văn An        | Nhân sự                 |
|  2 | Trần Thị Bình        | Công nghệ thông tin     |
|  3 | Lê Quốc Cường        | Công nghệ thông tin     |
|  4 | Phạm Hồng Đăng       | Tài chính               |
+----+----------------------+-------------------------+
4 rows in set
```

> [!TIP]
> Khi có từ hai bảng trở lên, nên ghi bí danh trước **mọi** cột, kể cả cột không trùng. Người đọc biết ngay cột đến từ đâu, và câu lệnh không hỏng khi sau này có bảng thêm cột trùng tên. Lưu ý: đã đặt bí danh thì **phải dùng bí danh**, viết lại `employees.name` sẽ báo lỗi.

---

## 3. INNER JOIN

### 3.1. Ví dụ

`INNER JOIN` chỉ lấy các dòng **khớp ở cả hai bảng**. Đây là loại dùng nhiều nhất. Chữ `INNER` có thể bỏ, viết `JOIN` là đủ.

![Năm nhân viên nối với bốn phòng ban theo mã phòng, Nam có mã NULL và phòng Marketing không nối được với ai nên không có trong kết quả](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/05-inner-join.png)

**Ví dụ:** danh sách nhân viên và phòng ban của họ.

```sql
SELECT employees.name, employees.salary, departments.department_name
FROM employees
INNER JOIN departments ON employees.department_id = departments.id;
```

**Kết quả:**

```text
+----------------------+-------------+-------------------------+
| name                 | salary      | department_name         |
+----------------------+-------------+-------------------------+
| Nguyễn Văn An        | 12000000.00 | Nhân sự                 |
| Trần Thị Bình        | 15000000.00 | Công nghệ thông tin     |
| Lê Quốc Cường        | 13000000.00 | Công nghệ thông tin     |
| Phạm Hồng Đăng       | 11000000.00 | Tài chính               |
+----------------------+-------------+-------------------------+
4 rows in set
```

**Giải thích:**

- 5 nhân viên nhưng chỉ có 4 dòng: Hoàng Văn Nam có `department_id` là `NULL`, không khớp phòng nào nên **bị loại**.
- Phòng Marketing không có nhân viên nên cũng **không xuất hiện**.

> [!CAUTION]
> Đây là lỗi âm thầm rất hay gặp trong báo cáo: dùng `INNER JOIN` để liệt kê **toàn bộ** nhân viên, và những người chưa có phòng biến mất mà không ai hay. Cần đủ mọi dòng của một bảng thì dùng `LEFT JOIN`.

### 3.2. JOIN kết hợp WHERE, GROUP BY, ORDER BY

`JOIN` là một phần của `FROM`, nên chạy **đầu tiên**. Kết quả ghép được xem như một bảng lớn, sau đó `WHERE`, `GROUP BY`, `HAVING`... hoạt động như đã học ở [bài 4, mục 5](./04-sorting-and-grouping.md#5-thứ-tự-thực-thi-câu-lệnh-sql).

```sql
SELECT d.department_name, COUNT(*) AS employees, AVG(e.salary) AS avg_salary
FROM employees AS e
INNER JOIN departments AS d ON e.department_id = d.id
WHERE e.salary > 11000000
GROUP BY d.id, d.department_name
ORDER BY avg_salary DESC;
```

**Kết quả:**

```text
+-------------------------+-----------+-----------------+
| department_name         | employees | avg_salary      |
+-------------------------+-----------+-----------------+
| Công nghệ thông tin     |         2 | 14000000.000000 |
| Nhân sự                 |         1 | 12000000.000000 |
+-------------------------+-----------+-----------------+
2 rows in set
```

Nên gom theo `d.id` (khóa chính) kèm tên, vì hai phòng khác nhau có thể trùng tên.

### 3.3. Cách viết cũ với dấu phẩy

Trong giáo trình cũ hay gặp cách viết liệt kê bảng bằng dấu phẩy và để điều kiện nối trong `WHERE`:

```sql
SELECT e.name, d.department_name
FROM employees AS e, departments AS d
WHERE e.department_id = d.id;
```

**Kết quả:**

```text
+----------------------+-------------------------+
| name                 | department_name         |
+----------------------+-------------------------+
| Nguyễn Văn An        | Nhân sự                 |
| Trần Thị Bình        | Công nghệ thông tin     |
| Lê Quốc Cường        | Công nghệ thông tin     |
| Phạm Hồng Đăng       | Tài chính               |
+----------------------+-------------------------+
4 rows in set
```

Kết quả giống `INNER JOIN`. Nhưng nên dùng `JOIN ... ON` vì tách rõ **điều kiện nối** với **điều kiện lọc**, và khi lỡ quên điều kiện thì dễ nhận ra hơn. Với dấu phẩy, quên `WHERE` là thành `CROSS JOIN` ngay, không báo lỗi.

---

## 4. LEFT JOIN

### 4.1. Ví dụ

`LEFT JOIN` trả về **tất cả các dòng của bảng bên trái** (bảng viết sau `FROM`). Dòng nào không khớp với bảng phải thì các cột của bảng phải được điền `NULL`.

**Ví dụ:**

```sql
SELECT employees.name, employees.salary, departments.department_name
FROM employees
LEFT JOIN departments ON employees.department_id = departments.id;
```

**Kết quả:**

```text
+----------------------+-------------+-------------------------+
| name                 | salary      | department_name         |
+----------------------+-------------+-------------------------+
| Nguyễn Văn An        | 12000000.00 | Nhân sự                 |
| Trần Thị Bình        | 15000000.00 | Công nghệ thông tin     |
| Lê Quốc Cường        | 13000000.00 | Công nghệ thông tin     |
| Phạm Hồng Đăng       | 11000000.00 | Tài chính               |
| Hoàng Văn Nam        | 14000000.00 | NULL                    |
+----------------------+-------------+-------------------------+
5 rows in set
```

Lần này có đủ 5 nhân viên. Nam vẫn có mặt, cột `department_name` của anh là `NULL`.

"Trái" và "phải" chỉ là **thứ tự viết** trong câu lệnh, không liên quan tới bảng nào là cha, bảng nào là con. `LEFT JOIN` còn viết đầy đủ là `LEFT OUTER JOIN`, ý nghĩa như nhau.

> [!NOTE]
> `LEFT JOIN` bảo đảm mỗi dòng bảng trái xuất hiện **ít nhất** một lần, không phải **đúng** một lần. Nếu khớp với 3 dòng bên phải thì vẫn thành 3 dòng.

### 4.2. Tìm dòng không khớp

Dòng không khớp thì cột bên phải là `NULL`. Tận dụng điều đó, ta tìm được những dòng "**không có**" ở bảng kia.

**Ví dụ:** tìm những nhân viên chưa tham gia phòng ban nào.

```sql
SELECT e.name, d.department_name
FROM employees AS e
LEFT JOIN departments AS d ON e.department_id = d.id
WHERE d.id IS NULL;
```

**Kết quả:**

```text
+-----------------+-----------------+
| name            | department_name |
+-----------------+-----------------+
| Hoàng Văn Nam   | NULL            |
+-----------------+-----------------+
1 row in set
```

![LEFT JOIN giữ đủ 5 nhân viên, lọc d.id IS NULL còn lại Nam](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/05-left-join-null.png)

Mẫu này gọi là **anti join**. Đổi vai trò hai bảng để tìm phòng ban chưa có nhân viên:

```sql
SELECT d.department_name
FROM departments AS d
LEFT JOIN employees AS e ON e.department_id = d.id
WHERE e.id IS NULL;
```

**Kết quả:**

```text
+-----------------+
| department_name |
+-----------------+
| Marketing       |
+-----------------+
1 row in set
```

> [!NOTE]
> Khi tìm dòng không khớp, hãy tập thói quen kiểm tra **khóa chính** (`d.id IS NULL`): khóa chính không bao giờ `NULL`, nên hễ thấy `NULL` thì chắc chắn là không khớp. Nếu kiểm tra một cột vốn cho phép `NULL`, dòng có khớp mà cột đó trống cũng bị lấy nhầm.

### 4.3. Đếm với LEFT JOIN: COUNT(*) hay COUNT(cột)?

Đếm số nhân viên của **mọi** phòng, kể cả phòng chưa có ai:

```sql
SELECT d.department_name,
       COUNT(*) AS wrong_count,
       COUNT(e.id) AS employee_count
FROM departments AS d
LEFT JOIN employees AS e ON e.department_id = d.id
GROUP BY d.id, d.department_name;
```

**Kết quả:**

```text
+-------------------------+-------------+----------------+
| department_name         | wrong_count | employee_count |
+-------------------------+-------------+----------------+
| Nhân sự                 |           1 |              1 |
| Công nghệ thông tin     |           2 |              2 |
| Tài chính               |           1 |              1 |
| Marketing               |           1 |              0 |
+-------------------------+-------------+----------------+
4 rows in set
```

`Marketing` không có ai nhưng `COUNT(*)` ra `1`, vì `LEFT JOIN` vẫn giữ lại **một dòng** cho Marketing (với phần nhân viên là `NULL`), và `COUNT(*)` đếm dòng. `COUNT(e.id)` chỉ đếm giá trị khác `NULL` nên ra đúng `0`.

> [!IMPORTANT]
> Đếm sau `LEFT JOIN` thì dùng **`COUNT(khóa chính của bảng phải)`**, không dùng `COUNT(*)`. Đây là câu hỏi phỏng vấn rất hay gặp.

---

## 5. RIGHT JOIN

`RIGHT JOIN` ngược lại với `LEFT JOIN`: giữ **tất cả các dòng của bảng bên phải**.

```sql
SELECT e.name, d.department_name
FROM employees AS e
RIGHT JOIN departments AS d ON e.department_id = d.id;
```

**Kết quả:**

```text
+----------------------+-------------------------+
| name                 | department_name         |
+----------------------+-------------------------+
| Nguyễn Văn An        | Nhân sự                 |
| Trần Thị Bình        | Công nghệ thông tin     |
| Lê Quốc Cường        | Công nghệ thông tin     |
| Phạm Hồng Đăng       | Tài chính               |
| NULL                 | Marketing               |
+----------------------+-------------------------+
5 rows in set
```

Lần này `Marketing` xuất hiện với `name` là `NULL`, còn Nam thì biến mất.

`A RIGHT JOIN B` luôn viết lại được thành `B LEFT JOIN A`. Thực tế hầu như ai cũng chỉ dùng `LEFT JOIN`, vì đọc từ trên xuống thấy ngay bảng đầu tiên là bảng được giữ đủ dòng. Trộn cả hai loại trong một câu rất khó đọc.

---

## 6. FULL OUTER JOIN

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. MySQL không có FULL OUTER JOIN

![Kết quả LEFT JOIN gộp với kết quả RIGHT JOIN bằng UNION, bốn dòng khớp chỉ giữ một lần, thêm Nam và Marketing](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/05-full-outer-join.png)

`FULL OUTER JOIN` giữ đủ dòng của **cả hai** bảng, bằng `LEFT JOIN` cộng với `RIGHT JOIN`. PostgreSQL, SQL Server, Oracle có lệnh này, còn **MySQL thì không**:

```sql
SELECT e.name, d.department_name
FROM employees AS e
FULL OUTER JOIN departments AS d ON e.department_id = d.id;
```

```text
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'FULL OUTER JOIN departments AS d ON e.department_id = d.id' at line 3
```

**Cách thay thế:** lấy kết quả `LEFT JOIN` gộp với kết quả `RIGHT JOIN` bằng `UNION`.

```sql
SELECT employees.name, employees.salary, departments.department_name
FROM employees
LEFT JOIN departments ON employees.department_id = departments.id
UNION
SELECT employees.name, employees.salary, departments.department_name
FROM employees
RIGHT JOIN departments ON employees.department_id = departments.id;
```

**Kết quả:**

```text
+----------------------+-------------+-------------------------+
| name                 | salary      | department_name         |
+----------------------+-------------+-------------------------+
| Nguyễn Văn An        | 12000000.00 | Nhân sự                 |
| Trần Thị Bình        | 15000000.00 | Công nghệ thông tin     |
| Lê Quốc Cường        | 13000000.00 | Công nghệ thông tin     |
| Phạm Hồng Đăng       | 11000000.00 | Tài chính               |
| Hoàng Văn Nam        | 14000000.00 | NULL                    |
| NULL                 |        NULL | Marketing               |
+----------------------+-------------+-------------------------+
6 rows in set
```

Có cả Nam lẫn Marketing. Các dòng khớp có mặt ở cả hai phần, `UNION` tự loại phần lặp ([bài 3, mục 6.2](./03-functions-and-set-operations.md#62-union)).

> [!WARNING]
> Cách dùng `UNION` có một điểm yếu là loại **mọi** dòng giống nhau, kể cả hai nhân viên **khác nhau** nhưng trùng tên, trùng lương, cùng phòng. Cách chính xác hơn là dùng `UNION ALL` và chỉ lấy thêm phần **không khớp** từ bảng phải:
>
> ```sql
> SELECT e.name, e.salary, d.department_name
> FROM employees AS e LEFT JOIN departments AS d ON e.department_id = d.id
> UNION ALL
> SELECT e.name, e.salary, d.department_name
> FROM employees AS e RIGHT JOIN departments AS d ON e.department_id = d.id
> WHERE e.id IS NULL;
> ```
>
> Hoặc đơn giản là chọn thêm khóa chính `e.id` vào `SELECT` thì `UNION` không gộp nhầm nữa.

### 6.2. Chỉ lấy phần không khớp ở cả hai bên

**Ví dụ:** lấy các dòng của A không có trong B **và** các dòng của B không có trong A. Trên hệ quản trị có `FULL OUTER JOIN`:

```sql
SELECT * FROM TableA A
FULL OUTER JOIN TableB B ON A.key = B.key
WHERE A.key IS NULL OR B.key IS NULL;
```

Trên MySQL, ghép hai phần không khớp lại:

```sql
SELECT e.name, d.department_name
FROM employees AS e LEFT JOIN departments AS d ON e.department_id = d.id
WHERE d.id IS NULL
UNION ALL
SELECT e.name, d.department_name
FROM employees AS e RIGHT JOIN departments AS d ON e.department_id = d.id
WHERE e.id IS NULL;
```

**Kết quả:**

```text
+-----------------+-----------------+
| name            | department_name |
+-----------------+-----------------+
| Hoàng Văn Nam   | NULL            |
| NULL            | Marketing       |
+-----------------+-----------------+
2 rows in set
```

Ra đúng hai nhân vật đặc biệt: Nam chưa có phòng và Marketing chưa có người.

**Chuyển điều kiện `IS NULL` từ `WHERE` sang `ON` thì sao?** Sẽ ra kết quả hoàn toàn khác. Khi đó điều kiện ghép là `A.key = B.key AND (A.key IS NULL OR B.key IS NULL)`. Đã bằng nhau thì không thể là `NULL`, nên điều kiện này **không bao giờ đúng**, không cặp nào ghép được, và mọi dòng của cả hai bảng đều bị coi là "không khớp" rồi trả ra hết. Lý do sâu hơn ở [mục 9](#9-điều-kiện-đặt-ở-on-hay-where).

> [!NOTE]
> `key` là **từ khóa** của MySQL, dùng làm tên cột phải bọc trong dấu nháy ngược: `` A.`key` ``. Tốt nhất là đặt tên khác.

---

## 7. CROSS JOIN

`CROSS JOIN` ghép **mỗi** dòng bảng này với **mọi** dòng bảng kia, không có điều kiện. Số dòng kết quả bằng **tích** số dòng hai bảng.

**Ví dụ:** 5 nhân viên và 4 phòng ban ra 5 x 4 = 20 dòng.

```sql
SELECT COUNT(*) AS total_rows
FROM employees
CROSS JOIN departments;
```

**Kết quả:**

```text
+------------+
| total_rows |
+------------+
|         20 |
+------------+
1 row in set
```

Xem thử các dòng của riêng Nguyễn Văn An:

```sql
SELECT employees.name, departments.department_name
FROM employees
CROSS JOIN departments
WHERE employees.id = 1
ORDER BY departments.id;
```

**Kết quả:**

```text
+------------------+-------------------------+
| name             | department_name         |
+------------------+-------------------------+
| Nguyễn Văn An    | Nhân sự                 |
| Nguyễn Văn An    | Công nghệ thông tin     |
| Nguyễn Văn An    | Tài chính               |
| Nguyễn Văn An    | Marketing               |
+------------------+-------------------------+
4 rows in set
```

![Bảng 5 nhân viên và 4 phòng ban tạo thành 20 ô, chỉ 4 ô là đúng thực tế](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/05-cross-join.png)

An được ghép với cả 4 phòng, dù thực tế chỉ thuộc phòng Nhân sự. Vì vậy phần lớn các tổ hợp này **không có nghĩa**.

> [!CAUTION]
> Trong MySQL, viết `JOIN` mà **quên `ON`** thì không báo lỗi, câu lệnh lặng lẽ trở thành `CROSS JOIN`. Hai bảng 10.000 dòng sẽ ra **100 triệu** dòng, đủ làm treo máy chủ. Thấy kết quả nhiều dòng bất thường, hãy kiểm tra `ON` đầu tiên. (`LEFT JOIN` thiếu `ON` thì báo `ERROR 1064`.)

**Khi nào `CROSS JOIN` có ích?** Khi thật sự cần **mọi tổ hợp**: mọi màu với mọi kích cỡ của một mẫu áo, mọi nhân viên với mọi ngày trong tháng để lập bảng chấm công, mọi đội với mọi đội để xếp lịch thi đấu.

```sql
SELECT c.color, s.size
FROM (SELECT 'Đỏ' AS color UNION SELECT 'Xanh') AS c
CROSS JOIN (SELECT 'S' AS size UNION SELECT 'M' UNION SELECT 'L') AS s;
```

**Kết quả:**

```text
+-------+------+
| color | size |
+-------+------+
| Xanh  | S    |
| Đỏ    | S    |
| Xanh  | M    |
| Đỏ    | M    |
| Xanh  | L    |
| Đỏ    | L    |
+-------+------+
6 rows in set
```

---

## 8. SELF JOIN

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. Ghép một bảng với chính nó

`SELF JOIN` **không phải một lệnh riêng**, mà là `JOIN` bình thường nhưng cả hai bên là **cùng một bảng**. Dùng khi cần so sánh các dòng trong cùng bảng với nhau. Bắt buộc đặt **hai bí danh khác nhau**, coi như có hai bản sao của bảng.

**Ví dụ:** tìm các cặp nhân viên cùng phòng ban.

```sql
SELECT e1.name AS employee_1, e2.name AS employee_2, d.department_name
FROM employees AS e1
INNER JOIN employees AS e2
        ON e1.department_id = e2.department_id
       AND e1.id < e2.id
INNER JOIN departments AS d ON d.id = e1.department_id;
```

**Kết quả:**

```text
+--------------------+---------------------+-------------------------+
| employee_1         | employee_2          | department_name         |
+--------------------+---------------------+-------------------------+
| Trần Thị Bình      | Lê Quốc Cường       | Công nghệ thông tin     |
+--------------------+---------------------+-------------------------+
1 row in set
```

**Vì sao cần `e1.id < e2.id`?** Thử bỏ điều kiện này đi:

```sql
SELECT e1.name AS employee_1, e2.name AS employee_2
FROM employees AS e1
INNER JOIN employees AS e2 ON e1.department_id = e2.department_id
WHERE e1.department_id = 2;
```

**Kết quả:**

```text
+---------------------+---------------------+
| employee_1          | employee_2          |
+---------------------+---------------------+
| Trần Thị Bình       | Trần Thị Bình       |
| Trần Thị Bình       | Lê Quốc Cường       |
| Lê Quốc Cường       | Trần Thị Bình       |
| Lê Quốc Cường       | Lê Quốc Cường       |
+---------------------+---------------------+
4 rows in set
```

![Bảng 2 x 2 của phòng Công nghệ thông tin, chỉ giữ ô có e1.id nhỏ hơn e2.id](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/05-self-join-pairs.png)

Có người tự ghép với chính mình (Bình, Bình) và mỗi cặp bị lặp hai lần (Bình, Cường), (Cường, Bình). Điều kiện `e1.id < e2.id` loại cả hai trường hợp, chỉ giữ một lần cho mỗi cặp. Dùng `<>` thì chỉ loại được trường hợp tự ghép, cặp vẫn bị lặp.

> [!NOTE]
> Luôn viết điều kiện nối ở `ON`. MySQL vẫn chạy khi viết `JOIN` không có `ON` rồi đặt điều kiện ở `WHERE`, nhưng hệ quản trị khác thì báo lỗi. Cặp nhân viên chưa có phòng sẽ không được tìm thấy, vì `NULL = NULL` không đúng.

### 8.2. Nhân viên và người quản lý

Ứng dụng kinh điển nhất của `SELF JOIN` là dữ liệu **phân cấp**: người quản lý cũng là một nhân viên, nằm cùng bảng. Cột `manager_id` trỏ tới `id` của chính bảng `staff`.

```sql
SELECT s.name AS staff, m.name AS manager
FROM staff AS s
LEFT JOIN staff AS m ON s.manager_id = m.id;
```

**Kết quả:**

```text
+--------+---------+
| staff  | manager |
+--------+---------+
| Lan    | NULL    |
| Minh   | Lan     |
| Hoa    | Lan     |
| Tuấn   | Minh    |
+--------+---------+
4 rows in set
```

- `s` là "bản sao" đóng vai nhân viên, `m` là "bản sao" đóng vai quản lý.
- Dùng `LEFT JOIN` để không mất Lan, người đứng đầu, không có ai quản lý. `INNER JOIN` sẽ chỉ còn 3 dòng.

---

## 9. Điều kiện đặt ở ON hay WHERE?

### 9.1. Thử với cùng một điều kiện

**Ví dụ:** cho biết các nhân viên bán hàng tham gia vào đơn hàng phía Bắc (`North`) như thế nào, dùng `LEFT JOIN` để thấy cả người **không** liên quan.

**Cách 1:** đặt điều kiện ở `WHERE`.

```sql
SELECT s.sales_id, s.name, o.order_id, o.region
FROM salesperson AS s
LEFT JOIN orders AS o ON s.sales_id = o.sales_id
WHERE o.region = 'North';
```

**Kết quả:**

```text
+----------+-------+----------+--------+
| sales_id | name  | order_id | region |
+----------+-------+----------+--------+
|        1 | Alice |      101 | North  |
|        2 | Bob   |      103 | North  |
+----------+-------+----------+--------+
2 rows in set
```

**Cách 2:** đặt điều kiện ở `ON`.

```sql
SELECT s.sales_id, s.name, o.order_id, o.region
FROM salesperson AS s
LEFT JOIN orders AS o ON s.sales_id = o.sales_id AND o.region = 'North';
```

**Kết quả:**

```text
+----------+---------+----------+--------+
| sales_id | name    | order_id | region |
+----------+---------+----------+--------+
|        1 | Alice   |      101 | North  |
|        2 | Bob     |      103 | North  |
|        3 | Charlie |     NULL | NULL   |
|        4 | Diana   |     NULL | NULL   |
+----------+---------+----------+--------+
4 rows in set
```

![ON lọc trong lúc ghép nên vẫn giữ đủ bảng trái, WHERE lọc sau khi ghép nên loại mất Charlie và Diana](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/05-join-on-vs-where.png)

### 9.2. Vì sao khác nhau?

Hai điều kiện chạy ở **hai thời điểm khác nhau**:

- **`ON` quyết định cặp nào được ghép.** Charlie chỉ có đơn phía Nam, không ghép được với đơn `North` nào, nhưng `LEFT JOIN` vẫn giữ Charlie lại với phần đơn hàng là `NULL`.
- **`WHERE` lọc kết quả sau khi đã ghép xong.** Dòng của Diana có `region` là `NULL`, mà `NULL = 'North'` không đúng, nên bị loại. Dòng của Charlie có `region` là `South` nên cũng bị loại.

| | Điều kiện của bảng phải ở `ON` | Điều kiện của bảng phải ở `WHERE` |
| :--- | :--- | :--- |
| Trả lời câu hỏi | "Mọi nhân viên, kèm đơn phía Bắc **nếu có**" | "Những nhân viên **có** đơn phía Bắc" |
| Số người | Đủ 4 | Chỉ 2 |
| `LEFT JOIN` còn tác dụng? | Còn | **Mất**, thành ra giống `INNER JOIN` |

> [!IMPORTANT]
> **Quy tắc với `LEFT JOIN`:** điều kiện về **bảng phải** thường đặt ở **`ON`**. Điều kiện về **bảng trái** (muốn bớt người) đặt ở **`WHERE`**. Ngoại lệ duy nhất cho bảng phải ở `WHERE` là `IS NULL`, dùng để tìm dòng không khớp ([mục 4.2](#42-tìm-dòng-không-khớp)).

Với **`INNER JOIN`** thì đặt ở `ON` hay `WHERE` đều **ra kết quả như nhau**, vì dòng không ghép được đằng nào cũng bị loại. Khi đó cứ theo ý nghĩa: điều kiện nối đặt ở `ON`, điều kiện lọc đặt ở `WHERE`.

### 9.3. Nhận xét một câu lệnh

Một người viết câu sau với mục đích "tìm những nhân viên có hoặc không thuộc phòng IT". Bạn thấy có vấn đề gì?

```sql
SELECT e.name, d.department_name
FROM employees AS e
LEFT JOIN departments AS d ON e.department_id = d.id
WHERE d.department_name = 'IT';
```

**Kết quả:**

```text
Empty set
```

Có **hai vấn đề**:

1. Điều kiện về bảng phải đặt ở `WHERE` nên `LEFT JOIN` mất tác dụng, chỉ còn người **có** thuộc phòng, người **không** thuộc bị loại. Trái với mục đích.
2. Trong dữ liệu không có phòng nào tên `'IT'`, tên thật là `'Công nghệ thông tin'`, nên kết quả rỗng.

Sửa lại bằng cách chuyển điều kiện lên `ON` và dùng đúng tên:

```sql
SELECT e.name, d.department_name,
       IF(d.id IS NULL, 'Không', 'Có') AS in_it
FROM employees AS e
LEFT JOIN departments AS d
       ON e.department_id = d.id AND d.department_name = 'Công nghệ thông tin';
```

**Kết quả:**

```text
+----------------------+-------------------------+--------+
| name                 | department_name         | in_it  |
+----------------------+-------------------------+--------+
| Nguyễn Văn An        | NULL                    | Không  |
| Trần Thị Bình        | Công nghệ thông tin     | Có     |
| Lê Quốc Cường        | Công nghệ thông tin     | Có     |
| Phạm Hồng Đăng       | NULL                    | Không  |
| Hoàng Văn Nam        | NULL                    | Không  |
+----------------------+-------------------------+--------+
5 rows in set
```

Lưu ý `department_name` là `NULL` ở đây có nghĩa "không thuộc phòng Công nghệ thông tin", không có nghĩa là "chưa có phòng".

---

## 10. Nối nhiều bảng

### 10.1. Tìm nhân viên có đơn hàng của công ty RED

Muốn biết ai bán hàng cho công ty `RED` phải đi qua ba bảng: `salesperson` nối `orders` bằng `sales_id`, rồi `orders` nối `company` bằng `com_id`. Cứ mỗi bảng thêm vào là thêm một cặp `JOIN ... ON`.

```mermaid
flowchart LR
    S["salesperson<br/>(sales_id, name)"] -- "sales_id" --> O["orders<br/>(order_id, sales_id, com_id)"]
    O -- "com_id" --> C["company<br/>(com_id, name)"]
```

**Thử viết câu đầu tiên nghĩ ra:**

```sql
SELECT p.name
FROM salesperson AS p
LEFT JOIN orders AS o ON p.sales_id = o.sales_id
LEFT JOIN company AS c ON c.com_id = o.com_id AND c.name = 'RED';
```

**Kết quả:**

```text
+---------+
| name    |
+---------+
| Alice   |
| Alice   |
| Bob     |
| Bob     |
| Charlie |
| Diana   |
+---------+
6 rows in set
```

> [!WARNING]
> Câu này **không giải được đề bài** "tìm nhân viên có liên quan đến đơn hàng của công ty RED". Theo đúng quy tắc ở mục 9, `LEFT JOIN` với điều kiện ở `ON` giữ lại **mọi** nhân viên, nên Charlie và Diana (không liên quan tới RED) vẫn xuất hiện, còn Alice, Bob bị lặp vì mỗi người có hai đơn.

**Cách đúng:** cần người **có** đơn với RED thì dùng `INNER JOIN`, thêm `DISTINCT` phòng khi một người bán nhiều đơn cho RED:

```sql
SELECT DISTINCT p.sales_id, p.name
FROM salesperson AS p
INNER JOIN orders AS o ON p.sales_id = o.sales_id
INNER JOIN company AS c ON c.com_id = o.com_id
WHERE c.name = 'RED';
```

**Kết quả:**

```text
+----------+-------+
| sales_id | name  |
+----------+-------+
|        1 | Alice |
|        2 | Bob   |
+----------+-------+
2 rows in set
```

Dò trên ba bảng thật thì đường đi như sau:

![Từ salesperson qua orders tới company, đơn 101 và 104 dẫn tới Alice và Bob](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/05-three-tables.png)

### 10.2. Câu ngược lại: người không có đơn nào với RED

Đây là câu phỏng vấn quen thuộc. Nhiều người viết `WHERE c.name <> 'RED'`, nhưng câu đó trả về người **có đơn với công ty khác**, vẫn gồm cả Alice và Bob. Cách đúng là tìm mọi người có đơn với RED, rồi lấy những người **còn lại**:

```sql
SELECT p.name
FROM salesperson AS p
WHERE NOT EXISTS (
    SELECT 1
    FROM orders AS o
    INNER JOIN company AS c ON c.com_id = o.com_id
    WHERE o.sales_id = p.sales_id AND c.name = 'RED'
);
```

**Kết quả:**

```text
+---------+
| name    |
+---------+
| Charlie |
| Diana   |
+---------+
2 rows in set
```

Diana chưa bán đơn nào cũng được tính là "không có đơn với RED".

> [!CAUTION]
> Trong chuỗi `JOIN`, một `INNER JOIN` đặt **sau** `LEFT JOIN` có thể làm mất dòng mà `LEFT JOIN` vừa giữ. `salesperson LEFT JOIN orders ... INNER JOIN company ON company.com_id = orders.com_id` sẽ loại Diana, vì `orders.com_id` của cô là `NULL`. Đã bắt đầu bằng `LEFT JOIN` thì các bảng nối tiếp phía sau thường cũng phải là `LEFT JOIN`.

---

## 11. Bài toán tìm kiếm tồn tại

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Dạng bài: "tìm những A mà **có ít nhất một** B thỏa điều kiện". Ta chỉ cần biết **có hay không**, không cần thông tin của B.

### 11.1. Ghế trống liền nhau

**Ví dụ:** bảng `cinema` ghi ghế nào còn trống (`free = 1`). Tìm các ghế trống mà ghế **ngay bên cạnh** cũng trống.

![Hàng ghế 1 tới 8, ghế 3, 4, 5, 7, 8 thỏa điều kiện](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/05-cinema-seats.png)

**Cách 1: `SELF JOIN`.** Ghép mỗi ghế với ghế có số lớn hơn hoặc nhỏ hơn 1 đơn vị:

```sql
SELECT DISTINCT c1.seat_id
FROM cinema AS c1
INNER JOIN cinema AS c2 ON c1.seat_id = c2.seat_id + 1
                        OR c1.seat_id = c2.seat_id - 1
WHERE c1.free = 1 AND c2.free = 1
ORDER BY c1.seat_id;
```

**Kết quả:**

```text
+---------+
| seat_id |
+---------+
|       3 |
|       4 |
|       5 |
|       7 |
|       8 |
+---------+
5 rows in set
```

- Ghế 1 trống nhưng ghế 2 đã có người nên bị loại.
- **Cần `DISTINCT`** vì ghế 4 có cả hai bên (3 và 5) đều trống, nên được ghép hai lần.
- Điều kiện nối không nhất thiết là dấu `=` giữa hai cột, đây là ví dụ nối bằng biểu thức. Viết gọn hơn: `ON ABS(c1.seat_id - c2.seat_id) = 1`.

**Cách 2: `EXISTS`.** Với mỗi ghế trống, hỏi "có ghế trống nào kế bên không?". Mỗi ghế chỉ được xét một lần nên **không cần `DISTINCT`**:

```sql
SELECT c1.seat_id
FROM cinema AS c1
WHERE c1.free = 1
  AND EXISTS (
      SELECT 1
      FROM cinema AS c2
      WHERE c2.free = 1
        AND (c2.seat_id = c1.seat_id - 1 OR c2.seat_id = c1.seat_id + 1)
  )
ORDER BY c1.seat_id;
```

**Kết quả:**

```text
+---------+
| seat_id |
+---------+
|       3 |
|       4 |
|       5 |
|       7 |
|       8 |
+---------+
5 rows in set
```

### 11.2. Khách hàng từng đặt hàng trong năm khác 2007

**Ví dụ:** tìm khách hàng đã từng đặt hàng trong một năm **khác 2007**. Dữ liệu: khách A đặt năm 2006 và 2007, khách B chỉ đặt năm 2007, khách C đặt **hai đơn** năm 2008, khách D chưa đặt lần nào.

**Cách 1: `IN`**

```sql
SELECT c.*
FROM customer AS c
WHERE c.cust_id IN (
    SELECT cust_id FROM sales_order WHERE YEAR(order_date) <> 2007
);
```

**Kết quả:**

```text
+---------+--------------+
| cust_id | contact_name |
+---------+--------------+
|       1 | Khách A      |
|       3 | Khách C      |
+---------+--------------+
2 rows in set
```

**Cách 2: `EXISTS`**, cho cùng kết quả:

```sql
SELECT c.*
FROM customer AS c
WHERE EXISTS (
    SELECT 1 FROM sales_order AS so
    WHERE so.cust_id = c.cust_id AND YEAR(so.order_date) <> 2007
);
```

```text
+---------+--------------+
| cust_id | contact_name |
+---------+--------------+
|       1 | Khách A      |
|       3 | Khách C      |
+---------+--------------+
2 rows in set
```

**Cách 3: `JOIN` kèm `DISTINCT`.** Thử bỏ `DISTINCT` trước để thấy vấn đề:

```sql
SELECT c.*
FROM customer AS c
INNER JOIN sales_order AS so ON so.cust_id = c.cust_id
WHERE YEAR(so.order_date) <> 2007;
```

**Kết quả:**

```text
+---------+--------------+
| cust_id | contact_name |
+---------+--------------+
|       1 | Khách A      |
|       3 | Khách C      |
|       3 | Khách C      |
+---------+--------------+
3 rows in set
```

Khách C bị lặp vì có hai đơn. Phải viết `SELECT DISTINCT c.*` mới ra đúng 2 khách.

**So sánh ba cách:**

| | `IN` | `EXISTS` | `JOIN` + `DISTINCT` |
| :--- | :--- | :--- | :--- |
| Dòng thừa | Không | Không | Có, phải bỏ bằng `DISTINCT` |
| Dừng khi tìm thấy một dòng khớp | Có | Có | Không, ghép hết mọi đơn |
| Lấy thêm cột của đơn hàng | Không | Không | **Được** |
| Nên dùng khi | Chỉ cần biết có hay không | Chỉ cần biết có hay không, điều kiện phức tạp | Cần **hiển thị** cả thông tin của bảng kia |

Trên MySQL 8, `EXPLAIN` cho thấy `IN` và `EXISTS` ở ví dụ này được chuyển thành **cùng một kế hoạch thực thi**, đều dừng ở dòng khớp đầu tiên (ghi là `FirstMatch`). Vì vậy chọn cách nào dễ đọc hơn, không cần lo cái nào nhanh hơn.

> [!WARNING]
> Đọc kỹ đề: "**từng** đặt hàng trong năm khác 2007" khác với "**không** đặt hàng trong năm 2007". Khách A có đơn năm 2006 nên thỏa câu đầu, nhưng cũng có đơn năm 2007 nên không thỏa câu sau. Câu sau phải viết bằng `NOT EXISTS`, và khách D cũng nằm trong kết quả:

```sql
SELECT c.*
FROM customer AS c
WHERE NOT EXISTS (
    SELECT 1 FROM sales_order AS so
    WHERE so.cust_id = c.cust_id AND YEAR(so.order_date) = 2007
);
```

**Kết quả:**

```text
+---------+--------------+
| cust_id | contact_name |
+---------+--------------+
|       3 | Khách C      |
|       4 | Khách D      |
+---------+--------------+
2 rows in set
```

---

## 12. Lỗi thường gặp

| # | Lỗi | Hậu quả | Cách đúng |
| :---: | :--- | :--- | :--- |
| 1 | Dùng `INNER JOIN` khi cần đủ mọi dòng của một bảng | Mất dòng không khớp, không báo lỗi | `LEFT JOIN` |
| 2 | Viết `JOIN` quên `ON` | Thành `CROSS JOIN`, kết quả khổng lồ | Luôn viết `ON` |
| 3 | Tên cột trùng mà không ghi bảng | `ERROR 1052 ... ambiguous` | `e.id`, `d.id` |
| 4 | Đặt bí danh rồi vẫn dùng tên bảng gốc | `ERROR 1054` | Dùng bí danh thống nhất |
| 5 | Điều kiện của bảng phải đặt ở `WHERE` khi `LEFT JOIN` | `LEFT JOIN` thành `INNER JOIN` | Đặt ở `ON` |
| 6 | Dùng `LEFT JOIN ... ON ... AND c.name = 'RED'` để **lọc** người | Vẫn ra đủ mọi người | `INNER JOIN`, hoặc điều kiện ở `WHERE` |
| 7 | `COUNT(*)` sau `LEFT JOIN` | Dòng không khớp bị đếm là 1 | `COUNT(khóa chính bảng phải)` |
| 8 | Viết `FULL OUTER JOIN` trên MySQL | `ERROR 1064` | `LEFT JOIN` `UNION` `RIGHT JOIN` |
| 9 | Viết `FULL JOIN` trên MySQL | `ERROR 1054` khó hiểu, vì MySQL coi `FULL` là **bí danh** của bảng trước đó | Như trên |
| 10 | `SELF JOIN` thiếu `e1.id < e2.id` | Tự ghép với mình, cặp bị lặp | Thêm điều kiện so sánh khóa chính |
| 11 | `INNER JOIN` nối sau `LEFT JOIN` | Mất dòng vừa giữ được | Dùng tiếp `LEFT JOIN` |
| 12 | `JOIN` rồi mới thấy dòng bị lặp, thêm `DISTINCT` cho qua | Che lỗi, chậm, `SUM` vẫn sai | Tìm hiểu vì sao lặp, dùng `EXISTS` nếu chỉ cần biết có hay không |
| 13 | Kiểm tra không khớp bằng cột cho phép `NULL` | Lấy nhầm dòng có khớp | Kiểm tra khóa chính `IS NULL` |
| 14 | `JOIN departments USING (id)` vì thấy cùng tên cột | Ghép mã nhân viên với mã phòng, **sai hoàn toàn mà không báo lỗi** | `USING` chỉ dùng khi hai cột cùng tên **và cùng ý nghĩa** |
| 15 | Tìm người không có đơn với RED bằng `c.name <> 'RED'` | Ra người có đơn với công ty khác | `NOT EXISTS` |

---

## 13. Tổng hợp cú pháp

| Mục đích | Cú pháp |
| :--- | :--- |
| Chỉ lấy dòng khớp | `FROM a INNER JOIN b ON a.b_id = b.id` |
| Giữ đủ bảng trái | `FROM a LEFT JOIN b ON a.b_id = b.id` |
| Giữ đủ bảng phải | `FROM a RIGHT JOIN b ON a.b_id = b.id` |
| Giữ đủ cả hai (MySQL) | `... LEFT JOIN ... UNION ... RIGHT JOIN ...` |
| Mọi tổ hợp | `FROM a CROSS JOIN b` |
| Ghép với chính nó | `FROM a AS a1 JOIN a AS a2 ON ... AND a1.id < a2.id` |
| Dòng của `a` không có trong `b` | `FROM a LEFT JOIN b ON ... WHERE b.id IS NULL` |
| Đếm kể cả số 0 | `SELECT a.id, COUNT(b.id) FROM a LEFT JOIN b ON ... GROUP BY a.id` |
| Nối ba bảng | `FROM a JOIN b ON ... JOIN c ON ...` |
| Hai cột nối cùng tên | `FROM a JOIN b USING (sales_id)` |
| Kiểm tra tồn tại | `WHERE EXISTS (SELECT 1 FROM b WHERE b.a_id = a.id ...)` |

---

## 14. Tóm tắt nhanh

> [!NOTE]
> - `JOIN` so từng cặp dòng, cặp nào thỏa `ON` thì ghép. **Một dòng có thể được ghép nhiều lần**, `NULL` không ghép được với gì.
> - `INNER JOIN` chỉ giữ dòng khớp. `LEFT JOIN` giữ đủ bảng trái. `RIGHT JOIN` giữ đủ bảng phải, nên viết lại thành `LEFT JOIN`.
> - MySQL **không có `FULL OUTER JOIN`**, thay bằng `LEFT JOIN` `UNION` `RIGHT JOIN`.
> - `CROSS JOIN` ra tích số dòng hai bảng. **Quên `ON` là thành `CROSS JOIN`**.
> - `SELF JOIN` cần hai bí danh, thêm `e1.id < e2.id` để không lặp cặp.
> - Với `LEFT JOIN`: điều kiện bảng phải ở **`ON`** thì giữ đủ bảng trái, ở **`WHERE`** thì thành `INNER JOIN`. Với `INNER JOIN` thì như nhau.
> - Tìm dòng không khớp: `LEFT JOIN ... WHERE khóa_chính_bảng_phải IS NULL`.
> - Đếm sau `LEFT JOIN` dùng `COUNT(khóa_chính_bảng_phải)`, không dùng `COUNT(*)`.
> - Chỉ cần biết **có hay không** thì dùng `EXISTS` hoặc `IN`, không cần `JOIN` rồi `DISTINCT`.

---

## 15. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.
>
> Các ví dụ trong bài đã thêm và sửa dữ liệu, nên hãy chạy lại script ở [mục 1](#1-chuẩn-bị-dữ-liệu) trước khi làm để kết quả giống lời giải.

### 15.1. Dễ: Đếm dòng trước khi chạy

Có 5 nhân viên (Nam chưa có phòng) và 4 phòng (Marketing chưa có ai, phòng Công nghệ thông tin có 2 người). Mỗi phép nối trả về mấy dòng?

1. `employees INNER JOIN departments`
2. `employees LEFT JOIN departments`
3. `employees RIGHT JOIN departments`
4. `employees CROSS JOIN departments`

<details>
<summary><b>Gợi ý</b></summary>

Bắt đầu từ số cặp khớp. `LEFT JOIN` cộng thêm những dòng bên trái không khớp, `RIGHT JOIN` cộng thêm những dòng bên phải không khớp.

</details>

<details>
<summary><b>Lời giải</b></summary>

| Phép nối | Số dòng | Cách tính |
| :--- | :---: | :--- |
| `INNER JOIN` | 4 | An, Bình, Cường, Đăng |
| `LEFT JOIN` | 5 | 4 cặp khớp, cộng Nam |
| `RIGHT JOIN` | 5 | 4 cặp khớp, cộng Marketing |
| `CROSS JOIN` | 20 | 5 x 4 |

Tập thói quen **đoán số dòng** trước khi chạy. Kết quả ra nhiều hơn dự đoán thường là dấu hiệu điều kiện nối bị thiếu.

</details>

### 15.2. Vừa: Hỏi về phòng ban và nhân viên bán hàng

1. Tên mọi phòng ban và **số nhân viên**, phòng không có ai phải hiện 0.
2. Nhân viên bán hàng nào **chưa có đơn nào**?
3. Tên người bán, tên công ty của các đơn ở khu vực `North`.

<details>
<summary><b>Gợi ý</b></summary>

Câu 1: `LEFT JOIN` từ `departments`, và đếm `COUNT(e.id)` chứ không phải `COUNT(*)`. Câu 2: `LEFT JOIN` rồi lọc `IS NULL`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
SELECT d.department_name, COUNT(e.id) AS members
FROM departments AS d
LEFT JOIN employees AS e ON e.department_id = d.id
GROUP BY d.id, d.department_name
ORDER BY members DESC, d.department_name;
```

**Kết quả:**

```text
+---------------------+---------+
| department_name     | members |
+---------------------+---------+
| Công nghệ thông tin |       2 |
| Nhân sự             |       1 |
| Tài chính           |       1 |
| Marketing           |       0 |
+---------------------+---------+
4 rows in set
```

```sql
SELECT s.name
FROM salesperson AS s
LEFT JOIN orders AS o ON o.sales_id = s.sales_id
WHERE o.order_id IS NULL;
```

**Kết quả:**

```text
+-------+
| name  |
+-------+
| Diana |
+-------+
1 row in set
```

```sql
SELECT s.name AS salesperson, c.name AS company
FROM orders AS o
JOIN salesperson AS s ON s.sales_id = o.sales_id
JOIN company AS c ON c.com_id = o.com_id
WHERE o.region = 'North'
ORDER BY o.order_id;
```

**Kết quả:**

```text
+-------------+---------+
| salesperson | company |
+-------------+---------+
| Alice       | RED     |
| Bob         | YELLOW  |
+-------------+---------+
2 rows in set
```

Ở câu 1, viết `COUNT(*)` thì Marketing ra **1**: dòng ghép với `NULL` vẫn là một dòng. `COUNT(e.id)` bỏ qua `NULL` nên ra đúng 0.

</details>

### 15.3. Khó: Người bán chưa từng bán cho RED

Tìm tên những người bán **không có đơn nào** với công ty `RED`, kể cả người chưa có đơn nào. Một bạn viết như sau và ra kết quả sai. Giải thích vì sao sai, rồi viết lại.

```sql
SELECT DISTINCT s.name
FROM salesperson AS s
JOIN orders AS o ON o.sales_id = s.sales_id
JOIN company AS c ON c.com_id = o.com_id
WHERE c.name <> 'RED';
```

<details>
<summary><b>Gợi ý</b></summary>

Câu trên trả lời câu hỏi khác: "ai **có** một đơn với công ty **không phải** RED?". Alice bán cho cả RED lẫn ORANGE thì sao? Hãy đi tìm người đã bán cho RED trước, rồi loại họ ra.

</details>

<details>
<summary><b>Lời giải</b></summary>

Câu sai trả về Alice, Bob và Charlie. Alice và Bob đã bán cho RED nên đáng lẽ phải bị loại, họ lọt vào vì **còn một đơn khác** với công ty khác. Còn Diana, người chưa có đơn nào, thì bị bỏ sót.

```sql
SELECT s.name
FROM salesperson AS s
LEFT JOIN (
    SELECT o.sales_id
    FROM orders AS o
    JOIN company AS c ON c.com_id = o.com_id
    WHERE c.name = 'RED'
) AS sold ON sold.sales_id = s.sales_id
WHERE sold.sales_id IS NULL;
```

**Kết quả:**

```text
+---------+
| name    |
+---------+
| Charlie |
| Diana   |
+---------+
2 rows in set
```

Quy tắc đáng nhớ: câu hỏi có chữ **"chưa từng"**, **"không có ... nào"** thì không lọc bằng `<>` được. Phải tìm nhóm "đã từng" rồi lấy phần còn lại, bằng `LEFT JOIN ... IS NULL` hoặc `NOT EXISTS`.

</details>

### 15.4. Luyện thêm: năm câu đoán kết quả

Che đáp án lại, viết kết quả ra giấy rồi mới mở. Mỗi câu gài đúng một chỗ hay nhầm.

**Câu 1.**

```sql
SELECT d.department_name, COUNT(*) AS a, COUNT(e.id) AS b
FROM departments d
LEFT JOIN employees e ON e.department_id = d.id
GROUP BY d.id, d.department_name
ORDER BY d.id;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+---------------------+---+---+
| department_name     | a | b |
+---------------------+---+---+
| Nhân sự             | 1 | 1 |
| Công nghệ thông tin | 2 | 2 |
| Tài chính           | 1 | 1 |
| Marketing           | 1 | 0 |
+---------------------+---+---+
4 rows in set
```

Marketing không có ai nhưng `LEFT JOIN` vẫn giữ một dòng cho nó, với phần nhân viên toàn `NULL`. `COUNT(*)` đếm dòng đó thành 1, còn `COUNT(e.id)` bỏ qua `NULL` nên ra 0. Đếm sau `LEFT JOIN` thì luôn đếm một cột của bảng bên phải.

</details>

**Câu 2.**

```sql
SELECT e.name, d.department_name
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id
WHERE d.department_name <> 'Công nghệ thông tin';
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+----------------+-----------------+
| name           | department_name |
+----------------+-----------------+
| Nguyễn Văn An  | Nhân sự         |
| Phạm Hồng Đăng | Tài chính       |
+----------------+-----------------+
2 rows in set
```

Hoàng Văn Nam chưa có phòng nên `department_name` là `NULL`. So `NULL <> '...'` không ra đúng cũng không ra sai, nên dòng của anh bị `WHERE` loại. `LEFT JOIN` vừa giữ lại xong thì `WHERE` lại vứt đi. Muốn giữ thì thêm `OR d.id IS NULL`.

</details>

**Câu 3.**

```sql
SELECT s.name, m.name AS manager
FROM staff s
JOIN staff m ON s.manager_id = m.id
ORDER BY s.id;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+------+---------+
| name | manager |
+------+---------+
| Minh | Lan     |
| Hoa  | Lan     |
| Tuấn | Minh    |
+------+---------+
3 rows in set
```

Chỉ có 3 dòng. Lan không có quản lý nên không khớp với ai, và `JOIN` bỏ những dòng không khớp. Muốn thấy cả Lan thì dùng `LEFT JOIN`.

</details>

**Câu 4.**

```sql
SELECT COUNT(*) AS total
FROM salesperson s
JOIN orders o ON o.sales_id = s.sales_id
JOIN company c ON c.com_id = o.com_id;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+-------+
| total |
+-------+
|     5 |
+-------+
1 row in set
```

Đi từ `orders` mà nghĩ: mỗi đơn có đúng một người bán và một công ty, nên có bao nhiêu đơn thì ra bấy nhiêu dòng, là 5. Diana chưa bán đơn nào nên không góp dòng nào.

</details>

**Câu 5.**

```sql
SELECT s.name
FROM salesperson s
LEFT JOIN orders o ON o.sales_id = s.sales_id AND o.region = 'North'
WHERE o.order_id IS NULL
ORDER BY s.sales_id;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+---------+
| name    |
+---------+
| Charlie |
| Diana   |
+---------+
2 rows in set
```

Điều kiện `region = 'North'` nằm ở `ON` nên chỉ quyết định **có khớp hay không**. Ai không có đơn miền Bắc thì phần đơn hàng là `NULL`. Kết quả là những người **chưa từng bán ở miền Bắc**, gồm cả Charlie dù anh có đơn ở miền Nam.

</details>

---

## 16. Câu hỏi ôn tập

> Tự trả lời trước rồi bấm vào từng câu để xem đáp án.

### Các loại JOIN

<details>
<summary><b>Câu 1:</b> <code>JOIN</code> dùng để làm gì? Vì sao không gộp hết dữ liệu vào một bảng?</summary>

`JOIN` ghép các dòng của hai hay nhiều bảng dựa trên cột liên quan. Gộp hết vào một bảng thì dữ liệu lặp lại (tên phòng ghi ở mỗi nhân viên), sửa một chỗ phải sửa nhiều dòng, và không lưu được phòng chưa có nhân viên.

</details>

<details>
<summary><b>Câu 2:</b> <code>INNER JOIN</code> và <code>LEFT JOIN</code> khác nhau thế nào?</summary>

`INNER JOIN` chỉ trả về các dòng khớp ở cả hai bảng. `LEFT JOIN` trả về mọi dòng của bảng trái, dòng nào không khớp thì các cột của bảng phải là `NULL`.

</details>

<details>
<summary><b>Câu 3:</b> Bảng <code>employees</code> có 5 dòng, trong đó 1 người có <code>department_id</code> là <code>NULL</code>. <code>INNER JOIN</code> và <code>LEFT JOIN</code> với <code>departments</code> ra bao nhiêu dòng?</summary>

`INNER JOIN` ra 4 dòng, vì `NULL` không khớp với phòng nào. `LEFT JOIN` ra 5 dòng, người chưa có phòng có `department_name` là `NULL`. Mỗi nhân viên chỉ thuộc tối đa một phòng nên không có dòng lặp.

</details>

<details>
<summary><b>Câu 4:</b> Kết quả <code>LEFT JOIN</code> có thể nhiều dòng hơn bảng trái không?</summary>

Có. Một dòng bảng trái khớp với bao nhiêu dòng bảng phải thì xuất hiện bấy nhiêu lần. Ví dụ `departments LEFT JOIN employees`: phòng có 2 nhân viên ra 2 dòng.

</details>

<details>
<summary><b>Câu 5:</b> Viết lại <code>a RIGHT JOIN b ON a.b_id = b.id</code> bằng <code>LEFT JOIN</code>.</summary>

`b LEFT JOIN a ON a.b_id = b.id`. Hai câu cho cùng tập dòng. Thực tế nên dùng `LEFT JOIN` cho thống nhất và dễ đọc.

</details>

<details>
<summary><b>Câu 6:</b> MySQL có <code>FULL OUTER JOIN</code> không? Thay thế thế nào?</summary>

Không. Dùng `LEFT JOIN` rồi `UNION` với `RIGHT JOIN` của cùng hai bảng. `UNION` loại các dòng khớp bị lặp ở hai phần. Muốn tránh gộp nhầm hai dòng thật sự khác nhau nhưng trùng giá trị thì chọn thêm khóa chính, hoặc dùng `UNION ALL` với phần `RIGHT JOIN` chỉ lấy dòng không khớp.

</details>

<details>
<summary><b>Câu 7:</b> <code>CROSS JOIN</code> hai bảng 100 dòng và 50 dòng ra bao nhiêu dòng? Khi nào nó có ích?</summary>

Ra 5.000 dòng (100 x 50). Có ích khi cần mọi tổ hợp, ví dụ mọi màu với mọi kích cỡ, mọi nhân viên với mọi ngày trong tháng.

</details>

<details>
<summary><b>Câu 8:</b> Trong MySQL, viết <code>FROM a JOIN b</code> mà quên <code>ON</code> thì sao?</summary>

Không báo lỗi, câu lệnh trở thành `CROSS JOIN` và trả về mọi cặp dòng. Với bảng lớn có thể làm treo máy chủ. Riêng `LEFT JOIN` thiếu `ON` thì báo lỗi cú pháp.

</details>

<details>
<summary><b>Câu 9:</b> <code>SELF JOIN</code> là gì? Vì sao phải đặt bí danh?</summary>

Là `JOIN` một bảng với chính nó, để so sánh các dòng trong cùng bảng. Phải đặt hai bí danh khác nhau để phân biệt đang nói tới bản sao nào.

</details>

<details>
<summary><b>Câu 10:</b> Tìm các cặp nhân viên cùng phòng, vì sao cần <code>e1.id &lt; e2.id</code>? Dùng <code>&lt;&gt;</code> có được không?</summary>

Để loại trường hợp một người ghép với chính mình và loại cặp bị lặp ngược (A, B) và (B, A). Dùng `<>` chỉ loại được trường hợp tự ghép, mỗi cặp vẫn xuất hiện hai lần.

</details>

<details>
<summary><b>Câu 11:</b> Bảng <code>staff(id, name, manager_id)</code>. Viết câu hiện tên nhân viên kèm tên quản lý, kể cả người không có quản lý.</summary>

```sql
SELECT s.name AS staff, m.name AS manager
FROM staff AS s
LEFT JOIN staff AS m ON s.manager_id = m.id;
```

</details>

### ON, WHERE và tìm dòng không khớp

<details>
<summary><b>Câu 12:</b> Với <code>LEFT JOIN</code>, điều kiện về bảng phải đặt ở <code>ON</code> và ở <code>WHERE</code> khác nhau thế nào?</summary>

Ở `ON`, điều kiện chỉ quyết định cặp nào được ghép, dòng bảng trái không ghép được vẫn được giữ với phần phải là `NULL`. Ở `WHERE`, điều kiện lọc sau khi ghép, các dòng có phần phải là `NULL` bị loại, nên `LEFT JOIN` trở thành giống `INNER JOIN`.

</details>

<details>
<summary><b>Câu 13:</b> Với <code>INNER JOIN</code>, đặt điều kiện ở <code>ON</code> hay <code>WHERE</code> có khác kết quả không?</summary>

Không khác. Dòng không thỏa điều kiện đằng nào cũng bị loại. Nên đặt điều kiện nối ở `ON` và điều kiện lọc ở `WHERE` cho dễ đọc.

</details>

<details>
<summary><b>Câu 14:</b> Nhận xét câu: <code>... LEFT JOIN departments d ON e.department_id = d.id WHERE d.department_name = 'IT'</code>, với mục đích hiện mọi nhân viên có hoặc không thuộc phòng IT.</summary>

Sai mục đích. Điều kiện ở `WHERE` loại hết người không thuộc phòng IT, kể cả người chưa có phòng, nên chỉ còn người thuộc phòng IT. Phải chuyển `d.department_name = 'IT'` lên `ON`.

</details>

<details>
<summary><b>Câu 15:</b> Viết câu tìm phòng ban chưa có nhân viên nào bằng <code>JOIN</code>.</summary>

```sql
SELECT d.department_name
FROM departments AS d
LEFT JOIN employees AS e ON e.department_id = d.id
WHERE e.id IS NULL;
```

Phòng không có ai thì phần nhân viên là `NULL`, và `WHERE` giữ đúng các dòng đó.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao khi tìm dòng không khớp nên kiểm tra khóa chính <code>IS NULL</code> mà không phải cột bất kỳ?</summary>

Khóa chính không bao giờ `NULL`, nên thấy `NULL` thì chắc chắn là do không khớp. Cột khác có thể vốn đã `NULL` trong dữ liệu, kiểm tra cột đó sẽ lấy nhầm cả dòng có khớp.

</details>

<details>
<summary><b>Câu 17:</b> Đếm số nhân viên của mọi phòng, kể cả phòng không có ai. Vì sao <code>COUNT(*)</code> sai?</summary>

```sql
SELECT d.department_name, COUNT(e.id) AS employee_count
FROM departments AS d
LEFT JOIN employees AS e ON e.department_id = d.id
GROUP BY d.id, d.department_name;
```

Phòng không có ai vẫn được `LEFT JOIN` giữ lại một dòng, `COUNT(*)` đếm dòng đó thành 1. `COUNT(e.id)` bỏ qua `NULL` nên ra 0.

</details>

<details>
<summary><b>Câu 18:</b> <code>ON A.k = B.k AND (A.k IS NULL OR B.k IS NULL)</code> ghép được những cặp nào?</summary>

Không cặp nào. Đã bằng nhau thì cả hai đều khác `NULL`, nên hai vế không thể cùng đúng. Với `FULL OUTER JOIN`, mọi dòng của cả hai bảng đều bị coi là không khớp và được trả ra hết.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao hai dòng cùng có giá trị <code>NULL</code> ở cột nối lại không ghép được với nhau?</summary>

Vì `NULL = NULL` cho ra `NULL`, không phải đúng. `ON` chỉ ghép khi điều kiện đúng. Muốn coi hai `NULL` là bằng nhau thì dùng toán tử `<=>` riêng của MySQL.

</details>

### Nhiều bảng và tìm kiếm tồn tại

<details>
<summary><b>Câu 20:</b> Viết câu tìm nhân viên có đơn hàng với công ty <code>RED</code>, qua ba bảng <code>salesperson</code>, <code>orders</code>, <code>company</code>.</summary>

```sql
SELECT DISTINCT p.sales_id, p.name
FROM salesperson AS p
INNER JOIN orders AS o ON p.sales_id = o.sales_id
INNER JOIN company AS c ON c.com_id = o.com_id
WHERE c.name = 'RED';
```

</details>

<details>
<summary><b>Câu 21:</b> Vì sao tìm người <b>không</b> có đơn với RED bằng <code>WHERE c.name &lt;&gt; 'RED'</code> là sai?</summary>

Điều kiện đó xét từng đơn hàng, nên trả về người có ít nhất một đơn với công ty khác, dù họ cũng có đơn với RED. Ngoài ra còn bỏ sót người chưa có đơn nào. Phải dùng `NOT EXISTS`, hoặc `LEFT JOIN` rồi kiểm tra `IS NULL`.

</details>

<details>
<summary><b>Câu 22:</b> <code>a LEFT JOIN b ... INNER JOIN c ON c.id = b.c_id</code> có giữ đủ dòng của <code>a</code> không?</summary>

Không. Dòng của `a` không khớp với `b` có `b.c_id` là `NULL`, nên không qua được `INNER JOIN` phía sau. Muốn giữ đủ thì dùng tiếp `LEFT JOIN c`.

</details>

<details>
<summary><b>Câu 23:</b> Bài toán ghế trống liền nhau: vì sao cách <code>SELF JOIN</code> cần <code>DISTINCT</code> còn <code>EXISTS</code> thì không?</summary>

Ghế ở giữa có thể trống cả hai bên nên được `JOIN` ghép hai lần, sinh dòng lặp. `EXISTS` chỉ trả lời có hay không cho mỗi ghế, mỗi ghế được xét đúng một lần.

</details>

<details>
<summary><b>Câu 24:</b> Khi nào nên dùng <code>EXISTS</code> hoặc <code>IN</code>, khi nào nên dùng <code>JOIN</code>?</summary>

Chỉ cần biết có dòng khớp hay không thì dùng `EXISTS` hoặc `IN`, không sinh dòng thừa. Cần hiển thị cột của bảng kia thì dùng `JOIN`.

</details>

<details>
<summary><b>Câu 25:</b> "Từng đặt hàng trong năm khác 2007" và "không đặt hàng trong năm 2007" khác nhau thế nào?</summary>

Câu đầu cần có ít nhất một đơn khác năm 2007, khách đặt cả 2006 lẫn 2007 vẫn thỏa. Câu sau yêu cầu không có đơn nào năm 2007, phải viết bằng `NOT EXISTS`, và gồm cả khách chưa từng đặt hàng.

</details>

<details>
<summary><b>Câu 26:</b> Sau khi <code>JOIN</code> thấy kết quả bị lặp dòng, có nên thêm ngay <code>DISTINCT</code> không?</summary>

Không nên thêm khi chưa hiểu lý do. Lặp thường do quan hệ một nhiều hoặc thiếu điều kiện nối. `DISTINCT` che triệu chứng, tốn thêm thời gian, và không sửa được các hàm như `SUM` đã cộng thừa. Nếu chỉ cần kiểm tra tồn tại thì đổi sang `EXISTS`.

</details>

<details>
<summary><b>Câu 27:</b> Lỗi <code>Column 'id' in field list is ambiguous</code> nghĩa là gì?</summary>

Cột `id` có ở nhiều bảng trong câu lệnh, MySQL không biết lấy của bảng nào. Ghi rõ bảng hoặc bí danh phía trước: `e.id`, `d.id`.

</details>

<details>
<summary><b>Câu 28:</b> Dùng <code>USING (id)</code> để nối <code>employees</code> với <code>departments</code> sai ở đâu?</summary>

`USING (id)` nghĩa là `employees.id = departments.id`, tức là ghép mã nhân viên với mã phòng ban, hai thứ không liên quan. Câu lệnh vẫn chạy nhưng gán sai phòng. Cột nối đúng là `employees.department_id = departments.id`.

</details>

<details>
<summary><b>Câu 29:</b> Viết <code>FROM a, b WHERE a.b_id = b.id</code> khác gì <code>FROM a INNER JOIN b ON a.b_id = b.id</code>?</summary>

Cho cùng kết quả. Cách dùng `JOIN ... ON` tách rõ điều kiện nối với điều kiện lọc, và khó quên điều kiện nối hơn. Với dấu phẩy, quên `WHERE` là thành `CROSS JOIN`.

</details>

<details>
<summary><b>Câu 30:</b> <code>JOIN</code> nằm ở đâu trong thứ tự thực thi?</summary>

Thuộc bước `FROM`, chạy đầu tiên. Các bảng được ghép xong rồi mới tới `WHERE`, `GROUP BY`, `HAVING`, `SELECT`, `ORDER BY`, `LIMIT`.

</details>

> [!TIP]
> **Muốn đi sâu hơn:** luyện với nhóm LeetCode [nối bảng](../leetcode/joins/0175-combine-two-tables.md), [tìm thứ không tồn tại](../leetcode/anti-joins/0183-customers-who-never-order.md) và [nối bảng với chính nó](../leetcode/self-joins/0181-employees-earning-more-than-their-managers.md). Muốn hiểu vì sao dữ liệu lại được tách ra nhiều bảng thì đọc [thiết kế database](../design/01-entity-relationship-model.md).

---

| [« Bài 4: Sắp xếp và gom nhóm dữ liệu](./04-sorting-and-grouping.md) | [Về đầu trang](#bài-5-kết-hợp-nhiều-bảng-joins) | [Bài 6: Truy vấn con »](./06-subqueries.md) |
| :--- | :---: | ---: |
