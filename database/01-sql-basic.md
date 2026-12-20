# SQL cơ bản (MySQL)

> **SESSION 1 · Database · SQL**
>
> SQL là kỹ năng gần như bắt buộc với mọi vị trí lập trình viên backend, kể cả thực tập sinh. Bài này đi từ khái niệm cơ sở dữ liệu, kiểu dữ liệu, ràng buộc toàn vẹn đến câu truy vấn `SELECT ... FROM ... WHERE`, là nền tảng để học tiếp `JOIN`, `GROUP BY`, truy vấn con và giao dịch ở các bài sau.

**Sau bài này bạn sẽ nắm được:**

- [x] Cơ sở dữ liệu, hệ quản trị cơ sở dữ liệu, bảng, dòng, cột và các nhóm lệnh DDL, DML
- [x] Chọn kiểu dữ liệu phù hợp: số nguyên, `DECIMAL`, `CHAR`, `VARCHAR`, `DATE`, `DATETIME`, `TIMESTAMP`
- [x] Toán tử so sánh, toán tử logic, thứ tự ưu tiên và cách xử lý `NULL`
- [x] Tạo bảng với khóa chính, khóa ngoại, `NOT NULL`, `UNIQUE`, `DEFAULT`, `CHECK`
- [x] Sửa cấu trúc bảng (`ALTER TABLE`), xóa bảng (`DROP TABLE`) và thêm dữ liệu (`INSERT INTO`)
- [x] Viết truy vấn `SELECT`, `DISTINCT`, biểu thức số học, lọc bằng `WHERE`, truy vấn nhiều bảng và đổi tên bằng `AS`

