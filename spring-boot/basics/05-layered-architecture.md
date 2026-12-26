# Bài 5: Chia ba lớp để code không rối (Layered Architecture)

> **Spring Boot · Căn bản · Bài 5/15**
>
> Controller ở bài 4 làm **tất cả**: nhận yêu cầu, kiểm tra, tính toán, cất dữ liệu. Với năm endpoint thì vẫn ổn. Với năm mươi thì không ai dám sửa nữa. Bài này dạy cách mọi dự án Spring Boot đều dùng: chia thành **controller, service, repository**.

**Sau bài này bạn sẽ nắm được:**

- [x] Biết một dòng code nên nằm ở lớp nào, không phải đoán
- [x] Tách một controller ôm đồm thành ba lớp, từng bước một
- [x] Dùng DTO để không lộ dữ liệu bí mật ra ngoài
- [x] Báo lỗi từ service mà vẫn ra đúng mã 400, 404, 409
- [x] Kiểm thử phần nghiệp vụ trong vài mili giây, không cần bật server

**Bản đồ bài học:**

```mermaid
mindmap
  root((Ba lớp))
    Controller
      Nhận yêu cầu
      Chọn mã trạng thái
    Service
      Luật của cửa hàng
      Báo lỗi nghiệp vụ
    Repository
      Đọc và ghi dữ liệu
    DTO
      Dữ liệu nhận vào
      Dữ liệu gửi ra
    Lợi ích
      Dễ sửa
      Dễ kiểm thử
      Dễ thay database
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đừng học thuộc "ba lớp". Hãy đọc mục 1 và **thấy khó chịu** với đoạn code đó trước đã.
> 2. Khi dạy, chơi trò "việc này của ai?" ở mục 2.2: đọc to từng việc, cả lớp trả lời tiếp tân, đầu bếp hay thủ kho.
> 3. Vừa tách vừa chạy lại. Tách xong mà API vẫn trả lời y như cũ là đúng.

> [!NOTE]
> **Kiến thức cần có trước:** viết được REST controller ([bài 4](./04-rest-controller.md)), DI qua constructor ([bài 3](./03-ioc-and-di.md)), `interface` và `Optional` cơ bản.
>
> **Nhắc nhanh `Optional`:** là một cái hộp có thể **có** hoặc **không có** đồ bên trong. `findById` trả về `Optional<Book>` để nhắc người gọi: "có thể không tìm thấy đấy". `orElseThrow(...)` nghĩa là "lấy đồ ra, không có thì ném lỗi này".
>
> **Về kết quả trong bài:** đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, giống [bài 4](./04-rest-controller.md).

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Khi controller ôm hết việc](#1-khi-controller-ôm-hết-việc)
2. [Ba lớp, ba câu hỏi](#2-ba-lớp-ba-câu-hỏi)
3. [Bước 1: tách kho ra trước](#3-bước-1-tách-kho-ra-trước)
4. [Bước 2: gom luật vào service](#4-bước-2-gom-luật-vào-service)
5. [Bước 3: controller gầy lại](#5-bước-3-controller-gầy-lại)
6. [DTO: đừng đưa nguyên cuốn sổ cho khách](#6-dto-đừng-đưa-nguyên-cuốn-sổ-cho-khách)
7. [Báo lỗi từ service](#7-báo-lỗi-từ-service)
8. [Phần thưởng: kiểm thử không cần server](#8-phần-thưởng-kiểm-thử-không-cần-server)
9. [Xếp file vào thư mục nào?](#9-xếp-file-vào-thư-mục-nào)
10. [Những câu hay bị hỏi xoáy](#10-những-câu-hay-bị-hỏi-xoáy)
11. [Đoán kết quả](#11-đoán-kết-quả)
12. [Lỗi thường gặp](#12-lỗi-thường-gặp)
13. [Tóm tắt nhanh](#13-tóm-tắt-nhanh)
14. [Bài tập thực hành](#14-bài-tập-thực-hành)
15. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Hồi mới mở, quán của An chỉ có một mình Tí. Tí đón khách, ghi món, xuống kho lấy sữa, pha chế, rồi thu tiền. Mười khách một ngày thì không sao.

Rồi quán đông. Đang pha dở thì có khách gọi, Tí chạy ra với tay dính đầy cà phê. Tí nghỉ ốm một hôm, cả quán đóng cửa, vì không ai biết sữa để đâu, công thức ra sao.

An chia lại việc: **tiếp tân** chỉ đón khách và ghi phiếu, **đầu bếp** chỉ pha theo công thức, **thủ kho** chỉ lấy và cất đồ. Đổi công thức thì chỉ đầu bếp cần biết. Chuyển kho sang chỗ mới thì chỉ thủ kho cần biết. Khách không nhận ra điều gì khác, ngoài việc quán chạy nhanh hơn.

![Một mình Tí làm mọi việc, so với tiếp tân, đầu bếp và thủ kho mỗi người một việc](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/05-story.png)

Tí là **controller ôm đồm**. Tiếp tân, đầu bếp, thủ kho là **controller, service, repository**.

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Service** | Lớp chứa luật và cách làm của công việc | Đầu bếp và quyển công thức |
| **Repository** | Lớp duy nhất biết dữ liệu cất ở đâu | Thủ kho |
| **Nghiệp vụ (business logic)** | Luật của cửa hàng, có hay không có web thì vẫn đúng | "Không bán quá số sách còn trong kho" |
| **DTO** | Object chỉ để chở dữ liệu ra vào API | Tờ phiếu gọi món, tờ hóa đơn |
| **Fat controller** | Controller ôm hết mọi việc | Tí hồi quán mới mở |
| **Exception nghiệp vụ** | Lỗi bạn tự đặt tên, như "không đủ hàng" | Đầu bếp báo "hết sữa rồi" |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4, 5, 6 | Tách được ba lớp và dùng DTO |
| **Lần hai** | 7, 8, 9 | Báo lỗi đúng mã, kiểm thử service, xếp thư mục |
| **Khi ôn phỏng vấn** | 10 | Trả lời những câu hay bị hỏi xoáy |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#14-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Khi controller ôm hết việc

Nhà sách thêm chức năng **bán sách**: `POST /api/books/2/sell?quantity=3`. Viết theo kiểu "cứ nhét vào controller":

```java
@PostMapping("/{id}/sell")
public ResponseEntity<?> sell(@PathVariable int id, @RequestParam int quantity) {
    Book book = books.get(id);                                              // đọc dữ liệu
    if (book == null) {
        return ResponseEntity.notFound().build();                           // chuyện của web
    }
    if (quantity <= 0) {                                                    // luật của cửa hàng
        return ResponseEntity.badRequest().body("quantity must be positive");
    }
    if (book.stock() < quantity) {                                          // luật của cửa hàng
        return ResponseEntity.status(409).body("only " + book.stock() + " left");
    }
    Book updated = new Book(id, book.title(), book.price(), book.importPrice(), book.stock() - quantity);
    books.put(id, updated);                                                 // ghi dữ liệu
    return ResponseEntity.ok(updated);                                      // chuyện của web
}
```

Chạy đúng. Nhưng rồi:

1. **"Cho nhân viên bán ngoài quầy bằng ứng dụng khác nữa."** Luật bán hàng nằm trong controller web, muốn dùng lại phải chép sang chỗ khác. Sửa luật một nơi, quên nơi kia.
2. **"Chuyển từ `Map` sang MySQL."** Dòng đọc ghi dữ liệu nằm rải rác khắp mọi phương thức.
3. **"Kiểm thử giúp luật không bán quá số còn lại."** Phải bật cả server lên chỉ để thử một phép so sánh.

Ba thứ khác nhau đang trộn vào một chỗ: **chuyện của web**, **luật của cửa hàng**, **cách cất dữ liệu**. Chúng thay đổi vì những lý do khác nhau, nên cần ở những chỗ khác nhau.

---

## 2. Ba lớp, ba câu hỏi

### 2.1. Mỗi lớp trả lời một câu

![Yêu cầu đi từ controller xuống service xuống repository rồi quay ngược lên, mỗi lớp trả lời một câu hỏi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/05-layers.png)

| Lớp | Nhãn | Trả lời câu hỏi | **Không** được biết về |
| :--- | :--- | :--- | :--- |
| **Controller** | `@RestController` | Người ta **gửi gì**, mình **đáp lại** thế nào? | Dữ liệu cất ở đâu |
| **Service** | `@Service` | **Luật** ở đây là gì? | Web, JSON, mã trạng thái |
| **Repository** | `@Repository` | Dữ liệu **cất và lấy** ra sao? | Luật của cửa hàng |

**Luật một chiều:** controller gọi service, service gọi repository. **Không bao giờ gọi ngược**, và controller không gọi tắt xuống repository.

### 2.2. Việc này của ai?

Che cột bên phải lại rồi tự trả lời:

| Việc | Của ai |
| :--- | :--- |
| Đọc số `2` từ đường dẫn `/api/books/2` | Controller |
| Không được bán quá số sách còn lại | Service |
| Trả mã 201 khi tạo xong | Controller |
| Tìm sách theo tên | Repository |
| Hai cuốn không được trùng tên | Service đặt luật, **hỏi** repository "có cuốn nào tên này chưa?" |
| Mua từ 10 cuốn giảm 5% | Service |
| Câu lệnh SQL | Repository |
| Giấu giá nhập, không gửi cho khách | Tầng DTO (mục 6) |

**Mẹo khi phân vân:** hãy tưởng tượng bỏ web đi, thay bằng một ứng dụng dòng lệnh. Việc nào **vẫn phải có** thì đó là nghiệp vụ, để trong service.

---

## 3. Bước 1: tách kho ra trước

Từ đây ta đặt mọi thứ trong package `com.example.demo.book`. Trước hết, cuốn sách có thêm **giá nhập** và **số lượng còn lại**:

```java
package com.example.demo.book;

