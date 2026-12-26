# Bài 8: Giao dịch (Transactions)

> **Database · SQL · Bài 8/16**
>
> Bài này nối tiếp [bài 7 về index](./07-indexes.md). Từ đầu tới giờ ta chỉ viết câu lệnh cho **một** người dùng. Bài này trả lời hai câu hỏi của hệ thống thật: **đang làm dở thì hỏng, dữ liệu sẽ ra sao?** và **nhiều người cùng sửa một dòng thì ai đúng?** Đây là phần được hỏi nhiều bậc nhất khi phỏng vấn backend, thường qua các tình huống như trừ tiền, bán hàng giới hạn, đăng ký tín chỉ.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích transaction và bốn tính chất ACID, kèm cơ chế đứng sau từng tính chất
- [x] Dùng đúng `COMMIT`, `ROLLBACK`, `SAVEPOINT`, và biết những lúc `ROLLBACK` không cứu được
- [x] Viết transaction trong Java với JDBC và `@Transactional`
- [x] Phân biệt bốn isolation level qua ví dụ chạy thật
- [x] Hiểu MVCC, phân biệt snapshot read và current read
- [x] Dùng `FOR UPDATE`, `FOR SHARE`, `SKIP LOCKED`, `NOWAIT` đúng chỗ
- [x] Nhận ra và sửa lost update, bán lố, write skew, bản ghi trùng
- [x] Giải thích vì sao có deadlock, cách tránh và cách thử lại
- [x] Biết khi nào chỉ cần database, khi nào mới cần Redis và hàng đợi

**Bản đồ bài học:**

```mermaid
mindmap
  root((Transaction))
    Cơ bản
      ACID
      COMMIT và ROLLBACK
      SAVEPOINT
      Các bẫy
    Đọc song song
      Isolation level
      MVCC
      Snapshot read
      Current read
    Khóa
      S và X
      FOR UPDATE
      Gap lock
      Deadlock
    Lỗi nghiệp vụ
      Lost update
      Bán lố
      Write skew
      Bản ghi trùng
    Thực chiến
      Đăng ký tín chỉ
      Redis và RabbitMQ
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Bài dài, nên chia làm ba buổi: mục 1 đến 5 (một người dùng), mục 6 đến 10 (nhiều người cùng đọc và ghi), mục 11 đến 15 (deadlock và tình huống thực tế).
> 2. **Phải tự mở hai cửa sổ** và gõ từng bước theo bảng. Nhìn thấy cửa sổ bên kia đứng im chờ, rồi chạy tiếp ngay khi bên này `COMMIT`, sẽ hiểu lock nhanh hơn đọc mười trang.
> 3. Khi dạy, cho hai người đóng vai Session A và Session B, mỗi người một máy.
> 4. Gặp tình huống nào cũng hỏi ba câu: **đọc bản nào? khóa dòng nào? chờ ai?**

> [!NOTE]
> Mọi câu lệnh và mọi bảng hai session trong bài đã được chạy thật trên **MySQL 8.0.46**, engine **InnoDB**. Chỗ nào dùng số liệu tham khảo mà tài liệu không tự đo thì có ghi rõ. Thời gian đo trên máy của bạn sẽ khác, hãy so sánh **tỷ lệ**.

> [!NOTE]
> **Kiến thức cần có trước:** `UPDATE` ở [bài 2](./02-data-manipulation.md) và index ở [bài 7](./07-indexes.md). Mục 5 cần biết Java cơ bản, chưa biết thì bỏ qua được.
>
> **Cách làm theo:** chạy script dữ liệu ở [mục 1](#1-chuẩn-bị-dữ-liệu) **một lần** trước khi gõ các ví dụ. Khối lệnh nào có những tên chung chung như `table_name`, `column1`, `condition` thì đó là **khuôn mẫu cú pháp** để đọc, không phải để chạy.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuẩn bị dữ liệu](#1-chuẩn-bị-dữ-liệu)
2. [Transaction là gì?](#2-transaction-là-gì)
3. [Cú pháp](#3-cú-pháp)
4. [Khi nào ROLLBACK không như bạn nghĩ?](#4-khi-nào-rollback-không-như-bạn-nghĩ)
5. [Transaction trong Java](#5-transaction-trong-java)
6. [Ba hiện tượng khi đọc song song](#6-ba-hiện-tượng-khi-đọc-song-song)
7. [Bốn isolation level](#7-bốn-isolation-level)
8. [MVCC: đọc không chặn ghi](#8-mvcc-đọc-không-chặn-ghi)
9. [Lock](#9-lock)
10. [Lost update: lỗi đọc, tính, ghi](#10-lost-update-lỗi-đọc-tính-ghi)
11. [Deadlock](#11-deadlock)
12. [Transaction dài](#12-transaction-dài)
13. [Race condition trong nghiệp vụ](#13-race-condition-trong-nghiệp-vụ)
14. [Thực chiến: đăng ký tín chỉ](#14-thực-chiến-đăng-ký-tín-chỉ)
15. [Khi database thành nút thắt: Redis và RabbitMQ](#15-khi-database-thành-nút-thắt-redis-và-rabbitmq)
16. [Lỗi thường gặp](#16-lỗi-thường-gặp)
17. [Tổng hợp cú pháp](#17-tổng-hợp-cú-pháp)
18. [Tóm tắt nhanh](#18-tóm-tắt-nhanh)
19. [Bài tập thực hành](#19-bài-tập-thực-hành)
20. [Câu hỏi ôn tập](#20-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bạn chuyển 500 nghìn cho Bình qua ứng dụng ngân hàng. Bên trong, máy chủ phải làm hai việc: **trừ** 500 nghìn của bạn, rồi **cộng** 500 nghìn cho Bình. Vừa trừ xong thì trung tâm dữ liệu mất điện.

500 nghìn đó đang ở đâu? Nếu lập trình viên không nghĩ tới chuyện này, câu trả lời là: **bốc hơi**.

**Transaction** là lời hứa của cơ sở dữ liệu: hoặc cả hai việc cùng xong, hoặc coi như chưa có gì xảy ra. Nửa sau của bài xử lý một rắc rối khác: chuyện gì xảy ra khi **hai người cùng bấm nút trong một khoảnh khắc**.

![Chuyển 500 nghìn cho bạn: tiền đã trừ bên này mà chưa cộng bên kia thì mất điện](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/08-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Giao dịch (transaction)** | Nhóm việc phải xong cùng nhau hoặc không xong gì cả | Một tay giao tiền, một tay giao hàng |
| `COMMIT` | Chốt, lưu vĩnh viễn | Ký tên |
| `ROLLBACK` | Hủy hết, quay về như cũ | Xé bản nháp |
| **Phiên làm việc (session)** | Một kết nối tới MySQL | Một khách đang đứng ở quầy |
| **Khóa (lock)** | Giữ chỗ để người khác không sửa cùng lúc | Khóa cửa phòng thử đồ |
| **Khóa chết (deadlock)** | Hai bên chờ nhau mãi mãi | Hai người nhường nhau ở cửa hẹp |
| **Isolation level** | Mức độ tách biệt giữa các giao dịch chạy cùng lúc | Phòng họp có vách kính hay tường kín |
| **Snapshot** | Ảnh chụp dữ liệu tại một thời điểm | Ảnh chụp bảng điểm lúc 9 giờ |
| **Race condition** | Kết quả sai vì hai việc chạy chen vào nhau | Hai người cùng đặt một ghế |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4.1 | Dùng `COMMIT`, `ROLLBACK` đúng lúc |
| **Lần hai** | 4.2, 4.3, 5, 6, 7, 8.1 đến 8.3, 9.1, 9.2, 10 | Hiểu chuyện gì xảy ra khi nhiều người cùng sửa |
| **Khi ôn phỏng vấn** | 8.4, 9.3 đến 9.5, 11 đến 15 | Deadlock, bán hàng giới hạn, đăng ký tín chỉ |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#19-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuẩn bị dữ liệu

### 1.1. Script tạo CSDL

Bài dùng CSDL mới tên `tx_demo`, gồm ba nhóm bảng:

| Nhóm | Bảng | Dữ liệu ban đầu |
| :--- | :--- | :--- |
| Mua hàng | `users`, `wallets`, `inventory`, `orders`, `order_items`, `coupons` | 5 người dùng, mỗi ví **1.000.000**. Sản phẩm 1 còn 100, sản phẩm 4 còn **1**, sản phẩm 5 **hết hàng** |
| Đặt lịch | `on_call`, `rooms`, `bookings` | Bác sĩ An và Bình cùng trực, 2 phòng họp |
| Tín chỉ | `students`, `courses`, `registrations` | 3 môn, mỗi môn 3 tín chỉ, 30 chỗ. Sinh viên 9001 đã đăng ký môn 1 |

<details>
<summary><b>Bấm để mở script tạo CSDL <code>tx_demo</code></b> (chép toàn bộ và chạy một lần)</summary>

```sql
DROP DATABASE IF EXISTS tx_demo;
CREATE DATABASE tx_demo CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE tx_demo;

-- Mua hàng
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL
);

CREATE TABLE wallets (
    user_id INT PRIMARY KEY,
    balance BIGINT NOT NULL,
    version INT NOT NULL DEFAULT 0,
    CONSTRAINT chk_balance CHECK (balance >= 0),
    CONSTRAINT fk_wallets_user FOREIGN KEY (user_id) REFERENCES users (id)
);

CREATE TABLE inventory (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(50) NOT NULL,
    stock INT NOT NULL,
    CONSTRAINT chk_stock CHECK (stock >= 0)
);

CREATE TABLE orders (
    id INT PRIMARY KEY,
    user_id INT NOT NULL,
    status VARCHAR(20) NOT NULL DEFAULT 'PROCESSING',
    CONSTRAINT fk_orders_user FOREIGN KEY (user_id) REFERENCES users (id)
);

CREATE TABLE order_items (
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    PRIMARY KEY (order_id, product_id),
    CONSTRAINT fk_items_order FOREIGN KEY (order_id) REFERENCES orders (id)
);

CREATE TABLE coupons (
    code VARCHAR(20) PRIMARY KEY,
    remaining INT NOT NULL
);

-- Lịch trực và phòng họp
CREATE TABLE on_call (
    doctor VARCHAR(20) PRIMARY KEY,
    shift_date DATE NOT NULL,
    is_on_call TINYINT NOT NULL
);

CREATE TABLE rooms (
    id INT PRIMARY KEY,
    name VARCHAR(20) NOT NULL
);

CREATE TABLE bookings (
    id INT AUTO_INCREMENT PRIMARY KEY,
    room_id INT NOT NULL,
    start_at DATETIME NOT NULL,
    end_at DATETIME NOT NULL,
    booked_by VARCHAR(20) NOT NULL,
    INDEX idx_bookings_room (room_id, start_at)
);

-- Đăng ký tín chỉ
CREATE TABLE students (
    id INT PRIMARY KEY
);

CREATE TABLE courses (
    id INT PRIMARY KEY,
    credits INT NOT NULL,
    capacity INT NOT NULL,
    enrolled INT NOT NULL DEFAULT 0,
    version INT NOT NULL DEFAULT 0
);

CREATE TABLE registrations (
    id INT AUTO_INCREMENT PRIMARY KEY,
    student_id INT NOT NULL,
    course_id INT NOT NULL,
    INDEX idx_registrations_student (student_id)
);

-- Thủ tục đưa dữ liệu về trạng thái ban đầu
DELIMITER //
CREATE PROCEDURE reset_data()
BEGIN
    SET FOREIGN_KEY_CHECKS = 0;
    TRUNCATE users;
    TRUNCATE wallets;
    TRUNCATE inventory;
    TRUNCATE orders;
    TRUNCATE order_items;
    TRUNCATE coupons;
    TRUNCATE on_call;
    TRUNCATE rooms;
    TRUNCATE bookings;
    TRUNCATE students;
    TRUNCATE courses;
    TRUNCATE registrations;
    SET FOREIGN_KEY_CHECKS = 1;

    INSERT INTO users (id, name) VALUES
        (1, 'An'), (2, 'Binh'), (3, 'Chi'), (4, 'Dung'), (5, 'Hoa');
    INSERT INTO wallets (user_id, balance)
        SELECT id, 1000000 FROM users;
    INSERT INTO inventory (product_id, product_name, stock) VALUES
        (1, 'T-shirt', 100), (4, 'Phone', 1), (5, 'Laptop', 0);
    INSERT INTO orders (id, user_id, status) VALUES
        (101, 1, 'PENDING'), (102, 2, 'PENDING'), (103, 1, 'PENDING'),
        (104, 3, 'PENDING'), (105, 2, 'PENDING'), (106, 4, 'PENDING'),
        (107, 5, 'PAID');
    INSERT INTO coupons (code, remaining) VALUES ('FREESHIP', 5);
    INSERT INTO on_call (doctor, shift_date, is_on_call) VALUES
        ('An', '2026-10-10', 1), ('Binh', '2026-10-10', 1);
    INSERT INTO rooms (id, name) VALUES (1, 'Room A'), (2, 'Room B');
    INSERT INTO students (id) VALUES (9001), (9002);
    INSERT INTO courses (id, credits, capacity) VALUES
        (1, 3, 30), (2, 3, 30), (3, 3, 30);
    INSERT INTO registrations (student_id, course_id) VALUES (9001, 1);
    UPDATE courses SET enrolled = 1 WHERE id = 1;
END //
DELIMITER ;

