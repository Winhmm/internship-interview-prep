# Bài 12: Kiểm tra dữ liệu và xử lý lỗi (Validation and Error Handling)

> **Spring Boot · Căn bản · Bài 12/20**
>
> Suốt mấy bài qua ta mắc nợ: gửi giá âm thì nhận mã 500, quên tên thì nhận một câu lỗi SQL, chọn sai cách giao hàng thì máy chủ kêu như thể nó bị hỏng. Bài này trả hết nợ một lượt. Một "người gác cửa" kiểm tra dữ liệu **trước khi** vào controller, và một "quầy trả lời" biến mọi exception thành câu trả lời tử tế, cùng một mẫu, đúng mã, bằng tiếng Việt.

**Sau bài này bạn sẽ nắm được:**

- [x] Khai báo luật kiểm tra ngay trên DTO bằng `@NotBlank`, `@Min`, `@Size`
- [x] Hiểu ai chạy các luật đó, lúc nào, và vì sao `@Valid` là bắt buộc
- [x] Gom mọi lỗi về một chỗ bằng `@RestControllerAdvice`
- [x] Trả lỗi theo chuẩn Problem Details
- [x] Phân biệt lỗi của khách (4xx) và lỗi của mình (5xx)
- [x] Kiểm tra cả cấu hình lúc khởi động

**Bản đồ bài học:**

```mermaid
mindmap
  root((Dữ liệu và lỗi))
    Kiểm tra
      Nhãn trên DTO
      Valid để kích hoạt
      Valid đi vào danh sách con
    Ba lớp phòng thủ
      DTO lo hình dạng
      Service lo luật
      Database lo cuối cùng
    Trả lời lỗi
      RestControllerAdvice
      Problem Details
      4xx của khách
      5xx của mình
    Bí mật
      Không lộ lỗi bên trong
      Ghi log kèm mã
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Hãy đóng vai khách hàng phá phách: gửi thiếu, gửi sai, gửi chữ vào ô số. Ghi lại mã trả về **trước** và **sau** bài này.
> 2. Thử bỏ `@Valid` rồi gửi lại. Mọi nhãn vẫn nằm đó mà không ai đọc. Đây là lỗi thường gặp nhất.
> 3. Khi dạy, hỏi: "Nhận mã 500, người viết màn hình biết phải sửa gì không?" Rồi đưa họ xem response mới.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 6: mã trạng thái HTTP](./06-http-and-rest.md), [Exception](../../java-core/exceptions/01-overview.md).
>
> **Về kết quả trong bài:** mọi lệnh và mọi kết quả đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, MySQL 8.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, project đang ở đâu](#trước-khi-bắt-đầu)**

1. [Kiểm kê những món nợ](#1-kiểm-kê-những-món-nợ)
2. [Bean Validation: luật viết ngay trên dữ liệu](#2-bean-validation-luật-viết-ngay-trên-dữ-liệu)
3. [Thực hành: đặt người gác cửa](#3-thực-hành-đặt-người-gác-cửa)
4. [Thực hành: quầy trả lời](#4-thực-hành-quầy-trả-lời)
5. [Lỗi của mình: nói ít, ghi nhiều](#5-lỗi-của-mình-nói-ít-ghi-nhiều)
6. [Hoàn thiện project](#6-hoàn-thiện-project)
7. [Ba lớp phòng thủ](#7-ba-lớp-phòng-thủ)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán của An có một chuyện bực mình. Khách ghi phiếu đặt hàng thiếu số lượng, nhân viên vẫn mang vào bếp. Bếp loay hoay rồi hét lên: "HỎNG RỒI!" Khách ngồi ngoài chỉ nghe tiếng hét, không hiểu mình sai ở đâu.

An sửa hai chỗ:

1. **Người gác ở cửa bếp.** Phiếu nào thiếu ô, ghi số âm, thì trả lại ngay và nói rõ **từng ô** sai gì. Bếp không bao giờ phải nhìn thấy phiếu hỏng.
2. **Quầy trả lời.** Trong bếp có chuyện gì thì báo ra quầy. Quầy nói với khách bằng **một mẫu thư duy nhất**, lịch sự, đủ thông tin. Nếu là lỗi của bếp thì chỉ nói "Xin lỗi, quán đang có sự cố, mã số 7f3a", còn chi tiết thì ghi vào sổ trực.

![Người gác cửa trả lại phiếu thiếu ô, bên cạnh là quầy trả lời dùng một mẫu thư chung cho mọi loại lỗi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-12-story.png)

Người gác là **Bean Validation**. Quầy trả lời là **`@RestControllerAdvice`**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Validation** | Kiểm tra dữ liệu có đúng yêu cầu không | Soát phiếu ở cửa |
| **Constraint** | Một luật kiểm tra, viết thành nhãn | "Ô này không được để trống" |
| **`@Valid`** | Lệnh "hãy soát cái này đi" | Bảo người gác bắt đầu làm việc |
| **Exception handler** | Phương thức nhận một loại exception và tạo câu trả lời | Nhân viên quầy phụ trách một loại khiếu nại |
| **`@RestControllerAdvice`** | Class chứa các handler dùng chung cho mọi controller | Quầy trả lời |
| **Problem Details** | Chuẩn chung (RFC 9457) cho nội dung báo lỗi bằng JSON | Mẫu thư in sẵn |

### Project đang ở đâu?

| | |
| :--- | :--- |
| **Trước bài này** | Dữ liệu sai làm nổ database, khách nhận mã 500 |
| **Sau bài này** | Dữ liệu sai bị chặn ở cửa, mọi lỗi cùng một khuôn |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4 | Chặn dữ liệu sai, trả lỗi gọn gàng |
| **Lần hai** | 5, 6 | Kiểm tra danh sách con, tham số, cấu hình |
| **Khi ôn phỏng vấn** | 7, 8 | Trả lời câu hỏi về luồng xử lý exception |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành).

---

## 1. Kiểm kê những món nợ

Gửi một sản phẩm không tên:

```http
POST http://localhost:8080/api/products
Content-Type: application/json

