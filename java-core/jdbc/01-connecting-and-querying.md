# Bài 1: Kết nối và truy vấn database (JDBC)

> **Java Core · JDBC · Bài 1/3**
>
> Tắt chương trình là `ArrayList` mất sạch. Muốn dữ liệu còn đó ngày mai thì phải nhờ database. **JDBC** là cách Java nói chuyện với database: mở kết nối, gửi câu SQL, đọc kết quả. Spring Data JPA, Hibernate, MyBatis bên dưới đều gọi JDBC. Hiểu bài này, bạn đọc được lỗi của chúng thay vì chỉ biết khởi động lại.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu JDBC và driver là gì, vì sao đổi database mà ít phải sửa code
- [x] Kết nối tới MySQL, đọc được các lỗi kết nối thường gặp
- [x] Chạy câu truy vấn, đọc `ResultSet`, chuyển thành đối tượng
- [x] Thêm, sửa, xóa, và biết có bao nhiêu dòng bị ảnh hưởng
- [x] Luôn đóng kết nối, và biết chuyện gì xảy ra nếu quên

**Bản đồ bài học:**

```mermaid
mindmap
  root((JDBC))
    Bốn nhân vật
      DriverManager
      Connection
      PreparedStatement
      ResultSet
    Kết nối
      URL
      User và password
      Lỗi thường gặp
    Đọc
      executeQuery
      next
      NULL
    Ghi
      executeUpdate
      Số dòng
    Đóng
      try with resources
      Rò rỉ kết nối
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **một cuộc điện thoại tới kho hàng**: gọi, hỏi, nghe đọc từng dòng, gác máy. Bốn bước đó là toàn bộ JDBC.
> 2. Khi dạy, cho chạy ví dụ rò rỉ kết nối ở mục 5 trước mặt cả lớp. Con số tăng dần thuyết phục hơn mọi lời dặn.
> 3. Phải **chạy thật**. Đọc suông bài này thì chưa học được gì. Phần chuẩn bị ở mục 1 chỉ mất năm phút.

> [!NOTE]
> **Kiến thức cần có trước:** [SQL căn bản](../../database/sql/01-fundamentals.md), [try-with-resources](../exceptions/05-try-with-resources.md), [Record](../oop/12-record.md).
>
> **Cách chạy thử code:** làm theo mục 1 để có MySQL và driver. Mọi ví dụ đã được chạy thật bằng JDK 21 với MySQL 8.0. Máy viết bài dùng driver MariaDB Connector/J (cũng nói chuyện được với MySQL), còn bài hướng dẫn bạn dùng driver chính thức `mysql-connector-j`. Code Java giống hệt nhau, chỉ lời văn của thông báo lỗi có thể khác đôi chút.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Chuẩn bị](#1-chuẩn-bị)
2. [Cuộc gọi đầu tiên](#2-cuộc-gọi-đầu-tiên)
3. [Đọc kết quả](#3-đọc-kết-quả)
4. [Ghi dữ liệu](#4-ghi-dữ-liệu)
5. [Quên đóng thì sao?](#5-quên-đóng-thì-sao)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Ví dụ tổng hợp: ProductRepository](#7-ví-dụ-tổng-hợp-productrepository)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Tiệm của chị Hoa bán hàng qua một **kho ở xa**. Muốn biết kho còn gì, chị phải gọi điện.

Người ở kho chỉ nói **tiếng của họ**. Chị không cần học: công ty điện thoại có **phiên dịch**. Đổi sang kho khác thì đổi phiên dịch, còn cách chị hỏi vẫn y như cũ.

Một cuộc gọi diễn ra thế này. Chị **bấm số**. Bên kia hỏi tên, mật khẩu. Chị hỏi: *"Còn những món nào dưới năm mươi nghìn?"* Người kho không gửi cả tủ sổ sang, mà **đọc từng dòng**: chị nói *"dòng tiếp"*, họ đọc, cho tới khi *"hết rồi"*. Xong chị **gác máy**.

Kho chỉ có **mười đường dây**. Hôm có đứa nhỏ hỏi xong rồi để ống nghe trên bàn, không gác. Mười lần như vậy là **cả tiệm không gọi được nữa**, dù chẳng ai đang nói chuyện.

- Phiên dịch là **driver**. Cách hỏi chung là **JDBC**.
- Cuộc gọi là **`Connection`**. Câu hỏi là **`PreparedStatement`**.
- Nghe đọc từng dòng là **`ResultSet`** và `next()`.
- Quên gác máy là **rò rỉ kết nối** (connection leak).

![Cuộc gọi tới kho: bấm số, hỏi qua phiên dịch, nghe đọc từng dòng, gác máy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jdbc/01-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **JDBC** | Java Database Connectivity, bộ interface chuẩn trong `java.sql` | Cách gọi điện thoại chung |
| **Driver** | Thư viện của từng hãng, cài đặt các interface đó | Người phiên dịch |
| **`Connection`** | Một phiên làm việc với database | Một cuộc gọi |
| **`PreparedStatement`** | Câu SQL có chỗ trống `?` để điền | Câu hỏi soạn sẵn |
| **`ResultSet`** | Con trỏ đi qua từng dòng kết quả | Người kho đọc từng dòng |
| **JDBC URL** | Địa chỉ database | Số điện thoại |
| **Connection leak** | Mở mà không đóng | Quên gác máy |
| **DAO, Repository** | Lớp chuyên lo việc với database | Cô nhân viên chuyên gọi kho |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3.1, 4 | Kết nối được, đọc và ghi được dữ liệu |
| **Lần hai** | 3, 5, 7 | Viết được một lớp repository hoàn chỉnh |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi về driver, `Class.forName`, `DataSource` |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Chuẩn bị

**Bước 1: có MySQL.** Nhanh nhất là dùng [Docker](../../devops/docker/01-overview.md):

```bash
docker run -d --name shop-db -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=shop \
  -e MYSQL_USER=app -e MYSQL_PASSWORD=secret \
  mysql:8.4
