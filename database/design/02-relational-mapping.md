# Bài 2: Từ bản vẽ thành bảng (Relational Mapping)

> **Database · Thiết kế · Bài 2/6**
>
> Có sơ đồ ER trong tay, việc tạo bảng gần như là dịch theo công thức. "Gần như", vì có vài ngã rẽ phải tự chọn: khóa chính kiểu gì, khóa ngoại xóa ra sao, loại cha loại con cất thế nào. Chọn xong rồi thì sống với nó nhiều năm.

**Sau bài này bạn sẽ nắm được:**

- [x] Dịch từng loại quan hệ thành bảng và khóa ngoại
- [x] Chọn khóa chính: số tự tăng, UUID hay mã nghiệp vụ
- [x] Chọn hành vi khi xóa: chặn, xóa theo, hay để trống
- [x] Đặt ràng buộc để database tự từ chối dữ liệu sai
- [x] Đặt tên bảng, tên cột nhất quán

**Bản đồ bài học:**

```mermaid
mindmap
  root((Bản vẽ thành bảng))
    Quan hệ
      1 nhiều
      1 một
      Nhiều nhiều
      Tự nối
    Khóa chính
      Tự tăng
      UUID
      Mã nghiệp vụ
    Khóa ngoại
      RESTRICT
      CASCADE
      SET NULL
    Luật
      NOT NULL
      UNIQUE
      CHECK
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. In sơ đồ của [bài 1](./01-entity-relationship-model.md) để bên cạnh. Với mỗi đường nối, hỏi: "khóa ngoại nằm ở bảng nào?".
> 2. Tạo xong, **cố tình** thêm dữ liệu sai. Database nhận là bạn còn thiếu một ràng buộc.
> 3. Khi dạy, cho lớp thi xem ai "phá" được bảng của nhóm khác bằng một câu `INSERT` vô lý.

> [!NOTE]
> **Kiến thức cần có trước:** [Mô hình ER](./01-entity-relationship-model.md), [ràng buộc trên bảng](../sql/02-data-manipulation.md#2-bổ-sung-về-ràng-buộc-trên-bảng).
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Công thức dịch](#1-công-thức-dịch)
2. [Từng loại quan hệ](#2-từng-loại-quan-hệ)
3. [Chọn khóa chính](#3-chọn-khóa-chính)
4. [Xóa thì sao?](#4-xóa-thì-sao)
5. [Ràng buộc: hàng rào cuối cùng](#5-ràng-buộc-hàng-rào-cuối-cùng)
6. [Loại cha, loại con](#6-loại-cha-loại-con)
7. [Đặt tên, và những chi tiết hay bị hỏi](#7-đặt-tên-và-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Trường cấp hai nọ có một tủ hồ sơ. Mỗi học sinh một bìa. Trong bìa của An có tờ giấy ghi: "Mẹ: xem hồ sơ phụ huynh **số 17**". Không chép số điện thoại của mẹ vào đây, chỉ ghi **số hồ sơ**. Em gái An cũng ghi "số 17". Mẹ đổi số điện thoại, sửa đúng một chỗ.

Năm nào đó, cô văn thư dọn tủ, thấy hồ sơ 17 cũ kỹ nên vứt đi. Bìa của An và em gái vẫn ghi "xem số 17". Trường cần gọi gấp cho mẹ An. Lật tới số 17: **trống**.

Từ đó có thêm quy định: trước khi vứt một hồ sơ phụ huynh, phải xem còn **ai trỏ tới nó** không. Còn thì không cho vứt.

Về các câu lạc bộ: một bạn tham gia nhiều câu lạc bộ, một câu lạc bộ có nhiều bạn. Ghi vào bìa học sinh thì hết chỗ, ghi vào bìa câu lạc bộ cũng hết chỗ. Cô văn thư lập **một cuốn sổ riêng**, mỗi dòng: *học sinh số mấy, câu lạc bộ số mấy, tham gia từ ngày nào*. Hết chuyện.

![Bìa hồ sơ ghi số 17, hồ sơ 17 bị vứt, và cuốn sổ câu lạc bộ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-design/02-story.png)

Đối chiếu sang database:

- "Xem số 17" là **khóa ngoại**. Số hồ sơ là **khóa chính**.
- Trỏ tới chỗ trống là dữ liệu **mồ côi**. Quy định không cho vứt là `ON DELETE RESTRICT`.
- Cuốn sổ câu lạc bộ là **bảng trung gian** cho quan hệ nhiều nhiều.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Primary key (khóa chính)** | Cột phân biệt từng dòng | Số hồ sơ |
| **Foreign key (khóa ngoại)** | Cột trỏ tới khóa chính của bảng khác | "Xem hồ sơ số 17" |
| **Surrogate key** | Khóa do hệ thống tự cấp, không có nghĩa | Số thứ tự hồ sơ |
| **Natural key** | Khóa lấy từ dữ liệu thật | Số căn cước |
| **Junction table (bảng trung gian)** | Bảng nối hai bên của quan hệ nhiều nhiều | Sổ câu lạc bộ |
| **Orphan (mồ côi)** | Dòng trỏ tới thứ không còn tồn tại | Bìa ghi số 17 mà hồ sơ 17 đã mất |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4 | Dịch sơ đồ thành bảng đúng cách |
| **Lần hai** | 3, 5 | Chọn khóa chính, đặt ràng buộc |
| **Khi ôn phỏng vấn** | 6, 7 | Loại cha loại con, đặt tên, câu hỏi phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Công thức dịch

| Trên sơ đồ | Thành |
| :--- | :--- |
| Thực thể | Một bảng |
| Thuộc tính | Một cột |
| **1:N** | Khóa ngoại nằm ở **bên nhiều** |
| **1:1** | Khóa ngoại kèm `UNIQUE`, đặt ở bên **phụ thuộc** |
| **N:N** | Bảng trung gian, hai khóa ngoại |
| Tối thiểu 1 | Khóa ngoại `NOT NULL` |
| Tối thiểu 0 | Khóa ngoại cho phép `NULL` |

**Vì sao khóa ngoại nằm ở bên nhiều?** Một lớp thuộc **một** khóa học, nên dòng của lớp chứa vừa đúng một số. Ngược lại, khóa học có hai mươi lớp thì cần hai mươi cột.

Trung tâm Sao Mai từ sơ đồ bài trước:

```sql
CREATE TABLE courses (
    id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(100) NOT NULL,
    fee INT NOT NULL,
    CONSTRAINT uq_courses_title UNIQUE (title),
    CONSTRAINT chk_courses_fee CHECK (fee >= 0)
);

