# Bài 7: Chỉ mục (Indexes)

> **Database · SQL · Bài 7/16**
>
> Bài này nối tiếp [bài 6 về truy vấn con](./06-subqueries.md). **Index** là cách hiệu quả nhất để tăng tốc câu truy vấn, và cũng là chủ đề được hỏi nhiều nhất về database khi phỏng vấn backend. Bài đi từ cấu trúc bên trong (B+ tree, clustered, secondary) tới các loại index (composite, covering, prefix, functional, full-text, hash), rồi cách đọc `EXPLAIN` để biết index có được dùng hay không.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích index là gì, vì sao tìm trong 500.000 dòng chỉ cần đọc vài trang dữ liệu
- [x] Vẽ được B+ tree, hiểu vì sao khóa chính nên tăng dần chứ không nên ngẫu nhiên
- [x] Phân biệt clustered index và secondary index
- [x] Tạo composite index đúng thứ tự cột, áp dụng quy tắc **leftmost prefix**
- [x] Dùng covering index để bỏ qua bước đọc bảng gốc
- [x] Nhận ra các câu lệnh làm index "mất tác dụng" và viết lại cho đúng
- [x] Đọc `EXPLAIN` và biết khi nào **không** nên tạo index
- [x] Tối ưu phân trang với `OFFSET` lớn

**Bản đồ bài học:**

```mermaid
mindmap
  root((Index))
    Cấu trúc
      Trang dữ liệu 16 KB
      B+ tree
      Clustered
      Secondary
    Các loại
      Unique
      Prefix
      Composite
      Covering
      Functional
      Full-text
      Hash
      Partial
    Chọn index
      Selectivity
      Leftmost prefix
      EXPLAIN
    Cái giá
      Ghi chậm hơn
      Tốn dung lượng
    Ứng dụng
      Phân trang
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đừng học thuộc các loại index. Hãy nắm chắc **một ý duy nhất**: index là danh sách **đã được sắp xếp**. Hầu hết quy tắc trong bài (leftmost prefix, `LIKE 'abc%'`, không đặt hàm lên cột) đều suy ra được từ ý này.
> 2. Khi dạy, dùng ví dụ **danh bạ điện thoại** xếp theo họ rồi tới tên. Tìm người họ "Trần" thì nhanh, tìm người tên "An" thì phải đọc cả cuốn. Đó chính là leftmost prefix.
> 3. Script ở [mục 1](#1-chuẩn-bị-dữ-liệu) tạo 700.000 dòng để bạn **tự thấy** sự khác biệt. Bảng nhỏ vài dòng thì có index hay không cũng như nhau.
> 4. Các ví dụ tạo index rồi **xóa đi ở cuối mục** để không ảnh hưởng mục sau. Hãy chạy theo đúng thứ tự.

> [!NOTE]
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine **InnoDB**. Hai điều cần biết khi so với máy bạn:
> - **Thời gian** đo trên máy của người viết, dữ liệu đã nằm sẵn trong bộ nhớ. Số của bạn sẽ khác, hãy so sánh **tỷ lệ** giữa các cách.
> - Cột **`rows`** trong `EXPLAIN` là số **ước lượng**, mỗi lần chạy có thể lệch nhau. Để dễ đọc, tài liệu lược bớt vài cột của `EXPLAIN`.

> [!NOTE]
> **Kiến thức cần có trước:** [bài 5](./05-joins.md), [bài 6](./06-subqueries.md).
>
> **Cách làm theo:** chạy script dữ liệu ở [mục 1](#1-chuẩn-bị-dữ-liệu) **một lần** trước khi gõ các ví dụ. Khối lệnh nào có những tên chung chung như `table_name`, `column1`, `condition` thì đó là **khuôn mẫu cú pháp** để đọc, không phải để chạy.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuẩn bị dữ liệu](#1-chuẩn-bị-dữ-liệu)
2. [Index là gì?](#2-index-là-gì)
3. [B+ tree: cấu trúc bên trong index](#3-b-tree-cấu-trúc-bên-trong-index)
4. [Clustered index và secondary index](#4-clustered-index-và-secondary-index)
5. [Unique index và non-unique index](#5-unique-index-và-non-unique-index)
6. [Selectivity: index nào đáng tạo?](#6-selectivity-index-nào-đáng-tạo)
7. [Prefix index](#7-prefix-index)
8. [Composite index](#8-composite-index)
9. [Covering index](#9-covering-index)
10. [Functional index và những cách viết làm mất index](#10-functional-index-và-những-cách-viết-làm-mất-index)
11. [Full-text index](#11-full-text-index)
12. [Partial index](#12-partial-index)
13. [Index trùng lặp](#13-index-trùng-lặp)
14. [Hash index](#14-hash-index)
15. [Khi nào nên và không nên tạo index?](#15-khi-nào-nên-và-không-nên-tạo-index)
16. [Cập nhật thống kê và đọc EXPLAIN](#16-cập-nhật-thống-kê-và-đọc-explain)
17. [Phân trang tối ưu](#17-phân-trang-tối-ưu)
18. [Lỗi thường gặp](#18-lỗi-thường-gặp)
19. [Tổng hợp cú pháp](#19-tổng-hợp-cú-pháp)
20. [Tóm tắt nhanh](#20-tóm-tắt-nhanh)
21. [Bài tập thực hành](#21-bài-tập-thực-hành)
22. [Câu hỏi ôn tập](#22-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn cần tìm đoạn nói về "đa hình" trong một cuốn sách 500 trang. Cách một: lật từ trang 1, đọc lướt từng trang. Cách hai: mở **mục lục tra cứu ở cuối sách**, dò vần Đ, thấy ghi "đa hình: trang 312", lật thẳng tới đó.

Mục lục chỉ dày vài trang nhưng tiết kiệm cho bạn cả tiếng đồng hồ. Đổi lại, nó **tốn giấy**, và mỗi lần sách thêm nội dung thì mục lục cũng **phải in lại**.

**Index** trong cơ sở dữ liệu là mục lục đó. Bài này cho thấy cùng một câu hỏi trên 200.000 người, có mục lục và không có mục lục, chênh nhau hàng trăm lần.

![Tìm một chữ trong cuốn sách 500 trang: lật từng trang hoặc tra mục lục cuối sách](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/07-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Chỉ mục (index)** | Danh sách đã sắp xếp, giúp tìm nhanh | Mục lục tra cứu cuối sách |
| **Quét toàn bảng (full table scan)** | Đọc từ dòng đầu tới dòng cuối | Lật từng trang sách |
| **Trang (page)** | Khối dữ liệu 16 KB, MySQL đọc mỗi lần một khối | Một trang giấy |
| **B+ tree** | Cách tổ chức index theo nhiều tầng chỉ đường | Bảng chỉ dẫn: tầng nào, khu nào, kệ nào |
| **Clustered index** | Bản thân bảng, xếp theo khóa chính | Sách xếp trên kệ theo mã |
| **Secondary index** | Index phụ, chỉ ghi giá trị và khóa chính | Danh sách tên sách kèm mã |
| `EXPLAIN` | Hỏi MySQL "định chạy câu này thế nào?" | Xem trước đường đi trên bản đồ |
| **Selectivity (độ chọn lọc)** | Cột có nhiều giá trị khác nhau hay không | Số căn cước: cao. Giới tính: thấp |
| **Bộ tối ưu (optimizer)** | Phần của MySQL tự chọn cách chạy nhanh nhất | Ứng dụng chỉ đường |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4, 5, 15 | Hiểu index là gì, tạo khi nào |
| **Lần hai** | 3, 6, 8, 9, 10, 16 | Đọc `EXPLAIN`, đặt đúng thứ tự cột |
| **Khi ôn phỏng vấn** | 7, 11 đến 14, 17 | Các loại index đặc biệt, phân trang |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#21-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuẩn bị dữ liệu

Bài dùng một CSDL mới tên `index_demo`:

| Bảng | Số dòng | Dùng cho |
| :--- | ---: | :--- |
| `users` | 9 | Vẽ cây, đủ nhỏ để nhìn bằng mắt |
| `people` | 200.000 | Họ tên, email, ngày sinh, giới thiệu |
| `orders` | 500.000 | Đơn hàng từ 2018 đến 2024 của 5.000 khách |
| `articles` | 6 | Tìm kiếm toàn văn |

<details>
<summary><b>Bấm để mở script tạo CSDL <code>index_demo</code></b> (chép toàn bộ và chạy một lần, mất từ vài giây tới khoảng một phút)</summary>

```sql
DROP DATABASE IF EXISTS index_demo;
CREATE DATABASE index_demo CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE index_demo;
SET SESSION cte_max_recursion_depth = 1000000;

-- Bảng nhỏ 9 dòng, dùng để vẽ cây
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL
);

INSERT INTO users (id, name, email) VALUES
(1, 'Phillip', 'Phillip@example.com'),
(2, 'Aaron', 'Aaron@example.com'),
(3, 'Amelia', 'Amelia@example.com'),
(4, 'Jennifer', 'Jennifer@example.com'),
(5, 'Macy', 'Macy@example.com'),
(6, 'Simon', 'Simon@example.com'),
(7, 'Tyler', 'Tyler@example.com'),
(8, 'Suzanne', 'Suzanne@example.com'),
(9, 'Zoe', 'Zoe@example.com');

-- 200.000 người, họ tên và ngày sinh được sinh tự động
CREATE TABLE people (
    id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    full_name VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL,
    gender VARCHAR(10) NOT NULL,
    birthday DATE NOT NULL,
    bio VARCHAR(200) NOT NULL
);

INSERT INTO people (first_name, last_name, full_name, email, gender, birthday, bio)
WITH RECURSIVE seq AS (
    SELECT 1 AS n UNION ALL SELECT n + 1 FROM seq WHERE n < 200000
), r AS (
    SELECT n, CRC32(CONCAT('a', n)) AS a, CRC32(CONCAT('b', n)) AS b,
           CRC32(CONCAT('c', n)) AS c, CRC32(CONCAT('d', n)) AS d
    FROM seq
)
SELECT
    CONCAT(ELT(a % 20 + 1, 'Aaron', 'Amelia', 'Anna', 'Brian', 'Carol', 'David', 'Emma', 'Frank',
        'Grace', 'Henry', 'Jennifer', 'John', 'Kevin', 'Laura', 'Macy', 'Oliver', 'Peter', 'Simon', 'Tyler', 'Zoe'),
        ELT(a DIV 20 % 10 + 1, '', 'a', 'el', 'son', 'ie', 'ton', 'ley', 'na', 'ric', 'mond')),
    CONCAT(ELT(b % 20 + 1, 'Smith', 'Jones', 'Brown', 'Taylor', 'Wilson', 'Davis', 'Clark', 'Hall',
        'Allen', 'Young', 'King', 'Wright', 'Scott', 'Green', 'Baker', 'Adams', 'Nelson', 'Hill', 'Moore', 'Lee'),
        ELT(b DIV 20 % 25 + 1, '', 'er', 'field', 'wood', 'man', 'ford', 'ham', 'by', 'well', 'stone',
        'worth', 'berg', 'dale', 'land', 'more', 'ridge', 'shaw', 'side', 'ton', 'ville', 'way', 'win', 'house', 'brook', 'lock')),
    CONCAT(ELT(LEAST(c % 100 DIV 5 + 1, 20), 'Nguyễn', 'Nguyễn', 'Nguyễn', 'Nguyễn', 'Nguyễn', 'Nguyễn', 'Nguyễn', 'Nguyễn',
        'Trần', 'Trần', 'Lê', 'Lê', 'Phạm', 'Phạm', 'Hoàng', 'Phan', 'Vũ', 'Đặng', 'Bùi', 'Đỗ'), ' ',
        ELT(c DIV 100 % 10 + 1, 'Văn', 'Thị', 'Minh', 'Thanh', 'Ngọc', 'Quang', 'Hồng', 'Đức', 'Thu', 'Hoài'), ' ',
        ELT(c DIV 1000 % 20 + 1, 'An', 'Bình', 'Cường', 'Dung', 'Em', 'Giang', 'Hà', 'Hùng', 'Khoa', 'Lan',
        'Linh', 'Mai', 'Nam', 'Oanh', 'Phương', 'Quân', 'Sơn', 'Tâm', 'Tuấn', 'Yến')),
    CONCAT('user', n, '@example.com'),
    IF(d % 2 = 0, 'male', 'female'),
    DATE_ADD('1960-01-01', INTERVAL d % 16000 DAY),
    CONCAT(ELT(a DIV 7 % 8 + 1, 'I love music', 'I write java code', 'I work with python', 'I enjoy travel',
        'I study database systems', 'I like cooking', 'I play rock guitar', 'I care about the environment'), ' and ',
        ELT(b DIV 7 % 8 + 1, 'read books every night', 'run in the morning', 'watch old movies', 'teach my children',
        'build small robots', 'grow vegetables', 'take photos of birds', 'learn new languages'), IF(n % 5000 = 0, ' plus something rare', ''))
FROM r;

-- 500.000 đơn hàng, từ 2018 đến 2024
CREATE TABLE orders (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    status VARCHAR(20) NOT NULL,
    order_date DATETIME NOT NULL,
    amount INT NOT NULL,
    ship_address VARCHAR(200) NOT NULL
);

INSERT INTO orders (user_id, status, order_date, amount, ship_address)
WITH RECURSIVE seq AS (
    SELECT 1 AS n UNION ALL SELECT n + 1 FROM seq WHERE n < 500000
)
SELECT CRC32(CONCAT('u', n)) % 5000 + 1,
       ELT(CRC32(CONCAT('s', n)) % 20 + 1, 'Đang giao', 'Đang xử lý', 'Đang xử lý', 'Đã hủy',
           'Hoàn thành', 'Hoàn thành', 'Hoàn thành', 'Hoàn thành', 'Hoàn thành', 'Hoàn thành', 'Hoàn thành', 'Hoàn thành',
           'Hoàn thành', 'Hoàn thành', 'Hoàn thành', 'Hoàn thành', 'Hoàn thành', 'Hoàn thành', 'Hoàn thành', 'Hoàn thành'),
       DATE_ADD('2018-01-01', INTERVAL CRC32(CONCAT('t', n)) % 220838400 SECOND),
       CRC32(CONCAT('m', n)) % 5000 + 10,
       CONCAT('Số ', n % 900 + 1, ' đường ', CRC32(CONCAT('p', n)) % 300 + 1, ', quận ', n % 12 + 1, ', Thành phố Hồ Chí Minh')
FROM seq;

-- Bài viết, dùng cho FULLTEXT
CREATE TABLE articles (
    id INT PRIMARY KEY,
    title VARCHAR(200),
    content TEXT
);

INSERT INTO articles (id, title, content) VALUES
(1, 'Database optimization tips', 'How to improve database performance with a good index'),
(2, 'Cloud database guide', 'Running a database in the cloud and its performance'),
(3, 'Cooking for beginners', 'Simple recipes for busy people'),
(4, 'Query optimization', 'Optimization of slow queries, performance tuning step by step'),
(5, 'Travel notes', 'A week in Da Lat with friends'),
(6, 'Database history', 'From files to the first relational database');

