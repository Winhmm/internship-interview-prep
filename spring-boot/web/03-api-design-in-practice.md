# Bài 3: Thiết kế API dùng được lâu dài (API Design)

> **Spring Boot · Web · Bài 3/5**
>
> Viết API chạy được thì không khó. Khó là khi có ba ứng dụng đang dùng nó, mạng chập chờn khiến request bị gửi hai lần, và bạn phải đổi cấu trúc JSON mà không làm ai hỏng. Bài này là những thứ phân biệt một API "chạy được" với một API đem ra dùng thật.

**Sau bài này bạn sẽ nắm được:**

- [x] Đặt địa chỉ, chọn mã trạng thái, viết lỗi theo một khuôn
- [x] Sửa một phần dữ liệu bằng `PATCH` cho đúng
- [x] Chạy song song hai phiên bản API với tính năng có sẵn của Spring 7
- [x] Chống tạo đơn trùng bằng `Idempotency-Key`
- [x] Dùng `ETag` để đỡ tải lại và chống ghi đè
- [x] Xử lý việc chạy lâu bằng `202 Accepted`

**Bản đồ bài học:**

```mermaid
mindmap
  root((Thiết kế API))
    Dễ đoán
      Địa chỉ
      Mã trạng thái
      Khuôn lỗi
    Sửa dữ liệu
      PUT
      PATCH
    Thay đổi
      Phiên bản
      Báo trước ngày bỏ
    Mạng chập chờn
      Idempotency Key
      ETag
      Việc chạy lâu
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Tưởng tượng bạn là người viết ứng dụng điện thoại, **chỉ được đọc JSON**, không được đọc code máy chủ. API này có đoán được không?
> 2. Khi dạy mục 5, bật chế độ máy bay giữa lúc bấm "Đặt hàng". Hỏi lớp: "Đơn đã được tạo chưa?". Không ai biết. Đó là lý do cần `Idempotency-Key`.
> 3. Mỗi mục là một câu hỏi phỏng vấn thật. Hãy tập trả lời bằng ví dụ trong bài.

> [!NOTE]
> **Kiến thức cần có trước:** [HTTP và JSON](../basics/06-http-and-rest.md), [REST controller](../basics/07-spring-mvc.md), [Xử lý lỗi](../basics/12-validation-and-error-handling.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cần `spring-boot-starter-webmvc`, `spring-boot-starter-validation`. Mục 5 và 6 cần thêm JPA và MySQL.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Dễ đoán là đẹp nhất](#1-dễ-đoán-là-đẹp-nhất)
2. [Một khuôn cho mọi lỗi](#2-một-khuôn-cho-mọi-lỗi)
3. [PATCH: sửa một phần](#3-patch-sửa-một-phần)
4. [Phiên bản API](#4-phiên-bản-api)
5. [Mạng chập chờn: Idempotency-Key](#5-mạng-chập-chờn-idempotency-key)
6. [ETag: đỡ tải lại, chống ghi đè](#6-etag-đỡ-tải-lại-chống-ghi-đè)
7. [Việc chạy lâu: 202 Accepted](#7-việc-chạy-lâu-202-accepted)
8. [Những chi tiết hay bị hỏi](#8-những-chi-tiết-hay-bị-hỏi)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Tiệm bánh cô Út nhận đặt bánh qua điện thoại.

Có hôm sóng yếu. Anh Khang gọi: "Cho em **một bánh kem**, mã phiếu của em là K-15". Cô Út ghi xong, vừa nói "Rồi nhé" thì mất sóng. Anh Khang không nghe được, không biết cô đã ghi chưa. Anh gọi lại: "Cho em một bánh kem, **mã phiếu K-15**". Cô Út nhìn sổ: "K-15 cô ghi rồi, bánh số 7 đó con". Một cái bánh, không phải hai.

Có hôm khác cô đổi bảng giá. Thay vì bán theo cái, cô bán theo ký. Khách quen gọi "hai cái" thì nhân viên mới không hiểu. Cô Út bèn giữ **cả hai bảng giá** treo cạnh nhau, dán dưới bảng cũ một dòng: "**Dùng tới hết tháng Sáu**". Ai cũng có thời gian để quen.

Bánh cưới thì phải làm ba ngày. Cô không bắt khách cầm máy đợi ba ngày. Cô đưa một **phiếu hẹn**: "Cầm phiếu này, gọi hỏi lúc nào cũng được".

![Gọi lại với cùng mã phiếu, hai bảng giá treo cạnh nhau, và phiếu hẹn cho bánh cưới](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-web/03-story.png)

Đối chiếu sang API:

- Mã phiếu K-15 là **`Idempotency-Key`**.
- Hai bảng giá là **hai phiên bản API**. Dòng "tới hết tháng Sáu" là header **`Sunset`**.
- Phiếu hẹn là **`202 Accepted`** kèm địa chỉ để hỏi thăm.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Idempotent** | Làm một lần hay nhiều lần thì kết quả như nhau | Gọi lại mã K-15 vẫn chỉ một bánh |
| **`PATCH`** | Chỉ sửa những trường được gửi | "Đổi mỗi màu kem thôi" |
| **Breaking change** | Thay đổi làm ứng dụng cũ bị hỏng | Bỏ hẳn bảng giá cũ |
| **`ETag`** | Mã đại diện cho phiên bản của dữ liệu | Số bản in ở góc thực đơn |
| **`Sunset`** | Ngày ngừng phục vụ | "Dùng tới hết tháng Sáu" |
| **`202 Accepted`** | Đã nhận việc, chưa làm xong | Phiếu hẹn |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Viết API dễ đoán, lỗi rõ ràng, sửa từng phần |
| **Lần hai** | 4, 5, 6 | Đổi API không làm hỏng ai, chống trùng, chống ghi đè |
| **Khi ôn phỏng vấn** | 7, 8 | Xử lý việc chạy lâu, trả lời câu hỏi thiết kế |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Dễ đoán là đẹp nhất

### 1.1. Địa chỉ

| Nên | Không nên | Vì sao |
| :--- | :--- | :--- |
| `GET /courses/5` | `GET /getCourse?id=5` | Động từ đã nằm ở `GET` |
| `POST /courses` | `POST /courses/create` | `POST` đã là "tạo" |
| `GET /courses/5/reviews` | `GET /reviewsOfCourse/5` | Đi từ cha tới con |
| `GET /courses?level=basic` | `GET /basic-courses` | Lọc là tham số |
| `POST /orders/9/cancellation` | `GET /cancelOrder/9` | Hành động đặc biệt: coi nó như một thứ được tạo ra |

Dùng danh từ **số nhiều**, chữ thường, nối bằng gạch ngang. Quan trọng nhất là cả dự án **giống nhau**.

### 1.2. Mã trạng thái

| Mã | Khi nào |
| :--- | :--- |
| `200`, `201`, `204` | Xong; đã tạo; xong và không có gì để trả |
| `202` | Đã nhận, đang làm |
| `400` | Dữ liệu gửi lên sai |
| `401`, `403` | Chưa đăng nhập; đăng nhập rồi nhưng không có quyền |
| `404` | Không có |
| `409` | Đụng với trạng thái hiện tại: trùng email, hết chỗ |
| `412` | Dữ liệu đã bị người khác sửa (mục 6) |
| `429` | Gọi quá nhiều |
| `500` | Lỗi của máy chủ, không phải của người gọi |

### 1.3. Danh sách luôn có giới hạn

`GET /courses` hôm nay trả 20 dòng, hai năm sau trả 200 000 dòng. Phân trang **từ ngày đầu**, và đặt mức trần: `spring.data.web.pageable.max-page-size=100`. Không có trần thì ai cũng gửi được `?size=1000000`.

---

## 2. Một khuôn cho mọi lỗi

Ứng dụng điện thoại cần hai thứ: một **mã** cho máy đọc và một **câu** cho người đọc. Spring có sẵn chuẩn **Problem Details** (RFC 9457):

```java
// BusinessException.java
package com.example.demo;

