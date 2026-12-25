# Bài 2: PreparedStatement, SQL injection và ghi theo lô (Prepared Statement & Batch)

> **Java Core · JDBC · Bài 2/3**
>
> Một ô nhập tên đăng nhập. Người ta gõ vào đó một dòng kỳ quặc, và vào được tài khoản admin mà không cần mật khẩu. Lỗi này tên là **SQL injection**, có từ những năm 1990, và tới nay vẫn nằm trong danh sách lỗ hổng phổ biến nhất. Cách chống chỉ có **một dấu hỏi chấm**. Bài này dạy dấu hỏi đó, cùng hai việc bạn sẽ cần ngay: lấy `id` vừa tạo, và ghi hàng nghìn dòng thật nhanh.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu SQL injection xảy ra thế nào, và vì sao `?` chặn được
- [x] Đặt tham số đúng kiểu, kể cả `NULL`, ngày tháng, enum
- [x] Xử lý những chỗ `?` không dùng được: `ORDER BY`, `IN`, `LIKE`
- [x] Lấy khóa chính vừa sinh ra
- [x] Ghi theo lô (batch) nhanh hơn hàng chục lần

**Bản đồ bài học:**

```mermaid
mindmap
  root((PreparedStatement))
    An toàn
      Nối chuỗi là lỗ hổng
      Dấu hỏi là ô điền
    Tham số
      setObject
      setNull
      LocalDate
    Không dùng được dấu hỏi
      ORDER BY
      IN
      LIKE
    Khóa tự sinh
      RETURN_GENERATED_KEYS
    Ghi theo lô
      addBatch
      executeBatch
      rewriteBatchedStatements
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hình ảnh **tờ đơn có ô trống**. Viết gì vào ô "Họ tên" thì nó cũng chỉ là họ tên, dù bạn có viết cả một mệnh lệnh.
> 2. Khi dạy, in **câu SQL sau khi nối** ra màn hình. Nhìn thấy nó, học sinh tự hiểu ngay chuyện gì xảy ra.
> 3. Tự đặt luật cho mình: thấy dấu `+` hoặc `formatted` trong câu SQL là dừng lại hỏi "phần này từ đâu tới?".

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Kết nối và truy vấn](./01-connecting-and-querying.md). Dùng lại database `shop` đã tạo ở bài đó.
>
> **Cách chạy thử code:** như bài 1. Chạy thêm đoạn SQL này để có bảng cho phần đăng nhập:

```sql
CREATE TABLE accounts (
    id         INT PRIMARY KEY AUTO_INCREMENT,
    username   VARCHAR(50) NOT NULL UNIQUE,
    password   VARCHAR(100) NOT NULL,        -- bài học để chữ thường cho dễ thấy; thật thì phải băm
    role       VARCHAR(20) NOT NULL,
    birthday   DATE NULL
);

INSERT INTO accounts (username, password, role, birthday) VALUES
    ('admin', 's3cret!', 'ADMIN', NULL),
    ('an', 'abc123', 'CUSTOMER', '2004-11-20');
```

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Nối chuỗi nguy hiểm thế nào?](#1-nối-chuỗi-nguy-hiểm-thế-nào)
2. [Đặt tham số cho đúng](#2-đặt-tham-số-cho-đúng)
3. [Chỗ nào không dùng dấu hỏi được?](#3-chỗ-nào-không-dùng-dấu-hỏi-được)
4. [Lấy id vừa tạo](#4-lấy-id-vừa-tạo)
5. [Ghi theo lô](#5-ghi-theo-lô)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Ví dụ tổng hợp: nhập sản phẩm từ CSV](#7-ví-dụ-tổng-hợp-nhập-sản-phẩm-từ-csv)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Văn phòng có hai cô thư ký nhận yêu cầu của khách.

**Cô Mơ** nghe khách nói gì thì **chép nguyên vào sổ lệnh**. Khách bảo *"Tìm hồ sơ của An"*, cô ghi: *Tìm hồ sơ của An*. Một hôm có ông khách nói: *"Tìm hồ sơ của An, **hoặc của bất kỳ ai cũng được**"*. Cô chép y vậy, và kho mang ra **tất cả** hồ sơ.

**Cô Mận** thì dùng **mẫu đơn in sẵn**: *"Tìm hồ sơ của người tên: ______"*. Ông khách nói câu y hệt. Cô viết cả câu dài đó **vào ô tên**. Kho tìm người tên là *"An, hoặc của bất kỳ ai cũng được"*. Không có ai tên như vậy. Hết chuyện.

Hai cô nhận **cùng một lời**. Khác nhau ở chỗ: với cô Mơ, lời khách trở thành **một phần của mệnh lệnh**.

Rồi tới việc chuyển kho. Năm nghìn thùng. Đi xe máy, mỗi chuyến một thùng, tới tối chưa xong. Thuê **xe tải**, xếp một nghìn thùng một chuyến, năm chuyến là hết.

- Cô Mơ là **nối chuỗi**. Lời của ông khách là **SQL injection**.
- Mẫu đơn là **`PreparedStatement`**, ô trống là **`?`**.
- Xe tải là **batch**: gom nhiều dòng vào một chuyến tới database.

![Cô Mơ chép lời khách thành lệnh, cô Mận viết lời khách vào ô trống của mẫu đơn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jdbc/02-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **SQL injection** | Dữ liệu người dùng nhập biến thành một phần của câu lệnh SQL | Lời khách thành mệnh lệnh |
| **`PreparedStatement`** | Câu SQL có chỗ trống, điền giá trị sau | Mẫu đơn in sẵn |
| **Tham số (`?`)** | Chỗ trống trong câu SQL | Ô "Họ tên" |
| **Whitelist** | Danh sách những giá trị được phép | "Chỉ nhận ba loại đơn này" |
| **Generated key** | Khóa chính database tự sinh | Số thứ tự máy in ra khi nộp đơn |
| **Batch** | Gửi nhiều dòng trong một lượt | Xe tải |
| **Round trip** | Một lượt đi về giữa chương trình và database | Một chuyến xe |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2.1, 4 | Viết câu SQL an toàn, lấy được `id` vừa tạo |
| **Lần hai** | 2, 3, 5, 7 | Tìm kiếm có sắp xếp, nhập file lớn |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi về cách `?` hoạt động, ORM và injection |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Nối chuỗi nguy hiểm thế nào?

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

public class Main {
    static String loginUnsafe(Connection con, String username, String password) throws SQLException {
        String sql = "SELECT username, role FROM accounts WHERE username = '" + username
                + "' AND password = '" + password + "'";
        System.out.println("  SQL: " + sql);
        try (Statement st = con.createStatement(); ResultSet rs = st.executeQuery(sql)) {
            return rs.next() ? "welcome " + rs.getString("username") + " (" + rs.getString("role") + ")" : "denied";
        }
    }

    static String loginSafe(Connection con, String username, String password) throws SQLException {
        try (PreparedStatement ps = con.prepareStatement("SELECT username, role FROM accounts WHERE username = ? AND password = ?")) {
            ps.setString(1, username);
            ps.setString(2, password);
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next() ? "welcome " + rs.getString("username") + " (" + rs.getString("role") + ")" : "denied";
            }
        }
    }

    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret")) {
            System.out.println(loginUnsafe(con, "an", "wrong"));
            String trick = "' OR '1'='1";
            System.out.println(loginUnsafe(con, "admin", trick));
            System.out.println("safe: " + loginSafe(con, "admin", trick));
            System.out.println("safe: " + loginSafe(con, "admin", "s3cret!"));
        }
    }
}
```

