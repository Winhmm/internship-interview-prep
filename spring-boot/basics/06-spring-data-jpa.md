# Bài 6: Cất dữ liệu vào MySQL (Spring Data JPA)

> **Spring Boot · Căn bản · Bài 6/15**
>
> Tắt ứng dụng là mất hết sách. Hôm nay ta chữa dứt điểm: nối vào **MySQL thật**. Điều bất ngờ là bạn sẽ **xóa** nhiều code hơn là viết thêm. Cả class `InMemoryBookRepository` dài ngoằng được thay bằng một interface **gần như rỗng**.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt JDBC, JPA, Hibernate, Spring Data JPA
- [x] Nối Spring Boot với MySQL và biến một class thành một bảng
- [x] Viết câu truy vấn chỉ bằng cách **đặt tên phương thức**
- [x] Dùng `@Transactional` đúng, và tránh ba cái bẫy của nó
- [x] Nối hai bảng, nhận ra và sửa lỗi N+1

**Bản đồ bài học:**

```mermaid
mindmap
  root((Spring Data JPA))
    Nền tảng
      JPA là bản quy định
      Hibernate là người làm
      Spring Data viết hộ
    Khai báo
      Entity
      Id
      Repository
    Truy vấn
      Theo tên phương thức
      Query
      Phân trang
    Transaction
      Tất cả hoặc không gì
      Tự lưu thay đổi
    Quan hệ
      ManyToOne
      N cộng 1
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Luôn bật hiện SQL (`show-sql`). JPA không phải phép màu, nó chỉ **viết SQL hộ bạn**. Không nhìn SQL là học vẹt.
> 2. Mở song song một cửa sổ MySQL. Gọi API xong, tự `SELECT` để thấy dữ liệu nằm đó.
> 3. Khi dạy, viết `findByPriceLessThan` lên bảng rồi cho cả lớp **đoán câu SQL** trước khi chạy.

> [!NOTE]
> **Kiến thức cần có trước:** chia ba lớp ([bài 5](./05-layered-architecture.md)), SQL cơ bản ([phần SQL](../../database/sql/01-fundamentals.md)), biết transaction là gì ([bài Transaction](../../database/sql/08-transactions.md)).
>
> **Về kết quả trong bài:** chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, **Hibernate 7.4** và **MySQL 8**. Vì `show-sql=true` nên cửa sổ chạy còn in rất nhiều dòng `Hibernate: ...`. Trong bài, các dòng đó được lược bớt, chỉ chép ra khi cần đọc.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [JDBC, JPA, Hibernate, Spring Data](#1-jdbc-jpa-hibernate-spring-data)
2. [Chuẩn bị](#2-chuẩn-bị)
3. [Entity: class ứng với một bảng](#3-entity-class-ứng-với-một-bảng)
4. [Repository: interface gần như rỗng](#4-repository-interface-gần-như-rỗng)
5. [Lắp vào ba lớp](#5-lắp-vào-ba-lớp)
6. [Đặt tên phương thức là ra câu truy vấn](#6-đặt-tên-phương-thức-là-ra-câu-truy-vấn)
7. [Phân trang và sắp xếp](#7-phân-trang-và-sắp-xếp)
8. [@Transactional: tất cả hoặc không gì cả](#8-transactional-tất-cả-hoặc-không-gì-cả)
9. [Nối hai bảng](#9-nối-hai-bảng)
10. [Nhìn cho ra câu SQL](#10-nhìn-cho-ra-câu-sql)
11. [ddl-auto và Flyway](#11-ddl-auto-và-flyway)
12. [Interface rỗng chạy bằng cách nào?](#12-interface-rỗng-chạy-bằng-cách-nào)
13. [Đoán kết quả](#13-đoán-kết-quả)
14. [Lỗi thường gặp](#14-lỗi-thường-gặp)
15. [Tóm tắt nhanh](#15-tóm-tắt-nhanh)
16. [Bài tập thực hành](#16-bài-tập-thực-hành)
17. [Câu hỏi ôn tập](#17-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Thủ kho của An giờ phải làm việc với một **kho tổng** rất lớn, nơi nhân viên chỉ nói một thứ tiếng: SQL. Mỗi lần lấy đồ, thủ kho phải tự viết phiếu bằng tiếng đó, mang ra, nhận về một đống hộp không tên, rồi ngồi xếp từng món lên đúng kệ. Phiếu nào cũng na ná nhau, và viết sai một chữ là về tay không.

An thuê một **người phiên dịch**. Từ đó thủ kho chỉ cần nói: "tìm sách **theo giá nhỏ hơn** 50 nghìn". Người phiên dịch viết phiếu, mang đi, rồi mang về những cuốn sách đã xếp sẵn.

Một hôm phiếu đi chậm bất thường. Hóa ra thủ kho hỏi "cho tôi 100 cuốn sách", rồi với **từng cuốn** lại hỏi thêm "tác giả cuốn này là ai?". Người phiên dịch chạy đi chạy lại 101 chuyến. Anh ta không sai, chỉ là không ai **để ý** anh ta đang làm gì.

![Thủ kho nói bằng tiếng Java, người phiên dịch viết phiếu SQL cho kho tổng và mang về sách đã xếp sẵn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/06-story.png)

Thủ kho là **repository**, người phiên dịch là **Hibernate**, kho tổng là **MySQL**. Bài này dạy cách nói chuyện với người phiên dịch, và cách **liếc xem** anh ta đang viết gì.

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **ORM** | Kỹ thuật ghép object với dòng trong bảng | Nghề phiên dịch |
| **JPA** | Bản quy định: nhãn nào nghĩa là gì, có những phương thức nào | Giáo trình phiên dịch |
| **Hibernate** | Thư viện làm theo quy định đó | Người phiên dịch cụ thể |
| **Entity** | Class ứng với một bảng, mỗi object là một dòng | Mẫu hộp trong kho |
| **Repository** | Interface để đọc ghi một loại entity | Quầy giao nhận |
| **Transaction** | Nhóm việc phải xong hết, hoặc coi như chưa làm gì | Chuyển khoản: trừ và cộng phải đi cùng nhau |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4, 5, 6 | Nối được MySQL, đọc ghi và tìm kiếm |
| **Lần hai** | 7, 8, 9, 10 | Phân trang, transaction, nối bảng, tránh N+1 |
| **Khi ôn phỏng vấn** | 11, 12 | Nói được về `ddl-auto`, Flyway và cách interface rỗng chạy được |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#16-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. JDBC, JPA, Hibernate, Spring Data

Bốn cái tên này làm rối mọi người mới. Chúng xếp **chồng lên nhau**:

![Code của bạn gọi Spring Data JPA, bên dưới là JPA và Hibernate, dưới nữa là JDBC, cuối cùng là MySQL](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/06-stack.png)

**JDBC** là cách thấp nhất Java nói chuyện với database. Tìm một cuốn sách bằng JDBC:

```java
String sql = "SELECT id, title, price FROM books WHERE id = ?";
try (Connection con = dataSource.getConnection();
     PreparedStatement ps = con.prepareStatement(sql)) {
    ps.setLong(1, id);
    try (ResultSet rs = ps.executeQuery()) {
        if (!rs.next()) return Optional.empty();
        Book book = new Book();                       // tự chép từng cột sang từng thuộc tính
        book.setId(rs.getLong("id"));
        book.setTitle(rs.getString("title"));
        book.setPrice(rs.getInt("price"));
        return Optional.of(book);
    }
}
```

Mười mấy dòng cho **một** câu truy vấn, bảng nào cũng lặp lại y vậy. Với Spring Data JPA, bạn viết:

```java
repository.findById(id)
```

| Tên | Là gì | Bạn chạm vào nó khi |
| :--- | :--- | :--- |
| **JDBC** | Cách Java gửi SQL đi | Gần như không, nó nằm bên dưới |
| **JPA** | Bản **quy định**, gồm các nhãn như `@Entity`, `@Id` | Viết entity |
| **Hibernate** | Thư viện **làm thật**: đọc nhãn, viết SQL | Đọc log SQL, đọc thông báo lỗi |
| **Spring Data JPA** | Lớp trên cùng, viết hộ cả repository | Hằng ngày |

> **Câu phỏng vấn quen thuộc:** "JPA khác Hibernate thế nào?" JPA là bản quy định, Hibernate là thư viện làm theo bản đó. Giống `List` là interface, còn `ArrayList` là class cài đặt.

---

## 2. Chuẩn bị

### 2.1. Bật MySQL

Dùng Docker là nhanh nhất ([bài về container](../../devops/docker/02-containers.md)):

```bash
docker run -d --name bookstore-db -p 3306:3306 -e MYSQL_ROOT_PASSWORD=secret -e MYSQL_DATABASE=bookstore -v bookstore-data:/var/lib/mysql mysql:8.4
```

Đã cài MySQL sẵn trên máy thì chỉ cần tạo database:

```sql
CREATE DATABASE bookstore;
```

Đọc nhanh lệnh Docker: `-p 3306:3306` để ứng dụng trên máy bạn gọi vào được, `MYSQL_DATABASE` để có sẵn database `bookstore`, `-v` để xóa container vẫn còn dữ liệu. Báo `port is already allocated` nghĩa là máy đã có một MySQL khác đang giữ cổng 3306: tắt nó đi, hoặc đổi thành `-p 3307:3306` rồi sửa cổng trong `application.properties`.

### 2.2. Thêm thư viện

Trong `pom.xml`, thêm hai dependency rồi bấm nút tải lại Maven:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>
```