```

**Bước 2: tạo bảng và dữ liệu mẫu.** Chạy trong MySQL Workbench, DBeaver, hoặc `docker exec -it shop-db mysql -uapp -psecret shop`:

```sql
CREATE TABLE products (
    id       INT PRIMARY KEY AUTO_INCREMENT,
    name     VARCHAR(100) NOT NULL UNIQUE,
    price    INT NOT NULL,
    discount INT NULL,                       -- NULL: chưa có giảm giá
    added_on DATE NOT NULL
);

INSERT INTO products (name, price, discount, added_on) VALUES
    ('Trà sữa', 30000, 10, '2026-01-05'),
    ('Cà phê', 25000, NULL, '2026-01-05'),
    ('Bánh mì', 20000, 0, '2026-02-14'),
    ('Phở', 55000, NULL, '2026-03-01');
```

**Bước 3: thêm driver vào project.** Với Maven:

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>9.4.0</version>
    <scope>runtime</scope>
</dependency>
```

Xem số phiên bản mới nhất trên Maven Central. `scope` là `runtime` vì code của bạn chỉ `import java.sql.*`, không bao giờ gọi thẳng lớp của driver.

![Code gọi interface của JDBC, mỗi hãng database có một driver riêng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jdbc/01-driver.png)

---

## 2. Cuộc gọi đầu tiên

### 2.1. Kết nối và hỏi

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class Main {
    static final String URL = "jdbc:mysql://localhost:3306/shop";

    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection(URL, "app", "secret");            // bấm số
             PreparedStatement ps = con.prepareStatement("SELECT id, name, price FROM products ORDER BY id");
             ResultSet rs = ps.executeQuery()) {                                             // hỏi
            while (rs.next()) {                                                              // "dòng tiếp"
                System.out.println(rs.getInt("id") + " | " + rs.getString("name") + " | " + rs.getInt("price"));
            }
        }                                                                                    // tự gác máy
    }
}
```

**Kết quả:**

```text
1 | Trà sữa | 30000
2 | Cà phê | 25000
3 | Bánh mì | 20000
4 | Phở | 55000
```

Đọc URL từ trái sang: `jdbc:` (luôn có), `mysql:` (chọn driver), `localhost:3306` (máy và cổng), `shop` (tên database).

> [!WARNING]
> Bài học ghi thẳng mật khẩu cho dễ chạy. Trong project thật, đọc từ biến môi trường: `System.getenv("DB_PASSWORD")`. Mật khẩu đưa lên GitHub là coi như đã lộ.

### 2.2. Bốn lỗi kết nối hay gặp

```java
import java.sql.DriverManager;
import java.sql.SQLException;

public class Main {
    static void tryConnect(String label, String url, String password) {
        try {
            DriverManager.getConnection(url, "app", password).close();
        } catch (SQLException e) {
            System.out.println(label + ": SQLState " + e.getSQLState() + ", code " + e.getErrorCode());
        }
    }