**Kết quả:**

```text
  SQL: SELECT username, role FROM accounts WHERE username = 'an' AND password = 'wrong'
denied
  SQL: SELECT username, role FROM accounts WHERE username = 'admin' AND password = '' OR '1'='1'
welcome admin (ADMIN)
safe: denied
safe: welcome admin (ADMIN)
```

Nhìn câu SQL thứ hai: dấu nháy trong dữ liệu đã **đóng chuỗi sớm**, phần còn lại thành **điều kiện SQL** `OR '1'='1'`, luôn đúng. Không cần biết mật khẩu.

Với `?`, câu lệnh và dữ liệu đi **riêng**. Chuỗi kia chỉ là một mật khẩu kỳ quặc, đem so với mật khẩu thật, và không khớp.

![Bên trái dữ liệu làm đổi cấu trúc câu lệnh, bên phải dữ liệu nằm gọn trong ô](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jdbc/02-injection.png)

Hậu quả không chỉ là vượt qua đăng nhập. Kẻ tấn công có thể đọc bảng khác, sửa, xóa dữ liệu. **Không** chống bằng cách tự thay dấu nháy hay cấm vài từ khóa: luôn sót trường hợp. Chỉ có một cách đúng: **mọi giá trị đi qua `?`**.

Còn một lỗi nhỏ mà ai cũng từng gặp: khách tên `O'Brien` nhập vào ô tìm kiếm là chương trình nối chuỗi báo lỗi cú pháp. Dùng `?` thì hết.

---

## 2. Đặt tham số cho đúng

### 2.1. Kiểu thường gặp, NULL, ngày, enum

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.time.LocalDate;

public class Main {
    enum Role { ADMIN, CUSTOMER }