Cái đầu mang về Hibernate và Spring Data. Cái sau là **driver**, bộ phận biết nói chuyện riêng với MySQL.

### 2.3. Khai báo kết nối

Trong `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/bookstore
spring.datasource.username=root
spring.datasource.password=secret

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.web.error.include-message=always
```

| Dòng | Nghĩa |
| :--- | :--- |
| `url` | Loại database, máy nào, cổng nào, database tên gì |
| `ddl-auto=update` | Tự tạo bảng theo entity. Chỉ dùng **lúc học**, mục 11 nói rõ |
| `show-sql=true` | In mọi câu SQL ra log |

> [!CAUTION]
> Mật khẩu viết thẳng ở đây chỉ hợp với máy cá nhân. Đừng đẩy mật khẩu thật lên GitHub. Bài 8 sẽ dạy cách để riêng.

**Khởi động mà báo lỗi?**

| Thông báo | Nguyên nhân |
| :--- | :--- |
| `Failed to configure a DataSource: 'url' attribute is not specified` | Thêm thư viện rồi nhưng chưa khai báo `spring.datasource.url` |
| `Communications link failure` | MySQL chưa chạy, hoặc sai cổng |
| `Access denied for user` | Sai tên hoặc mật khẩu |
| `Unknown database 'bookstore'` | Chưa tạo database |

---

## 3. Entity: class ứng với một bảng

```java
package com.example.demo.book;

import jakarta.persistence.*;

@Entity                                                     // class này ứng với một bảng
@Table(name = "books")                                      // tên bảng
public class Book {

    @Id                                                     // khóa chính
    @GeneratedValue(strategy = GenerationType.IDENTITY)     // để MySQL tự tăng
    private Long id;

    @Column(nullable = false, unique = true, length = 200)
    private String title;

    @Column(nullable = false)
    private int price;

    @Column(nullable = false)
    private int importPrice;

    @Column(nullable = false)
    private int stock;

    protected Book() {                                      // JPA cần constructor rỗng
    }

    public Book(String title, int price, int importPrice, int stock) {
        this.title = title;
        this.price = price;
        this.importPrice = importPrice;
        this.stock = stock;
    }

    public Long getId() { return id; }
    public String getTitle() { return title; }
    public int getPrice() { return price; }
    public int getImportPrice() { return importPrice; }
    public int getStock() { return stock; }

    public void setPrice(int price) { this.price = price; }
    public void setStock(int stock) { this.stock = stock; }
}
```

![Class Book ứng với bảng books, mỗi thuộc tính là một cột, mỗi object là một dòng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/06-entity.png)

**Bốn thắc mắc hay gặp:**

- **Sao không dùng `record` nữa?** JPA cần constructor rỗng và cần sửa được giá trị sau khi tạo. `record` không cho cả hai. DTO thì vẫn dùng `record`.
- **Sao `id` là `Long` chứ không phải `long`?** Sách chưa lưu thì **chưa có** số. `null` nói được điều đó, còn `long` sẽ là `0`, dễ hiểu nhầm.
- **Sao không có `setId` và `setTitle`?** Số do MySQL cấp, còn tên sách thì cửa hàng này không cho đổi. Chỉ mở ra những gì được phép sửa.
- **`import` nào mới đúng?** `jakarta.persistence`. Bài cũ trên mạng ghi `javax.persistence`, đó là tên trước Spring Boot 3.

Chạy ứng dụng, Hibernate thấy chưa có bảng nên tự tạo:

```sql
create table books (id bigint not null auto_increment, import_price integer not null, price integer not null, stock integer not null, title varchar(200) not null, primary key (id)) engine=InnoDB
```

(Sau đó thêm một lệnh nữa để đặt `title` là duy nhất. Thứ tự các cột trên máy bạn có thể khác, không ảnh hưởng gì.) Xem bảng trong MySQL:

```sql
DESCRIBE books;
```

**Kết quả:**

```text
+--------------+--------------+------+-----+---------+----------------+
| Field        | Type         | Null | Key | Default | Extra          |
+--------------+--------------+------+-----+---------+----------------+
| id           | bigint       | NO   | PRI | NULL    | auto_increment |
| import_price | int          | NO   |     | NULL    |                |
| price        | int          | NO   |     | NULL    |                |
| stock        | int          | NO   |     | NULL    |                |
| title        | varchar(200) | NO   | UNI | NULL    |                |
+--------------+--------------+------+-----+---------+----------------+
```

Để ý `importPrice` trong Java thành `import_price` trong bảng. Spring Boot tự đổi kiểu viết hoa giữa chữ sang gạch dưới, đúng thói quen của mỗi bên.

---

## 4. Repository: interface gần như rỗng

```java
public interface BookRepository extends JpaRepository<Book, Long> {
}
```

Hết rồi. Không có class cài đặt nào cả, **đừng đi tìm**. `<Book, Long>` nghĩa là: quản lý `Book`, khóa chính kiểu `Long`. Spring Data tự tạo object thực hiện interface này lúc khởi động (mục 12 sẽ tự làm thử một cái).

Bạn được tặng sẵn:

| Phương thức | Việc | SQL tương ứng |
| :--- | :--- | :--- |
| `findAll()` | Lấy tất cả | `select ... from books` |
| `findById(2L)` | Tìm theo số, trả `Optional` | `select ... where id=?` |
| `save(book)` | `id` rỗng thì thêm, có rồi thì cập nhật | `insert` hoặc `update` |
| `deleteById(2L)` | Xóa | `delete ... where id=?` |
| `existsById(2L)` | Có hay không | `select count(*) ...` |
| `count()` | Đếm | `select count(*) from books` |

> Vì sao không cần `@Repository`? Spring Data tìm theo việc interface có **kế thừa** `JpaRepository` hay không, nên không cần dán nhãn.

---

## 5. Lắp vào ba lớp

### 5.1. Xóa một class, sửa một chút service

**Xóa** `InMemoryBookRepository`. Interface `BookRepository` cũ thay bằng:

```java
package com.example.demo.book;

import jakarta.persistence.LockModeType;
import java.util.Optional;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

public interface BookRepository extends JpaRepository<Book, Long> {

    boolean existsByTitleIgnoreCase(String title);             // mục 6 giải thích

    @Lock(LockModeType.PESSIMISTIC_WRITE)                      // mục 5.3 giải thích
    @Query("select b from Book b where b.id = :id")
    Optional<Book> findByIdForUpdate(@Param("id") Long id);
}
```

