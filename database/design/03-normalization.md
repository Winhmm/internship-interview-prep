# Bài 3: Mỗi thông tin chỉ ghi một chỗ (Normalization)

> **Database · Thiết kế · Bài 3/6**
>
> Số điện thoại cô giáo nằm ở hai mươi dòng. Cô đổi số, bạn sửa mười chín. Từ giờ database có hai câu trả lời cho cùng một câu hỏi, và không ai biết câu nào đúng. Chuẩn hóa là cách thiết kế để chuyện đó **không thể** xảy ra.

**Sau bài này bạn sẽ nắm được:**

- [x] Chỉ ra ba bất thường khi thêm, sửa, xóa
- [x] Hiểu phụ thuộc hàm bằng một câu hỏi đơn giản
- [x] Tách bảng tới 1NF, 2NF, 3NF, BCNF qua cùng một ví dụ
- [x] Tính bao đóng và tìm khóa (dạng bài thi ở trường)
- [x] Biết khi nào đủ thì dừng

**Bản đồ bài học:**

```mermaid
mindmap
  root((Chuẩn hóa))
    Vì sao
      Sửa sót
      Không thêm được
      Xóa mất oan
    Phụ thuộc hàm
      Biết A suy ra B
      Bao đóng
      Khóa
    Các dạng chuẩn
      1NF một ô một giá trị
      2NF cả khóa
      3NF chỉ khóa
      BCNF
    Tách bảng
      Không mất thông tin
      Dừng ở đâu
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Bỏ qua định nghĩa, làm mục 1 trước. Thấy bảng "đau" ở đâu rồi mới học thuốc.
> 2. Câu thần chú cho 3NF: mỗi cột phụ thuộc vào **khóa, cả khóa, và không gì ngoài khóa**.
> 3. Khi dạy, in bảng lớn ở mục 1 ra giấy, cho lớp dùng **kéo** cắt thành từng bảng nhỏ. Xong rồi ghép lại xem có ra bảng cũ không.

> [!NOTE]
> **Kiến thức cần có trước:** [Từ bản vẽ thành bảng](./02-relational-mapping.md).
>
> Đang ôn thi ở trường thì đọc kỹ mục 6 và bài tập 10.3. Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Bảng "tất cả trong một" đau ở đâu?](#1-bảng-tất-cả-trong-một-đau-ở-đâu)
2. [Phụ thuộc hàm: biết cái này thì biết cái kia](#2-phụ-thuộc-hàm-biết-cái-này-thì-biết-cái-kia)
3. [1NF: mỗi ô một giá trị](#3-1nf-mỗi-ô-một-giá-trị)
4. [2NF và 3NF](#4-2nf-và-3nf)
5. [BCNF: khi 3NF vẫn còn lọt](#5-bcnf-khi-3nf-vẫn-còn-lọt)
6. [Bài thi ở trường: bao đóng, khóa, phân rã](#6-bài-thi-ở-trường-bao-đóng-khóa-phân-rã)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán xem](#8-đoán-xem)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Nhà ngoại có bốn cái lịch treo tường: phòng khách, bếp, phòng ngủ, cạnh tủ lạnh. Cái nào cũng ghi ngày giỗ, ngày khám bệnh, số điện thoại bác sĩ.

Tháng trước bác sĩ đổi số. Mẹ sửa ở phòng khách và bếp. Tối nọ bà lên cơn đau, cậu Út chạy tới cái lịch **gần nhất**, cạnh tủ lạnh, gọi. Số cũ. Mất mười lăm phút.

Hôm sau cả nhà ngồi lại. Không phải mẹ cẩu thả. Ghi một thông tin ở bốn nơi thì **sớm muộn** cũng có nơi bị quên.

Từ đó, số điện thoại chỉ nằm ở **một** cuốn sổ cạnh điện thoại. Trên bốn cái lịch chỉ ghi: "khám bác sĩ Hòa, số xem trong sổ". Bác sĩ đổi số mười lần cũng chỉ sửa một dòng.

![Bốn tờ lịch cùng ghi một số điện thoại, và một cuốn sổ duy nhất](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-design/03-story.png)

Đối chiếu sang database:

- Bốn tờ lịch là dữ liệu **lặp lại** (redundancy). Tờ lịch bị quên là **bất thường khi sửa**.
- Cuốn sổ cạnh điện thoại là **bảng riêng** cho bác sĩ.
- "Xem trong sổ" là khóa ngoại.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Redundancy** | Một thông tin lưu ở nhiều nơi | Bốn tờ lịch cùng một số |
| **Anomaly (bất thường)** | Rắc rối sinh ra vì lặp lại | Sửa ba quên một |
| **Phụ thuộc hàm (X → Y)** | Biết X thì chắc chắn biết đúng một Y | Biết mã số sinh viên là biết tên |
| **Khóa ứng viên** | Bộ cột nhỏ nhất xác định được mọi cột khác | Mã sinh viên, hoặc số căn cước |
| **Thuộc tính khóa** | Cột nằm trong ít nhất một khóa ứng viên | |
| **Phân rã (decomposition)** | Tách một bảng thành nhiều bảng | Cắt tờ giấy lớn |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4 | Tách được bảng tới 3NF |
| **Lần hai** | 5, 7 | Hiểu BCNF, biết khi nào dừng |
| **Khi ôn phỏng vấn** | 6 | Làm bài thi: bao đóng, tìm khóa, phân rã |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Bảng "tất cả trong một" đau ở đâu?

Trung tâm Sao Mai ghi việc đăng ký vào **một** bảng:

```sql
CREATE TABLE big_table (
    student_id INT,
    student_name VARCHAR(20),
    class_id INT,
    course VARCHAR(20),
    teacher VARCHAR(20),
    teacher_phone VARCHAR(12),
    score INT,
    PRIMARY KEY (student_id, class_id)
);

