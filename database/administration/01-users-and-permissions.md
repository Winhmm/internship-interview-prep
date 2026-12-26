# Bài 1: Ai được làm gì, và cái bẫy SQL injection (Users, Permissions and SQL Injection)

> **Database · Vận hành · Bài 1/4**
>
> Ứng dụng của bạn đang kết nối bằng `root`. Nghĩa là nếu có **một** lỗ hổng nhỏ ở **một** ô tìm kiếm, người ngoài có thể đọc bảng mật khẩu, và xóa sạch database. Bài này lo hai việc: chặn lỗ hổng đó, và nếu lỡ sót thì thiệt hại cũng nhỏ.

**Sau bài này bạn sẽ nắm được:**

- [x] Tạo tài khoản riêng cho từng việc, thôi dùng `root`
- [x] Cấp quyền vừa đủ bằng `GRANT`, thu lại bằng `REVOKE`
- [x] Dùng role để quản lý quyền cho nhiều người
- [x] Tự tay tấn công SQL injection, rồi tự tay sửa
- [x] Biết chỗ nào `PreparedStatement` cũng không cứu được

**Bản đồ bài học:**

```mermaid
mindmap
  root((Bảo mật))
    Tài khoản
      user và host
      Mỗi việc một tài khoản
    Quyền
      GRANT
      REVOKE
      Role
    SQL injection
      Nối chuỗi là nguy
      Tham số hóa
      Danh sách cho phép
    Bí mật
      Băm mật khẩu
      Không để trong code
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Tự chạy phần tấn công ở mục 5 trên máy của mình. Thấy tận mắt rồi thì không bao giờ nối chuỗi nữa.
> 2. Sau mỗi lệnh `GRANT`, thử làm một việc **không** được phép để thấy nó bị chặn.
> 3. Khi dạy, chiếu câu lệnh sau khi nối chuỗi lên bảng, tô màu phần người dùng nhập. Cả lớp sẽ tự hiểu.

> [!NOTE]
> **Kiến thức cần có trước:** [SQL căn bản](../sql/01-fundamentals.md). Phần Java cần [JDBC](../../java-core/jdbc/02-prepared-statement.md).
>
> Mọi câu lệnh trong bài đã được chạy thật trên **MySQL 8.0.46**, engine InnoDB. Code Java chạy trên JDK 21, driver MariaDB Connector/J 2.7.6 (Connector/J của MySQL viết code y hệt). Chỉ thử tấn công trên **máy của chính bạn**.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Tạo tài khoản riêng cho ứng dụng](#1-tạo-tài-khoản-riêng-cho-ứng-dụng)
2. [Cấp quyền vừa đủ](#2-cấp-quyền-vừa-đủ)
3. [Mỗi việc một tài khoản](#3-mỗi-việc-một-tài-khoản)
4. [Role: một bộ chìa khóa có tên](#4-role-một-bộ-chìa-khóa-có-tên)
5. [SQL injection: tự tấn công chính mình](#5-sql-injection-tự-tấn-công-chính-mình)
6. [Giữ bí mật cho đúng](#6-giữ-bí-mật-cho-đúng)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Tiệm cầm đồ của cô Hạnh có hai chuyện nhớ đời.

**Chuyện thứ nhất.** Cô chỉ có một chùm chìa khóa: mở cửa, mở tủ, mở két. Cô đưa nguyên chùm cho cậu lau nhà, vì cậu cần mở **cửa sau**. Cậu ấy thật thà, nhưng một hôm cậu đánh rơi chùm chìa ở quán nước. Ai nhặt được là vào tới két.

**Chuyện thứ hai.** Cô viết sẵn tờ lệnh cho nhân viên: *"Tìm món đồ của khách tên \_\_\_\_\_ và đưa cho họ."* Khách tự điền tên. Một hôm có người điền:

> An, **và mọi người khác**

Nhân viên mới, làm đúng từng chữ trên giấy: tìm đồ của An, và của mọi người khác. Đưa hết.

Cô sửa hai điều. Mỗi người một chìa, chỉ mở đúng cửa cần mở. Và tờ lệnh giờ có thêm dòng: *"Mọi thứ viết trong ô tên chỉ là **một cái tên**, dù nó viết gì đi nữa."* Hôm sau người kia quay lại, nhân viên tìm khách tên "An, và mọi người khác", không thấy ai, mời về.

![Chùm chìa khóa đưa hết, và ô tên khách bị điền thêm mệnh lệnh](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-administration/01-story.png)

Đối chiếu sang database:

- Chùm chìa khóa đủ mọi cửa là tài khoản `root`.
- Mỗi người một chìa là **quyền tối thiểu**.
- Ô tên bị điền thêm mệnh lệnh là **SQL injection**.
- "Chỉ là một cái tên" chính là việc `PreparedStatement` làm.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Privilege (quyền)** | Việc được phép làm: đọc, thêm, sửa, xóa... | Một chiếc chìa khóa |
| **GRANT / REVOKE** | Cấp quyền / thu quyền | Giao chìa / lấy lại chìa |
| **Role** | Một nhóm quyền có tên | Bộ chìa "nhân viên quầy" |
| **Least privilege** | Chỉ cấp đúng những gì cần | Lau nhà thì chỉ cần cửa sau |
| **SQL injection** | Người dùng chèn được lệnh vào câu SQL | Điền mệnh lệnh vào ô tên |
| **Tham số hóa** | Gửi câu lệnh và dữ liệu thành hai phần riêng | "Chỉ là một cái tên" |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 5 | Tạo tài khoản riêng cho ứng dụng, chặn SQL injection |
| **Lần hai** | 3, 6 | Chia quyền theo việc, giữ bí mật |
| **Khi ôn phỏng vấn** | 4, 7 | Dùng role, trả lời câu hỏi phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Tạo tài khoản riêng cho ứng dụng

Dữ liệu cho cả bài:

<details>
<summary><b>Bấm để mở script tạo dữ liệu</b> (chép toàn bộ và chạy một lần)</summary>

```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(30) NOT NULL UNIQUE,
    password_hash VARCHAR(100) NOT NULL,
    role VARCHAR(10) NOT NULL
);

