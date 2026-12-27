# Bài 9: Viết SQL trực tiếp với JdbcClient

> **Spring Boot · Data · Bài 9/13**
>
> JPA lo rất tốt việc thêm, sửa, xóa. Nhưng với báo cáo phức tạp, truy vấn cần tối ưu từng chữ, hay chèn mười nghìn dòng, bạn sẽ muốn **viết SQL**. `JdbcClient` cho bạn làm điều đó mà không phải mở, đóng kết nối hay lặp qua `ResultSet`. Nó sống chung hòa thuận với JPA trong cùng một dự án.

**Sau bài này bạn sẽ nắm được:**

- [x] Truy vấn và cập nhật bằng `JdbcClient` với tham số có tên
- [x] Biến dòng dữ liệu thành `record` tự động
- [x] Lấy khóa vừa sinh, chèn hàng loạt với tốc độ cao
- [x] Dùng chung transaction giữa JPA và JDBC, và cái bẫy đi kèm
- [x] Biết khi nào nên bỏ JPA, khi nào nên giữ

**Bản đồ bài học:**

```mermaid
mindmap
  root((JdbcClient))
    Truy vấn
      sql
      param
      query
      record
    Ghi
      update
      Khóa sinh ra
      Batch
    Chung với JPA
      Cùng transaction
      Phải flush
    Chọn công cụ
      JPA
      JdbcClient
      JdbcTemplate
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nếu đã học [phần JDBC của Java Core](../../java-core/jdbc/01-connecting-and-querying.md), hãy mở lại một ví dụ dài 25 dòng ở đó, rồi viết lại bằng `JdbcClient`. Còn 5 dòng.
> 2. Khi dạy, viết câu SQL chạy được trong công cụ quản lý database **trước**, rồi mới dán vào Java.
> 3. Đừng xem đây là đối thủ của JPA. Một dự án dùng cả hai là chuyện bình thường.

> [!NOTE]
> **Kiến thức cần có trước:** [JDBC trong Java Core](../../java-core/jdbc/01-connecting-and-querying.md), [GROUP BY](../../database/sql/04-sorting-and-grouping.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Chỉ cần `spring-boot-starter-jdbc` và `mysql-connector-j`. Có starter JPA rồi thì khỏi thêm.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Database là **MySQL 8**.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Truy vấn đầu tiên](#1-truy-vấn-đầu-tiên)
2. [Bốn cách lấy kết quả](#2-bốn-cách-lấy-kết-quả)
3. [Biến dòng thành object theo ý mình](#3-biến-dòng-thành-object-theo-ý-mình)
4. [Chèn hàng loạt](#4-chèn-hàng-loạt)
5. [Dùng chung với JPA](#5-dùng-chung-với-jpa)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp](#8-ví-dụ-tổng-hợp)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bà Tư có cô giúp việc rất khéo. Bà chỉ cần nói "dọn phòng khách", cô tự biết quét, lau, xếp gối. Bà không quan tâm cô dùng chổi nào. Cả năm trời, cách đó rất ổn.

Rồi tới ngày giỗ, bà muốn nấu nồi thịt kho **đúng kiểu bà nội**: lửa bao nhiêu, đường thắng tới màu nào, lật mấy lần. Giải thích cho cô còn lâu hơn tự làm. Bà xắn tay áo **vào bếp**.

Nhưng bà không bỏ cô giúp việc. Trong lúc bà đứng bếp, cô vẫn lau bàn, rửa rau, dọn chén. Bà chỉ tự làm **đúng nồi thịt kho**.

![Cô giúp việc lo việc hằng ngày, bà Tư tự vào bếp nấu món đặc biệt](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/09-story.png)

Đối chiếu sang Spring:

- Cô giúp việc là **JPA**: nói **cái gì**, nó tự lo **làm sao**.
- Bà tự vào bếp là **viết SQL**: kiểm soát từng chi tiết.
- Cô vẫn rửa rau, đưa chén là **`JdbcClient`**: lo mở kết nối, truyền tham số, đóng lại. Bạn chỉ viết câu SQL.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`JdbcClient`** | Cách viết SQL gọn nhất của Spring, có từ Spring 6.1 | Người phụ bếp |
| **`JdbcTemplate`** | Bản cũ hơn, `JdbcClient` xây trên nó | Người phụ bếp đời trước |
| **Row mapper** | Hàm biến một dòng thành một object | Khuôn đổ bánh |
| **Named parameter** | Tham số có tên `:email` thay cho dấu `?` | Hộc có dán nhãn |
| **Batch** | Gửi nhiều dòng trong một lượt | Bưng cả khay thay vì từng chén |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Viết truy vấn và cập nhật bằng `JdbcClient` |
| **Lần hai** | 4, 5 | Chèn hàng loạt, dùng chung với JPA |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi về `JdbcTemplate`, SQL động, streaming |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Truy vấn đầu tiên

Cấu hình database như cũ, không cần dòng `spring.jpa` nào. Bảng được tạo bằng file `schema.sql`, Spring Boot tự chạy khi khởi động nhờ `spring.sql.init.mode=always`:

```properties
# application.properties
spring.datasource.url=jdbc:mysql://localhost:3306/demo
spring.datasource.username=app
spring.datasource.password=secret
spring.sql.init.mode=always
```

```sql
-- schema.sql
CREATE TABLE IF NOT EXISTS products (
    id         BIGINT PRIMARY KEY AUTO_INCREMENT,
    name       VARCHAR(100) NOT NULL,
    category   VARCHAR(30)  NOT NULL,
    unit_price INT          NOT NULL
);
```

```java
// Product.java
package com.example.demo;