public record Book(Integer id, String title, int price, int importPrice, int stock) {

    public Book withId(int newId) {                     // bản sao, chỉ khác số
        return new Book(newId, title, price, importPrice, stock);
    }

    public Book withStock(int newStock) {               // bản sao, chỉ khác số lượng
        return new Book(id, title, price, importPrice, newStock);
    }
}
```

(`record` không sửa được sau khi tạo, nên muốn đổi thì tạo bản sao mới.)

Tiếp theo, một interface nói **kho làm được gì**, không nói **làm bằng cách nào**:

```java
package com.example.demo.book;

import java.util.List;
import java.util.Optional;

public interface BookRepository {
    List<Book> findAll();
    Optional<Book> findById(int id);
    boolean existsByTitle(String title);
    Book save(Book book);
    void deleteById(int id);
}
```

Và bản cài đặt đầu tiên, cất trong bộ nhớ:

```java
package com.example.demo.book;

import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.concurrent.ConcurrentSkipListMap;
import java.util.concurrent.atomic.AtomicInteger;
import org.springframework.stereotype.Repository;

@Repository
public class InMemoryBookRepository implements BookRepository {

    private final Map<Integer, Book> books = new ConcurrentSkipListMap<>();
    private final AtomicInteger nextId = new AtomicInteger(1);

    public InMemoryBookRepository() {
        save(new Book(null, "Dế Mèn phiêu lưu ký", 45000, 30000, 10));
        save(new Book(null, "Tắt đèn", 38000, 25000, 3));
    }

    @Override
    public List<Book> findAll() {
        return List.copyOf(books.values());
    }

    @Override
    public Optional<Book> findById(int id) {
        return Optional.ofNullable(books.get(id));
    }

    @Override
    public boolean existsByTitle(String title) {
        return books.values().stream().anyMatch(b -> b.title().equalsIgnoreCase(title));
    }