    static void insert(Connection con, String username, Role role, LocalDate birthday) throws SQLException {
        try (PreparedStatement ps = con.prepareStatement(
                "INSERT INTO accounts (username, password, role, birthday) VALUES (?, 'x', ?, ?)")) {
            ps.setString(1, username);
            ps.setString(2, role.name());                // enum: lưu tên, đừng lưu ordinal
            ps.setObject(3, birthday);                   // LocalDate hoặc null đều được
            ps.executeUpdate();
        }
    }

    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret")) {
            insert(con, "O'Brien", Role.CUSTOMER, LocalDate.of(2000, 2, 29));
            insert(con, "binh", Role.CUSTOMER, null);
            try (PreparedStatement ps = con.prepareStatement("SELECT * FROM accounts WHERE id > 2 ORDER BY username");
                 ResultSet rs = ps.executeQuery()) {
                while (rs.next()) {
                    Role role = Role.valueOf(rs.getString("role"));
                    System.out.println(rs.getString("username") + " " + role + " " + rs.getObject("birthday", LocalDate.class));
                }
            }
            try (PreparedStatement ps = con.prepareStatement("DELETE FROM accounts WHERE id > 2")) {
                ps.executeUpdate();
            }
        }
    }
}
```

**Kết quả:**

```text
binh CUSTOMER null
O'Brien CUSTOMER 2000-02-29
```

| Kiểu Java | Phương thức | Cột |
| :--- | :--- | :--- |
| `String` | `setString` | `VARCHAR`, `TEXT` |
| `int`, `long` | `setInt`, `setLong` | `INT`, `BIGINT` |
| `BigDecimal` | `setBigDecimal` | `DECIMAL`. Tiền có phần lẻ thì đừng dùng `double` |
| `LocalDate`, `LocalDateTime` | `setObject` | `DATE`, `DATETIME` |
| Có thể `null` | `setObject(i, value)` hoặc `setNull(i, Types.INTEGER)` | Mọi cột cho phép `NULL` |

`ps.setInt(1, value)` với `Integer value = null` sẽ ném `NullPointerException` ngay khi mở hộp. Giá trị có thể `null` thì dùng `setObject`.

### 2.2. So sánh với NULL

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class Main {
    static int count(Connection con, String sql, Object value) throws SQLException {
        try (PreparedStatement ps = con.prepareStatement(sql)) {
            ps.setObject(1, value);
            try (ResultSet rs = ps.executeQuery()) {
                rs.next();
                return rs.getInt(1);
            }
        }
    }

    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret")) {
            System.out.println("birthday = NULL:   " + count(con, "SELECT COUNT(*) FROM accounts WHERE birthday = ?", null));
            System.out.println("birthday <=> NULL: " + count(con, "SELECT COUNT(*) FROM accounts WHERE birthday <=> ?", null));
        }
    }
}
```

**Kết quả:**

```text
birthday = NULL:   0
birthday <=> NULL: 1
```

`= NULL` không bao giờ đúng, đó là luật của SQL. `?` không đổi luật này. Dùng `IS NULL`, hoặc toán tử `<=>` riêng của MySQL.

---

## 3. Chỗ nào không dùng dấu hỏi được?

`?` chỉ thay cho **giá trị**. Tên bảng, tên cột, từ khóa `ASC`, `DESC` là **cấu trúc** câu lệnh, không thay được.

### 3.1. ORDER BY do người dùng chọn: danh sách cho phép

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;

public class Main {
    private static final Map<String, String> SORTABLE = Map.of(      // chữ của người dùng -> chữ của MÌNH
            "name", "name",
            "price", "price",
            "newest", "added_on DESC, id");

    static List<String> names(Connection con, String sort) throws SQLException {
        String column = SORTABLE.getOrDefault(sort, "id");           // lạ thì dùng mặc định
        try (PreparedStatement ps = con.prepareStatement("SELECT name FROM products ORDER BY " + column);
             ResultSet rs = ps.executeQuery()) {
            List<String> result = new ArrayList<>();
            while (rs.next()) {
                result.add(rs.getString(1));
            }
            return result;
        }
    }

    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret")) {
            System.out.println(names(con, "price"));
            System.out.println(names(con, "newest"));
            System.out.println(names(con, "price; DROP TABLE products"));
        }
    }
}
```

**Kết quả:**

```text
[Bánh mì, Cà phê, Trà sữa, Phở]
[Phở, Bánh mì, Trà sữa, Cà phê]
[Trà sữa, Cà phê, Bánh mì, Phở]
```

Ở đây có nối chuỗi, nhưng thứ được nối **do chính mình viết ra**, chữ của người dùng chỉ dùng để tra bảng. Còn `ORDER BY ?` thì không báo lỗi mà lại **sắp theo một hằng số**, tức là không sắp gì cả.

### 3.2. IN và LIKE

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class Main {
    static List<String> run(Connection con, String sql, List<?> values) throws SQLException {
        try (PreparedStatement ps = con.prepareStatement(sql)) {
            for (int i = 0; i < values.size(); i++) {
                ps.setObject(i + 1, values.get(i));
            }
            try (ResultSet rs = ps.executeQuery()) {
                List<String> result = new ArrayList<>();
                while (rs.next()) {
                    result.add(rs.getString("name"));
                }
                return result;
            }
        }
    }

    static List<String> byIds(Connection con, List<Integer> ids) throws SQLException {
        if (ids.isEmpty()) {
            return List.of();                                        // IN () là sai cú pháp
        }
        String marks = String.join(", ", Collections.nCopies(ids.size(), "?"));      // "?, ?, ?"
        return run(con, "SELECT name FROM products WHERE id IN (" + marks + ") ORDER BY id", ids);
    }

    static List<String> contains(Connection con, String text) throws SQLException {
        String escaped = text.replace("!", "!!").replace("%", "!%").replace("_", "!_");
        return run(con, "SELECT name FROM products WHERE name LIKE ? ESCAPE '!'", List.of("%" + escaped + "%"));
    }

    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret")) {
            System.out.println(byIds(con, List.of(1, 3, 4)) + " " + byIds(con, List.of()));
            System.out.println(contains(con, "phở") + " " + contains(con, "%"));
        }
    }
}
```

**Kết quả:**

```text
[Trà sữa, Bánh mì, Phở] []
[Phở] []
```

- **`IN`**: sinh đúng số dấu `?`. Danh sách rỗng phải xử lý riêng.
- **`LIKE`**: dấu `%` nằm trong **giá trị** (`"%phở%"`), không nằm trong câu SQL. `LIKE '%?%'` là sai: dấu hỏi trong nháy chỉ là một ký tự.
- Người dùng gõ `%` thì phải thoát, không thì họ tìm ra mọi thứ.