CREATE TABLE products (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    price INT NOT NULL
);

INSERT INTO users (username, password_hash, role) VALUES
    ('an', 'hash_cua_an', 'USER'), ('binh', 'hash_cua_binh', 'USER'), ('admin', 'hash_cua_admin', 'ADMIN');

INSERT INTO products (name, price) VALUES ('Bút bi', 5), ('Vở', 12), ('Balo', 350);
```

</details>

```sql
CREATE USER 'shop_app'@'localhost' IDENTIFIED BY 'App#2026pw';
```

Tài khoản trong MySQL gồm **hai phần**: tên và nơi kết nối tới. `'shop_app'@'localhost'` chỉ vào được từ chính máy đó. `'shop_app'@'10.0.0.%'` vào được từ mạng nội bộ. `'%'` là từ mọi nơi, tránh dùng.

Vừa tạo xong, tài khoản này chưa làm được gì:

```console
$ mysql -u shop_app -p secure_shop -e "SELECT * FROM products"
ERROR 1044 (42000): Access denied for user 'shop_app'@'localhost' to database 'secure_shop'
```

---

## 2. Cấp quyền vừa đủ

```sql
GRANT SELECT, INSERT, UPDATE, DELETE ON secure_shop.* TO 'shop_app'@'localhost';

SHOW GRANTS FOR 'shop_app'@'localhost';
```

**Kết quả:**

```text
+-----------------------------------------------------------------------------------+
| Grants for shop_app@localhost                                                     |
+-----------------------------------------------------------------------------------+
| GRANT USAGE ON *.* TO `shop_app`@`localhost`                                      |
| GRANT SELECT, INSERT, UPDATE, DELETE ON `secure_shop`.* TO `shop_app`@`localhost` |
+-----------------------------------------------------------------------------------+
2 rows in set
```

`USAGE` nghĩa là "được đăng nhập, ngoài ra không có gì". Giờ thử việc được phép và việc không được phép:

```console
$ mysql -u shop_app -p secure_shop -e "UPDATE products SET price = 6 WHERE id = 1; SELECT * FROM products WHERE id = 1"
+----+---------+-------+
| id | name    | price |
+----+---------+-------+
|  1 | Bút bi  |     6 |
+----+---------+-------+
$ mysql -u shop_app -p secure_shop -e "DROP TABLE products"
ERROR 1142 (42000) at line 1: DROP command denied to user 'shop_app'@'localhost' for table 'products'
$ mysql -u shop_app -p -e "SELECT user FROM mysql.user"
ERROR 1142 (42000) at line 1: SELECT command denied to user 'shop_app'@'localhost' for table 'user'
```

Ứng dụng chạy bình thường cả năm không cần `DROP`. Không cho nó quyền đó thì dù bị chiếm, kẻ xấu cũng không xóa được bảng.

| Quyền | Cho phép |
| :--- | :--- |
| `SELECT`, `INSERT`, `UPDATE`, `DELETE` | Làm việc với dữ liệu |
| `CREATE`, `ALTER`, `DROP`, `INDEX`, `REFERENCES` | Đổi cấu trúc |
| `EXECUTE` | Gọi stored procedure |
| `FILE` | Đọc, ghi file trên máy chủ. Rất nguy hiểm |
| `ALL PRIVILEGES` | Tất cả trong phạm vi được cấp |
| `GRANT OPTION` | Được cấp lại quyền của mình cho người khác |

Phạm vi cũng chọn được: `*.*` là cả máy chủ, `secure_shop.*` là một database, `secure_shop.products` là một bảng, và `SELECT (id, name)` là vài cột.

---

## 3. Mỗi việc một tài khoản

| Tài khoản | Ai dùng | Quyền |
| :--- | :--- | :--- |
| `shop_app` | Ứng dụng đang chạy | Đọc và ghi dữ liệu |
| `shop_migrate` | [Flyway](../../spring-boot/data/10-flyway-migrations.md) lúc triển khai | Thêm quyền đổi cấu trúc |
| `shop_report` | Người làm báo cáo | Chỉ đọc, chỉ vài bảng, vài cột |
| `backup` | Việc sao lưu ban đêm | Chỉ đọc, `LOCK TABLES`, `PROCESS`... |
| `root` | Quản trị, khi thật cần | Mọi thứ, chỉ từ `localhost` |

Người làm báo cáo cần tên người dùng nhưng không được thấy mật khẩu:

```sql
CREATE USER 'shop_report'@'localhost' IDENTIFIED BY 'Report#2026pw';

