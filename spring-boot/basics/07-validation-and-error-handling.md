# Bài 7: Kiểm tra dữ liệu và xử lý lỗi (Validation and Error Handling)

> **Spring Boot · Căn bản · Bài 7/15**
>
> Client có thể gửi lên **bất cứ thứ gì**: tên rỗng, giá âm, email không có `@`. Bài này dạy cách chặn từ cửa chỉ bằng vài cái nhãn, và cách trả lỗi **rõ ràng, thống nhất** để người dùng API biết ngay phải sửa gì.

**Sau bài này bạn sẽ nắm được:**

- [x] Kiểm tra dữ liệu gửi lên bằng `@Valid` và các nhãn có sẵn
- [x] Trả về lỗi chỉ rõ **trường nào** sai, sai **vì sao**
- [x] Gom toàn bộ việc xử lý lỗi vào **một** class
- [x] Tự viết một nhãn kiểm tra của riêng mình
- [x] Biết luật nào đặt ở DTO, luật nào ở service, luật nào ở database

**Bản đồ bài học:**

```mermaid
mindmap
  root((Validation và lỗi))
    Kiểm tra
      NotBlank
      Positive
      Valid
      Nhãn tự viết
    Xử lý lỗi
      RestControllerAdvice
      ExceptionHandler
      ProblemDetail
    Ba lớp chắn
      DTO xem hình dạng
      Service xem luật
      Database chặn cuối
    An toàn
      Không lộ stack trace
      Ghi log đầy đủ
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đóng vai kẻ phá phách: trước khi viết nhãn, hãy liệt kê mười cách gửi dữ liệu sai cho API của mình.
> 2. Khi dạy, đưa ra hai câu trả lời: "Bad Request" và "price phải lớn hơn 0". Hỏi cả lớp muốn nhận câu nào lúc 2 giờ sáng.
> 3. Sau mỗi bước, gọi lại **cùng một** yêu cầu sai để thấy câu trả lời tốt dần lên.

> [!NOTE]
> **Kiến thức cần có trước:** controller ([bài 4](./04-rest-controller.md)), ba lớp và DTO ([bài 5](./05-layered-architecture.md)).
>
> **Về kết quả trong bài:** chạy thật với đúng code trong bài, trên Spring MVC 4.3 và Hibernate Validator 5 như các bài trước. `ProblemDetail` chỉ có từ Spring 6, nên ở đây là bản mô phỏng theo tài liệu. Thứ tự các trường trong JSON trên máy bạn có thể khác.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Tự kiểm tra bằng if thì sao?](#1-tự-kiểm-tra-bằng-if-thì-sao)
2. [Nhãn kiểm tra đầu tiên](#2-nhãn-kiểm-tra-đầu-tiên)
3. [Chọn nhãn nào?](#3-chọn-nhãn-nào)
4. [Nói rõ sai chỗ nào](#4-nói-rõ-sai-chỗ-nào)
5. [Lỗi nghiệp vụ cũng về một chỗ](#5-lỗi-nghiệp-vụ-cũng-về-một-chỗ)
6. [Những lỗi còn lại](#6-những-lỗi-còn-lại)
7. [Dữ liệu lồng nhau và danh sách](#7-dữ-liệu-lồng-nhau-và-danh-sách)
8. [Ba lớp chắn](#8-ba-lớp-chắn)
9. [Tự viết một nhãn](#9-tự-viết-một-nhãn)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bưu cục gần nhà An nhận mọi bưu kiện không cần nhìn. Thư không ghi địa chỉ cũng nhận, hộp rách cũng nhận. Đến lúc đi giao mới phát hiện, thư nằm lại kho, khách gọi hỏi thì nhân viên chỉ đáp: "**Có lỗi.**" Lỗi gì? "Không biết, chị gửi lại đi."

Bưu cục mới mở đối diện thì khác. Ngay ở quầy có một bạn kiểm tra: "Chị ơi, **thiếu số điện thoại người nhận**, và **mã bưu chính phải đủ 6 số**." Khách sửa liền tại chỗ, hai phút là xong.

![Bưu cục cũ nhận mọi thứ rồi báo có lỗi, bưu cục mới kiểm tra ngay ở quầy và chỉ rõ chỗ sai](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/07-story.png)

Bạn kiểm tra ở quầy là **validation**. Câu trả lời chỉ rõ chỗ sai là **xử lý lỗi tử tế**.

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Validation** | Kiểm tra dữ liệu có hợp lệ không trước khi dùng | Kiểm tra bưu kiện ở quầy |
| **Constraint** | Một điều kiện, viết bằng nhãn | "Mã bưu chính phải đủ 6 số" |
| **`@Valid`** | Lệnh "kiểm tra cái này đi" | Bấm chuông gọi người kiểm tra |
| **`@RestControllerAdvice`** | Class xử lý lỗi chung cho mọi controller | Bàn giải quyết khiếu nại |
| **ProblemDetail** | Mẫu chuẩn để mô tả một lỗi bằng JSON | Mẫu phiếu báo lỗi thống nhất |
| **Stack trace** | Danh sách các dòng code dẫn tới lỗi | Nhật ký nội bộ, không đưa cho khách |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4 | Kiểm tra được dữ liệu và trả lỗi rõ từng trường |
| **Lần hai** | 5, 6, 7, 8 | Gom mọi loại lỗi về một chỗ, kiểm tra danh sách, chia đúng tầng |
| **Khi ôn phỏng vấn** | 9 | Tự viết nhãn kiểm tra và giải thích cách nó chạy |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Tự kiểm tra bằng if thì sao?

```java
if (request.title() == null || request.title().isBlank()) {
    throw new InvalidBookException("title is required");
}
if (request.title().length() > 200) {
    throw new InvalidBookException("title is too long");
}
if (request.price() <= 0) {
    throw new InvalidBookException("price must be positive");
}
// ... còn 5 trường nữa
```

Chạy được, nhưng có ba chỗ khó chịu:

1. **Dài và lặp lại** ở mọi loại dữ liệu: sách, đơn hàng, người dùng.
2. **Mỗi lần chỉ báo một lỗi.** Người dùng sửa xong tên, gửi lại, mới biết giá cũng sai. Sửa giá, gửi lại, lại sai số lượng.
3. **Lẫn vào nghiệp vụ.** Luật thật sự của cửa hàng chìm nghỉm giữa một rừng `if`.

---

## 2. Nhãn kiểm tra đầu tiên

**Bước 1:** thêm thư viện vào `pom.xml`:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

**Bước 2:** dán điều kiện lên DTO:

```java
package com.example.demo.book;