    public static void main(String[] args) {
        tryConnect("wrong password", "jdbc:mysql://localhost:3306/shop", "oops");
        tryConnect("no such database", "jdbc:mysql://localhost:3306/nothing", "secret");
        tryConnect("wrong port", "jdbc:mysql://localhost:3307/shop", "secret");
        tryConnect("no driver", "jdbc:unknown://localhost/shop", "secret");
    }
}
```

**Kết quả:**

```text
wrong password: SQLState 28000, code 1045
no such database: SQLState 42000, code 1044
wrong port: SQLState 08000, code -1
no driver: SQLState 08001, code 0
```

| Thông báo | Nghĩa là | Kiểm tra |
| :--- | :--- | :--- |
| `Access denied for user` | Tới được MySQL, sai tài khoản hoặc mật khẩu, hoặc không có quyền với database đó | `MYSQL_USER`, `MYSQL_PASSWORD` |
| `Unknown database` | Chưa tạo database | Tên sau dấu `/` |
| `Communications link failure`, `Connection refused` | Không tới được MySQL | Container có chạy không, đúng cổng không. Trong Docker Compose, dùng **tên dịch vụ** thay cho `localhost` |
| `No suitable driver found` | Không có driver trên classpath, hoặc gõ sai đầu URL | Thư viện trong `pom.xml`, chữ `jdbc:mysql:` |

`getSQLState()` là mã chuẩn, `getErrorCode()` là mã riêng của từng hãng. Trong code hãy dựa vào hai mã này, đừng so nội dung thông báo. Hai dòng đầu là mã do MySQL trả về nên driver nào cũng như nhau. Khi không tới được máy chủ thì mã do driver tự đặt: `mysql-connector-j` ghi `08S01` và code 0.

---

## 3. Đọc kết quả

### 3.1. ResultSet là một con trỏ

![Con trỏ đứng trước dòng đầu, mỗi lần next thì xuống một dòng, hết thì trả về false](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jdbc/01-cursor.png)

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;

public class Main {
    record Product(int id, String name, int price, Integer discount, LocalDate addedOn) { }

    static List<Product> cheaperThan(Connection con, int max) throws SQLException {
        String sql = "SELECT id, name, price, discount, added_on FROM products WHERE price < ? ORDER BY price";
        try (PreparedStatement ps = con.prepareStatement(sql)) {
            ps.setInt(1, max);                                    // dấu ? thứ nhất, đếm từ 1
            try (ResultSet rs = ps.executeQuery()) {
                List<Product> result = new ArrayList<>();
                while (rs.next()) {
                    result.add(new Product(rs.getInt("id"), rs.getString("name"), rs.getInt("price"),
                            rs.getObject("discount", Integer.class), rs.getObject("added_on", LocalDate.class)));
                }
                return result;
            }
        }
    }

    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret")) {
            cheaperThan(con, 40_000).forEach(System.out::println);
            System.out.println(cheaperThan(con, 0));              // không có dòng nào: danh sách rỗng, không phải null
        }
    }
}
```

**Kết quả:**

```text
Product[id=3, name=Bánh mì, price=20000, discount=0, addedOn=2026-02-14]
Product[id=2, name=Cà phê, price=25000, discount=null, addedOn=2026-01-05]
Product[id=1, name=Trà sữa, price=30000, discount=10, addedOn=2026-01-05]
[]
```

- Lúc đầu con trỏ đứng **trước** dòng một. Phải gọi `next()` rồi mới đọc được, kể cả khi chắc chắn chỉ có một dòng.
- Lấy theo **tên cột** thì dễ đọc hơn lấy theo số thứ tự. Số thứ tự, nếu dùng, đếm từ **1**.
- Chỉ chờ một dòng thì dùng `if (rs.next())` và trả về [`Optional`](../lambda-and-streams/08-optional.md).

### 3.2. Cái bẫy NULL

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class Main {
    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret");
             PreparedStatement ps = con.prepareStatement("SELECT name, discount FROM products ORDER BY id");
             ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                int primitive = rs.getInt("discount");                 // NULL thành 0!
                Integer wrapper = rs.getObject("discount", Integer.class);
                System.out.println(rs.getString("name") + ": getInt=" + primitive + ", getObject=" + wrapper);
            }
        }
    }
}
```

**Kết quả:**

```text
Trà sữa: getInt=10, getObject=10
Cà phê: getInt=0, getObject=null
Bánh mì: getInt=0, getObject=0
Phở: getInt=0, getObject=null
```

`getInt` trả về `0` khi cột là `NULL`. "Cà phê" (chưa có giảm giá) và "Bánh mì" (giảm giá 0%) thành **giống hệt nhau**. Với cột có thể `NULL`, dùng `getObject(cột, Integer.class)`, hoặc gọi `rs.wasNull()` ngay sau `getInt`.

---

## 4. Ghi dữ liệu

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.SQLException;
import java.time.LocalDate;

public class Main {
    static int run(Connection con, String sql, Object... values) throws SQLException {
        try (PreparedStatement ps = con.prepareStatement(sql)) {
            for (int i = 0; i < values.length; i++) {
                ps.setObject(i + 1, values[i]);
            }
            return ps.executeUpdate();                                 // số dòng bị ảnh hưởng
        }
    }

    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret")) {
            System.out.println("insert: " + run(con, "INSERT INTO products (name, price, added_on) VALUES (?, ?, ?)",
                    "Nước cam", 28_000, LocalDate.of(2026, 3, 10)));
            System.out.println("update: " + run(con, "UPDATE products SET price = price + 1000 WHERE price < ?", 29_000));
            System.out.println("update nothing: " + run(con, "UPDATE products SET price = 1 WHERE id = ?", 999));
            try {
                run(con, "INSERT INTO products (name, price, added_on) VALUES (?, ?, ?)", "Phở", 1, LocalDate.of(2026, 3, 10));
            } catch (SQLException e) {
                System.out.println("duplicate: code " + e.getErrorCode() + ", SQLState " + e.getSQLState());
            }
            System.out.println("delete: " + run(con, "DELETE FROM products WHERE name = ?", "Nước cam"));
            run(con, "UPDATE products SET price = price - 1000 WHERE price < ?", 29_000);      // trả lại như cũ
        }
    }
}
```

