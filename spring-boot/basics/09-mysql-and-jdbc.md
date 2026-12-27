# Bài 9: Nối MySQL, từ JDBC lên JdbcClient (MySQL and JDBC)

> **Spring Boot · Căn bản · Bài 9/20**
>
> Tắt ứng dụng là mất sạch sản phẩm. Đã tới lúc cất dữ liệu vào chỗ bền: **MySQL**. Bài này đi từ dưới lên. Đầu tiên cài MySQL và tạo bảng bằng tay. Rồi nói chuyện với nó bằng Java thuần để thấy tận mắt một câu SQL đi qua những gì, vì sao phải có **connection pool**, và **SQL injection** nguy hiểm ra sao. Sau cùng mới để Spring lo hộ phần nhàm chán. Hiểu bài này thì sang JPA ở bài sau, bạn biết chính xác nó đang che giấu cái gì.

**Sau bài này bạn sẽ nắm được:**

- [x] Cài MySQL, tạo database, bảng và một tài khoản riêng cho ứng dụng
- [x] Viết được JDBC thuần, hiểu Connection, PreparedStatement, ResultSet
- [x] Tự tay thấy SQL injection và biết cách chặn
- [x] Giải thích connection pool bằng con số đo được
- [x] Cấu hình `spring.datasource`, đọc được các lỗi kết nối hay gặp
- [x] Đổi `ProductRepository` sang MySQL mà không sửa service hay controller

**Bản đồ bài học:**

```mermaid
mindmap
  root((MySQL và JDBC))
    Chuẩn bị
      Cài MySQL
      Database và tài khoản
      Bảng products
    JDBC thuần
      Connection
      PreparedStatement
      ResultSet
      SQL injection
    Connection pool
      Mở kết nối rất tốn
      HikariCP
    Spring lo hộ
      DataSource
      JdbcClient
    Kết quả
      Tắt máy vẫn còn
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mục 2 và 3 nhìn dài nhưng rất đáng. Người chưa từng viết JDBC thuần thường không hiểu nổi các lỗi của Spring Data sau này.
> 2. Khi dạy SQL injection, cho cả lớp tự gõ câu tấn công vào. Thấy danh sách hiện ra ào ào một lần là nhớ cả đời.
> 3. Luôn mở song song một cửa sổ MySQL để nhìn dữ liệu thật. Đừng chỉ tin vào JSON trả về.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 8](./08-layered-architecture.md) và SQL căn bản: `CREATE TABLE`, `SELECT`, `INSERT`, `UPDATE`, `DELETE` ([bài SQL đầu tiên](../../database/sql/01-fundamentals.md)).
>
> **Về kết quả trong bài:** mọi lệnh và mọi kết quả đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, MySQL 8.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, project đang ở đâu](#trước-khi-bắt-đầu)**

1. [Chuẩn bị MySQL](#1-chuẩn-bị-mysql)
2. [Nói chuyện với MySQL bằng Java thuần](#2-nói-chuyện-với-mysql-bằng-java-thuần)
3. [SQL injection: một dấu nháy làm sập cả cửa hàng](#3-sql-injection-một-dấu-nháy-làm-sập-cả-cửa-hàng)
4. [Connection pool](#4-connection-pool)
5. [Để Spring lo](#5-để-spring-lo)
6. [Thực hành: đổi ruột ProductRepository](#6-thực-hành-đổi-ruột-productrepository)
7. [Phía sau: những bean nào vừa được thêm?](#7-phía-sau-những-bean-nào-vừa-được-thêm)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Dũng giữ kho bằng **trí nhớ**. Hỏi gì cũng trả lời ngay, rất nhanh. Nhưng Dũng nghỉ ốm một hôm là không ai biết trong kho có gì.

An thuê một **kho lưu trữ chuyên nghiệp** ở phố bên. Mọi thứ được ghi sổ, khóa cẩn thận, mất điện vẫn còn. Đổi lại, mỗi lần cần gì phải **gọi điện** sang. Và cuộc gọi đầu tiên rất phiền: bấm số, chờ chuông, xưng tên, đọc mật khẩu, rồi mới hỏi được.

Dũng nhận ra: nếu mỗi câu hỏi lại gọi một cuộc mới thì phần lớn thời gian là... xưng tên. Vậy nên Dũng **giữ sẵn mười đường dây luôn mở**. Ai cần hỏi thì nhấc một máy, hỏi xong **đặt lại**, không cúp, để người sau dùng tiếp.

![Mỗi câu hỏi một cuộc gọi mới thì tốn công xưng tên, còn giữ sẵn mười đường dây thì nhấc máy là hỏi được ngay](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-09-story.png)

Kho chuyên nghiệp là **MySQL**. Cuộc gọi là **connection**. Mười đường dây mở sẵn là **connection pool**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **JDBC** | Bộ interface có sẵn trong Java để nói chuyện với database | Quy ước gọi điện |
| **Driver** | Thư viện biết nói thứ tiếng riêng của MySQL | Người phiên dịch |
| **Connection** | Một kết nối đang mở tới database | Một cuộc gọi |
| **`PreparedStatement`** | Câu SQL có chỗ trống, giá trị gửi riêng | Mẫu đơn có ô để điền |
| **`ResultSet`** | Kết quả, đọc từng dòng một | Người bên kia đọc từng dòng trong sổ |
| **Connection pool** | Nhóm kết nối mở sẵn để dùng lại | Mười đường dây luôn mở |
| **`DataSource`** | Nơi xin kết nối | Tủ đặt mười cái máy |
| **SQL injection** | Kẻ xấu nhét lệnh SQL vào ô nhập liệu | Khách ghi thêm mệnh lệnh vào phiếu |

### Project đang ở đâu?

| | |
| :--- | :--- |
| **Trước bài này** | Sản phẩm nằm trong `Map`, tắt là mất |
| **Sau bài này** | Sản phẩm nằm trong MySQL. Chỉ **một** class phải sửa |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 5, 6, 7 | Project chạy với MySQL |
| **Lần hai** | 2, 3, 4 | Hiểu JDBC, chặn được SQL injection, biết vì sao cần pool |
| **Khi ôn phỏng vấn** | 8, 9, 10 | Gỡ được lỗi kết nối, trả lời câu hỏi về connection pool |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành).

---

## 1. Chuẩn bị MySQL

### 1.1. Cài đặt

**Cách một, cài thẳng lên Windows:**

1. Vào [dev.mysql.com/downloads](https://dev.mysql.com/downloads/), chọn **MySQL Community Server**, bản **8.4 LTS** (hoặc 8.0 cũng được), tải file `.msi`.
2. Cài với lựa chọn mặc định. Tới bước đặt mật khẩu cho tài khoản **root**, đặt một mật khẩu và **ghi lại ngay**. Quên mật khẩu này là rắc rối phổ biến nhất.
3. Cũng ở trang đó, tải **MySQL Workbench**: phần mềm có giao diện để gõ SQL và xem bảng.

**Cách hai, dùng Docker** (đã học [phần Docker](../../devops/docker/02-containers.md) thì nhanh hơn):

```bash
docker run -d --name shop-db -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root123 -v shop-data:/var/lib/mysql mysql:8.4
```

Kiểm tra: mở Workbench, bấm vào kết nối `Local instance`, nhập mật khẩu root. Vào được là xong.

### 1.2. Tạo database và một tài khoản riêng

Trong Workbench, mở tab SQL mới, gõ rồi bấm hình **tia sét** để chạy:

```sql
CREATE DATABASE shop CHARACTER SET utf8mb4;

