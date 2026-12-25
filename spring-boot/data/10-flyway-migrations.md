# Bài 10: Quản lý cấu trúc database với Flyway (Database Migrations)

> **Spring Boot · Data · Bài 10/12**
>
> Khi học, bạn để Hibernate tự tạo bảng. Trên máy chủ thật có dữ liệu của khách, điều đó giống như để thợ xây tự ý đập tường khi nhà đang có người ở. **Flyway** biến mỗi thay đổi cấu trúc thành một file SQL được đánh số, chạy đúng một lần, đúng thứ tự, trên mọi máy. Database của bạn có lịch sử, y như code có Git.

**Sau bài này bạn sẽ nắm được:**

- [x] Viết và chạy migration đầu tiên
- [x] Đọc bảng lịch sử `flyway_schema_history`
- [x] Biết vì sao **không bao giờ** sửa file đã chạy
- [x] Đổi cấu trúc mà ứng dụng vẫn chạy, không phải tắt máy chủ
- [x] Đưa Flyway vào dự án đã có sẵn database

**Bản đồ bài học:**

```mermaid
mindmap
  root((Flyway))
    Vì sao
      ddl auto nguy hiểm
      Lịch sử như Git
    Cách viết
      V1 mô tả
      Chạy một lần
      Checksum
    Quy tắc
      Không sửa file cũ
      Một việc một file
      Mở rộng rồi thu hẹp
    Tình huống
      Dự án có sẵn
      Migration hỏng
      Dữ liệu mẫu
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Làm theo mục 1 trên máy, rồi mở bảng `flyway_schema_history` ra xem. Hiểu bảng đó là hiểu Flyway.
> 2. Khi dạy, **cố tình** sửa một file đã chạy cho lớp thấy lỗi checksum. Đây là lỗi ai cũng gặp trong tuần đầu.
> 3. Trước khi viết `DROP` hay `RENAME`, hãy hỏi: "Bản code **cũ** vẫn đang chạy thì có hỏng không?"

> [!NOTE]
> **Kiến thức cần có trước:** [Spring Data JPA căn bản, mục ddl-auto](../basics/06-spring-data-jpa.md#11-ddl-auto-và-flyway), [CREATE TABLE và ràng buộc](../../database/sql/01-fundamentals.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 1 phần căn bản](../basics/01-overview.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cần `spring-boot-starter-flyway`, `flyway-mysql` và `mysql-connector-j`.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Flyway 12.11 chạy thật với **MySQL 8**.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Migration đầu tiên](#1-migration-đầu-tiên)
2. [Đừng sửa file đã chạy](#2-đừng-sửa-file-đã-chạy)
3. [Khi migration hỏng giữa chừng](#3-khi-migration-hỏng-giữa-chừng)
4. [Đổi cấu trúc khi hệ thống đang chạy](#4-đổi-cấu-trúc-khi-hệ-thống-đang-chạy)
5. [Đưa Flyway vào dự án có sẵn](#5-đưa-flyway-vào-dự-án-có-sẵn)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp](#8-ví-dụ-tổng-hợp)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Chung cư có năm tòa nhà xây giống hệt nhau. Mỗi khi cần sửa gì, ban quản lý viết một **tờ lệnh đánh số**: "Lệnh 1: xây phòng bảo vệ", "Lệnh 2: thêm cửa sau", "Lệnh 3: sơn hành lang".

Ở mỗi tòa có một **cuốn sổ nhật ký** treo cạnh cửa. Đội thợ tới, mở sổ: tòa này đã làm tới lệnh 2. Họ làm lệnh 3, rồi ký tên, ghi ngày. Tòa khác mới làm lệnh 1 thì họ làm 2 rồi 3. Cuối cùng năm tòa **giống hệt nhau**.

Một hôm có người lén **sửa lại nội dung lệnh 2** trong tập hồ sơ: đổi cửa sau thành cửa sổ. Đội thợ tới tòa A, thấy sổ ghi "đã làm lệnh 2" nhưng nội dung không khớp với bản họ đang cầm. Họ **dừng lại, không làm gì cả**: "Có người sửa hồ sơ. Tôi không biết tòa này thật ra đang có cái gì".

Muốn đổi cửa thành cửa sổ? Viết **lệnh số 4**. Không ai sửa lệnh cũ.

![Tập lệnh đánh số và cuốn sổ nhật ký treo ở mỗi tòa nhà](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/10-story.png)

Đối chiếu sang Flyway:

- Tờ lệnh là file **`V1__create_courses.sql`**.
- Sổ nhật ký là bảng **`flyway_schema_history`**, mỗi database một bảng.
- Dấu vân tay để phát hiện sửa lén là **checksum**.
- Năm tòa nhà là máy bạn, máy đồng nghiệp, máy test, máy chủ thật.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Migration** | Một thay đổi cấu trúc database, viết thành file | Một tờ lệnh |
| **Schema** | Cấu trúc: các bảng, cột, index | Bản vẽ tòa nhà |
| **Checksum** | Con số tính từ nội dung file, sửa một chữ là đổi | Dấu vân tay của tờ lệnh |
| **Baseline** | Mốc bắt đầu cho database đã có sẵn | "Từ nay tính là đã làm tới lệnh 1" |
| **Expand and contract** | Thêm cái mới trước, bỏ cái cũ sau | Xây cầu mới xong mới tháo cầu cũ |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Viết migration, hiểu lịch sử, biết quy tắc không sửa file cũ |
| **Lần hai** | 4, 5 | Đổi cấu trúc khi hệ thống đang chạy, đưa vào dự án có sẵn |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi về rollback, chạy nhiều máy chủ, Liquibase |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Migration đầu tiên

### 1.1. Hai dòng cấu hình

```properties
spring.jpa.hibernate.ddl-auto=validate
```

`validate`: Hibernate chỉ **kiểm tra** entity có khớp bảng không, không tự ý sửa gì. Việc sửa là của Flyway.

### 1.2. Viết file

Đặt trong `src/main/resources/db/migration`. Tên file có quy tắc chặt:

```text
V1__create_courses.sql
│ │  └── mô tả, dùng dấu gạch dưới thay khoảng trắng
│ └───── HAI dấu gạch dưới
└─────── V và số thứ tự
```

```sql
-- db/migration/V1__create_courses.sql
CREATE TABLE courses (
    id    BIGINT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(100) NOT NULL
);
```

```sql
-- db/migration/V2__add_fee_to_courses.sql
ALTER TABLE courses ADD COLUMN fee INT NOT NULL DEFAULT 0;