**Kết quả:**

```text
insert: 1
update: 3
update nothing: 0
duplicate: code 1062, SQLState 23000
delete: 1
```

| Phương thức | Dùng cho | Trả về |
| :--- | :--- | :--- |
| `executeQuery()` | `SELECT` | `ResultSet` |
| `executeUpdate()` | `INSERT`, `UPDATE`, `DELETE`, `CREATE` | Số dòng bị ảnh hưởng |
| `execute()` | Chưa biết trước là loại nào | `true` nếu có `ResultSet` |

**Hãy kiểm tra số dòng.** `UPDATE ... WHERE id = 999` không báo lỗi gì, nó chỉ trả về `0`. Đó là lúc nên báo "không tìm thấy" cho người dùng.

---

## 5. Quên đóng thì sao?

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;

public class Main {
    static final String URL = "jdbc:mysql://localhost:3306/shop";

    static int openLines(Connection con) throws SQLException {
        try (PreparedStatement ps = con.prepareStatement("SHOW STATUS LIKE 'Threads_connected'"); ResultSet rs = ps.executeQuery()) {
            rs.next();
            return rs.getInt(2);
        }
    }

    public static void main(String[] args) throws SQLException {
        try (Connection monitor = DriverManager.getConnection(URL, "app", "secret")) {
            int before = openLines(monitor);
            for (int i = 0; i < 20; i++) {
                try (Connection c = DriverManager.getConnection(URL, "app", "secret")) { }
            }
            System.out.println("closed properly: +" + (openLines(monitor) - before));

            List<Connection> forgotten = new ArrayList<>();
            try {
                while (true) {
                    forgotten.add(DriverManager.getConnection(URL, "app", "secret"));      // không đóng
                }
            } catch (SQLException e) {
                System.out.println("after more than 100 calls: " + (forgotten.size() > 100) + ", code " + e.getErrorCode());
            }
            for (Connection c : forgotten) {
                c.close();
            }
        }
    }
}
```

**Kết quả:**

```text
closed properly: +0
after more than 100 calls: true, code 1040
```

Mã `1040` là **`Too many connections`**. MySQL mặc định cho 151 kết nối cùng lúc. Hết chỗ thì **mọi** ứng dụng dùng chung database đó đều bị từ chối, không chỉ ứng dụng có lỗi.

Bộ dọn rác **không** đóng giùm bạn một cách đáng tin cậy. Cách duy nhất chắc chắn: `Connection`, `PreparedStatement`, `ResultSet` luôn nằm trong **try-with-resources**.

![Hai mươi cuộc gọi có gác máy thì không chiếm dây nào, còn không gác máy thì đầy cả 151 đường](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jdbc/01-leak.png)

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Có cần Class.forName("com.mysql.cj.jdbc.Driver") không?

Không, từ JDBC 4.0 (Java 6). `DriverManager` tự tìm driver trên classpath nhờ cơ chế `ServiceLoader`. Hướng dẫn cũ còn dòng này thì bỏ đi được.

### 6.2. DriverManager hay DataSource?

`DriverManager` mở một kết nối **mới** mỗi lần gọi. Ứng dụng thật dùng `DataSource` có **bể kết nối** phía sau, xem [bài 3](./03-transactions-and-connection-pool.md). Trong Spring Boot, bạn khai báo URL trong file cấu hình, nó tạo sẵn `DataSource`.

### 6.3. Vì sao SQLException là checked exception?

Vì JDBC có từ năm 1997, khi Java tin rằng mọi lỗi bên ngoài phải bị ép xử lý. Thực tế đa số nơi gọi chẳng làm gì được, nên người ta bọc nó thành lỗi unchecked ở lớp repository. Spring làm sẵn: `DataAccessException`.

### 6.4. ResultSet có nạp hết dữ liệu vào bộ nhớ không?

Với MySQL thì **có**, mặc định driver nạp toàn bộ. Bảng mười triệu dòng là hết bộ nhớ. Cách xử lý: dùng `LIMIT` (phân trang), hoặc bật chế độ đọc dần của driver (`ps.setFetchSize(Integer.MIN_VALUE)` với MySQL Connector/J).

### 6.5. JDBC, JPA, Hibernate, Spring Data JPA liên quan thế nào?

JDBC là tầng thấp nhất. **JPA** là bộ quy tắc ánh xạ đối tượng với bảng. **Hibernate** là phần mềm làm theo quy tắc đó, và nó gọi JDBC. **Spring Data JPA** nằm trên cùng, sinh sẵn repository. Lỗi SQL cuối cùng luôn đi lên từ JDBC.

---

## 7. Ví dụ tổng hợp: ProductRepository

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

record Product(int id, String name, int price, Integer discount, LocalDate addedOn) {
    int finalPrice() {
        return discount == null ? price : price * (100 - discount) / 100;
    }
}

class DatabaseException extends RuntimeException {
    DatabaseException(String message, SQLException cause) {
        super(message, cause);                                        // giữ nguyên nhân gốc
    }
}

@FunctionalInterface
interface ConnectionSource {
    Connection open() throws SQLException;
}

class ProductRepository {
    private static final String COLUMNS = "id, name, price, discount, added_on";
    private final ConnectionSource source;

    ProductRepository(ConnectionSource source) {
        this.source = source;
    }

    Optional<Product> findById(int id) {
        return query("SELECT " + COLUMNS + " FROM products WHERE id = ?", id).stream().findFirst();
    }

    List<Product> search(String keyword, int page, int size) {
        return query("SELECT " + COLUMNS + " FROM products WHERE name LIKE ? ORDER BY id LIMIT ? OFFSET ?",
                "%" + keyword + "%", size, page * size);
    }

    boolean changePrice(int id, int price) {
        try (Connection con = source.open();
             PreparedStatement ps = con.prepareStatement("UPDATE products SET price = ? WHERE id = ?")) {
            ps.setInt(1, price);
            ps.setInt(2, id);
            return ps.executeUpdate() == 1;
        } catch (SQLException e) {
            throw new DatabaseException("cannot change price of product " + id, e);
        }
    }

    private List<Product> query(String sql, Object... values) {        // phần lặp lại nằm một chỗ
        try (Connection con = source.open(); PreparedStatement ps = con.prepareStatement(sql)) {
            for (int i = 0; i < values.length; i++) {
                ps.setObject(i + 1, values[i]);
            }
            try (ResultSet rs = ps.executeQuery()) {
                List<Product> result = new ArrayList<>();
                while (rs.next()) {
                    result.add(map(rs));
                }
                return result;
            }
        } catch (SQLException e) {
            throw new DatabaseException("query failed: " + sql, e);
        }
    }

    private static Product map(ResultSet rs) throws SQLException {
        return new Product(rs.getInt("id"), rs.getString("name"), rs.getInt("price"),
                rs.getObject("discount", Integer.class), rs.getObject("added_on", LocalDate.class));
    }
}

public class Main {
    public static void main(String[] args) {
        ProductRepository repo = new ProductRepository(
                () -> DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret"));
        System.out.println(repo.findById(1).map(Product::finalPrice).orElse(-1));
        System.out.println(repo.findById(99).isPresent());
        System.out.println(repo.search("à", 0, 2).stream().map(Product::name).toList());
        System.out.println(repo.changePrice(99, 1) + " " + repo.changePrice(1, 30_000));

        ProductRepository broken = new ProductRepository(
                () -> DriverManager.getConnection("jdbc:mysql://localhost:3307/shop", "app", "secret"));
        try {
            broken.findById(1);
        } catch (DatabaseException e) {
            System.out.println(e.getMessage() + " | cause: " + (e.getCause() instanceof SQLException));
        }
    }
}
```