CREATE TABLE teachers (
    id INT PRIMARY KEY AUTO_INCREMENT,
    full_name VARCHAR(100) NOT NULL
);

CREATE TABLE classes (
    id INT PRIMARY KEY AUTO_INCREMENT,
    course_id INT NOT NULL,                                   -- bắt buộc thuộc một khóa
    teacher_id INT NULL,                                      -- mới mở thì chưa có giáo viên
    start_date DATE NOT NULL,
    capacity INT NOT NULL,
    CONSTRAINT fk_classes_course FOREIGN KEY (course_id) REFERENCES courses (id),
    CONSTRAINT fk_classes_teacher FOREIGN KEY (teacher_id) REFERENCES teachers (id) ON DELETE SET NULL,
    CONSTRAINT chk_classes_capacity CHECK (capacity BETWEEN 1 AND 50)
);

CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    full_name VARCHAR(100) NOT NULL,
    birthday DATE NOT NULL
);

CREATE TABLE enrollments (                                    -- nhiều nhiều, có thông tin riêng
    id INT PRIMARY KEY AUTO_INCREMENT,
    student_id INT NOT NULL,
    class_id INT NOT NULL,
    fee_paid INT NOT NULL,
    score DECIMAL(4, 2) NULL,
    enrolled_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT uq_enrollments UNIQUE (student_id, class_id),  -- một bạn không đăng ký một lớp hai lần
    CONSTRAINT fk_enrollments_student FOREIGN KEY (student_id) REFERENCES students (id),
    CONSTRAINT fk_enrollments_class FOREIGN KEY (class_id) REFERENCES classes (id),
    CONSTRAINT chk_enrollments_score CHECK (score BETWEEN 0 AND 10)
);
```

![Khóa ngoại nằm ở bên nhiều, nhiều nhiều thì có bảng ở giữa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-design/02-mapping.png)

---

## 2. Từng loại quan hệ

### 2.1. Một một

Hồ sơ sức khỏe chỉ một số học viên có. Dùng **chung khóa chính**, khỏi cần thêm cột:

```sql
CREATE TABLE health_records (
    student_id INT PRIMARY KEY,                               -- vừa là khóa chính, vừa là khóa ngoại
    allergy VARCHAR(200) NOT NULL,
    CONSTRAINT fk_health_student FOREIGN KEY (student_id) REFERENCES students (id) ON DELETE CASCADE
);
```

Khóa chính không trùng, nên mỗi học viên tối đa một hồ sơ. Luật 1:1 được giữ mà không cần viết thêm gì.

### 2.2. Nhiều nhiều không có thông tin riêng

Lớp và phòng học có thể dùng. Bảng trung gian chỉ cần hai cột, và cặp đó làm khóa chính:

```sql
CREATE TABLE rooms (id INT PRIMARY KEY AUTO_INCREMENT, name VARCHAR(20) NOT NULL UNIQUE);