INSERT INTO courses(title, fee) VALUES ('Toán 9', 500000);
```

```java
// Course.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "courses")
public class Course {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;
    private int fee;
    protected Course() { }
    @Override public String toString() { return title + ": " + fee; }
}
```

```java
// CourseRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface CourseRepository extends JpaRepository<Course, Long> { }
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        System.out.println(SpringApplication.run(DemoApplication.class, args).getBean(CourseRepository.class).findAll());
    }
}
```

Chạy lần đầu, các dòng log của Flyway (đã bỏ bớt phần ngày giờ):

**Kết quả:**

```text
 INFO o.f.c.i.s.JdbcTableSchemaHistory : Schema history table `demo`.`flyway_schema_history` does not exist yet
 INFO o.f.core.internal.command.DbValidate : Successfully validated 2 migrations (execution time 00:00.022s)
 INFO o.f.c.i.s.JdbcTableSchemaHistory : Creating Schema History table `demo`.`flyway_schema_history` ...
 INFO o.f.core.internal.command.DbMigrate : Current version of schema `demo`: << Empty Schema >>
 INFO o.f.core.internal.command.DbMigrate : Migrating schema `demo` to version "1 - create courses"
 INFO o.f.core.internal.command.DbMigrate : Migrating schema `demo` to version "2 - add fee to courses"
 INFO o.f.core.internal.command.DbMigrate : Successfully applied 2 migrations to schema `demo`, now at version v2 (execution time 00:00.053s)
[Toán 9: 500000]
```

Chạy **lần thứ hai**, không đổi gì:

**Kết quả:**

```text
 INFO o.f.core.internal.command.DbValidate : Successfully validated 2 migrations (execution time 00:00.051s)
 INFO o.f.core.internal.command.DbMigrate : Current version of schema `demo`: 2
 INFO o.f.core.internal.command.DbMigrate : Schema `demo` is up to date. No migration necessary.