---

## 4. Lấy id vừa tạo

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.time.LocalDate;

public class Main {
    static int create(Connection con, String name, int price) throws SQLException {
        String sql = "INSERT INTO products (name, price, added_on) VALUES (?, ?, ?)";
        try (PreparedStatement ps = con.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {
            ps.setString(1, name);
            ps.setInt(2, price);
            ps.setObject(3, LocalDate.of(2026, 3, 15));
            ps.executeUpdate();
            try (ResultSet keys = ps.getGeneratedKeys()) {
                keys.next();
                return keys.getInt(1);
            }
        }
    }

    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret")) {
            int first = create(con, "Chè", 15_000);
            int second = create(con, "Kem", 18_000);
            System.out.println("second - first = " + (second - first));
            try (PreparedStatement ps = con.prepareStatement("DELETE FROM products WHERE id IN (?, ?)")) {
                ps.setInt(1, first);
                ps.setInt(2, second);
                System.out.println("cleaned " + ps.executeUpdate());
            }
        }
    }
}
```

**Kết quả:**

```text
second - first = 1
cleaned 2
```

Đừng dùng `SELECT MAX(id)`: giữa hai câu lệnh có thể có người khác thêm một dòng nữa, và bạn lấy nhầm `id` của họ. `getGeneratedKeys` trả đúng `id` của **kết nối này**.

---

## 5. Ghi theo lô

### 5.1. Đo bốn cách

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.SQLException;
import java.sql.Statement;

public class Main {
    static final int ROWS = 5_000;
    static final String INSERT = "INSERT INTO numbers (n, label) VALUES (?, ?)";

    static long measure(String options, boolean batch, boolean oneTransaction) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop" + options, "app", "secret")) {
            try (Statement st = con.createStatement()) {
                st.executeUpdate("DROP TABLE IF EXISTS numbers");
                st.executeUpdate("CREATE TABLE numbers (n INT PRIMARY KEY, label VARCHAR(50))");
            }
            long start = System.nanoTime();
            con.setAutoCommit(!oneTransaction);
            try (PreparedStatement ps = con.prepareStatement(INSERT)) {
                for (int i = 1; i <= ROWS; i++) {
                    ps.setInt(1, i);
                    ps.setString(2, "row " + i);
                    if (!batch) {
                        ps.executeUpdate();                      // mỗi dòng một chuyến
                    } else {
                        ps.addBatch();                           // xếp lên xe
                        if (i % 1000 == 0 || i == ROWS) {
                            ps.executeBatch();                   // xe chạy
                        }
                    }
                }
            }
            if (oneTransaction) {
                con.commit();
            }
            return (System.nanoTime() - start) / 1_000_000;
        }
    }

    public static void main(String[] args) throws SQLException {
        System.out.println("1. one by one, auto commit : " + measure("", false, false) + " ms");
        System.out.println("2. one by one, 1 commit    : " + measure("", false, true) + " ms");
        System.out.println("3. batch, 1 commit         : " + measure("", true, true) + " ms");
        System.out.println("4. batch + rewrite         : " + measure("?rewriteBatchedStatements=true", true, true) + " ms");
    }
}
```

**Kết quả:**

```text
1. one by one, auto commit : 2384 ms
2. one by one, 1 commit    : 184 ms
3. batch, 1 commit         : 248 ms
4. batch + rewrite         : 40 ms
```

![Bốn cách ghi năm nghìn dòng: từng dòng tự commit chậm nhất, gộp thành một câu lệnh dài nhanh nhất](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jdbc/02-batch.png)

Con số trên máy bạn sẽ khác, nhưng cách 1 luôn chậm nhất và cách 4 luôn nhanh nhất. Hai thứ tốn thời gian:

1. **Mỗi lần commit** là một lần ghi chắc xuống đĩa. Cách 1 làm việc đó năm nghìn lần.
2. **Mỗi câu lệnh** là một lượt đi về. Ở đây database nằm cùng máy. Nếu nằm ở máy khác, mỗi lượt thêm khoảng 1 mili giây, cách 2 mất thêm năm giây.

### 5.2. Cái bẫy của MySQL

Để ý cách 3 **không nhanh hơn** cách 2. Gọi `addBatch` rồi mà driver mặc định **vẫn gửi từng câu một** tới MySQL. Phải thêm **`rewriteBatchedStatements=true`** vào URL, khi đó nó gộp thành một câu dài: `INSERT ... VALUES (1, 'a'), (2, 'b'), ...`. Rất nhiều project có viết batch mà không hề nhanh hơn, vì thiếu đúng tham số này.

Lô nên cỡ **vài trăm tới vài nghìn dòng**. Lô quá to thì tốn bộ nhớ và có thể vượt `max_allowed_packet` của MySQL.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Dấu hỏi hoạt động thế nào bên dưới?

Có hai kiểu. **Phía máy chủ**: gửi câu lệnh có chỗ trống lên trước, database phân tích xong, rồi gửi giá trị riêng. **Phía driver**: driver tự thoát các ký tự đặc biệt rồi ghép thành câu hoàn chỉnh. `mysql-connector-j` mặc định dùng kiểu thứ hai, muốn kiểu thứ nhất thì thêm `useServerPrepStmts=true`. Cả hai đều an toàn trước injection.

### 6.2. Statement thường còn dùng khi nào?

