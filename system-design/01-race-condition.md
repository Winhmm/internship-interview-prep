# Bài 1: Tranh chấp dữ liệu trong database (Race Condition)

> **System Design · Bài 1**
>
> Trang bán vé chỉ còn 1 vé VIP, nhưng hai người cùng mua được. Database không báo lỗi, câu SQL nào cũng đúng cú pháp. Lỗi này tên là **race condition**. Bài này chỉ dùng SQL: bạn sẽ thấy lỗi xảy ra từng bước trên MySQL, học cách nhận ra nó, và biết chọn cách sửa phù hợp.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích race condition là gì và vì sao dùng transaction rồi vẫn bị
- [x] Nhận ra năm kiểu race condition hay gặp khi đọc câu SQL
- [x] Sửa bằng `UPDATE` có điều kiện, `FOR UPDATE`, cột `version`, `UNIQUE`
- [x] Tự dựng lại lỗi trên máy mình bằng hai cửa sổ MySQL, và bằng `mysqlslap`
- [x] Thiết kế phần database cho một trang bán vé, trình bày được khi phỏng vấn

**Bản đồ bài học:**

```mermaid
mindmap
  root((Race condition))
    Nguyên nhân
      Đọc rồi ghi
      Kiểm tra rồi làm
    Năm kiểu lỗi
      Mất cập nhật
      Bán lố
      Tạo trùng
      Vượt giới hạn
      Đổi trạng thái đè nhau
    Cách sửa
      UPDATE có điều kiện
      FOR UPDATE
      Cột version
      UNIQUE
      SERIALIZABLE
    Thiết kế
      Trang bán vé
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mở **hai cửa sổ** MySQL cạnh nhau, một bên là Session A, một bên là Session B. Gõ từng bước theo bảng trong bài, đúng thứ tự.
> 2. Khi dạy, mời hai bạn lên đóng vai hai khách, cả lớp ra lệnh ai được chạy câu nào trước. Lớp sẽ tự tìm ra cách làm hỏng dữ liệu.
> 3. Với mỗi đoạn SQL, tập hỏi một câu: "**nếu có người chen vào giữa hai dòng này thì sao?**"

> [!NOTE]
> **Kiến thức cần có trước:** `SELECT`, `UPDATE`, `INSERT` ([bài SQL số 1](../database/sql/01-fundamentals.md) và [số 2](../database/sql/02-data-manipulation.md)), biết `START TRANSACTION`, `COMMIT`, `ROLLBACK` ([bài SQL số 8](../database/sql/08-transactions.md), mục 1 đến 4).
>
> **Môi trường:** mọi kết quả trong bài đều chạy thật trên MySQL 8.0, InnoDB, mức cô lập mặc định `REPEATABLE READ`.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuẩn bị dữ liệu](#1-chuẩn-bị-dữ-liệu)
2. [Race condition trong database là gì?](#2-race-condition-trong-database-là-gì)
3. [Năm kiểu race condition hay gặp](#3-năm-kiểu-race-condition-hay-gặp)
4. [Cách 1: UPDATE có điều kiện](#4-cách-1-update-có-điều-kiện)
5. [Cách 2: khóa dòng bằng FOR UPDATE](#5-cách-2-khóa-dòng-bằng-for-update)
6. [Cách 3: cột version](#6-cách-3-cột-version)
7. [Cách 4: để ràng buộc chặn giúp](#7-cách-4-để-ràng-buộc-chặn-giúp)
8. [Cách 5: mức SERIALIZABLE](#8-cách-5-mức-serializable)
9. [Đo thử với 1.000 người mua](#9-đo-thử-với-1000-người-mua)
10. [Chọn cách nào?](#10-chọn-cách-nào)
11. [Cái giá của khóa](#11-cái-giá-của-khóa)
12. [Ví dụ tổng hợp: thiết kế database cho trang bán vé](#12-ví-dụ-tổng-hợp-thiết-kế-database-cho-trang-bán-vé)
13. [Đoán kết quả](#13-đoán-kết-quả)
14. [Lỗi thường gặp](#14-lỗi-thường-gặp)
15. [Tóm tắt nhanh](#15-tóm-tắt-nhanh)
16. [Bài tập thực hành](#16-bài-tập-thực-hành)
17. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An và Bình ở chung nhà, chung một tủ lạnh. Quy ước: **thấy hết sữa thì đi mua**.

- 17:00, An mở tủ lạnh, hết sữa. An đi siêu thị.
- 17:05, Bình về nhà, mở tủ lạnh, vẫn hết sữa. Bình cũng đi siêu thị.
- 17:30, hai hộp sữa nằm trong tủ. Thừa một hộp.

Không ai làm sai quy ước. Lỗi nằm ở **khoảng thời gian giữa lúc nhìn và lúc làm xong**: trong khoảng đó, điều Bình nhìn thấy đã cũ mà Bình không biết.

![An thấy hết sữa đi mua, Bình về sau cũng thấy hết sữa và đi mua, cuối cùng thừa một hộp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-story.png)

Thay tủ lạnh bằng **một dòng trong database**, thay An và Bình bằng **hai khách hàng**, ta có đúng bài học hôm nay.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Race condition** | Kết quả đúng hay sai tùy ai chạy nhanh hơn | Hai người cùng đi mua sữa |
| **Session** | Một kết nối đang mở tới database | Một khách đang đứng ở quầy |
| **Transaction** | Nhóm câu lệnh: lưu hết hoặc bỏ hết | Một lần giao dịch trọn vẹn |
| **Khóa (lock)** | Giữ một dòng, người khác muốn sửa phải chờ | Chốt cửa phòng thử đồ |
| **Khe hở** | Khoảng giữa lúc đọc và lúc ghi | Lúc Bình đang trên đường đi siêu thị |
| **Nguyên tử (atomic)** | Làm liền một mạch, không ai chen vào giữa được | Quẹt thẻ: hoặc xong, hoặc chưa |
| **Bản chụp (snapshot)** | Hình ảnh dữ liệu tại một thời điểm | Tấm ảnh tủ lạnh lúc 17:00 |
| **Deadlock** | Hai bên chờ nhau, không ai đi tiếp được | Hai xe đối đầu trong hẻm nhỏ |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4 | Hiểu lỗi, và sửa đúng phần lớn trường hợp bằng một câu `UPDATE` |
| **Lần hai** | 5, 6, 7, 10, 13 | Biết thêm ba cách sửa khác và chọn khi nào dùng cách nào |
| **Khi ôn phỏng vấn** | 8, 9, 11, 12 | Xử lý trường hợp khó, đo đạc, trình bày một thiết kế |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Đọc xong mỗi lượt, hãy làm [bài tập thực hành](#16-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua.

---

## 1. Chuẩn bị dữ liệu

Cả bài dùng một trang bán vé concert:

| Bảng | Chứa gì | Dữ liệu ban đầu |
| :--- | :--- | :--- |
| `users` | Khách hàng | 1 An, 2 Bình, 3 Chi |
| `ticket_types` | Loại vé và số vé còn lại (`stock`) | Standard còn 100, VIP còn **1** |
| `orders` | Đơn vé. `HELD` là đang giữ chỗ, `PAID` là đã trả tiền | Đơn 101 của Chi, đang `HELD` |
| `voucher_claims` | Ai đã nhận mã giảm giá nào | Trống |
| `email_jobs` | Email chờ gửi | 4 email, đều `NEW` |

<details>
<summary><b>Bấm để mở script tạo CSDL <code>ticket_db</code></b></summary>

```sql
DROP DATABASE IF EXISTS ticket_db;
CREATE DATABASE ticket_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE ticket_db;

CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(30) NOT NULL
);

CREATE TABLE ticket_types (
    id INT PRIMARY KEY,
    name VARCHAR(30) NOT NULL,
    stock INT NOT NULL,
    version INT NOT NULL DEFAULT 0
);

CREATE TABLE orders (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    ticket_type_id INT NOT NULL,
    status VARCHAR(10) NOT NULL DEFAULT 'HELD',
    KEY idx_orders_user (user_id)
);

CREATE TABLE voucher_claims (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    code VARCHAR(20) NOT NULL
);

CREATE TABLE email_jobs (
    id INT PRIMARY KEY,
    recipient VARCHAR(30) NOT NULL,
    status VARCHAR(10) NOT NULL DEFAULT 'NEW'
);

DELIMITER //
CREATE PROCEDURE reset_data()
BEGIN
    TRUNCATE TABLE users;
    TRUNCATE TABLE ticket_types;
    TRUNCATE TABLE orders;
    TRUNCATE TABLE voucher_claims;
    TRUNCATE TABLE email_jobs;

    INSERT INTO users (id, name) VALUES (1, 'An'), (2, 'Bình'), (3, 'Chi');
    INSERT INTO ticket_types (id, name, stock) VALUES (1, 'Standard', 100), (2, 'VIP', 1);
    INSERT INTO orders (id, user_id, ticket_type_id, status) VALUES (101, 3, 1, 'HELD');
    INSERT INTO email_jobs (id, recipient) VALUES (1, 'An'), (2, 'Bình'), (3, 'Chi'), (4, 'Dũng');
END //
DELIMITER ;

