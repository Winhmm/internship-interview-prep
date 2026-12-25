# Bài 4: Viết REST API đầu tiên (REST Controller)

> **Spring Boot · Căn bản · Bài 4/15**
>
> Ở bài 2, bạn gọi vào một server viết bằng Java thuần, dài hơn 90 dòng. Hôm nay bạn **tự viết** chính API đó bằng Spring Boot, ngắn hơn hẳn mà còn báo lỗi tử tế hơn. Xong bài này bạn đã có một API thật: xem, tìm, thêm, sửa, xóa sách.

**Sau bài này bạn sẽ nắm được:**

- [x] Viết đủ năm endpoint: xem danh sách, xem một, thêm, sửa, xóa
- [x] Phân biệt `@PathVariable`, `@RequestParam`, `@RequestBody`
- [x] Trả đúng mã trạng thái bằng `ResponseEntity`
- [x] Nhìn mã 400, 404, 405, 415 là biết sửa ở đâu
- [x] Kể được chuyện gì xảy ra từ lúc yêu cầu tới, đến lúc phương thức của bạn chạy

**Bản đồ bài học:**

```mermaid
mindmap
  root((REST Controller))
    Nhận yêu cầu
      GetMapping
      PostMapping
      PutMapping
      DeleteMapping
    Lấy dữ liệu gửi lên
      PathVariable
      RequestParam
      RequestBody
    Trả lời
      Object thành JSON
      ResponseEntity
      Mã trạng thái
    Khi có lỗi
      400 gửi sai
      404 không có
      405 sai phương thức
      415 quên kiểu JSON
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Gõ tay từng endpoint, chạy, gọi thử, rồi mới sang cái tiếp theo. Đừng chép cả class rồi chạy một lần.
> 2. Khi dạy, vẽ một yêu cầu lên bảng rồi hỏi: "phần nào nằm trên **đường dẫn**, phần nào sau **dấu hỏi**, phần nào trong **phong bì**?" Ba phần đó ứng với ba nhãn.
> 3. Cố tình gửi sai. Mỗi mã lỗi tự tay gây ra một lần sẽ nhớ hơn đọc mười lần.

> [!NOTE]
> **Kiến thức cần có trước:** tạo và chạy project ([bài 1](./01-overview.md)), phương thức HTTP và mã trạng thái ([bài 2](./02-http-and-json.md)), bean là gì ([bài 3](./03-ioc-and-di.md)).
>
> **Cách đọc khung lệnh:** dấu `$` là lệnh bạn gõ (không gõ dấu `$`), các dòng dưới là kết quả. Trên Windows, dùng **Git Bash** hoặc **Postman**, vì cửa sổ `cmd` không hiểu dấu nháy đơn trong các lệnh `curl` dưới đây.
>
> **Về kết quả trong bài:** các kết quả đều chạy thật với đúng code trong bài, nhưng trên **Spring MVC 4.3 và Tomcat 9**, vì máy soạn bài chưa tải được Spring Boot 4. Các nhãn trong bài giống hệt nhau ở hai bản. Nội dung JSON khi có lỗi được dựng theo dạng mặc định của Spring Boot, nên máy bạn có thể khác đôi chút.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Controller là gì?](#1-controller-là-gì)
2. [Chuẩn bị kho sách](#2-chuẩn-bị-kho-sách)
3. [Xem sách](#3-xem-sách)
4. [Lọc bằng tham số](#4-lọc-bằng-tham-số)
5. [Thêm sách](#5-thêm-sách)
6. [Trả đúng mã trạng thái](#6-trả-đúng-mã-trạng-thái)
7. [Sửa, xóa, và toàn bộ controller](#7-sửa-xóa-và-toàn-bộ-controller)
8. [Khi client gửi sai](#8-khi-client-gửi-sai)
9. [Chuyện gì xảy ra bên trong?](#9-chuyện-gì-xảy-ra-bên-trong)
10. [Thử API cho nhanh](#10-thử-api-cho-nhanh)
11. [Đoán kết quả](#11-đoán-kết-quả)
12. [Lỗi thường gặp](#12-lỗi-thường-gặp)
13. [Tóm tắt nhanh](#13-tóm-tắt-nhanh)
14. [Bài tập thực hành](#14-bài-tập-thực-hành)
15. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Nhà sách của An có một số điện thoại duy nhất, và lúc nào cũng nghẽn. Khách gọi tới hỏi đủ thứ: có những sách gì, cuốn số 5 giá bao nhiêu, muốn đặt thêm, muốn hủy.

An lắp một **tổng đài**. Trên bàn trực có tờ giấy: "hỏi **danh sách** thì nối máy cho Hoa, hỏi **một cuốn** thì nối cho Lan kèm số của cuốn sách, muốn **thêm sách** thì nối cho Minh kèm phiếu ghi thông tin". Người trực không cần biết gì về sách. Cô chỉ nhìn tờ giấy và **nối đúng máy**.

![Người trực tổng đài nhìn bảng phân công rồi nối cuộc gọi tới đúng người](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/04-story.png)

Khách gọi là **request**. Người trực là **Spring**. Tờ giấy phân công là các nhãn `@GetMapping`, `@PostMapping`. Còn Hoa, Lan, Minh là **các phương thức bạn viết** trong controller.

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Controller** | Class chứa các phương thức trả lời yêu cầu web | Phòng tổng đài |
| **Mapping** | Sự ghép đôi giữa địa chỉ và phương thức | Một dòng trên tờ giấy phân công |
| **Path variable** | Giá trị nằm ngay trên đường dẫn, như số `5` trong `/books/5` | Số của cuốn sách khách đọc |
| **Query parameter** | Giá trị sau dấu `?`, như `maxPrice=50000` | "Cuốn nào dưới 50 nghìn thôi nhé" |
| **Request body** | Nội dung chính gửi kèm, thường là JSON | Phiếu thông tin sách mới |
| **CRUD** | Bốn việc cơ bản: tạo, đọc, sửa, xóa | Create, Read, Update, Delete |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 5, 6, 7 | Viết được API đủ năm endpoint, trả đúng mã |
| **Lần hai** | 4, 8, 10 | Lọc bằng tham số, đọc hiểu lỗi, thử API cho nhanh |
| **Khi ôn phỏng vấn** | 9 | Kể được đường đi của một yêu cầu bên trong Spring |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#14-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Controller là gì?

Controller là class **đứng ở cửa**: nhận yêu cầu, gọi người xử lý, trả kết quả. Đây là bản đơn giản nhất:

```java
@RestController                     // class này trả lời yêu cầu web, kết quả là dữ liệu
public class PingController {