CREATE USER 'shop_app'@'localhost' IDENTIFIED BY 'shop123';
GRANT ALL PRIVILEGES ON shop.* TO 'shop_app'@'localhost';
```

- **`utf8mb4`**: bảng mã đủ cho tiếng Việt và cả biểu tượng cảm xúc.
- **Vì sao không dùng luôn `root`?** `root` làm được **mọi thứ** trên **mọi** database. Lỡ ứng dụng bị tấn công thì mất hết. `shop_app` chỉ động được vào database `shop`. Đó là nguyên tắc *chỉ cấp đúng quyền cần dùng*.
- Dùng Docker thì thay `'localhost'` bằng `'%'`, vì kết nối tới từ bên ngoài container.

### 1.3. Tạo bảng

```sql
CREATE TABLE products (
    id    BIGINT       NOT NULL AUTO_INCREMENT PRIMARY KEY,
    name  VARCHAR(200) NOT NULL,
    price BIGINT       NOT NULL,
    stock INT          NOT NULL DEFAULT 0,
    CONSTRAINT chk_products_price CHECK (price >= 0),
    CONSTRAINT chk_products_stock CHECK (stock >= 0)
);

INSERT INTO products (name, price, stock) VALUES
    ('Bàn phím cơ', 890000, 12),
    ('Chuột không dây', 250000, 40),
    ('Tai nghe chụp tai', 450000, 0);

SELECT * FROM products;
```

**Kết quả:**

```text
+----+---------------------+--------+-------+
| id | name                | price  | stock |
+----+---------------------+--------+-------+
|  1 | Bàn phím cơ         | 890000 |    12 |
|  2 | Chuột không dây     | 250000 |    40 |
|  3 | Tai nghe chụp tai   | 450000 |     0 |
+----+---------------------+--------+-------+
```

| Java | MySQL | Ghi chú |
| :--- | :--- | :--- |
| `Long id` | `BIGINT AUTO_INCREMENT` | MySQL tự cấp mã, khỏi cần `AtomicLong` |
| `String name` | `VARCHAR(200)` | Phải nói trước dài tối đa bao nhiêu |
| `long price` | `BIGINT` | Tiền đồng, số nguyên |
| `int stock` | `INT` | |

Hai dòng `CHECK` là **hàng rào cuối cùng**: dù code có lỗi, database cũng không nhận kho âm. Dữ liệu sống lâu hơn code, nên hãy để luật quan trọng ở cả hai nơi.

---

## 2. Nói chuyện với MySQL bằng Java thuần

### 2.1. Năm bước của mọi câu truy vấn

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class Main {
    static final String URL = "jdbc:mysql://localhost:3306/shop";

    public static void main(String[] args) throws SQLException {
        String sql = "SELECT id, name, price FROM products WHERE price <= ? ORDER BY price";      // ? là chỗ trống
        try (Connection connection = DriverManager.getConnection(URL, "shop_app", "shop123");     // 1. gọi điện
             PreparedStatement statement = connection.prepareStatement(sql)) {                    // 2. gửi mẫu câu
            statement.setLong(1, 500_000);                                                        // 3. điền chỗ trống số 1
            try (ResultSet rows = statement.executeQuery()) {                                     // 4. hỏi
                while (rows.next()) {                                                             // 5. đọc từng dòng
                    System.out.println(rows.getLong("id") + " | " + rows.getString("name") + " | " + rows.getLong("price"));
                }
            }
        }                                                                                         // tự đóng cả ba
    }
}
```

**Kết quả:**

```text
2 | Chuột không dây | 250000
3 | Tai nghe chụp tai | 450000
```

Từng dòng trong `ResultSet` được đổi **bằng tay** thành giá trị Java: `getLong("id")`, `getString("name")`. Bảng có hai mươi cột thì viết hai mươi dòng, và viết lại cho từng câu truy vấn.

`try (...)` bảo đảm mọi thứ được đóng dù có lỗi ([bài try-with-resources](../../java-core/exceptions/05-try-with-resources.md)). Quên đóng `Connection` là lỗi kinh điển: vài giờ sau MySQL hết chỗ, từ chối mọi kết nối mới.

### 2.2. JDBC là interface, driver là người làm

`Connection`, `PreparedStatement` đều là **interface** nằm sẵn trong Java. Class thật do thư viện `mysql-connector-j` cung cấp. Đổi sang PostgreSQL thì thay driver và địa chỉ, phần lớn code giữ nguyên. Lại là ý "phụ thuộc vào interface" của [bài 3](./03-ioc-and-di.md).