`BookService`, giữ nguyên các luật của [bài 5](./05-layered-architecture.md#4-bước-2-gom-luật-vào-service):

```java
package com.example.demo.book;

import java.util.List;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class BookService {

    private final BookRepository repository;

    public BookService(BookRepository repository) {
        this.repository = repository;
    }

    @Transactional(readOnly = true)
    public List<BookResponse> findAll() {
        return repository.findAll().stream().map(BookResponse::from).toList();
    }

    @Transactional(readOnly = true)
    public BookResponse findById(long id) {
        return repository.findById(id)
                .map(BookResponse::from)
                .orElseThrow(() -> new BookNotFoundException(id));
    }

    @Transactional
    public BookResponse create(BookRequest request) {
        if (request.title() == null || request.title().isBlank()) {
            throw new InvalidBookException("title is required");
        }
        if (request.price() < request.importPrice()) {
            throw new InvalidBookException("price must not be lower than import price");
        }
        if (repository.existsByTitleIgnoreCase(request.title())) {
            throw new ConflictException("book already exists: " + request.title());
        }
        return BookResponse.from(repository.save(request.toBook()));
    }

    @Transactional
    public BookResponse sell(long id, int quantity) {
        if (quantity <= 0) {
            throw new InvalidBookException("quantity must be positive");
        }
        Book book = repository.findByIdForUpdate(id).orElseThrow(() -> new BookNotFoundException(id));
        if (book.getStock() < quantity) {
            throw new ConflictException("only " + book.getStock() + " left");
        }
        book.setStock(book.getStock() - quantity);             // không cần gọi save, xem mục 8.2
        return BookResponse.from(book);
    }

    @Transactional
    public void delete(long id) {
        if (!repository.existsById(id)) {
            throw new BookNotFoundException(id);
        }
        repository.deleteById(id);
    }
}
```

Khác bài 5 ở ba điểm: có `@Transactional` (mục 8), hết `synchronized` (mục 5.3), và service trả thẳng **DTO**. Entity có liên hệ ngầm với database trong lúc transaction còn mở, nên đổi sang DTO **trước khi ra khỏi service** thì an toàn nhất, mục 9.4 sẽ cho thấy vì sao.

<details>
<summary><b>Các file còn lại: controller, DTO, exception</b> (gần như y hệt bài 5)</summary>

```java
package com.example.demo.book;

import java.net.URI;
import java.util.List;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/books")
public class BookController {

    private final BookService service;

    public BookController(BookService service) {
        this.service = service;
    }

    @GetMapping
    public List<BookResponse> findAll() {
        return service.findAll();
    }

    @GetMapping("/{id}")
    public BookResponse findById(@PathVariable long id) {
        return service.findById(id);
    }

    @PostMapping
    public ResponseEntity<BookResponse> create(@RequestBody BookRequest request) {
        BookResponse saved = service.create(request);
        return ResponseEntity.created(URI.create("/api/books/" + saved.id())).body(saved);
    }

    @PostMapping("/{id}/sell")
    public BookResponse sell(@PathVariable long id, @RequestParam int quantity) {
        return service.sell(id, quantity);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable long id) {
        service.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

```java
package com.example.demo.book;

public record BookRequest(String title, int price, int importPrice, int stock) {

    public Book toBook() {
        return new Book(title, price, importPrice, stock);
    }
}
```

```java
package com.example.demo.book;

public record BookResponse(long id, String title, int price, boolean inStock) {

    public static BookResponse from(Book book) {
        return new BookResponse(book.getId(), book.getTitle(), book.getPrice(), book.getStock() > 0);
    }
}
```

Ba exception `InvalidBookException`, `ConflictException`, `BookNotFoundException` lấy từ [bài 5, mục 7](./05-layered-architecture.md#7-báo-lỗi-từ-service), chỉ đổi tham số của `BookNotFoundException` từ `int` sang `long`.

</details>

### 5.2. Thử: tắt đi bật lại

```console
$ curl -s -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"Tắt đèn","price":38000,"importPrice":25000,"stock":5}'
{"id":1,"title":"Tắt đèn","price":38000,"inStock":true}
$ curl -s -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"Số đỏ","price":62000,"importPrice":40000,"stock":8}'
{"id":2,"title":"Số đỏ","price":62000,"inStock":true}
$ curl -s -X POST "localhost:8080/api/books/2/sell?quantity=3"
{"id":2,"title":"Số đỏ","price":62000,"inStock":true}
```

Giờ **tắt hẳn ứng dụng rồi chạy lại**:

```console
$ curl -s localhost:8080/api/books
[{"id":1,"title":"Tắt đèn","price":38000,"inStock":true},{"id":2,"title":"Số đỏ","price":62000,"inStock":true}]
```

Sách vẫn còn. Nhìn tận mắt trong MySQL:

```sql
SELECT * FROM books;
```

**Kết quả:**

```text
+----+--------------+-------+-------+-------------+
| id | import_price | price | stock | title       |
+----+--------------+-------+-------+-------------+
|  1 |        25000 | 38000 |     5 | Tắt đèn     |
|  2 |        40000 | 62000 |     5 | Số đỏ       |
+----+--------------+-------+-------+-------------+
```

Hai điều đáng để ý. Kho của Số đỏ là 5, tức là lần bán 3 cuốn trước khi tắt cũng đã được lưu. Và cột `import_price` có trong bảng nhưng **không** hiện ra ở JSON, nhờ API trả về DTO chứ không trả thẳng entity.

### 5.3. Hai mươi khách tranh năm cuốn

"Tắt đèn" còn 5 cuốn. Cho 20 khách bấm mua **cùng một lúc**, mỗi người một cuốn, rồi đếm xem có bao nhiêu người mua được:

```console
$ seq 20 | xargs -P 20 -I{} curl -s -o /dev/null -w "%{http_code}\n" -X POST "localhost:8080/api/books/1/sell?quantity=1" | sort | uniq -c
      5 200
     15 409
```

```sql
SELECT title, stock FROM books WHERE id = 1;
```

**Kết quả:**

```text
+-------------+-------+
| title       | stock |
+-------------+-------+
| Tắt đèn     |     0 |
+-------------+-------+
```

Đúng 5 người mua được, 15 người nhận 409, kho về 0, **không âm**. Bí quyết là `@Lock(PESSIMISTIC_WRITE)`: Hibernate thêm `for update` vào cuối câu `select`, và MySQL bắt những người đến sau **chờ** tới lượt. Nhờ khóa nằm ở database, cách này vẫn đúng khi có nhiều server, điều mà `synchronized` không làm được. Chi tiết ở [bài về race condition](../../system-design/01-race-condition.md).

---

## 6. Đặt tên phương thức là ra câu truy vấn

### 6.1. Công thức

Bạn chỉ **khai báo** tên phương thức, Spring Data đọc cái tên đó rồi tự viết SQL:

![Tên findByPriceLessThanOrderByPriceAsc được cắt thành find, điều kiện giá nhỏ hơn, sắp theo giá tăng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/06-derived-query.png)

```java
package com.example.demo.book;

import java.util.List;
import java.util.Optional;
import org.springframework.data.jpa.repository.JpaRepository;

public interface BookRepository extends JpaRepository<Book, Long> {

    Optional<Book> findByTitle(String title);

    List<Book> findByPriceLessThanOrderByPriceAsc(int price);

    List<Book> findByTitleContainingIgnoreCase(String keyword);

    List<Book> findByPriceBetweenAndStockGreaterThan(int from, int to, int stock);

    List<Book> findTop2ByOrderByPriceDesc();

    boolean existsByTitleIgnoreCase(String title);

    long countByStock(int stock);
}
```

Để thử nhanh mà không cần viết controller, tạo class `Lab`. `CommandLineRunner` là thứ Spring Boot tự chạy khi đã sẵn sàng:

```java
package com.example.demo.book;

import java.util.List;
import org.springframework.boot.CommandLineRunner;
import org.springframework.stereotype.Component;

@Component
public class Lab implements CommandLineRunner {

    private final BookRepository books;

    public Lab(BookRepository books) {
        this.books = books;
    }

    @Override
    public void run(String... args) {
        books.deleteAll();
        books.saveAll(List.of(
                new Book("Tắt đèn", 38000, 25000, 5),
                new Book("Số đỏ", 62000, 40000, 0),
                new Book("Dế Mèn phiêu lưu ký", 45000, 30000, 10),
                new Book("Đất rừng phương Nam", 85000, 60000, 2)));

        show("Under 50000", books.findByPriceLessThanOrderByPriceAsc(50000));
        show("Title has 'ĐỎ'", books.findByTitleContainingIgnoreCase("ĐỎ"));
        show("40000-90000, more than 1 left", books.findByPriceBetweenAndStockGreaterThan(40000, 90000, 1));
        show("Top 2 expensive", books.findTop2ByOrderByPriceDesc());
        System.out.println("Sold out: " + books.countByStock(0));
        System.out.println("Has 'số đỏ'? " + books.existsByTitleIgnoreCase("số đỏ"));
        System.out.println("Chí Phèo: " + books.findByTitle("Chí Phèo").map(Book::getTitle).orElse("not found"));
    }