import org.springframework.http.HttpStatus;

public class BusinessException extends RuntimeException {
    private final HttpStatus status;
    private final String code;

    public BusinessException(HttpStatus status, String code, String message) {
        super(message);
        this.status = status;
        this.code = code;
    }
    public HttpStatus getStatus() { return status; }
    public String getCode() { return code; }
}
```

```java
// ApiErrors.java
package com.example.demo;

import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatusCode;
import org.springframework.http.ProblemDetail;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.context.request.WebRequest;
import org.springframework.web.servlet.mvc.method.annotation.ResponseEntityExceptionHandler;

import java.util.Map;
import java.util.TreeMap;

@RestControllerAdvice
public class ApiErrors extends ResponseEntityExceptionHandler {

    @ExceptionHandler(BusinessException.class)
    ProblemDetail business(BusinessException e) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(e.getStatus(), e.getMessage());
        problem.setProperty("code", e.getCode());                      // máy đọc cái này
        return problem;
    }

    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(MethodArgumentNotValidException e,
            HttpHeaders headers, HttpStatusCode status, WebRequest request) {
        ProblemDetail problem = e.getBody();
        problem.setProperty("code", "INVALID_INPUT");
        Map<String, String> fields = new TreeMap<>();
        e.getFieldErrors().forEach(f -> fields.putIfAbsent(f.getField(), f.getDefaultMessage()));
        problem.setProperty("fields", fields);
        return handleExceptionInternal(e, problem, headers, status, request);
    }
}
```

```java
// EnrollController.java
package com.example.demo;