CREATE TABLE class_rooms (
    class_id INT NOT NULL,
    room_id INT NOT NULL,
    PRIMARY KEY (class_id, room_id),
    KEY idx_class_rooms_room (room_id),                       -- để hỏi ngược "phòng này có lớp nào"
    CONSTRAINT fk_cr_class FOREIGN KEY (class_id) REFERENCES classes (id) ON DELETE CASCADE,
    CONSTRAINT fk_cr_room FOREIGN KEY (room_id) REFERENCES rooms (id)
);
```

Khi bảng trung gian có thông tin riêng và **được bảng khác trỏ tới** (như `enrollments` sẽ có bảng thanh toán trỏ vào), cho nó một `id` riêng và giữ `UNIQUE` cho cặp kia.

> [!WARNING]
> **Quên `UNIQUE` trên cặp khóa ngoại** là lỗi phổ biến nhất của bảng trung gian. Người dùng bấm nút hai lần, một học viên có hai dòng đăng ký, thu tiền hai lần.

### 2.3. Tự nối

`manager_id INT NULL REFERENCES staff (id)`. Phải cho phép `NULL`, vì người đứng đầu không có ai ở trên.

---

## 3. Chọn khóa chính

| | Số tự tăng | UUID | Mã nghiệp vụ |
| :--- | :--- | :--- | :--- |
| Ví dụ | `1, 2, 3` | `f47ac10b-58cc...` | Số căn cước, mã sách ISBN |
| Kích thước | 4 hoặc 8 byte | 16 byte | Tùy |
| Đoán được số khác | **Có**: thấy `/orders/1001` là biết còn 1002 | Không | Có thể |
| Tạo được ngoài database | Không | Có | Có |
| Tốc độ ghi | Tốt nhất, luôn thêm vào cuối | Kém nếu ngẫu nhiên ([lý do](../sql/07-indexes.md#34-khóa-tăng-dần-và-khóa-ngẫu-nhiên)). UUID phiên bản 7 tăng dần thì ổn | Tùy |
| Đổi được không | Không ai cần đổi | Không ai cần đổi | **Có lúc phải đổi**, và đó là vấn đề |

**Đừng lấy dữ liệu thật làm khóa chính.** Số căn cước đổi từ 9 số sang 12 số. Email thì người ta thay. Số điện thoại bị thu hồi rồi cấp cho người khác. Khóa chính mà đổi thì mọi bảng trỏ tới phải đổi theo.

**Công thức an toàn:** `id BIGINT AUTO_INCREMENT` làm khóa chính bên trong, và một cột `code` có `UNIQUE` cho người dùng nhìn thấy. Dữ liệu thật vẫn giữ luật bằng `UNIQUE`.

---

## 4. Xóa thì sao?

```sql
INSERT INTO courses (title, fee) VALUES ('Toán 9', 800);
INSERT INTO teachers (full_name) VALUES ('Hoa');
INSERT INTO classes (course_id, teacher_id, start_date, capacity) VALUES (1, 1, '2026-07-01', 20);
INSERT INTO students (full_name, birthday) VALUES ('An', '2011-03-05');
INSERT INTO health_records VALUES (1, 'dị ứng tôm');
INSERT INTO rooms (name) VALUES ('P1');
INSERT INTO class_rooms VALUES (1, 1);
```

Ba lựa chọn, thử cả ba:

```sql
DELETE FROM courses WHERE id = 1;
```

**Lỗi:**

```text
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`design_demo`.`classes`, CONSTRAINT `fk_classes_course` FOREIGN KEY (`course_id`) REFERENCES `courses` (`id`))
```

```sql
DELETE FROM teachers WHERE id = 1;
SELECT id, course_id, teacher_id FROM classes;