CALL reset_data();
```

</details>

Cuối script là thủ tục `reset_data()`. Vì ví dụ nào cũng sửa dữ liệu, **trước mỗi ví dụ hãy chạy**:

```sql
CALL reset_data();
```

> Dữ liệu được giữ rất ít để bạn dễ theo dõi từng con số thay đổi: mỗi ví đúng 1.000.000, chỉ một chiếc điện thoại, chỉ hai bác sĩ.

### 1.2. Mở hai session

Mỗi **kết nối** tới MySQL là một **session** riêng. Để thử các ví dụ song song, bạn cần hai kết nối:

- Dòng lệnh: mở hai cửa sổ, cùng chạy `mysql -u root -p tx_demo`.
- MySQL Workbench: bấm vào kết nối hai lần ở màn hình chính để có hai tab kết nối. Hai tab query trong **cùng một kết nối** vẫn là một session.
- DataGrip, DBeaver: mở hai console và chọn hai session khác nhau.

Các ví dụ song song được viết thành bảng như sau, chạy lần lượt từ trên xuống:

- Hai ô cùng một hàng: chạy A trước, B sau.
- `→` là kết quả. `→ đang chờ...` nghĩa là câu lệnh bị treo, chờ session kia.
- `→ hết chờ` nghĩa là câu lệnh đang treo vừa chạy xong, nhờ việc session kia làm ở hàng đó.

---

## 2. Transaction là gì?

### 2.1. Vấn đề

Mua một sản phẩm giá 500.000 cần ba câu lệnh: trừ tiền trong ví, trừ hàng trong kho, tạo đơn hàng. Nếu máy chủ mất điện ngay sau câu đầu tiên, khách **mất tiền mà không có đơn**.

**Transaction** (giao dịch) là một nhóm câu lệnh được database coi là **một đơn vị**: hoặc tất cả thành công, hoặc không câu nào để lại dấu vết.

![Ba bước mua hàng nằm trong một transaction, COMMIT giữ lại cả ba, ROLLBACK hoàn tác cả ba](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/08-idea.png)

> [!TIP]
> **Hình dung dễ nhớ:** transaction giống lúc bạn soạn giỏ hàng ở quầy thu ngân. Trong lúc thanh toán, bạn có thể đổi ý và trả lại toàn bộ (`ROLLBACK`). Khi hóa đơn đã in ra (`COMMIT`) thì giao dịch là chính thức, không thể "coi như chưa có".

### 2.2. ACID: bốn cam kết

| Chữ | Tên | Cam kết | Ví dụ | Cơ chế trong InnoDB |
| :---: | :--- | :--- | :--- | :--- |
| **A** | Atomicity (nguyên tử) | Tất cả hoặc không gì cả | Trừ tiền xong mà trừ kho lỗi thì `ROLLBACK` trả lại đủ tiền | **Undo log** |
| **C** | Consistency (nhất quán) | Dữ liệu luôn thỏa các ràng buộc | `CHECK (stock >= 0)` không cho kho âm | Ràng buộc, **cộng với** logic đúng của ứng dụng |
| **I** | Isolation (cô lập) | Chạy song song không giẫm chân nhau | Không đọc phải số tiền mà người khác chưa chốt | **MVCC** và **lock** |
| **D** | Durability (bền vững) | Đã `COMMIT` thì sự cố cũng không mất | Đã báo "đặt hàng thành công" thì mất điện xong đơn vẫn còn | **Redo log** ghi xuống đĩa |

Bảng này là bản tóm tắt. [Bài 9](./09-acid.md) đi sâu từng chữ, kèm thí nghiệm tắt ngang máy chủ MySQL trước và sau `COMMIT`.

Hai điều hay bị hiểu nhầm:

- **C** không tự nhiên mà có. Database chỉ giữ được những luật bạn đã **khai báo** (khóa chính, khóa ngoại, `CHECK`, `UNIQUE`). Luật "mỗi sinh viên tối đa 6 tín chỉ" không khai báo thì database không biết, ứng dụng phải tự lo.
- **I** không phải lúc nào cũng tuyệt đối. Nó có **bốn mức**, mức mặc định vẫn để lọt một số lỗi. Từ mục 6 trở đi là về chữ I này.

### 2.3. Undo log và redo log

![Mỗi lần sửa dòng, InnoDB ghi giá trị cũ vào undo log và thay đổi mới vào redo log](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/08-logs.png)

| | Undo log | Redo log |
| :--- | :--- | :--- |
| Ghi gì | Cách quay về **giá trị cũ** | **Thay đổi mới** đã thực hiện |
| Dùng khi | `ROLLBACK`, và cho người khác đọc bản cũ (MVCC) | Khởi động lại sau sự cố, làm lại những gì đã `COMMIT` |
| Phục vụ | Atomicity, Isolation | Durability |

Khi `COMMIT`, InnoDB không cần ghi ngay cả trang dữ liệu 16 KB xuống đĩa. Nó chỉ cần ghi redo log, ngắn và ghi nối đuôi nên nhanh. Trang dữ liệu được ghi sau. Nếu mất điện giữa chừng, lúc khởi động lại MySQL đọc redo log để làm lại phần còn thiếu, rồi dùng undo log để hủy những transaction chưa kịp `COMMIT`.

> [!NOTE]
> Độ bền này đúng với cấu hình mặc định `innodb_flush_log_at_trx_commit = 1`. Đặt thành `0` hoặc `2` thì ghi nhanh hơn nhưng có thể mất khoảng một giây giao dịch cuối khi máy chủ sập.

---

## 3. Cú pháp

### 3.1. autocommit

Mặc định MySQL bật `autocommit`: **mỗi câu lệnh lẻ là một transaction**, chạy xong là `COMMIT` ngay. Vì vậy những bài trước không cần viết `COMMIT` mà dữ liệu vẫn được lưu.

```sql
SELECT @@autocommit;
-- → 1
```

Mặc định như vậy là hợp lý: một câu lệnh lẻ tự nó đã an toàn (`UPDATE` 100 dòng mà lỗi ở dòng 50 thì cả câu được hoàn tác), và `COMMIT` ngay giúp nhả khóa sớm.

### 3.2. Gom nhiều câu thành một đơn vị

```sql
START TRANSACTION;
UPDATE wallets SET balance = balance - 500000 WHERE user_id = 1;
-- → 1 row
UPDATE inventory SET stock = stock - 1 WHERE product_id = 1;
-- → 1 row
INSERT INTO orders (id, user_id) VALUES (201, 1);
-- → 1 row
COMMIT;                          -- hoặc ROLLBACK;
SELECT balance FROM wallets WHERE user_id = 1;
-- → 500000
SELECT stock FROM inventory WHERE product_id = 1;
-- → 99
```

| Lệnh | Tác dụng |
| :--- | :--- |
| `START TRANSACTION` (hoặc `BEGIN`) | Mở transaction |
| `COMMIT` | Ghi vĩnh viễn, nhả toàn bộ khóa |
| `ROLLBACK` | Hoàn tác tất cả, nhả toàn bộ khóa |
| `SAVEPOINT x` | Đánh dấu một mốc |
| `ROLLBACK TO SAVEPOINT x` | Hoàn tác về mốc, transaction **vẫn đang mở** |
| `SET autocommit = 0` | Mọi câu sau đó đều nằm trong transaction cho tới khi `COMMIT`. Dễ quên, không khuyến khích |

> [!WARNING]
> Đang ở trong transaction mà gõ `START TRANSACTION` lần nữa thì transaction cũ bị **`COMMIT` ngầm**, không phải lồng nhau. MySQL không có transaction lồng nhau, muốn "lùi một phần" thì dùng `SAVEPOINT`.

### 3.3. SAVEPOINT: bỏ một món, giữ cả đơn

![Dòng thời gian của một đơn hàng: tạo đơn, thêm áo thun, cắm mốc before_laptop, thêm laptop bị lỗi rồi lùi về mốc và commit](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/08-savepoint.png)

Khách mua hai món, laptop đã hết hàng. Ta muốn bỏ riêng laptop, vẫn giữ áo thun:

```sql
START TRANSACTION;
INSERT INTO orders (id, user_id) VALUES (201, 1);
-- → 1 row
UPDATE inventory SET stock = stock - 1 WHERE product_id = 1;
-- → 1 row
INSERT INTO order_items (order_id, product_id, quantity) VALUES (201, 1, 1);
-- → 1 row

SAVEPOINT before_laptop;
INSERT INTO order_items (order_id, product_id, quantity) VALUES (201, 5, 1);
-- → 1 row
UPDATE inventory SET stock = stock - 1 WHERE product_id = 5;
-- → ERROR 3819: Check constraint 'chk_stock' is violated.