ANALYZE TABLE people, orders;
```

</details>

Script dùng `WITH RECURSIVE` để đếm từ 1 tới 500.000, và hàm băm `CRC32` để sinh dữ liệu trông ngẫu nhiên nhưng **ai chạy cũng ra giống nhau**. Bạn không cần hiểu hết script, chỉ cần chạy nó.

> [!NOTE]
> Muốn thấy index có tác dụng thì bảng phải **đủ lớn**. Vì vậy bài này sinh tự động hàng trăm nghìn dòng, thay vì vài dòng như các bài trước.

---

## 2. Index là gì?

### 2.1. Mục lục của cuốn sách

Muốn tìm chương "Đa hình" trong cuốn sách 500 trang, bạn có hai cách: lật từng trang từ đầu tới cuối, hoặc mở **mục lục**, tìm tên chương, đọc số trang rồi lật thẳng tới đó. **Index chính là mục lục của bảng.**

Index là một **cấu trúc dữ liệu riêng**, lưu bản sao của một phần dữ liệu trong bảng, gồm hai phần:

| Phần | Trong cuốn sách | Trong index |
| :--- | :--- | :--- |
| **Khóa** (key) | Tên chương | Giá trị của cột được đánh index |
| **Con trỏ** (pointer) | Số trang | Cho biết dòng đầy đủ nằm ở đâu |

Các khóa được **sắp xếp** (hoặc băm) để tìm nhanh.

### 2.2. Thấy tận mắt: tìm một email trong 200.000 người

Bảng `people` chưa có index ở cột `email`. Đặt **`EXPLAIN`** trước câu `SELECT` để xem MySQL **định làm gì** mà không chạy thật:

```sql
EXPLAIN SELECT * FROM people WHERE email = 'user150000@example.com';
```

**Kết quả:**

```text
+--------+------+---------------+------+---------+--------+-------------+
| table  | type | possible_keys | key  | key_len | rows   | Extra       |
+--------+------+---------------+------+---------+--------+-------------+
| people | ALL  | NULL          | NULL | NULL    | 198100 | Using where |
+--------+------+---------------+------+---------+--------+-------------+
```

`type: ALL` nghĩa là **quét toàn bộ bảng** (full table scan), ước lượng gần 200.000 dòng. Tạo index rồi xem lại:

```sql
CREATE UNIQUE INDEX idx_email ON people (email);

EXPLAIN SELECT * FROM people WHERE email = 'user150000@example.com';
```

**Kết quả:**

```text
+--------+-------+---------------+-----------+---------+------+-------+
| table  | type  | possible_keys | key       | key_len | rows | Extra |
+--------+-------+---------------+-----------+---------+------+-------+
| people | const | idx_email     | idx_email | 402     | 1    | NULL  |
+--------+-------+---------------+-----------+---------+------+-------+
```

`key: idx_email` cho biết index được dùng, `rows: 1` là chỉ cần đọc một dòng.

| | Không có index | Có index |
| :--- | ---: | ---: |
| Số dòng phải đọc | 200.000 | 1 |
| Thời gian đo được | **65,8 ms** | **0,14 ms** |

Nhanh hơn khoảng **470 lần**. Bảng càng lớn thì chênh lệch càng nhiều, vì quét bảng tăng theo số dòng còn tìm trong index gần như không đổi.

![Quét bảng đọc 200.000 dòng, dùng index chỉ đi vài bước](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/07-index-lookup.png)

```sql
DROP INDEX idx_email ON people;
```

### 2.3. Cách đọc EXPLAIN

`EXPLAIN` sẽ được dùng suốt bài, đây là các cột cần nhớ:

| Cột | Ý nghĩa |
| :--- | :--- |
| `type` | Cách truy cập bảng, xem bảng dưới |
| `possible_keys` | Các index **có thể** dùng |
| `key` | Index **thật sự** được chọn, `NULL` là không dùng index nào |
| `key_len` | Số **byte** của index được dùng, cho biết dùng tới cột thứ mấy của composite index |
| `rows` | **Ước lượng** số dòng phải đọc |
| `Extra` | Thông tin thêm, rất quan trọng |

Giá trị của `type`, từ **tốt tới xấu**:

| `type` | Ý nghĩa |
| :--- | :--- |
| `const` | Tìm theo khóa chính hoặc unique index, tối đa một dòng |
| `eq_ref` | Khi `JOIN`, mỗi dòng bảng trước khớp đúng một dòng qua khóa chính |
| `ref` | Tìm bằng index thường với phép `=`, có thể ra nhiều dòng |
| `range` | Quét một **đoạn** của index: `>`, `<`, `BETWEEN`, `IN`, `LIKE 'abc%'` |
| `index` | Quét **toàn bộ index** |
| `ALL` | Quét **toàn bộ bảng**, cần xem lại nếu bảng lớn |

Các giá trị hay gặp của `Extra`:

| `Extra` | Ý nghĩa |
| :--- | :--- |
| `Using index` | **Tốt.** Chỉ cần đọc index, không phải đọc bảng ([covering index](#9-covering-index)) |
| `Using index condition` | Lọc bớt ngay trên index trước khi đọc bảng |
| `Using where` | Phải lọc thêm sau khi đọc dòng |
| `Using filesort` | Phải tự sắp xếp, index không giúp được phần `ORDER BY` |
| `Using temporary` | Phải tạo bảng tạm, hay gặp với `GROUP BY` |

### 2.4. Index không miễn phí

Index giúp **đọc** nhanh hơn, đổi lại:

- **Ghi chậm hơn:** mỗi lần `INSERT`, `DELETE`, hay `UPDATE` cột có index, MySQL phải sửa cả bảng lẫn index.
- **Tốn dung lượng:** index là bản sao dữ liệu.

Vì vậy không phải cứ nhiều index là tốt. Con số cụ thể ở [mục 15](#15-khi-nào-nên-và-không-nên-tạo-index).

---

## 3. B+ tree: cấu trúc bên trong index

### 3.1. Dữ liệu trên đĩa được đọc theo trang

Đĩa chậm hơn bộ nhớ RAM rất nhiều lần. Vì vậy MySQL không đọc từng dòng mà đọc từng **trang** (page), mỗi trang của InnoDB rộng **16 KB**, chứa được nhiều dòng. Bảng `orders` 500.000 dòng chiếm khoảng 3.600 trang, mỗi trang hơn 130 dòng.

Chi phí của một câu truy vấn vì thế gần như tính bằng **số trang phải đọc**. Mục tiêu của index là giảm con số này.

### 3.2. Vì sao là B+ tree?

Cây nhị phân tìm kiếm mà bạn học ở môn cấu trúc dữ liệu có **2 nhánh** mỗi nút. Với 500.000 dòng, cây cao khoảng 19 tầng, mỗi tầng có thể là một lần đọc đĩa. B+ tree cho **mỗi nút là một trang 16 KB** với khoảng **1.000 nhánh**, nên cây rất thấp:

| Số tầng | Chứa được khoảng (khóa kiểu `INT`) |
| :---: | ---: |
| 1 | hơn 100 dòng |
| 2 | hơn 100.000 dòng |
| 3 | hơn 100 triệu dòng |

Bảng `orders` với 500.000 dòng có cây khóa chính cao đúng **3 tầng**. Tìm bất kỳ đơn hàng nào theo `id` chỉ cần đọc **3 trang**.

![B+ tree của 9 người dùng theo id, đường đi tới id 8 là Suzanne](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/07-bplus-tree.png)

**Tìm `id = 8`:** ở nút gốc `[4 | 7]`, 8 lớn hơn 7 nên đi nhánh phải, tới nút lá `[7, 8, 9]`, tìm thấy 8. Hai bước cho 9 dòng.

**Đặc điểm của B+ tree:**

- **Dữ liệu chỉ nằm ở nút lá.** Nút phía trên chỉ chứa khóa để chỉ đường, nhờ vậy chứa được rất nhiều nhánh.
- **Các nút lá nối với nhau** như danh sách liên kết. Tìm khoảng `id BETWEEN 5 AND 8` chỉ cần tìm 5, rồi đi ngang tới 8.
- **Mọi nút lá cùng độ sâu**, nên tìm giá trị nào cũng tốn số bước như nhau.
- Cây **tự cân bằng** khi thêm, xóa. Tìm kiếm có độ phức tạp **O(log n)**.

### 3.3. Thêm dữ liệu và tách nút

Khi thêm vào một nút đã đầy, nút đó phải **tách làm hai** (page split), và đẩy một khóa lên nút cha. Trong các hình dưới, mỗi nút chứa tối đa 3 khóa.

![Tách nút lá khi thêm 40, và tách lan lên nút cha khi thêm 35](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/07-bplus-split.png)

**Ví dụ 1:** nút lá `[10, 20, 30]` đã đầy, thêm 40 thì tách thành `[10, 20]` và `[30, 40]`. Khóa 30 được đưa lên làm nút cha.

**Ví dụ 2:** thêm 35 vào nút lá `[30, 40, 50]` đã đầy. Nút lá tách thành `[30, 35]` và `[40, 50]`, cần đưa 40 lên cha. Nhưng cha `[10, 20, 30]` **cũng đầy**, nên cha tiếp tục tách, đưa 20 lên thành **gốc mới**. Cây cao thêm một tầng.

> [!NOTE]
> Khóa ở nút trong là **biển chỉ đường**: nhánh bên phải khóa chứa các giá trị **lớn hơn hoặc bằng** khóa đó. Ví dụ nút lá cuối là `[40, 50]` thì khóa chỉ đường tới nó phải là 40. Nếu ghi 35, khi tìm chính số 35 cây sẽ dẫn nhầm sang nút `[40, 50]` và kết luận là không có.

### 3.4. Khóa tăng dần và khóa ngẫu nhiên

Đây là lý do của một câu hỏi phỏng vấn hay gặp: **vì sao không nên dùng UUID v4 làm khóa chính?**

- **Khóa tăng dần** (`AUTO_INCREMENT`): dòng mới luôn vào **cuối cây**. Trang cuối đầy thì mở trang mới, các trang trước không bị đụng tới và luôn **đầy đặn**.
- **Khóa ngẫu nhiên** (UUID v4): dòng mới rơi vào **giữa cây**, trúng trang đã đầy thì phải tách. Các trang sau khi tách chỉ còn đầy một phần, bảng phình to, và phải ghi rải rác khắp nơi.

Thử thêm 300.000 dòng giống hệt nhau, chỉ khác kiểu khóa chính:

| Khóa chính | Thời gian thêm | Dung lượng bảng |
| :--- | ---: | ---: |
| `BIGINT AUTO_INCREMENT` | **1,1 giây** | **28,6 MB** |
| UUID **tăng dần** theo thời gian (kiểu v7), lưu `BINARY(16)` | 1,5 giây | 30,6 MB |
| UUID v4 ngẫu nhiên, lưu `BINARY(16)` | 1,9 giây | 48,6 MB |
| UUID v4 ngẫu nhiên, lưu `CHAR(36)` | 3,1 giây | 59,8 MB |

![Khóa tăng dần lấp đầy từng trang, khóa ngẫu nhiên làm các trang bị thưa và bảng phình to](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/07-index-uuid.png)

Hai dòng giữa cùng kiểu `BINARY(16)`, chỉ khác thứ tự: ngẫu nhiên tốn hơn **khoảng 60% dung lượng**. Khi bảng lớn hơn bộ nhớ RAM, chênh lệch thời gian còn tăng mạnh hơn nữa.

> [!TIP]
> Nếu cần mã không đoán được để đưa lên URL, có thể giữ khóa chính `AUTO_INCREMENT` và thêm một cột UUID riêng có unique index. Nếu cần sinh mã từ nhiều máy, dùng **UUID v7** hoặc **ULID**, là loại có phần đầu tăng theo thời gian.

> [!NOTE]
> Với vài dòng thì gần như không thấy khác biệt giữa khóa tăng dần và khóa ngẫu nhiên, vì cây chỉ có vài nút. Phải thử với nhiều dòng như bảng trên mới thấy rõ.

---

## 4. Clustered index và secondary index

### 4.1. Clustered index: chính là bảng

Trong InnoDB, **bản thân bảng được lưu dưới dạng một B+ tree** sắp theo khóa chính. Nút lá chứa **toàn bộ các cột** của dòng. Cây này gọi là **clustered index**.

- Mỗi bảng có **đúng một** clustered index, vì dữ liệu chỉ có thể sắp theo một thứ tự.
- Tìm theo khóa chính là **nhanh nhất**: tới được nút lá là có ngay mọi cột.
- Ứng dụng web chủ yếu lấy dữ liệu theo id (xem user, xem đơn hàng) nên rất hợp với cách lưu này.

**Không khai báo khóa chính thì sao?** InnoDB chọn unique index đầu tiên có mọi cột `NOT NULL`. Không có nốt thì tự tạo một khóa ẩn mà bạn không dùng được. Vì vậy luôn nên **khai báo khóa chính**.

### 4.2. Secondary index: index phụ trỏ về khóa chính

Mọi index khác đều là **secondary index**, còn gọi là non-clustered index. Nút lá của nó chỉ chứa **giá trị cột được đánh index** và **giá trị khóa chính** của dòng tương ứng.

```sql
CREATE INDEX idx_name ON users (name);

SELECT * FROM users WHERE name = 'Suzanne';
```

**Kết quả:**

```text
+----+---------+---------------------+
| id | name    | email               |
+----+---------+---------------------+
|  8 | Suzanne | Suzanne@example.com |
+----+---------+---------------------+
1 row in set
```

MySQL thực hiện câu này qua **hai lần tìm**:

![Tìm Suzanne trong index theo tên được id 8, rồi tìm id 8 trong clustered index để lấy cả dòng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/07-clustered-secondary.png)

1. Tìm `'Suzanne'` trong cây `idx_name`, được khóa chính `id = 8`.
2. Tìm `id = 8` trong clustered index để lấy đủ các cột. Bước này gọi là **tra ngược về bảng** (table lookup).

> [!NOTE]
> Hãy tự kiểm tra hình trên bằng dữ liệu ở mục 1: `Suzanne` là id 8, `Phillip` là id 1, `Simon` là id 6, `Macy` là id 5. Nút lá của secondary index chỉ giữ tên và id, muốn có email thì phải đi tiếp sang clustered index.

```sql
DROP INDEX idx_name ON users;
```

### 4.3. Hệ quả: khóa chính nên nhỏ gọn

Vì **mọi** secondary index đều chứa kèm khóa chính, khóa chính lớn sẽ làm phình **tất cả** index. Bảng có 5 secondary index, dùng `CHAR(36)` thay cho `INT` thì mỗi dòng tốn thêm 5 x 32 = 160 byte. Nên chọn `INT` (4 byte) hoặc `BIGINT` (8 byte).

### 4.4. Bốn bước khi dùng index

1. **Tìm trong index** các khóa thỏa điều kiện. Bước này nhanh.
2. **Tra từng dòng về bảng** để lấy các cột còn thiếu. Bước này **chậm nếu có nhiều dòng**, vì các dòng nằm rải rác ở nhiều trang.
3. **Lọc tiếp** các điều kiện không có trong index.
4. **Trả về** kết quả.

Gần như mọi kỹ thuật tối ưu trong bài đều nhằm giảm bớt việc ở **bước 2**: chọn index có ít dòng khớp (mục 6), thêm cột để lọc được ngay trong index (mục 8), hoặc bỏ hẳn bước 2 (mục 9).

### 4.5. So sánh

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,   -- clustered index
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    email VARCHAR(100),
    hire_date DATE
);

CREATE INDEX idx_last_name ON employees (last_name);    -- secondary index
CREATE UNIQUE INDEX idx_email ON employees (email);     -- secondary index, không cho trùng
```

| | Clustered index | Secondary index |
| :--- | :--- | :--- |
| Số lượng mỗi bảng | Đúng 1 | Nhiều |
| Nút lá chứa | **Toàn bộ** dòng | Cột index và khóa chính |
| Tạo bằng | Khai báo `PRIMARY KEY` | `CREATE INDEX` |
| Tìm và lấy cả dòng | Nhanh hơn, một lần tìm | Chậm hơn, phải tra ngược về bảng |
| Khi sửa giá trị khóa | Tốn kém, phải dời cả dòng và sửa mọi secondary index | Chỉ sửa cây đó |
| Cho phép `NULL`, trùng | Không | Có (trừ unique không cho trùng) |

```sql
DROP TABLE employees;
```

---

## 5. Unique index và non-unique index

| | Unique index | Non-unique index |
| :--- | :--- | :--- |
| Giá trị trùng | **Không cho phép** | Cho phép |
| Dùng cho | Email, tên đăng nhập, số điện thoại | Trạng thái, mã khách hàng, ngày đặt |
| Mục đích | Bảo đảm dữ liệu đúng **và** tìm nhanh | Tìm nhanh |
| `EXPLAIN` khi tìm bằng `=` | `const`, tối đa một dòng | `ref`, có thể nhiều dòng |