**Kết quả:**

```text
27000
false
[Trà sữa, Cà phê]
false true
query failed: SELECT id, name, price, discount, added_on FROM products WHERE id = ? | cause: true
```

Phần còn lại của chương trình chỉ thấy `Optional<Product>` và `List<Product>`, không biết gì về `ResultSet` hay `SQLException`. Đó đúng là lớp repository trong [kiến trúc ba lớp](../../spring-boot/basics/05-layered-architecture.md). Phương thức `query` cộng với `map` chính là ý tưởng của `JdbcTemplate` và `RowMapper` trong Spring.

---

## 8. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Quên gọi next

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class Main {
    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret");
             PreparedStatement ps = con.prepareStatement("SELECT COUNT(*) FROM products");
             ResultSet rs = ps.executeQuery()) {
            try {
                System.out.println(rs.getInt(1));
            } catch (SQLException e) {
                System.out.println("no row selected yet");
            }
            rs.next();
            System.out.println(rs.getInt(1));
        }
    }
}
```

**Kết quả:**

```text
no row selected yet
4
```

### 8.2. Đếm từ mấy?

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.SQLException;

public class Main {
    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret");
             PreparedStatement ps = con.prepareStatement("SELECT * FROM products WHERE id = ?")) {
            try {
                ps.setInt(0, 1);
                ps.executeQuery();
            } catch (SQLException e) {
                System.out.println("parameters start at 1");
            }
        }
    }
}
```

**Kết quả:**

```text
parameters start at 1
```

