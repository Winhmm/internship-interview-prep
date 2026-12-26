# Bài 9: Bốn tính chất ACID (ACID)

> **Database · SQL · Bài 9/16**
>
> "ACID là gì?" gần như chắc chắn xuất hiện khi phỏng vấn backend. Hầu hết ứng viên đọc được bốn chữ, nhưng khựng lại ở câu hỏi tiếp theo: *"Vậy đang chạy dở mà mất điện thì chuyện gì xảy ra?"*. [Bài 8](./08-transactions.md) đã dạy cách **viết** transaction. Bài này đi vào **bốn lời hứa** đứng sau nó, và không bắt bạn tin suông: với mỗi chữ, ta sẽ cố tình **phá** nó, kể cả tắt ngang máy chủ MySQL giữa chừng, rồi xem lời hứa có được giữ không.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích từng chữ A, C, I, D bằng lời của mình, có ví dụ
- [x] Biết MySQL dùng cơ chế gì để giữ từng lời hứa
- [x] Kể lại chuyện gì xảy ra khi mất điện trước và sau `COMMIT`
- [x] Hiểu vì sao chữ C khác ba chữ còn lại
- [x] Nhìn một lỗi thực tế là chỉ ra được chữ nào bị vi phạm
- [x] Biết ACID tốn kém ở đâu, và khi nào người ta chấp nhận bỏ bớt
- [x] Xử lý khi một nghiệp vụ trải qua nhiều hệ thống

**Bản đồ bài học:**

```mermaid
mindmap
  root((ACID))
    Atomicity
      Tất cả hoặc không
      Undo log
    Consistency
      Luôn đúng luật
      Ràng buộc
      Ứng dụng
    Isolation
      Không giẫm chân
      Bốn mức
      MVCC và lock
    Durability
      Đã chốt là còn
      Redo log
    Mở rộng
      Cái giá
      BASE
      Outbox và Saga
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đừng học thuộc định nghĩa. Với mỗi chữ, nhớ **một câu hỏi**: A "dở dang thì sao?", C "có đúng luật không?", I "người khác chen vào thì sao?", D "mất điện thì còn không?".
> 2. Khi dạy, làm [thí nghiệm tắt ngang máy chủ](#33-tắt-ngang-máy-chủ-trước-khi-commit) ngay trước lớp. Hỏi cả lớp đoán số dư trước khi khởi động lại. Không ai quên được bài học này.
> 3. Dành 10 phút chơi trò [Chữ nào bị vi phạm?](#10-chữ-nào-bị-vi-phạm). Đây là cách kiểm tra hiểu bài nhanh nhất.

> [!NOTE]
> **Kiến thức cần có trước:** mục 1 đến 4 của [bài 8](./08-transactions.md), tức là biết `START TRANSACTION`, `COMMIT`, `ROLLBACK`.
>
> Mọi câu lệnh và mọi thí nghiệm trong bài đã được chạy thật trên **MySQL 8.0.46**, engine **InnoDB**. Số đo thời gian trên máy của bạn sẽ khác, hãy so sánh **tỷ lệ**.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuẩn bị dữ liệu](#1-chuẩn-bị-dữ-liệu)
2. [ACID là gì?](#2-acid-là-gì)
3. [A: Atomicity, tất cả hoặc không gì cả](#3-a-atomicity-tất-cả-hoặc-không-gì-cả)
4. [C: Consistency, luôn đúng luật](#4-c-consistency-luôn-đúng-luật)
5. [I: Isolation, không giẫm chân nhau](#5-i-isolation-không-giẫm-chân-nhau)
6. [D: Durability, đã chốt là còn](#6-d-durability-đã-chốt-là-còn)
7. [Bốn chữ phối hợp với nhau](#7-bốn-chữ-phối-hợp-với-nhau)
8. [Cái giá của ACID, và những lựa chọn khác](#8-cái-giá-của-acid-và-những-lựa-chọn-khác)
9. [Khi nghiệp vụ trải qua nhiều hệ thống](#9-khi-nghiệp-vụ-trải-qua-nhiều-hệ-thống)
10. [Chữ nào bị vi phạm?](#10-chữ-nào-bị-vi-phạm)
11. [Ví dụ tổng hợp: bán vé xem phim](#11-ví-dụ-tổng-hợp-bán-vé-xem-phim)
12. [Lỗi thường gặp](#12-lỗi-thường-gặp)
13. [Tóm tắt nhanh](#13-tóm-tắt-nhanh)
14. [Bài tập thực hành](#14-bài-tập-thực-hành)
15. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An bán nhà cho Bình. Hai người tới phòng công chứng.

- **Cả hai cùng ký thì hợp đồng mới có hiệu lực.** An ký xong mà Bình đổi ý thì tờ giấy bị xé, coi như chưa ai ký gì. Không có chuyện "bán được một nửa".
- **Hợp đồng phải đúng luật.** Nhà đang thế chấp thì công chứng viên từ chối, dù cả hai đều muốn ký.
- **Mỗi cặp ngồi một phòng riêng.** Phòng bên cạnh không nhìn thấy bản nháp của An và Bình, và cũng không ai bán cùng căn nhà đó cho người khác trong lúc này được.
- **Đóng dấu xong là còn mãi.** Hợp đồng được vào sổ lưu. Tối đó văn phòng có mất điện hay dột mái thì căn nhà vẫn là của Bình.

Bốn điều này theo thứ tự chính là **A**, **C**, **I**, **D**. Bạn chuyển tiền, mua vé, đặt hàng mỗi ngày mà không lo lắng, là nhờ database cũng làm việc như phòng công chứng ấy.

![Phòng công chứng: cùng ký hoặc không ai ký, đúng luật, mỗi cặp một phòng, đóng dấu xong là còn mãi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/09-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Atomicity (tính nguyên tử)** | Tất cả hoặc không gì cả | Cùng ký, hoặc xé giấy |
| **Consistency (tính nhất quán)** | Dữ liệu luôn thỏa mọi luật | Hợp đồng đúng luật |
| **Isolation (tính cô lập)** | Chạy cùng lúc mà như chạy lần lượt | Mỗi cặp một phòng riêng |
| **Durability (tính bền vững)** | Đã chốt thì không mất | Đã đóng dấu, vào sổ lưu |
| **Undo log** | Sổ ghi giá trị **cũ**, để quay lại | Bản nháp trước khi sửa |
| **Redo log** | Sổ ghi thay đổi **mới**, để làm lại | Sổ lưu của phòng công chứng |
| **Phục hồi sau sự cố (crash recovery)** | Việc MySQL tự làm khi khởi động lại | Đọc sổ xem đêm qua dở việc gì |
| **Bất biến (invariant)** | Điều luôn phải đúng, dù ai làm gì | "Tổng tiền không tự sinh ra" |
| **Eventual consistency** | Lúc này có thể lệch, một lát sau sẽ khớp | Tin nhắn nhóm, người thấy trước người thấy sau |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1 đến 3.3, 4.1, 4.2, 5.1, 6.1 | Giải thích được bốn chữ bằng ví dụ thật |
| **Lần hai** | 3.4, 3.5, 4.3, 5.2, 5.3, 6.2, 6.3, 7, 10, 11 | Hiểu cơ chế, nhìn lỗi là biết thuộc chữ nào |
| **Khi ôn phỏng vấn** | 6.4, 8, 9 | Cái giá của ACID, BASE, CAP, outbox, saga |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#14-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuẩn bị dữ liệu

### 1.1. Script tạo CSDL

Bài dùng một CSDL nhỏ tên `bank_demo`:

| Bảng | Chứa gì | Dữ liệu ban đầu |
| :--- | :--- | :--- |
| `accounts` | Tài khoản ngân hàng | An **1.000.000**, Bình **500.000**, Chi **200.000**. Tổng cộng **1.700.000** |
| `transfers` | Lịch sử chuyển tiền | Rỗng |
| `showtimes`, `tickets` | Suất chiếu và vé xem phim | Một suất chiếu còn 3 ghế |
| `outbox` | Tin cần gửi, dùng ở mục 9 | Rỗng |

Hãy nhớ con số **1.700.000**. Chuyển tiền qua lại thế nào thì tổng cũng không được đổi. Đó là **bất biến** mà ta sẽ canh chừng suốt bài.

<details>
<summary><b>Bấm để mở script tạo CSDL <code>bank_demo</code></b> (chép toàn bộ và chạy một lần)</summary>

```sql
DROP DATABASE IF EXISTS bank_demo;
CREATE DATABASE bank_demo CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE bank_demo;

CREATE TABLE accounts (
    id INT PRIMARY KEY,
    owner VARCHAR(20) NOT NULL,
    balance BIGINT NOT NULL,
    CONSTRAINT chk_accounts_balance CHECK (balance >= 0)
);

CREATE TABLE transfers (
    id INT AUTO_INCREMENT PRIMARY KEY,
    from_id INT NOT NULL,
    to_id INT NOT NULL,
    amount BIGINT NOT NULL,
    CONSTRAINT chk_transfers_amount CHECK (amount > 0),
    CONSTRAINT fk_transfers_from FOREIGN KEY (from_id) REFERENCES accounts (id),
    CONSTRAINT fk_transfers_to FOREIGN KEY (to_id) REFERENCES accounts (id)
);

CREATE TABLE showtimes (
    id INT PRIMARY KEY,
    movie VARCHAR(30) NOT NULL,
    seats_left INT NOT NULL,
    CONSTRAINT chk_showtimes_seats CHECK (seats_left >= 0)
);