[Toán 9: 500000]
```

Lần hai không làm gì cả: `Schema is up to date`. Đây là điều cốt lõi: **chạy bao nhiêu lần cũng được**, mỗi file chỉ có tác dụng một lần.

### 1.3. Cuốn sổ nhật ký

```sql
SELECT installed_rank, version, description, checksum, success FROM flyway_schema_history
```

```text
+----------------+---------+--------------------+-------------+---------+
| installed_rank | version | description        | checksum    | success |
+----------------+---------+--------------------+-------------+---------+
|              1 |       1 | create courses     |  1667228988 |       1 |
|              2 |       2 | add fee to courses | -1601518810 |       1 |
+----------------+---------+--------------------+-------------+---------+
```

Mỗi dòng là một migration đã chạy: số thứ tự, mô tả, checksum, thành công hay không. Flyway đọc bảng này để biết phải chạy tiếp từ đâu.

```mermaid
flowchart LR
    A[Ứng dụng khởi động] --> B[Flyway đọc các file V...]
    B --> C[So với flyway_schema_history]
    C -->|file cũ khớp checksum| D[Chạy các file mới theo số]
    C -->|file cũ bị sửa| E[Dừng, ứng dụng không khởi động]
    D --> F[Hibernate validate]
    F --> G[Sẵn sàng]
```

---

## 2. Đừng sửa file đã chạy

Thử sửa `V2`: đổi học phí từ 500 000 thành 600 000, rồi chạy lại trên cùng database:

```sql
-- db/migration/V2__add_fee_to_courses.sql (đã bị sửa)
ALTER TABLE courses ADD COLUMN fee INT NOT NULL DEFAULT 0;