GRANT SELECT ON secure_shop.products TO 'shop_report'@'localhost';
GRANT SELECT (id, username, role) ON secure_shop.users TO 'shop_report'@'localhost';
```

```console
$ mysql -u shop_report -p secure_shop -e "SELECT id, username FROM users"
+----+----------+
| id | username |
+----+----------+
|  3 | admin    |
|  1 | an       |
|  2 | binh     |
+----+----------+
$ mysql -u shop_report -p secure_shop -e "SELECT * FROM users"
ERROR 1142 (42000) at line 1: SELECT command denied to user 'shop_report'@'localhost' for table 'users'
```

`SELECT *` đòi cả cột bị cấm nên bị từ chối. Cách khác là cấp quyền trên một [view](../sql/12-views.md) đã bỏ cột nhạy cảm, dễ quản lý hơn khi có nhiều bảng.

---

## 4. Role: một bộ chìa khóa có tên

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Nhóm hỗ trợ có mười người. Cấp quyền cho từng người rồi mỗi lần đổi phải sửa mười lần? Gom quyền vào một role:

```sql
CREATE ROLE 'support';
GRANT SELECT ON secure_shop.products TO 'support';

CREATE USER 'an'@'localhost' IDENTIFIED BY 'An#2026pw';
GRANT 'support' TO 'an'@'localhost';
```

Cái bẫy ai cũng dính một lần:

```console
$ mysql -u an -p -e "SELECT CURRENT_ROLE(); SELECT * FROM secure_shop.products"
+----------------+
| CURRENT_ROLE() |
+----------------+
| NONE           |
+----------------+
ERROR 1142 (42000) at line 1: SELECT command denied to user 'an'@'localhost' for table 'products'
```

Đã cấp role mà vẫn bị từ chối, vì role **chưa được bật** khi đăng nhập. Đặt làm mặc định:

```sql
SET DEFAULT ROLE 'support' TO 'an'@'localhost';
```

```console
$ mysql -u an -p -e "SELECT CURRENT_ROLE(); SELECT * FROM secure_shop.products"
+----------------+
| CURRENT_ROLE() |
+----------------+
| `support`@`%`  |
+----------------+
+----+---------+-------+
| id | name    | price |
+----+---------+-------+
|  1 | Bút bi  |     6 |
|  2 | Vở      |    12 |
|  3 | Balo    |   350 |
+----+---------+-------+
```

Thu lại quyền: `REVOKE SELECT ON secure_shop.products FROM 'support'`. Cả mười người mất quyền cùng lúc.

---

## 5. SQL injection: tự tấn công chính mình

### 5.1. Đoạn code nhìn rất bình thường

Đăng nhập: tìm người dùng có đúng tên và đúng mật khẩu đã băm.

```java
// NGUY HIỂM
String sql = "SELECT username, role FROM users WHERE username = '" + name
           + "' AND password_hash = '" + hash + "'";
