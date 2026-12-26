# Bài 1: Làm quen với SQL (SQL Fundamentals)

> **Database · SQL · Bài 1/16**
>
> SQL là kỹ năng gần như bắt buộc với mọi vị trí lập trình viên backend, kể cả thực tập sinh. Bài này dành cho người **chưa biết gì về cơ sở dữ liệu**: bắt đầu từ việc cài đặt và chạy câu lệnh đầu tiên, sau đó đi từ kiểu dữ liệu, toán tử so sánh, ràng buộc toàn vẹn, thay đổi cấu trúc bảng đến câu truy vấn `SELECT ... FROM ... WHERE`, đổi tên bằng `AS` và thêm dữ liệu bằng `INSERT INTO`. Bài tiếp theo: [SQL nâng cao về ràng buộc, thao tác dữ liệu và toán tử lọc](./02-data-manipulation.md).

**Sau bài này bạn sẽ nắm được:**

- [x] Cơ sở dữ liệu, hệ quản trị cơ sở dữ liệu, bảng, dòng, cột và các nhóm lệnh SQL
- [x] Chọn kiểu dữ liệu phù hợp: số nguyên, số thực, chuỗi, ngày giờ
- [x] Toán tử so sánh, toán tử logic, thứ tự ưu tiên và giá trị `NULL`
- [x] Ràng buộc toàn vẹn: khóa chính, khóa ngoại, `NOT NULL`, và cách MySQL chặn dữ liệu sai
- [x] Thay đổi cấu trúc bảng bằng `DROP TABLE`, `ALTER TABLE ... ADD`, `ALTER TABLE ... DROP`
- [x] Viết truy vấn `SELECT`, `DISTINCT`, `*`, biểu thức số học, `FROM` nhiều bảng, điều kiện nối, đổi tên bằng `AS`, tự nối
- [x] Thêm dữ liệu bằng `INSERT INTO` một dòng và nhiều dòng

**Bản đồ bài học:**

```mermaid
mindmap
  root((SQL cơ bản))
    Nền tảng
      CSDL và DBMS
      Bảng, dòng, cột
      DDL, DML, DCL, TCL
    Kiểu dữ liệu
      Số nguyên
      Số thực, DECIMAL
      Chuỗi
      Ngày giờ
    Điều kiện
      So sánh
      AND, OR, NOT
      NULL
    Cấu trúc bảng
      PRIMARY KEY
      FOREIGN KEY
      NOT NULL
      ALTER, DROP
    Truy vấn
      SELECT, DISTINCT
      FROM, tích Đề-các
      WHERE, điều kiện nối
      AS, tự nối
    Thêm dữ liệu
      INSERT INTO
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Cài MySQL rồi chạy **script dữ liệu mẫu** ở [mục 2](#2-dữ-liệu-mẫu-dùng-trong-bài) trước tiên, mọi ví dụ trong bài đều dùng chung dữ liệu này.
> 2. Với mỗi câu truy vấn, **đoán kết quả trước** rồi mới chạy và so với phần **Kết quả**.
> 4. Cuối bài tự trả lời 30 câu hỏi ôn tập, câu nào sai thì quay lại mục tương ứng.

> [!NOTE]
> **Môi trường:** mọi câu lệnh và kết quả trong bài đã được chạy thật trên **MySQL 8.0.46**. Thứ tự các dòng trong kết quả có thể khác trên máy bạn nếu câu truy vấn không có `ORDER BY` (xem [mục 7](#7-cấu-trúc-cơ-bản-của-câu-truy-vấn)), nhưng **tập các dòng** thì luôn giống.

> [!NOTE]
> **Kiến thức cần có trước:** không cần gì cả. Bài này bắt đầu từ con số 0.
>
> **Cách làm theo:** chạy script dữ liệu `first_try` ở phần mở đầu và `school` ở [mục 2](#2-dữ-liệu-mẫu-dùng-trong-bài) **một lần** trước khi gõ các ví dụ. Khối lệnh nào có những tên chung chung như `table_name`, `column1`, `condition` thì đó là **khuôn mẫu cú pháp** để đọc, không phải để chạy.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Làm quen với cơ sở dữ liệu và SQL](#1-làm-quen-với-cơ-sở-dữ-liệu-và-sql)
2. [Dữ liệu mẫu dùng trong bài](#2-dữ-liệu-mẫu-dùng-trong-bài)
3. [Kiểu dữ liệu](#3-kiểu-dữ-liệu)
4. [Toán tử so sánh và toán tử logic](#4-toán-tử-so-sánh-và-toán-tử-logic)
5. [Ràng buộc toàn vẹn trong bảng](#5-ràng-buộc-toàn-vẹn-trong-bảng)
6. [Thay đổi cấu trúc bảng](#6-thay-đổi-cấu-trúc-bảng)
7. [Cấu trúc cơ bản của câu truy vấn](#7-cấu-trúc-cơ-bản-của-câu-truy-vấn)
8. [Mệnh đề SELECT](#8-mệnh-đề-select)
9. [Mệnh đề FROM và điều kiện nối](#9-mệnh-đề-from-và-điều-kiện-nối)
10. [Toán tử đổi tên AS](#10-toán-tử-đổi-tên-as)
11. [Thêm dữ liệu với INSERT INTO](#11-thêm-dữ-liệu-với-insert-into)
12. [Lỗi thường gặp](#12-lỗi-thường-gặp)
13. [Tổng hợp các câu lệnh](#13-tổng-hợp-các-câu-lệnh)
14. [Tóm tắt nhanh](#14-tóm-tắt-nhanh)
15. [Bài tập thực hành](#15-bài-tập-thực-hành)
16. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Phòng đào tạo của một trường quản lý điểm bằng file Excel. Cô Lan gửi file cho thầy Minh qua email, thầy sửa rồi gửi lại, trong lúc đó cô Lan cũng đã sửa bản của mình. Cuối kỳ có bốn file: `diem.xlsx`, `diem_moi.xlsx`, `diem_moi_final.xlsx`, `diem_final_that.xlsx`. Không ai biết bản nào đúng.

Tệ hơn, có người gõ điểm `80` thay vì `8.0`, và Excel vẫn vui vẻ nhận.

**Cơ sở dữ liệu** giải quyết cả hai chuyện: chỉ có **một nơi** lưu duy nhất, nhiều người cùng dùng một lúc, và nó **từ chối** những dữ liệu sai quy định. **SQL** là ngôn ngữ để bạn ra lệnh cho nó.

![Bốn người cùng sửa một file Excel nên có bốn phiên bản khác nhau, còn cơ sở dữ liệu là một nơi duy nhất mọi người cùng dùng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/01-story.png)

### Cài đặt MySQL

| Hệ điều hành | Cách cài |
| :--- | :--- |
| **Windows** | Vào [dev.mysql.com/downloads](https://dev.mysql.com/downloads/), tải **MySQL Community Server** và **MySQL Workbench**, cài như phần mềm bình thường. Khi được hỏi, đặt mật khẩu cho tài khoản `root` và **ghi lại** |
| **macOS** | Tải hai phần mềm trên từ cùng trang, hoặc dùng Homebrew: `brew install mysql` |
| **Đã quen Docker** | `docker run --name mysql-learn -e MYSQL_ROOT_PASSWORD=123456 -p 3306:3306 -d mysql:8.4` |

Phân biệt hai thứ vừa cài: **MySQL Server** là phần mềm chạy ngầm, giữ dữ liệu và làm việc thật. **MySQL Workbench** chỉ là cửa sổ để bạn gõ lệnh và xem kết quả. Bài học chạy trên MySQL 8.0, bản 8.4 cũng dùng được.

### 5 phút đầu tiên: tạo bảng và lấy dữ liệu

Mở Workbench, bấm vào kết nối **Local instance**, dán đoạn sau vào ô soạn thảo rồi bấm biểu tượng tia sét để chạy:

```sql
CREATE DATABASE first_try;          -- 1. tạo một cơ sở dữ liệu
USE first_try;                      -- 2. chọn nó để làm việc

CREATE TABLE friends (              -- 3. kẻ một bảng có hai cột
    name VARCHAR(50),
    age INT
);

INSERT INTO friends VALUES ('An', 20), ('Bình', 19), ('Chi', 21);   -- 4. ghi ba dòng