ROLLBACK TO SAVEPOINT before_laptop;
COMMIT;
SELECT order_id, product_id FROM order_items;
-- → (201, 1)
SELECT product_id, stock FROM inventory;
-- → (1, 99); (4, 1); (5, 0)
```

Dòng `(201, 5)` đã chèn thành công nhưng biến mất sau `ROLLBACK TO SAVEPOINT`. Đơn hàng chỉ còn áo thun, kho áo thun còn 99.

**Dùng khi nào?**

- Nhập file nhiều dòng: dòng nào lỗi thì bỏ qua dòng đó, chạy tiếp.
- Giỏ hàng nhiều món: món hết hàng thì bỏ, các món khác vẫn đặt.
- Framework cần giả lập transaction lồng nhau, như `Propagation.NESTED` của Spring.

---

## 4. Khi nào ROLLBACK không như bạn nghĩ?

### 4.1. Lỗi giữa chừng không tự rollback

Đây là hiểu lầm phổ biến nhất: tưởng rằng có một câu lỗi thì cả transaction tự hủy.

![Sau khi trừ tiền thành công và trừ kho bị lỗi, đi tiếp bằng COMMIT thì khách mất tiền, bằng ROLLBACK thì ví về lại 1.000.000](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/08-error-midway.png)

```sql
START TRANSACTION;
UPDATE wallets SET balance = balance - 500000 WHERE user_id = 1;
-- → 1 row
UPDATE inventory SET stock = stock - 2 WHERE product_id = 4;      -- kho chỉ còn 1
-- → ERROR 3819: Check constraint 'chk_stock' is violated.
SELECT balance FROM wallets WHERE user_id = 1;
-- → 500000
ROLLBACK;
SELECT balance FROM wallets WHERE user_id = 1;
-- → 1000000
```

Sau lỗi 3819, tiền **vẫn đang bị trừ** và transaction **vẫn đang mở**. Nếu lúc này ứng dụng gọi `COMMIT`, khách mất tiền mà không có hàng. Chỉ có `ROLLBACK` mới trả lại đủ.

| Lỗi | Bị hoàn tác | Transaction còn mở? |
| :--- | :--- | :---: |
| Vi phạm `CHECK`, khóa ngoại, trùng khóa (1062) | Chỉ câu lỗi | Có |
| **1205** Lock wait timeout | Chỉ câu lỗi | Có |
| **1213** Deadlock | **Toàn bộ** transaction | Không |

> [!IMPORTANT]
> **Quy tắc:** gặp lỗi nào cũng `ROLLBACK` trước, rồi mới quyết định báo lỗi hay thử lại. Không cần nhớ lỗi nào hoàn tác tới đâu.

> [!WARNING]
> Bẫy ít người để ý với lỗi 1213: transaction đã **kết thúc**, nhưng kết nối vẫn dùng được. Nếu ứng dụng nuốt lỗi rồi chạy tiếp câu sau, với `autocommit = 1` câu đó sẽ được **lưu ngay lập tức** như một câu lẻ, và `ROLLBACK` ở cuối không hoàn tác được gì. Kết quả là chỉ có nửa sau của nghiệp vụ được ghi.

### 4.2. DDL gây COMMIT ngầm

```sql
START TRANSACTION;
UPDATE wallets SET balance = balance - 100000 WHERE user_id = 2;
-- → 1 row
CREATE TABLE temp_report (id INT);        -- MySQL tự COMMIT ở đây
ROLLBACK;                                 -- không còn gì để hoàn tác
SELECT balance FROM wallets WHERE user_id = 2;
-- → 900000
DROP TABLE temp_report;
```

`CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` đều tự `COMMIT` transaction đang mở. Đừng đặt chúng chung với nghiệp vụ. (`CREATE TEMPORARY TABLE` là ngoại lệ, không gây `COMMIT` ngầm.)

### 4.3. Bảng không hỗ trợ transaction

Engine `MEMORY` và `MyISAM` không có transaction:

```sql
CREATE TABLE audit_memory (message VARCHAR(50)) ENGINE = MEMORY;
START TRANSACTION;
UPDATE wallets SET balance = balance - 200000 WHERE user_id = 3;
-- → 1 row
INSERT INTO audit_memory (message) VALUES ('user 3 withdrew 200000');
-- → 1 row
ROLLBACK;
SHOW WARNINGS;
-- → (Warning, 1196, Some non-transactional changed tables couldn't be rolled back)
SELECT balance FROM wallets WHERE user_id = 3;
-- → 1000000
SELECT message FROM audit_memory;
-- → user 3 withdrew 200000
DROP TABLE audit_memory;
```

Ví được hoàn lại nhưng dòng nhật ký **vẫn còn**, ghi lại một lần rút tiền chưa từng xảy ra. Dữ liệu quan trọng luôn dùng **InnoDB** (engine mặc định).

> [!NOTE]
> Giá trị `AUTO_INCREMENT` cũng không được trả lại khi `ROLLBACK`. Vì vậy cột `id` bị nhảy số là chuyện bình thường, đừng dùng nó để đếm.

---

## 5. Transaction trong Java

### 5.1. JDBC: commit ở cuối try, rollback trong catch

![So sánh hai đoạn code: commit trong finally lưu luôn phần dở dang, commit cuối try thì lỗi sẽ nhảy tới rollback](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/08-java-commit.png)

Lỗi kinh điển khi viết transaction bằng Java là đặt `commit()` trong `finally`:

```java
// SAI: lỗi hay không lỗi đều commit
conn.setAutoCommit(false);
try {
    withdraw(conn);
    takeStock(conn);          // ném lỗi 3819
} catch (SQLException e) {
    log(e);                   // nuốt lỗi
} finally {
    conn.commit();            // lưu luôn phần đã trừ tiền
}
```

Khuôn đúng:

```java
static void buy(Connection conn, int userId, int productId, long price) throws SQLException {
    conn.setAutoCommit(false);                    // bắt đầu gom câu lệnh
    try {
        int paid = update(conn,
                "UPDATE wallets SET balance = balance - ? WHERE user_id = ? AND balance >= ?",
                price, userId, price);
        if (paid == 0) {
            throw new IllegalStateException("Not enough money");
        }
        int taken = update(conn,
                "UPDATE inventory SET stock = stock - 1 WHERE product_id = ? AND stock >= 1",
                productId);
        if (taken == 0) {
            throw new IllegalStateException("Out of stock");
        }
        conn.commit();                            // chỉ tới đây khi mọi câu đều ổn
    } catch (SQLException | RuntimeException e) {
        conn.rollback();                          // hoàn tác tất cả
        throw e;                                  // báo cho nơi gọi biết
    } finally {
        conn.setAutoCommit(true);                 // trả connection về trạng thái ban đầu
    }
}

static int update(Connection conn, String sql, Object... params) throws SQLException {
    try (PreparedStatement ps = conn.prepareStatement(sql)) {
        for (int i = 0; i < params.length; i++) {
            ps.setObject(i + 1, params[i]);
        }
        return ps.executeUpdate();                // số dòng bị ảnh hưởng
    }
}
```

Gọi `buy(conn, 1, 4, 500000)` hai lần (sản phẩm 4 chỉ còn 1 cái):

```text
First buy:  500000
Second buy: Out of stock, balance 500000
```

Lần thứ hai đã trừ tiền xong mới biết hết hàng, nhưng `rollback()` trả lại nên số dư vẫn là 500.000.

Ba điểm cần nhớ:

- **`commit()` là dòng cuối cùng của `try`**.
- **Kiểm tra số dòng bị ảnh hưởng.** `UPDATE` không khớp dòng nào thì **không phải là lỗi**, chỉ trả về `0`.
- Mọi câu lệnh phải chạy trên **cùng một `Connection`**. Mỗi hàm tự mở kết nối riêng thì không còn là một transaction.

### 5.2. Spring: @Transactional

Trong dự án Spring Boot, bạn chỉ cần đặt `@Transactional` lên phương thức của lớp service. Spring tự mở transaction trước khi vào, `commit` khi phương thức trả về bình thường, `rollback` khi có lỗi thoát ra ngoài. Nhưng có bốn cái bẫy hay bị hỏi. Ở mỗi trường hợp dưới đây, phương thức trừ 100.000 từ ví 1.000.000 rồi gặp lỗi:

| Trường hợp | Số dư sau đó | Đã rollback? |
| :--- | ---: | :---: |
| `@Transactional`, ném `IllegalStateException` (unchecked) | 1.000.000 | Có |
| `@Transactional`, ném `Exception` (**checked**) | 900.000 | **Không** |
| `@Transactional(rollbackFor = Exception.class)`, ném `Exception` | 1.000.000 | Có |
| Bắt lỗi SQL bằng `try/catch` bên trong rồi bỏ qua | 900.000 | **Không** |
| Phương thức thường trong cùng lớp gọi `this.method()` có `@Transactional` | 900.000 | **Không** |

- **Checked exception không gây rollback** theo mặc định, chỉ `RuntimeException` và `Error` mới gây.
- **Nuốt lỗi** thì Spring tưởng mọi thứ ổn và `commit`. Đây chính là lỗi ở mục 4.1.
- **Tự gọi trong cùng lớp**: `@Transactional` hoạt động nhờ một đối tượng bọc ngoài (proxy). Gọi `this.method()` đi thẳng vào bên trong, bỏ qua lớp bọc, nên không có transaction nào được mở. Cách sửa phổ biến là chuyển phương thức đó sang một service khác.

> [!NOTE]
> Bảng trên chạy thật với Spring Framework 4.3 (phần spring-jdbc và spring-tx). Các quy tắc mặc định này vẫn giữ trong Spring 6 và Spring Boot 3.

---

## 6. Ba hiện tượng khi đọc song song

Từ đây là chữ **I** trong ACID. Khi nhiều transaction chạy cùng lúc, một transaction có thể gặp ba hiện tượng:

![Dirty read đọc dữ liệu chưa commit, non-repeatable read đọc một dòng ra hai giá trị, phantom read thấy thêm dòng mới](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/08-anomalies.png)

| Hiện tượng | Nghĩa là | Ví dụ | Hậu quả |
| :--- | :--- | :--- | :--- |
| **Dirty read** | Đọc dữ liệu người khác **chưa `COMMIT`** | Thấy ví có thêm 50 triệu, sau đó lần nạp tiền bị `ROLLBACK` | Quyết định dựa trên dữ liệu không tồn tại |
| **Non-repeatable read** | Đọc **cùng một dòng** hai lần ra hai giá trị | Báo cáo đọc tổng, rồi đọc chi tiết, ở giữa có người nạp tiền | Tổng không khớp chi tiết |
| **Phantom read** | Cùng điều kiện, lần sau **xuất hiện dòng mới** | Đếm lớp có 29 sinh viên, đếm lại thành 30 | Quyết định dựa trên số đếm đã cũ |

Phân biệt hai loại sau: non-repeatable read là dòng cũ **bị sửa hoặc xóa**, phantom read là có **dòng mới chen vào**.

---

## 7. Bốn isolation level

### 7.1. Bảng tổng quan

![Bốn bậc thang từ READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ là mặc định của MySQL, tới SERIALIZABLE](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/08-isolation-levels.png)

| Level | Dirty read | Non-repeatable read | Phantom read | InnoDB làm thế nào |
| :--- | :---: | :---: | :---: | :--- |
| `READ UNCOMMITTED` | Có | Có | Có | Đọc thẳng bản mới nhất, kể cả chưa `COMMIT` |
| `READ COMMITTED` (RC) | Không | Có | Có | **Mỗi câu** `SELECT` chụp một snapshot mới |
| `REPEATABLE READ` (RR), **mặc định** | Không | Không | Không (*) | Chụp snapshot **một lần**, dùng tới hết transaction |
| `SERIALIZABLE` | Không | Không | Không | Như RR, và mọi `SELECT` trong transaction tự thêm `FOR SHARE` |

(*) Đúng khi chỉ dùng `SELECT` thường. Trộn với `FOR UPDATE` thì vẫn thấy dòng mới, xem [mục 8.4](#84-trộn-hai-kiểu-đọc-dòng-ma-xuất-hiện).

Level càng cao thì càng ít bất ngờ, nhưng càng phải chờ nhiều và dễ deadlock. MySQL mặc định là RR, còn PostgreSQL, Oracle, SQL Server mặc định là RC.

```sql
SELECT @@transaction_isolation;
-- → REPEATABLE-READ

SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;     -- cho session này
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;               -- chỉ cho transaction kế tiếp
```

Mỗi ví dụ dưới đây cho thấy một level sửa được lỗi gì của level thấp hơn. Trước khi chạy, đặt level ở **cả hai** session.

### 7.2. READ UNCOMMITTED: đọc phải tiền chưa từng tồn tại

A nạp tiền, B là chương trình đọc số dư để nâng hạn mức thẻ. Ở **`READ UNCOMMITTED`**:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` |  |
| 2 | `UPDATE wallets`<br>`SET balance = balance + 50000000`<br>`WHERE user_id = 1;`<br>→ 1 row |  |
| 3 |  | `SELECT balance FROM wallets`<br>`WHERE user_id = 1;`<br>→ 51000000 |
| 4 | `ROLLBACK;` |  |
| 5 |  | `SELECT balance FROM wallets`<br>`WHERE user_id = 1;`<br>→ 1000000 |

Ở bước 3, B thấy 51 triệu và nâng hạn mức cho một khoản tiền không hề có. Lặp lại với **`READ COMMITTED`**:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` |  |
| 2 | `UPDATE wallets`<br>`SET balance = balance + 50000000`<br>`WHERE user_id = 1;`<br>→ 1 row |  |
| 3 |  | `SELECT balance FROM wallets`<br>`WHERE user_id = 1;`<br>→ 1000000 |
| 4 | `ROLLBACK;` |  |

B chỉ thấy dữ liệu đã `COMMIT`, và **không phải chờ A**. `READ UNCOMMITTED` gần như không bao giờ nên dùng.

### 7.3. READ COMMITTED: tổng không khớp chi tiết

A làm báo cáo cuối ngày, gồm tổng rồi tới chi tiết. Ở **`READ COMMITTED`**:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` |  |
| 2 | `SELECT SUM(balance)`<br>`FROM wallets;`<br>→ 5000000 |  |
| 3 |  | `UPDATE wallets`<br>`SET balance = balance + 500000`<br>`WHERE user_id = 3;`<br>→ 1 row |
| 4 | `SELECT user_id, balance`<br>`FROM wallets ORDER BY user_id;`<br>→ (1, 1000000); (2, 1000000); (3, 1500000); (4, 1000000); (5, 1000000) |  |
| 5 | `COMMIT;` |  |

Tổng ghi 5.000.000 nhưng cộng chi tiết ra 5.500.000. Cùng các bước đó ở **`REPEATABLE READ`**:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` |  |
| 2 | `SELECT SUM(balance)`<br>`FROM wallets;`<br>→ 5000000 |  |
| 3 |  | `UPDATE wallets`<br>`SET balance = balance + 500000`<br>`WHERE user_id = 3;`<br>→ 1 row |
| 4 | `SELECT user_id, balance`<br>`FROM wallets ORDER BY user_id;`<br>→ (1, 1000000); (2, 1000000); (3, 1000000); (4, 1000000); (5, 1000000) |  |
| 5 | `COMMIT;` |  |

Mọi câu đọc của A nhìn cùng một thời điểm nên số liệu khớp. Đây là lý do `mysqldump --single-transaction` dùng RR để sao lưu khi hệ thống vẫn đang chạy.

### 7.4. REPEATABLE READ: vẫn lọt lỗi vượt tín chỉ

Luật: mỗi sinh viên tối đa **6 tín chỉ**. Sinh viên 9001 đang có 3, gửi hai yêu cầu đăng ký cùng lúc. Ở **`REPEATABLE READ`**:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT SUM(c.credits)`<br>`FROM registrations r`<br>`JOIN courses c ON c.id = r.course_id`<br>`WHERE r.student_id = 9001;`<br>→ 3 | `SELECT SUM(c.credits)`<br>`FROM registrations r`<br>`JOIN courses c ON c.id = r.course_id`<br>`WHERE r.student_id = 9001;`<br>→ 3 |
| 3 | `INSERT INTO registrations`<br>`(student_id, course_id)`<br>`VALUES (9001, 2);`<br>→ 1 row |  |
| 4 |  | `INSERT INTO registrations`<br>`(student_id, course_id)`<br>`VALUES (9001, 3);`<br>→ 1 row |
| 5 | `COMMIT;` | `COMMIT;` |
| 6 | `SELECT SUM(c.credits)`<br>`FROM registrations r`<br>`JOIN courses c ON c.id = r.course_id`<br>`WHERE r.student_id = 9001;`<br>→ 9 |  |

Cả hai đều thấy 3 tín chỉ nên đều cho đăng ký, kết quả là **9 tín chỉ**. Hai bên ghi hai dòng khác nhau nên không ai chặn ai. Ở **`SERIALIZABLE`**:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT SUM(c.credits)`<br>`FROM registrations r`<br>`JOIN courses c ON c.id = r.course_id`<br>`WHERE r.student_id = 9001;`<br>→ 3 | `SELECT SUM(c.credits)`<br>`FROM registrations r`<br>`JOIN courses c ON c.id = r.course_id`<br>`WHERE r.student_id = 9001;`<br>→ 3 |
| 3 | `INSERT INTO registrations`<br>`(student_id, course_id)`<br>`VALUES (9001, 2);`<br>→ **đang chờ...** |  |
| 4 | → hết chờ: 1 row | `INSERT INTO registrations`<br>`(student_id, course_id)`<br>`VALUES (9001, 3);`<br>→ **ERROR 1213** |
| 5 | `COMMIT;` |  |

`SELECT` ở level này tự khóa vùng dữ liệu đã đọc. A chờ B, B lại chờ A, thành [deadlock](#11-deadlock), B bị hủy. Khi B thử lại, nó đọc thấy đủ 6 tín chỉ và từ chối đúng luật.

Thực tế ít ai dùng `SERIALIZABLE` vì hay deadlock. Cách phổ biến là giữ RR (hoặc RC) và chủ động khóa đúng chỗ cần khóa, xem [mục 13.5](#135-khóa-dòng-đại-diện).

> [!NOTE]
> `SERIALIZABLE` chỉ tự khóa khi `SELECT` nằm **trong transaction**. Một câu `SELECT` lẻ ở chế độ `autocommit` vẫn đọc snapshot, không khóa gì.

---

## 8. MVCC: đọc không chặn ghi

### 8.1. Nhiều phiên bản của một dòng

Ở mục 7.2, A đang sửa dòng mà B vẫn đọc được ngay. Đó là nhờ **MVCC** (Multi-Version Concurrency Control): InnoDB giữ **nhiều phiên bản** của mỗi dòng. Câu `UPDATE` không xóa mất giá trị cũ, giá trị cũ nằm trong **undo log**, và mỗi phiên bản trỏ tới phiên bản trước nó.

![Chuỗi phiên bản của một dòng, mỗi session đọc phiên bản đúng với snapshot của mình](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/08-mvcc.png)

`SELECT` thường tạo một **snapshot**: ghi nhận tại thời điểm này những transaction nào đã `COMMIT`. Khi đọc một dòng, nó đi ngược chuỗi phiên bản tới khi gặp bản mà snapshot được phép thấy. Nhờ vậy:

- **Đọc không chặn ghi, ghi không chặn đọc.**
- `SELECT` thường **không lấy khóa dòng nào**, không phải chờ ai.

### 8.2. Snapshot được chụp lúc nào?

| | READ COMMITTED | REPEATABLE READ |
| :--- | :--- | :--- |
| Chụp lúc nào | **Mỗi câu** `SELECT` chụp mới | **Câu `SELECT` đầu tiên**, dùng tới hết transaction |
| Hợp với | Request ngắn, cần dữ liệu mới nhất | Nhiều câu đọc phải khớp nhau: báo cáo, sao lưu |

Để ý chữ "câu `SELECT` đầu tiên": **không phải** lúc `START TRANSACTION`. Thử ở RR:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` |  |
| 2 |  | `UPDATE wallets`<br>`SET balance = 900000`<br>`WHERE user_id = 1;`<br>→ 1 row |
| 3 | `SELECT balance FROM wallets`<br>`WHERE user_id = 1;`<br>→ 900000 |  |
| 4 |  | `UPDATE wallets`<br>`SET balance = 800000`<br>`WHERE user_id = 1;`<br>→ 1 row |
| 5 | `SELECT balance FROM wallets`<br>`WHERE user_id = 1;`<br>→ 900000 |  |
| 6 | `COMMIT;` |  |

A mở transaction trước khi B sửa lần đầu, nhưng vẫn thấy 900.000, vì tới bước 3 snapshot mới được chụp. Từ đó trở đi, lần sửa thứ hai của B thì A không thấy nữa. Muốn chụp ngay lúc mở thì viết `START TRANSACTION WITH CONSISTENT SNAPSHOT;`.

### 8.3. Snapshot read và current read

Đây là cặp khái niệm quan trọng nhất để hiểu phần còn lại của bài:

| | Snapshot read | Current read |
| :--- | :--- | :--- |
| Câu lệnh | `SELECT` thường | `SELECT ... FOR UPDATE`, `SELECT ... FOR SHARE`, và mọi `UPDATE`, `DELETE`, `INSERT` |
| Đọc bản nào | Bản theo snapshot, **có thể đã cũ** | Bản **mới nhất đã `COMMIT`** |
| Lấy khóa | Không | Có |
| Dùng khi | Hiển thị, báo cáo | **Đọc để rồi ghi** |

**Vì sao câu ghi luôn là current read?** Nếu `UPDATE ... SET balance = balance - 100` tính trên một bản cũ, nó sẽ xóa mất thay đổi mà người khác đã `COMMIT`.

### 8.4. Trộn hai kiểu đọc: "dòng ma" xuất hiện

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Ở `REPEATABLE READ`, cùng một điều kiện, cùng một transaction, nhưng hai kiểu đọc cho hai kết quả:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` |  |
| 2 | `SELECT id FROM orders`<br>`WHERE user_id = 1`<br>`AND status = 'PENDING';`<br>→ 101, 103 |  |
| 3 |  | `INSERT INTO orders`<br>`(id, user_id, status)`<br>`VALUES (201, 1, 'PENDING');`<br>→ 1 row |
| 4 | `SELECT id FROM orders`<br>`WHERE user_id = 1`<br>`AND status = 'PENDING';`<br>→ 101, 103 |  |
| 5 | `SELECT id FROM orders`<br>`WHERE user_id = 1`<br>`AND status = 'PENDING'`<br>`FOR UPDATE;`<br>→ 101, 103, 201 |  |
| 6 | `COMMIT;` |  |

`UPDATE` cũng vậy. Nếu ở bước 5 A chạy `UPDATE orders SET status = 'PAID' WHERE user_id = 1 AND status = 'PENDING'` thì có **3 dòng** bị sửa, kể cả đơn 201 mà A chưa từng nhìn thấy.

> [!IMPORTANT]
> Nếu sẽ **ghi dựa trên cái vừa đọc**, hãy đọc bằng `FOR UPDATE` ngay từ đầu.

---

## 9. Lock

### 9.1. Hai loại cơ bản: S và X

- **S (Shared, khóa chia sẻ):** nhiều người cùng giữ được, cấm ai sửa. Lấy bởi `SELECT ... FOR SHARE`, bởi việc kiểm tra khóa ngoại, và `SELECT` ở `SERIALIZABLE`.
- **X (Exclusive, khóa độc quyền):** chỉ một người giữ, cấm cả S lẫn X. Lấy bởi `SELECT ... FOR UPDATE`, `UPDATE`, `DELETE`, `INSERT`.

![Ma trận khóa: chỉ S đi với S là được, SELECT thường không cần khóa nên luôn chạy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/08-lock-matrix.png)

Khóa được giữ **tới khi `COMMIT` hoặc `ROLLBACK`**, không phải tới khi câu lệnh chạy xong. Vì vậy transaction càng dài thì người khác càng phải chờ lâu.

> Nhiều tài liệu viết gọn là "đang có khóa X thì `SELECT` phải chờ", rất dễ gây hiểu nhầm. Chính xác thì chỉ **`SELECT ... FOR SHARE`** và **`SELECT ... FOR UPDATE`** mới phải chờ. `SELECT` thường không xin khóa nên không bao giờ chờ, như ví dụ ở mục 7.2 đã cho thấy.

### 9.2. FOR UPDATE hay FOR SHARE?

Đọc số dư rồi trừ tiền, dùng **`FOR UPDATE`**:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT balance FROM wallets`<br>`WHERE user_id = 1 FOR UPDATE;`<br>→ 1000000 |  |
| 3 |  | `SELECT balance FROM wallets`<br>`WHERE user_id = 1 FOR UPDATE;`<br>→ **đang chờ...** |
| 4 | `UPDATE wallets`<br>`SET balance = balance - 100`<br>`WHERE user_id = 1;`<br>→ 1 row |  |
| 5 | `COMMIT;` | → hết chờ: 999900 |
| 6 |  | `COMMIT;` |

B phải xếp hàng, và khi tới lượt thì đọc được đúng số dư mới 999.900. Thay bằng **`FOR SHARE`**:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT balance FROM wallets`<br>`WHERE user_id = 1 FOR SHARE;`<br>→ 1000000 | `SELECT balance FROM wallets`<br>`WHERE user_id = 1 FOR SHARE;`<br>→ 1000000 |
| 3 | `UPDATE wallets`<br>`SET balance = balance - 100`<br>`WHERE user_id = 1;`<br>→ **đang chờ...** |  |
| 4 | → hết chờ: 1 row | `UPDATE wallets`<br>`SET balance = balance - 100`<br>`WHERE user_id = 1;`<br>→ **ERROR 1213** |
| 5 | `COMMIT;` |  |

Cả hai cùng giữ S, rồi cùng muốn nâng lên X. A chờ B nhả S, B chờ A nhả S, thành deadlock.

**Quy tắc:** đọc để rồi ghi **chính dòng đó** thì dùng `FOR UPDATE`. Chỉ cần dòng đó **đừng bị sửa** trong lúc mình làm việc khác thì dùng `FOR SHARE`.

### 9.3. Khóa cả khoảng trống: gap lock

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Ở `REPEATABLE READ`, InnoDB không chỉ khóa dòng mà còn khóa **khoảng trống** giữa các dòng, để không ai chèn dòng mới vào vùng vừa đọc:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` |  |
| 2 | `SELECT id FROM orders`<br>`WHERE id BETWEEN 110 AND 120`<br>`FOR UPDATE;`<br>→ không có dòng nào |  |
| 3 |  | `INSERT INTO orders (id, user_id)`<br>`VALUES (115, 2);`<br>→ **đang chờ...** |
| 4 | `COMMIT;` | → hết chờ: 1 row |

Không có dòng nào từ 110 tới 120, vậy mà B vẫn phải chờ.

| Tên | Khóa gì |
| :--- | :--- |
| Record lock | Đúng một dòng. Gặp khi tìm bằng khóa chính hoặc `UNIQUE` với dấu `=` và dòng đó có thật |
| Gap lock | Khoảng trống giữa hai dòng, không cho chèn vào |
| Next-key lock | Dòng **và** khoảng trống ngay trước nó. Là mặc định khi quét ở RR |

Điều cần nhớ để hiểu [mục 11.4](#114-deadlock-kiểm-tra-chưa-có-rồi-mới-insert): **gap lock không loại trừ nhau**. Hai transaction có thể cùng khóa một khoảng trống, chỉ việc `INSERT` vào đó mới bị chặn. `READ COMMITTED` hầu như không dùng gap lock.

### 9.4. Thiếu index thì khóa cả bảng

*Phần nâng cao, lần đầu học có thể bỏ qua.*

InnoDB khóa **mọi dòng nó quét qua**, không chỉ những dòng khớp điều kiện. Cột `status` không có index nên câu sau quét hết bảng. Ở RR:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` |  |
| 2 | `UPDATE orders`<br>`SET status = 'CANCELLED'`<br>`WHERE status = 'PAID';`<br>→ 1 row |  |
| 3 |  | `UPDATE orders`<br>`SET status = 'PAID'`<br>`WHERE id = 101;`<br>→ **đang chờ...** |
| 4 | `COMMIT;` | → hết chờ: 1 row |

A chỉ sửa đơn 107, nhưng B sửa đơn 101 cũng phải chờ. Ở RC thì B không phải chờ, vì InnoDB nhả ngay khóa của những dòng không khớp. Dù vậy, cách sửa đúng là **tạo [index](./07-indexes.md)** cho cột trong `WHERE` của câu `UPDATE` và `DELETE`, hoặc sửa theo khóa chính.

### 9.5. Lock lan sang bảng cha qua khóa ngoại

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Bảng `orders` có khóa ngoại tới `users`. Khi thêm đơn cho user 5, InnoDB phải bảo đảm user 5 không bị xóa giữa chừng, nên tự lấy khóa S trên dòng đó:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` |  |
| 2 | `INSERT INTO orders (id, user_id)`<br>`VALUES (201, 5);`<br>→ 1 row |  |
| 3 |  | `SELECT object_name, lock_mode, lock_data`<br>`FROM performance_schema.data_locks`<br>`WHERE lock_type = 'RECORD';`<br>→ (users, S,REC_NOT_GAP, 5) |
| 4 |  | `UPDATE users`<br>`SET name = 'Hoa Tran'`<br>`WHERE id = 5;`<br>→ **đang chờ...** |
| 5 | `COMMIT;` | → hết chờ: 1 row |

B chỉ đổi tên người dùng mà cũng phải chờ A tạo xong đơn. Kết quả ở bước 3 cho thấy khóa `S,REC_NOT_GAP` trên dòng `users.id = 5`. Bảng `performance_schema.data_locks` là nơi xem **ai đang khóa cái gì**, rất hữu ích khi tự học.

---

## 10. Lost update: lỗi đọc, tính, ghi

### 10.1. Tình huống

Ví có 1.000.000. A rút 300.000, B rút 200.000 cùng lúc. Ứng dụng đọc số dư, **tự tính** số dư mới, rồi ghi lại:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT balance FROM wallets`<br>`WHERE user_id = 1;`<br>→ 1000000 | `SELECT balance FROM wallets`<br>`WHERE user_id = 1;`<br>→ 1000000 |
| 3 | `UPDATE wallets`<br>`SET balance = 700000`<br>`WHERE user_id = 1;`<br>→ 1 row |  |
| 4 |  | `UPDATE wallets`<br>`SET balance = 800000`<br>`WHERE user_id = 1;`<br>→ **đang chờ...** |
| 5 | `COMMIT;` | → hết chờ: 1 row |
| 6 |  | `COMMIT;` |
| 7 | `SELECT balance FROM wallets`<br>`WHERE user_id = 1;`<br>→ 800000 |  |

![A và B cùng đọc 1.000.000, B ghi 800.000 đè lên 700.000 của A](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/08-lost-update.png)

Đúng ra phải còn 500.000, nhưng ví còn 800.000: lần rút của A **biến mất**. B có phải chờ khóa của A, nhưng chờ xong vẫn ghi đè giá trị tính từ dữ liệu cũ. Khóa ở đây không giúp gì, vì **lỗi nằm ở logic**.

### 10.2. Nâng isolation level có cứu được không?

| Level | Đọc và ghi ở đâu | Kết quả | Số dư cuối |
| :--- | :--- | :--- | ---: |
| `READ COMMITTED` | Cùng transaction | Cả hai `COMMIT` | 800.000, sai |
| `REPEATABLE READ` | Cùng transaction | Cả hai `COMMIT` | 800.000, sai |
| `SERIALIZABLE` | Cùng transaction | B bị deadlock 1213 | 700.000, B thử lại thì ra 500.000 |
| `SERIALIZABLE` | Đọc ở request 1, ghi ở request 2 | Cả hai `COMMIT` | 800.000, **vẫn sai** |

Dòng cuối là trường hợp rất thật: người dùng mở form sửa, năm phút sau mới bấm Lưu. Không có transaction nào kéo dài qua hai request, nên isolation level không giúp được.

> [!NOTE]
> PostgreSQL ở `REPEATABLE READ` thì báo lỗi cho B thay vì ghi đè. Cùng tên level nhưng hành vi khác nhau giữa các hệ quản trị, đừng suy từ hệ này sang hệ khác.

### 10.3. Ba cách sửa

**Cách 1: atomic update.** Để database tự tính trong một câu lệnh:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `UPDATE wallets`<br>`SET balance = balance - 300000`<br>`WHERE user_id = 1`<br>`AND balance >= 300000;`<br>→ 1 row |  |
| 3 |  | `UPDATE wallets`<br>`SET balance = balance - 200000`<br>`WHERE user_id = 1`<br>`AND balance >= 200000;`<br>→ **đang chờ...** |
| 4 | `COMMIT;` | → hết chờ: 1 row |
| 5 |  | `COMMIT;` |
| 6 | `SELECT balance FROM wallets`<br>`WHERE user_id = 1;`<br>→ 500000 |  |

**Cách 2: `FOR UPDATE`** (pessimistic lock, khóa bi quan). Khóa ngay lúc đọc, tính ở ứng dụng, rồi ghi:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT balance FROM wallets`<br>`WHERE user_id = 1 FOR UPDATE;`<br>→ 1000000 |  |
| 3 |  | `SELECT balance FROM wallets`<br>`WHERE user_id = 1 FOR UPDATE;`<br>→ **đang chờ...** |
| 4 | `UPDATE wallets`<br>`SET balance = 700000`<br>`WHERE user_id = 1;`<br>→ 1 row |  |
| 5 | `COMMIT;` | → hết chờ: 700000 |
| 6 |  | `UPDATE wallets`<br>`SET balance = 500000`<br>`WHERE user_id = 1;`<br>→ 1 row |
| 7 |  | `COMMIT;` |

B phải chờ tới khi A xong mới đọc được, nên đọc ra 700.000 và tính đúng 500.000.

**Cách 3: optimistic lock** (khóa lạc quan). Không khóa gì, chỉ kiểm tra lúc ghi xem có ai sửa trước mình không, nhờ cột `version`:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `SELECT balance, version`<br>`FROM wallets`<br>`WHERE user_id = 1;`<br>→ (1000000, 0) | `SELECT balance, version`<br>`FROM wallets`<br>`WHERE user_id = 1;`<br>→ (1000000, 0) |
| 2 | `UPDATE wallets`<br>`SET balance = 700000,`<br>`version = version + 1`<br>`WHERE user_id = 1`<br>`AND version = 0;`<br>→ 1 row |  |
| 3 |  | `UPDATE wallets`<br>`SET balance = 800000,`<br>`version = version + 1`<br>`WHERE user_id = 1`<br>`AND version = 0;`<br>→ 0 rows |

B nhận **0 rows**: có người đã sửa trước. B phải đọc lại (balance 700.000, version 1), tính lại rồi ghi lại, khi đó mới ra 500.000. Nếu đang ở trong transaction mức RR thì phải `ROLLBACK` và mở transaction mới trước khi đọc lại, nếu không sẽ vẫn đọc ra snapshot cũ. Trong JPA, đây là annotation `@Version`.

| | Atomic update | `FOR UPDATE` | Optimistic (`version`) |
| :--- | :--- | :--- | :--- |
| Người đến sau | Chờ rất ngắn | Chờ tới khi người trước xong | Không chờ, nhưng có thể phải làm lại |
| Dùng khi | Bộ đếm, số dư, tồn kho | Cần đọc ra để kiểm tra logic phức tạp | Ít tranh chấp, hoặc đọc và ghi ở **hai request** khác nhau |
| Phải nhớ | Kiểm tra số dòng bị ảnh hưởng | Giữ transaction thật ngắn | Kiểm tra số dòng, có vòng lặp thử lại |

### 10.4. Vì sao atomic update an toàn?

Trong **một** câu `UPDATE`, InnoDB làm liền ba việc: đọc bản mới nhất, khóa X dòng đó, kiểm tra điều kiện rồi mới ghi. Không có khe hở nào để người khác chen vào giữa. Hai người cùng mua chiếc điện thoại cuối cùng:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `UPDATE inventory`<br>`SET stock = stock - 1`<br>`WHERE product_id = 4`<br>`AND stock >= 1;`<br>→ 1 row |  |
| 3 |  | `UPDATE inventory`<br>`SET stock = stock - 1`<br>`WHERE product_id = 4`<br>`AND stock >= 1;`<br>→ **đang chờ...** |
| 4 | `COMMIT;` | → hết chờ: 0 rows |
| 5 |  | `ROLLBACK;` |

A nhận 1 row nên tạo đơn. B chờ A xong, kiểm tra lại điều kiện `stock >= 1` trên dữ liệu **mới**, thấy không còn đúng nên nhận 0 rows, báo hết hàng.

> [!IMPORTANT]
> Với atomic update, **0 rows không phải là lỗi**, database không ném exception. Quên kiểm tra số dòng là vẫn tạo đơn cho người không mua được.

---

## 11. Deadlock

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 11.1. Chuyển tiền chéo

A chuyển 100 từ ví 1 sang ví 2, cùng lúc B chuyển 100 từ ví 2 sang ví 1:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `UPDATE wallets`<br>`SET balance = balance - 100`<br>`WHERE user_id = 1;`<br>→ 1 row |  |
| 3 |  | `UPDATE wallets`<br>`SET balance = balance - 100`<br>`WHERE user_id = 2;`<br>→ 1 row |
| 4 | `UPDATE wallets`<br>`SET balance = balance + 100`<br>`WHERE user_id = 2;`<br>→ **đang chờ...** |  |
| 5 | → hết chờ: 1 row | `UPDATE wallets`<br>`SET balance = balance + 100`<br>`WHERE user_id = 1;`<br>→ **ERROR 1213** |
| 6 | `COMMIT;` |  |
| 7 | `SELECT user_id, balance`<br>`FROM wallets`<br>`WHERE user_id IN (1, 2);`<br>→ (1, 999900); (2, 1000100) |  |

![Session A giữ ví 1 chờ ví 2, Session B giữ ví 2 chờ ví 1, tạo thành vòng tròn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/08-deadlock.png)

**Deadlock** là khi các transaction chờ nhau thành vòng tròn, không ai tự thoát ra được. InnoDB xử lý như sau:

1. Phát hiện vòng chờ gần như ngay lập tức (`innodb_deadlock_detect = ON`).
2. Chọn bên có **ít thay đổi hơn** để hủy, trả lỗi **1213**. Toàn bộ transaction đó được hoàn tác, kể cả lần trừ 100 của B ở bước 3.
3. Bên còn lại chạy tiếp như bình thường.

Nếu tắt tính năng phát hiện, cả hai sẽ treo tới khi hết `innodb_lock_wait_timeout`, mặc định **50 giây**.

### 11.2. Đọc log deadlock

```sql
SHOW ENGINE INNODB STATUS;      -- tìm mục LATEST DETECTED DEADLOCK
```

Log rất dài, chỉ cần tìm các dòng sau (đã lược bớt):

```text
*** (1) TRANSACTION: UPDATE wallets SET balance = balance + 100 WHERE user_id = 2
*** (1) HOLDS THE LOCK(S): index PRIMARY of table `tx_demo`.`wallets` lock_mode X locks rec but not gap
*** (1) WAITING FOR THIS LOCK TO BE GRANTED: lock_mode X locks rec but not gap waiting
*** (2) TRANSACTION: UPDATE wallets SET balance = balance + 100 WHERE user_id = 1
*** (2) HOLDS THE LOCK(S): index PRIMARY of table `tx_demo`.`wallets` lock_mode X locks rec but not gap
*** (2) WAITING FOR THIS LOCK TO BE GRANTED: lock_mode X locks rec but not gap waiting
*** WE ROLL BACK TRANSACTION (2)
```

- `HOLDS`: khóa đang giữ. `WAITING FOR`: khóa đang chờ. `WE ROLL BACK`: bên bị hủy.
- Log chỉ hiện câu lệnh **cuối cùng** của mỗi bên, không hiện câu đã lấy khóa trước đó. Phải mở code ra để tìm.
- Lệnh trên chỉ giữ deadlock **gần nhất**. Muốn ghi lại tất cả thì `SET GLOBAL innodb_print_all_deadlocks = ON;` rồi xem error log.

### 11.3. Cách tránh: khóa theo thứ tự cố định

Deadlock cần có vòng tròn. Nếu mọi người đều khóa **ví có id nhỏ trước**, vòng tròn không thể hình thành:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT user_id FROM wallets`<br>`WHERE user_id IN (1, 2)`<br>`ORDER BY user_id FOR UPDATE;`<br>→ 1, 2 |  |
| 3 |  | `SELECT user_id FROM wallets`<br>`WHERE user_id IN (1, 2)`<br>`ORDER BY user_id FOR UPDATE;`<br>→ **đang chờ...** |
| 4 | `UPDATE wallets`<br>`SET balance = balance - 100`<br>`WHERE user_id = 1;`<br>→ 1 row |  |
| 5 | `UPDATE wallets`<br>`SET balance = balance + 100`<br>`WHERE user_id = 2;`<br>→ 1 row |  |
| 6 | `COMMIT;` | → hết chờ: 1, 2 |
| 7 |  | `COMMIT;` |

B chờ ở câu `SELECT`, chưa giữ gì, nên A chạy trọn vẹn. Tài liệu bắn thử 100 yêu cầu đăng ký giỏ 2 môn, các yêu cầu gửi thứ tự môn khác nhau:

| Cách khóa | Số yêu cầu bị deadlock |
| :--- | ---: |
| Theo thứ tự client gửi | 51 / 100 |
| Sắp xếp id trước khi khóa | 0 / 100 |

### 11.4. Deadlock "kiểm tra chưa có rồi mới INSERT"

Hai bên cùng muốn tạo đơn 999, cẩn thận kiểm tra bằng `FOR UPDATE` trước. Ở RR:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT id FROM orders`<br>`WHERE id = 999 FOR UPDATE;`<br>→ không có dòng nào | `SELECT id FROM orders`<br>`WHERE id = 999 FOR UPDATE;`<br>→ không có dòng nào |
| 3 | `INSERT INTO orders (id, user_id)`<br>`VALUES (999, 1);`<br>→ **đang chờ...** |  |
| 4 | → hết chờ: 1 row | `INSERT INTO orders (id, user_id)`<br>`VALUES (999, 2);`<br>→ **ERROR 1213** |
| 5 | `COMMIT;` |  |

**Vì sao `FOR UPDATE` không chặn được?** Đơn 999 chưa tồn tại nên **không có dòng nào để khóa**. Mỗi bên chỉ lấy được gap lock trên khoảng trống, mà gap lock thì không loại trừ nhau ([mục 9.3](#93-khóa-cả-khoảng-trống-gap-lock)). Tới lúc `INSERT`, mỗi bên lại bị gap lock của bên kia chặn, thành deadlock.

**Cách sửa:** bỏ bước kiểm tra, `INSERT` thẳng và để khóa chính hoặc `UNIQUE` chặn trùng. Bên đến sau nhận lỗi **1062 Duplicate entry**, ứng dụng bắt lỗi đó và hiểu là "đã có rồi". Cũng có thể dùng `INSERT IGNORE` hoặc `INSERT ... ON DUPLICATE KEY UPDATE`.

> Kết quả trên là ở `REPEATABLE READ`. Ở `READ COMMITTED` không có gap lock nên không deadlock: A chèn được ngay, B chờ A `COMMIT` rồi nhận lỗi 1062. Dù ở level nào, bước kiểm tra trước cũng là thừa.

### 11.5. Lock wait timeout khác deadlock

Nếu không có vòng tròn mà chỉ đơn giản là người kia giữ khóa quá lâu, bạn nhận lỗi **1205** sau khi hết thời gian chờ. A đang giữ khóa ví 1:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` |  |
| 2 | `UPDATE wallets`<br>`SET balance = balance - 100`<br>`WHERE user_id = 1;`<br>→ 1 row |  |
| 3 |  | `SET SESSION innodb_lock_wait_timeout = 1;` |
| 4 |  | `START TRANSACTION;` |
| 5 |  | `UPDATE wallets`<br>`SET balance = balance - 50000`<br>`WHERE user_id = 3;`<br>→ 1 row |
| 6 |  | `UPDATE wallets`<br>`SET balance = balance + 50000`<br>`WHERE user_id = 1;`<br>→ **ERROR 1205** |
| 7 |  | `SELECT balance FROM wallets`<br>`WHERE user_id = 3;`<br>→ 950000 |
| 8 |  | `ROLLBACK;` |

Ở bước 6, B treo 1 giây rồi mới nhận lỗi. Sau lỗi 1205, lần trừ 50.000 ở ví 3 **vẫn còn đó**. Đây là lý do phải `ROLLBACK` rồi mới thử lại, nếu không ví 3 sẽ bị trừ hai lần.

| | 1205 Lock wait timeout | 1213 Deadlock |
| :--- | :--- | :--- |
| Nguyên nhân | Chờ một người giữ khóa quá lâu | Chờ nhau thành vòng tròn |
| Phát hiện sau | `innodb_lock_wait_timeout`, mặc định 50 giây | Gần như ngay lập tức |
| Bị hoàn tác | Chỉ câu lỗi | Toàn bộ transaction |
| Ứng dụng nên | `ROLLBACK` rồi thử lại | Thử lại (gọi `ROLLBACK` cũng không sao) |

### 11.6. Luôn có vòng lặp thử lại

Khóa theo thứ tự làm giảm deadlock, không xóa hết được. Khi có nhiều người dùng, lỗi 1213 là **chuyện bình thường**, không phải bug. Ứng dụng cần thử lại **cả transaction**, từ câu đọc đầu tiên:

```java
interface Work {
    void run() throws SQLException;               // tự begin, commit, rollback bên trong
}

static void runWithRetry(Work work) throws SQLException, InterruptedException {
    int maxAttempts = 3;
    for (int attempt = 1; ; attempt++) {
        try {
            work.run();
            return;
        } catch (SQLException e) {
            boolean retryable = e.getErrorCode() == 1213 || e.getErrorCode() == 1205;
            if (!retryable || attempt == maxAttempts) {
                throw e;
            }
            Thread.sleep(ThreadLocalRandom.current().nextInt(50, 200));   // nghỉ ngẫu nhiên
        }
    }
}
```

- **Nghỉ một khoảng ngẫu nhiên** để hai bên không cùng thử lại đúng một lúc rồi lại đụng nhau.
- **Giới hạn số lần**, không lặp vô hạn.
- Chỉ thử lại lỗi 1213 và 1205. Lỗi `CHECK` hay trùng khóa thì thử lại bao nhiêu lần cũng vẫn lỗi.
- Trong phần thử lại đừng có việc không hoàn tác được, như gửi email hay gọi cổng thanh toán.

---

## 12. Transaction dài

*Phần nâng cao, lần đầu học có thể bỏ qua.*

<details>
<summary><b>Bấm để mở script tạo bảng <code>big_orders</code> 200.000 dòng</b> dùng cho mục này</summary>

```sql
DROP TABLE IF EXISTS big_orders;
CREATE TABLE big_orders (id INT PRIMARY KEY, total_amount INT NOT NULL);
SET SESSION cte_max_recursion_depth = 1000000;
INSERT INTO big_orders WITH RECURSIVE seq AS (SELECT 1 AS n UNION ALL SELECT n+1 FROM seq WHERE n < 200000) SELECT n, 100 FROM seq;
```

</details>

### 12.1. Transaction bị bỏ quên

![Chuỗi phiên bản từ v1 tới v301 không được dọn vì A còn mở transaction, người khác đọc mất 3 ms còn A mất 1.600 ms](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/08-forgotten.png)

Một người mở transaction, đọc một câu rồi đi ăn trưa. Không giữ khóa nào, vậy có hại gì không? Thử với bảng 200.000 dòng ở RR:

1. A mở transaction và tính tổng 10.000 dòng: mất **4 ms**.
2. B cập nhật 10.000 dòng đó 300 lần, `COMMIT` ngay từng lần.
3. A chạy lại đúng câu ban đầu: mất **khoảng 1.600 ms**. Session khác chạy cùng câu đó chỉ mất **3 ms**.

A phải đọc theo snapshot cũ, nên với mỗi dòng phải lần ngược qua hàng trăm phiên bản. Nghiêm trọng hơn, InnoDB **không được dọn** các phiên bản cũ đó chừng nào A còn mở, nên undo log phình ra và cả hệ thống chậm dần. Chỉ số để theo dõi là **History list length** trong `SHOW ENGINE INNODB STATUS`.

### 12.2. Tìm và xử lý

```sql
SELECT trx_mysql_thread_id AS thread_id,
       trx_started,
       TIMESTAMPDIFF(SECOND, trx_started, NOW()) AS age_seconds,
       trx_rows_locked,
       trx_query
FROM information_schema.innodb_trx
ORDER BY trx_started;

KILL 12345;      -- thay bằng thread_id ở trên, transaction đó được rollback toàn bộ
```

Transaction bị bỏ quên thường có `trx_query` là `NULL` (không chạy gì) mà `age_seconds` rất lớn. Nguyên nhân hay gặp:

- `autocommit = 0`: mở công cụ quản trị, chạy một câu rồi để đó.
- **Gọi API ngoài bên trong transaction**: mở transaction đầu request, rồi chờ cổng thanh toán trả lời.
- **Connection pool**: trả kết nối về pool mà chưa `COMMIT` hay `ROLLBACK`.

### 12.3. Chia nhỏ một transaction khổng lồ

Cần sửa 200.000 dòng. Làm một lần hay chia 20 lần, mỗi lần 10.000 dòng? Tài liệu đo trên cùng một bảng:

| | 1 transaction, 200.000 dòng | 20 transaction, mỗi cái 10.000 dòng |
| :--- | :--- | :--- |
| Thời gian | Khoảng 750 ms | Tổng khoảng 800 ms |
| Số khóa giữ cùng lúc | 200.349 | 10.017 |
| Bộ nhớ cho khóa | 73.848 byte | 3.488 byte |
| Người khác muốn sửa 1 dòng | Bị chặn suốt thời gian chạy | Chỉ bị chặn nếu trúng phần đang chạy |
| Lỗi giữa chừng | Hoàn tác tất cả, mất thêm khoảng 600 ms | Chạy lại từ phần bị lỗi |

Chia nhỏ không nhanh hơn, nhưng **không làm người khác phải chờ**. Chia theo **khóa chính**, không dùng `LIMIT ... OFFSET` ([lý do ở bài 7](./07-indexes.md#17-phân-trang-tối-ưu)):

```sql
-- lặp với 0, 10000, 20000, ...
START TRANSACTION;
UPDATE big_orders SET total_amount = total_amount + 1 WHERE id > 10000 AND id <= 20000;
COMMIT;
```

> [!WARNING]
> Chia nhỏ nghĩa là **từ bỏ tính nguyên tử** cho cả công việc: lỗi ở phần thứ 8 thì 7 phần đầu đã lưu. Chỉ chia khi mỗi phần tự nó có nghĩa, và phải ghi lại đã làm tới đâu để không cộng hai lần.

---

## 13. Race condition trong nghiệp vụ

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 13.1. Mẫu chung: kiểm tra rồi mới làm

**Race condition** là khi kết quả phụ thuộc vào việc ai chạy nhanh hơn. Hầu hết lỗi trong thực tế có chung một mẫu, gọi là **check-then-act**: đọc điều kiện, quyết định ở ứng dụng, rồi ghi. Giữa lúc đọc và lúc ghi có một **khe hở**.

![A và B cùng đọc thấy còn 1 chỗ trong khe hở giữa đọc và ghi, nên cùng ghi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/08-race-gap.png)

| Lỗi | Tình huống | Mục |
| :--- | :--- | :---: |
| Lost update | Ghi đè số dư | [10](#10-lost-update-lỗi-đọc-tính-ghi) |
| Bán lố | 2 đơn cho 1 sản phẩm | 13.2 |
| Write skew | Không còn ai trực, đặt phòng trùng | 13.3 đến 13.5 |
| Bản ghi trùng | Bấm nút hai lần | 13.6 |

### 13.2. Flash sale: hai đơn cho một sản phẩm

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT stock FROM inventory`<br>`WHERE product_id = 4;`<br>→ 1 | `SELECT stock FROM inventory`<br>`WHERE product_id = 4;`<br>→ 1 |
| 3 | `UPDATE inventory SET stock = 0`<br>`WHERE product_id = 4;`<br>→ 1 row |  |
| 4 | `INSERT INTO orders (id, user_id)`<br>`VALUES (201, 1);`<br>→ 1 row |  |
| 5 | `COMMIT;` |  |
| 6 |  | `UPDATE inventory SET stock = 0`<br>`WHERE product_id = 4;`<br>→ 0 rows |
| 7 |  | `INSERT INTO orders (id, user_id)`<br>`VALUES (202, 2);`<br>→ 1 row |
| 8 |  | `COMMIT;` |

Hai đơn cho một chiếc điện thoại. `CHECK (stock >= 0)` không bắt được, vì ứng dụng ghi thẳng `stock = 0` chứ không trừ đi. 

> [!NOTE]
> Bước 6 ra `0 rows` chỉ vì kho đã bằng 0 sẵn: MySQL đếm số dòng **thực sự thay đổi**. Driver JDBC của MySQL thì mặc định đếm số dòng **khớp `WHERE`**, nên `executeUpdate()` ở đây trả về 1. Đừng dựa vào con số này để phát hiện bán lố. Với atomic update có `stock >= 1` trong `WHERE` thì hai cách đếm cho cùng kết quả.

**Cách đúng:** atomic update với `stock >= 1`, rồi kiểm tra số dòng, như [mục 10.4](#104-vì-sao-atomic-update-an-toàn).

### 13.3. Write skew: lịch trực bác sĩ

Luật: luôn phải còn **ít nhất một** bác sĩ trực. An và Bình cùng xin nghỉ một lúc, mỗi người kiểm tra thấy còn 2 người nên yên tâm nghỉ:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT COUNT(*) FROM on_call`<br>`WHERE shift_date = '2026-10-10'`<br>`AND is_on_call = 1;`<br>→ 2 | `SELECT COUNT(*) FROM on_call`<br>`WHERE shift_date = '2026-10-10'`<br>`AND is_on_call = 1;`<br>→ 2 |
| 3 | `UPDATE on_call`<br>`SET is_on_call = 0`<br>`WHERE doctor = 'An';`<br>→ 1 row |  |
| 4 |  | `UPDATE on_call`<br>`SET is_on_call = 0`<br>`WHERE doctor = 'Binh';`<br>→ 1 row |
| 5 | `COMMIT;` | `COMMIT;` |
| 6 | `SELECT doctor, is_on_call`<br>`FROM on_call;`<br>→ (An, 0); (Binh, 0) |  |

**Write skew:** mỗi bên đều đúng nếu xét riêng, nhưng gộp lại thì vi phạm luật. Khác với lost update, hai bên ghi **hai dòng khác nhau** nên không đụng khóa của nhau, và cũng không có câu atomic update đơn giản nào cho tình huống này.

**Cách sửa:** các dòng "đang trực" có thật, nên có cái để khóa. Thêm `FOR UPDATE` vào câu kiểm tra:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT COUNT(*) FROM on_call`<br>`WHERE shift_date = '2026-10-10'`<br>`AND is_on_call = 1`<br>`FOR UPDATE;`<br>→ 2 |  |
| 3 |  | `SELECT COUNT(*) FROM on_call`<br>`WHERE shift_date = '2026-10-10'`<br>`AND is_on_call = 1`<br>`FOR UPDATE;`<br>→ **đang chờ...** |
| 4 | `UPDATE on_call`<br>`SET is_on_call = 0`<br>`WHERE doctor = 'An';`<br>→ 1 row |  |
| 5 | `COMMIT;` | → hết chờ: 1 |
| 6 |  | `ROLLBACK;` |

B chờ A xong rồi đếm được 1, nên từ chối cho nghỉ.

> Cũng tình huống này, nhưng nếu bảng có index `(shift_date, is_on_call)` thì ở RR, B sẽ bị **deadlock** thay vì chỉ chờ: câu `UPDATE` của A phải chèn mục mới vào đúng khoảng index mà B đang chờ khóa (tài liệu đã chạy thử cả hai). Kết quả cuối cùng vẫn đúng luật, miễn là ứng dụng có vòng lặp thử lại.

### 13.4. Đặt phòng họp: kiểm tra "chưa có"

Đặt phòng 1 từ 9 giờ tới 10 giờ. Hai khoảng thời gian trùng nhau khi `start_at < giờ kết thúc mới` **và** `end_at > giờ bắt đầu mới`:

```sql
START TRANSACTION;

SELECT COUNT(*) FROM bookings
WHERE room_id = 1
  AND start_at < '2026-10-10 10:00'
  AND end_at > '2026-10-10 09:00'
FOR UPDATE;

-- nếu bằng 0 thì đặt:
INSERT INTO bookings (room_id, start_at, end_at, booked_by)
VALUES (1, '2026-10-10 09:00', '2026-10-10 10:00', 'An');

COMMIT;
```

Cho An và Bình chạy cùng lúc:

| Cách kiểm tra | REPEATABLE READ | READ COMMITTED |
| :--- | :--- | :--- |
| `SELECT` thường | 2 lịch, sai | 2 lịch, sai |
| Thêm `FOR UPDATE` | 1 lịch, nhưng B bị deadlock | 2 lịch, **vẫn sai** |
| Khóa dòng phòng trước (mục 13.5) | 1 lịch | 1 lịch |

Khác với lịch trực, ở đây câu kiểm tra trả về **rỗng**, không có dòng nào để khóa. RR chặn được nhờ gap lock nhưng phải trả giá bằng deadlock. RC không có gap lock nên không chặn được.

> [!IMPORTANT]
> `FOR UPDATE` chỉ đáng tin khi có **dòng cụ thể** để khóa. Kiểm tra "chưa có" thì phải dùng cách khác.

### 13.5. Khóa dòng đại diện

![Kết quả rỗng thì không có gì để khóa, nên khóa dòng của phòng để mọi người xếp hàng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/08-anchor-row.png)

Không khóa được thứ chưa có, thì khóa thứ **chắc chắn có**: dòng của phòng 1 trong bảng `rooms`. Ai muốn đặt phòng 1 cũng phải qua cửa này trước:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT id FROM rooms`<br>`WHERE id = 1 FOR UPDATE;`<br>→ 1 |  |
| 3 |  | `SELECT id FROM rooms`<br>`WHERE id = 1 FOR UPDATE;`<br>→ **đang chờ...** |
| 4 | `SELECT COUNT(*) FROM bookings`<br>`WHERE room_id = 1`<br>`AND start_at < '2026-10-10 10:00'`<br>`AND end_at > '2026-10-10 09:00';`<br>→ 0 |  |
| 5 | `INSERT INTO bookings`<br>`(room_id, start_at, end_at, booked_by)`<br>`VALUES (1, '2026-10-10 09:00',`<br>`'2026-10-10 10:00', 'An');`<br>→ 1 row |  |
| 6 | `COMMIT;` | → hết chờ: 1 |
| 7 |  | `SELECT COUNT(*) FROM bookings`<br>`WHERE room_id = 1`<br>`AND start_at < '2026-10-10 10:00'`<br>`AND end_at > '2026-10-10 09:00';`<br>→ 1 |
| 8 |  | `ROLLBACK;` |

B đếm được 1 nên từ chối. Người đặt phòng 2 không bị ảnh hưởng, vì khóa dòng khác. Luật "tối đa 6 tín chỉ" ở mục 7.4 cũng sửa y như vậy: khóa dòng của sinh viên trong bảng `students` trước khi tính tổng.

> **Bẫy ẩn của cách này.** Câu `SELECT COUNT(*)` sau khi khóa là **snapshot read**. Ở RR, nó chỉ đúng nếu câu `FOR UPDATE` là **câu đọc đầu tiên** của transaction. Nếu trước đó đã có một câu `SELECT` thường, snapshot đã chụp từ trước khi chờ, và việc khóa thành vô ích:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 |  | `SELECT name FROM users`<br>`WHERE id = 2;`<br>→ Binh |
| 3 | `SELECT id FROM rooms`<br>`WHERE id = 1 FOR UPDATE;`<br>→ 1 |  |
| 4 |  | `SELECT id FROM rooms`<br>`WHERE id = 1 FOR UPDATE;`<br>→ **đang chờ...** |
| 5 | `INSERT INTO bookings`<br>`(room_id, start_at, end_at, booked_by)`<br>`VALUES (1, '2026-10-10 09:00',`<br>`'2026-10-10 10:00', 'An');`<br>→ 1 row |  |
| 6 | `COMMIT;` | → hết chờ: 1 |
| 7 |  | `SELECT COUNT(*) FROM bookings`<br>`WHERE room_id = 1`<br>`AND start_at < '2026-10-10 10:00'`<br>`AND end_at > '2026-10-10 09:00';`<br>→ 0 |
| 8 |  | `SELECT COUNT(*) FROM bookings`<br>`WHERE room_id = 1`<br>`AND start_at < '2026-10-10 10:00'`<br>`AND end_at > '2026-10-10 09:00'`<br>`FOR SHARE;`<br>→ 1 |
| 9 |  | `ROLLBACK;` |

Ở bước 7, B đã giữ khóa phòng mà vẫn đếm ra **0** và sẽ đặt trùng. Chỉ một câu `SELECT name` tưởng như vô hại ở đầu transaction là đủ gây lỗi, và trong Spring thì rất dễ xảy ra, vì đầu phương thức thường có vài câu `findById`. Ba cách phòng:

- Đặt câu `FOR UPDATE` lên **đầu tiên** trong transaction.
- Viết câu kiểm tra dạng current read: thêm `FOR SHARE` hoặc `FOR UPDATE`, như bước 8.
- Dùng `READ COMMITTED`, vì mỗi câu `SELECT` chụp snapshot mới.

### 13.6. Biến ràng buộc thành UNIQUE

Cách chắc chắn nhất là để **database** giữ luật, không phụ thuộc isolation level hay lập trình viên nhớ khóa. Chia thời gian thành các ô 30 phút, mỗi ô chỉ một người được giữ:

```sql
CREATE TABLE room_slots (
    room_id INT,
    slot_start DATETIME,
    booked_by VARCHAR(20),
    PRIMARY KEY (room_id, slot_start)
);
-- An đặt 9:00 tới 10:00, tức là 2 ô
INSERT INTO room_slots VALUES
    (1, '2026-10-10 09:00', 'An'), (1, '2026-10-10 09:30', 'An');
-- → 2 rows
-- Bình đặt 9:30 tới 10:30
INSERT INTO room_slots VALUES
    (1, '2026-10-10 09:30', 'Binh'), (1, '2026-10-10 10:00', 'Binh');
-- → ERROR 1062: Duplicate entry '1-2026-10-10 09:30:00' for key 'room_slots.PRIMARY'
SELECT COUNT(*) FROM room_slots WHERE booked_by = 'Binh';
-- → 0
DROP TABLE room_slots;
```

Bình trùng một ô nên **cả câu** `INSERT` bị hủy, không giữ được ô 10:00.

**Bấm nút hai lần** cũng là loại lỗi này. Sinh viên bấm "Đăng ký" hai lần liên tiếp, cả hai request cùng `SELECT COUNT(*)` ra 0, cùng `INSERT`, thành 2 bản ghi. Sửa bằng một ràng buộc:

```sql
ALTER TABLE registrations
ADD CONSTRAINT uq_student_course UNIQUE (student_id, course_id);
INSERT INTO registrations (student_id, course_id) VALUES (9002, 1);
-- → 1 row
INSERT INTO registrations (student_id, course_id) VALUES (9002, 1);
-- → ERROR 1062: Duplicate entry '9002-1' for key 'registrations.uq_student_course'
ALTER TABLE registrations DROP INDEX uq_student_course;
```

Khóa nút bấm ở giao diện chỉ giúp trải nghiệm tốt hơn, không thay được ràng buộc: người dùng có thể mở hai tab, hoặc mạng chập chờn làm trình duyệt gửi lại.

### 13.7. SKIP LOCKED: nhiều worker chia nhau việc

Nhiều worker cùng lấy đơn đang chờ để xử lý. Dùng `FOR UPDATE` thường thì các worker xếp hàng chờ nhau. `SKIP LOCKED` **bỏ qua** những dòng đang bị người khác khóa:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT id FROM orders`<br>`WHERE status = 'PENDING'`<br>`ORDER BY id LIMIT 2`<br>`FOR UPDATE SKIP LOCKED;`<br>→ 101, 102 | `SELECT id FROM orders`<br>`WHERE status = 'PENDING'`<br>`ORDER BY id LIMIT 2`<br>`FOR UPDATE SKIP LOCKED;`<br>→ 103, 104 |
| 3 | `COMMIT;` | `COMMIT;` |

- **Dùng khi** lấy việc nào cũng được: gửi email, xử lý đơn, phát mã voucher.
- **Không dùng khi** cần đúng một dòng cụ thể, vì dòng đó bị bỏ qua **âm thầm**, ứng dụng tưởng là không có.
- **Lưu ý:** ở RR, InnoDB khóa mọi dòng nó quét, không chỉ dòng trả về. Thử cho A lấy một đơn `PAID` (đơn 107, nằm cuối bảng) trong khi `status` không có index, thì A khóa luôn cả 101 đến 106, và B hỏi đơn `PENDING` sẽ nhận về **rỗng**. Hãy có index phù hợp cho câu lấy việc.

### 13.8. NOWAIT: báo bận ngay thay vì chờ

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT remaining FROM coupons`<br>`WHERE code = 'FREESHIP'`<br>`FOR UPDATE;`<br>→ 5 |  |
| 3 |  | `SELECT remaining FROM coupons`<br>`WHERE code = 'FREESHIP'`<br>`FOR UPDATE NOWAIT;`<br>→ **ERROR 3572** |
| 4 | `UPDATE coupons`<br>`SET remaining = remaining - 1`<br>`WHERE code = 'FREESHIP';`<br>→ 1 row |  |
| 5 | `COMMIT;` |  |
| 6 |  | `ROLLBACK;` |

B nhận lỗi **3572** ngay lập tức. Hợp khi thà báo "đang có người thao tác" còn hơn bắt người dùng chờ, như chọn đúng một ghế xem phim. Không hợp với điểm nóng có nhiều người cùng vào, xem kết quả ở [mục 14.2](#142-200-sinh-viên-tranh-lớp-30-chỗ).

### 13.9. Chọn cách nào?

```mermaid
flowchart TD
    A["Cần kiểm tra rồi mới ghi"] --> B{"Gói được vào<br/>một câu UPDATE?"}
    B -->|"Có: bộ đếm, số dư, tồn kho"| C["Atomic UPDATE<br/>kiểm tra số dòng"]
    B -->|Không| D{"Luật là<br/>không được trùng?"}
    D -->|Có| E["UNIQUE<br/>bắt lỗi 1062"]
    D -->|Không| F{"Có dòng thật<br/>để khóa?"}
    F -->|"Có: lịch trực"| G["FOR UPDATE<br/>các dòng đó"]
    F -->|"Không: đặt phòng, tín chỉ"| H["Khóa dòng đại diện<br/>đặt ở đầu transaction"]
```

| Tình huống | Cách sai | Cách đúng |
| :--- | :--- | :--- |
| Bộ đếm có giới hạn (tồn kho, chỗ ngồi) | `SELECT` rồi ghi giá trị tự tính | Atomic `UPDATE`, kiểm tra số dòng |
| Luật trên những dòng đã có (lịch trực) | `SELECT` thường | `FOR UPDATE` các dòng đó |
| Luật "chưa có" (đặt phòng) | `FOR UPDATE` trên kết quả rỗng | Khóa dòng đại diện, hoặc `UNIQUE` |
| Chống bản ghi trùng | `SELECT COUNT` rồi `INSERT` | `UNIQUE`, bắt lỗi 1062 |
| Form sửa, đọc và lưu ở hai request | Ghi đè thẳng | Optimistic lock với `version` |
| Nhiều worker lấy việc | `FOR UPDATE` thường, xếp hàng | `FOR UPDATE SKIP LOCKED` |
| Không muốn bắt người dùng chờ | Chờ tới 50 giây | `FOR UPDATE NOWAIT` |

---

## 14. Thực chiến: đăng ký tín chỉ

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 14.1. Năm cách viết

Yêu cầu: lớp có `capacity` chỗ, mỗi lượt đăng ký thêm một dòng vào `registrations` và tăng `courses.enrolled`. Phần kiểm tra chỗ có năm cách viết:

| Cách | Câu lệnh quyết định |
| :--- | :--- |
| `naive` | `SELECT capacity, enrolled ...` rồi `UPDATE courses SET enrolled = 5 ...` (số tự tính) |
| `for_update` | `SELECT capacity, enrolled ... FOR UPDATE` |
| `nowait` | `SELECT capacity, enrolled ... FOR UPDATE NOWAIT` |
| `atomic` | `UPDATE courses SET enrolled = enrolled + 1 WHERE id = 1 AND enrolled < capacity` |
| `optimistic` | `UPDATE courses SET enrolled = enrolled + 1, version = version + 1 WHERE id = 1 AND version = 7`, thử lại tối đa 5 lần |

### 14.2. 200 sinh viên tranh lớp 30 chỗ

Tài liệu viết một chương trình bắn 200 yêu cầu cùng lúc qua 120 kết nối, thẳng vào MySQL:

| Cách | Thành công | Không thành công | Số bản ghi và `enrolled` trong DB | Đánh giá |
| :--- | ---: | :--- | :--- | :--- |
| `naive` | **200** | 0 | 200 bản ghi, `enrolled = 3` | Sai cả hai chỗ |
| `for_update` | 30 | 170 hết chỗ | 30 và 30 | Đúng, mọi người xếp hàng |
| `nowait` | **4** | 196 lỗi 3572 | 4 và 4 | Từ chối oan, lớp còn 26 chỗ |
| `atomic` | 30 | 170 hết chỗ | 30 và 30 | Đúng, câu lệnh gọn nhất |
| `optimistic` | **11** | 189 xung đột | 11 và 11 | Không vượt sĩ số, nhưng có thể bỏ sót |

**Đọc bảng:**

- `naive` dính **cả hai lỗi**: check-then-act làm vượt 170 chỗ, còn lost update làm bộ đếm chỉ ghi 3 trong khi có 200 bản ghi.
- `nowait` không sai dữ liệu, nhưng đuổi gần hết mọi người khi lớp còn trống.
- `optimistic` kém khi có **tranh chấp cao**: mỗi lần chỉ một người ghi được, những người còn lại phải làm lại.

> `optimistic` chỉ lấp được 11 chỗ vì chương trình thử lại **ngay lập tức** không nghỉ, nên nhiều người dùng hết 5 lần thử mà vẫn thua. Đo lại với một khoảng nghỉ ngẫu nhiên (50 đến 200 ms, tăng dần) giữa các lần thử thì lấp đủ 30 chỗ. Bài học: optimistic lock không bao giờ làm sai dữ liệu, nhưng ở điểm nóng thì kết quả phụ thuộc vào cách thử lại. Dùng `atomic` cho trường hợp này.

### 14.3. Lock đúng nhưng giữ lâu

Trước khi đăng ký phải gọi API học phí, mất 300 ms. Đặt lời gọi đó ở đâu?

![Gọi API trong transaction làm mọi người chờ nối đuôi, gọi trước transaction thì chạy song song](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/08-lock-duration.png)

| 100 yêu cầu, chờ khóa tối đa 10 giây | Thành công | Lỗi 1205 | Tổng thời gian |
| :--- | ---: | ---: | ---: |
| Gọi API **trong** transaction, sau `FOR UPDATE` | 37 | **63** | 11,3 giây |
| Gọi API **trước** transaction | 100 | 0 | 0,5 giây |

Khi giữ khóa 300 ms, mỗi giây chỉ phục vụ được khoảng 3 người, ai chờ quá 10 giây thì nhận lỗi.

```sql
-- gọi API học phí ở đây, chưa khóa gì

START TRANSACTION;
UPDATE courses SET enrolled = enrolled + 1
WHERE id = 1 AND enrolled < capacity;
-- 0 rows: ROLLBACK, báo hết chỗ, DỪNG

INSERT INTO registrations (student_id, course_id) VALUES (9002, 1);
COMMIT;
```

> Đừng đi thẳng từ `UPDATE` sang `INSERT` mà quên bước kiểm tra số dòng ở giữa. Thiếu bước này thì khi hết chỗ, `UPDATE` trả về 0 rows nhưng sinh viên vẫn được thêm vào lớp.

### 14.4. Ba lỗi còn lại

| Tình huống | Cách sai | Kết quả sai | Cách đúng | Kết quả đúng |
| :--- | :--- | :--- | :--- | :--- |
| 20 sinh viên, mỗi người bấm 5 lần | `SELECT COUNT` rồi `INSERT` | 65 bản ghi cho 20 người | `UNIQUE (student_id, course_id)` | 20 bản ghi |
| Giỏ 2 môn, 100 yêu cầu | Khóa theo thứ tự client gửi | 51 deadlock | Sắp xếp id trước khi khóa | 0 deadlock |
| Tối đa 6 tín chỉ, 50 sinh viên, mỗi người gửi 2 yêu cầu | Đọc tổng rồi `INSERT` | 50/50 người có 9 tín chỉ | Khóa dòng sinh viên trước | 50 được, 50 bị từ chối |

---

## 15. Khi database thành nút thắt: Redis và RabbitMQ

*Phần nâng cao, lần đầu học có thể bỏ qua.*

> [!NOTE]
> Mục này là phần mở rộng, giúp bạn trả lời câu hỏi thiết kế hệ thống. **Số liệu ở đây tham khảo từ bài giảng gốc của khóa học**, tài liệu không tự đo lại. Riêng script Lua đã được chạy thử trên Redis.

### 15.1. Vấn đề

Cách `atomic` đúng, nhưng mọi yêu cầu vẫn phải xếp hàng ở **đúng một dòng**. Thử với 5.000 sinh viên, 200 yêu cầu song song, lớp 2.000 chỗ: 95% yêu cầu xong trong 2.529 ms, có 4.914 lần chờ khóa. Trong 5.000 câu `UPDATE` thì 3.000 câu chỉ để trả lời "hết chỗ".

**Ý tưởng:** đặt một lớp chặn cửa trong bộ nhớ trước database, và đẩy việc ghi database ra sau qua hàng đợi.

### 15.2. Luồng xử lý

![API giữ chỗ trong Redis, gửi việc vào RabbitMQ, worker ghi MySQL rồi mới ack](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/08-redis-flow.png)

1. Sinh viên gửi yêu cầu tới API.
2. API chạy script Lua trên **Redis** để giữ chỗ. Hết chỗ thì từ chối ngay, không đụng tới database.
3. Giữ được chỗ thì gửi một message vào **RabbitMQ**, trả về mã **202** (đã nhận, đang xử lý).
4. **Worker** lấy message.
5. Worker ghi vào **MySQL**, vẫn kiểm tra `enrolled < capacity`.
6. Cập nhật trạng thái để sinh viên xem.
7. **Ack** message, báo RabbitMQ là đã xong.

### 15.3. Vì sao cần script Lua?

Nếu ứng dụng gọi `GET` rồi `DECR` thì lại là check-then-act, bán lố y như `naive`. Redis chạy cả script Lua như **một thao tác nguyên tử**:

```lua
if redis.call('SISMEMBER', KEYS[2], ARGV[1]) == 1 then
    return -2                             -- đã đăng ký
end
if tonumber(redis.call('GET', KEYS[1]) or '0') <= 0 then
    return -1                             -- hết chỗ
end
redis.call('DECR', KEYS[1])
redis.call('SADD', KEYS[2], ARGV[1])
return 1                                  -- giữ chỗ thành công
```

Chạy thử với lớp 2 chỗ, lần lượt các sinh viên 101, 101, 102, 103:

```text
101 -> 1      giữ chỗ
101 -> -2     bấm lần hai
102 -> 1      giữ chỗ
103 -> -1     hết chỗ
```

**Đọc từng bước:** `SISMEMBER` hỏi "sinh viên này có trong danh sách đã đăng ký chưa?". `GET` lấy số chỗ còn lại. `DECR` bớt đi một chỗ. `SADD` ghi tên vào danh sách. Bốn việc này nằm trong **một** script nên không lệnh nào của người khác chen vào giữa được. Con số trả về là quy ước do ta đặt: `1` là thành công, `-1` là hết chỗ, `-2` là đã đăng ký rồi.

### 15.4. Các chi tiết không được bỏ

| Chi tiết | Bỏ đi thì sao? |
| :--- | :--- |
| Kiểm tra và trừ chỗ trong một script | Bán lố |
| Ack **sau** khi `COMMIT` | Worker chết giữa chừng là mất đăng ký |
| Worker **idempotent** (làm lại nhiều lần vẫn ra một kết quả, nhờ `UNIQUE`) | RabbitMQ giao lại message thì thành bản ghi trùng |
| Database vẫn kiểm tra sĩ số | Redis lệch thì vượt sĩ số |
| Worker gom nhiều message vào một transaction | Ghi chậm hơn tốc độ nhận |
| Có công việc **đối soát** định kỳ giữa Redis và MySQL | Ứng dụng chết sau khi giữ chỗ mà chưa gửi message thì chỗ đó bị giữ mãi |

Ghi nhớ: **MySQL vẫn là nguồn sự thật**. Redis chỉ là người gác cửa, có thể sai, và database là chốt chặn cuối cùng.

### 15.5. Kết quả và lựa chọn

| Lớp 2.000 chỗ, 5.000 sinh viên | p95 của API | Số câu `UPDATE` vào DB | Worker ghi xong sau |
| :--- | ---: | ---: | :--- |
| Chỉ database, `atomic` | 2.529 ms | 5.000 | Không có worker |
| Redis và RabbitMQ, ghi từng message | 142 ms | 2.000 | 26 giây |
| Redis và RabbitMQ, gom 50 message | 131 ms | 40 | 0 giây |

(p95 là mức thời gian mà 95% yêu cầu hoàn thành trong đó.)

| | Chỉ database | Redis, RabbitMQ và worker |
| :--- | :--- | :--- |
| API trả về | 200: chắc chắn có chỗ | 202: đã giữ chỗ, đang xử lý |
| Phải vận hành | MySQL | MySQL, Redis, RabbitMQ, worker, đối soát |
| Điểm yếu | Quá tải vì một dòng nóng | Dữ liệu lệch giữa các hệ thống |
| Nên dùng khi | Vài trăm yêu cầu mỗi giây vào một dòng | Hàng nghìn yêu cầu mỗi giây vào vài dòng nóng |

> [!TIP]
> Muốn luyện nhận ra từng kiểu race condition trong câu SQL, và tập thiết kế database cho một trang bán vé? Học tiếp [bài Race Condition](../../system-design/01-race-condition.md) ở phần System Design.

> [!IMPORTANT]
> **Bắt đầu bằng `atomic`**, đo đạc, chỉ thêm Redis và hàng đợi khi số liệu cho thấy database đã là nút thắt. Trả lời được "khi nào **không** cần" thường gây ấn tượng tốt hơn là kể tên nhiều công nghệ.

---

## 16. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Tưởng một câu lỗi là cả transaction tự hủy | Phần trước vẫn còn, phải tự `ROLLBACK` |
| 2 | Đặt `commit()` trong `finally` | Lưu dữ liệu dở dang. `commit()` là dòng cuối của `try` |
| 3 | Bắt lỗi trong phương thức `@Transactional` rồi bỏ qua | Spring vẫn `commit`. Ném lỗi ra ngoài |
| 4 | Ném checked exception mà không khai báo `rollbackFor` | Spring không rollback |
| 5 | Chạy `CREATE`, `ALTER`, `TRUNCATE` giữa transaction | `COMMIT` ngầm, không hoàn tác được |
| 6 | Đọc số dư, tự tính, ghi đè | Lost update. Dùng atomic update, `FOR UPDATE` hoặc `version` |
| 7 | Nâng isolation level để sửa lost update | Không cứu được ở RC, RR, và khi đọc ghi ở hai request |
| 8 | Không kiểm tra số dòng sau atomic update | 0 rows vẫn tạo đơn, bán lố |
| 9 | Đọc bằng `FOR SHARE` rồi `UPDATE` chính dòng đó | Deadlock. Dùng `FOR UPDATE` |
| 10 | `FOR UPDATE` trên kết quả rỗng rồi `INSERT` | Deadlock ở RR, trùng dữ liệu ở RC. Dùng `UNIQUE` hoặc dòng đại diện |
| 11 | Có `SELECT` thường trước khi khóa dòng đại diện (RR) | Kiểm tra trên snapshot cũ, khóa thành vô ích |
| 12 | Khóa nhiều dòng theo thứ tự tùy ý | Deadlock. Sắp xếp id trước |
| 13 | Không có vòng lặp thử lại cho 1213 và 1205 | Người dùng nhận lỗi vô cớ |
| 14 | Thử lại sau 1205 mà không `ROLLBACK` | Phần đã làm bị thực hiện hai lần |
| 15 | Gọi API, gửi email trong transaction | Giữ khóa lâu, người khác bị 1205 |
| 16 | `UPDATE`, `DELETE` theo cột không có index | Khóa cả bảng ở RR |
| 17 | Chỉ chặn bấm hai lần ở giao diện | Vẫn trùng. Phải có `UNIQUE` |

---

## 17. Tổng hợp cú pháp

```sql
-- Transaction
START TRANSACTION;
COMMIT;
ROLLBACK;
SAVEPOINT sp1;
ROLLBACK TO SAVEPOINT sp1;
START TRANSACTION WITH CONSISTENT SNAPSHOT;

-- Isolation level
SELECT @@transaction_isolation;
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- Đọc có khóa
SELECT * FROM wallets WHERE user_id = 1 FOR UPDATE;
SELECT * FROM wallets WHERE user_id = 1 FOR SHARE;
SELECT * FROM orders WHERE status = 'PENDING' ORDER BY id LIMIT 3 FOR UPDATE SKIP LOCKED;
SELECT * FROM coupons WHERE code = 'FREESHIP' FOR UPDATE NOWAIT;

-- Atomic update, nhớ kiểm tra số dòng
UPDATE inventory SET stock = stock - 1 WHERE product_id = 4 AND stock >= 1;

-- Optimistic lock, nhớ kiểm tra số dòng
UPDATE wallets SET balance = 700000, version = version + 1 WHERE user_id = 1 AND version = 0;

-- Theo dõi
SELECT * FROM information_schema.innodb_trx;           -- transaction đang mở
SELECT * FROM performance_schema.data_locks;           -- ai đang khóa gì
SELECT * FROM sys.innodb_lock_waits;                   -- ai đang chờ ai
SHOW ENGINE INNODB STATUS;                             -- deadlock gần nhất
SET SESSION innodb_lock_wait_timeout = 5;
```

| Mã lỗi | Ý nghĩa | Nên làm gì |
| :---: | :--- | :--- |
| 1062 | Trùng khóa chính hoặc `UNIQUE` | Coi là "đã có rồi", báo cho người dùng |
| 1205 | Chờ khóa quá lâu | `ROLLBACK`, thử lại |
| 1213 | Deadlock | `ROLLBACK`, thử lại |
| 3572 | `NOWAIT` gặp dòng đang bị khóa | Báo "đang có người thao tác" |
| 3819 | Vi phạm `CHECK` | `ROLLBACK`, báo lỗi, không thử lại |

---

## 18. Tóm tắt nhanh

> [!NOTE]
> - **Transaction** là một nhóm câu lệnh thành công cùng nhau hoặc cùng bị hoàn tác. **ACID**: undo log lo A, ràng buộc và ứng dụng lo C, MVCC và lock lo I, redo log lo D.
> - Lỗi giữa chừng **không tự rollback** (trừ 1213). Gặp lỗi nào cũng `ROLLBACK`. DDL thì `COMMIT` ngầm.
> - MySQL mặc định **REPEATABLE READ**: snapshot chụp ở câu `SELECT` đầu tiên, dùng tới hết transaction. RC thì mỗi câu chụp mới.
> - `SELECT` thường là **snapshot read**, không khóa, có thể cũ. `FOR UPDATE` và mọi câu ghi là **current read**, bản mới nhất, có khóa.
> - Khóa giữ tới `COMMIT`. Đọc để rồi ghi thì dùng `FOR UPDATE`, đừng dùng `FOR SHARE`.
> - Đừng **đọc, tính, ghi**. Dùng **atomic update** (kiểm tra số dòng), `FOR UPDATE`, hoặc `version`. Nâng isolation level không sửa được lỗi logic.
> - **Deadlock** là chờ vòng tròn. Tránh bằng cách khóa theo thứ tự cố định, và luôn có vòng lặp thử lại.
> - Luật "chưa có" thì `FOR UPDATE` không có gì để khóa. Dùng **`UNIQUE`** hoặc **khóa dòng đại diện ở đầu transaction**.
> - Transaction **càng ngắn càng tốt**, không gọi API bên trong.
> - Bắt đầu bằng atomic update. Chỉ thêm Redis và hàng đợi khi đã đo thấy database là nút thắt.

---

## 19. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.
>
> Các ví dụ trong bài đã thêm và sửa dữ liệu, nên hãy chạy lại script ở [mục 1](#1-chuẩn-bị-dữ-liệu) trước khi làm để kết quả giống lời giải.

### 19.1. Dễ: Ví của An còn bao nhiêu?

Ví của An (mã 1) đang có 1.000.000. Đọc lần lượt và tính số dư cuối cùng, trước khi mở lời giải:

```sql
START TRANSACTION;
UPDATE wallets SET balance = balance - 100000 WHERE user_id = 1;
ROLLBACK;

UPDATE wallets SET balance = balance - 200000 WHERE user_id = 1;
ROLLBACK;

START TRANSACTION;
UPDATE wallets SET balance = balance - 300000 WHERE user_id = 1;
SAVEPOINT s1;
UPDATE wallets SET balance = balance - 50000 WHERE user_id = 1;
ROLLBACK TO SAVEPOINT s1;
COMMIT;

SELECT balance FROM wallets WHERE user_id = 1;
```

<details>
<summary><b>Gợi ý</b></summary>

Câu `UPDATE` thứ hai không nằm trong `START TRANSACTION` nào. Khi `autocommit = 1`, nó được lưu lúc nào?

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
CALL reset_data();
START TRANSACTION;
UPDATE wallets SET balance = balance - 100000 WHERE user_id = 1;
-- → 1 row
ROLLBACK;
UPDATE wallets SET balance = balance - 200000 WHERE user_id = 1;
-- → 1 row
ROLLBACK;
START TRANSACTION;
UPDATE wallets SET balance = balance - 300000 WHERE user_id = 1;
-- → 1 row
SAVEPOINT s1;
UPDATE wallets SET balance = balance - 50000 WHERE user_id = 1;
-- → 1 row
ROLLBACK TO SAVEPOINT s1;
COMMIT;
SELECT balance FROM wallets WHERE user_id = 1;
-- → 500000
```

- 100.000: đã hoàn tác.
- 200.000: **đã lưu** ngay khi chạy xong, câu `ROLLBACK` phía sau không còn gì để hoàn tác.
- 300.000: được lưu bởi `COMMIT`.
- 50.000: bỏ đi vì lùi về `s1`.

Còn lại 1.000.000 - 200.000 - 300.000 = 500.000.

</details>

### 19.2. Vừa: Mua hai chiếc áo

Bình (mã 2) mua 2 áo thun (sản phẩm 1), giá 150.000 một chiếc, đơn hàng mang mã 202. Viết transaction gồm bốn việc: trừ kho, trừ ví, tạo đơn, tạo chi tiết đơn. Mỗi câu `UPDATE` phải **tự kiểm tra** đủ hàng, đủ tiền. Sau đó thử viết cho trường hợp mua laptop (sản phẩm 5) đang hết hàng.

<details>
<summary><b>Gợi ý</b></summary>

Đưa điều kiện vào `WHERE`: `... AND stock >= 2`. Câu lệnh báo `0 rows` nghĩa là không đủ, ứng dụng phải `ROLLBACK`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
CALL reset_data();
START TRANSACTION;
UPDATE inventory SET stock = stock - 2 WHERE product_id = 1 AND stock >= 2;
-- → 1 row
UPDATE wallets SET balance = balance - 300000 WHERE user_id = 2 AND balance >= 300000;
-- → 1 row
INSERT INTO orders (id, user_id) VALUES (202, 2);
-- → 1 row
INSERT INTO order_items (order_id, product_id, quantity) VALUES (202, 1, 2);
-- → 1 row
COMMIT;
SELECT stock FROM inventory WHERE product_id = 1;
-- → 98
SELECT balance FROM wallets WHERE user_id = 2;
-- → 700000
```

Mua laptop thì dừng ngay ở bước đầu:

```sql
START TRANSACTION;
UPDATE inventory SET stock = stock - 1 WHERE product_id = 5 AND stock >= 1;
-- → 0 rows
ROLLBACK;
```

`0 rows` **không phải là lỗi**, MySQL không ném gì cả. Ứng dụng mà không đọc con số này thì cứ thế trừ tiền khách cho một chiếc laptop không tồn tại.

</details>

### 19.3. Khó: Một mã giảm giá, hai người dùng

Mã `FREESHIP` chỉ còn **1** lượt. An và Chi bấm dùng mã gần như cùng lúc. Code hiện tại làm hai bước: `SELECT remaining`, thấy lớn hơn 0 thì `UPDATE ... SET remaining = remaining - 1`.

1. Mở hai session, sắp xếp thứ tự các câu lệnh để **cả hai** đều dùng được mã.
2. Sửa bằng **một** câu lệnh, không cần `SELECT` trước.

<details>
<summary><b>Gợi ý</b></summary>

Cho cả hai cùng `SELECT` trước khi ai kịp `UPDATE`. Cách sửa: gộp câu hỏi và hành động vào một câu, để dòng bị khóa trong lúc vừa kiểm tra vừa trừ.

</details>

<details>
<summary><b>Lời giải</b></summary>

Chuẩn bị: `UPDATE coupons SET remaining = 1 WHERE code = 'FREESHIP';`

**Câu 1:**

| Bước | Session A (An) | Session B (Chi) |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT remaining FROM coupons`<br>`WHERE code = 'FREESHIP';`<br>→ 1 |  |
| 3 |  | `SELECT remaining FROM coupons`<br>`WHERE code = 'FREESHIP';`<br>→ 1 |
| 4 | `UPDATE coupons`<br>`SET remaining = remaining - 1`<br>`WHERE code = 'FREESHIP';`<br>→ 1 row |  |
| 5 | `COMMIT;` |  |
| 6 |  | `UPDATE coupons`<br>`SET remaining = remaining - 1`<br>`WHERE code = 'FREESHIP';`<br>→ 1 row |
| 7 |  | `COMMIT;` |

Còn lại: `remaining = -1`. Hai người cùng được miễn phí vận chuyển bằng một lượt.

**Câu 2:**

| Bước | Session A (An) | Session B (Chi) |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `UPDATE coupons`<br>`SET remaining = remaining - 1`<br>`WHERE code = 'FREESHIP' AND remaining > 0;`<br>→ 1 row |  |
| 3 |  | Cùng câu lệnh đó<br>→ **chờ** |
| 4 | `COMMIT;` |  |
| 5 |  | → 0 rows |

`UPDATE` khóa dòng rồi mới kiểm tra điều kiện trên bản **mới nhất**, nên Chi thấy số lượt đã về 0. Ứng dụng đọc được `0 rows` thì báo "mã đã hết". Thêm một lớp bảo vệ nữa: `ALTER TABLE coupons ADD CONSTRAINT chk_remaining CHECK (remaining >= 0);`, để lỡ có đoạn code nào quên thì cơ sở dữ liệu vẫn chặn.

</details>

### 19.4. Luyện thêm: năm câu đoán kết quả

Che đáp án lại, viết kết quả ra giấy rồi mới mở. Mỗi câu gài đúng một chỗ hay nhầm.

**Câu 1.**

```sql
CALL reset_data();
UPDATE wallets SET balance = balance - 200000 WHERE user_id = 1;
ROLLBACK;
SELECT balance FROM wallets WHERE user_id = 1;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+---------+
| balance |
+---------+
|  800000 |
+---------+
1 row in set
```

Tiền vẫn bị trừ. Không có `START TRANSACTION` thì mỗi câu lệnh tự thành một transaction và được `COMMIT` ngay khi chạy xong (autocommit), nên `ROLLBACK` không còn gì để hoàn lại.

</details>

**Câu 2.**

```sql
CALL reset_data();
START TRANSACTION;
UPDATE wallets SET balance = balance - 200000 WHERE user_id = 1;
CREATE TABLE IF NOT EXISTS notes (id INT);
ROLLBACK;
SELECT balance FROM wallets WHERE user_id = 1;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+---------+
| balance |
+---------+
|  800000 |
+---------+
1 row in set
```

Tiền cũng bị trừ. `CREATE TABLE` là lệnh thay đổi cấu trúc, MySQL tự `COMMIT` mọi thứ đang dở **trước** khi chạy nó. Vì vậy đừng trộn `CREATE`, `ALTER`, `DROP`, `TRUNCATE` vào giữa một transaction.

</details>

**Câu 3.**

```sql
CALL reset_data();
START TRANSACTION;
UPDATE wallets SET balance = balance - 100000 WHERE user_id = 1;
SAVEPOINT s1;
UPDATE wallets SET balance = balance - 300000 WHERE user_id = 1;
ROLLBACK TO SAVEPOINT s1;
COMMIT;
SELECT balance FROM wallets WHERE user_id = 1;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+---------+
| balance |
+---------+
|  900000 |
+---------+
1 row in set
```

Chỉ phần sau `s1` bị bỏ, phần trước vẫn còn và được `COMMIT`. `ROLLBACK TO SAVEPOINT` không kết thúc transaction, nên vẫn phải có `COMMIT` ở cuối.

</details>

**Câu 4.**

```sql
CALL reset_data();
START TRANSACTION;
INSERT INTO orders (id, user_id) VALUES (201, 1);
UPDATE inventory SET stock = stock - 1 WHERE product_id = 5;
COMMIT;
SELECT COUNT(*) AS new_orders FROM orders WHERE id = 201;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
ERROR 3819 (HY000): Check constraint 'chk_stock' is violated.
+------------+
| new_orders |
+------------+
|          1 |
+------------+
1 row in set
```

Laptop đã hết hàng nên câu `UPDATE` bị lỗi, nhưng chỉ **riêng câu đó** được hoàn lại. Transaction vẫn đang mở, và `COMMIT` lưu luôn đơn hàng không có hàng. Trong code thật phải bắt lỗi rồi gọi `ROLLBACK`, `@Transactional` của Spring làm giúp việc này. (Chạy bằng cửa sổ dòng lệnh thì gõ từng câu, vì chạy cả khối sẽ dừng ở câu lỗi.)

</details>

**Câu 5.**

```sql
CALL reset_data();
START TRANSACTION;
INSERT INTO bookings (room_id, start_at, end_at, booked_by)
VALUES (1, '2026-10-10 09:00:00', '2026-10-10 10:00:00', 'An');
ROLLBACK;
INSERT INTO bookings (room_id, start_at, end_at, booked_by)
VALUES (1, '2026-10-10 09:00:00', '2026-10-10 10:00:00', 'Binh');
SELECT id, booked_by FROM bookings;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+----+-----------+
| id | booked_by |
+----+-----------+
|  2 | Binh      |
+----+-----------+
1 row in set
```

Số của Bình là 2, không phải 1. Bộ đếm `AUTO_INCREMENT` không quay lại khi `ROLLBACK`, vì nếu trả số về thì các transaction khác phải đứng chờ nhau. Vì vậy đừng dùng `id` làm số hóa đơn cần liền mạch.

</details>

---

## 20. Câu hỏi ôn tập

> Tự trả lời trước rồi bấm vào từng câu để xem đáp án.

### Cơ bản về transaction

<details>
<summary><b>Câu 1:</b> Transaction là gì? Cho một ví dụ cần transaction.</summary>

Là một nhóm câu lệnh được coi là một đơn vị, hoặc tất cả thành công hoặc tất cả bị hoàn tác. Ví dụ mua hàng: trừ tiền, trừ kho, tạo đơn. Hỏng ở bước nào thì cũng phải trả lại như ban đầu.

</details>

<details>
<summary><b>Câu 2:</b> Giải thích ACID và cơ chế InnoDB dùng cho từng tính chất.</summary>

Atomicity: tất cả hoặc không gì cả, nhờ undo log. Consistency: dữ liệu luôn thỏa ràng buộc, nhờ các ràng buộc đã khai báo và logic đúng của ứng dụng. Isolation: chạy song song không giẫm chân nhau, nhờ MVCC và lock. Durability: đã `COMMIT` thì không mất, nhờ redo log ghi xuống đĩa.

</details>

<details>
<summary><b>Câu 3:</b> <code>autocommit = 1</code> nghĩa là gì?</summary>

Mỗi câu lệnh lẻ là một transaction, chạy xong là `COMMIT` ngay. Muốn gom nhiều câu thì phải viết `START TRANSACTION`.

</details>

<details>
<summary><b>Câu 4:</b> Trong transaction có một câu bị lỗi <code>CHECK</code>. Những câu trước đó có bị hoàn tác không?</summary>

Không. Chỉ câu lỗi bị hủy, transaction vẫn mở và các thay đổi trước vẫn còn. Ứng dụng phải tự `ROLLBACK`.

</details>

<details>
<summary><b>Câu 5:</b> Lỗi 1205 và 1213 khác nhau thế nào?</summary>

1205 là chờ khóa quá lâu, chỉ câu lỗi bị hoàn tác và transaction vẫn mở. 1213 là deadlock, toàn bộ transaction bị hoàn tác. Cả hai đều nên `ROLLBACK` rồi thử lại cả transaction.

</details>

<details>
<summary><b>Câu 6:</b> Kể các trường hợp <code>ROLLBACK</code> không hoàn tác được.</summary>

Khi đã có DDL như `CREATE`, `ALTER`, `TRUNCATE` ở giữa, vì chúng gây `COMMIT` ngầm. Khi bảng dùng engine không có transaction như `MEMORY`, `MyISAM`. Giá trị `AUTO_INCREMENT` đã cấp cũng không được trả lại.

</details>

<details>
<summary><b>Câu 7:</b> <code>SAVEPOINT</code> dùng để làm gì?</summary>

Đánh dấu một mốc trong transaction để có thể hoàn tác một phần bằng `ROLLBACK TO SAVEPOINT`, phần trước mốc vẫn giữ và transaction vẫn mở. Ví dụ bỏ món hết hàng mà giữ các món khác trong đơn.

</details>

### Transaction trong Java

<details>
<summary><b>Câu 8:</b> Vì sao không nên đặt <code>commit()</code> trong <code>finally</code>?</summary>

Vì `finally` chạy cả khi có lỗi, nên dữ liệu dở dang cũng được lưu. `commit()` phải là dòng cuối của `try`, còn `rollback()` nằm trong `catch`.

</details>

<details>
<summary><b>Câu 9:</b> <code>@Transactional</code> mặc định rollback với những loại exception nào?</summary>

Với `RuntimeException` và `Error`. Checked exception thì vẫn `commit`, trừ khi khai báo `rollbackFor = Exception.class`.

</details>

<details>
<summary><b>Câu 10:</b> Phương thức A gọi phương thức B có <code>@Transactional</code> trong cùng một lớp. Transaction có được mở không?</summary>

Không, nếu A không có `@Transactional`. Annotation hoạt động nhờ proxy bọc ngoài, mà gọi `this.B()` thì không đi qua proxy. Nên chuyển B sang một service khác.

</details>

### Isolation level và MVCC

<details>
<summary><b>Câu 11:</b> Phân biệt dirty read, non-repeatable read và phantom read.</summary>

Dirty read: đọc dữ liệu người khác chưa `COMMIT`. Non-repeatable read: đọc cùng một dòng hai lần ra hai giá trị. Phantom read: cùng điều kiện, lần sau xuất hiện thêm dòng mới.

</details>

<details>
<summary><b>Câu 12:</b> Kể bốn isolation level và cho biết mỗi level chặn được gì.</summary>

`READ UNCOMMITTED` không chặn gì. `READ COMMITTED` chặn dirty read. `REPEATABLE READ` chặn thêm non-repeatable read, và trong InnoDB chặn cả phantom với `SELECT` thường. `SERIALIZABLE` chặn tất cả, vì mọi `SELECT` trong transaction tự khóa.

</details>

<details>
<summary><b>Câu 13:</b> Isolation level mặc định của MySQL là gì? Của PostgreSQL và Oracle?</summary>

MySQL là `REPEATABLE READ`. PostgreSQL, Oracle và SQL Server là `READ COMMITTED`.

</details>

<details>
<summary><b>Câu 14:</b> MVCC là gì? Nó giúp gì?</summary>

InnoDB giữ nhiều phiên bản của mỗi dòng nhờ undo log. `SELECT` thường đọc phiên bản đúng với snapshot của mình, không cần khóa. Nhờ vậy đọc không chặn ghi và ghi không chặn đọc.

</details>

<details>
<summary><b>Câu 15:</b> Ở <code>REPEATABLE READ</code>, snapshot được chụp lúc nào?</summary>

Ở câu `SELECT` thường đầu tiên của transaction, không phải lúc `START TRANSACTION`. Muốn chụp ngay lúc mở thì dùng `START TRANSACTION WITH CONSISTENT SNAPSHOT`.

</details>

<details>
<summary><b>Câu 16:</b> Snapshot read và current read khác nhau thế nào?</summary>

Snapshot read là `SELECT` thường, đọc bản theo snapshot nên có thể cũ, không khóa. Current read là `SELECT ... FOR UPDATE`, `FOR SHARE` và mọi câu ghi, đọc bản mới nhất đã `COMMIT` và có khóa.

</details>

### Lock

<details>
<summary><b>Câu 17:</b> Phân biệt khóa S và khóa X.</summary>

S là khóa chia sẻ, nhiều người cùng giữ được, cấm sửa. X là khóa độc quyền, chỉ một người giữ, chặn cả S và X của người khác. Cả hai được giữ tới khi `COMMIT` hoặc `ROLLBACK`.

</details>

<details>
<summary><b>Câu 18:</b> Một dòng đang bị khóa X. <code>SELECT</code> thường trên dòng đó có phải chờ không?</summary>

Không. `SELECT` thường không xin khóa, nó đọc phiên bản cũ nhờ MVCC. Chỉ `SELECT ... FOR SHARE`, `FOR UPDATE` và các câu ghi mới phải chờ. Ngoại lệ là `SELECT` trong transaction ở `SERIALIZABLE`.

</details>

<details>
<summary><b>Câu 19:</b> Khi nào dùng <code>FOR UPDATE</code>, khi nào dùng <code>FOR SHARE</code>?</summary>

`FOR UPDATE` khi đọc để rồi ghi chính dòng đó. `FOR SHARE` khi chỉ cần dòng đó không bị sửa trong lúc làm việc khác. Đọc bằng `FOR SHARE` rồi `UPDATE` dễ gây deadlock khi hai bên cùng giữ S và cùng muốn nâng lên X.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao <code>UPDATE</code> theo cột không có index lại nguy hiểm?</summary>

InnoDB khóa mọi dòng nó quét qua. Không có index thì phải quét cả bảng, nên ở RR gần như khóa cả bảng dù chỉ sửa một dòng.

</details>

### Lost update và deadlock

<details>
<summary><b>Câu 21:</b> Lost update là gì? Nâng isolation level có sửa được không?</summary>

Là hai bên cùng đọc một giá trị, cùng tính rồi ghi, bên sau ghi đè làm mất thay đổi của bên trước. Ở MySQL, RC và RR không cứu được. `SERIALIZABLE` cứu được nếu đọc và ghi cùng một transaction, nhưng bằng deadlock. Đọc và ghi ở hai request thì level nào cũng không cứu được.

</details>

<details>
<summary><b>Câu 22:</b> Nêu ba cách sửa lost update và khi nào dùng cách nào.</summary>

Atomic update `SET balance = balance - 100 WHERE ... AND balance >= 100` cho bộ đếm, số dư. `SELECT ... FOR UPDATE` khi cần đọc ra để kiểm tra logic phức tạp. Optimistic lock với cột `version` khi ít tranh chấp hoặc đọc và ghi ở hai request.

</details>

<details>
<summary><b>Câu 23:</b> Pessimistic lock và optimistic lock khác nhau thế nào?</summary>

Pessimistic khóa ngay khi đọc, người khác phải chờ, hợp khi tranh chấp nhiều. Optimistic không khóa, lúc ghi mới kiểm tra `version` có đổi không, nếu đổi thì làm lại, hợp khi ít tranh chấp.

</details>

<details>
<summary><b>Câu 24:</b> Deadlock là gì? InnoDB xử lý thế nào?</summary>

Là các transaction chờ nhau thành vòng tròn. InnoDB phát hiện gần như ngay lập tức, chọn bên có ít thay đổi hơn để hủy toàn bộ và trả lỗi 1213, bên còn lại chạy tiếp.

</details>

<details>
<summary><b>Câu 25:</b> Làm sao để giảm deadlock?</summary>

Khóa các dòng theo thứ tự cố định, ví dụ sắp xếp id trước. Giữ transaction ngắn. Có index để khóa ít dòng. `INSERT` thẳng và để `UNIQUE` chặn trùng thay vì kiểm tra trước. Và luôn có vòng lặp thử lại, vì không loại bỏ hết được.

</details>

### Tình huống thực tế

<details>
<summary><b>Câu 26:</b> Hai người cùng mua sản phẩm cuối cùng. Viết thế nào để không bán lố?</summary>

`UPDATE inventory SET stock = stock - 1 WHERE product_id = ? AND stock >= 1`, rồi kiểm tra số dòng. Được 1 thì tạo đơn trong cùng transaction, được 0 thì `ROLLBACK` và báo hết hàng.

</details>

<details>
<summary><b>Câu 27:</b> Làm sao để hai người không đặt trùng một phòng họp?</summary>

Khóa dòng của phòng trong bảng `rooms` bằng `FOR UPDATE` ngay đầu transaction, rồi mới kiểm tra và `INSERT`. Hoặc chia thời gian thành ô và đặt khóa chính `(room_id, slot_start)`, người sau nhận lỗi 1062.

</details>

<details>
<summary><b>Câu 28:</b> Người dùng bấm nút hai lần tạo ra hai bản ghi. Sửa thế nào cho chắc?</summary>

Thêm ràng buộc `UNIQUE` trên cặp cột xác định sự trùng, bắt lỗi 1062 và coi là đã có. Khóa nút ở giao diện chỉ hỗ trợ thêm, không đủ.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao không nên gọi API ngoài trong transaction?</summary>

Vì khóa bị giữ suốt thời gian chờ API. Giữ 300 ms thì mỗi giây chỉ phục vụ được khoảng 3 người trên cùng một dòng, những người khác chờ rồi nhận lỗi 1205. Hãy gọi trước khi mở transaction.

</details>

<details>
<summary><b>Câu 30:</b> Khi nào mới cần thêm Redis và hàng đợi trước database?</summary>

Khi đã đo và thấy database là nút thắt, thường là hàng nghìn yêu cầu mỗi giây dồn vào vài dòng. Khi đó Redis giữ chỗ bằng script Lua, hàng đợi đưa việc cho worker ghi database. Đổi lại phải xử lý dữ liệu lệch, giao lại message và đối soát. Dưới mức đó thì atomic update là đủ.

</details>

> [!TIP]
> **Muốn đi sâu hơn:** tìm ai đang giữ khóa khi hệ thống thật bị nghẽn ở bài [theo dõi và tìm lỗi](../administration/03-monitoring-and-troubleshooting.md), hai người mua chung một vé ở bài [race condition](../../system-design/01-race-condition.md), và giao dịch nằm trên hai máy ở bài [sharding](../scaling/02-sharding.md).

---

| [« Bài 7: Chỉ mục](./07-indexes.md) | [Về đầu trang](#bài-8-giao-dịch-transactions) | [Bài 9: ACID »](./09-acid.md) |
| :--- | :---: | ---: |