import jakarta.validation.constraints.*;

public record BookRequest(
        @NotBlank @Size(max = 200) String title,
        @NotNull @Positive Integer price,
        @NotNull @PositiveOrZero Integer importPrice,
        @NotNull @Min(0) @Max(10_000) Integer stock) {
}
```

**Bước 3:** thêm `@Valid` trước `@RequestBody`. **Quên chữ này thì mọi nhãn ở trên vô tác dụng:**

```java
@PostMapping
public ResponseEntity<BookResponse> create(@Valid @RequestBody BookRequest request) {
```

```console
$ curl -s -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"  ","price":-5,"importPrice":1000,"stock":5}'
{"timestamp":"2026-12-23T17:40:30.709Z","status":400,"error":"Bad Request","path":"/api/books"}
```

Dữ liệu xấu đã bị chặn, phương thức `create` **không hề chạy**. Nhưng câu trả lời chỉ nói "Bad Request", chưa hơn gì bưu cục cũ. Mục 4 sẽ chữa.

---

## 3. Chọn nhãn nào?

| Nhãn | Điều kiện | Dùng cho |
| :--- | :--- | :--- |
| `@NotNull` | Phải có | Mọi kiểu |
| `@NotEmpty` | Có, và không rỗng | Chuỗi, danh sách |
| `@NotBlank` | Có, và có ít nhất một chữ **khác dấu cách** | Chuỗi |
| `@Size(min=, max=)` | Độ dài hoặc số phần tử | Chuỗi, danh sách |
| `@Min`, `@Max` | Giới hạn dưới, trên | Số |
| `@Positive`, `@PositiveOrZero` | Lớn hơn 0, từ 0 trở lên | Số |
| `@Email` | Trông giống email | Chuỗi |
| `@Pattern(regexp=)` | Khớp biểu thức chính quy | Chuỗi |
| `@Past`, `@Future` | Ngày trong quá khứ, tương lai | Ngày giờ |

**Ba nhãn đầu hay bị nhầm.** Cùng một chuỗi, ai cho qua?

**Kết quả:**

```text
value    @NotNull   @NotEmpty  @NotBlank
null     reject     reject     reject
""       pass       reject     reject
"   "    pass       pass       reject
"An"     pass       pass       pass
```

Với chữ do người dùng nhập, gần như luôn chọn **`@NotBlank`**.

> [!WARNING]
> **`@NotNull` trên `int` là vô nghĩa**, vì `int` không bao giờ `null`. Muốn báo đúng "quên gửi giá" thì khai báo `Integer`, như `BookRequest` ở trên. Với `int`, Spring Boot 4 vẫn chặn, nhưng chặn từ lúc đọc JSON nên không báo được là thiếu trường nào.

> [!WARNING]
> **`null` được cho qua ở hầu hết các nhãn khác.** `@Positive`, `@Size`, `@Email` đều coi `null` là hợp lệ. Trường bắt buộc phải có thêm `@NotNull` hoặc `@NotBlank`.

**Muốn lời nhắn tiếng Việt?** Mỗi nhãn đều nhận `message`:

```java
@NotBlank(message = "Tên sách không được để trống") String title
```

---

## 4. Nói rõ sai chỗ nào

Khi kiểm tra thất bại, Spring ném `MethodArgumentNotValidException`. Bên trong nó có **đầy đủ** danh sách trường sai. Ta bắt lấy và tự viết câu trả lời:

```java
package com.example.demo.error;