INSERT INTO big_table VALUES
    (1, 'An',   10, 'Toán 9', 'Hoa', '0901', 8),
    (2, 'Bình', 10, 'Toán 9', 'Hoa', '0901', 7),
    (1, 'An',   20, 'IELTS',  'Nam', '0902', 9),
    (3, 'Chi',  30, 'Lý 9',   'Hoa', '0901', 6);

SELECT * FROM big_table;
```

**Kết quả:**

```text
Query OK, 4 rows affected

+------------+--------------+----------+--------+---------+---------------+-------+
| student_id | student_name | class_id | course | teacher | teacher_phone | score |
+------------+--------------+----------+--------+---------+---------------+-------+
|          1 | An           |       10 | Toán 9 | Hoa     | 0901          |     8 |
|          1 | An           |       20 | IELTS  | Nam     | 0902          |     9 |
|          2 | Bình         |       10 | Toán 9 | Hoa     | 0901          |     7 |
|          3 | Chi          |       30 | Lý 9   | Hoa     | 0901          |     6 |
+------------+--------------+----------+--------+---------+---------------+-------+
4 rows in set
```

**Bất thường khi sửa.** Cô Hoa đổi số. Ai đó sửa theo lớp 10 mà quên lớp 30:

```sql
UPDATE big_table SET teacher_phone = '0999' WHERE class_id = 10;

SELECT DISTINCT teacher, teacher_phone FROM big_table WHERE teacher = 'Hoa';
```

**Kết quả:**

```text
Query OK, 2 rows affected

+---------+---------------+
| teacher | teacher_phone |
+---------+---------------+
| Hoa     | 0999          |
| Hoa     | 0901          |
+---------+---------------+
2 rows in set
```

Một cô giáo, hai số điện thoại. Database không báo gì.

**Bất thường khi thêm.** Trung tâm mở lớp Hóa 9, chưa có ai đăng ký. Không ghi được, vì `student_id` là một phần của khóa chính, không được trống.

**Bất thường khi xóa.** Chi nghỉ học, xóa dòng của Chi:

```sql
DELETE FROM big_table WHERE student_id = 3;