    @Override
    public Book save(Book book) {                       // chưa có số thì thêm mới, có rồi thì thay
        Book saved = book.id() == null ? book.withId(nextId.getAndIncrement()) : book;
        books.put(saved.id(), saved);
        return saved;
    }

    @Override
    public void deleteById(int id) {
        books.remove(id);
    }
}
```

Đọc kỹ mà xem: **không có một luật nào** ở đây. Thủ kho chỉ cất và lấy.

> Tên các phương thức (`findAll`, `findById`, `save`...) **cố tình** đặt giống Spring Data JPA. Ở bài 6, class `InMemoryBookRepository` sẽ bị xóa, còn service và controller gần như không phải sửa.

---

## 4. Bước 2: gom luật vào service

```java
package com.example.demo.book;

import java.util.List;
import org.springframework.stereotype.Service;

@Service
public class BookService {

    private final BookRepository repository;

    public BookService(BookRepository repository) {
        this.repository = repository;
    }

    public List<Book> findAll() {
        return repository.findAll();
    }

    public Book findById(int id) {
        return repository.findById(id).orElseThrow(() -> new BookNotFoundException(id));
    }

    public synchronized Book create(Book book) {
        if (book.title() == null || book.title().isBlank()) {
            throw new InvalidBookException("title is required");
        }
        if (book.price() < book.importPrice()) {
            throw new InvalidBookException("price must not be lower than import price");
        }
        if (repository.existsByTitle(book.title())) {
            throw new ConflictException("book already exists: " + book.title());
        }
        return repository.save(book);
    }

    public synchronized Book sell(int id, int quantity) {
        if (quantity <= 0) {
            throw new InvalidBookException("quantity must be positive");
        }
        Book book = findById(id);
        if (book.stock() < quantity) {
            throw new ConflictException("only " + book.stock() + " left");
        }
        return repository.save(book.withStock(book.stock() - quantity));
    }

    public void delete(int id) {
        findById(id);                                   // không có thì báo lỗi luôn
        repository.deleteById(id);
    }
}
```

Ba điều cần để ý:

1. **Không có chữ nào về web.** Không `ResponseEntity`, không `404`. Service chỉ nói "không tìm thấy" bằng một exception. Dịch ra 404 là việc của lớp ngoài.
2. **Nhận `BookRepository`**, là interface. Service không biết và không cần biết dữ liệu nằm trong `Map` hay MySQL.
3. **Đọc như đọc quy định của cửa hàng.** Người mới vào nhóm chỉ cần mở file này là biết luật bán sách.

> [!NOTE]
> **`synchronized` để làm gì?** "Xem còn bao nhiêu" rồi "trừ đi" là hai bước. Hai khách cùng mua cuốn cuối cùng có thể cùng thấy "còn 1" ([bài về race condition](../../system-design/01-race-condition.md)). `synchronized` bắt họ lần lượt từng người. Cách này chỉ đúng khi có **một** server và là giải pháp tạm. Khi lên database, ta để database lo.

---

## 5. Bước 3: controller gầy lại

```java
@RestController
@RequestMapping("/api/books")
public class BookController {

    private final BookService service;

    public BookController(BookService service) {
        this.service = service;
    }

    @GetMapping("/{id}")
    public Book findById(@PathVariable int id) {
        return service.findById(id);
    }

    @PostMapping("/{id}/sell")
    public Book sell(@PathVariable int id, @RequestParam int quantity) {
        return service.sell(id, quantity);
    }
}
```

`sell` từ 15 dòng còn **một** dòng. Mỗi phương thức chỉ còn ba việc: lấy dữ liệu gửi lên, gọi service, trả kết quả.

![Khi có yêu cầu bán 3 cuốn: controller lấy số, service kiểm tra luật, repository lưu lại](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/05-sell-flow.png)

> **Ai nối ba lớp lại?** Spring. `BookController` cần `BookService`, `BookService` cần `BookRepository`, Spring tìm thấy `InMemoryBookRepository`. Đúng như [bài 3](./03-ioc-and-di.md#4-spring-thật): nó đi ngược từ thứ cần, tạo từ dưới lên.

---

## 6. DTO: đừng đưa nguyên cuốn sổ cho khách

### 6.1. Chuyện lộ giá nhập

Controller ở mục 5 trả thẳng `Book`. Thử gọi:

```console
$ curl -s localhost:8080/api/books/2
{"id":2,"title":"Tắt đèn","price":38000,"importPrice":25000,"stock":3}
```

`"importPrice":25000`. Bạn vừa cho cả thế giới biết mình **nhập** cuốn sách giá bao nhiêu. Với bảng người dùng, thứ lộ ra có thể là **mật khẩu đã mã hóa**. Lỗi này xảy ra ngoài đời rất thường xuyên.

Chiều nhận vào cũng nguy hiểm: nhận thẳng `Book` thì khách có thể tự gửi `"id":1` để ghi đè lên cuốn sách số 1.

### 6.2. Hai tờ phiếu riêng

**DTO** (Data Transfer Object) là class chỉ chứa **đúng những gì** muốn nhận hoặc muốn gửi:

![BookRequest là những gì được phép gửi lên, Book là thứ cất trong kho, BookResponse là những gì cho khách xem](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/05-dto.png)

```java
package com.example.demo.book;

public record BookRequest(String title, int price, int importPrice, int stock) {   // không có id

    public Book toBook() {
        return new Book(null, title, price, importPrice, stock);
    }
}
```

```java
package com.example.demo.book;

public record BookResponse(int id, String title, int price, boolean inStock) {     // không có giá nhập