import java.util.Map;
import java.util.TreeMap;
import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@RestControllerAdvice                                                 // áp dụng cho mọi controller
public class ApiExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)          // gặp loại lỗi này thì gọi tôi
    public ProblemDetail handleInvalid(MethodArgumentNotValidException e) {
        Map<String, String> errors = new TreeMap<>();
        e.getBindingResult().getFieldErrors()
                .forEach(f -> errors.putIfAbsent(f.getField(), f.getDefaultMessage()));

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Some fields are invalid");
        problem.setProperty("errors", errors);
        return problem;
    }
}
```

Gửi lại **đúng yêu cầu lúc nãy**:

```console
$ curl -s -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"  ","price":-5,"importPrice":1000,"stock":5}'
{"detail":"Some fields are invalid","instance":"/api/books","status":400,"title":"Bad Request","errors":{"price":"must be greater than 0","title":"must not be blank"}}
$ curl -s -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"Tắt đèn"}'
{"detail":"Some fields are invalid","instance":"/api/books","status":400,"title":"Bad Request","errors":{"importPrice":"must not be null","price":"must not be null","stock":"must not be null"}}
```

Báo **tất cả** lỗi trong một lần, chỉ rõ trường nào. Frontend chỉ việc lấy `errors.price` hiện ngay dưới ô nhập giá.

![Exception bay ra khỏi controller, ApiExceptionHandler bắt lấy và đổi thành câu trả lời JSON](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/07-advice.png)

**`ProblemDetail` là gì?** Là mẫu báo lỗi theo chuẩn quốc tế **RFC 9457**, Spring có sẵn. Các trường cố định gồm `title`, `status`, `detail`, `instance` (địa chỉ gây lỗi), cộng thêm bất cứ gì bạn đặt bằng `setProperty`. Theo chuẩn chung thì người dùng API không phải học một kiểu báo lỗi mới cho mỗi hệ thống.

---

## 5. Lỗi nghiệp vụ cũng về một chỗ

Ở bài 5, mỗi exception mang nhãn `@ResponseStatus`, tức là service **vẫn dính** một chút tới web. Giờ gỡ ra được rồi. Exception trở lại là Java thuần:

```java
package com.example.demo.error;

public class NotFoundException extends RuntimeException {
    public NotFoundException(String message) {
        super(message);
    }
}
```

```java
package com.example.demo.error;

public class ConflictException extends RuntimeException {
    public ConflictException(String message) {
        super(message);
    }
}
```

Service ném ra như bình thường:

```java
Book book = books.get(id);
if (book == null) {
    throw new NotFoundException("book " + id + " not found");
}
```

Và việc dịch sang mã HTTP nằm trọn trong `ApiExceptionHandler`:

```java
@ExceptionHandler(NotFoundException.class)
public ProblemDetail handleNotFound(NotFoundException e) {
    return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, e.getMessage());
}

@ExceptionHandler(ConflictException.class)
public ProblemDetail handleConflict(ConflictException e) {
    return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, e.getMessage());
}
```

Dùng chung hai exception này cho sách, đơn hàng, người dùng. Không cần `BookNotFoundException`, `OrderNotFoundException`, `UserNotFoundException`... trừ khi bạn thật sự muốn xử lý chúng khác nhau.

---

## 6. Những lỗi còn lại

Còn hai nhóm: client gửi sai theo kiểu khác, và **lỗi do code của bạn**. Đây là class hoàn chỉnh:

```java
package com.example.demo.error;

import java.util.Map;
import java.util.TreeMap;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.http.converter.HttpMessageNotReadableException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.method.annotation.MethodArgumentTypeMismatchException;

@RestControllerAdvice
public class ApiExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(ApiExceptionHandler.class);

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleInvalid(MethodArgumentNotValidException e) {
        Map<String, String> errors = new TreeMap<>();
        e.getBindingResult().getFieldErrors()
                .forEach(f -> errors.putIfAbsent(f.getField(), f.getDefaultMessage()));
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Some fields are invalid");
        problem.setProperty("errors", errors);
        return problem;
    }

    @ExceptionHandler(HttpMessageNotReadableException.class)              // JSON hỏng, sai kiểu
    public ProblemDetail handleBadJson(HttpMessageNotReadableException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Request body is missing or not valid JSON");
    }

    @ExceptionHandler(MethodArgumentTypeMismatchException.class)          // /api/books/abc
    public ProblemDetail handleWrongType(MethodArgumentTypeMismatchException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "'" + e.getName() + "' has a wrong format");
    }

    @ExceptionHandler(NotFoundException.class)
    public ProblemDetail handleNotFound(NotFoundException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, e.getMessage());
    }

    @ExceptionHandler(ConflictException.class)
    public ProblemDetail handleConflict(ConflictException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, e.getMessage());
    }

    @ExceptionHandler(RuntimeException.class)                             // lưới cuối cùng
    public ProblemDetail handleUnexpected(RuntimeException e) {
        log.error("Unexpected error", e);                                 // chi tiết: ghi vào log
        return ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR,
                "Something went wrong on our side");                      // với client: nói vừa đủ
    }
}
```

Thử đủ loại. Dòng cuối gọi một phương thức có lỗi chia cho 0:

```console
$ curl -s localhost:8080/api/books/99
{"detail":"book 99 not found","instance":"/api/books/99","status":404,"title":"Not Found"}
$ curl -s localhost:8080/api/books/abc
{"detail":"'id' has a wrong format","instance":"/api/books/abc","status":400,"title":"Bad Request"}
$ curl -s -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title": "A", "price": }'
{"detail":"Request body is missing or not valid JSON","instance":"/api/books","status":400,"title":"Bad Request"}
$ curl -s -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"tắt đèn","price":1,"importPrice":1,"stock":1}'
{"detail":"book already exists: tắt đèn","instance":"/api/books","status":409,"title":"Conflict"}
$ curl -s "localhost:8080/api/books/1/split?parts=0"
{"detail":"Something went wrong on our side","instance":"/api/books/1/split","status":500,"title":"Internal Server Error"}
```

Trong khi đó, log của server có đầy đủ chi tiết cho **bạn**:

**Kết quả:**

```text
00:40:39.944 ERROR --- [nio-8080-exec-6] c.e.d.e.ApiExceptionHandler    : Unexpected error
java.lang.ArithmeticException: / by zero
	at com.example.demo.book.BookService.discount(BookService.java:6)