CREATE TABLE tickets (
    id INT AUTO_INCREMENT PRIMARY KEY,
    showtime_id INT NOT NULL,
    seat VARCHAR(4) NOT NULL,
    account_id INT NOT NULL,
    price BIGINT NOT NULL,
    CONSTRAINT uk_tickets_seat UNIQUE (showtime_id, seat),
    CONSTRAINT fk_tickets_showtime FOREIGN KEY (showtime_id) REFERENCES showtimes (id),
    CONSTRAINT fk_tickets_account FOREIGN KEY (account_id) REFERENCES accounts (id)
);

CREATE TABLE outbox (
    id INT AUTO_INCREMENT PRIMARY KEY,
    message VARCHAR(100) NOT NULL,
    sent TINYINT NOT NULL DEFAULT 0
);

DELIMITER //
CREATE PROCEDURE reset_data()
BEGIN
    SET FOREIGN_KEY_CHECKS = 0;
    TRUNCATE accounts;
    TRUNCATE transfers;
    TRUNCATE showtimes;
    TRUNCATE tickets;
    TRUNCATE outbox;
    SET FOREIGN_KEY_CHECKS = 1;

    INSERT INTO accounts (id, owner, balance) VALUES
        (1, 'An', 1000000), (2, 'Binh', 500000), (3, 'Chi', 200000);
    INSERT INTO showtimes (id, movie, seats_left) VALUES (1, 'Mai', 3);
END //
DELIMITER ;

CALL reset_data();
```

</details>

Ví dụ nào cũng sửa dữ liệu, nên **trước mỗi ví dụ hãy chạy** `CALL reset_data();` để về trạng thái ban đầu.

Dòng `-- →` trong các ví dụ là kết quả MySQL trả về.

### 1.2. Cách "rút điện" MySQL

Để thử chữ A và chữ D, ta cần giả lập mất điện: tắt MySQL **đột ngột**, không cho nó kịp dọn dẹp.

| Bạn cài MySQL bằng | Tắt ngang | Bật lại |
| :--- | :--- | :--- |
| Docker | `docker kill mysql-learn` | `docker start mysql-learn` |
| Windows | Task Manager, tab Details, chọn `mysqld.exe`, bấm End task | Mở Services, chạy lại dịch vụ MySQL |
| macOS, Linux | `sudo kill -9 $(pgrep mysqld)` | Thường tự bật lại, nếu không thì khởi động dịch vụ |

> [!CAUTION]
> Chỉ làm trên máy học tập của bạn. `kill -9` khác với tắt bình thường: tắt bình thường thì MySQL được báo trước và kịp cất mọi thứ gọn gàng, còn `kill -9` thì biến mất ngay lập tức.

---

## 2. ACID là gì?

### 2.1. Bốn lời hứa

**ACID** là bốn lời hứa mà database đưa ra cho mỗi **transaction**:

| Chữ | Tên | Lời hứa | Câu hỏi để nhớ |
| :---: | :--- | :--- | :--- |
| **A** | Atomicity | Tất cả cùng xong, hoặc coi như chưa có gì | *Đang làm dở mà hỏng thì sao?* |
| **C** | Consistency | Đi từ trạng thái đúng luật này sang trạng thái đúng luật khác | *Dữ liệu có đúng luật không?* |
| **I** | Isolation | Chạy cùng lúc mà không giẫm chân nhau | *Người khác chen vào thì sao?* |
| **D** | Durability | Đã `COMMIT` thì sự cố cũng không mất | *Mất điện thì còn không?* |

![Bốn chữ ACID, mỗi chữ trả lời một câu hỏi và có một cơ chế riêng trong InnoDB](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/09-four-letters.png)

### 2.2. Soi một lần chuyển tiền

An chuyển cho Bình 300.000. Ba câu lệnh, một transaction:

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 300000 WHERE id = 1;
-- → 1 row
UPDATE accounts SET balance = balance + 300000 WHERE id = 2;
-- → 1 row
INSERT INTO transfers (from_id, to_id, amount) VALUES (1, 2, 300000);
-- → 1 row
COMMIT;
SELECT id, balance FROM accounts;
-- → (1, 700000); (2, 800000); (3, 200000)
SELECT SUM(balance) FROM accounts;
-- → 1700000
```

Bốn chữ có mặt ở đâu trong năm dòng đó?

| Chữ | Nếu **thiếu** nó thì |
| :---: | :--- |
| **A** | Hỏng sau câu đầu tiên: An mất 300.000, Bình không nhận được gì |
| **C** | An chỉ có 200.000 mà vẫn chuyển được 300.000, số dư thành âm |
| **I** | Kế toán tính tổng đúng lúc giữa hai câu `UPDATE`, thấy ngân hàng hụt 300.000 |
| **D** | Màn hình báo "Chuyển thành công", mất điện, sáng ra tiền quay về như chưa chuyển |

### 2.3. Vì sao nhắc tới InnoDB?

