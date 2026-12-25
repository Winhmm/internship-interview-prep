# Bài 3: Transaction và Connection pool (Transactions & Connection Pooling)

> **Java Core · JDBC · Bài 3/3**
>
> Chuyển 100 nghìn từ ví An sang ví Bình là hai câu `UPDATE`. Chạy xong câu thứ nhất thì mất điện. An mất tiền, Bình không nhận được gì. **Transaction** sinh ra để chuyện này không xảy ra. Nửa sau của bài nói về **connection pool**: vì sao mở kết nối lại đắt, và vì sao một ứng dụng đang chạy tốt bỗng "treo" chỉ vì ai đó gọi API bên ngoài ở sai chỗ.

**Sau bài này bạn sẽ nắm được:**

- [x] Dùng `setAutoCommit(false)`, `commit`, `rollback` đúng cách
- [x] Viết một khuôn transaction dùng lại được
- [x] Tránh mất cập nhật khi nhiều người cùng sửa, xử lý deadlock
- [x] Hiểu và cấu hình connection pool với HikariCP
- [x] Biết vì sao không được gọi mạng bên trong transaction

**Bản đồ bài học:**

```mermaid
mindmap
  root((Transaction và Pool))
    Transaction
      setAutoCommit
      commit
      rollback
      Khuôn dùng lại
    Nhiều người cùng sửa
      Mất cập nhật
      UPDATE có điều kiện
      FOR UPDATE
      Deadlock và thử lại
    Connection pool
      Mượn và trả
      HikariCP
      Kích thước
    Bẫy
      Quên rollback
      Gọi mạng trong transaction
      Cạn pool
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhớ hai hình ảnh: transaction là **ghi nháp bằng bút chì**, connection pool là **bãi xe đạp cho mượn**.
> 2. Khi dạy, chạy ví dụ mất tiền ở mục 1 trước. Hỏi cả lớp: "tổng tiền trong hệ thống còn bao nhiêu?".
> 3. Với mỗi transaction bạn viết, hãy trả lời hai câu: "hỏng ở giữa thì sao?" và "nó giữ kết nối trong bao lâu?".

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 2: PreparedStatement](./02-prepared-statement.md), [Transaction trong SQL](../../database/sql/08-transactions.md). Nên đọc thêm [ACID](../../database/sql/09-acid.md).
>
> **Cách chạy thử code:** như bài 1, chạy thêm đoạn SQL dưới đây. Từ mục 4 cần thêm thư viện `com.zaxxer:HikariCP`. Các ví dụ đã chạy thật với MySQL 8.0 và HikariCP 2.7.9, bản mới hơn dùng y như vậy.

```sql
CREATE TABLE wallets (
    owner   VARCHAR(50) PRIMARY KEY,
    balance INT NOT NULL CHECK (balance >= 0)
);

INSERT INTO wallets VALUES ('An', 500), ('Bình', 100);

CREATE TABLE stock (product VARCHAR(50) PRIMARY KEY, quantity INT NOT NULL);
INSERT INTO stock VALUES ('tea', 10), ('cake', 2);

CREATE TABLE orders (id INT PRIMARY KEY AUTO_INCREMENT, customer VARCHAR(50) NOT NULL);
CREATE TABLE order_lines (order_id INT NOT NULL, product VARCHAR(50) NOT NULL, quantity INT NOT NULL);
```

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Không có transaction thì sao?](#1-không-có-transaction-thì-sao)
2. [Khuôn transaction dùng lại được](#2-khuôn-transaction-dùng-lại-được)
3. [Nhiều người cùng sửa](#3-nhiều-người-cùng-sửa)
4. [Connection pool](#4-connection-pool)
5. [Đừng gọi mạng bên trong transaction](#5-đừng-gọi-mạng-bên-trong-transaction)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Ví dụ tổng hợp: đặt hàng](#7-ví-dụ-tổng-hợp-đặt-hàng)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bà Năm giữ sổ tiền cho cả xóm. Mỗi lần có người chuyển tiền, bà ghi **hai dòng**: trừ người này, cộng người kia.

Hồi trước bà ghi thẳng bằng **bút mực**. Có hôm vừa trừ của An xong thì chuông cửa reo. Quay lại, bà quên mất dòng cộng cho Bình. Tiền bốc hơi.

Giờ bà ghi nháp bằng **bút chì** trước. Đủ cả hai dòng, kiểm tra xong, bà mới **tô mực**. Giữa chừng có chuyện thì **tẩy hết**, coi như chưa ghi gì.

Muốn tới ngân hàng thì phải có xe. Trước đây mỗi chuyến bà **mua một chiếc xe mới**, đi xong bán. Tốn kinh khủng. Giờ đầu xóm có **bãi năm chiếc xe đạp**: ai cần thì mượn, đi xong trả ngay.

Bãi xe chạy tốt cho tới hôm có năm người mượn xe, chạy tới quán, **dựng xe đó rồi ngồi chờ bạn** cả buổi. Xe không ai đạp, mà cả xóm không ai đi được đâu. Bãi có hỏng gì đâu, chỉ là **người ta giữ xe trong lúc không đi**.

- Bút chì rồi tô mực là **transaction** và **`commit`**. Tẩy là **`rollback`**.
- Bút mực ghi thẳng là **auto commit**.
- Bãi xe là **connection pool**.
- Dựng xe ngồi chờ là **gọi mạng trong lúc giữ kết nối**.

![Ghi nháp bằng bút chì rồi tô mực, và bãi xe đạp cho cả xóm mượn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jdbc/03-story.png)

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Transaction** | Nhóm câu lệnh, hoặc xong hết, hoặc coi như chưa có gì | Ghi nháp đủ rồi mới tô mực |
| **Auto commit** | Mỗi câu lệnh tự chốt ngay. Mặc định của JDBC | Ghi thẳng bằng bút mực |
| **`commit`** | Chốt mọi thay đổi | Tô mực |
| **`rollback`** | Bỏ hết thay đổi từ đầu transaction | Tẩy sạch |
| **Lost update** | Hai người cùng sửa, một người bị đè mất | Hai người cùng sửa một dòng sổ |
| **Deadlock** | Hai transaction giữ khóa và chờ nhau | Hai người đứng chắn cửa, ai cũng chờ người kia lùi |
| **Connection pool** | Tập kết nối mở sẵn để mượn và trả | Bãi xe đạp |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4.1 | Viết một transaction đúng, dùng pool cơ bản |
| **Lần hai** | 3, 4, 7 | Viết nghiệp vụ đặt hàng an toàn khi nhiều người cùng mua |
| **Khi ôn phỏng vấn** | 5, 6 | Trả lời câu hỏi về kích thước pool, gọi mạng trong transaction |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Không có transaction thì sao?

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public class Main {
    static void add(Connection con, String owner, int amount) throws SQLException {
        try (PreparedStatement ps = con.prepareStatement("UPDATE wallets SET balance = balance + ? WHERE owner = ?")) {
            ps.setInt(1, amount);
            ps.setString(2, owner);
            ps.executeUpdate();
        }
    }

    static String show(Connection con) throws SQLException {
        StringBuilder sb = new StringBuilder();
        int total = 0;
        try (PreparedStatement ps = con.prepareStatement("SELECT * FROM wallets ORDER BY owner"); ResultSet rs = ps.executeQuery()) {
            while (rs.next()) {
                sb.append(rs.getString(1)).append('=').append(rs.getInt(2)).append(' ');
                total += rs.getInt(2);
            }
        }
        return sb + "total=" + total;
    }

    static void transfer(Connection con, boolean crash) throws SQLException {
        add(con, "An", -100);
        if (crash) {
            throw new IllegalStateException("power cut");
        }
        add(con, "Bình", 100);
    }

    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret")) {
            System.out.println("start:               " + show(con));
            try {
                transfer(con, true);                                   // auto commit: mỗi câu tự chốt
            } catch (IllegalStateException e) {
                System.out.println("without transaction: " + show(con));
            }
            add(con, "An", 100);                                       // trả lại để thử cách hai

            con.setAutoCommit(false);                                  // bắt đầu ghi bút chì
            try {
                transfer(con, true);
                con.commit();
            } catch (IllegalStateException e) {
                con.rollback();                                        // tẩy
                System.out.println("with transaction:    " + show(con));
            }
            transfer(con, false);
            con.commit();                                              // tô mực
            System.out.println("after commit:        " + show(con));
        }
    }
}
```