public record Product(Long id, String name, String category, int unitPrice) { }
```

```java
// ProductDao.java
package com.example.demo;

import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.jdbc.support.GeneratedKeyHolder;
import org.springframework.jdbc.support.KeyHolder;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;

@Repository
public class ProductDao {

    private final JdbcClient jdbc;

    public ProductDao(JdbcClient jdbc) {
        this.jdbc = jdbc;
    }

    public List<Product> findByCategory(String category) {
        return jdbc.sql("SELECT id, name, category, unit_price FROM products WHERE category = :category ORDER BY unit_price")
                .param("category", category)
                .query(Product.class)
                .list();
    }

    public Optional<Product> findById(long id) {
        return jdbc.sql("SELECT * FROM products WHERE id = :id")
                .param("id", id)
                .query(Product.class)
                .optional();
    }

    public int count() {
        return jdbc.sql("SELECT COUNT(*) FROM products").query(Integer.class).single();
    }

    public long insert(String name, String category, int unitPrice) {
        KeyHolder keys = new GeneratedKeyHolder();
        jdbc.sql("INSERT INTO products(name, category, unit_price) VALUES (:name, :category, :price)")
                .param("name", name)
                .param("category", category)
                .param("price", unitPrice)
                .update(keys);
        return keys.getKey().longValue();
    }

    public boolean changePrice(long id, int unitPrice) {
        return jdbc.sql("UPDATE products SET unit_price = :price WHERE id = :id")
                .param("price", unitPrice)
                .param("id", id)
                .update() == 1;                              // số dòng bị ảnh hưởng
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        ProductDao dao = SpringApplication.run(DemoApplication.class, args).getBean(ProductDao.class);
        System.out.println("id mới: " + dao.insert("Trà sữa", "drink", 30_000));
        dao.insert("Cà phê", "drink", 25_000);
        dao.insert("Bánh flan", "cake", 18_000);

        dao.findByCategory("drink").forEach(System.out::println);
        System.out.println("đổi giá món 1: " + dao.changePrice(1, 32_000));
        System.out.println("đổi giá món 99: " + dao.changePrice(99, 1));
        System.out.println(dao.findById(1));
        System.out.println(dao.findById(99));
        System.out.println("tổng số món: " + dao.count());
    }
}
```

**Kết quả:**

```text
id mới: 1
Product[id=2, name=Cà phê, category=drink, unitPrice=25000]
Product[id=1, name=Trà sữa, category=drink, unitPrice=30000]
đổi giá món 1: true
đổi giá món 99: false
Optional[Product[id=1, name=Trà sữa, category=drink, unitPrice=32000]]
Optional.empty
tổng số món: 3
```

Đọc như một câu: "**sql** này, với **param** này, **query** ra kiểu này, lấy **list**".

- Cột `unit_price` tự khớp với `unitPrice` của `record`.
- Tham số luôn đi qua `:ten`, an toàn với SQL injection.
- `update()` trả về **số dòng bị ảnh hưởng**. Bằng 0 nghĩa là không tìm thấy.

---

## 2. Bốn cách lấy kết quả

| Kết thúc bằng | Khi nào | Không có dòng nào | Có nhiều dòng |
| :--- | :--- | :--- | :--- |
| `.list()` | Danh sách | Danh sách rỗng | Bình thường |
| `.optional()` | Có thể có một dòng | `Optional.empty()` | Lỗi |
| `.single()` | Chắc chắn có đúng một dòng: đếm, tổng | **Lỗi** `EmptyResultDataAccessException` | Lỗi |
| `.stream()` | Rất nhiều dòng, xử lý dần | Rỗng | Bình thường, phải đóng |

> [!WARNING]
> `SELECT MAX(price) FROM products WHERE ...` **luôn** trả về một dòng, nhưng giá trị có thể là `NULL`. Dùng `.optional()` cho các phép gộp để khỏi bất ngờ.

---

## 3. Biến dòng thành object theo ý mình

`query(Product.class)` là đủ khi tên cột khớp tên thuộc tính. Khi cần tính toán hoặc ghép nhiều bảng thì viết lambda, nhận `ResultSet` và số thứ tự dòng:

```sql
-- schema.sql
CREATE TABLE IF NOT EXISTS orders (
    id        BIGINT PRIMARY KEY AUTO_INCREMENT,
    customer  VARCHAR(50) NOT NULL,
    total     INT NOT NULL,
    placed_on DATE NOT NULL
);
```

```sql
-- data.sql
INSERT INTO orders(customer, total, placed_on) VALUES
    ('An', 50000, '2026-11-02'), ('Chi', 80000, '2026-11-20'),
    ('An', 120000, '2026-12-05'), ('Lan', 30000, '2026-12-18'), ('An', 20000, '2026-12-24');