    private void show(String label, List<Book> list) {
        System.out.println(label + ": " + list.stream().map(Book::getTitle).toList());
    }
}
```

**Kết quả:**

```text
Under 50000: [Tắt đèn, Dế Mèn phiêu lưu ký]
Title has 'ĐỎ': [Số đỏ]
40000-90000, more than 1 left: [Dế Mèn phiêu lưu ký, Đất rừng phương Nam]
Top 2 expensive: [Đất rừng phương Nam, Số đỏ]
Sold out: 1
Has 'số đỏ'? true
Chí Phèo: not found
```

### 6.2. Bảng từ khóa

| Tên phương thức | Phần `where` của SQL |
| :--- | :--- |
| `findByTitle` | `title = ?` |
| `findByPriceLessThan` / `LessThanEqual` | `price < ?` / `price <= ?` |
| `findByPriceGreaterThan` | `price > ?` |
| `findByPriceBetween` | `price between ? and ?` |
| `findByTitleContaining` | `title like '%...%'` |
| `findByTitleStartingWith` | `title like '...%'` |
| `findByTitleIsNull` | `title is null` |
| `findByIdIn(List<Long> ids)` | `id in (?, ?, ...)` |
| `findByTitleAndPrice` / `Or` | `title = ? and price = ?` / `or` |
| `...OrderByPriceDesc` | thêm `order by price desc` |
| `findTop3By...` | thêm `limit 3` |

Đầu tên có thể là `find` (lấy), `exists` (có không), `count` (đếm), `delete` (xóa).

> [!WARNING]
> Tên phải khớp **tên thuộc tính trong class**, không phải tên cột. Viết `findByTitel` thì ứng dụng **không khởi động được**, báo `No property 'titel' found for type 'Book'`. Nghe khó chịu nhưng là chuyện tốt: sai là biết ngay, không đợi tới lúc khách bấm.

> [!NOTE]
> **MySQL vốn đã không phân biệt hoa thường** khi so sánh chữ với kiểu mặc định, và còn **bỏ qua cả dấu**: `Tắt đèn` bằng `Tat den`. Tiện cho tìm kiếm, nhưng cũng có nghĩa là cột `unique` sẽ từ chối hai tên chỉ khác nhau ở dấu.

### 6.3. Khi tên dài quá: @Query

`findByPriceBetweenAndStockGreaterThanAndTitleContainingIgnoreCaseOrderByPriceAsc` là lúc nên dừng lại. Từ ba điều kiện trở lên, viết thẳng câu truy vấn:

```java
@Query("""
        select b from Book b
        where b.stock > 0 and b.price <= :maxPrice
        order by b.price
        """)
List<Book> findAvailable(@Param("maxPrice") int maxPrice);
```

Đây là **JPQL**: trông giống SQL nhưng nói về **class và thuộc tính** (`Book`, `b.price`), không phải bảng và cột. `:maxPrice` được truyền riêng, không ghép vào chuỗi, nên không lo SQL injection.

Cần tính năng riêng của MySQL thì viết SQL thật với `nativeQuery = true`:

```java
@Query(value = "SELECT * FROM books ORDER BY RAND() LIMIT 1", nativeQuery = true)
Optional<Book> pickRandom();
```

---

## 7. Phân trang và sắp xếp

Có 100.000 cuốn sách thì `findAll()` kéo **tất cả** về bộ nhớ. Đừng làm thế. Lấy từng trang:

```java
Page<Book> page = books.findAll(PageRequest.of(0, 3, Sort.by("price").descending()));

System.out.println(page.getContent().stream().map(Book::getTitle).toList());
System.out.println("Page " + page.getNumber() + " of " + page.getTotalPages() + ", total " + page.getTotalElements());
```

**Kết quả:**

```text
[Đất rừng phương Nam, Số đỏ, Dế Mèn phiêu lưu ký]
Page 0 of 2, total 4
```

`PageRequest.of(trang, số dòng mỗi trang, cách sắp xếp)`. **Trang bắt đầu từ 0.** Hibernate gửi đi hai câu: một câu lấy dữ liệu, một câu đếm tổng:

```sql
select b1_0.id,b1_0.import_price,b1_0.price,b1_0.stock,b1_0.title from books b1_0 order by b1_0.price desc limit ?,?
select count(b1_0.id) from books b1_0
```

- **Luôn kèm sắp xếp.** Không có `order by`, MySQL không hứa thứ tự, một cuốn có thể hiện ở cả hai trang.
- Phương thức tự đặt tên cũng phân trang được: `Page<Book> findByStockGreaterThan(int stock, Pageable pageable)`.
- Không cần biết tổng số (kiểu cuộn vô tận)? Trả về `Slice<Book>` để bỏ được câu đếm.
- **Giới hạn số dòng mỗi trang.** Nếu lấy thẳng từ client, có ngày ai đó gửi `size=1000000`.

---

## 8. @Transactional: tất cả hoặc không gì cả

### 8.1. Giỏ hàng hai cuốn

Khách mua một lúc "Tắt đèn" (còn 5) và "Số đỏ" (**hết hàng**). Cuốn đầu trừ kho xong, cuốn sau báo lỗi. Kho của cuốn đầu phải ra sao?

```java
package com.example.demo.book;

import java.util.List;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class CartService {

    private final BookService books;

    public CartService(BookService books) {
        this.books = books;
    }

    public void buyWithoutTransaction(List<Long> bookIds) {
        for (long id : bookIds) {
            books.sell(id, 1);
        }
    }

    @Transactional
    public void buy(List<Long> bookIds) {
        for (long id : bookIds) {
            books.sell(id, 1);
        }
    }
}
```

Hai phương thức giống hệt nhau, chỉ khác **một nhãn**. Gọi từng cái với giỏ hàng trên rồi xem kho của "Tắt đèn":

**Kết quả:**

```text
Before: 5
Error: only 0 left
After buyWithoutTransaction: 4
Error: only 0 left
After buy: 4
```

- **Không có** `@Transactional`: kho bị trừ từ 5 còn 4, dù đơn hàng **thất bại**. Mất một cuốn sách vào hư không.
- **Có** `@Transactional`: lỗi ở bước sau thì bước trước được **hoàn lại**, kho vẫn là 4 như lúc trước khi gọi.

![Không có transaction thì cuốn đầu bị trừ dù đơn hỏng, có transaction thì mọi thứ quay về như cũ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/06-transaction.png)

> `sell` bên trong cũng có `@Transactional`. Khi được `buy` gọi, nó **tham gia** luôn vào transaction đang mở, không tạo cái mới. Đó là mặc định (`REQUIRED`).

### 8.2. Sửa object là tự lưu

Để ý lại `sell` ở mục 5.1: gọi `book.setStock(...)` xong là **hết**, không có `repository.save(book)`. Vậy mà MySQL vẫn cập nhật.

Trong một transaction, Hibernate giữ một **bản chụp** của mỗi entity lúc lấy lên. Khi transaction kết thúc, nó so bản hiện tại với bản chụp, thấy khác thì tự gửi `update`. Cách này gọi là **dirty checking**.

Gọi thêm `save` cũng không sai, chỉ là thừa. Điều quan trọng cần nhớ là chiều ngược lại: **ngoài** transaction thì `setStock` chỉ sửa object trong bộ nhớ, MySQL không hề hay biết.

### 8.3. Ba cái bẫy

**Bẫy 1: tự gọi trong cùng một class.**

```java
@Service
public class PriceService {
    public void raiseFromMenu(long id) {
        raise(id);                      // gọi thẳng, KHÔNG có transaction
    }

    @Transactional
    public void raise(long id) { ... }
}
```

`@Transactional` hoạt động nhờ một **người gác cổng** (proxy) mà Spring đặt bên ngoài class. Gọi từ class khác vào thì đi qua cổng. Gọi nội bộ thì đi thẳng, người gác không biết. Cách sửa: đặt nhãn lên phương thức **được gọi từ ngoài**.

![Gọi từ controller đi qua proxy mở transaction, gọi nội bộ this thì đi vòng qua proxy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/06-proxy.png)

**Bẫy 2: chỉ hoàn lại với RuntimeException.** Ném exception loại phải khai báo `throws` (như `IOException`) thì Spring **vẫn lưu**. Muốn hoàn lại cả loại đó: `@Transactional(rollbackFor = Exception.class)`.

**Bẫy 3: nuốt exception.** Bên trong `buy` mà bọc `try/catch` rồi im lặng, Spring không biết có lỗi để hoàn lại.

> [!TIP]
> **Thói quen tốt:** đặt `@Transactional` ở **service**, không đặt ở controller. Phương thức chỉ đọc thì dùng `@Transactional(readOnly = true)`, Hibernate bỏ qua được bước so bản chụp. Và đừng gọi API bên ngoài (gửi email, thanh toán) **bên trong** transaction, vì kết nối database bị giữ suốt lúc chờ.

---

## 9. Nối hai bảng

### 9.1. Nhiều sách, một tác giả

```java
package com.example.demo.book;