{ "price": 890000, "stock": 5, "categoryId": 1 }
```

**Trả về `500 Internal Server Error`:**

```json
{
  "timestamp": "2026-12-27T19:01:29.838Z",
  "status": 500,
  "error": "Internal Server Error",
  "message": "not-null property references a null or transient value for entity com.example.shop.product.Product.name",
  "path": "/api/products"
}
```

Chọn cách giao hàng không có thật:

```http
GET http://localhost:8080/api/shipping/fee?subtotal=200000&method=rocket
```

**Trả về `500 Internal Server Error`:**

```json
{
  "timestamp": "2026-12-27T19:01:29.878Z",
  "status": 500,
  "error": "Internal Server Error",
  "message": "Không có cách giao hàng: rocket",
  "path": "/api/shipping/fee"
}
```

Hai vấn đề:

1. **Sai mã.** 500 nghĩa là "máy chủ hỏng". Thật ra khách gửi sai, phải là 4xx. Người trực đêm sẽ bị gọi dậy vì một khách gõ thiếu tên.
2. **Sai người nghe.** Khách nhận được một câu lỗi kỹ thuật, có cả tên package và tên class của mình. Khách không hiểu, còn kẻ xấu thì rất thích.

---

## 2. Bean Validation: luật viết ngay trên dữ liệu

### 2.1. Cách cũ và cách mới

Cách ai cũng nghĩ tới đầu tiên:

```java
if (request.name() == null || request.name().isBlank()) {
    throw new IllegalArgumentException("Thiếu tên");
}
if (request.price() == null || request.price() < 1000) { ... }
```

Mười trường là ba chục dòng, lặp lại ở mỗi chỗ nhận dữ liệu, và khách sửa xong lỗi này mới biết còn lỗi khác. Java có một chuẩn cho việc này, tên là **Bean Validation** (Jakarta Validation): **viết luật thành nhãn** trên thuộc tính, một thư viện sẽ đọc nhãn và kiểm tra hết một lượt.

| Nhãn | Đúng khi |
| :--- | :--- |
| `@NotNull` | Không phải `null` |
| `@NotEmpty` | Không `null`, và chuỗi hoặc danh sách có ít nhất một phần tử |
| `@NotBlank` | Chuỗi có ít nhất một ký tự **không phải khoảng trắng** |
| `@Size(min, max)` | Độ dài chuỗi hoặc số phần tử nằm trong khoảng |
| `@Min`, `@Max`, `@Positive`, `@PositiveOrZero` | So sánh số |
| `@Email`, `@Pattern(regexp)` | Đúng định dạng |
| `@Past`, `@Future` | So sánh ngày |

> [!IMPORTANT]
> Trừ ba nhãn bắt đầu bằng `Not`, **mọi nhãn khác đều coi `null` là hợp lệ**. `@Min(1000)` trên một giá trị `null` là đạt. Vì vậy trường bắt buộc phải có **cả** `@NotNull` lẫn `@Min`.

### 2.2. Ai chạy các luật này?

Nhãn chỉ là lời ghi chú, bản thân nó không làm gì ([bài Annotation](../../java-core/annotations-and-reflection/01-annotations.md)). Phải có người đọc:

```mermaid
sequenceDiagram
    participant K as Khách
    participant D as DispatcherServlet
    participant J as Jackson
    participant V as Validator
    participant C as Controller
    K->>D: POST /api/products
    D->>J: đổi JSON thành ProductRequest
    J-->>D: xong
    D->>V: tham số có @Valid, soát đi
    alt có luật bị vi phạm
        V-->>D: danh sách lỗi
        D-->>K: 400, controller không hề được gọi
    else đạt hết
        V-->>D: đạt
        D->>C: create(request)
    end
```

"Người đọc" ở đây là thư viện **Hibernate Validator** (cùng nhà với Hibernate, nhưng là thư viện khác hẳn, không dính gì tới database). Spring MVC gọi nó khi thấy tham số có `@Valid`.

---

## 3. Thực hành: đặt người gác cửa

### 3.1. Bước 1: thêm starter

Trong `pom.xml`, thêm vào cuối nhóm `dependencies`:

```xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
```

### 3.2. Bước 2: viết luật

**Sửa file** `src/main/java/com/example/shop/product/ProductRequest.java`, nội dung đầy đủ:

```java
package com.example.shop.product;

import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.PositiveOrZero;
import jakarta.validation.constraints.Size;

public record ProductRequest(

        @NotBlank(message = "Tên sản phẩm không được để trống")
        @Size(max = 200, message = "Tên sản phẩm dài tối đa {max} ký tự")
        String name,

        @NotNull(message = "Phải có giá")
        @Min(value = 1000, message = "Giá phải từ {value} đồng trở lên")
        Long price,

        @NotNull(message = "Phải có số lượng")
        @PositiveOrZero(message = "Số lượng không được âm")
        Integer stock,

        @NotNull(message = "Phải chọn danh mục")
        Long categoryId) {
}
```

Ba điều cần để ý:

- `long` đổi thành **`Long`**, `int` thành `Integer`. Kiểu nguyên thủy không thể `null`, nên không có cách nào nói "bạn quên giá". Kiểu bọc thì nói được.
- `{max}`, `{value}` tự được thay bằng con số trong nhãn. Đổi luật thì lời nhắn đổi theo.
- Luật nằm trên **DTO**, đúng nơi dữ liệu từ bên ngoài đi vào.

`SampleData` truyền số cho `Long` nên thêm chữ `L`:

Trong `SampleData.java`, thay:

```java
        products.create(new ProductRequest("Bàn phím cơ", 890_000, 12, 1L));       // 1: Bàn phím
        products.create(new ProductRequest("Chuột không dây", 250_000, 40, 2L));   // 2: Chuột
        products.create(new ProductRequest("Tai nghe chụp tai", 450_000, 0, 3L));  // 3: Tai nghe
```

thành:

```java
        products.create(new ProductRequest("Bàn phím cơ", 890_000L, 12, 1L));      // 1: Bàn phím
        products.create(new ProductRequest("Chuột không dây", 250_000L, 40, 2L));  // 2: Chuột
        products.create(new ProductRequest("Tai nghe chụp tai", 450_000L, 0, 3L)); // 3: Tai nghe