DELETE FROM students WHERE id = 1;
SELECT COUNT(*) AS health_records_left FROM health_records;
```

**Kết quả:**

```text
Query OK, 1 row affected

+----+-----------+------------+
| id | course_id | teacher_id |
+----+-----------+------------+
|  1 |         1 |       NULL |
+----+-----------+------------+
1 row in set

Query OK, 1 row affected

+---------------------+
| health_records_left |
+---------------------+
|                   0 |
+---------------------+
1 row in set
```

| Viết | Khi xóa dòng cha | Dùng khi |
| :--- | :--- | :--- |
| `RESTRICT` (mặc định) | **Chặn** | Hầu hết trường hợp. Có lớp thì không xóa khóa học |
| `CASCADE` | Xóa luôn dòng con | Dòng con vô nghĩa khi đứng một mình: chi tiết đơn, hồ sơ phụ |
| `SET NULL` | Để trống cột khóa ngoại | Dòng con vẫn có nghĩa: lớp chưa có giáo viên |

> [!CAUTION]
> **`CASCADE` nối dây chuyền.** Xóa một khách, kéo theo mọi đơn hàng, kéo theo mọi hóa đơn. Một câu `DELETE` nhầm là mất sạch lịch sử doanh thu, không hỏi lại. Dữ liệu dính tới **tiền** thì luôn `RESTRICT`, và cho phép "ngừng hoạt động" thay vì xóa.

---

## 5. Ràng buộc: hàng rào cuối cùng

Ứng dụng đã kiểm tra rồi, cần gì database kiểm tra lại? Vì còn: người sửa tay trong Workbench, ứng dụng thứ hai viết năm sau, script nhập dữ liệu, và **hai yêu cầu tới cùng lúc**.

```sql
INSERT INTO classes (course_id, start_date, capacity) VALUES (99, '2026-08-01', 20);
INSERT INTO classes (course_id, start_date, capacity) VALUES (1, '2026-08-01', 500);
INSERT INTO courses (title, fee) VALUES ('Toán 9', 900);
```

**Lỗi:**

```text
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`design_demo`.`classes`, CONSTRAINT `fk_classes_course` FOREIGN KEY (`course_id`) REFERENCES `courses` (`id`))

ERROR 3819 (HY000): Check constraint 'chk_classes_capacity' is violated.