import jakarta.persistence.*;

@Entity
@Table(name = "authors")
public class Author {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    protected Author() {
    }

    public Author(String name) {
        this.name = name;
    }

    public Long getId() { return id; }
    public String getName() { return name; }
}
```

Trong `Book`, thêm một thuộc tính kiểu `Author` (kèm getter, và nhận nó trong constructor):

```java
@ManyToOne(fetch = FetchType.LAZY)          // nhiều sách, một tác giả
@JoinColumn(name = "author_id")             // cột khóa ngoại trong bảng books
private Author author;
```

![Bảng books có cột author_id trỏ sang bảng authors, hai cuốn của Nam Cao cùng trỏ về một dòng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/06-relation.png)

```sql
SELECT b.id, b.title, b.author_id, a.name FROM books b JOIN authors a ON a.id = b.author_id ORDER BY b.id;
```

**Kết quả:**

```text
+----+---------------------------+-----------+---------------------+
| id | title                     | author_id | name                |
+----+---------------------------+-----------+---------------------+
|  1 | Chí Phèo                  |         1 | Nam Cao             |
|  2 | Lão Hạc                   |         1 | Nam Cao             |
|  3 | Số đỏ                     |         2 | Vũ Trọng Phụng      |
|  4 | Dế Mèn phiêu lưu ký       |         3 | Tô Hoài             |
+----+---------------------------+-----------+---------------------+
```

Trong Java, bạn đi từ sách sang tác giả bằng dấu chấm: `book.getAuthor().getName()`. Đặt tên phương thức cũng đi xuyên qua được:

```java
List<Book> findByAuthorName(String name);        // where authors.name = ?
```

**Kết quả:**

```text
By Nam Cao: [Chí Phèo, Lão Hạc]
```

> **`LAZY` nghĩa là "khi nào cần mới lấy"**: tải sách lên thì **chưa** tải tác giả. Mặc định của `@ManyToOne` là `EAGER` (luôn tải kèm), nên hãy ghi rõ `LAZY`. Cần tác giả lúc nào thì xin lúc đó.

### 9.2. Bẫy nổi tiếng nhất: N+1

In tên sách kèm tác giả, trông vô hại:

```java
for (Book book : books.findAll()) {
    System.out.println(book.getTitle() + " - " + book.getAuthor().getName());
}
```

**Kết quả:**

```text
Chí Phèo - Nam Cao
Lão Hạc - Nam Cao
Số đỏ - Vũ Trọng Phụng
Dế Mèn phiêu lưu ký - Tô Hoài
```

Đúng kết quả. Nhưng nhìn log SQL:

```sql
select b1_0.id,b1_0.author_id,b1_0.import_price,b1_0.price,b1_0.stock,b1_0.title from books b1_0
select a1_0.id,a1_0.name from authors a1_0 where a1_0.id=?
select a1_0.id,a1_0.name from authors a1_0 where a1_0.id=?
select a1_0.id,a1_0.name from authors a1_0 where a1_0.id=?
```

**1** câu lấy sách, cộng thêm **mỗi tác giả một câu**. Ba tác giả là 4 câu. Một nghìn tác giả là **1001** câu, và trang web của bạn tự nhiên chậm rì. Đây chính là 101 chuyến đi trong câu chuyện mở đầu.

![Không gộp: 1 chuyến lấy sách cộng N chuyến hỏi tác giả. Dùng join fetch: một chuyến là đủ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/06-n-plus-1.png)

### 9.3. Chữa bằng join fetch

Nói trước với Hibernate là sẽ cần cả tác giả:

```java
@Query("select b from Book b join fetch b.author")
List<Book> findAllWithAuthor();
```

```sql
select b1_0.id,a1_0.id,a1_0.name,b1_0.import_price,b1_0.price,b1_0.stock,b1_0.title from books b1_0 join authors a1_0 on a1_0.id=b1_0.author_id
```

Còn đúng **một** câu, dù có bao nhiêu tác giả. (Sách chưa có tác giả sẽ bị bỏ qua. Muốn giữ lại thì viết `left join fetch`.)

Không muốn viết câu truy vấn? Dán `@EntityGraph(attributePaths = "author")` lên phương thức, hiệu quả tương tự.

### 9.4. LazyInitializationException

Lỗi kinh điển của mọi người mới học Hibernate:

```text
org.hibernate.LazyInitializationException: ... no session
```

Nghĩa là: tác giả là `LAZY`, chưa tải, và bạn hỏi tới nó **sau khi** transaction đã đóng. Người phiên dịch đã về nhà rồi. Cách sửa: lấy đủ dữ liệu và đổi sang **DTO ngay trong service**, đúng như `BookService` ở mục 5.1 đang làm.

> **Vì sao có lúc không thấy lỗi này?** Spring Boot mặc định bật `spring.jpa.open-in-view`, giữ kết nối tới tận khi trả lời xong. Tiện, nhưng nó giấu các câu N+1 xảy ra lúc đổi sang JSON. Nhiều nhóm đặt `spring.jpa.open-in-view=false` để lỗi lộ ra sớm.

**Có cần khai báo chiều ngược lại (`@OneToMany` trong `Author`) không?** Không bắt buộc. Lúc mới học, chỉ dùng `@ManyToOne`. Cần danh sách sách của một tác giả thì gọi `findByAuthorId`, vừa đơn giản vừa phân trang được.

---

## 10. Nhìn cho ra câu SQL

Thói quen này đáng giá hơn mọi mẹo khác. `show-sql=true` in câu lệnh nhưng giấu giá trị. Muốn thấy cả giá trị của từng dấu `?`, dùng cấu hình log:

```properties
logging.level.org.hibernate.SQL=debug
logging.level.org.hibernate.orm.jdbc.bind=trace
```

| Thấy gì trong log | Nghĩa là |
| :--- | :--- |
| Một dãy câu `select ... where id=?` giống hệt nhau | N+1. Dùng `join fetch` |
| `select` không có `limit` trên bảng lớn | Thiếu phân trang |
| `select` rồi mới `insert` khi lưu cái mới | Entity đã có sẵn `id`, nên `save` tưởng là cập nhật |
| Không thấy `update` nào | Đang sửa object **ngoài** transaction |

Chậm mà không phải do số câu? Chép câu SQL đó ra, thêm `EXPLAIN` và xem nó có dùng index không ([bài về Index](../../database/sql/07-indexes.md)).

> [!CAUTION]
> Chỉ bật khi phát triển. Trên máy chủ thật, log sẽ chứa dữ liệu của khách hàng và phình rất nhanh.

---

## 11. ddl-auto và Flyway

*Phần nâng cao, lần đầu học có thể bỏ qua.*

`spring.jpa.hibernate.ddl-auto` quyết định Hibernate được làm gì với **cấu trúc bảng**:

| Giá trị | Làm gì | Dùng ở đâu |
| :--- | :--- | :--- |
| `none` | Không làm gì. Mặc định với MySQL | Máy chủ thật |
| `validate` | Chỉ kiểm tra bảng có khớp entity không, lệch thì không khởi động | Máy chủ thật |
| `update` | Thêm bảng, thêm cột còn thiếu | Lúc học |
| `create` | **Xóa sạch** rồi tạo lại mỗi lần chạy | Thử nghiệm |
| `create-drop` | Như trên, và xóa luôn khi tắt | Kiểm thử tự động |

> [!CAUTION]
> `create` trên database thật nghĩa là **mất toàn bộ dữ liệu** ngay khi khởi động.

**Vậy sao không dùng `update` luôn cho tiện?** Vì nó chỉ biết **thêm**. Đổi tên `price` thành `sale_price`, nó thêm cột mới và bỏ mặc cột cũ cùng dữ liệu nằm lại đó. Cũng không ai biết bảng đã đổi khi nào, vì sao.

Dự án thật dùng **Flyway** (hoặc Liquibase): mỗi thay đổi là một file SQL đánh số, lưu cùng code trên Git:

```text
src/main/resources/db/migration/
├── V1__create_books.sql
├── V2__create_authors.sql
└── V3__add_author_id_to_books.sql
```

Lúc khởi động, Flyway xem database đang ở số mấy rồi chạy tiếp những file còn thiếu, đúng thứ tự, mỗi file một lần. Thêm `spring-boot-starter-flyway` cùng `org.flywaydb:flyway-mysql`, và đặt `ddl-auto=validate` để kiểm tra chéo.

---

## 12. Interface rỗng chạy bằng cách nào?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Câu hỏi hay để ghi điểm khi phỏng vấn. Java có sẵn công cụ tạo object cho một interface **ngay lúc chương trình đang chạy**, tên là `Proxy`. Mọi lời gọi tới object đó đều dồn về một chỗ, kèm theo **tên phương thức**. Có tên rồi thì cắt ra mà viết SQL thôi:

```java
import java.lang.reflect.Proxy;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class MiniSpringData {

    interface BookRepository {                                   // không ai cài đặt interface này
        String findByTitle(String title);
        String findByPriceLessThan(int price);
        String findByStockGreaterThan(int stock);
    }

    static BookRepository create() {
        return (BookRepository) Proxy.newProxyInstance(
                BookRepository.class.getClassLoader(),
                new Class<?>[]{BookRepository.class},
                (proxy, method, args) -> toSql(method.getName()) + "   <- " + args[0]);
    }

    static String toSql(String name) {
        Matcher m = Pattern.compile("findBy(.+?)(LessThan|GreaterThan)?").matcher(name);
        if (!m.matches()) {
            throw new IllegalArgumentException("Cannot understand: " + name);
        }
        String operator = m.group(2) == null ? "=" : m.group(2).equals("LessThan") ? "<" : ">";
        return "select * from books where " + m.group(1).toLowerCase() + " " + operator + " ?";
    }

    public static void main(String[] args) {
        BookRepository repository = create();
        System.out.println(repository.findByTitle("Số đỏ"));
        System.out.println(repository.findByPriceLessThan(50000));
        System.out.println(repository.findByStockGreaterThan(0));
        System.out.println("Real class: " + repository.getClass().getSimpleName().replaceAll("\\d+", "N"));
    }
}
```

**Kết quả:**

```text
select * from books where title = ?   <- Số đỏ
select * from books where price < ?   <- 50000
select * from books where stock > ?   <- 0
Real class: $ProxyN
```

Spring Data làm đúng như vậy, chỉ là hiểu nhiều từ khóa hơn, kiểm tra tên thuộc tính ngay lúc khởi động, và chạy câu SQL thật. `@Transactional` ở mục 8.3 cũng dùng ý tưởng này: một object đứng chắn phía trước, làm thêm việc rồi mới gọi vào trong.

---

## 13. Đoán kết quả

### 13.1. Có lưu không?

```java
@Service
public class PriceService {
    private final BookRepository books;
    ...
    public void raise(long id) {                       // quên @Transactional
        Book book = books.findById(id).orElseThrow();
        book.setPrice(99000);
    }
}
```

Sách đang giá 38000. Gọi `raise` xong, giá trong MySQL là bao nhiêu?

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
Price: 38000
```