**Kết quả:**

```text
start:               An=500 Bình=100 total=600
without transaction: An=400 Bình=100 total=500
with transaction:    An=500 Bình=100 total=600
after commit:        An=400 Bình=200 total=600
```

Lần đầu, 100 đồng biến mất khỏi hệ thống. Mặc định JDBC bật **auto commit**: mỗi câu lệnh là một transaction riêng, xong là chốt.

![Hai câu UPDATE: hỏng ở giữa thì bên trên mất tiền, bên dưới rollback về như cũ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jdbc/03-transfer.png)

---

## 2. Khuôn transaction dùng lại được

Viết tay `try/commit/catch/rollback/finally` ở mọi nơi thì sớm muộn cũng quên một chỗ. Gom nó vào một phương thức:

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

interface ConnectionSource {
    Connection open() throws SQLException;
}

interface Work<T> {
    T run(Connection con) throws SQLException;
}

class Tx {
    private final ConnectionSource source;

    Tx(ConnectionSource source) {
        this.source = source;
    }

    <T> T execute(Work<T> work) {
        try (Connection con = source.open()) {
            con.setAutoCommit(false);
            try {
                T result = work.run(con);
                con.commit();
                return result;
            } catch (SQLException | RuntimeException | Error e) {
                try {
                    con.rollback();
                } catch (SQLException suppressed) {
                    e.addSuppressed(suppressed);                    // lỗi lúc rollback không được che lỗi gốc
                }
                throw e;
            } finally {
                con.setAutoCommit(true);                            // trả về pool trong trạng thái sạch
            }
        } catch (SQLException e) {
            throw new IllegalStateException("transaction failed", e);
        }
    }
}

public class Main {
    static int balance(Connection con, String owner) throws SQLException {
        try (PreparedStatement ps = con.prepareStatement("SELECT balance FROM wallets WHERE owner = ?")) {
            ps.setString(1, owner);
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next() ? rs.getInt(1) : -1;
            }
        }
    }

    static boolean change(Connection con, String owner, int amount) throws SQLException {
        try (PreparedStatement ps = con.prepareStatement("UPDATE wallets SET balance = balance + ? WHERE owner = ? AND balance + ? >= 0")) {
            ps.setInt(1, amount);
            ps.setString(2, owner);
            ps.setInt(3, amount);
            return ps.executeUpdate() == 1;
        }
    }

    public static void main(String[] args) {
        Tx tx = new Tx(() -> DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret"));
        for (int amount : new int[]{150, 9_999}) {
            try {
                String result = tx.execute(con -> {
                    if (!change(con, "An", -amount) || !change(con, "Bình", amount)) {
                        throw new IllegalArgumentException("not enough money for " + amount);
                    }
                    return "An=" + balance(con, "An") + " Bình=" + balance(con, "Bình");
                });
                System.out.println(result);
            } catch (IllegalArgumentException e) {
                System.out.println(e.getMessage() + " | " + tx.execute(con -> "An=" + balance(con, "An")));
            }
        }
    }
}
```

**Kết quả:**

```text
An=250 Bình=350
not enough money for 9999 | An=250
```

Đây chính là `TransactionTemplate` của Spring. `@Transactional` cũng làm đúng các bước này, chỉ khác là được một [proxy](../annotations-and-reflection/03-dynamic-proxy.md) gọi giùm.

Hai điểm dễ sai:

- Mọi câu lệnh phải chạy trên **cùng một `Connection`**. Phương thức `balance` mà tự mở kết nối riêng thì nằm ngoài transaction, và không thấy thay đổi chưa commit.
- `rollback` cho **mọi** loại lỗi, kể cả `RuntimeException`. Chỉ bắt `SQLException` là thiếu.

---

## 3. Nhiều người cùng sửa

### 3.1. Transaction không tự chống được mất cập nhật

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

public class Main {
    static final String URL = "jdbc:mysql://localhost:3306/shop";

    interface Buy {
        boolean one(Connection con) throws SQLException;
    }

    static int read(Connection con, String suffix) throws SQLException {
        try (Statement st = con.createStatement(); ResultSet rs = st.executeQuery("SELECT quantity FROM stock WHERE product = 'tea'" + suffix)) {
            rs.next();
            return rs.getInt(1);
        }
    }

    static boolean readThenWrite(Connection con, String suffix) throws SQLException {
        int left = read(con, suffix);
        if (left == 0) {
            return false;
        }
        try (PreparedStatement ps = con.prepareStatement("UPDATE stock SET quantity = ? WHERE product = 'tea'")) {
            ps.setInt(1, left - 1);                                   // ghi đè bằng con số đã cũ
            ps.executeUpdate();
        }
        return true;
    }

    static boolean conditional(Connection con) throws SQLException {
        try (Statement st = con.createStatement()) {
            return st.executeUpdate("UPDATE stock SET quantity = quantity - 1 WHERE product = 'tea' AND quantity > 0") == 1;
        }
    }

    static void race(String name, Buy buy) throws Exception {
        try (Connection con = DriverManager.getConnection(URL, "app", "secret"); Statement st = con.createStatement()) {
            st.executeUpdate("UPDATE stock SET quantity = 10 WHERE product = 'tea'");
        }
        var sold = new java.util.concurrent.atomic.AtomicInteger();
        ExecutorService pool = Executors.newFixedThreadPool(8);
        for (int i = 0; i < 40; i++) {
            pool.submit(() -> {
                try (Connection con = DriverManager.getConnection(URL, "app", "secret")) {
                    con.setAutoCommit(false);
                    if (buy.one(con)) {
                        sold.incrementAndGet();
                    }
                    con.commit();
                }
                return null;
            });
        }
        pool.shutdown();
        pool.awaitTermination(30, TimeUnit.SECONDS);
        System.out.println(name + ": oversold = " + (sold.get() > 10));
    }

    public static void main(String[] args) throws Exception {
        race("SELECT then UPDATE     ", con -> readThenWrite(con, ""));
        race("SELECT ... FOR UPDATE  ", con -> readThenWrite(con, " FOR UPDATE"));
        race("UPDATE ... AND qty > 0 ", con -> conditional(con));
    }
}
```