INSERT INTO courses(title, fee) VALUES ('Toán 9', 600000);
```

**Ứng dụng không khởi động được:**

```text
org.flywaydb.core.api.exception.FlywayValidateException: Validate failed: Migrations have failed validation
Migration checksum mismatch for migration version 2
-> Applied to database : -1601518810
-> Resolved locally    : 772129989
Either revert the changes to the migration, or run repair to update the schema history.
```

Đọc kỹ: `Migration checksum mismatch for migration version 2`. Flyway cầm dấu vân tay cũ trong sổ, so với file hiện tại, thấy khác. Nó **từ chối đoán** và dừng lại.

**Cách sửa đúng:** trả `V2` về như cũ, viết file mới:

```sql
-- V3__change_math_fee.sql
UPDATE courses SET fee = 600000 WHERE title = 'Toán 9';
```

> [!IMPORTANT]
> Quy tắc: file nào đã **đẩy lên nhánh chung** thì coi như đã đóng dấu. Còn đang thử một mình trên máy, chưa ai chạy, thì được sửa, sau khi xóa database làm lại từ đầu.

---

## 3. Khi migration hỏng giữa chừng

MySQL **không** hoàn lại được `CREATE TABLE` hay `ALTER TABLE` (mỗi câu tự commit). File có ba câu, câu thứ hai sai thì câu thứ nhất vẫn nằm đó:

```sql
-- db/migration/V1__two_things.sql
CREATE TABLE rooms (id BIGINT PRIMARY KEY);
CREATE TABLE seats (id BIGINT PRIMARY KEY, room_id BIGINT, FOREIGN KEY (room_id) REFERENCES phong(id));
```

**Ứng dụng không khởi động được:**

```text
org.flywaydb.core.internal.exception.FlywayMigrateException: Failed to execute script V1__two_things.sql
-------------------------------------------
SQL State  : HY000
Error Code : 1824
Message    : Failed to open the referenced table 'phong'
Location   : db/migration/V1__two_things.sql (target/classes/db/migration/V1__two_things.sql)
Line       : 2
```

Lần chạy sau, Flyway thấy trong sổ có một dòng **thất bại** và không chịu đi tiếp. Phải dọn tay: xóa bảng `rooms` đã lỡ tạo, sửa file, chạy lệnh `flyway repair` để gỡ dòng thất bại khỏi sổ.

**Cách phòng tránh**: mỗi file chỉ làm **một việc**. Hỏng thì biết chính xác hỏng ở đâu, và không có trạng thái nửa vời.

---

## 4. Đổi cấu trúc khi hệ thống đang chạy

### 4.1. Vấn đề

Triển khai bản mới, trong vài phút **cả bản cũ lẫn bản mới cùng chạy**. Bạn đổi tên cột `name` thành `full_name`. Vừa chạy migration xong, bản cũ vẫn đang gửi `SELECT name ...` và hỏng ngay.

### 4.2. Mở rộng rồi thu hẹp

![Bốn bước: thêm cột mới, ghi cả hai, chuyển sang đọc cột mới, bỏ cột cũ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/10-expand-contract.png)

Giống thay cây cầu mà xe vẫn chạy: xây cầu mới bên cạnh, cho xe chuyển sang, rồi mới tháo cầu cũ.

| Lần triển khai | Migration | Code |
| :--- | :--- | :--- |
| 1. Mở rộng | Thêm cột `full_name` (cho phép `NULL`), chép dữ liệu cũ sang | Ghi vào **cả hai** cột, vẫn đọc cột cũ |
| 2. Chuyển | Chép nốt phần còn sót, thêm `NOT NULL` | Đọc cột mới |
| 3. Thu hẹp | Xóa cột `name` | Không còn nhắc tới cột cũ |

Chậm hơn, nhưng ở mọi thời điểm cả hai bản code đều chạy được, và lúc nào cũng quay lại bản trước được.

### 4.3. Thay đổi nào an toàn?

| Thay đổi | An toàn với bản code cũ? |
| :--- | :--- |
| Thêm bảng mới | Có |
| Thêm cột cho phép `NULL` hoặc có `DEFAULT` | Có |
| Thêm index | Có, nhưng bảng lớn có thể chậm trong lúc tạo |
| Thêm cột `NOT NULL` không có `DEFAULT` | **Không**: bản cũ chèn thiếu cột sẽ lỗi |
| Đổi tên, xóa cột | **Không** |
| Thu hẹp kiểu dữ liệu | **Không**, và có thể mất dữ liệu |

---

## 5. Đưa Flyway vào dự án có sẵn

Database đang chạy, đầy bảng, chưa có Flyway. Bật lên thì nó từ chối: "database không trống mà không có sổ nhật ký, tôi không dám đụng". Ba bước:

1. Xuất cấu trúc hiện tại: `mysqldump --no-data shop > V1__baseline.sql`.
2. Thêm cấu hình, để những database **đã có bảng** được coi là đã làm xong `V1`:

```properties
spring.flyway.baseline-on-migrate=true
spring.flyway.baseline-version=1
```

3. Từ nay viết tiếp `V2`, `V3`...

Database mới tinh (máy đồng nghiệp mới vào) thì chạy từ `V1` để tạo đủ bảng. Database cũ thì bắt đầu từ `V2`. Hai bên ra kết quả giống nhau.

```sql
-- db/migration/V1__baseline.sql
CREATE TABLE customers (id BIGINT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(100));
```

```sql
-- db/migration/V2__add_phone.sql
ALTER TABLE customers ADD COLUMN phone VARCHAR(20);
```

Thử trên một database đã có sẵn bảng `customers`:

```sql
SELECT version, description, type FROM flyway_schema_history
```

```text
+---------+-----------------------+----------+
| version | description           | type     |
+---------+-----------------------+----------+
|       1 | << Flyway Baseline >> | BASELINE |
|       2 | add phone             | SQL      |
+---------+-----------------------+----------+
```

```sql
SELECT * FROM customers
```

```text
+----+----------+-------+
| id | name     | phone |
+----+----------+-------+
|  1 | khách cũ |  NULL |
+----+----------+-------+
```

`V1` không chạy (nếu chạy đã lỗi vì bảng có rồi), khách cũ còn nguyên, và có thêm cột `phone`.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Có quay lui được không?

Bản miễn phí của Flyway không có lệnh quay lui. Trong thực tế người ta cũng ít dùng, vì **dữ liệu đã xóa thì không câu SQL nào lấy lại được**. Muốn lùi thì viết migration mới sửa lại. Lưới an toàn thật sự là **bản sao lưu** trước khi triển khai.

### 6.2. Nhiều máy chủ khởi động cùng lúc thì sao?

Flyway khóa bảng lịch sử. Máy đầu tiên làm, các máy khác đợi, rồi thấy đã xong nên bỏ qua. Bạn không phải lo.

### 6.3. Hai người cùng viết `V7`

Hai nhánh Git cùng có `V7__...`, gộp lại thì Flyway báo `Found more than one migration with version 7`. Cách tránh phổ biến: đánh số theo thời gian, `V20261226_1030__add_phone.sql`.

### 6.4. Dữ liệu mẫu đặt ở đâu?

Đừng để chung với migration thật. Tạo thư mục riêng và chỉ bật ở máy mình:

```properties
# application-dev.properties
spring.flyway.locations=classpath:db/migration,classpath:db/dev
```

### 6.5. File `R__`

Bắt đầu bằng `R__` là migration **lặp lại**: chạy lại mỗi khi nội dung đổi. Hợp với `VIEW` và thủ tục lưu sẵn, những thứ thay cả cục được.

### 6.6. Flyway hay Liquibase?

Cùng mục đích. Flyway viết SQL thuần, dễ bắt đầu. Liquibase mô tả thay đổi bằng XML hoặc YAML, chạy được trên nhiều loại database và có quay lui, đổi lại phải học cú pháp riêng. Chọn một trong hai, đừng dùng cả hai.

### 6.7. `ddl-auto` nên để gì?

| Nơi | Giá trị |
| :--- | :--- |
| Thử nghiệm học tập | `create`, `create-drop`, `update` |
| Dự án có Flyway | **`validate`** |
| Máy chủ thật | `validate` hoặc `none`, **không bao giờ** `update` hay `create` |

`update` nguy hiểm vì nó chỉ thêm, không bao giờ xóa hay đổi tên. Sau một năm, không ai biết cột nào còn dùng.

---

## 7. Đoán kết quả

### 7.1. File nào chạy?

Bảng lịch sử đã có version 1, 2, 5. Thư mục có `V1`, `V2`, `V3`, `V5`, `V6`.

<details>
<summary><b>Xem đáp án</b></summary>

Ứng dụng **không khởi động**. `V3` mới xuất hiện mà nhỏ hơn 5, Flyway coi là bất thường: `Detected resolved migration not applied to database: 3`. Thường do gộp nhánh. Cách sửa: đổi tên thành `V7`. Tham số `out-of-order=true` cho phép chạy chen vào, nhưng khi đó các database có thể khác thứ tự nhau.

</details>

### 7.2. Vì sao lỗi?

Entity có `private String phone;`, chưa viết migration. `ddl-auto=validate`.

<details>
<summary><b>Xem đáp án</b></summary>

`Schema validation: missing column [phone] in table [customers]`. Ứng dụng dừng ngay lúc khởi động. Rất tốt: bạn biết mình quên migration trước khi khách biết.

</details>

---

## 8. Ví dụ tổng hợp

Trung tâm muốn tách `full_name` thành `last_name` và `first_name`, dữ liệu đang chạy. Bộ ba migration đủ các bước của mục 4:

```sql
-- db/migration/V1__create_students.sql
CREATE TABLE students (
    id        BIGINT PRIMARY KEY AUTO_INCREMENT,
    full_name VARCHAR(100) NOT NULL
);
INSERT INTO students(full_name) VALUES ('Nguyễn Văn An'), ('Trần Chi'), ('Lan');
```

```sql
-- db/migration/V2__add_split_names.sql
-- Mở rộng: cột mới cho phép NULL để bản code cũ vẫn chèn được
ALTER TABLE students
    ADD COLUMN last_name  VARCHAR(50) NULL,
    ADD COLUMN first_name VARCHAR(50) NULL;