    @GetMapping("/ping")            // GET /ping thì chạy phương thức này
    public String ping() {
        return "pong";
    }
}
```

Mỗi phương thức HTTP có một nhãn riêng:

| Muốn | Phương thức HTTP | Nhãn |
| :--- | :---: | :--- |
| Đọc | GET | `@GetMapping` |
| Thêm | POST | `@PostMapping` |
| Thay toàn bộ | PUT | `@PutMapping` |
| Sửa một phần | PATCH | `@PatchMapping` |
| Xóa | DELETE | `@DeleteMapping` |

**`@RestController` khác gì `@Controller`?**

| | `@Controller` | `@RestController` |
| :--- | :--- | :--- |
| `return "home"` nghĩa là | Đi tìm **trang HTML** tên `home` | Gửi đúng **chữ** `home` về |
| Dùng cho | Web trả HTML từ server | API trả JSON |

`@RestController` chính là `@Controller` cộng `@ResponseBody` (nghĩa là "giá trị trả về là nội dung, đừng đi tìm trang"). Khóa này viết API nên luôn dùng `@RestController`.

---

## 2. Chuẩn bị kho sách

Dùng tiếp project `demo` ở [bài 1](./01-overview.md). Trước tiên cần một class mô tả cuốn sách:

```java
package com.example.demo;

public record Book(Integer id, String title, int price) {
}
```

> **Vì sao `id` là `Integer` còn `price` là `int`?** Sách mới gửi lên **chưa có** số, nên `id` phải được phép rỗng (`null`). Giá thì bắt buộc phải có, nên dùng `int`.

Chưa học tới database, nên tạm cất sách trong một `Map`:

```java
@RestController
@RequestMapping("/api/books")                                    // phần đầu chung cho mọi địa chỉ
public class BookController {

    private final Map<Integer, Book> books = new ConcurrentSkipListMap<>();
    private final AtomicInteger nextId = new AtomicInteger(1);

    public BookController() {
        add(new Book(null, "Dế Mèn phiêu lưu ký", 45000));
        add(new Book(null, "Tắt đèn", 38000));
        add(new Book(null, "Số đỏ", 62000));
    }