ERROR 1062 (23000): Duplicate entry 'Toán 9' for key 'courses.uq_courses_title'
```

| Luật | Viết bằng |
| :--- | :--- |
| Phải có | `NOT NULL`. **Mặc định nên là `NOT NULL`**, chỉ bỏ khi có lý do |
| Không trùng | `UNIQUE`, có thể gồm nhiều cột |
| Trong khoảng, trong danh sách | `CHECK` |
| Phải tồn tại ở bảng kia | `FOREIGN KEY` |
| Ngày kết thúc sau ngày bắt đầu | `CHECK (end_date > start_date)` |
| Tổng học viên không quá sức chứa | `CHECK` **không** làm được, vì phải nhìn nhiều dòng. Dùng transaction và khóa |

Đặt tên cho ràng buộc (`CONSTRAINT uq_courses_title`). Thông báo lỗi sẽ ghi tên đó, ứng dụng dựa vào để hiện câu dễ hiểu.

---

## 6. Loại cha, loại con

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Người dùng có hai loại: học viên (ngày sinh) và giáo viên (tài khoản ngân hàng). Phần chung: tên, email.

| Cách | Bảng | Được | Mất |
| :--- | :--- | :--- | :--- |
| **Một bảng** | `users(type, birthday, bank_account)` | Nhanh, đơn giản | Nhiều ô trống, khó đặt `NOT NULL` |
| **Cha và con** | `users`, `students(user_id)`, `teachers(user_id)` | Gọn, luật chặt | Phải `JOIN` |
| **Chỉ có con** | `students`, `teachers` | Không ô trống | Email không đảm bảo duy nhất qua hai bảng |

Một bảng vẫn giữ được luật bằng `CHECK`:

```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(100) NOT NULL UNIQUE,
    type ENUM('STUDENT', 'TEACHER') NOT NULL,
    birthday DATE NULL,
    bank_account VARCHAR(20) NULL,
    CONSTRAINT chk_users_by_type CHECK (
        (type = 'STUDENT' AND birthday IS NOT NULL) OR
        (type = 'TEACHER' AND bank_account IS NOT NULL)
    )
);