**Kết quả:**

```text
SELECT then UPDATE     : oversold = true
SELECT ... FOR UPDATE  : oversold = false
UPDATE ... AND qty > 0 : oversold = false
```

Kho có 10, bốn mươi người mua. Cách đầu bán **quá số lượng**, dù mỗi lần mua đều nằm trong transaction. Hai người cùng đọc thấy 5, cùng ghi 4: hai người mua mà kho chỉ trừ một.

- **`UPDATE` có điều kiện**: kiểm tra và ghi trong cùng một câu. Gọn nhất, nên thử đầu tiên.
- **`SELECT ... FOR UPDATE`**: khóa dòng ngay lúc đọc, người khác phải chờ. Dùng khi phải tính toán bằng Java ở giữa.

Đầy đủ hơn ở [Race condition](../../system-design/01-race-condition.md).

### 3.2. Deadlock: thử lại

An chuyển cho Bình, cùng lúc Bình chuyển cho An. Mỗi bên khóa ví của mình rồi chờ ví bên kia. MySQL phát hiện, **hủy một bên** với mã lỗi `1213`. Đây không phải lỗi hỏng hóc: chỉ cần chạy lại.

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.SQLException;
import java.util.concurrent.CyclicBarrier;
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    static final AtomicInteger DEADLOCKS = new AtomicInteger();
    static final CyclicBarrier BOTH_LOCKED = new CyclicBarrier(2);

    static void add(Connection con, String owner, int amount) throws SQLException {
        try (PreparedStatement ps = con.prepareStatement("UPDATE wallets SET balance = balance + ? WHERE owner = ?")) {
            ps.setInt(1, amount);
            ps.setString(2, owner);
            ps.executeUpdate();
        }
    }

    static void transfer(String from, String to, int amount) throws Exception {
        for (int attempt = 1; ; attempt++) {
            try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret")) {
                con.setAutoCommit(false);
                try {
                    add(con, from, -amount);
                    if (attempt == 1) {
                        BOTH_LOCKED.await();                         // ép cho cả hai cùng giữ một khóa
                    }
                    add(con, to, amount);
                    con.commit();
                    return;
                } catch (SQLException e) {
                    con.rollback();
                    if (e.getErrorCode() != 1213 || attempt == 3) {
                        throw e;
                    }
                    DEADLOCKS.incrementAndGet();                     // bị chọn làm "nạn nhân": làm lại từ đầu
                }
            }
        }
    }

    public static void main(String[] args) throws Exception {
        Thread t = new Thread(() -> {
            try {
                transfer("Bình", "An", 10);
            } catch (Exception e) {
                e.printStackTrace();
            }
        });
        t.start();
        transfer("An", "Bình", 30);
        t.join();
        System.out.println("deadlocks: " + DEADLOCKS + ", both transfers done");
    }
}
```

**Kết quả:**

```text
deadlocks: 1, both transfers done
```

Cách phòng: luôn khóa theo **cùng một thứ tự**, ví dụ ví có tên nhỏ hơn thì khóa trước. Khi đó vòng chờ không thể hình thành. Vẫn nên giữ phần thử lại làm lưới đỡ.

---

## 4. Connection pool

### 4.1. Mở kết nối đắt cỡ nào?

```java
import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.sql.Statement;

public class Main {
    interface Source {
        Connection open() throws SQLException;
    }

    static double averageMicros(Source source) throws SQLException {
        for (int i = 0; i < 200; i++) {
            source.open().close();                                   // làm nóng máy
        }
        long start = System.nanoTime();
        for (int i = 0; i < 500; i++) {
            try (Connection con = source.open(); Statement st = con.createStatement()) {
                st.execute("SELECT 1");
            }
        }
        return (System.nanoTime() - start) / 500 / 1000.0;
    }

    public static void main(String[] args) throws SQLException {
        String url = "jdbc:mysql://localhost:3306/shop";
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl(url);
        config.setUsername("app");
        config.setPassword("secret");
        config.setMaximumPoolSize(5);
        try (HikariDataSource pool = new HikariDataSource(config)) {
            double fresh = averageMicros(() -> DriverManager.getConnection(url, "app", "secret"));
            double pooled = averageMicros(pool::getConnection);
            System.out.printf("new connection each time: %.0f us, from pool: %.0f us%n", fresh, pooled);
        }
    }
}
```

**Kết quả:**

```text
new connection each time: 1204 us, from pool: 57 us
```

Ở đây database nằm **cùng máy**, không mã hóa đường truyền. Qua mạng thật, cộng thêm bắt tay TCP, TLS và đăng nhập, một lần mở mới có thể tốn vài chục mili giây, lâu hơn cả câu truy vấn.

**HikariCP** là pool phổ biến nhất, có sẵn trong Spring Boot. `close()` trên kết nối lấy từ pool **không đóng thật**, mà **trả về bãi**. Vì vậy code vẫn dùng try-with-resources y như cũ.

![Luồng mượn kết nối từ bãi, dùng xong trả lại. Người đến sau khi bãi trống thì phải chờ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jdbc/03-pool.png)

### 4.2. Cạn pool

```java
import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;
import java.sql.Connection;
import java.sql.SQLException;