    private Book add(Book book) {
        int id = nextId.getAndIncrement();
        Book saved = new Book(id, book.title(), book.price());
        books.put(id, saved);
        return saved;
    }
}
```

`@RequestMapping("/api/books")` đặt trên class nghĩa là mọi địa chỉ bên trong đều bắt đầu bằng `/api/books`, khỏi phải gõ lại.

> [!NOTE]
> **Vì sao không dùng `HashMap` và `int nextId`?** Controller là bean, chỉ có **một** object phục vụ mọi khách cùng lúc ([bài 3, mục 9](./03-ioc-and-di.md#9-một-bean-dùng-chung-cho-tất-cả)). Hai người thêm sách cùng lúc với `nextId++` có thể nhận trùng số. `ConcurrentSkipListMap` là một `Map` an toàn khi nhiều người dùng chung và luôn xếp theo khóa, `AtomicInteger` là bộ đếm an toàn. Khi có database (bài 6), hai thứ này sẽ biến mất.

---

## 3. Xem sách

### 3.1. Xem tất cả

```java
@GetMapping
public Collection<Book> findAll() {
    return books.values();
}
```

`@GetMapping` để trống nghĩa là dùng đúng địa chỉ của class: `GET /api/books`.

```console
$ curl -s localhost:8080/api/books
[{"id":1,"title":"Dế Mèn phiêu lưu ký","price":45000},{"id":2,"title":"Tắt đèn","price":38000},{"id":3,"title":"Số đỏ","price":62000}]
```

Bạn trả về một `Collection<Book>`, Spring tự đổi thành **mảng JSON**. Không có dòng code nào ghép chuỗi cả.

### 3.2. Xem một cuốn

```java
@GetMapping("/{id}")
public Book findById(@PathVariable int id) {
    return books.get(id);
}
```

![Số 2 trên đường dẫn /api/books/2 được đưa vào tham số id của phương thức](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/04-path-variable.png)

`{id}` là **chỗ trống** trên đường dẫn. Ai vào `/api/books/2` thì chỗ trống đó là `2`, và `@PathVariable` đưa `2` vào biến `id`. Bạn khai báo `int` thì Spring tự đổi chữ thành số.

```console
$ curl -s localhost:8080/api/books/2
{"id":2,"title":"Tắt đèn","price":38000}
$ curl -s -i localhost:8080/api/books/99 | head -1
HTTP/1.1 200
```

Khoan. Không có cuốn số 99, vậy mà mã trả về là **200**, tức là "thành công", với nội dung rỗng. Client sẽ tưởng mọi thứ ổn. Mục 6 sẽ sửa chỗ này.

---

## 4. Lọc bằng tham số

Khách muốn tìm sách có chữ "đèn", giá tối đa 50 nghìn: `GET /api/books?keyword=đèn&maxPrice=50000`. Phần sau dấu `?` lấy bằng `@RequestParam`:

```java
@GetMapping
public List<Book> search(@RequestParam(defaultValue = "") String keyword,
                         @RequestParam(required = false) Integer maxPrice) {
    return books.values().stream()
            .filter(b -> b.title().toLowerCase().contains(keyword.toLowerCase()))
            .filter(b -> maxPrice == null || b.price() <= maxPrice)
            .toList();
}
```

Phương thức này **thay** cho `findAll` ở mục 3.1, vì hai phương thức không được cùng nhận một địa chỉ.

| Cách viết | Không gửi tham số thì sao? |
| :--- | :--- |
| `@RequestParam String keyword` | Lỗi **400**, vì mặc định là bắt buộc |
| `@RequestParam(defaultValue = "") String keyword` | Nhận chuỗi rỗng |
| `@RequestParam(required = false) Integer maxPrice` | Nhận `null` |

```console
$ curl -s "localhost:8080/api/books?maxPrice=50000"
[{"id":1,"title":"Dế Mèn phiêu lưu ký","price":45000},{"id":2,"title":"Tắt đèn","price":38000}]
$ curl -s -G localhost:8080/api/books --data-urlencode "keyword=đèn"
[{"id":2,"title":"Tắt đèn","price":38000}]
```

(Chữ có dấu trên địa chỉ phải được mã hóa. `-G --data-urlencode` nhờ `curl` làm việc đó, còn trình duyệt và Postman tự làm.)

> [!WARNING]
> Với `required = false`, hãy dùng `Integer`, **đừng dùng `int`**. Không có giá trị thì Spring đưa vào `null`, mà `int` không chứa được `null`, kết quả là lỗi 500.

**Khi nào dùng `@PathVariable`, khi nào dùng `@RequestParam`?**

- Chỉ **đích danh một thứ**: đặt trên đường dẫn, `/books/2`. Bỏ số 2 đi thì câu hỏi đổi nghĩa.
- **Lọc, tìm, sắp xếp**: đặt sau dấu hỏi, `/books?maxPrice=50000`. Bỏ đi thì vẫn là danh sách, chỉ nhiều hơn.

---

## 5. Thêm sách

Thông tin sách mới nằm trong **body** dạng JSON. Lấy ra bằng `@RequestBody`:

```java
@PostMapping
public Book create(@RequestBody Book book) {
    return add(book);
}
```

![JSON trong body được Jackson đổi thành object Book rồi đưa vào phương thức](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/04-request-body.png)

```console
$ curl -s -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"Lão Hạc","price":30000}'
{"id":4,"title":"Lão Hạc","price":30000}
```

Spring đọc JSON, tạo object `Book`, rồi đưa vào phương thức của bạn. Nó ghép theo **tên**: khóa `title` trong JSON vào thuộc tính `title`.

**Không khớp thì sao?**

| JSON gửi lên | Kết quả |
| :--- | :--- |
| Thừa khóa lạ, như `"color":"red"` | Bỏ qua, không lỗi |
| Thiếu `title` | `title` là `null`, **không** lỗi |
| Thiếu `price` (kiểu `int`) | Lỗi **400** ở Spring Boot 4 |
| `"price":"rẻ"` | Lỗi **400** |

> [!CAUTION]
> **Khác biệt giữa các phiên bản.** Spring Boot 4 dùng Jackson 3, thiếu một số kiểu `int` thì báo lỗi 400. Spring Boot 3 trở về trước **lặng lẽ cho bằng 0**, tức là bán sách 0 đồng. Dự án cũ nên khai báo `Integer` rồi tự kiểm tra `null`.

Thiếu `title` mà vẫn lưu được là chuyện không ổn. Bài 7 sẽ dạy cách kiểm tra dữ liệu gửi lên một cách gọn gàng.

---

## 6. Trả đúng mã trạng thái

Hiện giờ có hai chỗ chưa đúng: tìm không thấy vẫn trả **200**, và thêm thành công cũng trả 200 trong khi quy ước là **201**. Muốn tự chọn mã, hãy trả về `ResponseEntity`: một cái hộp gồm **mã**, **header** và **nội dung**.

![ResponseEntity gồm ba phần: mã trạng thái, header và body](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/04-response-entity.png)

### 6.1. Không thấy thì 404

```java
@GetMapping("/{id}")
public ResponseEntity<Book> findById(@PathVariable int id) {
    Book book = books.get(id);
    if (book == null) {
        return ResponseEntity.notFound().build();     // 404, không có nội dung
    }
    return ResponseEntity.ok(book);                   // 200 kèm cuốn sách
}
```

### 6.2. Thêm xong thì 201

```java
@PostMapping
public ResponseEntity<Book> create(@RequestBody Book book) {
    Book saved = add(book);
    return ResponseEntity.created(URI.create("/api/books/" + saved.id())).body(saved);
}
```

`created(...)` đặt mã **201** và thêm header `Location`, cho client biết xem cuốn vừa tạo ở đâu.

```console
$ curl -s -i localhost:8080/api/books/99
HTTP/1.1 404
$ curl -s -i -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"Lão Hạc","price":30000}'
HTTP/1.1 201
Location: /api/books/4
Content-Type: application/json

{"id":4,"title":"Lão Hạc","price":30000}
```

(Một vài header kỹ thuật như `Date` được lược bớt cho dễ nhìn.)

### 6.3. Những cách viết hay dùng

| Viết | Mã | Dùng khi |
| :--- | :---: | :--- |
| `return book;` | 200 | Luôn thành công, không cần chỉnh gì |
| `ResponseEntity.ok(book)` | 200 | Có lúc trả 200, có lúc trả mã khác |
| `ResponseEntity.created(uri).body(book)` | 201 | Tạo mới thành công |
| `ResponseEntity.noContent().build()` | 204 | Xong, không có gì để gửi về |
| `ResponseEntity.badRequest().body(...)` | 400 | Dữ liệu gửi lên không hợp lệ |
| `ResponseEntity.notFound().build()` | 404 | Không tìm thấy |
| `ResponseEntity.status(HttpStatus.CONFLICT).body(...)` | 409 | Các mã còn lại |

---

## 7. Sửa, xóa, và toàn bộ controller

Hai việc còn lại không có gì mới, chỉ ghép những thứ đã học:

- **Sửa** (`PUT /api/books/2`): số nằm trên đường dẫn, nội dung mới nằm trong body.
- **Xóa** (`DELETE /api/books/2`): chỉ cần số.

Đây là `BookController.java` hoàn chỉnh, chép vào là chạy:

```java
package com.example.demo;