Vẫn **38000**. Ngoài transaction, `setPrice` chỉ sửa object trong bộ nhớ. Thêm `@Transactional` lên `raise` thì:

**Kết quả:**

```text
Price: 99000
```

</details>

### 13.2. Lỗi rồi mà sao vẫn lưu?

Sách đang giá 99000:

```java
@Transactional
public void raiseAndPrint(long id) throws IOException {
    books.findById(id).orElseThrow().setPrice(77000);
    throw new IOException("printer offline");
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
printer offline
Price: 77000
```

Giá **vẫn đổi** thành 77000. `IOException` không phải `RuntimeException` nên Spring coi như bình thường và lưu lại. Dùng `rollbackFor = Exception.class`, hoặc ném một exception kế thừa `RuntimeException`.

</details>

### 13.3. Mấy câu SQL?

Có 50 cuốn sách của 10 tác giả. `books.findAll()` rồi in tên tác giả của từng cuốn, tất cả trong một transaction. Hibernate gửi mấy câu?

<details>
<summary><b>Xem đáp án</b></summary>

**11** câu: 1 câu lấy sách, 10 câu lấy tác giả. Không phải 51, vì trong cùng một transaction, tác giả đã tải rồi thì Hibernate nhớ và dùng lại (gọi là **bộ nhớ đệm cấp 1**). Dùng `join fetch` thì còn 1 câu.

</details>

---

## 14. Lỗi thường gặp

| # | Lỗi | Nguyên nhân / Cách đúng |
| :---: | :--- | :--- |
| 1 | `Not a managed type: class ...Book` | Quên `@Entity`, import nhầm `javax.persistence`, hoặc entity nằm ngoài package của `DemoApplication` |
| 2 | `No default constructor for entity` | Thêm constructor rỗng, để `protected` cũng được |
| 3 | `No property 'xyz' found for type 'Book'` | Tên phương thức không khớp tên thuộc tính trong class |
| 4 | Lỗi cú pháp SQL lạ lùng khi bảng tên `order`, `user`, `group` | Trùng từ khóa của database. Đặt tên bảng số nhiều: `orders`, `users` |
| 5 | Sửa object mà database không đổi | Thiếu `@Transactional`, hoặc gọi nội bộ trong cùng class |
| 6 | `LazyInitializationException` | Đổi sang DTO trong service, lấy trước bằng `join fetch` |
| 7 | JSON lặp vô tận khi hai entity trỏ vào nhau | Trả DTO, đừng trả thẳng entity |
| 8 | `Data too long for column` hoặc `Duplicate entry` | Dữ liệu vượt `length`, hoặc vi phạm `unique`. Kiểm tra trước trong service |
| 9 | Trang chậm dần khi dữ liệu nhiều lên | N+1, thiếu phân trang, hoặc thiếu index |
| 10 | Dùng `@Data` của Lombok trên entity | Nó sinh `toString`, `equals` đụng vào quan hệ `LAZY`. Chỉ dùng `@Getter`, `@Setter` |

---

## 15. Tóm tắt nhanh

> [!NOTE]
> - **JPA** là bản quy định, **Hibernate** làm thật, **Spring Data JPA** viết hộ repository.
> - `@Entity` + `@Id` + constructor rỗng = một class ứng với một bảng.
> - `interface BookRepository extends JpaRepository<Book, Long>` là đủ để đọc, ghi, xóa.
> - Đặt tên phương thức theo công thức là có câu truy vấn. Từ ba điều kiện thì dùng `@Query`.
> - `@Transactional` đặt ở **service**: lỗi thì hoàn lại hết, và sửa entity là **tự lưu**.
> - Ba bẫy: gọi nội bộ, exception loại phải khai báo, nuốt exception.
> - `@ManyToOne` luôn ghi `LAZY`. Thấy một dãy `select` giống nhau là **N+1**, chữa bằng `join fetch`.
> - `ddl-auto=update` chỉ để học. Dự án thật dùng **Flyway**.

**Trả lời phỏng vấn trong 30 giây:** *"JPA là bản đặc tả, Hibernate là cài đặt, còn Spring Data JPA sinh sẵn repository để em không phải viết code lặp lại. Em khai báo entity, repository kế thừa JpaRepository, truy vấn đơn giản thì đặt theo tên phương thức, phức tạp thì dùng @Query. Em đặt @Transactional ở service, trong đó Hibernate có dirty checking nên sửa entity là tự cập nhật. Vấn đề em hay để ý là N+1: lấy danh sách một câu rồi mỗi phần tử thêm một câu cho quan hệ LAZY. Em phát hiện bằng log SQL và sửa bằng join fetch hoặc EntityGraph."*

**Học sâu hơn chủ đề này:** [Persistence Context](../data/01-entity-manager-and-persistence-context.md), [Quan hệ một nhiều và lỗi N+1](../data/03-one-to-many.md), [Quan hệ nhiều nhiều](../data/04-many-to-many.md), [Tìm kiếm với bộ lọc](../data/06-dynamic-queries.md), [Transaction chuyên sâu](../data/08-transactions-in-depth.md), [Flyway](../data/10-flyway-migrations.md), [Ánh xạ entity](../data/13-entity-mapping.md).