SELECT COUNT(*) AS ly9_still_exists FROM big_table WHERE course = 'Lý 9';
```

**Kết quả:**

```text
Query OK, 1 row affected

+------------------+
| ly9_still_exists |
+------------------+
|                0 |
+------------------+
1 row in set
```

Xóa một học viên, mất luôn thông tin **lớp Lý 9 có tồn tại**.

![Ba bất thường: sửa sót, không thêm được, xóa mất oan](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-design/03-anomalies.png)

---

## 2. Phụ thuộc hàm: biết cái này thì biết cái kia

Viết `X → Y`, đọc: "biết X thì biết **đúng một** Y". Câu hỏi để kiểm tra: *có khi nào hai dòng cùng X mà khác Y không?* Không bao giờ thì có phụ thuộc.

| Phụ thuộc | Đúng không? |
| :--- | :--- |
| `student_id → student_name` | Đúng. Một mã chỉ của một người |
| `student_name → student_id` | **Không**. Hai bạn cùng tên An |
| `class_id → course, teacher` | Đúng |
| `teacher → teacher_phone` | Đúng, nếu mỗi giáo viên có một số và không trùng tên |
| `student_id, class_id → score` | Đúng. Phải biết **cả hai** mới biết điểm |

> [!WARNING]
> **Phụ thuộc hàm là luật của nghiệp vụ, không suy ra từ dữ liệu.** Bảng đang có 4 dòng và chưa ai trùng tên không có nghĩa là `student_name → student_id`. Phải **hỏi** người hiểu công việc.

---

## 3. 1NF: mỗi ô một giá trị

| student_id | name | phones |
| :--- | :--- | :--- |
| 1 | An | 0901, 0902 |

Tìm ai có số `0902`? `LIKE '%0902%'`, không dùng được index, và khớp nhầm cả `10902`. Vi phạm 1NF. Các dạng vi phạm khác: cột `phone1`, `phone2`, `phone3`, hoặc bảng không có khóa.

**Cách sửa:** bảng `student_phones(student_id, phone)`, mỗi số một dòng.

(Cột JSON có vi phạm không? Theo nghĩa chặt thì có. Trên thực tế: coi nó là **một** giá trị mà bạn không cần mở ra tìm bên trong thì ổn. Xem [bài JSON](../sql/14-json-data.md#6-cột-hay-json).)

---

## 4. 2NF và 3NF

### 4.1. 2NF: phụ thuộc vào CẢ khóa

Khóa của `big_table` là `(student_id, class_id)`. Nhưng `student_name` chỉ cần **một nửa** khóa: `student_id`. Đó là **phụ thuộc một phần**, và là lý do tên An lặp lại.

Tách những cột chỉ phụ thuộc một nửa ra:

```text
students    (student_id, student_name)
classes     (class_id, course, teacher, teacher_phone)
enrollments (student_id, class_id, score)
```

Khóa chỉ có **một cột** thì tự động đạt 2NF: không có "một nửa" nào để phụ thuộc.

### 4.2. 3NF: không phụ thuộc bắc cầu

Bảng `classes` còn lặp: `class_id → teacher → teacher_phone`. Số điện thoại phụ thuộc vào **giáo viên**, không phải vào lớp. Đi vòng qua một cột không phải khóa gọi là **phụ thuộc bắc cầu**. Tách tiếp:

```text
teachers    (teacher_id, teacher_name, teacher_phone)
classes     (class_id, course, teacher_id)
```

### 4.3. Kết quả, và kiểm tra lại

```sql
CREATE TABLE students (student_id INT PRIMARY KEY, student_name VARCHAR(20) NOT NULL);
CREATE TABLE teachers (teacher_id INT PRIMARY KEY, teacher_name VARCHAR(20) NOT NULL, teacher_phone VARCHAR(12) NOT NULL);
CREATE TABLE classes (class_id INT PRIMARY KEY, course VARCHAR(20) NOT NULL, teacher_id INT NOT NULL,
                      FOREIGN KEY (teacher_id) REFERENCES teachers (teacher_id));