import java.net.URI;
import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentSkipListMap;
import java.util.concurrent.atomic.AtomicInteger;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/books")
public class BookController {

    private final Map<Integer, Book> books = new ConcurrentSkipListMap<>();
    private final AtomicInteger nextId = new AtomicInteger(1);

    public BookController() {
        add(new Book(null, "Dế Mèn phiêu lưu ký", 45000));
        add(new Book(null, "Tắt đèn", 38000));
        add(new Book(null, "Số đỏ", 62000));
    }

    @GetMapping
    public List<Book> search(@RequestParam(defaultValue = "") String keyword,
                             @RequestParam(required = false) Integer maxPrice) {
        return books.values().stream()
                .filter(b -> b.title().toLowerCase().contains(keyword.toLowerCase()))
                .filter(b -> maxPrice == null || b.price() <= maxPrice)
                .toList();
    }

    @GetMapping("/{id}")
    public ResponseEntity<Book> findById(@PathVariable int id) {
        Book book = books.get(id);
        return book == null ? ResponseEntity.notFound().build() : ResponseEntity.ok(book);
    }

    @PostMapping
    public ResponseEntity<Book> create(@RequestBody Book book) {
        Book saved = add(book);
        return ResponseEntity.created(URI.create("/api/books/" + saved.id())).body(saved);
    }

    @PutMapping("/{id}")
    public ResponseEntity<Book> replace(@PathVariable int id, @RequestBody Book book) {
        Book updated = new Book(id, book.title(), book.price());   // số lấy từ đường dẫn, không lấy từ body
        if (books.replace(id, updated) == null) {                  // null nghĩa là không có cuốn cũ
            return ResponseEntity.notFound().build();
        }
        return ResponseEntity.ok(updated);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable int id) {
        if (books.remove(id) == null) {
            return ResponseEntity.notFound().build();
        }
        return ResponseEntity.noContent().build();
    }

    private Book add(Book book) {
        int id = nextId.getAndIncrement();
        Book saved = new Book(id, book.title(), book.price());
        books.put(id, saved);
        return saved;
    }
}
```

Chạy thử trọn vòng đời của một cuốn sách:

```console
$ curl -s -w " -> %{http_code}\n" -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"Lão Hạc","price":30000}'
{"id":4,"title":"Lão Hạc","price":30000} -> 201
$ curl -s -w " -> %{http_code}\n" -X PUT localhost:8080/api/books/4 -H "Content-Type: application/json" -d '{"title":"Lão Hạc","price":28000}'
{"id":4,"title":"Lão Hạc","price":28000} -> 200
$ curl -s -w " -> %{http_code}\n" localhost:8080/api/books/4
{"id":4,"title":"Lão Hạc","price":28000} -> 200
$ curl -s -w " -> %{http_code}\n" -X DELETE localhost:8080/api/books/4
 -> 204
$ curl -s -w " -> %{http_code}\n" localhost:8080/api/books/4
 -> 404
```

(`-w " -> %{http_code}\n"` nhờ `curl` in thêm mã trạng thái ở cuối.)

> [!IMPORTANT]
> Khởi động lại ứng dụng, sách bạn thêm sẽ **biến mất**, vì `Map` nằm trong bộ nhớ. Đừng ngạc nhiên. Bài 6 sẽ cất vào MySQL.

---

## 8. Khi client gửi sai

Phần này đáng giá nhất khi đi làm. Bạn chưa viết một dòng xử lý lỗi nào, hãy xem Spring tự lo được gì:

```console
$ curl -s localhost:8080/api/books/abc
{"timestamp":"2026-12-23T16:50:25.859Z","status":400,"error":"Bad Request","path":"/api/books/abc"}
$ curl -s localhost:8080/api/book
{"timestamp":"2026-12-23T16:50:25.879Z","status":404,"error":"Not Found","path":"/api/book"}
$ curl -s -X DELETE localhost:8080/api/books
{"timestamp":"2026-12-23T16:50:25.898Z","status":405,"error":"Method Not Allowed","path":"/api/books"}
$ curl -s -X POST localhost:8080/api/books -d '{"title":"A","price":1000}'
{"timestamp":"2026-12-23T16:50:25.912Z","status":415,"error":"Unsupported Media Type","path":"/api/books"}
$ curl -s -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"A", "price":}'
{"timestamp":"2026-12-23T16:50:25.935Z","status":400,"error":"Bad Request","path":"/api/books"}
$ curl -s -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"A"}'
{"timestamp":"2026-12-23T16:50:25.953Z","status":400,"error":"Bad Request","path":"/api/books"}
```

![Bảng tra: thấy mã 400, 404, 405, 415, 500 thì kiểm tra chỗ nào trước](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/04-error-map.png)

| Mã | Ở ví dụ trên | Kiểm tra gì trước |
| :---: | :--- | :--- |
| **400** | `abc` không phải số, JSON viết hỏng, thiếu `price` | Dữ liệu gửi lên. Lý do cụ thể nằm ở dòng `WARN` trong log |
| **404** | Gõ `/api/book`, thiếu chữ `s` | Đường dẫn, `@RequestMapping` của class, package của controller |
| **405** | Xóa cả danh sách | Đúng địa chỉ, sai phương thức. Có nhãn `@DeleteMapping` chưa? |
| **415** | Quên `Content-Type: application/json` | Postman: tab Body, đã chọn **JSON** chưa? |
| **500** | Code của bạn ném ngoại lệ | Log của server, dòng `Caused by` cuối cùng |

> [!TIP]
> **Hai loại 404 khác nhau.** Sai đường dẫn: có JSON lỗi như trên. Còn 404 do bạn tự trả bằng `notFound().build()` thì **không có nội dung**. Nhìn nội dung là biết yêu cầu đã vào tới code của bạn hay chưa.

---

## 9. Chuyện gì xảy ra bên trong?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Giữa Tomcat và phương thức của bạn có một nhân vật chính tên **`DispatcherServlet`**. Nó là người trực tổng đài: **mọi** yêu cầu đều đi qua nó.

![Yêu cầu đi qua Tomcat, DispatcherServlet, tra bảng ghép địa chỉ, đổi dữ liệu, gọi phương thức, đổi kết quả thành JSON](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/04-dispatcher.png)

Với `PUT /api/books/2` và một body JSON:

1. **Tomcat** nhận yêu cầu, đưa cho `DispatcherServlet`.
2. `DispatcherServlet` hỏi **`HandlerMapping`**: "PUT `/api/books/{id}` là của ai?" Câu trả lời: `BookController.replace`. Bảng này được lập **một lần lúc khởi động**, từ các nhãn của bạn.
3. **Chuẩn bị tham số:** lấy `2` trên đường dẫn đổi thành `int`, nhờ **`HttpMessageConverter`** (bên trong là Jackson) đổi JSON thành `Book`. Hỏng ở bước này thì trả **400**, phương thức của bạn **không hề được gọi**.
4. **Gọi phương thức** của bạn.
5. Nhận kết quả, lại nhờ Jackson đổi object thành JSON, gửi về kèm mã trạng thái.

Bước 2 lập bảng từ lúc khởi động nên có một điều hay: hai phương thức **trùng địa chỉ** sẽ làm ứng dụng không khởi động được, thay vì chờ tới lúc khách gọi mới lỗi:

**Kết quả:**

```text
Ambiguous mapping. Cannot map 'bookController' method
public java.util.List<java.lang.String> BookController.findAll()
to {[/api/books],methods=[GET]}: There is already 'bookController' bean method
public java.util.List<java.lang.String> BookController.search(java.lang.String) mapped.
```

Bản mới in ra câu chữ hơi khác, nhưng luôn có cụm **`Ambiguous mapping`**. Thấy nó là đi tìm hai phương thức trùng nhau.

---

## 10. Thử API cho nhanh

Gõ `curl` mãi cũng mỏi. Ba cách dễ hơn:

| Cách | Hợp khi |
| :--- | :--- |
| **Postman** | Lưu lại thành bộ, chia sẻ cho cả nhóm |
| **File `.http`** trong IntelliJ hoặc VS Code | Lưu luôn cùng code trên Git |
| **Swagger UI** | Cho người khác xem và bấm thử API của bạn |

Một file `books.http` trông thế này, mỗi yêu cầu cách nhau bằng `###`, bấm nút tam giác bên cạnh là gửi:

```http
### Xem sách dưới 50 nghìn
GET http://localhost:8080/api/books?maxPrice=50000

### Thêm sách
POST http://localhost:8080/api/books
Content-Type: application/json

{"title": "Lão Hạc", "price": 30000}
```

(IntelliJ cần bản có hỗ trợ **HTTP Client**. VS Code cần cài tiện ích **REST Client**.)

**Frontend gọi API bị chặn vì CORS?** Khi trang web chạy ở cổng 3000 gọi sang API ở cổng 8080, trình duyệt sẽ chặn nếu server chưa cho phép. Cho phép bằng một nhãn trên controller:

```java
@CrossOrigin(origins = "http://localhost:3000")
@RestController
@RequestMapping("/api/books")
public class BookController { ... }
```

Postman và `curl` không bị chặn, vì đây là quy định của **trình duyệt**. "Postman chạy được mà web không chạy" gần như luôn là CORS.

---

## 11. Đoán kết quả

### 11.1. Vào phương thức nào?

```java
@RestController
@RequestMapping("/api/books")
public class BookController {
    @GetMapping("/{id}")
    public String one(@PathVariable String id) { return "book " + id; }

    @GetMapping("/latest")
    public String latest() { return "latest books"; }
}
```

`GET /api/books/latest` trả về gì? `latest` cũng khớp với `{id}` mà?

<details>
<summary><b>Xem đáp án</b></summary>

```console
$ curl -s localhost:8080/api/books/latest
latest books
$ curl -s localhost:8080/api/books/7
book 7
```

Địa chỉ **cụ thể hơn** luôn thắng địa chỉ có chỗ trống, không phụ thuộc thứ tự viết trong class.

</details>

### 11.2. Mã nào?

Với `BookController` hoàn chỉnh ở mục 7, gửi `PUT /api/books/2` kèm body `{"id":3,"title":"Tắt đèn","price":40000}`. Cuốn nào bị sửa?

<details>
<summary><b>Xem đáp án</b></summary>

```console
$ curl -s -w " -> %{http_code}\n" -X PUT localhost:8080/api/books/2 -H "Content-Type: application/json" -d '{"id":3,"title":"Tắt đèn","price":40000}'
{"id":2,"title":"Tắt đèn","price":40000} -> 200
$ curl -s localhost:8080/api/books/3
{"id":3,"title":"Số đỏ","price":62000}
```

Cuốn **số 2**. Code lấy số từ đường dẫn, bỏ qua `id` trong body. Đây là cách an toàn: đường dẫn nói sửa cuốn nào thì sửa đúng cuốn đó.

</details>

### 11.3. Vì sao 500?

```java
@GetMapping("/cheap")
public List<Book> cheap(@RequestParam(required = false) int maxPrice) { ... }
```

Gọi `GET /api/books/cheap` không kèm tham số. Chuyện gì xảy ra?

<details>
<summary><b>Xem đáp án</b></summary>

Lỗi **500**. `required = false` nói "không có cũng được", nên Spring định đưa vào `null`, mà `int` không chứa được `null`. Đổi thành `Integer`, hoặc cho `defaultValue`.

</details>

---

## 12. Lỗi thường gặp