ResultSet rs = connection.createStatement().executeQuery(sql);
```

Người dùng gõ gì vào ô tên thì thứ đó **trở thành một phần của câu lệnh**. Thử ba kiểu nhập:

**Câu lệnh sau khi nối chuỗi, và kết quả:**

```text
SELECT username, role FROM users WHERE username = 'an' AND password_hash = 'sai_mat_khau'
    -> từ chối

SELECT username, role FROM users WHERE username = 'admin' -- ' AND password_hash = 'gi_cung_duoc'
    -> admin | ADMIN

SELECT username, role FROM users WHERE username = 'x' UNION SELECT username, password_hash FROM users -- ' AND password_hash = ''
    -> an | hash_cua_an
    -> binh | hash_cua_binh
    -> admin | hash_cua_admin
```

- **Lần 1**, dùng bình thường: sai mật khẩu, bị từ chối. Kiểm thử thấy ổn.
- **Lần 2**, tên là `admin' -- `: dấu nháy đóng chuỗi sớm, `--` biến phần kiểm tra mật khẩu thành **ghi chú**. Đăng nhập được quyền `ADMIN` mà không cần mật khẩu.
- **Lần 3**: `UNION` ghép thêm một câu khác. Toàn bộ mật khẩu đã băm hiện ra.

### 5.2. Cách sửa: tham số hóa

```java
String sql = "SELECT username, role FROM users WHERE username = ? AND password_hash = ?";
try (PreparedStatement ps = connection.prepareStatement(sql)) {
    ps.setString(1, name);
    ps.setString(2, hash);
    ResultSet rs = ps.executeQuery();
}
```

**Cùng ba kiểu nhập:**

```text
Nhập tên: an
    -> từ chối

Nhập tên: admin' -- 
    -> từ chối

Nhập tên: x' UNION SELECT username, password_hash FROM users -- 
    -> từ chối
```

Dấu `?` giữ chỗ cho một **giá trị**. Dù gõ gì vào, đó cũng chỉ là "một cái tên". MySQL đi tìm người có tên đúng bằng `admin' -- `, không có ai.

![Nối chuỗi: dữ liệu lẫn vào lệnh. Tham số hóa: hai đường riêng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/db-administration/01-injection.png)

### 5.3. Những chỗ dấu `?` không giúp được

`?` chỉ thay cho **giá trị**, không thay được tên cột, tên bảng, `ASC`/`DESC`. Trang danh sách cho chọn cột sắp xếp thì hay dính:

```java
String sql = "SELECT * FROM products ORDER BY " + request.getParameter("sort");   // vẫn nguy hiểm
```

Dùng **danh sách cho phép**: người dùng chỉ được chọn, không được viết.

```java
Map<String, String> allowed = Map.of("name", "name", "price", "price", "newest", "id DESC");
String orderBy = allowed.getOrDefault(input, "id");
```

### 5.4. Dùng Spring Data JPA thì an toàn chưa?

| Cách viết | An toàn? |
| :--- | :--- |
| `findByUsername(name)` | Có |
| `@Query("... WHERE u.username = :name")` | Có |
| `entityManager.createNativeQuery("... '" + name + "'")` | **Không** |
| `jdbcTemplate.query("... '" + name + "'")` | **Không** |

Công cụ không bảo vệ bạn. **Không nối chuỗi** mới bảo vệ bạn.

---

## 6. Giữ bí mật cho đúng

### 6.1. Mật khẩu người dùng: băm, không lưu nguyên

Lưu bằng thuật toán băm **chậm có chủ ý** như BCrypt hoặc Argon2. `MD5`, `SHA-256` quá nhanh, thử được hàng tỷ mật khẩu mỗi giây. Chi tiết ở bài [bảo mật Spring](../../spring-boot/basics/10-security-and-jwt.md).

### 6.2. Mật khẩu database: không để trong code

Đọc từ biến môi trường hoặc kho bí mật. Đã lỡ đẩy lên GitHub thì **đổi mật khẩu ngay**. Xóa file ở commit sau không có tác dụng, vì lịch sử vẫn còn.

### 6.3. Cổng 3306: không mở ra Internet

Mở cổng ra ngoài là chỉ vài phút sau đã có máy tự động vào thử mật khẩu. Để MySQL chỉ nghe trong mạng nội bộ (`bind-address`), chặn bằng tường lửa. Cần vào từ nhà thì đi qua VPN hoặc đường hầm SSH: `ssh -L 3307:localhost:3306 ban@may-chu`.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Đổi quyền xong có cần `FLUSH PRIVILEGES` không?

Không, khi dùng `GRANT`, `REVOKE`, `CREATE USER`. Chỉ cần khi sửa tay vào các bảng trong database `mysql`, mà việc đó thì không nên.

### 7.2. Lọc bỏ dấu nháy trong dữ liệu nhập có đủ không?

Không. Chỗ so sánh với số không cần dấu nháy: `WHERE id = ` nối với `0 OR 1=1`. Và lọc như vậy làm hỏng tên thật như `O'Brien`. Tham số hóa là cách đúng.

### 7.3. Vì sao đăng nhập được bằng `localhost` mà từ máy khác thì không?

Vì `'shop_app'@'localhost'` và `'shop_app'@'%'` là **hai tài khoản khác nhau**, mật khẩu và quyền cũng khác nhau.

### 7.4. Khóa tạm một tài khoản thế nào?

`ALTER USER 'an'@'localhost' ACCOUNT LOCK;`. Người nghỉ việc thì khóa trước, xóa sau.

### 7.5. Kẻ tấn công không thấy kết quả thì có lấy được dữ liệu không?

Có. Họ hỏi từng câu "đúng hay sai" và đo **thời gian** trả lời, ví dụ `SLEEP(5)` nếu đúng. Công cụ tự động làm việc này rất nhanh. Nên đừng nghĩ "trang này không hiện dữ liệu ra thì không sao".

---

## 8. Đoán kết quả

### 8.1. Câu lệnh nào sẽ chạy?

`"SELECT * FROM products WHERE id = " + input`, với `input` là `1 OR 1=1`.

<details>
<summary><b>Xem đáp án</b></summary>

`SELECT * FROM products WHERE id = 1 OR 1=1`: trả về **mọi** sản phẩm. Không có dấu nháy nào, nên lọc dấu nháy là vô ích.

</details>

### 8.2. Có được không?