```

```sql
-- db/migration/V3__copy_names.sql
-- Tên tiếng Việt: chữ cuối là tên, phần còn lại là họ và tên đệm
UPDATE students
SET first_name = SUBSTRING_INDEX(full_name, ' ', -1),
    last_name  = TRIM(SUBSTRING(full_name, 1, CHAR_LENGTH(full_name) - CHAR_LENGTH(SUBSTRING_INDEX(full_name, ' ', -1))))
WHERE first_name IS NULL;
```

```sql
SELECT * FROM students
```

```text
+----+---------------+------------+------------+
| id | full_name     | last_name  | first_name |
+----+---------------+------------+------------+
|  1 | Nguyễn Văn An | Nguyễn Văn | An         |
|  2 | Trần Chi      | Trần       | Chi        |
|  3 | Lan           |            | Lan        |
+----+---------------+------------+------------+
```

```sql
SELECT version, description, success FROM flyway_schema_history
```

```text
+---------+-----------------+---------+
| version | description     | success |
+---------+-----------------+---------+
|       1 | create students |       1 |
|       2 | add split names |       1 |
|       3 | copy names      |       1 |
+---------+-----------------+---------+
```

Cột `full_name` **chưa** bị xóa. Khi bản code mới đã chạy ổn vài ngày, bạn mới viết `V4__drop_full_name.sql`. Câu `UPDATE` có `WHERE first_name IS NULL` nên chạy lại cũng không hỏng.

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| File không được chạy, không báo gì | Sai tên: chỉ một dấu `_`, hoặc chữ `v` thường | `V3__ten.sql`, hai dấu gạch dưới |
| `Migration checksum mismatch` | Sửa file đã chạy | Trả lại như cũ, viết file mới |
| `Detected failed migration to version 4` | Lần trước hỏng giữa chừng | Dọn tay, rồi `flyway repair` |
| `Found non-empty schema(s) ... but no schema history table` | Dự án có sẵn database | `baseline-on-migrate=true` |
| `Found more than one migration with version 7` | Hai nhánh cùng số | Đổi số, hoặc đánh số theo thời gian |
| `Unsupported Database: MySQL 8.0` | Thiếu `flyway-mysql` | Thêm thư viện |
| Bảng tạo xong mà Hibernate vẫn báo thiếu cột | Entity và migration không khớp tên | So từng tên, `unitPrice` ứng với `unit_price` |

---

## 10. Tóm tắt nhanh

- Mỗi thay đổi là một file `V<số>__<mô_tả>.sql`, đặt trong `db/migration`.
- Flyway ghi sổ vào `flyway_schema_history`, mỗi file chạy **đúng một lần**.
- **Không sửa file đã chạy.** Muốn đổi thì viết file mới.
- Mỗi file một việc, vì MySQL không hoàn lại được `ALTER TABLE`.
- Hệ thống đang chạy: **thêm trước, xóa sau**, qua nhiều lần triển khai.
- Dự án có sẵn: `baseline-on-migrate`.
- `ddl-auto=validate` để bắt lỗi thiếu migration.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Tên file nào đúng?

1. `V1_create_users.sql` 2. `V2__add_email.sql` 3. `v3__add_index.sql` 4. `V4__Add phone.sql` 5. `V5.1__fix_typo.sql`

<details>
<summary><b>Xem đáp án</b></summary>

**Đúng**: 2, 4 (có khoảng trắng vẫn chạy nhưng không nên), 5 (số có dấu chấm vẫn hợp lệ). **Sai**: 1 vì chỉ có một dấu gạch dưới. 3 vì chữ `v` thường, bị bỏ qua mà không báo gì.

</details>

### 11.2. Vừa: Thêm cột bắt buộc

Bảng `orders` có 100 000 dòng. Cần thêm `status VARCHAR(20) NOT NULL`, đơn cũ coi như `DONE`, đơn mới mặc định `NEW`. Viết migration an toàn.

<details>
<summary><b>Gợi ý</b></summary>

`DEFAULT` áp dụng cho cả dòng cũ lúc thêm cột. Vậy thêm với mặc định nào trước, rồi đổi mặc định sau?

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
-- V8__add_order_status.sql
ALTER TABLE orders ADD COLUMN status VARCHAR(20) NOT NULL DEFAULT 'DONE';
ALTER TABLE orders ALTER COLUMN status SET DEFAULT 'NEW';
```