### 8.3. SUM của không dòng nào

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class Main {
    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret");
             PreparedStatement ps = con.prepareStatement("SELECT SUM(price), COUNT(*) FROM products WHERE price > 999999");
             ResultSet rs = ps.executeQuery()) {
            System.out.println(rs.next() + " " + rs.getObject(1) + " " + rs.getInt(1) + " " + rs.getInt(2));
        }
    }
}
```

**Kết quả:**

```text
true null 0 0
```

Hàm tổng hợp **luôn** trả về một dòng. `SUM` của không dòng nào là `NULL`, và `getInt` lại biến nó thành 0.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Không đóng `Connection` | `Too many connections` sau vài giờ chạy |
| 2 | Đọc `ResultSet` khi chưa `next()` | `SQLException` |
| 3 | `getInt` với cột có thể `NULL` | `NULL` thành 0. `getObject(cột, Integer.class)` |
| 4 | Đếm tham số từ 0 | Phải từ 1 |
| 5 | Nối chuỗi người dùng nhập vào câu SQL | SQL injection, xem [bài 2](./02-prepared-statement.md) |
| 6 | Bỏ qua kết quả của `executeUpdate` | Sửa một dòng không tồn tại mà vẫn báo "thành công" |
| 7 | Trả `ResultSet` ra khỏi phương thức | Kết nối đóng rồi thì không đọc được nữa. Chuyển thành `List` trước |
| 8 | `catch (SQLException e) { e.printStackTrace(); }` | Che mất lỗi, chương trình chạy tiếp với dữ liệu sai |
| 9 | `SELECT *` | Thêm cột là thay đổi kết quả. Ghi rõ cột cần lấy |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **JDBC** là bộ interface chuẩn, **driver** là phần cài đặt của từng hãng.
> - Bốn bước: mở `Connection`, chuẩn bị `PreparedStatement`, chạy, đọc `ResultSet`.
> - `executeQuery` cho `SELECT`, `executeUpdate` cho phần còn lại và trả về **số dòng**.
> - `while (rs.next())`. Mọi thứ đếm từ 1.
> - Cột `NULL`: dùng `getObject(cột, Integer.class)`.
> - **Luôn** dùng try-with-resources.
> - Gom code JDBC vào một lớp repository, trả ra đối tượng và `Optional`.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Thống kê

In ra số sản phẩm, giá thấp nhất, giá cao nhất và giá trung bình bằng **một** câu truy vấn.

**Kết quả cần in ra:**

```text
4 products, 20000 to 55000, average 32500
```

<details>
<summary><b>Gợi ý</b></summary>

`SELECT COUNT(*) AS total, MIN(price) AS low, ...`. Đặt bí danh để lấy theo tên. Nhớ `rs.next()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class Main {
    public static void main(String[] args) throws SQLException {
        String sql = "SELECT COUNT(*) AS total, MIN(price) AS low, MAX(price) AS high, AVG(price) AS average FROM products";
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret");
             PreparedStatement ps = con.prepareStatement(sql);
             ResultSet rs = ps.executeQuery()) {
            rs.next();
            System.out.printf("%d products, %d to %d, average %.0f%n",
                    rs.getInt("total"), rs.getInt("low"), rs.getInt("high"), rs.getDouble("average"));
        }
    }
}
```

</details>

### 11.2. Vừa: In bảng bất kỳ

Viết `print(Connection, String sql)` in ra kết quả của **mọi** câu `SELECT`, kèm tên cột, mà không biết trước có cột nào.

**Kết quả cần in ra** cho `SELECT name, price AS gia FROM products WHERE price >= 30000 ORDER BY price`:

```text
name | gia
Trà sữa | 30000
Phở | 55000
```

<details>
<summary><b>Gợi ý</b></summary>

`rs.getMetaData()` cho `getColumnCount()` và `getColumnLabel(i)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.ResultSetMetaData;
import java.sql.SQLException;
import java.util.StringJoiner;