    public static BookResponse from(Book book) {
        return new BookResponse(book.id(), book.title(), book.price(), book.stock() > 0);
    }
}
```

Khách chỉ cần biết **còn hàng hay không**, nên `BookResponse` có `inStock` thay cho con số chính xác.

Controller hoàn chỉnh:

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
        return service.findAll().stream().map(BookResponse::from).toList();
    }

    @GetMapping("/{id}")
    public BookResponse findById(@PathVariable int id) {
        return BookResponse.from(service.findById(id));
    }

    @PostMapping
    public ResponseEntity<BookResponse> create(@RequestBody BookRequest request) {
        Book saved = service.create(request.toBook());
        return ResponseEntity.created(URI.create("/api/books/" + saved.id())).body(BookResponse.from(saved));
    }

    @PostMapping("/{id}/sell")
    public BookResponse sell(@PathVariable int id, @RequestParam int quantity) {
        return BookResponse.from(service.sell(id, quantity));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable int id) {
        service.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

```console
$ curl -s localhost:8080/api/books
[{"id":1,"title":"Dế Mèn phiêu lưu ký","price":45000,"inStock":true},{"id":2,"title":"Tắt đèn","price":38000,"inStock":true}]
$ curl -s -w " -> %{http_code}\n" -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"id":1,"title":"Số đỏ","price":62000,"importPrice":40000,"stock":5}'
{"id":3,"title":"Số đỏ","price":62000,"inStock":true} -> 201
```

Giá nhập đã biến mất. Còn `"id":1` khách cố gửi lên bị bỏ qua, cuốn mới nhận đúng số 3.

---

## 7. Báo lỗi từ service

### 7.1. Exception mang theo mã trạng thái

Service ném `BookNotFoundException`. Ai đổi nó thành 404? Cách đơn giản nhất là dán `@ResponseStatus` lên exception:

```java
package com.example.demo.book;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.ResponseStatus;

@ResponseStatus(HttpStatus.NOT_FOUND)                       // 404
public class BookNotFoundException extends RuntimeException {
    public BookNotFoundException(int id) {
        super("book " + id + " not found");
    }
}
```

```java
package com.example.demo.book;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.ResponseStatus;

@ResponseStatus(HttpStatus.BAD_REQUEST)                     // 400
public class InvalidBookException extends RuntimeException {
    public InvalidBookException(String message) {
        super(message);
    }
}
```

```java
package com.example.demo.book;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.ResponseStatus;

@ResponseStatus(HttpStatus.CONFLICT)                        // 409
public class ConflictException extends RuntimeException {
    public ConflictException(String message) {
        super(message);
    }
}
```

Mặc định, Spring Boot **giấu** câu `message` để tránh lộ thông tin bên trong. Lúc đang học, cho nó hiện ra trong `application.properties`:

```properties
spring.web.error.include-message=always
```

(Từ Spring Boot 3 trở về trước, tên là `server.error.include-message`.)

### 7.2. Thử đủ mọi tình huống

```console
$ curl -s -X POST "localhost:8080/api/books/2/sell?quantity=3"
{"id":2,"title":"Tắt đèn","price":38000,"inStock":false}
$ curl -s -X POST "localhost:8080/api/books/2/sell?quantity=1"
{"timestamp":"2026-12-23T16:51:03.532Z","status":409,"error":"Conflict","message":"only 0 left","path":"/api/books/2/sell"}
$ curl -s -X POST "localhost:8080/api/books/1/sell?quantity=0"
{"timestamp":"2026-12-23T16:51:03.558Z","status":400,"error":"Bad Request","message":"quantity must be positive","path":"/api/books/1/sell"}
$ curl -s localhost:8080/api/books/99
{"timestamp":"2026-12-23T16:51:03.578Z","status":404,"error":"Not Found","message":"book 99 not found","path":"/api/books/99"}
$ curl -s -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"TẮT ĐÈN","price":40000,"importPrice":20000,"stock":1}'
{"timestamp":"2026-12-23T16:51:03.645Z","status":409,"error":"Conflict","message":"book already exists: TẮT ĐÈN","path":"/api/books"}
$ curl -s -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"Lão Hạc","price":10000,"importPrice":20000,"stock":1}'
{"timestamp":"2026-12-23T16:51:03.671Z","status":400,"error":"Bad Request","message":"price must not be lower than import price","path":"/api/books"}
```

| Tình huống | Exception | Mã |
| :--- | :--- | :---: |
| Dữ liệu gửi lên không hợp lệ | `InvalidBookException` | 400 |
| Không có thứ đó | `BookNotFoundException` | 404 |
| Dữ liệu đúng, nhưng **xung đột với hiện trạng**: hết hàng, trùng tên | `ConflictException` | 409 |

> [!NOTE]
> **Khoan, exception biết về HTTP rồi còn gì?** Đúng, `@ResponseStatus` làm service dính một chút với web. Với dự án nhỏ thì chấp nhận được. Bài 7 sẽ dạy cách sạch hơn: gom toàn bộ việc dịch lỗi vào một chỗ duy nhất bằng `@RestControllerAdvice`.

---

## 8. Phần thưởng: kiểm thử không cần server

Luật nằm riêng trong service, nên kiểm thử chỉ là **gọi phương thức Java**. Không Tomcat, không HTTP, thậm chí không cần Spring:

```java
package com.example.demo.book;

public class BookServiceCheck {

    public static void main(String[] args) {
        long start = System.nanoTime();
        BookService service = new BookService(new InMemoryBookRepository());   // tự lắp bằng tay

        check("sell reduces stock", service.sell(1, 4).stock() == 6);
        check("cannot sell more than stock", fails(() -> service.sell(2, 100)));
        check("stock unchanged after failure", service.findById(2).stock() == 3);
        check("cannot sell zero", fails(() -> service.sell(1, 0)));
        check("duplicate title is rejected", fails(() -> service.create(new Book(null, "tắt đèn", 1, 1, 1))));

        System.out.println("Done in under " + ((System.nanoTime() - start) / 1_000_000_000 + 1) + " second");
    }

    static boolean fails(Runnable action) {
        try {
            action.run();
            return false;
        } catch (RuntimeException e) {
            return true;
        }
    }