---

## 3. SQL injection: một dấu nháy làm sập cả cửa hàng

### 3.1. Tấn công

Viết chức năng tìm sản phẩm theo tên. Cách "tự nhiên" nhất là nối chuỗi:

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class Main {
    static Connection open() throws SQLException {
        return DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "shop_app", "shop123");
    }

    static void unsafe(String input) throws SQLException {
        String sql = "SELECT name FROM products WHERE name = '" + input + "'";            // SAI: nối chuỗi
        System.out.println("SQL: " + sql);
        try (Connection c = open(); ResultSet rows = c.createStatement().executeQuery(sql)) {
            while (rows.next()) {
                System.out.println("   " + rows.getString(1));
            }
        }
    }

    static void safe(String input) throws SQLException {
        try (Connection c = open(); PreparedStatement s = c.prepareStatement("SELECT name FROM products WHERE name = ?")) {
            s.setString(1, input);                                                        // ĐÚNG: gửi riêng giá trị
            try (ResultSet rows = s.executeQuery()) {
                System.out.println("   found anything? " + rows.next());
            }
        }
    }

    public static void main(String[] args) throws SQLException {
        System.out.println("normal customer:");
        unsafe("Chuột không dây");
        System.out.println("attacker, string concatenation:");
        unsafe("x' OR '1'='1");
        System.out.println("attacker, PreparedStatement:");
        safe("x' OR '1'='1");
    }
}
```

**Kết quả:**

```text
normal customer:
SQL: SELECT name FROM products WHERE name = 'Chuột không dây'
   Chuột không dây
attacker, string concatenation:
SQL: SELECT name FROM products WHERE name = 'x' OR '1'='1'
   Bàn phím cơ
   Chuột không dây
   Tai nghe chụp tai
attacker, PreparedStatement:
   found anything? false
```

Kẻ tấn công gõ `x' OR '1'='1` vào ô tìm kiếm. Dấu nháy đầu tiên **đóng** chuỗi của bạn, phần sau trở thành **lệnh**. Điều kiện `'1'='1'` luôn đúng, nên lấy ra được tất cả. Đổi thành ô đăng nhập thì vào được không cần mật khẩu.

### 3.2. Vì sao `PreparedStatement` an toàn?

Với `?`, câu SQL và giá trị được gửi đi **tách riêng**. MySQL đã hiểu xong câu lệnh rồi mới nhận giá trị, nên giá trị chỉ là **chữ**, dù trong đó có viết gì đi nữa. Nó đi tìm sản phẩm có tên đúng bằng `x' OR '1'='1`, và không thấy.

> [!CAUTION]
> **Quy tắc không có ngoại lệ:** không bao giờ nối dữ liệu từ bên ngoài vào chuỗi SQL. Luôn dùng tham số. Quy tắc này vẫn đúng với mọi công cụ ở các bài sau.

---

## 4. Connection pool

### 4.1. Mở một kết nối tốn bao nhiêu?

Hỏi MySQL 200 câu, một lần mở kết nối mới cho từng câu, một lần dùng pool:

```java
import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class Main {
    static final String URL = "jdbc:mysql://localhost:3306/shop";

    interface ConnectionMaker {
        Connection get() throws SQLException;
    }

    static long ask200(ConnectionMaker maker) throws SQLException {
        long start = System.nanoTime();
        for (int i = 0; i < 200; i++) {
            try (Connection c = maker.get(); var s = c.prepareStatement("SELECT 1"); var r = s.executeQuery()) {
                r.next();
            }
        }
        return (System.nanoTime() - start) / 1_000_000;
    }

    public static void main(String[] args) throws SQLException {
        ask200(() -> DriverManager.getConnection(URL, "shop_app", "shop123"));                  // chạy nháp cho máy nóng lên
        long fresh = ask200(() -> DriverManager.getConnection(URL, "shop_app", "shop123"));

        HikariConfig config = new HikariConfig();
        config.setJdbcUrl(URL);
        config.setUsername("shop_app");
        config.setPassword("shop123");
        config.setMaximumPoolSize(10);
        try (HikariDataSource pool = new HikariDataSource(config)) {
            ask200(pool::getConnection);
            long pooled = ask200(pool::getConnection);
            System.out.println("new connection each time: " + fresh + " ms");
            System.out.println("with a pool:              " + pooled + " ms");
        }
    }
}
```

**Kết quả:**

```text
new connection each time: 1756 ms
with a pool:              87 ms
```

Con số trên máy bạn sẽ khác, nhưng khoảng cách luôn rất lớn. Và đây là khi MySQL nằm **cùng máy**. Ở máy khác trong mạng, mỗi lần mở kết nối phải đi lại nhiều vòng nên còn chậm hơn nhiều.

### 4.2. Pool hoạt động thế nào?

```mermaid
sequenceDiagram
    participant C as Code của bạn
    participant P as HikariCP (pool)
    participant M as MySQL
    Note over P,M: lúc khởi động: mở sẵn các kết nối
    C->>P: getConnection()
    P-->>C: đưa một cái đang rảnh
    C->>M: SELECT ...
    M-->>C: kết quả
    C->>P: close()
    Note over P: KHÔNG đóng thật, chỉ cất lại<br/>chờ người sau
```

Gọi `close()` trên kết nối lấy từ pool nghĩa là **trả lại**, không phải cúp máy. Vì vậy vẫn phải `close()` đầy đủ. Quên trả là cạn pool: mười kết nối bị giữ hết, người thứ mười một chờ 30 giây rồi nhận lỗi.

**Pool nên to bao nhiêu?** Mặc định của Spring Boot là 10, và thường là đủ. To hơn không có nghĩa là nhanh hơn: MySQL cũng chỉ có vài nhân xử lý, mở 200 kết nối là 200 việc giành nhau.

---

## 5. Để Spring lo

### 5.1. Bước 1: thêm thư viện

Trong `pom.xml`, thêm vào `<dependencies>`:

```xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-jdbc</artifactId>
        </dependency>
        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <scope>runtime</scope>
        </dependency>