...
```

> [!CAUTION]
> **Đừng bao giờ trả `e.getMessage()` của lỗi không lường trước cho client.** Nó có thể chứa câu SQL, tên bảng, đường dẫn trên máy chủ, là món quà cho kẻ tấn công. Client nhận một câu chung chung, còn chi tiết nằm trong log.

**Spring chọn handler nào?** Loại **gần nhất** với exception. `NotFoundException` khớp cả `NotFoundException` lẫn `RuntimeException`, nhưng loại đầu gần hơn nên thắng, không phụ thuộc thứ tự viết.

> **Lối tắt:** đặt `spring.mvc.problemdetails.enabled=true` thì các lỗi có sẵn của Spring (405, 415, 404 sai đường dẫn...) cũng tự trả theo mẫu `ProblemDetail`, đồng bộ với những gì bạn viết.

---

## 7. Dữ liệu lồng nhau và danh sách

Đơn hàng có địa chỉ và nhiều món. Muốn kiểm tra cả **bên trong**, phải thêm `@Valid` lên từng chỗ lồng:

```java
package com.example.demo;

import jakarta.validation.Valid;
import jakarta.validation.constraints.*;
import java.util.List;
import org.springframework.web.bind.annotation.*;

@RestController
public class OrderController {

    record Address(@NotBlank String street, @Pattern(regexp = "\\d{6}") String zipCode) {}

    record Item(@NotNull Integer bookId, @Min(1) @Max(99) int quantity) {}

    record OrderRequest(@NotNull @Valid Address address,                       // kiểm tra bên trong địa chỉ
                        @NotEmpty @Size(max = 20) @Valid List<Item> items) {}  // kiểm tra từng món

    @PostMapping("/api/orders")
    public String create(@Valid @RequestBody OrderRequest request) {
        return "OK, " + request.items().size() + " item(s)";
    }
}
```

```console
$ curl -s -X POST localhost:8080/api/orders -H "Content-Type: application/json" -d '{"address":{"street":"12 Lê Lợi","zipCode":"70"},"items":[{"bookId":1,"quantity":2},{"quantity":0}]}'
{"detail":"Some fields are invalid","instance":"/api/orders","status":400,"title":"Bad Request","errors":{"address.zipCode":"must match \"\\d{6}\"","items[1].bookId":"must not be null","items[1].quantity":"must be greater than or equal to 1"}}
```

`items[1]` là món **thứ hai** (đếm từ 0): thiếu mã sách và sai số lượng. Quên `@Valid` trên `items` thì cả danh sách lọt qua mà không ai xem.

**Kiểm tra tham số trên địa chỉ** cũng dùng những nhãn này, đặt thẳng vào tham số:

```java
@GetMapping
public List<BookResponse> list(@RequestParam(defaultValue = "10") @Min(1) @Max(50) int size) { ... }
```

Từ Spring Boot 3.2 trở đi, sai là tự nhận 400 (loại exception ở đây là `HandlerMethodValidationException`).

---

## 8. Ba lớp chắn

"Giá phải lớn hơn 0", "không được trùng tên", "khách hết hạn mức". Ba luật này nên đặt ở đâu?

![Ba lớp chắn: DTO kiểm tra hình dạng, service kiểm tra luật cần tra cứu, database chặn lần cuối](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/07-three-gates.png)

| Lớp | Kiểm tra gì | Ví dụ | Lỗi |
| :--- | :--- | :--- | :---: |
| **DTO** (nhãn) | Chỉ nhìn vào dữ liệu gửi lên là biết | Giá dương, email đúng dạng | 400 |
| **Service** (code) | Phải **tra cứu** hoặc so sánh mới biết | Trùng tên, hết hàng, giá bán thấp hơn giá nhập | 409, 400 |
| **Database** (ràng buộc) | Chặn lần cuối, kể cả khi hai yêu cầu tới cùng lúc | `UNIQUE`, `NOT NULL`, khóa ngoại | 409 |

**Đã kiểm tra trùng ở service rồi, sao còn cần `UNIQUE` ở database?** Vì hai người cùng thêm "Tắt đèn" trong cùng một phần nghìn giây: cả hai cùng hỏi "có chưa?", cùng nghe "chưa", rồi cùng thêm. Chỉ database mới chặn được chuyện này. Khi đó Spring ném `DataIntegrityViolationException`, và bạn thêm một handler:

```java
@ExceptionHandler(DataIntegrityViolationException.class)
public ProblemDetail handleDuplicate(DataIntegrityViolationException e) {
    log.warn("Constraint violated: {}", e.getMostSpecificCause().getMessage());
    return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, "Data conflicts with existing records");
}
```

> **Frontend đã kiểm tra rồi thì backend có cần nữa không?** **Luôn cần.** Ai cũng có thể bỏ qua trang web và gọi thẳng API bằng Postman. Kiểm tra ở frontend là cho **tiện**, kiểm tra ở backend là cho **an toàn**.

---

## 9. Tự viết một nhãn

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Số điện thoại Việt Nam dùng ở năm chỗ, chép `@Pattern(regexp = "...")` năm lần thì mệt và dễ lệch. Hãy tạo nhãn `@VnPhone`. Cần **hai** mảnh:

**Mảnh 1: khai báo cái nhãn.** Ba dòng `message`, `groups`, `payload` là bắt buộc theo quy định, cứ chép nguyên:

```java
package com.example.demo;