```sql
CREATE UNIQUE INDEX uq_email ON users (email);

INSERT INTO users (id, name, email) VALUES (10, 'Zoe Hai', 'Zoe@example.com');
```

```text
ERROR 1062 (23000): Duplicate entry 'Zoe@example.com' for key 'users.uq_email'
```

```sql
DROP INDEX uq_email ON users;
```

- `CREATE UNIQUE INDEX` và ràng buộc `UNIQUE` ở [bài 2, mục 2.3](./02-data-manipulation.md#23-unique) là **một**: MySQL thực hiện ràng buộc bằng chính unique index.
- Unique index cho phép **nhiều dòng `NULL`**.
- Kiểm tra trùng bằng code Java (`existsByEmail` rồi mới `save`) là **chưa đủ**: hai yêu cầu tới cùng lúc có thể cùng thấy "chưa có". Unique index mới là chốt chặn cuối cùng.

---

## 6. Selectivity: index nào đáng tạo?

### 6.1. Công thức

**Selectivity** (tính chọn lọc) cho biết các giá trị trong cột **khác nhau tới mức nào**:

```text
Selectivity = số giá trị khác nhau / tổng số dòng
```

Số giá trị khác nhau còn gọi là **cardinality**. Tính thử trên `people`:

```sql
SELECT COUNT(DISTINCT email) / COUNT(*) AS email,
       COUNT(DISTINCT birthday) / COUNT(*) AS birthday,
       COUNT(DISTINCT gender) / COUNT(*) AS gender
FROM people;
```

**Kết quả:**

```text
+--------+----------+--------+
| email  | birthday | gender |
+--------+----------+--------+
| 1.0000 |   0.0800 | 0.0000 |
+--------+----------+--------+
1 row in set
```

`email` bằng 1, mỗi giá trị chỉ có một dòng, tìm là ra ngay. `gender` gần bằng 0, mỗi giá trị khớp với **một nửa bảng**. Selectivity càng cao thì index càng hữu ích.

### 6.2. Vì sao selectivity thấp thì index không giúp được?

Có index ở `gender`, tìm `gender = 'male'` phải:

- tìm trong index được khoảng 100.000 khóa chính,
- rồi **tra ngược về bảng 100.000 lần**, mỗi lần nhảy tới một chỗ khác nhau (**random access**).

Trong khi quét bảng chỉ cần đọc tuần tự các trang từ đầu tới cuối (**sequential access**), mỗi trang được luôn cả trăm dòng. Đây là số đo khi tính `MAX(birthday)` của nam giới:

| Cách | Thời gian |
| :--- | ---: |
| Ép dùng index `gender` | 93 ms |
| Quét toàn bộ bảng | **37 ms** |

Dùng index lại **chậm hơn 2,5 lần**.

### 6.3. Ngưỡng nào thì nên dùng index?

Điều quyết định không phải selectivity của cột, mà là **câu truy vấn lấy ra bao nhiêu phần trăm số dòng**. Đo trên `orders`, tính tổng tiền của một phần khách hàng, có index ở `user_id`:

| Tỷ lệ số dòng lấy ra | Dùng index | Quét bảng | MySQL tự chọn |
| ---: | ---: | ---: | :--- |
| 1% | **7,5 ms** | 61 ms | Index |
| 5% | **31 ms** | 60 ms | Index |
| 10% | 64 ms | 63 ms | Index |
| 20% | 132 ms | **66 ms** | Quét bảng |
| 50% | 324 ms | **72 ms** | Quét bảng |
| 80% | 543 ms | **74 ms** | Quét bảng |

![Thời gian dùng index tăng theo tỷ lệ dòng lấy ra, vượt quét bảng ở khoảng 10%](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/07-index-selectivity.png)

Điểm hòa vốn ở đây khoảng **10%**. Con số này thay đổi theo dữ liệu và phần cứng, nhưng ý chính thì luôn đúng: lấy **ít** dòng thì index thắng, lấy **nhiều** dòng thì quét bảng thắng. Bộ phận **tối ưu truy vấn** (query optimizer) của MySQL ước lượng chi phí hai cách rồi tự chọn, nên thấy MySQL không dùng index thì **chưa chắc là lỗi**.

> [!WARNING]
> Bộ tối ưu chỉ **ước lượng** nên đôi khi chọn sai. Cột `status` có giá trị `'Hoàn thành'` chiếm 80% số đơn. Có index ở `status`, MySQL vẫn chọn index cho `status = 'Hoàn thành'` và mất 458 ms, trong khi quét bảng chỉ mất 98 ms. Khi nghi ngờ, hãy đo thử với `IGNORE INDEX (tên)` hoặc `FORCE INDEX (tên)`.

### 6.4. Cột selectivity thấp thì làm gì?

- **Dữ liệu lệch:** `status = 'Đang giao'` chỉ chiếm 5% số đơn, tìm giá trị **hiếm** này thì index vẫn có ích (32 ms so với 72 ms khi quét bảng).
- **Kết hợp vào composite index** với cột khác: `(user_id, status)`, xem [mục 8](#8-composite-index).
- **Partial index**, chỉ đánh index các dòng cần, xem [mục 12](#12-partial-index).
- **Chấp nhận quét bảng**, nếu bản chất câu truy vấn là lấy nhiều dữ liệu, ví dụ báo cáo.

Xem cardinality mà MySQL ước lượng cho từng index bằng `SHOW INDEX FROM tên_bảng;`, cột `Cardinality`.

---

## 7. Prefix index

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Chỉ đánh index phần đầu của chuỗi

![Ba câu giới thiệu có 12 ký tự đầu giống nhau, so sánh dung lượng, số dòng phải xem và thời gian giữa index đầy đủ và prefix 12 ký tự](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/07-prefix-index.png)

Cột chuỗi dài (`VARCHAR` trên 100, `TEXT`) làm index rất to. **Prefix index** chỉ lưu `N` ký tự đầu:

```sql
CREATE INDEX idx_name ON table_name (column_name(N));
```

Ví dụ prefix 10 ký tự của `john.smith@example.com` là `john.smith`. So sánh trên cột `bio` của `people`:

```sql
CREATE INDEX idx_bio_full ON people (bio);
CREATE INDEX idx_bio_12 ON people (bio(12));

EXPLAIN SELECT * FROM people FORCE INDEX (idx_bio_full)
WHERE bio = 'I enjoy travel and take photos of birds';

EXPLAIN SELECT * FROM people FORCE INDEX (idx_bio_12)
WHERE bio = 'I enjoy travel and take photos of birds';
```

**Kết quả:**

```text
+--------+------+---------------+--------------+---------+------+-------+
| table  | type | possible_keys | key          | key_len | rows | Extra |
+--------+------+---------------+--------------+---------+------+-------+
| people | ref  | idx_bio_full  | idx_bio_full | 802     | 2445 | NULL  |
+--------+------+---------------+--------------+---------+------+-------+
+--------+------+---------------+------------+---------+-------+-------------+
| table  | type | possible_keys | key        | key_len | rows  | Extra       |
+--------+------+---------------+------------+---------+-------+-------------+
| people | ref  | idx_bio_12    | idx_bio_12 | 50      | 28300 | Using where |
+--------+------+---------------+------------+---------+-------+-------------+
```

| | Index đầy đủ | Prefix 12 ký tự |
| :--- | ---: | ---: |
| Dung lượng index | 11,6 MB | **5,5 MB** |
| Số dòng phải kiểm tra (ước lượng) | **khoảng 2.000** | khoảng 28.000 |
| Thời gian | **5 ms** | 31 ms |

Prefix nhỏ hơn một nửa nhưng **chậm hơn**: nhiều người cùng có phần đầu `I enjoy trav` nên phải về bảng kiểm tra lại từng dòng (`Using where`). Đây là ví dụ chọn `N` **quá ngắn**.

```sql
DROP INDEX idx_bio_full ON people;
DROP INDEX idx_bio_12 ON people;
```

### 7.2. Chọn độ dài bao nhiêu?

Tăng dần `N` cho tới khi số giá trị khác nhau của phần đầu đạt ít nhất **80 đến 90%** so với toàn bộ cột. Với `first_name` (200 tên khác nhau):

```sql
SELECT COUNT(DISTINCT LEFT(first_name, 4)) / COUNT(DISTINCT first_name) AS left4,
       COUNT(DISTINCT LEFT(first_name, 5)) / COUNT(DISTINCT first_name) AS left5,
       COUNT(DISTINCT LEFT(first_name, 6)) / COUNT(DISTINCT first_name) AS left6,
       COUNT(DISTINCT LEFT(first_name, 7)) / COUNT(DISTINCT first_name) AS left7
FROM people;
```

**Kết quả:**

```text
+--------+--------+--------+--------+
| left4  | left5  | left6  | left7  |
+--------+--------+--------+--------+
| 0.1450 | 0.3250 | 0.8650 | 0.9550 |
+--------+--------+--------+--------+
1 row in set
```

`N = 6` đã đạt 86%, `N = 7` đạt 95%. Tăng thêm nữa lợi không đáng kể.

> [!NOTE]
> Có tài liệu chia cho `COUNT(*)`, tức là so với **tổng số dòng**. Cách đó cũng dùng được, nhưng phải tính thêm selectivity của **cả cột** để có mốc so sánh. Chia thẳng cho `COUNT(DISTINCT first_name)` thì ra ngay tỷ lệ so với index đầy đủ, đúng với nguyên tắc "80 đến 90%".

### 7.3. Có nên dùng prefix index cho họ tên tiếng Việt?

**Câu trả lời là không**, vì họ của người Việt trùng nhau rất nhiều và nằm ngay **ở đầu** chuỗi:

```sql
SELECT LEFT(full_name, 6) AS prefix, COUNT(*) AS total,
       ROUND(COUNT(*) / 200000 * 100, 1) AS percent
FROM people
GROUP BY prefix
ORDER BY total DESC
LIMIT 3;
```

**Kết quả:**

```text
+----------+-------+---------+
| prefix   | total | percent |
+----------+-------+---------+
| Nguyễn   | 80251 |    40.1 |
| Hoàng    |  9883 |     4.9 |
| Phạm T   |  5992 |     3.0 |
+----------+-------+---------+
3 rows in set
```

Riêng `Nguyễn` đã chiếm 40% bảng (dữ liệu mẫu được tạo gần với tỷ lệ thực tế). Phải lấy tới khoảng 12 ký tự mới đạt 90% so với cả cột, mà họ tên thường chỉ dài 10 tới 20 ký tự, nên gần như không tiết kiệm được gì. Hướng tốt hơn là **tách cột họ và cột tên**, rồi đánh index theo tên, là thứ người Việt hay tìm và cũng ít trùng hơn.

### 7.4. Hạn chế

- Không dùng được cho `ORDER BY`, `GROUP BY` vì index không có đủ giá trị để sắp xếp.
- Không thể làm [covering index](#9-covering-index).
- Email nhiều người trùng phần đầu (`user1...`, `user2...` cần tới 10 ký tự mới phân biệt được). Phải đo trên **dữ liệu thật**.
- Với `TEXT`, `BLOB` thì **bắt buộc** phải ghi độ dài, nếu không MySQL báo `ERROR 1170`.

---

## 8. Composite index

### 8.1. Index trên nhiều cột

**Composite index** (multi-column index) là **một** index gồm nhiều cột. Khóa được sắp theo cột thứ nhất, bằng nhau thì theo cột thứ hai, rồi cột thứ ba, đúng như `ORDER BY a, b, c`:

```sql
CREATE INDEX idx_multi ON people (first_name, last_name, birthday);
```

![Index sắp theo first_name rồi last_name rồi birthday, tìm theo first_name thì liền nhau, tìm theo last_name thì rải rác](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/07-composite-order.png)

Hãy nghĩ tới **danh bạ** xếp theo họ, rồi tên đệm, rồi tên. Tìm mọi người họ "Trần" thì họ nằm liền một chỗ. Tìm mọi người tên "An" thì họ nằm rải rác khắp cuốn danh bạ.

### 8.2. Quy tắc leftmost prefix

> [!IMPORTANT]
> 1. Index được dùng **từ trái sang phải** theo thứ tự khai báo, **không được bỏ qua** cột nào.
> 2. Việc thu hẹp phạm vi tìm **dừng lại ở điều kiện khoảng đầu tiên** (`>`, `<`, `BETWEEN`, `LIKE 'a%'`), các cột phía sau không giúp thu hẹp thêm.

Cột `key_len` cho biết index được dùng tới đâu. Cách tính: `VARCHAR(50)` với `utf8mb4` là 50 x 4 + 2 = **202** byte, `DATE` là **3** byte (cột cho phép `NULL` thì cộng thêm 1).

| Dùng tới cột | `key_len` |
| :--- | ---: |
| `first_name` | 202 |
| `first_name`, `last_name` | 404 |
| `first_name`, `last_name`, `birthday` | 407 |

**Trường hợp 1: đủ từ trái sang.** Lần lượt dùng một, hai, ba cột:

```sql
EXPLAIN SELECT * FROM people WHERE first_name = 'Aaron';
EXPLAIN SELECT * FROM people WHERE first_name = 'Aaron' AND last_name = 'Mooreford';
EXPLAIN SELECT * FROM people WHERE first_name = 'Aaron' AND last_name = 'Mooreford' AND birthday = '1961-01-22';
```

**Kết quả:**

```text
+--------+------+---------------+-----------+---------+------+-------+
| table  | type | possible_keys | key       | key_len | rows | Extra |
+--------+------+---------------+-----------+---------+------+-------+
| people | ref  | idx_multi     | idx_multi | 202     | 1005 | NULL  |
+--------+------+---------------+-----------+---------+------+-------+
+--------+------+---------------+-----------+---------+------+-------+
| table  | type | possible_keys | key       | key_len | rows | Extra |
+--------+------+---------------+-----------+---------+------+-------+
| people | ref  | idx_multi     | idx_multi | 404     | 12   | NULL  |
+--------+------+---------------+-----------+---------+------+-------+
+--------+------+---------------+-----------+---------+------+-------+
| table  | type | possible_keys | key       | key_len | rows | Extra |
+--------+------+---------------+-----------+---------+------+-------+
| people | ref  | idx_multi     | idx_multi | 407     | 1    | NULL  |
+--------+------+---------------+-----------+---------+------+-------+
```

**Trường hợp 2: thiếu cột đầu tiên.** Không dùng được index, phải quét bảng:

```sql
EXPLAIN SELECT * FROM people WHERE last_name = 'Smith';
```

**Kết quả:**

```text
+--------+------+---------------+------+---------+--------+-------------+
| table  | type | possible_keys | key  | key_len | rows   | Extra       |
+--------+------+---------------+------+---------+--------+-------------+
| people | ALL  | NULL          | NULL | NULL    | 198100 | Using where |
+--------+------+---------------+------+---------+--------+-------------+
```

**Trường hợp 3: bỏ qua cột ở giữa.** Chỉ dùng được tới `first_name` (`key_len` là 202):

```sql
EXPLAIN SELECT * FROM people WHERE first_name = 'Aaron' AND birthday = '1961-01-22';
```

**Kết quả:**

```text
+--------+------+---------------+-----------+---------+------+-----------------------+
| table  | type | possible_keys | key       | key_len | rows | Extra                 |
+--------+------+---------------+-----------+---------+------+-----------------------+
| people | ref  | idx_multi     | idx_multi | 202     | 1005 | Using index condition |
+--------+------+---------------+-----------+---------+------+-----------------------+
```

`Using index condition` cho biết MySQL vẫn tận dụng được `birthday` có sẵn trong index để **lọc bớt trước khi tra về bảng** (kỹ thuật index condition pushdown). Tốt hơn không có gì, nhưng vẫn phải duyệt hết các mục của `Aaron`.

**Trường hợp 4: gặp điều kiện khoảng ở cột đầu.** Dừng ngay tại đó, `last_name` không thu hẹp thêm được:

```sql
EXPLAIN SELECT * FROM people WHERE first_name > 'T' AND last_name = 'Smith';
```

**Kết quả:**

```text
+--------+-------+---------------+-----------+---------+-------+-----------------------+
| table  | type  | possible_keys | key       | key_len | rows  | Extra                 |
+--------+-------+---------------+-----------+---------+-------+-----------------------+
| people | range | idx_multi     | idx_multi | 202     | 36496 | Using index condition |
+--------+-------+---------------+-----------+---------+-------+-----------------------+
```

> [!TIP]
> **Thứ tự viết trong `WHERE` không quan trọng.** `WHERE last_name = 'Mooreford' AND first_name = 'Aaron'` dùng index y như trường hợp 1, vì MySQL tự sắp xếp lại. Chỉ thứ tự **khai báo trong index** mới quan trọng.
>
> MySQL 8.0.13 trở lên có một ngoại lệ tên là **skip scan**: thiếu cột đầu vẫn dùng được index, với điều kiện câu truy vấn chỉ lấy các cột có trong index và cột đầu có ít giá trị khác nhau. Đừng thiết kế index dựa vào ngoại lệ này.

### 8.3. Composite index giúp ORDER BY và GROUP BY

Index đã sắp xếp sẵn, nên nếu thứ tự cần lấy **trùng với thứ tự trong index** thì MySQL không phải tự sắp xếp:

```sql
EXPLAIN SELECT * FROM people WHERE first_name = 'Aaron' ORDER BY last_name;
EXPLAIN SELECT * FROM people WHERE first_name = 'Aaron' ORDER BY last_name DESC;
EXPLAIN SELECT * FROM people WHERE first_name = 'Aaron' ORDER BY birthday;
EXPLAIN SELECT * FROM people WHERE first_name = 'Aaron' ORDER BY last_name DESC, birthday ASC;
```

**Kết quả:**

```text
+--------+------+---------------+-----------+---------+------+-------+
| table  | type | possible_keys | key       | key_len | rows | Extra |
+--------+------+---------------+-----------+---------+------+-------+
| people | ref  | idx_multi     | idx_multi | 202     | 1005 | NULL  |
+--------+------+---------------+-----------+---------+------+-------+
+--------+------+---------------+-----------+---------+------+---------------------+
| table  | type | possible_keys | key       | key_len | rows | Extra               |
+--------+------+---------------+-----------+---------+------+---------------------+
| people | ref  | idx_multi     | idx_multi | 202     | 1005 | Backward index scan |
+--------+------+---------------+-----------+---------+------+---------------------+
+--------+------+---------------+-----------+---------+------+----------------+
| table  | type | possible_keys | key       | key_len | rows | Extra          |
+--------+------+---------------+-----------+---------+------+----------------+
| people | ref  | idx_multi     | idx_multi | 202     | 1005 | Using filesort |
+--------+------+---------------+-----------+---------+------+----------------+
+--------+------+---------------+-----------+---------+------+----------------+
| table  | type | possible_keys | key       | key_len | rows | Extra          |
+--------+------+---------------+-----------+---------+------+----------------+
| people | ref  | idx_multi     | idx_multi | 202     | 1005 | Using filesort |
+--------+------+---------------+-----------+---------+------+----------------+
```

- Câu 1: đã cố định `first_name` nên `last_name` có sẵn thứ tự, không cần làm gì thêm.
- Câu 2: giảm dần thì MySQL **đọc ngược** index (`Backward index scan`), vẫn không phải sắp xếp.
- Câu 3: bỏ qua `last_name` nên `birthday` không theo thứ tự, phải tự sắp xếp (`Using filesort`).
- Câu 4: **một cột giảm, một cột tăng** thì không đọc xuôi hay ngược đều được, phải `filesort`. MySQL 8 cho tạo index có chiều riêng cho từng cột để giải quyết: `CREATE INDEX i ON people (first_name, last_name DESC, birthday ASC);`.

> [!NOTE]
> Hay nghe nói "index chỉ di chuyển theo **một chiều**". Hiểu đúng là: trong **một lần quét**, mọi cột phải cùng đi theo một hướng, nên trường hợp tăng giảm lẫn lộn không dùng được. Còn index vẫn đọc ngược được như câu 2.

`GROUP BY` cũng vậy, các dòng cùng nhóm nằm liền nhau trong index nên không cần bảng tạm:

```sql
EXPLAIN SELECT last_name, COUNT(*) FROM people WHERE first_name = 'Aaron' GROUP BY last_name;
```

**Kết quả:**

```text
+--------+------+---------------+-----------+---------+------+-------------+
| table  | type | possible_keys | key       | key_len | rows | Extra       |
+--------+------+---------------+-----------+---------+------+-------------+
| people | ref  | idx_multi     | idx_multi | 202     | 1005 | Using index |
+--------+------+---------------+-----------+---------+------+-------------+
```

```sql
DROP INDEX idx_multi ON people;
```

### 8.4. Xếp thứ tự các cột thế nào?

**Nguyên tắc, theo mức ưu tiên:**

1. **Cột so sánh bằng (`=`) đứng trước**, cột so sánh khoảng (`>`, `BETWEEN`) đứng **sau cùng**.
2. **Cột dùng chung cho nhiều câu truy vấn đứng trước**, để một index phục vụ được nhiều câu nhờ leftmost prefix. Ưu tiên câu được gọi nhiều nhất.
3. Cột trong `ORDER BY` đặt ngay sau các cột so sánh bằng.
4. Giữa các cột còn lại, cột có selectivity cao hơn đặt trước.

**Vì sao cột khoảng phải đứng sau?** Tìm các đơn của khách 108 trong năm 2023 (có 17 đơn), thử cả hai thứ tự:

```sql
SELECT * FROM orders
WHERE user_id = 108 AND order_date BETWEEN '2023-01-01' AND '2023-12-31';
```

| Index | Phải duyệt những mục nào trong index | Thời gian |
| :--- | :--- | ---: |
| `(order_date, user_id)` | **Mọi** đơn trong năm 2023 của **mọi** khách, khoảng 70.000 mục, rồi lọc ra khách 108 | 7 ms |
| `(user_id, order_date)` | Nhảy thẳng tới khách 108, chỉ đọc đúng đoạn năm 2023, **17 mục** | **0,3 ms** |

> [!TIP]
> Khi thử nghiệm với `FORCE INDEX`, đừng so cột `rows` của `EXPLAIN`: MySQL 8 bỏ qua bước ước lượng kỹ nên hai index trên đều hiện `rows: 1`. Hãy so bằng thời gian, hoặc dùng `EXPLAIN ANALYZE`.

> [!NOTE]
> Quy tắc "cột có selectivity cao nhất đứng bên trái nhất" hay bị hiểu quá mức. Nếu mọi cột đều so sánh bằng thì thứ tự **không ảnh hưởng** tới số dòng phải đọc, vì cả bộ khóa được tìm cùng lúc. Theo ví dụ trên, `order_date` có selectivity cao hơn `user_id` rất nhiều nhưng đặt trước lại **tệ hơn**. Hãy ưu tiên "bằng trước, khoảng sau" và các câu truy vấn thật của ứng dụng.

### 8.5. Các tình huống hay gặp

| Câu truy vấn | Index phù hợp |
| :--- | :--- |
| `WHERE category_id = 5 AND brand_id = 10 AND price > 100` | `(category_id, brand_id, price)` |
| `WHERE status = 'active' AND country = 'USA' ORDER BY last_name, first_name` | `(status, country, last_name, first_name)` |
| `WHERE department_id = 5 GROUP BY position` | `(department_id, position)` |
| `WHERE customer_id = ? AND order_date BETWEEN ? AND ?` | `(customer_id, order_date)` |
| `WHERE customer_id = ? AND status = ?` | `(customer_id, status)` |

**Tình huống:** ứng dụng thường xuyên tìm nhân viên theo **mã phòng ban**, và cũng thường xuyên tìm theo **mã phòng ban kèm chức vụ**. Cần mấy index? Chỉ cần **một** index `(department_id, position)`. Nhờ leftmost prefix, nó phục vụ được cả hai câu. Tạo thêm index `(department_id)` riêng là thừa. Ngược lại nếu tạo `(position, department_id)` thì câu chỉ tìm theo phòng ban không dùng được.

### 8.6. So với nhiều index một cột

| | Một composite index `(a, b)` | Hai index `(a)` và `(b)` |
| :--- | :--- | :--- |
| `WHERE a = ? AND b = ?` | **Tốt nhất** | Dùng được một, đôi khi gộp cả hai (`index_merge`), chậm hơn |
| `WHERE a = ?` | Tốt | Tốt |
| `WHERE b = ?` | **Không dùng được** | Tốt |
| `WHERE a = ? OR b = ?` | Không hiệu quả | Có thể gộp hai index |
| Chi phí ghi | Sửa một cây | Sửa hai cây |

---

## 9. Covering index

### 9.1. Bỏ hẳn bước tra ngược về bảng

Bước tốn kém nhất là tra ngược về bảng để lấy các cột còn thiếu. Nếu **mọi cột mà câu truy vấn cần đều có sẵn trong index** thì không cần về bảng nữa. Khi đó index được gọi là **covering index** cho câu truy vấn ấy.

![Index thường phải tra về bảng cho từng dòng, covering index có đủ cột nên trả kết quả ngay](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/07-covering-index.png)

Covering index **không phải một loại index riêng**. Vẫn là index bình thường, chỉ là tình cờ (hoặc cố ý) chứa đủ cột cho **một câu truy vấn cụ thể**. Dấu hiệu nhận biết là **`Using index`** ở cột `Extra`.

```sql
CREATE INDEX idx_user ON orders (user_id);
CREATE INDEX idx_user_amount ON orders (user_id, amount);

EXPLAIN SELECT SUM(amount) FROM orders FORCE INDEX (idx_user) WHERE user_id BETWEEN 100 AND 400;
EXPLAIN SELECT SUM(amount) FROM orders FORCE INDEX (idx_user_amount) WHERE user_id BETWEEN 100 AND 400;
```

**Kết quả:**

```text
+--------+-------+---------------+----------+---------+-------+-----------------------+
| table  | type  | possible_keys | key      | key_len | rows  | Extra                 |
+--------+-------+---------------+----------+---------+-------+-----------------------+
| orders | range | idx_user      | idx_user | 4       | 56544 | Using index condition |
+--------+-------+---------------+----------+---------+-------+-----------------------+
+--------+-------+-----------------+-----------------+---------+-------+--------------------------+
| table  | type  | possible_keys   | key             | key_len | rows  | Extra                    |
+--------+-------+-----------------+-----------------+---------+-------+--------------------------+
| orders | range | idx_user_amount | idx_user_amount | 4       | 58334 | Using where; Using index |
+--------+-------+-----------------+-----------------+---------+-------+--------------------------+
```

| Cách | Thời gian |
| :--- | ---: |
| Quét bảng | 62 ms |
| Index `(user_id)`, phải tra về bảng lấy `amount` | 38 ms |
| Covering index `(user_id, amount)` | **4,8 ms** |

```sql
DROP INDEX idx_user ON orders;
DROP INDEX idx_user_amount ON orders;
```

### 9.2. Khóa chính luôn có sẵn trong index

Secondary index nào cũng chứa kèm khóa chính, nên index chỉ có cột `name` vẫn "bao phủ" được câu lấy cả `id` và `name`:

```sql
CREATE INDEX idx_name ON users (name);

EXPLAIN SELECT id, name FROM users WHERE name = 'Zoe';
EXPLAIN SELECT id, name, email FROM users WHERE name = 'Zoe';
```

**Kết quả:**

```text
+-------+------+---------------+----------+---------+------+-------------+
| table | type | possible_keys | key      | key_len | rows | Extra       |
+-------+------+---------------+----------+---------+------+-------------+
| users | ref  | idx_name      | idx_name | 402     | 1    | Using index |
+-------+------+---------------+----------+---------+------+-------------+
+-------+------+---------------+----------+---------+------+-------+
| table | type | possible_keys | key      | key_len | rows | Extra |
+-------+------+---------------+----------+---------+------+-------+
| users | ref  | idx_name      | idx_name | 402     | 1    | NULL  |
+-------+------+---------------+----------+---------+------+-------+
```

Câu thứ hai cần thêm `email`, không có trong index, nên mất `Using index`. Đây là một lý do **không nên viết `SELECT *`**: gần như không bao giờ tận dụng được covering index.

```sql
DROP INDEX idx_name ON users;
```

### 9.3. Ví dụ với nhiều điều kiện

Tìm đơn của khách 108, trạng thái khác "Đang xử lý", đặt sau ngày 01/01/2022:

```sql
CREATE INDEX idx_user_status_date ON orders (user_id, status, order_date);
ANALYZE TABLE orders;

EXPLAIN SELECT id, user_id, status, order_date FROM orders IGNORE INDEX (idx_user_status_date)
WHERE user_id = 108 AND status != 'Đang xử lý' AND order_date > '2022-01-01';

EXPLAIN SELECT id, user_id, status, order_date FROM orders
WHERE user_id = 108 AND status != 'Đang xử lý' AND order_date > '2022-01-01';
```

**Kết quả:**

```text
+--------+------+---------------+------+---------+--------+-------------+
| table  | type | possible_keys | key  | key_len | rows   | Extra       |
+--------+------+---------------+------+---------+--------+-------------+
| orders | ALL  | NULL          | NULL | NULL    | 496632 | Using where |
+--------+------+---------------+------+---------+--------+-------------+
+--------+-------+----------------------+----------------------+---------+------+--------------------------+
| table  | type  | possible_keys        | key                  | key_len | rows | Extra                    |
+--------+-------+----------------------+----------------------+---------+------+--------------------------+
| orders | range | idx_user_status_date | idx_user_status_date | 86      | 109  | Using where; Using index |
+--------+-------+----------------------+----------------------+---------+------+--------------------------+
```

Đo được **83 ms** khi bỏ index và **0,45 ms** khi dùng index. Cả bốn cột cần lấy đều có trong index (`id` là khóa chính) nên có `Using index`.

```sql
DROP INDEX idx_user_status_date ON orders;
```

> [!NOTE]
> Trong tài liệu cũ bạn có thể gặp `SQL_NO_CACHE`, dùng để kết quả đo không bị ảnh hưởng bởi bộ nhớ đệm truy vấn. MySQL 8 **đã bỏ** hẳn tính năng đệm đó, nên từ khóa này không còn tác dụng và bị cảnh báo là sẽ xóa trong tương lai.

### 9.4. Đừng nhét mọi cột vào index

Thêm cột vào index để "bao phủ" sẽ làm index to ra và ghi chậm hơn. Covering index hợp với câu truy vấn **chạy rất nhiều lần, lấy ít cột**, trên bảng **đọc nhiều ghi ít**.

---

## 10. Functional index và những cách viết làm mất index

### 10.1. Đặt hàm lên cột làm index mất tác dụng

Index lưu giá trị gốc của `birthday`, sắp theo **năm, tháng, ngày**. Hỏi "ai sinh tháng 6" thì các dòng thỏa điều kiện **nằm rải rác** ở mọi năm:

![Index theo birthday không giúp tìm theo tháng, index theo MONTH thì gom các tháng giống nhau lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/07-function-index.png)

```sql
CREATE INDEX idx_birthday ON people (birthday);

EXPLAIN SELECT * FROM people WHERE YEAR(birthday) = 1985;
EXPLAIN SELECT * FROM people WHERE birthday >= '1985-01-01' AND birthday < '1986-01-01';
```

**Kết quả:**

```text
+--------+------+---------------+------+---------+--------+-------------+
| table  | type | possible_keys | key  | key_len | rows   | Extra       |
+--------+------+---------------+------+---------+--------+-------------+
| people | ALL  | NULL          | NULL | NULL    | 198100 | Using where |
+--------+------+---------------+------+---------+--------+-------------+
+--------+-------+---------------+--------------+---------+------+-----------------------+
| table  | type  | possible_keys | key          | key_len | rows | Extra                 |
+--------+-------+---------------+--------------+---------+------+-----------------------+
| people | range | idx_birthday  | idx_birthday | 3       | 4659 | Using index condition |
+--------+-------+---------------+--------------+---------+------+-----------------------+
```

Hai câu cho **cùng kết quả**, nhưng câu đầu đặt hàm `YEAR` lên cột nên phải quét cả bảng. Với MySQL, `YEAR(birthday)` là một "hộp đen", nó không biết kết quả của hàm liên quan thế nào tới thứ tự trong index.

> [!IMPORTANT]
> **Cách sửa đầu tiên luôn là viết lại câu truy vấn**, để cột đứng một mình một vế. Chỉ khi không viết lại được mới nghĩ tới functional index.

```sql
DROP INDEX idx_birthday ON people;
```

### 10.2. Functional index

Tìm người có **sinh nhật** ngày 15 tháng 6, bất kể năm nào, thì không đổi thành khoảng được. Từ MySQL **8.0.13**, có thể đánh index trên **kết quả của biểu thức**. Chú ý biểu thức phải nằm trong **thêm một cặp ngoặc**:

```sql
CREATE INDEX idx_month_day ON people ((MONTH(birthday)), (DAY(birthday)));

EXPLAIN SELECT id, full_name FROM people WHERE MONTH(birthday) = 6 AND DAY(birthday) = 15;
```

**Kết quả:**

```text
+--------+------+---------------+---------------+---------+------+-------+
| table  | type | possible_keys | key           | key_len | rows | Extra |
+--------+------+---------------+---------------+---------+------+-------+
| people | ref  | idx_month_day | idx_month_day | 10      | 558  | NULL  |
+--------+------+---------------+---------------+---------+------+-------+
```

Thời gian giảm từ 42 ms xuống **2,4 ms**. Điều kiện trong câu truy vấn phải viết **đúng y biểu thức** trong index.

```sql
DROP INDEX idx_month_day ON people;
```

> [!WARNING]
> Chỉ đánh index `((MONTH(birthday)))` thì **gần như vô ích**: chỉ có 12 tháng, mỗi tháng chiếm hơn 8% bảng. Đo thử thì có index và không có index đều mất khoảng **72 ms**. Nhớ lại điểm hòa vốn khoảng 10% ở [mục 6.3](#63-ngưỡng-nào-thì-nên-dùng-index). Thêm `DAY` vào mới đủ chọn lọc.

**Với MySQL cũ hơn 8.0.13**, thêm một **cột sinh tự động** (generated column) rồi đánh index lên cột đó:

```sql
ALTER TABLE people ADD COLUMN birth_month TINYINT AS (MONTH(birthday));
CREATE INDEX idx_birth_month ON people (birth_month);
```

> [!NOTE]
> `MONTH` trả về số từ 1 tới 12, nên khai báo cột này là `TINYINT` (1 byte) là đủ, không cần `VARCHAR`. Chọn kiểu nhỏ thì index cũng nhỏ theo.

```sql
DROP INDEX idx_birth_month ON people;
ALTER TABLE people DROP COLUMN birth_month;
```

**Ví dụ mã sinh viên:** mã có dạng cố định `SV_001`, có người tạo index trên `SUBSTRING(student_id, 4)` để tìm phần số lớn hơn `'500'`. Chạy được, nhưng **không cần thiết**: vì phần đầu `SV_` luôn giống nhau, điều kiện `student_id > 'SV_500'` cho cùng kết quả và dùng được index thường trên `student_id`. Bài học: ưu tiên index trên dữ liệu gốc, chỉ dùng functional index khi không còn cách nào khác.

### 10.3. LIKE và ký tự đại diện

Index chỉ giúp được phần **trước ký tự `%` đầu tiên**, giống như tra từ điển khi biết mấy chữ cái đầu:

```sql
CREATE INDEX idx_email ON people (email);

EXPLAIN SELECT * FROM people WHERE email LIKE 'user1500%';
EXPLAIN SELECT * FROM people WHERE email LIKE 'user15%5@example.com';
EXPLAIN SELECT * FROM people WHERE email LIKE '%1500@example.com';
```

**Kết quả:**

```text
+--------+-------+---------------+-----------+---------+------+-----------------------+
| table  | type  | possible_keys | key       | key_len | rows | Extra                 |
+--------+-------+---------------+-----------+---------+------+-----------------------+
| people | range | idx_email     | idx_email | 402     | 111  | Using index condition |
+--------+-------+---------------+-----------+---------+------+-----------------------+
+--------+-------+---------------+-----------+---------+-------+-----------------------+
| table  | type  | possible_keys | key       | key_len | rows  | Extra                 |
+--------+-------+---------------+-----------+---------+-------+-----------------------+
| people | range | idx_email     | idx_email | 402     | 20226 | Using index condition |
+--------+-------+---------------+-----------+---------+-------+-----------------------+
+--------+------+---------------+------+---------+--------+-------------+
| table  | type | possible_keys | key  | key_len | rows   | Extra       |
+--------+------+---------------+------+---------+--------+-------------+
| people | ALL  | NULL          | NULL | NULL    | 198187 | Using where |
+--------+------+---------------+------+---------+--------+-------------+
```

| Mẫu | Dùng index? | Phạm vi phải duyệt |
| :--- | :--- | :--- |
| `'user1500%'` | Có | Mọi email bắt đầu bằng `user1500` |
| `'user15%5@...'` | Có, **chỉ phần `user15`** | Mọi email bắt đầu bằng `user15` |
| `'%1500@...'` | **Không** | Cả bảng |

Nếu hay phải tìm theo phần đuôi, có thể lưu thêm cột chứa chuỗi đảo ngược (`REVERSE(email)`) và đánh index lên đó. Nếu cần tìm từ ở giữa văn bản thì dùng [full-text index](#11-full-text-index).

### 10.4. So sánh khác kiểu dữ liệu

Lỗi rất khó phát hiện: cột `phone` kiểu `VARCHAR` nhưng so sánh với **số**.

```sql
CREATE TABLE contacts (id INT PRIMARY KEY, phone VARCHAR(20), note VARCHAR(50), INDEX idx_phone (phone));
INSERT INTO contacts SELECT id, CONCAT('09', LPAD(id, 8, '0')), 'demo' FROM people LIMIT 50000;
ANALYZE TABLE contacts;

EXPLAIN SELECT * FROM contacts WHERE phone = 0900000123;
EXPLAIN SELECT * FROM contacts WHERE phone = '0900000123';
```

**Kết quả:**

```text
+----------+------+---------------+------+---------+-------+-------------+
| table    | type | possible_keys | key  | key_len | rows  | Extra       |
+----------+------+---------------+------+---------+-------+-------------+
| contacts | ALL  | idx_phone     | NULL | NULL    | 50613 | Using where |
+----------+------+---------------+------+---------+-------+-------------+
+----------+------+---------------+-----------+---------+------+-------+
| table    | type | possible_keys | key       | key_len | rows | Extra |
+----------+------+---------------+-----------+---------+------+-------+
| contacts | ref  | idx_phone     | idx_phone | 83      | 1    | NULL  |
+----------+------+---------------+-----------+---------+------+-------+
```

Thiếu dấu nháy, MySQL phải **đổi từng giá trị `phone` thành số** để so, tương đương đặt hàm lên cột, nên quét cả bảng. Chiều ngược lại thì không sao: cột kiểu số so với chuỗi `id = '123'` vẫn dùng được index, vì chỉ cần đổi một lần giá trị `'123'`.

```sql
DROP TABLE contacts;
DROP INDEX idx_email ON people;
```

### 10.5. Bảng tổng hợp

| Cách viết làm mất index | Viết lại |
| :--- | :--- |
| `WHERE YEAR(d) = 2024` | `WHERE d >= '2024-01-01' AND d < '2025-01-01'` |
| `WHERE DATE(d) = '2024-05-01'` | `WHERE d >= '2024-05-01' AND d < '2024-05-02'` |
| `WHERE price * 1.1 > 100` | `WHERE price > 100 / 1.1` |
| `WHERE phone = 0900000123` (cột chuỗi) | `WHERE phone = '0900000123'` |
| `WHERE name LIKE '%an'` | Full-text, hoặc cột đảo ngược |
| `WHERE a = 1 OR b = 2` mà `b` không có index | Tạo index cho cả hai, hoặc tách thành hai câu `UNION` |
| `WHERE status <> 'x'` khớp hầu hết bảng | Bản chất lấy nhiều dòng, chấp nhận quét bảng |

---

## 11. Full-text index

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 11.1. Tìm từ trong văn bản

`LIKE '%từ%'` phải đọc hết mọi dòng. **Full-text index** làm khác: tách văn bản thành **từng từ**, rồi lưu mỗi từ kèm danh sách các dòng chứa nó, gọi là **inverted index** (chỉ mục đảo ngược), giống phần tra cứu thuật ngữ ở cuối sách.

![Full-text index lưu mỗi từ kèm danh sách bài viết chứa từ đó](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/07-fulltext-inverted.png)

```sql
CREATE FULLTEXT INDEX ft_title_content ON articles (title, content);
CREATE FULLTEXT INDEX ft_content ON articles (content);
```

Tìm bằng cú pháp `MATCH(các_cột) AGAINST('từ khóa')`. Danh sách cột trong `MATCH` phải **trùng khớp** với một full-text index đã tạo, nếu không báo `ERROR 1191`.

### 11.2. Natural language mode

Đây là chế độ mặc định. Nhập các từ như khi tìm trên Google, kết quả được **xếp theo độ liên quan**, chỉ cần chứa **một** trong các từ là được lấy:

```sql
SELECT id, title,
       ROUND(MATCH(title, content) AGAINST('database optimization'), 3) AS score
FROM articles
WHERE MATCH(title, content) AGAINST('database optimization')
ORDER BY score DESC;
```

**Kết quả:**

```text
+----+----------------------------+-------+
| id | title                      | score |
+----+----------------------------+-------+
|  4 | Query optimization         | 0.455 |
|  1 | Database optimization tips | 0.409 |
|  2 | Cloud database guide       | 0.181 |
|  6 | Database history           | 0.181 |
+----+----------------------------+-------+
4 rows in set
```

Bài 4 không có từ `database` nhưng có `optimization` xuất hiện hai lần, mà `optimization` là từ **hiếm hơn** trong các bài nên được điểm cao.

### 11.3. Boolean mode

Cho phép điều khiển chính xác bằng các ký hiệu:

| Ký hiệu | Ý nghĩa | Ví dụ |
| :---: | :--- | :--- |
| `+` | **Bắt buộc** có | `+performance` |
| `-` | **Không được** có | `-cloud` |
| (không có gì) | Có thì tăng điểm | `database` |
| `*` | Bắt đầu bằng, đặt ở **cuối** từ | `optim*` |
| `"..."` | Đúng cụm từ | `"database performance"` |
| `>`, `<` | Tăng, giảm mức ảnh hưởng tới điểm | `>index` |

```sql
SELECT id, content
FROM articles
WHERE MATCH(content) AGAINST('database +performance -cloud' IN BOOLEAN MODE);
```

**Kết quả:**

```text
+----+---------------------------------------------------------------+
| id | content                                                       |
+----+---------------------------------------------------------------+
|  1 | How to improve database performance with a good index         |
|  4 | Optimization of slow queries, performance tuning step by step |
+----+---------------------------------------------------------------+
2 rows in set
```

Bài 2 có `performance` nhưng bị loại vì chứa `cloud`. Bài 4 không có `database` vẫn được lấy, vì `database` không có dấu `+`.

```sql
DROP INDEX ft_title_content ON articles;
DROP INDEX ft_content ON articles;
```

### 11.4. So với LIKE

Tìm từ `rare` trong cột `bio` của 200.000 người, có 40 dòng thỏa điều kiện:

| Cách | Thời gian |
| :--- | ---: |
| `bio LIKE '%rare%'` | 94 ms |
| `MATCH(bio) AGAINST('rare' IN BOOLEAN MODE)` | **0,6 ms** |

> [!WARNING]
> `AGAINST('*Something*' IN BOOLEAN MODE)` **không tương đương** với `LIKE '%Something%'`. Dấu `*` chỉ có tác dụng ở **cuối** từ, full-text **không tìm được phần giữa** của một từ. Thử trên `people`: `LIKE '%ook%'` ra 46.973 dòng (khớp cả `books`, `cooking`), còn `AGAINST('*ook*' IN BOOLEAN MODE)` ra **0 dòng**. Muốn tìm từ **bắt đầu** bằng "cook" thì viết `cook*`.

### 11.5. Những điều cần biết

- Mặc định InnoDB **bỏ qua từ ngắn hơn 3 ký tự** (`innodb_ft_min_token_size`) và các từ quá phổ biến như `the`, `in`, `for` (stopword).
- Nó so khớp **từ**, không hiểu **nghĩa**. Tìm `car` sẽ không ra `automobile`.
- Tốn dung lượng và làm ghi chậm hơn index thường khá nhiều.
- Tiếng Việt vẫn dùng được vì các âm tiết cách nhau bằng dấu cách, nhưng nhiều âm tiết ngắn dưới 3 ký tự sẽ bị bỏ qua, và "sinh viên" bị tách thành hai từ. Dùng ngoặc kép để tìm cả cụm. Hệ thống tìm kiếm lớn thường dùng công cụ riêng như Elasticsearch.

---

## 12. Partial index

*Phần nâng cao, lần đầu học có thể bỏ qua.*

**Partial index** (SQL Server gọi là filtered index) chỉ đánh index **một phần các dòng** thỏa điều kiện `WHERE`:

```sql
-- Cú pháp của PostgreSQL, KHÔNG chạy được trên MySQL
CREATE INDEX idx_shipping ON orders (ship_address) WHERE status = 'Đang giao';
CREATE INDEX idx_recent   ON orders (user_id, order_date) WHERE order_date >= '2024-01-01';
CREATE INDEX idx_coupon   ON orders (coupon_code) WHERE coupon_code IS NOT NULL;
```

Rất hợp khi ta **chỉ quan tâm một nhóm nhỏ**. Trong `orders`, đơn "Đang giao" chỉ chiếm 5% nhưng lại là thứ nhân viên giao hàng tra cứu cả ngày. Index chỉ chứa 5% số dòng thì nhỏ gọn, và 95% đơn còn lại khi thêm không phải sửa index.

> [!NOTE]
> **MySQL không hỗ trợ partial index.** PostgreSQL, SQL Server, SQLite thì có. Trên MySQL có vài cách gần giống:
> - Composite index đặt cột trạng thái lên đầu: `(status, user_id)`. Đơn giản và thường là đủ.
> - Tách dữ liệu cũ sang bảng lưu trữ riêng, để bảng chính luôn nhỏ.
> - Functional index trên biểu thức `CASE WHEN status = 'Đang giao' THEN user_id END`. Các dòng khác nhận `NULL`, nhưng **vẫn nằm trong index**, nên không tiết kiệm dung lượng như partial index thật.

---

## 13. Index trùng lặp

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 13.1. Khi nào index bị thừa?

Có index `(first_name, last_name, birthday)` rồi thì index `(first_name)` thường là **thừa**, vì theo leftmost prefix, index dài làm được việc của index ngắn. Index thừa vẫn tốn dung lượng và làm chậm mọi lần ghi.

MySQL có sẵn công cụ tìm index thừa:

```sql
CREATE INDEX first_name ON people (first_name);
CREATE INDEX full_name ON people (first_name, last_name, birthday);
ANALYZE TABLE people;

SELECT table_name, redundant_index_name, dominant_index_name
FROM sys.schema_redundant_indexes
WHERE table_schema = 'index_demo';
```

**Kết quả:**

```text
+------------+----------------------+---------------------+
| table_name | redundant_index_name | dominant_index_name |
+------------+----------------------+---------------------+
| people     | first_name           | full_name           |
+------------+----------------------+---------------------+
1 row in set
```

**Đọc kết quả:** cột `redundant_index_name` là index **thừa** (có thể xóa), cột `dominant_index_name` là index **đã bao trọn** nó. Ở đây xóa `first_name` là an toàn: `DROP INDEX first_name ON people;`, vì mọi câu tìm theo `first_name` vẫn dùng được `full_name`.

### 13.2. Nhưng đôi khi không thừa

Có những index trông thừa mà không thừa. Xem câu này:

```sql
EXPLAIN SELECT * FROM people FORCE INDEX (first_name) WHERE first_name = 'Aaron' ORDER BY id DESC;
EXPLAIN SELECT * FROM people FORCE INDEX (full_name) WHERE first_name = 'Aaron' ORDER BY id DESC;
```

**Kết quả:**

```text
+--------+------+---------------+------------+---------+------+---------------------+
| table  | type | possible_keys | key        | key_len | rows | Extra               |
+--------+------+---------------+------------+---------+------+---------------------+
| people | ref  | first_name    | first_name | 202     | 1001 | Backward index scan |
+--------+------+---------------+------------+---------+------+---------------------+
+--------+------+---------------+-----------+---------+------+----------------+
| table  | type | possible_keys | key       | key_len | rows | Extra          |
+--------+------+---------------+-----------+---------+------+----------------+
| people | ref  | full_name     | full_name | 202     | 1005 | Using filesort |
+--------+------+---------------+-----------+---------+------+----------------+
```

Nhớ rằng secondary index luôn có **khóa chính ở cuối**:

- Index `first_name` thực chất là `(first_name, id)`. Cố định `first_name` thì `id` **đã có sẵn thứ tự**, chỉ cần đọc ngược.
- Index `full_name` thực chất là `(first_name, last_name, birthday, id)`. Giữa `first_name` và `id` còn hai cột khác, nên `id` không theo thứ tự, phải `filesort`.

Thêm `LIMIT 10` thì index ngắn mất 0,27 ms, index dài mất 2,07 ms. Nếu ứng dụng hay lấy "những bản ghi mới nhất của một người" thì index ngắn **vẫn đáng giữ**.

> [!TIP]
> Muốn xóa một index mà chưa chắc có ai dùng không, hãy **ẩn** nó trước: `ALTER TABLE people ALTER INDEX first_name INVISIBLE;`. Bộ tối ưu sẽ coi như không có, còn dữ liệu index vẫn được cập nhật. Theo dõi vài ngày, nếu có vấn đề thì đổi lại `VISIBLE` ngay lập tức, không phải tạo lại từ đầu.

```sql
DROP INDEX first_name ON people;
DROP INDEX full_name ON people;
```

---

## 14. Hash index

*Phần nâng cao, lần đầu học có thể bỏ qua.*

**Hash index** dùng **hàm băm** để tính ra vị trí của giá trị, giống `HashMap` trong Java. Tìm bằng `=` gần như chỉ mất một bước.

![Hàm băm đưa token về một ngăn, tìm bằng thì nhanh nhưng các giá trị gần nhau lại nằm rải rác](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/07-hash-index.png)

```sql
CREATE TABLE audit_logs (
    id INT,
    url VARCHAR(300),
    token VARCHAR(255),
    note VARCHAR(300),
    INDEX idx_hash_token (token) USING HASH
) ENGINE = MEMORY;

INSERT INTO audit_logs SELECT id, '/login', MD5(id), 'demo' FROM people LIMIT 2000;

EXPLAIN SELECT * FROM audit_logs WHERE token = 'c4ca4238a0b923820dcc509a6f75849b';
EXPLAIN SELECT * FROM audit_logs WHERE token < '0';
```

**Kết quả:**

```text
+------------+------+----------------+----------------+---------+------+-------+
| table      | type | possible_keys  | key            | key_len | rows | Extra |
+------------+------+----------------+----------------+---------+------+-------+
| audit_logs | ref  | idx_hash_token | idx_hash_token | 1023    | 4    | NULL  |
+------------+------+----------------+----------------+---------+------+-------+
+------------+------+----------------+------+---------+------+-------------+
| table      | type | possible_keys  | key  | key_len | rows | Extra       |
+------------+------+----------------+------+---------+------+-------------+
| audit_logs | ALL  | idx_hash_token | NULL | NULL    | 2000 | Using where |
+------------+------+----------------+------+---------+------+-------------+
```

Câu tìm bằng `=` dùng được index, câu tìm khoảng `<` phải quét cả bảng.

| | B+ tree | Hash |
| :--- | :--- | :--- |
| Tìm bằng `=` | O(log n), vài bước | **O(1)**, trung bình một bước |
| Tìm khoảng `<`, `>`, `BETWEEN` | **Có** | Không |
| `ORDER BY` | **Có** | Không, các giá trị nằm lộn xộn |
| `LIKE 'abc%'`, leftmost prefix | **Có** | Không, phải có đủ mọi cột của index |

> [!CAUTION]
> Bảng `ENGINE = MEMORY` nằm trong RAM, **khởi động lại MySQL là mất sạch dữ liệu**. Còn trên **InnoDB**, viết `USING HASH` **không báo lỗi**, nhưng MySQL lặng lẽ tạo B+ tree thay thế và chỉ để lại một ghi chú, xem bằng `SHOW WARNINGS`.

Trong thực tế bạn hầu như không tự tạo hash index trên MySQL. InnoDB có **adaptive hash index**, tự động xây bảng băm trong bộ nhớ cho những trang được truy cập thường xuyên.

```sql
DROP TABLE audit_logs;
```

---

## 15. Khi nào nên và không nên tạo index?

### 15.1. Cái giá khi ghi

Thêm 200.000 đơn hàng vào một bảng giống `orders`:

| Số secondary index | Thời gian thêm | Dung lượng dữ liệu | Dung lượng index |
| :---: | ---: | ---: | ---: |
| 0 | **0,9 giây** | 23,6 MB | 0 |
| 1 (`user_id`) | 1,2 giây | 23,6 MB | 5,5 MB |
| 5 (mỗi cột một index) | **3,0 giây** | 23,6 MB | **43,7 MB** |

![Càng nhiều index thì thêm dữ liệu càng chậm, dung lượng index có thể vượt cả dữ liệu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/07-index-write-cost.png)

Đánh index mọi cột khiến việc ghi **chậm hơn 3 lần**, và phần index **nặng gần gấp đôi dữ liệu**. Mà phần lớn index đó không câu truy vấn nào dùng tới.

### 15.2. Nên tạo index cho

- Cột trong **`WHERE`** của các câu chạy thường xuyên, với điều kiện chọn ra **ít dòng**.
- Cột dùng để **`JOIN`**. Khóa ngoại trên InnoDB tự có index.
- Cột trong **`ORDER BY`**, **`GROUP BY`**, thường là kết hợp với cột của `WHERE` thành composite index.
- Cột có selectivity cao: email, mã đơn, số điện thoại.

### 15.3. Không nên tạo index khi

- **Bảng nhỏ**, vài trăm dòng. Cả bảng nằm gọn trong vài trang, quét hết còn nhanh hơn.
- Cột **selectivity thấp** đứng một mình: giới tính, cờ đúng sai.
- Bảng **ghi rất nhiều, đọc rất ít**, ví dụ bảng ghi log.
- Cột chứa **giá trị lớn** (`TEXT` dài). Cân nhắc prefix hoặc full-text.
- **Không có câu truy vấn nào dùng.** Composite index cũng chỉ nên khoảng 2 tới 4 cột.

### 15.4. Bắt đầu từ câu truy vấn, không bắt đầu từ cột

Đây là lời khuyên quan trọng nhất của cả bài. Đừng hỏi "bảng này nên đánh index cột nào?", hãy hỏi "**ứng dụng chạy những câu truy vấn nào, câu nào nhiều nhất, câu nào chậm nhất?**".

```mermaid
flowchart TD
    A["Có câu truy vấn chậm"] --> B["Chạy EXPLAIN"]
    B --> C{"type là ALL,<br/>rows rất lớn?"}
    C -- "Không" --> Z["Nguyên nhân có thể ở chỗ khác"]
    C -- "Có" --> D{"Có viết lại câu<br/>để dùng index sẵn có?"}
    D -- "Được" --> E["Viết lại câu truy vấn"]
    D -- "Không" --> F{"Câu này lấy<br/>ít dòng?"}
    F -- "Không, lấy nhiều" --> G["Chấp nhận quét bảng,<br/>hoặc covering index"]
    F -- "Có" --> H["Tạo hoặc mở rộng<br/>composite index"]
    E --> I["Chạy lại EXPLAIN và đo thời gian"]
    H --> I
```

Quan hệ này là **hai chiều**: tạo index theo câu truy vấn, nhưng cũng nên **viết câu truy vấn cho hợp với index có sẵn**. Cả nhóm thống nhất một cách lọc, một cách tìm thì cần ít index hơn nhiều. Không cần cố tạo index hoàn hảo cho **mọi** câu.

---

## 16. Cập nhật thống kê và đọc EXPLAIN

### 16.1. ANALYZE TABLE

Bộ tối ưu chọn index dựa trên **thống kê** (số dòng, cardinality). Thống kê cũ thì ước lượng sai và chọn nhầm. Cập nhật bằng:

```sql
ANALYZE TABLE orders;
```

**Kết quả:**

```text
+-------------------+---------+----------+----------+
| Table             | Op      | Msg_type | Msg_text |
+-------------------+---------+----------+----------+
| index_demo.orders | analyze | status   | OK       |
+-------------------+---------+----------+----------+
1 row in set
```

Lệnh này chỉ lấy mẫu một số trang nên rất nhanh. Nên chạy khi:

- vừa thêm hoặc xóa lượng lớn dữ liệu,
- vừa thêm, xóa index,
- `EXPLAIN` cho thấy `rows` lệch xa thực tế, hoặc MySQL không chọn index mà bạn tin là đúng.

InnoDB cũng **tự cập nhật** thống kê ở chế độ nền khi khoảng 10% số dòng thay đổi, nên bình thường không cần chạy thường xuyên.

### 16.2. EXPLAIN ANALYZE: đo thật

`EXPLAIN` chỉ **ước lượng**. Từ MySQL 8.0.18 có `EXPLAIN ANALYZE`, nó **chạy thật** câu truy vấn rồi báo thời gian từng bước. Kết quả của câu tìm email khi chưa có index:

```text
-> Filter: (people.email = 'user150000@example.com')  (cost=21939 rows=19793) (actual time=54.9..74.7 rows=1 loops=1)
    -> Table scan on people  (cost=21939 rows=197928) (actual time=0.0479..60.9 rows=200000 loops=1)
```

Sau khi có index:

```text
-> Index lookup on people using idx_email (email='user150000@example.com')  (cost=1.1 rows=1) (actual time=0.0178..0.0191 rows=1 loops=1)
```

- Đọc **từ dòng thụt vào sâu nhất** trở ra.
- `cost`, `rows` trong ngoặc đầu là ước lượng. `actual time`, `rows` trong ngoặc sau là **thực tế**, thời gian tính bằng mili giây.
- So `rows` ước lượng với `rows` thực tế: lệch quá nhiều là dấu hiệu nên chạy `ANALYZE TABLE`.

> [!CAUTION]
> `EXPLAIN ANALYZE` chạy thật nên câu mất 10 phút thì nó cũng mất 10 phút. Cẩn thận khi dùng trên máy chủ đang phục vụ người dùng.

---

## 17. Phân trang tối ưu

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 17.1. Vì sao OFFSET lớn thì chậm?

**Ví dụ:** lấy 50 đơn hàng trong khoảng 2018 tới 2022, mới nhất trước, bỏ qua 150.000 đơn đầu. Đã có index ở `order_date`:

```sql
CREATE INDEX idx_order_date ON orders (order_date);
ANALYZE TABLE orders;

EXPLAIN SELECT * FROM orders
WHERE order_date BETWEEN '2018-01-01' AND '2022-12-31'
ORDER BY order_date DESC
LIMIT 50 OFFSET 150000;
```

**Kết quả:**

```text
+--------+------+----------------+------+---------+--------+-----------------------------+
| table  | type | possible_keys  | key  | key_len | rows   | Extra                       |
+--------+------+----------------+------+---------+--------+-----------------------------+
| orders | ALL  | idx_order_date | NULL | NULL    | 496268 | Using where; Using filesort |
+--------+------+----------------+------+---------+--------+-----------------------------+
```

`OFFSET 150000` không có nghĩa là nhảy tới dòng 150.001. MySQL phải **đi qua đủ 150.050 dòng** rồi vứt đi 150.000 dòng. Nếu đi theo index thì mỗi dòng còn phải tra ngược về bảng lấy `*`, đắt tới mức MySQL bỏ luôn index, quét cả bảng rồi tự sắp xếp.

### 17.2. Cách 1: chỉ lấy id trước, tra bảng sau

**Ví dụ:** truy vấn con chỉ lấy `id`, nên `idx_order_date` là **covering index** (có sẵn khóa chính). Bỏ qua 150.000 dòng chỉ là đi trên index, rất nhẹ. Sau đó mới tra về bảng đúng **50 lần**:

```sql
EXPLAIN SELECT o.*
FROM orders AS o
INNER JOIN (
    SELECT id FROM orders
    WHERE order_date BETWEEN '2018-01-01' AND '2022-12-31'
    ORDER BY order_date DESC, id DESC
    LIMIT 50 OFFSET 150000
) AS t ON o.id = t.id
ORDER BY o.order_date DESC, o.id DESC;
```

**Kết quả:**

```text
+------------+--------+----------------+----------------+---------+--------+-----------------------------------------------+
| table      | type   | possible_keys  | key            | key_len | rows   | Extra                                         |
+------------+--------+----------------+----------------+---------+--------+-----------------------------------------------+
| <derived2> | ALL    | NULL           | NULL           | NULL    | 150050 | Using temporary; Using filesort               |
| o          | eq_ref | PRIMARY        | PRIMARY        | 4       | 1      | NULL                                          |
| orders     | range  | idx_order_date | idx_order_date | 5       | 248134 | Using where; Backward index scan; Using index |
+------------+--------+----------------+----------------+---------+--------+-----------------------------------------------+
```

Kỹ thuật này gọi là **deferred join**.

> [!NOTE]
> **Đừng quên `ORDER BY` ở câu bên ngoài.** Sau khi `JOIN`, thứ tự của bảng ảo **không được bảo đảm** giữ nguyên, nên phải sắp xếp lại 50 dòng cuối cùng (rất nhanh). Cũng nên thêm `id` vào `ORDER BY` để các đơn trùng thời điểm luôn theo một thứ tự cố định, tránh lặp dòng giữa các trang ([bài 4, mục 2.7](./04-sorting-and-grouping.md#27-limit-và-offset)). Lưu ý thêm: `order_date` kiểu `DATETIME` nên `BETWEEN ... AND '2022-12-31'` chỉ lấy tới 0 giờ ngày 31.

### 17.3. Cách 2: nhớ vị trí cuối, không dùng OFFSET

Trang trước kết thúc ở đơn nào thì trang sau **bắt đầu từ sau đơn đó**. Ứng dụng gửi kèm `order_date` và `id` của dòng cuối cùng đã xem:

```sql
EXPLAIN SELECT * FROM orders
WHERE order_date BETWEEN '2018-01-01' AND '2022-12-31'
  AND (order_date < '2020-11-12 03:37:28'
       OR (order_date = '2020-11-12 03:37:28' AND id < 403760))
ORDER BY order_date DESC, id DESC
LIMIT 50;
```

**Kết quả:**

```text
+--------+-------+------------------------+----------------+---------+--------+--------------------------------------------+
| table  | type  | possible_keys          | key            | key_len | rows   | Extra                                      |
+--------+-------+------------------------+----------------+---------+--------+--------------------------------------------+
| orders | range | PRIMARY,idx_order_date | idx_order_date | 9       | 248135 | Using index condition; Backward index scan |
+--------+-------+------------------------+----------------+---------+--------+--------------------------------------------+
```

MySQL dùng index nhảy thẳng tới vị trí cần, đọc đúng 50 dòng. Cách này gọi là **keyset pagination** (hoặc cursor pagination, seek method).

Đã kiểm tra: kết quả trùng khớp hoàn toàn với trang tiếp theo nếu dùng `OFFSET 150050`.

### 17.4. So sánh

| Cách | Thời gian ở trang 3.001 | Ưu điểm | Nhược điểm |
| :--- | ---: | :--- | :--- |
| `LIMIT OFFSET` thường | 341 ms | Đơn giản, nhảy tới trang bất kỳ | Càng về sau càng chậm |
| Deferred join | 60 ms | Vẫn nhảy được tới trang bất kỳ | Vẫn chậm dần, chỉ là chậm ít hơn |
| Keyset | **1,2 ms** | Trang nào cũng nhanh như nhau | Chỉ đi được trang trước, trang sau |

![OFFSET thường tra bảng quá nhiều, deferred join chỉ đi trên index, keyset nhảy thẳng tới vị trí](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/07-pagination-offset.png)

Trang web có số trang (1, 2, 3...) thì dùng deferred join. Danh sách cuộn vô hạn như mạng xã hội thì dùng keyset. Trong Spring Data, `Pageable` tương ứng với `OFFSET`, còn `ScrollPosition.keyset()` tương ứng với keyset.

```sql
DROP INDEX idx_order_date ON orders;
```

---

## 18. Lỗi thường gặp

| # | Lỗi | Hậu quả | Cách đúng |
| :---: | :--- | :--- | :--- |
| 1 | Đánh index mọi cột | Ghi chậm, tốn dung lượng, phần lớn không dùng tới | Tạo theo câu truy vấn thật |
| 2 | Tạo index một cột `gender`, `is_active` | Không giúp gì, có khi chậm hơn | Đưa vào composite index |
| 3 | `(a, b)` nhưng tìm chỉ theo `b` | Quét bảng | Đổi thứ tự, hoặc thêm index `(b)` |
| 4 | Đặt cột khoảng trước cột bằng | Phải duyệt nhiều hơn cần thiết | Bằng trước, khoảng sau |
| 5 | Đặt hàm, phép tính lên cột trong `WHERE` | Quét bảng | Để cột đứng một mình |
| 6 | So cột chuỗi với số | Quét bảng | Thêm dấu nháy |
| 7 | `LIKE '%abc'` và mong dùng index | Quét bảng | Full-text, cột đảo ngược |
| 8 | Dùng `*từ*` trong full-text như `LIKE` | Ra rỗng | `từ*`, chỉ tìm được phần đầu của từ |
| 9 | UUID v4 làm khóa chính | Bảng phình to, thêm chậm | `AUTO_INCREMENT`, UUID v7, ULID |
| 10 | `SELECT *` ở câu chạy nhiều | Mất cơ hội dùng covering index | Chỉ lấy cột cần |
| 11 | Có `(a, b)` rồi còn tạo `(a)` | Index thừa | Xóa bớt, trừ khi cần `ORDER BY id` |
| 12 | `USING HASH` trên InnoDB | Vẫn là B+ tree, chỉ có ghi chú | Hiểu đúng, không cần ghi |
| 13 | Thấy MySQL không dùng index rồi `FORCE INDEX` ngay | Có thể chậm hơn | Đo cả hai cách, thử `ANALYZE TABLE` trước |
| 14 | Kết luận từ bảng vài dòng | Bảng nhỏ luôn nhanh, luôn quét bảng | Thử với dữ liệu lớn như thật |
| 15 | `OFFSET` hàng trăm nghìn | Trang sau rất chậm | Deferred join, keyset |
| 16 | Tạo index trên bảng rất lớn giữa giờ cao điểm | Tốn tài nguyên, ảnh hưởng người dùng | Chạy lúc vắng, thử ở môi trường thử nghiệm trước |

---

## 19. Tổng hợp cú pháp

| Mục đích | Cú pháp |
| :--- | :--- |
| Tạo index | `CREATE INDEX idx ON t (a);` |
| Unique index | `CREATE UNIQUE INDEX idx ON t (a);` |
| Composite index | `CREATE INDEX idx ON t (a, b, c);` |
| Prefix index | `CREATE INDEX idx ON t (a(10));` |
| Index có chiều | `CREATE INDEX idx ON t (a ASC, b DESC);` |
| Functional index (8.0.13+) | `CREATE INDEX idx ON t ((MONTH(d)));` |
| Full-text index | `CREATE FULLTEXT INDEX idx ON t (a, b);` |
| Tìm full-text | `WHERE MATCH(a, b) AGAINST('từ khóa' IN BOOLEAN MODE)` |
| Xem index của bảng | `SHOW INDEX FROM t;` |
| Xóa index | `DROP INDEX idx ON t;` |
| Ẩn, hiện index | `ALTER TABLE t ALTER INDEX idx INVISIBLE;` hoặc `VISIBLE` |
| Xem kế hoạch thực thi | `EXPLAIN SELECT ...;` |
| Chạy và đo từng bước (8.0.18+) | `EXPLAIN ANALYZE SELECT ...;` |
| Ép dùng, ép bỏ index | `FROM t FORCE INDEX (idx)`, `FROM t IGNORE INDEX (idx)` |
| Cập nhật thống kê | `ANALYZE TABLE t;` |
| Tìm index thừa | `SELECT * FROM sys.schema_redundant_indexes;` |
| Tìm index không ai dùng | `SELECT * FROM sys.schema_unused_indexes;` |

---

## 20. Tóm tắt nhanh

> [!NOTE]
> - Index là **danh sách đã sắp xếp** gồm khóa và con trỏ. Đọc nhanh hơn, đổi lại **ghi chậm hơn và tốn chỗ**.
> - InnoDB dùng **B+ tree**: mỗi nút là một trang 16 KB, dữ liệu ở nút lá, các nút lá nối nhau. 3 tầng chứa được hơn 100 triệu dòng.
> - **Clustered index** là chính bảng, sắp theo khóa chính, mỗi bảng một cái. **Secondary index** chứa khóa chính, phải tra ngược về bảng để lấy các cột khác.
> - Khóa chính nên **nhỏ và tăng dần**, tránh UUID v4.
> - Index có ích khi câu truy vấn lấy **ít dòng**, vượt khoảng 10% bảng thì quét bảng thường nhanh hơn.
> - **Composite index** dùng từ **trái sang phải**, dừng ở điều kiện khoảng đầu tiên. Cột so sánh **bằng đứng trước, khoảng đứng sau**.
> - **Covering index** (`Using index`) có đủ mọi cột cần thiết, bỏ được bước tra về bảng.
> - Mất index khi: đặt hàm lên cột, `LIKE '%abc'`, so cột chuỗi với số.
> - **Full-text** tìm theo từ, không tìm được phần giữa của từ. **Hash** chỉ hợp với `=`. **Partial index** không có trên MySQL.
> - Bắt đầu từ **câu truy vấn thật**, kiểm tra bằng **`EXPLAIN`**, đo trên dữ liệu lớn.
> - `OFFSET` lớn thì chậm, thay bằng **deferred join** hoặc **keyset**.

---

## 21. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.
>
> Các ví dụ trong bài đã thêm và sửa dữ liệu, nên hãy chạy lại script ở [mục 1](#1-chuẩn-bị-dữ-liệu) trước khi làm để kết quả giống lời giải.

### 21.1. Dễ: Index nào được dùng?

Bảng `orders` có composite index `(user_id, status, order_date)`. Với mỗi điều kiện, index này dùng được **bao nhiêu cột** để tìm?

1. `WHERE user_id = 5`
2. `WHERE status = 'Hoàn thành'`
3. `WHERE user_id = 5 AND status = 'Hoàn thành'`
4. `WHERE user_id = 5 AND order_date >= '2024-01-01'`
5. `WHERE status = 'Hoàn thành' AND user_id = 5`

<details>
<summary><b>Gợi ý</b></summary>

Index giống danh bạ xếp theo họ, rồi tên đệm, rồi tên. Phải dùng liên tục từ **trái sang**. Thứ tự viết trong `WHERE` không quan trọng.

</details>

<details>
<summary><b>Lời giải</b></summary>

| Câu | Số cột dùng để tìm | Vì sao |
| :---: | :---: | :--- |
| 1 | 1 | Có cột đầu tiên |
| 2 | 0 | Bỏ qua cột đầu, như tìm người theo tên đệm trong danh bạ |
| 3 | 2 | Hai cột đầu liên tục |
| 4 | 1 | Thiếu `status` ở giữa, chỉ tìm được theo `user_id`, còn ngày thì lọc sau |
| 5 | 2 | Giống câu 3, MySQL tự sắp lại điều kiện |

Tự kiểm tra bằng cột `key_len` của `EXPLAIN`: câu 1 và 4 là **4** (chỉ `user_id`), câu 3 và 5 là **86** (cả `user_id` lẫn `status`).

Có hai ngoại lệ đáng biết. Ở câu 2, MySQL đôi khi vẫn dùng index bằng cách quét cả index hoặc nhảy qua từng giá trị của cột đầu (*skip scan*). Ở câu 4, điều kiện ngày được kiểm tra ngay trên index trước khi về bảng (*index condition pushdown*).

</details>

### 21.2. Vừa: Cứu một câu truy vấn chậm

Hai câu dưới đây đều phải xem cả 200.000 dòng, dù đã có index `idx_birthday` trên cột `birthday`. Viết lại để nhảy thẳng tới đúng chỗ, rồi so bằng `EXPLAIN`.

```sql
SELECT COUNT(*) FROM people WHERE YEAR(birthday) = 1990;
SELECT COUNT(*) FROM people WHERE DATE_ADD(birthday, INTERVAL 1 DAY) = '1990-06-02';
```

<details>
<summary><b>Gợi ý</b></summary>

Cột phải đứng **một mình** ở một vế. Chuyển mọi phép tính sang vế bên kia, hoặc đổi thành một khoảng ngày.

</details>

<details>
<summary><b>Lời giải</b></summary>

Tạo index nếu chưa có:

```sql
CREATE INDEX idx_birthday ON people (birthday);
```

Hai câu viết lại:

```sql
SELECT COUNT(*) FROM people WHERE birthday >= '1990-01-01' AND birthday < '1991-01-01';
SELECT COUNT(*) FROM people WHERE birthday = '1990-06-01';
```

So hai cách viết của câu đầu:

```sql
EXPLAIN SELECT COUNT(*) FROM people WHERE YEAR(birthday) = 1990;
EXPLAIN SELECT COUNT(*) FROM people WHERE birthday >= '1990-01-01' AND birthday < '1991-01-01';
```

**Kết quả:**

```text
+--------+-------+---------------+--------------+---------+--------+--------------------------+
| table  | type  | possible_keys | key          | key_len | rows   | Extra                    |
+--------+-------+---------------+--------------+---------+--------+--------------------------+
| people | index | NULL          | idx_birthday | 3       | 198187 | Using where; Using index |
+--------+-------+---------------+--------------+---------+--------+--------------------------+
1 row in set
+--------+-------+---------------+--------------+---------+------+--------------------------+
| table  | type  | possible_keys | key          | key_len | rows | Extra                    |
+--------+-------+---------------+--------------+---------+------+--------------------------+
| people | range | idx_birthday  | idx_birthday | 3       | 4646 | Using where; Using index |
+--------+-------+---------------+--------------+---------+------+--------------------------+
1 row in set
```

Cách cũ có `type = index`: vẫn phải đi hết index. Cách mới có `type = range`: nhảy thẳng tới năm 1990 rồi dừng. Hai câu trả về cùng một con số, chỉ khác lượng việc phải làm. Xong thì dọn: `DROP INDEX idx_birthday ON people;`.

</details>

### 21.3. Khó: Thiết kế index cho màn hình đơn hàng

Màn hình "Đơn hàng của tôi" chạy câu này rất thường xuyên:

```sql
SELECT id, order_date, amount
FROM orders
WHERE user_id = 42 AND status = 'Hoàn thành'
ORDER BY order_date DESC
LIMIT 10;
```

Đề xuất **một** index, giải thích thứ tự cột, rồi chứng minh bằng `EXPLAIN` rằng không còn bước sắp xếp.

<details>
<summary><b>Gợi ý</b></summary>

Công thức: cột so sánh **bằng** đứng trước, cột **sắp xếp** đứng sau. Muốn khỏi về bảng thì thêm nốt cột cần lấy.

</details>

<details>
<summary><b>Lời giải</b></summary>

Trước khi có index:

```sql
EXPLAIN SELECT id, order_date, amount FROM orders
WHERE user_id = 42 AND status = 'Hoàn thành' ORDER BY order_date DESC LIMIT 10;
```

**Kết quả:**

```text
+--------+------+---------------+------+---------+--------+-----------------------------+
| table  | type | possible_keys | key  | key_len | rows   | Extra                       |
+--------+------+---------------+------+---------+--------+-----------------------------+
| orders | ALL  | NULL          | NULL | NULL    | 496814 | Using where; Using filesort |
+--------+------+---------------+------+---------+--------+-----------------------------+
1 row in set
```

Tạo index rồi chạy lại đúng câu đó:

```sql
CREATE INDEX idx_user_status_date ON orders (user_id, status, order_date, amount);
```

```sql
EXPLAIN SELECT id, order_date, amount FROM orders
WHERE user_id = 42 AND status = 'Hoàn thành' ORDER BY order_date DESC LIMIT 10;
```

**Kết quả:**

```text
+--------+------+----------------------+----------------------+---------+------+----------------------------------+
| table  | type | possible_keys        | key                  | key_len | rows | Extra                            |
+--------+------+----------------------+----------------------+---------+------+----------------------------------+
| orders | ref  | idx_user_status_date | idx_user_status_date | 86      |   79 | Backward index scan; Using index |
+--------+------+----------------------+----------------------+---------+------+----------------------------------+
1 row in set
```

- `user_id`, `status` so sánh bằng nên đứng đầu, thu hẹp ngay từ nửa triệu dòng còn vài chục đơn.
- `order_date` đứng thứ ba: trong nhóm đó, các đơn **đã xếp sẵn** theo ngày, đọc ngược là được mới nhất trước. `Using filesort` biến mất.
- `amount` đứng cuối để có đủ cột cần lấy (`id` luôn có sẵn trong secondary index), nên `Extra` hiện `Using index`: không cần về bảng.

Đổi thứ tự thành `(order_date, user_id, status)` thì phải lướt qua đơn của **mọi** người, theo ngày, cho tới khi gom đủ 10 đơn của người số 42. Dọn: `DROP INDEX idx_user_status_date ON orders;`.

</details>

### 21.4. Luyện thêm: năm câu đoán kết quả

Che đáp án lại, viết kết quả ra giấy rồi mới mở. Mỗi câu gài đúng một chỗ hay nhầm.

Chạy lại script ở [mục 1](#1-chuẩn-bị-dữ-liệu) cho sạch, rồi tạo ba index này. Với mỗi câu, hãy đoán MySQL dùng index nào:

```sql
CREATE UNIQUE INDEX uk_email ON people (email);
CREATE INDEX idx_name ON people (last_name, first_name);
CREATE INDEX idx_birthday ON people (birthday);
```

**Câu 1.**

```sql
EXPLAIN SELECT * FROM people WHERE first_name = 'Anna';
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+--------+------+---------------+------+---------+--------+-------------+
| table  | type | possible_keys | key  | key_len | rows   | Extra       |
+--------+------+---------------+------+---------+--------+-------------+
| people | ALL  | NULL          | NULL | NULL    | 197837 | Using where |
+--------+------+---------------+------+---------+--------+-------------+
1 row in set
```

Không dùng index nào: `idx_name` xếp theo `last_name` trước, thiếu cột đầu thì giống tìm trong danh bạ mà chỉ biết tên, không biết họ. `type = ALL` là đọc cả bảng.

</details>

**Câu 2.**

```sql
EXPLAIN SELECT last_name, first_name FROM people WHERE first_name = 'Anna';
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+--------+-------+---------------+----------+---------+-------+----------------------------------------+
| table  | type  | possible_keys | key      | key_len | rows  | Extra                                  |
+--------+-------+---------------+----------+---------+-------+----------------------------------------+
| people | range | idx_name      | idx_name |     404 | 19783 | Using where; Using index for skip scan |
+--------+-------+---------------+----------+---------+-------+----------------------------------------+
1 row in set
```

Cùng điều kiện như câu 1, chỉ khác các cột lấy ra. Mọi cột cần lấy đều có sẵn trong `idx_name`, và chỉ có khoảng 500 họ khác nhau, nên MySQL dùng **skip scan**: nhảy tới từng họ rồi tìm `Anna` trong họ đó. Đây là ngoại lệ đã nhắc ở [mục 8](#8-composite-index), đừng thiết kế index dựa vào nó. Trên phiên bản khác, bạn có thể thấy `type = index`, tức là đọc trọn index.

</details>

**Câu 3.**

```sql
EXPLAIN SELECT * FROM people WHERE YEAR(birthday) = 1990;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+--------+------+---------------+------+---------+--------+-------------+
| table  | type | possible_keys | key  | key_len | rows   | Extra       |
+--------+------+---------------+------+---------+--------+-------------+
| people | ALL  | NULL          | NULL | NULL    | 197837 | Using where |
+--------+------+---------------+------+---------+--------+-------------+
1 row in set
```

Có index trên `birthday` mà không dùng được, vì cột bị bọc trong hàm. Index xếp theo ngày sinh, không xếp theo kết quả của `YEAR`. Viết lại thành khoảng: `birthday >= '1990-01-01' AND birthday < '1991-01-01'`.

</details>

**Câu 4.**

```sql
EXPLAIN SELECT * FROM people WHERE last_name LIKE 'Smithf%';
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+--------+-------+---------------+----------+---------+------+-----------------------+
| table  | type  | possible_keys | key      | key_len | rows | Extra                 |
+--------+-------+---------------+----------+---------+------+-----------------------+
| people | range | idx_name      | idx_name |     202 |  781 | Using index condition |
+--------+-------+---------------+----------+---------+------+-----------------------+
1 row in set
```

Biết phần đầu thì nhảy thẳng tới chỗ đó trong index được, nên `type = range`. Đổi thành `LIKE '%field'` thì mất phần đầu, phải đọc cả bảng.

</details>

**Câu 5.**

```sql
EXPLAIN SELECT * FROM people WHERE email = 12345;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+--------+------+---------------+------+---------+--------+-------------+
| table  | type | possible_keys | key  | key_len | rows   | Extra       |
+--------+------+---------------+------+---------+--------+-------------+
| people | ALL  | uk_email      | NULL | NULL    | 197837 | Using where |
+--------+------+---------------+------+---------+--------+-------------+
1 row in set
```

Cột `email` là chuỗi mà lại so với số, nên MySQL phải đổi **từng email** sang số rồi mới so, giống như bọc cột trong một hàm. Index bị bỏ qua. Luôn để giá trị đúng kiểu của cột: `email = '12345'`.

</details>

---

## 22. Câu hỏi ôn tập

> Tự trả lời trước rồi bấm vào từng câu để xem đáp án.

### Khái niệm và cấu trúc

<details>
<summary><b>Câu 1:</b> Index là gì? Vì sao giúp tìm nhanh hơn?</summary>

Là cấu trúc dữ liệu riêng, lưu bản sao giá trị của một hoặc vài cột đã được sắp xếp, kèm con trỏ tới dòng tương ứng. Nhờ đã sắp xếp, MySQL đi theo cây để tới thẳng vị trí cần tìm thay vì đọc cả bảng.

</details>

<details>
<summary><b>Câu 2:</b> Index có nhược điểm gì? Vì sao không đánh index mọi cột?</summary>

Mỗi lần thêm, xóa, sửa cột có index thì phải cập nhật cả index, nên ghi chậm hơn, và index tốn dung lượng. Trong bài, bảng có 5 index thêm dữ liệu chậm hơn khoảng 3 lần so với không có index, và phần index nặng gần gấp đôi dữ liệu.

</details>

<details>
<summary><b>Câu 3:</b> B+ tree có những đặc điểm gì?</summary>

Dữ liệu chỉ nằm ở nút lá, nút phía trên chỉ chứa khóa chỉ đường. Các nút lá nối với nhau nên quét khoảng nhanh. Mọi nút lá cùng độ sâu, cây tự cân bằng, tìm kiếm có độ phức tạp O(log n).

</details>

<details>
<summary><b>Câu 4:</b> Vì sao database dùng B+ tree mà không dùng cây nhị phân tìm kiếm?</summary>

Mỗi nút B+ tree là một trang 16 KB với khoảng 1.000 nhánh nên cây rất thấp, 3 tầng chứa được hơn 100 triệu dòng, tức là chỉ cần đọc khoảng 3 trang. Cây nhị phân chỉ có 2 nhánh nên cao khoảng 19 tầng với 500.000 dòng, tốn nhiều lần đọc đĩa hơn.

</details>

<details>
<summary><b>Câu 5:</b> Page split là gì? Khi nào xảy ra?</summary>

Là việc tách một trang đã đầy thành hai trang để có chỗ cho khóa mới, đồng thời đưa một khóa lên nút cha. Nếu nút cha cũng đầy thì cha tách tiếp, có thể lan tới gốc và làm cây cao thêm một tầng.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao không nên dùng UUID v4 làm khóa chính?</summary>

UUID v4 ngẫu nhiên nên dòng mới rơi vào giữa cây, gây nhiều page split, các trang bị thưa, bảng phình to và ghi chậm. Ngoài ra UUID dài làm mọi secondary index to theo, vì index nào cũng chứa khóa chính. Nên dùng `AUTO_INCREMENT`, hoặc UUID v7, ULID có phần đầu tăng theo thời gian.

</details>

<details>
<summary><b>Câu 7:</b> Clustered index và secondary index khác nhau thế nào?</summary>

Clustered index là chính bảng dữ liệu, sắp theo khóa chính, nút lá chứa toàn bộ dòng, mỗi bảng có đúng một. Secondary index là cây riêng, nút lá chỉ chứa cột được đánh index và khóa chính, mỗi bảng có thể có nhiều.

</details>

<details>
<summary><b>Câu 8:</b> Mô tả các bước khi chạy <code>SELECT * FROM users WHERE name = 'Suzanne'</code> với index ở <code>name</code>.</summary>

Tìm `'Suzanne'` trong secondary index để lấy khóa chính `id = 8`, rồi tìm `id = 8` trong clustered index để lấy đủ các cột. Bước thứ hai gọi là tra ngược về bảng (table lookup).

</details>

<details>
<summary><b>Câu 9:</b> Có cần unique index khi đã kiểm tra email trùng trong code Java không?</summary>

Có. Hai yêu cầu gửi cùng lúc có thể cùng kiểm tra thấy chưa có rồi cùng thêm. Unique index ở database mới bảo đảm chắc chắn không trùng.

</details>

### Chọn index

<details>
<summary><b>Câu 10:</b> Selectivity là gì? Cột nào nên và không nên đánh index theo tiêu chí này?</summary>

Là số giá trị khác nhau chia cho tổng số dòng. Cột có selectivity cao như email, mã đơn hàng thì nên đánh index. Cột có selectivity thấp như giới tính thì không nên đánh index một mình.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao có index mà MySQL vẫn quét toàn bộ bảng?</summary>

Có thể vì câu truy vấn lấy quá nhiều dòng (thường trên khoảng 10 tới 20%), khi đó tra ngược về bảng từng dòng đắt hơn đọc tuần tự cả bảng. Hoặc vì cách viết làm mất index (đặt hàm lên cột, `LIKE '%abc'`, khác kiểu dữ liệu), hoặc thống kê đã cũ, hoặc bảng quá nhỏ.

</details>

<details>
<summary><b>Câu 12:</b> Prefix index là gì? Ưu và nhược điểm?</summary>

Là index chỉ lưu `N` ký tự đầu của cột, ví dụ `email(10)`. Ưu điểm là nhỏ hơn. Nhược điểm là kém chọn lọc hơn, phải về bảng kiểm tra lại, không dùng được cho `ORDER BY`, `GROUP BY` và covering index.

</details>

<details>
<summary><b>Câu 13:</b> Quy tắc leftmost prefix là gì? Index <code>(a, b, c)</code> dùng được cho những điều kiện nào?</summary>

Index chỉ dùng được từ cột trái nhất, theo thứ tự, không bỏ qua cột. `(a, b, c)` phục vụ được điều kiện trên `a`, trên `a, b`, và trên `a, b, c`. Điều kiện chỉ trên `b`, chỉ trên `c`, hoặc `b, c` thì không thu hẹp được.

</details>

<details>
<summary><b>Câu 14:</b> Với index <code>(a, b, c)</code>, câu <code>WHERE a = 1 AND b &gt; 5 AND c = 3</code> dùng được tới cột nào?</summary>

Thu hẹp phạm vi bằng `a` và `b`, dừng ở `b` vì là điều kiện khoảng. Cột `c` không thu hẹp thêm được, chỉ dùng để lọc bớt ngay trên index trước khi tra về bảng (index condition pushdown). Nếu câu này chạy nhiều, index `(a, c, b)` tốt hơn.

</details>

<details>
<summary><b>Câu 15:</b> Thứ tự các điều kiện viết trong <code>WHERE</code> có ảnh hưởng tới việc dùng composite index không?</summary>

Không. MySQL tự sắp xếp lại điều kiện. Chỉ thứ tự các cột khai báo trong index mới quan trọng.

</details>

<details>
<summary><b>Câu 16:</b> Xếp thứ tự cột trong composite index theo nguyên tắc nào?</summary>

Cột so sánh bằng đứng trước, cột so sánh khoảng đứng sau cùng. Ưu tiên cột dùng chung cho nhiều câu truy vấn, và các câu chạy thường xuyên. Cột trong `ORDER BY` đặt ngay sau các cột so sánh bằng.

</details>

<details>
<summary><b>Câu 17:</b> Ứng dụng hay tìm theo phòng ban, và theo phòng ban kèm chức vụ. Cần tạo mấy index?</summary>

Một index `(department_id, position)` là đủ. Nhờ leftmost prefix, nó phục vụ cả câu chỉ tìm theo phòng ban.

</details>

<details>
<summary><b>Câu 18:</b> Covering index là gì? Nhận biết trong <code>EXPLAIN</code> thế nào?</summary>

Là index chứa đủ mọi cột mà câu truy vấn cần, nên MySQL trả kết quả ngay từ index, không phải tra ngược về bảng. Nhận biết bằng `Using index` ở cột `Extra`.

</details>

### Cách viết truy vấn

<details>
<summary><b>Câu 19:</b> Vì sao <code>WHERE YEAR(order_date) = 2024</code> không dùng được index ở <code>order_date</code>? Viết lại thế nào?</summary>

Index sắp theo giá trị gốc của cột, không theo kết quả của hàm, nên MySQL phải tính hàm cho từng dòng. Viết lại: `WHERE order_date >= '2024-01-01' AND order_date < '2025-01-01'`.

</details>

<details>
<summary><b>Câu 20:</b> Functional index là gì? Khi nào cần dùng?</summary>

Là index trên kết quả của một biểu thức, có từ MySQL 8.0.13, ví dụ `CREATE INDEX i ON people ((MONTH(birthday)), (DAY(birthday)))`. Dùng khi không thể viết lại điều kiện để cột đứng một mình, như tìm người có sinh nhật hôm nay.

</details>

<details>
<summary><b>Câu 21:</b> <code>LIKE 'abc%'</code>, <code>LIKE '%abc'</code>, <code>LIKE 'a%c'</code> dùng index thế nào?</summary>

`'abc%'` dùng được index. `'%abc'` không dùng được vì không biết ký tự đầu. `'a%c'` chỉ dùng được phần trước dấu `%` đầu tiên, tức là `a`.

</details>

<details>
<summary><b>Câu 22:</b> Cột <code>phone</code> kiểu <code>VARCHAR</code> có index. Vì sao <code>WHERE phone = 0900000123</code> vẫn quét bảng?</summary>

So chuỗi với số thì MySQL đổi từng giá trị `phone` thành số, tương đương đặt hàm lên cột nên không dùng được index. Phải viết `phone = '0900000123'`.

</details>

<details>
<summary><b>Câu 23:</b> Full-text index khác <code>LIKE '%từ%'</code> thế nào?</summary>

Full-text tách văn bản thành từ và lưu mỗi từ kèm danh sách dòng chứa nó, nên tìm rất nhanh và xếp hạng được theo độ liên quan. Nhưng nó chỉ khớp cả từ hoặc phần đầu của từ (`cook*`), không tìm được chuỗi nằm giữa từ như `LIKE`.

</details>

<details>
<summary><b>Câu 24:</b> Đã có index <code>(first_name, last_name, birthday)</code> thì index <code>(first_name)</code> có thừa không?</summary>

Thường là thừa. Ngoại lệ là câu `WHERE first_name = ? ORDER BY id`: index ngắn thực chất là `(first_name, id)` nên có sẵn thứ tự `id`, còn index dài thì phải `filesort`.

</details>

### Thực hành và tối ưu

<details>
<summary><b>Câu 25:</b> Trong <code>EXPLAIN</code>, cần nhìn những cột nào trước?</summary>

`type` (tránh `ALL` trên bảng lớn), `key` (index nào được chọn), `rows` (ước lượng số dòng phải đọc), và `Extra` (`Using index` là tốt, `Using filesort`, `Using temporary` là cần xem lại). `key_len` cho biết composite index được dùng tới cột nào.

</details>

<details>
<summary><b>Câu 26:</b> <code>ANALYZE TABLE</code> dùng để làm gì? Khi nào cần chạy?</summary>

Cập nhật thống kê để bộ tối ưu ước lượng đúng. Chạy sau khi thêm, xóa nhiều dữ liệu, thêm index, hoặc khi `EXPLAIN` cho số `rows` lệch xa thực tế.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao <code>LIMIT 50 OFFSET 150000</code> chậm?</summary>

MySQL phải đi qua đủ 150.050 dòng rồi bỏ 150.000 dòng đầu, không nhảy thẳng được. Nếu lấy `*` thì mỗi dòng còn phải tra về bảng.

</details>

<details>
<summary><b>Câu 28:</b> Nêu hai cách tối ưu phân trang với <code>OFFSET</code> lớn.</summary>

Deferred join: truy vấn con chỉ lấy `id` trên covering index rồi nối lại với bảng để lấy đủ cột cho 50 dòng. Keyset pagination: nhớ giá trị của dòng cuối trang trước và viết `WHERE order_date < ...` thay cho `OFFSET`, trang nào cũng nhanh, nhưng không nhảy tới trang bất kỳ được.

</details>

<details>
<summary><b>Câu 29:</b> Muốn xóa một index đang có trên hệ thống thật mà chưa chắc có ai dùng, nên làm thế nào?</summary>

Đổi index sang `INVISIBLE` trước để bộ tối ưu không dùng tới, theo dõi vài ngày. Không có vấn đề thì xóa, có vấn đề thì đổi lại `VISIBLE` ngay mà không phải tạo lại.

</details>

<details>
<summary><b>Câu 30:</b> Một câu truy vấn chạy chậm, bạn xử lý theo các bước nào?</summary>

Chạy `EXPLAIN` để xem có quét bảng không, kiểm tra cách viết có làm mất index không và viết lại nếu được. Nếu câu chỉ lấy ít dòng thì tạo hoặc mở rộng composite index phù hợp. Sau đó chạy lại `EXPLAIN` và đo thời gian trên dữ liệu đủ lớn để xác nhận.

</details>

> [!TIP]
> **Muốn đi sâu hơn:** phần [Hiệu năng](../performance/01-innodb-architecture.md) đi tiếp từ đây: bên trong InnoDB, [đọc kế hoạch thực thi](../performance/02-execution-plans.md), [mười cách làm câu truy vấn nhanh hơn](../performance/03-query-optimization.md), [phân trang](../performance/04-pagination.md), [partition](../performance/05-partitioning.md).

---

| [« Bài 6: Truy vấn con](./06-subqueries.md) | [Về đầu trang](#bài-7-chỉ-mục-indexes) | [Bài 8: Giao dịch »](./08-transactions.md) |
| :--- | :---: | ---: |