public class Main {
    static void print(Connection con, String sql) throws SQLException {
        try (PreparedStatement ps = con.prepareStatement(sql); ResultSet rs = ps.executeQuery()) {
            ResultSetMetaData meta = rs.getMetaData();
            StringJoiner header = new StringJoiner(" | ");
            for (int i = 1; i <= meta.getColumnCount(); i++) {
                header.add(meta.getColumnLabel(i));                  // Label: lấy cả bí danh AS
            }
            System.out.println(header);
            while (rs.next()) {
                StringJoiner row = new StringJoiner(" | ");
                for (int i = 1; i <= meta.getColumnCount(); i++) {
                    row.add(String.valueOf(rs.getObject(i)));
                }
                System.out.println(row);
            }
        }
    }

    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret")) {
            print(con, "SELECT name, price AS gia FROM products WHERE price >= 30000 ORDER BY price");
        }
    }
}
```

DBeaver và MySQL Workbench hiện bảng kết quả bằng đúng cách này.

</details>

### 11.3. Khó: Mini JdbcTemplate

Viết lớp `Jdbc` có `query(sql, mapper, params...)` và `update(sql, params...)`, để người dùng không phải viết lại phần mở, đóng, đặt tham số.

**Kết quả cần in ra:**

```text
[Item[name=Trà sữa, price=30000], Item[name=Phở, price=55000]]
[Bánh mì]
1
```

<details>
<summary><b>Gợi ý</b></summary>

`mapper` là một functional interface `T map(ResultSet rs) throws SQLException`. Dùng `Function` có sẵn thì không được, vì nó không cho ném `SQLException`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;

@FunctionalInterface
interface RowMapper<T> {
    T map(ResultSet rs) throws SQLException;
}

class Jdbc {
    private final String url;
    private final String user;
    private final String password;

    Jdbc(String url, String user, String password) {
        this.url = url;
        this.user = user;
        this.password = password;
    }

    <T> List<T> query(String sql, RowMapper<T> mapper, Object... params) {
        return execute(sql, params, ps -> {
            try (ResultSet rs = ps.executeQuery()) {
                List<T> result = new ArrayList<>();
                while (rs.next()) {
                    result.add(mapper.map(rs));
                }
                return result;
            }
        });
    }

    int update(String sql, Object... params) {
        return execute(sql, params, PreparedStatement::executeUpdate);
    }

    private interface Action<R> {
        R run(PreparedStatement ps) throws SQLException;
    }

    private <R> R execute(String sql, Object[] params, Action<R> action) {
        try (Connection con = DriverManager.getConnection(url, user, password);
             PreparedStatement ps = con.prepareStatement(sql)) {
            for (int i = 0; i < params.length; i++) {
                ps.setObject(i + 1, params[i]);
            }
            return action.run(ps);
        } catch (SQLException e) {
            throw new IllegalStateException("SQL failed: " + sql, e);
        }
    }
}

public class Main {
    record Item(String name, int price) { }

    public static void main(String[] args) {
        Jdbc jdbc = new Jdbc("jdbc:mysql://localhost:3306/shop", "app", "secret");
        System.out.println(jdbc.query("SELECT name, price FROM products WHERE price > ? ORDER BY id",
                rs -> new Item(rs.getString("name"), rs.getInt("price")), 28_000));
        System.out.println(jdbc.query("SELECT name FROM products ORDER BY price LIMIT 1", rs -> rs.getString(1)));
        System.out.println(jdbc.update("UPDATE products SET discount = ? WHERE name = ?", 10, "Trà sữa"));
    }
}
```

`JdbcTemplate` của Spring có đúng hai phương thức này, cùng cách dùng lambda như vậy.

</details>

---

## 12. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> JDBC là gì?</summary>

Bộ interface chuẩn trong gói `java.sql` để Java làm việc với database quan hệ.

</details>

<details>
<summary><b>Câu 2:</b> Driver là gì?</summary>

Thư viện của từng hãng database, cài đặt các interface của JDBC, như `mysql-connector-j`.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao đổi từ MySQL sang PostgreSQL thì code Java ít phải sửa?</summary>

Code chỉ gọi interface chuẩn. Đổi driver và URL là chính, chỉ những câu SQL riêng của từng hãng mới phải sửa.

</details>

<details>
<summary><b>Câu 4:</b> Bốn thứ chính trong một lần truy vấn?</summary>

`DriverManager` (hoặc `DataSource`), `Connection`, `PreparedStatement`, `ResultSet`.

</details>

<details>
<summary><b>Câu 5:</b> Đọc URL <code>jdbc:mysql://localhost:3306/shop</code>?</summary>

Dùng driver MySQL, tới máy `localhost`, cổng 3306, database tên `shop`.

</details>

<details>
<summary><b>Câu 6:</b> Có cần gọi <code>Class.forName</code> để nạp driver không?</summary>

Không, từ JDBC 4.0 driver trên classpath được tự tìm thấy.

</details>

### Kết nối

<details>
<summary><b>Câu 7:</b> <code>No suitable driver found</code> thường do đâu?</summary>

Thiếu thư viện driver trên classpath, hoặc gõ sai phần đầu URL.

</details>

<details>
<summary><b>Câu 8:</b> <code>Connection refused</code> khác <code>Access denied</code> thế nào?</summary>

Cái đầu là không tới được máy chủ MySQL. Cái sau là tới được nhưng sai tài khoản hoặc thiếu quyền.

</details>

<details>
<summary><b>Câu 9:</b> Ứng dụng trong Docker Compose nối tới <code>localhost:3306</code> không được, vì sao?</summary>

`localhost` bên trong container là chính container đó. Phải dùng tên dịch vụ, như `db:3306`.

</details>

<details>
<summary><b>Câu 10:</b> Mật khẩu database nên để ở đâu?</summary>

Biến môi trường hoặc nơi giữ bí mật, không ghi trong code rồi đưa lên Git.

</details>

### Đọc

<details>
<summary><b>Câu 11:</b> Con trỏ của <code>ResultSet</code> ban đầu ở đâu?</summary>