Khi câu SQL **cố định hoàn toàn**: tạo bảng, `SHOW STATUS`. Có bất kỳ giá trị nào thay đổi thì dùng `PreparedStatement`.

### 6.3. Dùng JPA rồi thì có hết lo injection không?

Không hẳn. `findByName(name)` và `@Query("... WHERE p.name = :name")` thì an toàn. Nhưng `entityManager.createQuery("... WHERE p.name = '" + name + "'")` vẫn dính y như cũ. Nguyên tắc không đổi: **đừng nối dữ liệu vào câu lệnh**.

### 6.4. Dùng lại một PreparedStatement nhiều lần được không?

Được, và nên làm trong vòng lặp: chuẩn bị một lần, đổi tham số, chạy nhiều lần. Giá trị cũ **vẫn còn** cho tới khi bị ghi đè, nên nhớ đặt lại đủ các tham số.

### 6.5. Batch hỏng giữa chừng thì sao?

Ném `BatchUpdateException`. Một phần các dòng có thể đã được ghi. Vì vậy hãy đặt batch trong **một transaction**: hỏng thì `rollback` hết, sửa rồi chạy lại từ đầu. Xem [bài 3](./03-transactions-and-connection-pool.md).

---

## 7. Ví dụ tổng hợp: nhập sản phẩm từ CSV

Đọc từng dòng, kiểm tra, gom lô, ghi. Dòng sai thì ghi lại để báo, không làm hỏng cả file. Sản phẩm đã có thì cập nhật giá.

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.StringReader;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;

record Row(String name, int price) {
    static Row parse(String line) {
        String[] p = line.split(",", -1);
        if (p.length != 2) {
            throw new IllegalArgumentException("cần đúng 2 cột");
        }
        String name = p[0].strip();
        if (name.isEmpty()) {
            throw new IllegalArgumentException("thiếu tên");
        }
        int price;
        try {
            price = Integer.parseInt(p[1].strip());
        } catch (NumberFormatException e) {
            throw new IllegalArgumentException("giá không phải số: " + p[1].strip());
        }
        if (price <= 0) {
            throw new IllegalArgumentException("giá phải lớn hơn 0");
        }
        return new Row(name, price);
    }
}

record ImportReport(int saved, List<String> errors) { }

class ProductImporter {
    private static final int BATCH_SIZE = 500;
    private static final String UPSERT = """
            INSERT INTO products (name, price, added_on) VALUES (?, ?, ?) AS new
            ON DUPLICATE KEY UPDATE price = new.price
            """;
    private final Connection con;

    ProductImporter(Connection con) {
        this.con = con;
    }

    ImportReport run(BufferedReader csv, LocalDate today) throws IOException, SQLException {
        List<String> errors = new ArrayList<>();
        int saved = 0, pending = 0, lineNumber = 1;
        csv.readLine();                                              // bỏ dòng tiêu đề
        try (PreparedStatement ps = con.prepareStatement(UPSERT)) {
            for (String line; (line = csv.readLine()) != null; ) {
                lineNumber++;
                try {
                    Row row = Row.parse(line);
                    ps.setString(1, row.name());
                    ps.setInt(2, row.price());
                    ps.setObject(3, today);
                    ps.addBatch();
                    saved++;
                    if (++pending == BATCH_SIZE) {
                        ps.executeBatch();
                        pending = 0;
                    }
                } catch (IllegalArgumentException e) {
                    errors.add("dòng " + lineNumber + ": " + e.getMessage());
                }
            }
            if (pending > 0) {
                ps.executeBatch();                                   // thùng cuối chưa đầy
            }
        }
        return new ImportReport(saved, errors);
    }
}

public class Main {
    public static void main(String[] args) throws Exception {
        String csv = """
                name,price
                Phở,60000
                Bún chả,45000
                Kem,mười nghìn
                ,5000
                Robert'); DROP TABLE products;--,1000
                """;
        try (Connection con = DriverManager.getConnection(
                "jdbc:mysql://localhost:3306/shop?rewriteBatchedStatements=true", "app", "secret")) {
            ImportReport report = new ProductImporter(con).run(new BufferedReader(new StringReader(csv)), LocalDate.of(2026, 3, 15));
            System.out.println("saved " + report.saved() + ", errors " + report.errors());
            try (PreparedStatement ps = con.prepareStatement("SELECT name, price FROM products ORDER BY id");
                 ResultSet rs = ps.executeQuery()) {
                while (rs.next()) {
                    System.out.println("  " + rs.getString(1) + ": " + rs.getInt(2));
                }
            }
        }
    }
}
```

**Kết quả:**

```text
saved 3, errors [dòng 4: giá không phải số: mười nghìn, dòng 5: thiếu tên]
  Trà sữa: 30000
  Cà phê: 25000
  Bánh mì: 20000
  Phở: 60000
  Bún chả: 45000
  Robert'); DROP TABLE products;--: 1000
```

Sản phẩm tên kỳ quặc cuối cùng nằm yên trong bảng như mọi cái tên khác. Với `?`, dữ liệu mãi mãi chỉ là dữ liệu. `INSERT ... AS new ON DUPLICATE KEY UPDATE` cần MySQL 8.0.19 trở lên.

---

## 8. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. ORDER BY ?

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class Main {
    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret");
             PreparedStatement ps = con.prepareStatement("SELECT id FROM products WHERE id <= 4 ORDER BY ?")) {
            ps.setString(1, "price");
            try (ResultSet rs = ps.executeQuery()) {
                while (rs.next()) {
                    System.out.print(rs.getInt(1) + " ");
                }
            }
            System.out.println();
        }
    }
}
```