Câu đầu điền `DONE` cho mọi dòng cũ ngay khi thêm cột, câu sau đổi mặc định cho dòng mới. Trong khoảnh khắc giữa hai câu, đơn mới của bản code cũ có thể mang `DONE`. Nếu điều đó không chấp nhận được, hãy thêm cột cho phép `NULL`, `UPDATE` theo điều kiện `created_at`, rồi mới `NOT NULL`.

</details>

### 11.3. Khó: Xử lý sự cố

Triển khai `V12` gồm: thêm bảng `coupons`, rồi `ALTER TABLE orders ADD COLUMN coupon_id ...`. Câu thứ hai lỗi vì hết thời gian chờ khóa. Ứng dụng không khởi động lại được. Khách đang chờ. Viết các bước xử lý theo thứ tự.

<details>
<summary><b>Gợi ý</b></summary>

Việc đầu tiên không phải là sửa migration.

</details>

<details>
<summary><b>Lời giải</b></summary>

1. **Cho khách dùng lại trước**: triển khai lại bản cũ. Bản cũ không biết tới `V12`, nhưng Flyway của nó thấy dòng thất bại trong sổ nên có thể vẫn từ chối. Vì vậy cần bước 2.
2. Xem trạng thái thật: `SHOW TABLES LIKE 'coupons'`, `SHOW COLUMNS FROM orders`. Kết quả: `coupons` đã có, `coupon_id` chưa.
3. Dọn nửa đã làm: `DROP TABLE coupons` (bảng mới, chưa có dữ liệu).
4. `flyway repair` để gỡ dòng thất bại.
5. Khởi động bản cũ. Khách dùng được.
6. Bình tĩnh sửa: tách thành `V12__create_coupons.sql` và `V13__add_coupon_to_orders.sql`, chạy vào giờ vắng khách. Bản `V12` cũ chưa từng thành công ở đâu nên được phép sửa.