---

## 16. Bài tập thực hành

> [!TIP]
> **Cách luyện:** bật `show-sql`. Trước khi chạy, viết ra giấy câu SQL bạn **đoán** Hibernate sẽ gửi, rồi so với log.

### 16.1. Dễ: Đặt tên phương thức

Chỉ bằng cách đặt tên (không dùng `@Query`), khai báo các phương thức: (a) sách đã hết hàng, xếp theo tên; (b) cuốn rẻ nhất; (c) đếm số sách giá từ 40000 tới 70000.

<details>
<summary><b>Gợi ý</b></summary>

Hết hàng nghĩa là `stock` bằng 0. "Rẻ nhất" là sắp theo giá tăng rồi lấy một. Có thể không có cuốn nào thì trả về `Optional`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
List<Book> findByStockOrderByTitleAsc(int stock);     // gọi với 0
Optional<Book> findFirstByOrderByPriceAsc();
long countByPriceBetween(int from, int to);
```

Với bốn cuốn sách ở mục 6.1:

**Kết quả:**

```text
(a): [Số đỏ]
(b) Tắt đèn
(c) 2
```

</details>

### 16.2. Vừa: API tìm kiếm có phân trang

Viết `GET /api/books/search?keyword=&page=0&size=2`, trả về JSON gồm `items`, `page`, `totalPages`, `totalItems`. `size` tối đa là 50.

<details>
<summary><b>Gợi ý</b></summary>

Thêm `Pageable` làm tham số cuối của phương thức tìm theo tên, và đổi kiểu trả về thành `Page<Book>`. Đừng trả thẳng `Page` ra JSON: hãy tạo một `record` riêng, để hình dạng API do **bạn** quyết định. `Page.map` đổi từng phần tử sang DTO.

</details>

<details>
<summary><b>Lời giải</b></summary>

Trong `BookRepository`:

```java
Page<Book> findByTitleContainingIgnoreCase(String keyword, Pageable pageable);
```

```java
package com.example.demo.book;

import java.util.List;
import org.springframework.data.domain.Page;

public record PageResponse<T>(List<T> items, int page, int totalPages, long totalItems) {

    public static <T> PageResponse<T> from(Page<T> page) {
        return new PageResponse<>(page.getContent(), page.getNumber(), page.getTotalPages(), page.getTotalElements());
    }
}
```

```java
package com.example.demo.book;

import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Sort;
import org.springframework.web.bind.annotation.*;

@RestController
public class BookSearchController {

    private final BookSearchService service;

    public BookSearchController(BookSearchService service) {
        this.service = service;
    }

    @GetMapping("/api/books/search")
    public PageResponse<BookResponse> search(@RequestParam(defaultValue = "") String keyword,
                                             @RequestParam(defaultValue = "0") int page,
                                             @RequestParam(defaultValue = "10") int size) {
        if (page < 0 || size < 1 || size > 50) {
            throw new InvalidBookException("page must be >= 0 and size between 1 and 50");
        }
        return service.search(keyword, PageRequest.of(page, size, Sort.by("title", "id")));
    }
}
```

```java
package com.example.demo.book;

import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class BookSearchService {

    private final BookRepository repository;

    public BookSearchService(BookRepository repository) {
        this.repository = repository;
    }

    @Transactional(readOnly = true)
    public PageResponse<BookResponse> search(String keyword, Pageable pageable) {
        return PageResponse.from(
                repository.findByTitleContainingIgnoreCase(keyword, pageable).map(BookResponse::from));
    }
}
```

```console
$ curl -s -G localhost:8080/api/books/search --data-urlencode "keyword=đất" -d page=0 -d size=2
{"items":[{"id":1,"title":"Đất nước đứng lên","price":50000,"inStock":true},{"id":2,"title":"Đất rừng phương Nam","price":50000,"inStock":true}],"page":0,"totalPages":2,"totalItems":3}
$ curl -s -G localhost:8080/api/books/search --data-urlencode "keyword=đất" -d page=1 -d size=2
{"items":[{"id":4,"title":"Hòn đất","price":50000,"inStock":true}],"page":1,"totalPages":2,"totalItems":3}
$ curl -s "localhost:8080/api/books/search?size=1000000"
{"timestamp":"2026-12-23T17:40:21.864Z","status":400,"error":"Bad Request","message":"page must be >= 0 and size between 1 and 50","path":"/api/books/search"}
```

Sắp thêm theo `id` để hai cuốn trùng tên luôn giữ thứ tự cố định giữa các trang.

</details>

### 16.3. Khó: Chấm sao cho sách

Thêm bảng `reviews`: mỗi đánh giá thuộc về một cuốn sách, có `stars` từ 1 tới 5.

- `POST /api/books/{id}/reviews?stars=5` thêm đánh giá, sách không có thì 404, sao ngoài khoảng thì 400
- `GET /api/books/{id}/rating` trả về `{"average":4.5,"count":2}`. Chưa có đánh giá nào thì `average` là 0

Không được tải tất cả đánh giá về Java để tính.

<details>
<summary><b>Gợi ý</b></summary>

`Review` có `@ManyToOne` tới `Book`. Để MySQL tính bằng `avg` trong `@Query`. Bảng rỗng thì `avg` trả về `null`, nên kiểu trả về phải là `Double`, không phải `double`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo.book;

import jakarta.persistence.*;

@Entity
@Table(name = "reviews")
public class Review {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private int stars;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "book_id", nullable = false)
    private Book book;

    protected Review() {
    }

    public Review(Book book, int stars) {
        this.book = book;
        this.stars = stars;
    }
}
```

```java
package com.example.demo.book;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

public interface ReviewRepository extends JpaRepository<Review, Long> {

    long countByBookId(Long bookId);

    @Query("select avg(r.stars) from Review r where r.book.id = :bookId")
    Double averageStars(@Param("bookId") Long bookId);
}
```

```java
package com.example.demo.book;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class ReviewService {

    public record Rating(double average, long count) {}

    private final BookRepository books;
    private final ReviewRepository reviews;

    public ReviewService(BookRepository books, ReviewRepository reviews) {
        this.books = books;
        this.reviews = reviews;
    }

    @Transactional
    public Rating add(long bookId, int stars) {
        if (stars < 1 || stars > 5) {
            throw new InvalidBookException("stars must be between 1 and 5");
        }
        Book book = books.findById(bookId).orElseThrow(() -> new BookNotFoundException(bookId));
        reviews.save(new Review(book, stars));
        return rating(bookId);
    }

    @Transactional(readOnly = true)
    public Rating rating(long bookId) {
        if (!books.existsById(bookId)) {
            throw new BookNotFoundException(bookId);
        }
        Double average = reviews.averageStars(bookId);
        return new Rating(average == null ? 0 : average, reviews.countByBookId(bookId));
    }
}
```

```java
package com.example.demo.book;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/books/{id}")
public class ReviewController {

    private final ReviewService service;

    public ReviewController(ReviewService service) {
        this.service = service;
    }

    @PostMapping("/reviews")
    @ResponseStatus(HttpStatus.CREATED)
    public ReviewService.Rating add(@PathVariable long id, @RequestParam int stars) {
        return service.add(id, stars);
    }

    @GetMapping("/rating")
    public ReviewService.Rating rating(@PathVariable long id) {
        return service.rating(id);
    }
}
```

```console
$ curl -s localhost:8080/api/books/1/rating
{"average":0.0,"count":0}
$ curl -s -X POST "localhost:8080/api/books/1/reviews?stars=5"
{"average":5.0,"count":1}
$ curl -s -X POST "localhost:8080/api/books/1/reviews?stars=4"
{"average":4.5,"count":2}
$ curl -s -X POST "localhost:8080/api/books/1/reviews?stars=9"
{"timestamp":"2026-12-23T17:40:26.934Z","status":400,"error":"Bad Request","message":"stars must be between 1 and 5","path":"/api/books/1/reviews"}
$ curl -s localhost:8080/api/books/99/rating
{"timestamp":"2026-12-23T17:40:26.960Z","status":404,"error":"Not Found","message":"book 99 not found","path":"/api/books/99/rating"}
```

