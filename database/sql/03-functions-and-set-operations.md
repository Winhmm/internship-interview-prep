# Bài 3: Hàm và phép toán tập hợp (Functions and Set Operations)

> **Database · SQL · Bài 3/16**
>
> Bài này nối tiếp [bài 2 về thao tác dữ liệu](./02-data-manipulation.md). Nội dung gồm bốn phần: rẽ nhánh ngay trong câu truy vấn (`CASE`, `IF`, `IFNULL`, `NULLIF`), các hàm có sẵn để xử lý ngày giờ, chuỗi và số, phép toán tập hợp (`UNION`, `INTERSECT`, `EXCEPT`), và so sánh với truy vấn con bằng `ANY`, `ALL`, `EXISTS`. Bài tiếp theo: [Sắp xếp và nhóm dữ liệu](./04-sorting-and-grouping.md).

**Sau bài này bạn sẽ nắm được:**

- [x] Phân loại dữ liệu ngay trong câu `SELECT` bằng `CASE` và `IF`, xử lý `NULL` bằng `IFNULL`, tránh chia cho 0 bằng `NULLIF`
- [x] Lấy thời gian hiện tại, tách, định dạng, cộng trừ ngày và tính khoảng cách giữa hai ngày
- [x] Cắt, nối, tìm, thay thế chuỗi, và phân biệt `LENGTH` với `CHAR_LENGTH` khi dùng tiếng Việt
- [x] Làm tròn, lấy phần dư, sinh số ngẫu nhiên
- [x] Ghép kết quả của hai câu truy vấn bằng `UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`
- [x] So sánh một giá trị với cả danh sách bằng `ANY`, `ALL`, kiểm tra sự tồn tại bằng `EXISTS`
- [x] Giải bài toán phỏng vấn "tìm sản phẩm **chỉ** do nhà cung cấp S1 bán" bằng ba cách

**Bản đồ bài học:**