```

```java
// RevenueReport.java
package com.example.demo;

import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public class RevenueReport {

    public record MonthRow(String month, int orders, long total, long runningTotal, String bestCustomer) { }

    private final JdbcClient jdbc;

    public RevenueReport(JdbcClient jdbc) { this.jdbc = jdbc; }

    public List<MonthRow> byMonth() {
        return jdbc.sql("""
                        WITH monthly AS (
                            SELECT DATE_FORMAT(placed_on, '%Y-%m') AS month, COUNT(*) AS orders, SUM(total) AS total
                            FROM orders GROUP BY month
                        ), ranked AS (
                            SELECT DATE_FORMAT(placed_on, '%Y-%m') AS month, customer,
                                   ROW_NUMBER() OVER (PARTITION BY DATE_FORMAT(placed_on, '%Y-%m')
                                                      ORDER BY SUM(total) DESC) AS position
                            FROM orders GROUP BY month, customer
                        )
                        SELECT m.month, m.orders, m.total,
                               SUM(m.total) OVER (ORDER BY m.month) AS running_total,
                               r.customer AS best_customer
                        FROM monthly m JOIN ranked r ON r.month = m.month AND r.position = 1
                        ORDER BY m.month
                        """)
                .query((rs, rowNumber) -> new MonthRow(
                        rs.getString("month"), rs.getInt("orders"), rs.getLong("total"),
                        rs.getLong("running_total"), rs.getString("best_customer")))
                .list();
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args).getBean(RevenueReport.class)
                .byMonth().forEach(System.out::println);
    }
}
```

**Kết quả:**

```text
MonthRow[month=2026-11, orders=2, total=130000, runningTotal=130000, bestCustomer=Chi]
MonthRow[month=2026-12, orders=3, total=170000, runningTotal=300000, bestCustomer=An]
```

Doanh thu theo tháng, cộng dồn, kèm khách mua nhiều nhất tháng. Đây là loại câu mà **window function** làm rất gọn, còn JPQL thì không viết được hoặc rất khó đọc. Báo cáo kiểu này là chỗ `JdbcClient` tỏa sáng.

---

## 4. Chèn hàng loạt

Thêm 5 000 sản phẩm. So ba cách, trên MySQL thật:

```properties
# application.properties
spring.datasource.url=jdbc:mysql://localhost:3306/demo?rewriteBatchedStatements=true
spring.datasource.username=app
spring.datasource.password=secret
spring.sql.init.mode=always
```

```java
// ProductImporter.java
package com.example.demo;

import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Service;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.support.TransactionTemplate;

import java.util.List;

@Service
public class ProductImporter {

    public record NewProduct(String name, int unitPrice) { }

    private static final String INSERT = "INSERT INTO products(name, unit_price) VALUES (:name, :unitPrice)";

    private final JdbcClient jdbc;
    private final TransactionTemplate tx;

    public ProductImporter(JdbcClient jdbc, PlatformTransactionManager manager) {
        this.jdbc = jdbc;
        this.tx = new TransactionTemplate(manager);
    }

    public void oneByOne(List<NewProduct> products) {
        for (NewProduct p : products) insert(p);                         // mỗi dòng tự commit
    }

    public void oneTransaction(List<NewProduct> products) {
        tx.executeWithoutResult(status -> products.forEach(this::insert));
    }

    public void batch(List<NewProduct> products) {
        tx.executeWithoutResult(status -> jdbc.sql(INSERT).batch().entries(products).update());
    }