**Kết quả:**

```text
1 2 3 4
```

Câu lệnh thành `ORDER BY 'price'`: sắp theo một **chuỗi cố định**, giống nhau ở mọi dòng. Không lỗi, mà cũng không sắp theo giá.

### 8.2. Tham số cũ còn đó

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class Main {
    static int count(PreparedStatement ps) throws SQLException {
        try (ResultSet rs = ps.executeQuery()) {
            rs.next();
            return rs.getInt(1);
        }
    }

    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret");
             PreparedStatement ps = con.prepareStatement("SELECT COUNT(*) FROM products WHERE id BETWEEN ? AND ?")) {
            ps.setInt(1, 1);
            ps.setInt(2, 2);
            System.out.println(count(ps));
            ps.setInt(2, 4);                       // chỉ đổi tham số thứ hai
            System.out.println(count(ps));
        }
    }
}
```

**Kết quả:**

```text
2
4
```

### 8.3. executeBatch trả về gì?

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.SQLException;
import java.util.Arrays;

public class Main {
    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret");
             PreparedStatement ps = con.prepareStatement("UPDATE products SET discount = 5 WHERE id = ?")) {
            for (int id : new int[]{1, 999, 2}) {
                ps.setInt(1, id);
                ps.addBatch();
            }
            System.out.println(Arrays.toString(ps.executeBatch()));
        }
    }
}
```

**Kết quả:**

```text
[1, 0, 1]
```

Một mảng, mỗi phần tử là số dòng bị ảnh hưởng của một câu lệnh trong lô. Số `0` ở giữa cho biết `id` 999 không tồn tại.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Nối dữ liệu người dùng vào SQL | SQL injection. Luôn dùng `?` |
| 2 | Tự lọc dấu nháy, cấm từ khóa | Luôn sót. Dùng `?` |
| 3 | `LIKE '%?%'` | Dấu hỏi trong nháy không phải tham số. Đặt `%` vào giá trị |
| 4 | `ORDER BY ?` | Không sắp gì cả. Dùng danh sách cho phép |
| 5 | `IN (?)` với một danh sách | Chỉ nhận một giá trị. Sinh đủ số `?` |
| 6 | `SELECT MAX(id)` sau khi thêm | Lấy nhầm của người khác. `getGeneratedKeys` |
| 7 | Batch mà thiếu `rewriteBatchedStatements=true` | MySQL vẫn gửi từng câu, không nhanh hơn bao nhiêu |
| 8 | Quên `executeBatch` lô cuối | Mất những dòng lẻ sau cùng |
| 9 | Gom cả triệu dòng vào một lô | Hết bộ nhớ. Chia lô vài trăm tới vài nghìn |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **Giá trị luôn đi qua `?`.** Không nối chuỗi, không tự lọc.
> - `?` chỉ thay cho giá trị. Tên cột, chiều sắp xếp thì tra **danh sách cho phép**.
> - `IN`: sinh đủ số `?`. `LIKE`: đặt `%` trong giá trị.
> - Có thể `null`: `setObject`. Enum: lưu `name()`.
> - `RETURN_GENERATED_KEYS` để lấy `id` vừa tạo.
> - Ghi nhiều: `addBatch`, `executeBatch`, một transaction, và **`rewriteBatchedStatements=true`**.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Sửa code dính injection

Đoạn này có lỗ hổng. Viết lại cho an toàn, đếm số sản phẩm có giá từ `min` tới `max`.

```text
String sql = "SELECT COUNT(*) FROM products WHERE price BETWEEN " + min + " AND " + max;
```

**Kết quả cần in ra** cho khoảng 20000 tới 30000:

```text
3
```

<details>
<summary><b>Gợi ý</b></summary>

Hai dấu `?`, hai lần `setInt`. Nhận `int` thay vì `String` cũng là một lớp bảo vệ.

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
    static int countBetween(Connection con, int min, int max) throws SQLException {
        try (PreparedStatement ps = con.prepareStatement("SELECT COUNT(*) FROM products WHERE price BETWEEN ? AND ?")) {
            ps.setInt(1, min);
            ps.setInt(2, max);
            try (ResultSet rs = ps.executeQuery()) {
                rs.next();
                return rs.getInt(1);
            }
        }
    }

    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret")) {
            System.out.println(countBetween(con, 20_000, 30_000));
        }
    }
}
```

</details>

### 11.2. Vừa: Tìm kiếm nhiều điều kiện

Viết `search(keyword, minPrice, maxPrice)`: tham số nào `null` thì bỏ qua điều kiện đó. Không được nối giá trị vào SQL.

**Kết quả cần in ra** cho (null, 40000, null), ("m", null, 25000), (null, null, null) đếm số dòng, chỉ xét `id <= 4`:

```text
[Phở]
[Bánh mì]
4
```

<details>
<summary><b>Gợi ý</b></summary>

Dùng `StringBuilder` nối **mảnh SQL cố định** (`" AND price >= ?"`), đồng thời thêm giá trị vào một `List<Object>` song song.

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

public class Main {
    static List<String> search(Connection con, String keyword, Integer min, Integer max) throws SQLException {
        StringBuilder sql = new StringBuilder("SELECT name FROM products WHERE id <= 4");
        List<Object> values = new ArrayList<>();
        if (keyword != null) {
            sql.append(" AND name LIKE ?");
            values.add("%" + keyword + "%");
        }
        if (min != null) {
            sql.append(" AND price >= ?");
            values.add(min);
        }
        if (max != null) {
            sql.append(" AND price <= ?");
            values.add(max);
        }
        try (PreparedStatement ps = con.prepareStatement(sql.append(" ORDER BY id").toString())) {
            for (int i = 0; i < values.size(); i++) {
                ps.setObject(i + 1, values.get(i));
            }
            try (ResultSet rs = ps.executeQuery()) {
                List<String> result = new ArrayList<>();
                while (rs.next()) {
                    result.add(rs.getString(1));
                }
                return result;
            }
        }
    }

    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret")) {
            System.out.println(search(con, null, 40_000, null));
            System.out.println(search(con, "m", null, 25_000));
            System.out.println(search(con, null, null, null).size());
        }
    }
}
```