import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Positive;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class EnrollController {

    record EnrollRequest(@NotBlank(message = "cần tên") String student, @Positive(message = "sai mã khóa") long courseId) { }

    @PostMapping("/enrollments")
    public String enroll(@Valid @RequestBody EnrollRequest request) {
        if (request.courseId() == 9) {
            throw new BusinessException(HttpStatus.CONFLICT, "COURSE_FULL", "Khóa học đã đủ chỗ");
        }
        return "ok";
    }
}
```

```console
$ curl -X POST localhost:8080/enrollments \
  -H 'Content-Type: application/json' \
  -d '{"student":"An","courseId":9}'
{"detail":"Khóa học đã đủ chỗ","status":409,"title":"Conflict","code":"COURSE_FULL"}
$ curl -X POST localhost:8080/enrollments \
  -H 'Content-Type: application/json' \
  -d '{"student":"","courseId":-1}'
{"detail":"Invalid request content.","status":400,"title":"Bad Request","code":"INVALID_INPUT","fields":{"courseId":"sai mã khóa","student":"cần tên"}}
```

Phía giao diện viết `if (error.code === "COURSE_FULL") showWaitingList()`. Câu chữ `detail` đổi thoải mái, `code` thì **không bao giờ đổi**. Nếu bắt giao diện so sánh câu tiếng Việt, bạn sửa một dấu phẩy là hỏng ứng dụng.

---

## 3. `PATCH`: sửa một phần

`PUT` thay toàn bộ. `PATCH` chỉ sửa phần được gửi. Khó ở chỗ có **ba** trường hợp, không phải hai:

| JSON gửi lên | Ý người gọi |
| :--- | :--- |
| `{"title": "Toán 9A"}` | Đổi tên. Ghi chú **giữ nguyên** |
| `{"note": "Học tối"}` | Đổi ghi chú |
| `{"note": null}` | **Xóa** ghi chú |

Dùng `String note` thì trường hợp một và ba đều là `null`, không phân biệt được. `Optional` gỡ được chuyện này:

```java
// CoursePatch.java
package com.example.demo;

import java.util.Optional;

public class CoursePatch {

    private Optional<String> title;                 // null: không gửi. Rỗng: gửi null
    private Optional<String> note;

    public Optional<String> getTitle() { return title; }
    public void setTitle(Optional<String> title) { this.title = title; }
    public Optional<String> getNote() { return note; }
    public void setNote(Optional<String> note) { this.note = note; }
}
```

```java
// CourseController.java
package com.example.demo;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.server.ResponseStatusException;

@RestController
public class CourseController {

    record Course(String title, String note) { }
    private Course course = new Course("Toán 9", "Học sáng");

    @PatchMapping("/courses/1")
    public Course patch(@RequestBody CoursePatch patch) {
        String title = course.title(), note = course.note();
        if (patch.getTitle() != null) {                                     // có gửi title
            title = patch.getTitle().filter(t -> !t.isBlank())
                    .orElseThrow(() -> new ResponseStatusException(HttpStatus.BAD_REQUEST, "tên không được trống"));
        }
        if (patch.getNote() != null) {
            note = patch.getNote().orElse(null);                            // gửi null thì xóa
        }
        course = new Course(title, note);
        return course;
    }
}
```

```console
$ curl -X PATCH localhost:8080/courses/1 \
  -H 'Content-Type: application/json' \
  -d '{"title":"Toán 9A"}'
{"title":"Toán 9A","note":"Học sáng"}
$ curl -X PATCH localhost:8080/courses/1 \
  -H 'Content-Type: application/json' \
  -d '{"note":"Học tối"}'
{"title":"Toán 9A","note":"Học tối"}
$ curl -X PATCH localhost:8080/courses/1 \
  -H 'Content-Type: application/json' \
  -d '{"note":null}'
{"title":"Toán 9A","note":null}
$ curl -X PATCH localhost:8080/courses/1 \
  -H 'Content-Type: application/json' \
  -d '{"title":null}'
"status":400
```

Dùng **class có setter**, đừng dùng `record` cho việc này. Setter chỉ được gọi khi JSON có trường đó, nên "không gửi" còn lại là `null`.

---

## 4. Phiên bản API

### 4.1. Thay đổi nào làm hỏng người khác?

| An toàn | Làm hỏng (breaking) |
| :--- | :--- |
| Thêm trường mới vào câu trả lời | Đổi tên, xóa trường |
| Thêm tham số **không** bắt buộc | Thêm tham số bắt buộc |
| Thêm địa chỉ mới | Đổi kiểu: `"fee": 800` thành `"fee": "800đ"` |
| | Đổi ý nghĩa của mã trạng thái |

Chỉ khi buộc phải làm việc ở cột phải thì mới cần phiên bản mới.

### 4.2. Hai phiên bản cùng chạy

Từ Spring Framework 7, chỉ cần thêm `version` vào `@GetMapping`:

```properties
# application.properties
spring.mvc.apiversion.use.header=X-API-Version
spring.mvc.apiversion.default=1
```

```java
// CourseController.java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
@RequestMapping("/courses")
public class CourseController {

    record CourseV1(long id, String name) { }
    record CourseV2(long id, String title, Fee fee) { }
    record Fee(int amount, String currency) { }

    @GetMapping(path = "/{id}", version = "1")
    public CourseV1 v1(@PathVariable long id) { return new CourseV1(id, "Toán 9"); }

    @GetMapping(path = "/{id}", version = "2")
    public CourseV2 v2(@PathVariable long id) { return new CourseV2(id, "Toán 9", new Fee(800_000, "VND")); }

    @GetMapping(version = "1+")                                      // từ phiên bản 1 trở lên đều dùng chung
    public List<String> list() { return List.of("Toán 9", "Lý 9"); }
}
```

```java
// VersionConfig.java
package com.example.demo;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.accept.ApiVersionDeprecationHandler;
import org.springframework.web.accept.StandardApiVersionDeprecationHandler;

import java.time.ZonedDateTime;

@Configuration
public class VersionConfig {