INSERT INTO users (email, type) VALUES ('an@x.com', 'STUDENT');
```

**Lỗi:**

```text
ERROR 3819 (HY000): Check constraint 'chk_users_by_type' is violated.
```

Chọn: khác nhau vài cột thì **một bảng**. Khác nhau nhiều và có bảng khác trỏ riêng vào từng loại thì **cha và con**.

---

## 7. Đặt tên, và những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Quy ước đặt tên

| Thứ | Quy ước dùng trong bộ bài này | Ví dụ |
| :--- | :--- | :--- |
| Bảng | Số nhiều, `snake_case` | `order_items` |
| Khóa chính | `id` | `orders.id` |
| Khóa ngoại | Tên bảng số ít, thêm `_id` | `customer_id` |
| Đúng sai | Bắt đầu bằng `is_`, `has_` | `is_active` |
| Thời điểm | Kết thúc bằng `_at` | `created_at` |
| Ngày | Kết thúc bằng `_date` | `start_date` |
| Ràng buộc | `fk_`, `uq_`, `chk_`, `idx_` | `uq_users_email` |

Quy ước nào cũng được, miễn **cả dự án theo một kiểu**. Tránh từ khóa: `order`, `group`, `user`, `key`.

### 7.2. Có nên bỏ khóa ngoại cho nhanh?

Vài công ty rất lớn bỏ, vì họ chia dữ liệu ra nhiều máy. Bạn chưa phải họ. Khóa ngoại tốn thêm một lần tra index khi ghi, đổi lại không bao giờ có dữ liệu mồ côi. Giữ lại cho tới khi **đo** được nó là vấn đề.

### 7.3. MySQL có tự tạo index cho khóa ngoại không?

Có. PostgreSQL thì **không**, phải tự tạo, nếu không xóa dòng cha sẽ quét cả bảng con.

### 7.4. `created_at`, `updated_at` có nên có ở mọi bảng?

Nên. Hai cột rẻ nhất mà cứu bạn nhiều nhất khi tìm lỗi. `updated_at DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP` thì MySQL tự lo.

### 7.5. Tiền dùng kiểu gì?

`BIGINT` (đồng) hoặc `DECIMAL`. Không bao giờ `FLOAT`, `DOUBLE`.

---

## 8. Đoán kết quả

### 8.1. Thêm được mấy dòng?

`UNIQUE (phone)` với `phone` cho phép `NULL`. Thêm ba khách không có số điện thoại.

<details>
<summary><b>Xem đáp án</b></summary>

Cả ba. `UNIQUE` không coi hai `NULL` là trùng nhau, vì "chưa biết" không bằng "chưa biết". Đúng ý trong trường hợp này. (SQL Server thì khác, chỉ cho một `NULL`.)

</details>

### 8.2. Xóa được không?

`orders` trỏ tới `customers` bằng `ON DELETE CASCADE`. `payments` trỏ tới `orders` bằng `RESTRICT`. Khách An có một đơn đã thanh toán. `DELETE FROM customers WHERE id = 1`?

<details>
<summary><b>Xem đáp án</b></summary>

**Bị chặn.** MySQL định xóa đơn theo dây chuyền, nhưng đơn đó còn `payments` trỏ tới với `RESTRICT`. Cả câu lệnh bị hủy, khách vẫn còn. Một mắt xích `RESTRICT` là đủ dừng cả chuỗi.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `Cannot add foreign key constraint` | Hai cột khác kiểu (`INT` và `BIGINT`), hoặc bảng cha chưa có index | Cho hai cột **cùng kiểu**, tạo bảng cha trước |
| `Failed to open the referenced table` | Tạo bảng con trước bảng cha | Đổi thứ tự |
| `Cannot delete or update a parent row` | Còn dòng con | Đúng như mong muốn. Xử lý dòng con trước |
| Một học viên hai dòng đăng ký | Thiếu `UNIQUE` trên cặp khóa ngoại | Thêm vào, sau khi dọn trùng |
| Cột `student1_id`, `student2_id`, `student3_id` | Nhét quan hệ nhiều vào cột | Tách bảng |
| Cột `student_ids` chứa `'1,5,9'` | Danh sách trong một ô | Bảng trung gian |

---

## 10. Tóm tắt nhanh

- 1:N: khóa ngoại ở bên nhiều. 1:1: chung khóa chính. N:N: bảng trung gian có `UNIQUE` trên cặp.
- Khóa chính tự tăng cho bên trong, mã riêng cho người dùng thấy. Không lấy dữ liệu thật làm khóa chính.
- Xóa: mặc định `RESTRICT`. `CASCADE` chỉ khi dòng con vô nghĩa một mình.
- `NOT NULL` là mặc định. Luật nào viết được bằng ràng buộc thì viết.
- Một quy ước đặt tên cho cả dự án.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Khóa ngoại ở đâu?

Cho: (a) tác giả và sách, một sách nhiều tác giả; (b) đơn hàng và khách; (c) người dùng và ảnh đại diện, mỗi người tối đa một ảnh.

<details>
<summary><b>Xem đáp án</b></summary>

(a) Bảng trung gian `book_authors(book_id, author_id)`, thêm cột `position` nếu thứ tự tác giả quan trọng. (b) `orders.customer_id`. (c) Một cột `avatar_url` trong `users` là đủ. Có thêm nhiều thông tin về ảnh thì mới tách `avatars(user_id PRIMARY KEY, ...)`.

</details>

### 11.2. Vừa: Vé xem phim

Viết `CREATE TABLE` cho `seats`, `showtimes`, `tickets` sao cho: ghế A5 của một phòng không khai báo hai lần, một ghế trong một suất chỉ bán một lần, và **vé không thể trỏ tới ghế của phòng khác**.

<details>
<summary><b>Gợi ý</b></summary>

Khóa ngoại có thể gồm **nhiều cột**. Cho `room_id` vào vé.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
CREATE TABLE seats (
    room_id INT NOT NULL,
    code VARCHAR(4) NOT NULL,
    PRIMARY KEY (room_id, code)
);
CREATE TABLE showtimes (
    id INT PRIMARY KEY AUTO_INCREMENT,
    room_id INT NOT NULL,
    start_at DATETIME NOT NULL,
    UNIQUE (id, room_id)                                      -- để khóa ngoại hai cột trỏ tới
);
CREATE TABLE tickets (
    showtime_id INT NOT NULL,
    room_id INT NOT NULL,
    seat_code VARCHAR(4) NOT NULL,
    PRIMARY KEY (showtime_id, seat_code),                     -- một ghế một suất, bán một lần
    FOREIGN KEY (showtime_id, room_id) REFERENCES showtimes (id, room_id),
    FOREIGN KEY (room_id, seat_code) REFERENCES seats (room_id, code)
);

INSERT INTO seats VALUES (1, 'A5'), (2, 'B9');
INSERT INTO showtimes (room_id, start_at) VALUES (1, '2026-07-01 19:00');
INSERT INTO tickets VALUES (1, 1, 'A5');
INSERT INTO tickets VALUES (1, 1, 'B9');
```