import jakarta.validation.Constraint;
import jakarta.validation.Payload;
import java.lang.annotation.*;

@Constraint(validatedBy = VnPhoneValidator.class)          // ai sẽ kiểm tra
@Target({ElementType.FIELD, ElementType.PARAMETER})        // dán được ở đâu
@Retention(RetentionPolicy.RUNTIME)                        // giữ lại tới lúc chạy
public @interface VnPhone {
    String message() default "must be a Vietnamese mobile number";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

**Mảnh 2: người kiểm tra.**

```java
package com.example.demo;

import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;

public class VnPhoneValidator implements ConstraintValidator<VnPhone, String> {

    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        if (value == null) {
            return true;                                   // để @NotNull lo chuyện thiếu
        }
        return value.replace(" ", "").matches("(0|\\+84)[35789]\\d{8}");
    }
}
```

Dùng như nhãn có sẵn: `record Contact(@VnPhone String phone) {}`

```console
$ curl -s -X POST localhost:8080/api/contacts -H "Content-Type: application/json" -d '{"phone":"+84 912 345 678"}'
OK
$ curl -s -X POST localhost:8080/api/contacts -H "Content-Type: application/json" -d '{"phone":"0212345678"}'
{"detail":"Some fields are invalid","instance":"/api/contacts","status":400,"title":"Bad Request","errors":{"phone":"must be a Vietnamese mobile number"}}
```

**Điều kiện dính tới hai trường** (giá bán không thấp hơn giá nhập) thì sao? Dán nhãn lên **class** thay vì lên trường, validator nhận cả object. Nhưng nếu chỉ dùng một nơi, viết một câu `if` trong service vẫn dễ đọc hơn.

---

## 10. Đoán kết quả

### 10.1. Có bị chặn không?

`BookRequest` có đủ nhãn, controller viết `create(@RequestBody BookRequest request)`. Gửi giá âm. Chuyện gì xảy ra?

<details>
<summary><b>Xem đáp án</b></summary>

**Không bị chặn.** Thiếu `@Valid`, các nhãn chỉ là chữ trang trí. Đây là lỗi hay gặp nhất, và không có cảnh báo nào.

</details>

### 10.2. Mã nào?

`record Signup(@Email String email) {}`, có `@Valid`. Gửi `{}`.

<details>
<summary><b>Xem đáp án</b></summary>

**200**, thành công với `email = null`. `@Email` cho `null` đi qua. Phải viết `@NotBlank @Email String email`.

</details>

### 10.3. Handler nào chạy?

`ApiExceptionHandler` có handler cho `RuntimeException` và cho `NotFoundException`. Service ném `class BookGoneException extends NotFoundException`. Mã trả về?

<details>
<summary><b>Xem đáp án</b></summary>

**404.** Không có handler riêng cho `BookGoneException`, Spring chọn lớp cha gần nhất: `NotFoundException`, gần hơn `RuntimeException`.

</details>

---

## 11. Lỗi thường gặp

| # | Lỗi | Nguyên nhân / Cách đúng |
| :---: | :--- | :--- |
| 1 | Nhãn không có tác dụng | Quên `@Valid`, hoặc chưa thêm `spring-boot-starter-validation` |
| 2 | Object lồng bên trong không được kiểm tra | Thêm `@Valid` lên thuộc tính đó |
| 3 | `@NotNull int price` không bắt được thiếu giá | Dùng `Integer` |
| 4 | `No validator could be found for constraint` | Dán sai kiểu, ví dụ `@NotBlank` lên số |
| 5 | Đặt nhãn lên entity rồi nghĩ là xong | Đặt ở **DTO**, nơi dữ liệu đi vào |
| 6 | `try/catch` trong từng controller | Để exception bay ra, xử lý chung ở `@RestControllerAdvice` |
| 7 | Trả stack trace hoặc `e.getMessage()` của lỗi lạ | Ghi log, trả câu chung chung |
| 8 | Bắt lỗi rồi không ghi log | Lỗi 500 mà không có log thì không ai tìm ra |
| 9 | Handler `Exception.class` nuốt luôn lỗi phân quyền | Lỗi 403 thành 500. Xem [bài 10](./10-security-and-jwt.md) |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - Nhãn trên **DTO** cộng `@Valid` ở controller là chặn được dữ liệu xấu trước khi vào code của bạn.
> - Chữ thì `@NotBlank`. Số bắt buộc thì `Integer` cộng `@NotNull`. Lồng nhau thì thêm `@Valid`.
> - Hầu hết các nhãn **cho `null` đi qua**.
> - `@RestControllerAdvice` cộng `@ExceptionHandler`: một chỗ duy nhất đổi exception thành câu trả lời.
> - Trả lỗi theo mẫu **`ProblemDetail`**, chỉ rõ trường nào sai.
> - Lỗi lường trước: nói rõ. Lỗi không lường trước: ghi log chi tiết, trả câu chung chung.
> - Ba lớp chắn: DTO xem **hình dạng**, service xem **luật**, database **chặn cuối**.

**Trả lời phỏng vấn trong 30 giây:** *"Em kiểm tra dữ liệu vào bằng Bean Validation: dán các nhãn như NotBlank, Positive lên DTO và thêm @Valid ở controller. Sai thì Spring ném MethodArgumentNotValidException. Em xử lý lỗi tập trung bằng @RestControllerAdvice, mỗi loại exception ứng với một mã, trả về theo chuẩn ProblemDetail kèm danh sách trường sai. Luật cần tra cứu như trùng tên thì để ở service, và database vẫn có ràng buộc unique để chặn trường hợp hai yêu cầu tới cùng lúc. Với lỗi không lường trước, em ghi log đầy đủ nhưng chỉ trả về thông báo chung để không lộ thông tin nội bộ."*

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** viết ra giấy ít nhất năm yêu cầu sai trước khi code. Xong thì gửi từng cái và so với dự đoán.

### 13.1. Dễ: Đăng ký thành viên

Viết DTO `SignupRequest` gồm: `username` (3 đến 20 ký tự, chỉ chữ thường và số), `email` (đúng dạng), `age` (từ 16 tới 120), `password` (ít nhất 8 ký tự). Tất cả đều bắt buộc.

<details>
<summary><b>Gợi ý</b></summary>

`username` dùng `@Pattern(regexp = "[a-z0-9]{3,20}")`, gói cả độ dài lẫn ký tự. Trường nào cần thêm `@NotNull` hoặc `@NotBlank`?

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo;

import jakarta.validation.Valid;
import jakarta.validation.constraints.*;
import org.springframework.web.bind.annotation.*;

@RestController
public class SignupController {