    @Bean
    ApiVersionDeprecationHandler deprecations() {
        StandardApiVersionDeprecationHandler handler = new StandardApiVersionDeprecationHandler();
        handler.configureVersion("1")
                .setDeprecationDate(ZonedDateTime.parse("2027-01-01T00:00:00Z"))
                .setSunsetDate(ZonedDateTime.parse("2027-06-30T00:00:00Z"));
        return handler;
    }
}
```

```console
$ curl localhost:8080/courses/1
{"id":1,"name":"Toán 9"}
$ curl -H "X-API-Version: 2" localhost:8080/courses/1
{"id":1,"title":"Toán 9","fee":{"amount":800000,"currency":"VND"}}
$ curl -H "X-API-Version: 2" localhost:8080/courses
["Toán 9","Lý 9"]
$ curl -s -o /dev/null -w "%{http_code}\n" -H "X-API-Version: 9" localhost:8080/courses/1
400
$ curl -si localhost:8080/courses/1
HTTP/1.1 200
Deprecation: @1798761600
Sunset: Wed, 30 Jun 2027 00:00:00 GMT
```

- Không gửi phiên bản thì dùng `default`. Phiên bản không tồn tại trả `400`.
- Phiên bản 1 tự kèm header `Deprecation` và `Sunset`, báo trước ngày bỏ.

Phiên bản có thể đặt ở nhiều chỗ. Đổi một dòng cấu hình là xong:

| Cách | Cấu hình | Request |
| :--- | :--- | :--- |
| Header | `use.header=X-API-Version` | Địa chỉ gọn, khó thử bằng trình duyệt |
| Đường dẫn | `use.path-segment=0`, địa chỉ có `/{version}/courses` | `/v2/courses/1`, dễ nhìn, phổ biến nhất |
| Tham số | `use.query-parameter=version` | `/courses/1?version=2` |

> [!TIP]
> Đừng chép cả service khi có phiên bản mới. Chỉ **controller và DTO** có hai bản. Phần nghiệp vụ phía dưới dùng chung.

---

## 5. Mạng chập chờn: `Idempotency-Key`

Khách bấm "Đặt hàng". Máy chủ tạo đơn xong, nhưng câu trả lời **rớt trên đường về**. Ứng dụng tưởng thất bại, gửi lại. Hai đơn, trừ tiền hai lần.

`GET`, `PUT`, `DELETE` gửi lại bao nhiêu lần cũng không sao. `POST` thì không. Cách làm chung của các cổng thanh toán: ứng dụng tự sinh một mã ngẫu nhiên **trước khi gửi**, gửi lại thì dùng **đúng mã đó**:

```java
// PurchaseOrder.java
package com.example.demo;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class PurchaseOrder {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String item;
    @Column(nullable = false, unique = true)             // database là người chặn cuối cùng
    private String requestKey;

    protected PurchaseOrder() { }
    public PurchaseOrder(String item, String requestKey) { this.item = item; this.requestKey = requestKey; }
    public Long getId() { return id; }
    public String getItem() { return item; }
}
```

```java
// OrderRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

public interface OrderRepository extends JpaRepository<PurchaseOrder, Long> {
    Optional<PurchaseOrder> findByRequestKey(String requestKey);
}
```

```java
// OrderService.java
package com.example.demo;

import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.stereotype.Service;

@Service
public class OrderService {

    private final OrderRepository orders;
    public OrderService(OrderRepository orders) { this.orders = orders; }

    public PurchaseOrder place(String item, String key) {
        return orders.findByRequestKey(key).orElseGet(() -> create(item, key));
    }

    private PurchaseOrder create(String item, String key) {
        try {
            return orders.save(new PurchaseOrder(item, key));
        } catch (DataIntegrityViolationException sameKey) {          // request kia nhanh hơn một chút
            return orders.findByRequestKey(key).orElseThrow();
        }
    }
}
```

```java
// OrderController.java
package com.example.demo;

import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestHeader;
import org.springframework.web.bind.annotation.RestController;

import java.net.URI;

@RestController
public class OrderController {

    private final OrderService service;
    public OrderController(OrderService service) { this.service = service; }

    record OrderRequest(@NotBlank String item) { }

    @PostMapping("/orders")
    public ResponseEntity<PurchaseOrder> place(@RequestHeader("Idempotency-Key") String key,
                                               @Valid @RequestBody OrderRequest request) {
        PurchaseOrder order = service.place(request.item(), key);
        return ResponseEntity.created(URI.create("/orders/" + order.getId())).body(order);
    }
}
```

```console
$ curl -H "Idempotency-Key: K-15" -X POST localhost:8080/orders \
  -H 'Content-Type: application/json' \
  -d '{"item":"bánh kem"}'
{"item":"bánh kem","id":1}
$ curl -H "Idempotency-Key: K-15" -X POST localhost:8080/orders \
  -H 'Content-Type: application/json' \
  -d '{"item":"bánh kem"}'
{"item":"bánh kem","id":1}
$ curl -H "Idempotency-Key: K-16" -X POST localhost:8080/orders \
  -H 'Content-Type: application/json' \
  -d '{"item":"bánh kem"}'
{"item":"bánh kem","id":2}
$ seq 5 | xargs -P5 -I{} curl -s -o /dev/null -X POST localhost:8080/orders -H "Idempotency-Key: K-99" -H "Content-Type: application/json" -d '{"item":"bánh mì"}'
```

```sql
SELECT id, item, request_key FROM purchase_order ORDER BY request_key
```

```text
+----+----------+-------------+
| id | item     | request_key |
+----+----------+-------------+
|  1 | bánh kem | K-15        |
|  2 | bánh kem | K-16        |
|  3 | bánh mì  | K-99        |
+----+----------+-------------+
```

Năm request **cùng lúc** với mã K-99 vẫn chỉ ra một đơn. Ràng buộc `UNIQUE` trong database là thứ quyết định, không phải câu `if` trong Java. Hai request có thể cùng thấy "chưa có", nhưng chỉ một cái ghi được.

> [!NOTE]
> `place` cố ý **không** gắn `@Transactional`. Khi `save` hỏng, transaction của riêng nó đã hủy, và câu đọc lại chạy trong một transaction mới. Gộp chung thì câu đọc lại sẽ thất bại. Xem [bài transaction](../data/08-transactions-in-depth.md).

---

## 6. `ETag`: đỡ tải lại, chống ghi đè

`ETag` là mã của phiên bản dữ liệu. Nó giải quyết **hai** chuyện khác nhau.

```java
// Article.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Version;