**Lỗi:**

```text
Query OK, 2 rows affected

Query OK, 1 row affected

Query OK, 1 row affected

ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`design_demo`.`tickets`, CONSTRAINT `tickets_ibfk_2` FOREIGN KEY (`room_id`, `seat_code`) REFERENCES `seats` (`room_id`, `code`))
```

Suất 1 ở phòng 1. Ghế B9 chỉ có ở phòng 2 nên bị từ chối. `room_id` xuất hiện trong vé trông thừa, nhưng chính nó buộc suất và ghế phải **cùng phòng**.

</details>

### 11.3. Khó: Soi một thiết kế

```sql
CREATE TABLE Order (
    phone VARCHAR(20) PRIMARY KEY,
    customerName VARCHAR(255),
    products TEXT,
    total FLOAT,
    date VARCHAR(20)
);
```

Tìm ít nhất bảy vấn đề.

<details>
<summary><b>Lời giải</b></summary>

1. `Order` là từ khóa, câu lệnh không chạy.
2. `phone` làm khóa chính: mỗi số chỉ đặt được **một** đơn trong đời.
3. `products` chứa danh sách trong một ô: không thống kê, không khóa ngoại.
4. `total FLOAT`: sai số tiền.
5. `date` là chuỗi: sắp xếp sai, không tính khoảng cách được, và ai đó sẽ ghi "hôm qua".
6. Tên khách lặp lại ở mỗi đơn, đổi tên là lệch. Cần bảng `customers`.
7. Không có `NOT NULL` ở đâu cả.
8. Trộn `customerName` và `products`: không theo một quy ước nào.
9. Thiếu trạng thái đơn, thiếu `created_at`.

Tách thành: `customers`, `orders`, `products`, `order_items`.

</details>

---

## 12. Câu hỏi ôn tập

### Quan hệ

<details>
<summary><b>Câu 1:</b> Quan hệ 1:N thì khóa ngoại nằm ở đâu?</summary>

Ở bảng bên nhiều.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao không đặt ở bên một?</summary>

Một dòng sẽ phải chứa nhiều giá trị trong một ô.

</details>

<details>
<summary><b>Câu 3:</b> Quan hệ N:N đưa vào bảng thế nào?</summary>

Tạo bảng trung gian chứa hai khóa ngoại.

</details>

<details>
<summary><b>Câu 4:</b> Bảng trung gian cần ràng buộc gì để không bị trùng?</summary>

`UNIQUE` hoặc `PRIMARY KEY` trên cặp khóa ngoại.

</details>

<details>
<summary><b>Câu 5:</b> Khi nào bảng trung gian nên có <code>id</code> riêng?</summary>

Khi có bảng khác trỏ tới nó hoặc nó có nhiều thông tin riêng.

</details>

<details>
<summary><b>Câu 6:</b> Quan hệ 1:1 làm gọn nhất thế nào?</summary>

Bảng phụ dùng chung khóa chính, vừa là khóa chính vừa là khóa ngoại.

</details>

<details>
<summary><b>Câu 7:</b> Tối thiểu 0 và tối thiểu 1 thể hiện thế nào trong bảng?</summary>

Khóa ngoại cho phép `NULL`, và khóa ngoại `NOT NULL`.

</details>

### Khóa chính

<details>
<summary><b>Câu 8:</b> Surrogate key là gì?</summary>

Khóa do hệ thống cấp, không mang ý nghĩa nghiệp vụ.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao không nên lấy email làm khóa chính?</summary>

Email có thể đổi, khi đó mọi bảng trỏ tới phải đổi theo.

</details>

<details>
<summary><b>Câu 10:</b> Số tự tăng có nhược điểm gì khi hiện ra ngoài?</summary>

Người khác đoán được số kế tiếp và biết bạn có bao nhiêu đơn.

</details>

<details>
<summary><b>Câu 11:</b> UUID ngẫu nhiên làm chậm ghi vì sao?</summary>

Dữ liệu InnoDB xếp theo khóa chính nên phải chèn vào giữa, gây tách trang.