| # | Lỗi | Nguyên nhân / Cách đúng |
| :---: | :--- | :--- |
| 1 | 404 dù địa chỉ trông đúng | Quên `@RestController`, controller nằm ngoài package của `DemoApplication`, hoặc chưa khởi động lại |
| 2 | Trả về lỗi thay vì chữ, log nói về `view` hay `template` | Dùng `@Controller` thay vì `@RestController` |
| 3 | 415 khi gửi POST | Quên `Content-Type: application/json` |
| 4 | Object nhận được toàn `null` | Quên `@RequestBody`, hoặc tên khóa JSON không khớp tên thuộc tính |
| 5 | JSON trả về là `{}` hoặc báo lỗi không đổi được | Class thiếu getter. Dùng `record`, hoặc thêm getter |
| 6 | `Ambiguous mapping` lúc khởi động | Hai phương thức trùng cả phương thức HTTP lẫn địa chỉ |
| 7 | Tìm không thấy mà vẫn trả 200 | Trả `null` thẳng ra. Dùng `ResponseEntity.notFound()` |
| 8 | `Name for argument ... not specified` | Biên dịch thiếu tùy chọn `-parameters`. Project tạo từ start.spring.io có sẵn. Cách khác: ghi rõ `@PathVariable("id")` |
| 9 | Dùng GET để xóa hay sửa | Trình duyệt, máy tìm kiếm có thể tự gọi lại GET. Dùng DELETE, PUT |

---

## 13. Tóm tắt nhanh

> [!NOTE]
> - `@RestController` = nhận yêu cầu web và trả **dữ liệu**. `@RequestMapping` trên class là phần địa chỉ chung.
> - Mỗi phương thức HTTP một nhãn: `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`.
> - Lấy dữ liệu: **đường dẫn** dùng `@PathVariable`, **sau dấu hỏi** dùng `@RequestParam`, **trong body** dùng `@RequestBody`.
> - Muốn chọn mã trạng thái thì trả `ResponseEntity`: 200 `ok`, 201 `created`, 204 `noContent`, 404 `notFound`.
> - Không bắt buộc thì dùng kiểu cho phép `null` (`Integer`), không dùng `int`.
> - 400 xem dữ liệu gửi, 404 xem đường dẫn, 405 xem phương thức, 415 xem `Content-Type`, 500 xem log.
> - Mọi yêu cầu đi qua **`DispatcherServlet`**.

**Trả lời phỏng vấn trong 30 giây:** *"Yêu cầu tới Tomcat, rồi vào DispatcherServlet. Nó hỏi HandlerMapping để biết phương thức nào trong controller nhận địa chỉ này. Sau đó Spring chuẩn bị tham số: PathVariable lấy từ đường dẫn, RequestParam lấy từ chuỗi truy vấn, còn RequestBody thì nhờ HttpMessageConverter, cụ thể là Jackson, đổi JSON thành object. Gọi phương thức xong, kết quả lại được Jackson đổi thành JSON. Nếu cần tự đặt mã trạng thái và header, em trả về ResponseEntity."*

---

## 14. Bài tập thực hành

> [!TIP]
> **Cách luyện:** làm trong project `demo`, mỗi bài một controller riêng. Viết xong, thử cả trường hợp **đúng** lẫn trường hợp **sai**.

### 14.1. Dễ: Đổi tiền

Viết `GET /api/exchange?usd=10` trả về `{"usd":10,"vnd":260000}`, với tỷ giá cố định 26.000. Không gửi `usd` thì coi như là 1.

<details>
<summary><b>Gợi ý</b></summary>

Trả về một `record` có hai thuộc tính. Dùng `defaultValue`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class ExchangeController {
    private static final long RATE = 26_000;

    record Exchange(long usd, long vnd) {}

    @GetMapping("/api/exchange")
    public Exchange exchange(@RequestParam(defaultValue = "1") long usd) {
        return new Exchange(usd, usd * RATE);
    }
}
```

```console
$ curl -s "localhost:8080/api/exchange?usd=10"
{"usd":10,"vnd":260000}
$ curl -s localhost:8080/api/exchange
{"usd":1,"vnd":26000}
$ curl -s -o /dev/null -w "%{http_code}\n" "localhost:8080/api/exchange?usd=ten"
400
```

Gửi chữ `ten` thì tự nhận 400, bạn không phải kiểm tra.

</details>

### 14.2. Vừa: Sổ ghi việc

Viết API cho danh sách việc cần làm, mỗi việc có `id`, `text`, `done`:

- `GET /api/todos`, kèm bộ lọc tùy chọn `?done=true`
- `POST /api/todos` với body `{"text":"Học Spring"}`, việc mới luôn có `done` là `false`, trả 201
- `PATCH /api/todos/{id}/done` đánh dấu đã xong, trả 200, không có thì 404

<details>
<summary><b>Gợi ý</b></summary>

Body lúc tạo chỉ có `text`, nên tạo riêng một `record NewTodo(String text)` để nhận. Bộ lọc là `Boolean`, không phải `boolean`. `Map.computeIfPresent` vừa kiểm tra có tồn tại, vừa thay giá trị.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo;

import java.net.URI;
import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentSkipListMap;
import java.util.concurrent.atomic.AtomicInteger;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/todos")
public class TodoController {

    record Todo(int id, String text, boolean done) {}
    record NewTodo(String text) {}

    private final Map<Integer, Todo> todos = new ConcurrentSkipListMap<>();
    private final AtomicInteger nextId = new AtomicInteger(1);

    @GetMapping
    public List<Todo> list(@RequestParam(required = false) Boolean done) {
        return todos.values().stream()
                .filter(t -> done == null || t.done() == done)
                .toList();
    }

    @PostMapping
    public ResponseEntity<Todo> create(@RequestBody NewTodo body) {
        Todo todo = new Todo(nextId.getAndIncrement(), body.text(), false);
        todos.put(todo.id(), todo);
        return ResponseEntity.created(URI.create("/api/todos/" + todo.id())).body(todo);
    }

    @PatchMapping("/{id}/done")
    public ResponseEntity<Todo> markDone(@PathVariable int id) {
        Todo todo = todos.computeIfPresent(id, (key, old) -> new Todo(key, old.text(), true));
        return todo == null ? ResponseEntity.notFound().build() : ResponseEntity.ok(todo);
    }
}
```