```

Bấm nút tải lại Maven. Driver có `scope` là `runtime` vì code của ta không nhắc tới class nào của nó, chỉ cần nó có mặt lúc chạy.

### 5.2. Bước 2: chạy ngay, để nhìn một lỗi quen thuộc

Chưa cấu hình gì, chạy thử:

```text
APPLICATION FAILED TO START
Description:
Failed to configure a DataSource: 'url' attribute is not specified and no embedded datasource could be configured.
Reason: Failed to determine a suitable driver class
Action:
Consider the following:
	If you want an embedded database (H2, HSQL or Derby), please put it on the classpath.
	If you have database settings to be loaded from a particular profile you may need to activate it (the profiles dev are currently active).
```

Đọc bằng con mắt của [bài 5](./05-auto-configuration.md): Spring Boot thấy có thư viện JDBC trong classpath, nên phần tự cấu hình `DataSource` được bật. Nó cần địa chỉ database mà không ai cho. Đây chính là tình huống "thêm starter xong ứng dụng không lên".

### 5.3. Bước 3: khai báo kết nối

Thêm vào `application.yml`, trong nhóm `spring`:

Trong `application.yml`, thay:

```yaml
spring:
  application:
    name: shop
```

thành:

```yaml
spring:
  application:
    name: shop
  datasource:
    url: jdbc:mysql://localhost:3306/shop
    username: shop_app
    password: ${DB_PASSWORD:shop123}      # máy mình dùng shop123, máy chủ phải đặt DB_PASSWORD
```

```text
jdbc:mysql://localhost:3306/shop
└─┬─┘└─┬──┘  └───┬───┘ └┬─┘ └┬─┘
  │    │         │      │    └── tên database
  │    │         │      └── cổng của MySQL
  │    │         └── máy nào
  │    └── loại database, để chọn driver
  └── dùng JDBC
```

```text
INFO  com.example.shop.ShopApplication : Started ShopApplication in 2.744 seconds (process running for 2.986)
```

Lên rồi. Từ `url`, `username`, `password`, Spring Boot tự tạo ra bean `DataSource` (chính là `HikariDataSource` ở mục 4) và bean `JdbcClient` dùng nó.

---

## 6. Thực hành: đổi ruột `ProductRepository`

### 6.1. `JdbcClient`

`JdbcClient` là lớp vỏ của Spring quanh JDBC. Nó lo: xin kết nối, tạo câu lệnh, điền tham số, đổi từng dòng thành object, đóng mọi thứ, và đổi lỗi của MySQL thành lỗi chung của Spring. Bạn chỉ viết SQL.

**Sửa file** `src/main/java/com/example/shop/product/ProductRepository.java`, nội dung đầy đủ:

```java
package com.example.shop.product;

import java.util.List;
import java.util.Optional;

import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.jdbc.support.GeneratedKeyHolder;
import org.springframework.jdbc.support.KeyHolder;
import org.springframework.stereotype.Repository;

@Repository
public class ProductRepository {

    private final JdbcClient jdbc;

    public ProductRepository(JdbcClient jdbc) {
        this.jdbc = jdbc;
    }

    public List<Product> findAll() {
        return jdbc.sql("SELECT id, name, price, stock FROM products ORDER BY id")
                .query(Product.class)                                    // mỗi dòng thành một Product, ghép theo tên cột
                .list();
    }

    public Optional<Product> findById(long id) {
        return jdbc.sql("SELECT id, name, price, stock FROM products WHERE id = :id")
                .param("id", id)                                         // tham số có tên, dễ đọc hơn dấu ?
                .query(Product.class)
                .optional();
    }

    public Product save(Product product) {
        return product.id() == null ? insert(product) : update(product);
    }

    private Product insert(Product product) {
        KeyHolder key = new GeneratedKeyHolder();                        // hứng mã mà MySQL vừa cấp
        jdbc.sql("INSERT INTO products (name, price, stock) VALUES (:name, :price, :stock)")
                .param("name", product.name())
                .param("price", product.price())
                .param("stock", product.stock())
                .update(key);
        return new Product(key.getKey().longValue(), product.name(), product.price(), product.stock());
    }

    private Product update(Product product) {
        jdbc.sql("UPDATE products SET name = :name, price = :price, stock = :stock WHERE id = :id")
                .param("name", product.name())
                .param("price", product.price())
                .param("stock", product.stock())
                .param("id", product.id())
                .update();
        return product;
    }