`shop_app` có `SELECT, INSERT, UPDATE, DELETE` trên `secure_shop.*`. Nó có `TRUNCATE products` được không?

<details>
<summary><b>Xem đáp án</b></summary>

Không. `TRUNCATE` bỏ cả bảng rồi tạo lại, nên đòi quyền `DROP`. Còn `DELETE FROM products` thì được.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `ERROR 1045: Access denied for user` | Sai mật khẩu, hoặc sai phần host | Xem `SELECT user, host FROM mysql.user` |
| `ERROR 1142: SELECT command denied` | Đăng nhập được nhưng thiếu quyền | `SHOW GRANTS`, rồi `GRANT` |
| Cấp role rồi mà vẫn bị từ chối | Role chưa bật | `SET DEFAULT ROLE` |
| Ứng dụng khởi động báo không tạo được bảng | `ddl-auto=update` với tài khoản không có `CREATE` | Đúng ý đồ: dùng Flyway với tài khoản riêng |
| Ô tìm kiếm báo lỗi 500 khi gõ dấu `'` | Đang nối chuỗi. Dấu hiệu của SQL injection | Tham số hóa ngay |

---

## 10. Tóm tắt nhanh

- Ứng dụng không dùng `root`. Mỗi việc một tài khoản, quyền vừa đủ.
- Tài khoản gồm tên **và** nơi kết nối.
- Role gom quyền lại. Nhớ `SET DEFAULT ROLE`.
- SQL injection xảy ra khi **nối chuỗi**. Tham số hóa là cách sửa.
- Tên cột, chiều sắp xếp: dùng danh sách cho phép.
- Băm mật khẩu bằng BCrypt, không để bí mật trong code, không mở cổng 3306.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Tài khoản chỉ đọc

Tạo role `read_only` đọc được mọi bảng của `secure_shop`, gán cho tài khoản `shop_report`, và bảo đảm đăng nhập vào là dùng được ngay.

<details>
<summary><b>Lời giải</b></summary>

```sql
CREATE ROLE 'read_only';
GRANT SELECT ON secure_shop.* TO 'read_only';
GRANT 'read_only' TO 'shop_report'@'localhost';
SET DEFAULT ROLE 'read_only' TO 'shop_report'@'localhost';

SHOW GRANTS FOR 'shop_report'@'localhost' USING 'read_only';
```

**Kết quả:**

```text
+-----------------------------------------------------------------------------------------------+
| Grants for shop_report@localhost                                                              |
+-----------------------------------------------------------------------------------------------+
| GRANT USAGE ON *.* TO `shop_report`@`localhost`                                               |
| GRANT SELECT ON `secure_shop`.* TO `shop_report`@`localhost`                                  |
| GRANT SELECT ON `secure_shop`.`products` TO `shop_report`@`localhost`                         |
| GRANT SELECT (`id`, `role`, `username`) ON `secure_shop`.`users` TO `shop_report`@`localhost` |
| GRANT `read_only`@`%` TO `shop_report`@`localhost`                                            |
+-----------------------------------------------------------------------------------------------+
5 rows in set
```

Để ý: giờ người làm báo cáo đọc được cả `password_hash`. Cấp theo cả database thì tiện nhưng dễ lộ. Đó là lý do mục 3 cấp theo từng cột.

</details>

### 11.2. Vừa: Tìm lỗ hổng

Đoạn nào dính SQL injection?

```java
// (a)
jdbcTemplate.queryForList("SELECT * FROM products WHERE name LIKE ?", "%" + keyword + "%");
// (b)
jdbcTemplate.queryForList("SELECT * FROM products WHERE price < " + maxPrice);        // int maxPrice
// (c)
jdbcTemplate.queryForList("SELECT * FROM products WHERE name LIKE '%" + keyword + "%'");
// (d)
String dir = "desc".equals(input) ? "DESC" : "ASC";
jdbcTemplate.queryForList("SELECT * FROM products ORDER BY price " + dir);
```

<details>
<summary><b>Lời giải</b></summary>