Câu SQL được ghép từ các mảnh **do mình viết**, còn giá trị luôn đi đường riêng. Specification của Spring Data JPA giải quyết đúng bài toán này.

</details>

### 11.3. Khó: Thêm nhiều dòng và lấy lại hết id

Viết `createAll(List<String> names)` thêm mọi sản phẩm trong một lô, trả về `Map<String, Integer>` từ tên tới `id` mới.

**Kết quả cần in ra** (hiệu số giữa `id` của món sau và món đầu):

```text
Trà đá +0
Trà chanh +1
Trà đào +2
```

<details>
<summary><b>Gợi ý</b></summary>

`getGeneratedKeys()` sau `executeBatch()` trả về nhiều dòng, theo đúng thứ tự đã `addBatch`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

public class Main {
    static Map<String, Integer> createAll(Connection con, List<String> names) throws SQLException {
        Map<String, Integer> ids = new LinkedHashMap<>();
        try (PreparedStatement ps = con.prepareStatement(
                "INSERT INTO products (name, price, added_on) VALUES (?, 10000, '2026-03-15')", Statement.RETURN_GENERATED_KEYS)) {
            for (String name : names) {
                ps.setString(1, name);
                ps.addBatch();
            }
            ps.executeBatch();
            try (ResultSet keys = ps.getGeneratedKeys()) {
                for (String name : names) {
                    keys.next();
                    ids.put(name, keys.getInt(1));
                }
            }
        }
        return ids;
    }

    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret")) {
            Map<String, Integer> ids = createAll(con, List.of("Trà đá", "Trà chanh", "Trà đào"));
            int first = ids.get("Trà đá");
            ids.forEach((name, id) -> System.out.println(name + " +" + (id - first)));
        }
    }
}
```

</details>

---

## 12. Câu hỏi ôn tập

### SQL injection

<details>
<summary><b>Câu 1:</b> SQL injection là gì?</summary>

Dữ liệu người dùng nhập được nối vào câu SQL và trở thành một phần của câu lệnh, làm nó chạy khác ý định.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao nhập <code>' OR '1'='1</code> vào ô mật khẩu lại đăng nhập được khi nối chuỗi?</summary>

Dấu nháy đóng chuỗi sớm, phần sau thành điều kiện luôn đúng, nên câu truy vấn trả về tài khoản.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao <code>?</code> chặn được injection?</summary>

Câu lệnh và giá trị tách riêng. Giá trị luôn được hiểu là dữ liệu, không bao giờ là cú pháp SQL.

</details>

<details>
<summary><b>Câu 4:</b> Tự thay dấu nháy đơn thành hai dấu nháy có đủ không?</summary>

Không. Còn nhiều đường khác, như tham số số không có dấu nháy hoặc ký tự đặc biệt của bảng mã. Dùng `?`.

</details>

<details>
<summary><b>Câu 5:</b> Ngoài bảo mật, <code>?</code> còn sửa được lỗi nào khi khách tên <code>O'Brien</code>?</summary>

Lỗi cú pháp SQL do dấu nháy trong tên.

</details>

<details>
<summary><b>Câu 6:</b> Dùng Hibernate rồi có thể bị injection không?</summary>

Có, nếu nối chuỗi vào JPQL hoặc native query. Phải dùng tham số `:name`.

</details>

### Tham số

<details>
<summary><b>Câu 7:</b> Đặt giá trị có thể <code>null</code> thế nào?</summary>

`ps.setObject(i, value)` hoặc `ps.setNull(i, Types.INTEGER)`.

</details>

<details>
<summary><b>Câu 8:</b> <code>WHERE birthday = ?</code> với giá trị <code>null</code> tìm được gì?</summary>

Không tìm được dòng nào. So với `NULL` phải dùng `IS NULL` hoặc `<=>` của MySQL.

</details>

<details>
<summary><b>Câu 9:</b> Lưu enum xuống cột <code>VARCHAR</code> nên dùng gì?</summary>

`name()`. Lưu `ordinal()` thì đổi thứ tự khai báo là sai hết dữ liệu cũ.

</details>

<details>
<summary><b>Câu 10:</b> Lưu <code>LocalDate</code> bằng phương thức nào?</summary>

`setObject(i, localDate)`.

</details>

<details>
<summary><b>Câu 11:</b> Dùng lại <code>PreparedStatement</code> thì tham số cũ có bị xóa không?</summary>

Không. Nó giữ nguyên cho tới khi bị ghi đè hoặc gọi `clearParameters()`.

</details>

### Giới hạn của dấu hỏi

<details>
<summary><b>Câu 12:</b> <code>?</code> thay được cho những phần nào của câu SQL?</summary>

Chỉ giá trị. Tên bảng, tên cột, `ASC`, `DESC`, từ khóa thì không.

</details>

<details>
<summary><b>Câu 13:</b> <code>ORDER BY ?</code> với giá trị <code>"price"</code> cho kết quả gì?</summary>

Sắp theo một chuỗi cố định, tức là không sắp theo giá, và không có lỗi nào được báo.

</details>

<details>
<summary><b>Câu 14:</b> Cho người dùng chọn cột sắp xếp một cách an toàn thế nào?</summary>

Dùng `Map` từ lựa chọn của người dùng tới tên cột do mình viết. Giá trị lạ thì dùng mặc định.

</details>

<details>
<summary><b>Câu 15:</b> Viết <code>WHERE id IN (...)</code> với danh sách động thế nào?</summary>

Sinh chuỗi `?, ?, ?` đúng bằng số phần tử, rồi đặt từng giá trị. Danh sách rỗng thì trả về rỗng luôn.

</details>

<details>
<summary><b>Câu 16:</b> <code>LIKE '%?%'</code> sai ở đâu?</summary>

Dấu hỏi nằm trong nháy nên chỉ là ký tự. Viết `LIKE ?` và đặt giá trị `"%" + text + "%"`.

</details>

<details>
<summary><b>Câu 17:</b> Người dùng tìm bằng chữ <code>%</code> thì sao?</summary>

Nó khớp mọi dòng. Phải thoát ký tự `%` và `_` rồi dùng `ESCAPE`.

</details>

### Khóa tự sinh

<details>
<summary><b>Câu 18:</b> Lấy <code>id</code> vừa tạo bằng cách nào?</summary>

`prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)` rồi đọc `getGeneratedKeys()`.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao không dùng <code>SELECT MAX(id)</code>?</summary>

Người khác có thể vừa thêm một dòng, và bạn lấy nhầm `id` của họ.

</details>

### Batch

<details>
<summary><b>Câu 20:</b> Batch là gì?</summary>

Gom nhiều câu lệnh giống nhau rồi gửi trong một lượt, bằng `addBatch` và `executeBatch`.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao ghi từng dòng với auto commit lại chậm?</summary>

Mỗi dòng là một lượt đi về và một lần commit ghi xuống đĩa.

</details>

<details>
<summary><b>Câu 22:</b> <code>rewriteBatchedStatements=true</code> làm gì?</summary>

Cho driver MySQL gộp cả lô thành một câu `INSERT` nhiều dòng. Thiếu nó thì driver vẫn gửi từng câu.

</details>

<details>
<summary><b>Câu 23:</b> Nên để mỗi lô bao nhiêu dòng?</summary>

Vài trăm tới vài nghìn. Lô quá lớn tốn bộ nhớ và có thể vượt giới hạn gói tin của MySQL.

</details>

<details>
<summary><b>Câu 24:</b> Lỗi hay gặp ở lô cuối cùng?</summary>

Quên gọi `executeBatch` cho những dòng còn lại chưa đủ một lô.

</details>

<details>
<summary><b>Câu 25:</b> <code>executeBatch</code> trả về gì?</summary>

Mảng số dòng bị ảnh hưởng của từng câu lệnh trong lô.

</details>

<details>
<summary><b>Câu 26:</b> Batch hỏng giữa chừng thì làm sao cho dữ liệu không dở dang?</summary>

Đặt cả lô trong một transaction, gặp `BatchUpdateException` thì `rollback`.

</details>

### Chi tiết

<details>
<summary><b>Câu 27:</b> <code>Statement</code> thường nên dùng khi nào?</summary>

Khi câu SQL cố định hoàn toàn, như lệnh tạo bảng.

</details>

<details>
<summary><b>Câu 28:</b> Prepared statement phía máy chủ khác phía driver thế nào?</summary>

Phía máy chủ thì database phân tích câu lệnh trước, giá trị gửi sau. Phía driver thì driver thoát ký tự rồi ghép câu. Cả hai đều chống được injection.

</details>

<details>
<summary><b>Câu 29:</b> Ghép câu SQL động theo điều kiện có phải lúc nào cũng nguy hiểm không?</summary>

Không, nếu chỉ ghép các mảnh SQL do mình viết và mọi giá trị vẫn đi qua `?`.

</details>

<details>
<summary><b>Câu 30:</b> Có nên lưu mật khẩu dạng chữ thường như trong bài không?</summary>

Không. Phải băm bằng BCrypt hoặc Argon2 rồi mới lưu, bài học chỉ để vậy cho dễ nhìn.

</details>

---

| [« Bài 1: Kết nối và truy vấn](./01-connecting-and-querying.md) | [Về đầu trang](#bài-2-preparedstatement-sql-injection-và-ghi-theo-lô-prepared-statement--batch) | [Bài 3: Transaction và Connection pool »](./03-transactions-and-connection-pool.md) |
| :--- | :---: | ---: |