@Entity
public class Article {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;
    @Version private long version;

    protected Article() { }
    public Article(String title) { this.title = title; }
    public Long getId() { return id; }
    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }
    public long getVersion() { return version; }
}
```

```java
// ArticleRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface ArticleRepository extends JpaRepository<Article, Long> { }
```

```java
// ArticleController.java
package com.example.demo;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.context.request.WebRequest;

@RestController
@RequestMapping("/articles")
public class ArticleController {

    record ArticleView(Long id, String title) { }
    record ArticleRequest(String title) { }

    private final ArticleRepository articles;
    public ArticleController(ArticleRepository articles) { this.articles = articles; }

    @PostMapping
    public ResponseEntity<ArticleView> create(@RequestBody ArticleRequest request) {
        return withTag(articles.save(new Article(request.title())));
    }

    @GetMapping("/{id}")
    public ResponseEntity<ArticleView> get(@PathVariable Long id) {
        return withTag(articles.findById(id).orElseThrow());               // Spring tự so If-None-Match
    }

    @PutMapping("/{id}")
    public ResponseEntity<ArticleView> update(@PathVariable Long id, @RequestBody ArticleRequest request,
                                              WebRequest web) {
        Article article = articles.findById(id).orElseThrow();
        if (web.checkNotModified(tag(article))) {
            return null;                                                    // Spring đã đặt sẵn mã 412
        }
        article.setTitle(request.title());
        return withTag(articles.save(article));
    }

    private ResponseEntity<ArticleView> withTag(Article a) {
        return ResponseEntity.ok().eTag(tag(a)).body(new ArticleView(a.getId(), a.getTitle()));
    }
    private String tag(Article a) { return "\"" + a.getVersion() + "\""; }
}
```

```console
$ curl -si localhost:8080/articles/1
HTTP/1.1 200
ETag: "0"
{"id":1,"title":"Bản nháp"}
$ curl -si -H 'If-None-Match: "0"' localhost:8080/articles/1
HTTP/1.1 304
ETag: "0"
$ curl -si -X PUT -H 'If-Match: "0"' -H "Content-Type: application/json" -d '{"title":"Thư sửa"}' localhost:8080/articles/1
HTTP/1.1 200
ETag: "1"
{"id":1,"title":"Thư sửa"}
$ curl -si -X PUT -H 'If-Match: "0"' -H "Content-Type: application/json" -d '{"title":"Khang sửa"}' localhost:8080/articles/1
HTTP/1.1 412
```

- **Đỡ tải lại**: "Tôi đang có bản `0`, có gì mới không?" (`If-None-Match`). Không có gì mới thì máy chủ trả `304` **không kèm nội dung**. Trình duyệt tự làm việc này.
- **Chống ghi đè**: "Tôi sửa từ bản `0`" (`If-Match`). Anh Khang gửi sau, bản trên máy chủ đã là `1`, nên nhận `412 Precondition Failed`. Đây chính là [khóa lạc quan](../data/07-auditing-and-locking.md) được đưa ra ngoài HTTP.

Muốn có phần "đỡ tải lại" cho mọi API mà không sửa controller, đăng ký `ShallowEtagHeaderFilter`. Nó tính mã từ nội dung câu trả lời. Máy chủ vẫn phải làm đủ việc, chỉ tiết kiệm đường truyền.

---

## 7. Việc chạy lâu: `202 Accepted`

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Xuất báo cáo mất hai phút. Bắt khách giữ kết nối hai phút thì trình duyệt, Nginx hay điện thoại đều có thể cắt. Hãy đưa **phiếu hẹn**:

```java
// ReportJobs.java
package com.example.demo;

import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Service;

import java.util.Map;
import java.util.Optional;
import java.util.concurrent.ConcurrentHashMap;

@Service
public class ReportJobs {

    public record Job(String id, String status, String result) { }

    private final Map<String, Job> jobs = new ConcurrentHashMap<>();

    public Job start(String id) {
        Job job = new Job(id, "RUNNING", null);
        jobs.put(id, job);
        return job;
    }

    @Async
    public void run(String id) {
        try {
            Thread.sleep(800);                                              // giả vờ làm báo cáo
            jobs.put(id, new Job(id, "DONE", "/files/" + id + ".pdf"));
        } catch (Exception e) {
            jobs.put(id, new Job(id, "FAILED", null));                      // luôn có trạng thái cuối
        }
    }