    public void deleteById(long id) {
        jdbc.sql("DELETE FROM products WHERE id = :id").param("id", id).update();
    }
}
```

Tên và kiểu của năm phương thức `public` **giữ nguyên**. `ProductService` không biết có chuyện gì vừa xảy ra.

### 6.2. Dữ liệu mẫu: chỉ thêm khi trống

Trước đây mỗi lần khởi động là `Map` trống. Giờ dữ liệu còn mãi, chạy mười lần là có ba mươi sản phẩm mẫu. Sửa `SampleData`:

Trong `SampleData.java`, thay:

```java
    public void run(ApplicationArguments args) {
```

thành:

```java
    public void run(ApplicationArguments args) {
        if (!products.getAll().isEmpty()) {
            return;                                                // đã có dữ liệu thì thôi
        }
```

### 6.3. Chạy và xem câu SQL thật

Cho hiện các câu SQL được gửi đi, thêm vào `application-dev.yml` ở nhóm `logging.level`:

Trong `application-dev.yml`, thay:

```yaml
    com.example.shop: debug        # máy mình: xem thật kỹ code của shop
```

thành:

```yaml
    com.example.shop: debug        # máy mình: xem thật kỹ code của shop
    org.springframework.jdbc.core: debug          # xem câu SQL được gửi đi
```

```text
INFO  com.zaxxer.hikari.HikariDataSource : HikariPool-1 - Starting...
INFO  com.zaxxer.hikari.pool.HikariPool : HikariPool-1 - Added connection com.mysql.cj.jdbc.ConnectionImpl@78faea5f
INFO  com.zaxxer.hikari.HikariDataSource : HikariPool-1 - Start completed.
```

Ba dòng này cho biết pool đã mở và **nối được** tới MySQL. (Pool chỉ mở khi có người cần tới lần đầu, ở đây là `SampleData`.) Sai mật khẩu hay MySQL chưa bật thì lỗi hiện ngay chỗ này.

```http
GET http://localhost:8080/api/products
```

**Trả về `200 OK`:**

```json
[
  {"id": 1, "name": "Bàn phím cơ", "price": 890000, "stock": 12, "available": true},
  {"id": 2, "name": "Chuột không dây", "price": 250000, "stock": 40, "available": true},
  {"id": 3, "name": "Tai nghe chụp tai", "price": 450000, "stock": 0, "available": false}
]
```

```http
POST http://localhost:8080/api/products
Content-Type: application/json

{ "name": "Màn hình 24 inch", "price": 2990000, "stock": 5 }
```

**Trả về `201 Created`:**

```json
{"id": 4, "name": "Màn hình 24 inch", "price": 2990000, "stock": 5, "available": true}
```

```text
DEBUG o.s.jdbc.core.JdbcTemplate : Executing SQL update and returning generated keys
DEBUG o.s.jdbc.core.JdbcTemplate : Executing prepared SQL statement [INSERT INTO products (name, price, stock) VALUES (?, ?, ?)]
INFO  c.example.shop.product.ProductService : Thêm sản phẩm 4: Màn hình 24 inch
```

Giờ là phần đáng chờ nhất. **Tắt ứng dụng, bật lại**, rồi hỏi sản phẩm vừa thêm:

```http
GET http://localhost:8080/api/products/4
```

**Trả về `200 OK`:**

```json
{"id": 4, "name": "Màn hình 24 inch", "price": 2990000, "stock": 5, "available": true}
```

Vẫn còn. Nhìn thẳng vào MySQL cho chắc:

```sql
SELECT * FROM products;
```

**Kết quả:**

```text
+----+---------------------+---------+-------+
| id | name                | price   | stock |
+----+---------------------+---------+-------+
|  1 | Bàn phím cơ         |  890000 |    12 |
|  2 | Chuột không dây     |  250000 |    40 |
|  3 | Tai nghe chụp tai   |  450000 |     0 |
|  4 | Màn hình 24 inch    | 2990000 |     5 |
+----+---------------------+---------+-------+
```

### 6.4. Đếm xem đã sửa bao nhiêu

```text
src/main/
├── java/com/example/shop/
│   ├── checkout/
│   │   ├── CheckoutController.java
│   │   ├── CheckoutPreview.java
│   │   ├── CheckoutRequest.java
│   │   └── CheckoutService.java
│   ├── common/
│   │   ├── NotFoundException.java
│   │   ├── SampleData.java         # sửa, chỉ thêm khi trống
│   │   ├── ShopProperties.java
│   │   ├── StartupReport.java
│   │   └── TimeConfig.java
│   ├── info/
│   │   └── InfoController.java
│   ├── product/
│   │   ├── Product.java
│   │   ├── ProductController.java
│   │   ├── ProductRepository.java  # sửa, đổi ruột
│   │   ├── ProductRequest.java
│   │   ├── ProductResponse.java
│   │   └── ProductService.java
│   ├── shipping/
│   │   ├── ExpressShippingPolicy.java
│   │   ├── PickupShippingPolicy.java
│   │   ├── ShippingController.java
│   │   ├── ShippingPolicy.java
│   │   ├── ShippingService.java
│   │   └── StandardShippingPolicy.java
│   └── ShopApplication.java
└── resources/
    ├── application-dev.yml         # sửa
    ├── application-prod.yml
    └── application.yml             # sửa, thêm datasource
```

`ProductService`, `ProductController`, `CheckoutService` không đổi một chữ. Đó là phần thưởng cho việc chia lớp ở bài 8.

### 6.5. Hàng rào cuối cùng hoạt động

Nhớ sản phẩm **không tên** lọt được vào cửa hàng ở [bài 7](./07-spring-mvc.md#52-chiều-vào-json-thành-object)? Thử lại:

```http
POST http://localhost:8080/api/products
Content-Type: application/json

{ "price": 600000, "stock": 3 }
```

**Trả về `500 Internal Server Error`:**

```json
{
  "timestamp": "2026-12-27T18:58:29.393Z",
  "status": 500,
  "error": "Internal Server Error",
  "message": "PreparedStatementCallback; SQL [INSERT INTO products (name, price, stock) VALUES (?, ?, ?)]; Column 'name' cannot be null",
  "path": "/api/products"
}
```

MySQL từ chối vì cột `name` là `NOT NULL`. Dữ liệu rác không vào được nữa. Có điều khách nhận mã 500 và một lời nhắn toàn tiếng kỹ thuật. Bài 12 chặn từ sớm và nói tử tế hơn.

```bash
git add .
git commit -m "Bài 9: lưu sản phẩm vào MySQL bằng JdbcClient"
```

---

## 7. Phía sau: những bean nào vừa được thêm?

```mermaid
flowchart LR
    Y["application.yml<br/>spring.datasource.*"] --> DS["DataSource<br/>(HikariCP, 10 kết nối)"]
    DS --> JT["JdbcTemplate"]
    JT --> JC["JdbcClient"]
    JC --> R["ProductRepository"]
    DS --> TM["TransactionManager<br/>(bài 13)"]
```

Bốn bean ở giữa đều do Spring Boot tự cấu hình, theo đúng kiểu "nếu có thư viện, trừ khi bạn đã tự tạo".

**`JdbcTemplate` là gì?** Là đời trước của `JdbcClient`, làm cùng việc, cú pháp cũ hơn. Bạn sẽ gặp nó rất nhiều trong code có sẵn. `JdbcClient` được xây trên nó.

**Vậy sao còn cần JPA?** Đếm lại `ProductRepository`: mỗi cột phải nhắc tới năm, sáu lần. Thêm cột `description` là sửa năm chỗ. Có mười bảng thì viết mười class gần giống nhau. Bài 10 bỏ được gần hết phần lặp đó. Nhưng `JdbcClient` **vẫn có chỗ dùng**: báo cáo, câu SQL phức tạp, nơi cần kiểm soát từng chữ.

> Đào sâu: [JdbcClient](../data/09-jdbc-client.md), [Connection pool](../../java-core/jdbc/01-connecting-and-querying.md).

---

## 8. Đoán kết quả

### 8.1. Tắt MySQL giữa chừng

Ứng dụng đang chạy ngon, bạn tắt MySQL. Gọi `GET /api/info` và `GET /api/products` thì sao?

<details>
<summary><b>Xem đáp án</b></summary>

`/api/info` vẫn **200**, vì nó không đụng tới database. `/api/products` thì chờ một lúc (tối đa 30 giây, pool cố xin kết nối) rồi trả **500**. Bật MySQL lại, vài giây sau mọi thứ tự hồi phục, không cần khởi động lại ứng dụng: pool tự mở kết nối mới.

</details>

### 8.2. Xóa rồi thêm

Xóa sản phẩm số 4, rồi thêm một sản phẩm mới. Mã của nó là 4 hay 5?

<details>
<summary><b>Xem đáp án</b></summary>

**5.** `AUTO_INCREMENT` không dùng lại số đã cấp. Điều này là tốt: đơn hàng cũ nhắc tới sản phẩm số 4 sẽ không vô tình trỏ sang một món hoàn toàn khác.

</details>

### 8.3. Quên một cột

Câu SQL trong `findAll` viết thiếu cột `stock`: `SELECT id, name, price FROM products`. Chuyện gì xảy ra?

<details>
<summary><b>Xem đáp án</b></summary>

Lỗi lúc **chạy**, không phải lúc biên dịch: Spring không biết lấy gì điền cho `stock` khi tạo `Product`. SQL nằm trong chuỗi nên trình biên dịch không kiểm tra giúp. Vì vậy mọi câu SQL đều cần được **chạy thử ít nhất một lần**, và đó là lý do của bài 19.

</details>

---

## 9. Lỗi thường gặp

| Thông báo | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `Failed to configure a DataSource: 'url' attribute is not specified` | Có thư viện JDBC mà chưa khai báo `spring.datasource.url` | Mục 5.3. Kiểm tra cả thụt lề YAML |
| `Communications link failure` | MySQL chưa chạy, sai máy hoặc sai cổng | Mở Services trên Windows, bật `MySQL84`. Dùng Docker thì `docker start shop-db` |
| `Access denied for user 'shop_app'@'localhost'` | Sai mật khẩu hoặc chưa tạo tài khoản | Thử đăng nhập đúng tài khoản đó bằng Workbench |
| `Unknown database 'shop'` | Chưa tạo database | Mục 1.2 |
| `Public Key Retrieval is not allowed` | Cách xác thực mới của MySQL 8, thường gặp khi tắt SSL trong `url` | Thêm `?allowPublicKeyRetrieval=true` vào cuối `url`, chỉ ở máy mình |
| `Table 'shop.products' doesn't exist` | Chưa tạo bảng, hoặc tạo nhầm database | Chạy `USE shop;` rồi tạo lại |
| `Connection is not available, request timed out after 30000ms` | Cạn pool: có chỗ giữ kết nối quá lâu hoặc quên trả | Tìm chỗ mở `Connection` bằng tay mà không đóng |
| `Port 3306 is already allocated` | Máy đã có MySQL khác | Tắt bản kia, hoặc đổi thành `-p 3307:3306` và sửa `url` |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - Ứng dụng dùng **tài khoản riêng**, không dùng `root`.
> - **JDBC:** mở kết nối, chuẩn bị câu lệnh, điền tham số, chạy, đọc từng dòng, đóng.
> - **Không bao giờ nối chuỗi** vào SQL. Luôn dùng tham số để chặn SQL injection.
> - Mở kết nối rất tốn, nên dùng **connection pool**. `close()` là trả lại, không phải đóng.
> - Spring Boot thấy `spring.datasource.*` thì tự tạo `DataSource` với HikariCP, mặc định 10 kết nối.
> - **`JdbcClient`** lo hết phần lặp, bạn chỉ viết SQL.
> - Đổi cách lưu trữ chỉ sửa **repository**.
> - Ràng buộc trong bảng (`NOT NULL`, `CHECK`) là hàng rào cuối cùng.

**Trả lời phỏng vấn trong 30 giây:** *"JDBC là bộ API chuẩn của Java để làm việc với database, driver của từng hãng cài đặt nó. Vì mở kết nối tốn kém nên người ta dùng connection pool: giữ sẵn một số kết nối, mượn khi cần và trả lại khi xong. Spring Boot dùng HikariCP, mặc định tối đa 10 kết nối. Để tránh SQL injection em luôn dùng PreparedStatement hoặc tham số có tên, không nối chuỗi. Trong Spring, JdbcClient giúp bỏ phần code lặp như mở, đóng kết nối và ánh xạ ResultSet sang object."*

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước rồi mới mở gợi ý. Cách của bạn khác lời giải mà chạy đúng thì vẫn đúng.

### 11.1. Dễ: Tìm theo khoảng giá

Thêm vào `ProductRepository` phương thức `findByPriceBetween(long min, long max)`, sắp xếp theo giá tăng dần, rồi cho hiện ở `/api/products/by-price?min=&max=`.

<details>
<summary><b>Gợi ý</b></summary>

`WHERE price BETWEEN :min AND :max ORDER BY price`. Gọi `.param(...)` hai lần.

</details>

<details>
<summary><b>Lời giải</b></summary>

Thêm vào cuối class `ProductRepository`, trước dấu `}` cuối cùng:

```java
    public List<Product> findByPriceBetween(long min, long max) {
        return jdbc.sql("SELECT id, name, price, stock FROM products WHERE price BETWEEN :min AND :max ORDER BY price")
                .param("min", min)
                .param("max", max)
                .query(Product.class)
                .list();
    }
```

Thêm vào cuối class `ProductService`, trước dấu `}` cuối cùng:

```java
    public List<ProductResponse> getByPrice(long min, long max) {
        return repository.findByPriceBetween(min, max).stream().map(ProductResponse::from).toList();
    }
```

Thêm vào cuối class `ProductController`, trước dấu `}` cuối cùng:

```java
    @GetMapping("/by-price")
    public List<ProductResponse> byPrice(@RequestParam long min, @RequestParam long max) {
        return service.getByPrice(min, max);
    }
```

Cần import thêm: `org.springframework.web.bind.annotation.RequestParam`.

```http
GET http://localhost:8080/api/products/by-price?min=200000&max=900000
```

**Trả về `200 OK`:**

```json
[
  {"id": 2, "name": "Chuột không dây", "price": 250000, "stock": 40, "available": true},
  {"id": 3, "name": "Tai nghe chụp tai", "price": 450000, "stock": 0, "available": false},
  {"id": 1, "name": "Bàn phím cơ", "price": 890000, "stock": 12, "available": true}
]
```

</details>

### 11.2. Vừa: Thống kê kho

Viết `GET /api/products/stats` trả về: có bao nhiêu sản phẩm, bao nhiêu sản phẩm hết hàng, và tổng giá trị hàng tồn. Chỉ dùng **một** câu SQL.

<details>
<summary><b>Gợi ý</b></summary>

`COUNT(*)`, `SUM(stock = 0)` (trong MySQL, điều kiện đúng tính là 1), `SUM(price * stock)`. Tạo một `record` có tên thành phần trùng với tên cột đặt bằng `AS`.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/product/ProductStats.java`:

```java
package com.example.shop.product;

public record ProductStats(long total, long soldOut, long stockValue) {
}
```

Thêm vào cuối class `ProductRepository`, trước dấu `}` cuối cùng:

```java
    public ProductStats stats() {
        return jdbc.sql("""
                        SELECT COUNT(*)                             AS total,
                               COALESCE(SUM(stock = 0), 0)          AS sold_out,
                               COALESCE(SUM(price * stock), 0)      AS stock_value
                        FROM products""")
                .query(ProductStats.class)
                .single();
    }
```

Thêm vào cuối class `ProductService`, trước dấu `}` cuối cùng:

```java
    public ProductStats stats() {
        return repository.stats();
    }