CALL reset_data();
```

</details>

Script cố ý **chưa** có ràng buộc `UNIQUE` hay `CHECK`, để ta nhìn thấy lỗi. Làm xong mỗi thí nghiệm, chạy `CALL reset_data();` để dữ liệu trở lại như cũ.

**Cách mở hai session:** trong MySQL Workbench, bấm vào kết nối ở màn hình chính **hai lần** để có hai tab kết nối. Hoặc mở hai cửa sổ dòng lệnh, cùng chạy `mysql -u root -p`. Ở mỗi bên chạy `USE ticket_db;`.

> Hai tab câu lệnh trong **cùng một** kết nối Workbench vẫn chỉ là một session, không thấy được lỗi.

---

## 2. Race condition trong database là gì?

### 2.1. Database luôn có nhiều người dùng cùng lúc

Khi bạn học SQL, chỉ có một mình bạn gõ lệnh. Trang bán vé thật thì khác: mỗi khách bấm nút là một session, và hàng trăm session cùng làm việc trên **một** database.

![Nhiều khách bấm mua cùng lúc, các câu SQL của họ cùng đi vào một database và cùng đụng tới một dòng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-many-sessions.png)

MySQL chạy xen kẽ các câu lệnh của mọi người. Câu 1 của An, câu 1 của Bình, rồi câu 2 của An... Bạn không quyết định được thứ tự đó.

### 2.2. Tận mắt thấy lỗi

Còn **một** vé VIP. An (Session A) và Bình (Session B) cùng bấm mua. Code của trang web làm ba việc rất hợp lý: xem còn vé không, trừ một vé, tạo đơn.

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT stock FROM ticket_types`<br>`WHERE id = 2;`<br>→ 1 | `SELECT stock FROM ticket_types`<br>`WHERE id = 2;`<br>→ 1 |
| 3 | `UPDATE ticket_types`<br>`SET stock = stock - 1`<br>`WHERE id = 2;`<br>→ 1 row |  |
| 4 | `INSERT INTO orders (user_id, ticket_type_id)`<br>`VALUES (1, 2);`<br>→ 1 row |  |
| 5 | `COMMIT;` |  |
| 6 |  | `UPDATE ticket_types`<br>`SET stock = stock - 1`<br>`WHERE id = 2;`<br>→ 1 row |
| 7 |  | `INSERT INTO orders (user_id, ticket_type_id)`<br>`VALUES (2, 2);`<br>→ 1 row |
| 8 |  | `COMMIT;` |
| 9 | `SELECT stock FROM ticket_types`<br>`WHERE id = 2;`<br>→ -1 |  |

![An và Bình cùng đọc thấy còn 1 vé, An mua xong, Bình vẫn mua tiếp nên kho còn âm 1](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-oversell.png)

Kho còn **-1** vé, và có hai đơn cho một ghế. Không có thông báo lỗi nào.

Lỗi bắt đầu từ **bước 2**: cả hai cùng thấy còn 1 vé. Tới bước 6, con số 1 mà Bình nhớ trong đầu đã cũ, nhưng Bình vẫn làm theo nó.

> [!IMPORTANT]
> **Race condition** là khi kết quả phụ thuộc vào thứ tự chạy tình cờ của nhiều người, và có ít nhất một thứ tự cho ra kết quả **sai**.

### 2.3. Khe hở: nơi mọi lỗi bắt đầu

Mọi race condition trong bài đều có hình dạng này:

![Khuôn đọc sửa ghi và khuôn kiểm tra rồi làm, ở giữa đều có một khe hở](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-two-patterns.png)

| Khuôn | Hình dạng | Ví dụ |
| :--- | :--- | :--- |
| **Đọc, sửa, ghi** | `SELECT` lấy số cũ, tính số mới, `UPDATE` ghi đè | Đọc kho 100, bán 1, ghi 99 |
| **Kiểm tra rồi làm** | `SELECT` xem điều kiện, đúng thì `INSERT` hoặc `UPDATE` | Còn vé thì bán, chưa nhận mã thì phát |

> **Dấu hiệu để nhận ra:** một câu `SELECT`, rồi một quyết định dựa vào kết quả đó, rồi một câu ghi. Thấy ba thứ này đi liền nhau thì dừng lại và kiểm tra.

### 2.4. Đã có transaction, sao vẫn lỗi?

Đây là câu hỏi quan trọng nhất của bài. Ở mục 2.2, cả An và Bình đều dùng `START TRANSACTION` và `COMMIT` đầy đủ.

Transaction hứa rằng nhóm câu lệnh sẽ được **lưu hết hoặc bỏ hết**. Nó **không** hứa rằng người khác phải đứng chờ trong lúc bạn đang đọc. Câu `SELECT` thường trong MySQL **không khóa gì cả**.

| Bạn tưởng transaction làm | Thật ra |
| :--- | :--- |
| Lưu hết hoặc bỏ hết | Đúng |
| Người khác không thấy dữ liệu dở dang của mình | Đúng, ở mức cô lập mặc định |
| Dữ liệu mình vừa đọc sẽ không bị ai đổi | **Sai.** Người khác vẫn sửa được ngay |

### 2.5. Sao không khóa ở trong code của ứng dụng?

Nhiều ngôn ngữ có sẵn khóa, như `synchronized` của Java. Khóa đó nằm trong bộ nhớ của **một** chương trình. Trang web đông khách thường chạy nhiều bản trên nhiều máy, mỗi bản có một chiếc khóa riêng, không ai biết ai.

![Mỗi server có một chiếc khóa riêng, hai người cầm hai chìa khác nhau cùng vào sửa một dòng trong database](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-two-servers.png)

Dù có bao nhiêu máy, tất cả đều đi qua **một** database. Vì vậy database là nơi thích hợp nhất để làm trọng tài.

---

## 3. Năm kiểu race condition hay gặp

![Năm kiểu lỗi: mất cập nhật, bán lố, tạo trùng, vượt giới hạn, đổi trạng thái đè nhau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-five-kinds.png)

Kiểu **bán lố** đã gặp ở mục 2.2. Dưới đây là bốn kiểu còn lại. Mục này chỉ để **nhận mặt** lỗi, cách sửa nằm ở các mục sau.

### 3.1. Mất cập nhật (lost update)

Kho vé Standard có 100. Session A là nhân viên nhập thêm 50 vé. Session B là một khách mua 1 vé. Cả hai đọc số cũ, tự tính, rồi ghi đè:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT stock FROM ticket_types`<br>`WHERE id = 1;`<br>→ 100 | `SELECT stock FROM ticket_types`<br>`WHERE id = 1;`<br>→ 100 |
| 3 | `UPDATE ticket_types SET stock = 150`<br>`WHERE id = 1;`<br>→ 1 row |  |
| 4 | `COMMIT;` |  |
| 5 |  | `UPDATE ticket_types SET stock = 99`<br>`WHERE id = 1;`<br>→ 1 row |
| 6 |  | `COMMIT;` |
| 7 | `SELECT stock FROM ticket_types`<br>`WHERE id = 1;`<br>→ 99 |  |

Đúng ra phải còn 149. Kết quả là 99: **50 vé vừa nhập đã biến mất**. B tính `100 - 1` từ con số 100 đã cũ, rồi ghi đè lên 150 của A.

![A ghi 150, B ghi đè 99, nên 50 vé vừa nhập bị mất](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-lost-update.png)

**Dấu hiệu:** câu `UPDATE` ghi một **con số cụ thể** (`SET stock = 99`) mà con số đó được tính từ một câu `SELECT` trước.

### 3.2. Tạo trùng

Mỗi khách chỉ được nhận mã `WELCOME` một lần. An bấm nút hai lần thật nhanh, thành hai session:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `SELECT COUNT(*) FROM voucher_claims`<br>`WHERE user_id = 1 AND code = 'WELCOME';`<br>→ 0 | `SELECT COUNT(*) FROM voucher_claims`<br>`WHERE user_id = 1 AND code = 'WELCOME';`<br>→ 0 |
| 2 | `INSERT INTO voucher_claims (user_id, code)`<br>`VALUES (1, 'WELCOME');`<br>→ 1 row |  |
| 3 |  | `INSERT INTO voucher_claims (user_id, code)`<br>`VALUES (1, 'WELCOME');`<br>→ 1 row |
| 4 | `SELECT COUNT(*) FROM voucher_claims`<br>`WHERE user_id = 1 AND code = 'WELCOME';`<br>→ 2 |  |

An có hai mã. Cả hai session đều đã kiểm tra, và đều thấy 0.

**Dấu hiệu:** `SELECT` xem **chưa có**, rồi `INSERT`.

### 3.3. Vượt giới hạn

Mỗi khách được giữ tối đa **2** vé. Chi đang giữ 1 vé (đơn 101), rồi mở trang web trên cả điện thoại lẫn máy tính, cùng bấm mua thêm:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT COUNT(*) FROM orders`<br>`WHERE user_id = 3;`<br>→ 1 | `SELECT COUNT(*) FROM orders`<br>`WHERE user_id = 3;`<br>→ 1 |
| 3 | `INSERT INTO orders (user_id, ticket_type_id)`<br>`VALUES (3, 1);`<br>→ 1 row |  |
| 4 |  | `INSERT INTO orders (user_id, ticket_type_id)`<br>`VALUES (3, 1);`<br>→ 1 row |
| 5 | `COMMIT;` | `COMMIT;` |
| 6 | `SELECT COUNT(*) FROM orders`<br>`WHERE user_id = 3;`<br>→ 3 |  |

Chi có 3 vé. Kiểu này khó hơn các kiểu trước: hai bên **không sửa chung dòng nào**, mỗi bên thêm một dòng mới. Luật bị phá là luật tính trên **nhiều dòng**.

**Dấu hiệu:** `COUNT` hoặc `SUM` để kiểm tra giới hạn, rồi `INSERT`.

### 3.4. Đổi trạng thái đè nhau

Đơn 101 sắp hết hạn giữ chỗ. Đúng lúc đó Chi bấm trả tiền (Session A), còn chương trình dọn dẹp thì hủy những đơn quá hạn (Session B). Cả hai cùng xem trạng thái trước khi làm:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `SELECT status FROM orders`<br>`WHERE id = 101;`<br>→ HELD | `SELECT status FROM orders`<br>`WHERE id = 101;`<br>→ HELD |
| 2 | `UPDATE orders SET status = 'PAID'`<br>`WHERE id = 101;`<br>→ 1 row |  |
| 3 |  | `UPDATE orders SET status = 'CANCELLED'`<br>`WHERE id = 101;`<br>→ 1 row |
| 4 | `SELECT status FROM orders`<br>`WHERE id = 101;`<br>→ CANCELLED |  |

Chi đã trả tiền nhưng đơn bị hủy. Đây là kiểu lỗi làm khách giận nhất.

**Dấu hiệu:** `SELECT status`, rồi `UPDATE ... SET status = ...` mà `WHERE` chỉ có `id`.

---

## 4. Cách 1: UPDATE có điều kiện

**Ý tưởng:** đừng hỏi trước rồi mới làm. Hãy gộp câu hỏi và hành động vào **một câu lệnh**, để không còn khe hở.