public class Main {
    public static void main(String[] args) throws SQLException {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:mysql://localhost:3306/shop");
        config.setUsername("app");
        config.setPassword("secret");
        config.setMaximumPoolSize(2);
        config.setConnectionTimeout(500);                            // chờ tối đa nửa giây (mặc định 30 giây)
        config.setPoolName("shop-pool");
        try (HikariDataSource pool = new HikariDataSource(config)) {
            Connection a = pool.getConnection();
            Connection b = pool.getConnection();                     // hết xe
            try {
                pool.getConnection();
            } catch (SQLException e) {
                System.out.println(e.getMessage().replaceAll("\\d+ms", "...ms"));
            }
            a.close();                                               // trả một chiếc
            try (Connection c = pool.getConnection()) {
                System.out.println("got one: " + c.isValid(1));
            }
            b.close();
        }
    }
}
```

**Kết quả:**

```text
shop-pool - Connection is not available, request timed out after ...ms.
got one: true
```

Dòng `Connection is not available, request timed out` là dòng bạn **sẽ** gặp khi đi làm. Nguyên nhân gần như luôn là một trong ba:

1. Có chỗ mượn mà **không trả** (thiếu try-with-resources). Bật `leakDetectionThreshold` của Hikari để nó in ra nơi mượn.
2. Có câu truy vấn hoặc transaction **quá lâu**.
3. **Gọi mạng** trong lúc giữ kết nối, xem mục 5.

Tăng kích thước pool hiếm khi là cách chữa đúng.

### 4.3. Cấu hình trong Spring Boot

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/shop?rewriteBatchedStatements=true
    username: ${DB_USER}
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: 10            # mặc định 10
      connection-timeout: 5000         # chờ mượn tối đa 5 giây, thay cho 30 giây
      max-lifetime: 1800000            # 30 phút, phải ngắn hơn wait_timeout của MySQL
      leak-detection-threshold: 20000  # giữ quá 20 giây thì cảnh báo
```

---

## 5. Đừng gọi mạng bên trong transaction

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Đặt hàng cần gọi cổng thanh toán, mất 200 mili giây. Gọi lúc đang giữ kết nối, hay gọi trước rồi mới mượn?

```java
import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;
import java.sql.Connection;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

public class Main {
    static void callPaymentGateway() throws InterruptedException {
        Thread.sleep(200);                                           // giả làm API bên ngoài
    }

    static void saveOrder(HikariDataSource pool, boolean callInside) throws SQLException, InterruptedException {
        if (!callInside) {
            callPaymentGateway();                                    // gọi trước, chưa mượn xe
        }
        try (Connection con = pool.getConnection(); Statement st = con.createStatement()) {
            con.setAutoCommit(false);
            st.executeUpdate("INSERT INTO orders (customer) VALUES ('test')");
            if (callInside) {
                callPaymentGateway();                                // giữ xe, ngồi chờ
            }
            con.commit();
        }
    }

    static long run(HikariDataSource pool, boolean callInside) throws InterruptedException {
        ExecutorService users = Executors.newFixedThreadPool(40);
        long start = System.nanoTime();
        for (int i = 0; i < 40; i++) {
            users.submit(() -> {
                saveOrder(pool, callInside);
                return null;
            });
        }
        users.shutdown();
        users.awaitTermination(1, TimeUnit.MINUTES);
        return (System.nanoTime() - start) / 1_000_000;
    }

    public static void main(String[] args) throws Exception {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:mysql://localhost:3306/shop");
        config.setUsername("app");
        config.setPassword("secret");
        config.setMaximumPoolSize(5);
        try (HikariDataSource pool = new HikariDataSource(config)) {
            System.out.println("40 orders, call inside : " + run(pool, true) + " ms");
            System.out.println("40 orders, call outside: " + run(pool, false) + " ms");
        }
    }
}
```

**Kết quả:**

```text
40 orders, call inside : 1661 ms
40 orders, call outside: 220 ms
```

![Gọi mạng bên trong: năm kết nối bị giữ suốt 200 mili giây. Gọi bên ngoài: mỗi kết nối chỉ bận vài mili giây](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/jdbc/03-inside-outside.png)

Bốn mươi đơn, năm kết nối: tám đợt, mỗi đợt 200 mili giây, là 1,6 giây. Khi cổng thanh toán chậm lên 10 giây thì **cả ứng dụng** đứng hình, kể cả những trang không liên quan gì tới thanh toán, vì chúng cũng cần mượn kết nối.

Còn một lý do nữa: `rollback` **không kéo lại được** lời gọi mạng. Đã trừ tiền khách rồi mà transaction hỏng thì tiền vẫn mất. Cách làm thường gặp:

1. Transaction ngắn: tạo đơn ở trạng thái `PENDING`.
2. Gọi cổng thanh toán, **không** giữ kết nối, kèm mã chống trùng (idempotency key).
3. Transaction ngắn thứ hai: đổi sang `PAID` hoặc `FAILED`.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Pool nên to bao nhiêu?

**Nhỏ hơn bạn nghĩ.** Database chỉ có vài nhân CPU và một ổ đĩa. Năm mươi kết nối cùng chạy thì phần lớn là chờ nhau. Tài liệu của HikariCP gợi ý điểm bắt đầu là `số nhân của máy database × 2 + số ổ đĩa`, tức khoảng 10 cho máy 4 nhân. Rồi đo và chỉnh.

Nhớ nhân lên: 6 bản chạy song song, mỗi bản pool 20 là 120 kết nối, sát mức 151 mặc định của MySQL.

### 6.2. Mức cô lập đặt ở đâu?