</details>

<details>
<summary><b>Câu 12:</b> UUID phiên bản 7 tốt hơn ở điểm nào?</summary>

Tăng dần theo thời gian nên được thêm vào cuối.

</details>

<details>
<summary><b>Câu 13:</b> Cách kết hợp an toàn?</summary>

Khóa tự tăng bên trong, cộng một cột mã có `UNIQUE` cho người dùng thấy.

</details>

### Xóa

<details>
<summary><b>Câu 14:</b> <code>ON DELETE RESTRICT</code> làm gì?</summary>

Chặn xóa dòng cha khi còn dòng con.

</details>

<details>
<summary><b>Câu 15:</b> <code>CASCADE</code> dùng khi nào?</summary>

Khi dòng con vô nghĩa nếu thiếu dòng cha, như chi tiết đơn hàng.

</details>

<details>
<summary><b>Câu 16:</b> <code>SET NULL</code> cần điều kiện gì?</summary>

Cột khóa ngoại phải cho phép `NULL`.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao dữ liệu tiền bạc không nên dùng <code>CASCADE</code>?</summary>

Xóa nhầm một dòng cha là mất cả lịch sử, không có cảnh báo.

</details>

<details>
<summary><b>Câu 18:</b> Dữ liệu mồ côi là gì?</summary>

Dòng trỏ tới dòng không còn tồn tại.

</details>

### Ràng buộc

<details>
<summary><b>Câu 19:</b> Ứng dụng đã kiểm tra thì vì sao database vẫn cần ràng buộc?</summary>

Còn người sửa tay, ứng dụng khác, script nhập liệu, và hai yêu cầu cùng lúc.

</details>

<details>
<summary><b>Câu 20:</b> Cột mới nên mặc định là gì?</summary>

`NOT NULL`, chỉ cho phép `NULL` khi có lý do.

</details>

<details>
<summary><b>Câu 21:</b> <code>CHECK</code> không làm được việc gì?</summary>

Luật phải nhìn nhiều dòng hoặc bảng khác.

</details>

<details>
<summary><b>Câu 22:</b> Ba dòng <code>NULL</code> trong cột <code>UNIQUE</code> có được không?</summary>

Được trong MySQL và PostgreSQL.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao nên đặt tên cho ràng buộc?</summary>

Lỗi sẽ ghi tên đó, dễ tìm và dễ đổi thành thông báo cho người dùng.

</details>

<details>
<summary><b>Câu 24:</b> Khóa ngoại nhiều cột dùng để làm gì?</summary>

Buộc hai thứ phải khớp nhau, như ghế và suất chiếu phải cùng phòng.

</details>

### Khác

<details>
<summary><b>Câu 25:</b> Ba cách lưu loại cha, loại con?</summary>

Một bảng, bảng cha và các bảng con, hoặc chỉ các bảng con.

</details>

<details>
<summary><b>Câu 26:</b> Khác nhau vài cột thì chọn cách nào?</summary>

Một bảng, dùng `CHECK` để giữ luật theo loại.

</details>

<details>
<summary><b>Câu 27:</b> Lỗi <code>Cannot add foreign key constraint</code> hay do đâu?</summary>

Hai cột khác kiểu dữ liệu.

</details>

<details>
<summary><b>Câu 28:</b> MySQL có tự tạo index cho khóa ngoại không?</summary>

Có. PostgreSQL thì không.

</details>

<details>
<summary><b>Câu 29:</b> Hai cột nên có ở hầu hết các bảng?</summary>

`created_at` và `updated_at`.

</details>

<details>
<summary><b>Câu 30:</b> Có nên bỏ khóa ngoại để chạy nhanh hơn?</summary>

Không, trừ khi đo được nó là vấn đề hoặc dữ liệu đã chia nhiều máy.

</details>

---

| [« Bài 1: Mô hình thực thể](./01-entity-relationship-model.md) | [Về đầu trang](#bài-2-từ-bản-vẽ-thành-bảng-relational-mapping) | [Bài 3: Chuẩn hóa »](./03-normalization.md) |
| :--- | :---: | ---: |