> [!NOTE]
> **Hệ quản trị dùng trong bài:** MySQL 8.0. Mọi câu lệnh và kết quả trong bài đã được chạy thử trên MySQL 8.0.46.
>
> **Cách chạy thử:** dùng MySQL Workbench, phpMyAdmin, DBeaver hoặc cửa sổ dòng lệnh `mysql`. Nếu chạy tuần tự từ đầu, hãy chạy các lệnh `CREATE TABLE` ở [mục 4](#4-tạo-bảng-và-ràng-buộc-toàn-vẹn) và `INSERT` ở [mục 6.3](#63-thêm-nhiều-dòng-trong-một-câu-lệnh) trước, nếu không các truy vấn ở mục 3, 5, 8, 9, 10 sẽ trả về `Empty set` (bảng trống) hoặc báo lỗi bảng chưa tồn tại.

---

## Mục lục

1. [Làm quen với cơ sở dữ liệu và SQL](#1-làm-quen-với-cơ-sở-dữ-liệu-và-sql)
2. [Kiểu dữ liệu](#2-kiểu-dữ-liệu)
3. [Toán tử so sánh và toán tử logic](#3-toán-tử-so-sánh-và-toán-tử-logic)
4. [Tạo bảng và ràng buộc toàn vẹn](#4-tạo-bảng-và-ràng-buộc-toàn-vẹn)
5. [Thay đổi cấu trúc bảng](#5-thay-đổi-cấu-trúc-bảng)
6. [Thêm dữ liệu với INSERT INTO](#6-thêm-dữ-liệu-với-insert-into)
7. [Cấu trúc cơ bản của câu truy vấn](#7-cấu-trúc-cơ-bản-của-câu-truy-vấn)
8. [Mệnh đề SELECT](#8-mệnh-đề-select)
9. [Mệnh đề FROM và WHERE](#9-mệnh-đề-from-và-where)
10. [Toán tử đổi tên AS](#10-toán-tử-đổi-tên-as)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tổng hợp các câu lệnh](#12-tổng-hợp-các-câu-lệnh)
13. [Tóm tắt nhanh](#13-tóm-tắt-nhanh)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## 1. Làm quen với cơ sở dữ liệu và SQL

### 1.1. Dữ liệu và cơ sở dữ liệu

**Dữ liệu** là các thông tin cần lưu lại, ví dụ họ tên sinh viên, điểm thi, số tiền trong một đơn hàng. Khi lượng dữ liệu còn ít ta có thể ghi vào sổ hoặc file Excel, nhưng khi có hàng nghìn, hàng triệu dòng và nhiều người cùng sử dụng thì cần một cách lưu trữ có tổ chức hơn.

**Cơ sở dữ liệu** (database, viết tắt CSDL) là một tập hợp dữ liệu được tổ chức có cấu trúc, lưu trên máy tính để có thể tìm kiếm, thêm, sửa, xóa nhanh chóng và chính xác. Ví dụ cơ sở dữ liệu của một trường đại học lưu thông tin khoa, giảng viên, sinh viên, môn học và kết quả học tập.

### 1.2. Hệ quản trị cơ sở dữ liệu

**Hệ quản trị cơ sở dữ liệu** (DBMS, Database Management System) là phần mềm dùng để tạo, lưu trữ và quản lý cơ sở dữ liệu. Ta không tự mở file dữ liệu ra sửa mà gửi yêu cầu cho hệ quản trị, hệ quản trị thực hiện rồi trả kết quả về.

```mermaid
flowchart LR
    A["Người dùng / Ứng dụng Java"] -- "câu lệnh SQL" --> B["Hệ quản trị CSDL<br/>(MySQL)"]
    B -- "đọc / ghi" --> C[("Cơ sở dữ liệu<br/>(các bảng)")]
    B -- "kết quả" --> A
```

Các hệ quản trị phổ biến:

| Hệ quản trị | Ghi chú |
|---|---|
| **MySQL** | Mã nguồn mở, rất phổ biến trong web, được dùng trong bài này |
| **PostgreSQL** | Mã nguồn mở, mạnh về chuẩn SQL và tính năng nâng cao |
| **SQL Server** | Của Microsoft, phổ biến trong doanh nghiệp dùng .NET |
| **Oracle** | Thương mại, dùng nhiều ở ngân hàng, hệ thống lớn |
| **SQLite** | Nhỏ gọn, lưu cả CSDL trong một file, dùng trong ứng dụng di động |

### 1.3. Cơ sở dữ liệu quan hệ: bảng, dòng, cột

Trong **cơ sở dữ liệu quan hệ**, dữ liệu được lưu trong các **bảng** (table), trông rất giống một trang tính Excel. Ví dụ bảng `instructor` lưu danh sách giảng viên:

```text
+----+-----------------+-----------+--------------+
| id | name            | dept_name | salary       |
+----+-----------------+-----------+--------------+
|  1 | Nguyễn Văn An   | CNTT      | 300000000.00 |
|  2 | Trần Thị Bình   | TOAN      | 336000000.00 |
|  3 | Lê Minh Cường   | CNTT      | 360000000.00 |
|  4 | Phạm Thanh Dung | LY        | 324000000.00 |
+----+-----------------+-----------+--------------+
4 rows in set
```

| Thuật ngữ thực hành | Thuật ngữ lý thuyết | Ý nghĩa | Ví dụ |
|---|---|---|---|
| **Bảng** (table) | **Quan hệ** (relation) | Lưu thông tin về một loại đối tượng | Bảng giảng viên, bảng khoa |
| **Cột** (column) | **Thuộc tính** (attribute) | Một loại thông tin, có kiểu dữ liệu cố định | Cột `name`, cột `salary` |
| **Dòng** (row) | **Bản ghi** (record) hay **bộ** (tuple) | Thông tin của một đối tượng cụ thể | Dòng của giảng viên Nguyễn Văn An |

Các bảng có thể liên kết với nhau. Ví dụ cột `dept_name` của bảng `instructor` cho biết giảng viên thuộc khoa nào, và tên khoa đó phải có trong bảng `department`. Nhờ liên kết này ta không phải ghi lặp lại thông tin của khoa (tòa nhà, ngân sách) ở từng giảng viên.

### 1.4. SQL là gì?

**SQL** (Structured Query Language, ngôn ngữ truy vấn có cấu trúc) là ngôn ngữ dùng để "nói chuyện" với hệ quản trị cơ sở dữ liệu quan hệ. Mỗi yêu cầu gửi đi được gọi là một **câu lệnh** (statement), yêu cầu lấy dữ liệu ra được gọi là **truy vấn** (query).

Các câu lệnh SQL được chia thành các nhóm:

| Nhóm | Tên đầy đủ | Làm việc với | Câu lệnh |
|---|---|---|---|
| **DDL** | Data Definition Language (định nghĩa dữ liệu) | **Cấu trúc** của bảng | `CREATE TABLE`, `ALTER TABLE`, `DROP TABLE` |
| **DML** | Data Manipulation Language (thao tác dữ liệu) | **Dữ liệu** bên trong bảng | `SELECT`, `INSERT`, `UPDATE`, `DELETE` |
| **DCL** | Data Control Language (điều khiển truy cập) | Quyền của người dùng | `GRANT`, `REVOKE` |
| **TCL** | Transaction Control Language (điều khiển giao dịch) | Giao dịch | `COMMIT`, `ROLLBACK` |

Có thể hình dung DDL giống việc kẻ khung, đặt tên cột cho một cuốn sổ, còn DML giống việc ghi, đọc, sửa, xóa các dòng trong cuốn sổ đó. Bài này tập trung vào DDL và DML, các nhóm DCL, TCL sẽ học ở những bài sau.

> [!TIP]
> Một số giáo trình tách riêng `SELECT` thành nhóm **DQL** (Data Query Language, ngôn ngữ truy vấn dữ liệu). Khi phỏng vấn, nếu được hỏi "SQL có những nhóm lệnh nào", nên kể đủ DDL, DML, DCL, TCL và nhắc thêm DQL.

### 1.5. Quy tắc viết câu lệnh SQL

1. Từ khóa và tên cột **không phân biệt hoa thường**: `SELECT`, `select`, `Select` đều như nhau. Riêng **tên bảng** và **tên cơ sở dữ liệu** thì phụ thuộc hệ điều hành của máy chủ MySQL, trên Linux có phân biệt hoa thường (`Instructor` và `instructor` là hai bảng khác nhau), còn trên Windows và macOS thì không. Vì vậy quy ước an toàn là viết HOA từ khóa và viết thường thống nhất toàn bộ tên bảng, tên cột.
2. Mỗi câu lệnh kết thúc bằng dấu chấm phẩy `;`. Nếu quên dấu này, cửa sổ dòng lệnh `mysql` sẽ chờ bạn gõ tiếp vì nghĩ câu lệnh chưa xong.
3. Một câu lệnh có thể viết trên một dòng hoặc nhiều dòng, khoảng trắng và xuống dòng không ảnh hưởng tới kết quả. Nên xuống dòng ở mỗi mệnh đề để dễ đọc.
4. Giá trị **chuỗi** và **ngày tháng** phải đặt trong dấu nháy đơn, ví dụ `'CNTT'`, `'2026-12-14'`. Giá trị **số** viết trực tiếp, không cần nháy, ví dụ `300000000`.
5. Chú thích một dòng bắt đầu bằng `-- ` (hai dấu gạch ngang **và một khoảng trắng**), chú thích nhiều dòng đặt trong `/* ... */`. Chú thích không được thực thi.

Hai câu lệnh sau hoàn toàn giống nhau:

```sql
select name, salary from instructor where dept_name = 'CNTT';

-- Cách viết dễ đọc hơn
SELECT name, salary
FROM instructor
WHERE dept_name = 'CNTT';
```

### 1.6. Chuẩn bị môi trường thực hành

Trước khi tạo bảng cần có một cơ sở dữ liệu để chứa bảng. Các lệnh sau tạo cơ sở dữ liệu tên `school`, chọn nó để làm việc và xem danh sách bảng đang có:

```sql
CREATE DATABASE IF NOT EXISTS school
    CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE school;
SHOW TABLES;
```

**Kết quả:**

```text
Empty set
```

**Giải thích:**

- `IF NOT EXISTS`: chỉ tạo khi cơ sở dữ liệu chưa tồn tại, chạy lại lệnh nhiều lần cũng không bị lỗi.
- `CHARACTER SET utf8mb4`: bảng mã lưu được đầy đủ tiếng Việt có dấu (và cả emoji). `COLLATE utf8mb4_unicode_ci` là quy tắc so sánh, sắp xếp chuỗi, đuôi `_ci` (case-insensitive) nghĩa là không phân biệt hoa thường. MySQL 8 mặc định đã dùng `utf8mb4`, nhưng ghi rõ giúp an toàn trên các bản MySQL, MariaDB cũ.
- `USE school;`: chọn cơ sở dữ liệu để làm việc, sau lệnh này mọi bảng được tạo ra hoặc truy vấn đều thuộc `school`.
- `SHOW TABLES;`: liệt kê các bảng trong cơ sở dữ liệu đang chọn, lúc mới tạo chưa có bảng nào nên trả về `Empty set`.

> [!WARNING]
> Nếu quên `USE school;`, mọi lệnh tạo bảng hay truy vấn đều báo lỗi:
>
> ```text
> ERROR 1046 (3D000): No database selected
> ```

---

## 2. Kiểu dữ liệu

Khi tạo bảng, mỗi cột phải được khai báo một **kiểu dữ liệu**. Kiểu dữ liệu quyết định cột đó lưu được giá trị gì (số, chữ hay ngày tháng), lưu được lớn tới đâu và tốn bao nhiêu bộ nhớ. Nếu đưa vào giá trị sai kiểu hoặc vượt giới hạn, MySQL sẽ báo lỗi. Nguyên tắc chọn kiểu là **vừa đủ dùng**, không quá nhỏ để thiếu chỗ, không quá lớn để phí bộ nhớ.

### 2.1. Số nguyên (Integer Types)

Dùng cho các giá trị không có phần thập phân như mã số, số lượng, tuổi, năm.

| Kiểu | Dung lượng | Phạm vi có dấu | Phạm vi `UNSIGNED` |
|---|---|---|---|
| `TINYINT` | 1 byte | -128 đến 127 | 0 đến 255 |
| `SMALLINT` | 2 bytes | -32,768 đến 32,767 | 0 đến 65,535 |
| `MEDIUMINT` | 3 bytes | -8,388,608 đến 8,388,607 | 0 đến 16,777,215 |
| `INT` | 4 bytes | -2,147,483,648 đến 2,147,483,647 (khoảng 2,1 tỷ) | 0 đến 4,294,967,295 |
| `BIGINT` | 8 bytes | -9,223,372,036,854,775,808 đến 9,223,372,036,854,775,807 | 0 đến 18,446,744,073,709,551,615 |

`INT` là kiểu số nguyên dùng nhiều nhất, `BIGINT` dùng khi số rất lớn (ví dụ mã đơn hàng của sàn thương mại điện tử).

Từ khóa `UNSIGNED` nghĩa là **không dấu**, cột chỉ nhận giá trị từ 0 trở lên, bù lại giới hạn dương tăng lên khoảng gấp đôi (ví dụ `TINYINT` từ 127 lên 255). Tuổi không bao giờ âm và không quá 255 nên có thể khai báo `age TINYINT UNSIGNED`.

### 2.2. Số thực và số thập phân chính xác

Dùng cho các giá trị có phần thập phân như điểm, cân nặng, tiền.

| Kiểu | Loại | Độ chính xác | Dùng khi |
|---|---|---|---|
| `FLOAT` | Dấu phẩy động (floating-point), lưu **gần đúng** | Khoảng 7 chữ số | Số đo khoa học, không cần chính xác tuyệt đối |
| `DOUBLE` | Dấu phẩy động, lưu **gần đúng** | Khoảng 15 chữ số | Như `FLOAT` nhưng cần chính xác hơn |
| `DECIMAL(M,D)` | Dấu phẩy tĩnh (fixed-point), lưu **chính xác tuyệt đối** | Theo `M`, `D` | **Tiền bạc**, điểm số, mọi giá trị cần chính xác |

`NUMERIC(M,D)` là tên gọi khác của `DECIMAL`, trong MySQL hai kiểu này hoàn toàn giống nhau.

Trong `DECIMAL(M,D)`, `M` là **tổng số chữ số** (cả phần nguyên lẫn phần thập phân) và `D` là **số chữ số phần thập phân**:

| Khai báo | Phần nguyên | Giá trị lớn nhất | Ví dụ dùng |
|---|---|---|---|
| `DECIMAL(10,2)` | 8 chữ số | 99999999.99 | Thành tiền |
| `DECIMAL(4,1)` | 3 chữ số | 999.9 | Cân nặng 9.5, 65.5, 125.5 |
| `DECIMAL(4,0)` | 4 chữ số | 9999 | Năm như 2026 |

> [!IMPORTANT]
> Tiếng Việt gọi là "dấu phẩy thập phân" nhưng trong SQL phải viết bằng **dấu chấm**, ví dụ `9.5` chứ không phải `9,5`.

`FLOAT` và `DOUBLE` lưu số ở dạng gần đúng nên có thể xuất hiện sai số rất nhỏ khi tính toán, giống `float`, `double` trong Java. Câu sau so sánh phép cộng trên số `DOUBLE` (viết dạng `0.1e0`) và trên số `DECIMAL` (viết dạng `0.1`):

```sql
SELECT 0.1e0 + 0.2e0 = 0.3e0 AS double_bang,
       0.1 + 0.2 = 0.3 AS decimal_bang;
```

**Kết quả:**

```text
+-------------+--------------+
| double_bang | decimal_bang |
+-------------+--------------+
|           0 |            1 |
+-------------+--------------+
1 row in set
```

**Giải thích:**

- MySQL dùng `1` cho **đúng** và `0` cho **sai**.
- Với `DOUBLE`, `0.1 + 0.2` cho ra `0.30000000000000004` nên phép so sánh với `0.3` là sai, còn với `DECIMAL` thì kết quả đúng bằng `0.3`. Vì vậy dữ liệu tiền bạc **luôn dùng `DECIMAL`**.

> [!NOTE]
> Một số tài liệu cũ viết `FLOAT(M,D)`, `DOUBLE(M,D)`, nhưng từ MySQL 8.0.17 cách khai báo `(M,D)` cho `FLOAT` và `DOUBLE` đã bị đánh dấu lỗi thời (deprecated), nên chỉ viết `FLOAT`, `DOUBLE`. Muốn cố định số chữ số thập phân thì dùng `DECIMAL(M,D)`.

### 2.3. Kiểu chuỗi (String Types)

Dùng cho dữ liệu dạng chữ như họ tên, email, địa chỉ, mã số.

| Kiểu | Độ dài | Bộ nhớ | Dùng khi |
|---|---|---|---|
| `CHAR(N)` | **Cố định** N ký tự, N tối đa 255 | Luôn tốn đủ N ký tự, chuỗi ngắn hơn được đệm khoảng trắng ở cuối | Dữ liệu luôn dài bằng nhau: số di động 10 chữ số, mã tỉnh |
| `VARCHAR(N)` | **Thay đổi**, tối đa N ký tự | Chỉ tốn theo độ dài thực tế (cộng 1 đến 2 byte lưu độ dài) | Tên, email, địa chỉ (dùng nhiều nhất) |
| `TEXT` | Tối đa 65,535 bytes (khoảng 64KB) | Theo độ dài thực tế | Nội dung bài viết, mô tả sản phẩm |

Một số lưu ý:

- Với `CHAR`, khi truy vấn lấy ra, MySQL mặc định tự cắt bỏ các khoảng trắng đệm ở cuối.
- Giới hạn 65,535 bytes của `VARCHAR` là giới hạn chung cho **tổng độ dài các cột của cả một dòng** (không tính `TEXT`, `BLOB`). Với bảng mã `utf8mb4` (mỗi ký tự tối đa 4 bytes), một cột `VARCHAR` chứa được tối đa khoảng 16,383 ký tự.
- Cần lưu văn bản dài hơn `TEXT` thì dùng `MEDIUMTEXT` (16MB) hoặc `LONGTEXT` (4GB).

Ví dụ so sánh `CHAR(5)` và `VARCHAR(5)` khi lưu chuỗi `'AB'`:

```sql
CREATE TABLE s (c CHAR(5), v VARCHAR(5));
INSERT INTO s VALUES ('AB', 'AB');
SELECT CONCAT('[', c, ']'), CONCAT('[', v, ']'), LENGTH(c) FROM s;
```

**Kết quả:**

```text
+-------------------+-------------------+-----------+
| CONCAT('[',c,']') | CONCAT('[',v,']') | LENGTH(c) |
+-------------------+-------------------+-----------+
| [AB]              | [AB]              |         2 |
+-------------------+-------------------+-----------+
1 row in set
```

**Giải thích:**

- Trên đĩa, `CHAR(5)` chiếm đủ 5 ký tự (`'AB'` và 3 khoảng trắng), còn `VARCHAR(5)` chỉ chiếm 2 ký tự.
- Khi đọc ra, MySQL cắt các khoảng trắng đệm của `CHAR` nên cả hai đều hiện `[AB]` và `LENGTH(c)` là 2.

Nếu lưu chuỗi `'ABCDEFG'` (7 ký tự) vào cột 5 ký tự thì báo lỗi:

```sql
INSERT INTO s VALUES ('ABCDEFG', 'AB');
```

```text
ERROR 1406 (22001): Data too long for column 'c' at row 1
```

> [!NOTE]
> Lỗi này xảy ra ở **chế độ nghiêm ngặt** (strict mode, mặc định bật từ MySQL 5.7). Nếu máy nào tắt chế độ này thì MySQL không báo lỗi mà tự cắt chuỗi còn `'ABCDE'` kèm một cảnh báo (warning), dữ liệu bị mất mà không ai biết. Vì vậy không nên tắt strict mode.

### 2.4. Kiểu ngày và thời gian (Date and Time Types)

| Kiểu | Định dạng | Ví dụ |
|---|---|---|
| `DATE` | `YYYY-MM-DD` | `'2026-12-14'` |
| `DATETIME` | `YYYY-MM-DD HH:MM:SS` | `'2026-12-14 15:30:00'` |
| `TIMESTAMP` | `YYYY-MM-DD HH:MM:SS` | `'2026-12-14 15:30:00'` |

> [!IMPORTANT]
> MySQL dùng thứ tự **năm-tháng-ngày**, không phải ngày/tháng/năm như cách viết của người Việt. Viết `'14/12/2026'` sẽ không được hiểu là ngày 14 tháng 12.

Cả `DATETIME` và `TIMESTAMP` đều khai báo được `DEFAULT CURRENT_TIMESTAMP` (tự gán thời điểm hiện tại khi thêm dòng) và `ON UPDATE CURRENT_TIMESTAMP` (tự cập nhật khi dòng bị sửa), áp dụng cho cả hai kiểu từ MySQL 5.6.5. Hai kiểu thật sự khác nhau ở ba điểm:

| Tiêu chí | `DATETIME` | `TIMESTAMP` |
|---|---|---|
| **Phạm vi** | `'1000-01-01 00:00:00'` đến `'9999-12-31 23:59:59'` | `'1970-01-01 00:00:01'` đến `'2038-01-19 03:14:07'` (giờ UTC) |
| **Múi giờ** | Lưu nguyên giá trị đã nhập, không quy đổi | Quy đổi về UTC khi lưu và đổi ngược theo múi giờ của phiên làm việc khi đọc, nên cùng một giá trị có thể hiển thị khác nhau nếu đổi múi giờ |
| **Dung lượng** | 5 bytes | 4 bytes |
| **Thường dùng cho** | Mốc thời gian nghiệp vụ: ngày sinh, ngày đặt hàng | Thời điểm tạo hoặc sửa dòng (`created_at`, `updated_at`) |

> [!TIP]
> Giới hạn năm 2038 của `TIMESTAMP` là câu hỏi phỏng vấn khá hay gặp ("vấn đề năm 2038"). Với ngày sinh hay ngày hết hạn hợp đồng có thể vượt năm 2038, luôn dùng `DATE` hoặc `DATETIME`.

### 2.5. Ví dụ tổng hợp

Bảng đơn hàng `orders` dưới đây dùng đủ các nhóm kiểu dữ liệu trên:

```sql
CREATE TABLE orders (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    customer_name VARCHAR(50) NOT NULL,
    phone CHAR(10),
    quantity SMALLINT UNSIGNED,
    amount DECIMAL(10,2),
    note TEXT,
    order_date DATETIME,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP
);
```

| Cột | Kiểu | Lý do chọn |
|---|---|---|
| `id` | `INT UNSIGNED AUTO_INCREMENT` | Số nguyên không âm, `AUTO_INCREMENT` nghĩa là MySQL tự tăng giá trị 1, 2, 3, ... mỗi khi thêm dòng mới, ta không cần nhập |
| `customer_name` | `VARCHAR(50) NOT NULL` | Tên tối đa 50 ký tự, `NOT NULL` nên bắt buộc phải có |
| `phone` | `CHAR(10)` | Số di động Việt Nam luôn có đúng 10 chữ số. Dùng **kiểu chuỗi** thay vì số để không bị mất số 0 ở đầu. Nếu cần lưu cả số máy bàn, số quốc tế `+84...` hay có dấu gạch nối thì dùng `VARCHAR(15)` |
| `quantity` | `SMALLINT UNSIGNED` | Số lượng không âm và không quá 65,535 |
| `amount` | `DECIMAL(10,2)` | Thành tiền cần tính chính xác |
| `note` | `TEXT` | Ghi chú có thể dài |
| `order_date` | `DATETIME` | Ngày giờ đặt hàng, mốc thời gian nghiệp vụ |
| `updated_at` | `TIMESTAMP` | `DEFAULT CURRENT_TIMESTAMP` tự gán thời điểm tạo dòng, `ON UPDATE CURRENT_TIMESTAMP` tự cập nhật mỗi khi dòng bị sửa. `DEFAULT` là ràng buộc giá trị mặc định, xem thêm ở [mục 4.2](#42-ràng-buộc-toàn-vẹn-là-gì) |

---

## 3. Toán tử so sánh và toán tử logic

### 3.1. Toán tử so sánh

Toán tử so sánh được dùng để viết điều kiện lọc dữ liệu, thường đặt trong mệnh đề `WHERE` (học kỹ ở [mục 9](#9-mệnh-đề-from-và-where)). Mỗi phép so sánh cho kết quả **đúng** hoặc **sai**, dòng nào cho kết quả đúng thì được giữ lại. So sánh được với số, chuỗi và ngày tháng.

| Toán tử | Ý nghĩa | Ví dụ với bảng `instructor` | Dòng thỏa mãn |
|---|---|---|---|
| `=` | Bằng | `dept_name = 'CNTT'` | An, Cường |
| `<>` hoặc `!=` | Khác | `dept_name <> 'CNTT'` | Bình, Dung |
| `>` | Lớn hơn | `salary > 330000000` | Bình (336 triệu), Cường (360 triệu) |
| `<` | Nhỏ hơn | `salary < 330000000` | An, Dung |
| `>=` | Lớn hơn hoặc bằng | `salary >= 336000000` | Bình, Cường |
| `<=` | Nhỏ hơn hoặc bằng | `salary <= 324000000` | An, Dung |

> [!IMPORTANT]
> SQL dùng **một** dấu `=` để so sánh, khác với `==` trong Java. Hai cách viết "khác" là `<>` và `!=` cho kết quả như nhau, trong đó `<>` là cách viết theo chuẩn SQL nên chạy được trên mọi hệ quản trị.

Với bảng `orders` ở [mục 2.5](#25-ví-dụ-tổng-hợp), điều kiện `order_date >= '2026-01-01'` đúng với các đơn hàng đặt từ ngày 01/01/2026 trở về sau, MySQL tự hiểu chuỗi `'2026-01-01'` là ngày để so sánh. Ngày tháng được so sánh theo thời gian, ngày sau lớn hơn ngày trước.

Chuỗi được so sánh theo thứ tự từ điển và MySQL mặc định **không phân biệt hoa thường**:

```sql
SELECT 'cntt' = 'CNTT' AS so_sanh_hoa_thuong,
       'An' < 'Bình' AS thu_tu_tu_dien;
```

**Kết quả:**

```text
+--------------------+----------------+
| so_sanh_hoa_thuong | thu_tu_tu_dien |
+--------------------+----------------+
|                  1 |              1 |
+--------------------+----------------+
1 row in set
```

**Giải thích:**

- `'cntt' = 'CNTT'` là đúng vì **collation** (quy tắc so sánh chuỗi) mặc định của MySQL có đuôi `_ci` (case-insensitive). MySQL 8 mặc định dùng `utf8mb4_0900_ai_ci`, còn lệnh tạo cơ sở dữ liệu ở [mục 1.6](#16-chuẩn-bị-môi-trường-thực-hành) dùng `utf8mb4_unicode_ci` để tương thích với cả MySQL bản cũ và MariaDB, cả hai đều không phân biệt hoa thường.
- `'An' < 'Bình'` là đúng vì chữ `A` đứng trước chữ `B` trong từ điển.

> [!WARNING]
> PostgreSQL và Oracle mặc định **phân biệt hoa thường** khi so sánh chuỗi, nên cùng câu `WHERE dept_name = 'cntt'` có thể trả về dữ liệu trên MySQL nhưng trả về rỗng trên PostgreSQL.

### 3.2. Toán tử logic AND, OR, NOT

Khi cần nhiều điều kiện cùng lúc, ta ghép chúng bằng các toán tử logic:

| Toán tử | Ý nghĩa | Kết quả đúng khi |
|---|---|---|
| `AND` | Và | **Tất cả** các điều kiện đều đúng |
| `OR` | Hoặc | **Ít nhất một** điều kiện đúng |
| `NOT` | Phủ định | Điều kiện gốc sai (đảo ngược đúng thành sai và ngược lại) |

**Ví dụ với AND:** lấy giảng viên có lương từ 330 triệu trở lên **và** không thuộc khoa CNTT.

```sql
SELECT name, salary
FROM instructor
WHERE salary >= 330000000 AND dept_name <> 'CNTT';
```

**Kết quả:**

```text
+---------------+--------------+
| name          | salary       |
+---------------+--------------+
| Trần Thị Bình | 336000000.00 |
+---------------+--------------+
1 row in set
```

Chỉ Bình thỏa cả hai điều kiện. Cường có lương 360 triệu nhưng thuộc khoa CNTT nên bị loại, Dung không thuộc CNTT nhưng lương chỉ 324 triệu nên cũng bị loại.

**Ví dụ với OR:** lấy giảng viên thuộc khoa TOAN **hoặc** khoa LY.

```sql
SELECT name, dept_name
FROM instructor
WHERE dept_name = 'TOAN' OR dept_name = 'LY';
```

**Kết quả:**

```text
+-----------------+-----------+
| name            | dept_name |
+-----------------+-----------+
| Phạm Thanh Dung | LY        |
| Trần Thị Bình   | TOAN      |
+-----------------+-----------+
2 rows in set
```

**Ví dụ với NOT:** lấy các giảng viên **không** thuộc khoa CNTT, kết quả giống với điều kiện `dept_name <> 'CNTT'`.

```sql
SELECT name, dept_name
FROM instructor
WHERE NOT dept_name = 'CNTT';
```

**Kết quả:**

```text
+-----------------+-----------+
| name            | dept_name |
+-----------------+-----------+
| Phạm Thanh Dung | LY        |
| Trần Thị Bình   | TOAN      |
+-----------------+-----------+
2 rows in set
```

> [!NOTE]
> Thứ tự các dòng trong kết quả **không cố định** nếu không dùng `ORDER BY` (xem [mục 7](#7-cấu-trúc-cơ-bản-của-câu-truy-vấn)). Ở đây MySQL trả Dung trước Bình vì nó đọc dữ liệu theo chỉ mục của cột `dept_name` (`LY` đứng trước `TOAN`), trên máy bạn thứ tự có thể khác nhưng **các dòng** trong kết quả thì luôn giống.

### 3.3. Thứ tự ưu tiên của toán tử logic

Thứ tự ưu tiên là **`NOT` trước, rồi tới `AND`, cuối cùng mới tới `OR`**, giống phép nhân được tính trước phép cộng.

Ví dụ điều kiện `dept_name = 'CNTT' OR dept_name = 'TOAN' AND salary > 330000000` được MySQL hiểu là:

```text
dept_name = 'CNTT' OR (dept_name = 'TOAN' AND salary > 330000000)
```

tức là lấy **mọi** giảng viên khoa CNTT (An, Cường) và **chỉ** những giảng viên khoa TOAN có lương trên 330 triệu (Bình), nên kết quả có 3 dòng:

```sql
SELECT name, dept_name, salary
FROM instructor
WHERE dept_name = 'CNTT'
   OR dept_name = 'TOAN' AND salary > 330000000;
```

**Kết quả:**

```text
+---------------+-----------+--------------+
| name          | dept_name | salary       |
+---------------+-----------+--------------+
| Nguyễn Văn An | CNTT      | 300000000.00 |
| Lê Minh Cường | CNTT      | 360000000.00 |
| Trần Thị Bình | TOAN      | 336000000.00 |
+---------------+-----------+--------------+
3 rows in set
```

Nếu ý định là lấy giảng viên thuộc khoa CNTT hoặc TOAN **và** có lương trên 330 triệu thì phải dùng dấu ngoặc tròn để chỉ rõ thứ tự:

```sql
SELECT name, dept_name, salary
FROM instructor
WHERE (dept_name = 'CNTT' OR dept_name = 'TOAN')
  AND salary > 330000000;
```

**Kết quả:**

```text
+---------------+-----------+--------------+
| name          | dept_name | salary       |
+---------------+-----------+--------------+
| Lê Minh Cường | CNTT      | 360000000.00 |
| Trần Thị Bình | TOAN      | 336000000.00 |
+---------------+-----------+--------------+
2 rows in set
```

Kết quả chỉ còn Bình và Cường, An có lương 300 triệu nên bị loại.

> [!TIP]
> Câu truy vấn thiếu ngoặc **không báo lỗi** mà chỉ cho kết quả sai ý định, nên rất khó phát hiện. Quy tắc an toàn: **cứ trộn `AND` với `OR` là đặt ngoặc**, kể cả khi thứ tự mặc định đã đúng, để người đọc sau không phải nhẩm thứ tự ưu tiên.

### 3.4. Giá trị NULL

**`NULL`** có nghĩa là **không có dữ liệu** (chưa biết hoặc chưa nhập). Nó **không phải** số 0 và cũng **không phải** chuỗi rỗng `''`.

Vì `NULL` là "không biết", mọi phép so sánh với `NULL` bằng `=`, `<>`, `>`, ... đều cho kết quả là `NULL` (không biết) chứ không phải đúng, kể cả `NULL = NULL`:

```sql
SELECT NULL = NULL, NULL IS NULL;
```

**Kết quả:**

```text
+-------------+--------------+
| NULL = NULL | NULL IS NULL |
+-------------+--------------+
|        NULL |            1 |
+-------------+--------------+
1 row in set
```

`WHERE` chỉ giữ dòng có điều kiện **đúng**, nên điều kiện cho kết quả `NULL` sẽ loại dòng đó. Muốn kiểm tra `NULL` phải dùng `IS NULL` hoặc `IS NOT NULL`. Ví dụ với bảng `orders` có hai đơn hàng, một đơn chưa có ghi chú:

```sql
INSERT INTO orders (customer_name, note) VALUES
('Nguyễn Hoa', NULL),
('Trần Nam', 'Giao giờ hành chính');

-- SAI: không bao giờ trả về dòng nào
SELECT id, customer_name FROM orders WHERE note = NULL;

-- ĐÚNG
SELECT id, customer_name FROM orders WHERE note IS NULL;
SELECT id, customer_name FROM orders WHERE note IS NOT NULL;
```

**Kết quả:**

```text
Empty set

+----+---------------+
| id | customer_name |
+----+---------------+
|  1 | Nguyễn Hoa    |
+----+---------------+
1 row in set

+----+---------------+
| id | customer_name |
+----+---------------+
|  2 | Trần Nam      |
+----+---------------+
1 row in set
```

**Giải thích:**

- `note = NULL` cho kết quả `NULL` ở mọi dòng nên không dòng nào được giữ lại, câu lệnh không báo lỗi mà chỉ trả về `Empty set`.
- `note IS NULL` lấy đúng đơn hàng của Nguyễn Hoa, `note IS NOT NULL` lấy đơn hàng của Trần Nam.

---

## 4. Tạo bảng và ràng buộc toàn vẹn

### 4.1. Cú pháp CREATE TABLE

```sql
CREATE TABLE table_name (
    column1 datatype constraint,
    column2 datatype constraint,
    ...
    constraint_1,
    constraint_2
);
```

**Giải thích:**

- `table_name`: tên bảng, nên đặt bằng tiếng Anh không dấu, không có khoảng trắng, dùng dấu gạch dưới `_` để nối từ (`order_detail`).
- Mỗi dòng `column datatype constraint` khai báo một cột gồm tên cột, kiểu dữ liệu và ràng buộc (nếu có).
- Các `constraint` ở cuối là ràng buộc áp dụng cho cả bảng như khóa chính, khóa ngoại.
- Các cột và ràng buộc cách nhau bởi dấu phẩy, phần tử cuối cùng **không** có dấu phẩy. Toàn bộ đặt trong cặp ngoặc tròn và kết thúc bằng `;`.

### 4.2. Ràng buộc toàn vẹn là gì?

**Ràng buộc toàn vẹn** (integrity constraint) là các quy tắc đặt lên bảng để dữ liệu luôn đúng và nhất quán. Sau khi khai báo, hệ quản trị **tự động chặn** mọi thao tác thêm, sửa, xóa vi phạm ràng buộc, nên ta không phải tự kiểm tra bằng tay.

**Ba ràng buộc cơ bản:**

**1. `PRIMARY KEY (A1, ..., An)`, khóa chính:** một hoặc nhiều cột dùng để **xác định duy nhất** mỗi dòng trong bảng, giống như mã số sinh viên hay số căn cước giúp phân biệt từng người. Giá trị khóa chính **không được trùng** và **không được `NULL`**. Mỗi bảng chỉ có **một** khóa chính, nhưng khóa chính có thể gồm nhiều cột.

**2. `FOREIGN KEY (A1, ..., An) REFERENCES r (B1, ..., Bn)`, khóa ngoại:** các cột `A1, ..., An` liên kết sang các cột `B1, ..., Bn` của bảng `r` (thường là khóa chính của `r`). Giá trị của chúng **bắt buộc phải tồn tại** trong bảng `r`, ví dụ không thể gán giảng viên vào khoa `'HOA'` nếu bảng khoa không có khoa `'HOA'`. Khi viết khóa ngoại cần chú ý:

- Trong MySQL phải ghi rõ tên cột được tham chiếu trong ngoặc sau tên bảng, ví dụ `REFERENCES department(dept_name)`.
- Cột khóa ngoại và cột được tham chiếu phải **cùng kiểu dữ liệu**: cùng là `INT` (không được `INT` tham chiếu tới `BIGINT` hay `SMALLINT`), cùng có hoặc cùng không có `UNSIGNED`, với kiểu chuỗi thì còn phải cùng bảng mã (`CHARACTER SET`). Nếu sai, MySQL báo lỗi `ERROR 3780` và không tạo được bảng.
- Cột khóa ngoại **được phép `NULL`** nếu không khai báo `NOT NULL`. Giá trị `NULL` nghĩa là "chưa liên kết tới đâu" và không bị kiểm tra.

**3. `NOT NULL`:** cột **không được bỏ trống**, khi thêm dòng bắt buộc phải có giá trị cho cột này.

**Các ràng buộc thường gặp khác:**

| Ràng buộc | Ý nghĩa | Ví dụ |
|---|---|---|
| `UNIQUE` | Giá trị **không được trùng** giữa các dòng. Khác khóa chính ở chỗ được phép `NULL` và một bảng có thể có nhiều cột `UNIQUE` | `email VARCHAR(100) UNIQUE` |
| `DEFAULT` | Giá trị mặc định khi thêm dòng mà không nhập cột đó | `status VARCHAR(10) DEFAULT 'active'` |
| `CHECK` | Điều kiện mà giá trị phải thỏa mãn | `credits INT CHECK (credits > 0)` |

> [!WARNING]
> MySQL chỉ thực sự kiểm tra `CHECK` từ phiên bản **8.0.16**, các bản cũ hơn chấp nhận cú pháp nhưng bỏ qua. Trên MySQL 8.0.16 trở lên, thêm giá trị vi phạm sẽ báo lỗi:
>
> ```text
> ERROR 3819 (HY000): Check constraint 'ck_chk_1' is violated.
> ```

**So sánh `PRIMARY KEY` và `UNIQUE`:**

| Tiêu chí | `PRIMARY KEY` | `UNIQUE` |
|---|---|---|
| Không cho trùng giá trị | Có | Có |
| Cho phép `NULL` | Không | Có |
| Số lượng trong một bảng | Đúng một | Nhiều |
| Mục đích | Định danh mỗi dòng, được khóa ngoại tham chiếu tới | Đảm bảo một thông tin không trùng (email, số điện thoại) |

### 4.3. Ví dụ cơ sở dữ liệu quản lý giảng dạy

Ta xây dựng cơ sở dữ liệu gồm bốn bảng: khoa (`department`), giảng viên (`instructor`), môn học (`course`) và phân công giảng dạy (`teaches`). Các ví dụ ở những phần sau đều dùng bốn bảng này.

```mermaid
erDiagram
    department ||--o{ instructor : "có"
    department ||--o{ course : "phụ trách"
    instructor ||--o{ teaches : "dạy"
    course ||--o{ teaches : "được dạy"
    department {
        VARCHAR dept_name PK
        VARCHAR building
        DECIMAL budget
    }
    instructor {
        INT id PK
        VARCHAR name
        VARCHAR dept_name FK
        DECIMAL salary
    }
    course {
        VARCHAR course_id PK
        VARCHAR title
        VARCHAR dept_name FK
        DECIMAL credits
    }
    teaches {
        INT instructor_id PK, FK
        VARCHAR course_id PK, FK
        VARCHAR semester PK
        DECIMAL year PK
    }
```

```sql
CREATE TABLE department (
    dept_name VARCHAR(20),
    building VARCHAR(15),
    budget DECIMAL(12,2),
    PRIMARY KEY (dept_name)
);

CREATE TABLE instructor (
    id INT AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    dept_name VARCHAR(20),
    salary DECIMAL(12,2),
    PRIMARY KEY (id),
    FOREIGN KEY (dept_name) REFERENCES department(dept_name)
);

CREATE TABLE course (
    course_id VARCHAR(8),
    title VARCHAR(50),
    dept_name VARCHAR(20),
    credits DECIMAL(2,0),
    PRIMARY KEY (course_id),
    FOREIGN KEY (dept_name) REFERENCES department(dept_name)
);

CREATE TABLE teaches (
    instructor_id INT,
    course_id VARCHAR(8),
    semester VARCHAR(6),
    year DECIMAL(4,0),
    PRIMARY KEY (instructor_id, course_id, semester, year),
    FOREIGN KEY (instructor_id) REFERENCES instructor(id),
    FOREIGN KEY (course_id) REFERENCES course(course_id)
);
```

**Giải thích:**

- Bảng `department`: mỗi khoa có tên khoa (khóa chính, không trùng), tòa nhà và ngân sách.
- Bảng `instructor`: khóa chính `id` tự tăng. Cột `name` có `NOT NULL` nên không thể thêm giảng viên mà không có tên. Khóa ngoại `dept_name` tham chiếu tới `department`, nghĩa là nếu có ghi khoa thì khoa đó phải tồn tại trong bảng `department`. Vì `dept_name` không khai báo `NOT NULL` nên vẫn được để trống cho giảng viên chưa được phân về khoa nào, muốn bắt buộc mọi giảng viên phải thuộc một khoa thì khai báo `dept_name VARCHAR(20) NOT NULL`.
- Bảng `course`: mỗi môn có mã môn (khóa chính), tên môn, khoa phụ trách (khóa ngoại) và số tín chỉ.
- Bảng `teaches`: ghi lại giảng viên nào dạy môn nào, học kỳ nào, năm nào. Bảng này có **khóa chính gồm nhiều cột** `(instructor_id, course_id, semester, year)` vì một giảng viên dạy nhiều môn, một môn có nhiều giảng viên dạy, nên không cột nào đứng riêng xác định được duy nhất một dòng. Bộ bốn cột này đảm bảo một giảng viên không bị phân công dạy cùng một môn hai lần trong cùng một học kỳ của cùng một năm.

### 4.4. Ví dụ cơ sở dữ liệu đăng ký học phần

Tiếp tục mở rộng với bảng sinh viên `student`, bảng lớp học phần `section` và bảng đăng ký học `takes`:

```sql
CREATE TABLE student (
    id VARCHAR(5),
    name VARCHAR(50) NOT NULL,
    dept_name VARCHAR(20),
    tot_cred DECIMAL(3,0),
    PRIMARY KEY (id),
    FOREIGN KEY (dept_name) REFERENCES department(dept_name)
);

CREATE TABLE section (
    course_id VARCHAR(8),
    sec_id VARCHAR(8),
    semester VARCHAR(6),
    year DECIMAL(4,0),
    building VARCHAR(15),
    room_number VARCHAR(7),
    PRIMARY KEY (course_id, sec_id, semester, year),
    FOREIGN KEY (course_id) REFERENCES course(course_id)
);

CREATE TABLE takes (
    student_id VARCHAR(5),
    course_id VARCHAR(8),
    sec_id VARCHAR(8),
    semester VARCHAR(6),
    year DECIMAL(4,0),
    grade VARCHAR(2),
    PRIMARY KEY (student_id, course_id, sec_id, semester, year),
    FOREIGN KEY (student_id) REFERENCES student(id),
    FOREIGN KEY (course_id, sec_id, semester, year)
        REFERENCES section(course_id, sec_id, semester, year)
);
```

**Giải thích:**

- Bảng `student`: khóa chính `id` là mã sinh viên dạng chuỗi tối đa 5 ký tự. Cột `tot_cred` kiểu `DECIMAL(3,0)` lưu tổng số tín chỉ đã tích lũy, tối đa 3 chữ số và không có phần thập phân.
- Bảng `section`: một môn học có thể mở nhiều lớp (`sec_id`, ví dụ lớp 01, lớp 02) trong nhiều học kỳ, nên khóa chính phải gồm 4 cột `(course_id, sec_id, semester, year)` mới xác định duy nhất một lớp học phần.
- Bảng `takes`: ghi lại sinh viên nào học lớp học phần nào và điểm `grade`. Khóa chính gồm 5 cột nên một sinh viên không thể đăng ký trùng một lớp hai lần.
- `FOREIGN KEY (course_id, sec_id, semester, year) REFERENCES section(...)` là **khóa ngoại gồm nhiều cột**: bộ 4 giá trị này phải trùng khớp với đúng một dòng trong `section`, số cột và thứ tự cột phải giống với khóa chính được tham chiếu.
- Cột `grade` không có `NOT NULL` vì khi mới đăng ký thì sinh viên chưa có điểm. `grade VARCHAR(2)` lưu điểm chữ như `'A'`, `'B+'`, `'C'`, nên **không** lưu được điểm số như 8.5 (3 ký tự) hay 10.0 (4 ký tự). Nếu trường dùng thang điểm 10 thì nên khai báo `grade DECIMAL(3,1)`.

> [!NOTE]
> Bảng `teaches` ở mục 4.3 chưa có cột `sec_id` nên chưa biết giảng viên dạy lớp học phần cụ thể nào. Trong thiết kế đầy đủ, `teaches` cũng có thêm `sec_id` và khóa ngoại `(course_id, sec_id, semester, year)` tham chiếu tới `section`, bài này giữ bản đơn giản để dễ theo dõi.

Để dễ hình dung, dưới đây là ví dụ một vài dòng dữ liệu của ba bảng này (dữ liệu minh họa, các phần sau không dùng tới, bảng `section` lược bớt cột `building` cho gọn):

```text
student
+-------+-----------------+-----------+----------+
| id    | name            | dept_name | tot_cred |
+-------+-----------------+-----------+----------+
| SV001 | Nguyễn Hoài Nam | CNTT      |       45 |
| SV002 | Lê Thu Trang    | TOAN      |       30 |
+-------+-----------------+-----------+----------+

section
+-----------+--------+----------+------+-------------+
| course_id | sec_id | semester | year | room_number |
+-----------+--------+----------+------+-------------+
| CS101     | 01     | HK1      | 2026 | A101        |
| CS101     | 02     | HK1      | 2026 | A102        |
+-----------+--------+----------+------+-------------+

takes
+------------+-----------+--------+----------+------+-------+
| student_id | course_id | sec_id | semester | year | grade |
+------------+-----------+--------+----------+------+-------+
| SV001      | CS101     | 01     | HK1      | 2026 | A     |
| SV002      | CS101     | 02     | HK1      | 2026 | NULL  |
+------------+-----------+--------+----------+------+-------+
```

Môn `CS101` mở hai lớp `01` và `02` trong học kỳ 1 năm 2026. Sinh viên `SV001` học lớp 01 và đã có điểm `A`, sinh viên `SV002` học lớp 02 và chưa có điểm (`NULL`).

### 4.5. Thứ tự tạo bảng

Bảng **được tham chiếu** phải được tạo **trước** bảng chứa khóa ngoại, vì MySQL cần kiểm tra bảng đích đã tồn tại. Với các ví dụ trên, thứ tự đúng là:

```mermaid
flowchart LR
    D[department] --> I[instructor]
    D --> C[course]
    D --> S[student]
    I --> T[teaches]
    C --> T
    C --> SE[section]
    S --> TK[takes]
    SE --> TK
```

Nếu tạo `instructor` trước `department`, MySQL sẽ báo lỗi vì không tìm thấy bảng `department` để tham chiếu. Khi xóa bảng thì làm theo **chiều ngược lại**, xóa bảng chứa khóa ngoại trước.

### 4.6. Cách viết ngắn gọn

Với khóa chính chỉ gồm một cột, có thể viết `PRIMARY KEY` ngay sau kiểu dữ liệu của cột thay vì viết ở cuối bảng. Hai cách sau là tương đương:

```sql
-- Cách 1: khai báo ngay tại cột
CREATE TABLE department (
    dept_name VARCHAR(20) PRIMARY KEY,
    building VARCHAR(15),
    budget DECIMAL(12,2)
);

-- Cách 2: khai báo ở cuối bảng
CREATE TABLE department (
    dept_name VARCHAR(20),
    building VARCHAR(15),
    budget DECIMAL(12,2),
    PRIMARY KEY (dept_name)
);
```

Khóa chính gồm nhiều cột và khóa ngoại gồm nhiều cột thì bắt buộc phải viết ở cuối bảng.

> [!CAUTION]
> MySQL (engine InnoDB) **bỏ qua** cách viết `REFERENCES` ngay sau định nghĩa cột. Ví dụ:
>
> ```sql
> CREATE TABLE t_inline (d VARCHAR(20) REFERENCES department(dept_name));
> INSERT INTO t_inline VALUES ('KHONG_CO');
> ```
>
> Cả hai câu đều chạy **không báo lỗi**, giá trị `'KHONG_CO'` không có trong `department` nhưng vẫn được thêm vào, vì thực chất không có khóa ngoại nào được tạo. Vì vậy trong MySQL luôn viết khóa ngoại ở cuối bảng bằng `FOREIGN KEY (...) REFERENCES ...(...)`.

---

## 5. Thay đổi cấu trúc bảng

### 5.1. Xem cấu trúc bảng với DESCRIBE

Trước khi sửa bảng, nên xem bảng đang có những cột nào bằng lệnh `DESCRIBE` (viết tắt `DESC`):

```sql
DESCRIBE instructor;
```

**Kết quả:**

```text
+-----------+---------------+------+-----+---------+----------------+
| Field     | Type          | Null | Key | Default | Extra          |
+-----------+---------------+------+-----+---------+----------------+
| id        | int           | NO   | PRI | NULL    | auto_increment |
| name      | varchar(50)   | NO   |     | NULL    |                |
| dept_name | varchar(20)   | YES  | MUL | NULL    |                |
| salary    | decimal(12,2) | YES  |     | NULL    |                |
+-----------+---------------+------+-----+---------+----------------+
4 rows in set
```

| Cột | Ý nghĩa |
|---|---|
| `Field` | Tên cột |
| `Type` | Kiểu dữ liệu |
| `Null` | `YES` nếu được để trống, `NO` nếu không (cột khóa chính và cột `NOT NULL`) |
| `Key` | `PRI` là khóa chính, `UNI` là cột `UNIQUE`, `MUL` là cột có chỉ mục cho phép trùng giá trị (cột khóa ngoại luôn được MySQL tự tạo chỉ mục nên hiện `MUL`) |
| `Default` | Giá trị mặc định |
| `Extra` | Thông tin thêm, ví dụ `auto_increment` |

### 5.2. Xóa bảng với DROP TABLE

```sql
DROP TABLE r;
```

Câu lệnh xóa **toàn bộ** bảng `r`, gồm cả cấu trúc lẫn toàn bộ dữ liệu bên trong, và **không thể khôi phục**. Sau khi xóa, bảng `r` không còn tồn tại, mọi truy vấn tới nó đều báo lỗi.

Nếu bảng đang được bảng khác tham chiếu qua khóa ngoại thì MySQL không cho xóa, ví dụ `course` đang được `teaches` tham chiếu:

```sql
DROP TABLE course;
```

```text
ERROR 3730 (HY000): Cannot drop table 'course' referenced by a foreign key constraint 'teaches_ibfk_2' on table 'teaches'.
```

Phải xóa `teaches` trước rồi mới xóa được `course`, giống như phải gỡ tầng trên trước khi gỡ tầng dưới.

> [!CAUTION]
> `DROP TABLE` xóa luôn cả cấu trúc bảng. Nếu chỉ muốn xóa **dữ liệu** mà giữ lại bảng thì dùng `DELETE FROM r;` hoặc `TRUNCATE TABLE r;` (học ở bài sau).

### 5.3. Thêm cột với ALTER TABLE ... ADD

```sql
ALTER TABLE r ADD A D;
```

Trong đó `A` là tên cột mới được thêm vào bảng `r` và `D` là kiểu dữ liệu của `A`. Cột mới được thêm vào **cuối bảng**, tất cả các dòng đã có trước đó nhận giá trị `NULL` ở cột mới này.

### 5.4. Xóa cột với ALTER TABLE ... DROP

```sql
ALTER TABLE r DROP A;
```

Trong đó `A` là tên cột muốn xóa khỏi bảng `r`, dữ liệu của cột đó ở mọi dòng cũng bị xóa theo. Có thể viết đầy đủ là `ALTER TABLE r DROP COLUMN A`.

### 5.5. Ví dụ sử dụng

Ví dụ này giả định bảng `instructor` đã có 4 giảng viên mẫu (thêm ở [mục 6.3](#63-thêm-nhiều-dòng-trong-một-câu-lệnh)). Số điện thoại ở đây dùng `VARCHAR(15)` thay vì `CHAR(10)` như bảng `orders`, vì số liên lạc của giảng viên có thể là số máy bàn hoặc số quốc tế dạng `+84...`, không phải lúc nào cũng đúng 10 chữ số.

```sql
ALTER TABLE instructor ADD phone VARCHAR(15);
SELECT * FROM instructor;
```

**Kết quả:**

```text
+----+-----------------+-----------+--------------+-------+
| id | name            | dept_name | salary       | phone |
+----+-----------------+-----------+--------------+-------+
|  1 | Nguyễn Văn An   | CNTT      | 300000000.00 | NULL  |
|  2 | Trần Thị Bình   | TOAN      | 336000000.00 | NULL  |
|  3 | Lê Minh Cường   | CNTT      | 360000000.00 | NULL  |
|  4 | Phạm Thanh Dung | LY        | 324000000.00 | NULL  |
+----+-----------------+-----------+--------------+-------+
4 rows in set
```

Cột `phone` đã được thêm vào cuối bảng và mọi giảng viên đều có `phone` là `NULL` vì chưa nhập. Muốn bỏ cột này đi:

```sql
ALTER TABLE instructor DROP phone;
```

### 5.6. Thêm cột NOT NULL vào bảng đã có dữ liệu

Nếu thêm cột có `NOT NULL`, ví dụ `ALTER TABLE instructor ADD email VARCHAR(100) NOT NULL;`, vì các dòng cũ không thể nhận `NULL` nên MySQL gán ngầm giá trị "rỗng" của kiểu dữ liệu cho các dòng cũ (chuỗi rỗng `''` với kiểu chuỗi, `0` với kiểu số). Cần lưu ý ba điều:

1. Với kiểu ngày như `DATE NOT NULL`, giá trị ngầm là `'0000-00-00'`, nên câu lệnh báo lỗi vì chế độ `NO_ZERO_DATE` mặc định đang bật trên MySQL 8:

   ```text
   ERROR 1292 (22007): Incorrect date value: '0000-00-00' for column 'd' at row 1
   ```

2. Cách gán ngầm này là riêng của MySQL. PostgreSQL và SQL Server báo lỗi ngay khi bảng đã có dữ liệu mà cột mới `NOT NULL` lại không có `DEFAULT`.
3. Sau khi thêm, cột `email` không có giá trị mặc định, nên các câu `INSERT` về sau mà không nhập `email` sẽ báo lỗi:

   ```text
   ERROR 1364 (HY000): Field 'email' doesn't have a default value
   ```

Vì vậy cách viết đúng là khai báo luôn `DEFAULT` để tự chọn giá trị cho các dòng cũ và các dòng thêm sau này:

```sql
ALTER TABLE instructor
ADD email VARCHAR(100) NOT NULL DEFAULT 'chua_co@email.com';
```

---

## 6. Thêm dữ liệu với INSERT INTO

Sau khi tạo, bảng vẫn còn trống. Câu lệnh `INSERT INTO` dùng để chèn bản ghi (dòng) mới vào bảng. Có hai cách viết.

### 6.1. Cách 1: chỉ định tên cột

```sql
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...);
```

Các giá trị trong `VALUES` được gán cho các cột **theo đúng thứ tự** đã liệt kê: `value1` vào `column1`, `value2` vào `column2`, ... Những cột **không được liệt kê** sẽ nhận giá trị mặc định (`DEFAULT`), giá trị tự tăng (`AUTO_INCREMENT`) hoặc `NULL`. Nếu cột không được liệt kê lại có `NOT NULL` và không có giá trị mặc định thì báo lỗi.

### 6.2. Cách 2: không chỉ định tên cột

```sql
INSERT INTO table_name
VALUES (value1, value2, value3, ...);
```

Khi không ghi tên cột, phải truyền giá trị cho **tất cả các cột** và theo **đúng thứ tự các cột trong bảng** (thứ tự lúc `CREATE TABLE`, xem lại bằng `DESCRIBE`).

| Tiêu chí | Cách 1 (có tên cột) | Cách 2 (không tên cột) |
|---|---|---|
| Phải truyền đủ mọi cột | Không | Có |
| Phụ thuộc thứ tự cột trong bảng | Không | Có |
| Còn chạy đúng khi bảng thêm cột | Có | Không (báo lỗi số giá trị không khớp số cột) |
| Nên dùng trong code thực tế | Có | Không |

### 6.3. Thêm nhiều dòng trong một câu lệnh

Một câu `INSERT` có thể thêm nhiều dòng cùng lúc bằng cách viết nhiều bộ giá trị, mỗi bộ đặt trong ngoặc tròn và cách nhau bởi dấu phẩy. Dữ liệu mẫu cho bốn bảng ở mục 4.3:

```sql
INSERT INTO department VALUES
('CNTT', 'A', 500000000),
('TOAN', 'B', 300000000),
('LY', 'C', 250000000);

INSERT INTO instructor (name, dept_name, salary) VALUES
('Nguyễn Văn An', 'CNTT', 300000000),
('Trần Thị Bình', 'TOAN', 336000000),
('Lê Minh Cường', 'CNTT', 360000000),
('Phạm Thanh Dung', 'LY', 324000000);

INSERT INTO course VALUES
('CS101', 'Lập trình Java', 'CNTT', 3),
('CS201', 'Cơ sở dữ liệu', 'CNTT', 4),
('MA101', 'Giải tích', 'TOAN', 3);

INSERT INTO teaches VALUES
(1, 'CS101', 'HK1', 2026),
(1, 'CS201', 'HK1', 2026),
(2, 'MA101', 'HK1', 2026),
(3, 'CS201', 'HK2', 2026);
```

**Giải thích:**

- Bảng `instructor` dùng cách 1 và không truyền cột `id` nên MySQL tự đánh số 1, 2, 3, 4 lần lượt cho An, Bình, Cường, Dung. Cột `salary` là lương theo năm.
- Các bảng còn lại dùng cách 2 vì truyền đủ giá trị cho mọi cột.
- Thứ tự thêm dữ liệu giống thứ tự tạo bảng: phải có khoa trước rồi mới thêm giảng viên thuộc khoa đó, phải có giảng viên và môn học trước rồi mới phân công giảng dạy.

Sau khi thêm, dữ liệu của ba bảng `department`, `course` và `teaches` như sau (bảng `instructor` đã xem ở [mục 1.3](#13-cơ-sở-dữ-liệu-quan-hệ-bảng-dòng-cột)):

```text
department
+-----------+----------+--------------+
| dept_name | building | budget       |
+-----------+----------+--------------+
| CNTT      | A        | 500000000.00 |
| LY        | C        | 250000000.00 |
| TOAN      | B        | 300000000.00 |
+-----------+----------+--------------+

course
+-----------+----------------+-----------+---------+
| course_id | title          | dept_name | credits |
+-----------+----------------+-----------+---------+
| CS101     | Lập trình Java | CNTT      |       3 |
| CS201     | Cơ sở dữ liệu  | CNTT      |       4 |
| MA101     | Giải tích      | TOAN      |       3 |
+-----------+----------------+-----------+---------+

teaches
+---------------+-----------+----------+------+
| instructor_id | course_id | semester | year |
+---------------+-----------+----------+------+
|             1 | CS101     | HK1      | 2026 |
|             1 | CS201     | HK1      | 2026 |
|             2 | MA101     | HK1      | 2026 |
|             3 | CS201     | HK2      | 2026 |
+---------------+-----------+----------+------+
```

`department` hiện theo thứ tự khóa chính (`CNTT`, `LY`, `TOAN`) chứ không theo thứ tự đã thêm, đúng như việc kết quả truy vấn không có thứ tự cố định.

### 6.4. Khi dữ liệu vi phạm ràng buộc toàn vẹn

Các câu lệnh sau đều bị MySQL từ chối và báo lỗi, dữ liệu trong bảng không thay đổi:

```sql
-- Lỗi 1: khoa 'HOA' không tồn tại trong bảng department
INSERT INTO instructor (name, dept_name, salary)
VALUES ('Hoàng Ngọc Em', 'HOA', 310000000);

-- Lỗi 2: thiếu giá trị cho cột name (NOT NULL)
INSERT INTO instructor (dept_name, salary)
VALUES ('CNTT', 310000000);

-- Lỗi 3: mã môn 'CS101' đã tồn tại (trùng khóa chính)
INSERT INTO course
VALUES ('CS101', 'Mạng máy tính', 'CNTT', 3);
```

**Kết quả:**

```text
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`school`.`instructor`, CONSTRAINT `instructor_ibfk_1` FOREIGN KEY (`dept_name`) REFERENCES `department` (`dept_name`))
ERROR 1364 (HY000): Field 'name' doesn't have a default value
ERROR 1062 (23000): Duplicate entry 'CS101' for key 'course.PRIMARY'
```

| Lỗi | Mã lỗi | Ràng buộc bị vi phạm |
|---|---|---|
| Lỗi 1 | `1452` | Khóa ngoại |
| Lỗi 2 | `1364` | `NOT NULL` |
| Lỗi 3 | `1062` | Khóa chính |

> [!TIP]
> Khi gặp lỗi, hãy đọc kỹ thông báo: tên ràng buộc (`instructor_ibfk_1`), tên khóa (`course.PRIMARY`) cho biết chính xác cột nào sai. Các bản MySQL trước 8.0.19 ghi ngắn là `for key 'PRIMARY'`.

---

## 7. Cấu trúc cơ bản của câu truy vấn

Truy vấn là việc **lấy dữ liệu ra** từ cơ sở dữ liệu, đây là thao tác dùng nhiều nhất. Một câu truy vấn SQL cơ bản có dạng:

```sql
SELECT A1, A2, ..., An
FROM r1, r2, ..., rm
WHERE P;
```

| Mệnh đề | Trả lời câu hỏi | Ý nghĩa |
|---|---|---|
| `SELECT A1, ..., An` | Lấy **cái gì**? | Danh sách thuộc tính (cột) muốn lấy ra |
| `FROM r1, ..., rm` | Lấy **từ đâu**? | Các bảng (quan hệ) chứa dữ liệu |
| `WHERE P` | Lấy **những dòng nào**? | `P` là điều kiện lọc, chỉ dòng thỏa `P` mới được giữ. Có thể bỏ `WHERE` nếu muốn lấy tất cả các dòng |

Kết quả của một câu truy vấn luôn là **một quan hệ**, tức là một bảng mới gồm các cột và các dòng. Bảng kết quả này chỉ được hiển thị ra, **không được lưu** vào cơ sở dữ liệu và **không làm thay đổi** dữ liệu gốc.

Có hai điểm khác giữa bảng trong SQL và "quan hệ" trong lý thuyết cần nhớ:

1. Theo lý thuyết, quan hệ là một **tập hợp** nên không có dòng trùng nhau. Còn SQL làm việc theo kiểu **túi** (bag hay multiset): bảng và kết quả truy vấn **được phép có dòng trùng lặp**, muốn loại trùng phải dùng `DISTINCT` ([mục 8.2](#82-loại-bỏ-trùng-lặp-với-distinct)).
2. Các dòng trong kết quả **không có thứ tự cố định**. Nếu không dùng `ORDER BY` (học ở bài sau) thì MySQL có thể trả về các dòng theo thứ tự bất kỳ, thường phụ thuộc vào chỉ mục nó chọn để đọc dữ liệu.

**Thứ tự thực hiện:** tuy được viết theo thứ tự `SELECT` → `FROM` → `WHERE`, câu truy vấn được thực hiện theo thứ tự:

```mermaid
flowchart LR
    F["1. FROM<br/>lấy dữ liệu từ các bảng"] --> W["2. WHERE<br/>lọc các dòng thỏa điều kiện"] --> S["3. SELECT<br/>chọn các cột cần hiển thị"]
```

Ví dụ hình dung: muốn lấy tên các giảng viên khoa CNTT, ta mở danh sách giảng viên (`FROM`), gạch bỏ những người không thuộc CNTT (`WHERE`), rồi chỉ chép lại cột họ tên (`SELECT`).

> [!TIP]
> Thứ tự thực hiện giải thích vì sao **bí danh cột** đặt trong `SELECT` (ví dụ `salary / 12 AS monthly_salary`) **không dùng được trong `WHERE`**: khi `WHERE` chạy thì `SELECT` chưa chạy nên bí danh chưa tồn tại.

---

## 8. Mệnh đề SELECT

### 8.1. Chọn một hoặc nhiều cột

Mệnh đề `SELECT` liệt kê các thuộc tính mong muốn có trong kết quả, nhiều cột cách nhau bởi dấu phẩy. Ví dụ tìm tên của tất cả các giảng viên:

```sql
SELECT name
FROM instructor;
```

**Kết quả:**

```text
+-----------------+
| name            |
+-----------------+
| Nguyễn Văn An   |
| Trần Thị Bình   |
| Lê Minh Cường   |
| Phạm Thanh Dung |
+-----------------+
4 rows in set
```

Lấy tên và lương, cột nào viết trước thì hiển thị trước:

```sql
SELECT name, salary
FROM instructor;
```

**Kết quả:**

```text
+-----------------+--------------+
| name            | salary       |
+-----------------+--------------+
| Nguyễn Văn An   | 300000000.00 |
| Trần Thị Bình   | 336000000.00 |
| Lê Minh Cường   | 360000000.00 |
| Phạm Thanh Dung | 324000000.00 |
+-----------------+--------------+
4 rows in set
```

### 8.2. Loại bỏ trùng lặp với DISTINCT

SQL cho phép các dòng trùng lặp xuất hiện cả trong bảng lẫn trong kết quả truy vấn. Ví dụ tìm tên khoa của tất cả giảng viên:

```sql
SELECT dept_name FROM instructor;
```

**Kết quả:**

```text
+-----------+
| dept_name |
+-----------+
| CNTT      |
| CNTT      |
| LY        |
| TOAN      |
+-----------+
4 rows in set
```

Để loại bỏ các dòng trùng lặp, thêm từ khóa `DISTINCT` ngay sau `SELECT`:

```sql
SELECT DISTINCT dept_name FROM instructor;
```

**Kết quả:**

```text
+-----------+
| dept_name |
+-----------+
| CNTT      |
| LY        |
| TOAN      |
+-----------+
3 rows in set
```

**Giải thích:**

- Câu thứ nhất trả về 4 dòng, `CNTT` xuất hiện 2 lần vì có hai giảng viên cùng khoa CNTT (An và Cường).
- Câu thứ hai chỉ trả về 3 dòng, mỗi khoa xuất hiện một lần.
- Khi `SELECT DISTINCT` nhiều cột, hai dòng chỉ bị coi là trùng nếu giống nhau ở **tất cả** các cột được chọn. Ví dụ `SELECT DISTINCT name, dept_name` vẫn trả về 4 dòng vì tên các giảng viên khác nhau.

### 8.3. Lấy tất cả các cột với dấu *

Dấu `*` (đọc là "sao") thể hiện muốn lấy **tất cả các cột** của bảng, theo đúng thứ tự cột trong bảng:

```sql
SELECT *
FROM instructor;
```

**Kết quả:**

```text
+----+-----------------+-----------+--------------+
| id | name            | dept_name | salary       |
+----+-----------------+-----------+--------------+
|  1 | Nguyễn Văn An   | CNTT      | 300000000.00 |
|  2 | Trần Thị Bình   | TOAN      | 336000000.00 |
|  3 | Lê Minh Cường   | CNTT      | 360000000.00 |
|  4 | Phạm Thanh Dung | LY        | 324000000.00 |
+----+-----------------+-----------+--------------+
4 rows in set
```

> [!WARNING]
> Dấu `*` rất tiện khi muốn xem nhanh dữ liệu, nhưng trong chương trình thực tế nên ghi rõ tên cột cần lấy: truy vấn nhẹ hơn (không kéo về các cột lớn như `TEXT` khi không cần) và code Java đọc kết quả không bị ảnh hưởng khi bảng thêm hoặc bớt cột.

### 8.4. SELECT không cần FROM

Một giá trị hằng (giá trị cố định) có thể được lấy ra mà không cần `FROM`. Kết quả là một bảng có **1 cột và 1 dòng** chứa đúng giá trị đó, tên cột mặc định chính là giá trị. Có thể đặt tên cho cột bằng `AS`:

```sql
SELECT '437';
SELECT '437' AS FOO;
```

**Kết quả:**

```text
+-----+
| 437 |
+-----+
| 437 |
+-----+
1 row in set

+-----+
| FOO |
+-----+
| 437 |
+-----+
1 row in set
```

Cách này hay dùng để thử nhanh một phép tính hoặc một hàm, ví dụ `SELECT 10 * 3;` trả về `30`, `SELECT NOW();` trả về ngày giờ hiện tại.

### 8.5. Biểu thức số học trong SELECT

Mệnh đề `SELECT` có thể chứa các biểu thức số học với các phép toán `+` (cộng), `-` (trừ), `*` (nhân), `/` (chia) trên hằng số hoặc trên các thuộc tính. Ví dụ tính lương theo tháng của giảng viên (cột `salary` là lương theo năm):

```sql
SELECT id, name, salary / 12
FROM instructor;
```

**Kết quả:**

```text
+----+-----------------+-----------------+
| id | name            | salary / 12     |
+----+-----------------+-----------------+
|  1 | Nguyễn Văn An   | 25000000.000000 |
|  2 | Trần Thị Bình   | 28000000.000000 |
|  3 | Lê Minh Cường   | 30000000.000000 |
|  4 | Phạm Thanh Dung | 27000000.000000 |
+----+-----------------+-----------------+
4 rows in set
```

**Giải thích:**

- Kết quả có 3 cột: `id`, `name` và cột tính toán `salary / 12`. Cột `dept_name` không có vì không được chọn, cột `salary` gốc cũng không hiển thị.
- Phép chia trong MySQL hiển thị thêm nhiều chữ số thập phân (số chữ số thập phân của `salary` cộng thêm 4), đó là điều bình thường.

Tên cột `salary / 12` khá khó đọc, nên dùng `AS` để đặt lại tên:

```sql
SELECT id, name, salary / 12 AS monthly_salary
FROM instructor;
```

**Kết quả:**

```text
+----+-----------------+-----------------+
| id | name            | monthly_salary  |
+----+-----------------+-----------------+
|  1 | Nguyễn Văn An   | 25000000.000000 |
|  2 | Trần Thị Bình   | 28000000.000000 |
|  3 | Lê Minh Cường   | 30000000.000000 |
|  4 | Phạm Thanh Dung | 27000000.000000 |
+----+-----------------+-----------------+
4 rows in set
```

> [!IMPORTANT]
> Phép tính chỉ ảnh hưởng tới **kết quả hiển thị**, dữ liệu trong bảng `instructor` **không thay đổi**. Muốn thay đổi dữ liệu thật phải dùng lệnh `UPDATE` (học ở bài sau).

---

## 9. Mệnh đề FROM và WHERE

### 9.1. Lọc dữ liệu trên một bảng

Mệnh đề `WHERE` dùng các toán tử so sánh và toán tử logic ở [mục 3](#3-toán-tử-so-sánh-và-toán-tử-logic) để lọc dòng. Ví dụ tìm tên và lương của giảng viên khoa CNTT có lương trên 320 triệu:

```sql
SELECT name, salary
FROM instructor
WHERE dept_name = 'CNTT' AND salary > 320000000;
```

**Kết quả:**

```text
+---------------+--------------+
| name          | salary       |
+---------------+--------------+
| Lê Minh Cường | 360000000.00 |
+---------------+--------------+
1 row in set
```

Thứ tự thực hiện: `FROM` lấy 4 giảng viên, `WHERE` giữ lại những người vừa thuộc CNTT vừa có lương trên 320 triệu (chỉ còn Cường), `SELECT` lấy hai cột `name` và `salary`.

### 9.2. FROM nhiều bảng và tích Đề-các

Khi `FROM` có nhiều bảng, SQL ghép **mọi dòng của bảng này với mọi dòng của bảng kia**, phép ghép này gọi là **tích Đề-các** (Cartesian product). Ví dụ bảng A có 2 dòng (x, y) và bảng B có 3 dòng (1, 2, 3) thì tích Đề-các có 2 × 3 = 6 dòng:

```text
(x,1) (x,2) (x,3) (y,1) (y,2) (y,3)
```

Áp dụng cho bảng `instructor` và `teaches`:

```sql
SELECT *
FROM instructor, teaches;
```

Bảng `instructor` có 4 dòng, bảng `teaches` có 4 dòng nên kết quả có 4 × 4 = 16 dòng. Ba dòng đầu của kết quả (chỉ hiện một số cột):

```text
+----+-----------------+---------------+-----------+
| id | name            | instructor_id | course_id |
+----+-----------------+---------------+-----------+
|  4 | Phạm Thanh Dung |             1 | CS101     |
|  3 | Lê Minh Cường   |             1 | CS101     |
|  2 | Trần Thị Bình   |             1 | CS101     |
+----+-----------------+---------------+-----------+
... (16 rows in set)
```

Cả ba dòng này đều ghép một giảng viên (Dung, Cường, Bình) với phân công của giảng viên An (`instructor_id = 1`), đây là các dòng **không có ý nghĩa**. Vì vậy thông thường không dùng tích Đề-các trực tiếp mà phải kết hợp với `WHERE` để chỉ giữ lại những dòng khớp nhau.

### 9.3. Điều kiện nối trong WHERE

Điều kiện dùng để ghép đúng các dòng liên quan giữa hai bảng gọi là **điều kiện nối**.

**Ví dụ 1:** tìm tên của tất cả giảng viên đã tham gia dạy ít nhất một lớp học, trả về cả mã môn `course_id`.

```sql
SELECT name, course_id
FROM instructor, teaches
WHERE instructor.id = teaches.instructor_id;
```

**Kết quả:**

```text
+---------------+-----------+
| name          | course_id |
+---------------+-----------+
| Nguyễn Văn An | CS101     |
| Nguyễn Văn An | CS201     |
| Lê Minh Cường | CS201     |
| Trần Thị Bình | MA101     |
+---------------+-----------+
4 rows in set
```

Điều kiện `instructor.id = teaches.instructor_id` chỉ giữ lại những dòng mà phân công giảng dạy đúng là của giảng viên đó, nên từ 16 dòng chỉ còn 4 dòng. Giảng viên Phạm Thanh Dung không có trong kết quả vì chưa được phân công dạy môn nào.

**Ví dụ 2:** tìm tên của tất cả giảng viên **thuộc khoa CNTT** đã tham gia dạy ít nhất một lớp học, trả về cả `course_id`.

```sql
SELECT name, course_id
FROM instructor, teaches
WHERE instructor.id = teaches.instructor_id
  AND instructor.dept_name = 'CNTT';
```

**Kết quả:**

```text
+---------------+-----------+
| name          | course_id |
+---------------+-----------+
| Nguyễn Văn An | CS101     |
| Nguyễn Văn An | CS201     |
| Lê Minh Cường | CS201     |
+---------------+-----------+
3 rows in set
```

So với ví dụ 1, điều kiện `AND instructor.dept_name = 'CNTT'` loại thêm dòng của Trần Thị Bình (khoa TOAN), kết quả còn 3 dòng.

Cách viết điều kiện nối trong `WHERE` như trên là cách viết cổ điển, hay gặp trong giáo trình. Trong thực tế thường dùng cách viết tương đương `JOIN ... ON`, tách riêng điều kiện nối (sau `ON`) với điều kiện lọc (sau `WHERE`) nên dễ đọc hơn. Câu dưới đây cho kết quả giống hệt ví dụ 2, cú pháp `JOIN` sẽ được học kỹ ở bài sau:

```sql
SELECT name, course_id
FROM instructor JOIN teaches
    ON instructor.id = teaches.instructor_id
WHERE instructor.dept_name = 'CNTT';
```

> [!TIP]
> Với `n` bảng trong `FROM`, thường cần ít nhất `n - 1` điều kiện nối. Quên điều kiện nối không báo lỗi mà cho ra tích Đề-các rất lớn, ví dụ hai bảng 10,000 dòng sẽ cho 100 triệu dòng.

### 9.4. Ghi tên bảng trước tên cột

Khi hai bảng trong `FROM` có cột **trùng tên**, ví dụ bảng `instructor` và bảng `course` cùng có cột `dept_name`, phải ghi kèm tên bảng phía trước theo dạng `tên_bảng.tên_cột` như `instructor.dept_name`, `course.dept_name` để SQL biết đang nói tới cột của bảng nào. Nếu không, MySQL báo lỗi:

```sql
SELECT dept_name FROM instructor, course;
```

```text
ERROR 1052 (23000): Column 'dept_name' in field list is ambiguous
```

Với cột chỉ có ở một bảng thì có thể ghi hoặc không ghi tên bảng, nhưng ghi rõ giúp người đọc biết ngay cột thuộc bảng nào.

**Ví dụ 3:** liệt kê tên môn học và tòa nhà của khoa phụ trách môn đó.

```sql
SELECT course.title, department.building
FROM course, department
WHERE course.dept_name = department.dept_name;
```

**Kết quả:**

```text
+----------------+----------+
| title          | building |
+----------------+----------+
| Lập trình Java | A        |
| Cơ sở dữ liệu  | A        |
| Giải tích      | B        |
+----------------+----------+
3 rows in set
```

---

## 10. Toán tử đổi tên AS

SQL cho phép đổi tên cả **quan hệ** (bảng) và **thuộc tính** (cột) bằng từ khóa `AS` theo cú pháp `tên_cũ AS tên_mới`. Tên mới chỉ có hiệu lực trong câu truy vấn đó, tên thật của bảng và cột không thay đổi.

### 10.1. Đổi tên cột

Dùng để đặt tên dễ đọc cho cột kết quả, nhất là cột tính toán (đã thấy ở [mục 8.5](#85-biểu-thức-số-học-trong-select) với `monthly_salary`):

```sql
SELECT name AS ho_ten, salary AS luong_nam
FROM instructor;
```

**Kết quả:**

```text
+-----------------+--------------+
| ho_ten          | luong_nam    |
+-----------------+--------------+
| Nguyễn Văn An   | 300000000.00 |
| Trần Thị Bình   | 336000000.00 |
| Lê Minh Cường   | 360000000.00 |
| Phạm Thanh Dung | 324000000.00 |
+-----------------+--------------+
4 rows in set
```

### 10.2. Đổi tên bảng (đặt bí danh)

Đặt **bí danh** (alias) ngắn cho bảng giúp câu truy vấn gọn hơn khi phải ghi tên bảng trước tên cột nhiều lần:

```sql
SELECT name, course_id
FROM instructor AS I, teaches AS TE
WHERE I.id = TE.instructor_id;
```

**Kết quả:**

```text
+---------------+-----------+
| name          | course_id |
+---------------+-----------+
| Nguyễn Văn An | CS101     |
| Nguyễn Văn An | CS201     |
| Lê Minh Cường | CS201     |
| Trần Thị Bình | MA101     |
+---------------+-----------+
4 rows in set
```

Câu này cho kết quả giống hệt ví dụ 1 ở [mục 9.3](#93-điều-kiện-nối-trong-where), chỉ khác là `instructor` được gọi ngắn là `I` và `teaches` được gọi ngắn là `TE`.

> [!WARNING]
> Sau khi đã đặt bí danh, trong câu truy vấn phải dùng bí danh đó, viết tên bảng gốc sẽ bị lỗi:
>
> ```sql
> SELECT instructor.id FROM instructor AS I;
> ```
>
> ```text
> ERROR 1054 (42S22): Unknown column 'instructor.id' in 'field list'
> ```

### 10.3. So sánh các dòng trong cùng một bảng

Đổi tên đặc biệt cần thiết khi phải **so sánh các dòng trong cùng một bảng**, khi đó ta dùng một bảng hai lần với hai tên khác nhau (gọi là **tự nối**, self join). Ví dụ tạo thêm bảng `students` (khác với bảng `student` ở mục 4.4) và thêm dữ liệu:

```sql
CREATE TABLE students (
    student_code VARCHAR(10) PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    city VARCHAR(30)
);

INSERT INTO students VALUES
('SV01', 'Minh', 'Hà Nội'),
('SV02', 'Lan', 'TP.HCM'),
('SV03', 'Hùng', 'Hà Nội'),
('SV04', 'Mai', 'TP.HCM'),
('SV05', 'Tú', 'Đà Nẵng');
```

Liệt kê các cặp sinh viên ở cùng thành phố:

```sql
SELECT sv1.student_code, sv2.student_code
FROM students AS sv1, students AS sv2
WHERE sv1.student_code < sv2.student_code
  AND sv1.city = sv2.city;
```

**Kết quả:**

```text
+--------------+--------------+
| student_code | student_code |
+--------------+--------------+
| SV01         | SV03         |
| SV02         | SV04         |
+--------------+--------------+
2 rows in set
```

**Giải thích:**

- Bảng `students` được dùng hai lần với hai bí danh `sv1` và `sv2`, giống như có hai bản sao của cùng một bảng để ghép từng sinh viên với từng sinh viên (5 × 5 = 25 cặp).
- `sv1.city = sv2.city` giữ lại các cặp cùng thành phố.
- `sv1.student_code < sv2.student_code` loại bỏ cặp một sinh viên với chính mình như `(SV01, SV01)` và loại bỏ cặp bị lặp ngược như `(SV03, SV01)` vì đã có `(SV01, SV03)`.
- Nếu dùng `<>` thay cho `<` thì kết quả có 4 dòng vì mỗi cặp xuất hiện hai lần theo hai chiều.
- Kết quả có hai cột cùng tên `student_code`, có thể đặt lại tên bằng `sv1.student_code AS sv_a, sv2.student_code AS sv_b` cho dễ đọc. Nên đặt bí danh có ý nghĩa như `sv1`, `sv2` thay vì một chữ cái để câu truy vấn dài vẫn dễ theo dõi.

### 10.4. Từ khóa AS là không bắt buộc

`instructor AS T` tương đương với `instructor T`, `salary / 12 AS monthly_salary` tương đương với `salary / 12 monthly_salary`. Tuy nhiên nên viết `AS` cho rõ ràng, vì thiếu một dấu phẩy giữa hai cột (`SELECT name salary`) sẽ khiến `salary` bị hiểu thành bí danh của `name` mà không báo lỗi.

> [!NOTE]
> Riêng Oracle **không cho phép** dùng `AS` khi đặt bí danh cho bảng, phải viết `FROM instructor I`.

---

## 11. Lỗi thường gặp

| # | Lỗi | Hậu quả | Cách đúng |
|---|---|---|---|
| 1 | Quên dấu chấm phẩy `;` | Cửa sổ `mysql` chờ gõ tiếp, câu lệnh không chạy | Kết thúc mỗi câu bằng `;` |
| 2 | Quên dấu nháy đơn: `WHERE dept_name = CNTT` | `ERROR 1054: Unknown column 'CNTT' in 'where clause'` vì MySQL hiểu `CNTT` là tên cột | `WHERE dept_name = 'CNTT'`, tránh dùng nháy kép cho chuỗi vì một số hệ quản trị hiểu nháy kép là tên cột |
| 3 | Dùng `= NULL` để kiểm tra `NULL` | Không báo lỗi nhưng luôn trả về rỗng | `IS NULL`, `IS NOT NULL` |
| 4 | Viết ngày sai định dạng `'14/12/2026'` | Không được hiểu là ngày 14 tháng 12 | `'2026-12-14'` (năm-tháng-ngày) |
| 5 | Quên điều kiện nối khi `FROM` nhiều bảng | Tích Đề-các rất lớn và sai ý nghĩa | Với `n` bảng cần ít nhất `n - 1` điều kiện nối |
| 6 | Cột trùng tên không ghi tên bảng | `ERROR 1052: Column ... is ambiguous` | Ghi `tên_bảng.tên_cột` hoặc `bí_danh.tên_cột` |
| 7 | Sai thứ tự tạo bảng, thêm dữ liệu | Lỗi không tìm thấy bảng tham chiếu, `ERROR 1452` | Tạo và thêm dữ liệu bảng được tham chiếu trước, khi xóa thì ngược lại |
| 8 | Nhầm `DROP TABLE` với xóa dữ liệu | Mất cả bảng lẫn dữ liệu, không khôi phục được | Chỉ xóa dữ liệu thì dùng `DELETE FROM` hoặc `TRUNCATE TABLE` |
| 9 | Dùng `FLOAT`, `DOUBLE` cho tiền | Sai số làm tròn | Dùng `DECIMAL` |
| 10 | Lạm dụng `SELECT *` | Truy vấn nặng, code bị ảnh hưởng khi bảng đổi cột | Ghi rõ các cột cần lấy |
| 11 | Quên chọn cơ sở dữ liệu | `ERROR 1046 (3D000): No database selected` | Chạy `USE school;` trước |
| 12 | Dùng tên bảng gốc sau khi đặt bí danh | `ERROR 1054: Unknown column 'instructor.id'` | `FROM instructor AS I` thì viết `I.id` |
| 13 | Trộn `AND` với `OR` không có ngoặc | Không báo lỗi nhưng kết quả sai ý định vì `AND` được tính trước | Đặt ngoặc rõ ràng (xem [mục 3.3](#33-thứ-tự-ưu-tiên-của-toán-tử-logic)) |
| 14 | `TRUNCATE TABLE department;` khi bảng đang được khóa ngoại tham chiếu | `ERROR 1701: Cannot truncate a table referenced in a foreign key constraint`, kể cả khi bảng con không có dữ liệu | Xóa dữ liệu bảng con trước rồi dùng `DELETE FROM` |
| 15 | Khóa ngoại khác kiểu với cột được tham chiếu (`INT` với `INT UNSIGNED`, `BIGINT` với `INT`) | `ERROR 3780: ... are incompatible`, không tạo được bảng | Khai báo hai cột cùng kiểu, cùng `UNSIGNED`, cùng bảng mã |
| 16 | Viết `REFERENCES` ngay sau cột | Không báo lỗi nhưng **không có** khóa ngoại nào được tạo | Viết `FOREIGN KEY (...) REFERENCES ...(...)` ở cuối bảng |
| 17 | Lưu số điện thoại bằng kiểu số | Mất số 0 ở đầu (`0901234567` thành `901234567`) | Dùng `CHAR(10)` hoặc `VARCHAR(15)` |
| 18 | Dùng bí danh cột của `SELECT` trong `WHERE` | `ERROR 1054: Unknown column` vì `WHERE` chạy trước `SELECT` | Viết lại biểu thức trong `WHERE` |

---

## 12. Tổng hợp các câu lệnh

| Câu lệnh | Cú pháp | Công dụng |
|---|---|---|
| `CREATE DATABASE` | `CREATE DATABASE IF NOT EXISTS db; USE db;` | Tạo cơ sở dữ liệu (nếu chưa có) và chọn để làm việc |
| `SHOW TABLES` | `SHOW TABLES;` | Liệt kê các bảng trong cơ sở dữ liệu đang chọn |
| `CREATE TABLE` | `CREATE TABLE r (A1 D1, ..., ràng_buộc);` | Tạo bảng mới với các cột và ràng buộc |
| `PRIMARY KEY` | `PRIMARY KEY (A1, ...)` | Khai báo khóa chính |
| `FOREIGN KEY` | `FOREIGN KEY (A1, ...) REFERENCES r (B1, ...)` | Khai báo khóa ngoại tham chiếu tới bảng `r` |
| `DESCRIBE` | `DESCRIBE r;` | Xem cấu trúc các cột của bảng |
| `DROP TABLE` | `DROP TABLE r;` | Xóa toàn bộ bảng, cả cấu trúc và dữ liệu |
| `ALTER TABLE ... ADD` | `ALTER TABLE r ADD A D;` | Thêm cột `A` kiểu `D`, các dòng cũ nhận `NULL` |
| `ALTER TABLE ... DROP` | `ALTER TABLE r DROP A;` | Xóa cột `A` khỏi bảng |
| `INSERT INTO` | `INSERT INTO r (A1, ...) VALUES (v1, ...), (...);` | Thêm một hoặc nhiều dòng mới |
| `SELECT` | `SELECT A1, ... FROM r1, ... WHERE P;` | Truy vấn dữ liệu, kết quả là một quan hệ |
| `SELECT DISTINCT` | `SELECT DISTINCT A FROM r;` | Truy vấn và loại bỏ các dòng trùng lặp |
| `SELECT *` | `SELECT * FROM r;` | Lấy tất cả các cột của bảng |
| `WHERE` | `WHERE điều_kiện` (`=`, `<>`, `>`, `<`, `>=`, `<=`, `AND`, `OR`, `NOT`) | Lọc các dòng thỏa điều kiện |
| `IS NULL` | `WHERE A IS NULL` / `WHERE A IS NOT NULL` | Kiểm tra giá trị `NULL` |
| `AS` | `r AS T` hoặc `A AS B` | Đổi tên bảng hoặc cột trong câu truy vấn |

---

## 13. Tóm tắt nhanh

> [!NOTE]
> - **CSDL** là tập dữ liệu có cấu trúc, **DBMS** (MySQL, PostgreSQL, ...) là phần mềm quản lý nó. Bảng = quan hệ, cột = thuộc tính, dòng = bản ghi = bộ.
> - **DDL** làm việc với cấu trúc (`CREATE`, `ALTER`, `DROP`), **DML** làm việc với dữ liệu (`SELECT`, `INSERT`, `UPDATE`, `DELETE`), ngoài ra còn **DCL**, **TCL**.
> - Chọn kiểu dữ liệu vừa đủ dùng. Tiền dùng **`DECIMAL`**, không dùng `FLOAT`/`DOUBLE`. Số điện thoại dùng **kiểu chuỗi**. Ngày viết **`'YYYY-MM-DD'`**. `TIMESTAMP` chỉ tới năm **2038**.
> - So sánh dùng **một dấu `=`**, khác dùng `<>`. Thứ tự ưu tiên **`NOT` → `AND` → `OR`**, trộn `AND` với `OR` thì **đặt ngoặc**.
> - `NULL` là "không biết", kiểm tra bằng **`IS NULL`**, không dùng `= NULL`.
> - **Khóa chính**: không trùng, không `NULL`, một bảng một khóa chính. **Khóa ngoại**: giá trị phải tồn tại ở bảng được tham chiếu, hai cột **cùng kiểu**. Trong MySQL viết khóa ngoại **ở cuối bảng**.
> - Tạo bảng và thêm dữ liệu: **bảng được tham chiếu trước**. Xóa: **bảng chứa khóa ngoại trước**.
> - `INSERT` nên **ghi rõ tên cột**. `ALTER TABLE ADD` cột `NOT NULL` thì kèm **`DEFAULT`**.
> - Truy vấn thực hiện theo thứ tự **`FROM` → `WHERE` → `SELECT`**, kết quả là một bảng mới, **có thể trùng dòng** (dùng `DISTINCT`) và **không có thứ tự cố định** (dùng `ORDER BY`).
> - `FROM` nhiều bảng tạo **tích Đề-các**, luôn cần **điều kiện nối**. Cột trùng tên phải ghi **`tên_bảng.tên_cột`**. Đã đặt bí danh thì **phải dùng bí danh**.

---

## 14. Câu hỏi ôn tập

### Cơ sở dữ liệu và SQL

<details>
<summary><b>Câu 1:</b> Cơ sở dữ liệu và hệ quản trị cơ sở dữ liệu khác nhau thế nào? Kể tên 3 hệ quản trị cơ sở dữ liệu.</summary>

Cơ sở dữ liệu là tập hợp dữ liệu được tổ chức có cấu trúc, lưu trên máy tính. Hệ quản trị cơ sở dữ liệu (DBMS) là phần mềm dùng để tạo, lưu trữ và quản lý cơ sở dữ liệu, người dùng gửi câu lệnh SQL cho hệ quản trị chứ không sửa trực tiếp file dữ liệu. Ba hệ quản trị phổ biến: **MySQL**, **PostgreSQL**, **SQL Server**.

</details>

<details>
<summary><b>Câu 2:</b> Trong một bảng, bảng, cột và dòng còn được gọi là gì? Cho ví dụ.</summary>

Bảng còn gọi là **quan hệ** (relation). Cột còn gọi là **thuộc tính** (attribute), ví dụ cột `name`. Dòng còn gọi là **bản ghi** (record) hay **bộ** (tuple), ví dụ dòng của giảng viên Nguyễn Văn An.

</details>

<details>
<summary><b>Câu 3:</b> Các câu lệnh SQL được chia thành những nhóm nào?</summary>

**DDL** (định nghĩa cấu trúc) gồm `CREATE TABLE`, `ALTER TABLE`, `DROP TABLE`. **DML** (thao tác dữ liệu) gồm `SELECT`, `INSERT`, `UPDATE`, `DELETE`. **DCL** (phân quyền) gồm `GRANT`, `REVOKE`. **TCL** (giao dịch) gồm `COMMIT`, `ROLLBACK`. Một số giáo trình tách `SELECT` thành nhóm **DQL**.

</details>

<details>
<summary><b>Câu 4:</b> Lệnh <code>USE school;</code> dùng để làm gì? Quên lệnh này thì chuyện gì xảy ra?</summary>

`USE school;` chọn cơ sở dữ liệu `school` để làm việc, sau đó mọi bảng được tạo hoặc truy vấn đều thuộc `school`. Nếu quên, các lệnh `CREATE TABLE` hay `SELECT` sẽ báo lỗi `ERROR 1046 (3D000): No database selected`.

</details>

### Kiểu dữ liệu

<details>
<summary><b>Câu 5:</b> <code>TINYINT UNSIGNED</code> lưu được khoảng giá trị nào? <code>UNSIGNED</code> có ý nghĩa gì?</summary>

Từ 0 đến 255. `UNSIGNED` nghĩa là không dấu: cột chỉ nhận giá trị không âm, bù lại giới hạn dương tăng lên khoảng gấp đôi (từ 127 lên 255).

</details>

<details>
<summary><b>Câu 6:</b> <code>DECIMAL(8,2)</code> lưu được giá trị lớn nhất là bao nhiêu? Vì sao lưu tiền nên dùng <code>DECIMAL</code> thay vì <code>FLOAT</code>?</summary>

Tổng 8 chữ số, trong đó 2 chữ số thập phân nên phần nguyên có 6 chữ số, lớn nhất là **999999.99**. `DECIMAL` là kiểu dấu phẩy tĩnh, lưu chính xác tuyệt đối, còn `FLOAT` là kiểu dấu phẩy động, lưu gần đúng nên có thể sai số khi tính toán (ví dụ `0.1 + 0.2` khác `0.3`).

</details>

<details>
<summary><b>Câu 7:</b> Phân biệt <code>CHAR(10)</code> và <code>VARCHAR(10)</code>. Số điện thoại nên lưu bằng kiểu nào, vì sao?</summary>

`CHAR(10)` có độ dài cố định, luôn chiếm 10 ký tự (khoảng trắng đệm ở cuối được cắt bỏ khi đọc ra). `VARCHAR(10)` có độ dài thay đổi, tối đa 10 ký tự, chỉ tốn bộ nhớ theo độ dài thực tế. Số di động Việt Nam luôn có 10 chữ số nên dùng `CHAR(10)`, nếu cần lưu cả số máy bàn hoặc số quốc tế `+84...` thì dùng `VARCHAR(15)`. Luôn dùng kiểu chuỗi để không mất số 0 ở đầu.

</details>

<details>
<summary><b>Câu 8:</b> Viết ngày 25 tháng 3 năm 2026 lúc 8 giờ 30 phút theo định dạng của <code>DATETIME</code>. <code>DATETIME</code> và <code>TIMESTAMP</code> khác nhau ở những điểm nào?</summary>

`'2026-03-25 08:30:00'`. Cả hai đều dùng được `DEFAULT CURRENT_TIMESTAMP` và `ON UPDATE CURRENT_TIMESTAMP`. Khác nhau ở phạm vi (`DATETIME` từ năm 1000 đến 9999, `TIMESTAMP` từ `1970-01-01 00:00:01` đến `2038-01-19 03:14:07` UTC), múi giờ (`TIMESTAMP` được quy đổi theo múi giờ của phiên làm việc, `DATETIME` thì không) và dung lượng (`TIMESTAMP` 4 bytes, `DATETIME` 5 bytes).

</details>

<details>
<summary><b>Câu 9:</b> Lưu chuỗi 7 ký tự vào cột <code>VARCHAR(5)</code> thì chuyện gì xảy ra?</summary>

Ở chế độ nghiêm ngặt (strict mode, mặc định bật từ MySQL 5.7), MySQL báo lỗi `ERROR 1406: Data too long for column` và không thêm dòng. Nếu strict mode bị tắt, MySQL tự cắt chuỗi còn 5 ký tự kèm một cảnh báo, dữ liệu bị mất một phần.

</details>

### Toán tử và NULL

<details>
<summary><b>Câu 10:</b> Viết điều kiện lấy các giảng viên khoa TOAN hoặc khoa LY có lương trên 330 triệu. Vì sao cần dấu ngoặc?</summary>

`WHERE (dept_name = 'TOAN' OR dept_name = 'LY') AND salary > 330000000`. Cần dấu ngoặc vì thứ tự ưu tiên là `NOT`, rồi `AND`, rồi `OR`. Nếu bỏ ngoặc, MySQL hiểu thành mọi giảng viên khoa TOAN cộng với giảng viên khoa LY có lương trên 330 triệu.

</details>

<details>
<summary><b>Câu 11:</b> <code>NULL</code> là gì? Muốn tìm các đơn hàng chưa có ghi chú thì viết <code>note = NULL</code> có đúng không?</summary>

`NULL` nghĩa là không có dữ liệu (chưa biết hoặc chưa nhập), không phải số 0 hay chuỗi rỗng. Viết `note = NULL` là sai vì mọi phép so sánh với `NULL` đều cho kết quả `NULL` (kể cả `NULL = NULL`), `WHERE` không giữ dòng nào. Phải viết `note IS NULL`.

</details>

<details>
<summary><b>Câu 12:</b> Câu <code>WHERE dept_name = 'cntt'</code> có lấy được giảng viên khoa <code>'CNTT'</code> không?</summary>

Trên MySQL thì có, vì collation mặc định (`utf8mb4_0900_ai_ci`, `utf8mb4_unicode_ci`) có đuôi `_ci` nghĩa là không phân biệt hoa thường. Trên PostgreSQL hay Oracle thì không, vì các hệ quản trị này mặc định phân biệt hoa thường khi so sánh chuỗi.

</details>

### Tạo bảng và ràng buộc toàn vẹn

<details>
<summary><b>Câu 13:</b> Nêu ba ràng buộc toàn vẹn cơ bản và cú pháp khai báo khóa ngoại.</summary>

`PRIMARY KEY`: xác định duy nhất mỗi dòng, không trùng, không `NULL`. `FOREIGN KEY (A1, ..., An) REFERENCES r (B1, ..., Bn)`: giá trị phải tồn tại trong các cột được tham chiếu của bảng `r`, các cột hai bên phải cùng kiểu dữ liệu (ví dụ `INT` với `INT`, cùng có hoặc cùng không có `UNSIGNED`, kiểu chuỗi phải cùng bảng mã). `NOT NULL`: cột bắt buộc phải có giá trị.

</details>

<details>
<summary><b>Câu 14:</b> <code>PRIMARY KEY</code> và <code>UNIQUE</code> khác nhau thế nào?</summary>

Cả hai đều không cho trùng giá trị. Khác nhau ở chỗ `PRIMARY KEY` không cho `NULL` và mỗi bảng chỉ có đúng một, dùng để định danh mỗi dòng và được khóa ngoại tham chiếu tới. `UNIQUE` cho phép `NULL` và một bảng có thể có nhiều cột `UNIQUE`, dùng cho thông tin không được trùng như email, số điện thoại.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao bảng <code>teaches</code> cần khóa chính gồm nhiều cột <code>(instructor_id, course_id, semester, year)</code>?</summary>

Vì một giảng viên dạy nhiều môn và một môn có nhiều giảng viên, không cột nào đứng riêng xác định duy nhất được một dòng. Bộ bốn cột đảm bảo một giảng viên không bị phân công dạy cùng một môn hai lần trong cùng học kỳ của cùng năm.

</details>

<details>
<summary><b>Câu 16:</b> Khóa ngoại gồm nhiều cột trong bảng <code>takes</code> có ý nghĩa gì?</summary>

`FOREIGN KEY (course_id, sec_id, semester, year) REFERENCES section(course_id, sec_id, semester, year)` yêu cầu bộ 4 giá trị phải trùng khớp với đúng một dòng trong bảng `section`, tức là sinh viên chỉ đăng ký được lớp học phần có thật. Số cột và thứ tự cột phải giống với khóa chính được tham chiếu, và khóa ngoại nhiều cột bắt buộc viết ở cuối bảng.

</details>

<details>
<summary><b>Câu 17:</b> Có bảng <code>department</code> và bảng <code>instructor</code> (có khóa ngoại tham chiếu <code>department</code>). Phải tạo bảng và thêm dữ liệu theo thứ tự nào? Khi xóa bảng thì sao?</summary>

Tạo và thêm dữ liệu vào `department` trước, rồi mới đến `instructor`. Khi xóa thì ngược lại: xóa `instructor` trước rồi mới xóa được `department`, nếu xóa `department` trước MySQL báo `ERROR 3730: Cannot drop table ... referenced by a foreign key constraint`.

</details>

<details>
<summary><b>Câu 18:</b> Viết <code>dept_name VARCHAR(20) REFERENCES department(dept_name)</code> ngay sau định nghĩa cột trong MySQL thì có tạo được khóa ngoại không?</summary>

Không. MySQL (engine InnoDB) chấp nhận cú pháp này mà không báo lỗi nhưng bỏ qua, không có khóa ngoại nào được tạo nên dữ liệu sai vẫn thêm vào được. Trong MySQL phải viết `FOREIGN KEY (dept_name) REFERENCES department(dept_name)` ở cuối bảng.

</details>

<details>
<summary><b>Câu 19:</b> Ràng buộc <code>CHECK (credits > 0)</code> có luôn được MySQL kiểm tra không?</summary>

Chỉ từ MySQL 8.0.16 trở lên. Các bản cũ hơn chấp nhận cú pháp nhưng bỏ qua, nên giá trị vi phạm vẫn được thêm vào. Trên bản mới, thêm `credits = 0` sẽ báo `ERROR 3819: Check constraint ... is violated`.

</details>

### Thay đổi cấu trúc bảng và thêm dữ liệu

<details>
<summary><b>Câu 20:</b> Viết câu lệnh thêm cột <code>phone</code> kiểu <code>VARCHAR(15)</code> vào bảng <code>instructor</code>, sau đó xóa cột này. Khi vừa thêm, các dòng đã có nhận giá trị gì?</summary>

`ALTER TABLE instructor ADD phone VARCHAR(15);` và `ALTER TABLE instructor DROP phone;`. Khi vừa thêm, các dòng đã có nhận giá trị `NULL` ở cột `phone`.

</details>

<details>
<summary><b>Câu 21:</b> Thêm cột <code>NOT NULL</code> vào bảng đã có dữ liệu thì nên viết thế nào?</summary>

Nên kèm `DEFAULT`, ví dụ `ALTER TABLE instructor ADD email VARCHAR(100) NOT NULL DEFAULT 'chua_co@email.com';`. Nếu không có `DEFAULT`, MySQL gán ngầm giá trị rỗng (`''`, `0`) cho dòng cũ, báo lỗi với kiểu `DATE` (`'0000-00-00'` bị `NO_ZERO_DATE` chặn), và các câu `INSERT` sau không nhập cột đó sẽ báo `ERROR 1364`. PostgreSQL, SQL Server thì báo lỗi ngay.

</details>

<details>
<summary><b>Câu 22:</b> <code>DROP TABLE instructor</code> và <code>DELETE FROM instructor</code> khác nhau thế nào?</summary>

`DROP TABLE` xóa toàn bộ bảng gồm cả cấu trúc lẫn dữ liệu, không khôi phục được, sau đó bảng không còn tồn tại. `DELETE FROM` chỉ xóa dữ liệu bên trong, cấu trúc bảng vẫn còn để thêm dữ liệu mới.

</details>

<details>
<summary><b>Câu 23:</b> Viết câu lệnh thêm khoa <code>'HOA'</code> ở tòa nhà <code>'D'</code> với ngân sách 200 triệu vào bảng <code>department</code> theo cả hai cách. Nên dùng cách nào?</summary>

Cách 1: `INSERT INTO department (dept_name, building, budget) VALUES ('HOA', 'D', 200000000);`. Cách 2: `INSERT INTO department VALUES ('HOA', 'D', 200000000);`. Nên dùng cách 1 vì không phụ thuộc thứ tự cột, vẫn chạy đúng khi bảng được thêm cột.

</details>

<details>
<summary><b>Câu 24:</b> Câu lệnh <code>INSERT INTO instructor (name, dept_name, salary) VALUES ('Võ Văn Phúc', 'SINH', 300000000);</code> có chạy được không, vì sao?</summary>

Không chạy được nếu bảng `department` không có khoa `'SINH'`, vì vi phạm khóa ngoại `dept_name` và MySQL báo `ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails`.

</details>

### Truy vấn SELECT, FROM, WHERE

<details>
<summary><b>Câu 25:</b> Các mệnh đề <code>SELECT</code>, <code>FROM</code>, <code>WHERE</code> được thực hiện theo thứ tự nào? Kết quả của câu truy vấn có thứ tự dòng cố định không?</summary>

`FROM` lấy dữ liệu từ các bảng, `WHERE` lọc các dòng thỏa điều kiện, cuối cùng `SELECT` chọn các cột cần hiển thị. Kết quả là một quan hệ (một bảng mới) có thể chứa dòng trùng, chỉ hiển thị chứ không lưu, và không có thứ tự cố định nếu không dùng `ORDER BY`.

</details>

<details>
<summary><b>Câu 26:</b> Với dữ liệu mẫu, <code>SELECT dept_name FROM instructor;</code> và <code>SELECT DISTINCT dept_name FROM instructor;</code> lần lượt trả về bao nhiêu dòng? Vì sao?</summary>

Câu thứ nhất trả về 4 dòng (CNTT xuất hiện hai lần cùng TOAN, LY) vì SQL cho phép dòng trùng. Câu thứ hai trả về 3 dòng (CNTT, LY, TOAN) vì `DISTINCT` loại bỏ dòng CNTT bị trùng.

</details>

<details>
<summary><b>Câu 27:</b> <code>SELECT salary / 12 FROM instructor;</code> có làm thay đổi cột <code>salary</code> trong bảng không?</summary>

Không. Biểu thức số học trong `SELECT` chỉ ảnh hưởng tới kết quả hiển thị, dữ liệu trong bảng giữ nguyên. Muốn thay đổi dữ liệu thật phải dùng `UPDATE`.

</details>

<details>
<summary><b>Câu 28:</b> Bảng <code>instructor</code> có 4 dòng, bảng <code>teaches</code> có 5 dòng. <code>SELECT * FROM instructor, teaches;</code> trả về bao nhiêu dòng? Viết lại câu truy vấn để chỉ lấy tên giảng viên và mã môn họ dạy.</summary>

Trả về 4 × 5 = 20 dòng (tích Đề-các). Câu đúng: `SELECT name, course_id FROM instructor, teaches WHERE instructor.id = teaches.instructor_id;` hoặc viết bằng `JOIN`: `SELECT name, course_id FROM instructor JOIN teaches ON instructor.id = teaches.instructor_id;`.

</details>

<details>
<summary><b>Câu 29:</b> Khi nào phải ghi <code>tên_bảng.tên_cột</code>? Chuyện gì xảy ra nếu đã đặt bí danh <code>FROM instructor AS I</code> mà vẫn viết <code>instructor.id</code>?</summary>

Phải ghi khi hai bảng trong `FROM` có cột trùng tên (ví dụ `instructor.dept_name` và `course.dept_name`), nếu không MySQL báo `ERROR 1052: Column 'dept_name' in field list is ambiguous`. Khi đã đặt bí danh thì phải dùng bí danh `I.id`, viết `instructor.id` sẽ báo `ERROR 1054: Unknown column 'instructor.id'`.

</details>

<details>
<summary><b>Câu 30:</b> Viết câu truy vấn liệt kê các cặp mã sinh viên ở cùng thành phố trong bảng <code>students(student_code, name, city)</code>, mỗi cặp chỉ xuất hiện một lần. Vì sao dùng <code>&lt;</code> mà không dùng <code>&lt;&gt;</code>?</summary>

```sql
SELECT sv1.student_code, sv2.student_code
FROM students AS sv1, students AS sv2
WHERE sv1.student_code < sv2.student_code
  AND sv1.city = sv2.city;
```

Dùng `<` để loại cặp một sinh viên với chính mình và cặp bị lặp ngược. Nếu dùng `<>` thì mỗi cặp xuất hiện hai lần theo hai chiều, ví dụ cả `(SV01, SV03)` lẫn `(SV03, SV01)`.

</details>

---

<p align="right"><a href="#sql-cơ-bản-mysql">Về đầu trang</a></p>