    public Optional<Job> find(String id) { return Optional.ofNullable(jobs.get(id)); }
}
```

```java
// ReportController.java
package com.example.demo;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.net.URI;
import java.util.concurrent.atomic.AtomicInteger;

@RestController
@RequestMapping("/reports")
public class ReportController {

    private final ReportJobs jobs;
    private final AtomicInteger counter = new AtomicInteger();
    public ReportController(ReportJobs jobs) { this.jobs = jobs; }

    @PostMapping
    public ResponseEntity<ReportJobs.Job> create() {
        String id = "r" + counter.incrementAndGet();
        ReportJobs.Job job = jobs.start(id);
        jobs.run(id);
        return ResponseEntity.accepted().location(URI.create("/reports/" + id)).body(job);
    }

    @GetMapping("/{id}")
    public ResponseEntity<ReportJobs.Job> status(@PathVariable String id) {
        return ResponseEntity.of(jobs.find(id));
    }
}
```

```java
// AsyncConfig.java
package com.example.demo;

import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.annotation.EnableAsync;

@Configuration
@EnableAsync
public class AsyncConfig { }
```

```console
$ curl -si -X POST localhost:8080/reports
HTTP/1.1 202
Location: /reports/r1
{"id":"r1","status":"RUNNING","result":null}
$ curl localhost:8080/reports/r1
{"id":"r1","status":"RUNNING","result":null}
$ curl localhost:8080/reports/r1
{"id":"r1","status":"DONE","result":"/files/r1.pdf"}
```

Lần hỏi thứ hai cách lần đầu một giây, báo cáo đã xong. Ứng dụng hỏi lại mỗi vài giây, hoặc máy chủ chủ động báo qua [WebSocket](./04-websocket.md). Trong dự án thật, trạng thái công việc nằm trong database để không mất khi khởi động lại.

---

## 8. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 8.1. Phương thức nào an toàn, phương thức nào idempotent?

| | Không đổi dữ liệu | Gửi lại không sao |
| :--- | :--- | :--- |
| `GET` | Có | Có |
| `PUT` | Không | Có |
| `DELETE` | Không | Có |
| `PATCH` | Không | Tùy: đặt giá trị thì có, cộng thêm thì không |
| `POST` | Không | Không |

### 8.2. `PUT` lên một mục chưa có thì sao?

Hai cách đều hợp lệ: tạo mới và trả `201`, hoặc trả `404`. Khi `id` do database sinh thì chọn `404`.

### 8.3. Có nên trả entity thẳng ra ngoài?

Không. Trả DTO. Entity có thể chứa trường nội bộ, kéo theo quan hệ `LAZY`, và đổi tên cột là làm hỏng API.

### 8.4. Tài liệu API

springdoc đọc controller và sinh trang Swagger UI. Cách cài ở [bài 10 phần nâng cao](../advanced/10-monitoring-and-deployment.md#5-tài-liệu-api-tự-sinh). Hãy viết thêm mô tả cho những chỗ JSON không tự nói được: các `code` lỗi, đơn vị tiền, múi giờ.

### 8.5. Ngày giờ trong JSON

Dùng chuẩn ISO 8601 có múi giờ: `2026-12-26T09:00:00Z`. Trong Java là `Instant`. Đừng gửi `26/12/2026`: người Mỹ đọc thành tháng 26.

### 8.6. Tiền

Gửi số nguyên theo đơn vị nhỏ nhất kèm loại tiền: `{"amount": 800000, "currency": "VND"}`. Đừng dùng số thực, xem [số thực và tiền](../../java-core/basics/03-numbers-and-big-decimal.md).

---

## 9. Đoán kết quả

### 9.1. Có mấy đơn?

Ứng dụng gửi `POST /orders` với `Idempotency-Key: A1`, bị quá giờ. Lập trình viên cho gửi lại, nhưng **sinh mã mới** mỗi lần gửi.

<details>
<summary><b>Xem đáp án</b></summary>

**Hai đơn.** Mã phải được sinh **một lần cho một ý định**, trước lần gửi đầu, và giữ nguyên khi gửi lại. Sinh mới mỗi lần thì khóa này vô dụng.

</details>

### 9.2. Ai bị hỏng?

API trả `{"id":1,"name":"An"}`. Bạn thêm trường, thành `{"id":1,"name":"An","email":"an@x.vn"}`. Có cần phiên bản mới không?

<details>
<summary><b>Xem đáp án</b></summary>

**Không**, với điều kiện bên gọi bỏ qua những trường lạ (hầu hết thư viện JSON đều vậy). Chỉ đổi tên, xóa hoặc đổi kiểu mới cần phiên bản mới.

</details>

---

## 10. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Lỗi mà vẫn trả `200` kèm `{"success": false}` | Bắt lỗi rồi trả object thường | Trả đúng mã, dùng `ProblemDetail` |
| `PATCH` làm mất dữ liệu trường khác | Coi "không gửi" là `null` | `Optional` với setter |
| Đơn hàng bị trùng | Gửi lại `POST` | `Idempotency-Key` và ràng buộc `UNIQUE` |
| Đổi tên trường, ứng dụng cũ trắng màn hình | Thay đổi phá vỡ, không có phiên bản | Thêm phiên bản, báo trước ngày bỏ |
| `Required request header 'Idempotency-Key' is not present` | Bên gọi quên gửi | Đúng ý: `400`. Ghi rõ trong tài liệu |
| Danh sách càng ngày càng chậm | Không phân trang, không có trần | `Pageable`, `max-page-size` |
| `504 Gateway Timeout` khi xuất báo cáo | Request chạy quá lâu | `202` và hỏi lại sau |

---

## 11. Tóm tắt nhanh

- Địa chỉ là danh từ số nhiều, động từ nằm ở phương thức HTTP.
- Lỗi theo một khuôn `ProblemDetail`, có `code` cố định cho máy đọc.
- `PATCH` phân biệt "không gửi" với "gửi null" bằng `Optional` trong class có setter.
- Phiên bản: `@GetMapping(version = "2")`, chỉ khi thay đổi phá vỡ. Báo trước bằng `Sunset`.
- `POST` quan trọng cần `Idempotency-Key`, dựa vào `UNIQUE` của database.
- `If-None-Match` cho `304`, `If-Match` cho `412`.
- Việc lâu trả `202` cùng địa chỉ để hỏi lại.

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 12.1. Dễ: Sửa thiết kế

Sửa lại các địa chỉ sau: a) `POST /deleteStudent?id=5` b) `GET /getAllOrdersOfUser/7` c) `POST /updateStudentEmail` d) Trả `200` kèm chữ "không tìm thấy"

<details>
<summary><b>Xem đáp án</b></summary>

a) `DELETE /students/5` b) `GET /users/7/orders` c) `PATCH /students/5` với `{"email":"..."}` d) `404` kèm `ProblemDetail`

</details>

### 12.2. Vừa: Phiên bản trên đường dẫn

Chuyển ví dụ mục 4 sang dạng `/v1/courses/1` và `/v2/courses/1`.

```console
$ curl localhost:8080/v1/courses/1
{"name":"Toán 9"}
$ curl localhost:8080/v2/courses/1
{"title":"Toán 9"}
```

<details>
<summary><b>Gợi ý</b></summary>

`spring.mvc.apiversion.use.path-segment=0` nghĩa là đoạn đầu tiên của đường dẫn. `@RequestMapping` phải có `{version}` ở đó.

</details>

<details>
<summary><b>Lời giải</b></summary>

```properties
# application.properties
spring.mvc.apiversion.use.path-segment=0
```

```java
// CourseController.java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.Map;