Trong `add`, gọi `rating(...)` là gọi nội bộ, nên nhãn `readOnly` của nó không có tác dụng. Ở đây không sao, vì `add` đã mở transaction rồi, và chạy chung với nó đúng là điều ta muốn. `@ResponseStatus` đặt trên phương thức là cách ngắn để trả 201 khi không cần header `Location`.

</details>

---

## 17. Câu hỏi ôn tập

### Nền tảng

<details>
<summary><b>Câu 1:</b> JPA khác Hibernate thế nào?</summary>

JPA là bản quy định (các nhãn, interface). Hibernate là thư viện cài đặt bản quy định đó.

</details>

<details>
<summary><b>Câu 2:</b> Spring Data JPA thêm được gì so với Hibernate?</summary>

Tự sinh repository: các phương thức có sẵn và truy vấn theo tên phương thức.

</details>

<details>
<summary><b>Câu 3:</b> ORM là gì?</summary>

Kỹ thuật ghép object trong code với dòng trong bảng, để không phải tự chép từng cột.

</details>

<details>
<summary><b>Câu 4:</b> Hai dependency cần thêm để dùng JPA với MySQL?</summary>

`spring-boot-starter-data-jpa` và driver `mysql-connector-j`.

</details>

<details>
<summary><b>Câu 5:</b> Báo <code>Communications link failure</code> thì kiểm tra gì?</summary>

MySQL đã chạy chưa, địa chỉ và cổng có đúng không. Chạy bằng Docker thì kiểm tra cổng bên trái của `-p`, và nhớ MySQL cần vài giây mới sẵn sàng sau khi container bật.

</details>

### Entity và repository

<details>
<summary><b>Câu 6:</b> Một entity tối thiểu cần gì?</summary>

`@Entity`, một thuộc tính `@Id`, và constructor rỗng. Ngoài ra class và các phương thức không nên là `final`, vì Hibernate cần tạo class con để tải chậm các quan hệ.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao không dùng <code>record</code> làm entity?</summary>

JPA cần constructor rỗng và cần thay đổi được giá trị sau khi tạo.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao <code>id</code> nên là <code>Long</code> thay vì <code>long</code>?</summary>

Để `null` thể hiện là chưa lưu, chưa có số. Với `long`, giá trị ban đầu là 0, nhìn giống như đã có một bản ghi mang số 0.

</details>

<details>
<summary><b>Câu 9:</b> <code>GenerationType.IDENTITY</code> nghĩa là gì?</summary>

Để database tự tăng khóa chính. Tương ứng với `AUTO_INCREMENT` của MySQL. Số chỉ có sau khi câu `insert` đã chạy.

</details>

<details>
<summary><b>Câu 10:</b> <code>JpaRepository&lt;Book, Long&gt;</code> có hai kiểu để làm gì?</summary>

Kiểu của entity và kiểu của khóa chính. Nhờ vậy `findById` đòi đúng kiểu `Long` và trả về đúng `Optional<Book>`.

</details>

<details>
<summary><b>Câu 11:</b> <code>save</code> làm <code>insert</code> hay <code>update</code>?</summary>

`id` còn rỗng thì `insert`, đã có thì `update`. Khi đã có `id`, Hibernate thường `select` trước để so sánh rồi mới quyết định. Vì vậy đôi khi thấy thêm một câu `select` trong log.

</details>

<details>
<summary><b>Câu 12:</b> Thuộc tính <code>importPrice</code> ứng với cột tên gì?</summary>

`import_price`, do Spring Boot tự đổi kiểu đặt tên. Muốn tên khác thì ghi `@Column(name = "cost")`.

</details>

### Truy vấn

<details>
<summary><b>Câu 13:</b> <code>findByPriceLessThanOrderByPriceAsc</code> sinh ra điều kiện gì?</summary>

`where price < ? order by price asc`. Đọc tên phương thức như một câu tiếng Anh: tìm theo giá nhỏ hơn, xếp theo giá tăng dần.

</details>

<details>
<summary><b>Câu 14:</b> Viết sai tên thuộc tính trong tên phương thức thì sao?</summary>

Ứng dụng không khởi động được, báo `No property ... found`. Ví dụ gõ `findByTitel`. Lỗi lộ ra ngay lúc khởi động tốt hơn nhiều so với lúc có khách gọi.

</details>

<details>
<summary><b>Câu 15:</b> Khi nào nên dùng <code>@Query</code>?</summary>

Khi tên phương thức quá dài, thường từ ba điều kiện, hoặc cần gộp bảng, tính toán.

</details>

<details>
<summary><b>Câu 16:</b> JPQL khác SQL ở điểm nào?</summary>

JPQL viết theo class và thuộc tính, SQL viết theo bảng và cột.

</details>

<details>
<summary><b>Câu 17:</b> <code>PageRequest.of(0, 10)</code> lấy trang nào?</summary>

Trang đầu tiên, 10 dòng. Trang đếm từ 0. Người dùng thường nghĩ trang đầu là 1, nên nhớ trừ đi 1 ở nơi nhận tham số.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao phân trang phải kèm sắp xếp?</summary>

Không có `order by` thì thứ tự không cố định, dữ liệu có thể lặp hoặc sót giữa các trang.

</details>

### Transaction

<details>
<summary><b>Câu 19:</b> <code>@Transactional</code> bảo đảm điều gì?</summary>

Các thay đổi trong phương thức hoặc cùng được lưu, hoặc cùng được hoàn lại khi có lỗi.

</details>

<details>
<summary><b>Câu 20:</b> Nên đặt <code>@Transactional</code> ở lớp nào?</summary>

Ở service, vì một nghiệp vụ có thể gồm nhiều thao tác với database.

</details>

<details>
<summary><b>Câu 21:</b> Dirty checking là gì?</summary>

Cuối transaction, Hibernate so entity với bản chụp ban đầu, thấy khác thì tự `update`.

</details>

<details>
<summary><b>Câu 22:</b> Mặc định, loại exception nào làm hoàn lại?</summary>

`RuntimeException` và `Error`. Loại phải khai báo `throws` thì không.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao gọi nội bộ một phương thức <code>@Transactional</code> lại không có tác dụng?</summary>

Nhãn hoạt động nhờ proxy bên ngoài class, gọi nội bộ thì không đi qua proxy.

</details>

<details>
<summary><b>Câu 24:</b> <code>@Transactional(readOnly = true)</code> để làm gì?</summary>

Báo là chỉ đọc, Hibernate bỏ bớt việc so sánh thay đổi. Nó cũng cho phép đẩy các câu đọc sang máy chủ bản sao. Lỡ sửa entity trong đó thì thay đổi không được lưu.

</details>

### Quan hệ và cấu trúc bảng

<details>
<summary><b>Câu 25:</b> Vấn đề N+1 là gì?</summary>

Lấy danh sách bằng 1 câu, rồi thêm N câu nữa để lấy dữ liệu liên quan của từng phần tử.

</details>

<details>
<summary><b>Câu 26:</b> Phát hiện và sửa N+1 thế nào?</summary>

Nhìn log SQL thấy một dãy câu giống nhau. Sửa bằng `join fetch` hoặc `@EntityGraph`.

</details>

<details>
<summary><b>Câu 27:</b> <code>LAZY</code> khác <code>EAGER</code> ra sao?</summary>

`LAZY` chỉ tải dữ liệu liên quan khi dùng tới. `EAGER` luôn tải kèm.

</details>

<details>
<summary><b>Câu 28:</b> <code>LazyInitializationException</code> xảy ra khi nào?</summary>

Khi đọc quan hệ `LAZY` chưa tải mà transaction đã đóng. Cách chữa: tải sẵn bằng `join fetch`, và đổi sang DTO ngay bên trong service, đừng đưa entity ra ngoài.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao không dùng <code>ddl-auto=update</code> trên máy chủ thật?</summary>

Nó chỉ biết thêm, không đổi tên hay xóa, và không để lại lịch sử thay đổi.

</details>

<details>
<summary><b>Câu 30:</b> Flyway giải quyết việc gì?</summary>

Quản lý thay đổi cấu trúc bảng bằng các file SQL đánh số, chạy đúng thứ tự và mỗi file một lần.

</details>

---

| [« Bài 5: Chia ba lớp](./05-layered-architecture.md) | [Về đầu trang](#bài-6-cất-dữ-liệu-vào-mysql-spring-data-jpa) | [Bài 7: Kiểm tra dữ liệu và xử lý lỗi »](./07-validation-and-error-handling.md) |
| :--- | :---: | ---: |