    record SignupRequest(
            @NotNull @Pattern(regexp = "[a-z0-9]{3,20}", message = "must be 3-20 lowercase letters or digits")
            String username,
            @NotBlank @Email String email,
            @NotNull @Min(16) @Max(120) Integer age,
            @NotBlank @Size(min = 8, max = 72) String password) {}

    @PostMapping("/api/signup")
    public String signup(@Valid @RequestBody SignupRequest request) {
        return "Welcome " + request.username();
    }
}
```

```console
$ curl -s -X POST localhost:8080/api/signup -H "Content-Type: application/json" -d '{"username":"An Nguyen","email":"an.example.com","age":10,"password":"123"}'
{"detail":"Some fields are invalid","instance":"/api/signup","status":400,"title":"Bad Request","errors":{"age":"must be greater than or equal to 16","email":"must be a well-formed email address","password":"size must be between 8 and 72","username":"must be 3-20 lowercase letters or digits"}}
$ curl -s -X POST localhost:8080/api/signup -H "Content-Type: application/json" -d '{"username":"an01","email":"an@example.com","age":20,"password":"mat-khau-dai"}'
Welcome an01
```

(Mật khẩu giới hạn 72 vì thuật toán BCrypt ở bài 10 chỉ dùng 72 byte đầu.)

</details>

### 13.2. Vừa: Lỗi theo mã

Frontend cần một **mã lỗi cố định** để dịch sang nhiều ngôn ngữ, thay vì đọc câu tiếng Anh. Thêm trường `code` vào câu trả lời: `BOOK_NOT_FOUND`, `OUT_OF_STOCK`. Chỉ dùng **một** class exception.

<details>
<summary><b>Gợi ý</b></summary>

Tạo `enum ErrorCode`, mỗi giá trị mang theo một `HttpStatus`. Exception giữ một `ErrorCode`. Handler đọc ra cả hai.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo;

import org.springframework.http.HttpStatus;

public enum ErrorCode {
    BOOK_NOT_FOUND(HttpStatus.NOT_FOUND),
    OUT_OF_STOCK(HttpStatus.CONFLICT);

    final HttpStatus status;

    ErrorCode(HttpStatus status) {
        this.status = status;
    }
}
```

```java
package com.example.demo;

public class ApiException extends RuntimeException {
    final ErrorCode code;

    public ApiException(ErrorCode code, String message) {
        super(message);
        this.code = code;
    }
}
```

```java
package com.example.demo;

import org.springframework.http.ProblemDetail;
import org.springframework.web.bind.annotation.*;

@RestControllerAdvice
public class ApiErrors {

    @ExceptionHandler(ApiException.class)
    public ProblemDetail handle(ApiException e) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(e.code.status, e.getMessage());
        problem.setProperty("code", e.code);
        return problem;
    }
}
```

```console
$ curl -s localhost:8080/api/books/7
{"detail":"book 7 not found","instance":"/api/books/7","status":404,"title":"Not Found","code":"BOOK_NOT_FOUND"}
$ curl -s -X POST localhost:8080/api/books/7/sell
{"detail":"only 0 left","instance":"/api/books/7/sell","status":409,"title":"Conflict","code":"OUT_OF_STOCK"}
```

Câu chữ có thể sửa thoải mái, còn `code` là lời hứa với frontend, không được đổi tùy tiện.

</details>

### 13.3. Khó: Nhãn kiểm tra hai trường

Viết nhãn `@ValidPeriod` dán lên `record Promotion(LocalDate start, LocalDate end)`, báo lỗi khi ngày kết thúc **trước** ngày bắt đầu. Lỗi phải nằm ở trường `end`.

<details>
<summary><b>Gợi ý</b></summary>

`@Target(ElementType.TYPE)`, validator nhận cả `Promotion`. Để gắn lỗi vào đúng trường: tắt lỗi mặc định bằng `disableDefaultConstraintViolation()`, rồi dựng lỗi mới với `addPropertyNode("end")`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo;

import jakarta.validation.Constraint;
import jakarta.validation.Payload;
import java.lang.annotation.*;

@Constraint(validatedBy = ValidPeriodValidator.class)
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
public @interface ValidPeriod {
    String message() default "must not be before start";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

```java
package com.example.demo;

import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;

public class ValidPeriodValidator implements ConstraintValidator<ValidPeriod, Promotion> {

    @Override
    public boolean isValid(Promotion p, ConstraintValidatorContext context) {
        if (p == null || p.start() == null || p.end() == null || !p.end().isBefore(p.start())) {
            return true;
        }
        context.disableDefaultConstraintViolation();
        context.buildConstraintViolationWithTemplate(context.getDefaultConstraintMessageTemplate())
                .addPropertyNode("end")
                .addConstraintViolation();
        return false;
    }
}
```

```java
package com.example.demo;

import jakarta.validation.constraints.NotNull;
import java.time.LocalDate;

@ValidPeriod
public record Promotion(@NotNull LocalDate start, @NotNull LocalDate end) {
}
```

```console
$ curl -s -X POST localhost:8080/api/promotions -H "Content-Type: application/json" -d '{"start":"2026-12-20","end":"2026-12-01"}'
{"detail":"Some fields are invalid","instance":"/api/promotions","status":400,"title":"Bad Request","errors":{"end":"must not be before start"}}
$ curl -s -X POST localhost:8080/api/promotions -H "Content-Type: application/json" -d '{"start":"2026-12-20","end":"2026-12-31"}'
{"start":"2026-12-20","end":"2026-12-31"}
```

</details>

---

## 14. Câu hỏi ôn tập

### Kiểm tra dữ liệu

<details>
<summary><b>Câu 1:</b> Cần thêm starter nào để dùng <code>@NotBlank</code>, <code>@Valid</code>?</summary>

`spring-boot-starter-validation`. Quên nó thì các nhãn có thể vẫn gõ được nhưng không ai kiểm tra, hoặc không tìm thấy gói `jakarta.validation`.

</details>

<details>
<summary><b>Câu 2:</b> Quên <code>@Valid</code> trước <code>@RequestBody</code> thì sao?</summary>

Các nhãn không được kiểm tra, dữ liệu xấu đi thẳng vào code.

</details>

<details>
<summary><b>Câu 3:</b> <code>@NotNull</code>, <code>@NotEmpty</code>, <code>@NotBlank</code> khác nhau thế nào?</summary>

Lần lượt: không `null`; không `null` và không rỗng; có ít nhất một ký tự khác dấu cách.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao <code>@NotNull int price</code> vô nghĩa?</summary>

`int` không bao giờ là `null`. Phải dùng `Integer`. Client không gửi `price` thì `Integer` là `null` và bị bắt lỗi, còn `int` thì không thể biết là thiếu hay là 0.

</details>

<details>
<summary><b>Câu 5:</b> <code>@Email</code> với giá trị <code>null</code> thì kết quả là gì?</summary>

Hợp lệ. Muốn bắt buộc phải thêm `@NotBlank`. Hầu hết các nhãn đều bỏ qua `null` như vậy: `@Size`, `@Min`, `@Pattern`. Mỗi nhãn lo đúng một việc.

</details>

<details>
<summary><b>Câu 6:</b> Làm sao kiểm tra từng phần tử trong một danh sách?</summary>

Thêm `@Valid` lên thuộc tính danh sách, và đặt nhãn trong class của phần tử.

</details>

<details>
<summary><b>Câu 7:</b> Tên trường <code>items[1].quantity</code> trong lỗi nghĩa là gì?</summary>

Trường `quantity` của phần tử thứ hai trong danh sách `items`.

</details>

<details>
<summary><b>Câu 8:</b> Kiểm tra bằng nhãn có ưu điểm gì so với <code>if</code>?</summary>

Ngắn, không lẫn vào nghiệp vụ, và báo được tất cả lỗi trong một lần.

</details>

### Xử lý lỗi

<details>
<summary><b>Câu 9:</b> <code>@RestControllerAdvice</code> dùng để làm gì?</summary>

Khai báo một class xử lý chung cho mọi controller, thường là xử lý lỗi.

</details>

<details>
<summary><b>Câu 10:</b> <code>@ExceptionHandler</code> làm gì?</summary>

Đánh dấu phương thức được gọi khi có loại exception tương ứng bay ra khỏi controller.

</details>

<details>
<summary><b>Câu 11:</b> Kiểm tra <code>@RequestBody</code> thất bại thì Spring ném exception nào?</summary>

`MethodArgumentNotValidException`. Bên trong có danh sách từng trường sai: `e.getBindingResult().getFieldErrors()`.

</details>

<details>
<summary><b>Câu 12:</b> JSON gửi lên bị hỏng thì ném exception nào?</summary>

`HttpMessageNotReadableException`. Ví dụ thiếu một dấu ngoặc, hoặc gửi chữ vào trường số. Không trả nguyên văn lời nhắn của nó ra ngoài, vì có tên class bên trong.

</details>

<details>
<summary><b>Câu 13:</b> Có handler cho cả <code>RuntimeException</code> và <code>NotFoundException</code>, ném <code>NotFoundException</code> thì handler nào chạy?</summary>

Handler của `NotFoundException`, vì gần với loại exception hơn.

</details>

<details>
<summary><b>Câu 14:</b> <code>ProblemDetail</code> là gì?</summary>

Mẫu mô tả lỗi theo chuẩn RFC 9457, gồm `title`, `status`, `detail`, `instance` và các trường tự thêm.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao gỡ <code>@ResponseStatus</code> khỏi exception nghiệp vụ là tốt hơn?</summary>

Để service không dính tới HTTP, việc dịch lỗi nằm gọn ở một chỗ.

</details>

<details>
<summary><b>Câu 16:</b> <code>spring.mvc.problemdetails.enabled=true</code> làm gì?</summary>

Để các lỗi có sẵn của Spring cũng trả về theo mẫu `ProblemDetail`.

</details>

### An toàn

<details>
<summary><b>Câu 17:</b> Vì sao không trả <code>e.getMessage()</code> của lỗi không lường trước cho client?</summary>

Có thể lộ câu SQL, tên bảng, đường dẫn hoặc cấu trúc hệ thống.

</details>

<details>
<summary><b>Câu 18:</b> Với lỗi 500 cần làm hai việc gì?</summary>

Ghi log đầy đủ kèm stack trace, và trả cho client một thông báo chung.

</details>

<details>
<summary><b>Câu 19:</b> Frontend đã kiểm tra thì backend còn cần không?</summary>

Có. Ai cũng có thể gọi thẳng API, bỏ qua frontend. Kiểm tra ở frontend là để người dùng thấy lỗi nhanh. Kiểm tra ở backend là để bảo vệ dữ liệu.

</details>

<details>
<summary><b>Câu 20:</b> Mã lỗi cố định như <code>BOOK_NOT_FOUND</code> có lợi gì?</summary>

Frontend dựa vào đó để xử lý và dịch ngôn ngữ, câu chữ có thể đổi mà không hỏng.

</details>

### Ba lớp chắn

<details>
<summary><b>Câu 21:</b> Luật "giá phải dương" đặt ở đâu?</summary>

Ở DTO, vì chỉ cần nhìn dữ liệu gửi lên là biết. Luật cần tra cứu database thì mới đưa vào service.

</details>

<details>
<summary><b>Câu 22:</b> Luật "không trùng tên" đặt ở đâu?</summary>

Ở service, vì phải tra cứu, và thêm ràng buộc `UNIQUE` ở database.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao vẫn cần <code>UNIQUE</code> khi service đã kiểm tra?</summary>

Hai yêu cầu tới cùng lúc có thể cùng thấy "chưa có". Chỉ database chặn được.

</details>

<details>
<summary><b>Câu 24:</b> Vi phạm ràng buộc ở database thì Spring ném gì?</summary>

`DataIntegrityViolationException`. Bắt nó trong `@RestControllerAdvice` và trả 409, đừng để thành 500.

</details>

<details>
<summary><b>Câu 25:</b> Nên đặt nhãn kiểm tra ở DTO hay entity?</summary>

Ở DTO, nơi dữ liệu từ bên ngoài đi vào. Entity cũng có thể có nhãn, nhưng khi đó lỗi chỉ lộ ra lúc lưu, muộn hơn và khó đọc hơn.

</details>

### Nhãn tự viết

<details>
<summary><b>Câu 26:</b> Tự viết một nhãn kiểm tra cần hai mảnh nào?</summary>

Annotation có `@Constraint`, và class cài đặt `ConstraintValidator`.

</details>

<details>
<summary><b>Câu 27:</b> Ba thành phần bắt buộc trong annotation đó?</summary>

`message`, `groups`, `payload`. Thiếu một cái là ứng dụng báo lỗi khi kiểm tra. `groups` và `payload` hầu như chỉ khai báo cho đủ, để mảng rỗng.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao validator thường trả <code>true</code> khi giá trị là <code>null</code>?</summary>

Để việc bắt buộc có hay không do `@NotNull` quyết định, mỗi nhãn một việc.

</details>

<details>
<summary><b>Câu 29:</b> Kiểm tra điều kiện giữa hai trường thì dán nhãn ở đâu?</summary>

Lên class, để validator nhận được cả object. Ví dụ `@ValidDateRange` trên class có `startDate` và `endDate`. Dán lên một trường thì validator không nhìn thấy trường kia.

</details>

<details>
<summary><b>Câu 30:</b> Lỗi <code>No validator could be found for constraint</code> do đâu?</summary>

Dán nhãn lên kiểu dữ liệu nó không hỗ trợ, như `@NotBlank` lên số.

</details>

---

| [« Bài 6: Spring Data JPA và MySQL](./06-spring-data-jpa.md) | [Về đầu trang](#bài-7-kiểm-tra-dữ-liệu-và-xử-lý-lỗi-validation-and-error-handling) | [Bài 8: Cấu hình và profile »](./08-configuration-and-profiles.md) |
| :--- | :---: | ---: |