SELECT name, age FROM friends WHERE age >= 20;                      -- 5. hỏi: ai từ 20 tuổi trở lên?
```

**Kết quả:**

```text
+------+------+
| name | age  |
+------+------+
| An   |   20 |
| Chi  |   21 |
+------+------+
2 rows in set
```

Bạn vừa dùng SQL để làm ba việc quan trọng nhất: **tạo** bảng, **thêm** dữ liệu và **hỏi** dữ liệu. Câu cuối đọc gần như tiếng Anh: *lấy tên và tuổi, từ bảng friends, với điều kiện tuổi từ 20 trở lên*. Phần chữ sau `--` là chú thích cho người đọc, MySQL bỏ qua.

Workbench hiện kết quả dạng lưới thay vì khung `+---+` như trên, nội dung thì giống nhau. Xem xong hãy xóa đi cho gọn: `DROP DATABASE first_try;`. Nếu chạy lại mà gặp lỗi `database exists` thì cũng chạy câu này trước.

### Lộ trình toàn bộ Database

Đây là bài đầu tiên của cả phần Database: **36 bài học** và **105 bài LeetCode**. Chưa cần quan tâm phần dưới. Khi học xong một phần và tự hỏi "tiếp theo học gì?", hãy quay lại đây:

![Lộ trình sáu phần của Database, từ câu lệnh đầu tiên tới hệ thống nhiều máy chủ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/01-roadmap.png)

| Thứ tự | Phần | Số bài | Học xong bạn sẽ |
| :---: | :--- | :---: | :--- |
| 1 | **SQL** (đang ở đây) | 16 | Viết được mọi câu truy vấn, hiểu index và giao dịch |
| 2 | [Thiết kế](../design/01-entity-relationship-model.md) | 6 | Vẽ sơ đồ thực thể, tách bảng đúng, thiết kế một hệ thống hoàn chỉnh |
| 3 | [Hiệu năng](../performance/01-innodb-architecture.md) | 5 | Đọc kế hoạch thực thi, biến câu 5 giây thành 5 mili giây |
| 4 | [Vận hành](../administration/01-users-and-permissions.md) | 4 | Phân quyền, chặn SQL injection, sao lưu, tìm lỗi, đổi bảng khi đang chạy |
| 5 | [Mở rộng](../scaling/01-replication.md) | 2 | Dùng nhiều máy chủ: chép dữ liệu, chia dữ liệu |
| 6 | [NoSQL](../nosql/01-sql-vs-nosql.md) | 3 | Biết khi nào dùng Redis, MongoDB, khi nào không |

**Riêng 16 bài SQL:**

| Bài | Bạn sẽ trả lời được |
| :--- | :--- |
| **1. Làm quen với SQL** | Tạo bảng và lấy dữ liệu thế nào? |
| [2. Thao tác và lọc dữ liệu](./02-data-manipulation.md) | Sửa, xóa, đếm, tìm theo tên thế nào? |
| [3. Hàm và phép toán tập hợp](./03-functions-and-set-operations.md) | Tính tuổi, định dạng ngày, gộp hai danh sách thế nào? |
| [4. Sắp xếp và gom nhóm](./04-sorting-and-grouping.md) | Mỗi khoa có bao nhiêu người, khoa nào đông nhất? |
| [5. Kết hợp nhiều bảng](./05-joins.md) | Thông tin nằm ở hai bảng thì ghép lại thế nào? |
| [6. Truy vấn con](./06-subqueries.md) | Ai có lương cao hơn mức trung bình? |
| [7. Chỉ mục](./07-indexes.md) | Vì sao câu này chạy 5 giây, làm sao còn 5 mili giây? |
| [8. Giao dịch](./08-transactions.md) | Nhiều người cùng sửa một dòng thì ai đúng? |
| [9. ACID](./09-acid.md) | Đang chuyển tiền mà mất điện thì tiền có mất không? |
| [10. Window function](./10-window-functions.md) | Ba người lương cao nhất **mỗi phòng** là ai? |
| [11. CTE](./11-common-table-expressions.md) | Lấy cả cây danh mục, câu dài viết sao cho dễ đọc? |
| [12. View](./12-views.md) | Cho người khác xem dữ liệu mà giấu bớt cột thế nào? |
| [13. Procedure và trigger](./13-stored-procedures-and-triggers.md) | Bắt database tự làm một việc khi có dữ liệu mới? |
| [14. JSON](./14-json-data.md) | Mỗi sản phẩm một bộ thuộc tính khác nhau thì lưu sao? |
| [15. Truy vấn báo cáo](./15-analytical-queries.md) | Doanh thu từng tháng, tỷ lệ quay lại, chuỗi ngày liên tiếp? |
| [16. MySQL và PostgreSQL](./16-mysql-and-postgresql.md) | Đổi database thì phải sửa câu lệnh nào? |

**Nên đi theo đường nào?**

- **Mới bắt đầu:** SQL bài 1 tới 6, học **theo thứ tự**. Xong bài nào thì làm nhóm LeetCode của bài đó.
- **Sắp phỏng vấn thực tập:** SQL bài 1 tới 10, Thiết kế bài 1 tới 3, Hiệu năng bài 2 và 3, Vận hành bài 1, NoSQL bài 1.
- **Sắp làm đồ án:** SQL bài 1 tới 8, cả phần Thiết kế, Vận hành bài 1 và 2.
- **Phần Mở rộng** để dành cho lúc ôn thiết kế hệ thống, hoặc khi thật sự có nhiều người dùng.

**105 bài LeetCode, chia thành 18 nhóm** (55 Easy, 39 Medium, 11 Hard). Bài nào cũng miễn phí. Học xong bài nào thì làm nhóm của bài đó, trong mỗi nhóm làm Easy trước:

| Học xong | Nhóm (số bài) | Các bài, bấm vào số để mở |
| :--- | :--- | :--- |
| bài 1 | **Lọc và sắp xếp** (5)<br/>`WHERE`, `ORDER BY` | Easy: [584](../leetcode/filtering-and-sorting/0584-find-customer-referee.md), [595](../leetcode/filtering-and-sorting/0595-big-countries.md), [620](../leetcode/filtering-and-sorting/0620-not-boring-movies.md), [1148](../leetcode/filtering-and-sorting/1148-article-views-i.md), [1757](../leetcode/filtering-and-sorting/1757-recyclable-and-low-fat-products.md) |
| [bài 2](./02-data-manipulation.md) | **So khớp mẫu chữ** (6)<br/>`LIKE`, `REGEXP` | Easy: [1517](../leetcode/pattern-matching/1517-find-users-with-valid-e-mails.md), [1527](../leetcode/pattern-matching/1527-patients-with-a-condition.md), [3436](../leetcode/pattern-matching/3436-find-valid-emails.md), [3465](../leetcode/pattern-matching/3465-find-products-with-valid-serial-numbers.md)<br/>Medium: [3475](../leetcode/pattern-matching/3475-dna-pattern-recognition.md)<br/>Hard: [3451](../leetcode/pattern-matching/3451-find-invalid-ip-addresses.md) |
| [bài 2](./02-data-manipulation.md) | **Sửa và xóa dữ liệu** (2)<br/>`UPDATE`, `DELETE` | Easy: [196](../leetcode/data-modification/0196-delete-duplicate-emails.md), [627](../leetcode/data-modification/0627-swap-sex-of-employees.md) |
| [bài 3](./03-functions-and-set-operations.md) | **Rẽ nhánh theo điều kiện** (4)<br/>`CASE`, `IF` | Easy: [610](../leetcode/conditional-expressions/0610-triangle-judgement.md), [1873](../leetcode/conditional-expressions/1873-calculate-special-bonus.md)<br/>Medium: [608](../leetcode/conditional-expressions/0608-tree-node.md), [626](../leetcode/conditional-expressions/0626-exchange-seats.md) |
| [bài 3](./03-functions-and-set-operations.md) | **Xử lý chuỗi** (4)<br/>`CONCAT`, `SUBSTRING`, `GROUP_CONCAT` | Easy: [1484](../leetcode/string-functions/1484-group-sold-products-by-the-date.md), [1667](../leetcode/string-functions/1667-fix-names-in-a-table.md), [1683](../leetcode/string-functions/1683-invalid-tweets.md)<br/>Hard: [3374](../leetcode/string-functions/3374-first-letter-capitalization-ii.md) |
| [bài 3](./03-functions-and-set-operations.md) | **Gộp nhiều kết quả** (5)<br/>`UNION`, `UNION ALL` | Easy: [1789](../leetcode/set-operations/1789-primary-department-for-each-employee.md), [1795](../leetcode/set-operations/1795-rearrange-products-table.md)<br/>Medium: [602](../leetcode/set-operations/0602-friend-requests-ii-who-has-the-most-friends.md), [1341](../leetcode/set-operations/1341-movie-rating.md), [1907](../leetcode/set-operations/1907-count-salary-categories.md) |
| [bài 4](./04-sorting-and-grouping.md) | **Gom nhóm** (9)<br/>`GROUP BY`, `COUNT`, `SUM`, `MIN` | Easy: [511](../leetcode/group-by/0511-game-play-analysis-i.md), [586](../leetcode/group-by/0586-customer-placing-the-largest-number-of-orders.md), [1141](../leetcode/group-by/1141-user-activity-for-the-past-30-days-i.md), [1633](../leetcode/group-by/1633-percentage-of-users-attended-a-contest.md), [1693](../leetcode/group-by/1693-daily-leads-and-partners.md), [1729](../leetcode/group-by/1729-find-followers-count.md), [1741](../leetcode/group-by/1741-find-total-time-spent-by-each-employee.md), [1890](../leetcode/group-by/1890-the-latest-login-in-2020.md), [2356](../leetcode/group-by/2356-number-of-unique-subjects-taught-by-each-teacher.md) |
| [bài 4](./04-sorting-and-grouping.md) | **Lọc nhóm** (11)<br/>`HAVING` | Easy: [182](../leetcode/having/0182-duplicate-emails.md), [596](../leetcode/having/0596-classes-with-at-least-5-students.md), [619](../leetcode/having/0619-biggest-single-number.md), [1050](../leetcode/having/1050-actors-and-directors-who-cooperated-at-least-three-times.md), [1084](../leetcode/having/1084-sales-analysis-iii.md), [1327](../leetcode/having/1327-list-the-products-ordered-in-a-period.md), [1587](../leetcode/having/1587-bank-account-summary-ii.md), [3570](../leetcode/having/3570-find-books-with-no-available-copies.md), [3793](../leetcode/having/3793-find-users-with-high-token-usage.md)<br/>Medium: [1045](../leetcode/having/1045-customers-who-bought-all-products.md), [3657](../leetcode/having/3657-find-loyal-customers.md) |
| [bài 4](./04-sorting-and-grouping.md) | **Đếm và cộng có điều kiện** (11)<br/>`SUM(IF(...))`, `AVG`, tỷ lệ | Easy: [1179](../leetcode/conditional-aggregation/1179-reformat-department-table.md), [1211](../leetcode/conditional-aggregation/1211-queries-quality-and-percentage.md)<br/>Medium: [1193](../leetcode/conditional-aggregation/1193-monthly-transactions-i.md), [1393](../leetcode/conditional-aggregation/1393-capital-gainloss.md), [3220](../leetcode/conditional-aggregation/3220-odd-and-even-transactions.md), [3497](../leetcode/conditional-aggregation/3497-analyze-subscription-conversion.md), [3601](../leetcode/conditional-aggregation/3601-find-drivers-with-improved-fuel-efficiency.md), [3642](../leetcode/conditional-aggregation/3642-find-books-with-polarized-opinions.md), [3705](../leetcode/conditional-aggregation/3705-find-golden-hour-customers.md)<br/>Hard: [262](../leetcode/conditional-aggregation/0262-trips-and-users.md), [3673](../leetcode/conditional-aggregation/3673-find-zombie-sessions.md) |
| [bài 5](./05-joins.md) | **Nối bảng** (10)<br/>`JOIN`, `LEFT JOIN`, `CROSS JOIN` | Easy: [175](../leetcode/joins/0175-combine-two-tables.md), [577](../leetcode/joins/0577-employee-bonus.md), [1068](../leetcode/joins/1068-product-sales-analysis-i.md), [1075](../leetcode/joins/1075-project-employees-i.md), [1251](../leetcode/joins/1251-average-selling-price.md), [1280](../leetcode/joins/1280-students-and-examinations.md), [1378](../leetcode/joins/1378-replace-employee-id-with-the-unique-identifier.md), [1407](../leetcode/joins/1407-top-travellers.md)<br/>Medium: [1158](../leetcode/joins/1158-market-analysis-i.md), [1934](../leetcode/joins/1934-confirmation-rate.md) |
| [bài 5](./05-joins.md) | **Tìm thứ không tồn tại** (5)<br/>`LEFT JOIN ... IS NULL`, `NOT IN` | Easy: [183](../leetcode/anti-joins/0183-customers-who-never-order.md), [607](../leetcode/anti-joins/0607-sales-person.md), [1581](../leetcode/anti-joins/1581-customer-who-visited-but-did-not-make-any-transactions.md), [1965](../leetcode/anti-joins/1965-employees-with-missing-information.md), [1978](../leetcode/anti-joins/1978-employees-whose-manager-left-the-company.md) |
| [bài 5](./05-joins.md) | **Nối bảng với chính nó** (7)<br/>Hai bí danh cho một bảng | Easy: [181](../leetcode/self-joins/0181-employees-earning-more-than-their-managers.md), [197](../leetcode/self-joins/0197-rising-temperature.md), [1661](../leetcode/self-joins/1661-average-time-of-process-per-machine.md), [1731](../leetcode/self-joins/1731-the-number-of-employees-which-report-to-each-employee.md)<br/>Medium: [570](../leetcode/self-joins/0570-managers-with-at-least-5-direct-reports.md), [3521](../leetcode/self-joins/3521-find-product-recommendation-pairs.md)<br/>Hard: [3554](../leetcode/self-joins/3554-find-category-recommendation-pairs.md) |
| [bài 6](./06-subqueries.md) | **Truy vấn con** (6)<br/>`IN (SELECT ...)`, làm nhiều bước | Medium: [176](../leetcode/subqueries/0176-second-highest-salary.md), [550](../leetcode/subqueries/0550-game-play-analysis-iv.md), [1070](../leetcode/subqueries/1070-product-sales-analysis-iii.md), [1174](../leetcode/subqueries/1174-immediate-food-delivery-ii.md), [3586](../leetcode/subqueries/3586-find-covid-recovery-patients.md), [3611](../leetcode/subqueries/3611-find-overbooked-employees.md) |
| [bài 10](./10-window-functions.md) | **Xếp hạng, N dòng đầu mỗi nhóm** (9)<br/>`ROW_NUMBER`, `RANK`, `DENSE_RANK` | Medium: [177](../leetcode/ranking/0177-nth-highest-salary.md), [178](../leetcode/ranking/0178-rank-scores.md), [184](../leetcode/ranking/0184-department-highest-salary.md), [1164](../leetcode/ranking/1164-product-price-at-a-given-date.md), [3421](../leetcode/ranking/3421-find-students-who-improved.md), [3564](../leetcode/ranking/3564-seasonal-sales-analysis.md), [3626](../leetcode/ranking/3626-find-stores-with-inventory-imbalance.md), [3716](../leetcode/ranking/3716-find-churn-risk-customers.md)<br/>Hard: [185](../leetcode/ranking/0185-department-top-three-salaries.md) |
| [bài 10](./10-window-functions.md) | **Cộng dồn, trượt cửa sổ** (4)<br/>`SUM() OVER`, `COUNT() OVER` | Medium: [585](../leetcode/window-aggregates/0585-investments-in-2016.md), [1204](../leetcode/window-aggregates/1204-last-person-to-fit-in-the-bus.md), [1321](../leetcode/window-aggregates/1321-restaurant-growth.md), [3808](../leetcode/window-aggregates/3808-find-emotionally-consistent-users.md) |
| [bài 10](./10-window-functions.md) | **So với dòng trước, dòng sau** (2)<br/>`LAG`, `LEAD` | Medium: [3580](../leetcode/lag-and-lead/3580-find-consistently-improving-employees.md)<br/>Hard: [3764](../leetcode/lag-and-lead/3764-most-common-course-pairs.md) |
| [bài 10](./10-window-functions.md) | **Dãy liên tiếp** (4)<br/>Số thứ tự và phép trừ | Medium: [180](../leetcode/consecutive-rows/0180-consecutive-numbers.md)<br/>Hard: [601](../leetcode/consecutive-rows/0601-human-traffic-of-stadium.md), [3617](../leetcode/consecutive-rows/3617-find-students-with-study-spiral-pattern.md), [3832](../leetcode/consecutive-rows/3832-find-users-with-persistent-behavior-patterns.md) |
| [bài 11](./11-common-table-expressions.md) | **Duyệt cây** (1)<br/>`WITH RECURSIVE` | Hard: [3482](../leetcode/recursive-queries/3482-analyze-organization-hierarchy.md) |

Vài bài Medium và Hard dùng thêm kỹ thuật của bài sau (`JOIN`, CTE, window function). Gặp bài chưa hiểu thì bỏ qua, học tiếp rồi quay lại.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Dữ liệu (data)** | Thông tin cần lưu lại | Tên, tuổi, điểm |
| **Cơ sở dữ liệu (database)** | Nơi lưu dữ liệu có tổ chức | Tủ hồ sơ |
| **Bảng (table)** | Dữ liệu về một loại đối tượng | Một ngăn: "Hồ sơ giảng viên" |
| **Cột (column)** | Một loại thông tin | Mục "Họ tên" trên mẫu hồ sơ |
| **Dòng (row)** | Thông tin của một đối tượng cụ thể | Một tờ hồ sơ |
| **Truy vấn (query)** | Câu hỏi gửi cho cơ sở dữ liệu | "Cho tôi xem hồ sơ khoa Toán" |
| **Khóa chính (primary key)** | Cột phân biệt dòng này với dòng khác, không trùng | Số căn cước |
| **Khóa ngoại (foreign key)** | Cột trỏ tới dòng ở bảng khác | Ghi "thuộc phòng 3" trong hồ sơ nhân viên |
| **Ràng buộc (constraint)** | Quy định mà dữ liệu phải tuân theo | "Ô này không được để trống" |
| `NULL` | Chưa biết, chưa có | Ô để trống trên đơn |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4.1, 4.2, 7, 8.1 đến 8.4, 11.1 đến 11.3 | Viết được câu `SELECT ... FROM ... WHERE` |
| **Lần hai** | 3, 4.3, 4.4, 5.1, 5.2, 5.4, 8.5, 9, 10.1, 10.2, 10.4 | Tạo bảng đúng kiểu, lấy dữ liệu từ hai bảng |
| **Khi ôn phỏng vấn** | 5.3, 6, 8.6, 10.3, 11.4 | Chi tiết dễ bị hỏi |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#15-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Làm quen với cơ sở dữ liệu và SQL

### 1.1. Dữ liệu, cơ sở dữ liệu và hệ quản trị

**Dữ liệu** là các thông tin cần lưu lại: họ tên giảng viên, mã môn học, số tiền lương. Khi dữ liệu còn ít có thể ghi vào sổ hay file Excel, nhưng khi có hàng triệu dòng và nhiều người cùng đọc ghi một lúc thì cần một cách lưu trữ có tổ chức hơn.

**Cơ sở dữ liệu** (database, viết tắt CSDL) là tập hợp dữ liệu được tổ chức có cấu trúc, lưu trên máy tính để tìm kiếm, thêm, sửa, xóa nhanh và chính xác.

**Hệ quản trị cơ sở dữ liệu** (DBMS, Database Management System) là phần mềm tạo và quản lý CSDL. Chương trình (hay người dùng) không tự mở file dữ liệu ra sửa mà **gửi câu lệnh SQL** cho hệ quản trị, hệ quản trị thực hiện rồi trả kết quả về:

```mermaid
flowchart LR
    A["Người dùng / Ứng dụng Java<br/>(Workbench, Spring Boot...)"] -- "câu lệnh SQL" --> B["Hệ quản trị CSDL<br/>MySQL Server"]
    B -- "đọc / ghi" --> C[("Cơ sở dữ liệu<br/>các bảng")]
    B -- "kết quả hoặc thông báo lỗi" --> A
```

Nếu các từ trên còn lạ, hãy nghĩ tới một quán ăn:

![Người dùng gửi câu SQL cho MySQL Server, MySQL Server đọc ghi các bảng rồi trả kết quả](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/01-client-server.png)

| Hệ quản trị | Ghi chú |
| :--- | :--- |
| **MySQL** | Mã nguồn mở, rất phổ biến trong web, **được dùng trong bài này** |
| **PostgreSQL** | Mã nguồn mở, mạnh về chuẩn SQL và tính năng nâng cao |
| **SQL Server** | Của Microsoft, phổ biến trong doanh nghiệp dùng .NET |
| **Oracle** | Thương mại, dùng nhiều ở ngân hàng, hệ thống lớn |
| **SQLite** | Lưu cả CSDL trong một file, dùng trong ứng dụng di động |

### 1.2. Bảng, dòng, cột

Trong **cơ sở dữ liệu quan hệ**, dữ liệu nằm trong các **bảng** trông giống trang tính Excel:

![Bảng instructor: cột là thuộc tính, dòng là bản ghi, cả bảng là quan hệ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/01-table-anatomy.png)

| Thuật ngữ thực hành | Thuật ngữ lý thuyết | Ý nghĩa |
| :--- | :--- | :--- |
| **Bảng** (table) | **Quan hệ** (relation) | Lưu thông tin về một loại đối tượng: giảng viên, môn học, khoa |
| **Cột** (column) | **Thuộc tính** (attribute) | Một loại thông tin, có **kiểu dữ liệu cố định**: `full_name`, `salary` |
| **Dòng** (row) | **Bản ghi** (record) hay **bộ** (tuple) | Thông tin của **một** đối tượng cụ thể: giảng viên Nguyễn Văn An |

Các bảng **liên kết** với nhau qua giá trị chung. Cột `dept_name` của `instructor` cho biết giảng viên thuộc khoa nào, tên khoa đó phải có trong bảng `department`. Nhờ vậy thông tin của khoa (tòa nhà, ngân sách) chỉ lưu **một lần** trong `department` chứ không lặp lại ở từng giảng viên.

### 1.3. SQL và các nhóm lệnh

**SQL** (Structured Query Language) là ngôn ngữ để "nói chuyện" với hệ quản trị CSDL quan hệ. Mỗi yêu cầu gửi đi là một **câu lệnh** (statement), yêu cầu lấy dữ liệu ra gọi là **truy vấn** (query).

| Nhóm | Tên đầy đủ | Làm việc với | Câu lệnh | Học ở |
| :--- | :--- | :--- | :--- | :--- |
| **DDL** | Data Definition Language | **Cấu trúc** bảng | `CREATE`, `ALTER`, `DROP` | Bài này |
| **DML** | Data Manipulation Language | **Dữ liệu** trong bảng | `SELECT`, `INSERT`, `UPDATE`, `DELETE` | Bài này và bài 2 |
| **DCL** | Data Control Language | Quyền người dùng | `GRANT`, `REVOKE` | Bài sau |
| **TCL** | Transaction Control Language | Giao dịch | `COMMIT`, `ROLLBACK` | Bài sau |

Hình dung DDL là **kẻ khung, đặt tên cột** cho cuốn sổ, còn DML là **ghi, đọc, sửa, xóa** các dòng trong sổ. Một số giáo trình tách riêng `SELECT` thành nhóm **DQL** (Data Query Language).

### 1.4. Quy tắc viết câu lệnh

1. **Từ khóa và tên cột không phân biệt hoa thường**: `SELECT`, `select`, `Select` như nhau, `Name`, `NAME`, `name` cũng như nhau. Riêng **tên bảng** và **tên CSDL** thì trên Linux **có** phân biệt, trên Windows, macOS thì không. Quy ước an toàn: **viết HOA từ khóa, viết thường tên bảng và tên cột**.
2. Mỗi câu lệnh kết thúc bằng dấu chấm phẩy `;`.
3. Câu lệnh viết trên một hay nhiều dòng đều được, nên xuống dòng ở mỗi mệnh đề cho dễ đọc.
4. **Chuỗi** và **ngày tháng** đặt trong **dấu nháy đơn thẳng** `'...'`, ví dụ `'Khoa An toàn Thông tin'`, `'2024-12-31'`. **Số** viết trực tiếp, ví dụ `25000000`.
5. Chú thích một dòng bắt đầu bằng `-- ` (hai gạch ngang **và một khoảng trắng**), chú thích nhiều dòng đặt trong `/* ... */`.

```sql
select full_name, salary from instructor where dept_name = 'Khoa An toàn Thông tin';

-- Cùng câu lệnh, viết dễ đọc hơn
SELECT full_name, salary
FROM instructor
WHERE dept_name = 'Khoa An toàn Thông tin';
```

> [!WARNING]
> **Coi chừng dấu nháy cong:** khi chép code từ Word, PowerPoint hay trang web, dấu nháy thẳng `'` có thể bị tự đổi thành **dấu nháy cong** `‘ ’`. MySQL sẽ hiểu `‘CNTT’` thành tên cột và báo lỗi `ERROR 1054 (42S22): Unknown column '‘CNTT’' in 'where clause'`. Gặp lỗi lạ này thì hãy kiểm tra lại dấu nháy.

---

## 2. Dữ liệu mẫu dùng trong bài

Toàn bộ bài dùng chung CSDL `school` dưới đây, mô phỏng một trường đại học nhỏ: các khoa, giảng viên, môn học, phân công giảng dạy và sinh viên.

![Sơ đồ CSDL mẫu school gồm department, instructor, course, teaches và students](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/01-school-schema.png)

| Bảng | Ý nghĩa | Khóa chính | Khóa ngoại |
| :--- | :--- | :--- | :--- |
| `department` | Khoa: tên khoa, tòa nhà, ngân sách | `dept_name` | |
| `instructor` | Giảng viên: mã tự tăng, họ tên, khoa, lương tháng | `id` | `dept_name` → `department` |
| `course` | Môn học: mã tự tăng, mã môn (không trùng), tên, số tín chỉ, khoa phụ trách | `id` | `dept_name` → `department` |
| `teaches` | Phân công: giảng viên nào dạy môn nào, học kỳ nào | `(instructor_id, course_id, term)` | `instructor_id` → `instructor`, `course_id` → `course` |
| `students` | Sinh viên và thành phố, dùng cho ví dụ tự nối ở mục 10 | `student_code` | |

**Script tạo dữ liệu** (chạy một lần, chạy lại thì dữ liệu được tạo mới từ đầu nhờ `DROP DATABASE IF EXISTS`):