Bài học: mỗi file một việc, và `ALTER` bảng lớn thì chọn giờ vắng.

</details>

---

## 12. Câu hỏi ôn tập

### Ý tưởng

<details>
<summary><b>Câu 1:</b> Flyway giải quyết vấn đề gì?</summary>

Giữ cấu trúc database ở mọi máy giống nhau, có lịch sử, thay đổi theo thứ tự.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao không dùng <code>ddl-auto=update</code> trên máy chủ thật?</summary>

Nó tự ý sửa bảng, chỉ thêm chứ không xóa hay đổi tên, và không để lại lịch sử.

</details>

<details>
<summary><b>Câu 3:</b> <code>ddl-auto=validate</code> làm gì?</summary>

Chỉ kiểm tra entity có khớp bảng không, lệch thì ứng dụng không khởi động.

</details>

<details>
<summary><b>Câu 4:</b> File migration đặt ở đâu?</summary>

`src/main/resources/db/migration`.

</details>

<details>
<summary><b>Câu 5:</b> Quy tắc đặt tên file?</summary>

`V`, số thứ tự, hai dấu gạch dưới, mô tả: `V2__add_fee.sql`.

</details>

### Cách hoạt động

<details>
<summary><b>Câu 6:</b> Bảng <code>flyway_schema_history</code> chứa gì?</summary>

Mỗi migration đã chạy: phiên bản, mô tả, checksum, thời gian, thành công hay không.

</details>

<details>
<summary><b>Câu 7:</b> Khởi động ứng dụng lần thứ hai thì migration cũ có chạy lại không?</summary>

Không. Flyway thấy đã có trong sổ nên bỏ qua.

</details>

<details>
<summary><b>Câu 8:</b> Checksum dùng để làm gì?</summary>

Phát hiện file đã chạy bị sửa nội dung.

</details>

<details>
<summary><b>Câu 9:</b> Sửa file đã chạy thì chuyện gì xảy ra?</summary>

Báo `Migration checksum mismatch` và ứng dụng không khởi động.

</details>

<details>
<summary><b>Câu 10:</b> Muốn sửa sai trong migration đã chạy thì làm gì?</summary>

Viết một migration mới sửa lại, giữ nguyên file cũ.

</details>

<details>
<summary><b>Câu 11:</b> Khi nào được phép sửa file migration?</summary>

Khi chỉ mình bạn chạy trên máy cá nhân, chưa đưa lên nhánh chung.

</details>

<details>
<summary><b>Câu 12:</b> Flyway chạy trước hay sau Hibernate?</summary>

Trước, để khi Hibernate kiểm tra thì bảng đã đúng.

</details>

### Sự cố