### 4.1. Sửa lỗi bán lố

Thêm `AND stock > 0` vào chính câu `UPDATE`:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `UPDATE ticket_types`<br>`SET stock = stock - 1`<br>`WHERE id = 2 AND stock > 0;`<br>→ 1 row |  |
| 3 |  | `UPDATE ticket_types`<br>`SET stock = stock - 1`<br>`WHERE id = 2 AND stock > 0;`<br>→ **chờ...** |
| 4 | `INSERT INTO orders (user_id, ticket_type_id)`<br>`VALUES (1, 2);`<br>→ 1 row |  |
| 5 | `COMMIT;` | → hết chờ: 0 rows |
| 6 |  | `ROLLBACK;` |
| 7 | `SELECT stock FROM ticket_types`<br>`WHERE id = 2;`<br>→ 0 |  |

![Hai session cùng gửi câu UPDATE có điều kiện, MySQL cho một bên 1 row và bên kia 0 rows](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-db-referee.png)

- **Bước 3:** Bình phải **chờ**, vì An đang giữ dòng VIP. Một câu `UPDATE` tự khóa dòng nó sửa, tới khi `COMMIT`.
- **Bước 5:** An xong. MySQL cho câu lệnh của Bình chạy tiếp, và kiểm tra `stock > 0` trên **số mới nhất**. Kho đã là 0, nên không dòng nào khớp: `0 rows`.
- **Bước 6:** Bình không mua được, nên `ROLLBACK`.

### 4.2. Phải đọc số dòng

`0 rows` **không phải là lỗi**. MySQL chỉ nói "không có dòng nào khớp điều kiện" rồi đi tiếp. Ứng dụng phải tự đọc con số này:

| Số dòng | Nghĩa là | Phải làm |
| :---: | :--- | :--- |
| 1 | Trừ được vé | Tạo đơn, `COMMIT` |
| 0 | Hết vé, hoặc có người nhanh hơn | `ROLLBACK`, báo hết vé |

Trong stored procedure, đọc bằng hàm `ROW_COUNT()` ngay sau câu `UPDATE`:

```sql
UPDATE ticket_types SET stock = stock - 1 WHERE id = 2 AND stock > 0;
IF ROW_COUNT() = 0 THEN
    ROLLBACK;            -- hết vé, không tạo đơn
END IF;
```

> [!CAUTION]
> Quên kiểm tra số dòng là lỗi hay gặp nhất với cách này. Kho thì đúng, nhưng vẫn tạo đơn cho người không mua được.

### 4.3. Sửa lỗi mất cập nhật

Đừng ghi con số đã tính sẵn. Hãy nói cho database biết cần **thay đổi bao nhiêu**:

| Đừng viết | Hãy viết |
| :--- | :--- |
| `SET stock = 150` | `SET stock = stock + 50` |
| `SET stock = 99` | `SET stock = stock - 1` |

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `UPDATE ticket_types`<br>`SET stock = stock + 50`<br>`WHERE id = 1;`<br>→ 1 row |  |
| 2 |  | `UPDATE ticket_types`<br>`SET stock = stock - 1`<br>`WHERE id = 1 AND stock > 0;`<br>→ 1 row |
| 3 | `SELECT stock FROM ticket_types`<br>`WHERE id = 1;`<br>→ 149 |  |

Ai chạy trước cũng ra 149.

### 4.4. Sửa lỗi đổi trạng thái

Luôn ghi **trạng thái cũ** vào `WHERE`:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `UPDATE orders SET status = 'PAID'`<br>`WHERE id = 101 AND status = 'HELD';`<br>→ 1 row |  |
| 2 |  | `UPDATE orders SET status = 'CANCELLED'`<br>`WHERE id = 101 AND status = 'HELD';`<br>→ 0 rows |
| 3 | `SELECT status FROM orders`<br>`WHERE id = 101;`<br>→ PAID |  |

B nhận `0 rows` và biết: đơn không còn ở trạng thái giữ chỗ nữa, đừng hủy.

![Đơn hàng chỉ đi từ HELD sang PAID hoặc CANCELLED, mỗi mũi tên là một câu UPDATE kèm trạng thái cũ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-status.png)

> [!TIP]
> Vẽ sơ đồ trạng thái như trên cho mọi bảng có cột `status`. Mỗi mũi tên là một câu `UPDATE` có trạng thái cũ trong `WHERE`. Không có mũi tên thì không được phép đổi.

### 4.5. Khi nào cách này không đủ?

Khi quyết định cần **nhiều hơn một dòng**, hoặc cần tính toán mà một câu `UPDATE` không diễn đạt gọn được. Ví dụ ở mục 3.3: phải đếm nhiều đơn rồi mới biết có được thêm đơn mới không.

---

## 5. Cách 2: khóa dòng bằng FOR UPDATE

**Ý tưởng:** vẫn đọc rồi mới ghi, nhưng **chốt cửa** ngay từ lúc đọc. Người sau phải đứng chờ tới khi mình xong. Cách này còn gọi là **pessimistic lock** (khóa bi quan): lo rằng sẽ có người chen vào, nên khóa trước cho chắc.

### 5.1. Đọc và khóa cùng lúc

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT stock FROM ticket_types`<br>`WHERE id = 2 FOR UPDATE;`<br>→ 1 |  |
| 3 |  | `SELECT stock FROM ticket_types`<br>`WHERE id = 2 FOR UPDATE;`<br>→ **chờ...** |
| 4 | `UPDATE ticket_types`<br>`SET stock = stock - 1`<br>`WHERE id = 2;`<br>→ 1 row |  |
| 5 | `COMMIT;` | → hết chờ: 0 |
| 6 |  | `ROLLBACK;` |

![A giữ khóa dòng VIP, B đứng chờ ngoài cửa, A COMMIT xong B mới vào và đọc thấy 0](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-for-update.png)

Bình phải chờ ngay ở câu `SELECT`. Tới khi đọc được thì con số đã là 0, nên Bình biết là hết vé.

**Hai điều kiện để cách này có tác dụng:**

1. Phải nằm trong `START TRANSACTION`. Không có nó, khóa được nhả ngay khi câu `SELECT` chạy xong.
2. **Mọi nơi** cần quyết định dựa trên dòng đó đều phải đọc bằng `FOR UPDATE`. Câu `SELECT` thường không chờ khóa, nên một chỗ quên là một cửa sau.

### 5.2. Bẫy: đọc thường trước, khóa sau

Ở mức cô lập mặc định, câu `SELECT` thường đầu tiên **chụp một bản ảnh** dữ liệu, và các câu `SELECT` thường sau đó chỉ nhìn vào tấm ảnh ấy:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 |  | `START TRANSACTION;` |
| 2 |  | `SELECT stock FROM ticket_types`<br>`WHERE id = 2;`<br>→ 1 |
| 3 | `UPDATE ticket_types SET stock = 0`<br>`WHERE id = 2;`<br>→ 1 row |  |
| 4 |  | `SELECT stock FROM ticket_types`<br>`WHERE id = 2;`<br>→ 1 |
| 5 |  | `SELECT stock FROM ticket_types`<br>`WHERE id = 2 FOR UPDATE;`<br>→ 0 |
| 6 |  | `COMMIT;` |

Cùng một transaction, cùng một dòng: đọc thường thấy **1**, đọc với `FOR UPDATE` thấy **0**. Câu thứ hai mới là sự thật.

> [!WARNING]
> Đã khóa thì phải **dùng kết quả của câu `FOR UPDATE`**, đừng dùng con số đã đọc trước đó.

### 5.3. Sửa lỗi vượt giới hạn: khóa dòng đại diện

Ở mục 3.3, hai bên thêm hai dòng khác nhau nên không có dòng chung nào để khóa. Mẹo là chọn một dòng **đại diện** mà cả hai chắc chắn đều đi qua. Giới hạn tính theo khách, vậy khóa dòng của khách trong bảng `users`:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT id FROM users`<br>`WHERE id = 3 FOR UPDATE;`<br>→ 3 |  |
| 3 |  | `SELECT id FROM users`<br>`WHERE id = 3 FOR UPDATE;`<br>→ **chờ...** |
| 4 | `SELECT COUNT(*) FROM orders`<br>`WHERE user_id = 3;`<br>→ 1 |  |
| 5 | `INSERT INTO orders (user_id, ticket_type_id)`<br>`VALUES (3, 1);`<br>→ 1 row |  |
| 6 | `COMMIT;` | → hết chờ: 3 |
| 7 |  | `SELECT COUNT(*) FROM orders`<br>`WHERE user_id = 3;`<br>→ 2 |
| 8 |  | `ROLLBACK;` |

![Điện thoại và máy tính của Chi cùng phải qua cửa là dòng users số 3, nên chỉ một bên được đếm và thêm đơn mỗi lúc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-parent-lock.png)

Dòng `users` số 3 không hề bị sửa. Nó chỉ đóng vai **cánh cửa**: ai muốn đếm đơn của Chi thì phải qua cửa này trước. Khách khác đi cửa khác, không ai phải chờ Chi.

Để ý bước 7: B đếm được **2**, đã gồm đơn mới của A. Vì B chưa đọc thường lần nào trước đó, tấm ảnh được chụp sau khi A đã `COMMIT`. Nếu B lỡ `SELECT COUNT(*)` trước khi khóa thì vẫn dính bẫy ở mục 5.2.

### 5.4. Không muốn chờ: NOWAIT và SKIP LOCKED

*Phần nâng cao, lần đầu học có thể bỏ qua.*

| Viết thêm | Khi dòng đang bị người khác khóa | Dùng khi |
| :--- | :--- | :--- |
| (không gì cả) | Đứng chờ, tối đa 50 giây theo mặc định | Việc nhanh, chờ được |
| `NOWAIT` | Báo lỗi 3572 ngay | Muốn báo "đang bận, thử lại sau" |
| `SKIP LOCKED` | Bỏ qua dòng đó, lấy dòng khác | Nhiều người chia nhau một danh sách việc |

