# Bài 6: Làm trọn một database từ đầu tới cuối (Case Study)

> **Database · Thiết kế · Bài 6/6**
>
> Năm bài trước, mỗi bài một dụng cụ. Bài này mang cả hộp đồ nghề đi làm một việc thật: từ lời kể của khách, tới bản vẽ, tới bảng, tới câu truy vấn cho từng màn hình, tới chuyện hai người giành nhau chỗ cuối cùng. Làm xong, bạn có một quy trình dùng lại cho mọi đồ án.

**Sau bài này bạn sẽ nắm được:**

- [x] Quy trình tám bước thiết kế một database
- [x] Biến yêu cầu thành danh sách câu hỏi mà database phải trả lời
- [x] Viết đủ ràng buộc và tự thử phá chúng
- [x] Chọn index dựa trên màn hình thật
- [x] Trình bày thiết kế trong báo cáo đồ án và khi phỏng vấn

**Bản đồ bài học:**

```mermaid
mindmap
  root((Tám bước))
    Hiểu
      1 Hỏi khách
      2 Liệt kê câu hỏi
    Vẽ
      3 Sơ đồ ER
      4 Bảng
    Siết
      5 Ràng buộc
      6 Truy vấn từng màn hình
    Chạy thật
      7 Hai người cùng lúc
      8 Index
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đọc mục 1, **đóng lại**, tự vẽ sơ đồ của bạn. Rồi mới đọc tiếp và so. Khác nhau không có nghĩa là sai, hãy tìm lý do.
> 2. Khi dạy, chia nhóm, mỗi nhóm một thiết kế, rồi cho các nhóm đưa **câu chuyện khó** để thử thiết kế của nhau.
> 3. Đang làm đồ án thì chép luôn khung tám bước này vào báo cáo.

> [!NOTE]
> **Kiến thức cần có trước:** năm bài trước của phần này, và [Transaction](../sql/08-transactions.md).
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Hỏi khách, và viết lại cho rõ](#1-hỏi-khách-và-viết-lại-cho-rõ)
2. [Database phải trả lời những câu nào?](#2-database-phải-trả-lời-những-câu-nào)
3. [Vẽ, rồi tạo bảng](#3-vẽ-rồi-tạo-bảng)
4. [Thử phá](#4-thử-phá)
5. [Từng màn hình một câu truy vấn](#5-từng-màn-hình-một-câu-truy-vấn)
6. [Hai người giành chỗ cuối cùng](#6-hai-người-giành-chỗ-cuối-cùng)
7. [Index: theo câu hỏi, không theo cảm tính](#7-index-theo-câu-hỏi-không-theo-cảm-tính)
8. [Trình bày thiết kế](#8-trình-bày-thiết-kế)
9. [Những chi tiết hay bị hỏi](#9-những-chi-tiết-hay-bị-hỏi)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Anh Khang nhận làm tủ bếp. Học nghề ba năm, anh biết cưa, biết đục, biết ráp mộng, biết sơn. Nhưng cái tủ đầu tiên tự nhận khách, anh vẫn làm hỏng: tủ rất đẹp, rất chắc, và **che mất ổ điện**.

Thầy anh không chê tay nghề. Thầy đưa anh một tờ giấy ghi tám dòng, bảo dán ở xưởng:

*Hỏi. Đo. Vẽ. Đọc lại cho khách. Cắt. Ráp thử chưa keo. Cho khách mở thử từng cánh. Rồi mới dán keo.*

Dòng nào anh cũng biết làm. Cái anh thiếu là **thứ tự**, và thói quen không nhảy bước.

![Tám bước dán ở xưởng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-design/06-story.png)

Đối chiếu sang database: "ráp thử chưa keo" là thêm dữ liệu mẫu rồi chạy thử truy vấn. "Cho khách mở từng cánh" là dò từng màn hình. "Dán keo" là đưa lên máy chủ, từ đó về sau sửa gì cũng tốn công.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Requirement (yêu cầu)** | Điều hệ thống phải làm được | "Tủ phải để vừa cái nồi lớn" |
| **Access pattern** | Danh sách câu hỏi mà ứng dụng hỏi database | Khách hay mở cánh nào nhất |
| **Invariant (bất biến)** | Điều không bao giờ được sai | Cánh tủ không bao giờ che ổ điện |
| **Seed data** | Dữ liệu mẫu để thử | Đặt thử vài cái nồi vào |
| **Trade-off** | Được cái này thì mất cái kia | Tủ sâu thì chứa nhiều nhưng khó với |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Đi từ yêu cầu tới bảng |
| **Lần hai** | 4, 5 | Thử phá ràng buộc, viết truy vấn cho từng màn hình |
| **Khi ôn phỏng vấn** | 6, 7, 8 | Hai người cùng lúc, index, cách trình bày |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Hỏi khách, và viết lại cho rõ

Cô chủ trung tâm Sao Mai muốn bỏ sổ giấy. Sau một buổi nói chuyện:

| Mã | Yêu cầu |
| :---: | :--- |
| Y1 | Một khóa học mở nhiều lớp. Lớp có sức chứa, có một giáo viên, có thể chưa xếp |
| Y2 | Học viên đăng ký nhiều lớp. Không đăng ký một lớp hai lần |
| Y3 | Học phí khóa học thay đổi được. Người đã đăng ký giữ giá cũ |
| Y4 | Đóng học phí **nhiều lần**. Phải biết ai còn thiếu bao nhiêu |
| Y5 | Điểm danh từng buổi: có mặt, vắng, vắng có phép |
| Y6 | Một phụ huynh có thể có nhiều con. Một bé có thể có hai phụ huynh nhận tin |
| Y7 | Học viên nghỉ giữa chừng thì vẫn giữ lịch sử |

**Điều không bao giờ được sai** (viết riêng ra, đây là phần quan trọng nhất):

1. Số học viên đang học của lớp **không vượt** sức chứa.
2. Tổng tiền đã đóng **không vượt** học phí của đăng ký đó.
3. Mỗi học viên một buổi chỉ có **một** trạng thái điểm danh.

**Ngoài phạm vi**, đã thống nhất với cô: xếp thời khóa biểu tự động, trả lương giáo viên. Ghi rõ để sau này không ai cãi.

---

## 2. Database phải trả lời những câu nào?

Lấy từng màn hình trong bản phác giao diện:

| Màn hình | Câu hỏi | Tần suất |
| :--- | :--- | :--- |
| Trang chủ | Lớp nào còn chỗ, sắp khai giảng? | Rất nhiều |
| Lớp học | Danh sách học viên của một lớp | Nhiều |
| Điểm danh | Buổi hôm nay của lớp này, ai có mặt? | Mỗi buổi |
| Học viên | Bé An học lớp nào, đóng bao nhiêu, vắng mấy buổi? | Nhiều |
| Thu ngân | Ai còn nợ học phí? | Mỗi ngày |
| Báo cáo | Doanh thu theo tháng, theo khóa | Mỗi tháng |

Danh sách này quyết định **index** ở mục 7, và là bài kiểm tra cho sơ đồ: câu nào không trả lời được thì thiếu dữ liệu.

---

## 3. Vẽ, rồi tạo bảng

```mermaid
erDiagram
    courses ||--o{ classes : "mở"
    teachers |o--o{ classes : "dạy"
    classes ||--o{ enrollments : "có"
    students ||--o{ enrollments : "đăng ký"
    enrollments ||--o{ payments : "đóng"
    classes ||--o{ sessions : "gồm buổi"
    sessions ||--o{ attendances : "điểm danh"
    enrollments ||--o{ attendances : "của"
    students ||--o{ guardianships : "có"
    parents ||--o{ guardianships : "là"
```

Mấy quyết định đáng ghi lại:

- **`payments` nối vào `enrollments`**, không nối vào `students`. An học hai lớp, đóng tiền cho lớp nào phải rõ.
- **`attendances` nối vào `enrollments`**, không nối vào `students`: người không đăng ký lớp thì không điểm danh được.
- **`enrollments.fee`** chép từ khóa học lúc đăng ký. Đây là lịch sử, không phải lặp ([bài 4, mục 6.1](./04-denormalization.md#61-lưu-giá-vào-chi-tiết-đơn-hàng-có-phải-phi-chuẩn-hóa-không)).
- Nghỉ học là đổi **trạng thái**, không xóa dòng (Y7).

```sql
CREATE TABLE courses (
    id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(100) NOT NULL,
    fee INT NOT NULL COMMENT 'nghìn đồng, giá hiện tại',
    CONSTRAINT uq_courses_title UNIQUE (title),
    CONSTRAINT chk_courses_fee CHECK (fee >= 0)
);

CREATE TABLE teachers (
    id INT PRIMARY KEY AUTO_INCREMENT,
    full_name VARCHAR(100) NOT NULL,
    is_active BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE classes (
    id INT PRIMARY KEY AUTO_INCREMENT,
    course_id INT NOT NULL,
    teacher_id INT NULL,
    start_date DATE NOT NULL,
    capacity INT NOT NULL,
    CONSTRAINT fk_classes_course FOREIGN KEY (course_id) REFERENCES courses (id),
    CONSTRAINT fk_classes_teacher FOREIGN KEY (teacher_id) REFERENCES teachers (id),
    CONSTRAINT chk_classes_capacity CHECK (capacity > 0)
);

CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    full_name VARCHAR(100) NOT NULL,
    birthday DATE NOT NULL
);

CREATE TABLE parents (
    id INT PRIMARY KEY AUTO_INCREMENT,
    full_name VARCHAR(100) NOT NULL,
    phone VARCHAR(15) NOT NULL,
    CONSTRAINT uq_parents_phone UNIQUE (phone)
);

CREATE TABLE guardianships (
    student_id INT NOT NULL,
    parent_id INT NOT NULL,
    PRIMARY KEY (student_id, parent_id),
    CONSTRAINT fk_guard_student FOREIGN KEY (student_id) REFERENCES students (id),
    CONSTRAINT fk_guard_parent FOREIGN KEY (parent_id) REFERENCES parents (id)
);

CREATE TABLE enrollments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    student_id INT NOT NULL,
    class_id INT NOT NULL,
    fee INT NOT NULL COMMENT 'giá lúc đăng ký, không đổi theo courses.fee',
    status ENUM('ACTIVE', 'DROPPED', 'FINISHED') NOT NULL DEFAULT 'ACTIVE',
    enrolled_at DATETIME NOT NULL,
    CONSTRAINT uq_enrollments UNIQUE (student_id, class_id),
    CONSTRAINT uq_enrollments_class UNIQUE (id, class_id),            -- cho khóa ngoại hai cột bên dưới
    CONSTRAINT fk_enr_student FOREIGN KEY (student_id) REFERENCES students (id),
    CONSTRAINT fk_enr_class FOREIGN KEY (class_id) REFERENCES classes (id)
);

CREATE TABLE payments (
    id INT PRIMARY KEY AUTO_INCREMENT,
    enrollment_id INT NOT NULL,
    amount INT NOT NULL,
    paid_at DATETIME NOT NULL,
    CONSTRAINT fk_payments_enr FOREIGN KEY (enrollment_id) REFERENCES enrollments (id),
    CONSTRAINT chk_payments_amount CHECK (amount > 0)
);

CREATE TABLE sessions (
    id INT PRIMARY KEY AUTO_INCREMENT,
    class_id INT NOT NULL,
    session_date DATE NOT NULL,
    CONSTRAINT uq_sessions UNIQUE (class_id, session_date),
    CONSTRAINT uq_sessions_class UNIQUE (id, class_id),
    CONSTRAINT fk_sessions_class FOREIGN KEY (class_id) REFERENCES classes (id)
);

CREATE TABLE attendances (
    session_id INT NOT NULL,
    enrollment_id INT NOT NULL,
    class_id INT NOT NULL,
    status ENUM('PRESENT', 'ABSENT', 'EXCUSED') NOT NULL,
    PRIMARY KEY (session_id, enrollment_id),
    CONSTRAINT fk_att_session FOREIGN KEY (session_id, class_id) REFERENCES sessions (id, class_id),
    CONSTRAINT fk_att_enr FOREIGN KEY (enrollment_id, class_id) REFERENCES enrollments (id, class_id)
);
```

Cột `class_id` trong `attendances` buộc **buổi học và đăng ký phải cùng một lớp**, mẹo đã gặp ở [bài 2, bài tập 11.2](./02-relational-mapping.md#112-vừa-vé-xem-phim).

---

## 4. Thử phá

Thêm dữ liệu mẫu:

```sql
INSERT INTO courses (title, fee) VALUES ('Toán 9', 800), ('IELTS', 2500);
INSERT INTO teachers (full_name) VALUES ('Cô Hoa'), ('Thầy Nam');
INSERT INTO classes (course_id, teacher_id, start_date, capacity) VALUES (1, 1, '2026-07-01', 3), (2, 2, '2026-07-05', 2), (2, NULL, '2026-08-01', 10);
INSERT INTO students (full_name, birthday) VALUES ('An', '2011-03-05'), ('Bình', '2011-07-12'), ('Chi', '2010-01-20'), ('Dũng', '2012-09-09');
INSERT INTO parents (full_name, phone) VALUES ('Mẹ An', '0901000001'), ('Ba Bình', '0901000002');
INSERT INTO guardianships VALUES (1, 1), (3, 1), (2, 2);
INSERT INTO enrollments (student_id, class_id, fee, status, enrolled_at) VALUES
    (1, 1, 800, 'ACTIVE', '2026-06-01'), (2, 1, 800, 'ACTIVE', '2026-06-02'), (3, 1, 800, 'DROPPED', '2026-06-03'),
    (1, 2, 2500, 'ACTIVE', '2026-06-04');
INSERT INTO payments (enrollment_id, amount, paid_at) VALUES (1, 800, '2026-06-01'), (2, 300, '2026-06-02'), (4, 1000, '2026-06-04'), (4, 500, '2026-07-04');
INSERT INTO sessions (class_id, session_date) VALUES (1, '2026-07-01'), (1, '2026-07-03'), (2, '2026-07-05');
INSERT INTO attendances VALUES (1, 1, 1, 'PRESENT'), (1, 2, 1, 'ABSENT'), (2, 1, 1, 'EXCUSED'), (2, 2, 1, 'ABSENT');
```

Rồi cố tình làm sai:

```sql
INSERT INTO enrollments (student_id, class_id, fee, enrolled_at) VALUES (1, 1, 800, '2026-06-09');
INSERT INTO attendances VALUES (3, 2, 2, 'PRESENT');
INSERT INTO attendances VALUES (1, 1, 1, 'ABSENT');
DELETE FROM students WHERE id = 1;
```

**Lỗi:**

```text
ERROR 1062 (23000): Duplicate entry '1-1' for key 'enrollments.uq_enrollments'

ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`sao_mai`.`attendances`, CONSTRAINT `fk_att_enr` FOREIGN KEY (`enrollment_id`, `class_id`) REFERENCES `enrollments` (`id`, `class_id`))

ERROR 1062 (23000): Duplicate entry '1-1' for key 'attendances.PRIMARY'

ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`sao_mai`.`enrollments`, CONSTRAINT `fk_enr_student` FOREIGN KEY (`student_id`) REFERENCES `students` (`id`))
```

Bốn lần bị chặn: đăng ký trùng, điểm danh Bình ở lớp IELTS bạn không học, điểm danh hai lần, xóa học viên có lịch sử. **Còn hai điều chưa chặn được** bằng ràng buộc: vượt sức chứa và đóng quá học phí. Để dành mục 6.

---

## 5. Từng màn hình một câu truy vấn

**Lớp còn chỗ:**

```sql
SELECT c.id, co.title, c.start_date, c.capacity - COUNT(e.id) AS seats_left
FROM classes AS c
JOIN courses AS co ON co.id = c.course_id
LEFT JOIN enrollments AS e ON e.class_id = c.id AND e.status = 'ACTIVE'
WHERE c.start_date >= '2026-06-15'
GROUP BY c.id, co.title, c.start_date, c.capacity
HAVING seats_left > 0
ORDER BY c.start_date;
```

**Kết quả:**

```text
+----+--------+------------+------------+
| id | title  | start_date | seats_left |
+----+--------+------------+------------+
|  1 | Toán 9 | 2026-07-01 |          1 |
|  2 | IELTS  | 2026-07-05 |          1 |
|  3 | IELTS  | 2026-08-01 |         10 |
+----+--------+------------+------------+
3 rows in set
```

**Ai còn nợ, kèm số điện thoại phụ huynh:**

```sql
SELECT s.full_name, co.title, e.fee, COALESCE(p.paid, 0) AS paid, e.fee - COALESCE(p.paid, 0) AS owes,
       (SELECT GROUP_CONCAT(pr.phone) FROM guardianships AS g JOIN parents AS pr ON pr.id = g.parent_id
        WHERE g.student_id = s.id) AS phones
FROM enrollments AS e
JOIN students AS s ON s.id = e.student_id
JOIN classes AS c ON c.id = e.class_id
JOIN courses AS co ON co.id = c.course_id
LEFT JOIN (SELECT enrollment_id, SUM(amount) AS paid FROM payments GROUP BY enrollment_id) AS p ON p.enrollment_id = e.id
WHERE e.status = 'ACTIVE' AND e.fee > COALESCE(p.paid, 0);
```

**Kết quả:**

```text
+-----------+--------+------+------+------+------------+
| full_name | title  | fee  | paid | owes | phones     |
+-----------+--------+------+------+------+------------+
| An        | IELTS  | 2500 | 1500 | 1000 | 0901000001 |
| Bình      | Toán 9 |  800 |  300 |  500 | 0901000002 |
+-----------+--------+------+------+------+------------+
2 rows in set
```

Tính tổng tiền trong truy vấn con **trước** khi nối. Nối thẳng `payments` rồi nối thêm bảng khác thì tiền bị nhân lên ([bẫy cộng thừa](../sql/06-subqueries.md#84-bẫy-cộng-thừa-khi-join-nhiều-bảng)).

**Hồ sơ của An:**

```sql
SELECT co.title, e.status, SUM(a.status = 'PRESENT') AS present, SUM(a.status = 'ABSENT') AS absent, SUM(a.status = 'EXCUSED') AS excused
FROM enrollments AS e
JOIN classes AS c ON c.id = e.class_id
JOIN courses AS co ON co.id = c.course_id
LEFT JOIN attendances AS a ON a.enrollment_id = e.id
WHERE e.student_id = 1
GROUP BY e.id, co.title, e.status;
```

**Kết quả:**

```text
+--------+--------+---------+--------+---------+
| title  | status | present | absent | excused |
+--------+--------+---------+--------+---------+
| IELTS  | ACTIVE |    NULL |   NULL |    NULL |
| Toán 9 | ACTIVE |       1 |      0 |       1 |
+--------+--------+---------+--------+---------+
2 rows in set
```

Lớp chưa điểm danh buổi nào hiện `NULL`. Giao diện nên hiện "chưa có buổi học" thay vì số 0.

**Doanh thu theo tháng:** tính theo tiền **đã thu**, không theo học phí.

```sql
SELECT DATE_FORMAT(paid_at, '%Y-%m') AS month, SUM(amount) AS collected
FROM payments
GROUP BY month
ORDER BY month;
```

**Kết quả:**

```text
+---------+-----------+
| month   | collected |
+---------+-----------+
| 2026-06 |      2100 |
| 2026-07 |       500 |
+---------+-----------+
2 rows in set
```

Mọi màn hình đều trả lời được. Bản vẽ đạt.

---

## 6. Hai người giành chỗ cuối cùng

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Lớp IELTS sức chứa 2, đang có 1. Bình và Chi cùng bấm đăng ký trong một giây. Cả hai cùng đếm ra "còn 1 chỗ", cả hai cùng thêm. Lớp có 3 người.

Khóa **dòng của lớp** trước khi đếm. Ai tới sau phải chờ, và khi đếm lại thì thấy đã hết:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` |  |
| 2 |  | `START TRANSACTION;` |
| 3 | `SELECT capacity FROM classes WHERE id = 2 FOR UPDATE;`<br>→ 2 |  |
| 4 |  | `SELECT capacity FROM classes WHERE id = 2 FOR UPDATE;`<br>→ **đang chờ...** |
| 5 | `SELECT COUNT(*) FROM enrollments WHERE class_id = 2 AND status = 'ACTIVE';`<br>→ 1 |  |
| 6 | `INSERT INTO enrollments (student_id, class_id, fee, enrolled_at) VALUES (2, 2, 2500, NOW());`<br>→ 1 row |  |
| 7 | `COMMIT;` | → hết chờ: 2 |
| 8 |  | `SELECT COUNT(*) FROM enrollments WHERE class_id = 2 AND status = 'ACTIVE' FOR SHARE;`<br>→ 2 |
| 9 |  | *2 trên 2, hết chỗ, báo cho Chi* |
| 10 |  | `ROLLBACK;` |

Câu đếm của B có `FOR SHARE` để đọc bản **mới nhất**. Đọc thường trong `REPEATABLE READ` có thể thấy ảnh chụp cũ, nếu transaction đã đọc gì đó từ trước lúc A `COMMIT`.

Luật thứ hai (đóng quá học phí) dùng đúng khuôn này: khóa dòng `enrollments`, cộng tiền đã đóng, kiểm tra, rồi thêm `payments`.

![Khóa dòng lớp học trước khi đếm chỗ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-design/06-seats.png)

---

## 7. Index: theo câu hỏi, không theo cảm tính

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Khóa chính, `UNIQUE` và khóa ngoại đã có index sẵn. Soi lại bảng ở mục 2 xem còn thiếu gì:

| Câu hỏi | Đã có index nào? | Cần thêm |
| :--- | :--- | :--- |
| Lớp sắp khai giảng | Chưa có cho `start_date` | `classes (start_date)` |
| Học viên **đang học** của một lớp | `enrollments (class_id)` từ khóa ngoại | `(class_id, status)` thay cho nó |
| Mọi lớp của An | `UNIQUE (student_id, class_id)` bắt đầu bằng `student_id` | Không |
| Điểm danh của một đăng ký | Khóa ngoại `(enrollment_id, class_id)` | Không |
| Doanh thu theo tháng | Chưa có cho `paid_at` | `payments (paid_at)` khi bảng lớn |

```sql
CREATE INDEX idx_classes_start ON classes (start_date);
CREATE INDEX idx_enrollments_class_status ON enrollments (class_id, status);
CREATE INDEX idx_payments_paid_at ON payments (paid_at);

EXPLAIN FORMAT=TREE
SELECT student_id FROM enrollments WHERE class_id = 1 AND status = 'ACTIVE';
```

**Kết quả:**

```text
-> Index lookup on enrollments using idx_enrollments_class_status (class_id=1, status='ACTIVE'), with index
      condition: (enrollments.`status` = 'ACTIVE')  (cost=0.7 rows=2)
```

Trung tâm có 500 học viên thì thiếu index cũng không ai thấy chậm. Nhưng biết **vì sao** mỗi index tồn tại là thứ bạn sẽ được hỏi khi bảo vệ đồ án.

---

## 8. Trình bày thiết kế

*Phần nâng cao, lần đầu học có thể bỏ qua.*

**Trong báo cáo đồ án**, theo đúng thứ tự:

1. Bảng yêu cầu có đánh mã, và những gì **ngoài phạm vi**.
2. Sơ đồ ER, kèm ba tới năm quyết định khó và lý do.
3. Từ điển dữ liệu: mỗi bảng một mục, mỗi cột có kiểu, bắt buộc hay không, ý nghĩa.
4. Bảng đối chiếu: yêu cầu nào nằm ở bảng nào, ràng buộc nào.
5. Những bất biến và cách giữ chúng, nhất là phần nhiều người cùng lúc.

**Khi phỏng vấn "thiết kế database cho X"**, trong 30 phút:

| Phút | Làm gì |
| :---: | :--- |
| 0 tới 5 | **Hỏi**. Ai dùng, làm gì, bao nhiêu người, màn hình nào hay mở nhất |
| 5 tới 15 | Vẽ thực thể, quan hệ. Nói to lý do |
| 15 tới 20 | Viết bảng chính, khóa, ràng buộc |
| 20 tới 25 | Hai truy vấn quan trọng nhất, và index của chúng |
| 25 tới 30 | Chỗ hai người đụng nhau. Nếu dữ liệu gấp trăm lần thì sao |

Người phỏng vấn chấm **cách bạn hỏi và lý giải**, không chấm số bảng.

---

## 9. Những chi tiết hay bị hỏi

### 9.1. Yêu cầu thay đổi thì sao?

Chắc chắn sẽ thay đổi. "Lớp có thêm trợ giảng": thêm bảng `class_teachers(class_id, teacher_id, role)`, chuyển dữ liệu từ `classes.teacher_id` sang. Mỗi thay đổi là một file [migration](../administration/04-schema-changes.md), không sửa tay.

### 9.2. Có nên tạo sẵn cột cho tương lai?

Không. Cột `extra1`, `extra2` không ai hiểu. Thêm cột khi cần, việc đó không khó.

### 9.3. Đồ án bao nhiêu bảng là vừa?

Vừa đủ cho yêu cầu. Giám khảo thích tám bảng có lý do hơn ba mươi bảng chép từ mạng.

### 9.4. Dùng JPA thì có cần thiết kế trước không?

Càng cần. `ddl-auto=update` sinh bảng theo class, không biết gì về ràng buộc nghiệp vụ, index, hay chuyện xóa. Thiết kế database trước, rồi viết entity cho khớp.

---

## 10. Lỗi thường gặp

| Lỗi | Hậu quả | Cách tránh |
| :--- | :--- | :--- |
| Nhảy thẳng vào `CREATE TABLE` | Sửa cấu trúc khi đã có dữ liệu | Đi đủ tám bước |
| Nối thanh toán vào học viên | Không biết đóng cho lớp nào | Hỏi "tiền này trả cho cái gì?" |
| Quên giá lúc đăng ký | Đổi học phí là sổ nợ cũ sai hết | Chép giá vào đăng ký |
| Tin vào kiểm tra ở giao diện | Vượt sức chứa khi hai người cùng lúc | Khóa dòng lớp trong transaction |
| Index mọi cột | Ghi chậm, không cột nào có lý do | Đi từ câu hỏi của màn hình |

---

## 11. Tóm tắt nhanh

- Tám bước: hỏi, liệt kê câu hỏi, vẽ, tạo bảng, siết ràng buộc, viết truy vấn, xử lý cùng lúc, đánh index.
- Viết riêng ra những điều **không bao giờ được sai**.
- Tự phá thiết kế của mình bằng dữ liệu sai trước khi người khác phá.
- Mỗi màn hình phải có một truy vấn trả lời được.
- Luật phải nhìn nhiều dòng thì dùng khóa trong transaction.
- Ghi lại quyết định và lý do.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Thêm yêu cầu

"Cô muốn biết mỗi lần đóng tiền là tiền mặt hay chuyển khoản, và ai là người thu." Sửa thiết kế.

<details>
<summary><b>Lời giải</b></summary>

Thêm vào `payments`: `method ENUM('CASH', 'TRANSFER') NOT NULL` và `received_by INT NOT NULL REFERENCES staff (id)`. Cần thêm bảng `staff`. Các dòng cũ không biết ai thu, nên khi thêm cột phải cho phép `NULL`, hoặc gán cho một nhân viên "không rõ".

</details>

### 12.2. Vừa: Chuyển lớp

An chuyển từ lớp Toán 1 sang lớp Toán khác, tiền đã đóng được mang theo. Thiết kế hiện tại làm được không? Viết cách làm.

<details>
<summary><b>Gợi ý</b></summary>

Sửa `class_id` của đăng ký cũ thì điểm danh cũ ra sao?

</details>

<details>
<summary><b>Lời giải</b></summary>

Sửa thẳng `class_id` bị khóa ngoại của `attendances` chặn, và cũng không nên, vì mất lịch sử. Cách làm, trong một transaction:

1. Khóa dòng lớp mới, kiểm tra còn chỗ.
2. Đăng ký cũ chuyển sang trạng thái mới `TRANSFERRED`.
3. Thêm đăng ký mới, thêm cột `transferred_from` trỏ về đăng ký cũ.
4. Tiền: thêm bảng `credits`, hoặc cho phép `payments` có loại `TRANSFER_IN` và `TRANSFER_OUT` với số tiền bằng nhau. **Không sửa** dòng thanh toán cũ, vì đó là chứng từ.

</details>

### 12.3. Khó: Tự làm trọn vẹn

Chọn một: phòng khám nha khoa, cho thuê xe máy, thư viện trường, giải bóng đá. Làm đủ tám bước. Tự chấm theo bảng dưới.

<details>
<summary><b>Lời giải</b></summary>

| Câu hỏi tự chấm | Đạt? |
| :--- | :---: |
| Có ít nhất ba điều **không bao giờ được sai**, viết thành câu | |
| Có phần ngoài phạm vi | |
| Mọi khóa ngoại đều đã chọn hành vi khi xóa | |
| Mọi cột cho phép `NULL` đều có lý do | |
| Đã thử ít nhất năm câu `INSERT` sai và bị chặn | |
| Mỗi màn hình có một truy vấn chạy được | |
| Chỉ ra được một chỗ hai người đụng nhau, và cách xử lý | |
| Mỗi index chỉ ra được nó phục vụ câu nào | |
| Có giá hoặc thông tin nào phải giữ theo thời điểm không, và đã giữ chưa | |

Với cho thuê xe: chỗ đụng nhau là hai người thuê cùng một xe, ngày chồng nhau. Thứ phải giữ theo thời điểm là giá thuê và số ki-lô-mét lúc giao, lúc trả.

</details>

---

## 13. Câu hỏi ôn tập

### Quy trình

<details>
<summary><b>Câu 1:</b> Tám bước thiết kế gồm những gì?</summary>

Hỏi khách, liệt kê câu hỏi, vẽ ER, tạo bảng, ràng buộc, truy vấn từng màn hình, xử lý cùng lúc, index.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao phải ghi phần ngoài phạm vi?</summary>

Để hai bên thống nhất, tránh tranh cãi và phình to dự án.

</details>

<details>
<summary><b>Câu 3:</b> Bất biến là gì?</summary>

Điều luôn phải đúng, như lớp không vượt sức chứa.

</details>

<details>
<summary><b>Câu 4:</b> Danh sách câu hỏi của từng màn hình dùng để làm gì?</summary>

Kiểm tra sơ đồ có đủ dữ liệu không và quyết định index.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao nên đánh mã cho yêu cầu?</summary>

Để đối chiếu yêu cầu nào nằm ở bảng, ràng buộc nào.

</details>

<details>
<summary><b>Câu 6:</b> Cách tự kiểm tra ràng buộc?</summary>

Cố tình thêm dữ liệu sai xem có bị chặn không.

</details>

### Quyết định thiết kế

<details>
<summary><b>Câu 7:</b> Vì sao <code>payments</code> nối vào <code>enrollments</code> chứ không nối vào <code>students</code>?</summary>

Một học viên học nhiều lớp, phải biết tiền đóng cho lớp nào.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao <code>enrollments</code> có cột <code>fee</code> riêng?</summary>

Giữ giá lúc đăng ký, học phí khóa học đổi sau đó không ảnh hưởng.

</details>

<details>
<summary><b>Câu 9:</b> Học viên nghỉ giữa chừng thì xử lý thế nào?</summary>

Đổi trạng thái sang `DROPPED`, không xóa.

</details>

<details>
<summary><b>Câu 10:</b> Cột <code>class_id</code> trong <code>attendances</code> để làm gì?</summary>

Buộc buổi học và đăng ký phải thuộc cùng một lớp.

</details>

<details>
<summary><b>Câu 11:</b> Điểm danh hai lần một buổi bị chặn bởi gì?</summary>

Khóa chính `(session_id, enrollment_id)`.

</details>

<details>
<summary><b>Câu 12:</b> Phụ huynh vì sao là bảng riêng?</summary>

Một phụ huynh có nhiều con và một bé có thể có hai phụ huynh.

</details>

### Truy vấn

<details>
<summary><b>Câu 13:</b> Tính tiền đã đóng nên gom trước hay nối trước?</summary>

Gom trong truy vấn con trước rồi nối, để tiền không bị nhân lên.

</details>

<details>
<summary><b>Câu 14:</b> Lớp còn chỗ vì sao dùng <code>LEFT JOIN</code>?</summary>

Lớp chưa có ai đăng ký vẫn phải hiện ra.

</details>

<details>
<summary><b>Câu 15:</b> Điều kiện <code>status = 'ACTIVE'</code> đặt ở <code>ON</code> hay <code>WHERE</code> trong câu đó?</summary>

Ở `ON`, đặt ở `WHERE` thì lớp trống bị loại.

</details>

<details>
<summary><b>Câu 16:</b> Doanh thu tính theo học phí hay tiền đã thu?</summary>

Tiền đã thu, từ bảng `payments`.

</details>

### Cùng lúc

<details>
<summary><b>Câu 17:</b> Vì sao kiểm tra sức chứa ở giao diện là chưa đủ?</summary>

Hai người cùng thấy còn một chỗ và cùng đăng ký.

</details>

<details>
<summary><b>Câu 18:</b> Khóa dòng nào để giữ luật sức chứa?</summary>

Dòng của lớp học, bằng `SELECT ... FOR UPDATE`.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao không khóa bảng <code>enrollments</code>?</summary>

Sẽ chặn cả những người đăng ký lớp khác.

</details>

<details>
<summary><b>Câu 20:</b> Giữ luật "không đóng quá học phí" bằng cách nào?</summary>

Khóa dòng đăng ký, cộng tiền đã đóng, kiểm tra rồi mới thêm.

</details>

<details>
<summary><b>Câu 21:</b> <code>CHECK</code> có giữ được luật sức chứa không?</summary>

Không, vì phải đếm nhiều dòng ở bảng khác.

</details>

### Index

<details>
<summary><b>Câu 22:</b> Index nên chọn dựa vào đâu?</summary>

Câu hỏi thật của các màn hình, và tần suất.

</details>

<details>
<summary><b>Câu 23:</b> Những cột nào đã có index sẵn?</summary>

Khóa chính, `UNIQUE`, và khóa ngoại trong MySQL.

</details>

<details>
<summary><b>Câu 24:</b> <code>UNIQUE (student_id, class_id)</code> có giúp tìm mọi lớp của một học viên không?</summary>

Có, vì `student_id` đứng đầu.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao <code>(class_id, status)</code> tốt hơn chỉ <code>(class_id)</code>?</summary>

Lọc luôn được học viên đang học ngay trong index.

</details>

### Trình bày

<details>
<summary><b>Câu 26:</b> Phỏng vấn thiết kế thì năm phút đầu nên làm gì?</summary>

Hỏi: ai dùng, làm gì, bao nhiêu người, màn hình nào quan trọng nhất.

</details>

<details>
<summary><b>Câu 27:</b> Từ điển dữ liệu gồm những gì?</summary>

Từng cột với kiểu, bắt buộc hay không, và ý nghĩa.

</details>

<details>
<summary><b>Câu 28:</b> Có nên tạo sẵn cột dự phòng không?</summary>

Không. Thêm khi thật sự cần.

</details>

<details>
<summary><b>Câu 29:</b> Yêu cầu thay đổi thì sửa database bằng cách nào?</summary>

Viết file migration, không sửa tay trên máy chủ.

</details>

<details>
<summary><b>Câu 30:</b> Dùng <code>ddl-auto=update</code> thay cho thiết kế có được không?</summary>

Không. Nó không biết ràng buộc nghiệp vụ, index và cách xóa.

</details>

---

| [« Bài 5: Các mẫu thiết kế](./05-common-patterns.md) | [Về đầu trang](#bài-6-làm-trọn-một-database-từ-đầu-tới-cuối-case-study) | [Hiệu năng, bài 1: Bên trong InnoDB »](../performance/01-innodb-architecture.md) |
| :--- | :---: | ---: |