CREATE TABLE enrollments (student_id INT, class_id INT, score INT, PRIMARY KEY (student_id, class_id),
                          FOREIGN KEY (student_id) REFERENCES students (student_id),
                          FOREIGN KEY (class_id) REFERENCES classes (class_id));

INSERT INTO students VALUES (1, 'An'), (2, 'Bình'), (3, 'Chi');
INSERT INTO teachers VALUES (1, 'Hoa', '0901'), (2, 'Nam', '0902');
INSERT INTO classes VALUES (10, 'Toán 9', 1), (20, 'IELTS', 2), (30, 'Lý 9', 1), (40, 'Hóa 9', 2);
INSERT INTO enrollments VALUES (1, 10, 8), (2, 10, 7), (1, 20, 9), (3, 30, 6);

UPDATE teachers SET teacher_phone = '0999' WHERE teacher_id = 1;
DELETE FROM enrollments WHERE student_id = 3;

SELECT c.class_id, c.course, t.teacher_name, t.teacher_phone, COUNT(e.student_id) AS students
FROM classes AS c
JOIN teachers AS t ON t.teacher_id = c.teacher_id
LEFT JOIN enrollments AS e ON e.class_id = c.class_id
GROUP BY c.class_id, c.course, t.teacher_name, t.teacher_phone;
```

**Kết quả:**

```text
Query OK, 3 rows affected

Query OK, 2 rows affected

Query OK, 4 rows affected

Query OK, 4 rows affected

Query OK, 1 row affected

Query OK, 1 row affected

+----------+--------+--------------+---------------+----------+
| class_id | course | teacher_name | teacher_phone | students |
+----------+--------+--------------+---------------+----------+
|       10 | Toán 9 | Hoa          | 0999          |        2 |
|       30 | Lý 9   | Hoa          | 0999          |        0 |
|       20 | IELTS  | Nam          | 0902          |        1 |
|       40 | Hóa 9  | Nam          | 0902          |        0 |
+----------+--------+--------------+---------------+----------+
4 rows in set
```

Ba vết đau đều khỏi: đổi số cô Hoa **một dòng** và cả hai lớp đều đúng, lớp Hóa 9 chưa ai học vẫn ghi được, Chi nghỉ mà lớp Lý 9 còn nguyên.

![Một bảng lớn được cắt thành bốn bảng nhỏ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-design/03-split.png)

| Dạng | Yêu cầu | Nhớ bằng |
| :--- | :--- | :--- |
| 1NF | Mỗi ô một giá trị, có khóa | "một ô một thứ" |
| 2NF | 1NF, và không cột nào phụ thuộc **một phần** của khóa | "cả khóa" |
| 3NF | 2NF, và không cột nào phụ thuộc **bắc cầu** | "không gì ngoài khóa" |

---

## 5. BCNF: khi 3NF vẫn còn lọt

Trung tâm có luật: mỗi giáo viên **chỉ dạy một môn**. Học viên học mỗi môn với **một** giáo viên.

| student | subject | teacher |
| :--- | :--- | :--- |
| An | Toán | Hoa |
| Bình | Toán | Hoa |
| An | Lý | Nam |

Phụ thuộc: `(student, subject) → teacher` và `teacher → subject`. Có hai khóa ứng viên: `(student, subject)` và `(student, teacher)`.

Bảng này đạt 3NF, vì `subject` là một phần của khóa nên được 3NF bỏ qua. Nhưng "Hoa dạy Toán" vẫn lặp lại.

**BCNF** chặt hơn: với **mọi** phụ thuộc `X → Y`, X phải là khóa (hoặc chứa khóa). `teacher → subject` mà `teacher` không phải khóa, nên vi phạm. Tách: `teacher_subjects(teacher, subject)` và `student_teachers(student, teacher)`.

**Cái giá:** luật "mỗi môn một giáo viên" không còn viết được bằng một `UNIQUE` nữa, vì `student` và `subject` nằm ở hai bảng. Đó là lý do đôi khi người ta dừng ở 3NF.

---

## 6. Bài thi ở trường: bao đóng, khóa, phân rã

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Bao đóng

**Bao đóng** của X, ký hiệu X⁺, là mọi cột suy ra được từ X. Cách làm: bắt đầu bằng chính X, đi qua danh sách phụ thuộc, vế trái có đủ thì thêm vế phải. Lặp tới khi không thêm được nữa.

Cho R(A, B, C, D, E) và F = { A → B, B → C, CD → E }. Tính A⁺ và (AD)⁺:

| Bước | A⁺ | (AD)⁺ |
| :---: | :--- | :--- |
| Bắt đầu | A | A, D |
| A → B | A, B | A, D, B |
| B → C | A, B, C | A, D, B, C |
| CD → E | thiếu D, không dùng được | A, D, B, C, **E** |
| Kết quả | {A, B, C} | {A, B, C, D, E}: **đủ hết** |

### 6.2. Tìm khóa

1. Cột **không** xuất hiện ở vế phải nào thì **bắt buộc** nằm trong mọi khóa. Ở đây: A và D.
2. Tính bao đóng của nhóm đó. (AD)⁺ đủ hết, vậy AD là khóa, và là khóa **duy nhất**.
3. Chưa đủ thì thử thêm từng cột còn lại, bắt đầu từ ít nhất.

### 6.3. Đang ở dạng chuẩn nào?

Khóa AD, các cột còn lại B, C, E không phải thuộc tính khóa.

- `A → B`: A là **một phần** của khóa. Vi phạm 2NF. Dừng ở **1NF**.

### 6.4. Tách về 3NF

Mỗi phụ thuộc thành một bảng, rồi kiểm tra có bảng nào chứa khóa chưa:

```text
R1(A, B)      từ A → B
R2(B, C)      từ B → C
R3(C, D, E)   từ CD → E
R4(A, D)      thêm vào, vì chưa bảng nào chứa khóa AD
```

Quên R4 thì ghép lại sẽ sinh ra **dòng ma**, không còn đúng bảng gốc.

### 6.5. Tách có mất thông tin không?

Tách R thành R1 và R2 **không mất thông tin** khi cột chung của hai bảng là **khóa** của ít nhất một trong hai. Thử tách sai:

```sql
CREATE TABLE r (student VARCHAR(10), class_id INT, teacher VARCHAR(10));
INSERT INTO r VALUES ('An', 10, 'Hoa'), ('Bình', 30, 'Hoa');