    static void check(String name, boolean ok) {
        System.out.println((ok ? "PASS  " : "FAIL  ") + name);
    }
}
```

**Kết quả:**

```text
PASS  sell reduces stock
PASS  cannot sell more than stock
PASS  stock unchanged after failure
PASS  cannot sell zero
PASS  duplicate title is rejected
Done in under 1 second
```

Năm luật được kiểm tra trong chớp mắt. So với việc bật server rồi gõ năm lệnh `curl` và nhìn bằng mắt, đây là khác biệt rất lớn. Bài 9 sẽ thay hàm `main` này bằng công cụ chuyên dụng là **JUnit**.

---

## 9. Xếp file vào thư mục nào?

Hai cách phổ biến:

![Xếp theo lớp gom controller với controller, xếp theo chức năng gom mọi thứ về sách vào một chỗ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/05-packages.png)

```text
Theo lớp                              Theo chức năng
com.example.demo                      com.example.demo
├── controller                        ├── book
│   ├── BookController                │   ├── BookController
│   └── OrderController               │   ├── BookService
├── service                           │   └── BookRepository
│   ├── BookService                   └── order
│   └── OrderService                      ├── OrderController
└── repository                            ├── OrderService
    ├── BookRepository                    └── OrderRepository
    └── OrderRepository