```sql
DROP DATABASE IF EXISTS school;
CREATE DATABASE school CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE school;

CREATE TABLE department (
    dept_name VARCHAR(50),
    building VARCHAR(10),
    budget DECIMAL(12,2),
    PRIMARY KEY (dept_name)
);

CREATE TABLE instructor (
    id INT AUTO_INCREMENT,
    full_name VARCHAR(50) NOT NULL,
    dept_name VARCHAR(50),
    salary DECIMAL(12,2),
    PRIMARY KEY (id),
    FOREIGN KEY (dept_name) REFERENCES department(dept_name)
);

CREATE TABLE course (
    id INT AUTO_INCREMENT,
    code VARCHAR(10) NOT NULL UNIQUE,
    name VARCHAR(100) NOT NULL,
    credit INT,
    dept_name VARCHAR(50),
    PRIMARY KEY (id),
    FOREIGN KEY (dept_name) REFERENCES department(dept_name)
);

CREATE TABLE teaches (
    instructor_id INT,
    course_id INT,
    term VARCHAR(30),
    PRIMARY KEY (instructor_id, course_id, term),
    FOREIGN KEY (instructor_id) REFERENCES instructor(id),
    FOREIGN KEY (course_id) REFERENCES course(id)
);

CREATE TABLE students (
    student_code VARCHAR(10),
    name VARCHAR(50) NOT NULL,
    city VARCHAR(30),
    PRIMARY KEY (student_code)
);

INSERT INTO department VALUES
('Khoa Công nghệ Thông tin', 'A', 900000000),
('Khoa Điện tử Viễn thông', 'B', 700000000),
('Khoa Khoa học Máy tính', 'C', 800000000),
('Khoa Kỹ thuật Máy tính', 'D', 600000000),
('Khoa Khoa học Dữ liệu', 'E', 650000000),
('Khoa An toàn Thông tin', 'F', 500000000);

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

INSERT INTO course (code, name, credit, dept_name) VALUES
('IT1001', 'Nhập môn lập trình', 3, 'Khoa Công nghệ Thông tin'),
('IT1002', 'Cấu trúc dữ liệu và giải thuật', 4, 'Khoa Khoa học Máy tính'),
('IT2001', 'Cơ sở dữ liệu', 3, 'Khoa Công nghệ Thông tin'),
('IT2002', 'Lập trình hướng đối tượng', 3, 'Khoa Khoa học Máy tính'),
('ET1001', 'Điện tử số', 3, 'Khoa Điện tử Viễn thông'),
('DS1001', 'Nhập môn khoa học dữ liệu', 2, 'Khoa Khoa học Dữ liệu'),
('SE1001', 'An toàn mạng', 2, 'Khoa An toàn Thông tin'),
('CE1001', 'Kiến trúc máy tính', 3, 'Khoa Kỹ thuật Máy tính');

INSERT INTO teaches VALUES
(1, 1, 'Học kỳ 1 2024-2025'),
(1, 3, 'Học kỳ 2 2024-2025'),
(2, 5, 'Học kỳ 1 2024-2025'),
(3, 3, 'Học kỳ 1 2024-2025'),
(3, 4, 'Học kỳ 2 2024-2025'),
(4, 2, 'Học kỳ 1 2024-2025'),
(6, 5, 'Học kỳ 2 2024-2025'),
(7, 6, 'Học kỳ 1 2024-2025'),
(9, 8, 'Học kỳ 2 2024-2025'),
(10, 1, 'Học kỳ 2 2024-2025'),
(11, 6, 'Học kỳ 2 2024-2025'),
(13, 7, 'Học kỳ 1 2024-2025');

INSERT INTO students VALUES
('SV01', 'Minh', 'Hà Nội'),
('SV02', 'Lan', 'TP.HCM'),
('SV03', 'Hùng', 'Hà Nội'),
('SV04', 'Mai', 'TP.HCM'),
('SV05', 'Tú', 'Đà Nẵng');
```

> [!IMPORTANT]
> **Lỗi font tiếng Việt khi chạy bằng dòng lệnh.** Trên Linux, nếu chạy `mysql -u root < setup.sql` mà không chỉ định bảng mã, client có thể gửi dữ liệu theo bảng mã `latin1` và tên giảng viên bị lưu thành chuỗi lỗi kiểu `Nguyá»…n VÄƒn An`. Cách đúng là `mysql -u root --default-character-set=utf8mb4 < setup.sql`. MySQL Workbench, DBeaver, phpMyAdmin đã dùng `utf8mb4` sẵn nên không gặp lỗi này.

Sau khi chạy, bảng `instructor` có 13 dòng:

```sql
SELECT * FROM instructor;
```

**Kết quả:**

```text
+----+-----------------+--------------------------+-------------+
| id | full_name       | dept_name                | salary      |
+----+-----------------+--------------------------+-------------+
|  1 | Nguyễn Văn An   | Khoa Công nghệ Thông tin | 25000000.00 |
|  2 | Trần Thị Bình   | Khoa Điện tử Viễn thông  | 28000000.00 |
|  3 | Lê Minh Cường   | Khoa Công nghệ Thông tin | 30000000.00 |
|  4 | Phạm Thanh Dung | Khoa Khoa học Máy tính   | 27000000.00 |
|  5 | Hoàng Ngọc Em   | Khoa Kỹ thuật Máy tính   | 26000000.00 |
|  6 | Vũ Thị Phương   | Khoa Điện tử Viễn thông  | 29000000.00 |
|  7 | Đỗ Minh Quân    | Khoa Khoa học Dữ liệu    | 32000000.00 |
|  8 | Ngô Lan Hương   | Khoa Khoa học Máy tính   | 27500000.00 |
|  9 | Bùi Quang Tuấn  | Khoa Kỹ thuật Máy tính   | 26800000.00 |
| 10 | Trịnh Mai Linh  | Khoa Công nghệ Thông tin | 31000000.00 |
| 11 | Lý Thanh Tùng   | Khoa Khoa học Dữ liệu    | 33000000.00 |
| 12 | Mai Thị Hoa     | Khoa An toàn Thông tin   | 28500000.00 |
| 13 | Đinh Quốc Việt  | Khoa An toàn Thông tin   | 29500000.00 |
+----+-----------------+--------------------------+-------------+
13 rows in set
```

Bảng `course` có 8 môn (cột `id` tự tăng từ 1 đến 8 theo đúng thứ tự thêm): `IT1001` Nhập môn lập trình, `IT1002` Cấu trúc dữ liệu và giải thuật, `IT2001` Cơ sở dữ liệu, `IT2002` Lập trình hướng đối tượng, `ET1001` Điện tử số, `DS1001` Nhập môn khoa học dữ liệu, `SE1001` An toàn mạng, `CE1001` Kiến trúc máy tính. Bảng `teaches` có 12 dòng phân công trong hai học kỳ, trong đó ba giảng viên **chưa được phân công** là Hoàng Ngọc Em (id 5), Ngô Lan Hương (id 8) và Mai Thị Hoa (id 12).

> [!TIP]
> **Cột `salary` là lương tháng** (25 triệu, 28 triệu...). Vì vậy ở mục 8.6, ví dụ tính toán của bài dùng `salary * 12` để ra lương năm.

---

## 3. Kiểu dữ liệu

Khi tạo bảng, **mỗi cột phải có một kiểu dữ liệu**. Kiểu quyết định cột lưu được giá trị gì (số, chữ, ngày), lớn tới đâu và tốn bao nhiêu bộ nhớ. Đưa giá trị sai kiểu hay vượt giới hạn vào thì MySQL báo lỗi. Nguyên tắc chọn kiểu: **vừa đủ dùng**.

![Bốn nhóm kiểu dữ liệu: số nguyên, số thực, chuỗi, ngày giờ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/01-data-types.png)

### 3.1. Số nguyên (Integer Types)

Dùng cho giá trị **không có phần thập phân**: mã số, số lượng, tuổi, năm.

| Kiểu | Dung lượng | Phạm vi có dấu | Phạm vi `UNSIGNED` |
| :--- | :---: | :--- | :--- |
| `TINYINT` | 1 byte | -128 đến 127 | 0 đến 255 |
| `SMALLINT` | 2 byte | -32,768 đến 32,767 | 0 đến 65,535 |
| `MEDIUMINT` | 3 byte | -8,388,608 đến 8,388,607 | 0 đến 16,777,215 |
| `INT` | 4 byte | -2,147,483,648 đến 2,147,483,647 (khoảng 2,1 tỷ) | 0 đến 4,294,967,295 |
| `BIGINT` | 8 byte | khoảng -9,2 × 10<sup>18</sup> đến 9,2 × 10<sup>18</sup> | 0 đến khoảng 1,8 × 10<sup>19</sup> |

- `UNSIGNED` nghĩa là **không dấu**: cột chỉ nhận giá trị từ 0 trở lên, bù lại giới hạn dương tăng khoảng gấp đôi. Tuổi không âm và không quá 255 nên có thể khai báo `age TINYINT UNSIGNED`.
- Ví dụ: `quantity SMALLINT`, vì số lượng một mặt hàng trong đơn không vượt quá 32,767.
- `INT` là kiểu dùng nhiều nhất, `BIGINT` dùng khi số rất lớn (mã đơn hàng của sàn thương mại điện tử, số lượt xem).

### 3.2. Số thực (Floating-Point và Fixed-Point)

| Kiểu | Cách lưu | Độ chính xác | Dùng khi |
| :--- | :--- | :--- | :--- |
| `FLOAT` | Dấu phẩy động, **gần đúng** | Khoảng 7 chữ số | Số đo khoa học, không cần tuyệt đối chính xác |
| `DOUBLE` | Dấu phẩy động, **gần đúng** | Khoảng 15 chữ số | Như `FLOAT` nhưng chính xác hơn |
| `DECIMAL(M,D)` | Dấu phẩy tĩnh, **chính xác tuyệt đối** | Theo `M`, `D` | **Tiền tệ**, điểm số, mọi giá trị cần chính xác |

Trong `DECIMAL(M,D)`, **`M` là tổng số chữ số** (cả phần nguyên lẫn phần thập phân), **`D` là số chữ số sau dấu thập phân**. `NUMERIC(M,D)` là tên khác của `DECIMAL`, trong MySQL hai kiểu này giống hệt nhau.

| Khai báo | Phần nguyên | Giá trị lớn nhất | Ví dụ dùng |
| :--- | :---: | :--- | :--- |
| `DECIMAL(10,2)`, ví dụ cột `amount` | 8 chữ số | 99,999,999.99 | Thành tiền một đơn hàng |
| `DECIMAL(12,2)` (cột `salary`) | 10 chữ số | 9,999,999,999.99 | Lương, ngân sách |
| `DECIMAL(3,1)` | 2 chữ số | 99.9 | Điểm thang 10 như 8.5 |
| `DECIMAL(4,0)` | 4 chữ số | 9999 | Năm như 2026 |

> [!IMPORTANT]
> Trong SQL, phần thập phân viết bằng **dấu chấm**: `8.5`, không phải `8,5`.

**Vì sao tiền phải dùng `DECIMAL`?** `FLOAT`, `DOUBLE` lưu gần đúng nên có sai số nhỏ khi tính toán, giống `float`, `double` trong Java. Câu sau so sánh phép cộng trên số `DOUBLE` (viết dạng `0.1e0`) và trên số `DECIMAL` (viết dạng `0.1`):

```sql
SELECT 0.1e0 + 0.2e0 = 0.3e0 AS double_equal,
       0.1 + 0.2 = 0.3 AS decimal_equal;
```

**Kết quả:**

```text
+--------------+---------------+
| double_equal | decimal_equal |
+--------------+---------------+
|            0 |             1 |
+--------------+---------------+
1 row in set
```

MySQL dùng `1` cho **đúng**, `0` cho **sai**. Với `DOUBLE`, `0.1 + 0.2` thực chất là `0.30000000000000004` nên khác `0.3`, còn `DECIMAL` thì đúng bằng `0.3`.

> [!WARNING]
> Trong sách cũ bạn có thể gặp `FLOAT(M,D)` và `DOUBLE(M,D)`. Cách viết này đã **lỗi thời** từ MySQL 8.0.17, chạy `CREATE TABLE t (f FLOAT(7,2));` vẫn được nhưng kèm cảnh báo:
>
> ```text
> Warning 1681: Specifying number of digits for floating point data types is deprecated and will be removed in a future release.
> ```
>
> Nên chỉ viết `FLOAT`, `DOUBLE`, còn khi cần cố định số chữ số thập phân thì dùng `DECIMAL(M,D)`.

### 3.3. Kiểu chuỗi (String Types)

| Kiểu | Độ dài | Bộ nhớ | Ví dụ dùng |
| :--- | :--- | :--- | :--- |
| `CHAR(N)` | **Cố định** N ký tự, N tối đa 255 | Luôn tốn đủ N ký tự (đệm khoảng trắng ở cuối) | Mã tỉnh, số điện thoại di động 10 số |
| `VARCHAR(N)` | **Thay đổi**, tối đa N ký tự | Chỉ tốn theo độ dài thật, cộng 1 đến 2 byte lưu độ dài | Họ tên, email, ví dụ `username VARCHAR(50)` |
| `TEXT` | Tối đa 65,535 byte (khoảng 64 KB) | Theo độ dài thật | Mô tả, ví dụ `about TEXT` |
| `MEDIUMTEXT` | Tối đa khoảng 16 MB | Theo độ dài thật | Bài viết dài |
| `LONGTEXT` | Tối đa khoảng 4 GB | Theo độ dài thật | Nội dung rất lớn |

So sánh `CHAR(5)` và `VARCHAR(5)` khi lưu chuỗi `'AB'`:

```sql
CREATE TABLE t_str (c CHAR(5), v VARCHAR(5));
INSERT INTO t_str VALUES ('AB', 'AB');
SELECT CONCAT('[', c, ']') AS c_value,
       CONCAT('[', v, ']') AS v_value,
       LENGTH(c) AS len_c
FROM t_str;
```

**Kết quả:**

```text
+---------+---------+-------+
| c_value | v_value | len_c |
+---------+---------+-------+
| [AB]    | [AB]    |     2 |
+---------+---------+-------+
1 row in set
```

Trên đĩa, `CHAR(5)` chiếm đủ 5 ký tự (`AB` và 3 khoảng trắng), `VARCHAR(5)` chỉ chiếm 2. Khi đọc ra, MySQL tự cắt khoảng trắng đệm của `CHAR` nên cả hai đều hiện `[AB]`. Thêm chuỗi dài hơn giới hạn thì báo lỗi:

```sql
INSERT INTO t_str VALUES ('ABCDEFG', 'AB');
```

```text
ERROR 1406 (22001): Data too long for column 'c' at row 1
```

> [!WARNING]
> **Hai con số hay bị nhớ nhầm:**
> - `VARCHAR(N)` không phải lúc nào cũng tới được 65,535 **ký tự**. 65,535 là số **byte**, và là giới hạn **chung cho tổng các cột của một dòng**. Với bảng mã `utf8mb4` (mỗi ký tự tối đa 4 byte), một cột `VARCHAR` chứa được khoảng 16,383 ký tự.
> - `TEXT` chỉ chứa khoảng **64 KB**, không phải 4 GB. Kiểu tới 4 GB là `LONGTEXT`.

> [!TIP]
> **Số điện thoại luôn lưu bằng kiểu chuỗi**, không dùng `INT`: lưu số thì mất số 0 ở đầu (`0901234567` thành `901234567`) và không chứa được `+84` hay dấu gạch nối.

### 3.4. Kiểu ngày và thời gian (Date and Time Types)

| Kiểu | Định dạng | Ví dụ | Phạm vi |
| :--- | :--- | :--- | :--- |
| `DATE` | `YYYY-MM-DD` | `'2024-12-31'` | Năm 1000 đến 9999 |
| `DATETIME` | `YYYY-MM-DD HH:MM:SS` | `'2024-12-31 15:30:00'` | Năm 1000 đến 9999 |
| `TIMESTAMP` | `YYYY-MM-DD HH:MM:SS` | `'2024-12-31 15:30:00'` | `1970-01-01 00:00:01` đến `2038-01-19 03:14:07` UTC |

> [!IMPORTANT]
> MySQL viết ngày theo thứ tự **năm-tháng-ngày**. Viết `'31/12/2024'` theo kiểu Việt Nam sẽ không được hiểu đúng.

**`DATETIME` và `TIMESTAMP` khác nhau thế nào?**

| Tiêu chí | `DATETIME` | `TIMESTAMP` |
| :--- | :--- | :--- |
| Phạm vi | Năm 1000 đến 9999 | 1970 đến **2038** |
| Múi giờ | Lưu nguyên giá trị đã nhập | Đổi về UTC khi lưu, đổi theo múi giờ phiên làm việc khi đọc |
| Dung lượng | 5 byte | 4 byte |
| Thường dùng cho | Ngày sinh, ngày đặt hàng (ví dụ `order_date DATETIME`) | Thời điểm tạo, sửa dòng (`created_at`, `updated_at`) |

> [!WARNING]
> Nhiều người nghĩ cột `TIMESTAMP` luôn tự cập nhật khi dòng bị sửa. Trên MySQL 8, **chỉ khi khai báo `ON UPDATE CURRENT_TIMESTAMP`** thì cột mới tự cập nhật, và khai báo này dùng được cho **cả `DATETIME`**. Kiểm chứng:
>
> ```sql
> CREATE TABLE t_ts (
>     id INT,
>     a TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
>     b TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
>     note VARCHAR(10)
> );
> INSERT INTO t_ts (id, note) VALUES (1, 'x');
> -- chờ 2 giây rồi sửa dòng
> UPDATE t_ts SET note = 'y' WHERE id = 1;
> SELECT a = b AS is_equal, b > a AS b_is_newer FROM t_ts;
> ```
>
> Kết quả là `is_equal = 0`, `b_is_newer = 1`: cột `a` giữ nguyên thời điểm tạo, chỉ cột `b` có `ON UPDATE` mới đổi sang thời điểm sửa.

### 3.5. Chọn kiểu cho các cột của CSDL mẫu