`con.setTransactionIsolation(Connection.TRANSACTION_READ_COMMITTED)` trước khi bắt đầu. MySQL mặc định là `REPEATABLE READ`, PostgreSQL là `READ COMMITTED`. Trong Spring: `@Transactional(isolation = ...)`. Các mức khác nhau thế nào thì xem [Transaction trong SQL](../../database/sql/08-transactions.md).

### 6.3. Savepoint là gì?

Mốc ở giữa transaction để quay lại một phần: `Savepoint sp = con.setSavepoint()` rồi `con.rollback(sp)`. Ít dùng. `Propagation.NESTED` của Spring dựa trên nó.

### 6.4. Đóng kết nối mà chưa commit thì sao?

Chuẩn JDBC nói tùy driver. MySQL thì hủy transaction khi kết nối đóng, HikariCP cũng tự `rollback` trước khi cất kết nối vào bãi. Đừng dựa vào điều đó, hãy tự gọi rõ ràng.

### 6.5. Câu lệnh CREATE TABLE có rollback được không?

Trong MySQL thì **không**. Mọi lệnh DDL tự commit transaction đang mở. PostgreSQL thì rollback được. Vì vậy đừng trộn DDL với dữ liệu trong một transaction.

---

## 7. Ví dụ tổng hợp: đặt hàng

Ba bảng, một transaction: trừ kho từng món, tạo đơn, ghi các dòng của đơn. Thiếu một món là hủy hết.

```java
import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.Map;
import java.util.TreeMap;
import javax.sql.DataSource;

class OutOfStockException extends RuntimeException {
    OutOfStockException(String product) {
        super("hết hàng: " + product);
    }
}

class OrderService {
    private final DataSource dataSource;                             // interface chuẩn, không dính tới Hikari

    OrderService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    int place(String customer, Map<String, Integer> cart) throws SQLException {
        try (Connection con = dataSource.getConnection()) {
            con.setAutoCommit(false);
            try {
                takeStock(con, new TreeMap<>(cart));                 // sắp theo tên: ai cũng khóa cùng thứ tự
                int orderId = insertOrder(con, customer);
                insertLines(con, orderId, cart);
                con.commit();
                return orderId;
            } catch (SQLException | RuntimeException e) {
                con.rollback();
                throw e;
            }
        }
    }

    private void takeStock(Connection con, Map<String, Integer> cart) throws SQLException {
        String sql = "UPDATE stock SET quantity = quantity - ? WHERE product = ? AND quantity >= ?";
        try (PreparedStatement ps = con.prepareStatement(sql)) {
            for (Map.Entry<String, Integer> e : cart.entrySet()) {
                ps.setInt(1, e.getValue());
                ps.setString(2, e.getKey());
                ps.setInt(3, e.getValue());
                if (ps.executeUpdate() == 0) {
                    throw new OutOfStockException(e.getKey());
                }
            }
        }
    }

    private int insertOrder(Connection con, String customer) throws SQLException {
        try (PreparedStatement ps = con.prepareStatement("INSERT INTO orders (customer) VALUES (?)", Statement.RETURN_GENERATED_KEYS)) {
            ps.setString(1, customer);
            ps.executeUpdate();
            try (ResultSet keys = ps.getGeneratedKeys()) {
                keys.next();
                return keys.getInt(1);
            }
        }
    }

    private void insertLines(Connection con, int orderId, Map<String, Integer> cart) throws SQLException {
        try (PreparedStatement ps = con.prepareStatement("INSERT INTO order_lines VALUES (?, ?, ?)")) {
            for (Map.Entry<String, Integer> e : cart.entrySet()) {
                ps.setInt(1, orderId);
                ps.setString(2, e.getKey());
                ps.setInt(3, e.getValue());
                ps.addBatch();
            }
            ps.executeBatch();
        }
    }
}

public class Main {
    static String report(DataSource ds) throws SQLException {
        String sql = "SELECT (SELECT GROUP_CONCAT(product, '=', quantity ORDER BY product) FROM stock), "
                + "(SELECT COUNT(*) FROM orders), (SELECT COUNT(*) FROM order_lines)";
        try (Connection con = ds.getConnection(); PreparedStatement ps = con.prepareStatement(sql); ResultSet rs = ps.executeQuery()) {
            rs.next();
            return "stock " + rs.getString(1) + " | orders " + rs.getInt(2) + " | lines " + rs.getInt(3);
        }
    }

    public static void main(String[] args) throws SQLException {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:mysql://localhost:3306/shop");
        config.setUsername("app");
        config.setPassword("secret");
        try (HikariDataSource ds = new HikariDataSource(config)) {
            try (Connection con = ds.getConnection(); Statement st = con.createStatement()) {       // dữ liệu ban đầu
                st.executeUpdate("DELETE FROM orders");
                st.executeUpdate("UPDATE stock SET quantity = IF(product = 'tea', 10, 2)");
            }
            OrderService service = new OrderService(ds);
            service.place("An", Map.of("tea", 3, "cake", 1));
            System.out.println(report(ds));
            try {
                service.place("Bình", Map.of("tea", 2, "cake", 5));
            } catch (OutOfStockException e) {
                System.out.println(e.getMessage());
            }
            System.out.println(report(ds));
        }
    }
}
```

**Kết quả:**

```text
stock cake=1,tea=7 | orders 1 | lines 2
hết hàng: cake
stock cake=1,tea=7 | orders 1 | lines 2
```

Đơn của Bình hỏng ở món `cake`. Nhìn kỹ `cake` đứng trước `tea` theo thứ tự chữ cái nên chưa kịp trừ gì. Đổi tên món cho `tea` đứng trước thì phần đã trừ cũng được trả lại, vì tất cả nằm trong một transaction.

`OrderService` nhận `DataSource`, interface chuẩn trong `javax.sql`. Test thì đưa vào database khác, chạy thật thì đưa pool vào.

---

## 8. Đoán kết quả

Che phần kết quả lại, tự đoán rồi mới xem.

### 8.1. Quên commit

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

public class Main {
    static final String URL = "jdbc:mysql://localhost:3306/shop";