```

| | Theo lớp | Theo chức năng |
| :--- | :--- | :--- |
| Dễ hiểu lúc mới học | Có | Có |
| Sửa một chức năng phải mở | Ba, bốn thư mục | **Một** thư mục |
| Khi có 50 chức năng | Mỗi thư mục 50 file, khó tìm | Vẫn gọn |
| Hay gặp ở | Bài học, dự án nhỏ, đồ án | Dự án lớn |

Cách nào cũng đúng, quan trọng là **cả nhóm theo một cách**. Bài này xếp theo chức năng (`book`). Vào công ty thì theo cách họ đang dùng.

---

## 10. Những câu hay bị hỏi xoáy

*Phần nâng cao, lần đầu học có thể bỏ qua.*

**"Service chỉ gọi thẳng xuống repository thì bỏ service đi được không?"**

`findAll` trong `BookService` đúng là chỉ chuyển tiếp. Với một phương thức lẻ, thấy hơi thừa. Nhưng nếu controller lúc thì gọi service, lúc thì gọi thẳng repository, người đọc không biết luật nằm ở đâu, và ngày mai thêm luật "chỉ hiện sách đang bán" sẽ phải sửa nhiều chỗ. Đa số nhóm chọn **đi đủ ba lớp cho đồng nhất**.

**"Có cần tách `BookService` thành interface và `BookServiceImpl` không?"**

Không bắt buộc. Interface có ích khi có từ **hai** cách cài đặt trở lên, như `BookRepository`. Service thường chỉ có một, thêm interface chỉ thêm file. Nhiều dự án cũ vẫn viết `Impl`, đó là thói quen của nhóm.

**"Service gọi service khác được không?"**

Được. `OrderService` gọi `BookService.sell(...)` là hợp lý, hơn là chép lại luật bán hàng. Chỉ cần tránh vòng tròn A gọi B, B lại gọi A ([bài 3, mục 7.3](./03-ioc-and-di.md#73-vòng-tròn)).

**"Đổi DTO sang `Book` ở controller hay ở service?"**

Cả hai đều gặp. Bài này đổi ở controller, để service không biết gì về hình dạng của API. Sang bài 6 dùng JPA, ta sẽ đổi ở service, và sẽ nói rõ lý do ở đó.

**"Mỗi lần đổi qua đổi lại nhiều thuộc tính, viết tay mệt quá?"**

Có thư viện **MapStruct** tự sinh code chuyển đổi. Dưới mười thuộc tính thì viết tay vẫn dễ đọc hơn.

---

## 11. Đoán kết quả

### 11.1. Mã nào?

Cuốn số 2 còn 3 quyển. Gọi `POST /api/books/2/sell?quantity=-5`. Nếu quên kiểm tra `quantity <= 0`, chuyện gì xảy ra với kho?

<details>
<summary><b>Xem đáp án</b></summary>

Có kiểm tra: mã **400**, `quantity must be positive`.

Quên kiểm tra: `3 < -5` là sai nên lọt qua, rồi kho thành `3 - (-5)` = **8** quyển. Khách "mua" xong mà kho tăng lên. Luôn nghĩ tới số 0 và số âm.

</details>

### 11.2. Sai ở lớp nào?

```java
@Service
public class BookService {
    public ResponseEntity<Book> findById(int id) {
        return repository.findById(id)
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }
}
```

Code chạy đúng. Vì sao vẫn nên sửa?

<details>
<summary><b>Xem đáp án</b></summary>

`ResponseEntity` là **chuyện của web**, nằm nhầm trong service. Khi `sell` muốn dùng lại `findById`, nó nhận được một phong bì HTTP và phải bóc ra. Service nên trả `Book` hoặc ném exception.

</details>

### 11.3. Có mấy cuốn?

Chạy lần lượt trên ứng dụng vừa khởi động (có sẵn 2 cuốn): thêm "Số đỏ" thành công, thêm "số đỏ" lần nữa, xóa cuốn 1, xóa cuốn 1 lần nữa. Mã của từng bước và số cuốn còn lại?

<details>
<summary><b>Xem đáp án</b></summary>

```console
$ curl -s -o /dev/null -w "%{http_code}\n" -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"Số đỏ","price":62000,"importPrice":40000,"stock":5}'
201
$ curl -s -o /dev/null -w "%{http_code}\n" -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"số đỏ","price":62000,"importPrice":40000,"stock":5}'
409
$ curl -s -o /dev/null -w "%{http_code}\n" -X DELETE localhost:8080/api/books/1
204
$ curl -s -o /dev/null -w "%{http_code}\n" -X DELETE localhost:8080/api/books/1
404
$ curl -s localhost:8080/api/books
[{"id":2,"title":"Tắt đèn","price":38000,"inStock":true},{"id":3,"title":"Số đỏ","price":62000,"inStock":true}]
```

201, 409 (trùng tên, không phân biệt hoa thường), 204, 404. Còn **2** cuốn.

</details>

---

## 12. Lỗi thường gặp

| # | Lỗi | Nguyên nhân / Cách đúng |
| :---: | :--- | :--- |
| 1 | `required a bean of type 'BookRepository' that could not be found` | Quên `@Repository` trên class cài đặt |
| 2 | Service trả về `ResponseEntity` | Trả object hoặc ném exception, để web cho controller |
| 3 | Controller gọi thẳng repository | Đi qua service cho đồng nhất |
| 4 | Trả thẳng object lưu trữ ra ngoài | Dùng DTO, tránh lộ giá nhập, mật khẩu |
| 5 | Nhận thẳng object lưu trữ từ client | Dùng DTO, tránh client tự gửi `id`, `role` |
| 6 | Ném exception mà nhận 500 | Exception chưa có `@ResponseStatus` (hoặc chưa được xử lý, xem bài 7) |
| 7 | Lưu dữ liệu tạm vào thuộc tính của service | Service là singleton, dùng biến cục bộ và tham số |
| 8 | `new BookService(...)` trong controller | Nhận qua constructor |
| 9 | Service gần 2000 dòng | Tách theo việc: `BookService`, `PricingService`, `StockService` |

---

## 13. Tóm tắt nhanh

> [!NOTE]
> - **Controller:** nói chuyện với web. **Service:** giữ luật. **Repository:** cất và lấy dữ liệu.
> - Gọi **một chiều**: controller, service, repository. Không ngược, không tắt.
> - Phân vân thì hỏi: "bỏ web đi, việc này có còn cần không?" Còn thì là **service**.
> - Service **không** biết HTTP. Có lỗi thì **ném exception**, lớp ngoài dịch thành mã.
> - **DTO**: `BookRequest` là những gì được phép gửi vào, `BookResponse` là những gì được phép nhìn thấy.
> - 400: gửi sai. 404: không có. 409: đúng dạng nhưng xung đột với hiện trạng.
> - Tách lớp xong thì **kiểm thử** service chỉ là gọi phương thức Java.

**Trả lời phỏng vấn trong 30 giây:** *"Em chia ứng dụng thành ba lớp. Controller nhận yêu cầu, gọi service và chọn mã trạng thái. Service chứa nghiệp vụ, không biết gì về HTTP. Repository lo đọc ghi dữ liệu. Các lớp gọi một chiều và nối với nhau qua constructor injection. Nhờ vậy em thay database mà không đụng tới nghiệp vụ, và viết test cho service bằng repository giả rất nhanh. Dữ liệu vào ra API thì em dùng DTO, để không lộ những trường nhạy cảm và không cho client tự gửi những trường không được phép."*

**Học sâu hơn chủ đề này:** [Constructor Injection](../core/01-constructor-injection.md), [Thiết kế API](../web/03-api-design-in-practice.md).

---

## 14. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tiếp tục với project của bài này. Trước khi viết, nói to thành lời: "việc này của lớp nào?"

### 14.1. Dễ: Nhập thêm hàng

Thêm `POST /api/books/{id}/restock?quantity=20` để cộng thêm số lượng. Số lượng phải dương, sách phải tồn tại.

<details>
<summary><b>Gợi ý</b></summary>

Cả hai luật đều đã có sẵn trong `sell`. Repository có cần thêm gì không?

</details>

<details>
<summary><b>Lời giải</b></summary>

Trong `BookService`:

```java
public synchronized Book restock(int id, int quantity) {
    if (quantity <= 0) {
        throw new InvalidBookException("quantity must be positive");
    }
    Book book = findById(id);
    return repository.save(book.withStock(book.stock() + quantity));
}
```

Trong `BookController`:

```java
@PostMapping("/{id}/restock")
public BookResponse restock(@PathVariable int id, @RequestParam int quantity) {
    return BookResponse.from(service.restock(id, quantity));
}
```

```console
$ curl -s -o /dev/null -w "%{http_code}\n" -X POST "localhost:8080/api/books/2/sell?quantity=5"
409
$ curl -s -w " -> %{http_code}\n" -X POST "localhost:8080/api/books/2/restock?quantity=20"
{"id":2,"title":"Tắt đèn","price":38000,"inStock":true} -> 200
$ curl -s -o /dev/null -w "%{http_code}\n" -X POST "localhost:8080/api/books/2/sell?quantity=5"
200
```

Repository **không phải sửa gì**. Bán 5 cuốn lúc đầu bị từ chối, nhập thêm rồi thì bán được.

</details>

### 14.2. Vừa: Báo giá theo số lượng

Thêm `GET /api/books/{id}/quote?quantity=12` trả về số tiền phải trả. Luật: từ 10 cuốn giảm 5%, từ 50 cuốn giảm 10%. Viết luật giảm giá thành một class riêng `PricingService`.

<details>
<summary><b>Gợi ý</b></summary>

`PricingService` chỉ cần một phương thức `total(int price, int quantity)`. Dùng `long` cho số tiền. Tính phần trăm bằng số nguyên: nhân trước, chia sau.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo.book;

import org.springframework.stereotype.Service;

@Service
public class PricingService {

    public long total(int price, int quantity) {
        if (quantity <= 0) {
            throw new InvalidBookException("quantity must be positive");
        }
        int discount = quantity >= 50 ? 10 : quantity >= 10 ? 5 : 0;
        return (long) price * quantity * (100 - discount) / 100;
    }
}
```

```java
package com.example.demo.book;

import org.springframework.web.bind.annotation.*;

@RestController
public class QuoteController {

    record Quote(String title, int quantity, long total) {}

    private final BookService books;
    private final PricingService pricing;

    public QuoteController(BookService books, PricingService pricing) {
        this.books = books;
        this.pricing = pricing;
    }

    @GetMapping("/api/books/{id}/quote")
    public Quote quote(@PathVariable int id, @RequestParam int quantity) {
        Book book = books.findById(id);
        return new Quote(book.title(), quantity, pricing.total(book.price(), quantity));
    }
}
```