ACID không phải do câu lệnh SQL, mà do **engine lưu trữ** bên dưới. **InnoDB** (mặc định) có đủ bốn chữ. Hai engine `MyISAM` và `MEMORY` không có transaction, `ROLLBACK` trên chúng không hoàn tác gì cả. Ví dụ chạy thật ở [bài 8, mục 4.3](./08-transactions.md#43-bảng-không-hỗ-trợ-transaction).

---

## 3. A: Atomicity, tất cả hoặc không gì cả

*Atomic* gốc Hy Lạp nghĩa là "không thể chia nhỏ". Một transaction không thể xảy ra **một nửa**.

### 3.1. Một câu lệnh cũng là nguyên tử

Thu phí 300.000 của tất cả mọi người. An và Bình đủ tiền, Chi chỉ có 200.000:

```sql
UPDATE accounts SET balance = balance - 300000;
-- → ERROR 3819: Check constraint 'chk_accounts_balance' is violated.
SELECT id, balance FROM accounts;
-- → (1, 1000000); (2, 500000); (3, 200000)
```

Câu lệnh lần lượt sửa từng dòng. Tới dòng của Chi thì vi phạm, và MySQL **trả lại** cả An lẫn Bình. Không có chuyện "đã thu được hai người đầu".

### 3.2. Nhiều câu lệnh thì phải tự gom lại

Không viết `START TRANSACTION` thì mỗi câu là một transaction **riêng**. Câu đầu xong là được lưu ngay, câu sau hỏng thì mặc kệ:

```sql
UPDATE accounts SET balance = balance - 300000 WHERE id = 1;
-- → 1 row
INSERT INTO transfers (from_id, to_id, amount) VALUES (1, 99, 300000);   -- tài khoản 99 không tồn tại
-- → ERROR 1452: Cannot add or update a child row: a foreign key constraint fails (...)
SELECT SUM(balance) FROM accounts;
-- → 1400000
```

Tổng còn 1.400.000. **300.000 vừa bốc hơi.** Gom vào transaction thì cứu được, nhưng nhớ rằng gặp lỗi phải **tự gọi** `ROLLBACK`:

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 300000 WHERE id = 1;
-- → 1 row
INSERT INTO transfers (from_id, to_id, amount) VALUES (1, 99, 300000);
-- → ERROR 1452: Cannot add or update a child row: a foreign key constraint fails (...)
ROLLBACK;
SELECT SUM(balance) FROM accounts;
-- → 1700000
```

> [!IMPORTANT]
> Atomicity cho bạn **khả năng** hủy tất cả. Quyết định hủy là việc của **ứng dụng**. Một câu lỗi thì chỉ câu đó bị hủy, transaction vẫn mở, và nếu ứng dụng gọi `COMMIT` thì nửa đầu được lưu thật. Chi tiết ở [bài 8, mục 4.1](./08-transactions.md#41-lỗi-giữa-chừng-không-tự-rollback).

### 3.3. Tắt ngang máy chủ trước khi COMMIT

Lần này không có ai kịp gọi `ROLLBACK`. Trừ tiền An xong, **chưa** `COMMIT`:

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 300000 WHERE id = 1;
-- → 1 row
SELECT balance FROM accounts WHERE id = 1;
-- → 700000
```

Bây giờ tắt ngang MySQL theo [mục 1.2](#12-cách-rút-điện-mysql). Trước khi bật lại, hãy đoán: An còn 700.000 hay 1.000.000?

```sql
-- sau khi bật MySQL lại
SELECT id, balance FROM accounts;
-- → (1, 1000000); (2, 500000); (3, 200000)
```

**1.000.000.** Không ai gọi `ROLLBACK`, chương trình cũng đã chết, vậy ai trả lại tiền? Mở nhật ký của MySQL (error log) ra, câu trả lời nằm ngay đó. Đây là những dòng thật, đã lược bớt ngày giờ:

```text
[InnoDB] Starting crash recovery.
[InnoDB] Applying a batch of 153 redo log records ...
[InnoDB] Apply batch completed!
[InnoDB] 1 transaction(s) which must be rolled back or cleaned up in total 1 row operations to undo
[InnoDB] Rolling back trx with id 1313, 1 rows to undo
[InnoDB] Rollback of trx with id 1313 completed
```

![Tắt máy trước COMMIT: khi bật lại, MySQL thấy transaction 1313 còn dở nên tự hủy, An có lại đủ tiền](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/09-crash-before-commit.png)

Lúc khởi động lại, MySQL thấy transaction số 1313 **chưa từng `COMMIT`**, nên tự tay hủy nó.

### 3.4. Undo log: nhờ đâu mà quay lại được?

Trước khi sửa một dòng, InnoDB chép **giá trị cũ** vào **undo log**:

| Bạn chạy | Undo log ghi | Khi `ROLLBACK` thì |
| :--- | :--- | :--- |
| `UPDATE` 1.000.000 thành 700.000 | "dòng 1 trước đây là 1.000.000" | Đặt lại 1.000.000 |
| `INSERT` dòng 5 | "dòng 5 trước đây chưa có" | Xóa dòng 5 |
| `DELETE` dòng 3 | "dòng 3 trước đây có, nội dung là..." | Khôi phục dòng 3 |

`ROLLBACK` chỉ việc đọc sổ này **từ dưới lên** và làm ngược lại, giống như bấm Ctrl + Z liên tục. Vì vậy hủy một transaction đã sửa một triệu dòng cũng lâu gần như lúc sửa, thậm chí lâu hơn.

![Undo log ghi giá trị cũ theo thứ tự, ROLLBACK đọc ngược từ dưới lên](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/09-undo.png)

### 3.5. Những thứ ROLLBACK không kéo lại được

Atomicity chỉ có hiệu lực **bên trong database**. Những việc đã xảy ra bên ngoài thì không:

- Email, tin nhắn đã gửi đi.
- Tiền đã trừ qua cổng thanh toán bên thứ ba.
- File đã ghi ra đĩa, dữ liệu đã cất vào Redis.
- Số `AUTO_INCREMENT` đã cấp, và những lệnh DDL như `CREATE TABLE`.

"Gửi email rồi mới `COMMIT`, mà `COMMIT` lại lỗi" là một lỗi thiết kế rất hay gặp. Cách xử lý ở [mục 9](#9-khi-nghiệp-vụ-trải-qua-nhiều-hệ-thống).

---

## 4. C: Consistency, luôn đúng luật

### 4.1. Database canh những luật bạn đã khai báo

Bảng `accounts` và `transfers` có sẵn vài luật. Thử phá từng cái:

```sql
UPDATE accounts SET balance = balance - 900000 WHERE id = 2;              -- Bình chỉ có 500000
-- → ERROR 3819: Check constraint 'chk_accounts_balance' is violated.
INSERT INTO transfers (from_id, to_id, amount) VALUES (1, 2, -50000);     -- chuyển số tiền âm
-- → ERROR 3819: Check constraint 'chk_transfers_amount' is violated.
INSERT INTO transfers (from_id, to_id, amount) VALUES (1, 99, 50000);     -- người nhận không tồn tại
-- → ERROR 1452: Cannot add or update a child row: a foreign key constraint fails (...)
INSERT INTO accounts (id, owner, balance) VALUES (1, 'Dung', 0);          -- trùng mã tài khoản
-- → ERROR 1062: Duplicate entry '1' for key 'accounts.PRIMARY'
INSERT INTO accounts (id, owner, balance) VALUES (4, NULL, 0);            -- không có tên chủ
-- → ERROR 1048: Column 'owner' cannot be null
```

Năm lần thử, năm lần bị chặn. Dù code ứng dụng viết ẩu tới đâu, dữ liệu trong bảng vẫn không vi phạm những luật này.

### 4.2. Luật không khai báo thì database không biết

Cộng cho Bình 300.000 mà **quên trừ** của An:

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance + 300000 WHERE id = 2;
-- → 1 row
INSERT INTO transfers (from_id, to_id, amount) VALUES (1, 2, 300000);
-- → 1 row
COMMIT;
SELECT SUM(balance) FROM accounts;
-- → 2000000
```

Tổng thành 2.000.000. Ngân hàng vừa **in thêm 300.000**, và MySQL vui vẻ `COMMIT`. Không số dư nào âm, không khóa ngoại nào sai, với nó mọi thứ đều hợp lệ. Luật "tổng tiền không đổi" nằm trong đầu bạn, chưa ai nói cho nó biết.

![Database chỉ canh những luật đã khai báo, luật nghiệp vụ như tổng tiền không đổi là việc của ứng dụng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/09-who-guards.png)

> [!IMPORTANT]
> Đây là điểm khác biệt lớn nhất: **A, I, D là việc của database. C là việc chung**, và phần lớn thuộc về bạn. Database cho ba chữ kia làm **công cụ**, để ứng dụng viết đúng thì giữ được chữ C.

### 4.3. Đẩy luật xuống database được tới đâu?

| Luật | Ai giữ được | Bằng cách nào |
| :--- | :--- | :--- |
| Số dư không âm | Database | `CHECK (balance >= 0)` |
| Người nhận phải tồn tại | Database | Khóa ngoại |
| Một ghế chỉ bán một lần | Database | `UNIQUE (showtime_id, seat)` |
| Tổng tiền không đổi khi chuyển | Ứng dụng | Trừ và cộng trong cùng transaction |
| Mỗi người tối đa 4 vé một suất | Ứng dụng | Khóa rồi đếm, xem [bài 8, mục 13.5](./08-transactions.md#135-khóa-dòng-đại-diện) |
| Tuổi phải trên 18 **tính tới hôm nay** | Ứng dụng | `CHECK` không cho dùng `CURDATE()` |

**Quy tắc:** luật nào đẩy xuống database được thì đẩy. Ứng dụng có thể có nhiều phiên bản, nhiều người viết, có cả người gõ SQL tay lúc nửa đêm. Ràng buộc trong bảng thì canh tất cả.

Với luật không đẩy xuống được, hệ thống tài chính thật có thêm một lớp nữa là **đối soát**: định kỳ chạy câu truy vấn kiểm tra bất biến. Với lỗi ở mục 4.2, tính lại số dư từ lịch sử chuyển tiền sẽ lộ ra ngay:

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance + 300000 WHERE id = 2;
-- → 1 row
INSERT INTO transfers (from_id, to_id, amount) VALUES (1, 2, 300000);
-- → 1 row
COMMIT;
SELECT a.owner, a.balance,
       o.opening
         - (SELECT COALESCE(SUM(amount), 0) FROM transfers WHERE from_id = a.id)
         + (SELECT COALESCE(SUM(amount), 0) FROM transfers WHERE to_id = a.id) AS expected
FROM accounts a
JOIN (SELECT 1 AS id, 1000000 AS opening UNION ALL SELECT 2, 500000 UNION ALL SELECT 3, 200000) o ON o.id = a.id;
-- → (An, 1000000, 700000); (Binh, 800000, 800000); (Chi, 200000, 200000)
```

An đang có 1.000.000, trong khi theo lịch sử thì chỉ được có 700.000. Tìm ra thủ phạm.

---

## 5. I: Isolation, không giẫm chân nhau

### 5.1. Kế toán vào nhầm lúc

Lý tưởng nhất là các transaction chạy **lần lượt**, hết người này tới người kia. Nhưng như vậy thì cả ngân hàng chỉ phục vụ được một khách mỗi lúc. Isolation hứa điều tốt gần bằng: **chạy cùng lúc, mà kết quả như thể chạy lần lượt**.

"Gần bằng" là vì có nhiều mức. Ở mức thấp nhất, `READ UNCOMMITTED`, lời hứa gần như không có. Mở [hai session](./08-transactions.md#12-mở-hai-session) và thử:

| Session A (An chuyển tiền) | Session B (kế toán) |
| :--- | :--- |
| | `SET SESSION TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;` |
| `START TRANSACTION;` | |
| `UPDATE accounts SET balance = balance - 300000 WHERE id = 1;` | |
| | `SELECT SUM(balance) FROM accounts;` → **1400000** |
| `UPDATE accounts SET balance = balance + 300000 WHERE id = 2;` | |
| `COMMIT;` | |
| | `SELECT SUM(balance) FROM accounts;` → 1700000 |

Kế toán thấy hụt 300.000, dù **không hề có** đồng nào bị mất. Ông ấy chỉ nhìn vào đúng lúc tiền đang "ở giữa đường". Đọc phải dữ liệu chưa `COMMIT` như vậy gọi là **dirty read**.

Đổi mức của B thành `REPEATABLE READ` (mặc định của MySQL) rồi làm lại: cả hai lần đều ra 1.700.000.

![Kế toán tính tổng khi tiền đã rời tài khoản An mà chưa tới tài khoản Bình](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/09-dirty-read.png)

### 5.2. Đo thử: bao nhiêu lần tính sai?

Mình cho hai luồng chuyển tiền qua lại liên tục giữa ba tài khoản, còn một "kế toán" tính tổng 3.000 lần. Đếm xem bao nhiêu lần ra khác 1.700.000, chạy hai lượt:

| Isolation level | Tính bằng một câu `SUM` | Đọc từng tài khoản rồi tự cộng |
| :--- | ---: | ---: |
| `READ UNCOMMITTED` | Sai **1.337** và **1.414** lần | Sai 1.000 và 1.138 lần |
| `READ COMMITTED` | Đúng hết | Sai **615** và **390** lần |
| `REPEATABLE READ` (mặc định) | Đúng hết | Đúng hết |
| `SERIALIZABLE` | Đúng hết | Đúng hết |

![Số lần tính sai trong 3.000 lần: READ UNCOMMITTED sai gần nửa, READ COMMITTED chỉ sai khi đọc nhiều câu, REPEATABLE READ không sai](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/09-isolation-measured.png)

Dòng thứ hai rất đáng suy nghĩ. `READ COMMITTED` không bao giờ cho thấy dữ liệu chưa chốt, vậy sao vẫn sai? Vì mỗi câu `SELECT` thấy một **thời điểm khác nhau**: đọc An lúc tiền đã đi, đọc Bình lúc tiền chưa tới. `REPEATABLE READ` chụp **một tấm ảnh** dùng cho cả transaction, nên luôn khớp.

### 5.3. Hai cơ chế, và một lời nhắc

| Tình huống | InnoDB dùng | Cách hoạt động |
| :--- | :--- | :--- |
| Người **đọc** gặp người ghi | **MVCC** | Người đọc xem phiên bản cũ, lấy từ undo log. Không ai phải chờ ai |
| Người **ghi** gặp người ghi | **Lock** | Người tới sau đứng chờ người trước `COMMIT` |

Vậy undo log có **hai** công dụng: cho chữ A quay lại, và cho chữ I đọc bản cũ.

> [!WARNING]
> Mức mặc định **không** chặn hết mọi lỗi. Hai người cùng đọc số dư 1.000.000, cùng tự tính rồi cùng ghi đè thì vẫn mất một lần cập nhật. Chữ I là chữ phức tạp nhất, chiếm gần hết [bài 8](./08-transactions.md#6-ba-hiện-tượng-khi-đọc-song-song), từ mục 6 tới mục 13.

---

## 6. D: Durability, đã chốt là còn

### 6.1. Tắt ngang máy chủ sau khi COMMIT

Làm lại thí nghiệm ở mục 3.3, nhưng lần này **đã** `COMMIT`:

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 300000 WHERE id = 1;
-- → 1 row
UPDATE accounts SET balance = balance + 300000 WHERE id = 2;
-- → 1 row
INSERT INTO transfers (from_id, to_id, amount) VALUES (1, 2, 300000);
-- → 1 row
COMMIT;
```

`COMMIT` vừa trả về thì tắt ngang ngay lập tức. Bật lại:

```sql
-- sau khi bật MySQL lại
SELECT id, balance FROM accounts;
-- → (1, 700000); (2, 800000); (3, 200000)
SELECT from_id, to_id, amount FROM transfers;
-- → (1, 2, 300000)
```

Còn nguyên. Khoảnh khắc `COMMIT` trả về "OK" chính là **ranh giới**: trước nó thì mất hết, sau nó thì còn hết. Không có vùng nào ở giữa.

### 6.2. Redo log: ghi sổ trước, dọn kho sau

Điều thú vị là lúc bị tắt ngang, bảng `accounts` trên đĩa có thể **vẫn mang số cũ**. InnoDB sửa dữ liệu trên RAM trước, chép xuống file bảng sau, lúc rảnh. Vậy sao không mất?

Vì trước khi báo `COMMIT` thành công, nó đã ghi thay đổi vào **redo log** và bắt ổ đĩa lưu thật. Giống cô thủ kho: khách trả hàng thì **ghi vào sổ ngay**, còn xếp hàng lên kệ thì lát nữa làm. Mất điện giữa chừng cũng không sao, sáng mai mở sổ ra là biết còn phải xếp những gì.

![COMMIT chỉ chờ ghi redo log, file bảng được cập nhật sau, khi khởi động lại thì đọc redo log để làm nốt](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/09-wal.png)

Cách làm này tên là **Write-Ahead Logging** (ghi sổ trước). Vì sao không ghi thẳng vào bảng cho xong?

| | Ghi thẳng vào file bảng | Ghi redo log |
| :--- | :--- | :--- |
| Lượng ghi | Cả trang 16 KB, dù chỉ đổi một con số | Vài chục tới vài trăm byte |
| Vị trí trên đĩa | Rải rác, mỗi bảng, mỗi index một nơi | Nối đuôi vào một chỗ |
| Tốc độ | Chậm | Nhanh |

### 6.3. Nới lỏng chữ D thì mất gì?

Biến `innodb_flush_log_at_trx_commit` quyết định `COMMIT` chờ tới đâu. Mình thử mua một vé rồi tắt ngang ngay sau khi `COMMIT` trả về, tám lần với mỗi mức:

| Giá trị | `COMMIT` chờ | Tắt ngang tiến trình MySQL | Mất điện cả máy |
| :---: | :--- | :--- | :--- |
| **1** (mặc định) | Redo log đã nằm trên **đĩa** | Mất 0 trên 8 | Không mất |
| **2** | Redo log đã giao cho **hệ điều hành** | Mất 0 trên 8 | Có thể mất khoảng một giây cuối |
| **0** | Không chờ gì, khoảng một giây ghi một lần | **Mất 8 trên 8** | Có thể mất khoảng một giây cuối |

![Ba mức chờ của COMMIT: tới đĩa, tới hệ điều hành, hoặc không chờ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/09-flush-levels.png)

Cột cuối là theo tài liệu của MySQL, vì mình không rút điện thật cả máy chủ. Còn cột giữa thì rõ ràng: với mức `0`, màn hình báo "Mua vé thành công" mà vé **không tồn tại**, tám lần như một.

> [!CAUTION]
> Thấy bài viết nào khuyên đặt `innodb_flush_log_at_trx_commit = 0` hoặc `2` "cho nhanh", hãy nhớ bạn đang bán chữ D đi. Chấp nhận được với bảng đếm lượt xem, không chấp nhận được với tiền. [Mục 8.1](#81-đo-thử-cái-giá) có một cách nhanh hơn mà không phải đánh đổi gì.

### 6.4. Durability không chống được gì?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

| Sự cố | Chữ D cứu được không? | Cần gì |
| :--- | :---: | :--- |
| Mất điện, MySQL bị sập | **Có** | |
| Hỏng ổ đĩa, cháy máy chủ | Không | Bản sao trên máy khác (replication) |
| Gõ nhầm `DELETE` không có `WHERE` rồi `COMMIT` | Không | **Sao lưu (backup)**, cộng với binlog để tua lại |

Dòng cuối rất trớ trêu: chữ D bảo vệ lỗi của bạn cũng **bền vững** y như bảo vệ dữ liệu đúng. Bản sao trên máy khác cũng không cứu được, vì lệnh xóa được chép sang đó chỉ sau một tích tắc. **Durability không thay thế backup.**

---

## 7. Bốn chữ phối hợp với nhau

### 7.1. Đời của một transaction

![Dòng thời gian từ START tới COMMIT: ghi undo, sửa trên RAM, ghi redo, COMMIT chờ redo xuống đĩa, sau đó mới dọn dẹp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/09-lifecycle.png)

| Bước | InnoDB làm gì | Phục vụ chữ |
| :---: | :--- | :---: |
| 1 | Khóa dòng sắp sửa | **I** |
| 2 | Chép giá trị cũ vào undo log | **A**, **I** |
| 3 | Kiểm tra ràng buộc, rồi sửa trên RAM | **C** |
| 4 | Ghi thay đổi vào redo log | **D** |
| 5 | `COMMIT`: chờ redo log xuống đĩa, đánh dấu đã chốt | **D**, **A** |
| 6 | Nhả khóa, cho người khác thấy bản mới | **I** |

### 7.2. Khi khởi động lại sau sự cố

Đọc lại nhật ký ở mục 3.3, bạn sẽ thấy MySQL làm **hai việc theo đúng thứ tự**:

1. **Làm lại (redo):** đọc redo log, áp dụng lại **mọi** thay đổi chưa kịp vào file bảng, kể cả của transaction chưa `COMMIT`.
2. **Hủy (undo):** tìm những transaction không có dấu `COMMIT`, dùng undo log để hoàn tác.

![Khởi động lại: bước 1 làm lại tất cả theo redo log, bước 2 hủy những transaction chưa COMMIT](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/09-recovery.png)

Nghe hơi ngược đời: làm lại cả những thứ sắp hủy? Nhưng như vậy mới đơn giản: đưa mọi thứ về **đúng khoảnh khắc mất điện** trước, rồi mới phân xử ai được giữ, ai phải hủy.

### 7.3. Chữ nào dựa vào chữ nào?

- **C dựa vào cả ba chữ kia.** Dở dang (mất A), chen ngang (mất I) hay mất dữ liệu (mất D) đều làm dữ liệu sai luật.
- **A cần D.** Bản thân undo log cũng được redo log bảo vệ, nếu không thì sau khi mất điện chẳng còn sổ nào để hủy.
- **I dùng nhờ undo log của A** để cho người đọc xem bản cũ.

Vì vậy bốn chữ là **một gói**, không phải bốn món chọn riêng.

---

## 8. Cái giá của ACID, và những lựa chọn khác

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. Đo thử cái giá

Thêm từng dòng vào một bảng, đo số dòng ghi được mỗi giây:

| Cách ghi | Dòng mỗi giây | An toàn khi MySQL bị tắt ngang |
| :--- | ---: | :---: |
| Mỗi dòng một `COMMIT`, cấu hình mặc định | 780 tới 1.120 | Có |
| Mỗi dòng một `COMMIT`, không chờ ghi đĩa (`innodb_flush_log_at_trx_commit = 0`, `sync_binlog = 0`) | 3.950 tới 4.920 | **Không** |
| **100 dòng một `COMMIT`**, cấu hình mặc định | **7.430 tới 7.690** | Có |

![Gom 100 dòng vào một COMMIT nhanh hơn cả việc hy sinh độ an toàn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/09-throughput.png)

Phần đắt nhất là **mỗi lần `COMMIT` phải chờ ổ đĩa một lần**. Vì vậy cách tăng tốc tốt nhất không phải là bỏ chữ D, mà là **chờ ít lần hơn**: gom nhiều dòng vào một transaction. Vừa nhanh hơn, vừa không mất gì.

Đừng gom quá tay. Một transaction hàng triệu dòng sẽ giữ khóa rất lâu, xem [bài 8, mục 12.3](./08-transactions.md#123-chia-nhỏ-một-transaction-khổng-lồ). Vài trăm tới vài nghìn dòng mỗi lần là hợp lý.

### 8.2. BASE: phía bên kia

Khi dữ liệu trải trên hàng trăm máy ở nhiều châu lục, giữ đủ ACID rất tốn kém. Nhiều hệ thống NoSQL chọn hướng khác, tên là **BASE** (chơi chữ: *acid* là axit, *base* là bazơ):

| | ACID | BASE |
| :--- | :--- | :--- |
| Viết tắt của | Atomicity, Consistency, Isolation, Durability | Basically Available, Soft state, Eventually consistent |
| Ưu tiên | **Đúng** | **Luôn phục vụ được** |
| Vừa ghi xong, người khác đọc | Thấy ngay | Có thể thấy bản cũ một lúc |
| Hợp với | Tiền, vé, đơn hàng, tồn kho | Lượt thích, lượt xem, bảng tin, gợi ý |

Bấm thích một bài viết, bạn thấy 101 mà bạn mình thấy 100 thì chẳng ai sao cả. Rút tiền mà hai cây ATM thấy hai số dư khác nhau thì khác hẳn.

> [!NOTE]
> Đừng nghĩ "SQL là ACID, NoSQL là BASE". Ranh giới đã mờ đi nhiều: MongoDB có transaction nhiều tài liệu từ bản 4.0, còn MySQL khi đọc từ máy bản sao cũng có thể thấy dữ liệu cũ vài giây.

### 8.3. Chữ C trong CAP là chữ khác

Câu hỏi bẫy khi phỏng vấn: *"C trong ACID và C trong CAP có giống nhau không?"*. **Không.**

| | C trong ACID | C trong CAP |
| :--- | :--- | :--- |
| Nghĩa | Dữ liệu **đúng luật** | Mọi máy cùng thấy **bản mới nhất** |
| Phạm vi | Một database | Nhiều máy chứa bản sao của nhau |
| Ví dụ vi phạm | Số dư âm | Hà Nội đã đổi giá mà Sài Gòn còn thấy giá cũ |

---

## 9. Khi nghiệp vụ trải qua nhiều hệ thống

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 9.1. Vấn đề

An mua vé: trừ tiền trong MySQL, rồi gọi dịch vụ gửi email. Hai hệ thống khác nhau, **không có transaction nào ôm được cả hai**:

| Làm theo thứ tự | Hỏng ở giữa thì |
| :--- | :--- |
| Gửi email trước, `COMMIT` sau | Khách nhận email "Mua vé thành công" mà không có vé |
| `COMMIT` trước, gửi email sau | Có vé mà không bao giờ nhận được email |

Đổi thứ tự kiểu nào cũng có lỗ hổng.

### 9.2. Outbox: biến email thành một dòng dữ liệu

Mẹo rất đẹp: đừng gửi email trong lúc mua vé. Hãy **ghi lại rằng cần gửi**, vào một bảng, trong **cùng transaction** với việc mua vé:

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance - 100000 WHERE id = 1;
-- → 1 row
UPDATE showtimes SET seats_left = seats_left - 1 WHERE id = 1;
-- → 1 row
INSERT INTO tickets (showtime_id, seat, account_id, price) VALUES (1, 'A1', 1, 100000);
-- → 1 row
INSERT INTO outbox (message) VALUES ('ticket A1 for An');
-- → 1 row
COMMIT;
SELECT id, message FROM outbox WHERE sent = 0;
-- → (1, ticket A1 for An)
-- một chương trình khác đọc bảng này, gửi email, rồi đánh dấu:
UPDATE outbox SET sent = 1 WHERE id = 1;
-- → 1 row
```

![Vé và tin cần gửi được ghi trong cùng transaction, một tiến trình khác đọc outbox và gửi đi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/09-outbox.png)

Giờ chữ A lo cả hai: **có vé thì chắc chắn có tin cần gửi**, không có vé thì không có tin. Tiến trình gửi có bị sập thì lúc chạy lại vẫn thấy tin chưa gửi.

Còn một kẽ hở nhỏ: gửi xong, chưa kịp đánh dấu `sent = 1` thì sập. Lần sau nó gửi **lần nữa**. Vì vậy outbox bảo đảm "**ít nhất một lần**", và bên nhận phải chịu được tin trùng, ví dụ bằng cách nhớ mã tin đã xử lý.

### 9.3. Saga: đi lùi bằng việc làm bù

Đặt tour gồm máy bay, khách sạn, xe, mỗi thứ một công ty. Không thể khóa dữ liệu của cả ba. **Saga** làm từng bước, mỗi bước `COMMIT` riêng, và chuẩn bị sẵn một **việc làm bù** cho mỗi bước:

| Bước | Việc làm | Việc làm bù nếu bước sau hỏng |
| :---: | :--- | :--- |
| 1 | Đặt vé máy bay | Hủy vé máy bay |
| 2 | Đặt khách sạn | Hủy phòng |
| 3 | Thuê xe: **hết xe** | Chạy ngược lại: hủy phòng, hủy vé |

Khác với `ROLLBACK`: vé máy bay **đã từng** được đặt thật, người khác đã nhìn thấy, và việc hủy có thể mất phí. Saga đánh đổi chữ I để lấy khả năng chạy qua nhiều hệ thống.

### 9.4. Two-phase commit

Cách cổ điển hơn là **2PC**: một người điều phối hỏi tất cả "sẵn sàng chưa?", ai cũng gật thì mới ra lệnh "chốt". Đúng về lý thuyết, nhưng chậm, và người điều phối mà sập giữa chừng thì tất cả **đứng chờ trong khi vẫn giữ khóa**. Các hệ thống web ngày nay thường chọn outbox và saga.

---

## 10. Chữ nào bị vi phạm?

Đọc từng tình huống, tự trả lời rồi mới mở đáp án.

<details>
<summary><b>Tình huống A.</b> Máy chủ sập khi đang chuyển tiền. Sáng ra, người gửi đã bị trừ mà người nhận chưa được cộng.</summary>

**Atomicity.** Chỉ một nửa công việc được lưu. Nguyên nhân thường gặp: quên gom hai câu lệnh vào một transaction.

</details>

<details>
<summary><b>Tình huống B.</b> Khách nhận thông báo "Đặt hàng thành công". Máy chủ khởi động lại, đơn hàng biến mất hoàn toàn.</summary>

**Durability.** Đã báo thành công mà không còn. Hãy kiểm tra `innodb_flush_log_at_trx_commit`, hoặc xem có phải ứng dụng báo thành công **trước** khi `COMMIT` không.

</details>

<details>
<summary><b>Tình huống C.</b> Hai người cùng mua chiếc điện thoại cuối cùng, cả hai đều được báo thành công.</summary>

**Isolation**, và hậu quả là **Consistency** cũng hỏng. Hai transaction chen vào nhau giữa lúc kiểm tra và lúc trừ kho. Sửa bằng atomic update hoặc `FOR UPDATE`, xem [bài 8, mục 13.2](./08-transactions.md#132-flash-sale-hai-đơn-cho-một-sản-phẩm).

</details>

<details>
<summary><b>Tình huống D.</b> Trong bảng có một nhân viên thuộc phòng ban số 99, mà không hề có phòng ban số 99.</summary>

**Consistency.** Thiếu khóa ngoại.

</details>

<details>
<summary><b>Tình huống E.</b> Báo cáo lúc 9 giờ thấy doanh thu có một đơn 50 triệu. Kiểm tra lại thì đơn đó chưa bao giờ được chốt.</summary>

**Isolation.** Đây là dirty read, báo cáo đang chạy ở `READ UNCOMMITTED`.

</details>

<details>
<summary><b>Tình huống F.</b> Import file 1.000 dòng, tới dòng 600 thì lỗi. Trong bảng có đúng 599 dòng, không biết chạy lại từ đâu.</summary>

**Atomicity.** Mỗi dòng đang là một transaction riêng. Gom cả file, hoặc từng lô, vào một transaction.

</details>

<details>
<summary><b>Tình huống G.</b> Thực tập sinh chạy <code>DELETE FROM customers</code> quên <code>WHERE</code>, rồi <code>COMMIT</code>. Khởi động lại máy chủ, dữ liệu vẫn mất.</summary>

**Không chữ nào cả.** ACID hoạt động hoàn hảo: xóa trọn vẹn, và bền vững. Đây là lúc cần **backup**.

</details>

<details>
<summary><b>Tình huống H.</b> Khách nhận email xác nhận vé, nhưng trong hệ thống không có vé nào.</summary>

**Không phải lỗi của database**, vì email nằm ngoài transaction. Ứng dụng gửi email trước khi `COMMIT`, rồi `COMMIT` thất bại. Dùng outbox ở [mục 9.2](#92-outbox-biến-email-thành-một-dòng-dữ-liệu).

</details>

---

## 11. Ví dụ tổng hợp: bán vé xem phim

**Yêu cầu:** mua một vé phải làm bốn việc: giữ một ghế trong suất chiếu, trừ tiền, tạo vé, ghi tin cần gửi. Không được bán trùng ghế, không được bán khi hết tiền, và mất điện lúc nào cũng không được dở dang.

### 11.1. Thủ tục mua vé

```sql
DROP PROCEDURE IF EXISTS buy_ticket;
DELIMITER //
CREATE PROCEDURE buy_ticket(IN p_account INT, IN p_seat VARCHAR(4), OUT p_result VARCHAR(40))
proc: BEGIN
    DECLARE v_price BIGINT DEFAULT 100000;

    DECLARE EXIT HANDLER FOR 1062              -- vi phạm UNIQUE (showtime_id, seat)
    BEGIN
        ROLLBACK;
        SET p_result = 'seat already taken';
    END;
    DECLARE EXIT HANDLER FOR SQLEXCEPTION      -- mọi lỗi khác
    BEGIN
        ROLLBACK;
        SET p_result = 'error, nothing changed';
    END;

    START TRANSACTION;

    UPDATE showtimes SET seats_left = seats_left - 1 WHERE id = 1 AND seats_left >= 1;
    IF ROW_COUNT() = 0 THEN
        ROLLBACK;
        SET p_result = 'sold out';
        LEAVE proc;
    END IF;

    UPDATE accounts SET balance = balance - v_price WHERE id = p_account AND balance >= v_price;
    IF ROW_COUNT() = 0 THEN
        ROLLBACK;                              -- trả lại cả ghế vừa giữ
        SET p_result = 'not enough money';
        LEAVE proc;
    END IF;

    INSERT INTO tickets (showtime_id, seat, account_id, price) VALUES (1, p_seat, p_account, v_price);
    INSERT INTO outbox (message) VALUES (CONCAT('ticket ', p_seat, ' for account ', p_account));

    COMMIT;
    SET p_result = 'ok';
END //
DELIMITER ;
```

Chạy thử, có cả những lần phải thất bại:

```sql
CALL buy_ticket(3, 'A1', @r); SELECT @r;
-- → ok
CALL buy_ticket(2, 'A1', @r); SELECT @r;        -- trùng ghế với Chi
-- → seat already taken
CALL buy_ticket(3, 'A2', @r); SELECT @r;
-- → ok
CALL buy_ticket(3, 'A3', @r); SELECT @r;        -- Chi đã tiêu hết 200000
-- → not enough money
CALL buy_ticket(1, 'A3', @r); SELECT @r;
-- → ok
CALL buy_ticket(2, 'A4', @r); SELECT @r;        -- cả ba ghế đã bán
-- → sold out
SELECT id, balance FROM accounts;
-- → (1, 900000); (2, 500000); (3, 0)
SELECT seats_left FROM showtimes;
-- → 0
SELECT seat, account_id FROM tickets;
-- → (A1, 3); (A2, 3); (A3, 1)
```

Hãy để ý lần gọi thứ hai. Bình **đã** bị trừ ghế và trừ tiền xong xuôi, tới câu `INSERT` mới phát hiện trùng. `ROLLBACK` trả lại cả hai, nên Bình vẫn còn đủ 500.000.

### 11.2. Rút điện ở từng bước

Phần thú vị nhất. Cùng bốn việc đó, mình tắt ngang MySQL **sau mỗi bước**, bật lại rồi xem dữ liệu. Ban đầu An có 1.000.000, còn 3 ghế:

| Tắt ngang sau bước | **Không** dùng transaction | **Có** transaction |
| :--- | :--- | :--- |
| Chưa làm gì | 1.000.000, 0 vé, 3 ghế, 0 tin | 1.000.000, 0 vé, 3 ghế, 0 tin |
| 1. Trừ tiền | **900.000, 0 vé**, 3 ghế, 0 tin | 1.000.000, 0 vé, 3 ghế, 0 tin |
| 2. Tạo vé | 900.000, 1 vé, **3 ghế**, 0 tin | 1.000.000, 0 vé, 3 ghế, 0 tin |
| 3. Trừ ghế | 900.000, 1 vé, 2 ghế, **0 tin** | 1.000.000, 0 vé, 3 ghế, 0 tin |
| 4. Ghi tin cần gửi | 900.000, 1 vé, 2 ghế, 1 tin | 1.000.000, 0 vé, 3 ghế, 0 tin |
| 5. `COMMIT` | | **900.000, 1 vé, 2 ghế, 1 tin** |

![Không có transaction thì mỗi lần tắt máy để lại một kiểu dở dang, có transaction thì chỉ có hai kết quả](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/sql/09-kill-points.png)

Cột giữa có **bốn** kết cục khác nhau, trong đó ba cái là sai. Cột phải chỉ có **đúng hai**: chưa có gì, hoặc xong tất cả. Toàn bộ ACID gói trong một bảng này.

### 11.3. Nhìn lại

| Chữ | Nằm ở đâu trong `buy_ticket` |
| :---: | :--- |
| **A** | `START TRANSACTION`, `COMMIT`, và **mọi** nhánh thất bại đều có `ROLLBACK` |
| **C** | `UNIQUE` chặn trùng ghế, `CHECK` chặn số âm, còn việc trừ tiền **đi cùng** tạo vé là do ta viết đúng |
| **I** | `UPDATE ... AND seats_left >= 1` vừa kiểm tra vừa trừ trong một câu, không ai chen vào giữa được |
| **D** | Chỉ báo `ok` **sau khi** `COMMIT` đã trả về |

**Tự thử thêm:** viết thủ tục `cancel_ticket` trả vé: xóa vé, hoàn tiền, trả ghế, ghi tin. Rồi tự hỏi: gọi nó hai lần với cùng một vé thì có hoàn tiền hai lần không?

---

## 12. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Tưởng database tự hủy khi có một câu lỗi | Nửa đầu vẫn được lưu nếu gọi `COMMIT`. Tự `ROLLBACK` |
| 2 | Tưởng có transaction là dữ liệu chắc chắn đúng | Chữ C phần lớn là việc của bạn. Viết sai logic thì vẫn `COMMIT` được |
| 3 | Chỉ kiểm tra luật ở ứng dụng, không khai báo ràng buộc | Một câu SQL gõ tay là đủ phá hỏng |
| 4 | Tưởng `REPEATABLE READ` chặn mọi lỗi song song | Vẫn lost update nếu đọc, tự tính, rồi ghi đè |
| 5 | Báo thành công cho khách **trước** khi `COMMIT` | `COMMIT` lỗi thì bạn đã nói dối |
| 6 | Gửi email, gọi API bên trong transaction | Không `ROLLBACK` được, lại giữ khóa lâu. Dùng outbox |
| 7 | Đặt `innodb_flush_log_at_trx_commit = 0` để chạy nhanh | Mất dữ liệu đã báo thành công. Gom nhiều dòng một `COMMIT` |
| 8 | Coi Durability là backup | Không cứu được khi xóa nhầm hoặc hỏng đĩa |
| 9 | Dùng `MyISAM`, `MEMORY` cho dữ liệu quan trọng | Không có A, I, D. Dùng InnoDB |
| 10 | Lẫn C của ACID với C của CAP | Một bên là đúng luật, một bên là mọi máy thấy bản mới nhất |

---

## 13. Tóm tắt nhanh

> [!NOTE]
> - **A, Atomicity:** tất cả hoặc không gì cả. Nhờ **undo log**. Mất điện trước `COMMIT` thì MySQL tự hủy khi khởi động lại.
> - **C, Consistency:** luôn đúng luật. Database giữ luật đã **khai báo**, phần còn lại là của **ứng dụng**.
> - **I, Isolation:** chạy cùng lúc mà như lần lượt. Nhờ **MVCC** (đọc) và **lock** (ghi). Có bốn mức, mặc định `REPEATABLE READ`.
> - **D, Durability:** đã `COMMIT` là còn. Nhờ **redo log** được ghi xuống đĩa trước khi báo thành công.
> - Khởi động lại sau sự cố: **làm lại** theo redo log, rồi **hủy** những gì chưa `COMMIT` theo undo log.
> - Phần đắt nhất là chờ ổ đĩa mỗi lần `COMMIT`. **Gom nhiều dòng một `COMMIT`** nhanh hơn cả việc bỏ an toàn.
> - Durability **không phải** backup. ACID **không** vượt ra ngoài một database: dùng **outbox** hoặc **saga**.
> - BASE đánh đổi "luôn mới nhất" lấy "luôn phục vụ được".

**Trả lời phỏng vấn trong 30 giây:** *"ACID là bốn tính chất của transaction. Atomicity là tất cả hoặc không gì cả, InnoDB làm bằng undo log. Consistency là dữ liệu luôn thỏa ràng buộc, database lo phần khai báo, ứng dụng lo phần nghiệp vụ. Isolation là các transaction chạy song song không ảnh hưởng nhau, bằng MVCC và lock, có bốn mức. Durability là đã commit thì không mất dù mất điện, nhờ redo log được ghi xuống đĩa trước. Ví dụ khi chuyển tiền..."*

---

## 14. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.
>
> Các ví dụ trong bài đã thêm và sửa dữ liệu, nên hãy chạy lại script ở [mục 1](#1-chuẩn-bị-dữ-liệu) trước khi làm để kết quả giống lời giải.

### 14.1. Dễ: Tiền từ trên trời rơi xuống

Chi có 200.000, Bình có 500.000, tổng cả ngân hàng là 1.700.000. Đoán tổng tiền sau khi chạy đoạn này:

```sql
START TRANSACTION;
UPDATE accounts SET balance = balance + 700000 WHERE id = 2;   -- cộng cho Bình
UPDATE accounts SET balance = balance - 700000 WHERE id = 3;   -- trừ của Chi
COMMIT;
SELECT SUM(balance) FROM accounts;
```

Đã dùng transaction rồi, sao vẫn sai? Chữ nào trong ACID bị vi phạm, và lỗi thuộc về ai?

<details>
<summary><b>Gợi ý</b></summary>

Số dư của Chi có xuống dưới 0 được không? Khi một câu bị lỗi, MySQL bỏ câu đó hay bỏ cả transaction?

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
CALL reset_data();
START TRANSACTION;
UPDATE accounts SET balance = balance + 700000 WHERE id = 2;
-- → 1 row
UPDATE accounts SET balance = balance - 700000 WHERE id = 3;
-- → ERROR 3819: Check constraint 'chk_accounts_balance' is violated.
COMMIT;
SELECT SUM(balance) FROM accounts;
-- → 2400000
```

Tổng là 2.400.000: ngân hàng vừa "in" thêm 700.000. Ràng buộc `CHECK` đã chặn đúng câu trừ tiền, nhưng `COMMIT` vẫn lưu câu cộng tiền.

**Consistency** hỏng, và lỗi thuộc về **người viết code**: gặp lỗi mà không `ROLLBACK`. Cơ sở dữ liệu cho bạn công cụ để làm trọn vẹn hoặc bỏ hết, còn chọn cái nào là do bạn.

</details>

### 14.2. Vừa: Thủ tục chuyển tiền

Viết `transfer(p_from, p_to, p_amount, OUT p_result)` trong `bank_demo`: trừ người gửi, cộng người nhận, ghi vào `transfers`. Kết quả là một trong ba: `ok`, `not enough money`, `error, nothing changed`. Thử với bốn tình huống: bình thường, thiếu tiền, người nhận không tồn tại, số tiền âm.

<details>
<summary><b>Gợi ý</b></summary>

Dựa theo khuôn `buy_ticket` ở [mục 11.1](#111-thủ-tục-mua-vé). Người nhận không tồn tại thì `UPDATE` báo 0 dòng chứ không lỗi, nhưng khóa ngoại của `transfers` sẽ chặn ở bước ghi. Số tiền âm thì sao: bảng `transfers` có `CHECK (amount > 0)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
DROP PROCEDURE IF EXISTS transfer;
DELIMITER //
CREATE PROCEDURE transfer(IN p_from INT, IN p_to INT, IN p_amount BIGINT, OUT p_result VARCHAR(40))
proc: BEGIN
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        SET p_result = 'error, nothing changed';
    END;

    START TRANSACTION;

    UPDATE accounts SET balance = balance - p_amount WHERE id = p_from AND balance >= p_amount;
    IF ROW_COUNT() = 0 THEN
        ROLLBACK;
        SET p_result = 'not enough money';
        LEAVE proc;
    END IF;

    UPDATE accounts SET balance = balance + p_amount WHERE id = p_to;
    INSERT INTO transfers (from_id, to_id, amount) VALUES (p_from, p_to, p_amount);

    COMMIT;
    SET p_result = 'ok';
END //
DELIMITER ;
```

```sql
CALL reset_data();
CALL transfer(1, 2, 300000, @r);
SELECT @r;
-- → ok
CALL transfer(3, 1, 999999, @r);
SELECT @r;
-- → not enough money
CALL transfer(1, 99, 100000, @r);     -- không có tài khoản 99
SELECT @r;
-- → error, nothing changed
CALL transfer(1, 2, -500000, @r);     -- chuyển số âm, tức là rút trộm của Bình
SELECT @r;
-- → error, nothing changed
SELECT id, balance FROM accounts;
-- → (1, 700000); (2, 800000); (3, 200000)
SELECT SUM(balance) FROM accounts;
-- → 1700000
```

Tình huống thứ ba và thứ tư đều đã trừ (hoặc cộng) tiền xong rồi mới lỗi ở bước ghi sổ, và `ROLLBACK` kéo mọi thứ về như cũ. Tổng vẫn là 1.700.000. Đây là cả bốn chữ phối hợp: ràng buộc phát hiện cái sai, transaction dọn sạch hậu quả.

Bản này còn một điểm yếu: An chuyển cho Bình cùng lúc Bình chuyển cho An có thể gây **deadlock**. Cách tránh là luôn khóa tài khoản có mã nhỏ hơn trước ([bài 8, mục 11.3](./08-transactions.md#113-cách-tránh-khóa-theo-thứ-tự-cố-định)).

</details>

### 14.3. Khó: Bấm nút hai lần

Mạng chậm, An bấm "Chuyển tiền" hai lần, ứng dụng gửi lên hai yêu cầu giống hệt nhau. Cả hai transaction đều trọn vẹn, đều đúng luật, và An mất tiền hai lần. ACID **không** chống được chuyện này.

Hãy cho mỗi lần mở màn hình chuyển tiền một mã yêu cầu (`request_id`), và sửa để cùng một mã chỉ có tác dụng **một lần**, kể cả khi hai yêu cầu tới cùng lúc.

<details>
<summary><b>Gợi ý</b></summary>

Đừng `SELECT` xem mã đã có chưa rồi mới làm: hai yêu cầu cùng lúc đều thấy "chưa có". Hãy để ràng buộc `PRIMARY KEY` hoặc `UNIQUE` quyết định, và ghi mã **trong cùng transaction** với việc chuyển tiền.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
CREATE TABLE processed_requests (
    request_id VARCHAR(36) PRIMARY KEY
);

DROP PROCEDURE IF EXISTS transfer_once;
DELIMITER //
CREATE PROCEDURE transfer_once(IN p_request VARCHAR(36), IN p_from INT, IN p_to INT, IN p_amount BIGINT, OUT p_result VARCHAR(40))
proc: BEGIN
    DECLARE EXIT HANDLER FOR 1062              -- mã này đã được xử lý
    BEGIN
        ROLLBACK;
        SET p_result = 'already done';
    END;
    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        SET p_result = 'error, nothing changed';
    END;

    START TRANSACTION;

    INSERT INTO processed_requests (request_id) VALUES (p_request);   -- giữ chỗ trước tiên

    UPDATE accounts SET balance = balance - p_amount WHERE id = p_from AND balance >= p_amount;
    IF ROW_COUNT() = 0 THEN
        ROLLBACK;                              -- trả lại cả mã, để lần sau thử lại được
        SET p_result = 'not enough money';
        LEAVE proc;
    END IF;

    UPDATE accounts SET balance = balance + p_amount WHERE id = p_to;
    INSERT INTO transfers (from_id, to_id, amount) VALUES (p_from, p_to, p_amount);

    COMMIT;
    SET p_result = 'ok';
END //
DELIMITER ;
```

```sql
CALL reset_data();
CALL transfer_once('req-001', 1, 2, 100000, @r);
SELECT @r;
-- → ok
CALL transfer_once('req-001', 1, 2, 100000, @r);     -- bấm lần hai
SELECT @r;
-- → already done
CALL transfer_once('req-002', 1, 2, 100000, @r);     -- một lần chuyển khác, thật sự muốn chuyển
SELECT @r;
-- → ok
SELECT id, balance FROM accounts WHERE id IN (1, 2);
-- → (1, 800000); (2, 700000)
SELECT COUNT(*) FROM transfers;
-- → 2
```

Hai yêu cầu cùng mã tới cùng lúc thì yêu cầu sau **chờ** ở câu `INSERT` đầu tiên, vì khóa chính đang được giữ chỗ. Yêu cầu trước `COMMIT` xong, yêu cầu sau nhận lỗi 1062 và trả lời `already done`. Tính chất "làm lại nhiều lần vẫn như một lần" này gọi là **idempotent**, và cổng thanh toán nào cũng phải có.

</details>

### 14.4. Luyện thêm: năm câu đoán kết quả

Che đáp án lại, viết kết quả ra giấy rồi mới mở. Mỗi câu gài đúng một chỗ hay nhầm.

**Câu 1.**

```sql
CALL reset_data();
START TRANSACTION;
UPDATE accounts SET balance = balance - 300000 WHERE id = 1;
-- đóng cửa sổ ở đây, mở kết nối mới rồi chạy câu dưới
SELECT balance FROM accounts WHERE id = 1;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+---------+
| balance |
+---------+
| 1000000 |
+---------+
1 row in set
```

Kết nối đứt khi chưa `COMMIT` thì MySQL tự hoàn lại. Đây là chữ **A**: hoặc làm trọn, hoặc như chưa hề làm. Bạn không cần viết `ROLLBACK` cho trường hợp mất mạng.

</details>

**Câu 2.**

```sql
CALL reset_data();
START TRANSACTION;
UPDATE accounts SET balance = balance - 50000 WHERE id = 1;
UPDATE accounts SET balance = balance + 500000 WHERE id = 2;
COMMIT;
SELECT SUM(balance) AS total FROM accounts;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+---------+
| total   |
+---------+
| 2150000 |
+---------+
1 row in set
```

Tổng thành 2.150.000, dư ra 450.000 vì gõ thiếu một số 0. Database không kêu gì, vì mọi ràng buộc nó biết đều đúng. Chữ **C** có một phần là trách nhiệm của người viết code.

</details>

**Câu 3.**

```sql
CALL reset_data();
START TRANSACTION;
UPDATE accounts SET balance = balance - 1000000 WHERE id = 1;
UPDATE accounts SET balance = balance - 300000 WHERE id = 3;
UPDATE accounts SET balance = balance + 1300000 WHERE id = 2;
COMMIT;
SELECT id, balance FROM accounts;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
ERROR 3819 (HY000): Check constraint 'chk_accounts_balance' is violated.
+----+---------+
| id | balance |
+----+---------+
|  1 |       0 |
|  2 | 1800000 |
|  3 |  200000 |
+----+---------+
3 rows in set
```

Câu thứ hai bị `CHECK` chặn vì Chi chỉ có 200.000, nhưng hai câu còn lại vẫn chạy và được lưu. Tổng tăng thêm 300.000 từ trên trời rơi xuống. Nguyên tử chỉ có nghĩa khi bạn `ROLLBACK` lúc gặp lỗi, thay vì cứ `COMMIT` tiếp.

</details>

**Câu 4.**

```sql
CALL reset_data();
INSERT INTO tickets (showtime_id, seat, account_id, price) VALUES (1, 'A1', 1, 90000);
INSERT INTO tickets (showtime_id, seat, account_id, price) VALUES (1, 'A1', 2, 90000);
SELECT seat, account_id FROM tickets;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
ERROR 1062 (23000): Duplicate entry '1-A1' for key 'tickets.uk_tickets_seat'
+------+------------+
| seat | account_id |
+------+------------+
| A1   |          1 |
+------+------------+
1 row in set
```

Người thứ hai bị chặn bởi `UNIQUE (showtime_id, seat)`. Dù code có quên kiểm tra, dù hai người bấm cùng một lúc, database vẫn không cho hai vé trùng ghế.

</details>

**Câu 5.**

```sql
CALL reset_data();
INSERT INTO transfers (from_id, to_id, amount) VALUES (1, 1, 100000);
SELECT from_id, to_id, amount FROM transfers;
```

<details>
<summary><b>Kết quả và giải thích</b></summary>

```text
+---------+-------+--------+
| from_id | to_id | amount |
+---------+-------+--------+
|       1 |     1 | 100000 |
+---------+-------+--------+
1 row in set
```

Chèn được: An chuyển tiền cho chính An. Mọi ràng buộc đều thỏa, chỉ là không ai nghĩ tới luật này. Thêm `CHECK (from_id <> to_id)` là xong. Ràng buộc chỉ giữ những luật mà bạn **đã viết ra**.

</details>

---

## 15. Câu hỏi ôn tập

> Tự trả lời trước rồi bấm vào từng câu để xem đáp án.

### Tổng quan

<details>
<summary><b>Câu 1:</b> ACID là viết tắt của những gì?</summary>

Atomicity (nguyên tử), Consistency (nhất quán), Isolation (cô lập), Durability (bền vững). Đó là bốn tính chất của một transaction.

</details>

<details>
<summary><b>Câu 2:</b> Mỗi chữ trong ACID trả lời câu hỏi nào?</summary>

A: đang làm dở mà hỏng thì sao? C: dữ liệu có đúng luật không? I: người khác chen vào thì sao? D: mất điện thì còn không?

</details>

<details>
<summary><b>Câu 3:</b> InnoDB dùng cơ chế nào cho từng chữ?</summary>

A dùng undo log. C dùng các ràng buộc đã khai báo, cộng với ứng dụng. I dùng MVCC và lock. D dùng redo log.

</details>

<details>
<summary><b>Câu 4:</b> Mọi bảng trong MySQL đều có ACID phải không?</summary>

Không. Tùy engine. InnoDB có đủ, còn `MyISAM` và `MEMORY` không có transaction.

</details>

### Atomicity

<details>
<summary><b>Câu 5:</b> Một câu <code>UPDATE</code> sửa 100 dòng, lỗi ở dòng 50. 49 dòng đầu thế nào?</summary>

Được trả lại như cũ. Một câu lệnh lẻ cũng là nguyên tử. Bảng InnoDB làm được điều này nhờ undo log ghi lại giá trị cũ của từng dòng trước khi sửa.

</details>

<details>
<summary><b>Câu 6:</b> Trong transaction có một câu lỗi. Các câu trước có tự bị hủy không?</summary>

Không. Chỉ câu lỗi bị hủy, transaction vẫn mở. Ứng dụng phải gọi `ROLLBACK`.

</details>

<details>
<summary><b>Câu 7:</b> Đã trừ tiền, chưa <code>COMMIT</code> thì máy chủ mất điện. Khi khởi động lại, số dư là bao nhiêu?</summary>

Như trước khi trừ. MySQL thấy transaction chưa `COMMIT` nên tự hủy bằng undo log.

</details>

<details>
<summary><b>Câu 8:</b> Undo log ghi gì?</summary>

Giá trị cũ của dữ liệu trước khi bị sửa, để quay lại được khi `ROLLBACK`.

</details>

<details>
<summary><b>Câu 9:</b> Undo log còn dùng cho việc gì ngoài <code>ROLLBACK</code>?</summary>

Cho người đọc xem phiên bản cũ của dòng (MVCC), phục vụ chữ I.

</details>

<details>
<summary><b>Câu 10:</b> Kể vài thứ <code>ROLLBACK</code> không kéo lại được.</summary>

Email đã gửi, API bên ngoài đã gọi, dữ liệu trong Redis, số `AUTO_INCREMENT` đã cấp, và các lệnh DDL.

</details>

### Consistency

<details>
<summary><b>Câu 11:</b> Database tự giữ được những luật nào?</summary>

Những luật đã khai báo: khóa chính, khóa ngoại, `UNIQUE`, `NOT NULL`, `CHECK`, kiểu dữ liệu.

</details>

<details>
<summary><b>Câu 12:</b> Cộng tiền cho người nhận mà quên trừ người gửi, MySQL có báo lỗi không?</summary>

Không. Không ràng buộc nào bị vi phạm nên nó vẫn `COMMIT`. Luật tổng tiền không đổi là việc của ứng dụng.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao nói chữ C khác ba chữ còn lại?</summary>

A, I, D do database bảo đảm. C là trách nhiệm chung, database chỉ lo phần đã khai báo, phần nghiệp vụ do ứng dụng viết đúng.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao nên khai báo ràng buộc dù ứng dụng đã kiểm tra?</summary>

Vì dữ liệu có thể bị sửa từ nhiều nơi: phiên bản cũ của ứng dụng, script, người gõ SQL tay. Ràng buộc canh tất cả.

</details>

<details>
<summary><b>Câu 15:</b> Đối soát là gì?</summary>

Định kỳ chạy truy vấn kiểm tra các bất biến, ví dụ tính lại số dư từ lịch sử giao dịch và so với số dư đang lưu.

</details>

### Isolation

<details>
<summary><b>Câu 16:</b> Isolation lý tưởng nghĩa là gì?</summary>

Các transaction chạy cùng lúc nhưng kết quả giống như chạy lần lượt từng cái.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao không cho chạy lần lượt cho chắc?</summary>

Vì mỗi lúc chỉ phục vụ được một người, hệ thống sẽ rất chậm. Bốn mức isolation cho phép chọn điểm cân bằng.

</details>

<details>
<summary><b>Câu 18:</b> Tính tổng tiền đúng lúc đang có người chuyển khoản, ở <code>READ UNCOMMITTED</code> thì sao?</summary>

Có thể ra sai, vì đọc phải dữ liệu chưa `COMMIT` (dirty read): tiền đã rời người gửi mà chưa tới người nhận.

</details>

<details>
<summary><b>Câu 19:</b> <code>READ COMMITTED</code> không có dirty read, vậy vì sao đọc từng tài khoản rồi cộng lại vẫn sai?</summary>

Vì mỗi câu `SELECT` thấy một thời điểm khác nhau. `REPEATABLE READ` dùng một ảnh chụp cho cả transaction nên không bị.

</details>

<details>
<summary><b>Câu 20:</b> Khi người đọc gặp người ghi, và khi người ghi gặp người ghi, InnoDB xử lý thế nào?</summary>

Đọc gặp ghi thì dùng MVCC, xem bản cũ, không chờ. Ghi gặp ghi thì dùng lock, người sau chờ người trước.

</details>

### Durability

<details>
<summary><b>Câu 21:</b> Vì sao đã <code>COMMIT</code> thì mất điện cũng không mất dữ liệu?</summary>

Vì redo log chứa thay đổi đã được ghi xuống đĩa trước khi `COMMIT` báo thành công. Khởi động lại thì MySQL đọc redo log để làm lại.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao không ghi thẳng vào file bảng khi <code>COMMIT</code>?</summary>

Phải ghi cả trang 16 KB ở nhiều vị trí rải rác, rất chậm. Redo log nhỏ và ghi nối đuôi nên nhanh.

</details>

<details>
<summary><b>Câu 23:</b> Khi khởi động lại sau sự cố, MySQL làm hai việc gì, theo thứ tự nào?</summary>

Làm lại mọi thay đổi theo redo log, rồi hủy những transaction chưa `COMMIT` theo undo log.

</details>

<details>
<summary><b>Câu 24:</b> <code>innodb_flush_log_at_trx_commit = 0</code> có rủi ro gì?</summary>

`COMMIT` báo thành công mà redo log chưa được ghi. MySQL sập thì có thể mất những giao dịch trong khoảng một giây cuối.

</details>

<details>
<summary><b>Câu 25:</b> Lỡ <code>DELETE</code> nhầm rồi <code>COMMIT</code>, Durability có cứu được không?</summary>

Không. Nó giữ cho việc xóa cũng bền vững. Phải dùng backup và binlog.

</details>

### Mở rộng

<details>
<summary><b>Câu 26:</b> Cách tăng tốc ghi nhiều dòng mà vẫn giữ đủ ACID?</summary>

Gom nhiều dòng vào một transaction, để số lần chờ ổ đĩa ít đi.

</details>

<details>
<summary><b>Câu 27:</b> BASE là gì, hợp với dữ liệu nào?</summary>

Basically Available, Soft state, Eventually consistent. Ưu tiên luôn phục vụ được, chấp nhận dữ liệu cũ một lúc. Hợp với lượt thích, lượt xem, bảng tin.

</details>

<details>
<summary><b>Câu 28:</b> C trong ACID khác C trong CAP thế nào?</summary>

Trong ACID là dữ liệu đúng luật. Trong CAP là mọi máy cùng thấy bản mới nhất.

</details>

<details>
<summary><b>Câu 29:</b> Mẫu outbox giải quyết vấn đề gì?</summary>

Bảo đảm việc trong database và tin cần gửi ra ngoài đi cùng nhau, bằng cách ghi tin vào một bảng trong cùng transaction rồi gửi sau. Tin được gửi ít nhất một lần.

</details>

<details>
<summary><b>Câu 30:</b> Saga khác <code>ROLLBACK</code> ở điểm nào?</summary>

Mỗi bước đã `COMMIT` thật và người khác có thể đã thấy. Khi hỏng, saga chạy các việc làm bù chứ không xóa dấu vết như chưa từng xảy ra.

</details>

> [!TIP]
> **Muốn đi sâu hơn:** redo log, undo log nằm ở đâu trong MySQL thì xem [bên trong InnoDB](../performance/01-innodb-architecture.md), cứu dữ liệu sau tai nạn ở bài [sao lưu](../administration/02-backup-and-recovery.md), và ACID gặp nhiều máy chủ ở bài [replication](../scaling/01-replication.md).

---

| [« Bài 8: Giao dịch](./08-transactions.md) | [Về đầu trang](#bài-9-bốn-tính-chất-acid-acid) | [Bài 10: Window function »](./10-window-functions.md) |
| :--- | :---: | ---: |