```

Thêm vào cuối class `ProductController`, trước dấu `}` cuối cùng:

```java
    @GetMapping("/stats")
    public ProductStats stats() {
        return service.stats();
    }
```

```http
GET http://localhost:8080/api/products/stats
```

**Trả về `200 OK`:**

```json
{"total": 4, "soldOut": 1, "stockValue": 35630000}
```

Cột `sold_out` tự ghép vào `soldOut`. `COALESCE` phòng khi bảng trống, lúc đó `SUM` trả về `NULL`. Kéo hết sản phẩm về Java rồi cộng cũng ra kết quả đúng, nhưng với một triệu sản phẩm thì rất phí. Việc tính tổng hãy để database làm.

</details>

### 11.3. Khó: Làm cạn pool

Tự tạo ra lỗi `Connection is not available`: đặt pool còn 2 kết nối, thời gian chờ 2 giây, rồi viết một địa chỉ **mượn mà không trả**. Gọi ba lần và quan sát.

<details>
<summary><b>Gợi ý</b></summary>

`spring.datasource.hikari.maximum-pool-size` và `connection-timeout` (tính bằng mili giây). Xin `DataSource` qua constructor rồi gọi `getConnection()` mà không `close()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/info/LeakyController.java`:

```java
package com.example.shop.info;