Hai chương trình cùng gửi email, mỗi bên lấy 2 email và không được gửi trùng:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT id FROM email_jobs`<br>`WHERE status = 'NEW' ORDER BY id`<br>`LIMIT 2 FOR UPDATE SKIP LOCKED;`<br>→ 1, 2 |  |
| 3 |  | `SELECT id FROM email_jobs`<br>`WHERE status = 'NEW' ORDER BY id`<br>`LIMIT 2 FOR UPDATE SKIP LOCKED;`<br>→ 3, 4 |
| 4 | `UPDATE email_jobs SET status = 'SENT'`<br>`WHERE id IN (1, 2);`<br>→ 2 rows |  |
| 5 |  | `UPDATE email_jobs SET status = 'SENT'`<br>`WHERE id IN (3, 4);`<br>→ 2 rows |
| 6 | `COMMIT;` | `COMMIT;` |

Bên B không chờ, cũng không lấy trùng: thấy email 1 và 2 đã có người giữ thì lấy luôn 3 và 4.

---

## 6. Cách 3: cột version

**Ý tưởng:** không khóa ai cả. Lúc đọc thì nhớ số phiên bản, lúc ghi thì kiểm tra "**từ lúc tôi đọc tới giờ có ai sửa chưa?**". Cách này gọi là **optimistic lock** (khóa lạc quan): tin rằng hiếm khi đụng nhau, đụng thì làm lại.

Hai nhân viên cùng mở form sửa thông tin vé Standard. A đổi tên, B cũng đổi tên:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `SELECT name, version`<br>`FROM ticket_types WHERE id = 1;`<br>→ (Standard, 0) | `SELECT name, version`<br>`FROM ticket_types WHERE id = 1;`<br>→ (Standard, 0) |
| 2 | `UPDATE ticket_types`<br>`SET name = 'Khu A',`<br>`version = version + 1`<br>`WHERE id = 1 AND version = 0;`<br>→ 1 row |  |
| 3 |  | `UPDATE ticket_types`<br>`SET name = 'Khu B',`<br>`version = version + 1`<br>`WHERE id = 1 AND version = 0;`<br>→ 0 rows |
| 4 |  | `SELECT name, version`<br>`FROM ticket_types WHERE id = 1;`<br>→ (Khu A, 1) |

![Hai nhân viên cùng đọc bản số 0, A lưu thành bản số 1, B lưu với bản số 0 nên bị từ chối](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-version.png)

B nhận `0 rows`. Ứng dụng báo: "Thông tin này vừa được người khác sửa, mời bạn xem lại." B thấy tên mới là `Khu A` rồi tự quyết định.

**Vì sao không dùng `FOR UPDATE` ở đây?** Vì giữa lúc mở form và lúc bấm Lưu có thể là **năm phút**. Không ai giữ khóa năm phút được, và hai lần bấm thường là hai kết nối khác nhau.

| | `FOR UPDATE` | Cột `version` |
| :--- | :--- | :--- |
| Người đến sau | Chờ | Không chờ, nhưng có thể phải làm lại |
| Hợp với | Nhiều người tranh một dòng | Ít khi đụng nhau |
| Hợp với | Đọc và ghi liền nhau | Đọc và ghi cách nhau lâu |
| Phải nhớ | `COMMIT` sớm | Kiểm tra số dòng |

---

## 7. Cách 4: để ràng buộc chặn giúp

**Ý tưởng:** viết luật thẳng vào bảng. Code có quên, có chen nhau thế nào, database cũng không nhận dữ liệu sai.

### 7.1. UNIQUE chặn tạo trùng

```sql
ALTER TABLE voucher_claims
ADD CONSTRAINT uk_voucher_claims_user_code UNIQUE (user_id, code);
```

Luật này đọc là: cặp *khách và mã giảm giá* không được lặp lại. Giờ bỏ luôn câu `SELECT` kiểm tra, cứ `INSERT` thẳng:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `INSERT INTO voucher_claims (user_id, code)`<br>`VALUES (1, 'WELCOME');`<br>→ 1 row |  |
| 3 |  | `INSERT INTO voucher_claims (user_id, code)`<br>`VALUES (1, 'WELCOME');`<br>→ **chờ...** |
| 4 | `COMMIT;` | → hết chờ: **ERROR 1062** |
| 5 |  | `ROLLBACK;` |

Lỗi **1062** (Duplicate entry) là điều ta **mong muốn**. Ứng dụng bắt lỗi này và trả lời "bạn đã nhận mã rồi".

![Hai yêu cầu cùng mã req-7, yêu cầu đầu tạo đơn, yêu cầu sau nhận lại đúng kết quả cũ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-idempotency.png)

Cùng ý tưởng đó dùng cho chuyện **bấm nút hai lần**: ứng dụng gửi kèm một mã yêu cầu (`request_id`), bảng đơn hàng có `UNIQUE (request_id)`. Gửi lại bao nhiêu lần cũng chỉ có một đơn. Bài làm đầy đủ ở [bài SQL số 9, mục 14.3](../database/sql/09-acid.md#143-khó-bấm-nút-hai-lần).

### 7.2. CHECK chặn số âm

```sql
ALTER TABLE ticket_types
ADD CONSTRAINT chk_ticket_types_stock CHECK (stock >= 0);
```

Chạy lại đúng kịch bản bán lố ở mục 2.2, lần này có `CHECK`:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT stock FROM ticket_types`<br>`WHERE id = 2;`<br>→ 1 | `SELECT stock FROM ticket_types`<br>`WHERE id = 2;`<br>→ 1 |
| 3 | `UPDATE ticket_types`<br>`SET stock = stock - 1`<br>`WHERE id = 2;`<br>→ 1 row |  |
| 4 | `COMMIT;` |  |
| 5 |  | `UPDATE ticket_types`<br>`SET stock = stock - 1`<br>`WHERE id = 2;`<br>→ **ERROR 3819** |
| 6 |  | `ROLLBACK;` |

Lỗi **3819**: vi phạm ràng buộc `CHECK`. Vé không bị bán lố nữa, dù code vẫn còn sai.

> [!WARNING]
> `CHECK` chỉ bắt được khi con số **thật sự xuống âm**. Nếu code ghi `SET stock = 0` (con số tính sẵn) thì `CHECK` không thấy gì sai, vẫn có hai đơn cho một vé. Coi `CHECK` là **lưới an toàn**, không phải cách sửa chính.

### 7.3. Ghi đếm mà không cần kiểm tra trước

Muốn đếm lượt xem: có dòng rồi thì cộng 1, chưa có thì tạo mới. Đừng `SELECT` trước, hãy dùng một câu:

```sql
CREATE TABLE page_views (page VARCHAR(30) PRIMARY KEY, views INT NOT NULL);

INSERT INTO page_views (page, views) VALUES ('home', 1)
ON DUPLICATE KEY UPDATE views = views + 1;
```

Đọc là: thêm dòng `home` với 1 lượt xem, **nếu trùng khóa** thì cộng thêm 1. Cả hai trường hợp nằm trong một câu nguyên tử.

---

## 8. Cách 5: mức SERIALIZABLE

*Phần nâng cao, lần đầu học có thể bỏ qua.*