    public static void main(String[] args) throws SQLException {
        try (Connection con = DriverManager.getConnection(URL, "app", "secret"); Statement st = con.createStatement()) {
            con.setAutoCommit(false);
            System.out.println("rows: " + st.executeUpdate("INSERT INTO wallets VALUES ('Chi', 1000)"));
        }
        try (Connection con = DriverManager.getConnection(URL, "app", "secret"); Statement st = con.createStatement();
             ResultSet rs = st.executeQuery("SELECT COUNT(*) FROM wallets WHERE owner = 'Chi'")) {
            rs.next();
            System.out.println("found: " + rs.getInt(1));
        }
    }
}
```

**Kết quả:**

```text
rows: 1
found: 0
```

`executeUpdate` trả về 1, nhưng đóng kết nối mà chưa `commit` thì mất hết.

### 8.2. Ai thấy thay đổi chưa commit?

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;

public class Main {
    static int an(Connection con) throws SQLException {
        try (Statement st = con.createStatement(); ResultSet rs = st.executeQuery("SELECT balance FROM wallets WHERE owner = 'An'")) {
            rs.next();
            return rs.getInt(1);
        }
    }

    public static void main(String[] args) throws SQLException {
        String url = "jdbc:mysql://localhost:3306/shop";
        try (Connection a = DriverManager.getConnection(url, "app", "secret");
             Connection b = DriverManager.getConnection(url, "app", "secret"); Statement st = a.createStatement()) {
            int before = an(b);
            a.setAutoCommit(false);
            st.executeUpdate("UPDATE wallets SET balance = balance + 1 WHERE owner = 'An'");
            System.out.println("A sees +" + (an(a) - before) + ", B sees +" + (an(b) - before));
            a.rollback();
            System.out.println("after rollback A sees +" + (an(a) - before));
        }
    }
}
```

**Kết quả:**

```text
A sees +1, B sees +0
after rollback A sees +0
```

### 8.3. Đóng kết nối của pool

```java
import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;
import java.sql.Connection;
import java.sql.SQLException;

public class Main {
    public static void main(String[] args) throws SQLException {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:mysql://localhost:3306/shop");
        config.setUsername("app");
        config.setPassword("secret");
        config.setMaximumPoolSize(1);
        try (HikariDataSource pool = new HikariDataSource(config)) {
            Connection first = pool.getConnection();
            Object real1 = first.unwrap(Connection.class);
            first.close();
            Connection second = pool.getConnection();
            Object real2 = second.unwrap(Connection.class);
            System.out.println("first closed: " + first.isClosed() + ", same wrapper: " + (first == second) + ", same real one: " + (real1 == real2));
            second.close();
        }
    }
}
```

**Kết quả:**

```text
first closed: true, same wrapper: false, same real one: true
```

`first` báo là đã đóng, nhưng cái đóng chỉ là lớp vỏ. Kết nối thật vẫn nằm trong bãi và được đưa cho người tiếp theo.

---

## 9. Lỗi thường gặp

| # | Lỗi | Hậu quả / Cách đúng |
| :---: | :--- | :--- |
| 1 | Nhiều câu ghi liên quan mà để auto commit | Hỏng giữa chừng là dữ liệu dở dang |
| 2 | Chỉ `rollback` khi `SQLException` | `RuntimeException` xảy ra thì transaction treo |
| 3 | Mỗi phương thức tự mở kết nối riêng | Không nằm chung transaction. Truyền `Connection` xuống |
| 4 | Đọc ra, tính bằng Java, rồi ghi đè | Mất cập nhật. `UPDATE` có điều kiện hoặc `FOR UPDATE` |
| 5 | Coi deadlock là lỗi nghiêm trọng | Thử lại vài lần, và khóa theo cùng thứ tự |
| 6 | Gọi API, gửi email trong transaction | Cạn pool, và không `rollback` được |
| 7 | Tăng pool lên 200 khi thấy chậm | Database càng chậm. Tìm chỗ giữ kết nối lâu |
| 8 | Tạo pool mới cho mỗi yêu cầu | Tệ hơn không có pool. Cả ứng dụng chỉ một pool |
| 9 | Quên `commit` | Chạy không lỗi mà dữ liệu không có |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - Mặc định JDBC **auto commit** từng câu. Nhóm nhiều câu: `setAutoCommit(false)`, `commit`, lỗi thì `rollback`.
> - Mọi câu lệnh của transaction chạy trên **cùng một `Connection`**.
> - Transaction không tự chống mất cập nhật: dùng **`UPDATE` có điều kiện** hoặc `FOR UPDATE`.
> - Deadlock (mã 1213): thử lại, và khóa theo cùng thứ tự.
> - **Pool**: mượn và trả. `close()` là trả lại. Một ứng dụng một pool, cỡ khoảng 10.
> - **Không gọi mạng khi đang giữ kết nối.**

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Nạp tiền cho cả hai ví

Viết `giftAll(int amount)` cộng tiền cho mọi ví trong một transaction, trả về số ví được cộng. Nếu `amount` âm và có ví không đủ thì không ví nào bị trừ.

**Kết quả cần in ra** cho `50`, rồi `-100000`:

```text
gifted 2
rejected by CHECK, code 3819
```

<details>
<summary><b>Gợi ý</b></summary>

Cột `balance` có `CHECK (balance >= 0)`, nên câu `UPDATE` làm số dư âm sẽ ném `SQLException`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.SQLException;

public class Main {
    static int giftAll(int amount) throws SQLException {
        try (Connection con = DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret");
             PreparedStatement ps = con.prepareStatement("UPDATE wallets SET balance = balance + ?")) {
            con.setAutoCommit(false);
            try {
                ps.setInt(1, amount);
                int rows = ps.executeUpdate();
                con.commit();
                return rows;
            } catch (SQLException e) {
                con.rollback();
                throw e;
            }
        }
    }