| Cột | Kiểu | Lý do |
| :--- | :--- | :--- |
| `instructor.id` | `INT AUTO_INCREMENT` | Số nguyên, MySQL tự đánh số 1, 2, 3... khi thêm dòng |
| `instructor.full_name` | `VARCHAR(50)` | Họ tên dài ngắn khác nhau |
| `instructor.salary` | `DECIMAL(12,2)` | Tiền phải chính xác |
| `course.code` | `VARCHAR(10)` | Mã môn như `IT1001`, có chữ nên không dùng số |
| `course.credit` | `INT` | Số tín chỉ là số nguyên nhỏ, có thể dùng `TINYINT` để tiết kiệm |
| `teaches.term` | `VARCHAR(30)` | Tên học kỳ như `Học kỳ 1 2024-2025` |

---

## 4. Toán tử so sánh và toán tử logic

### 4.1. Toán tử so sánh

Toán tử so sánh dùng để viết **điều kiện lọc**, thường đặt sau `WHERE` (xem [mục 9](#9-mệnh-đề-from-và-điều-kiện-nối)). Mỗi phép so sánh cho kết quả **đúng** hoặc **sai**, dòng nào đúng thì được giữ lại. So sánh được với **số, chuỗi và ngày tháng**.

| Toán tử | Ý nghĩa | Ví dụ |
| :---: | :--- | :--- |
| `=` | Bằng | `dept_name = 'Khoa An toàn Thông tin'` |
| `!=` hoặc `<>` | Khác | `credit <> 3` |
| `>` | Lớn hơn | `salary > 30000000` |
| `<` | Nhỏ hơn | `credit < 3` |
| `>=` | Lớn hơn hoặc bằng | `age >= 18` |
| `<=` | Nhỏ hơn hoặc bằng | `salary <= 26000000` |

> [!IMPORTANT]
> SQL dùng **một** dấu `=` để so sánh, khác `==` của Java. Hai cách viết "khác" là `!=` và `<>` cho kết quả như nhau, `<>` là cách viết theo chuẩn SQL nên chạy được trên mọi hệ quản trị.

**Ví dụ:** tìm giảng viên có lương từ 30 triệu trở lên.

```sql
SELECT full_name, salary
FROM instructor
WHERE salary >= 30000000;
```

**Kết quả:**

```text
+----------------+-------------+
| full_name      | salary      |
+----------------+-------------+
| Lê Minh Cường  | 30000000.00 |
| Đỗ Minh Quân   | 32000000.00 |
| Trịnh Mai Linh | 31000000.00 |
| Lý Thanh Tùng  | 33000000.00 |
+----------------+-------------+
4 rows in set
```

Lê Minh Cường có lương **đúng bằng** 30 triệu vẫn được lấy vì toán tử là `>=`.

**So sánh chuỗi và ngày:**

```sql
SELECT 'cntt' = 'CNTT' AS case_insensitive,
       'An' < 'Bình' AS string_compare,
       '2024-01-15' < '2024-12-01' AS date_compare;
```

**Kết quả:**

```text
+------------------+----------------+--------------+
| case_insensitive | string_compare | date_compare |
+------------------+----------------+--------------+
|                1 |              1 |            1 |
+------------------+----------------+--------------+
1 row in set
```

- `'cntt' = 'CNTT'` đúng vì **collation** (quy tắc so sánh chuỗi) của CSDL là `utf8mb4_unicode_ci`, đuôi `_ci` nghĩa là **không phân biệt hoa thường**. PostgreSQL, Oracle mặc định thì có phân biệt.
- Chuỗi được so sánh theo **thứ tự từ điển**: `A` đứng trước `B`.
- Ngày viết dạng `YYYY-MM-DD` so sánh được theo thời gian: ngày sau lớn hơn ngày trước.

### 4.2. Toán tử logic AND, OR, NOT

| Toán tử | Đúng khi | Ví dụ |
| :--- | :--- | :--- |
| `AND` | **Tất cả** điều kiện đều đúng | Thuộc CNTT **và** lương trên 26 triệu |
| `OR` | **Ít nhất một** điều kiện đúng | Thuộc Dữ liệu **hoặc** An toàn Thông tin |
| `NOT` | Điều kiện gốc **sai** | **Không** thuộc CNTT |

```sql
SELECT full_name, dept_name, salary
FROM instructor
WHERE dept_name = 'Khoa Công nghệ Thông tin' AND salary > 26000000;
```

**Kết quả:**

```text
+----------------+--------------------------+-------------+
| full_name      | dept_name                | salary      |
+----------------+--------------------------+-------------+
| Lê Minh Cường  | Khoa Công nghệ Thông tin | 30000000.00 |
| Trịnh Mai Linh | Khoa Công nghệ Thông tin | 31000000.00 |
+----------------+--------------------------+-------------+
2 rows in set
```

Khoa CNTT có ba giảng viên nhưng Nguyễn Văn An lương 25 triệu nên bị loại.

```sql
SELECT full_name, dept_name
FROM instructor
WHERE dept_name = 'Khoa Khoa học Dữ liệu' OR dept_name = 'Khoa An toàn Thông tin';
```

**Kết quả:**

```text
+----------------+------------------------+
| full_name      | dept_name              |
+----------------+------------------------+
| Mai Thị Hoa    | Khoa An toàn Thông tin |
| Đinh Quốc Việt | Khoa An toàn Thông tin |
| Đỗ Minh Quân   | Khoa Khoa học Dữ liệu  |
| Lý Thanh Tùng  | Khoa Khoa học Dữ liệu  |
+----------------+------------------------+
4 rows in set
```

### 4.3. Thứ tự ưu tiên: NOT, rồi AND, rồi OR

Giống phép nhân được tính trước phép cộng, **`AND` được tính trước `OR`**. Hai câu dưới đây chỉ khác nhau dấu ngoặc nhưng cho kết quả khác hẳn:

```sql
-- Không có ngoặc
SELECT full_name, dept_name, salary
FROM instructor
WHERE dept_name = 'Khoa Công nghệ Thông tin'
   OR dept_name = 'Khoa Khoa học Dữ liệu' AND salary > 32000000;
```

**Kết quả:**

```text
+----------------+--------------------------+-------------+
| full_name      | dept_name                | salary      |
+----------------+--------------------------+-------------+
| Nguyễn Văn An  | Khoa Công nghệ Thông tin | 25000000.00 |
| Lê Minh Cường  | Khoa Công nghệ Thông tin | 30000000.00 |
| Trịnh Mai Linh | Khoa Công nghệ Thông tin | 31000000.00 |
| Lý Thanh Tùng  | Khoa Khoa học Dữ liệu    | 33000000.00 |
+----------------+--------------------------+-------------+
4 rows in set
```

```sql
-- Có ngoặc
SELECT full_name, dept_name, salary
FROM instructor
WHERE (dept_name = 'Khoa Công nghệ Thông tin' OR dept_name = 'Khoa Khoa học Dữ liệu')
  AND salary > 32000000;
```

**Kết quả:**

```text
+---------------+-----------------------+-------------+
| full_name     | dept_name             | salary      |
+---------------+-----------------------+-------------+
| Lý Thanh Tùng | Khoa Khoa học Dữ liệu | 33000000.00 |
+---------------+-----------------------+-------------+
1 row in set
```

```mermaid
flowchart LR
    subgraph A["Không ngoặc: CNTT OR (Dữ liệu AND lương > 32tr)"]
        A1["Mọi giảng viên CNTT<br/>An, Cường, Linh"]
        A2["Giảng viên Dữ liệu lương > 32tr<br/>Tùng"]
    end
    subgraph B["Có ngoặc: (CNTT OR Dữ liệu) AND lương > 32tr"]
        B1["Thuộc CNTT hoặc Dữ liệu<br/>An, Cường, Linh, Quân, Tùng"] --> B2["và lương > 32tr<br/>chỉ còn Tùng"]
    end
```

> [!TIP]
> Câu thiếu ngoặc **không báo lỗi** mà chỉ cho kết quả sai ý định, rất khó phát hiện. Quy tắc an toàn: **cứ trộn `AND` với `OR` là đặt ngoặc**.

### 4.4. Giá trị NULL

`NULL` nghĩa là **không có dữ liệu** (chưa biết, chưa nhập). `NULL` **không phải** số 0, **không phải** chuỗi rỗng `''`. Vì `NULL` là "không biết" nên mọi phép so sánh và tính toán với `NULL` đều cho ra `NULL`, kể cả `NULL = NULL`:

```sql
SELECT NULL = NULL, NULL IS NULL, 5 + NULL;
```

**Kết quả:**

```text
+-------------+--------------+----------+
| NULL = NULL | NULL IS NULL | 5 + NULL |
+-------------+--------------+----------+
| NULL        |            1 | NULL     |
+-------------+--------------+----------+
1 row in set
```

`WHERE` chỉ giữ dòng có điều kiện **đúng**, điều kiện cho ra `NULL` bị coi như không đúng. Vì vậy muốn tìm dòng có giá trị `NULL` phải dùng **`IS NULL`** hoặc **`IS NOT NULL`**, viết `= NULL` không bao giờ trả về dòng nào. Phần `NULL` được học kỹ ở [bài 2](./02-data-manipulation.md).

![Số 0 là biết rõ bằng không, chuỗi rỗng là có trả lời nhưng trống, NULL là chưa biết](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/01-null.png)

---

## 5. Ràng buộc toàn vẹn trong bảng

### 5.1. Ràng buộc toàn vẹn là gì?

**Ràng buộc toàn vẹn** (integrity constraint) là các **quy tắc đặt lên bảng** để dữ liệu luôn đúng và nhất quán. Khi đã khai báo, **SQL tự động chặn mọi thao tác thêm, sửa, xóa vi phạm ràng buộc**, người lập trình không phải tự kiểm tra bằng tay. Có ba ràng buộc cơ bản:

| Ràng buộc | Cú pháp | Ý nghĩa |
| :--- | :--- | :--- |
| **Khóa chính** | `PRIMARY KEY (A1, ..., An)` | Một hoặc nhiều cột **xác định duy nhất** mỗi dòng. Giá trị **không trùng**, **không `NULL`**. Mỗi bảng **một** khóa chính |
| **Khóa ngoại** | `FOREIGN KEY (Am, ..., An) REFERENCES r (...)` | Giá trị các cột này **phải tồn tại** trong bảng `r` được tham chiếu (thường là khóa chính của `r`) |
| **Không rỗng** | `NOT NULL` | Cột **bắt buộc có giá trị** khi thêm dòng |

```mermaid
flowchart LR
    I["Thêm / sửa / xóa dữ liệu"] --> C{"Vi phạm ràng buộc?"}
    C -- "Có" --> E["MySQL từ chối, báo lỗi<br/>dữ liệu không đổi"]
    C -- "Không" --> OK["Thực hiện thành công"]
```

Ngoài ba ràng buộc trên còn có `UNIQUE` (không trùng nhưng cho phép `NULL`), `DEFAULT` (giá trị mặc định) và `CHECK` (điều kiện giá trị phải thỏa), được học kỹ ở [bài 2](./02-data-manipulation.md). Bảng `course` của CSDL mẫu đã dùng `UNIQUE` cho cột `code`.

### 5.2. Khai báo ràng buộc khi tạo bảng

Nhiều giáo trình (ví dụ cuốn *Database System Concepts*) viết như sau:

```sql
create table instructor (
    ID          char(5),
    name        varchar(20) not null,
    dept_name   varchar(20),
    salary      numeric(8,2),
    primary key (ID),
    foreign key (dept_name) references department);
```

> [!CAUTION]
> Câu trên **không chạy được trên MySQL** vì `references department` thiếu tên cột được tham chiếu. MySQL báo:
>
> ```text
> ERROR 1239 (42000): Incorrect foreign key definition for 'foreign key without name': Key reference and table reference don't match
> ```
>
> Trên MySQL luôn ghi rõ cột trong ngoặc: `foreign key (dept_name) references department(dept_name)`.

Bảng `instructor` trong CSDL mẫu của bài viết theo cách đúng của MySQL:

```sql
CREATE TABLE instructor (
    id INT AUTO_INCREMENT,
    full_name VARCHAR(50) NOT NULL,
    dept_name VARCHAR(50),
    salary DECIMAL(12,2),
    PRIMARY KEY (id),
    FOREIGN KEY (dept_name) REFERENCES department(dept_name)
);
```

**Giải thích từng dòng:**

| Dòng | Ý nghĩa |
| :--- | :--- |
| `id INT AUTO_INCREMENT` | Mã số nguyên, MySQL **tự tăng** 1, 2, 3... nên khi thêm dòng không cần nhập |
| `full_name VARCHAR(50) NOT NULL` | Họ tên **bắt buộc**, thêm giảng viên không có tên sẽ bị chặn |
| `dept_name VARCHAR(50)` | Tên khoa, không có `NOT NULL` nên được để trống cho giảng viên chưa phân khoa |
| `salary DECIMAL(12,2)` | Lương, kiểu số chính xác |
| `PRIMARY KEY (id)` | `id` là khóa chính: không trùng, không `NULL` |
| `FOREIGN KEY (dept_name) REFERENCES department(dept_name)` | Nếu có ghi khoa thì khoa đó **phải có** trong bảng `department` |

Nhìn hai bảng đặt cạnh nhau sẽ dễ hiểu hơn:

![Khóa ngoại dept_name của instructor trỏ tới khóa chính của department, khoa không tồn tại thì bị từ chối](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/01-keys.png)

> [!NOTE]
> **Khi viết khóa ngoại cần nhớ:**
> - Cột khóa ngoại và cột được tham chiếu phải **cùng kiểu dữ liệu**: `INT` với `INT`, cùng có hoặc cùng không có `UNSIGNED`, chuỗi thì cùng bảng mã. Sai kiểu thì MySQL báo `ERROR 3780` và không tạo bảng.
> - Cột khóa ngoại **được phép `NULL`** nếu không khai báo `NOT NULL`, giá trị `NULL` nghĩa là "chưa liên kết tới đâu" và không bị kiểm tra.
> - Bảng **được tham chiếu** phải được tạo **trước** (tạo `department` trước `instructor`).

Xem cấu trúc bảng vừa tạo bằng `DESCRIBE`:

```sql
DESCRIBE instructor;
```

**Kết quả:**

```text
+-----------+---------------+------+-----+---------+----------------+
| Field     | Type          | Null | Key | Default | Extra          |
+-----------+---------------+------+-----+---------+----------------+
| id        | int           | NO   | PRI | NULL    | auto_increment |
| full_name | varchar(50)   | NO   |     | NULL    |                |
| dept_name | varchar(50)   | YES  | MUL | NULL    |                |
| salary    | decimal(12,2) | YES  |     | NULL    |                |
+-----------+---------------+------+-----+---------+----------------+
4 rows in set
```

Cột `Key` cho biết `id` là khóa chính (`PRI`), `dept_name` có chỉ mục cho phép trùng (`MUL`), MySQL tự tạo chỉ mục này cho cột khóa ngoại. Với bảng `course`, cột `code` hiện `UNI` vì có ràng buộc `UNIQUE`.

### 5.3. Ví dụ thêm: student, course, section, takes

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Đây là các bảng của một hệ thống đăng ký học phần, cho thấy khóa chính có thể gồm **nhiều cột** và một bảng có thể có **nhiều khóa ngoại**:

```sql
CREATE TABLE student (
    ID VARCHAR(5),
    name VARCHAR(20) NOT NULL,
    dept_name VARCHAR(20),
    tot_cred NUMERIC(3,0),
    PRIMARY KEY (ID),
    FOREIGN KEY (dept_name) REFERENCES department(dept_name)
);

CREATE TABLE course (
    course_id VARCHAR(8),
    title VARCHAR(50),
    dept_name VARCHAR(20),
    credits NUMERIC(2,0),
    PRIMARY KEY (course_id),
    FOREIGN KEY (dept_name) REFERENCES department(dept_name)
);

CREATE TABLE section (
    course_id VARCHAR(8),
    sec_id VARCHAR(8),
    semester VARCHAR(6),
    year NUMERIC(4,0),
    PRIMARY KEY (course_id, sec_id, semester, year),
    FOREIGN KEY (course_id) REFERENCES course(course_id)
);

CREATE TABLE takes (
    ID VARCHAR(5),
    course_id VARCHAR(8),
    sec_id VARCHAR(8),
    semester VARCHAR(6),
    year NUMERIC(4,0),
    grade VARCHAR(2),
    PRIMARY KEY (ID, course_id, sec_id, semester, year),
    FOREIGN KEY (ID) REFERENCES student(ID),
    FOREIGN KEY (course_id, sec_id, semester, year)
        REFERENCES section(course_id, sec_id, semester, year)
);
```

> [!NOTE]
> Các bảng này thuộc **một CSDL khác** (giáo trình gốc), có bảng `course` trùng tên nhưng khác cấu trúc với CSDL mẫu `school`. Muốn chạy thử thì tạo CSDL riêng, ví dụ `CREATE DATABASE uni; USE uni;`, rồi tạo `department` (cột `dept_name VARCHAR(20)` làm khóa chính) trước.

```mermaid
erDiagram
    department ||--o{ student : "có"
    department ||--o{ course : "phụ trách"
    course ||--o{ section : "mở lớp"
    student ||--o{ takes : "đăng ký"
    section ||--o{ takes : "được đăng ký"
```

**Điểm đáng chú ý:**

| Bảng | Khóa chính | Vì sao |
| :--- | :--- | :--- |
| `student` | `ID` | Mỗi sinh viên một mã duy nhất |
| `section` | `(course_id, sec_id, semester, year)` | Một môn mở nhiều lớp (`sec_id`) trong nhiều học kỳ, phải đủ 4 cột mới xác định duy nhất một lớp học phần |
| `takes` | `(ID, course_id, sec_id, semester, year)` | Một sinh viên không thể đăng ký trùng một lớp hai lần |

- `takes` có **khóa ngoại gồm nhiều cột** `(course_id, sec_id, semester, year)`: bộ 4 giá trị phải khớp đúng một dòng trong `section`, số cột và thứ tự cột phải giống khóa chính được tham chiếu.
- Cột `grade` không có `NOT NULL` vì lúc mới đăng ký sinh viên chưa có điểm.
- **Thứ tự tạo bảng:** `department` → `student`, `course` → `section` → `takes`. Bảng được tham chiếu luôn tạo trước.

### 5.4. Khi dữ liệu vi phạm ràng buộc

Các câu sau đều bị MySQL từ chối, dữ liệu trong bảng **không thay đổi**:

```sql
-- 1. Khoa 'Khoa Hóa học' không có trong bảng department (vi phạm khóa ngoại)
INSERT INTO instructor (full_name, dept_name, salary)
VALUES ('Võ Văn Phúc', 'Khoa Hóa học', 30000000);

-- 2. Thiếu họ tên (vi phạm NOT NULL)
INSERT INTO instructor (dept_name, salary)
VALUES ('Khoa Công nghệ Thông tin', 30000000);

-- 3. id = 1 đã tồn tại (vi phạm khóa chính)
INSERT INTO instructor (id, full_name, dept_name, salary)
VALUES (1, 'Nguyễn Văn X', 'Khoa Công nghệ Thông tin', 25000000);

-- 4. Mã môn 'IT1001' đã tồn tại (vi phạm UNIQUE)
INSERT INTO course (code, name, credit)
VALUES ('IT1001', 'Lập trình nâng cao', 4);
```

**Kết quả:**

```text
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`school`.`instructor`, CONSTRAINT `instructor_ibfk_1` FOREIGN KEY (`dept_name`) REFERENCES `department` (`dept_name`))
ERROR 1364 (HY000): Field 'full_name' doesn't have a default value
ERROR 1062 (23000): Duplicate entry '1' for key 'instructor.PRIMARY'
ERROR 1062 (23000): Duplicate entry 'IT1001' for key 'course.code'
```

| Câu | Mã lỗi | Ràng buộc bị vi phạm | Cách đọc thông báo |
| :---: | :---: | :--- | :--- |
| 1 | `1452` | Khóa ngoại | `a foreign key constraint fails`, kèm tên ràng buộc `instructor_ibfk_1` |
| 2 | `1364` | `NOT NULL` | Cột `full_name` không có giá trị mặc định mà lại không được nhập |
| 3 | `1062` | Khóa chính | `Duplicate entry '1' for key 'instructor.PRIMARY'` |
| 4 | `1062` | `UNIQUE` | `Duplicate entry 'IT1001' for key 'course.code'` |

> [!TIP]
> Gặp lỗi khi thêm dữ liệu, hãy đọc **mã lỗi** và **tên khóa** trong thông báo: `PRIMARY` là khóa chính, tên cột (như `course.code`) là ràng buộc `UNIQUE`, `ibfk` là khóa ngoại (InnoDB foreign key).

---

## 6. Thay đổi cấu trúc bảng

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Xóa bảng với DROP TABLE

```sql
DROP TABLE r;
```

Xóa **toàn bộ** bảng `r`, gồm cả **cấu trúc** lẫn **dữ liệu**, và **không thể khôi phục**. Nếu bảng đang được bảng khác tham chiếu qua khóa ngoại thì MySQL không cho xóa:

```sql
DROP TABLE department;
```

```text
ERROR 3730 (HY000): Cannot drop table 'department' referenced by a foreign key constraint 'instructor_ibfk_1' on table 'instructor'.
```

Phải xóa các bảng con (`teaches`, rồi `instructor`, `course`) trước rồi mới xóa được `department`, giống gỡ tầng trên trước khi gỡ tầng dưới. Có thể viết `DROP TABLE IF EXISTS r;` để không báo lỗi khi bảng chưa tồn tại.

### 6.2. Thêm cột với ALTER TABLE ... ADD

![Bảng instructor có hai cột id và full_name, sau lệnh ADD phone có thêm cột phone toàn giá trị NULL, sau lệnh DROP phone trở lại như cũ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/01-alter-table.png)

```sql
ALTER TABLE r ADD A D;
```

`A` là tên cột mới, `D` là kiểu dữ liệu của `A`. Cột mới được thêm vào **cuối bảng**, **mọi dòng đã có nhận giá trị `NULL`** ở cột này.

```sql
ALTER TABLE instructor ADD phone VARCHAR(15);
SELECT id, full_name, phone FROM instructor WHERE id <= 3;
```

**Kết quả:**

```text
+----+---------------+-------+
| id | full_name     | phone |
+----+---------------+-------+
|  1 | Nguyễn Văn An | NULL  |
|  2 | Trần Thị Bình | NULL  |
|  3 | Lê Minh Cường | NULL  |
+----+---------------+-------+
3 rows in set
```

**Đọc kết quả:** cột `phone` đã xuất hiện ở bên phải ngoài cùng, và cả ba người đều là `NULL`. Bảng vừa được thêm một cột **trống**, giống như kẻ thêm một cột vào cuốn sổ đã viết: những dòng cũ chưa ai điền. Muốn điền số điện thoại thì dùng `UPDATE`, học ở [bài 2](./02-data-manipulation.md#32-update).

### 6.3. Xóa cột với ALTER TABLE ... DROP

```sql
ALTER TABLE r DROP A;
```

`A` là tên cột muốn xóa, dữ liệu của cột ở mọi dòng bị xóa theo. Có thể viết đầy đủ `ALTER TABLE r DROP COLUMN A;`. Xóa cột `phone` vừa thêm:

```sql
ALTER TABLE instructor DROP phone;
```

```mermaid
flowchart LR
    T0["instructor<br/>id, full_name, dept_name, salary"] -- "ALTER TABLE ... ADD phone VARCHAR(15)" --> T1["instructor<br/>id, full_name, dept_name, salary, phone<br/>(phone = NULL ở mọi dòng cũ)"]
    T1 -- "ALTER TABLE ... DROP phone" --> T0
```

> [!WARNING]
> **Thêm cột `NOT NULL` vào bảng đã có dữ liệu:** dòng cũ không thể nhận `NULL`, nên MySQL tự gán giá trị "rỗng" của kiểu (`''` với chuỗi, `0` với số), riêng kiểu `DATE` thì báo lỗi. Cách đúng là kèm luôn giá trị mặc định:
>
> ```sql
> ALTER TABLE instructor ADD email VARCHAR(100) NOT NULL DEFAULT 'chua_co@email.com';
> ```

### 6.4. So sánh các lệnh

| Lệnh | Thay đổi | Dữ liệu | Khôi phục được |
| :--- | :--- | :--- | :---: |
| `DROP TABLE r` | Xóa cả bảng | Mất toàn bộ | Không |
| `ALTER TABLE r ADD A D` | Thêm cột `A` | Dòng cũ có `A = NULL` | |
| `ALTER TABLE r DROP A` | Xóa cột `A` | Mất dữ liệu cột `A` | Không |
| `DELETE FROM r` (bài 2) | Không đổi cấu trúc | Xóa các dòng | Không |

---

## 7. Cấu trúc cơ bản của câu truy vấn

Một câu truy vấn SQL cơ bản có dạng:

```sql
SELECT A1, A2, ..., An
FROM r1, r2, ..., rm
WHERE P;
```

| Thành phần | Ý nghĩa | Trả lời câu hỏi |
| :--- | :--- | :--- |
| `A1, ..., An` | Danh sách **thuộc tính** (cột) cần lấy | Lấy **cái gì**? |
| `r1, ..., rm` | Các **bảng** chứa dữ liệu | Lấy **từ đâu**? |
| `P` | **Điều kiện lọc**, bỏ `WHERE` nếu muốn lấy mọi dòng | Lấy **những dòng nào**? |

**Kết quả của câu truy vấn là một quan hệ**, tức là một bảng mới gồm các cột và các dòng. Bảng kết quả chỉ được **hiển thị**, không được lưu vào CSDL và **không làm thay đổi** dữ liệu gốc.

![Thứ tự thực hiện: FROM lấy bảng, WHERE lọc dòng, SELECT chọn cột](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/01-query-order.png)

Câu truy vấn viết theo thứ tự `SELECT → FROM → WHERE` nhưng **thực hiện** theo thứ tự `FROM → WHERE → SELECT`: lấy bảng, gạch bỏ dòng không thỏa điều kiện, rồi chép lại các cột cần lấy.

> [!NOTE]
> **Hai điểm khác giữa bảng SQL và "quan hệ" trong lý thuyết:**
> 1. Quan hệ trong toán học là **tập hợp** nên không có phần tử trùng. Bảng SQL là **túi** (multiset): **được phép có dòng trùng**, muốn loại trùng phải dùng `DISTINCT` ([mục 8.3](#83-loại-bỏ-trùng-lặp-với-distinct)).
> 2. Các dòng trong kết quả **không có thứ tự cố định** nếu không dùng `ORDER BY` (học ở [bài 4](./04-sorting-and-grouping.md#2-sắp-xếp-với-order-by)). MySQL thường trả về theo chỉ mục mà nó chọn để đọc, nên thứ tự có thể khác thứ tự thêm dữ liệu.

> [!TIP]
> Vì `WHERE` chạy **trước** `SELECT`, tên mới đặt cho cột trong `SELECT` (bằng `AS`) **không dùng được trong `WHERE`**. Viết `SELECT salary * 12 AS yearly FROM instructor WHERE yearly > 370000000;` sẽ báo `ERROR 1054 (42S22): Unknown column 'yearly' in 'where clause'`, phải viết lại biểu thức: `WHERE salary * 12 > 370000000`.

---

## 8. Mệnh đề SELECT

### 8.1. Chọn cột

`SELECT` liệt kê các thuộc tính mong muốn trong kết quả, nhiều cột cách nhau bởi dấu phẩy, cột viết trước hiển thị trước. Tìm tên của tất cả giảng viên:

```sql
SELECT full_name
FROM instructor;
```

**Kết quả:**

```text
+-----------------+
| full_name       |
+-----------------+
| Nguyễn Văn An   |
| Trần Thị Bình   |
| Lê Minh Cường   |
| Phạm Thanh Dung |
| Hoàng Ngọc Em   |
| Vũ Thị Phương   |
| Đỗ Minh Quân    |
| Ngô Lan Hương   |
| Bùi Quang Tuấn  |
| Trịnh Mai Linh  |
| Lý Thanh Tùng   |
| Mai Thị Hoa     |
| Đinh Quốc Việt  |
+-----------------+
13 rows in set
```

**Đọc kết quả:** có 13 dòng vì bảng có 13 giảng viên, và chỉ có một cột vì ta chỉ xin `full_name`. `SELECT` quyết định lấy **cột** nào, nó không làm bớt đi dòng nào. Muốn bớt dòng thì phải có `WHERE`, sẽ gặp ở các mục sau. Dấu `;` ở cuối báo cho MySQL biết câu lệnh đã hết.

### 8.2. Tên trong SQL không phân biệt hoa thường

Tên cột và từ khóa **không phân biệt hoa thường**: `SELECT FULL_NAME FROM instructor` và `select full_name from instructor` cho cùng kết quả. Tiêu đề cột trong kết quả lấy đúng cách bạn viết trong câu `SELECT`.

### 8.3. Loại bỏ trùng lặp với DISTINCT

SQL **cho phép trùng lặp** cả trong bảng lẫn trong kết quả. Lấy khoa của mọi giảng viên:

```sql
SELECT dept_name FROM instructor;
```

**Kết quả:**

```text
+--------------------------+
| dept_name                |
+--------------------------+
| Khoa An toàn Thông tin   |
| Khoa An toàn Thông tin   |
| Khoa Công nghệ Thông tin |
| Khoa Công nghệ Thông tin |
| Khoa Công nghệ Thông tin |
| Khoa Điện tử Viễn thông  |
| Khoa Điện tử Viễn thông  |
| Khoa Khoa học Dữ liệu    |
| Khoa Khoa học Dữ liệu    |
| Khoa Khoa học Máy tính   |
| Khoa Khoa học Máy tính   |
| Khoa Kỹ thuật Máy tính   |
| Khoa Kỹ thuật Máy tính   |
+--------------------------+
13 rows in set
```

Thêm từ khóa **`DISTINCT`** ngay sau `SELECT` để loại các dòng trùng:

```sql
SELECT DISTINCT dept_name FROM instructor;
```

**Kết quả:**

```text
+--------------------------+
| dept_name                |
+--------------------------+
| Khoa An toàn Thông tin   |
| Khoa Công nghệ Thông tin |
| Khoa Điện tử Viễn thông  |
| Khoa Khoa học Dữ liệu    |
| Khoa Khoa học Máy tính   |
| Khoa Kỹ thuật Máy tính   |
+--------------------------+
6 rows in set
```

![DISTINCT giữ lại mỗi giá trị một lần, các dòng trùng bị loại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/01-distinct.png)

Khi `SELECT DISTINCT` **nhiều cột**, hai dòng chỉ bị coi là trùng khi giống nhau ở **tất cả** các cột được chọn:

```sql
SELECT DISTINCT dept_name, credit FROM course;
```

**Kết quả:**

```text
+--------------------------+--------+
| dept_name                | credit |
+--------------------------+--------+
| Khoa Công nghệ Thông tin |      3 |
| Khoa Khoa học Máy tính   |      4 |
| Khoa Khoa học Máy tính   |      3 |
| Khoa Điện tử Viễn thông  |      3 |
| Khoa Khoa học Dữ liệu    |      2 |
| Khoa An toàn Thông tin   |      2 |
| Khoa Kỹ thuật Máy tính   |      3 |
+--------------------------+--------+
7 rows in set
```

Bảng `course` có 8 môn, khoa CNTT có hai môn cùng 3 tín chỉ nên gộp lại còn một dòng. Khoa Khoa học Máy tính xuất hiện **hai lần** vì hai môn của khoa có số tín chỉ khác nhau (4 và 3).

### 8.4. Lấy tất cả các cột với dấu *

Dấu `*` thể hiện muốn **lấy tất cả các cột**, theo đúng thứ tự cột trong bảng. `SELECT * FROM instructor;` cho ra đủ 4 cột `id`, `full_name`, `dept_name`, `salary` như ở [mục 2](#2-dữ-liệu-mẫu-dùng-trong-bài).

> [!WARNING]
> `*` tiện để xem nhanh dữ liệu, nhưng trong chương trình thật **nên ghi rõ tên cột**: truy vấn nhẹ hơn và code Java đọc kết quả không bị ảnh hưởng khi bảng thêm hay bớt cột.

### 8.5. SELECT không cần FROM

Có thể lấy **một giá trị hằng** mà không cần `FROM`. Kết quả là bảng **1 cột, 1 dòng**, tên cột mặc định chính là giá trị, đặt tên khác bằng `AS`:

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

Cách này hay dùng để thử nhanh phép tính hay hàm: `SELECT 10 * 3;` trả về 30, `SELECT NOW();` trả về ngày giờ hiện tại.

### 8.6. Biểu thức số học trong SELECT

*Phần nâng cao, lần đầu học có thể bỏ qua.*

`SELECT` có thể chứa biểu thức với `+`, `-`, `*`, `/` trên **hằng số** hoặc **thuộc tính**. Lương trong dữ liệu mẫu là lương tháng, tính lương năm:

```sql
SELECT id, full_name, salary * 12
FROM instructor
WHERE id <= 4;
```

**Kết quả:**

```text
+----+-----------------+--------------+
| id | full_name       | salary * 12  |
+----+-----------------+--------------+
|  1 | Nguyễn Văn An   | 300000000.00 |
|  2 | Trần Thị Bình   | 336000000.00 |
|  3 | Lê Minh Cường   | 360000000.00 |
|  4 | Phạm Thanh Dung | 324000000.00 |
+----+-----------------+--------------+
4 rows in set
```

Tên cột `salary * 12` khó đọc, dùng `AS` để **sửa tên cột trả về**. Có thể có nhiều biểu thức cùng lúc, ví dụ thêm lương dự kiến sau khi tăng 10%:

```sql
SELECT id, full_name,
       salary * 12 AS yearly_salary,
       salary * 1.1 AS new_salary
FROM instructor
WHERE id <= 4;
```

**Kết quả:**

```text
+----+-----------------+---------------+--------------+
| id | full_name       | yearly_salary | new_salary   |
+----+-----------------+---------------+--------------+
|  1 | Nguyễn Văn An   |  300000000.00 | 27500000.000 |
|  2 | Trần Thị Bình   |  336000000.00 | 30800000.000 |
|  3 | Lê Minh Cường   |  360000000.00 | 33000000.000 |
|  4 | Phạm Thanh Dung |  324000000.00 | 29700000.000 |
+----+-----------------+---------------+--------------+
4 rows in set
```

Một ví dụ hay gặp trong sách là chia lương năm cho 12 để ra lương tháng: `SELECT ID, name, salary/12 AS monthly_salary FROM instructor`. Với dữ liệu mẫu thì cho ra con số nhỏ hơn thực tế, vì `salary` ở đây đã là lương tháng:

```sql
SELECT id, full_name, salary / 12 AS monthly_salary
FROM instructor
WHERE id <= 4;
```

**Kết quả:**

```text
+----+-----------------+----------------+
| id | full_name       | monthly_salary |
+----+-----------------+----------------+
|  1 | Nguyễn Văn An   | 2083333.333333 |
|  2 | Trần Thị Bình   | 2333333.333333 |
|  3 | Lê Minh Cường   | 2500000.000000 |
|  4 | Phạm Thanh Dung | 2250000.000000 |
+----+-----------------+----------------+
4 rows in set
```

Phép chia trong MySQL hiển thị thêm 4 chữ số thập phân so với cột gốc (2 + 4 = 6), đó là điều bình thường. Biểu thức cũng dùng được với các cột khác, ví dụ đổi tín chỉ ra số tiết học (1 tín chỉ = 15 tiết):

```sql
SELECT code, name, credit, credit * 15 AS periods FROM course;
```

**Kết quả:**

```text
+--------+--------------------------------+--------+---------+
| code   | name                           | credit | periods |
+--------+--------------------------------+--------+---------+
| IT1001 | Nhập môn lập trình             |      3 |      45 |
| IT1002 | Cấu trúc dữ liệu và giải thuật |      4 |      60 |
| IT2001 | Cơ sở dữ liệu                  |      3 |      45 |
| IT2002 | Lập trình hướng đối tượng      |      3 |      45 |
| ET1001 | Điện tử số                     |      3 |      45 |
| DS1001 | Nhập môn khoa học dữ liệu      |      2 |      30 |
| SE1001 | An toàn mạng                   |      2 |      30 |
| CE1001 | Kiến trúc máy tính             |      3 |      45 |
+--------+--------------------------------+--------+---------+
8 rows in set
```

> [!IMPORTANT]
> Biểu thức chỉ ảnh hưởng tới **kết quả hiển thị**, dữ liệu trong bảng **không đổi**. Muốn sửa dữ liệu thật phải dùng `UPDATE` ([bài 2](./02-data-manipulation.md)).

---

## 9. Mệnh đề FROM và điều kiện nối

### 9.1. FROM nhiều bảng: tích Đề-các

`FROM` liệt kê **tất cả các bảng** liên quan tới câu truy vấn. Khi có nhiều bảng, SQL ghép **mọi dòng của bảng này với mọi dòng của bảng kia**, gọi là **tích Đề-các** (Cartesian product):

```sql
SELECT *
FROM instructor, teaches;
```

`instructor` có 13 dòng, `teaches` có 12 dòng nên kết quả có **13 × 12 = 156 dòng**. Năm dòng đầu tiên:

```text
+----+---------------+--------------------------+-------------+---------------+-----------+--------------------+
| id | full_name     | dept_name                | salary      | instructor_id | course_id | term               |
+----+---------------+--------------------------+-------------+---------------+-----------+--------------------+
|  1 | Nguyễn Văn An | Khoa Công nghệ Thông tin | 25000000.00 |             9 |         8 | Học kỳ 2 2024-2025 |
|  1 | Nguyễn Văn An | Khoa Công nghệ Thông tin | 25000000.00 |            13 |         7 | Học kỳ 1 2024-2025 |
|  1 | Nguyễn Văn An | Khoa Công nghệ Thông tin | 25000000.00 |            11 |         6 | Học kỳ 2 2024-2025 |
|  1 | Nguyễn Văn An | Khoa Công nghệ Thông tin | 25000000.00 |             7 |         6 | Học kỳ 1 2024-2025 |
|  1 | Nguyễn Văn An | Khoa Công nghệ Thông tin | 25000000.00 |             6 |         5 | Học kỳ 2 2024-2025 |
+----+---------------+--------------------------+-------------+---------------+-----------+--------------------+
```

Cả năm dòng ghép giảng viên An (`id = 1`) với phân công của **người khác** (`instructor_id` là 9, 13, 11, 7, 6), đây là các trường hợp **"không khớp nhau"**, không có ý nghĩa. Vì vậy thông thường **không dùng tích Đề-các trực tiếp** mà phải kết hợp với `WHERE`.

![Tích Đề-các ghép mọi cặp dòng, điều kiện nối chỉ giữ các cặp khớp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/01-cartesian.png)

> [!NOTE]
> Khi hai bảng có **cột trùng tên**, trong câu truy vấn phải phân biệt bằng **tên bảng đứng trước**, ví dụ `instructor.id` ([mục 9.3](#93-ghi-tên-bảng-trước-tên-cột)). Trong ví dụ trên hai bảng không có cột nào trùng tên nên không gặp vấn đề này.

### 9.2. Điều kiện nối

Điều kiện dùng để ghép **đúng** các dòng liên quan giữa hai bảng gọi là **điều kiện nối**.

**Ví dụ 1:** tìm tên của tất cả giảng viên đã tham gia dạy ít nhất 1 lớp học, trả về cả `course_id`.

```sql
SELECT full_name, course_id
FROM instructor, teaches
WHERE instructor.id = teaches.instructor_id;
```

**Kết quả:**

```text
+-----------------+-----------+
| full_name       | course_id |
+-----------------+-----------+
| Nguyễn Văn An   |         1 |
| Trịnh Mai Linh  |         1 |
| Phạm Thanh Dung |         2 |
| Nguyễn Văn An   |         3 |
| Lê Minh Cường   |         3 |
| Lê Minh Cường   |         4 |
| Trần Thị Bình   |         5 |
| Vũ Thị Phương   |         5 |
| Đỗ Minh Quân    |         6 |
| Lý Thanh Tùng   |         6 |
| Đinh Quốc Việt  |         7 |
| Bùi Quang Tuấn  |         8 |
+-----------------+-----------+
12 rows in set
```

Từ 156 dòng chỉ còn **12 dòng** khớp nhau, đúng bằng số dòng của `teaches`. Ba giảng viên Hoàng Ngọc Em, Ngô Lan Hương, Mai Thị Hoa **không xuất hiện** vì chưa được phân công dạy môn nào. Nguyễn Văn An và Lê Minh Cường xuất hiện hai lần vì mỗi người dạy hai môn.

**Ví dụ 2:** như ví dụ 1 nhưng chỉ lấy giảng viên **thuộc khoa Công nghệ Thông tin**.

```sql
SELECT full_name, course_id
FROM instructor, teaches
WHERE instructor.id = teaches.instructor_id
  AND instructor.dept_name = 'Khoa Công nghệ Thông tin';
```

**Kết quả:**

```text
+----------------+-----------+
| full_name      | course_id |
+----------------+-----------+
| Nguyễn Văn An  |         1 |
| Trịnh Mai Linh |         1 |
| Nguyễn Văn An  |         3 |
| Lê Minh Cường  |         3 |
| Lê Minh Cường  |         4 |
+----------------+-----------+
5 rows in set
```

`WHERE` lúc này có hai loại điều kiện: **điều kiện nối** (`instructor.id = teaches.instructor_id`) để ghép đúng cặp, và **điều kiện lọc** (`dept_name = ...`) để chọn khoa.

> [!TIP]
> Cách viết điều kiện nối trong `WHERE` là cách viết cổ điển hay gặp trong giáo trình. Thực tế còn có cách viết tương đương `JOIN ... ON`, tách điều kiện nối (sau `ON`) khỏi điều kiện lọc (sau `WHERE`) nên dễ đọc hơn, cho cùng 5 dòng như ví dụ 2. `JOIN` được học kỹ ở [bài 5](./05-joins.md):
>
> ```sql
> SELECT full_name, course_id
> FROM instructor JOIN teaches ON instructor.id = teaches.instructor_id
> WHERE instructor.dept_name = 'Khoa Công nghệ Thông tin';
> ```

### 9.3. Ghi tên bảng trước tên cột

Khi hai bảng trong `FROM` có cột **trùng tên**, như `instructor` và `course` cùng có `dept_name` (và cùng có `id`), phải ghi theo dạng **`tên_bảng.tên_cột`** để MySQL biết là cột của bảng nào. Nếu không:

```sql
SELECT dept_name FROM instructor, course;
```

```text
ERROR 1052 (23000): Column 'dept_name' in field list is ambiguous
```

**Ví dụ nối ba bảng:** lấy tên giảng viên khoa CNTT, **tên môn** họ dạy và học kỳ. `teaches` chỉ có `course_id` nên phải nối thêm `course` để lấy tên môn:

```sql
SELECT instructor.full_name, course.name, teaches.term
FROM instructor, teaches, course
WHERE instructor.id = teaches.instructor_id
  AND course.id = teaches.course_id
  AND instructor.dept_name = 'Khoa Công nghệ Thông tin';
```

**Kết quả:**

```text
+----------------+---------------------------+--------------------+
| full_name      | name                      | term               |
+----------------+---------------------------+--------------------+
| Nguyễn Văn An  | Nhập môn lập trình        | Học kỳ 1 2024-2025 |
| Trịnh Mai Linh | Nhập môn lập trình        | Học kỳ 2 2024-2025 |
| Nguyễn Văn An  | Cơ sở dữ liệu             | Học kỳ 2 2024-2025 |
| Lê Minh Cường  | Cơ sở dữ liệu             | Học kỳ 1 2024-2025 |
| Lê Minh Cường  | Lập trình hướng đối tượng | Học kỳ 2 2024-2025 |
+----------------+---------------------------+--------------------+
5 rows in set
```

```mermaid
flowchart LR
    I["instructor<br/>id, full_name, dept_name"] -- "instructor.id = teaches.instructor_id" --> T["teaches<br/>instructor_id, course_id, term"]
    T -- "course.id = teaches.course_id" --> C["course<br/>id, code, name"]
```

> [!TIP]
> Với **n bảng** trong `FROM`, thường cần **ít nhất n - 1 điều kiện nối**. Ba bảng cần hai điều kiện nối như trên. Quên điều kiện nối không báo lỗi mà cho ra tích Đề-các rất lớn: 13 × 12 × 8 = 1248 dòng.

---

## 10. Toán tử đổi tên AS

SQL cho phép **đổi tên cả bảng và cột** bằng `AS` theo cú pháp `tên_cũ AS tên_mới`. Tên mới chỉ có hiệu lực **trong câu truy vấn đó**, tên thật của bảng và cột không đổi.

### 10.1. Đổi tên cột

```sql
SELECT full_name AS teacher_name, salary AS pay
FROM instructor
WHERE id <= 3;
```

**Kết quả:**

```text
+---------------+-------------+
| teacher_name  | pay         |
+---------------+-------------+
| Nguyễn Văn An | 25000000.00 |
| Trần Thị Bình | 28000000.00 |
| Lê Minh Cường | 30000000.00 |
+---------------+-------------+
3 rows in set
```

`AS` nghĩa là "gọi là". Tên cột **chỉ đổi trong bảng kết quả** của lần hỏi này, cột thật trong bảng `instructor` vẫn tên `full_name`. Dùng khi tên gốc khó đọc với người xem báo cáo, và nhất là khi cột là một phép tính, vì khi đó cột chưa có tên đẹp: `SELECT salary * 12 AS yearly_pay`.

### 10.2. Đổi tên bảng (đặt bí danh)

Đặt **bí danh** (alias) ngắn cho bảng giúp câu truy vấn gọn hơn khi phải ghi tên bảng trước tên cột nhiều lần. Đây là câu của ví dụ 1 ở mục 9.2 viết lại bằng bí danh:

```sql
SELECT full_name, course_id
FROM instructor AS I, teaches AS TE
WHERE I.id = TE.instructor_id;
```

Kết quả giống hệt ví dụ 1 (12 dòng). Sau khi đặt bí danh thì **phải dùng bí danh**, viết tên bảng gốc sẽ lỗi:

```sql
SELECT instructor.id FROM instructor AS I;
```

```text
ERROR 1054 (42S22): Unknown column 'instructor.id' in 'field list'
```

### 10.3. So sánh các dòng trong cùng một bảng (tự nối)

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Đổi tên **bắt buộc** khi phải so sánh các dòng **trong cùng một bảng**: dùng một bảng hai lần với hai tên khác nhau, gọi là **tự nối** (self join). Ví dụ: **liệt kê các cặp sinh viên cùng thành phố**. Bảng `students`:

```text
+--------------+------+---------+
| student_code | name | city    |
+--------------+------+---------+
| SV01         | Minh | Hà Nội  |
| SV02         | Lan  | TP.HCM  |
| SV03         | Hùng | Hà Nội  |
| SV04         | Mai  | TP.HCM  |
| SV05         | Tú   | Đà Nẵng |
+--------------+------+---------+
```

```sql
SELECT A.student_code, B.student_code
FROM students AS A, students AS B
WHERE A.student_code < B.student_code
  AND A.city = B.city;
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

![Tự nối: hai bản sao A và B của bảng students, 25 cặp còn 2 cặp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/01-self-join.png)

**Giải thích:**

- `students` được dùng hai lần với hai bí danh `A` và `B`, giống như có hai bản sao để ghép từng sinh viên với từng sinh viên: 5 × 5 = 25 cặp.
- `A.city = B.city` giữ lại các cặp cùng thành phố.
- `A.student_code < B.student_code` loại cặp một sinh viên với **chính mình** như `(SV01, SV01)` và loại cặp **lặp ngược** như `(SV03, SV01)` vì đã có `(SV01, SV03)`.

Nếu dùng `<>` thay cho `<`, mỗi cặp xuất hiện **hai lần** theo hai chiều:

```sql
SELECT A.student_code AS student_a, B.student_code AS student_b, A.city
FROM students AS A, students AS B
WHERE A.student_code <> B.student_code
  AND A.city = B.city;
```

**Kết quả:**

```text
+-----------+-----------+--------+
| student_a | student_b | city   |
+-----------+-----------+--------+
| SV03      | SV01      | Hà Nội |
| SV04      | SV02      | TP.HCM |
| SV01      | SV03      | Hà Nội |
| SV02      | SV04      | TP.HCM |
+-----------+-----------+--------+
4 rows in set
```

Câu này còn cho thấy cách đặt tên `student_a`, `student_b` cho hai cột vốn cùng tên `student_code`, kết quả dễ đọc hơn.

### 10.4. Từ khóa AS là không bắt buộc

`instructor AS T` tương đương `instructor T`, `salary / 12 AS monthly_pay` tương đương `salary / 12 monthly_pay`:

```sql
SELECT full_name teacher_name, salary / 12 monthly_pay
FROM instructor T
WHERE T.id = 1;
```

**Kết quả:**

```text
+---------------+----------------+
| teacher_name  | monthly_pay    |
+---------------+----------------+
| Nguyễn Văn An | 2083333.333333 |
+---------------+----------------+
1 row in set
```

> [!WARNING]
> Nên **luôn viết `AS`** cho rõ ràng. Lý do: nếu lỡ quên dấu phẩy giữa hai cột, ví dụ `SELECT full_name salary FROM instructor WHERE id = 1;`, MySQL **không báo lỗi** mà hiểu `salary` là tên mới của `full_name`, kết quả chỉ có **một cột tên `salary` chứa họ tên** `Nguyễn Văn An`. Riêng Oracle **không cho** dùng `AS` khi đặt bí danh cho bảng.

---

## 11. Thêm dữ liệu với INSERT INTO

Câu lệnh `INSERT INTO` dùng để **chèn bản ghi mới** vào bảng. Có hai cách viết.

### 11.1. Cách 1: chỉ định cả tên cột và giá trị

![Hai giá trị trong VALUES rơi vào hai cột cùng vị trí, cột id tự tăng, cột salary không được nhắc tới nên nhận NULL](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/01-insert-mapping.png)

```sql
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...);
```

Giá trị được gán **theo đúng thứ tự cột đã liệt kê**. Cột **không được liệt kê** nhận giá trị mặc định (`DEFAULT`), giá trị tự tăng (`AUTO_INCREMENT`) hoặc `NULL`. Nếu cột đó có `NOT NULL` mà không có giá trị mặc định thì báo lỗi `1364` (xem mục 5.4).

```sql
INSERT INTO department (dept_name, building, budget)
VALUES ('Khoa Toán', 'G', 400000000);
```

```text
Query OK, 1 row affected
```

### 11.2. Cách 2: không ghi tên cột

```sql
INSERT INTO table_name
VALUES (value1, value2, value3, ...);
```

Phải truyền giá trị cho **tất cả các cột**, theo **đúng thứ tự cột trong bảng** (thứ tự lúc `CREATE TABLE`, xem lại bằng `DESCRIBE`). Thiếu giá trị thì báo lỗi:

```sql
INSERT INTO department VALUES ('Khoa Vật lý', 'H', 350000000);   -- đủ 3 cột: thành công
INSERT INTO department VALUES ('Khoa Hóa', 'I');                 -- thiếu budget
```

```text
Query OK, 1 row affected
ERROR 1136 (21S01): Column count doesn't match value count at row 1
```

| Tiêu chí | Cách 1 (có tên cột) | Cách 2 (không tên cột) |
| :--- | :---: | :---: |
| Phải truyền đủ mọi cột | Không | Có |
| Phụ thuộc thứ tự cột trong bảng | Không | Có |
| Vẫn chạy đúng khi bảng được thêm cột | Có | Không |
| Bỏ qua được cột `AUTO_INCREMENT` | Có | Không |
| Nên dùng trong code thực tế | **Có** | Không |

### 11.3. Thêm nhiều dòng trong một câu lệnh

Viết nhiều bộ giá trị, mỗi bộ trong ngoặc tròn, cách nhau bởi dấu phẩy. Đây chính là câu `INSERT` trong script dữ liệu mẫu:

```sql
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
```

> [!CAUTION]
> Câu này **đã được chạy rồi** khi bạn chạy script ở mục 2, ở đây chỉ để đọc. Chạy lại lần nữa thì bảng có **26** giảng viên thay vì 13, và mọi kết quả về sau sẽ khác trong bài. Lỡ chạy rồi thì chạy lại toàn bộ script ở [mục 2](#2-dữ-liệu-mẫu-dùng-trong-bài) là xong.

- Không truyền `id` nên MySQL tự đánh số 1 đến 13 theo thứ tự các dòng.
- Thêm nhiều dòng trong một câu **nhanh hơn** nhiều câu `INSERT` riêng lẻ, và nếu một dòng vi phạm ràng buộc thì **cả câu bị hủy**, không dòng nào được thêm.
- Các giá trị khoa phải **có sẵn** trong `department` vì có khóa ngoại. Vì vậy thứ tự thêm dữ liệu giống thứ tự tạo bảng: `department` → `instructor`, `course` → `teaches`.

```mermaid
flowchart LR
    D["1. department"] --> I["2. instructor"]
    D --> C["2. course"]
    I --> T["3. teaches"]
    C --> T
```

### 11.4. Giá trị AUTO_INCREMENT có thể bị nhảy số

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Sau khi chạy các câu lỗi ở mục 5.4 rồi thêm một giảng viên mới không ghi lương:

```sql
INSERT INTO instructor (full_name, dept_name) VALUES ('Phan Văn Khoa', 'Khoa Toán');
SELECT * FROM instructor WHERE full_name = 'Phan Văn Khoa';
```

**Kết quả:**

```text
+----+---------------+-----------+--------+
| id | full_name     | dept_name | salary |
+----+---------------+-----------+--------+
| 16 | Phan Văn Khoa | Khoa Toán | NULL   |
+----+---------------+-----------+--------+
1 row in set
```

**Giải thích:**

- `salary` không được nhập và không có giá trị mặc định nên nhận `NULL`.
- `id` là **16** chứ không phải 14: hai câu `INSERT` thất bại ở mục 5.4 (lỗi khóa ngoại và lỗi `NOT NULL`) đã "dùng mất" số 14 và 15. MySQL không lùi bộ đếm tự tăng khi câu lệnh thất bại, nên **mã tự tăng có thể bị nhảy số**, đây là hành vi bình thường.
- Nếu bạn chạy mục 11 mà chưa chạy các câu lỗi, `id` sẽ là 14. Không nên viết code dựa vào việc `id` liên tục.

---

## 12. Lỗi thường gặp

| # | Lỗi | Hậu quả | Cách đúng |
| :---: | :--- | :--- | :--- |
| 1 | Quên `USE school;` trước khi tạo bảng hay truy vấn | `ERROR 1046 (3D000): No database selected` | Chọn CSDL trước khi làm việc |
| 2 | Chép code có dấu nháy cong `‘ ’` từ Word, trang web | `ERROR 1054: Unknown column '‘CNTT1’'` | Dùng dấu nháy đơn thẳng `'...'` |
| 3 | Quên dấu nháy khi viết chuỗi: `WHERE code = IT1001` | MySQL hiểu `IT1001` là tên cột, báo `ERROR 1054` | `WHERE code = 'IT1001'` |
| 4 | Viết `references department` không ghi cột | `ERROR 1239`, không tạo được bảng | `REFERENCES department(dept_name)` |
| 5 | Khóa ngoại khác kiểu với cột được tham chiếu (`INT` với `BIGINT`, `INT` với `INT UNSIGNED`) | `ERROR 3780`, không tạo được bảng | Hai cột cùng kiểu, cùng `UNSIGNED`, cùng bảng mã |
| 6 | Tạo hoặc thêm dữ liệu bảng con trước bảng cha | Lỗi không tìm thấy bảng, hoặc `ERROR 1452` | Bảng được tham chiếu tạo và thêm dữ liệu trước |
| 7 | `DROP TABLE` bảng đang được tham chiếu | `ERROR 3730` | Xóa bảng con trước |
| 8 | Dùng `FLOAT`, `DOUBLE` cho tiền | Sai số làm tròn | Dùng `DECIMAL(M,D)` |
| 9 | Lưu số điện thoại bằng `INT` | Mất số 0 ở đầu | Dùng `CHAR(10)` hoặc `VARCHAR(15)` |
| 10 | Viết ngày `'31/12/2024'` | Không được hiểu là ngày | `'2024-12-31'` |
| 11 | Dùng `= NULL` để tìm giá trị rỗng | Không báo lỗi nhưng luôn trả về rỗng | `IS NULL`, `IS NOT NULL` |
| 12 | Trộn `AND`, `OR` không có ngoặc | Kết quả sai ý định vì `AND` tính trước | Đặt ngoặc rõ ràng |
| 13 | `FROM` nhiều bảng mà quên điều kiện nối | Tích Đề-các rất lớn, dữ liệu vô nghĩa | Với n bảng cần ít nhất n - 1 điều kiện nối |
| 14 | Cột trùng tên giữa hai bảng mà không ghi tên bảng | `ERROR 1052: Column ... is ambiguous` | `tên_bảng.tên_cột` hoặc `bí_danh.tên_cột` |
| 15 | Đã đặt bí danh mà vẫn dùng tên bảng gốc | `ERROR 1054: Unknown column 'instructor.id'` | Dùng bí danh `I.id` |
| 16 | Dùng bí danh cột của `SELECT` trong `WHERE` | `ERROR 1054: Unknown column` | Viết lại biểu thức trong `WHERE` |
| 17 | Quên dấu phẩy giữa hai cột trong `SELECT` | Không lỗi, cột sau thành tên mới của cột trước | Kiểm tra dấu phẩy, luôn viết `AS` khi đặt tên |
| 18 | `INSERT INTO r VALUES (...)` thiếu hoặc thừa giá trị | `ERROR 1136: Column count doesn't match value count` | Ghi rõ danh sách cột |
| 19 | Chạy script bằng dòng lệnh không có `--default-character-set=utf8mb4` | Tiếng Việt bị lưu thành ký tự lỗi | Thêm tùy chọn bảng mã, hoặc dùng Workbench |
| 20 | Nghĩ `id` tự tăng luôn liên tục | Code sai khi gặp số bị nhảy | Không dựa vào tính liên tục của `id` |

---

## 13. Tổng hợp các câu lệnh

| Câu lệnh | Cú pháp | Công dụng |
| :--- | :--- | :--- |
| `CREATE DATABASE` | `CREATE DATABASE IF NOT EXISTS db;` | Tạo CSDL |
| `USE` | `USE db;` | Chọn CSDL để làm việc |
| `CREATE TABLE` | `CREATE TABLE r (A1 D1, ..., ràng_buộc);` | Tạo bảng với các cột và ràng buộc |
| `PRIMARY KEY` | `PRIMARY KEY (A1, ..., An)` | Khai báo khóa chính |
| `FOREIGN KEY` | `FOREIGN KEY (A1, ...) REFERENCES r (B1, ...)` | Khai báo khóa ngoại |
| `NOT NULL` | `A D NOT NULL` | Cột bắt buộc có giá trị |
| `DESCRIBE` | `DESCRIBE r;` | Xem cấu trúc bảng |
| `DROP TABLE` | `DROP TABLE r;` | Xóa cả bảng và dữ liệu |
| `ALTER TABLE ... ADD` | `ALTER TABLE r ADD A D;` | Thêm cột, dòng cũ nhận `NULL` |
| `ALTER TABLE ... DROP` | `ALTER TABLE r DROP A;` | Xóa cột |
| `SELECT` | `SELECT A1, ... FROM r1, ... WHERE P;` | Truy vấn, kết quả là một quan hệ |
| `DISTINCT` | `SELECT DISTINCT A FROM r;` | Loại dòng trùng |
| `*` | `SELECT * FROM r;` | Lấy mọi cột |
| Biểu thức | `SELECT salary * 12 AS yearly FROM r;` | Tính toán trên cột hoặc hằng số |
| Điều kiện nối | `WHERE r1.a = r2.b` | Ghép đúng dòng giữa các bảng |
| `AS` | `r AS T`, `A AS B` | Đổi tên bảng hoặc cột |
| `INSERT INTO` | `INSERT INTO r (A1, ...) VALUES (v1, ...), (...);` | Thêm một hoặc nhiều dòng |

---

## 14. Tóm tắt nhanh

> [!NOTE]
> - **CSDL** là dữ liệu có cấu trúc, **DBMS** (MySQL...) là phần mềm quản lý nó. Bảng = quan hệ, cột = thuộc tính, dòng = bản ghi = bộ.
> - **DDL** làm việc với cấu trúc (`CREATE`, `ALTER`, `DROP`), **DML** làm việc với dữ liệu (`SELECT`, `INSERT`, `UPDATE`, `DELETE`).
> - Kiểu dữ liệu: số nguyên (`TINYINT` đến `BIGINT`, có `UNSIGNED`), số thực (`FLOAT`, `DOUBLE` gần đúng, **`DECIMAL` chính xác cho tiền**), chuỗi (`CHAR` cố định, `VARCHAR` thay đổi, `TEXT` 64 KB), ngày giờ (`DATE`, `DATETIME`, `TIMESTAMP` đến năm 2038).
> - So sánh: `=`, `!=` hoặc `<>`, `>`, `<`, `>=`, `<=`. Logic: **`NOT` → `AND` → `OR`**, trộn thì đặt ngoặc. Kiểm tra `NULL` bằng **`IS NULL`**.
> - Ràng buộc: **khóa chính** (không trùng, không `NULL`), **khóa ngoại** (giá trị phải tồn tại ở bảng được tham chiếu, MySQL phải ghi rõ cột), **`NOT NULL`**. Vi phạm thì MySQL **từ chối và báo lỗi**.
> - `DROP TABLE` xóa cả bảng, `ALTER TABLE ADD` thêm cột (dòng cũ `NULL`), `ALTER TABLE DROP` xóa cột.
> - Truy vấn **chạy theo thứ tự `FROM` → `WHERE` → `SELECT`**, kết quả là một bảng mới, **có thể trùng dòng** (dùng `DISTINCT`), **không có thứ tự cố định**.
> - `FROM` nhiều bảng tạo **tích Đề-các**, luôn cần **điều kiện nối**. Cột trùng tên ghi `tên_bảng.tên_cột`.
> - `AS` đổi tên cột và bảng, **không bắt buộc** nhưng nên viết. **Tự nối** dùng một bảng hai lần với hai bí danh.
> - `INSERT INTO` **nên ghi rõ tên cột**, thêm nhiều dòng trong một câu được, bảng cha phải có dữ liệu trước.

---

## 15. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.
>
> Các ví dụ trong bài đã thêm và sửa dữ liệu, nên hãy chạy lại script ở [mục 2](#2-dữ-liệu-mẫu-dùng-trong-bài) trước khi làm để kết quả giống lời giải.

### 15.1. Dễ: Đọc câu lệnh, đoán số dòng

Dựa vào bảng `students` (5 sinh viên: Minh và Hùng ở Hà Nội, Lan và Mai ở TP.HCM, Tú ở Đà Nẵng), hãy đoán mỗi câu trả về **mấy dòng** trước khi chạy:

```sql
SELECT city FROM students;                                      -- câu 1
SELECT DISTINCT city FROM students;                             -- câu 2
SELECT * FROM students WHERE city = 'Hà Nội' OR name = 'Minh';  -- câu 3
SELECT * FROM students WHERE city = 'Hà Nội' AND name = 'Mai';  -- câu 4
SELECT * FROM students, department;                             -- câu 5
```

<details>
<summary><b>Gợi ý</b></summary>

Câu 3: một sinh viên thỏa cả hai điều kiện thì có xuất hiện hai lần không? Câu 5 không có điều kiện nối, bảng `department` có 6 khoa.

</details>

<details>
<summary><b>Lời giải</b></summary>

| Câu | Số dòng | Vì sao |
| :---: | :---: | :--- |
| 1 | 5 | Mỗi sinh viên một dòng, thành phố lặp lại vẫn giữ |
| 2 | 3 | Bỏ trùng còn Hà Nội, TP.HCM, Đà Nẵng |
| 3 | 2 | Minh và Hùng. Minh thỏa cả hai vế nhưng vẫn chỉ là một dòng |
| 4 | 0 | Mai ở TP.HCM, không ai thỏa cả hai cùng lúc |
| 5 | 30 | Tích Đề-các: 5 x 6, mỗi sinh viên ghép với mọi khoa |

Kiểm tra bằng `SELECT COUNT(*)`:

```sql
SELECT COUNT(*) AS total_rows FROM students, department;
```

**Kết quả:**

```text
+------------+
| total_rows |
+------------+
|         30 |
+------------+
1 row in set
```

</details>

### 15.2. Vừa: Hỏi cơ sở dữ liệu bốn câu

Viết câu lệnh cho từng yêu cầu:

1. Tên và lương của giảng viên có lương từ 30 triệu trở lên.
2. Mã môn và tên môn có đúng 2 tín chỉ.
3. Tên giảng viên và **lương một năm**, đặt tên cột là `yearly_salary`, của Khoa An toàn Thông tin.
4. Tên giảng viên và tên các môn họ dạy trong `Học kỳ 1 2024-2025`.

<details>
<summary><b>Gợi ý</b></summary>

Câu 3 nhân lương với 12 rồi đặt tên bằng `AS`. Câu 4 cần ba bảng `instructor`, `teaches`, `course` và **hai** điều kiện nối, cộng một điều kiện lọc học kỳ.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
SELECT full_name, salary FROM instructor WHERE salary >= 30000000;
```

**Kết quả:**

```text
+----------------+-------------+
| full_name      | salary      |
+----------------+-------------+
| Lê Minh Cường  | 30000000.00 |
| Đỗ Minh Quân   | 32000000.00 |
| Trịnh Mai Linh | 31000000.00 |
| Lý Thanh Tùng  | 33000000.00 |
+----------------+-------------+
4 rows in set
```

```sql
SELECT code, name FROM course WHERE credit = 2;
```

**Kết quả:**

```text
+--------+---------------------------+
| code   | name                      |
+--------+---------------------------+
| DS1001 | Nhập môn khoa học dữ liệu |
| SE1001 | An toàn mạng              |
+--------+---------------------------+
2 rows in set
```

```sql
SELECT full_name, salary * 12 AS yearly_salary
FROM instructor
WHERE dept_name = 'Khoa An toàn Thông tin';
```

**Kết quả:**

```text
+----------------+---------------+
| full_name      | yearly_salary |
+----------------+---------------+
| Mai Thị Hoa    |  342000000.00 |
| Đinh Quốc Việt |  354000000.00 |
+----------------+---------------+
2 rows in set
```

```sql
SELECT instructor.full_name, course.name
FROM instructor, teaches, course
WHERE instructor.id = teaches.instructor_id
  AND course.id = teaches.course_id
  AND teaches.term = 'Học kỳ 1 2024-2025';
```

**Kết quả:**

```text
+-----------------+--------------------------------+
| full_name       | name                           |
+-----------------+--------------------------------+
| Nguyễn Văn An   | Nhập môn lập trình             |
| Phạm Thanh Dung | Cấu trúc dữ liệu và giải thuật |
| Lê Minh Cường   | Cơ sở dữ liệu                  |
| Trần Thị Bình   | Điện tử số                     |
| Đỗ Minh Quân    | Nhập môn khoa học dữ liệu      |
| Đinh Quốc Việt  | An toàn mạng                   |
+-----------------+--------------------------------+
6 rows in set
```

Thứ tự dòng trên máy bạn có thể khác, vì chưa có `ORDER BY`. Hai cột `name` và `full_name` nằm ở hai bảng khác nhau, viết rõ tên bảng phía trước giúp người đọc không phải đoán.

</details>

### 15.3. Khó: Thiết kế bảng cho thư viện

Thư viện cần lưu sách và lượt mượn. Hãy viết `CREATE TABLE` cho hai bảng, sao cho cơ sở dữ liệu **tự chặn** các dữ liệu sai:

- `books`: mã tự tăng, tên sách bắt buộc, mã ISBN không trùng.
- `loans`: mỗi lượt mượn gắn với một cuốn sách **có thật** và một sinh viên **có thật** (bảng `students`), ngày mượn bắt buộc, ngày trả để trống khi chưa trả.

Sau đó thêm một cuốn sách, một lượt mượn hợp lệ, rồi thử cho mượn một cuốn sách không tồn tại.

<details>
<summary><b>Gợi ý</b></summary>

Hai khóa ngoại ở `loans`. Kiểu dữ liệu của cột khóa ngoại phải khớp với cột nó trỏ tới: `student_code` là `VARCHAR(10)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
CREATE TABLE books (
    id INT AUTO_INCREMENT,
    title VARCHAR(100) NOT NULL,
    isbn VARCHAR(20) NOT NULL UNIQUE,
    PRIMARY KEY (id)
);

CREATE TABLE loans (
    id INT AUTO_INCREMENT,
    book_id INT NOT NULL,
    student_code VARCHAR(10) NOT NULL,
    borrowed_on DATE NOT NULL,
    returned_on DATE,
    PRIMARY KEY (id),
    FOREIGN KEY (book_id) REFERENCES books(id),
    FOREIGN KEY (student_code) REFERENCES students(student_code)
);
```

Thử dữ liệu đúng và sai:

```sql
INSERT INTO books (title, isbn) VALUES ('Clean Code', '9780132350884');
-- → 1 row
INSERT INTO loans (book_id, student_code, borrowed_on) VALUES (1, 'SV01', '2025-03-01');
-- → 1 row
SELECT book_id, student_code, returned_on FROM loans;
-- → (1, SV01, NULL)
INSERT INTO loans (book_id, student_code, borrowed_on) VALUES (99, 'SV01', '2025-03-01');
-- → ERROR 1452: Cannot add or update a child row: a foreign key constraint fails (`school`.`loans`, CONSTRAINT `loans_ibfk_1` FOREIGN KEY (`book_id`) REFERENCES `books` (`id`))
```

Câu cuối bị chặn vì không có cuốn sách số 99. Không có khóa ngoại thì dữ liệu ma này lọt vào, và vài tháng sau không ai biết sinh viên đã mượn cuốn gì. Dọn dẹp: `DROP TABLE loans; DROP TABLE books;`, xóa bảng con trước.

</details>

### 15.4. Luyện thêm: năm câu đoán kết quả

Che đáp án lại, viết kết quả ra giấy rồi mới mở. Mỗi câu gài đúng một chỗ hay nhầm.

**Câu 1.**

```sql
SELECT full_name
FROM instructor
WHERE dept_name = 'Khoa Khoa học Dữ liệu' OR dept_name = 'Khoa Khoa học Máy tính'
  AND salary > 32000000;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+---------------+
| full_name     |
+---------------+
| Đỗ Minh Quân  |
| Lý Thanh Tùng |
+---------------+
2 rows in set
```

`AND` được tính **trước** `OR`, giống nhân trước cộng. Câu này nghĩa là: mọi người của Khoa học Dữ liệu, **cộng thêm** người của Khoa học Máy tính có lương trên 32 triệu (không có ai). Vì vậy Đỗ Minh Quân lương đúng 32 triệu vẫn có mặt. Muốn lọc lương cho cả hai khoa thì đặt ngoặc quanh phần `OR`.

</details>

**Câu 2.**

```sql
SELECT COUNT(*) AS total
FROM instructor, teaches
WHERE instructor.id = teaches.instructor_id;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+-------+
| total |
+-------+
|    12 |
+-------+
1 row in set
```

Mỗi dòng của `teaches` khớp với đúng một giảng viên, nên kết quả bằng số dòng của `teaches` là 12, không phải 13 giảng viên. Bỏ dòng `WHERE` thì ra 13 x 12 = 156 dòng, gồm cả những cặp vô nghĩa.

</details>

**Câu 3.**

```sql
SELECT DISTINCT dept_name, credit
FROM course
WHERE credit = 3
ORDER BY dept_name;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+--------------------------+--------+
| dept_name                | credit |
+--------------------------+--------+
| Khoa Công nghệ Thông tin |      3 |
| Khoa Điện tử Viễn thông  |      3 |
| Khoa Khoa học Máy tính   |      3 |
| Khoa Kỹ thuật Máy tính   |      3 |
+--------------------------+--------+
4 rows in set
```

`DISTINCT` bỏ các dòng giống nhau trên **cả hai cột** gộp lại. Hai môn 3 tín chỉ của Khoa Công nghệ Thông tin gộp thành một dòng.

</details>

**Câu 4.**

```sql
SELECT 7 / 2 AS a, 7 DIV 2 AS b, 7 % 2 AS c, '7' + 2 AS d;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+--------+---+---+---+
| a      | b | c | d |
+--------+---+---+---+
| 3.5000 | 3 | 1 | 9 |
+--------+---+---+---+
1 row in set
```

Khác với Java, dấu `/` của MySQL luôn cho ra số có phần lẻ. Muốn chia lấy phần nguyên thì dùng `DIV`. Còn `'7' + 2` ra 9 vì MySQL tự đổi chuỗi thành số, dấu `+` không bao giờ nối chuỗi.

</details>

**Câu 5.**

```sql
SELECT name, credit * 15 AS hours
FROM course
WHERE hours > 45;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
ERROR 1054 (42S22): Unknown column 'hours' in 'where clause'
```

Lỗi, vì `WHERE` chạy **trước** `SELECT`, lúc đó cái tên `hours` chưa ra đời. Viết lại cả biểu thức: `WHERE credit * 15 > 45`.

</details>

---

## 16. Câu hỏi ôn tập

> Tự trả lời trước rồi bấm vào từng câu để xem đáp án.

### Nền tảng và kiểu dữ liệu

<details>
<summary><b>Câu 1:</b> Cơ sở dữ liệu và hệ quản trị cơ sở dữ liệu khác nhau thế nào? Kể tên 3 hệ quản trị.</summary>

Cơ sở dữ liệu là tập hợp dữ liệu được tổ chức có cấu trúc. Hệ quản trị cơ sở dữ liệu (DBMS) là phần mềm tạo và quản lý cơ sở dữ liệu, nhận câu lệnh SQL, thực hiện rồi trả kết quả. Ba hệ quản trị phổ biến: MySQL, PostgreSQL, SQL Server.

</details>

<details>
<summary><b>Câu 2:</b> Bảng, cột, dòng còn được gọi là gì trong lý thuyết CSDL quan hệ?</summary>

Bảng là **quan hệ** (relation), cột là **thuộc tính** (attribute), dòng là **bản ghi** (record) hay **bộ** (tuple).

</details>

<details>
<summary><b>Câu 3:</b> DDL và DML khác nhau thế nào? Mỗi nhóm kể 3 câu lệnh.</summary>

DDL làm việc với **cấu trúc** bảng: `CREATE`, `ALTER`, `DROP`. DML làm việc với **dữ liệu** trong bảng: `SELECT`, `INSERT`, `UPDATE`, `DELETE`. Ngoài ra còn DCL (`GRANT`, `REVOKE`) và TCL (`COMMIT`, `ROLLBACK`).

</details>

<details>
<summary><b>Câu 4:</b> <code>TINYINT UNSIGNED</code> lưu được khoảng giá trị nào? <code>UNSIGNED</code> nghĩa là gì?</summary>

Từ 0 đến 255. `UNSIGNED` là không dấu: chỉ nhận giá trị không âm, bù lại giới hạn dương tăng khoảng gấp đôi (từ 127 lên 255).

</details>

<details>
<summary><b>Câu 5:</b> <code>DECIMAL(10,2)</code> lưu được giá trị lớn nhất là bao nhiêu? Vì sao lưu tiền dùng <code>DECIMAL</code> chứ không dùng <code>FLOAT</code>?</summary>

Tổng 10 chữ số, 2 chữ số thập phân nên phần nguyên 8 chữ số, lớn nhất là 99999999.99. `DECIMAL` lưu chính xác tuyệt đối, còn `FLOAT`, `DOUBLE` lưu gần đúng nên có sai số, ví dụ `0.1 + 0.2` với `DOUBLE` khác `0.3`.

</details>

<details>
<summary><b>Câu 6:</b> Phân biệt <code>CHAR(N)</code>, <code>VARCHAR(N)</code> và <code>TEXT</code>. <code>TEXT</code> có chứa được 4 GB không?</summary>

`CHAR(N)` có độ dài cố định, luôn tốn đủ N ký tự. `VARCHAR(N)` có độ dài thay đổi, tối đa N ký tự, chỉ tốn theo độ dài thật. `TEXT` lưu văn bản dài nhưng chỉ tối đa khoảng 64 KB, kiểu tới 4 GB là `LONGTEXT`.

</details>

<details>
<summary><b>Câu 7:</b> <code>DATETIME</code> và <code>TIMESTAMP</code> khác nhau ở những điểm nào? <code>TIMESTAMP</code> có tự cập nhật khi sửa dòng không?</summary>

Khác về phạm vi (`DATETIME` năm 1000 đến 9999, `TIMESTAMP` 1970 đến 2038), múi giờ (`TIMESTAMP` quy đổi về UTC, `DATETIME` lưu nguyên) và dung lượng (4 byte so với 5 byte). `TIMESTAMP` chỉ tự cập nhật khi khai báo `ON UPDATE CURRENT_TIMESTAMP`, và khai báo này cũng dùng được cho `DATETIME`.

</details>

### Toán tử và NULL

<details>
<summary><b>Câu 8:</b> Viết điều kiện lấy giảng viên khoa Công nghệ Thông tin hoặc khoa Khoa học Dữ liệu có lương trên 32 triệu. Vì sao cần ngoặc?</summary>

`WHERE (dept_name = 'Khoa Công nghệ Thông tin' OR dept_name = 'Khoa Khoa học Dữ liệu') AND salary > 32000000`. Cần ngoặc vì `AND` được tính trước `OR`, bỏ ngoặc thì MySQL hiểu thành mọi giảng viên CNTT cộng với giảng viên Dữ liệu lương trên 32 triệu (4 dòng thay vì 1 dòng).

</details>

<details>
<summary><b>Câu 9:</b> <code>!=</code> và <code>&lt;&gt;</code> khác nhau thế nào? So sánh <code>'cntt' = 'CNTT'</code> trên MySQL cho kết quả gì?</summary>

Hai toán tử như nhau, `<>` là cách viết chuẩn SQL. `'cntt' = 'CNTT'` cho `1` (đúng) vì collation có đuôi `_ci` không phân biệt hoa thường, trên PostgreSQL thì cho sai.

</details>

<details>
<summary><b>Câu 10:</b> <code>NULL = NULL</code> và <code>5 + NULL</code> cho kết quả gì? Tìm giảng viên chưa có lương thì viết thế nào?</summary>

Cả hai đều cho `NULL`, vì mọi phép so sánh và tính toán với `NULL` đều ra `NULL`. Tìm giảng viên chưa có lương phải viết `WHERE salary IS NULL`, viết `salary = NULL` không bao giờ trả về dòng nào.

</details>

### Ràng buộc và cấu trúc bảng

<details>
<summary><b>Câu 11:</b> Nêu ba ràng buộc toàn vẹn cơ bản và ý nghĩa của từng loại.</summary>

`PRIMARY KEY`: xác định duy nhất mỗi dòng, không trùng, không `NULL`, mỗi bảng một khóa chính. `FOREIGN KEY ... REFERENCES`: giá trị phải tồn tại ở bảng được tham chiếu. `NOT NULL`: cột bắt buộc có giá trị. SQL tự động chặn mọi thao tác vi phạm các ràng buộc này.

</details>

<details>
<summary><b>Câu 12:</b> Câu <code>foreign key (dept_name) references department</code> có chạy được trên MySQL không?</summary>

Không. MySQL bắt buộc ghi rõ cột được tham chiếu, thiếu thì báo `ERROR 1239: Incorrect foreign key definition`. Phải viết `foreign key (dept_name) references department(dept_name)`.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao bảng <code>takes</code> có khóa chính gồm 5 cột và khóa ngoại gồm 4 cột?</summary>

Khóa chính `(ID, course_id, sec_id, semester, year)` đảm bảo một sinh viên không đăng ký trùng một lớp học phần. Khóa ngoại `(course_id, sec_id, semester, year)` tham chiếu khóa chính 4 cột của `section`, vì một lớp học phần chỉ được xác định duy nhất khi có đủ 4 thông tin môn, mã lớp, học kỳ và năm.

</details>

<details>
<summary><b>Câu 14:</b> Thêm giảng viên vào khoa <code>'Khoa Hóa học'</code> không có trong bảng <code>department</code> thì chuyện gì xảy ra?</summary>

MySQL từ chối và báo `ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails`, dữ liệu không thay đổi. Phải thêm khoa vào `department` trước.

</details>

<details>
<summary><b>Câu 15:</b> Mã lỗi <code>1062</code> cho biết điều gì? Làm sao biết là vi phạm khóa chính hay <code>UNIQUE</code>?</summary>

`1062 Duplicate entry` là giá trị bị trùng. Đọc tên khóa trong thông báo: `for key 'instructor.PRIMARY'` là trùng khóa chính, `for key 'course.code'` là trùng cột có ràng buộc `UNIQUE`.

</details>

<details>
<summary><b>Câu 16:</b> Có <code>department</code> và <code>instructor</code> tham chiếu tới nó. Tạo bảng, thêm dữ liệu và xóa bảng theo thứ tự nào?</summary>

Tạo và thêm dữ liệu vào `department` trước rồi mới tới `instructor`. Khi xóa thì ngược lại: xóa `instructor` trước, xóa `department` trước sẽ bị `ERROR 3730`.

</details>

<details>
<summary><b>Câu 17:</b> Viết lệnh thêm cột <code>phone VARCHAR(15)</code> vào <code>instructor</code> rồi xóa nó. Khi vừa thêm, các dòng cũ có giá trị gì?</summary>

`ALTER TABLE instructor ADD phone VARCHAR(15);` và `ALTER TABLE instructor DROP phone;`. Khi vừa thêm, mọi dòng cũ nhận `NULL` ở cột `phone`.

</details>

<details>
<summary><b>Câu 18:</b> <code>DROP TABLE instructor</code> khác <code>DELETE FROM instructor</code> thế nào?</summary>

`DROP TABLE` xóa cả cấu trúc lẫn dữ liệu, bảng không còn tồn tại. `DELETE FROM` chỉ xóa các dòng dữ liệu, bảng vẫn còn để thêm dữ liệu mới.

</details>

### Truy vấn SELECT, FROM, AS

<details>
<summary><b>Câu 19:</b> Cấu trúc cơ bản của câu truy vấn gồm những gì? Thứ tự thực hiện ra sao?</summary>

`SELECT A1, ..., An FROM r1, ..., rm WHERE P`, trong đó `Ai` là thuộc tính, `ri` là bảng, `P` là điều kiện lọc. Thực hiện theo thứ tự `FROM` (lấy bảng) → `WHERE` (lọc dòng) → `SELECT` (chọn cột). Kết quả là một quan hệ (bảng mới), không lưu vào CSDL.

</details>

<details>
<summary><b>Câu 20:</b> <code>SELECT dept_name FROM instructor</code> và <code>SELECT DISTINCT dept_name FROM instructor</code> trả về bao nhiêu dòng với dữ liệu mẫu?</summary>

Câu thứ nhất trả về 13 dòng (mỗi giảng viên một dòng, có trùng) vì SQL cho phép trùng lặp. Câu thứ hai trả về 6 dòng vì `DISTINCT` giữ mỗi khoa một lần.

</details>

<details>
<summary><b>Câu 21:</b> <code>SELECT DISTINCT dept_name, credit FROM course</code> trả về 7 dòng dù chỉ có 6 khoa, vì sao?</summary>

Với nhiều cột, hai dòng chỉ trùng khi giống nhau ở tất cả các cột được chọn. Khoa Khoa học Máy tính có hai môn với số tín chỉ khác nhau (4 và 3) nên tạo ra hai dòng khác nhau.

</details>

<details>
<summary><b>Câu 22:</b> <code>SELECT '437' AS FOO</code> trả về gì? <code>SELECT</code> không có <code>FROM</code> dùng để làm gì?</summary>

Trả về bảng 1 cột tên `FOO`, 1 dòng giá trị `437`. `SELECT` không cần `FROM` dùng để thử nhanh giá trị, phép tính hay hàm, ví dụ `SELECT 10 * 3`, `SELECT NOW()`.

</details>

<details>
<summary><b>Câu 23:</b> <code>SELECT full_name, salary * 12 AS yearly_salary FROM instructor</code> có làm thay đổi dữ liệu trong bảng không?</summary>

Không. Biểu thức trong `SELECT` chỉ ảnh hưởng tới kết quả hiển thị, muốn sửa dữ liệu thật phải dùng `UPDATE`.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao viết <code>WHERE yearly &gt; 370000000</code> với <code>yearly</code> là bí danh đặt trong <code>SELECT</code> lại báo lỗi?</summary>

Vì `WHERE` chạy trước `SELECT`, lúc lọc dòng thì bí danh `yearly` chưa tồn tại, MySQL báo `ERROR 1054: Unknown column 'yearly' in 'where clause'`. Phải viết lại biểu thức: `WHERE salary * 12 > 370000000`.

</details>

<details>
<summary><b>Câu 25:</b> <code>instructor</code> có 13 dòng, <code>teaches</code> có 12 dòng. <code>SELECT * FROM instructor, teaches</code> trả về bao nhiêu dòng? Vì sao không nên dùng trực tiếp?</summary>

13 × 12 = 156 dòng (tích Đề-các). Không nên dùng trực tiếp vì phần lớn các dòng ghép giảng viên với phân công của người khác, không có ý nghĩa. Phải thêm điều kiện nối `WHERE instructor.id = teaches.instructor_id`, khi đó còn 12 dòng.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao kết quả của truy vấn "giảng viên đã dạy ít nhất 1 lớp" không có Hoàng Ngọc Em, còn Nguyễn Văn An lại xuất hiện hai lần?</summary>

Hoàng Ngọc Em không có dòng nào trong `teaches` nên không ghép được cặp nào thỏa điều kiện nối. Nguyễn Văn An có hai dòng trong `teaches` (dạy hai môn) nên ghép được hai cặp. Muốn mỗi người một dòng thì `SELECT DISTINCT full_name`.

</details>

<details>
<summary><b>Câu 27:</b> Nối ba bảng <code>instructor</code>, <code>teaches</code>, <code>course</code> cần bao nhiêu điều kiện nối? Viết các điều kiện đó.</summary>

Cần ít nhất 2 điều kiện nối (n - 1 với n = 3): `instructor.id = teaches.instructor_id` và `course.id = teaches.course_id`.

</details>

<details>
<summary><b>Câu 28:</b> <code>SELECT dept_name FROM instructor, course</code> báo lỗi gì, sửa thế nào?</summary>

Báo `ERROR 1052: Column 'dept_name' in field list is ambiguous` vì cả hai bảng đều có cột `dept_name`. Sửa bằng cách ghi tên bảng: `SELECT instructor.dept_name ...` hoặc dùng bí danh.

</details>

<details>
<summary><b>Câu 29:</b> Viết truy vấn liệt kê các cặp sinh viên cùng thành phố, mỗi cặp một lần. Vì sao dùng <code>&lt;</code> mà không dùng <code>&lt;&gt;</code>?</summary>

```sql
SELECT A.student_code, B.student_code
FROM students AS A, students AS B
WHERE A.student_code < B.student_code
  AND A.city = B.city;
```

Dùng `<` để loại cặp một sinh viên với chính mình và cặp lặp ngược. Dùng `<>` thì mỗi cặp xuất hiện hai lần, ví dụ cả `(SV01, SV03)` và `(SV03, SV01)`.

</details>

<details>
<summary><b>Câu 30:</b> Hai cách viết <code>INSERT INTO</code> khác nhau thế nào? Nên dùng cách nào?</summary>

Cách có tên cột chỉ cần truyền giá trị cho các cột đã liệt kê, theo thứ tự đã liệt kê, cột còn lại nhận giá trị mặc định, tự tăng hoặc `NULL`. Cách không tên cột phải truyền đủ mọi cột theo đúng thứ tự trong bảng, thiếu thì báo `ERROR 1136`. Nên dùng cách có tên cột vì không phụ thuộc thứ tự cột và vẫn chạy đúng khi bảng được thêm cột.

</details>

---

|   | [Về đầu trang](#bài-1-làm-quen-với-sql-sql-fundamentals) | [Bài 2: Thao tác và lọc dữ liệu »](./02-data-manipulation.md) |
| :--- | :---: | ---: |