import java.sql.SQLException;

import javax.sql.DataSource;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class LeakyController {

    private final DataSource dataSource;

    public LeakyController(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    @GetMapping("/leaky")
    public String leaky() throws SQLException {
        dataSource.getConnection();                      // mượn rồi quên trả
        return "borrowed one connection";
    }
}
```

Chạy với `--spring.datasource.hikari.maximum-pool-size=2 --spring.datasource.hikari.connection-timeout=2000`, gọi `/leaky` hai lần đều ổn. Lần thứ ba:

**Trả về `500 Internal Server Error`:**

```json
{
  "timestamp": "2026-12-27T18:58:46.844Z",
  "status": 500,
  "error": "Internal Server Error",
  "message": "HikariPool-1 - Connection is not available, request timed out after 2001ms (total=2, active=2, idle=0, waiting=0)",
  "path": "/leaky"
}
```

Đọc kỹ con số trong lời nhắn: `total=2, active=2, idle=0, waiting=0`. Cả hai kết nối đang bị giữ, không cái nào rảnh. Gặp lỗi này trên máy chủ thật thì đừng vội tăng kích thước pool. Hãy đi tìm chỗ **không trả**.

</details>

---

## 12. Câu hỏi ôn tập

### Chuẩn bị

<details>
<summary><b>Câu 1:</b> Vì sao không để ứng dụng dùng tài khoản <code>root</code>?</summary>

`root` có mọi quyền trên mọi database. Ứng dụng bị tấn công thì mất hết. Tài khoản riêng chỉ có quyền trên database cần dùng.

</details>

<details>
<summary><b>Câu 2:</b> <code>utf8mb4</code> để làm gì?</summary>

Là bảng mã đủ chỗ cho tiếng Việt có dấu và cả biểu tượng cảm xúc.

</details>

<details>
<summary><b>Câu 3:</b> <code>AUTO_INCREMENT</code> có dùng lại số của dòng đã xóa không?</summary>

Không. Số đã cấp không quay lại.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao nên đặt <code>NOT NULL</code> và <code>CHECK</code> trong bảng dù code đã kiểm tra?</summary>

Đó là hàng rào cuối cùng, chặn dữ liệu sai dù nó tới từ lỗi trong code hay từ nơi khác.

</details>

### JDBC

<details>
<summary><b>Câu 5:</b> JDBC là gì?</summary>

Là bộ interface chuẩn của Java để làm việc với database.

</details>

<details>
<summary><b>Câu 6:</b> Driver là gì?</summary>

Là thư viện cài đặt các interface của JDBC cho một loại database cụ thể.

</details>

<details>
<summary><b>Câu 7:</b> Kể các bước chạy một câu truy vấn bằng JDBC thuần.</summary>

Mở `Connection`, tạo `PreparedStatement`, điền tham số, chạy, đọc `ResultSet` từng dòng, rồi đóng tất cả.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao phải đóng <code>Connection</code>?</summary>

Không đóng thì kết nối bị giữ mãi, tới lúc hết chỗ là không ai kết nối được nữa.

</details>

<details>
<summary><b>Câu 9:</b> Dòng <code>jdbc:mysql://localhost:3306/shop</code> nói lên những gì?</summary>

Dùng JDBC với MySQL, ở máy này, cổng 3306, database tên `shop`.

</details>

### SQL injection

<details>
<summary><b>Câu 10:</b> SQL injection là gì?</summary>

Là cách tấn công bằng việc nhét lệnh SQL vào dữ liệu nhập, khiến câu lệnh của mình bị đổi nghĩa.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao nối chuỗi vào SQL lại nguy hiểm?</summary>

Dấu nháy trong dữ liệu có thể đóng chuỗi sớm, phần sau trở thành lệnh.

</details>

<details>
<summary><b>Câu 12:</b> <code>PreparedStatement</code> chặn SQL injection bằng cách nào?</summary>

Câu lệnh và giá trị được gửi tách riêng, nên giá trị luôn chỉ là dữ liệu.

</details>

<details>
<summary><b>Câu 13:</b> Dùng <code>JdbcClient</code> mà vẫn nối chuỗi thì có an toàn không?</summary>

Không. An toàn là nhờ dùng tham số, không phải nhờ công cụ.

</details>

### Connection pool

<details>
<summary><b>Câu 14:</b> Connection pool là gì?</summary>

Là một nhóm kết nối mở sẵn, ai cần thì mượn, dùng xong trả lại cho người khác.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao cần connection pool?</summary>

Mở kết nối mới tốn thời gian hơn nhiều so với chạy một câu truy vấn ngắn.

</details>

<details>
<summary><b>Câu 16:</b> Gọi <code>close()</code> trên kết nối lấy từ pool thì chuyện gì xảy ra?</summary>

Kết nối được trả lại pool, không bị đóng thật.

</details>

<details>
<summary><b>Câu 17:</b> Spring Boot mặc định dùng pool nào, bao nhiêu kết nối?</summary>

HikariCP, tối đa 10 kết nối.

</details>

<details>
<summary><b>Câu 18:</b> Có nên đặt pool thật lớn cho nhanh không?</summary>

Không. Database có giới hạn, quá nhiều kết nối chỉ làm chúng giành nhau.

</details>

<details>
<summary><b>Câu 19:</b> Lỗi <code>Connection is not available, request timed out</code> nói lên điều gì?</summary>

Mọi kết nối trong pool đang bị giữ. Thường là do có chỗ quên trả hoặc giữ quá lâu.

</details>

### Spring

<details>
<summary><b>Câu 20:</b> Thêm starter JDBC mà chưa cấu hình thì sao?</summary>

Ứng dụng không khởi động, báo thiếu `url` của DataSource, vì phần tự cấu hình đã được bật.

</details>

<details>
<summary><b>Câu 21:</b> <code>DataSource</code> là gì?</summary>

Là nơi để xin kết nối, ở đây chính là pool HikariCP.

</details>

<details>
<summary><b>Câu 22:</b> Viết <code>${DB_PASSWORD:shop123}</code> có tác dụng gì?</summary>

Lấy mật khẩu từ biến môi trường, không có thì dùng giá trị cho máy cá nhân.

</details>

<details>
<summary><b>Câu 23:</b> <code>JdbcClient</code> lo giúp những gì?</summary>

Xin và trả kết nối, điền tham số, đổi từng dòng thành object, và đổi lỗi thành lỗi chung của Spring.

</details>

<details>
<summary><b>Câu 24:</b> <code>.query(Product.class)</code> ghép cột với thuộc tính theo cách nào?</summary>

Theo tên: cột `sold_out` ghép với `soldOut`.

</details>

<details>
<summary><b>Câu 25:</b> <code>KeyHolder</code> dùng để làm gì?</summary>

Nhận mã mà MySQL vừa tự cấp cho dòng mới.

</details>

<details>
<summary><b>Câu 26:</b> <code>JdbcTemplate</code> và <code>JdbcClient</code> khác nhau thế nào?</summary>

Cùng việc, `JdbcClient` mới hơn, cú pháp dễ đọc hơn và xây trên `JdbcTemplate`.

</details>

<details>
<summary><b>Câu 27:</b> Đổi từ <code>Map</code> sang MySQL, những class nào trong project phải sửa?</summary>

Chỉ `ProductRepository`, và dữ liệu mẫu để không thêm lặp.

</details>

### Đánh giá

<details>
<summary><b>Câu 28:</b> Nhược điểm của việc tự viết SQL cho mọi bảng là gì?</summary>

Lặp lại nhiều, thêm một cột phải sửa nhiều chỗ, và sai tên cột chỉ biết khi chạy.

</details>

<details>
<summary><b>Câu 29:</b> Khi nào vẫn nên dùng <code>JdbcClient</code> dù đã có JPA?</summary>

Khi làm báo cáo, câu SQL phức tạp, hoặc cần kiểm soát chính xác câu lệnh.

</details>

<details>
<summary><b>Câu 30:</b> MySQL tắt giữa chừng rồi bật lại, ứng dụng có phải khởi động lại không?</summary>

Không. Pool tự mở lại kết nối khi database hoạt động trở lại.

</details>

---

| [« Bài 8: Chia ba lớp](./08-layered-architecture.md) | [Về đầu trang](#bài-9-nối-mysql-từ-jdbc-lên-jdbcclient-mysql-and-jdbc) | [Bài 10: Spring Data JPA »](./10-spring-data-jpa.md) |
| :--- | :---: | ---: |