MySQL có bốn mức cô lập ([bài SQL số 8, mục 7](../database/sql/08-transactions.md#7-bốn-isolation-level)). Ở mức cao nhất, `SERIALIZABLE`, mọi câu `SELECT` trong transaction đều **tự động khóa** dữ liệu nó đọc. Chạy lại lỗi vượt giới hạn ở mục 3.3:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `SET SESSION TRANSACTION`<br>`ISOLATION LEVEL SERIALIZABLE;` | `SET SESSION TRANSACTION`<br>`ISOLATION LEVEL SERIALIZABLE;` |
| 2 | `START TRANSACTION;` | `START TRANSACTION;` |
| 3 | `SELECT COUNT(*) FROM orders`<br>`WHERE user_id = 3;`<br>→ 1 | `SELECT COUNT(*) FROM orders`<br>`WHERE user_id = 3;`<br>→ 1 |
| 4 | `INSERT INTO orders (user_id, ticket_type_id)`<br>`VALUES (3, 1);`<br>→ **chờ...** |  |
| 5 | → hết chờ: 1 row | `INSERT INTO orders (user_id, ticket_type_id)`<br>`VALUES (3, 1);`<br>→ **ERROR 1213** |
| 6 | `COMMIT;` |  |
| 7 | `SELECT COUNT(*) FROM orders`<br>`WHERE user_id = 3;`<br>→ 2 |  |

Chi có đúng 2 vé. Nhưng để được vậy, một bên bị hủy với lỗi **1213** (deadlock), và ứng dụng phải chạy lại cả transaction từ đầu.

| Ưu điểm | Nhược điểm |
| :--- | :--- |
| Không cần nghĩ xem phải khóa dòng nào | Hay bị lỗi 1213, bắt buộc có vòng lặp thử lại |
| Bảo vệ được cả luật trên nhiều dòng | Người đọc cũng chặn người ghi, chậm khi đông |

Hầu hết dự án giữ mức mặc định, và dùng `FOR UPDATE` đúng chỗ cần.

---

## 9. Đo thử với 1.000 người mua

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Gõ tay hai cửa sổ thì chậm. MySQL có sẵn công cụ **`mysqlslap`** (cài chung với MySQL) để giả làm nhiều khách cùng lúc, không cần viết chương trình nào.

**Thí nghiệm:** 100 vé Standard, 1.000 lượt mua, 50 kết nối cùng lúc. Mỗi cách là một stored procedure.

<details>
<summary><b>Bấm để mở bốn stored procedure</b></summary>

```sql
DELIMITER //

-- Đọc, tự tính, rồi ghi: không bảo vệ gì
CREATE PROCEDURE buy_naive(IN p_user INT)
BEGIN
    DECLARE v_stock INT;
    START TRANSACTION;
    SELECT stock INTO v_stock FROM ticket_types WHERE id = 1;
    IF v_stock > 0 THEN
        UPDATE ticket_types SET stock = v_stock - 1 WHERE id = 1;
        INSERT INTO orders (user_id, ticket_type_id) VALUES (p_user, 1);
    END IF;
    COMMIT;
END //

-- Một câu UPDATE có điều kiện
CREATE PROCEDURE buy_atomic(IN p_user INT)
BEGIN
    START TRANSACTION;
    UPDATE ticket_types SET stock = stock - 1 WHERE id = 1 AND stock > 0;
    IF ROW_COUNT() = 1 THEN
        INSERT INTO orders (user_id, ticket_type_id) VALUES (p_user, 1);
    END IF;
    COMMIT;
END //

-- Khóa dòng ngay lúc đọc
CREATE PROCEDURE buy_locked(IN p_user INT)
BEGIN
    DECLARE v_stock INT;
    START TRANSACTION;
    SELECT stock INTO v_stock FROM ticket_types WHERE id = 1 FOR UPDATE;
    IF v_stock > 0 THEN
        UPDATE ticket_types SET stock = v_stock - 1 WHERE id = 1;
        INSERT INTO orders (user_id, ticket_type_id) VALUES (p_user, 1);
    END IF;
    COMMIT;
END //

-- Không khóa, so version lúc ghi, thua thì làm lại
CREATE PROCEDURE buy_optimistic(IN p_user INT)
BEGIN
    DECLARE v_stock INT;
    DECLARE v_version INT;
    DECLARE v_done BOOLEAN DEFAULT FALSE;
    WHILE NOT v_done DO
        START TRANSACTION;
        SELECT stock, version INTO v_stock, v_version FROM ticket_types WHERE id = 1;
        IF v_stock <= 0 THEN
            SET v_done = TRUE;
        ELSE
            UPDATE ticket_types SET stock = v_stock - 1, version = version + 1
            WHERE id = 1 AND version = v_version;
            IF ROW_COUNT() = 1 THEN
                INSERT INTO orders (user_id, ticket_type_id) VALUES (p_user, 1);
                SET v_done = TRUE;
            END IF;
        END IF;
        COMMIT;
    END WHILE;
END //

DELIMITER ;
```

</details>

Chạy từ cửa sổ dòng lệnh của máy (không phải trong MySQL):

```bash
mysqlslap -u root -p --create-schema=ticket_db --no-drop \
  --concurrency=50 --number-of-queries=1000 \
  --query="CALL ticket_db.buy_naive(1)"
```

> [!CAUTION]
> Chỉ chạy trên database để học, **đừng bao giờ** chạy trên database thật. `--no-drop` dặn công cụ này không xóa schema sau khi đo. Trước mỗi lần đo: `CALL reset_data(); DELETE FROM orders;`.

Kết quả ba lần chạy trên máy mình:

| Cách | Số đơn tạo ra | Kho còn | Đúng không? | Thời gian ba lần |
| :--- | ---: | ---: | :---: | :--- |
| `buy_naive`: đọc, tính, ghi | **1.000** | 76 đến 79 | Sai | 0,51 / 0,70 / 1,35 giây |
| `buy_atomic`: `UPDATE` có điều kiện | 100 | 0 | Đúng | 0,21 / 0,44 / 0,34 giây |
| `buy_locked`: `FOR UPDATE` | 100 | 0 | Đúng | 0,22 / 0,24 / 0,20 giây |
| `buy_optimistic`: cột `version` | 100 | 0 | Đúng | 0,60 / 0,57 / 0,61 giây |

![Cách không bảo vệ bán 1.000 vé cho kho 100 vé, ba cách còn lại bán đúng 100](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-measure.png)

**Đọc bảng:**

- Cách không bảo vệ bán **1.000 vé** trong khi chỉ có 100, mà kho vẫn báo còn hơn 70. Vừa bán lố, vừa mất cập nhật.
- Đúng **không** đồng nghĩa với chậm. Bán sai còn chậm hơn `buy_atomic` và `buy_locked`, vì phải tạo tới 1.000 đơn.
- `buy_atomic` và `buy_locked` ngang nhau, chênh lệch giữa các lần chạy còn lớn hơn chênh lệch giữa hai cách.
- `buy_optimistic` chậm hơn vì 50 người tranh **một** dòng, thua thì phải làm lại. Cách này hợp với chỗ ít đụng nhau.

Thời gian trên máy bạn sẽ khác. Điều cần xem là cột **số đơn**.

---

## 10. Chọn cách nào?

Đi từ trên xuống, dừng ở câu đầu tiên trả lời "có":

```mermaid
flowchart TD
    A{"Chỉ cần không trùng<br/>một giá trị?"} -- "Có" --> A1["UNIQUE<br/>rồi bắt lỗi 1062"]
    A -- "Không" --> B{"Gộp được thành<br/>một câu UPDATE?"}
    B -- "Có" --> B1["UPDATE có điều kiện<br/>rồi đọc số dòng"]
    B -- "Không" --> C{"Đọc và ghi cách nhau lâu,<br/>ví dụ mở form?"}
    C -- "Có" --> C1["Cột version"]
    C -- "Không" --> D{"Có một dòng chung<br/>để khóa?"}
    D -- "Có" --> D1["FOR UPDATE<br/>dòng đó"]
    D -- "Không" --> E["Khóa dòng đại diện,<br/>hoặc SERIALIZABLE"]
```

| Kiểu lỗi | Cách nên dùng trước |
| :--- | :--- |
| Mất cập nhật | `SET stock = stock - 1` |
| Bán lố | `UPDATE ... AND stock > 0`, kèm `CHECK` |
| Tạo trùng | `UNIQUE` |
| Vượt giới hạn | `FOR UPDATE` dòng đại diện |
| Đổi trạng thái đè nhau | `UPDATE ... AND status = 'HELD'` |
| Hai người sửa một form | Cột `version` |

---

## 11. Cái giá của khóa

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 11.1. Deadlock

Khóa nhiều dòng theo thứ tự khác nhau thì hai bên có thể chờ nhau mãi. MySQL tự phát hiện và hủy một bên:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `UPDATE ticket_types SET stock = stock - 1`<br>`WHERE id = 1;`<br>→ 1 row |  |
| 3 |  | `UPDATE ticket_types SET stock = stock - 1`<br>`WHERE id = 2;`<br>→ 1 row |
| 4 | `UPDATE ticket_types SET stock = stock - 1`<br>`WHERE id = 2;`<br>→ **chờ...** |  |
| 5 | → hết chờ: 1 row | `UPDATE ticket_types SET stock = stock - 1`<br>`WHERE id = 1;`<br>→ **ERROR 1213** |
| 6 | `ROLLBACK;` |  |

Hai việc cần làm:

1. **Khóa theo cùng một thứ tự**, ví dụ luôn từ `id` nhỏ tới `id` lớn. Mọi người đi cùng chiều thì không đối đầu.
2. **Có vòng lặp thử lại** cho lỗi 1213. Bị hủy là bình thường, chạy lại cả transaction là xong.

Đọc thêm ở [bài SQL số 8, mục 11](../database/sql/08-transactions.md#11-deadlock).

### 11.2. Giữ khóa quá lâu

Khóa chỉ được nhả khi `COMMIT` hoặc `ROLLBACK`. Trong lúc đó mọi người đang đứng chờ. Vì vậy:

- Đừng gọi cổng thanh toán, gửi email hay chờ khách bấm nút **trong lúc transaction đang mở**.
- Cột trong `WHERE` của câu khóa phải có index. Không có index, MySQL phải quét và có thể khóa **cả bảng** ([bài SQL số 8, mục 9.4](../database/sql/08-transactions.md#94-thiếu-index-thì-khóa-cả-bảng)).

### 11.3. Xem ai đang chặn ai

Khi thấy hệ thống bị treo, mở một session thứ ba:

```sql
SELECT waiting_pid, waiting_query, blocking_pid, blocking_query
FROM sys.innodb_lock_waits;
```

`waiting_pid` là session đang chờ, `blocking_pid` là session đang giữ khóa. Cần gấp thì `KILL` số của bên giữ khóa, transaction của họ sẽ được hoàn tác.

---

## 12. Ví dụ tổng hợp: thiết kế database cho trang bán vé

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Đề phỏng vấn: *"Mở bán 100 vé concert lúc 12 giờ trưa, rất nhiều người vào cùng lúc. Mỗi người tối đa 2 vé. Khách giữ chỗ rồi có 10 phút để trả tiền. Không được bán lố. Hãy thiết kế phần database."*

### 12.1. Liệt kê luật, tìm race cho từng luật

Đừng vẽ bảng ngay. Viết các luật ra trước, rồi hỏi "**hai người cùng lúc thì luật này hỏng thế nào?**":

| Luật | Race có thể xảy ra | Cách chặn |
| :--- | :--- | :--- |
| Không bán quá số vé | Bán lố | `UPDATE ... AND stock > 0`, thêm `CHECK` |
| Mỗi người tối đa 2 vé | Vượt giới hạn | Khóa dòng `users` bằng `FOR UPDATE` |
| Bấm hai lần chỉ một đơn | Tạo trùng | `UNIQUE (request_id)` |
| Đơn đã trả tiền thì không bị hủy | Đổi trạng thái đè nhau | `UPDATE ... AND status = 'HELD'` |

### 12.2. Bảng và ràng buộc

Chạy lại script ở [mục 1](#1-chuẩn-bị-dữ-liệu) cho sạch, rồi bổ sung ràng buộc. Từ đây `orders` bắt buộc có mã yêu cầu và hạn giữ chỗ, nên thủ tục `reset_data()` cũ không dùng được nữa. Muốn làm lại từ đầu thì chạy lại script.

```sql
TRUNCATE TABLE orders;

ALTER TABLE ticket_types
ADD CONSTRAINT chk_stock CHECK (stock >= 0);

ALTER TABLE orders
ADD COLUMN request_id VARCHAR(36) NOT NULL,
ADD COLUMN expires_at DATETIME NOT NULL,
ADD CONSTRAINT uk_orders_request UNIQUE (request_id),
ADD CONSTRAINT chk_orders_status CHECK (status IN ('HELD', 'PAID', 'CANCELLED'));
```

### 12.3. Giữ chỗ

```sql
DELIMITER //
CREATE PROCEDURE hold_ticket(
    IN p_request VARCHAR(36), IN p_user INT, IN p_type INT, OUT p_result VARCHAR(20)
)
proc: BEGIN
    DECLARE v_user INT;
    DECLARE v_count INT;

    DECLARE EXIT HANDLER FOR 1062            -- lưới an toàn: trùng mã yêu cầu
    BEGIN
        ROLLBACK;
        SET p_result = 'already done';
    END;
    DECLARE EXIT HANDLER FOR SQLEXCEPTION    -- lỗi khác: hủy hết rồi báo lỗi lên trên
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;

    START TRANSACTION;

    -- Cửa 1: mỗi khách một lượt
    SELECT id INTO v_user FROM users WHERE id = p_user FOR UPDATE;

    -- Yêu cầu này đã xử lý rồi thì trả lời lại y như cũ
    SELECT COUNT(*) INTO v_count FROM orders WHERE request_id = p_request;
    IF v_count > 0 THEN
        ROLLBACK;
        SET p_result = 'already done';
        LEAVE proc;
    END IF;

    SELECT COUNT(*) INTO v_count FROM orders
    WHERE user_id = p_user AND status IN ('HELD', 'PAID');
    IF v_count >= 2 THEN
        ROLLBACK;
        SET p_result = 'limit reached';
        LEAVE proc;
    END IF;

    -- Cửa 2: dòng vé, nơi đông người tranh nhất
    UPDATE ticket_types SET stock = stock - 1 WHERE id = p_type AND stock > 0;
    IF ROW_COUNT() = 0 THEN
        ROLLBACK;
        SET p_result = 'sold out';
        LEAVE proc;
    END IF;

    INSERT INTO orders (request_id, user_id, ticket_type_id, expires_at)
    VALUES (p_request, p_user, p_type, NOW() + INTERVAL 10 MINUTE);

    COMMIT;
    SET p_result = 'ok';
END //
DELIMITER ;
```

![Yêu cầu qua cửa một là dòng khách hàng, kiểm tra, cửa hai là dòng vé, thêm đơn, cuối cùng COMMIT](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/system-design/01-design.png)

Trong thủ tục này, bước tìm mã yêu cầu cũ là kiểm tra rồi làm, nhưng **an toàn**, vì đã khóa dòng khách ở cửa 1. Hai yêu cầu của cùng một khách không thể chạy đoạn này cùng lúc.

Vì sao trừ vé **trước** rồi mới thêm đơn? Vì lúc mở bán, phần lớn người bấm là người **hết vé**. Trừ vé trước thì họ dừng ngay ở cửa 2, chưa ghi gì. Thêm đơn trước thì họ phải ghi một đơn rồi lại hủy đi. Đo với cách thử ở mục 12.5, mỗi kiểu 12 lần: trừ vé trước mất 0,49 đến 0,69 giây, thêm đơn trước mất 0,68 đến 0,80 giây.

> [!WARNING]
> **Bẫy khó thấy:** để tìm đơn cũ, nhiều người viết gọn `IF EXISTS (SELECT 1 FROM orders WHERE request_id = p_request) THEN`. Chạy một mình thì đúng, nhưng thử tải là deadlock liên tục: gần 590 lần trong 12 lượt chạy.
>
> Lý do: `SELECT` nằm **bên trong một câu lệnh khác** (như `IF`) thì MySQL khóa phần dữ liệu nó đọc. Hai người cùng giữ khóa đọc đó, rồi cùng muốn `INSERT` vào đúng chỗ đó, thế là chờ nhau. Viết `SELECT ... INTO` riêng một dòng như trên thì không khóa, và 12 lượt chạy không có deadlock nào.

Thử từng trường hợp:

```sql
CALL hold_ticket('req-1', 1, 2, @r);     -- An mua vé VIP cuối cùng
SELECT @r;
-- → ok
CALL hold_ticket('req-1', 1, 2, @r);     -- An bấm lại lần nữa
SELECT @r;
-- → already done
CALL hold_ticket('req-2', 2, 2, @r);     -- Bình cũng muốn VIP
SELECT @r;
-- → sold out
CALL hold_ticket('req-3', 1, 1, @r);     -- An mua thêm một vé Standard
SELECT @r;
-- → ok
CALL hold_ticket('req-4', 1, 1, @r);     -- An muốn vé thứ ba
SELECT @r;
-- → limit reached
CALL hold_ticket('req-3', 1, 1, @r);     -- mạng chậm, ứng dụng gửi lại req-3
SELECT @r;
-- → already done
SELECT id, stock FROM ticket_types;
-- → (1, 99); (2, 0)
```

### 12.4. Trả tiền và hủy đơn quá hạn

```sql
-- Khách trả tiền
UPDATE orders SET status = 'PAID'
WHERE request_id = 'req-1' AND status = 'HELD' AND expires_at > NOW();
```

1 row là thành công. 0 rows thì **đọc lại trạng thái đơn** rồi mới quyết định:

- Đang là `PAID`: cổng thanh toán gửi thông báo hai lần, không cần làm gì thêm.
- Đã hủy hoặc đã hết hạn: tiền đã trừ mà không giữ được vé, phải hoàn tiền cho khách.

Hủy một đơn quá hạn và trả vé về kho phải đi **cùng nhau**, và chỉ trả vé khi thật sự hủy được:

```sql
DELIMITER //
CREATE PROCEDURE cancel_order(IN p_order INT)
BEGIN
    DECLARE v_type INT;
    START TRANSACTION;
    UPDATE orders SET status = 'CANCELLED'
    WHERE id = p_order AND status = 'HELD' AND expires_at <= NOW();
    IF ROW_COUNT() = 1 THEN
        SELECT ticket_type_id INTO v_type FROM orders WHERE id = p_order;
        UPDATE ticket_types SET stock = stock + 1 WHERE id = v_type;
    END IF;
    COMMIT;
END //
DELIMITER ;
```

Quên câu `IF ROW_COUNT() = 1` thì chạy hủy hai lần sẽ cộng trả hai vé cho một đơn.

### 12.5. Thử với nhiều người cùng lúc

Cho 200 khách, 50 kết nối, tổng cộng 2.000 lượt bấm vào 100 vé Standard. Mỗi lượt chọn ngẫu nhiên một khách:

```sql
DELIMITER //
CREATE PROCEDURE one_customer()
BEGIN
    CALL hold_ticket(UUID(), 1 + FLOOR(RAND() * 200), 1, @r);
END //
DELIMITER ;
```

```bash
mysqlslap -u root -p --create-schema=ticket_db --no-drop \
  --concurrency=50 --number-of-queries=2000 \
  --query="CALL ticket_db.one_customer()"
```

| Kiểm tra | Kết quả | Luật |
| :--- | :---: | :--- |
| Số đơn | 100 | Không quá 100 |
| Vé còn lại | 0 | Không âm |
| Khách có nhiều vé nhất | 2 vé | Không quá 2 |

Chạy lại 12 lần, lần nào cũng đúng 100 đơn, không ai quá 2 vé. Dù vậy ứng dụng **vẫn cần** vòng lặp thử lại lỗi 1213, vì hệ thống thật còn nhiều transaction khác chạy chung.

> Đừng bỏ qua bước này. Cái bẫy `IF EXISTS` ở mục 12.3 không lộ ra khi thử một mình, chỉ lộ ra khi thử tải.

### 12.6. Lưới an toàn: đối soát

Mỗi đêm chạy một câu so *vé còn lại cộng vé đã giao* với *số vé phát hành*. Lệch là có lỗi ở đâu đó, biết sớm còn sửa kịp:

```sql
SELECT t.name, t.stock,
       COUNT(o.id) AS active_orders,
       t.stock + COUNT(o.id) AS should_match_issued
FROM ticket_types AS t
LEFT JOIN orders AS o ON o.ticket_type_id = t.id AND o.status IN ('HELD', 'PAID')
WHERE t.id = 1
GROUP BY t.id, t.name, t.stock;
```

**Kết quả:**

```text
+----------+-------+---------------+---------------------+
| name     | stock | active_orders | should_match_issued |
+----------+-------+---------------+---------------------+
| Standard |     0 |           100 |                 100 |
+----------+-------+---------------+---------------------+
1 row in set
```

### 12.7. Nói về giới hạn

Kết thúc phần trình bày bằng một câu: *"Thiết kế này đúng, nhưng mọi khách đều tranh một dòng vé nên tốc độ có trần. Khi lượng truy cập vượt quá sức database, em đặt thêm một lớp chặn phía trước như Redis hoặc hàng đợi, để phần lớn người đến muộn được trả lời 'hết vé' mà không đụng tới MySQL. Database vẫn là nơi quyết định cuối cùng."*

Cách làm lớp chặn đó có ở [bài SQL số 8, mục 15](../database/sql/08-transactions.md#15-khi-database-thành-nút-thắt-redis-và-rabbitmq). Giới hạn số lượt bấm của mỗi khách thì xem [bài 3: Rate limiting](./03-rate-limiting.md).

---

## 13. Đoán kết quả

### 13.1. Ai mua được?

VIP còn 1 vé. Đoán số dòng ở bước 3 và 4, rồi mới mở đáp án.

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `UPDATE ticket_types SET stock = stock - 1`<br>`WHERE id = 2 AND stock > 0;` |  |
| 3 |  | Cùng câu lệnh đó |
| 4 | `ROLLBACK;` |  |

<details>
<summary><b>Xem đáp án</b></summary>

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `UPDATE ticket_types SET stock = stock - 1`<br>`WHERE id = 2 AND stock > 0;`<br>→ 1 row |  |
| 3 |  | `UPDATE ticket_types SET stock = stock - 1`<br>`WHERE id = 2 AND stock > 0;`<br>→ **chờ...** |
| 4 | `ROLLBACK;` | → hết chờ: 1 row |
| 5 |  | `COMMIT;` |

A đổi ý và `ROLLBACK`, nên vé trở lại kho và **B mua được**. Đây là lý do B phải chờ thay vì bị từ chối ngay: lúc đó chưa ai biết A có `COMMIT` hay không.

</details>

### 13.2. Đoạn này còn lỗi không?

```sql
START TRANSACTION;
SELECT stock FROM ticket_types WHERE id = 2;                     -- ứng dụng thấy còn 1, đi tiếp
UPDATE ticket_types SET stock = stock - 1 WHERE id = 2;
COMMIT;
```

<details>
<summary><b>Xem đáp án</b></summary>

Còn. Viết `stock = stock - 1` đã hết **mất cập nhật**, nhưng vẫn **bán lố**: hai người cùng thấy còn 1, cùng trừ, kho thành -1 như mục 2.2. Phải thêm `AND stock > 0` và đọc số dòng.

</details>

### 13.3. Khóa có giữ được không?

```sql
SELECT stock FROM ticket_types WHERE id = 2 FOR UPDATE;          -- không có START TRANSACTION
UPDATE ticket_types SET stock = stock - 1 WHERE id = 2;
```

<details>
<summary><b>Xem đáp án</b></summary>

Không. Mặc định MySQL bật `autocommit`: mỗi câu lệnh đứng riêng là một transaction trọn vẹn. Khóa được nhả ngay khi câu `SELECT` xong, trước khi `UPDATE` kịp chạy.

</details>

---

## 14. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Nghĩ rằng có `START TRANSACTION` là an toàn | `SELECT` thường không khóa gì. Vẫn bị chen vào giữa |
| 2 | `SELECT` xem còn hàng rồi mới `UPDATE` | Bán lố. Đưa điều kiện vào câu `UPDATE` |
| 3 | `SET stock = 99` với số tính sẵn | Mất cập nhật. Viết `stock = stock - 1` |
| 4 | Không đọc số dòng sau `UPDATE` | Tạo đơn cho người không mua được |
| 5 | `SELECT` xem đã có chưa rồi `INSERT` | Tạo trùng. Dùng `UNIQUE` và bắt lỗi 1062 |
| 6 | Đổi `status` mà `WHERE` chỉ có `id` | Đơn đã trả tiền bị hủy. Thêm trạng thái cũ |
| 7 | Dùng `FOR UPDATE` ngoài transaction | Khóa nhả ngay lập tức |
| 8 | Đọc thường trước, `FOR UPDATE` sau, rồi dùng số cũ | Quyết định dựa trên tấm ảnh cũ |
| 9 | Một chỗ khóa, một chỗ quên khóa | Chỗ quên là cửa sau, race vẫn xảy ra |
| 10 | Gọi API thanh toán khi transaction đang mở | Mọi người đứng chờ. Gọi bên ngoài transaction |
| 11 | Không có vòng lặp thử lại lỗi 1213 | Khách gặp lỗi dù chỉ cần chạy lại là xong |
| 12 | Chỉ dựa vào `CHECK` | Không bắt được khi code ghi con số tính sẵn |

---

## 15. Tóm tắt nhanh

> [!NOTE]
> - **Race condition:** nhiều người cùng đọc rồi ghi, kết quả tùy ai nhanh hơn. Gốc rễ là **khe hở** giữa lúc đọc và lúc ghi.
> - **Transaction không tự chống race.** Nó bảo đảm lưu hết hoặc bỏ hết, không bảo đảm dữ liệu vừa đọc còn đúng.
> - **Năm kiểu:** mất cập nhật, bán lố, tạo trùng, vượt giới hạn, đổi trạng thái đè nhau.
> - **Mặc định nên chọn:** `UPDATE ... WHERE điều kiện`, rồi **đọc số dòng**.
> - **`UNIQUE`** để chặn trùng, **`FOR UPDATE`** khi phải đọc rồi mới quyết định, **`version`** khi đọc và ghi cách nhau lâu.
> - **Luật trên nhiều dòng:** khóa một dòng đại diện mà ai cũng phải đi qua.
> - **Khóa thì phải nhả sớm**, khóa theo cùng thứ tự, và có vòng lặp thử lại lỗi 1213.
> - **Ràng buộc trong bảng** là lưới an toàn cuối cùng, luôn nên có.

**Trả lời phỏng vấn trong 30 giây:** *"Race condition trong database là khi hai transaction cùng đọc một dữ liệu rồi cùng ghi dựa trên thứ vừa đọc, ví dụ cùng thấy còn 1 vé nên cùng bán. Bọc trong transaction là chưa đủ, vì SELECT thường không khóa. Em ưu tiên gộp điều kiện vào câu UPDATE và kiểm tra số dòng. Cần đọc rồi mới quyết định thì em dùng SELECT FOR UPDATE, sửa qua form thì dùng cột version, chống trùng thì dùng UNIQUE. Em luôn giữ transaction ngắn và có thử lại khi gặp deadlock."*

---

## 16. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước với hai cửa sổ MySQL. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Trước khi làm, hãy **chạy lại toàn bộ script ở [mục 1](#1-chuẩn-bị-dữ-liệu)**, vì các mục sau đã thêm ràng buộc và cột mới.

### 16.1. Dễ: Gọi tên lỗi

Mỗi đoạn dưới đây dính kiểu race nào trong năm kiểu? Đoạn nào an toàn?

```sql
-- 1. Đăng ký tài khoản
SELECT COUNT(*) FROM users WHERE name = 'Mai';          -- ra 0 thì chạy tiếp
INSERT INTO users (id, name) VALUES (4, 'Mai');

-- 2. Thích một bài viết
UPDATE posts SET likes = likes + 1 WHERE id = 7;

-- 3. Rút tiền
SELECT balance FROM wallets WHERE user_id = 1;          -- ra 500, rút 200
UPDATE wallets SET balance = 300 WHERE user_id = 1;

-- 4. Duyệt đơn xin nghỉ
UPDATE leave_requests SET status = 'APPROVED' WHERE id = 5;
```

<details>
<summary><b>Gợi ý</b></summary>

Tìm câu `SELECT` đứng trước câu ghi. Với đoạn 4, hỏi: nếu cùng lúc đó người khác bấm "Từ chối" thì sao?

</details>

<details>
<summary><b>Lời giải</b></summary>

| Đoạn | Kiểu lỗi | Cách sửa |
| :---: | :--- | :--- |
| 1 | Tạo trùng | `UNIQUE` trên cột tên đăng nhập |
| 2 | **An toàn** | Một câu, cộng trực tiếp |
| 3 | Mất cập nhật | `SET balance = balance - 200 ... AND balance >= 200` |
| 4 | Đổi trạng thái đè nhau | Thêm `AND status = 'PENDING'` |

</details>

### 16.2. Vừa: Mã giảm giá có số lượng

Mã `SALE50` chỉ còn **1** lượt, và mỗi khách chỉ được dùng một lần. Tạo bảng `vouchers (code, remaining)`, rồi viết transaction nhận mã sao cho cả hai luật đều giữ được khi An và Bình cùng bấm. Thử bằng hai session.

<details>
<summary><b>Gợi ý</b></summary>

Hai luật, hai cách chặn: "mỗi khách một lần" là chuyện trùng lặp, "còn 1 lượt" là chuyện trừ kho. Đặt câu nào trước để người hết lượt dừng lại sớm, chưa kịp ghi gì?

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
CREATE TABLE vouchers (code VARCHAR(20) PRIMARY KEY, remaining INT NOT NULL);
INSERT INTO vouchers VALUES ('SALE50', 1);

ALTER TABLE voucher_claims ADD CONSTRAINT uk_claims UNIQUE (user_id, code);
```

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `UPDATE vouchers SET remaining = remaining - 1`<br>`WHERE code = 'SALE50' AND remaining > 0;`<br>→ 1 row |  |
| 3 |  | `UPDATE vouchers SET remaining = remaining - 1`<br>`WHERE code = 'SALE50' AND remaining > 0;`<br>→ **chờ...** |
| 4 | `INSERT INTO voucher_claims (user_id, code)`<br>`VALUES (1, 'SALE50');`<br>→ 1 row |  |
| 5 | `COMMIT;` | → hết chờ: 0 rows |
| 6 |  | `ROLLBACK;` |
| 7 | `SELECT user_id FROM voucher_claims`<br>`WHERE code = 'SALE50';`<br>→ 1 |  |

Bình nhận 0 rows nên dừng lại, chưa ghi gì vào `voucher_claims`.

Còn nếu An bấm hai lần khi mã vẫn còn lượt? Lần hai trừ được lượt, nhưng `INSERT` gặp lỗi 1062. Lúc này phải `ROLLBACK` để **trả lại lượt vừa trừ**. Đó là lý do hai câu phải nằm trong cùng một transaction.

</details>

### 16.3. Khó: Chọn ghế

Rạp có bảng `seats (id, label, user_id)`, `user_id` là `NULL` khi ghế còn trống. Làm hai chức năng:

1. Khách **tự chọn** ghế A1. Hai người cùng chọn A1 thì chỉ một người được.
2. Khách bấm "**ghế nào cũng được**". Nhiều người bấm cùng lúc thì mỗi người một ghế khác nhau, và không ai phải chờ ai.

<details>
<summary><b>Gợi ý</b></summary>

Câu 1 giống đổi trạng thái: chỉ lấy ghế khi nó **đang trống**. Câu 2: cần tìm một ghế mà chưa ai giữ, xem lại [mục 5.4](#54-không-muốn-chờ-nowait-và-skip-locked).

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
CREATE TABLE seats (id INT PRIMARY KEY, label VARCHAR(5) NOT NULL, user_id INT);
INSERT INTO seats VALUES (1, 'A1', NULL), (2, 'A2', NULL), (3, 'A3', NULL);
```

**Câu 1:** một câu `UPDATE`, điều kiện là ghế còn trống:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `UPDATE seats SET user_id = 1`<br>`WHERE label = 'A1' AND user_id IS NULL;`<br>→ 1 row |  |
| 2 |  | `UPDATE seats SET user_id = 2`<br>`WHERE label = 'A1' AND user_id IS NULL;`<br>→ 0 rows |

**Câu 2:** tìm ghế trống, bỏ qua ghế đang có người giữ:

| Bước | Session A | Session B |
| :---: | :--- | :--- |
| 1 | `START TRANSACTION;` | `START TRANSACTION;` |
| 2 | `SELECT id, label FROM seats`<br>`WHERE user_id IS NULL ORDER BY id`<br>`LIMIT 1 FOR UPDATE SKIP LOCKED;`<br>→ (1, A1) |  |
| 3 |  | `SELECT id, label FROM seats`<br>`WHERE user_id IS NULL ORDER BY id`<br>`LIMIT 1 FOR UPDATE SKIP LOCKED;`<br>→ (2, A2) |
| 4 | `UPDATE seats SET user_id = 1 WHERE id = 1;`<br>→ 1 row |  |
| 5 |  | `UPDATE seats SET user_id = 2 WHERE id = 2;`<br>→ 1 row |
| 6 | `COMMIT;` | `COMMIT;` |

Nếu dùng `FOR UPDATE` thường, B sẽ đứng chờ ghế A1, rồi mới biết ghế đó đã mất. Với 1.000 người thì họ xếp thành một hàng dài trước **một** ghế, trong khi còn hàng trăm ghế trống.

</details>

---

## 17. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Race condition trong database là gì?</summary>

Là khi nhiều session cùng đọc rồi ghi một dữ liệu, kết quả phụ thuộc vào thứ tự chạy tình cờ, và có thứ tự cho ra kết quả sai.

</details>

<details>
<summary><b>Câu 2:</b> Khe hở trong race condition nằm ở đâu?</summary>

Ở khoảng giữa lúc đọc dữ liệu và lúc ghi dựa trên dữ liệu đó. Trong khoảng này người khác có thể đã đổi dữ liệu.

</details>

<details>
<summary><b>Câu 3:</b> Đã bọc trong transaction, vì sao vẫn có thể bán lố?</summary>

Transaction chỉ bảo đảm lưu hết hoặc bỏ hết. Câu `SELECT` thường không khóa gì, nên hai người vẫn cùng đọc thấy còn vé.

</details>

<details>
<summary><b>Câu 4:</b> Kể năm kiểu race condition hay gặp.</summary>

Mất cập nhật, bán lố, tạo trùng, vượt giới hạn trên nhiều dòng, và đổi trạng thái đè nhau.

</details>

<details>
<summary><b>Câu 5:</b> Dấu hiệu nào trong code cho thấy có thể có race?</summary>

Một câu `SELECT`, rồi một quyết định dựa trên kết quả đó, rồi một câu `UPDATE` hoặc `INSERT`.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao không nên chỉ khóa trong code của ứng dụng?</summary>

Khóa đó nằm trong bộ nhớ của một chương trình. Chạy nhiều bản trên nhiều máy thì mỗi bản một khóa riêng, không chặn được nhau.

</details>

### UPDATE có điều kiện

<details>
<summary><b>Câu 7:</b> Viết câu lệnh trừ một vé mà không bán lố.</summary>

`UPDATE ticket_types SET stock = stock - 1 WHERE id = 2 AND stock > 0`, rồi kiểm tra số dòng.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao câu lệnh đó an toàn khi hai người cùng chạy?</summary>

`UPDATE` khóa dòng nó sửa. Người sau phải chờ, rồi điều kiện `stock > 0` được kiểm tra lại trên số mới nhất.

</details>

<details>
<summary><b>Câu 9:</b> Câu <code>UPDATE</code> trả về 0 rows nghĩa là gì, và phải làm gì?</summary>

Không dòng nào khớp điều kiện, tức là hết vé hoặc có người nhanh hơn. Ứng dụng phải `ROLLBACK` và không tạo đơn.

</details>

<details>
<summary><b>Câu 10:</b> <code>SET stock = 99</code> và <code>SET stock = stock - 1</code> khác nhau thế nào khi có nhiều người?</summary>

Cách đầu ghi đè một số tính từ dữ liệu cũ nên làm mất cập nhật của người khác. Cách sau để database tính trên số mới nhất.

</details>

<details>
<summary><b>Câu 11:</b> Làm sao để đơn đã trả tiền không bị chương trình dọn dẹp hủy mất?</summary>

Ghi trạng thái cũ vào điều kiện: `UPDATE orders SET status = 'CANCELLED' WHERE id = 101 AND status = 'HELD'`.

</details>

<details>
<summary><b>Câu 12:</b> <code>stock = stock - 1</code> mà không có <code>AND stock &gt; 0</code> còn lỗi gì?</summary>

Hết mất cập nhật nhưng vẫn bán lố, kho có thể xuống âm. Thêm điều kiện đó rồi thì nhìn số dòng bị ảnh hưởng: 1 là mua được, 0 là đã hết hàng.

</details>

### FOR UPDATE

<details>
<summary><b>Câu 13:</b> <code>SELECT ... FOR UPDATE</code> làm gì?</summary>

Đọc bản mới nhất và khóa các dòng đọc được. Người khác muốn sửa, hoặc cũng đọc bằng `FOR UPDATE`, phải chờ tới khi mình `COMMIT` hoặc `ROLLBACK`.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao <code>FOR UPDATE</code> phải nằm trong transaction?</summary>

Khi `autocommit` đang bật, câu lệnh đứng riêng là một transaction trọn vẹn, nên khóa được nhả ngay khi câu đó chạy xong.

</details>

<details>
<summary><b>Câu 15:</b> Trong cùng transaction, vì sao <code>SELECT</code> thường ra 1 mà <code>SELECT ... FOR UPDATE</code> ra 0?</summary>

Ở mức `REPEATABLE READ`, `SELECT` thường nhìn vào bản chụp lúc đọc lần đầu, còn `FOR UPDATE` đọc bản mới nhất đã commit.

</details>

<details>
<summary><b>Câu 16:</b> Mỗi khách tối đa 2 vé thì khóa dòng nào?</summary>

Khóa dòng của khách trong bảng `users` làm dòng đại diện, rồi mới đếm và thêm đơn. Hai đơn mới là hai dòng khác nhau nên không khóa trực tiếp được.

</details>

<details>
<summary><b>Câu 17:</b> <code>NOWAIT</code> và <code>SKIP LOCKED</code> khác nhau thế nào?</summary>

Gặp dòng đang bị khóa, `NOWAIT` báo lỗi ngay, còn `SKIP LOCKED` bỏ qua dòng đó và lấy dòng khác.

</details>

<details>
<summary><b>Câu 18:</b> Cho một ví dụ nên dùng <code>SKIP LOCKED</code>.</summary>

Nhiều chương trình chia nhau gửi email, hoặc khách bấm chọn ghế bất kỳ: mỗi bên lấy dòng chưa ai giữ, không phải chờ.

</details>

### Version, ràng buộc và isolation

<details>
<summary><b>Câu 19:</b> Optimistic lock bằng cột <code>version</code> hoạt động thế nào?</summary>

Lúc đọc thì nhớ `version`, lúc ghi thì thêm `AND version = số đã nhớ` và tăng `version`. Nhận 0 rows nghĩa là đã có người sửa trước.

</details>

<details>
<summary><b>Câu 20:</b> Khi nào chọn <code>version</code> thay cho <code>FOR UPDATE</code>?</summary>

Khi ít đụng nhau, hoặc đọc và ghi cách nhau lâu như mở form rồi mới bấm Lưu, vì không thể giữ khóa suốt thời gian đó.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao <code>version</code> chậm khi 1.000 người tranh một dòng?</summary>

Gần như ai cũng thua ở mỗi lượt và phải đọc lại, làm lại từ đầu nhiều lần.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao nên dùng <code>UNIQUE</code> thay vì <code>SELECT</code> kiểm tra trước khi <code>INSERT</code>?</summary>

Hai người cùng `SELECT` đều thấy chưa có. `UNIQUE` được kiểm tra ngay lúc ghi nên chỉ một người thành công, người kia nhận lỗi 1062.

</details>

<details>
<summary><b>Câu 23:</b> <code>CHECK (stock &gt;= 0)</code> có đủ để chống bán lố không?</summary>

Không. Nó bắt được khi số xuống âm, nhưng không bắt được khi code ghi thẳng `stock = 0`. Nên coi là lưới an toàn.

</details>

<details>
<summary><b>Câu 24:</b> <code>SERIALIZABLE</code> chống race ra sao, và cái giá là gì?</summary>

Mọi `SELECT` trong transaction đều khóa dữ liệu nó đọc. Đổi lại hay gặp deadlock, nên bắt buộc phải thử lại, và chậm hơn khi đông.

</details>

### Vận hành và thiết kế

<details>
<summary><b>Câu 25:</b> Deadlock là gì, giảm bằng cách nào?</summary>

Hai transaction giữ khóa mà bên kia cần nên chờ nhau mãi. Khóa các dòng theo cùng một thứ tự, giữ transaction ngắn.

</details>

<details>
<summary><b>Câu 26:</b> Gặp lỗi 1213 thì ứng dụng nên làm gì?</summary>

Chạy lại toàn bộ transaction từ đầu, giới hạn vài lần. MySQL đã hoàn tác hết phần vừa làm.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao không gọi API thanh toán khi transaction đang mở?</summary>

API có thể mất vài giây, trong lúc đó khóa vẫn bị giữ và mọi người khác phải chờ.

</details>

<details>
<summary><b>Câu 28:</b> Trong thiết kế bán vé, vì sao trừ vé trước rồi mới thêm đơn?</summary>

Phần lớn người bấm là người hết vé. Trừ vé trước thì họ dừng ngay khi nhận 0 rows, không phải thêm đơn rồi hủy.

</details>

<details>
<summary><b>Câu 29:</b> Làm sao dựng lại race condition mà không cần viết chương trình?</summary>

Mở hai session và chạy từng bước xen kẽ, hoặc dùng `mysqlslap` cho nhiều kết nối cùng gọi một stored procedure.

</details>

<details>
<summary><b>Câu 30:</b> Đối soát là gì, giúp gì cho race condition?</summary>

Là câu truy vấn định kỳ so vé còn lại cộng vé đã giao với số vé phát hành. Lệch là biết có lỗi để sửa sớm.

</details>

---

| [« Phần Database: MongoDB](../database/nosql/03-mongodb.md) | [Về đầu trang](#bài-1-tranh-chấp-dữ-liệu-trong-database-race-condition) | [Bài 2: Caching »](./02-caching.md) |
| :--- | :---: | ---: |