```

### 3.3. Bước 3: ra lệnh soát

Trong `ProductController`, thêm `@Valid` trước hai tham số nhận dữ liệu:

Trong `ProductController.java`, thay:

```java
    public ResponseEntity<ProductResponse> create(@RequestBody ProductRequest request) {
```

thành:

```java
    public ResponseEntity<ProductResponse> create(@Valid @RequestBody ProductRequest request) {
```

Cần import thêm: `jakarta.validation.Valid`.

Trong `ProductController.java`, thay:

```java
    public ProductResponse update(@PathVariable long id, @RequestBody ProductRequest request) {
```

thành:

```java
    public ProductResponse update(@PathVariable long id, @Valid @RequestBody ProductRequest request) {
```

### 3.4. Bước 4: thử

```http
POST http://localhost:8080/api/products
Content-Type: application/json

{ "name": "  ", "price": -5, "stock": 5 }
```

**Trả về `400 Bad Request`:**

```json
{
  "timestamp": "2026-12-27T19:01:38.316Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed for object='productRequest'. Error count: 3",
  "path": "/api/products"
}
```

```text
WARN  .w.s.m.s.DefaultHandlerExceptionResolver : Resolved [org.springframework.web.bind.MethodArgumentNotValidException: Validation failed for argument [0] in public org.springframework.http.ResponseEntity<com.example.shop.product.ProductResponse> com.example.shop.product.ProductController.create(com.example.shop.product.Product...
```

Mã **400**, controller không được gọi, database không hề hay biết. Log ghi `with 3 errors` và liệt kê cả ba. Nhưng khách chỉ nhận được một câu chung chung, không biết ô nào sai. Phần gác cửa đã xong, giờ tới quầy trả lời.

---

## 4. Thực hành: quầy trả lời

### 4.1. Exception đi đâu khi không ai bắt?

```mermaid
flowchart TD
    A["Controller hoặc service<br/>ném exception"] --> B{"Có @ExceptionHandler<br/>cho loại này?"}
    B -- Có --> C["Gọi phương thức đó,<br/>nó tạo câu trả lời"]
    B -- Không --> D{"Class exception có<br/>@ResponseStatus?"}
    D -- Có --> E["Dùng mã ghi trong nhãn"]
    D -- Không --> F{"Là lỗi quen của<br/>Spring MVC?"}
    F -- Có --> G["400, 404, 405, 415..."]
    F -- Không --> H["Chuyển tới trang /error,<br/>mã 500"]
```

Từ đầu khóa tới giờ ta sống nhờ các nhánh dưới. Bài này dùng nhánh đầu tiên: một nơi duy nhất, thấy hết mọi loại lỗi.

### 4.2. Mẫu thư chung: Problem Details

Thay vì tự nghĩ ra khuôn báo lỗi, có sẵn một chuẩn quốc tế, RFC 9457, và Spring hỗ trợ qua class `ProblemDetail`:

| Trường | Ý nghĩa | Ví dụ |
| :--- | :--- | :--- |
| `title` | Loại lỗi, ngắn gọn | Dữ liệu chưa hợp lệ |
| `status` | Mã trạng thái | 400 |
| `detail` | Giải thích cho lần này | Có 3 chỗ cần sửa |
| `type`, `instance` | Địa chỉ trang giải thích loại lỗi, địa chỉ của lần lỗi này. Không bắt buộc, ta bỏ qua | |
| (tự thêm) | Trường riêng của mình | `errors` |

### 4.3. Bước 1: hai loại exception

`NotFoundException` bỏ nhãn dành cho web, vì từ nay có người chuyên lo:

**Sửa file** `src/main/java/com/example/shop/common/NotFoundException.java`, nội dung đầy đủ:

```java
package com.example.shop.common;

/** Hỏi một thứ không có trong cửa hàng. */
public class NotFoundException extends RuntimeException {

    public NotFoundException(String what, Object id) {
        super("Không tìm thấy " + what + " số " + id);
    }
}
```

Và một loại cho "khách gửi điều không chấp nhận được, mà nhìn hình dạng thì không biết":

**Tạo file** `src/main/java/com/example/shop/common/InvalidRequestException.java`:

```java
package com.example.shop.common;

/** Dữ liệu đúng hình dạng nhưng nội dung không chấp nhận được. */
public class InvalidRequestException extends RuntimeException {

    public InvalidRequestException(String message) {
        super(message);
    }
}
```

Dùng nó trong `ShippingService`:

Trong `ShippingService.java`, thay:

```java
            throw new IllegalArgumentException("Không có cách giao hàng: " + method);
```

thành:

```java
            throw new InvalidRequestException("Không có cách giao hàng: " + method);
```

Cần import thêm: `com.example.shop.common.InvalidRequestException`.

> **Sao không bắt luôn `IllegalArgumentException` rồi trả 400?** Vì chính Java, Spring và mọi thư viện cũng ném nó khi **code của bạn** sai. Bắt nó là biến lỗi của mình thành lỗi của khách, và bạn sẽ không bao giờ biết mình có lỗi.

### 4.4. Bước 2: quầy trả lời

**Tạo file** `src/main/java/com/example/shop/common/ApiExceptionHandler.java`:

```java
package com.example.shop.common;

import java.util.Map;
import java.util.TreeMap;
import java.util.UUID;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.HttpStatusCode;
import org.springframework.http.ProblemDetail;
import org.springframework.http.ResponseEntity;
import org.springframework.http.converter.HttpMessageNotReadableException;
import org.springframework.validation.FieldError;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import org.springframework.web.context.request.WebRequest;
import org.springframework.web.servlet.mvc.method.annotation.ResponseEntityExceptionHandler;

@RestControllerAdvice                                                       // (1) dùng chung cho mọi controller
public class ApiExceptionHandler extends ResponseEntityExceptionHandler {   // (2) đã biết xử lý lỗi của Spring MVC

    private static final Logger log = LoggerFactory.getLogger(ApiExceptionHandler.class);

    @ExceptionHandler(NotFoundException.class)                              // (3) ai ném cái này thì gọi tôi
    ProblemDetail notFound(NotFoundException ex) {
        return problem(HttpStatus.NOT_FOUND, "Không tìm thấy", ex.getMessage());
    }

    @ExceptionHandler(InvalidRequestException.class)
    ProblemDetail invalid(InvalidRequestException ex) {
        return problem(HttpStatus.BAD_REQUEST, "Yêu cầu không hợp lệ", ex.getMessage());
    }

    @ExceptionHandler(Exception.class)                                      // (4) lưới cuối cùng
    ProblemDetail unexpected(Exception ex) {
        String code = UUID.randomUUID().toString().substring(0, 8);
        log.error("Lỗi ngoài dự kiến, mã {}", code, ex);                    // chi tiết: chỉ vào sổ của mình
        return problem(HttpStatus.INTERNAL_SERVER_ERROR, "Cửa hàng đang gặp sự cố",
                "Vui lòng thử lại sau. Mã sự cố: " + code);                 // khách: chỉ nhận mã
    }

    @Override                                                               // (5) @Valid thất bại
    protected ResponseEntity<Object> handleMethodArgumentNotValid(MethodArgumentNotValidException ex,
            HttpHeaders headers, HttpStatusCode status, WebRequest request) {
        Map<String, String> errors = new TreeMap<>();
        for (FieldError error : ex.getBindingResult().getFieldErrors()) {
            errors.putIfAbsent(error.getField(), error.getDefaultMessage());
        }
        ProblemDetail body = problem(HttpStatus.BAD_REQUEST, "Dữ liệu chưa hợp lệ",
                "Có " + errors.size() + " chỗ cần sửa");
        body.setProperty("errors", errors);                                 // trường tự thêm
        return handleExceptionInternal(ex, body, headers, status, request);
    }

    @Override                                                               // (6) JSON hỏng hoặc sai kiểu
    protected ResponseEntity<Object> handleHttpMessageNotReadable(HttpMessageNotReadableException ex,
            HttpHeaders headers, HttpStatusCode status, WebRequest request) {
        ProblemDetail body = problem(HttpStatus.BAD_REQUEST, "Không đọc được dữ liệu",
                "Nội dung gửi lên không phải JSON hợp lệ, hoặc có trường sai kiểu");
        return handleExceptionInternal(ex, body, headers, status, request);
    }

    private static ProblemDetail problem(HttpStatus status, String title, String detail) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(status, detail);
        problem.setTitle(title);
        return problem;
    }
}
```

| Số | Giải thích |
| :---: | :--- |
| 1 | Là một bean đặc biệt. Exception thoát ra từ **bất kỳ** controller nào cũng tới đây |
| 2 | Lớp cha xử lý sẵn khoảng hai chục lỗi của Spring MVC: sai phương thức (405), sai kiểu nội dung (415), thiếu tham số (400)... Mục 8.3 cho thấy quên kế thừa nó thì hỏng gì |
| 3 | Spring chọn handler có kiểu **gần nhất** với exception. `NotFoundException` vào số 3 chứ không vào số 4, dù nó cũng là `Exception` |
| 4 | Không loại nào khớp thì về đây. Đó là lỗi **của mình**: ghi log đầy đủ, chỉ nói với khách một mã để tra |
| 5, 6 | Ghi đè để đổi lời nhắn sang tiếng Việt và thêm danh sách từng ô sai |

### 4.5. Bước 3: xem kết quả

```http
POST http://localhost:8080/api/products
Content-Type: application/json

{ "name": "  ", "price": -5, "stock": 5 }
```

**Trả về `400 Bad Request`:**

```http
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json

{
  "detail": "Có 3 chỗ cần sửa",
  "status": 400,
  "title": "Dữ liệu chưa hợp lệ",
  "errors": {
    "categoryId": "Phải chọn danh mục",
    "name": "Tên sản phẩm không được để trống",
    "price": "Giá phải từ 1000 đồng trở lên"
  }
}
```

Người viết màn hình lấy `errors.price` đặt ngay dưới ô nhập giá. Khách biết phải sửa **cả ba chỗ** trong một lần.

```http
GET http://localhost:8080/api/products/99
```

**Trả về `404 Not Found`:**

```json
{"detail": "Không tìm thấy sản phẩm số 99", "status": 404, "title": "Không tìm thấy"}
```

```http
GET http://localhost:8080/api/shipping/fee?subtotal=200000&method=rocket
```

**Trả về `400 Bad Request`:**

```json
{"detail": "Không có cách giao hàng: rocket", "status": 400, "title": "Yêu cầu không hợp lệ"}
```

```http
POST http://localhost:8080/api/products
Content-Type: application/json

{ "name": "Bàn di chuột", "price": "rẻ thôi", "stock": 5, "categoryId": 5 }
```

**Trả về `400 Bad Request`:**

```json
{
  "detail": "Nội dung gửi lên không phải JSON hợp lệ, hoặc có trường sai kiểu",
  "status": 400,
  "title": "Không đọc được dữ liệu"
}
```

Bốn loại lỗi, cùng một khuôn.

---

## 5. Lỗi của mình: nói ít, ghi nhiều

Cố tình viết một chỗ hỏng để xem lưới cuối cùng:

**Tạo file** `src/main/java/com/example/shop/lab/BrokenController.java`:

```java
package com.example.shop.lab;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class BrokenController {

    @GetMapping("/api/broken")
    public int broken() {
        String coupon = null;
        return coupon.length();                 // NullPointerException
    }
}
```

```http
GET http://localhost:8080/api/broken
```

**Trả về `500 Internal Server Error`:**

```json
{"detail": "Vui lòng thử lại sau. Mã sự cố: f322ed1f", "status": 500, "title": "Cửa hàng đang gặp sự cố"}
```

```text
ERROR c.e.shop.common.ApiExceptionHandler : Lỗi ngoài dự kiến, mã f322ed1f
java.lang.NullPointerException: Cannot invoke "String.length()" because "coupon" is null
	at com.example.shop.lab.BrokenController.broken(BrokenController.java:12) ~[classes/:na]
```

![Một bên là khách chỉ nhận mã sự cố, một bên là sổ trực ghi đủ exception và dòng code](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-12-error.png)

Khách gọi điện đọc mã sự cố, bạn tìm mã đó trong log, thấy ngay dòng code hỏng. Khách không cần biết bạn dùng `String coupon`, và kẻ xấu cũng không nên biết.

| | Lỗi của khách (4xx) | Lỗi của mình (5xx) |
| :--- | :--- | :--- |
| Khách cần biết | Sai **chỗ nào**, sửa **ra sao** | Chỉ cần biết không phải lỗi của họ |
| Log | Không cần, hoặc mức `debug` | `error`, đủ stack trace |
| Có gọi người trực dậy không | Không | Có |

---

## 6. Hoàn thiện project

### 6.1. Danh sách lồng bên trong

Giỏ hàng có danh sách món, mỗi món cũng có luật riêng:

**Sửa file** `src/main/java/com/example/shop/checkout/CheckoutRequest.java`, nội dung đầy đủ:

```java
package com.example.shop.checkout;

import java.util.List;

import jakarta.validation.Valid;
import jakarta.validation.constraints.Max;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotEmpty;
import jakarta.validation.constraints.NotNull;

/** Giỏ hàng khách gửi lên. Chú ý: KHÔNG có giá. */
public record CheckoutRequest(

        @NotEmpty(message = "Giỏ hàng đang trống")
        List<@Valid Item> items,                                // @Valid trên Item: soát tiếp từng món

        @NotBlank(message = "Phải chọn cách giao hàng")
        String shippingMethod) {

    public record Item(

            @NotNull(message = "Thiếu mã sản phẩm")
            Long productId,

            @NotNull(message = "Thiếu số lượng")
            @Min(value = 1, message = "Mua ít nhất {value} cái")
            @Max(value = 99, message = "Mỗi món tối đa {value} cái")
            Integer quantity) {
    }
}
```

`@Valid` nằm **trong dấu ngoặc nhọn**, ngay trước `Item`, nghĩa là "mỗi món cũng phải soát". Không có nó thì người gác chỉ xem giỏ có rỗng không, chứ không xem từng món. (Trên mạng hay viết `@Valid List<Item> items`. Vẫn chạy, nhưng phiên bản mới sẽ cảnh báo là cách viết cũ.)

Trong `CheckoutController.java`, thay:

```java
    public CheckoutPreview preview(@RequestBody CheckoutRequest request) {
```

thành:

```java
    public CheckoutPreview preview(@Valid @RequestBody CheckoutRequest request) {
```

Cần import thêm: `jakarta.validation.Valid`.

### 6.2. Tham số trên địa chỉ

Luật cũng đặt được trực tiếp trên tham số của controller:

Trong `ShippingController.java`, thay:

```java
    public List<ShippingOption> options(@RequestParam long subtotal) {
```

thành:

```java
    public List<ShippingOption> options(
            @RequestParam @PositiveOrZero(message = "Tiền hàng không được âm") long subtotal) {
```

Cần import thêm: `jakarta.validation.constraints.PositiveOrZero`.

Trong `ShippingController.java`, thay:

```java
    public Quote fee(@RequestParam long subtotal, @RequestParam(defaultValue = "standard") String method) {
```

thành:

```java
    public Quote fee(
            @RequestParam @PositiveOrZero(message = "Tiền hàng không được âm") long subtotal,
            @RequestParam(defaultValue = "standard") String method) {
```

Trường hợp này Spring ném một exception khác, `HandlerMethodValidationException`. Thêm một phương thức vào `ApiExceptionHandler`:

```java
    @Override                                                               // luật đặt trên @RequestParam, @PathVariable
    protected ResponseEntity<Object> handleHandlerMethodValidationException(HandlerMethodValidationException ex,
            HttpHeaders headers, HttpStatusCode status, WebRequest request) {
        Map<String, String> errors = new TreeMap<>();
        ex.getParameterValidationResults().forEach(result -> {
            for (MessageSourceResolvable error : result.getResolvableErrors()) {
                errors.putIfAbsent(result.getMethodParameter().getParameterName(), error.getDefaultMessage());
            }
        });
        ProblemDetail body = problem(HttpStatus.BAD_REQUEST, "Dữ liệu chưa hợp lệ",
                "Có " + errors.size() + " chỗ cần sửa");
        body.setProperty("errors", errors);
        return handleExceptionInternal(ex, body, headers, status, request);
    }
```

Cần import thêm: `org.springframework.context.MessageSourceResolvable`, `org.springframework.web.method.annotation.HandlerMethodValidationException`.

### 6.3. Kiểm tra cấu hình

Ai đó gõ phí giao hàng âm trong `application.yml`. Bài 5 ta phải tự viết `if`. Giờ dùng nhãn:

**Sửa file** `src/main/java/com/example/shop/common/ShopProperties.java`, nội dung đầy đủ:

```java
package com.example.shop.common;

import jakarta.validation.Valid;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.bind.DefaultValue;
import org.springframework.validation.annotation.Validated;

/** Mọi khóa bắt đầu bằng "shop." trong application.yml. */
@Validated                                                      // soát ngay lúc khởi động
@ConfigurationProperties("shop")
public record ShopProperties(@NotBlank String name, String slogan, @Valid @DefaultValue Shipping shipping) {

    public record Shipping(
            @Min(0) @DefaultValue("30000") long standardFee,    // shop.shipping.standard-fee
            @Min(0) @DefaultValue("500000") long freeFrom,      // shop.shipping.free-from
            @Min(0) @DefaultValue("60000") long expressFee) {   // shop.shipping.express-fee
    }
}
```

```text
Binding to target com.example.shop.common.ShopProperties failed:
    Property: shop.shipping.standardFee
    Value: "-1"
    Reason: must be greater than or equal to 0
```

Ứng dụng không chịu khởi động với cấu hình sai. Hỏng lúc triển khai, có người đang nhìn, tốt hơn nhiều so với hỏng lúc nửa đêm.

> `@Valid` hay `@Validated`? `@Valid` là của chuẩn Java, dùng trên tham số và để đi vào bên trong. `@Validated` là của Spring, dùng trên **class** (như ở đây), và có thêm khả năng chia nhóm luật.

### 6.4. Chạy thử tất cả

```http
POST http://localhost:8080/api/checkout/preview
Content-Type: application/json

{ "items": [ { "productId": 1, "quantity": 2 }, { "productId": 2, "quantity": 0 } ], "shippingMethod": "" }
```

**Trả về `400 Bad Request`:**

```json
{
  "detail": "Có 2 chỗ cần sửa",
  "status": 400,
  "title": "Dữ liệu chưa hợp lệ",
  "errors": {"items[1].quantity": "Mua ít nhất 1 cái", "shippingMethod": "Phải chọn cách giao hàng"}
}
```

`items[1].quantity`: món thứ hai (đếm từ 0), ô số lượng. Chính xác tới từng ô.

```http
GET http://localhost:8080/api/shipping/fee?subtotal=-1
```

**Trả về `400 Bad Request`:**

```json
{
  "detail": "Có 1 chỗ cần sửa",
  "status": 400,
  "title": "Dữ liệu chưa hợp lệ",
  "errors": {"subtotal": "Tiền hàng không được âm"}
}
```

```http
DELETE http://localhost:8080/api/categories
```

**Trả về `405 Method Not Allowed`:**

```json
{"detail": "Method 'DELETE' is not supported.", "status": 405, "title": "Method Not Allowed"}
```

Lỗi 405 này ta không viết dòng nào, lớp cha `ResponseEntityExceptionHandler` lo, và vẫn đúng khuôn Problem Details.

---

## 7. Ba lớp phòng thủ

Có kiểm tra ở DTO rồi, có cần `NOT NULL` và `CHECK` trong database nữa không? Cần. Mỗi lớp canh một thứ khác nhau:

| Lớp | Canh gì | Ví dụ | Nếu bỏ đi |
| :--- | :--- | :--- | :--- |
| **DTO** (`@Valid`) | Hình dạng của dữ liệu, chỉ nhìn chính nó là biết | Tên trống, giá âm | Khách nhận lỗi khó hiểu |
| **Service** | Luật cần tra cứu hoặc so với thứ khác | Danh mục có thật không, còn đủ hàng không | Bán món đã hết |
| **Database** | Điều **không bao giờ** được sai, kể cả khi code có lỗi hay hai người bấm cùng lúc | `NOT NULL`, `UNIQUE`, `CHECK`, khóa ngoại | Dữ liệu bẩn vĩnh viễn |

Lớp ngoài để **nói năng tử tế**. Lớp trong cùng để **bảo đảm**.

Còn JavaScript trên trình duyệt kiểm tra trước thì sao? Tốt cho khách vì khỏi phải chờ. Nhưng với máy chủ, nó coi như **không tồn tại**: ai cũng có thể gọi thẳng API mà không qua trang web của bạn.

### Nhìn lại và lưu

```text
src/main/java/com/example/shop/common/
├── ApiExceptionHandler.java      # mới, quầy trả lời
├── InvalidRequestException.java  # mới
├── NotFoundException.java        # sửa, bỏ @ResponseStatus
├── SampleData.java               # sửa
├── ShopProperties.java           # sửa, có luật
├── StartupReport.java
└── TimeConfig.java
```

```bash
git add .
git commit -m "Bài 12: kiểm tra dữ liệu và xử lý lỗi thống nhất"
```

---

## 8. Đoán kết quả

### 8.1. Quên `@Valid`

Bỏ `@Valid` ở `create`, giữ nguyên mọi nhãn trong `ProductRequest`. Gửi `{ "name": "  ", "price": -5, "stock": 5, "categoryId": 1 }`. Mã trả về là gì?

<details>
<summary><b>Xem đáp án</b></summary>

**Trả về `500 Internal Server Error`:**

```json
{"detail": "Vui lòng thử lại sau. Mã sự cố: a8026a73", "status": 500, "title": "Cửa hàng đang gặp sự cố"}
```

Các nhãn vẫn nằm đó nhưng không ai đọc. Giá âm bị `CHECK` trong database chặn, nên thành 500. Còn tên toàn khoảng trắng thì **database cũng không chặn**: nếu giá hợp lệ, cửa hàng đã có một món hàng tên là hai dấu cách.

</details>

### 8.2. `@Size` và `null`

`@Size(min = 3) String nickname`. Khách không gửi `nickname`. Có lỗi không?

<details>
<summary><b>Xem đáp án</b></summary>

**Không lỗi.** `null` được coi là hợp lệ với `@Size`. Nghĩa của nó là "nếu có thì phải dài ít nhất 3", rất hợp với trường không bắt buộc. Muốn bắt buộc thì thêm `@NotBlank`.

</details>

### 8.3. Quên kế thừa `ResponseEntityExceptionHandler`

Có handler cho `Exception.class` nhưng class không kế thừa gì. Khách gọi `DELETE /api/categories` (phương thức không được hỗ trợ). Trả về mã gì?

<details>
<summary><b>Xem đáp án</b></summary>

**500**, thay vì 405. Lỗi "sai phương thức" của Spring cũng là một `Exception`, nên bị lưới cuối cùng bắt mất trước khi Spring kịp xử lý theo cách của nó. Tương tự, JSON hỏng cũng thành 500. Đây là lỗi hay gặp nhất khi chép handler trên mạng về.

</details>

---

## 9. Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Dữ liệu sai vẫn lọt qua | Quên `@Valid` | Mục 8.1 |
| Danh sách con không được kiểm tra | Thiếu `@Valid` trước kiểu phần tử, `List<@Valid Item>` | Mục 6.1 |
| Không có package `jakarta.validation` | Chưa thêm `spring-boot-starter-validation` | Thêm vào `pom.xml`, tải lại Maven |
| `UnexpectedTypeException: No validator could be found for constraint 'NotBlank' validating type 'java.lang.Long'` | Dùng nhãn cho chuỗi trên một con số | Số thì dùng `@NotNull` |
| Thiếu giá mà báo "không đọc được dữ liệu" thay vì "phải có giá" | Trường là `long`, không thể `null` | Đổi thành `Long` |
| 405, 415 đều thành 500 | Bắt `Exception.class` mà không kế thừa lớp có sẵn | Mục 8.3 |
| Handler không chạy | Exception ném ra trong **filter**, chưa tới controller | Bài 15 và 16 |
| Khách thấy câu lỗi SQL | Trả `ex.getMessage()` cho lỗi 500 | Chỉ trả mã sự cố |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - Viết luật thành nhãn trên **DTO**, rồi đặt **`@Valid`** trước tham số để kích hoạt. Muốn soát cả phần tử bên trong thì viết `List<@Valid Item>`.
> - Trừ `@NotNull`, `@NotEmpty`, `@NotBlank`, mọi nhãn khác coi `null` là đạt.
> - Dùng `Long`, `Integer` cho trường bắt buộc để phân biệt "quên" với "bằng 0".
> - **`@RestControllerAdvice`** kế thừa `ResponseEntityExceptionHandler`: một nơi trả lời mọi lỗi.
> - Khuôn chung là **Problem Details**: `title`, `status`, `detail`, thêm `errors` của mình.
> - 4xx: nói rõ sai gì. 5xx: ghi log đầy đủ, khách chỉ nhận mã sự cố.
> - Ba lớp phòng thủ: DTO, service, database. Không lớp nào thay được lớp nào.
> - `@Validated` trên `@ConfigurationProperties` để cấu hình sai thì không khởi động.

**Trả lời phỏng vấn trong 30 giây:** *"Em validate ở biên bằng Bean Validation: đặt constraint trên DTO và @Valid ở controller, sai thì Spring ném MethodArgumentNotValidException trước khi vào controller. Toàn bộ exception em gom về một @RestControllerAdvice kế thừa ResponseEntityExceptionHandler và trả về ProblemDetail theo RFC 9457, kèm danh sách lỗi từng trường. Lỗi nghiệp vụ có exception riêng ánh xạ sang 404, 400 hay 409. Lỗi không lường trước thì log đầy đủ với một mã sự cố, còn client chỉ nhận mã đó để không lộ chi tiết bên trong. Ràng buộc trong database vẫn giữ làm lớp cuối."*

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước rồi mới mở gợi ý. Cách của bạn khác lời giải mà chạy đúng thì vẫn đúng.

### 11.1. Dễ: Từ khóa quá dài

`GET /api/products?keyword=...` hiện nhận từ khóa dài bao nhiêu cũng được. Giới hạn 100 ký tự.

<details>
<summary><b>Gợi ý</b></summary>

`@Size` đặt ngay trên `@RequestParam`. Handler ở mục 6.2 đã lo phần trả lời.

</details>

<details>
<summary><b>Lời giải</b></summary>

Trong `ProductController.java`, thay:

```java
    public List<ProductResponse> getAll(@RequestParam(defaultValue = "") String keyword) {
```

thành:

```java
    public List<ProductResponse> getAll(
            @RequestParam(defaultValue = "") @Size(max = 100, message = "Từ khóa tối đa {max} ký tự") String keyword) {
```

Cần import thêm: `jakarta.validation.constraints.Size`.

**Trả về `400 Bad Request`:**

```json
{
  "detail": "Có 1 chỗ cần sửa",
  "status": 400,
  "title": "Dữ liệu chưa hợp lệ",
  "errors": {"keyword": "Từ khóa tối đa 100 ký tự"}
}
```

</details>

### 11.2. Vừa: Tên sản phẩm không được trùng

Thêm sản phẩm có tên đã tồn tại thì trả **409 Conflict**, kèm lời nhắn "Đã có sản phẩm tên ...".

<details>
<summary><b>Gợi ý</b></summary>

Việc này phải tra database nên nằm ở **service**: `repository.existsByName(name)`. Tạo `ConflictException` và một handler cho nó. Nghĩ thêm: hai người cùng thêm một tên trong cùng một tích tắc thì sao?

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/common/ConflictException.java`:

```java
package com.example.shop.common;

/** Yêu cầu hợp lệ, nhưng đụng với tình trạng hiện tại của cửa hàng. */
public class ConflictException extends RuntimeException {

    public ConflictException(String message) {
        super(message);
    }
}
```

Thêm vào `ApiExceptionHandler.java`, ngay trước `@ExceptionHandler(Exception.class)`:

```java
    @ExceptionHandler(ConflictException.class)
    ProblemDetail conflict(ConflictException ex) {
        return problem(HttpStatus.CONFLICT, "Không thực hiện được lúc này", ex.getMessage());
    }
```

Thêm vào cuối interface `ProductRepository`, trước dấu `}` cuối cùng:

```java
    boolean existsByName(String name);
```

Trong `ProductService.java`, thay:

```java
    public ProductResponse create(ProductRequest request) {
```

thành:

```java
    public ProductResponse create(ProductRequest request) {
        if (repository.existsByName(request.name())) {
            throw new ConflictException("Đã có sản phẩm tên " + request.name());
        }
```

Cần import thêm: `com.example.shop.common.ConflictException`.

```http
POST http://localhost:8080/api/products
Content-Type: application/json

{ "name": "Bàn phím cơ", "price": 990000, "stock": 5, "categoryId": 1 }
```

**Trả về `409 Conflict`:**

```json
{"detail": "Đã có sản phẩm tên Bàn phím cơ", "status": 409, "title": "Không thực hiện được lúc này"}
```

Hai người bấm cùng lúc thì cả hai cùng hỏi "có chưa", cùng nhận "chưa", rồi cùng ghi. Kiểm tra ở service **không đủ**, phải thêm `UNIQUE` cho cột `name`. Kiểm tra ở service để có lời nhắn đẹp, `UNIQUE` để bảo đảm. Bài 13 gặp lại đúng tình huống này với số lượng hàng.

</details>

### 11.3. Khó: Tự viết một nhãn

An muốn giá luôn chẵn nghìn: 890.000 được, 890.500 không. Viết nhãn `@RoundThousand` dùng được cho mọi trường kiểu `Long`.

<details>
<summary><b>Gợi ý</b></summary>

Một nhãn tự viết gồm hai phần: `@interface` có `@Constraint(validatedBy = ...)` và ba thuộc tính bắt buộc `message`, `groups`, `payload`, cùng một class cài đặt `ConstraintValidator<RoundThousand, Long>`. Nhớ quy ước: `null` là đạt.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/common/RoundThousand.java`:

```java
package com.example.shop.common;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

import jakarta.validation.Constraint;
import jakarta.validation.ConstraintValidator;
import jakarta.validation.ConstraintValidatorContext;
import jakarta.validation.Payload;

@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)                             // phải còn lúc chạy thì mới có người đọc
@Constraint(validatedBy = RoundThousand.Validator.class)        // ai kiểm tra
public @interface RoundThousand {

    String message() default "Số tiền phải chẵn nghìn";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};

    class Validator implements ConstraintValidator<RoundThousand, Long> {

        @Override
        public boolean isValid(Long value, ConstraintValidatorContext context) {
            return value == null || value % 1000 == 0;          // null để @NotNull lo
        }
    }
}
```

Trong `ProductRequest.java`, thay:

```java
        Long price,
```

thành:

```java
        @RoundThousand
        Long price,
```

Cần import thêm: `com.example.shop.common.RoundThousand`.

**Trả về `400 Bad Request`:**

```json
{
  "detail": "Có 1 chỗ cần sửa",
  "status": 400,
  "title": "Dữ liệu chưa hợp lệ",
  "errors": {"price": "Số tiền phải chẵn nghìn"}
}
```

Không phải sửa controller hay handler. Nhãn mới tự hòa vào hệ thống đang có.

</details>

---

## 12. Câu hỏi ôn tập

### Kiểm tra dữ liệu

<details>
<summary><b>Câu 1:</b> Bean Validation là gì?</summary>

Là chuẩn của Java cho phép viết luật kiểm tra dữ liệu thành nhãn trên thuộc tính.

</details>

<details>
<summary><b>Câu 2:</b> Thư viện nào thực sự chạy các luật đó trong Spring Boot?</summary>

Hibernate Validator, có trong `spring-boot-starter-validation`.

</details>

<details>
<summary><b>Câu 3:</b> Hibernate Validator có liên quan tới database không?</summary>

Không. Nó chỉ cùng nhà với Hibernate ORM, là một thư viện riêng.

</details>

<details>
<summary><b>Câu 4:</b> <code>@NotNull</code>, <code>@NotEmpty</code>, <code>@NotBlank</code> khác nhau thế nào?</summary>

`@NotNull` chỉ cấm `null`, `@NotEmpty` cấm thêm chuỗi hoặc danh sách rỗng, `@NotBlank` cấm cả chuỗi toàn khoảng trắng.

</details>

<details>
<summary><b>Câu 5:</b> <code>@Min(1000)</code> với giá trị <code>null</code> thì đạt hay không?</summary>

Đạt. Muốn bắt buộc phải thêm `@NotNull`.

</details>

<details>
<summary><b>Câu 6:</b> <code>@Valid</code> có tác dụng gì?</summary>

Bảo Spring kiểm tra tham số đó. Thiếu nó thì mọi nhãn trên DTO đều không được đọc.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao viết <code>List&lt;@Valid Item&gt;</code> chứ không chỉ <code>List&lt;Item&gt;</code>?</summary>

Để việc kiểm tra đi tiếp vào từng phần tử, nếu không thì chỉ kiểm tra bản thân danh sách.

</details>

<details>
<summary><b>Câu 8:</b> Việc kiểm tra diễn ra trước hay sau khi vào controller?</summary>

Trước. Sai thì phương thức controller không được gọi.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao dùng <code>Long</code> thay cho <code>long</code> trong DTO nhận vào?</summary>

Vì `Long` có thể là `null`, nhờ đó phân biệt được khách quên gửi với khách gửi số 0.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao luật đặt trên DTO chứ không trên entity?</summary>

DTO là nơi dữ liệu bên ngoài đi vào, và mỗi API có thể có luật khác nhau cho cùng một entity.

</details>

<details>
<summary><b>Câu 11:</b> <code>@Validated</code> trên <code>@ConfigurationProperties</code> để làm gì?</summary>

Để cấu hình sai thì ứng dụng không khởi động, báo rõ khóa nào sai.

</details>

<details>
<summary><b>Câu 12:</b> Một nhãn tự viết gồm những phần nào?</summary>

Một `@interface` có `@Constraint`, và một class cài đặt `ConstraintValidator`.

</details>

### Xử lý lỗi

<details>
<summary><b>Câu 13:</b> <code>@RestControllerAdvice</code> là gì?</summary>

Là một bean chứa các phương thức xử lý exception dùng chung cho mọi controller.

</details>

<details>
<summary><b>Câu 14:</b> <code>@ExceptionHandler(NotFoundException.class)</code> nghĩa là gì?</summary>

Khi có `NotFoundException` thoát ra từ controller thì gọi phương thức này để tạo câu trả lời.

</details>

<details>
<summary><b>Câu 15:</b> Có cả handler cho <code>NotFoundException</code> và cho <code>Exception</code> thì cái nào được gọi khi ném <code>NotFoundException</code>?</summary>

Cái cho `NotFoundException`, vì Spring chọn kiểu gần nhất.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao nên kế thừa <code>ResponseEntityExceptionHandler</code>?</summary>

Nó xử lý sẵn các lỗi của Spring MVC như 405, 415, JSON hỏng. Không có nó, handler bắt `Exception` sẽ biến chúng thành 500.

</details>

<details>
<summary><b>Câu 17:</b> Problem Details là gì?</summary>

Là chuẩn RFC 9457 quy định khuôn JSON báo lỗi, gồm `title`, `status`, `detail` cùng `type`, `instance` không bắt buộc, và các trường tự thêm.

</details>

<details>
<summary><b>Câu 18:</b> Content-Type của Problem Details là gì?</summary>

`application/problem+json`.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao không nên bắt <code>IllegalArgumentException</code> rồi trả 400?</summary>

Vì lỗi trong code của mình cũng ném nó, khi đó lỗi của mình bị báo thành lỗi của khách.

</details>

<details>
<summary><b>Câu 20:</b> Khi gặp lỗi không lường trước, nên trả gì cho khách?</summary>

Mã 500 kèm lời xin lỗi chung và một mã sự cố, không kèm chi tiết kỹ thuật.

</details>

<details>
<summary><b>Câu 21:</b> Mã sự cố dùng để làm gì?</summary>

Để khi khách báo lại, mình tìm đúng dòng log có đầy đủ stack trace.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao không trả <code>ex.getMessage()</code> của lỗi 500 cho khách?</summary>

Nó có thể lộ tên bảng, câu SQL, đường dẫn, là thông tin có ích cho kẻ tấn công.

</details>

<details>
<summary><b>Câu 23:</b> Exception ném trong filter có tới <code>@RestControllerAdvice</code> không?</summary>

Không, vì filter chạy ngoài `DispatcherServlet`, chưa tới controller.

</details>

### Chọn đúng mã

<details>
<summary><b>Câu 24:</b> Thiếu tên sản phẩm nên trả mã nào?</summary>

400, khách gửi dữ liệu sai.

</details>

<details>
<summary><b>Câu 25:</b> Tên sản phẩm bị trùng nên trả mã nào?</summary>

409, yêu cầu đúng hình dạng nhưng đụng với tình trạng hiện tại.

</details>

<details>
<summary><b>Câu 26:</b> Hỏi sản phẩm không tồn tại nên trả mã nào?</summary>

404.

</details>

<details>
<summary><b>Câu 27:</b> Khác nhau cốt lõi giữa 4xx và 5xx là gì?</summary>

4xx là khách cần sửa yêu cầu, 5xx là máy chủ cần sửa chính nó.

</details>

### Phòng thủ nhiều lớp

<details>
<summary><b>Câu 28:</b> Kể ba lớp kiểm tra dữ liệu và việc của từng lớp.</summary>

DTO kiểm tra hình dạng, service kiểm tra luật cần tra cứu, database bảo đảm điều không bao giờ được sai.

</details>

<details>
<summary><b>Câu 29:</b> Đã kiểm tra trùng tên ở service rồi, vì sao vẫn cần <code>UNIQUE</code>?</summary>

Vì hai yêu cầu cùng lúc có thể cùng thấy "chưa có" rồi cùng ghi, chỉ database mới chặn được.

</details>

<details>
<summary><b>Câu 30:</b> Trình duyệt đã kiểm tra rồi thì máy chủ có cần kiểm tra lại không?</summary>

Có, vì ai cũng gọi thẳng API được mà không qua trang web.

</details>

---

| [« Bài 11: Quan hệ và Flyway](./11-relationships-and-flyway.md) | [Về đầu trang](#bài-12-kiểm-tra-dữ-liệu-và-xử-lý-lỗi-validation-and-error-handling) | [Bài 13: Đơn hàng và transaction »](./13-orders-and-transactions.md) |
| :--- | :---: | ---: |