    public static void main(String[] args) throws SQLException {
        System.out.println("gifted " + giftAll(50));
        try {
            giftAll(-100_000);
        } catch (SQLException e) {
            System.out.println("rejected by CHECK, code " + e.getErrorCode());
        }
    }
}
```

Thật ra chỉ có **một** câu `UPDATE` thì để auto commit cũng đủ, vì một câu lệnh vốn đã "được hết hoặc không gì cả". Transaction cần khi có từ hai câu trở lên.

</details>

### 11.2. Vừa: Chuyển tiền không bao giờ deadlock

Viết `transfer(from, to, amount)` khóa hai ví theo thứ tự tên bằng `FOR UPDATE`. Cho 4 luồng chuyển qua lại 25 lần mỗi luồng, kiểm tra tổng tiền không đổi và không có deadlock.

**Kết quả cần in ra:**

```text
total unchanged: true, failed threads: 0
```

<details>
<summary><b>Gợi ý</b></summary>

`SELECT owner FROM wallets WHERE owner IN (?, ?) ORDER BY owner FOR UPDATE` khóa cả hai dòng trong một câu lệnh, theo thứ tự khóa chính.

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
import java.util.concurrent.atomic.AtomicInteger;

public class Main {
    static final String URL = "jdbc:mysql://localhost:3306/shop";

    static void update(Connection con, String sql, Object... values) throws SQLException {
        try (PreparedStatement ps = con.prepareStatement(sql)) {
            for (int i = 0; i < values.length; i++) {
                ps.setObject(i + 1, values[i]);
            }
            ps.execute();
        }
    }

    static void transfer(Connection con, String from, String to, int amount) throws SQLException {
        con.setAutoCommit(false);
        try {
            update(con, "SELECT owner FROM wallets WHERE owner IN (?, ?) ORDER BY owner FOR UPDATE", from, to);
            update(con, "UPDATE wallets SET balance = balance - ? WHERE owner = ?", amount, from);
            update(con, "UPDATE wallets SET balance = balance + ? WHERE owner = ?", amount, to);
            con.commit();
        } catch (SQLException e) {
            con.rollback();
            throw e;
        }
    }

    static int total() throws SQLException {
        try (Connection con = DriverManager.getConnection(URL, "app", "secret");
             PreparedStatement ps = con.prepareStatement("SELECT SUM(balance) FROM wallets"); ResultSet rs = ps.executeQuery()) {
            rs.next();
            return rs.getInt(1);
        }
    }

    public static void main(String[] args) throws Exception {
        int before = total();
        AtomicInteger failed = new AtomicInteger();
        List<Thread> threads = new ArrayList<>();
        for (int t = 0; t < 4; t++) {
            boolean forward = t % 2 == 0;
            threads.add(Thread.startVirtualThread(() -> {
                try (Connection con = DriverManager.getConnection(URL, "app", "secret")) {
                    for (int i = 0; i < 25; i++) {
                        transfer(con, forward ? "An" : "Bình", forward ? "Bình" : "An", 1);
                    }
                } catch (SQLException e) {
                    failed.incrementAndGet();
                }
            }));
        }
        for (Thread t : threads) {
            t.join();
        }
        System.out.println("total unchanged: " + (total() == before) + ", failed threads: " + failed);
    }
}
```

</details>

### 11.3. Khó: Bể kết nối tự viết

Viết `MiniPool(size, timeout)` có `borrow()` và `giveBack(con)`. Hết kết nối thì chờ, quá hạn thì ném lỗi. Kết nối trả về mà chưa commit thì phải `rollback` trước khi cho người khác mượn.

**Kết quả cần in ra:**

```text
no connection after 200 ms
same connection: true, wallets: 2, autoCommit: true
```

<details>
<summary><b>Gợi ý</b></summary>

`ArrayBlockingQueue` làm bãi xe: `poll(timeout, unit)` để mượn, `offer` để trả. Kiểm tra `con.getAutoCommit()` để biết có transaction dở dang không.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.TimeUnit;

class MiniPool implements AutoCloseable {
    private final BlockingQueue<Connection> idle;
    private final long timeoutMs;

    MiniPool(int size, long timeoutMs) throws SQLException {
        this.idle = new ArrayBlockingQueue<>(size);
        this.timeoutMs = timeoutMs;
        for (int i = 0; i < size; i++) {
            idle.add(DriverManager.getConnection("jdbc:mysql://localhost:3306/shop", "app", "secret"));
        }
    }

    Connection borrow() throws SQLException {
        try {
            Connection con = idle.poll(timeoutMs, TimeUnit.MILLISECONDS);
            if (con == null) {
                throw new SQLException("no connection after " + timeoutMs + " ms");
            }
            return con;
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new SQLException("interrupted", e);
        }
    }

    void giveBack(Connection con) throws SQLException {
        if (!con.getAutoCommit()) {
            con.rollback();                                          // xóa việc dở dang của người trước
            con.setAutoCommit(true);
        }
        idle.offer(con);
    }

    @Override
    public void close() throws SQLException {
        for (Connection con : idle) {
            con.close();
        }
    }
}

public class Main {
    static int count(Connection con) throws SQLException {
        try (Statement st = con.createStatement(); ResultSet rs = st.executeQuery("SELECT COUNT(*) FROM wallets")) {
            rs.next();
            return rs.getInt(1);
        }
    }