<details>
<summary><b>Câu 13:</b> Vì sao migration hỏng giữa chừng trên MySQL lại phiền?</summary>

`CREATE TABLE`, `ALTER TABLE` tự commit, nên phần đã chạy không hoàn lại được.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao mỗi file chỉ nên làm một việc?</summary>

Hỏng thì không để lại trạng thái nửa vời, dễ biết hỏng ở đâu.

</details>

<details>
<summary><b>Câu 15:</b> <code>flyway repair</code> làm gì?</summary>

Gỡ dòng thất bại khỏi bảng lịch sử và cập nhật checksum. Nó không dọn bảng đã lỡ tạo.

</details>

<details>
<summary><b>Câu 16:</b> Hai nhánh cùng có <code>V7</code> thì sao?</summary>

Lỗi trùng phiên bản. Đổi số, hoặc đánh số theo ngày giờ để khỏi đụng.

</details>

<details>
<summary><b>Câu 17:</b> File <code>V3</code> xuất hiện sau khi <code>V5</code> đã chạy thì sao?</summary>

Mặc định báo lỗi. Nên đổi tên thành số lớn hơn.

</details>

### Hệ thống đang chạy

<details>
<summary><b>Câu 18:</b> Vì sao đổi tên cột trực tiếp lại nguy hiểm khi triển khai?</summary>

Trong lúc triển khai, bản code cũ vẫn chạy và vẫn hỏi tên cột cũ.

</details>

<details>
<summary><b>Câu 19:</b> "Mở rộng rồi thu hẹp" gồm những bước nào?</summary>

Thêm cột mới, ghi cả hai cột, chuyển sang đọc cột mới, rồi mới xóa cột cũ.

</details>

<details>
<summary><b>Câu 20:</b> Thêm cột nào thì an toàn với bản code cũ?</summary>

Cột cho phép `NULL` hoặc có `DEFAULT`.

</details>

<details>
<summary><b>Câu 21:</b> Thêm cột <code>NOT NULL</code> không có <code>DEFAULT</code> gây lỗi gì?</summary>

Bản code cũ chèn dòng mới sẽ bị từ chối vì thiếu giá trị.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao không xóa cột cũ ngay trong cùng lần triển khai?</summary>

Để bản cũ còn chạy được và còn đường quay lại nếu bản mới có lỗi.

</details>

### Dự án có sẵn

<details>
<summary><b>Câu 23:</b> <code>baseline-on-migrate=true</code> để làm gì?</summary>

Coi database đã có bảng là đã hoàn thành phiên bản mốc, rồi chạy tiếp các file sau.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao vẫn cần file <code>V1__baseline.sql</code>?</summary>

Để database mới tinh tạo đủ bảng như database cũ.

</details>

<details>
<summary><b>Câu 25:</b> Lấy cấu trúc hiện tại của MySQL bằng lệnh gì?</summary>

`mysqldump --no-data ten_database`.

</details>

### Chi tiết

<details>
<summary><b>Câu 26:</b> Flyway miễn phí có quay lui được không?</summary>

Không. Viết migration mới để sửa, và luôn có bản sao lưu.

</details>

<details>
<summary><b>Câu 27:</b> Nhiều máy chủ khởi động cùng lúc có chạy migration hai lần không?</summary>

Không. Flyway khóa bảng lịch sử, một máy làm, máy khác đợi.

</details>

<details>
<summary><b>Câu 28:</b> File <code>R__</code> khác <code>V</code> thế nào?</summary>

Chạy lại mỗi khi nội dung thay đổi, hợp với `VIEW`.

</details>

<details>
<summary><b>Câu 29:</b> Dữ liệu mẫu cho máy cá nhân nên để ở đâu?</summary>

Thư mục riêng, bật bằng `spring.flyway.locations` trong profile `dev`.

</details>

<details>
<summary><b>Câu 30:</b> Báo <code>Unsupported Database: MySQL</code> thì thiếu gì?</summary>

Thư viện `flyway-mysql`.

</details>

---

| [« Bài 9: JdbcClient](./09-jdbc-client.md) | [Về đầu trang](#bài-10-quản-lý-cấu-trúc-database-với-flyway-database-migrations) | [Bài 11: Redis »](./11-redis.md) |
| :--- | :---: | ---: |