```console
$ curl -s "localhost:8080/api/books/2/quote?quantity=9"
{"title":"Tắt đèn","quantity":9,"total":342000}
$ curl -s "localhost:8080/api/books/2/quote?quantity=10"
{"title":"Tắt đèn","quantity":10,"total":361000}
$ curl -s "localhost:8080/api/books/2/quote?quantity=50"
{"title":"Tắt đèn","quantity":50,"total":1710000}
```

Luật giảm giá ở riêng một chỗ. Mai sếp đổi thành "từ 20 cuốn giảm 7%", bạn sửa đúng một dòng.

</details>

### 14.3. Khó: Đổi kho mà không đụng service

Viết `FileBookRepository` cất sách vào file `books.csv`, sao cho **tắt ứng dụng bật lại vẫn còn dữ liệu**. Không được sửa một chữ nào trong `BookService` và `BookController`.

<details>
<summary><b>Gợi ý</b></summary>

Kế thừa ý tưởng của `InMemoryBookRepository`: vẫn giữ một `Map`, đọc file lúc khởi động, ghi lại cả file sau mỗi lần thay đổi. Hai class cùng cài `BookRepository` thì Spring chọn cái nào? Xem lại `@Primary` ở [bài 3](./03-ioc-and-di.md#72-thừa-bean).

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo.book;

import java.io.IOException;
import java.io.UncheckedIOException;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.TreeMap;
import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Repository;

@Primary
@Repository
public class FileBookRepository implements BookRepository {

    private final Path file = Path.of("books.csv");
    private final TreeMap<Integer, Book> books = new TreeMap<>();

    public FileBookRepository() throws IOException {
        if (Files.exists(file)) {
            for (String line : Files.readAllLines(file)) {
                String[] p = line.split(";");
                Book book = new Book(Integer.valueOf(p[0]), p[1], Integer.parseInt(p[2]),
                        Integer.parseInt(p[3]), Integer.parseInt(p[4]));
                books.put(book.id(), book);
            }
        }
    }

    @Override
    public synchronized List<Book> findAll() {
        return List.copyOf(books.values());
    }

    @Override
    public synchronized Optional<Book> findById(int id) {
        return Optional.ofNullable(books.get(id));
    }

    @Override
    public synchronized boolean existsByTitle(String title) {
        return books.values().stream().anyMatch(b -> b.title().equalsIgnoreCase(title));
    }

    @Override
    public synchronized Book save(Book book) {
        int nextId = books.isEmpty() ? 1 : books.lastKey() + 1;
        Book saved = book.id() == null ? book.withId(nextId) : book;
        books.put(saved.id(), saved);
        writeFile();
        return saved;
    }

    @Override
    public synchronized void deleteById(int id) {
        books.remove(id);
        writeFile();
    }

    private void writeFile() {
        List<String> lines = books.values().stream()
                .map(b -> b.id() + ";" + b.title() + ";" + b.price() + ";" + b.importPrice() + ";" + b.stock())
                .toList();
        try {
            Files.write(file, lines);
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }
}
```

Thêm một cuốn, tắt ứng dụng, bật lại rồi xem:

```console
$ curl -s -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"Số đỏ","price":62000,"importPrice":40000,"stock":5}'
{"id":1,"title":"Số đỏ","price":62000,"inStock":true}
$ cat books.csv
1;Số đỏ;62000;40000;5
```

Sau khi khởi động lại:

```console
$ curl -s localhost:8080/api/books
[{"id":1,"title":"Số đỏ","price":62000,"inStock":true}]
```

Dữ liệu vẫn còn, mà `BookService` không hề biết kho đã đổi. **Đó chính là lý do ta chia lớp.** (Cách này có nhiều chỗ yếu: tên sách chứa dấu `;` là hỏng, ghi lại cả file mỗi lần thì chậm, hai server không dùng chung được, và số của cuốn cuối cùng vừa xóa sẽ bị cấp lại. Những việc đó database làm tốt hơn nhiều, và bài sau ta dùng database.)

</details>

---

## 15. Câu hỏi ôn tập

### Ba lớp

<details>
<summary><b>Câu 1:</b> Ba lớp trong ứng dụng Spring Boot là gì?</summary>

Controller, service và repository. Giống quán ăn: người phục vụ nhận và trả món, đầu bếp nấu theo công thức, thủ kho lấy và cất nguyên liệu.

</details>

<details>
<summary><b>Câu 2:</b> Controller chịu trách nhiệm gì?</summary>

Lấy dữ liệu từ yêu cầu web, gọi service, chọn mã trạng thái và trả kết quả.

</details>

<details>
<summary><b>Câu 3:</b> Service chịu trách nhiệm gì?</summary>

Chứa luật nghiệp vụ và điều phối các bước để hoàn thành một việc.

</details>

<details>
<summary><b>Câu 4:</b> Repository chịu trách nhiệm gì?</summary>

Đọc và ghi dữ liệu, che giấu việc dữ liệu cất ở đâu. Lớp trên chỉ biết gọi `findById`, `save`. Bên dưới là MySQL, file hay `Map` thì không cần biết.

</details>

<details>
<summary><b>Câu 5:</b> Các lớp gọi nhau theo chiều nào?</summary>

Một chiều: controller gọi service, service gọi repository. Đi ngược lại, ví dụ repository gọi service, là tạo thành vòng và rất khó gỡ.

</details>

<details>
<summary><b>Câu 6:</b> Mẹo nào giúp biết một đoạn code có phải nghiệp vụ không?</summary>

Tưởng tượng bỏ web đi. Nếu vẫn cần đoạn đó thì là nghiệp vụ.

</details>

<details>
<summary><b>Câu 7:</b> Fat controller là gì, hại gì?</summary>

Là controller ôm cả nghiệp vụ lẫn dữ liệu. Khó dùng lại, khó kiểm thử, khó thay đổi.

</details>

### Service và repository

<details>
<summary><b>Câu 8:</b> Vì sao service không nên trả về <code>ResponseEntity</code>?</summary>

Vì đó là chuyện của web, làm service khó dùng lại ở nơi khác và khó kiểm thử.

</details>

<details>
<summary><b>Câu 9:</b> Service báo "không tìm thấy" bằng cách nào?</summary>

Ném một exception, ví dụ `BookNotFoundException`. Tầng web dịch nó thành mã 404. Nhờ vậy service không cần biết HTTP là gì.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao service nên phụ thuộc vào interface <code>BookRepository</code>?</summary>

Để đổi cách lưu trữ mà không phải sửa service, và để đưa bản giả vào khi kiểm thử.

</details>

<details>
<summary><b>Câu 11:</b> Luật "không trùng tên sách" thuộc lớp nào?</summary>

Service đặt ra luật, và hỏi repository xem tên đã có chưa. Vẫn nên có thêm `UNIQUE` ở database, phòng khi hai yêu cầu tới cùng một lúc.

</details>

<details>
<summary><b>Câu 12:</b> Có bắt buộc tạo <code>BookService</code> và <code>BookServiceImpl</code> không?</summary>

Không. Chỉ cần interface khi có từ hai cách cài đặt trở lên.

</details>

<details>
<summary><b>Câu 13:</b> Service này gọi service khác được không?</summary>

Được, miễn là không tạo thành vòng tròn. Ví dụ `OrderService` gọi `BookService`. Hai service cần lẫn nhau thì tách phần chung ra một service thứ ba.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao trong bài dùng <code>synchronized</code> ở <code>sell</code>?</summary>

Vì đọc số lượng rồi trừ là hai bước, hai khách mua cùng lúc có thể bán quá số còn lại.

</details>

<details>
<summary><b>Câu 15:</b> <code>synchronized</code> có đủ khi chạy nhiều server không?</summary>

Không, nó chỉ khóa trong một ứng dụng. Khi đó cần khóa hoặc cập nhật nguyên tử ở database.

</details>

### DTO

<details>
<summary><b>Câu 16:</b> DTO là gì?</summary>

Là object chỉ để chở dữ liệu ra vào API, chứa đúng những trường cần thiết.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao không nên trả thẳng object lưu trữ ra ngoài?</summary>

Dễ lộ trường nhạy cảm như giá nhập, mật khẩu, và đổi cấu trúc lưu trữ là hỏng API.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao không nên nhận thẳng object lưu trữ từ client?</summary>

Client có thể tự gửi những trường không được phép, như `id` hay `role`.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao <code>BookRequest</code> không có <code>id</code>?</summary>

Vì số do hệ thống cấp, client không được tự chọn. Cho gửi `id` thì có người thử gửi số của sách khác để ghi đè lên nó.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao hay dùng <code>record</code> cho DTO?</summary>

Viết rất gọn, không sửa được sau khi tạo, và Jackson hỗ trợ sẵn.

</details>

<details>
<summary><b>Câu 21:</b> MapStruct dùng để làm gì?</summary>

Tự sinh code chuyển đổi giữa DTO và object lưu trữ. Bạn chỉ khai báo một interface với `@Mapper`, code chép từng trường được sinh ra lúc biên dịch. Vài DTO nhỏ thì tự viết tay vẫn ổn.

</details>

### Lỗi và kiểm thử

<details>
<summary><b>Câu 22:</b> <code>@ResponseStatus</code> trên exception làm gì?</summary>

Khi exception đó bay ra khỏi controller, Spring trả về mã trạng thái đã khai báo.

</details>

<details>
<summary><b>Câu 23:</b> Khi nào dùng 409 thay vì 400?</summary>

Khi dữ liệu gửi đúng dạng nhưng xung đột với hiện trạng, như hết hàng hoặc trùng tên.

</details>

<details>
<summary><b>Câu 24:</b> Exception không khai báo gì thì client nhận mã nào?</summary>

500 Internal Server Error. Vì vậy mỗi exception nghiệp vụ cần được gắn với một mã, bằng `@ResponseStatus` hoặc `@ExceptionHandler`.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao Spring Boot mặc định giấu <code>message</code> của lỗi?</summary>

Để không vô tình lộ thông tin bên trong hệ thống. Muốn xem lúc đang phát triển thì đặt `spring.web.error.include-message=always` trong file cấu hình của môi trường dev.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao tách service ra thì kiểm thử nhanh hơn?</summary>

Chỉ cần gọi phương thức Java, không phải bật server hay gửi HTTP.

</details>

<details>
<summary><b>Câu 27:</b> Quên kiểm tra số âm khi bán hàng gây ra lỗi gì?</summary>

Trừ đi số âm thành cộng thêm, kho tăng lên dù khách mua hàng.

</details>

### Tổ chức code

<details>
<summary><b>Câu 28:</b> Hai cách xếp package phổ biến là gì?</summary>

Theo lớp (controller, service, repository) và theo chức năng (book, order).

</details>

<details>
<summary><b>Câu 29:</b> Ưu điểm của xếp theo chức năng?</summary>

Sửa một chức năng chỉ cần mở một thư mục, dự án lớn vẫn gọn.

</details>

<details>
<summary><b>Câu 30:</b> Service chỉ chuyển tiếp xuống repository, có nên bỏ qua không?</summary>

Đa số nhóm vẫn đi đủ ba lớp cho đồng nhất, và để sau này có chỗ thêm luật.

</details>

---

| [« Bài 4: Viết REST API đầu tiên](./04-rest-controller.md) | [Về đầu trang](#bài-5-chia-ba-lớp-để-code-không-rối-layered-architecture) | [Bài 6: Spring Data JPA và MySQL »](./06-spring-data-jpa.md) |
| :--- | :---: | ---: |