```console
$ curl -s -w " -> %{http_code}\n" -X POST localhost:8080/api/todos -H "Content-Type: application/json" -d '{"text":"Học Spring"}'
{"id":1,"text":"Học Spring","done":false} -> 201
$ curl -s -w " -> %{http_code}\n" -X POST localhost:8080/api/todos -H "Content-Type: application/json" -d '{"text":"Đi chợ"}'
{"id":2,"text":"Đi chợ","done":false} -> 201
$ curl -s -w " -> %{http_code}\n" -X PATCH localhost:8080/api/todos/1/done
{"id":1,"text":"Học Spring","done":true} -> 200
$ curl -s -w " -> %{http_code}\n" "localhost:8080/api/todos?done=false"
[{"id":2,"text":"Đi chợ","done":false}] -> 200
$ curl -s -w " -> %{http_code}\n" -X PATCH localhost:8080/api/todos/99/done
 -> 404
```

Tách `NewTodo` ra còn có lợi: client có gửi kèm `"done":true` hay `"id":100` cũng bị bỏ qua, vì `NewTodo` không có chỗ chứa.

</details>

### 14.3. Khó: Sắp xếp danh sách

Thêm vào `GET /api/books` tham số `sort`: `sort=price` là giá tăng dần, `sort=-price` là giá giảm dần, `sort=title` theo tên. Giá trị lạ như `sort=color` phải trả **400** kèm lời nhắn cho biết những giá trị hợp lệ.

<details>
<summary><b>Gợi ý</b></summary>

Tạo sẵn một `Map<String, Comparator<Book>>`. Tra không thấy thì là giá trị lạ. Vì lúc thì trả danh sách, lúc thì trả lời nhắn, kiểu trả về là `ResponseEntity<?>`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo;

import java.util.Comparator;
import java.util.List;
import java.util.Map;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/sorted-books")
public class SortedBookController {

    private static final Comparator<Book> BY_PRICE = Comparator.comparingInt(Book::price);
    private static final Map<String, Comparator<Book>> SORTS = Map.of(
            "price", BY_PRICE,
            "-price", BY_PRICE.reversed(),
            "title", Comparator.comparing(Book::title));

    private final List<Book> books = List.of(
            new Book(1, "Dế Mèn phiêu lưu ký", 45000),
            new Book(2, "Tắt đèn", 38000),
            new Book(3, "Số đỏ", 62000));

    @GetMapping
    public ResponseEntity<?> list(@RequestParam(defaultValue = "title") String sort) {
        Comparator<Book> order = SORTS.get(sort);
        if (order == null) {
            return ResponseEntity.badRequest()
                    .body(Map.of("message", "sort must be one of: price, -price, title"));
        }
        return ResponseEntity.ok(books.stream().sorted(order).toList());
    }
}
```

```console
$ curl -s "localhost:8080/api/sorted-books?sort=-price"
[{"id":3,"title":"Số đỏ","price":62000},{"id":1,"title":"Dế Mèn phiêu lưu ký","price":45000},{"id":2,"title":"Tắt đèn","price":38000}]
$ curl -s -w " -> %{http_code}\n" "localhost:8080/api/sorted-books?sort=color"
{"message":"sort must be one of: price, -price, title"} -> 400
```

Chỉ nhận những giá trị nằm trong danh sách cho phép là thói quen tốt. Khi lên database, đưa thẳng chữ của client vào câu `ORDER BY` là mở cửa cho SQL injection.

</details>

---

## 15. Câu hỏi ôn tập

### Controller

<details>
<summary><b>Câu 1:</b> Controller làm nhiệm vụ gì?</summary>

Nhận yêu cầu web, lấy dữ liệu gửi lên, gọi phần xử lý và trả kết quả kèm mã trạng thái.

</details>

<details>
<summary><b>Câu 2:</b> <code>@RestController</code> khác <code>@Controller</code> thế nào?</summary>

`@RestController` = `@Controller` + `@ResponseBody`: giá trị trả về là nội dung. Với `@Controller`, chuỗi trả về được hiểu là tên trang HTML.

</details>

<details>
<summary><b>Câu 3:</b> <code>@RequestMapping("/api/books")</code> đặt trên class để làm gì?</summary>

Làm phần đầu chung cho mọi địa chỉ trong class. `@GetMapping("/{id}")` bên trong sẽ thành `/api/books/{id}`. Đổi phần chung chỉ phải sửa một dòng.

</details>

<details>
<summary><b>Câu 4:</b> Năm nhãn ứng với năm phương thức HTTP là gì?</summary>

`@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, `@DeleteMapping`.

</details>

<details>
<summary><b>Câu 5:</b> Hai phương thức cùng <code>@GetMapping</code> và cùng địa chỉ thì sao?</summary>

Ứng dụng không khởi động được, báo `Ambiguous mapping`. Lời báo ghi rõ tên hai phương thức bị trùng. Cùng địa chỉ mà khác phương thức HTTP, ví dụ GET và POST, thì không sao.

</details>

<details>
<summary><b>Câu 6:</b> Có cả <code>/{id}</code> và <code>/latest</code>, gọi <code>/latest</code> thì vào đâu?</summary>

Vào `/latest`, vì địa chỉ cụ thể hơn được ưu tiên. Thứ tự viết trong file không quan trọng.

</details>

### Lấy dữ liệu gửi lên

<details>
<summary><b>Câu 7:</b> <code>@PathVariable</code> lấy dữ liệu ở đâu?</summary>

Trên đường dẫn, ở chỗ trống như `{id}`. Tên tham số phải giống tên trong ngoặc nhọn, khác tên thì ghi rõ `@PathVariable("id") int bookId`.

</details>

<details>
<summary><b>Câu 8:</b> <code>@RequestParam</code> lấy dữ liệu ở đâu?</summary>

Ở phần sau dấu `?` trên địa chỉ. Spring tự đổi sang đúng kiểu của tham số. Đổi không được, ví dụ `maxPrice=abc`, thì trả 400.

</details>

<details>
<summary><b>Câu 9:</b> <code>@RequestBody</code> làm gì?</summary>

Đọc nội dung chính của yêu cầu, thường là JSON, rồi đổi thành object Java.

</details>

<details>
<summary><b>Câu 10:</b> Khi nào dùng đường dẫn, khi nào dùng tham số?</summary>