    public static void main(String[] args) throws SQLException {
        try (MiniPool pool = new MiniPool(1, 200)) {
            Connection a = pool.borrow();
            try {
                pool.borrow();
            } catch (SQLException e) {
                System.out.println(e.getMessage());
            }
            a.setAutoCommit(false);
            try (Statement st = a.createStatement()) {
                st.executeUpdate("INSERT INTO wallets VALUES ('Dirty', 1)");
            }
            pool.giveBack(a);                                        // quên commit

            Connection b = pool.borrow();
            System.out.println("same connection: " + (a == b) + ", wallets: " + count(b) + ", autoCommit: " + b.getAutoCommit());
            pool.giveBack(b);
        }
    }
}
```

HikariCP làm thêm: kiểm tra kết nối còn sống không trước khi đưa ra, thay kết nối quá cũ, bọc `close()` thành "trả lại", và đo đạc số liệu.

</details>

---

## 12. Câu hỏi ôn tập

### Transaction

<details>
<summary><b>Câu 1:</b> Auto commit là gì?</summary>

Chế độ mặc định của JDBC: mỗi câu lệnh là một transaction riêng, chạy xong là chốt ngay.

</details>

<details>
<summary><b>Câu 2:</b> Ba lệnh để tự quản lý transaction?</summary>

`setAutoCommit(false)` để bắt đầu, `commit()` để chốt, `rollback()` để hủy.

</details>

<details>
<summary><b>Câu 3:</b> Chuyển tiền mà không có transaction, hỏng ở giữa thì sao?</summary>

Đã trừ người này mà chưa cộng người kia, tổng tiền bị hụt.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao mọi câu lệnh phải dùng chung một <code>Connection</code>?</summary>

Transaction gắn với kết nối. Câu lệnh chạy trên kết nối khác thì nằm ngoài transaction.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao phải <code>rollback</code> cho cả <code>RuntimeException</code>?</summary>

Lỗi nghiệp vụ như "hết hàng" cũng phải hủy phần đã làm, không chỉ lỗi của database.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao dùng <code>addSuppressed</code> khi <code>rollback</code> cũng lỗi?</summary>

Để lỗi gốc không bị lỗi của `rollback` che mất, mà vẫn giữ lại cả hai.

</details>

<details>
<summary><b>Câu 7:</b> Quên <code>commit</code> rồi đóng kết nối thì dữ liệu đâu?</summary>

Bị hủy. `executeUpdate` vẫn trả về 1 nên rất dễ tưởng là đã lưu.

</details>

<details>
<summary><b>Câu 8:</b> Một câu <code>UPDATE</code> sửa nhiều dòng có cần transaction riêng không?</summary>

Không. Bản thân một câu lệnh đã được hết hoặc không gì cả.

</details>

<details>
<summary><b>Câu 9:</b> DDL như <code>CREATE TABLE</code> trong MySQL ảnh hưởng gì tới transaction?</summary>

Nó tự commit transaction đang mở, nên không `rollback` được phần trước đó.

</details>

### Nhiều người cùng sửa

<details>
<summary><b>Câu 10:</b> Transaction có tự chống bán quá số lượng không?</summary>

Không. Hai transaction cùng đọc một con số rồi cùng ghi đè thì vẫn sai.

</details>

<details>
<summary><b>Câu 11:</b> Cách gọn nhất để trừ kho an toàn?</summary>

`UPDATE stock SET quantity = quantity - 1 WHERE product = ? AND quantity > 0`, rồi kiểm tra số dòng.

</details>

<details>
<summary><b>Câu 12:</b> <code>SELECT ... FOR UPDATE</code> làm gì?</summary>

Khóa các dòng vừa đọc tới hết transaction, người khác muốn sửa phải chờ.

</details>

<details>
<summary><b>Câu 13:</b> Deadlock là gì?</summary>

Hai transaction mỗi bên giữ một khóa và chờ khóa của bên kia.

</details>

<details>
<summary><b>Câu 14:</b> MySQL xử lý deadlock thế nào?</summary>

Phát hiện vòng chờ, hủy một bên với mã lỗi 1213, bên còn lại chạy tiếp.

</details>

<details>
<summary><b>Câu 15:</b> Gặp mã 1213 thì chương trình nên làm gì?</summary>

`rollback` rồi chạy lại cả transaction từ đầu, giới hạn vài lần.

</details>

<details>
<summary><b>Câu 16:</b> Phòng deadlock khi chuyển tiền bằng cách nào?</summary>

Luôn khóa các dòng theo cùng một thứ tự, ví dụ theo tên hoặc theo `id`.

</details>

### Connection pool

<details>
<summary><b>Câu 17:</b> Connection pool là gì?</summary>

Tập kết nối mở sẵn. Cần thì mượn, xong thì trả để người khác dùng.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao mở kết nối mới lại đắt?</summary>

Phải bắt tay TCP, có thể cả TLS, đăng nhập, rồi máy chủ cấp tài nguyên cho phiên làm việc.

</details>

<details>
<summary><b>Câu 19:</b> <code>close()</code> trên kết nối lấy từ pool làm gì?</summary>

Trả kết nối về bãi, không đóng kết nối thật.

</details>

<details>
<summary><b>Câu 20:</b> <code>Connection is not available, request timed out</code> nghĩa là gì?</summary>

Mọi kết nối trong pool đang bị giữ, chờ quá hạn mà không có cái nào được trả.

</details>

<details>
<summary><b>Câu 21:</b> Ba nguyên nhân thường gặp của lỗi trên?</summary>

Mượn mà không trả, truy vấn hay transaction quá lâu, và gọi mạng trong lúc giữ kết nối.

</details>

<details>
<summary><b>Câu 22:</b> <code>leakDetectionThreshold</code> để làm gì?</summary>

Giữ kết nối quá thời gian đó thì Hikari in cảnh báo kèm nơi đã mượn, giúp tìm chỗ rò rỉ.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao pool to hơn chưa chắc nhanh hơn?</summary>

Database chỉ có vài nhân CPU và ổ đĩa. Nhiều kết nối cùng chạy thì tranh nhau, tổng thể chậm đi.

</details>

<details>
<summary><b>Câu 24:</b> Chạy 6 bản ứng dụng, mỗi bản pool 20 thì cần chú ý gì?</summary>

Tổng 120 kết nối, sát giới hạn 151 mặc định của MySQL.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao <code>max-lifetime</code> phải ngắn hơn <code>wait_timeout</code> của MySQL?</summary>

Để pool thay kết nối trước khi MySQL tự cắt, tránh đưa cho người dùng một kết nối đã chết.

</details>

### Gọi mạng

<details>
<summary><b>Câu 26:</b> Vì sao không gọi API bên ngoài trong transaction?</summary>

Kết nối và khóa bị giữ suốt thời gian chờ, pool nhanh cạn, cả ứng dụng bị ảnh hưởng.

</details>

<details>
<summary><b>Câu 27:</b> <code>rollback</code> có hủy được lời gọi thanh toán đã gửi không?</summary>

Không. Database chỉ hủy được thay đổi của chính nó.

</details>

<details>
<summary><b>Câu 28:</b> Luồng đặt hàng có thanh toán nên chia thế nào?</summary>

Transaction ngắn tạo đơn `PENDING`, gọi thanh toán bên ngoài transaction, rồi transaction ngắn thứ hai cập nhật kết quả.

</details>

### Trong dự án

<details>
<summary><b>Câu 29:</b> Service nên nhận <code>HikariDataSource</code> hay <code>DataSource</code>?</summary>

`DataSource`. Đó là interface chuẩn, đổi pool hay viết test không phải sửa service.

</details>

<details>
<summary><b>Câu 30:</b> <code>@Transactional</code> của Spring làm những bước nào bên dưới?</summary>

Mượn kết nối, tắt auto commit, chạy phương thức, rồi commit hoặc rollback, và trả kết nối về pool.

</details>

---

| [« Bài 2: PreparedStatement](./02-prepared-statement.md) | [Về đầu trang](#bài-3-transaction-và-connection-pool-transactions--connection-pooling) | [Phần tiếp theo: Lập trình mạng »](../networking/01-sockets.md) |
| :--- | :---: | ---: |