Trước dòng đầu tiên. Phải gọi `next()` mới tới dòng một.

</details>

<details>
<summary><b>Câu 12:</b> <code>rs.next()</code> trả về gì?</summary>

`true` nếu còn dòng để đọc, `false` nếu đã hết.

</details>

<details>
<summary><b>Câu 13:</b> Vị trí cột và tham số đếm từ mấy?</summary>

Từ 1.

</details>

<details>
<summary><b>Câu 14:</b> <code>rs.getInt</code> gặp <code>NULL</code> thì trả về gì?</summary>

0. Dùng `getObject(cột, Integer.class)` hoặc kiểm tra `wasNull()` để phân biệt.

</details>

<details>
<summary><b>Câu 15:</b> Lấy cột <code>DATE</code> thành <code>LocalDate</code> thế nào?</summary>

`rs.getObject("added_on", LocalDate.class)`.

</details>

<details>
<summary><b>Câu 16:</b> <code>SELECT SUM(price)</code> trên bảng rỗng trả về mấy dòng?</summary>

Một dòng, giá trị là `NULL`.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao không nên trả <code>ResultSet</code> ra khỏi phương thức?</summary>

Khi `Connection` đóng, `ResultSet` cũng đóng theo. Hãy chuyển thành danh sách đối tượng trước.

</details>

<details>
<summary><b>Câu 18:</b> <code>ResultSet</code> của MySQL có nạp hết dữ liệu vào bộ nhớ không?</summary>

Mặc định là có. Bảng lớn thì phân trang bằng `LIMIT` hoặc bật chế độ đọc dần.

</details>

### Ghi

<details>
<summary><b>Câu 19:</b> <code>executeQuery</code> và <code>executeUpdate</code> khác nhau thế nào?</summary>

Cái đầu cho `SELECT`, trả về `ResultSet`. Cái sau cho câu lệnh ghi, trả về số dòng bị ảnh hưởng.

</details>

<details>
<summary><b>Câu 20:</b> <code>UPDATE</code> với <code>id</code> không tồn tại có ném lỗi không?</summary>

Không, chỉ trả về 0. Phải tự kiểm tra để báo "không tìm thấy".

</details>

<details>
<summary><b>Câu 21:</b> Thêm trùng giá trị cột <code>UNIQUE</code> thì nhận gì?</summary>

`SQLException` với mã 1062 của MySQL và SQLState `23000`.

</details>

<details>
<summary><b>Câu 22:</b> Nên dựa vào gì để phân biệt lỗi SQL trong code?</summary>

`getErrorCode()` hoặc `getSQLState()`, không so nội dung thông báo.

</details>

### Đóng

<details>
<summary><b>Câu 23:</b> Những đối tượng nào phải đóng?</summary>

`Connection`, `PreparedStatement`, `ResultSet`. Đặt cả ba trong try-with-resources.

</details>

<details>
<summary><b>Câu 24:</b> Connection leak gây ra chuyện gì?</summary>

Kết nối bị chiếm dần tới khi `Too many connections`, mọi ứng dụng dùng chung database đều bị từ chối.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao lỗi quên đóng thường không thấy lúc phát triển?</summary>

Lúc thử chỉ chạy vài lần rồi tắt. Lên máy chủ chạy nhiều giờ mới cạn kết nối.

</details>

### Tổ chức code

<details>
<summary><b>Câu 26:</b> Lớp repository (DAO) để làm gì?</summary>

Gom mọi code JDBC vào một chỗ, bên ngoài chỉ thấy đối tượng và `Optional`.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao nên bọc <code>SQLException</code> thành lỗi unchecked?</summary>

Đa số nơi gọi không xử lý được. Bọc lại (kèm nguyên nhân gốc) thì chữ ký phương thức gọn, và một nơi chung lo báo lỗi.

</details>

<details>
<summary><b>Câu 28:</b> <code>DataSource</code> khác <code>DriverManager</code> thế nào?</summary>

`DriverManager` mở kết nối mới mỗi lần. `DataSource` thường có bể kết nối phía sau, dùng lại kết nối cũ.

</details>

<details>
<summary><b>Câu 29:</b> Hibernate và JDBC liên quan thế nào?</summary>

Hibernate dựng câu SQL từ đối tượng rồi gọi JDBC để chạy. Lỗi SQL của nó bắt nguồn từ JDBC.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao nên ghi rõ tên cột thay cho <code>SELECT *</code>?</summary>

Kết quả không đổi khi bảng thêm cột, đọc code biết cần gì, và không kéo về dữ liệu thừa.

</details>

---

| [« Phần Reflection: Dynamic proxy](../annotations-and-reflection/03-dynamic-proxy.md) | [Về đầu trang](#bài-1-kết-nối-và-truy-vấn-database-jdbc) | [Bài 2: PreparedStatement »](./02-prepared-statement.md) |
| :--- | :---: | ---: |