@RestController
@RequestMapping("/{version}/courses")
public class CourseController {
    @GetMapping(path = "/{id}", version = "1")
    public Map<String, Object> v1(@PathVariable long id) { return Map.of("name", "Toán 9"); }

    @GetMapping(path = "/{id}", version = "2")
    public Map<String, Object> v2(@PathVariable long id) { return Map.of("title", "Toán 9"); }
}
```

Spring tự bỏ chữ `v` ở đầu. Với cách này thì không có phiên bản mặc định: đường dẫn luôn phải ghi rõ.

</details>

### 12.3. Khó: Cùng mã nhưng khác nội dung

Bên gọi gửi `K-15` với "bánh kem", rồi gửi lại `K-15` với "bánh mì" do lỗi lập trình. Code ở mục 5 trả về đơn bánh kem và im lặng. Nên xử lý thế nào?

<details>
<summary><b>Gợi ý</b></summary>

Lưu thêm dấu vân tay (hash) của nội dung request.

</details>

<details>
<summary><b>Lời giải</b></summary>

Lưu cùng `requestKey` một cột `requestHash` (SHA-256 của phần thân). Khi mã đã tồn tại, so hash:

- **Giống**: gửi lại thật, trả đơn cũ.
- **Khác**: trả `422 Unprocessable Content` với `code: IDEMPOTENCY_KEY_REUSED`. Bên gọi có lỗi, cần được biết ngay.

Nên có tác vụ hẹn giờ xóa mã cũ hơn 24 giờ, hoặc lưu mã ở [Redis](../data/11-redis.md) với TTL nếu không cần chắc chắn tuyệt đối.

</details>

---

## 13. Câu hỏi ôn tập

### Dễ đoán

<details>
<summary><b>Câu 1:</b> Vì sao không đặt động từ trong địa chỉ API?</summary>

Động từ đã nằm ở phương thức HTTP: `POST /courses` là tạo khóa học.

</details>

<details>
<summary><b>Câu 2:</b> <code>401</code> và <code>403</code> khác nhau gì?</summary>

`401` là chưa đăng nhập, `403` là đã đăng nhập nhưng không có quyền.

</details>

<details>
<summary><b>Câu 3:</b> Trùng email thì trả mã gì?</summary>

`409 Conflict`.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao danh sách nào cũng nên phân trang từ đầu?</summary>

Dữ liệu chỉ tăng. Thêm phân trang sau là thay đổi phá vỡ.

</details>

<details>
<summary><b>Câu 5:</b> <code>max-page-size</code> để làm gì?</summary>

Chặn người gọi xin một trang khổng lồ làm máy chủ quá tải.

</details>

<details>
<summary><b>Câu 6:</b> <code>ProblemDetail</code> là gì?</summary>

Khuôn lỗi chuẩn RFC 9457: `status`, `title`, `detail`, và các trường bạn thêm.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao cần <code>code</code> bên cạnh câu thông báo?</summary>

`code` cố định để máy so sánh, câu chữ thì đổi thoải mái.

</details>

### PUT và PATCH

<details>
<summary><b>Câu 8:</b> <code>PUT</code> và <code>PATCH</code> khác nhau ở đâu?</summary>

`PUT` thay toàn bộ, `PATCH` chỉ sửa những trường được gửi.

</details>

<details>
<summary><b>Câu 9:</b> Khó khăn khi viết <code>PATCH</code> là gì?</summary>

Phân biệt "không gửi trường này" với "gửi giá trị null".

</details>

<details>
<summary><b>Câu 10:</b> Phân biệt hai trường hợp đó bằng cách nào?</summary>

Trường kiểu `Optional` trong class có setter: `null` là không gửi, rỗng là gửi null.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao không dùng <code>record</code> cho DTO của <code>PATCH</code>?</summary>

`record` luôn nhận đủ tham số khi tạo, khó biết trường nào không được gửi.

</details>

### Phiên bản

<details>
<summary><b>Câu 12:</b> Breaking change là gì? Cho hai ví dụ.</summary>

Thay đổi làm bên gọi cũ hỏng: đổi tên trường, đổi kiểu dữ liệu.

</details>

<details>
<summary><b>Câu 13:</b> Thêm trường mới vào câu trả lời có phá vỡ không?</summary>

Không, bên gọi thường bỏ qua trường lạ.

</details>

<details>
<summary><b>Câu 14:</b> Spring 7 khai báo phiên bản thế nào?</summary>

Thêm `version` vào `@GetMapping`, và cấu hình chỗ đọc phiên bản.

</details>

<details>
<summary><b>Câu 15:</b> <code>version = "1+"</code> nghĩa là gì?</summary>

Dùng cho phiên bản 1 và mọi phiên bản sau, tới khi có phương thức mới hơn.

</details>

<details>
<summary><b>Câu 16:</b> Ba chỗ hay đặt phiên bản?</summary>

Đường dẫn, header, tham số.

</details>

<details>
<summary><b>Câu 17:</b> Header <code>Sunset</code> nói gì?</summary>

Ngày phiên bản này ngừng phục vụ.

</details>

<details>
<summary><b>Câu 18:</b> Khi có phiên bản mới thì phần nào phải chép làm hai?</summary>

Chỉ controller và DTO. Service dùng chung.

</details>

### Mạng chập chờn

<details>
<summary><b>Câu 19:</b> Idempotent nghĩa là gì?</summary>

Làm một lần hay nhiều lần thì trạng thái cuối cùng như nhau.

</details>

<details>
<summary><b>Câu 20:</b> Phương thức nào không idempotent?</summary>

`POST`, và `PATCH` kiểu cộng thêm.

</details>

<details>
<summary><b>Câu 21:</b> <code>Idempotency-Key</code> do ai sinh, sinh lúc nào?</summary>

Bên gọi, một lần cho một ý định, trước lần gửi đầu tiên.

</details>

<details>
<summary><b>Câu 22:</b> Điều gì thật sự chặn được đơn trùng khi hai request tới cùng lúc?</summary>

Ràng buộc `UNIQUE` trong database.

</details>

<details>
<summary><b>Câu 23:</b> Cùng mã nhưng nội dung khác thì nên làm gì?</summary>

Báo lỗi cho bên gọi, vì họ đang dùng lại mã sai cách.

</details>

<details>
<summary><b>Câu 24:</b> <code>ETag</code> là gì?</summary>

Mã đại diện cho phiên bản hiện tại của dữ liệu.

</details>

<details>
<summary><b>Câu 25:</b> <code>If-None-Match</code> dùng để làm gì?</summary>

Hỏi dữ liệu có mới hơn bản đang giữ không. Không thì nhận `304`, khỏi tải lại.

</details>

<details>
<summary><b>Câu 26:</b> <code>If-Match</code> dùng để làm gì?</summary>

Chỉ sửa nếu dữ liệu vẫn là bản mình đã đọc. Đã bị sửa thì nhận `412`.

</details>

### Vận dụng

<details>
<summary><b>Câu 27:</b> Việc chạy hai phút nên thiết kế API thế nào?</summary>

Trả `202 Accepted` kèm địa chỉ trạng thái để hỏi lại.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao không trả entity ra ngoài?</summary>

Lộ trường nội bộ, vướng quan hệ `LAZY`, và đổi bảng là hỏng API.

</details>

<details>
<summary><b>Câu 29:</b> Ngày giờ trong JSON nên viết dạng nào?</summary>

ISO 8601 có múi giờ, ví dụ `2026-12-26T09:00:00Z`.

</details>

<details>
<summary><b>Câu 30:</b> Tiền trong JSON nên viết thế nào?</summary>

Số nguyên theo đơn vị nhỏ nhất, kèm loại tiền.

</details>

---

| [« Bài 2: Form và kiểm tra dữ liệu](./02-forms-and-validation.md) | [Về đầu trang](#bài-3-thiết-kế-api-dùng-được-lâu-dài-api-design) | [Bài 4: WebSocket »](./04-websocket.md) |
| :--- | :---: | ---: |