    private void insert(NewProduct p) {
        jdbc.sql(INSERT).paramSource(p).update();
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

import java.util.List;
import java.util.stream.IntStream;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        ProductImporter importer = SpringApplication.run(DemoApplication.class, args).getBean(ProductImporter.class);
        List<ProductImporter.NewProduct> products = IntStream.range(0, 5000)
                .mapToObj(i -> new ProductImporter.NewProduct("món " + i, i)).toList();

        importer.batch(products.subList(0, 500));                         // làm nóng máy
        long slow = time(() -> importer.oneByOne(products));
        long middle = time(() -> importer.oneTransaction(products));
        long fast = time(() -> importer.batch(products));
        System.out.println("từng dòng, mỗi dòng một commit: chậm nhất");
        System.out.println("một transaction nhanh hơn ít nhất 1,5 lần: " + (slow > middle * 1.5));
        System.out.println("batch nhanh hơn từng dòng ít nhất 10 lần: " + (slow > fast * 10));
    }

    static long time(Runnable work) {
        long start = System.nanoTime();
        work.run();
        return (System.nanoTime() - start) / 1_000_000;
    }
}
```

**Kết quả:**

```text
từng dòng, mỗi dòng một commit: chậm nhất
một transaction nhanh hơn ít nhất 1,5 lần: true
batch nhanh hơn từng dòng ít nhất 10 lần: true
```

Ba điều làm nên khác biệt: **gộp commit**, **gửi theo lô**, và tham số `rewriteBatchedStatements=true` trong URL, để driver MySQL ghép nhiều dòng thành một câu `INSERT`. Thiếu tham số đó thì batch gần như vô ích với MySQL. Số đo chi tiết ở [bài PreparedStatement](../../java-core/jdbc/02-prepared-statement.md).

`paramSource(p)` và `entries(products)` lấy thẳng `name`, `unitPrice` từ `record`, khỏi viết từng `.param(...)`.

> [!NOTE]
> `batch()` của `JdbcClient` có từ **Spring Framework 7.1**, tức là Spring Boot 4.2. Bản cũ hơn dùng `jdbcTemplate.batchUpdate(sql, danhSách, 500, (statement, p) -> { ... })`. Danh sách quá lớn thì tự chia thành từng khúc vài nghìn dòng.

---

## 5. Dùng chung với JPA

### 5.1. Cùng một transaction

Có starter JPA thì `JdbcClient` cũng có sẵn, và cả hai dùng **chung kết nối** trong một `@Transactional`. Lỗi ở đâu cũng hủy cả hai.

### 5.2. Cái bẫy: JPA chưa flush

```java
// Product.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "products")
public class Product {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private int price;
    protected Product() { }
    public Product(String name, int price) { this.name = name; this.price = price; }
    public void setPrice(int price) { this.price = price; }
    public int getPrice() { return price; }
}
```

```java
// PriceService.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class PriceService {
    private final EntityManager em;
    private final JdbcClient jdbc;

    public PriceService(EntityManager em, JdbcClient jdbc) { this.em = em; this.jdbc = jdbc; }

    @Transactional
    public void demo() {
        Product tea = new Product("trà", 100);
        em.persist(tea);

        tea.setPrice(200);                                     // mới sửa trong bộ nhớ
        System.out.println("JDBC thấy: " + priceByJdbc());
        em.flush();
        System.out.println("sau flush, JDBC thấy: " + priceByJdbc());

        jdbc.sql("UPDATE products SET price = 300").update();
        System.out.println("JDBC sửa thành 300, entity vẫn là: " + tea.getPrice());
        em.refresh(tea);
        System.out.println("sau refresh, entity là: " + tea.getPrice());
    }

    private int priceByJdbc() {
        return jdbc.sql("SELECT price FROM products").query(Integer.class).single();
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args).getBean(PriceService.class).demo();
    }
}
```

**Kết quả:**

```text
JDBC thấy: 100
sau flush, JDBC thấy: 200
JDBC sửa thành 300, entity vẫn là: 200
sau refresh, entity là: 300
```

`JdbcClient` nói chuyện thẳng với database, không biết gì về "cái bàn" của Hibernate ([bài 1](./01-entity-manager-and-persistence-context.md)). Vì vậy: **flush trước khi đọc bằng JDBC, refresh hoặc clear sau khi ghi bằng JDBC**. Cách đơn giản nhất: trong một phương thức chỉ dùng một trong hai.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. JPA hay `JdbcClient`?

![Bảng chọn: nghiệp vụ thêm sửa xóa dùng JPA, báo cáo và ghi hàng loạt dùng JdbcClient](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/09-choose.png)

| Việc | Nên dùng |
| :--- | :--- |
| Thêm, sửa, xóa có quy tắc nghiệp vụ | JPA |
| Danh sách, tìm kiếm thông thường | JPA với projection |
| Báo cáo có window function, CTE | `JdbcClient` |
| Chèn hay sửa hàng nghìn dòng | `JdbcClient` với `batch()` |
| Dịch vụ nhỏ, vài bảng, cả nhóm giỏi SQL | Chỉ `JdbcClient` là đủ |

### 6.2. `JdbcTemplate` có lỗi thời không?

Không. `JdbcClient` là lớp vỏ dễ dùng hơn bên ngoài nó. Code cũ dùng `jdbcTemplate.query(sql, rowMapper, args)` vẫn chạy tốt, không cần vội viết lại.

### 6.3. `IN` với một danh sách

Tham số có tên nhận thẳng `Collection`: `WHERE id IN (:ids)` với `.param("ids", List.of(1, 2, 3))`. Danh sách **rỗng** thì sinh ra SQL sai cú pháp, phải kiểm tra trước.

### 6.4. Tên bảng, tên cột động

`:ten` chỉ dùng cho **giá trị**. Tên cột sắp xếp thì phải nối chuỗi, và chỉ được lấy từ danh sách bạn tự định nghĩa, tuyệt đối không lấy thẳng từ người dùng:

```java
String column = switch (sort) { case "price" -> "unit_price"; case "name" -> "name"; default -> "id"; };
```

### 6.5. Lỗi được đổi thành gì?

`SQLException` khó dùng được Spring đổi thành các ngoại lệ có tên: `DuplicateKeyException`, `DataIntegrityViolationException`, `QueryTimeoutException`. Chúng là `RuntimeException` nên transaction tự rollback.

### 6.6. Đọc hàng triệu dòng

`.list()` giữ hết trong bộ nhớ. Dùng `.stream()` trong `try-with-resources`, đặt trong transaction, và với MySQL phải thêm `useCursorFetch=true` cùng `fetchSize`.

---

## 7. Đoán kết quả

### 7.1. Có lỗi không?

```java
String name = jdbc.sql("SELECT name FROM products WHERE id = :id")
        .param("id", 999)
        .query(String.class)
        .single();