```mermaid
mindmap
  root((SQL bài 3))
    Rẽ nhánh
      CASE
      IF
      IFNULL
      NULLIF
    Hàm có sẵn
      Ngày giờ
        NOW, CURDATE
        DATE_FORMAT
        TIMESTAMPDIFF
        DATE_ADD, DATE_SUB
      Chuỗi
        CHAR_LENGTH
        SUBSTRING
        CONCAT
        SUBSTRING_INDEX
      Số
        ROUND, CEIL, FLOOR
        MOD, RAND
    Tập hợp
      UNION, UNION ALL
      INTERSECT
      EXCEPT
    Truy vấn con
      ANY, SOME
      ALL
      EXISTS
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Chạy script ở [mục 1](#1-chuẩn-bị-dữ-liệu), nhớ chạy cả lệnh `SET timestamp` để kết quả các ví dụ ngày giờ khớp với tài liệu.
> 2. Các hàm ở mục 3, 4, 5 **không cần học thuộc hết**. Hãy hiểu mỗi nhóm làm được gì, nhớ các hàm hay dùng (in đậm trong bảng), còn lại tra ở [mục 11](#11-tổng-hợp-cú-pháp).
> 3. Mục 6, 7, 8 là phần hay được hỏi khi phỏng vấn. Trước khi chạy, hãy tự tính kết quả bằng tay trên bảng dữ liệu nhỏ.

> [!NOTE]
> Mọi câu lệnh và kết quả trong bài đã được chạy thật trên **MySQL 8.0.46**. Riêng `INTERSECT` và `EXCEPT` cần **MySQL 8.0.31 trở lên**, kiểm tra bằng `SELECT VERSION();`. Nếu câu truy vấn không có `ORDER BY`, thứ tự dòng trên máy bạn có thể khác nhưng tập các dòng thì giống.

> [!NOTE]
> **Kiến thức cần có trước:** [bài 1](./01-fundamentals.md) và [bài 2](./02-data-manipulation.md).
>
> **Cách làm theo:** chạy script dữ liệu ở [mục 1](#1-chuẩn-bị-dữ-liệu) **một lần** trước khi gõ các ví dụ. Khối lệnh nào có những tên chung chung như `table_name`, `column1`, `condition` thì đó là **khuôn mẫu cú pháp** để đọc, không phải để chạy.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuẩn bị dữ liệu](#1-chuẩn-bị-dữ-liệu)
2. [Điều kiện rẽ nhánh](#2-điều-kiện-rẽ-nhánh)
3. [Hàm ngày giờ](#3-hàm-ngày-giờ)
4. [Hàm chuỗi](#4-hàm-chuỗi)
5. [Hàm số học](#5-hàm-số-học)
6. [Phép toán tập hợp](#6-phép-toán-tập-hợp)
7. [So sánh với ANY và ALL](#7-so-sánh-với-any-và-all)
8. [Kiểm tra tồn tại với EXISTS](#8-kiểm-tra-tồn-tại-với-exists)
9. [Ví dụ thực tế: sản phẩm chỉ do S1 bán](#9-ví-dụ-thực-tế-sản-phẩm-chỉ-do-s1-bán)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tổng hợp cú pháp](#11-tổng-hợp-cú-pháp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bảng dữ liệu ghi ngày sinh là `2004-08-21`, họ một cột, tên một cột, lương là `25000000.00`. Nhưng sếp muốn báo cáo ghi *"Nguyễn Văn An, 20 tuổi, sinh ngày 21/08, lương cao"*.

Bạn có thể xuất ra Excel rồi ngồi sửa tay từng dòng. Hoặc để MySQL làm việc đó trong một câu lệnh: ghép họ với tên, tính tuổi từ ngày sinh, đổi cách ghi ngày, và **tự phân loại** lương cao hay thấp.

Bài này là hộp đồ nghề cho những việc như vậy. Không cần thuộc hết, chỉ cần nhớ **trong hộp có gì** để khi cần thì mở ra tra.

![Dữ liệu thô 2025-03-15 và một mức lương được biến thành 15/03/2025 và nhãn Lương cao](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/03-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Hàm (function)** | Đưa đầu vào, nhận kết quả | Máy xay: bỏ cam vào, ra nước cam |
| **Rẽ nhánh (`CASE`)** | Nếu thế này thì..., nếu thế kia thì... | Đèn giao thông |
| **Bí danh (`AS`)** | Tên gọi tạm cho cột hoặc bảng | Biệt danh |
| **Chuỗi (string)** | Dữ liệu dạng chữ | Họ tên, địa chỉ |
| **Phép toán tập hợp** | Gộp, lấy phần chung, lấy phần khác của hai danh sách | So danh sách lớp A với lớp B |
| **Truy vấn con (subquery)** | Câu `SELECT` nằm trong câu `SELECT` khác, học kỹ ở bài 6 | Hỏi "lương cao nhất là bao nhiêu?" trước, rồi mới hỏi "ai nhận mức đó?" |
| `UNION` | Gộp hai danh sách, bỏ phần trùng | Nhập hai danh bạ làm một |
| `EXISTS` | "Có tồn tại dòng nào như vậy không?" | "Có ai ở nhà không?" |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1 đến 2.3, 2.5, 2.6, 3.1 đến 3.4, 4.1, 4.4 | Phân loại, định dạng ngày, ghép chuỗi |
| **Lần hai** | 2.4, 2.8, 3.5 đến 3.7, 4.2, 4.3, 4.5, 4.6, 5, 6 | Tính tuổi, làm tròn, gộp danh sách |
| **Khi ôn phỏng vấn** | 2.7, 3.8, 7, 8, 9 | `ANY`, `ALL`, `EXISTS` và bài toán "chỉ do S1 bán" |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuẩn bị dữ liệu

### 1.1. Tạo cơ sở dữ liệu shop

Bài này dùng một CSDL **mới** tên `shop`, tách khỏi `school` của hai bài trước vì có vài bảng trùng tên (`customers`, `suppliers`, `instructor`) nhưng khác cột.

```mermaid
erDiagram
    customers ||--o{ sales_order : "đặt"
    employees ||--o{ sales_order : "xử lý"
    suppliers |o--o{ products : "cung cấp"
    employees {
        INT id PK
        VARCHAR name
        DATE birth_date
        DATE hire_date
        DECIMAL salary
        DECIMAL bonus
    }
    customers {
        INT customer_id PK
        VARCHAR customer_name
        VARCHAR first_name
        VARCHAR last_name
        VARCHAR email
        VARCHAR country
        VARCHAR city
    }
    sales_order {
        INT order_id PK
        INT customer_id FK
        INT employee_id FK
        DATETIME order_date
        DATETIME required_date
    }
    suppliers {
        INT supplier_id PK
        VARCHAR supplier_name
        VARCHAR country
        VARCHAR city
    }
    products {
        INT product_id PK
        VARCHAR product_name
        DECIMAL price
        INT supplier_id FK
    }
```

Ngoài năm bảng trên còn hai bảng độc lập: `instructor` (giảng viên, dùng cho `ANY`, `ALL`) và `numbers` (vài con số, dùng cho hàm số học).

<details>
<summary><b>Bấm để mở script tạo CSDL <code>shop</code></b> (chép toàn bộ và chạy một lần)</summary>

```sql
DROP DATABASE IF EXISTS shop;
CREATE DATABASE shop CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE shop;

CREATE TABLE employees (
    id INT AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    birth_date DATE,
    hire_date DATE,
    salary DECIMAL(12,2),
    bonus DECIMAL(12,2),
    PRIMARY KEY (id)
);

CREATE TABLE customers (
    customer_id INT AUTO_INCREMENT,
    customer_name VARCHAR(100),
    first_name VARCHAR(30),
    last_name VARCHAR(30),
    email VARCHAR(100),
    country VARCHAR(50),
    city VARCHAR(50),
    PRIMARY KEY (customer_id)
);

CREATE TABLE suppliers (
    supplier_id INT AUTO_INCREMENT,
    supplier_name VARCHAR(100),
    country VARCHAR(50),
    city VARCHAR(50),
    PRIMARY KEY (supplier_id)
);

CREATE TABLE products (
    product_id INT AUTO_INCREMENT,
    product_name VARCHAR(100),
    price DECIMAL(10,2),
    supplier_id INT,
    PRIMARY KEY (product_id),
    FOREIGN KEY (supplier_id) REFERENCES suppliers(supplier_id)
);

CREATE TABLE sales_order (
    order_id INT AUTO_INCREMENT,
    customer_id INT,
    employee_id INT,
    order_date DATETIME,
    required_date DATETIME,
    PRIMARY KEY (order_id),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (employee_id) REFERENCES employees(id)
);

CREATE TABLE instructor (
    id INT,
    name VARCHAR(100),
    dept_name VARCHAR(100),
    salary INT,
    PRIMARY KEY (id)
);

CREATE TABLE numbers (
    number INT
);

INSERT INTO employees (name, birth_date, hire_date, salary, bonus) VALUES
('Nguyễn Văn An', '1985-02-10', '2012-06-01', 30000000, 5000000),
('Trần Thị Bình', '1990-07-22', '2015-03-15', 25000000, 2500000),
('Lê Minh Cường', '1992-02-29', '2018-09-10', 22000000, 0),
('Phạm Thanh Dung', '1995-11-05', '2020-03-15', 18000000, 2000000),
('Hoàng Ngọc Em', '1996-02-18', '2020-03-16', 17000000, NULL),
('Vũ Thị Phương', '1999-12-30', '2023-08-01', 12000000, 1000000),
('Đỗ Minh Quân', '2001-04-12', '2024-12-20', 10000000, 0),
('Ngô Lan Hương', '2002-05-08', NULL, NULL, NULL);

INSERT INTO customers (customer_name, first_name, last_name, email, country, city) VALUES
('Alice Corp', 'Maria', 'Anders', 'maria.anders@alice.com', 'USA', 'New York'),
('Bob Ltd', 'Thomas', 'Hardy', 'thomas@bob.co.uk', 'UK', 'London'),
('Charlie Inc', 'Ana', 'Trujillo', 'ana.trujillo@charlie.com', 'USA', 'Chicago'),
('David Co', 'Hanna', NULL, NULL, 'Germany', 'Berlin');

INSERT INTO suppliers (supplier_name, country, city) VALUES
('X Supplier', 'USA', 'New York'),
('Y Supplier', 'USA', 'Chicago'),
('Z Supplier', 'Japan', 'Tokyo'),
('W Supplier', 'UK', 'London');

INSERT INTO products (product_name, price, supplier_id) VALUES
('Laptop Pro 14', 1250.00, 1),
('Chuột không dây', 22.00, 1),
('Bàn phím cơ', 45.50, 2),
('Màn hình 27 inch', 199.99, 4),
('Tai nghe', 22.00, 4),
('Sổ tay', 3.75, NULL);

INSERT INTO sales_order (customer_id, employee_id, order_date, required_date) VALUES
(1, 1, '2025-01-28 09:15:00', '2025-02-04 09:15:00'),
(2, 2, '2025-02-10 14:00:00', '2025-02-17 14:00:00'),
(1, 4, '2025-02-27 16:45:00', '2025-03-06 16:45:00'),
(3, 1, '2025-03-15 08:30:00', '2025-03-22 08:30:00');

INSERT INTO instructor (id, name, dept_name, salary) VALUES
(1, 'Nguyen Van A', 'Biology', 500),
(2, 'Tran Thi B', 'Biology', 600),
(3, 'Le Van C', 'Physics', 700),
(4, 'Pham Thi D', 'Math', 400),
(5, 'Do Van E', 'Physics', 650),
(6, 'Hoang Thi F', 'Biology', 550),
(7, 'Nguyen Van G', 'Math', 800);

INSERT INTO numbers (number) VALUES (1), (2), (7), (10), (0), (-3), (NULL);
```

</details>

Bảng dùng nhiều nhất là `employees`. Dữ liệu được chọn có chủ ý để lộ ra các trường hợp dễ sai:

```sql
SELECT * FROM employees;
```

**Kết quả:**

```text
+----+--------------------+------------+------------+-------------+------------+
| id | name               | birth_date | hire_date  | salary      | bonus      |
+----+--------------------+------------+------------+-------------+------------+
|  1 | Nguyễn Văn An      | 1985-02-10 | 2012-06-01 | 30000000.00 | 5000000.00 |
|  2 | Trần Thị Bình      | 1990-07-22 | 2015-03-15 | 25000000.00 | 2500000.00 |
|  3 | Lê Minh Cường      | 1992-02-29 | 2018-09-10 | 22000000.00 |       0.00 |
|  4 | Phạm Thanh Dung    | 1995-11-05 | 2020-03-15 | 18000000.00 | 2000000.00 |
|  5 | Hoàng Ngọc Em      | 1996-02-18 | 2020-03-16 | 17000000.00 |       NULL |
|  6 | Vũ Thị Phương      | 1999-12-30 | 2023-08-01 | 12000000.00 | 1000000.00 |
|  7 | Đỗ Minh Quân       | 2001-04-12 | 2024-12-20 | 10000000.00 |       0.00 |
|  8 | Ngô Lan Hương      | 2002-05-08 | NULL       |        NULL |       NULL |
+----+--------------------+------------+------------+-------------+------------+
8 rows in set
```

- Hai người vào làm cách nhau **đúng một ngày** (`2020-03-15` và `2020-03-16`) để thấy cách tính "đủ 5 năm".
- Có `bonus` bằng `0` và `bonus` là `NULL`, hai trường hợp này **khác nhau**.
- Ngô Lan Hương là thực tập sinh chưa ký hợp đồng nên `hire_date` và `salary` đều `NULL`.

> [!NOTE]
> Dữ liệu được giữ thật ít (mỗi bảng từ 4 đến 10 dòng) để bạn **tự nhẩm được kết quả** trước khi chạy câu lệnh.

### 1.2. Cố định "hôm nay" để kết quả không đổi

Các hàm như `NOW()`, `CURDATE()` trả về thời điểm chạy lệnh, nên hôm nay chạy ra một kết quả, năm sau chạy ra kết quả khác. Để kết quả trên máy bạn khớp với tài liệu, chạy lệnh sau **sau khi mở kết nối**:

```sql
USE shop;
SET timestamp = UNIX_TIMESTAMP('2025-03-15 14:30:00');
```

Từ đó, trong phiên làm việc này, MySQL coi "bây giờ" là **14 giờ 30 ngày 15/03/2025**:

```sql
SELECT NOW(), CURDATE(), CURTIME();
```

**Kết quả:**

```text
+---------------------+------------+-----------+
| NOW()               | CURDATE()  | CURTIME() |
+---------------------+------------+-----------+
| 2025-03-15 14:30:00 | 2025-03-15 | 14:30:00  |
+---------------------+------------+-----------+
1 row in set
```

- Lệnh chỉ ảnh hưởng **phiên kết nối hiện tại**, không đổi giờ của máy hay của người khác. Mở kết nối mới thì phải chạy lại.
- Muốn trở về giờ thật: `SET timestamp = DEFAULT;`.

---

## 2. Điều kiện rẽ nhánh

Trong Java, muốn làm việc khác nhau tùy điều kiện ta dùng `if ... else`. SQL cũng có thứ tương tự, nhưng có một điểm khác quan trọng: `CASE`, `IF` trong câu truy vấn là **biểu thức, luôn trả về một giá trị** cho từng dòng, giống toán tử `điều_kiện ? a : b` của Java hơn là khối lệnh `if`.

### 2.1. CASE

`CASE` xét các điều kiện **từ trên xuống dưới** và trả về giá trị ứng với **điều kiện đầu tiên đúng**. Không điều kiện nào đúng thì trả về giá trị ở `ELSE`.

```sql
CASE
    WHEN condition1 THEN result1
    WHEN condition2 THEN result2
    WHEN conditionN THEN resultN
    ELSE result
END
```

| Thành phần | Ý nghĩa |
| :--- | :--- |
| `CASE ... END` | Mở và đóng biểu thức, **không được quên `END`** |
| `WHEN điều_kiện THEN giá_trị` | Nếu điều kiện đúng thì trả về giá trị này và **dừng**, không xét tiếp |
| `ELSE giá_trị` | Dùng khi mọi `WHEN` đều không đúng. **Không viết `ELSE` thì trả về `NULL`** |
| `END AS tên` | Đặt tên cho cột kết quả, nên có vì tên mặc định là cả biểu thức dài |

**Ví dụ:** phân loại nhân viên theo số năm làm việc. Từ 10 năm là "Lâu năm", 5 đến 9 năm là "Trung bình", còn lại là "Mới". Số năm được tính bằng `TIMESTAMPDIFF(YEAR, hire_date, CURDATE())`, hàm này được giải thích kỹ ở [mục 3.5](#35-timestampdiff-khoảng-cách-giữa-hai-thời-điểm).

```sql
SELECT name, hire_date,
       TIMESTAMPDIFF(YEAR, hire_date, CURDATE()) AS years,
       CASE
           WHEN TIMESTAMPDIFF(YEAR, hire_date, CURDATE()) >= 10 THEN 'Lâu năm'
           WHEN TIMESTAMPDIFF(YEAR, hire_date, CURDATE()) BETWEEN 5 AND 9 THEN 'Trung bình'
           ELSE 'Mới'
       END AS work_experience
FROM employees;
```

**Kết quả:**

```text
+--------------------+------------+-------+-----------------+
| name               | hire_date  | years | work_experience |
+--------------------+------------+-------+-----------------+
| Nguyễn Văn An      | 2012-06-01 |    12 | Lâu năm         |
| Trần Thị Bình      | 2015-03-15 |    10 | Lâu năm         |
| Lê Minh Cường      | 2018-09-10 |     6 | Trung bình      |
| Phạm Thanh Dung    | 2020-03-15 |     5 | Trung bình      |
| Hoàng Ngọc Em      | 2020-03-16 |     4 | Mới             |
| Vũ Thị Phương      | 2023-08-01 |     1 | Mới             |
| Đỗ Minh Quân       | 2024-12-20 |     0 | Mới             |
| Ngô Lan Hương      | NULL       |  NULL | Mới             |
+--------------------+------------+-------+-----------------+
8 rows in set
```

![CASE xét từng điều kiện từ trên xuống, dừng ở điều kiện đầu tiên đúng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/03-case-flow.png)

**Giải thích:**

- Mỗi dòng của bảng đi qua `CASE` **một lần, độc lập** với dòng khác, và nhận đúng một giá trị.
- Trần Thị Bình vừa tròn 10 năm nên thỏa `>= 10`. Phạm Thanh Dung vừa tròn 5 năm nên là "Trung bình", còn Hoàng Ngọc Em vào sau đúng một ngày nên mới tính là 4 năm, rơi vào "Mới".
- Ngô Lan Hương có `hire_date` là `NULL` nên số năm cũng là `NULL`. `NULL >= 10` không đúng, `NULL BETWEEN 5 AND 9` cũng không đúng, vì vậy cô rơi vào `ELSE` và bị gắn nhãn "Mới". Điều này có thể **không phải ý bạn muốn**, cách xử lý ở mục 2.2.

### 2.2. Ba điều cần nhớ khi viết CASE

**1. Thứ tự các `WHEN` quyết định kết quả.** Vì `CASE` dừng ở điều kiện đúng đầu tiên, điều kiện **hẹp hơn phải đứng trước**. Thử đảo thứ tự:

```sql
SELECT name,
       TIMESTAMPDIFF(YEAR, hire_date, CURDATE()) AS years,
       CASE
           WHEN TIMESTAMPDIFF(YEAR, hire_date, CURDATE()) >= 5 THEN 'Trung bình'
           WHEN TIMESTAMPDIFF(YEAR, hire_date, CURDATE()) >= 10 THEN 'Lâu năm'
           ELSE 'Mới'
       END AS wrong_label
FROM employees
WHERE id <= 4;
```

**Kết quả:**

```text
+--------------------+-------+-------------+
| name               | years | wrong_label |
+--------------------+-------+-------------+
| Nguyễn Văn An      |    12 | Trung bình  |
| Trần Thị Bình      |    10 | Trung bình  |
| Lê Minh Cường      |     6 | Trung bình  |
| Phạm Thanh Dung    |     5 | Trung bình  |
+--------------------+-------+-------------+
4 rows in set
```

Người 12 năm cũng thỏa `>= 5` nên bị gắn "Trung bình" ngay ở nhánh đầu, nhánh "Lâu năm" **không bao giờ được chạy tới**. MySQL không báo lỗi gì, đây là loại lỗi khó phát hiện.

Ngược lại, khi đã đặt đúng thứ tự thì có thể viết gọn: xuống tới nhánh thứ hai nghĩa là chắc chắn không đạt `>= 10`, nên chỉ cần `>= 5` thay cho `BETWEEN 5 AND 9`.

**2. Không có `ELSE` thì các dòng không khớp nhận `NULL`:**

```sql
SELECT name, bonus,
       CASE WHEN bonus > 2000000 THEN 'Thưởng cao' END AS note
FROM employees
WHERE id <= 4;
```

**Kết quả:**

```text
+--------------------+------------+---------------+
| name               | bonus      | note          |
+--------------------+------------+---------------+
| Nguyễn Văn An      | 5000000.00 | Thưởng cao    |
| Trần Thị Bình      | 2500000.00 | Thưởng cao    |
| Lê Minh Cường      |       0.00 | NULL          |
| Phạm Thanh Dung    | 2000000.00 | NULL          |
+--------------------+------------+---------------+
4 rows in set
```

**3. Muốn xử lý riêng `NULL`, kiểm tra `IS NULL` ở nhánh đầu tiên:**

```sql
SELECT name, hire_date,
       CASE
           WHEN hire_date IS NULL THEN 'Chưa ký hợp đồng'
           WHEN TIMESTAMPDIFF(YEAR, hire_date, CURDATE()) >= 10 THEN 'Lâu năm'
           WHEN TIMESTAMPDIFF(YEAR, hire_date, CURDATE()) >= 5 THEN 'Trung bình'
           ELSE 'Mới'
       END AS work_experience
FROM employees
WHERE id >= 6;
```

**Kết quả:**

```text
+--------------------+------------+-------------------------+
| name               | hire_date  | work_experience         |
+--------------------+------------+-------------------------+
| Vũ Thị Phương      | 2023-08-01 | Mới                     |
| Đỗ Minh Quân       | 2024-12-20 | Mới                     |
| Ngô Lan Hương      | NULL       | Chưa ký hợp đồng        |
+--------------------+------------+-------------------------+
3 rows in set
```

### 2.3. CASE dạng đơn giản

Khi mọi nhánh đều so sánh **bằng** với cùng một cột, có thể viết ngắn hơn bằng cách đặt cột ngay sau `CASE`, giống `switch` trong Java:

```sql
SELECT customer_name, country,
       CASE country
           WHEN 'USA' THEN 'Mỹ'
           WHEN 'UK' THEN 'Anh'
           WHEN 'Germany' THEN 'Đức'
           ELSE 'Khác'
       END AS country_vi
FROM customers;
```

**Kết quả:**

```text
+---------------+---------+------------+
| customer_name | country | country_vi |
+---------------+---------+------------+
| Alice Corp    | USA     | Mỹ         |
| Bob Ltd       | UK      | Anh        |
| Charlie Inc   | USA     | Mỹ         |
| David Co      | Germany | Đức        |
+---------------+---------+------------+
4 rows in set
```

| Dạng | Viết | Dùng khi |
| :--- | :--- | :--- |
| Tìm kiếm (searched) | `CASE WHEN điều_kiện THEN ...` | So sánh khoảng, nhiều cột, `IS NULL`, tức là **mọi trường hợp** |
| Đơn giản (simple) | `CASE cột WHEN giá_trị THEN ...` | Chỉ so sánh **bằng** với các giá trị cố định |

> [!WARNING]
> Dạng đơn giản dùng phép `=`, nên `CASE hire_date WHEN NULL THEN ...` **không bao giờ khớp**, vì `NULL = NULL` cho ra `NULL` chứ không phải đúng ([bài 2, mục 4](./02-data-manipulation.md#4-giá-trị-null)). Muốn bắt `NULL` phải dùng dạng tìm kiếm với `IS NULL`.

### 2.4. CASE không chỉ nằm trong SELECT

`CASE` là một biểu thức, nên đặt được ở hầu hết những chỗ đặt được một giá trị.

**Trong `ORDER BY`, để sắp xếp theo thứ tự tự chọn.** Ví dụ đưa khách ở UK lên đầu, rồi tới USA, rồi các nước khác:

```sql
SELECT customer_name, country
FROM customers
ORDER BY CASE country WHEN 'UK' THEN 1 WHEN 'USA' THEN 2 ELSE 3 END, customer_name;
```

**Kết quả:**

```text
+---------------+---------+
| customer_name | country |
+---------------+---------+
| Bob Ltd       | UK      |
| Alice Corp    | USA     |
| Charlie Inc   | USA     |
| David Co      | Germany |
+---------------+---------+
4 rows in set
```

**Trong hàm gộp, để đếm nhiều nhóm trong một câu.** Đây là mẫu rất hay gặp khi làm báo cáo:

```sql
SELECT COUNT(*) AS total,
       SUM(CASE WHEN salary >= 20000000 THEN 1 ELSE 0 END) AS high_salary,
       SUM(CASE WHEN salary < 20000000 THEN 1 ELSE 0 END) AS low_salary,
       SUM(CASE WHEN salary IS NULL THEN 1 ELSE 0 END) AS no_salary
FROM employees;
```

**Kết quả:**

```text
+-------+-------------+------------+-----------+
| total | high_salary | low_salary | no_salary |
+-------+-------------+------------+-----------+
|     8 |           3 |          4 |         1 |
+-------+-------------+------------+-----------+
1 row in set
```

Mỗi dòng góp `1` nếu thuộc nhóm, `0` nếu không, cộng lại thành số lượng của nhóm.

**Trong `UPDATE`, để mỗi nhóm được sửa theo cách khác nhau.** Ví dụ người làm từ 10 năm được tăng 10%, từ 5 năm tăng 5%, còn lại giữ nguyên. Ví dụ đặt trong `START TRANSACTION ... ROLLBACK` để xem thử rồi **hoàn tác**, dữ liệu gốc không bị thay đổi:

```sql
START TRANSACTION;

UPDATE employees
SET salary = CASE
    WHEN TIMESTAMPDIFF(YEAR, hire_date, CURDATE()) >= 10 THEN salary * 1.10
    WHEN TIMESTAMPDIFF(YEAR, hire_date, CURDATE()) >= 5 THEN salary * 1.05
    ELSE salary
END
WHERE id > 0;

SELECT name, salary FROM employees WHERE id <= 5;

ROLLBACK;
```

**Kết quả:**

```text
+--------------------+-------------+
| name               | salary      |
+--------------------+-------------+
| Nguyễn Văn An      | 33000000.00 |
| Trần Thị Bình      | 27500000.00 |
| Lê Minh Cường      | 23100000.00 |
| Phạm Thanh Dung    | 18900000.00 |
| Hoàng Ngọc Em      | 17000000.00 |
+--------------------+-------------+
5 rows in set
```

> [!CAUTION]
> Trong `UPDATE`, **đừng quên `ELSE salary`**. Thiếu nó, những người không khớp nhánh nào sẽ bị gán lương thành `NULL`. Điều kiện `WHERE id > 0` chỉ để qua được safe update mode của Workbench ([bài 2, mục 3.3](./02-data-manipulation.md#33-chế-độ-cập-nhật-an-toàn-safe-update-mode)).

### 2.5. IF

`IF` kiểm tra **một** điều kiện và trả về một trong hai giá trị:

```sql
IF(condition, value_if_true, value_if_false)
```

```sql
SELECT IF(500 < 1000, 'YES', 'NO') AS result;
```

**Kết quả:**

```text
+--------+
| result |
+--------+
| YES    |
+--------+
1 row in set
```

**Ví dụ:** xác định nhân viên có **trên 5 năm** kinh nghiệm hay không.

```sql
SELECT name, hire_date,
       IF(TIMESTAMPDIFF(YEAR, hire_date, CURDATE()) > 5, 'Kinh nghiệm', 'Mới') AS experience
FROM employees;
```

**Kết quả:**

```text
+--------------------+------------+---------------+
| name               | hire_date  | experience    |
+--------------------+------------+---------------+
| Nguyễn Văn An      | 2012-06-01 | Kinh nghiệm   |
| Trần Thị Bình      | 2015-03-15 | Kinh nghiệm   |
| Lê Minh Cường      | 2018-09-10 | Kinh nghiệm   |
| Phạm Thanh Dung    | 2020-03-15 | Mới           |
| Hoàng Ngọc Em      | 2020-03-16 | Mới           |
| Vũ Thị Phương      | 2023-08-01 | Mới           |
| Đỗ Minh Quân       | 2024-12-20 | Mới           |
| Ngô Lan Hương      | NULL       | Mới           |
+--------------------+------------+---------------+
8 rows in set
```

- "Trên 5 năm" là `> 5`, nên Phạm Thanh Dung (vừa tròn 5 năm) vẫn là "Mới". Nếu đề bài là "**từ** 5 năm" thì phải viết `>= 5`. Luôn đọc kỹ đề để chọn đúng dấu.
- Điều kiện là `NULL` (Ngô Lan Hương) được coi như **không đúng**, nên trả về giá trị thứ ba.
- `IF` có thể lồng nhau: `IF(a, 'x', IF(b, 'y', 'z'))`, nhưng từ hai tầng trở lên nên đổi sang `CASE` cho dễ đọc.

> [!NOTE]
> Hàm `IF(...)` là của **MySQL**, không thuộc chuẩn SQL. PostgreSQL và Oracle không có hàm này. `CASE` thì hệ quản trị nào cũng có. Ngoài ra, MySQL mặc định chấp nhận chuỗi viết bằng nháy kép `"YES"`, nhưng chuẩn SQL dùng **nháy đơn** `'YES'` cho chuỗi, nên tập thói quen dùng nháy đơn.

### 2.6. IFNULL

`IFNULL(a, b)` trả về `a` nếu `a` khác `NULL`, ngược lại trả về `b`. Dùng để **thay `NULL` bằng một giá trị khác** khi hiển thị hoặc tính toán.

```sql
SELECT name, salary, IFNULL(salary, 0) AS salary_or_zero
FROM employees
WHERE id >= 6;
```

**Kết quả:**

```text
+--------------------+-------------+----------------+
| name               | salary      | salary_or_zero |
+--------------------+-------------+----------------+
| Vũ Thị Phương      | 12000000.00 |    12000000.00 |
| Đỗ Minh Quân       | 10000000.00 |    10000000.00 |
| Ngô Lan Hương      |        NULL |           0.00 |
+--------------------+-------------+----------------+
3 rows in set
```

Trường hợp hay cần nhất là **tính toán**, vì phép tính có `NULL` luôn cho ra `NULL`. Tính tổng thu nhập:

```sql
SELECT name, salary, bonus,
       salary + bonus AS wrong_total,
       salary + IFNULL(bonus, 0) AS total
FROM employees
WHERE id IN (3, 4, 5);
```

**Kết quả:**

```text
+-------------------+-------------+------------+-------------+-------------+
| name              | salary      | bonus      | wrong_total | total       |
+-------------------+-------------+------------+-------------+-------------+
| Lê Minh Cường     | 22000000.00 |       0.00 | 22000000.00 | 22000000.00 |
| Phạm Thanh Dung   | 18000000.00 | 2000000.00 | 20000000.00 | 20000000.00 |
| Hoàng Ngọc Em     | 17000000.00 |       NULL |        NULL | 17000000.00 |
+-------------------+-------------+------------+-------------+-------------+
3 rows in set
```

Hoàng Ngọc Em không có thông tin thưởng (`NULL`) nên `salary + bonus` ra `NULL`, như thể không có lương. Dùng `IFNULL(bonus, 0)` thì ra đúng 17 triệu.

Cần thử **nhiều hơn một** giá trị thay thế thì dùng `COALESCE(a, b, c, ...)`, trả về giá trị **khác `NULL` đầu tiên**. `COALESCE` thuộc chuẩn SQL nên chạy được ở mọi hệ quản trị.

### 2.7. NULLIF

*Phần nâng cao, lần đầu học có thể bỏ qua.*

`NULLIF(a, b)` làm việc ngược lại: trả về **`NULL` nếu `a` bằng `b`**, ngược lại trả về `a`.

```sql
SELECT NULLIF(5, 5) AS equal_values, NULLIF(5, 3) AS different_values;
```

**Kết quả:**

```text
+--------------+------------------+
| equal_values | different_values |
+--------------+------------------+
|         NULL |                5 |
+--------------+------------------+
1 row in set
```

Công dụng chính là **tránh chia cho 0**: biến số chia `0` thành `NULL`, khi đó phép chia ra `NULL` ("không tính được") thay vì gây lỗi.

```sql
SELECT name, salary, bonus,
       salary / NULLIF(bonus, 0) AS salary_bonus_ratio
FROM employees;
```

**Kết quả:**

```text
+--------------------+-------------+------------+--------------------+
| name               | salary      | bonus      | salary_bonus_ratio |
+--------------------+-------------+------------+--------------------+
| Nguyễn Văn An      | 30000000.00 | 5000000.00 |           6.000000 |
| Trần Thị Bình      | 25000000.00 | 2500000.00 |          10.000000 |
| Lê Minh Cường      | 22000000.00 |       0.00 |               NULL |
| Phạm Thanh Dung    | 18000000.00 | 2000000.00 |           9.000000 |
| Hoàng Ngọc Em      | 17000000.00 |       NULL |               NULL |
| Vũ Thị Phương      | 12000000.00 | 1000000.00 |          12.000000 |
| Đỗ Minh Quân       | 10000000.00 |       0.00 |               NULL |
| Ngô Lan Hương      |        NULL |       NULL |               NULL |
+--------------------+-------------+------------+--------------------+
8 rows in set
```

**Giải thích:**

- Lê Minh Cường có `bonus = 0`: `NULLIF(0, 0)` ra `NULL`, rồi `salary / NULL` ra `NULL`.
- Hoàng Ngọc Em có `bonus` là `NULL` sẵn: `NULLIF(NULL, 0)` vẫn là `NULL`.
- Kết quả `6.000000` của Nguyễn Văn An nghĩa là lương **gấp 6 lần** thưởng.

> [!NOTE]
> `salary / bonus` cho biết **lương gấp mấy lần thưởng**. Nếu cần **tỷ lệ thưởng trên lương** thì phải lấy `bonus / salary`, ví dụ `ROUND(bonus / salary * 100, 1)` ra `16.7` (phần trăm) với Nguyễn Văn An. Khi viết công thức chia, luôn tự hỏi số nào ở trên, số nào ở dưới.

**MySQL xử lý chia cho 0 thế nào nếu không có `NULLIF`?** Tùy câu lệnh:

| Tình huống | Kết quả trên MySQL 8 (cấu hình mặc định) |
| :--- | :--- |
| `SELECT 10 / 0;` | Trả về `NULL`, kèm cảnh báo `1365 Division by 0` |
| `INSERT`, `UPDATE` có phép chia cho 0 | **Báo lỗi** `ERROR 1365 (22012): Division by 0`, lệnh bị hủy |
| `SELECT 10 / 0;` trên PostgreSQL, SQL Server | **Báo lỗi** |

Vì vậy vẫn nên viết `NULLIF`: vừa rõ ý định, vừa chạy được ở mọi nơi.

![IFNULL thay NULL bằng giá trị khác, NULLIF biến một giá trị thành NULL](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/03-ifnull-nullif.png)

### 2.8. Khi nào dùng cái nào?

| Nhu cầu | Dùng | Ví dụ |
| :--- | :--- | :--- |
| Nhiều điều kiện, nhiều kết quả | `CASE` | Xếp loại Giỏi, Khá, Trung bình |
| Một điều kiện đơn giản, hai kết quả | `IF` | Chẵn hay lẻ |
| Thay `NULL` bằng giá trị khác | `IFNULL`, `COALESCE` | Thưởng `NULL` coi như 0 |
| Tránh chia cho 0, coi một giá trị là "không có dữ liệu" | `NULLIF` | `a / NULLIF(b, 0)`, `NULLIF(phone, '')` |

```mermaid
flowchart TD
    A["Cần gì?"] --> B{"Liên quan<br/>tới NULL?"}
    B -- "Thay NULL bằng giá trị khác" --> C["IFNULL hoặc COALESCE"]
    B -- "Biến một giá trị thành NULL" --> D["NULLIF"]
    B -- "Không" --> E{"Bao nhiêu<br/>điều kiện?"}
    E -- "Một" --> F["IF"]
    E -- "Từ hai trở lên" --> G["CASE"]
```

> [!TIP]
> `IF`, `IFNULL`, `NULLIF` đều viết lại được bằng `CASE`. Ví dụ `IFNULL(a, b)` là `CASE WHEN a IS NOT NULL THEN a ELSE b END`, còn `NULLIF(a, b)` là `CASE WHEN a = b THEN NULL ELSE a END`. Nhớ được `CASE` là xử lý được mọi trường hợp.

---

## 3. Hàm ngày giờ

### 3.1. Hàm trong SQL là gì?

**Hàm** (function) nhận giá trị đầu vào, xử lý và trả về một kết quả, giống phương thức trong Java. Bài 2 đã học **hàm gộp** (`SUM`, `COUNT`...). Các hàm trong bài này là **hàm vô hướng** (scalar function), khác ở điểm sau:

| | Hàm vô hướng (bài này) | Hàm gộp ([bài 2](./02-data-manipulation.md#5-hàm-gộp-aggregation)) |
| :--- | :--- | :--- |
| Đầu vào | Giá trị của **một dòng** | Giá trị của **nhiều dòng** |
| Kết quả | **Mỗi dòng một kết quả** | Nhiều dòng gộp thành **một kết quả** |
| Ví dụ | `UPPER(name)`, `YEAR(hire_date)` | `COUNT(*)`, `MAX(salary)` |
| Dùng trong `WHERE` | Được | Không được |

Hàm lồng vào nhau được, MySQL tính **từ trong ra ngoài**: `UPPER(LEFT('hello', 2))` tính `LEFT` ra `he` trước, rồi `UPPER` ra `HE`. Hàm không làm thay đổi dữ liệu trong bảng, chỉ ảnh hưởng tới kết quả trả về.

### 3.2. Lấy thời gian hiện tại

| Hàm | Ý nghĩa | Kết quả với "hôm nay" của bài |
| :--- | :--- | :--- |
| **`NOW()`** | Ngày và giờ hiện tại | `2025-03-15 14:30:00` |
| **`CURDATE()`** | Chỉ ngày hiện tại | `2025-03-15` |
| `CURTIME()` | Chỉ giờ hiện tại | `14:30:00` |

> [!TIP]
> Chọn hàm theo kiểu cột: cột `DATE` (ngày sinh, ngày vào làm) thì dùng `CURDATE()`, cột `DATETIME` (thời điểm đặt hàng) thì dùng `NOW()`. Đừng viết `WHERE order_date = CURDATE()` với cột `DATETIME`: vế phải được hiểu là 0 giờ hôm nay, nên đơn đặt lúc 8 giờ 30 sẽ không khớp. Cách đúng ở [mục 3.8](#38-đặt-hàm-lên-cột-trong-where-làm-chậm-truy-vấn).

### 3.3. Tách từng phần của ngày

| Hàm | Ý nghĩa | Ví dụ | Kết quả |
| :--- | :--- | :--- | :--- |
| **`YEAR(date)`** | Lấy năm | `YEAR('2024-07-03')` | `2024` |
| **`MONTH(date)`** | Lấy tháng (1 đến 12) | `MONTH('2024-07-03')` | `7` |
| **`DAY(date)`** | Lấy ngày trong tháng (1 đến 31) | `DAY('2024-07-03')` | `3` |
| `HOUR(t)`, `MINUTE(t)`, `SECOND(t)` | Lấy giờ, phút, giây | `HOUR('2024-07-03 14:30:00')` | `14` |
| `DATE(dt)` | Bỏ phần giờ, chỉ giữ ngày | `DATE('2024-07-03 14:30:00')` | `2024-07-03` |
| `DAYNAME(date)` | Tên thứ trong tuần | `DAYNAME('2024-07-03')` | `Wednesday` |
| `LAST_DAY(date)` | Ngày cuối cùng của tháng | `LAST_DAY('2024-02-10')` | `2024-02-29` |

Các hàm `YEAR`, `MONTH`, `DAY` trả về **số**, nên tháng bảy là `7` chứ không phải `07`.

![Một giá trị DATETIME được tách thành năm, tháng, ngày, giờ, phút, giây](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/03-date-parts.png)

**Ví dụ:** lấy ngày trong tháng của mỗi đơn hàng.

```sql
SELECT order_id, order_date, DAY(order_date) AS order_day
FROM sales_order;
```

**Kết quả:**

```text
+----------+---------------------+-----------+
| order_id | order_date          | order_day |
+----------+---------------------+-----------+
|        1 | 2025-01-28 09:15:00 |        28 |
|        2 | 2025-02-10 14:00:00 |        10 |
|        3 | 2025-02-27 16:45:00 |        27 |
|        4 | 2025-03-15 08:30:00 |        15 |
+----------+---------------------+-----------+
4 rows in set
```

**Ví dụ:** tìm nhân viên có sinh nhật trong tháng 2.

```sql
SELECT name, birth_date
FROM employees
WHERE MONTH(birth_date) = 2;
```

**Kết quả:**

```text
+-------------------+------------+
| name              | birth_date |
+-------------------+------------+
| Nguyễn Văn An     | 1985-02-10 |
| Lê Minh Cường     | 1992-02-29 |
| Hoàng Ngọc Em     | 1996-02-18 |
+-------------------+------------+
3 rows in set
```

Chỉ so sánh tháng, không quan tâm năm sinh, đúng với ý "sinh nhật". Đổi thành `MONTH(birth_date) = MONTH(CURDATE())` thì được danh sách sinh nhật của tháng hiện tại, không cần sửa câu lệnh mỗi tháng.

### 3.4. DATE_FORMAT: định dạng ngày

MySQL lưu và hiển thị ngày theo dạng `YYYY-MM-DD`. Muốn hiển thị kiểu Việt Nam `ngày/tháng/năm` thì dùng `DATE_FORMAT(date, format)`:

```sql
SELECT DATE_FORMAT('2024-07-03', '%d/%m/%Y') AS vn_format,
       DATE_FORMAT('2024-07-03 14:05:09', '%H:%i:%s') AS time_part,
       DATE_FORMAT('2024-07-03', '%W, %M %e, %Y') AS en_format;
```

**Kết quả:**

```text
+------------+-----------+-------------------------+
| vn_format  | time_part | en_format               |
+------------+-----------+-------------------------+
| 03/07/2024 | 14:05:09  | Wednesday, July 3, 2024 |
+------------+-----------+-------------------------+
1 row in set
```

Các ký hiệu hay dùng (**phân biệt chữ hoa, chữ thường**):

| Ký hiệu | Ý nghĩa | Với `2024-07-03 14:05:09` |
| :---: | :--- | :--- |
| `%d` | Ngày, 2 chữ số | `03` |
| `%e` | Ngày, không có số 0 đứng trước | `3` |
| `%m` | **Tháng**, 2 chữ số | `07` |
| `%M` | Tên tháng | `July` |
| `%Y` | Năm, 4 chữ số | `2024` |
| `%y` | Năm, 2 chữ số | `24` |
| `%H` | Giờ, 00 đến 23 | `14` |
| `%h` | Giờ, 01 đến 12 | `02` |
| `%i` | **Phút** | `05` |
| `%s` | Giây | `09` |
| `%W` | Tên thứ | `Wednesday` |

> [!WARNING]
> Nhầm lẫn kinh điển: `%m` là **tháng**, `%i` mới là **phút** (Java thì `MM` là tháng, `mm` là phút). Viết `'%H:%m'` không báo lỗi nhưng ra giờ kèm... tháng.

`DATE_FORMAT` trả về **chuỗi**, không còn là ngày. Vì vậy chỉ dùng để **hiển thị**, đừng dùng để sắp xếp hoặc so sánh:

```sql
SELECT order_id, DATE_FORMAT(order_date, '%d/%m/%Y') AS d
FROM sales_order
ORDER BY d;
```

**Kết quả:**

```text
+----------+------------+
| order_id | d          |
+----------+------------+
|        2 | 10/02/2025 |
|        4 | 15/03/2025 |
|        3 | 27/02/2025 |
|        1 | 28/01/2025 |
+----------+------------+
4 rows in set
```

Ngày 10/02 đứng trước 28/01 vì chuỗi được so từng ký tự từ trái qua (`1` nhỏ hơn `2`). Muốn đúng thứ tự thời gian phải viết `ORDER BY order_date`.

Chiều ngược lại, đổi chuỗi người dùng nhập thành ngày, dùng `STR_TO_DATE` với cùng bộ ký hiệu:

```sql
SELECT STR_TO_DATE('03/07/2024', '%d/%m/%Y') AS real_date;
```

**Kết quả:**

```text
+------------+
| real_date  |
+------------+
| 2024-07-03 |
+------------+
1 row in set
```

### 3.5. TIMESTAMPDIFF: khoảng cách giữa hai thời điểm

```sql
TIMESTAMPDIFF(unit, start, end)
```

Trả về số **đơn vị trọn vẹn** từ `start` tới `end`. Đơn vị là `SECOND`, `MINUTE`, `HOUR`, `DAY`, `WEEK`, `MONTH`, `YEAR` (có thêm `QUARTER`). Thứ tự là **mốc đầu trước, mốc cuối sau**, viết ngược thì ra số âm.

```sql
SELECT TIMESTAMPDIFF(DAY, '2024-07-01', '2024-07-03') AS days,
       TIMESTAMPDIFF(DAY, '2024-07-03', '2024-07-01') AS reversed,
       TIMESTAMPDIFF(MONTH, '2024-01-15', '2024-03-14') AS months;
```

**Kết quả:**

```text
+------+----------+--------+
| days | reversed | months |
+------+----------+--------+
|    2 |       -2 |      1 |
+------+----------+--------+
1 row in set
```

Từ 15/01 tới 14/03 mới được **1 tháng trọn vẹn** (tới 15/02), còn thiếu một ngày nữa mới đủ 2 tháng, nên kết quả là `1`. Hàm luôn **bỏ phần lẻ, không làm tròn**.

![TIMESTAMPDIFF theo YEAR chỉ đếm số năm trọn vẹn đã qua](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/03-timestampdiff.png)

Nhờ tính chất này, `TIMESTAMPDIFF(YEAR, birth_date, CURDATE())` là cách **tính tuổi** chính xác. Cách hay bị viết sai là lấy hiệu hai năm:

```sql
SELECT name, birth_date,
       YEAR(CURDATE()) - YEAR(birth_date) AS wrong_age,
       TIMESTAMPDIFF(YEAR, birth_date, CURDATE()) AS age
FROM employees
WHERE id IN (1, 6, 7);
```

**Kết quả:**

```text
+--------------------+------------+-----------+------+
| name               | birth_date | wrong_age | age  |
+--------------------+------------+-----------+------+
| Nguyễn Văn An      | 1985-02-10 |        40 |   40 |
| Vũ Thị Phương      | 1999-12-30 |        26 |   25 |
| Đỗ Minh Quân       | 2001-04-12 |        24 |   23 |
+--------------------+------------+-----------+------+
3 rows in set
```

Hôm nay là 15/03/2025, Vũ Thị Phương sinh ngày 30/12/1999 **chưa tới sinh nhật** nên mới 25 tuổi, phép trừ năm cho ra 26 là sai.

**Ví dụ:** tìm nhân viên đã làm việc hơn 5 năm.

```sql
SELECT name, hire_date,
       TIMESTAMPDIFF(YEAR, hire_date, CURDATE()) AS years_worked
FROM employees
WHERE TIMESTAMPDIFF(YEAR, hire_date, CURDATE()) > 5;
```

**Kết quả:**

```text
+--------------------+------------+--------------+
| name               | hire_date  | years_worked |
+--------------------+------------+--------------+
| Nguyễn Văn An      | 2012-06-01 |           12 |
| Trần Thị Bình      | 2015-03-15 |           10 |
| Lê Minh Cường      | 2018-09-10 |            6 |
+--------------------+------------+--------------+
3 rows in set
```

Phải viết lại cả biểu thức trong `WHERE`, không dùng được bí danh `years_worked`, vì `WHERE` chạy **trước** `SELECT` nên lúc đó bí danh chưa tồn tại.

> [!NOTE]
> Đọc kỹ đề: "tìm nhân viên" thì **liệt kê** như trên, còn "tìm **số** nhân viên" thì phải **đếm**, kết quả là `3`:
>
> ```sql
> SELECT COUNT(*) AS total
> FROM employees
> WHERE TIMESTAMPDIFF(YEAR, hire_date, CURDATE()) > 5;
> ```

> [!TIP]
> MySQL còn có `DATEDIFF(end, start)` chỉ tính theo **ngày**. Hai điểm khác: thứ tự tham số **ngược lại**, và `DATEDIFF` bỏ qua giờ. Từ 23 giờ ngày 01/07 tới 1 giờ sáng 02/07, `DATEDIFF` ra `1` (khác ngày trên lịch), còn `TIMESTAMPDIFF(DAY, ...)` ra `0` (chưa đủ 24 giờ).

### 3.6. DATE_ADD và DATE_SUB: cộng, trừ thời gian

```sql
DATE_ADD(date, INTERVAL n unit)
DATE_SUB(date, INTERVAL n unit)
```

```sql
SELECT DATE_ADD('2024-07-03', INTERVAL 7 DAY) AS plus_7_days,
       DATE_SUB('2024-07-03', INTERVAL 1 MONTH) AS minus_1_month;
```

**Kết quả:**

```text
+-------------+---------------+
| plus_7_days | minus_1_month |
+-------------+---------------+
| 2024-07-10  | 2024-06-03    |
+-------------+---------------+
1 row in set
```

- Tên đơn vị viết **số ít**, không có `s`: `INTERVAL 7 DAY`, không phải `7 DAYS`.
- Có thể viết gọn bằng dấu cộng, trừ: `order_date + INTERVAL 5 DAY`. Nhưng **không được bỏ `INTERVAL`**: `'2024-07-03' + 1` ra `2025`, vì MySQL đổi chuỗi thành số `2024` rồi cộng 1.
- MySQL tự xử lý tháng thiếu ngày và năm nhuận:

```sql
SELECT DATE_ADD('2024-01-31', INTERVAL 1 MONTH) AS end_of_feb,
       DATE_ADD('2024-02-29', INTERVAL 1 YEAR) AS not_leap_year;
```

**Kết quả:**

```text
+------------+---------------+
| end_of_feb | not_leap_year |
+------------+---------------+
| 2024-02-29 | 2025-02-28    |
+------------+---------------+
1 row in set
```

Tháng 2/2024 không có ngày 31 nên MySQL lấy **ngày cuối cùng của tháng** là 29.

**Ví dụ:** tính ngày giao hàng dự kiến, sau 5 ngày kể từ ngày đặt.

```sql
SELECT order_id, order_date,
       DATE_ADD(order_date, INTERVAL 5 DAY) AS estimated_delivery
FROM sales_order;
```

**Kết quả:**

```text
+----------+---------------------+---------------------+
| order_id | order_date          | estimated_delivery  |
+----------+---------------------+---------------------+
|        1 | 2025-01-28 09:15:00 | 2025-02-02 09:15:00 |
|        2 | 2025-02-10 14:00:00 | 2025-02-15 14:00:00 |
|        3 | 2025-02-27 16:45:00 | 2025-03-04 16:45:00 |
|        4 | 2025-03-15 08:30:00 | 2025-03-20 08:30:00 |
+----------+---------------------+---------------------+
4 rows in set
```

Đơn số 1 đặt ngày 28/01 giao ngày 02/02, đơn số 3 đặt ngày 27/02 giao ngày 04/03. Không cần tự lo tháng có bao nhiêu ngày.

### 3.7. Dùng NOW() khi thêm dữ liệu

**Ví dụ:** thêm đơn hàng với thời gian đặt là hiện tại, yêu cầu giao sau 7 ngày. Ví dụ đặt trong `START TRANSACTION ... ROLLBACK` để dữ liệu mẫu không bị thay đổi, khi làm thật thì kết thúc bằng `COMMIT`.

```sql
START TRANSACTION;

INSERT INTO sales_order (customer_id, employee_id, order_date, required_date)
VALUES (
    2,                                -- Mã khách hàng
    1,                                -- Nhân viên xử lý
    NOW(),                            -- Thời gian đặt hàng: hiện tại
    DATE_ADD(NOW(), INTERVAL 7 DAY)   -- Yêu cầu giao sau 7 ngày
);

SELECT customer_id, employee_id, order_date, required_date
FROM sales_order
WHERE order_date = NOW();

ROLLBACK;
```

**Kết quả:**

```text
+-------------+-------------+---------------------+---------------------+
| customer_id | employee_id | order_date          | required_date       |
+-------------+-------------+---------------------+---------------------+
|           2 |           1 | 2025-03-15 14:30:00 | 2025-03-22 14:30:00 |
+-------------+-------------+---------------------+---------------------+
1 row in set
```

Trong **một câu lệnh**, mọi `NOW()` trả về **cùng một thời điểm** (lúc câu lệnh bắt đầu chạy), nên `required_date` cách `order_date` đúng 7 ngày, không lệch giây nào.

> [!WARNING]
> Lỗi rất hay gặp khi viết `INSERT` nhiều cột: để **thừa một dấu phẩy** ngay trước dấu `)` cuối cùng. MySQL sẽ báo `ERROR 1064 (42000): You have an error in your SQL syntax`.

> [!TIP]
> Nếu cột nào cũng cần tự ghi thời điểm tạo, khai báo giá trị mặc định ngay trong bảng: `created_at DATETIME DEFAULT CURRENT_TIMESTAMP`. Khi đó `INSERT` không cần nhắc tới cột này.

### 3.8. Đặt hàm lên cột trong WHERE làm chậm truy vấn

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Muốn lấy đơn hàng của ngày 15/03/2025, có hai cách viết đều **ra đúng kết quả**:

```sql
-- Cách 1: đặt hàm lên cột
SELECT order_id, order_date FROM sales_order
WHERE DATE(order_date) = '2025-03-15';

-- Cách 2: so sánh khoảng, giữ nguyên cột
SELECT order_id, order_date FROM sales_order
WHERE order_date >= '2025-03-15' AND order_date < '2025-03-16';
```

**Kết quả:**

```text
+----------+---------------------+
| order_id | order_date          |
+----------+---------------------+
|        4 | 2025-03-15 08:30:00 |
+----------+---------------------+
+----------+---------------------+
| order_id | order_date          |
+----------+---------------------+
|        4 | 2025-03-15 08:30:00 |
+----------+---------------------+
```

Khác biệt nằm ở tốc độ khi bảng lớn và cột có **chỉ mục** (học ở [bài 2, mục 2.7](./02-data-manipulation.md#27-create-index)):

- **Cách 1:** chỉ mục sắp theo `order_date`, không sắp theo `DATE(order_date)`. MySQL phải tính hàm cho **từng dòng** rồi mới so sánh, không tra chỉ mục được.
- **Cách 2:** cột đứng nguyên một mình, MySQL tra chỉ mục và nhảy thẳng tới khoảng cần tìm.

Thử trên một bảng 1000 dòng có chỉ mục ở `order_date`, `EXPLAIN` cho thấy cách 1 phải đọc cả **1000 dòng** (`type: ALL`), còn cách 2 chỉ đọc **24 dòng** (`type: range`).

Giống như tra từ điển: tìm các từ bắt đầu bằng "ba" thì lật tới ngay, còn tìm các từ có **chữ cái thứ ba** là "n" thì phải đọc cả quyển.

> [!IMPORTANT]
> Quy tắc: trong `WHERE`, **để cột đứng một mình một vế**, đưa phần tính toán sang vế kia. Với bảng nhỏ thì không cần lo, nhưng đây là câu hỏi phỏng vấn hay gặp về tối ưu truy vấn, học kỹ ở [bài 7](./07-indexes.md#10-functional-index-và-những-cách-viết-làm-mất-index).

---

## 4. Hàm chuỗi

### 4.1. Bảng tổng hợp

| Hàm | Ý nghĩa | Ví dụ | Kết quả |
| :--- | :--- | :--- | :--- |
| `LENGTH(s)` | Độ dài tính theo **byte** | `LENGTH('Hello')` | `5` |
| **`CHAR_LENGTH(s)`** | Độ dài tính theo **ký tự** | `CHAR_LENGTH('Hello')` | `5` |
| **`LOWER(s)`** | Chuyển thành chữ thường | `LOWER('HELLO')` | `hello` |
| **`UPPER(s)`** | Chuyển thành chữ hoa | `UPPER('hello')` | `HELLO` |
| **`LEFT(s, n)`** | Lấy `n` ký tự bên trái | `LEFT('Hello', 2)` | `He` |
| **`RIGHT(s, n)`** | Lấy `n` ký tự bên phải | `RIGHT('Hello', 2)` | `lo` |
| **`SUBSTRING(s, start, len)`** | Cắt `len` ký tự từ vị trí `start` | `SUBSTRING('Hello', 2, 3)` | `ell` |
| **`TRIM(s)`** | Xóa khoảng trắng đầu và cuối | `TRIM(' Hello ')` | `Hello` |
| **`REPLACE(s, old, new)`** | Thay mọi `old` thành `new` | `REPLACE('Hello World', 'World', 'SQL')` | `Hello SQL` |
| **`CONCAT(s1, s2, ...)`** | Nối chuỗi | `CONCAT('Hello', ' ', 'SQL')` | `Hello SQL` |
| `INSTR(s, sub)` | Vị trí xuất hiện đầu tiên của `sub` | `INSTR('Hello SQL', 'SQL')` | `7` |
| `REVERSE(s)` | Đảo ngược chuỗi | `REVERSE('Hello')` | `olleH` |
| **`SUBSTRING_INDEX(s, delim, n)`** | Lấy phần trước hoặc sau ký tự phân tách | `SUBSTRING_INDEX('a@b.com', '@', 1)` | `a` |

`SUBSTR` là tên viết ngắn của `SUBSTRING`, hai tên dùng như nhau.

### 4.2. Vị trí trong chuỗi bắt đầu từ 1

> [!IMPORTANT]
> Trong SQL, ký tự đầu tiên ở vị trí **1**. Java, JavaScript, Python bắt đầu từ 0. Đây là chỗ nhầm nhiều nhất khi chuyển qua lại giữa hai bên.

![Chuỗi Hello SQL đánh số vị trí từ 1, minh họa LEFT, RIGHT, SUBSTRING và INSTR](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/03-string-positions.png)

So với `substring` của Java còn khác **tham số thứ ba**: SQL là **số ký tự** cần lấy, Java là **vị trí kết thúc** (không lấy ký tự tại đó).

| | SQL | Java |
| :--- | :--- | :--- |
| Viết | `SUBSTRING('Hello', 2, 3)` | `"Hello".substring(1, 4)` |
| Nghĩa | Từ ký tự thứ 2, lấy 3 ký tự | Từ chỉ số 1 tới trước chỉ số 4 |
| Kết quả | `ell` | `ell` |

Một số trường hợp đặc biệt:

```sql
SELECT SUBSTRING('Hello', 3) AS from_3,
       SUBSTRING('Hello', -3) AS last_3,
       SUBSTRING('Hello', 4, 100) AS too_long,
       SUBSTRING('Hello', 0, 3) AS from_0,
       INSTR('Hello', 'z') AS not_found;
```

**Kết quả:**

```text
+--------+--------+----------+--------+-----------+
| from_3 | last_3 | too_long | from_0 | not_found |
+--------+--------+----------+--------+-----------+
| llo    | llo    | lo       |        |         0 |
+--------+--------+----------+--------+-----------+
1 row in set
```

- Bỏ tham số `len` thì lấy tới hết chuỗi. `start` âm thì đếm từ cuối chuỗi. Lấy quá độ dài thì không báo lỗi, chỉ lấy phần có.
- `start = 0` trả về **chuỗi rỗng**, không báo lỗi, nên quen tay viết như Java rất khó phát hiện.
- `INSTR` không tìm thấy thì trả về **0** (Java trả về -1).

**Ví dụ:** lấy 5 ký tự đầu của tên sản phẩm, và cắt từ vị trí 2 lấy 4 ký tự của tên người liên hệ.

```sql
SELECT product_name, LEFT(product_name, 5) AS first_5
FROM products;
```

**Kết quả:**

```text
+---------------------+---------+
| product_name        | first_5 |
+---------------------+---------+
| Laptop Pro 14       | Lapto   |
| Chuột không dây     | Chuột   |
| Bàn phím cơ         | Bàn p   |
| Màn hình 27 inch    | Màn h   |
| Tai nghe            | Tai n   |
| Sổ tay              | Sổ ta   |
+---------------------+---------+
6 rows in set
```

Dấu cách cũng là một ký tự, nên `LEFT('Tai nghe', 5)` ra `Tai n`. Chữ tiếng Việt có dấu như `ộ` vẫn tính là **một** ký tự.

```sql
SELECT first_name, SUBSTRING(first_name, 2, 4) AS sub_name
FROM customers;
```

**Kết quả:**

```text
+------------+----------+
| first_name | sub_name |
+------------+----------+
| Maria      | aria     |
| Thomas     | homa     |
| Ana        | na       |
| Hanna      | anna     |
+------------+----------+
4 rows in set
```

`Ana` chỉ có 3 ký tự nên từ vị trí 2 chỉ lấy được `na`.

### 4.3. LENGTH đếm byte, CHAR_LENGTH đếm ký tự

Với chữ tiếng Anh không dấu, hai hàm cho kết quả giống nhau. Với tiếng Việt thì khác:

```sql
SELECT name, LENGTH(name) AS bytes, CHAR_LENGTH(name) AS characters
FROM employees
WHERE id <= 4;
```

**Kết quả:**

```text
+--------------------+-------+------------+
| name               | bytes | characters |
+--------------------+-------+------------+
| Nguyễn Văn An      |    16 |         13 |
| Trần Thị Bình      |    18 |         13 |
| Lê Minh Cường      |    17 |         13 |
| Phạm Thanh Dung    |    17 |         15 |
+--------------------+-------+------------+
4 rows in set
```

![Chữ Bình có 4 ký tự nhưng chiếm 5 byte trong UTF-8](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/03-length-bytes.png)

Trong bảng mã `utf8mb4`, chữ cái không dấu chiếm 1 byte, chữ như `ì`, `ă` chiếm 2 byte, chữ như `ễ`, `ị` chiếm 3 byte, biểu tượng cảm xúc chiếm 4 byte.

> [!IMPORTANT]
> Muốn biết "tên dài bao nhiêu ký tự" thì **luôn dùng `CHAR_LENGTH`**. `LENGTH` chỉ dùng khi quan tâm tới dung lượng lưu trữ.

**Ví dụ:** lọc khách hàng có tên từ 10 ký tự trở lên.

```sql
SELECT customer_name, CHAR_LENGTH(customer_name) AS len
FROM customers
WHERE CHAR_LENGTH(customer_name) >= 10;
```

**Kết quả:**

```text
+---------------+------+
| customer_name | len  |
+---------------+------+
| Alice Corp    |   10 |
| Charlie Inc   |   11 |
+---------------+------+
2 rows in set
```

> [!NOTE]
> "**Từ** 10 ký tự trở lên" là `>= 10`, lấy cả tên đúng 10 ký tự như `Alice Corp`. Còn "**nhiều hơn** 10 ký tự" là `> 10`, khi đó chỉ còn `Charlie Inc`. Một chữ trong đề khác đi là kết quả khác.

### 4.4. Nối chuỗi: CONCAT và CONCAT_WS

**Ví dụ:** nối họ và tên thành tên đầy đủ.

```sql
SELECT first_name, last_name,
       CONCAT(first_name, ' ', last_name) AS full_name,
       CONCAT_WS(' ', first_name, last_name) AS full_name_ws
FROM customers;
```

**Kết quả:**

```text
+------------+-----------+--------------+--------------+
| first_name | last_name | full_name    | full_name_ws |
+------------+-----------+--------------+--------------+
| Maria      | Anders    | Maria Anders | Maria Anders |
| Thomas     | Hardy     | Thomas Hardy | Thomas Hardy |
| Ana        | Trujillo  | Ana Trujillo | Ana Trujillo |
| Hanna      | NULL      | NULL         | Hanna        |
+------------+-----------+--------------+--------------+
4 rows in set
```

- Nhớ chèn `' '` ở giữa, nếu không sẽ ra `MariaAnders`.
- **`CONCAT` gặp một `NULL` là cả kết quả thành `NULL`**. Hanna không có `last_name` nên mất luôn cả tên.
- **`CONCAT_WS`** (with separator) nhận **dấu phân cách trước tiên**, tự chèn vào giữa các phần và **bỏ qua `NULL`**, nên Hanna vẫn hiện tên. Đây là lựa chọn an toàn hơn khi cột có thể `NULL`.

> [!WARNING]
> Trong MySQL **không dùng dấu `+` để nối chuỗi** như Java. `SELECT 'Hello' + 'SQL';` ra `0`, vì `+` chỉ cộng số, và chuỗi không phải số bị đổi thành 0.

### 4.5. SUBSTRING_INDEX: cắt theo ký tự phân tách

```sql
SUBSTRING_INDEX(str, delim, count)
```

- `str`: chuỗi gốc. `delim`: ký tự phân tách, ví dụ `' '`, `','`, `'@'`.
- `count` **dương**: lấy mọi thứ **bên trái** của `delim` thứ `count`, đếm từ trái qua.
- `count` **âm**: lấy mọi thứ **bên phải** của `delim` thứ `|count|`, đếm từ phải qua.

![SUBSTRING_INDEX với count dương lấy từ trái, count âm lấy từ phải](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/03-substring-index.png)

**Ví dụ:** tách tên đăng nhập và tên miền từ email.

```sql
SELECT email,
       SUBSTRING_INDEX(email, '@', 1) AS username,
       SUBSTRING_INDEX(email, '@', -1) AS domain
FROM customers;
```

**Kết quả:**

```text
+--------------------------+--------------+-------------+
| email                    | username     | domain      |
+--------------------------+--------------+-------------+
| maria.anders@alice.com   | maria.anders | alice.com   |
| thomas@bob.co.uk         | thomas       | bob.co.uk   |
| ana.trujillo@charlie.com | ana.trujillo | charlie.com |
| NULL                     | NULL         | NULL        |
+--------------------------+--------------+-------------+
4 rows in set
```

**Tách tên và họ của người Việt.** Tên là từ cuối cùng, nên lấy từ bên phải với `count = -1`. Đây là cách làm quen thuộc để sắp xếp danh sách lớp theo tên:

```sql
SELECT name, SUBSTRING_INDEX(name, ' ', 1) AS family_name,
       SUBSTRING_INDEX(name, ' ', -1) AS given_name
FROM employees
WHERE id <= 4
ORDER BY given_name;
```

**Kết quả:**

```text
+--------------------+-------------+------------+
| name               | family_name | given_name |
+--------------------+-------------+------------+
| Nguyễn Văn An      | Nguyễn      | An         |
| Trần Thị Bình      | Trần        | Bình       |
| Lê Minh Cường      | Lê          | Cường      |
| Phạm Thanh Dung    | Phạm        | Dung       |
+--------------------+-------------+------------+
4 rows in set
```

Muốn lấy **phần ở giữa** thì lồng hai lần: lấy 2 phần đầu, rồi lấy phần cuối của kết quả đó.

```sql
SELECT SUBSTRING_INDEX(SUBSTRING_INDEX('java,sql,git', ',', 2), ',', -1) AS second_item;
```

**Kết quả:**

```text
+-------------+
| second_item |
+-------------+
| sql         |
+-------------+
1 row in set
```

Lần trong ra `java,sql`, lần ngoài lấy phần sau dấu phẩy cuối cùng ra `sql`. Nếu chuỗi không chứa ký tự phân tách thì hàm trả về **nguyên chuỗi**.

### 4.6. TRIM, REPLACE và chuẩn hóa dữ liệu

Dữ liệu người dùng nhập hay thừa khoảng trắng, lẫn lộn chữ hoa và chữ thường. Các hàm chuỗi lồng nhau giúp làm sạch:

```sql
SELECT LOWER(TRIM('  Maria.Anders@Alice.COM ')) AS clean_email,
       REPLACE('0901 234 567', ' ', '') AS clean_phone,
       CONCAT(UPPER(LEFT('hANOI', 1)), LOWER(SUBSTRING('hANOI', 2))) AS capitalized;
```

**Kết quả:**

```text
+------------------------+-------------+-------------+
| clean_email            | clean_phone | capitalized |
+------------------------+-------------+-------------+
| maria.anders@alice.com | 0901234567  | Hanoi       |
+------------------------+-------------+-------------+
1 row in set
```

- `TRIM` chỉ xóa khoảng trắng ở **hai đầu**, không xóa ở giữa. Muốn xóa ở mọi chỗ thì dùng `REPLACE(s, ' ', '')`. Chỉ xóa một đầu thì có `LTRIM` (trái) và `RTRIM` (phải).
- `REPLACE` thay **mọi** lần xuất hiện và **phân biệt hoa thường**: `REPLACE('Hello hello', 'hello', 'X')` ra `Hello X`. Điều này khác với `LIKE` và `=`, vốn không phân biệt hoa thường theo collation của bài.

---

## 5. Hàm số học

### 5.1. Bảng tổng hợp

| Hàm | Ý nghĩa | Ví dụ | Kết quả |
| :--- | :--- | :--- | :--- |
| `ABS(x)` | Giá trị tuyệt đối | `ABS(-10)` | `10` |
| **`CEIL(x)`** | Làm tròn **lên** | `CEIL(4.2)` | `5` |
| **`FLOOR(x)`** | Làm tròn **xuống** | `FLOOR(4.9)` | `4` |
| **`ROUND(x, n)`** | Làm tròn tới `n` chữ số thập phân | `ROUND(3.14159, 2)` | `3.14` |
| `TRUNCATE(x, n)` | **Cắt bỏ** phần sau `n` chữ số, không làm tròn | `TRUNCATE(4.987, 1)` | `4.9` |
| `RAND()` | Số ngẫu nhiên từ 0 tới **dưới 1** | `RAND()` | ví dụ `0.8734` |
| `POWER(x, y)` | Lũy thừa x mũ y | `POWER(2, 3)` | `8` |
| `SQRT(x)` | Căn bậc hai | `SQRT(16)` | `4` |
| **`MOD(a, b)`** | Phần dư của `a` chia `b` | `MOD(10, 3)` | `1` |
| `PI()` | Số Pi | `PI()` | `3.141593` |
| `SIN(x)`, `COS(x)`, `TAN(x)` | Lượng giác, góc tính bằng **radian** | `SIN(PI()/2)` | `1` |

- `CEIL` còn viết là `CEILING`, `POWER` còn viết là `POW`. `MOD(a, b)` viết được thành `a % b` hoặc `a MOD b`.
- Góc tính bằng độ thì đổi trước: `SIN(RADIANS(90))` ra `1`.

> [!NOTE]
> `SELECT PI();` trong MySQL **hiển thị** `3.141593` (6 chữ số thập phân), nhưng bên trong vẫn tính với độ chính xác cao hơn.

### 5.2. Bốn cách làm tròn khác nhau thế nào?

```sql
SELECT 4.2 AS x, CEIL(4.2), FLOOR(4.2), ROUND(4.2), TRUNCATE(4.2, 0)
UNION ALL
SELECT 4.9, CEIL(4.9), FLOOR(4.9), ROUND(4.9), TRUNCATE(4.9, 0)
UNION ALL
SELECT -4.2, CEIL(-4.2), FLOOR(-4.2), ROUND(-4.2), TRUNCATE(-4.2, 0)
UNION ALL
SELECT -4.9, CEIL(-4.9), FLOOR(-4.9), ROUND(-4.9), TRUNCATE(-4.9, 0);
```

**Kết quả:**

```text
+------+-----------+------------+------------+------------------+
| x    | CEIL(4.2) | FLOOR(4.2) | ROUND(4.2) | TRUNCATE(4.2, 0) |
+------+-----------+------------+------------+------------------+
|  4.2 |         5 |          4 |          4 |                4 |
|  4.9 |         5 |          4 |          5 |                4 |
| -4.2 |        -4 |         -5 |         -4 |               -4 |
| -4.9 |        -4 |         -5 |         -5 |               -4 |
+------+-----------+------------+------------+------------------+
4 rows in set
```

![CEIL luôn đi về bên phải trục số, FLOOR luôn đi về bên trái, kể cả với số âm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/03-rounding.png)

- "Lên" nghĩa là **về phía số lớn hơn** (bên phải trục số). Với số âm, `CEIL(-4.2)` là `-4`, vì `-4` lớn hơn `-4.2`.
- `FLOOR` ngược lại, luôn về bên trái: `FLOOR(-4.2)` là `-5`.
- `ROUND` về số nguyên **gần nhất**. `TRUNCATE` chỉ bỏ phần thập phân, tức là tiến về 0.

**Tham số `n` của `ROUND`:** bỏ trống thì làm tròn thành số nguyên. `n` **âm** thì làm tròn về hàng chục, hàng trăm...:

```sql
SELECT ROUND(1234.567, 2) AS n_2, ROUND(1234.567) AS n_0, ROUND(1234.567, -2) AS n_minus_2;
```

**Kết quả:**

```text
+---------+------+-----------+
| n_2     | n_0  | n_minus_2 |
+---------+------+-----------+
| 1234.57 | 1235 |      1200 |
+---------+------+-----------+
1 row in set
```

**Ví dụ thực tế với `CEIL`:** 7 sản phẩm, mỗi trang hiện 3 sản phẩm thì cần `CEIL(7 / 3)` = 3 trang. Dùng `ROUND` sẽ ra 2 trang và mất sản phẩm cuối. Công thức tính tổng số trang trên web chính là `CEIL(COUNT(*) / kích_thước_trang)`.

### 5.3. MOD: kiểm tra chẵn lẻ

**Ví dụ:** một số chẵn khi chia cho 2 dư 0.

```sql
SELECT number, MOD(number, 2) AS remainder,
       IF(MOD(number, 2) = 0, 'Even', 'Odd') AS type
FROM numbers;
```

**Kết quả:**

```text
+--------+-----------+------+
| number | remainder | type |
+--------+-----------+------+
|      1 |         1 | Odd  |
|      2 |         0 | Even |
|      7 |         1 | Odd  |
|     10 |         0 | Even |
|      0 |         0 | Even |
|     -3 |        -1 | Odd  |
|   NULL |      NULL | Odd  |
+--------+-----------+------+
7 rows in set
```

- Số âm: `MOD(-3, 2)` ra `-1` (dấu theo số bị chia, giống `%` của Java). Vì vậy để kiểm tra số lẻ, viết `MOD(number, 2) <> 0`, đừng viết `= 1` vì sẽ bỏ sót số lẻ âm.
- `NULL` bị gắn nhãn `Odd`, vì `NULL = 0` không đúng nên `IF` trả về giá trị thứ ba. Nếu cột có thể `NULL`, thêm `WHERE number IS NOT NULL` hoặc dùng `CASE` với nhánh `IS NULL`.

`MOD` còn dùng để lấy các dòng cách quãng (`WHERE MOD(id, 10) = 0`) hoặc chia dữ liệu thành nhóm đều nhau (`MOD(id, 3)` ra 0, 1 hoặc 2).

### 5.4. RAND: số ngẫu nhiên

`RAND()` trả về số thực `x` với `0 <= x < 1`, **không bao giờ bằng 1**. Muốn số nguyên ngẫu nhiên từ `a` tới `b`:

```sql
SELECT FLOOR(a + RAND() * (b - a + 1));

-- Ví dụ tung xúc xắc, từ 1 tới 6
SELECT FLOOR(1 + RAND() * 6) AS dice;
```

`RAND() * 6` nằm trong khoảng từ 0 tới dưới 6, cộng 1 thành từ 1 tới dưới 7, `FLOOR` cho ra đúng một trong sáu số 1, 2, 3, 4, 5, 6.

Lấy ngẫu nhiên một dòng (ví dụ quay số trúng thưởng), mỗi lần chạy ra kết quả khác nhau:

```sql
SELECT customer_name FROM customers ORDER BY RAND() LIMIT 1;
```

Câu này gán cho mỗi dòng một số ngẫu nhiên rồi sắp xếp, nên **chậm với bảng lớn**, chỉ dùng cho bảng nhỏ.

---

## 6. Phép toán tập hợp

### 6.1. Khái niệm và quy tắc chung

Kết quả của một câu `SELECT` là một **tập các dòng**. Phép toán tập hợp ghép kết quả của **hai câu `SELECT`** thành một, giống phép hợp, giao, hiệu trong toán.

![Bốn phép toán tập hợp minh họa bằng quốc gia của khách hàng và nhà cung cấp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/03-set-operations.png)

| Phép toán | Lấy những dòng | Giữ dòng trùng? |
| :--- | :--- | :--- |
| `UNION` | Có trong A **hoặc** B | Không |
| `UNION ALL` | Tất cả của A và tất cả của B | **Có** |
| `INTERSECT` | Có trong **cả** A **và** B | Không |
| `EXCEPT` | Có trong A nhưng **không có** trong B | Không |

**Quy tắc bắt buộc:**

1. Hai câu `SELECT` phải có **cùng số cột**. Khác số cột thì báo lỗi:

```sql
SELECT country FROM customers
UNION
SELECT country, city FROM suppliers;
```

```text
ERROR 1222 (21000): The used SELECT statements have a different number of columns
```

2. Các cột được ghép theo **vị trí** (cột 1 với cột 1, cột 2 với cột 2), **không theo tên**. Kiểu dữ liệu ở cùng vị trí nên giống nhau, MySQL dễ dãi tự đổi kiểu còn hệ quản trị khác sẽ báo lỗi.
3. **Tên cột của kết quả** lấy theo câu `SELECT` **đầu tiên**.
4. `ORDER BY` cho toàn bộ kết quả viết **một lần ở cuối cùng**.

**`UNION` khác `JOIN` thế nào?** Đây là câu hay bị nhầm:

| | `UNION` | `JOIN` |
| :--- | :--- | :--- |
| Ghép theo | Chiều **dọc**: thêm **dòng** | Chiều **ngang**: thêm **cột** |
| Yêu cầu | Cùng số cột | Có điều kiện nối hai bảng |
| Ví dụ | Gộp danh sách khách và danh sách nhà cung cấp | Đơn hàng kèm tên khách đã đặt |

**Dữ liệu dùng cho các ví dụ** (chỉ xem cột `country`):

| `customers` | country | | `suppliers` | country |
| :--- | :--- | :---: | :--- | :--- |
| Alice Corp | USA | | X Supplier | USA |
| Bob Ltd | UK | | Y Supplier | USA |
| Charlie Inc | USA | | Z Supplier | Japan |
| David Co | Germany | | W Supplier | UK |

### 6.2. UNION

`UNION` gộp hai tập kết quả và **loại bỏ dòng trùng lặp**.

```sql
SELECT country FROM customers
UNION
SELECT country FROM suppliers;
```

**Kết quả:**

```text
+---------+
| country |
+---------+
| USA     |
| UK      |
| Germany |
| Japan   |
+---------+
4 rows in set
```

`USA` xuất hiện bốn lần (hai ở mỗi bảng) nhưng kết quả chỉ còn một. `UNION` loại trùng trên **toàn bộ kết quả**, kể cả trùng **bên trong cùng một bảng**.

Khi chọn nhiều cột, hai dòng chỉ được coi là trùng nếu **mọi cột** đều giống nhau:

```sql
SELECT country, city FROM customers
UNION
SELECT country, city FROM suppliers
ORDER BY country, city;
```

**Kết quả:**

```text
+---------+----------+
| country | city     |
+---------+----------+
| Germany | Berlin   |
| Japan   | Tokyo    |
| UK      | London   |
| USA     | Chicago  |
| USA     | New York |
+---------+----------+
5 rows in set
```

`(USA, New York)` và `(USA, Chicago)` khác nhau ở cột `city` nên cả hai đều được giữ.

### 6.3. UNION ALL

`UNION ALL` gộp hai tập kết quả và **giữ lại mọi dòng**, kể cả dòng trùng.

```sql
SELECT country FROM customers
UNION ALL
SELECT country FROM suppliers;
```

**Kết quả:**

```text
+---------+
| country |
+---------+
| USA     |
| UK      |
| USA     |
| Germany |
| USA     |
| USA     |
| Japan   |
| UK      |
+---------+
8 rows in set
```

4 dòng của `customers` cộng 4 dòng của `suppliers` thành đúng **8 dòng**.

![UNION loại dòng trùng còn 4 dòng, UNION ALL giữ đủ 8 dòng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/03-union-vs-union-all.png)

> [!NOTE]
> Nếu bạn chạy script dữ liệu **hai lần** thì các dòng bị lặp, và `UNION ALL` sẽ cho nhiều hơn 8 dòng. Kết quả của `UNION`, `INTERSECT`, `EXCEPT` thì không bị ảnh hưởng, vì ba phép này loại dòng trùng.

**Vì sao `UNION ALL` nhanh hơn?** `UNION` phải làm thêm một bước: lưu kết quả vào bảng tạm và so sánh để bỏ dòng trùng. `UNION ALL` chỉ nối thẳng.

> [!TIP]
> Khi biết chắc hai phần **không thể trùng nhau**, hoặc cần giữ dòng trùng (ví dụ cộng doanh thu của hai chi nhánh), hãy dùng `UNION ALL`. Dùng `UNION` để cộng tiền là một lỗi nguy hiểm: hai giao dịch cùng số tiền sẽ bị gộp thành một.

**Ví dụ thực tế:** gộp danh sách đối tác, thêm một cột hằng số để biết dòng đến từ bảng nào.

```sql
SELECT 'Khách hàng' AS partner_type, customer_name AS name, city FROM customers
UNION ALL
SELECT 'Nhà cung cấp', supplier_name, city FROM suppliers
ORDER BY city, name;
```

**Kết quả:**

```text
+-----------------+-------------+----------+
| partner_type    | name        | city     |
+-----------------+-------------+----------+
| Khách hàng      | David Co    | Berlin   |
| Khách hàng      | Charlie Inc | Chicago  |
| Nhà cung cấp    | Y Supplier  | Chicago  |
| Khách hàng      | Bob Ltd     | London   |
| Nhà cung cấp    | W Supplier  | London   |
| Khách hàng      | Alice Corp  | New York |
| Nhà cung cấp    | X Supplier  | New York |
| Nhà cung cấp    | Z Supplier  | Tokyo    |
+-----------------+-------------+----------+
8 rows in set
```

Tên cột `partner_type`, `name` lấy từ câu `SELECT` đầu, và `ORDER BY` ở cuối sắp xếp cho cả hai phần.

### 6.4. INTERSECT

`INTERSECT` lấy phần **giao**: các dòng có trong **cả hai** tập, đã loại trùng.

```sql
SELECT country FROM customers
INTERSECT
SELECT country FROM suppliers;
```

**Kết quả:**

```text
+---------+
| country |
+---------+
| USA     |
| UK      |
+---------+
2 rows in set
```

Hai quốc gia vừa có khách hàng, vừa có nhà cung cấp.

**Thay bằng cách khác.** MySQL trước 8.0.31 không có `INTERSECT`, nên cần biết cách viết tương đương bằng `INNER JOIN` hoặc `IN`:

```sql
SELECT DISTINCT c.country
FROM customers AS c
INNER JOIN suppliers AS s ON c.country = s.country;
```

**Kết quả:**

```text
+---------+
| country |
+---------+
| USA     |
| UK      |
+---------+
2 rows in set
```

```sql
SELECT DISTINCT country
FROM customers
WHERE country IN (SELECT country FROM suppliers);
```

```text
+---------+
| country |
+---------+
| USA     |
| UK      |
+---------+
2 rows in set
```

`INNER JOIN` ghép mỗi khách với **từng** nhà cung cấp cùng quốc gia, học kỹ ở [bài 5](./05-joins.md#3-inner-join).

> [!WARNING]
> Khi thay `INTERSECT` bằng `INNER JOIN`, bắt buộc phải có **`DISTINCT`**. Thiếu nó, câu trên trả về **5 dòng**: 2 khách ở USA ghép với 2 nhà cung cấp ở USA thành 4 dòng `USA`, cộng 1 dòng `UK`. Ngoài ra, `INTERSECT` coi hai `NULL` là **giống nhau**, còn `JOIN` và `IN` dùng phép `=` nên bỏ qua `NULL`.

### 6.5. EXCEPT

`EXCEPT` lấy phần **hiệu**: các dòng có trong A nhưng **không có** trong B.

**Ví dụ:** lấy các quốc gia chỉ có khách hàng mà không có nhà cung cấp.

```sql
SELECT country FROM customers
EXCEPT
SELECT country FROM suppliers;
```

**Kết quả:**

```text
+---------+
| country |
+---------+
| Germany |
+---------+
1 row in set
```

**Thứ tự rất quan trọng**: A trừ B khác B trừ A. Đảo lại thì được quốc gia chỉ có nhà cung cấp:

```sql
SELECT country FROM suppliers
EXCEPT
SELECT country FROM customers;
```

**Kết quả:**

```text
+---------+
| country |
+---------+
| Japan   |
+---------+
1 row in set
```

Ba phép còn lại (`UNION`, `UNION ALL`, `INTERSECT`) đổi chỗ hai vế vẫn cho cùng tập dòng.

Cách viết tương đương cho MySQL trước 8.0.31:

```sql
SELECT DISTINCT country
FROM customers AS c
WHERE NOT EXISTS (
    SELECT 1 FROM suppliers AS s WHERE s.country = c.country
);
```

**Kết quả:**

```text
+---------+
| country |
+---------+
| Germany |
+---------+
1 row in set
```

`NOT EXISTS` được giải thích ở [mục 8](#8-kiểm-tra-tồn-tại-với-exists). Oracle gọi phép này là `MINUS` thay cho `EXCEPT` (từ bản 21c hỗ trợ cả hai tên), MySQL chỉ hiểu `EXCEPT`.

### 6.6. Sắp xếp, giới hạn và kết hợp nhiều phép toán

**`ORDER BY` đặt giữa chừng sẽ báo lỗi cú pháp:**

```sql
SELECT country FROM customers ORDER BY country
UNION
SELECT country FROM suppliers;
```

```text
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'UNION
SELECT country FROM suppliers' at line 2
```

Muốn sắp xếp hoặc giới hạn **riêng từng phần**, bọc phần đó trong ngoặc. Ví dụ lấy sản phẩm đắt nhất và sản phẩm rẻ nhất:

```sql
(SELECT product_name, price FROM products ORDER BY price DESC LIMIT 1)
UNION ALL
(SELECT product_name, price FROM products ORDER BY price ASC LIMIT 1);
```

**Kết quả:**

```text
+---------------+---------+
| product_name  | price   |
+---------------+---------+
| Laptop Pro 14 | 1250.00 |
| Sổ tay        |    3.75 |
+---------------+---------+
2 rows in set
```

**Kết hợp nhiều phép toán:** `INTERSECT` được tính **trước** `UNION` và `EXCEPT`, giống phép nhân trước phép cộng. `UNION` và `EXCEPT` ngang hàng, tính từ trái qua phải. Khi kết hợp, nên dùng ngoặc để người đọc không phải nhớ quy tắc này.

---

## 7. So sánh với ANY và ALL

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Ý nghĩa

Phép so sánh thông thường chỉ so một giá trị với **một** giá trị: `salary > 500`. `ANY` và `ALL` cho phép so một giá trị với **cả một danh sách** lấy từ truy vấn con:

```sql
giá_trị  toán_tử  ANY (SELECT ...)
giá_trị  toán_tử  ALL (SELECT ...)
```

- **`ANY`** đúng khi phép so sánh đúng với **ít nhất một** giá trị trong danh sách. `SOME` là tên gọi khác của `ANY`, ý nghĩa giống hệt.
- **`ALL`** đúng khi phép so sánh đúng với **mọi** giá trị trong danh sách.

Thử so sánh số 5 với từng danh sách:

| Biểu thức | Kiểm tra từng giá trị | Kết quả |
| :--- | :--- | :---: |
| `5 < ANY (0, 5, 6)` | `5 < 6` đúng, có một là đủ | TRUE |
| `5 < ANY (0, 5)` | Không giá trị nào lớn hơn 5 | FALSE |
| `5 = ANY (0, 5)` | `5 = 5` đúng | TRUE |
| `5 <> ANY (0, 5)` | `5 <> 0` đúng | TRUE |
| `5 < ALL (0, 5, 6)` | `5 < 0` sai, một cái sai là hỏng | FALSE |
| `5 < ALL (6, 10)` | `5 < 6` và `5 < 10` đều đúng | TRUE |
| `5 = ALL (4, 5)` | `5 = 4` sai | FALSE |
| `5 <> ALL (4, 6)` | `5 <> 4` và `5 <> 6` đều đúng | TRUE |

Cách viết `(0, 5, 6)` trong bảng chỉ để minh họa. Trong MySQL, sau `ANY`, `ALL` phải là một **truy vấn con**. Muốn tự kiểm chứng, tạo danh sách bằng `SELECT ... UNION SELECT ...`, kết quả `1` là TRUE, `0` là FALSE:

```sql
SELECT 5 < ANY (SELECT 0 UNION SELECT 5 UNION SELECT 6) AS lt_any,
       5 <> ANY (SELECT 0 UNION SELECT 5) AS ne_any,
       5 < ALL (SELECT 0 UNION SELECT 5 UNION SELECT 6) AS lt_all,
       5 <> ALL (SELECT 4 UNION SELECT 6) AS ne_all;
```

**Kết quả:**

```text
+--------+--------+--------+--------+
| lt_any | ne_any | lt_all | ne_all |
+--------+--------+--------+--------+
|      1 |      1 |      0 |      1 |
+--------+--------+--------+--------+
1 row in set
```

> [!WARNING]
> MySQL cũng cho viết danh sách bằng `VALUES ROW(4), ROW(6)`, nhưng **đừng dùng trực tiếp trong `ANY`, `ALL`, `IN`**. Khi chạy thử trên bản 8.0.46, `5 <> ALL (VALUES ROW(4), ROW(6))` trả về `0`, trong khi đáp án đúng là `1`. Viết bằng `SELECT ... UNION` hoặc lấy từ bảng thật thì đúng.

### 7.2. ANY

**Ví dụ:** tìm tên những giảng viên có lương cao hơn lương của **ít nhất một** giảng viên khoa Sinh học (`Biology`). Lương của khoa Sinh học là 500, 600, 550.

```sql
SELECT name, dept_name, salary
FROM instructor
WHERE salary > ANY (
    SELECT salary FROM instructor WHERE dept_name = 'Biology'
)
ORDER BY salary;
```

**Kết quả:**

```text
+--------------+-----------+--------+
| name         | dept_name | salary |
+--------------+-----------+--------+
| Hoang Thi F  | Biology   |    550 |
| Tran Thi B   | Biology   |    600 |
| Do Van E     | Physics   |    650 |
| Le Van C     | Physics   |    700 |
| Nguyen Van G | Math      |    800 |
+--------------+-----------+--------+
5 rows in set
```

**Giải thích:**

- Truy vấn con chạy ra danh sách `(500, 600, 550)`.
- "Lớn hơn ít nhất một" chỉ cần **lớn hơn số nhỏ nhất**, tức là lớn hơn 500.
- Người lương 550 và 600 của chính khoa Sinh học cũng có mặt, vì họ lớn hơn người lương 500. Người lương 500 không lớn hơn ai trong khoa nên bị loại.

Cũng có thể viết không dùng `ANY`, bằng cách nối bảng với chính nó:

```sql
SELECT DISTINCT T.name
FROM instructor AS T, instructor AS S
WHERE T.salary > S.salary AND S.dept_name = 'Biology';
```

**Kết quả:**

```text
+--------------+
| name         |
+--------------+
| Tran Thi B   |
| Le Van C     |
| Do Van E     |
| Hoang Thi F  |
| Nguyen Van G |
+--------------+
5 rows in set
```

`T` là người đang xét, `S` là một người khoa Sinh học. Cần `DISTINCT` vì người lương 800 lớn hơn cả ba người khoa Sinh học nên xuất hiện ba lần. Nhược điểm: `DISTINCT` theo tên sẽ gộp mất hai giảng viên **trùng tên**, cách dùng `ANY` không bị vấn đề này.

### 7.3. ALL

**Ví dụ:** tìm tên những giảng viên có lương cao hơn lương của **tất cả** giảng viên khoa Sinh học.

```sql
SELECT name, dept_name, salary
FROM instructor
WHERE salary > ALL (
    SELECT salary FROM instructor WHERE dept_name = 'Biology'
)
ORDER BY salary;
```

**Kết quả:**

```text
+--------------+-----------+--------+
| name         | dept_name | salary |
+--------------+-----------+--------+
| Do Van E     | Physics   |    650 |
| Le Van C     | Physics   |    700 |
| Nguyen Van G | Math      |    800 |
+--------------+-----------+--------+
3 rows in set
```

"Lớn hơn tất cả" nghĩa là phải **lớn hơn số lớn nhất**, tức là lớn hơn 600.

![Lương lớn hơn ANY là lớn hơn giá trị nhỏ nhất, lớn hơn ALL là lớn hơn giá trị lớn nhất](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/03-any-all.png)

Vì vậy có thể thay `ANY`, `ALL` bằng `MIN`, `MAX`, thường dễ đọc hơn (trừ hai trường hợp đặc biệt ở [mục 7.4](#74-các-bẫy-của-any-và-all)):

| Viết bằng `ANY`, `ALL` | Tương đương |
| :--- | :--- |
| `x > ANY (...)` | `x > (SELECT MIN(...) ...)` |
| `x < ANY (...)` | `x < (SELECT MAX(...) ...)` |
| `x > ALL (...)` | `x > (SELECT MAX(...) ...)` |
| `x < ALL (...)` | `x < (SELECT MIN(...) ...)` |
| `x = ANY (...)` | `x IN (...)` |
| `x <> ALL (...)` | `x NOT IN (...)` |

```sql
SELECT name, salary
FROM instructor
WHERE salary > (SELECT MAX(salary) FROM instructor WHERE dept_name = 'Biology')
ORDER BY salary;
```

**Kết quả:**

```text
+--------------+--------+
| name         | salary |
+--------------+--------+
| Do Van E     |    650 |
| Le Van C     |    700 |
| Nguyen Van G |    800 |
+--------------+--------+
3 rows in set
```

> [!NOTE]
> Phân biệt bằng câu hỏi: "cao hơn **ít nhất một** người" là `ANY`, "cao hơn **tất cả** mọi người" là `ALL`.

### 7.4. Các bẫy của ANY và ALL

**1. `<> ANY` không phải là `NOT IN`.** `x <> ANY (...)` chỉ cần **khác một** giá trị là đúng, nên với danh sách có từ hai giá trị khác nhau trở lên thì hầu như luôn đúng. "Không nằm trong danh sách" phải viết `<> ALL` hoặc `NOT IN`.

**2. Truy vấn con không trả về dòng nào:**

```sql
SELECT COUNT(*) AS greater_than_all
FROM instructor
WHERE salary > ALL (SELECT salary FROM instructor WHERE dept_name = 'Music');

SELECT COUNT(*) AS greater_than_any
FROM instructor
WHERE salary > ANY (SELECT salary FROM instructor WHERE dept_name = 'Music');

SELECT COUNT(*) AS greater_than_max
FROM instructor
WHERE salary > (SELECT MAX(salary) FROM instructor WHERE dept_name = 'Music');
```

**Kết quả:**

```text
+------------------+
| greater_than_all |
+------------------+
|                7 |
+------------------+
+------------------+
| greater_than_any |
+------------------+
|                0 |
+------------------+
+------------------+
| greater_than_max |
+------------------+
|                0 |
+------------------+
```

Không có khoa `Music`. Với danh sách rỗng, `ALL` luôn **đúng** (không có giá trị nào để làm nó sai) nên cả 7 người đều được chọn, còn `ANY` luôn **sai**. Cách viết bằng `MAX` thì `MAX` của tập rỗng là `NULL`, so sánh ra `NULL` nên không ai được chọn. Vì vậy `> ALL` và `> MAX` **không hoàn toàn thay thế được cho nhau** khi danh sách có thể rỗng.

**3. Danh sách có `NULL`:** `5 > ALL (3, NULL)` ra `NULL`, vì không biết 5 có lớn hơn giá trị "không biết" hay không, nên dòng bị loại. Hàm `MAX` thì bỏ qua `NULL`. Nếu cột có thể `NULL`, thêm `WHERE salary IS NOT NULL` vào truy vấn con.

---

## 8. Kiểm tra tồn tại với EXISTS

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. EXISTS hoạt động thế nào?

`EXISTS (truy vấn con)` trả về **TRUE nếu truy vấn con có ít nhất một dòng**, FALSE nếu không có dòng nào. Nó không quan tâm các dòng đó chứa gì.

```sql
SELECT column_name(s)
FROM table_name
WHERE EXISTS (SELECT column_name FROM table_name WHERE condition);
```

**Ví dụ:** liệt kê các nhà cung cấp có bán sản phẩm giá 22.

```sql
SELECT supplier_name
FROM suppliers
WHERE EXISTS (
    SELECT product_name
    FROM products
    WHERE products.supplier_id = suppliers.supplier_id AND price = 22
);
```

**Kết quả:**

```text
+---------------+
| supplier_name |
+---------------+
| X Supplier    |
| W Supplier    |
+---------------+
2 rows in set
```

Điểm mấu chốt là truy vấn con có nhắc tới `suppliers.supplier_id`, một cột của bảng **bên ngoài**. Truy vấn con như vậy gọi là **truy vấn con tương quan** (correlated subquery). Hãy hình dung nó như vòng lặp lồng nhau trong Java: với **mỗi** nhà cung cấp, đi kiểm tra xem có sản phẩm nào khớp không.

![Với mỗi nhà cung cấp, EXISTS kiểm tra có sản phẩm nào giá 22 hay không](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/03-exists.png)

| Nhà cung cấp | Sản phẩm giá 22 tìm được | `EXISTS` | Vào kết quả? |
| :--- | :--- | :---: | :---: |
| X Supplier (1) | Chuột không dây | TRUE | Có |
| Y Supplier (2) | Không có (Bàn phím cơ giá 45.50) | FALSE | Không |
| Z Supplier (3) | Không có (chưa bán sản phẩm nào) | FALSE | Không |
| W Supplier (4) | Tai nghe | TRUE | Có |

- MySQL chỉ cần tìm thấy **dòng đầu tiên** là kết luận TRUE, không phải tìm hết.
- Vì chỉ quan tâm có dòng hay không, cột trong `SELECT` của truy vấn con không ảnh hưởng tới kết quả. Người ta quen viết **`SELECT 1`** cho gọn và rõ ý.
- Nếu một nhà cung cấp có **nhiều** sản phẩm giá 22, tên vẫn chỉ xuất hiện **một lần**. Nếu dùng `JOIN` thì tên bị lặp, phải thêm `DISTINCT`.

> [!CAUTION]
> Quên điều kiện nối `products.supplier_id = suppliers.supplier_id` thì truy vấn con không còn phụ thuộc dòng bên ngoài: chỉ cần **bất kỳ** sản phẩm nào giá 22 là `EXISTS` đúng cho **mọi** nhà cung cấp, và kết quả ra đủ cả 4 dòng. MySQL không báo lỗi gì.

### 8.2. NOT EXISTS

`NOT EXISTS` đúng khi truy vấn con **không có dòng nào**. Rất hay dùng cho câu hỏi dạng "chưa từng", "không có":

```sql
SELECT supplier_name
FROM suppliers AS s
WHERE NOT EXISTS (
    SELECT 1 FROM products AS p WHERE p.supplier_id = s.supplier_id
);
```

**Kết quả:**

```text
+---------------+
| supplier_name |
+---------------+
| Z Supplier    |
+---------------+
1 row in set
```

Z Supplier là nhà cung cấp duy nhất chưa bán sản phẩm nào.

### 8.3. EXISTS, IN và bẫy NULL

Câu hỏi "nhà cung cấp có bán sản phẩm giá 22" viết bằng `IN` cũng được, và dễ đọc hơn:

```sql
SELECT supplier_name
FROM suppliers
WHERE supplier_id IN (SELECT supplier_id FROM products WHERE price = 22);
```

**Kết quả:**

```text
+---------------+
| supplier_name |
+---------------+
| X Supplier    |
| W Supplier    |
+---------------+
2 rows in set
```

Khác biệt lớn nằm ở dạng **phủ định**. Thử tìm nhà cung cấp chưa bán sản phẩm nào bằng `NOT IN`:

```sql
SELECT supplier_name
FROM suppliers
WHERE supplier_id NOT IN (SELECT supplier_id FROM products);
```

**Kết quả:**

```text
Empty set
```

Kết quả rỗng, sai với thực tế. Lý do là sản phẩm `Sổ tay` có `supplier_id` là `NULL`, và `NOT IN` gặp `NULL` trong danh sách thì không bao giờ đúng ([bài 2, mục 8.4](./02-data-manipulation.md#84-bẫy-not-in-khi-danh-sách-có-null)). Câu `NOT EXISTS` ở mục 8.2 không bị, vì dòng có `NULL` chỉ đơn giản là không khớp với nhà cung cấp nào.

| | `IN` | `EXISTS` |
| :--- | :--- | :--- |
| Kiểm tra | Giá trị có nằm trong danh sách không | Truy vấn con có dòng nào không |
| So sánh nhiều cột, điều kiện phức tạp | Khó viết hơn | Dễ, viết thẳng vào `WHERE` của truy vấn con |
| Dạng phủ định khi có `NULL` | `NOT IN` **ra rỗng** | `NOT EXISTS` **vẫn đúng** |
| Tốc độ | MySQL 8 thường tối ưu hai cách như nhau | Như bên trái |

> [!IMPORTANT]
> Quy tắc thực hành: dạng khẳng định thì `IN` hay `EXISTS` đều được, chọn cách dễ đọc. Dạng **phủ định thì ưu tiên `NOT EXISTS`**.

---

## 9. Ví dụ thực tế: sản phẩm chỉ do S1 bán

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 9.1. Đề bài và dữ liệu

> Tìm những sản phẩm **chỉ** được bán bởi nhà cung cấp có mã `S1`.

Đây là dạng câu hỏi phỏng vấn SQL kinh điển, chữ quan trọng nhất là "**chỉ**". Ta tạo thêm một CSDL nhỏ tên `sales_demo`:

```sql
DROP DATABASE IF EXISTS sales_demo;
CREATE DATABASE sales_demo CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE sales_demo;

CREATE TABLE suppliers (
    supplier_id VARCHAR(5),
    supplier_name VARCHAR(50),
    PRIMARY KEY (supplier_id)
);

CREATE TABLE products (
    product_id VARCHAR(5),
    product_name VARCHAR(50),
    PRIMARY KEY (product_id)
);

CREATE TABLE sales (
    product_id VARCHAR(5),
    supplier_id VARCHAR(5),
    PRIMARY KEY (product_id, supplier_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id),
    FOREIGN KEY (supplier_id) REFERENCES suppliers(supplier_id)
);

INSERT INTO suppliers VALUES ('S1', 'ABC Corp'), ('S2', 'XYZ Ltd'), ('S3', 'DEF Inc');
INSERT INTO products VALUES ('P1', 'Laptop'), ('P2', 'Phone'), ('P3', 'Tablet'), ('P4', 'Monitor');
INSERT INTO sales VALUES
('P1', 'S1'),
('P2', 'S1'), ('P2', 'S2'),
('P3', 'S3'),
('P4', 'S1'), ('P4', 'S2');
```

Bảng `sales` cho biết sản phẩm nào do nhà cung cấp nào bán. Một sản phẩm có thể có nhiều nhà cung cấp:

![Gom bảng sales theo sản phẩm, chỉ P1 có duy nhất nhà cung cấp S1](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/03-only-s1.png)

**Cách làm sai hay gặp:**

```sql
SELECT product_id FROM sales WHERE supplier_id = 'S1';
```

**Kết quả:**

```text
+------------+
| product_id |
+------------+
| P1         |
| P2         |
| P4         |
+------------+
3 rows in set
```

Câu này trả lời "sản phẩm **có** S1 bán", không phải "**chỉ** S1 bán". `P2` và `P4` còn được S2 bán nên phải loại. `WHERE` xét từng dòng riêng lẻ, không biết sản phẩm đó còn dòng nào khác hay không. Phải tìm cách nhìn được **tất cả** nhà cung cấp của một sản phẩm.

### 9.2. Cách 1: EXCEPT

Lấy sản phẩm có S1 bán, **trừ đi** sản phẩm có người khác bán:

```sql
SELECT product_id
FROM sales
WHERE supplier_id = 'S1'
EXCEPT
SELECT product_id
FROM sales
WHERE supplier_id <> 'S1';
```

**Kết quả:**

```text
+------------+
| product_id |
+------------+
| P1         |
+------------+
1 row in set
```

- Tập thứ nhất là `{P1, P2, P4}`, tập thứ hai là `{P2, P3, P4}`. Lấy hiệu còn `{P1}`.
- Đây là cách sát với lời đề nhất và dễ giải thích nhất. Cần MySQL 8.0.31 trở lên.

### 9.3. Cách 2: GROUP BY và HAVING

`GROUP BY product_id` gom các dòng cùng sản phẩm thành một nhóm. `HAVING` lọc **theo nhóm**, dùng được hàm gộp (khác với `WHERE` lọc từng dòng trước khi gom). Hai lệnh này học kỹ ở [bài 4](./04-sorting-and-grouping.md#4-lọc-nhóm-với-having), ở đây chỉ cần hiểu ý tưởng:

```sql
SELECT product_id
FROM sales
GROUP BY product_id
HAVING COUNT(DISTINCT supplier_id) = 1
   AND MAX(supplier_id) = 'S1';
```

**Kết quả:**

```text
+------------+
| product_id |
+------------+
| P1         |
+------------+
1 row in set
```

- `COUNT(DISTINCT supplier_id) = 1`: sản phẩm chỉ có **đúng một** nhà cung cấp. Còn lại `P1` và `P3`.
- `MAX(supplier_id) = 'S1'`: và nhà cung cấp đó **là S1**. Khi nhóm chỉ có một giá trị thì `MAX` hay `MIN` đều chính là giá trị đó. Còn lại `P1`.

> [!WARNING]
> MySQL **không cho phép** viết `COUNT(DISTINCT *)` và báo `ERROR 1064`. `DISTINCT` trong `COUNT` phải đi với tên cột cụ thể: `COUNT(DISTINCT supplier_id)`.

### 9.4. Cách 3: NOT EXISTS

Diễn đạt lại đề: sản phẩm có S1 bán, và **không tồn tại** nhà cung cấp nào khác bán nó.

```sql
SELECT s1.product_id, p.product_name
FROM sales AS s1
INNER JOIN products AS p ON p.product_id = s1.product_id
WHERE s1.supplier_id = 'S1'
  AND NOT EXISTS (
      SELECT 1
      FROM sales AS s2
      WHERE s2.product_id = s1.product_id
        AND s2.supplier_id <> 'S1'
  );
```

**Kết quả:**

```text
+------------+--------------+
| product_id | product_name |
+------------+--------------+
| P1         | Laptop       |
+------------+--------------+
1 row in set
```

- `s1` và `s2` là hai bí danh của **cùng bảng** `sales`: `s1` là dòng đang xét, `s2` dùng để dò xem có dòng nào khác cùng sản phẩm nhưng khác nhà cung cấp.
- `INNER JOIN products` để lấy thêm tên sản phẩm. Cách này lấy kèm các cột khác dễ hơn hai cách trên.

> [!WARNING]
> Để ý cột `supplier_id` nằm ở bảng `sales`, không phải ở `products`. Lấy cột từ nhầm bảng sẽ bị báo `ERROR 1054 (42S22): Unknown column ... in 'where clause'`. Khi viết câu nhiều bảng, hãy nhìn lại sơ đồ xem cột nằm ở đâu.

### 9.5. So sánh ba cách

| | `EXCEPT` | `GROUP BY` + `HAVING` | `NOT EXISTS` |
| :--- | :--- | :--- | :--- |
| Ý tưởng | Tập có S1 trừ tập có người khác | Đếm số nhà cung cấp của mỗi sản phẩm | Không tồn tại người bán khác |
| Dễ đọc | Dễ nhất | Vừa | Khó hơn chút |
| Lấy thêm cột khác | Khó | Vừa | Dễ |
| Phiên bản | MySQL 8.0.31+ | Mọi phiên bản | Mọi phiên bản |

> [!TIP]
> Khi đi phỏng vấn, viết được một cách và **giải thích vì sao `WHERE supplier_id = 'S1'` là chưa đủ** đã là câu trả lời tốt. Nêu thêm được cách thứ hai thì càng ghi điểm. Dạng này gặp ở nhiều hình thức khác: "khách hàng chỉ mua hàng loại A", "sinh viên chỉ đăng ký môn của một khoa".

---

## 10. Lỗi thường gặp

| # | Lỗi | Hậu quả | Cách đúng |
| :---: | :--- | :--- | :--- |
| 1 | Quên `END` khi viết `CASE` | `ERROR 1064` | Luôn viết `CASE` và `END` cùng lúc rồi điền giữa |
| 2 | Đặt điều kiện rộng trước (`>= 5` trước `>= 10`) | Nhánh sau không bao giờ chạy, không báo lỗi | Điều kiện hẹp hơn đặt trước |
| 3 | `UPDATE ... SET x = CASE ... END` thiếu `ELSE` | Dòng không khớp bị gán `NULL` | Thêm `ELSE x` |
| 4 | `CASE cột WHEN NULL THEN ...` | Không bao giờ khớp | `CASE WHEN cột IS NULL THEN ...` |
| 5 | `salary + bonus` khi `bonus` có thể `NULL` | Ra `NULL` | `salary + IFNULL(bonus, 0)` |
| 6 | Tính tuổi bằng `YEAR(CURDATE()) - YEAR(birth_date)` | Dư 1 tuổi nếu chưa tới sinh nhật | `TIMESTAMPDIFF(YEAR, birth_date, CURDATE())` |
| 7 | Đảo tham số `TIMESTAMPDIFF` | Ra số âm | `(đơn vị, mốc đầu, mốc cuối)` |
| 8 | Dùng `%m` cho phút trong `DATE_FORMAT` | Hiện tháng thay vì phút | `%i` là phút |
| 9 | `ORDER BY DATE_FORMAT(d, '%d/%m/%Y')` | Sắp sai thứ tự thời gian | `ORDER BY d` |
| 10 | `date + 1` để cộng ngày | Ra con số vô nghĩa | `date + INTERVAL 1 DAY` |
| 11 | Viết `INTERVAL 7 DAYS` | `ERROR 1064` | `INTERVAL 7 DAY` |
| 12 | Dùng `LENGTH` với tiếng Việt | Đếm byte, ra số lớn hơn | `CHAR_LENGTH` |
| 13 | `SUBSTRING(s, 0, 3)` theo thói quen Java | Ra chuỗi rỗng | Vị trí bắt đầu từ 1 |
| 14 | `CONCAT` với cột có thể `NULL` | Mất cả chuỗi | `CONCAT_WS` hoặc `IFNULL(cột, '')` |
| 15 | Nối chuỗi bằng `+` | Ra số, thường là `0` | `CONCAT` |
| 16 | `MOD(n, 2) = 1` để tìm số lẻ | Bỏ sót số lẻ âm | `MOD(n, 2) <> 0` |
| 17 | Hai vế `UNION` khác số cột | `ERROR 1222` | Cùng số cột, thêm `NULL` cho cột thiếu |
| 18 | Dùng `UNION` để cộng gộp tiền | Mất giao dịch trùng số tiền | `UNION ALL` |
| 19 | `ORDER BY` ở giữa hai câu `UNION` | `ERROR 1064` | Đặt ở cuối, hoặc bọc từng phần trong ngoặc |
| 20 | `INTERSECT`, `EXCEPT` trên MySQL cũ hơn 8.0.31 | `ERROR 1064` | Thay bằng `IN`, `NOT EXISTS` |
| 21 | Thay `INTERSECT` bằng `INNER JOIN` mà quên `DISTINCT` | Dòng bị lặp | `SELECT DISTINCT ...` |
| 22 | Nghĩ `<> ANY` là "không nằm trong danh sách" | Hầu như dòng nào cũng đúng | `<> ALL` hoặc `NOT IN` |
| 23 | `EXISTS` thiếu điều kiện nối với bảng ngoài | Mọi dòng đều được chọn | Thêm điều kiện nối vào truy vấn con |
| 24 | `NOT IN` với truy vấn con có `NULL` | Luôn rỗng | `NOT EXISTS` |
| 25 | `COUNT(DISTINCT *)` | `ERROR 1064` | `COUNT(DISTINCT tên_cột)` |
| 26 | Trả lời câu "chỉ do S1 bán" bằng `WHERE supplier_id = 'S1'` | Thừa sản phẩm có người khác cùng bán | `EXCEPT`, `HAVING` hoặc `NOT EXISTS` |

---

## 11. Tổng hợp cú pháp

**Rẽ nhánh**

| Cú pháp | Công dụng |
| :--- | :--- |
| `CASE WHEN đk1 THEN v1 WHEN đk2 THEN v2 ELSE v END` | Nhiều điều kiện |
| `CASE cột WHEN g1 THEN v1 ELSE v END` | So sánh bằng với giá trị cố định |
| `IF(đk, v_đúng, v_sai)` | Một điều kiện |
| `IFNULL(a, b)`, `COALESCE(a, b, c, ...)` | Thay `NULL` |
| `NULLIF(a, b)` | `NULL` nếu `a = b` |

**Ngày giờ**

| Cú pháp | Công dụng |
| :--- | :--- |
| `NOW()`, `CURDATE()`, `CURTIME()` | Thời điểm, ngày, giờ hiện tại |
| `YEAR(d)`, `MONTH(d)`, `DAY(d)`, `HOUR(d)` | Tách từng phần |
| `DATE_FORMAT(d, '%d/%m/%Y')` | Ngày thành chuỗi |
| `STR_TO_DATE(s, '%d/%m/%Y')` | Chuỗi thành ngày |
| `TIMESTAMPDIFF(unit, start, end)` | Số đơn vị trọn vẹn giữa hai mốc |
| `DATE_ADD(d, INTERVAL n unit)`, `DATE_SUB(...)` | Cộng, trừ thời gian |
| `LAST_DAY(d)` | Ngày cuối tháng |

**Chuỗi**

| Cú pháp | Công dụng |
| :--- | :--- |
| `CHAR_LENGTH(s)`, `LENGTH(s)` | Số ký tự, số byte |
| `UPPER(s)`, `LOWER(s)`, `TRIM(s)`, `REVERSE(s)` | Đổi hoa, thường, xóa khoảng trắng hai đầu, đảo ngược |
| `LEFT(s, n)`, `RIGHT(s, n)`, `SUBSTRING(s, start, len)` | Cắt chuỗi, vị trí từ 1 |
| `SUBSTRING_INDEX(s, delim, n)` | Cắt theo ký tự phân tách |
| `INSTR(s, sub)` | Vị trí chuỗi con, không có thì 0 |
| `REPLACE(s, old, new)` | Thay thế |
| `CONCAT(...)`, `CONCAT_WS(sep, ...)` | Nối chuỗi |

**Số học**

| Cú pháp | Công dụng |
| :--- | :--- |
| `ROUND(x, n)`, `CEIL(x)`, `FLOOR(x)`, `TRUNCATE(x, n)` | Làm tròn, cắt |
| `MOD(a, b)`, `ABS(x)`, `POWER(x, y)`, `SQRT(x)` | Phần dư, trị tuyệt đối, lũy thừa, căn |
| `FLOOR(a + RAND() * (b - a + 1))` | Số nguyên ngẫu nhiên từ `a` tới `b` |

**Tập hợp và truy vấn con**

| Cú pháp | Công dụng |
| :--- | :--- |
| `A UNION B`, `A UNION ALL B` | Hợp, loại trùng hoặc giữ trùng |
| `A INTERSECT B` | Giao (MySQL 8.0.31+) |
| `A EXCEPT B` | Có trong A, không có trong B (MySQL 8.0.31+) |
| `x > ANY (SELECT ...)` | Đúng với ít nhất một giá trị |
| `x > ALL (SELECT ...)` | Đúng với mọi giá trị |
| `EXISTS (SELECT 1 ...)`, `NOT EXISTS (...)` | Có dòng, không có dòng nào |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - `CASE` xét **từ trên xuống, dừng ở điều kiện đúng đầu tiên**, thiếu `ELSE` thì ra `NULL`. `IF` cho một điều kiện. `IFNULL` thay `NULL`, `NULLIF(b, 0)` tránh chia cho 0.
> - Hàm vô hướng cho **mỗi dòng một kết quả**, hàm gộp cho **nhiều dòng một kết quả**.
> - `NOW()` có ngày và giờ, `CURDATE()` chỉ có ngày. `TIMESTAMPDIFF` đếm **đơn vị trọn vẹn**, là cách tính tuổi đúng. Cộng ngày dùng `INTERVAL n DAY`.
> - `DATE_FORMAT` trả về **chuỗi**, chỉ để hiển thị. `%m` là tháng, `%i` là phút.
> - Vị trí chuỗi trong SQL **bắt đầu từ 1**. Tiếng Việt dùng **`CHAR_LENGTH`**, không dùng `LENGTH`. `CONCAT` gặp `NULL` ra `NULL`, `CONCAT_WS` bỏ qua `NULL`.
> - `CEIL` về phía số lớn hơn, `FLOOR` về phía số nhỏ hơn, kể cả số âm. `RAND()` nằm trong khoảng từ 0 tới dưới 1.
> - Trong `WHERE`, để **cột đứng một mình** thì mới dùng được chỉ mục.
> - `UNION` loại trùng, **`UNION ALL` giữ trùng và nhanh hơn**. `INTERSECT` lấy phần chung, `EXCEPT` lấy phần chỉ có ở A và **thứ tự quan trọng**. Hai vế phải cùng số cột.
> - `> ANY` là lớn hơn **số nhỏ nhất**, `> ALL` là lớn hơn **số lớn nhất**. `= ANY` là `IN`, `<> ALL` là `NOT IN`.
> - `EXISTS` đúng khi truy vấn con **có ít nhất một dòng**. Dạng phủ định ưu tiên **`NOT EXISTS`** vì `NOT IN` sai khi có `NULL`.
> - Câu hỏi có chữ "**chỉ**" thì `WHERE` một mình không đủ, dùng `EXCEPT`, `GROUP BY ... HAVING` hoặc `NOT EXISTS`.

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.
>
> Các ví dụ trong bài đã thêm và sửa dữ liệu, nên hãy chạy lại script ở [mục 1](#1-chuẩn-bị-dữ-liệu) trước khi làm để kết quả giống lời giải.

### 13.1. Dễ: Đoán kết quả của các hàm

Viết ra giá trị của từng cột trước khi mở lời giải:

```sql
SELECT ROUND(2.567, 1) AS a,
       FLOOR(-2.1) AS b,
       LEFT('Database', 4) AS c,
       CONCAT('Hi ', NULL) AS d,
       CONCAT_WS('-', 'x', NULL, 'y') AS e,
       IFNULL(NULL, 0) AS f,
       DATEDIFF('2025-03-10', '2025-03-01') AS g;
```

<details>
<summary><b>Gợi ý</b></summary>

`FLOOR` luôn đi **xuống**, kể cả với số âm. `CONCAT` gặp một `NULL` là cả chuỗi thành `NULL`, còn `CONCAT_WS` thì bỏ qua.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
+-----+----+------+------+-----+---+---+
| a   | b  | c    | d    | e   | f | g |
+-----+----+------+------+-----+---+---+
| 2.6 | -3 | Data | NULL | x-y | 0 | 9 |
+-----+----+------+------+-----+---+---+
1 row in set
```

Cột `b` là -3, không phải -2: trên trục số, "xuống" từ -2.1 là đi về phía bên trái.

</details>

### 13.2. Vừa: Phiếu nhân sự

Từ bảng `employees`, in tên, tuổi nghề tính tròn năm **tới ngày 2025-03-15**, thu nhập (lương cộng thưởng, thiếu thì coi là 0), và cột `level`: từ 25 triệu là `Senior`, từ 15 triệu là `Middle`, còn lại là `Junior`. Người chưa có ngày vào làm thì ghi `Not started`.

<details>
<summary><b>Gợi ý</b></summary>

`TIMESTAMPDIFF(YEAR, hire_date, '2025-03-15')` tính số năm tròn. Trong `CASE`, đặt trường hợp `hire_date IS NULL` lên **đầu tiên**.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
SELECT name,
       TIMESTAMPDIFF(YEAR, hire_date, '2025-03-15') AS years_worked,
       IFNULL(salary, 0) + IFNULL(bonus, 0) AS income,
       CASE
           WHEN hire_date IS NULL THEN 'Not started'
           WHEN salary >= 25000000 THEN 'Senior'
           WHEN salary >= 15000000 THEN 'Middle'
           ELSE 'Junior'
       END AS level
FROM employees;
```

**Kết quả:**

```text
+-----------------+--------------+-------------+-------------+
| name            | years_worked | income      | level       |
+-----------------+--------------+-------------+-------------+
| Nguyễn Văn An   |           12 | 35000000.00 | Senior      |
| Trần Thị Bình   |           10 | 27500000.00 | Senior      |
| Lê Minh Cường   |            6 | 22000000.00 | Middle      |
| Phạm Thanh Dung |            5 | 20000000.00 | Middle      |
| Hoàng Ngọc Em   |            4 | 17000000.00 | Middle      |
| Vũ Thị Phương   |            1 | 13000000.00 | Junior      |
| Đỗ Minh Quân    |            0 | 10000000.00 | Junior      |
| Ngô Lan Hương   | NULL         |        0.00 | Not started |
+-----------------+--------------+-------------+-------------+
8 rows in set
```

So dòng của Dung (vào làm 2020-03-15) với dòng của Em (2020-03-16): chỉ lệch một ngày mà người 5 năm, người 4 năm, vì `TIMESTAMPDIFF` chỉ tính năm **đã tròn**. Quên `IFNULL` ở cột thu nhập thì Em và Hương ra `NULL`.

</details>

### 13.3. Khó: Khách chưa từng mua hàng

Dùng CSDL `shop`, viết:

1. Khách hàng **chưa có đơn nào**, bằng `NOT EXISTS`.
2. Các quốc gia có **cả** khách hàng lẫn nhà cung cấp.
3. Giảng viên lương cao hơn **mọi** giảng viên khoa Biology.

<details>
<summary><b>Gợi ý</b></summary>

Câu 1: với mỗi khách, hỏi "có tồn tại đơn nào của khách này không?". Câu 2: bảng nào cũng nhìn được bằng `EXISTS`, hoặc dùng `INTERSECT` nếu MySQL từ 8.0.31. Câu 3: `> ALL (...)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
SELECT customer_name FROM customers AS c
WHERE NOT EXISTS (SELECT 1 FROM sales_order AS o WHERE o.customer_id = c.customer_id);
```

**Kết quả:**

```text
+---------------+
| customer_name |
+---------------+
| David Co      |
+---------------+
1 row in set
```

```sql
SELECT DISTINCT country FROM customers AS c
WHERE EXISTS (SELECT 1 FROM suppliers AS s WHERE s.country = c.country);
```

**Kết quả:**

```text
+---------+
| country |
+---------+
| USA     |
| UK      |
+---------+
2 rows in set
```

```sql
SELECT name, dept_name, salary FROM instructor
WHERE salary > ALL (SELECT salary FROM instructor WHERE dept_name = 'Biology');
```

**Kết quả:**

```text
+--------------+-----------+--------+
| name         | dept_name | salary |
+--------------+-----------+--------+
| Le Van C     | Physics   |    700 |
| Do Van E     | Physics   |    650 |
| Nguyen Van G | Math      |    800 |
+--------------+-----------+--------+
3 rows in set
```

Quên điều kiện `o.customer_id = c.customer_id` ở câu 1 thì câu hỏi trở thành "trong bảng có đơn nào không?". Câu trả lời luôn là có, nên kết quả rỗng, mà MySQL không báo lỗi gì.

</details>

---

## 14. Câu hỏi ôn tập

> Tự trả lời trước rồi bấm vào từng câu để xem đáp án.

### Điều kiện rẽ nhánh

<details>
<summary><b>Câu 1:</b> <code>CASE</code> hoạt động thế nào? Không điều kiện nào đúng và cũng không có <code>ELSE</code> thì trả về gì?</summary>

`CASE` xét các điều kiện từ trên xuống và trả về giá trị của điều kiện đúng đầu tiên, sau đó dừng, không xét tiếp. Không điều kiện nào đúng thì trả về giá trị ở `ELSE`. Không có `ELSE` thì trả về `NULL`.

</details>

<details>
<summary><b>Câu 2:</b> Câu sau sai ở đâu: <code>CASE WHEN score &gt;= 5 THEN 'Đạt' WHEN score &gt;= 8 THEN 'Giỏi' ELSE 'Trượt' END</code>?</summary>

Sai thứ tự. Điểm 9 thỏa `>= 5` ngay ở nhánh đầu nên ra `Đạt`, nhánh `Giỏi` không bao giờ được chạy tới. Phải đặt điều kiện hẹp hơn trước: `WHEN score >= 8 THEN 'Giỏi' WHEN score >= 5 THEN 'Đạt'`.

</details>

<details>
<summary><b>Câu 3:</b> Khi nào dùng <code>CASE</code>, khi nào dùng <code>IF</code>? Cái nào chạy được trên nhiều hệ quản trị hơn?</summary>

Dùng `IF` khi chỉ có một điều kiện và hai kết quả, dùng `CASE` khi có nhiều điều kiện. `CASE` thuộc chuẩn SQL nên chạy được ở mọi hệ quản trị, còn hàm `IF(...)` là của MySQL.

</details>

<details>
<summary><b>Câu 4:</b> <code>IFNULL</code> và <code>NULLIF</code> khác nhau thế nào?</summary>

Hai hàm làm việc ngược nhau. `IFNULL(a, b)` biến `NULL` thành giá trị khác: trả về `b` nếu `a` là `NULL`. `NULLIF(a, b)` biến một giá trị thành `NULL`: trả về `NULL` nếu `a` bằng `b`, ngược lại trả về `a`.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao viết <code>salary / NULLIF(bonus, 0)</code> thay vì <code>salary / bonus</code>?</summary>

Để tránh chia cho 0. Khi `bonus` bằng 0, `NULLIF` biến nó thành `NULL` và phép chia ra `NULL`. Trong MySQL, `SELECT` chia cho 0 đã ra `NULL` kèm cảnh báo, nhưng `INSERT`, `UPDATE` và nhiều hệ quản trị khác sẽ báo lỗi, nên viết `NULLIF` vẫn an toàn hơn.

</details>

<details>
<summary><b>Câu 6:</b> Viết một câu đếm số nhân viên lương từ 20 triệu trở lên và số nhân viên lương dưới 20 triệu, ra trên cùng một dòng.</summary>

```sql
SELECT SUM(CASE WHEN salary >= 20000000 THEN 1 ELSE 0 END) AS high_salary,
       SUM(CASE WHEN salary < 20000000 THEN 1 ELSE 0 END) AS low_salary
FROM employees;
```

Mỗi dòng góp 1 nếu thuộc nhóm và 0 nếu không, `SUM` cộng lại thành số lượng. Người có lương `NULL` không thuộc nhóm nào.

</details>

### Hàm ngày giờ

<details>
<summary><b>Câu 7:</b> Hàm vô hướng khác hàm gộp thế nào?</summary>

Hàm vô hướng (như `UPPER`, `YEAR`) tính trên từng dòng, mỗi dòng cho một kết quả, dùng được trong `WHERE`. Hàm gộp (như `SUM`, `COUNT`) tính trên nhiều dòng và cho một kết quả, không dùng được trong `WHERE`.

</details>

<details>
<summary><b>Câu 8:</b> Hôm nay là 15/03/2025. <code>TIMESTAMPDIFF(YEAR, '2020-03-16', CURDATE())</code> ra bao nhiêu? Vì sao?</summary>

Ra `4`. Hàm chỉ đếm số năm trọn vẹn. Phải tới 16/03/2025 mới đủ 5 năm, hôm nay còn thiếu một ngày nên mới được 4 năm.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao không nên tính tuổi bằng <code>YEAR(CURDATE()) - YEAR(birth_date)</code>?</summary>

Vì cách này chỉ trừ hai con số năm, không xét đã tới sinh nhật hay chưa. Người sinh 30/12/1999, tính vào 15/03/2025, phép trừ ra 26 nhưng thực tế mới 25 tuổi. Cách đúng là `TIMESTAMPDIFF(YEAR, birth_date, CURDATE())`.

</details>

<details>
<summary><b>Câu 10:</b> Viết câu hiển thị ngày đặt hàng theo dạng <code>15/03/2025 08:30</code>. Vì sao không nên sắp xếp theo cột vừa định dạng?</summary>

`DATE_FORMAT(order_date, '%d/%m/%Y %H:%i')`, chú ý `%i` là phút còn `%m` là tháng. Kết quả là chuỗi nên khi sắp xếp sẽ so từng ký tự từ trái qua, ngày 10/02 đứng trước ngày 28/01. Phải sắp xếp theo cột gốc `order_date`.

</details>

<details>
<summary><b>Câu 11:</b> Cột <code>order_date</code> kiểu <code>DATETIME</code> có chỉ mục. Vì sao <code>WHERE DATE(order_date) = '2025-03-15'</code> chậm trên bảng lớn? Viết lại thế nào?</summary>

Chỉ mục sắp theo giá trị của `order_date`, không theo `DATE(order_date)`, nên MySQL phải tính hàm cho từng dòng thay vì tra chỉ mục. Viết lại để cột đứng một mình: `WHERE order_date >= '2025-03-15' AND order_date < '2025-03-16'`.

</details>

### Hàm chuỗi và hàm số học

<details>
<summary><b>Câu 12:</b> <code>LENGTH</code> và <code>CHAR_LENGTH</code> khác nhau thế nào? <code>'Bình'</code> cho kết quả gì với mỗi hàm?</summary>

`LENGTH` đếm byte, `CHAR_LENGTH` đếm ký tự. Với `'Bình'` trong `utf8mb4`, `CHAR_LENGTH` ra 4, còn `LENGTH` ra 5 vì chữ `ì` chiếm 2 byte. Dữ liệu tiếng Việt nên dùng `CHAR_LENGTH`.

</details>

<details>
<summary><b>Câu 13:</b> <code>SUBSTRING('Hello', 2, 3)</code> ra gì? Viết tương đương trong Java thế nào?</summary>

Ra `ell`: bắt đầu từ ký tự thứ 2, lấy 3 ký tự. Trong Java là `"Hello".substring(1, 4)`, vì Java đánh số từ 0 và tham số thứ hai là vị trí kết thúc (không lấy ký tự tại đó).

</details>

<details>
<summary><b>Câu 14:</b> Vì sao <code>CONCAT(first_name, ' ', last_name)</code> có thể ra <code>NULL</code>? Sửa thế nào?</summary>

Vì `CONCAT` gặp một tham số `NULL` là cả kết quả thành `NULL`. Sửa bằng `CONCAT_WS(' ', first_name, last_name)`, hàm này bỏ qua `NULL` và tự chèn dấu cách ở giữa.

</details>

<details>
<summary><b>Câu 15:</b> Làm sao lấy phần tên miền từ email <code>john.doe@example.com</code>?</summary>

`SUBSTRING_INDEX(email, '@', -1)` ra `example.com`. Số âm nghĩa là đếm từ bên phải và lấy phần bên phải ký tự phân tách. Dùng `1` thay cho `-1` thì được tên đăng nhập `john.doe`.

</details>

<details>
<summary><b>Câu 16:</b> Làm sao lấy tên (từ cuối cùng) của họ tên <code>Nguyễn Văn An</code> để sắp xếp danh sách theo tên?</summary>

`SUBSTRING_INDEX(name, ' ', -1)` ra `An`. Sắp xếp danh sách: `ORDER BY SUBSTRING_INDEX(name, ' ', -1)`.

</details>

<details>
<summary><b>Câu 17:</b> Bảng có 7 sản phẩm, mỗi trang hiện 3 sản phẩm. Dùng hàm nào để tính số trang?</summary>

Dùng `CEIL(7 / 3)` ra 3 trang. `7 / 3` khoảng 2,33, nếu dùng `ROUND` hoặc `FLOOR` thì ra 2 trang và sản phẩm thứ 7 không hiện ở đâu cả.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao kiểm tra số lẻ bằng <code>MOD(n, 2) = 1</code> là chưa đủ?</summary>

Vì với số lẻ âm, `MOD(-3, 2)` ra `-1` chứ không phải `1`, nên bị bỏ sót. Viết `MOD(n, 2) <> 0` thì đúng cho cả số âm.

</details>

### Phép toán tập hợp

<details>
<summary><b>Câu 19:</b> <code>UNION</code> và <code>UNION ALL</code> khác nhau thế nào? Cái nào nhanh hơn, vì sao?</summary>

`UNION` loại dòng trùng, `UNION ALL` giữ tất cả. `UNION ALL` nhanh hơn vì không phải thực hiện bước tìm và bỏ dòng trùng. Khi biết chắc không có trùng, hoặc cần giữ trùng (như cộng tiền), nên dùng `UNION ALL`.

</details>

<details>
<summary><b>Câu 20:</b> Hai câu <code>SELECT</code> phải thỏa điều kiện gì để dùng được <code>UNION</code>? Tên cột của kết quả lấy từ đâu?</summary>

Phải có cùng số cột, và kiểu dữ liệu ở cùng vị trí nên tương thích. Khác số cột thì báo `ERROR 1222`. Các cột ghép theo vị trí, không theo tên, và tên cột của kết quả lấy từ câu `SELECT` đầu tiên.

</details>

<details>
<summary><b>Câu 21:</b> <code>UNION</code> khác <code>JOIN</code> thế nào?</summary>

`UNION` ghép theo chiều dọc, thêm dòng của câu thứ hai xuống dưới câu thứ nhất. `JOIN` ghép theo chiều ngang, thêm cột từ bảng khác dựa vào điều kiện nối.

</details>

<details>
<summary><b>Câu 22:</b> Khách hàng ở USA, UK, USA, Germany. Nhà cung cấp ở USA, USA, Japan, UK. Cho biết kết quả của <code>UNION</code>, <code>UNION ALL</code>, <code>INTERSECT</code>, <code>EXCEPT</code> (khách hàng trước).</summary>

- `UNION`: USA, UK, Germany, Japan (4 dòng).
- `UNION ALL`: đủ 8 dòng, kể cả trùng.
- `INTERSECT`: USA, UK.
- `EXCEPT`: Germany.

</details>

<details>
<summary><b>Câu 23:</b> MySQL bản cũ hơn 8.0.31 không có <code>INTERSECT</code> và <code>EXCEPT</code>. Thay thế thế nào?</summary>

`INTERSECT` thay bằng `SELECT DISTINCT ... WHERE cột IN (SELECT ...)` hoặc `INNER JOIN` kèm `DISTINCT`. `EXCEPT` thay bằng `SELECT DISTINCT ... WHERE NOT EXISTS (...)`. Nhớ `DISTINCT` vì hai phép toán này luôn loại dòng trùng.

</details>

### ANY, ALL, EXISTS

<details>
<summary><b>Câu 24:</b> <code>ANY</code> và <code>ALL</code> khác nhau thế nào? <code>SOME</code> là gì?</summary>

`ANY` đúng khi phép so sánh đúng với ít nhất một giá trị trong danh sách, `ALL` đúng khi phép so sánh đúng với mọi giá trị. `SOME` là tên gọi khác của `ANY`.

</details>

<details>
<summary><b>Câu 25:</b> Lương khoa Sinh học là 500, 550, 600. <code>salary &gt; ANY (...)</code> và <code>salary &gt; ALL (...)</code> tương đương với điều kiện nào?</summary>

`> ANY` tương đương lớn hơn số nhỏ nhất, tức là `salary > 500`. `> ALL` tương đương lớn hơn số lớn nhất, tức là `salary > 600`.

</details>

<details>
<summary><b>Câu 26:</b> Truy vấn con không trả về dòng nào thì <code>&gt; ALL</code> và <code>&gt; ANY</code> cho kết quả gì?</summary>

`> ALL` luôn đúng vì không có giá trị nào làm nó sai. `> ANY` luôn sai vì không có giá trị nào làm nó đúng. Còn `> (SELECT MAX(...))` ra `NULL` nên dòng bị loại.

</details>

<details>
<summary><b>Câu 27:</b> <code>EXISTS</code> trả về TRUE khi nào? Vì sao người ta hay viết <code>SELECT 1</code> bên trong?</summary>

Khi truy vấn con trả về ít nhất một dòng. `EXISTS` chỉ quan tâm có dòng hay không, không dùng giá trị của dòng, nên `SELECT 1` là đủ và thể hiện rõ ý định đó.

</details>

<details>
<summary><b>Câu 28:</b> Truy vấn con tương quan là gì? Chuyện gì xảy ra nếu quên điều kiện nối với bảng ngoài trong <code>EXISTS</code>?</summary>

Là truy vấn con có dùng cột của bảng ở câu truy vấn bên ngoài, về ý nghĩa thì được kiểm tra lại cho từng dòng bên ngoài. Quên điều kiện nối thì truy vấn con cho cùng một kết quả với mọi dòng, nên hoặc mọi dòng đều được chọn, hoặc không dòng nào được chọn.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao nên dùng <code>NOT EXISTS</code> thay cho <code>NOT IN</code>?</summary>

Vì nếu truy vấn con của `NOT IN` có một giá trị `NULL`, điều kiện không bao giờ là TRUE và kết quả luôn rỗng. `NOT EXISTS` chỉ xét có dòng khớp hay không nên không bị ảnh hưởng bởi `NULL`.

</details>

<details>
<summary><b>Câu 30:</b> Bảng <code>sales(product_id, supplier_id)</code>. Tìm sản phẩm <b>chỉ</b> do <code>S1</code> bán. Vì sao <code>WHERE supplier_id = 'S1'</code> chưa đủ?</summary>

`WHERE` xét từng dòng riêng lẻ nên chỉ biết sản phẩm có S1 bán, không biết còn ai khác bán hay không. Một cách đúng:

```sql
SELECT product_id FROM sales WHERE supplier_id = 'S1'
EXCEPT
SELECT product_id FROM sales WHERE supplier_id <> 'S1';
```

Hoặc `GROUP BY product_id HAVING COUNT(DISTINCT supplier_id) = 1 AND MAX(supplier_id) = 'S1'`, hoặc dùng `NOT EXISTS`.

</details>

> [!TIP]
> **Muốn đi sâu hơn:** luyện với nhóm LeetCode [rẽ nhánh theo điều kiện](../leetcode/conditional-expressions/0610-triangle-judgement.md), [xử lý chuỗi](../leetcode/string-functions/1484-group-sold-products-by-the-date.md) và [gộp nhiều kết quả](../leetcode/set-operations/1789-primary-department-for-each-employee.md).

---

| [« Bài 2: Thao tác và lọc dữ liệu](./02-data-manipulation.md) | [Về đầu trang](#bài-3-hàm-và-phép-toán-tập-hợp-functions-and-set-operations) | [Bài 4: Sắp xếp và gom nhóm dữ liệu »](./04-sorting-and-grouping.md) |
| :--- | :---: | ---: |