Chỉ đích danh một thứ thì dùng đường dẫn. Lọc, tìm, sắp xếp thì dùng tham số.

</details>

<details>
<summary><b>Câu 11:</b> <code>@RequestParam</code> mặc định có bắt buộc không?</summary>

Có. Thiếu là lỗi 400. Muốn tùy chọn thì dùng `defaultValue` hoặc `required = false`.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao <code>required = false</code> nên đi với <code>Integer</code> thay vì <code>int</code>?</summary>

Không có giá trị thì nhận `null`, mà `int` không chứa được `null` nên lỗi 500.

</details>

<details>
<summary><b>Câu 13:</b> JSON gửi thừa một khóa lạ thì sao?</summary>

Mặc định Spring Boot bỏ qua, không báo lỗi. Tiện khi client mới hơn server. Mặt trái là gõ sai tên khóa cũng không ai báo, trường đó chỉ lặng lẽ bị trống.

</details>

<details>
<summary><b>Câu 14:</b> JSON thiếu một thuộc tính kiểu <code>int</code> thì sao?</summary>

Spring Boot 4 (Jackson 3) trả 400. Spring Boot 3 trở về trước cho bằng 0.

</details>

<details>
<summary><b>Câu 15:</b> Ai đổi JSON thành object?</summary>

Jackson, thông qua `HttpMessageConverter`. Chiều ngược lại, từ object ra JSON, cũng là nó. Dựa vào header `Content-Type` và `Accept` để biết phải dùng loại nào.

</details>

### Trả lời

<details>
<summary><b>Câu 16:</b> <code>ResponseEntity</code> gồm những gì?</summary>

Mã trạng thái, header và nội dung. Ví dụ `ResponseEntity.status(201).header("X-Id", "7").body(book)`. Có sẵn các cách viết ngắn như `ok(...)`, `notFound()`, `noContent()`.

</details>

<details>
<summary><b>Câu 17:</b> Tạo mới thành công nên trả mã nào, kèm header gì?</summary>

201 Created, kèm header `Location` chỉ tới thứ vừa tạo. Viết gọn: `ResponseEntity.created(URI.create("/api/books/" + id)).body(book)`.

</details>

<details>
<summary><b>Câu 18:</b> Xóa thành công thường trả mã nào?</summary>

204 No Content, không có nội dung. Viết là `ResponseEntity.noContent().build()`. Xóa thứ không tồn tại thì tùy quy ước: 404 hoặc cũng 204.

</details>

<details>
<summary><b>Câu 19:</b> Phương thức trả về <code>null</code> khi không tìm thấy thì client nhận mã gì?</summary>

200 với nội dung rỗng, dễ gây hiểu nhầm. Nên trả 404. Frontend tưởng là thành công rồi đọc dữ liệu rỗng và hỏng ở một chỗ khác.

</details>

<details>
<summary><b>Câu 20:</b> Khi nào chỉ cần <code>return book;</code> mà không cần <code>ResponseEntity</code>?</summary>

Khi luôn trả 200 và không cần chỉnh header. Code ngắn hơn và nhìn kiểu trả về là biết ngay nội dung.

</details>

<details>
<summary><b>Câu 21:</b> Khi sửa bằng PUT, nên lấy <code>id</code> từ đường dẫn hay từ body?</summary>

Từ đường dẫn, để sửa đúng thứ mà địa chỉ chỉ tới. Hai số khác nhau thì nên trả 400, hoặc đơn giản là không cho body chứa `id`.

</details>

### Lỗi và bên trong

<details>
<summary><b>Câu 22:</b> Gọi <code>/api/books/abc</code> trong khi <code>id</code> là <code>int</code> thì nhận mã gì?</summary>

400 Bad Request, và phương thức không được gọi. Spring đổi `abc` sang số không được nên dừng lại trước. Đây là lỗi của người gửi nên là 4xx, không phải 500.

</details>

<details>
<summary><b>Câu 23:</b> Mã 415 thường do đâu?</summary>

Quên header `Content-Type: application/json`. Trong Postman: chọn Body, raw, rồi chọn JSON. Để ở Text là gặp ngay lỗi này.

</details>

<details>
<summary><b>Câu 24:</b> Mã 405 nghĩa là gì?</summary>

Có địa chỉ đó nhưng không hỗ trợ phương thức đó. Ví dụ gửi POST tới địa chỉ chỉ có `@GetMapping`. Header `Allow` trong câu trả lời ghi những phương thức dùng được.

</details>

<details>
<summary><b>Câu 25:</b> Làm sao phân biệt 404 do sai đường dẫn và 404 do code tự trả?</summary>

Sai đường dẫn có JSON lỗi mặc định. Code trả `notFound().build()` thì không có nội dung.

</details>

<details>
<summary><b>Câu 26:</b> <code>DispatcherServlet</code> là gì?</summary>

Cửa vào chung của mọi yêu cầu, lo tìm phương thức phù hợp, gọi nó và gửi kết quả về.

</details>

<details>
<summary><b>Câu 27:</b> <code>HandlerMapping</code> làm gì?</summary>

Tra xem địa chỉ và phương thức HTTP này thuộc về phương thức nào trong controller.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao không dùng <code>HashMap</code> và <code>nextId++</code> trong controller?</summary>

Controller là singleton, nhiều yêu cầu chạy cùng lúc có thể ghi đè nhau hoặc trùng số.

</details>

<details>
<summary><b>Câu 29:</b> Postman gọi được mà trang web không gọi được, thường vì sao?</summary>

Vì CORS: trình duyệt chặn khi server chưa cho phép địa chỉ của trang web.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao không dùng GET để xóa dữ liệu?</summary>

GET phải an toàn. Trình duyệt hay máy tìm kiếm có thể tự gọi lại và làm mất dữ liệu.

</details>

---

| [« Bài 3: IoC, DI và Bean](./03-ioc-and-di.md) | [Về đầu trang](#bài-4-viết-rest-api-đầu-tiên-rest-controller) | [Bài 5: Chia ba lớp »](./05-layered-architecture.md) |
| :--- | :---: | ---: |