SELECT a.student, b.class_id, a.teacher
FROM (SELECT DISTINCT student, teacher FROM r) AS a
JOIN (SELECT DISTINCT teacher, class_id FROM r) AS b ON a.teacher = b.teacher
ORDER BY a.student, b.class_id;
```

**Kết quả:**

```text
Query OK, 2 rows affected

+---------+----------+---------+
| student | class_id | teacher |
+---------+----------+---------+
| An      |       10 | Hoa     |
| An      |       30 | Hoa     |
| Bình    |       10 | Hoa     |
| Bình    |       30 | Hoa     |
+---------+----------+---------+
4 rows in set
```

Bảng gốc 2 dòng, ghép lại ra 4. An chưa từng học lớp 30. Cột chung `teacher` không phải khóa của bảng nào cả.

---

## 7. Những chi tiết hay bị hỏi

### 7.1. Chuẩn hóa tới đâu thì đủ?

**3NF** cho hầu hết ứng dụng. Thiết kế tốt từ sơ đồ ER thì thường đã đạt 3NF mà không cần nghĩ: mỗi thực thể một bảng, mỗi thông tin nằm đúng chủ của nó.

### 7.2. Nhiều bảng thì `JOIN` nhiều, có chậm không?

`JOIN` theo khóa có index rất nhanh. Ba bốn bảng không phải là vấn đề. Đo thấy chậm thật thì mới nghĩ tới [phi chuẩn hóa](./04-denormalization.md).

### 7.3. Lưu giá vào chi tiết đơn hàng có vi phạm không?

Không. Giá sản phẩm **bây giờ** và giá **lúc bán** là hai thông tin khác nhau. Sản phẩm đổi giá thì đơn cũ không được đổi. Trông giống lặp, nhưng không phải.

### 7.4. Còn dạng nào cao hơn không?

4NF xử lý hai quan hệ nhiều nhiều **không liên quan** bị nhét chung một bảng: học viên có nhiều sở thích và nhiều số điện thoại, ghi chung sẽ phải nhân chéo. 5NF hiếm gặp. Cách tránh cả hai: mỗi quan hệ một bảng.

### 7.5. Địa chỉ `thành phố`, `mã bưu chính` có cần tách không?

Đúng lý thuyết thì mã bưu chính suy ra thành phố, phải tách. Thực tế ít ai làm, vì mã bưu chính hầu như không đổi. Chuẩn hóa để tránh **đau**, không phải để đạt điểm.

---

## 8. Đoán xem

### 8.1. Dạng chuẩn nào?

`order_items(order_id, product_id, product_name, quantity)`, khóa `(order_id, product_id)`.

<details>
<summary><b>Xem đáp án</b></summary>

**1NF.** `product_id → product_name` là phụ thuộc vào một nửa khóa. Tách `product_name` sang `products`. Trừ khi bạn cố ý lưu **tên lúc bán** để in lại hóa đơn cũ, khi đó nên đặt tên cột rõ ràng: `product_name_at_sale`.

</details>

### 8.2. Khóa là gì?

R(A, B, C), F = { A → B, B → C, C → A }.

<details>
<summary><b>Xem đáp án</b></summary>

**Ba** khóa: A, B và C. Mỗi cột đều suy ra được hai cột còn lại. Mọi cột đều là thuộc tính khóa, và mọi vế trái đều là khóa, nên đạt BCNF.

</details>

---

## 9. Tóm tắt nhanh

- Lặp dữ liệu gây ra ba bất thường: sửa sót, không thêm được, xóa mất oan.
- `X → Y`: cùng X thì luôn cùng Y. Đây là luật nghiệp vụ, phải hỏi.
- 1NF: mỗi ô một giá trị. 2NF: phụ thuộc cả khóa. 3NF: không phụ thuộc bắc cầu. BCNF: mọi vế trái đều là khóa.
- Bao đóng: bắt đầu từ X, thêm dần. Đủ mọi cột thì X chứa khóa.
- Tách không mất thông tin khi cột chung là khóa của một bên.
- Dừng ở 3NF cho hầu hết ứng dụng.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Tìm chỗ lặp

`books(isbn, title, author_id, author_name, publisher_id, publisher_address)`, khóa `isbn`. Đang ở dạng nào, tách thế nào?

<details>
<summary><b>Lời giải</b></summary>

Khóa một cột nên đạt 2NF. Vi phạm 3NF vì hai phụ thuộc bắc cầu: `isbn → author_id → author_name` và `isbn → publisher_id → publisher_address`.

```text
books      (isbn, title, author_id, publisher_id)
authors    (author_id, author_name)
publishers (publisher_id, publisher_address)
```

Nếu một sách có nhiều tác giả thì `author_id` cũng không đứng ở `books` được, phải có bảng `book_authors`.

</details>

### 10.2. Vừa: Phiếu khám bệnh

Phòng khám ghi: `visits(visit_id, patient_id, patient_name, doctor_id, doctor_name, room, date, drug_list)`. Mỗi bác sĩ ngồi cố định một phòng. Tách tới 3NF.

<details>
<summary><b>Lời giải</b></summary>

1. `drug_list` là danh sách trong một ô: vi phạm 1NF. Tách `visit_drugs(visit_id, drug_id, quantity)` và `drugs(drug_id, name)`.
2. Khóa `visit_id` một cột: qua 2NF.
3. Bắc cầu: `patient_id → patient_name`, `doctor_id → doctor_name, room`.

```text
patients    (patient_id, patient_name)
doctors     (doctor_id, doctor_name, room)
visits      (visit_id, patient_id, doctor_id, date)
drugs       (drug_id, name)
visit_drugs (visit_id, drug_id, quantity)
```

Hỏi thêm: "bác sĩ có bao giờ đổi phòng không, và có cần biết hôm đó khám ở phòng nào không?" Có thì `room` phải nằm trong `visits`.

</details>

### 10.3. Khó: Dạng đề thi

R(A, B, C, D, E, G), F = { AB → C, C → D, D → E, A → G }. (a) Tìm khóa. (b) Dạng chuẩn cao nhất. (c) Phân rã về 3NF, không mất thông tin.

<details>
<summary><b>Gợi ý</b></summary>

Cột nào không có mặt ở vế phải? Rồi soi từng phụ thuộc xem vế trái là gì so với khóa.

</details>

<details>
<summary><b>Lời giải</b></summary>

**(a)** Vế phải gồm C, D, E, G. Không có A, B, vậy mọi khóa đều chứa AB. (AB)⁺ = A, B, C, D, E, G: đủ. Khóa duy nhất: **AB**.

**(b)** `A → G`: A là một phần của khóa, G không phải thuộc tính khóa. Vi phạm 2NF, nên cao nhất là **1NF**.

**(c)**

```text
R1(A, B, C)   từ AB → C, chứa khóa AB
R2(C, D)      từ C → D
R3(D, E)      từ D → E
R4(A, G)      từ A → G
```

R1 đã chứa khóa nên không cần thêm bảng. Ghép lần lượt: R1 và R4 chung A (khóa của R4), R1 và R2 chung C (khóa của R2), rồi R3 chung D (khóa của R3). Lần nào cột chung cũng là khóa của một bên nên không mất thông tin. Mọi phụ thuộc đều nằm trọn trong một bảng nên cũng bảo toàn phụ thuộc.

</details>

---

## 11. Câu hỏi ôn tập

### Vì sao

<details>
<summary><b>Câu 1:</b> Chuẩn hóa để làm gì?</summary>

Để mỗi thông tin chỉ lưu một chỗ, tránh dữ liệu mâu thuẫn.

</details>

<details>
<summary><b>Câu 2:</b> Ba bất thường là gì?</summary>

Khi sửa, khi thêm, khi xóa.

</details>

<details>
<summary><b>Câu 3:</b> Bất thường khi sửa là gì?</summary>

Một thông tin nằm ở nhiều dòng, sửa sót một dòng là dữ liệu mâu thuẫn.

</details>

<details>
<summary><b>Câu 4:</b> Bất thường khi xóa là gì?</summary>

Xóa một dòng làm mất luôn thông tin khác không muốn xóa.

</details>

<details>
<summary><b>Câu 5:</b> Bất thường khi thêm là gì?</summary>

Không ghi được thông tin này vì thiếu thông tin kia.

</details>

### Phụ thuộc hàm

<details>
<summary><b>Câu 6:</b> <code>X → Y</code> nghĩa là gì?</summary>

Biết X thì xác định được đúng một Y.

</details>

<details>
<summary><b>Câu 7:</b> Kiểm tra <code>X → Y</code> bằng câu hỏi nào?</summary>

Có khi nào hai dòng cùng X mà khác Y không?

</details>

<details>
<summary><b>Câu 8:</b> Vì sao không suy ra phụ thuộc hàm từ dữ liệu đang có?</summary>

Dữ liệu hiện tại có thể chỉ tình cờ như vậy. Phụ thuộc là luật nghiệp vụ.

</details>

<details>
<summary><b>Câu 9:</b> <code>student_name → student_id</code> có đúng không?</summary>

Không, vì có thể trùng tên.

</details>

<details>
<summary><b>Câu 10:</b> Bao đóng của X là gì?</summary>

Mọi cột suy ra được từ X.

</details>

<details>
<summary><b>Câu 11:</b> Cột không xuất hiện ở vế phải nào thì sao?</summary>

Phải nằm trong mọi khóa.

</details>

<details>
<summary><b>Câu 12:</b> Khóa ứng viên là gì?</summary>

Bộ cột nhỏ nhất có bao đóng là toàn bộ các cột.

</details>

### Các dạng chuẩn

<details>
<summary><b>Câu 13:</b> 1NF yêu cầu gì?</summary>

Mỗi ô một giá trị, bảng có khóa.

</details>

<details>
<summary><b>Câu 14:</b> Cột <code>phone1</code>, <code>phone2</code>, <code>phone3</code> vi phạm gì?</summary>

Tinh thần của 1NF: một danh sách bị nhét vào nhiều cột.

</details>

<details>
<summary><b>Câu 15:</b> 2NF cấm điều gì?</summary>

Cột không khóa phụ thuộc vào một phần của khóa.

</details>

<details>
<summary><b>Câu 16:</b> Khóa chỉ có một cột thì sao?</summary>

Tự động đạt 2NF nếu đã đạt 1NF.

</details>

<details>
<summary><b>Câu 17:</b> 3NF cấm điều gì?</summary>

Phụ thuộc bắc cầu qua một cột không phải khóa.

</details>

<details>
<summary><b>Câu 18:</b> Câu thần chú của 3NF?</summary>

Khóa, cả khóa, và không gì ngoài khóa.

</details>

<details>
<summary><b>Câu 19:</b> BCNF chặt hơn 3NF ở đâu?</summary>

Mọi phụ thuộc đều phải có vế trái là khóa, kể cả khi vế phải là một phần của khóa.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao có khi dừng ở 3NF thay vì BCNF?</summary>

Tách về BCNF có thể làm mất khả năng giữ một luật bằng ràng buộc trong một bảng.

</details>

<details>
<summary><b>Câu 21:</b> 4NF xử lý chuyện gì?</summary>

Hai quan hệ nhiều nhiều độc lập bị ghi chung một bảng.

</details>

### Tách bảng

<details>
<summary><b>Câu 22:</b> Khi nào tách hai bảng không mất thông tin?</summary>

Khi cột chung là khóa của ít nhất một bảng.

</details>

<details>
<summary><b>Câu 23:</b> Tách sai thì ghép lại ra gì?</summary>

Có thêm những dòng không tồn tại trong bảng gốc.

</details>

<details>
<summary><b>Câu 24:</b> Cách tách về 3NF ở mức đề thi?</summary>

Mỗi phụ thuộc một bảng, thêm một bảng chứa khóa nếu chưa có.

</details>

<details>
<summary><b>Câu 25:</b> Bảo toàn phụ thuộc nghĩa là gì?</summary>

Mỗi phụ thuộc hàm kiểm tra được trong một bảng, không phải ghép bảng.

</details>

### Thực tế

<details>
<summary><b>Câu 26:</b> Phần lớn ứng dụng nên dừng ở dạng nào?</summary>

3NF.

</details>

<details>
<summary><b>Câu 27:</b> Lưu giá lúc bán trong chi tiết đơn hàng có phải là lặp dữ liệu không?</summary>

Không, giá lúc bán và giá hiện tại là hai thông tin khác nhau.

</details>

<details>
<summary><b>Câu 28:</b> <code>JOIN</code> nhiều bảng có luôn chậm không?</summary>

Không. Nối theo khóa có index rất nhanh.

</details>

<details>
<summary><b>Câu 29:</b> Vẽ sơ đồ ER tốt thì liên quan gì tới chuẩn hóa?</summary>

Mỗi thực thể một bảng thì thường đã đạt 3NF.

</details>

<details>
<summary><b>Câu 30:</b> Cột JSON có vi phạm 1NF không?</summary>

Theo nghĩa chặt thì có. Chấp nhận được khi coi nó là một giá trị không cần tìm bên trong.

</details>

---

| [« Bài 2: Từ bản vẽ thành bảng](./02-relational-mapping.md) | [Về đầu trang](#bài-3-mỗi-thông-tin-chỉ-ghi-một-chỗ-normalization) | [Bài 4: Phi chuẩn hóa »](./04-denormalization.md) |
| :--- | :---: | ---: |