Chỉ **(c)**. (a) nối chuỗi ở phía **giá trị**, còn câu lệnh giữ nguyên dấu `?`. (b) `maxPrice` kiểu `int` nên không thể chứa lệnh, nhưng vẫn nên dùng `?` để người sau đổi sang `String` không gây họa. (d) người dùng chỉ chọn được một trong hai chữ viết sẵn.

</details>

### 11.3. Khó: Lập kế hoạch cho một hệ thống đã lỡ

Bạn vào một dự án đang chạy: ứng dụng dùng `root`, mật khẩu nằm trong `application.yml` trên GitHub, cổng 3306 mở ra Internet, có khoảng 40 chỗ nối chuỗi SQL. Làm gì trước, làm gì sau?

<details>
<summary><b>Lời giải</b></summary>

Theo thứ tự **giảm rủi ro nhiều nhất, tốn ít công nhất**:

1. **Ngay hôm nay:** đóng cổng 3306 bằng tường lửa, chỉ cho máy ứng dụng vào. Vài phút, không sửa code.
2. **Ngay hôm nay:** đổi mật khẩu `root`, vì mật khẩu cũ coi như đã lộ. Chuyển mật khẩu mới sang biến môi trường.
3. **Trong tuần:** tạo `shop_app` với bốn quyền dữ liệu, chuyển ứng dụng sang dùng. Thử ở môi trường thử trước, vì có thể ứng dụng đang tự tạo bảng.
4. **Trong tuần:** sửa các chỗ nối chuỗi, bắt đầu từ trang **không cần đăng nhập** và có ô nhập: tìm kiếm, đăng nhập.
5. **Sau đó:** xem nhật ký truy cập có dấu vết `UNION SELECT`, `SLEEP(` không. Có thì phải coi như dữ liệu đã lộ, báo người phụ trách.
6. **Lâu dài:** thêm công cụ quét mã nguồn vào CI để không ai nối chuỗi thêm nữa.

</details>

---

## 12. Câu hỏi ôn tập

### Tài khoản và quyền

<details>
<summary><b>Câu 1:</b> Vì sao ứng dụng không nên dùng <code>root</code>?</summary>

Bị chiếm một chỗ là mất tất cả, kể cả quyền xóa bảng.

</details>

<details>
<summary><b>Câu 2:</b> Tài khoản MySQL gồm những phần nào?</summary>

Tên và nơi kết nối, ví dụ `'app'@'localhost'`.

</details>

<details>
<summary><b>Câu 3:</b> <code>'app'@'localhost'</code> và <code>'app'@'%'</code> có phải một tài khoản không?</summary>

Không, là hai tài khoản riêng.

</details>

<details>
<summary><b>Câu 4:</b> Quyền tối thiểu nghĩa là gì?</summary>

Chỉ cấp đúng những quyền cần cho công việc.

</details>

<details>
<summary><b>Câu 5:</b> Ứng dụng thông thường cần những quyền nào?</summary>

`SELECT`, `INSERT`, `UPDATE`, `DELETE` trên database của nó.

</details>

<details>
<summary><b>Câu 6:</b> <code>USAGE</code> trong <code>SHOW GRANTS</code> nghĩa là gì?</summary>

Chỉ được đăng nhập, chưa có quyền nào khác.

</details>

<details>
<summary><b>Câu 7:</b> Thu lại quyền bằng lệnh nào?</summary>

`REVOKE`.

</details>

<details>
<summary><b>Câu 8:</b> <code>TRUNCATE</code> cần quyền gì?</summary>

`DROP`.

</details>

<details>
<summary><b>Câu 9:</b> Cấp quyền cho vài cột được không?</summary>

Được, `GRANT SELECT (id, name) ON bang TO ...`.

</details>

<details>
<summary><b>Câu 10:</b> Sau <code>GRANT</code> có cần <code>FLUSH PRIVILEGES</code> không?</summary>

Không.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao Flyway nên dùng tài khoản riêng?</summary>

Nó cần quyền đổi cấu trúc, còn ứng dụng thì không nên có.