```

Không có món nào mang số 999.

<details>
<summary><b>Xem đáp án</b></summary>

Ném `EmptyResultDataAccessException`. `single()` đòi **đúng một** dòng. Nên dùng `.optional().orElse("không có")`.

</details>

### 7.2. Bao nhiêu dòng?

```java
@Transactional
public void save(List<String> names) {
    for (String name : names) {
        jdbc.sql("INSERT INTO tags(name) VALUES (:n)").param("n", name).update();
    }
}
```

`name` có `UNIQUE`. Gọi với `["java", "spring", "java"]`.

<details>
<summary><b>Xem đáp án</b></summary>

**Không dòng nào.** Dòng thứ ba ném `DuplicateKeyException`, là `RuntimeException`, nên cả transaction được hoàn lại, kể cả hai dòng đầu.

</details>

---

## 8. Ví dụ tổng hợp

API thống kê cho trang quản trị: top sản phẩm bán chạy trong khoảng ngày, có giới hạn số dòng, chỉ dùng JDBC.

```sql
-- schema.sql
CREATE TABLE IF NOT EXISTS sales (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    product VARCHAR(50) NOT NULL,
    quantity INT NOT NULL,
    amount INT NOT NULL,
    sold_on DATE NOT NULL,
    INDEX idx_sold_on (sold_on)
);
```

```sql
-- data.sql
INSERT INTO sales(product, quantity, amount, sold_on) VALUES
    ('Trà sữa', 3, 90000, '2026-12-01'), ('Cà phê', 5, 125000, '2026-12-02'),
    ('Trà sữa', 4, 120000, '2026-12-10'), ('Bánh flan', 2, 36000, '2026-12-11'),
    ('Cà phê', 1, 25000, '2026-11-15');
```

```java
// SalesReport.java
package com.example.demo;

import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Repository;

import java.time.LocalDate;
import java.util.List;

@Repository
public class SalesReport {

    public record TopProduct(int position, String product, long quantity, long revenue, double percent) { }

    private final JdbcClient jdbc;

    public SalesReport(JdbcClient jdbc) { this.jdbc = jdbc; }

    public List<TopProduct> top(LocalDate from, LocalDate to, int limit) {
        return jdbc.sql("""
                        SELECT RANK() OVER (ORDER BY SUM(amount) DESC)              AS position,
                               product,
                               SUM(quantity)                                        AS quantity,
                               SUM(amount)                                          AS revenue,
                               ROUND(100 * SUM(amount) / SUM(SUM(amount)) OVER (), 1) AS percent
                        FROM sales
                        WHERE sold_on >= :from AND sold_on < :toExclusive
                        GROUP BY product
                        ORDER BY revenue DESC
                        LIMIT :limit
                        """)
                .param("from", from)
                .param("toExclusive", to.plusDays(1))
                .param("limit", limit)
                .query(TopProduct.class)
                .list();
    }
}
```

```java
// ReportController.java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.time.LocalDate;
import java.util.List;