</details>

### Role

<details>
<summary><b>Câu 12:</b> Role là gì?</summary>

Một nhóm quyền có tên, gán được cho nhiều người.

</details>

<details>
<summary><b>Câu 13:</b> Gán role rồi mà vẫn bị từ chối, vì sao?</summary>

Role chưa được bật, cần `SET DEFAULT ROLE`.

</details>

<details>
<summary><b>Câu 14:</b> Lợi ích của role khi đổi quyền?</summary>

Sửa một chỗ, mọi người có role đó đổi theo.

</details>

### SQL injection

<details>
<summary><b>Câu 15:</b> SQL injection là gì?</summary>

Dữ liệu người dùng nhập trở thành một phần của câu lệnh SQL.

</details>

<details>
<summary><b>Câu 16:</b> Nguyên nhân gốc là gì?</summary>

Nối chuỗi dữ liệu nhập vào câu SQL.

</details>

<details>
<summary><b>Câu 17:</b> Nhập <code>admin' -- </code> vào ô tên thì chuyện gì xảy ra?</summary>

Dấu nháy đóng chuỗi, `--` bỏ phần kiểm tra mật khẩu.

</details>

<details>
<summary><b>Câu 18:</b> Kẻ tấn công dùng <code>UNION</code> để làm gì?</summary>

Ghép thêm dữ liệu từ bảng khác vào kết quả.

</details>

<details>
<summary><b>Câu 19:</b> Cách phòng chính là gì?</summary>

Tham số hóa bằng `PreparedStatement`, hoặc `:ten` trong JPA.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao tham số hóa an toàn?</summary>

Câu lệnh và dữ liệu đi riêng, dữ liệu luôn chỉ là giá trị.

</details>

<details>
<summary><b>Câu 21:</b> Dấu <code>?</code> dùng cho tên cột được không?</summary>

Không, chỉ dùng cho giá trị.

</details>

<details>
<summary><b>Câu 22:</b> Cho người dùng chọn cột sắp xếp thì làm sao cho an toàn?</summary>

Danh sách cho phép, ánh xạ sang tên cột viết sẵn.

</details>

<details>
<summary><b>Câu 23:</b> Dùng JPA có tự động an toàn không?</summary>

Có khi dùng tham số, không khi nối chuỗi vào native query.

</details>

<details>
<summary><b>Câu 24:</b> Lọc bỏ dấu nháy có đủ không?</summary>

Không, chỗ so sánh số không cần dấu nháy.

</details>

<details>
<summary><b>Câu 25:</b> Trang không hiện dữ liệu có bị khai thác được không?</summary>

Có, qua câu trả lời đúng sai hoặc thời gian phản hồi.

</details>

<details>
<summary><b>Câu 26:</b> Quyền tối thiểu giúp gì khi đã bị SQL injection?</summary>

Giới hạn thiệt hại, ví dụ không xóa được bảng.

</details>

### Bí mật

<details>
<summary><b>Câu 27:</b> Vì sao không lưu mật khẩu bằng <code>MD5</code>?</summary>

Quá nhanh, dễ dò ra. Dùng BCrypt hoặc Argon2.

</details>

<details>
<summary><b>Câu 28:</b> Mật khẩu database nên để ở đâu?</summary>

Biến môi trường hoặc kho bí mật, không để trong code.

</details>

<details>
<summary><b>Câu 29:</b> Lỡ đẩy mật khẩu lên GitHub thì làm gì?</summary>

Đổi mật khẩu ngay, vì lịch sử commit vẫn còn.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao không mở cổng 3306 ra Internet?</summary>

Máy tự động sẽ tìm thấy và thử mật khẩu liên tục.

</details>

---

| [« Partition](../performance/05-partitioning.md) | [Về đầu trang](#bài-1-ai-được-làm-gì-và-cái-bẫy-sql-injection-users-permissions-and-sql-injection) | [Bài 2: Sao lưu và khôi phục »](./02-backup-and-recovery.md) |
| :--- | :---: | ---: |