@RestController
public class ReportController {
    private final SalesReport report;
    public ReportController(SalesReport report) { this.report = report; }

    @GetMapping("/reports/top-products")
    public List<SalesReport.TopProduct> top(@RequestParam LocalDate from, @RequestParam LocalDate to,
                                            @RequestParam(defaultValue = "10") int limit) {
        return report.top(from, to, Math.clamp(limit, 1, 100));
    }
}
```

```console
$ curl "localhost:8080/reports/top-products?from=2026-12-01&to=2026-12-31&limit=2"
[{"position":1,"product":"Trà sữa","quantity":7,"revenue":210000,"percent":56.6},{"position":2,"product":"Cà phê","quantity":5,"revenue":125000,"percent":33.7}]
```

Phần trăm tính trên **toàn bộ** doanh thu tháng 12, kể cả món không nằm trong top 2, vì `OVER ()` chạy trước `LIMIT`. Điều kiện ngày viết dạng nửa mở `>= from AND < to + 1` để dùng được index và không sót đơn cuối ngày.

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `No value supplied for the SQL parameter 'price'` | Quên `.param`, hoặc sai tên | So từng tên `:xxx` |
| `EmptyResultDataAccessException` | `single()` mà không có dòng nào | `optional()` |
| `IncorrectResultSizeDataAccessException` | Có nhiều hơn một dòng | `list()`, hoặc sửa câu SQL |
| Thuộc tính của `record` bị `null` hoặc 0 | Tên cột không khớp | Đặt tên cột bằng `AS`, `unit_price` khớp `unitPrice` |
| Batch vẫn chậm với MySQL | Thiếu `rewriteBatchedStatements=true` | Thêm vào URL |
| JDBC đọc ra dữ liệu cũ sau khi sửa entity | JPA chưa flush | `em.flush()` trước |
| `DuplicateKeyException` | Trùng khóa `UNIQUE` | Bắt và trả `409` |

---

## 10. Tóm tắt nhanh

- `jdbc.sql(...).param(...).query(Kiểu.class).list()`: gọn, an toàn, không phải tự đóng gì.
- `optional()` cho dòng có thể không có, `single()` chỉ cho phép đếm và tổng.
- `update()` trả về số dòng bị ảnh hưởng.
- `record` khớp tự động: `unit_price` thành `unitPrice`.
- Ghi nhiều dòng: `batch().entries(...)` trong một transaction, MySQL thêm `rewriteBatchedStatements=true`.
- Dùng chung với JPA được, nhớ `flush` và `refresh`.
- JPA cho nghiệp vụ, JDBC cho báo cáo và ghi hàng loạt.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Viết lại cho gọn

Viết lại đoạn sau bằng `JdbcClient`:

```java
try (Connection c = dataSource.getConnection();
     PreparedStatement ps = c.prepareStatement("SELECT email FROM users WHERE city = ?")) {
    ps.setString(1, city);
    try (ResultSet rs = ps.executeQuery()) {
        List<String> emails = new ArrayList<>();
        while (rs.next()) emails.add(rs.getString("email"));
        return emails;
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

```java
return jdbc.sql("SELECT email FROM users WHERE city = :city")
        .param("city", city)
        .query(String.class)
        .list();
```

Có một cột thì truyền thẳng kiểu của cột đó.

</details>

### 11.2. Vừa: Bảng xếp hạng

Bảng `scores(player, points)`. Viết `add(player, points)`: người mới thì chèn, người cũ thì cộng dồn, trong **một câu** SQL. Viết `top(n)`. Dữ liệu: An 10, Chi 25, An 20, Lan 5:

```text
Entry[player=An, points=30]
Entry[player=Chi, points=25]
```

<details>
<summary><b>Gợi ý</b></summary>

MySQL có `INSERT ... ON DUPLICATE KEY UPDATE`. `player` là khóa chính.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
-- schema.sql
CREATE TABLE IF NOT EXISTS scores (player VARCHAR(50) PRIMARY KEY, points INT NOT NULL);
```

```java
// ScoreBoard.java
package com.example.demo;

import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public class ScoreBoard {
    public record Entry(String player, int points) { }

    private final JdbcClient jdbc;
    public ScoreBoard(JdbcClient jdbc) { this.jdbc = jdbc; }

    public void add(String player, int points) {
        jdbc.sql("""
                INSERT INTO scores(player, points) VALUES (:player, :points) AS incoming
                ON DUPLICATE KEY UPDATE points = scores.points + incoming.points
                """).param("player", player).param("points", points).update();
    }

    public List<Entry> top(int limit) {
        return jdbc.sql("SELECT player, points FROM scores ORDER BY points DESC, player LIMIT :limit")
                .param("limit", limit).query(Entry.class).list();
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        ScoreBoard board = SpringApplication.run(DemoApplication.class, args).getBean(ScoreBoard.class);
        board.add("An", 10);
        board.add("Chi", 25);
        board.add("An", 20);
        board.add("Lan", 5);
        board.top(2).forEach(System.out::println);
    }
}
```

Một câu duy nhất nên an toàn khi nhiều người cùng cộng điểm. Nếu viết `SELECT` rồi `if` rồi `INSERT` hoặc `UPDATE`, hai request cùng lúc có thể cùng thấy "chưa có" và một cái bị lỗi trùng khóa.

</details>

### 11.3. Khó: Bộ lọc tùy chọn bằng SQL

Viết `search(String name, Integer maxPrice, String sort)` cho bảng `products` ở mục 1. Tham số nào `null` thì bỏ qua. `sort` chỉ nhận `price` và `name`. Không để lọt SQL injection.

<details>
<summary><b>Gợi ý</b></summary>

Ghép dần câu SQL và một `Map` tham số. Chỉ ghép **chữ do bạn viết**, giá trị của khách đi qua tham số.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public List<Product> search(String name, Integer maxPrice, String sort) {
    StringBuilder sql = new StringBuilder("SELECT * FROM products WHERE 1 = 1");
    Map<String, Object> params = new HashMap<>();

    if (name != null) {
        sql.append(" AND name LIKE :name");
        params.put("name", "%" + name + "%");
    }
    if (maxPrice != null) {
        sql.append(" AND unit_price <= :maxPrice");
        params.put("maxPrice", maxPrice);
    }
    sql.append(switch (sort == null ? "" : sort) {
        case "price" -> " ORDER BY unit_price, id";
        case "name" -> " ORDER BY name, id";
        default -> " ORDER BY id";
    });

    return jdbc.sql(sql.toString()).params(params).query(Product.class).list();
}
```

`WHERE 1 = 1` giúp mọi điều kiện sau đều bắt đầu bằng `AND`. Khách gửi `sort=price; DROP TABLE` thì rơi vào nhánh `default`, không có chữ nào của khách đi vào câu SQL.

</details>

---

## 12. Câu hỏi ôn tập

### Cơ bản

<details>
<summary><b>Câu 1:</b> <code>JdbcClient</code> là gì?</summary>

Công cụ của Spring để chạy SQL gọn gàng, tự lo mở và đóng kết nối, có từ Spring 6.1.

</details>

<details>
<summary><b>Câu 2:</b> Các bước của một truy vấn bằng <code>JdbcClient</code>?</summary>

`sql(...)`, `param(...)`, `query(Kiểu.class)`, rồi `list()`, `optional()` hoặc `single()`.

</details>

<details>
<summary><b>Câu 3:</b> Tham số có tên viết thế nào?</summary>

`:category` trong câu SQL và `.param("category", value)`.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao dùng tham số thay vì nối chuỗi?</summary>

Chống SQL injection và để database dùng lại kế hoạch chạy.

</details>

<details>
<summary><b>Câu 5:</b> <code>update()</code> trả về gì?</summary>

Số dòng bị ảnh hưởng. Bằng 0 thường nghĩa là không tìm thấy dòng cần sửa.

</details>

<details>
<summary><b>Câu 6:</b> Lấy <code>id</code> vừa sinh ra bằng cách nào?</summary>

Truyền `GeneratedKeyHolder` vào `update(keys)` rồi đọc `keys.getKey()`.

</details>

### Kết quả

<details>
<summary><b>Câu 7:</b> <code>single()</code> khác <code>optional()</code> thế nào?</summary>

`single()` ném lỗi khi không có dòng nào. `optional()` trả về rỗng.

</details>

<details>
<summary><b>Câu 8:</b> Khi nào dùng <code>single()</code>?</summary>

Khi chắc chắn có đúng một dòng, như `SELECT COUNT(*)`.

</details>

<details>
<summary><b>Câu 9:</b> Cột <code>unit_price</code> khớp với thuộc tính nào của <code>record</code>?</summary>

`unitPrice`. Spring tự đổi giữa hai kiểu viết.

</details>

<details>
<summary><b>Câu 10:</b> Khi nào phải viết lambda để đọc <code>ResultSet</code>?</summary>

Khi cần tính toán, đổi kiểu đặc biệt, hoặc ghép nhiều cột thành object lồng nhau.

</details>

<details>
<summary><b>Câu 11:</b> <code>MAX(price)</code> trên tập rỗng trả về gì?</summary>

Một dòng có giá trị `NULL`, nên dùng `optional()`.

</details>

<details>
<summary><b>Câu 12:</b> Đọc hàng triệu dòng thì dùng gì?</summary>

`stream()` trong `try-with-resources`, kèm `fetchSize`, thay vì `list()`.

</details>

### Batch

<details>
<summary><b>Câu 13:</b> Ba yếu tố giúp chèn 5 000 dòng nhanh?</summary>

Gom vào một transaction, gửi theo lô bằng `batch()`, và `rewriteBatchedStatements=true` với MySQL.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao mỗi dòng một commit lại chậm?</summary>

Mỗi lần commit phải ghi xuống đĩa để bảo đảm không mất dữ liệu.

</details>

<details>
<summary><b>Câu 15:</b> Chèn cả danh sách bằng <code>JdbcClient</code> thế nào?</summary>

`jdbc.sql(...).batch().entries(danhSách).update()`, có từ Spring 7.1. Bản cũ dùng `JdbcTemplate.batchUpdate`.

</details>

<details>
<summary><b>Câu 16:</b> <code>paramSource(record)</code> làm gì?</summary>

Lấy tham số từ các thuộc tính cùng tên của object, khỏi viết từng `.param`.

</details>

### Dùng với JPA

<details>
<summary><b>Câu 17:</b> JPA và <code>JdbcClient</code> có dùng chung transaction được không?</summary>

Có, trong cùng `@Transactional` chúng dùng chung một kết nối.

</details>

<details>
<summary><b>Câu 18:</b> Sửa entity rồi đọc bằng JDBC ngay thì thấy gì?</summary>

Giá trị cũ, vì Hibernate chưa flush. Phải `em.flush()` trước.

</details>

<details>
<summary><b>Câu 19:</b> Sửa bằng JDBC thì entity trong bộ nhớ ra sao?</summary>

Vẫn giữ giá trị cũ, cần `refresh` hoặc `clear`.

</details>

<details>
<summary><b>Câu 20:</b> Khi nào nên chọn <code>JdbcClient</code> thay cho JPA?</summary>

Báo cáo phức tạp có window function hoặc CTE, ghi hàng loạt, truy vấn cần tối ưu từng chữ.

</details>

<details>
<summary><b>Câu 21:</b> Khi nào nên giữ JPA?</summary>

Thêm, sửa, xóa có quy tắc nghiệp vụ và quan hệ giữa các entity.

</details>

### Chi tiết

<details>
<summary><b>Câu 22:</b> <code>JdbcTemplate</code> có nên bỏ không?</summary>

Không cần. `JdbcClient` xây trên nó, code cũ vẫn chạy tốt.

</details>

<details>
<summary><b>Câu 23:</b> <code>WHERE id IN (:ids)</code> với danh sách rỗng thì sao?</summary>

Câu SQL sai cú pháp. Phải kiểm tra và trả về rỗng ngay.

</details>

<details>
<summary><b>Câu 24:</b> Có dùng <code>:column</code> cho tên cột sắp xếp được không?</summary>

Không, tham số chỉ dành cho giá trị. Tên cột phải chọn từ danh sách tự định nghĩa.

</details>

<details>
<summary><b>Câu 25:</b> Trùng khóa <code>UNIQUE</code> thì Spring ném ngoại lệ gì?</summary>

`DuplicateKeyException`, là con của `DataIntegrityViolationException`.

</details>

<details>
<summary><b>Câu 26:</b> <code>spring.sql.init.mode=always</code> để làm gì?</summary>

Cho Spring Boot chạy `schema.sql` và `data.sql` khi khởi động.

</details>

<details>
<summary><b>Câu 27:</b> Có nên dùng <code>schema.sql</code> cho dự án thật không?</summary>

Không. Dùng Flyway để có lịch sử thay đổi.

</details>

<details>
<summary><b>Câu 28:</b> <code>INSERT ... ON DUPLICATE KEY UPDATE</code> có lợi gì?</summary>

Chèn hoặc cập nhật trong một câu, an toàn khi nhiều request cùng chạy.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao điều kiện ngày nên viết <code>&gt;= from AND &lt; to + 1 ngày</code>?</summary>

Dùng được index và không sót dữ liệu của ngày cuối khi cột có giờ.

</details>

<details>
<summary><b>Câu 30:</b> <code>SUM(SUM(amount)) OVER ()</code> nghĩa là gì?</summary>

Tổng của các tổng theo nhóm, tính trên mọi nhóm, dùng để ra phần trăm.

</details>

---

| [« Bài 8: Transaction chuyên sâu](./08-transactions-in-depth.md) | [Về đầu trang](#bài-9-viết-sql-trực-tiếp-với-jdbcclient) | [Bài 10: Flyway »](./10-flyway-migrations.md) |
| :--- | :---: | ---: |
