# Bài 7: Spring MVC, từ request tới phương thức Java (Spring MVC)

> **Spring Boot · Căn bản · Bài 7/20**
>
> Bản thiết kế API đã có. Bài này biến phần "Sản phẩm" thành code chạy được: xem danh sách, xem một cái, thêm, sửa, xóa. Song song với việc gõ, bạn sẽ đi theo một request từ lúc nó chui vào `DispatcherServlet` tới lúc chữ JSON bay ra, để biết chính xác **ai** đổi chữ `"1"` thành số `1`, **ai** đổi JSON thành object, và khi lỗi thì lỗi ở chặng nào.

**Sau bài này bạn sẽ nắm được:**

- [x] Kể được năm chặng một request đi qua bên trong Spring MVC
- [x] Lấy dữ liệu từ đường dẫn, tham số, thân và header
- [x] Viết trọn bộ thêm, xem, sửa, xóa cho sản phẩm
- [x] Trả đúng mã 200, 201, 204, 404
- [x] Hiểu Jackson đổi object thành JSON theo luật nào
- [x] Biết vì sao dùng `ConcurrentHashMap` chứ không phải `HashMap` trong controller

**Bản đồ bài học:**

```mermaid
mindmap
  root((Spring MVC))
    Bên trong
      DispatcherServlet
      Bảng địa chỉ
      Đổi kiểu tham số
      Đổi JSON
    Nhận dữ liệu
      PathVariable
      RequestParam
      RequestBody
      RequestHeader
    Trả dữ liệu
      Object
      ResponseEntity
      Mã trạng thái
    CRUD sản phẩm
    Nhiều luồng
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Sau mỗi bước, gửi request bằng Postman và lưu vào Collection `Shop`. Cuối bài bạn có năm request, dùng lại suốt khóa.
> 2. Khi dạy, cho năm học viên đóng vai năm chặng ở mục 1, chuyền tay nhau một tờ giấy ghi request. Người nào nhận cũng phải nói to mình làm gì với nó.
> 3. Cố tình gửi JSON sai ở mục 5 và đọc log. Lỗi 400 là lỗi bạn sẽ gặp nhiều nhất khi làm việc với người viết giao diện.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 6: HTTP và REST](./06-http-and-rest.md), [Map](../../java-core/collections/13-map.md).
>
> **Về kết quả trong bài:** mọi lệnh và mọi kết quả đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, MySQL 8.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, project đang ở đâu](#trước-khi-bắt-đầu)**

1. [Bên trong Spring MVC](#1-bên-trong-spring-mvc)
2. [Thực hành, phần đọc](#2-thực-hành-phần-đọc)
3. [Thực hành, phần ghi](#3-thực-hành-phần-ghi)
4. [Lấy dữ liệu từ đâu?](#4-lấy-dữ-liệu-từ-đâu)
5. [Jackson đổi object thành JSON theo luật nào?](#5-jackson-đổi-object-thành-json-theo-luật-nào)
6. [Nhiều khách cùng lúc](#6-nhiều-khách-cùng-lúc)
7. [Nhìn lại code vừa viết](#7-nhìn-lại-code-vừa-viết)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Cửa hàng của An lớn lên thành một tòa nhà. Khách vào chỉ gặp **một quầy lễ tân** ngay cửa. Lễ tân không bán hàng, nhưng biết rất rõ:

- Nhìn tờ phiếu của khách, tra **sổ**: "Xem bàn phím thì lên phòng 101".
- Phiếu viết tiếng nước ngoài thì nhờ **người dịch** trước khi đưa lên phòng.
- Phòng 101 xử lý xong, lễ tân nhờ người dịch **dịch ngược lại**, đóng dấu kết quả, rồi trao cho khách.
- Phòng nào báo sự cố, lễ tân xin lỗi khách cho đúng phép.

Người trong phòng 101 chỉ lo chuyên môn. Họ không gặp khách, không biết ngoại ngữ, không biết cách đóng dấu.

![Lễ tân DispatcherServlet nhận mọi khách, tra sổ địa chỉ, nhờ người dịch, chuyển tới đúng phòng rồi trả kết quả](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-07-story.png)

Lễ tân là **`DispatcherServlet`**. Phòng 101 là phương thức trong controller của bạn.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`DispatcherServlet`** | Cửa duy nhất nhận mọi request rồi phân phát | Quầy lễ tân |
| **Handler** | Phương thức sẽ xử lý request này | Phòng 101 |
| **Mapping** | Ghép địa chỉ với handler | Cuốn sổ của lễ tân |
| **Binding** | Đổi dữ liệu dạng chữ thành tham số Java | Người dịch, chiều vào |
| **Serialize / deserialize** | Object thành JSON / JSON thành object | Dịch xuôi / dịch ngược |
| **CRUD** | Create, Read, Update, Delete | Thêm, xem, sửa, xóa |
| **`ResponseEntity`** | Gói gồm mã, header và thân | Phong bì ghi đủ thông tin |

### Project đang ở đâu?

| | |
| :--- | :--- |
| **Trước bài này** | Chưa có sản phẩm nào |
| **Sau bài này** | Đủ năm địa chỉ cho sản phẩm. Dữ liệu còn nằm trong bộ nhớ, tắt máy là mất |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 2, 3, 4 | Viết được trọn bộ CRUD |
| **Lần hai** | 1, 5, 6 | Hiểu đường đi bên trong, luật của Jackson, chuyện nhiều luồng |
| **Khi ôn phỏng vấn** | 7, 8, 9 | Kể được đường đi của request khi phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành).

---

## 1. Bên trong Spring MVC

### 1.1. Năm chặng

```mermaid
sequenceDiagram
    participant T as Tomcat
    participant D as DispatcherServlet
    participant M as HandlerMapping (cuốn sổ)
    participant A as HandlerAdapter (người dịch)
    participant C as ProductController
    T->>D: PUT /api/products/1, thân JSON
    D->>M: 1. ai lo địa chỉ này?
    M-->>D: ProductController.update
    D->>A: 2. gọi giúp phương thức đó
    Note over A: 3. chuẩn bị tham số:<br/>"1" thành long 1<br/>JSON thành ProductRequest
    A->>C: update(1, request)
    C-->>A: 4. trả về object Product
    Note over A: 5. Jackson đổi Product thành JSON
    A-->>D: xong
    D-->>T: 200 OK
```

| Chặng | Tên trong Spring | Nếu hỏng ở đây thì khách nhận |
| :---: | :--- | :--- |
| 1 | `HandlerMapping` | **404** không có địa chỉ, hoặc **405** sai method |
| 2 | `HandlerAdapter` | |
| 3 | `HandlerMethodArgumentResolver`, `HttpMessageConverter` | **400** dữ liệu sai dạng, **415** sai `Content-Type` |
| 4 | Code của bạn | **500** nếu ném lỗi không ai xử lý |
| 5 | `HttpMessageConverter` (Jackson) | **500** nếu object không đổi thành JSON được |

Bảng này là bản đồ gỡ lỗi. Thấy 400 thì biết ngay request **chưa vào tới** phương thức của mình, đặt điểm dừng trong đó cũng vô ích.

### 1.2. Cuốn sổ được viết lúc nào?

Lúc khởi động. Spring đi qua mọi bean có `@Controller`, đọc từng `@GetMapping`, `@PostMapping`, rồi ghi vào sổ. Muốn xem cuốn sổ, bật log chi tiết cho đúng class đó:

```text
	c.e.s.i.InfoController:
	{GET [/api/info]}: info()
	c.e.s.s.ShippingController:
	{GET [/api/shipping/options]}: options(long)
	{GET [/api/shipping/fee]}: fee(long,String)
	{ [/error]}: error(HttpServletRequest)
	{ [/error], produces [text/html]}: errorHtml(HttpServletRequest,HttpServletResponse)
```

Hai controller, mỗi dòng là một địa chỉ. Khi có khách thì chỉ tra sổ, không đọc annotation lại nữa, nên rất nhanh.

---

## 2. Thực hành, phần đọc

### 2.1. Bước 1: sản phẩm

Tạo class `product.Product` (chọn loại **Record**):

**Tạo file** `src/main/java/com/example/shop/product/Product.java`:

```java
package com.example.shop.product;

/** Một sản phẩm. Giá tính bằng đồng. */
public record Product(Long id, String name, long price, int stock) {
}
```

`id` là `Long` (có thể `null`) vì lúc mới tạo chưa có mã. `price` là `long`, `stock` là `int` vì chúng luôn phải có giá trị.

### 2.2. Bước 2: xem danh sách và xem một cái

**Tạo file** `src/main/java/com/example/shop/product/ProductController.java`:

```java
package com.example.shop.product;

import java.util.Collection;
import java.util.Map;
import java.util.concurrent.ConcurrentSkipListMap;
import java.util.concurrent.atomic.AtomicLong;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.server.ResponseStatusException;

@RestController
@RequestMapping("/api/products")                                    // (1) phần đầu chung cho cả class
public class ProductController {

    private final Map<Long, Product> products = new ConcurrentSkipListMap<>();     // (2) tạm giữ trong bộ nhớ
    private final AtomicLong nextId = new AtomicLong(1);

    public ProductController() {
        save("Bàn phím cơ", 890_000, 12);
        save("Chuột không dây", 250_000, 40);
        save("Tai nghe chụp tai", 450_000, 0);
    }

    private Product save(String name, long price, int stock) {
        long id = nextId.getAndIncrement();
        Product product = new Product(id, name, price, stock);
        products.put(id, product);
        return product;
    }

    @GetMapping                                                     // GET /api/products
    public Collection<Product> getAll() {
        return products.values();
    }

    @GetMapping("/{id}")                                            // (3) GET /api/products/1
    public Product getOne(@PathVariable long id) {
        return find(id);
    }

    private Product find(long id) {
        Product product = products.get(id);
        if (product == null) {
            throw new ResponseStatusException(HttpStatus.NOT_FOUND, "Không có sản phẩm số " + id);     // (4)
        }
        return product;
    }
}
```

| Số | Giải thích |
| :---: | :--- |
| 1 | Mọi địa chỉ trong class đều bắt đầu bằng `/api/products`, khỏi lặp lại |
| 2 | `ConcurrentSkipListMap` giữ thứ tự theo mã và an toàn khi nhiều khách cùng vào. Mục 6 nói kỹ |
| 3 | `{id}` là chỗ trống. `@PathVariable` lấy chữ ở chỗ đó, đổi thành `long` rồi đưa vào |
| 4 | Cách nhanh nhất để báo "trả mã này cho khách" |

Mặc định Spring Boot giấu lời nhắn lỗi khi trả về cho khách. Ở máy mình thì nên cho hiện, sửa `application-dev.yml`:

```yaml
spring:
  web:
    error:
      include-message: always      # máy mình: hiện lời nhắn lỗi trong response
```

```http
GET http://localhost:8080/api/products
```

**Trả về `200 OK`:**

```json
[
  {"id": 1, "name": "Bàn phím cơ", "price": 890000, "stock": 12},
  {"id": 2, "name": "Chuột không dây", "price": 250000, "stock": 40},
  {"id": 3, "name": "Tai nghe chụp tai", "price": 450000, "stock": 0}
]
```

```http
GET http://localhost:8080/api/products/2
```

**Trả về `200 OK`:**

```json
{"id": 2, "name": "Chuột không dây", "price": 250000, "stock": 40}
```

```http
GET http://localhost:8080/api/products/99
```

**Trả về `404 Not Found`:**

```json
{
  "timestamp": "2026-12-27T18:57:03.717Z",
  "status": 404,
  "error": "Not Found",
  "message": "Không có sản phẩm số 99",
  "path": "/api/products/99"
}
```

```http
GET http://localhost:8080/api/products/abc
```

**Trả về `400 Bad Request`:**

```json
{
  "timestamp": "2026-12-27T18:57:03.729Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Method parameter 'id': Failed to convert value of type 'java.lang.String' to required type 'long'; For input string: \"abc\"",
  "path": "/api/products/abc"
}
```

Hai lỗi cuối khác nhau ở chặng nào? `99` đổi ra số được, vào tới phương thức của bạn, **bạn** nói 404. `abc` không đổi ra số được, hỏng ngay chặng 3, phương thức của bạn không hề chạy.

---

## 3. Thực hành, phần ghi

### 3.1. Bước 3: thêm sản phẩm

Khách gửi JSON lên. Ta cần một object để hứng. **Đừng dùng lại `Product`:** khách không được tự chọn `id`. Tạo một record riêng cho dữ liệu gửi lên:

**Tạo file** `src/main/java/com/example/shop/product/ProductRequest.java`:

```java
package com.example.shop.product;

/** Dữ liệu khách gửi lên khi thêm hoặc sửa sản phẩm. Không có id: mã do hệ thống cấp. */
public record ProductRequest(String name, long price, int stock) {
}
```

Thêm phương thức vào cuối `ProductController`:

```java
    @PostMapping                                                    // POST /api/products
    public ResponseEntity<Product> create(@RequestBody ProductRequest request) {
        Product created = save(request.name(), request.price(), request.stock());
        URI location = URI.create("/api/products/" + created.id());
        return ResponseEntity.created(location).body(created);      // 201, kèm địa chỉ của cái vừa tạo
    }
```

Cần import thêm: `org.springframework.http.ResponseEntity`, `org.springframework.web.bind.annotation.PostMapping`, `org.springframework.web.bind.annotation.RequestBody`, `java.net.URI`.

- **`@RequestBody`**: "lấy thân của request, đổi từ JSON thành `ProductRequest`". Quên nhãn này là mọi trường đều rỗng.
- **`ResponseEntity`**: khi cần điều khiển cả mã và header, không chỉ thân. `created(...)` đặt mã 201 và header `Location`.

```http
POST http://localhost:8080/api/products
Content-Type: application/json

{ "name": "Màn hình 24 inch", "price": 2990000, "stock": 5 }
```

**Trả về `201 Created`:**

```http
HTTP/1.1 201 Created
Location: /api/products/4

{"id": 4, "name": "Màn hình 24 inch", "price": 2990000, "stock": 5}
```

### 3.2. Bước 4: sửa

Thêm vào cuối class `ProductController`, trước dấu `}` cuối cùng:

```java
    @PutMapping("/{id}")                                            // PUT /api/products/1
    public Product update(@PathVariable long id, @RequestBody ProductRequest request) {
        find(id);                                                   // không có thì 404
        Product updated = new Product(id, request.name(), request.price(), request.stock());
        products.put(id, updated);
        return updated;
    }
```

Cần import thêm: `org.springframework.web.bind.annotation.PutMapping`.

Một phương thức nhận dữ liệu từ **hai nơi**: `id` từ đường dẫn, phần còn lại từ thân.

### 3.3. Bước 5: xóa

Thêm vào cuối class `ProductController`, trước dấu `}` cuối cùng:

```java
    @DeleteMapping("/{id}")                                         // DELETE /api/products/1
    @ResponseStatus(HttpStatus.NO_CONTENT)                          // 204: xong, không có gì để trả về
    public void delete(@PathVariable long id) {
        find(id);
        products.remove(id);
    }
```

Cần import thêm: `org.springframework.web.bind.annotation.DeleteMapping`, `org.springframework.web.bind.annotation.ResponseStatus`.

`@ResponseStatus` là cách ngắn khi chỉ cần đổi mã, không cần header.

```http
PUT http://localhost:8080/api/products/1
Content-Type: application/json

{ "name": "Bàn phím cơ, đèn RGB", "price": 950000, "stock": 10 }
```

**Trả về `200 OK`:**

```json
{"id": 1, "name": "Bàn phím cơ, đèn RGB", "price": 950000, "stock": 10}
```

```http
DELETE http://localhost:8080/api/products/3
```

**Trả về `204 No Content`**, thân rỗng.

```http
GET http://localhost:8080/api/products
```

**Trả về `200 OK`:**

```json
[
  {"id": 1, "name": "Bàn phím cơ, đèn RGB", "price": 950000, "stock": 10},
  {"id": 2, "name": "Chuột không dây", "price": 250000, "stock": 40}
]
```

Trọn bộ **CRUD** đã xong. (Màn hình 24 inch lúc nãy đâu rồi? Ta vừa khởi động lại ứng dụng, mà dữ liệu nằm trong bộ nhớ.)

---

## 4. Lấy dữ liệu từ đâu?

| Nhãn | Lấy từ | Ví dụ |
| :--- | :--- | :--- |
| `@PathVariable` | Chỗ trống trên đường dẫn | `/products/{id}` |
| `@RequestParam` | Phần sau dấu `?` | `/products?page=2` |
| `@RequestBody` | Thân, dạng JSON | `{ "name": ... }` |
| `@RequestHeader` | Header | `Accept-Language: vi` |

**`@RequestParam` mặc định là bắt buộc.** Muốn tùy chọn thì có ba cách:

```java
@RequestParam(defaultValue = "0") int page          // không gửi thì coi như 0
@RequestParam(required = false) String keyword      // không gửi thì null
@RequestParam Optional<Long> category               // không gửi thì Optional.empty()
```

**Tên biến phải trùng tên trong địa chỉ.** `@PathVariable long id` ghép với `{id}` nhờ tên. Muốn khác thì ghi rõ: `@PathVariable("id") long productId`.

---

## 5. Jackson đổi object thành JSON theo luật nào?

### 5.1. Chiều ra: object thành JSON

- **Record:** mỗi thành phần thành một trường, theo đúng thứ tự khai báo.
- **Class thường:** mỗi phương thức `getXxx()` thành một trường `xxx`. Không có getter thì không có trường đó. Quên viết getter là nhận về `{}`.

Muốn can thiệp thì dán nhãn:

```java
public record Example(
        @JsonProperty("product_name") String name,       // đổi tên trong JSON
        @JsonIgnore String costPrice,                    // không bao giờ gửi ra ngoài
        LocalDateTime createdAt) {                       // tự thành "2026-12-28T09:30:00"
}
```

### 5.2. Chiều vào: JSON thành object

Gửi thử vài kiểu JSON "có vấn đề", và xem chuyện gì xảy ra:

**Thừa một trường lạ:**

```http
POST http://localhost:8080/api/products
Content-Type: application/json

{ "name": "Loa bluetooth", "price": 600000, "stock": 3, "color": "đỏ" }
```

**Trả về `201 Created`:**

```json
{"id": 4, "name": "Loa bluetooth", "price": 600000, "stock": 3}
```

`color` bị **bỏ qua** trong im lặng. Đây là chủ ý của Spring Boot: bên gửi thêm trường mới thì bên nhận cũ không bị hỏng.

**Thiếu trường chữ:**

```http
POST http://localhost:8080/api/products
Content-Type: application/json

{ "price": 600000, "stock": 3 }
```

**Trả về `201 Created`:**

```json
{"id": 5, "name": null, "price": 600000, "stock": 3}
```

`name` thành `null`, và **vẫn được lưu**. Một sản phẩm không tên đang nằm trong cửa hàng. Spring MVC chỉ lo **hình thức**, không biết sản phẩm thì phải có tên. Bài 12 sẽ thêm người gác cổng cho chuyện này.

**Thiếu trường số:**

```http
POST http://localhost:8080/api/products
Content-Type: application/json

{ "name": "Loa bluetooth" }
```

**Trả về `400 Bad Request`:**

```json
{
  "timestamp": "2026-12-27T18:57:12.622Z",
  "status": 400,
  "error": "Bad Request",
  "message": "JSON parse error: Cannot map `null` into type `long` (set `DeserializationFeature.FAIL_ON_NULL_FOR_PRIMITIVES` to 'false' to allow)",
  "path": "/api/products"
}
```

Lần này thì bị chặn: `long` là kiểu nguyên thủy, không chứa được `null`, nên Jackson từ chối. Nếu bạn khai báo `Long` thì nó lại thành `null` và lọt qua.

**Sai kiểu:**

```http
POST http://localhost:8080/api/products
Content-Type: application/json

{ "name": "Loa", "price": "sáu trăm nghìn", "stock": 3 }
```

**Trả về `400 Bad Request`:**

```json
{
  "timestamp": "2026-12-27T18:57:12.636Z",
  "status": 400,
  "error": "Bad Request",
  "message": "JSON parse error: Cannot deserialize value of type `long` from String \"sáu trăm nghìn\": not a valid `long` value",
  "path": "/api/products"
}
```

Chữ không đổi thành số được, hỏng ở chặng 3. Lý do chi tiết nằm trong **log** của ứng dụng:

```text
WARN  .w.s.m.s.DefaultHandlerExceptionResolver : Resolved [org.springframework.http.converter.HttpMessageNotReadableException: JSON parse error: Cannot deserialize value of type `long` from String "sáu trăm nghìn": not a valid `long` value]
```

**Sai cú pháp:** (thừa dấu phẩy)

```http
POST http://localhost:8080/api/products
Content-Type: application/json

{ "name": "Loa", "price": 600000, }
```

**Trả về `400 Bad Request`:**

```json
{
  "timestamp": "2026-12-27T18:57:12.993Z",
  "status": 400,
  "error": "Bad Request",
  "message": "JSON parse error: Unexpected character ('}' (code 125)): was expecting double-quote to start property name",
  "path": "/api/products"
}
```

> **Mẹo làm việc với người viết giao diện:** họ báo "API của bạn trả 400". Hãy mở log, tìm dòng `WARN` có `HttpMessageNotReadableException`. Dòng đó nói rõ trường nào, vị trí nào.

---

## 6. Nhiều khách cùng lúc

### 6.1. Mỗi request một luồng

Tomcat có sẵn một **bể luồng**, mặc định tối đa 200. Mỗi request được giao cho một luồng lo từ đầu tới cuối. Hai mươi khách vào cùng lúc là hai mươi luồng cùng chạy trong **một** object `ProductController` (nhớ lại [bài 4](./04-beans.md#4-một-object-cho-mọi-khách-cái-bẫy-lớn-nhất): bean là singleton).

Nhìn tận mắt tên luồng. Trong `getAll()`, thêm tạm dòng in tên luồng rồi gọi vài lần:

Trong `ProductController.java`, thay:

```java
        return products.values();
```

thành:

```java
        System.out.println(">>> " + Thread.currentThread().getName());
        return products.values();
```

```text
>>> http-nio-8080-exec-4
>>> http-nio-8080-exec-1
>>> http-nio-8080-exec-2
>>> http-nio-8080-exec-3
```

Bốn request, bốn luồng tên `http-nio-8080-exec-...` khác nhau. Chúng cùng đọc, cùng sửa **một** `Map`.

### 6.2. Vì sao không dùng `HashMap`?

`HashMap` không được thiết kế cho nhiều luồng cùng sửa: có thể mất dữ liệu, có thể ném lỗi khi đang duyệt. Vì vậy ta dùng:

| Dùng | Thay cho | Vì |
| :--- | :--- | :--- |
| `ConcurrentSkipListMap` | `HashMap`, `TreeMap` | An toàn khi nhiều luồng cùng sửa, và giữ thứ tự theo khóa |
| `AtomicLong` | `long nextId; nextId++` | `nextId++` thật ra là ba bước, hai luồng chen nhau là trùng mã |

Nhưng còn một lỗ hổng: `find(id)` rồi mới `products.put(...)` là **hai bước**. Giữa hai bước, người khác có thể đã xóa sản phẩm đó. Sửa đúng cho mọi trường hợp như vậy rất mệt. May là database được sinh ra để lo chuyện này. Từ bài 9, `Map` biến mất.

---

## 7. Nhìn lại code vừa viết

```text
81 dòng trong ProductController.java
```

Nó chạy tốt. Nhưng đếm thử xem class này đang ôm mấy việc:

1. Nói chuyện với web: địa chỉ, mã trạng thái, header.
2. Giữ luật: cấp mã, tìm không thấy thì báo lỗi.
3. Lưu trữ: cái `Map`.

Bài 9 đổi `Map` thành MySQL thì phải sửa class này. Bài 12 thêm luật kiểm tra cũng sửa class này. Bài 13, chức năng đặt hàng cần tìm sản phẩm và trừ kho, mà hàm `find` lại nằm trong một controller, gọi thế nào? **Bài 8 sẽ tách nó ra làm ba.**

```text
src/main/java/com/example/shop/product/
├── Product.java            # mới, một sản phẩm
├── ProductController.java  # mới, năm địa chỉ CRUD
└── ProductRequest.java     # mới, dữ liệu gửi lên
```

```bash
git add .
git commit -m "Bài 7: CRUD sản phẩm trong bộ nhớ"
```

---

## 8. Đoán kết quả

### 8.1. Quên `@RequestBody`

```java
@PostMapping
public ResponseEntity<Product> create(ProductRequest request) { ... }
```

Gửi JSON lên như cũ. Chuyện gì xảy ra?

<details>
<summary><b>Xem đáp án</b></summary>

Không có nhãn, Spring coi `ProductRequest` là object cần điền từ **tham số trên địa chỉ** (`?name=...&price=...`), và bỏ qua phần JSON. Vì `price` là `long` mà không ai gửi, bạn nhận lỗi 400, hoặc nếu dùng class thường thì mọi trường đều rỗng. Thấy dữ liệu gửi lên toàn `null` thì nghĩ tới nhãn này trước tiên.

</details>

### 8.2. Hai địa chỉ gần giống nhau

Có cả `@GetMapping("/{id}")` và `@GetMapping("/featured")`. Gọi `/api/products/featured` thì vào đâu?

<details>
<summary><b>Xem đáp án</b></summary>

Vào **`/featured`**. Spring ưu tiên địa chỉ **cụ thể** hơn địa chỉ có chỗ trống, không phụ thuộc cái nào viết trước.

</details>

### 8.3. Trả về `null`

`getOne` trả về `null` thay vì ném lỗi khi không tìm thấy. Khách nhận được gì?

<details>
<summary><b>Xem đáp án</b></summary>

**200 với thân rỗng.** Khách tưởng thành công, rồi giao diện hỏng ở đâu đó phía sau vì đọc vào khoảng trống. Vì vậy luôn báo 404 rõ ràng.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Gửi JSON mà mọi trường đều `null` | Quên `@RequestBody`, hoặc tên trường trong JSON khác tên trong record | So từng chữ, kể cả hoa thường |
| Trả về `{}` rỗng | Class thường không có getter | Dùng record, hoặc thêm getter |
| 415 `Content-Type 'text/plain' is not supported` | Postman đang để Body dạng Text | Chọn JSON |
| 405 khi gọi PUT, DELETE | Quên `/{id}` trên địa chỉ, hoặc quên nhãn `@PutMapping` | Xem header `Allow` trong response |
| 400 `Required request parameter ... is not present` | `@RequestParam` mặc định bắt buộc | Thêm `defaultValue` hoặc `required = false` |
| `Name for argument of type [long] not specified` | Biên dịch không giữ tên tham số | Dùng project cha của Spring Boot (đã bật sẵn), hoặc ghi rõ `@PathVariable("id")` |
| `StackOverflowError` khi trả JSON | Object A chứa B, B lại chứa A | Trả về record riêng, bài 8 và 11 |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **`DispatcherServlet`** nhận mọi request, tra bảng địa chỉ, chuẩn bị tham số, gọi phương thức, đổi kết quả thành JSON.
> - Bảng địa chỉ được dựng **một lần lúc khởi động**.
> - **400** hỏng trước khi vào phương thức của mình, **500** hỏng trong đó.
> - `@PathVariable` từ đường dẫn, `@RequestParam` từ sau dấu `?`, `@RequestBody` từ thân.
> - Trả object thì mặc định 200. Cần mã hay header khác thì dùng `ResponseEntity` hoặc `@ResponseStatus`.
> - Dữ liệu gửi lên dùng **class riêng**, không dùng chung với class dữ liệu.
> - Jackson bỏ qua trường lạ, trường chữ bị thiếu thành `null`. Nó không kiểm tra luật.
> - Mỗi request một luồng, cùng chạy trong một controller.

**Trả lời phỏng vấn trong 30 giây:** *"Request tới Tomcat rồi vào DispatcherServlet. Nó hỏi HandlerMapping xem phương thức controller nào khớp với địa chỉ và method. HandlerAdapter chuẩn bị tham số: đổi path variable, request param sang đúng kiểu, dùng HttpMessageConverter với Jackson để đổi JSON trong body thành object. Sau khi phương thức trả về, converter lại đổi object thành JSON và DispatcherServlet gửi response. Nếu có exception thì HandlerExceptionResolver xử lý, đó là chỗ @RestControllerAdvice can thiệp."*

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước rồi mới mở gợi ý. Cách của bạn khác lời giải mà chạy đúng thì vẫn đúng.

### 11.1. Dễ: Hàng còn trong kho

Thêm `GET /api/products/in-stock` trả về những sản phẩm còn hàng.

<details>
<summary><b>Gợi ý</b></summary>

Lọc bằng stream. Đừng lo trùng với `/{id}`: Spring ưu tiên địa chỉ cụ thể.

</details>

<details>
<summary><b>Lời giải</b></summary>

Thêm vào cuối class `ProductController`, trước dấu `}` cuối cùng:

```java
    @GetMapping("/in-stock")
    public List<Product> inStock() {
        return products.values().stream().filter(p -> p.stock() > 0).toList();
    }
```

Cần import thêm: `java.util.List`.

```http
GET http://localhost:8080/api/products/in-stock
```

**Trả về `200 OK`:**

```json
[
  {"id": 1, "name": "Bàn phím cơ", "price": 890000, "stock": 12},
  {"id": 2, "name": "Chuột không dây", "price": 250000, "stock": 40}
]
```

</details>

### 11.2. Vừa: Tìm theo khoảng giá

Cho `GET /api/products` nhận thêm hai tham số **tùy chọn** `min` và `max`. Không gửi thì trả hết như cũ.

<details>
<summary><b>Gợi ý</b></summary>

`defaultValue` của `min` là `0`. Còn `max` thì sao? `Long.MAX_VALUE` là một con số viết ra được: `9223372036854775807`. Hoặc dùng `Optional<Long>`.

</details>

<details>
<summary><b>Lời giải</b></summary>

Trong `ProductController.java`, thay:

```java
    public Collection<Product> getAll() {
        return products.values();
    }
```

thành:

```java
    public List<Product> getAll(@RequestParam(defaultValue = "0") long min, @RequestParam Optional<Long> max) {
        long upper = max.orElse(Long.MAX_VALUE);
        return products.values().stream()
                .filter(p -> p.price() >= min && p.price() <= upper)
                .toList();
    }
```

Cần import thêm: `java.util.List`, `java.util.Optional`, `org.springframework.web.bind.annotation.RequestParam`.

```http
GET http://localhost:8080/api/products?min=300000&max=900000
```

**Trả về `200 OK`:**

```json
[
  {"id": 1, "name": "Bàn phím cơ", "price": 890000, "stock": 12},
  {"id": 3, "name": "Tai nghe chụp tai", "price": 450000, "stock": 0}
]
```

Cách này lấy hết ra rồi mới lọc. Với ba sản phẩm thì không sao, với một triệu thì phải để database lọc. Bài 14 làm chuyện đó.

</details>

### 11.3. Khó: Tăng giảm kho

Thêm `PATCH /api/products/{id}/stock` nhận `{ "change": -2 }` để tăng hoặc giảm số hàng. Không được để kho âm: trả **409**. Hai mươi người cùng giảm một lúc vẫn phải đúng.

<details>
<summary><b>Gợi ý</b></summary>

"Đọc, kiểm tra, ghi" phải liền một mạch. `products.compute(id, (key, old) -> ...)` của `ConcurrentMap` bảo đảm điều đó cho từng khóa (với `ConcurrentHashMap`), và có thể ném lỗi bên trong.

</details>

<details>
<summary><b>Lời giải</b></summary>

Trong `ProductController.java`, thay:

```java
    private final Map<Long, Product> products = new ConcurrentSkipListMap<>();     // (2) tạm giữ trong bộ nhớ
```

thành:

```java
    private final Map<Long, Product> products = new ConcurrentHashMap<>();         // compute() của class này khóa theo từng mã
```

Cần import thêm: `java.util.concurrent.ConcurrentHashMap`.

Thêm vào cuối class `ProductController`, trước dấu `}` cuối cùng:

```java
    record StockChange(int change) {
    }

    @PatchMapping("/{id}/stock")
    public Product changeStock(@PathVariable long id, @RequestBody StockChange body) {
        find(id);
        return products.compute(id, (key, old) -> {                 // liền một mạch, không ai chen vào được
            int left = old.stock() + body.change();
            if (left < 0) {
                throw new ResponseStatusException(HttpStatus.CONFLICT, "Chỉ còn " + old.stock() + " cái");
            }
            return new Product(old.id(), old.name(), old.price(), left);
        });
    }
```

Cần import thêm: `org.springframework.web.bind.annotation.PatchMapping`.

```http
PATCH http://localhost:8080/api/products/1/stock
Content-Type: application/json

{ "change": -2 }
```

**Trả về `200 OK`:**

```json
{"id": 1, "name": "Bàn phím cơ", "price": 890000, "stock": 10}
```

```http
PATCH http://localhost:8080/api/products/1/stock
Content-Type: application/json

{ "change": -100 }
```

**Trả về `409 Conflict`:**

```json
{
  "timestamp": "2026-12-27T18:57:31.668Z",
  "status": 409,
  "error": "Conflict",
  "message": "Chỉ còn 10 cái",
  "path": "/api/products/1/stock"
}
```

Đây đúng là bài toán "không bán quá số hàng còn", thu nhỏ. Bài 13 giải lại nó với database, nơi mọi thứ thú vị hơn nhiều.

</details>

---

## 12. Câu hỏi ôn tập

### Bên trong

<details>
<summary><b>Câu 1:</b> <code>DispatcherServlet</code> làm gì?</summary>

Nhận mọi request vào ứng dụng, tìm phương thức phù hợp, gọi nó và gửi kết quả về cho khách.

</details>

<details>
<summary><b>Câu 2:</b> <code>HandlerMapping</code> là gì?</summary>

Là bảng ghép địa chỉ và method HTTP với phương thức Java.

</details>

<details>
<summary><b>Câu 3:</b> Bảng địa chỉ được dựng lúc nào?</summary>

Một lần lúc khởi động, bằng cách đọc các nhãn trên controller.

</details>

<details>
<summary><b>Câu 4:</b> Ai đổi chữ <code>"1"</code> trên đường dẫn thành số <code>long</code>?</summary>

Phần chuẩn bị tham số của Spring MVC, trước khi gọi phương thức.

</details>

<details>
<summary><b>Câu 5:</b> Ai đổi JSON trong thân thành object?</summary>

`HttpMessageConverter`, dùng thư viện Jackson.

</details>

<details>
<summary><b>Câu 6:</b> Nhận mã 400 thì phương thức của mình đã chạy chưa?</summary>

Thường là chưa. Dữ liệu sai dạng nên hỏng ở chặng chuẩn bị tham số.

</details>

<details>
<summary><b>Câu 7:</b> Sai địa chỉ và sai method khác nhau ở mã nào?</summary>

Sai địa chỉ là 404, đúng địa chỉ mà sai method là 405.

</details>

### Nhận dữ liệu

<details>
<summary><b>Câu 8:</b> <code>@PathVariable</code> và <code>@RequestParam</code> khác nhau thế nào?</summary>

`@PathVariable` lấy từ chỗ trống trên đường dẫn, `@RequestParam` lấy từ phần sau dấu hỏi.

</details>

<details>
<summary><b>Câu 9:</b> <code>@RequestBody</code> dùng để làm gì?</summary>

Lấy thân của request và đổi từ JSON thành object Java.

</details>

<details>
<summary><b>Câu 10:</b> Quên <code>@RequestBody</code> thì sao?</summary>

Spring điền object từ tham số trên địa chỉ, bỏ qua JSON, nên các trường bị rỗng hoặc báo lỗi 400.

</details>

<details>
<summary><b>Câu 11:</b> Làm sao để một <code>@RequestParam</code> không bắt buộc?</summary>

Dùng `defaultValue`, `required = false`, hoặc khai báo kiểu `Optional`.

</details>

<details>
<summary><b>Câu 12:</b> <code>@RequestMapping</code> trên class có tác dụng gì?</summary>

Đặt phần đầu chung cho mọi địa chỉ trong class.

</details>

<details>
<summary><b>Câu 13:</b> Có <code>/{id}</code> và <code>/featured</code>, gọi <code>/featured</code> thì vào đâu?</summary>

Vào `/featured`, vì địa chỉ cụ thể được ưu tiên hơn chỗ trống.

</details>

### Trả dữ liệu

<details>
<summary><b>Câu 14:</b> Trả về một object thì khách nhận mã gì?</summary>

Mặc định là 200, thân là JSON của object đó.

</details>

<details>
<summary><b>Câu 15:</b> Khi nào dùng <code>ResponseEntity</code>?</summary>

Khi cần tự đặt mã trạng thái hoặc header, ví dụ 201 kèm `Location`.

</details>

<details>
<summary><b>Câu 16:</b> <code>@ResponseStatus(HttpStatus.NO_CONTENT)</code> dùng cho việc gì?</summary>

Báo thành công mà không có nội dung trả về, thường dùng sau khi xóa.

</details>

<details>
<summary><b>Câu 17:</b> Trả về <code>null</code> khi không tìm thấy có gì không ổn?</summary>

Khách nhận 200 với thân rỗng và tưởng là thành công. Nên trả 404.

</details>

<details>
<summary><b>Câu 18:</b> <code>ResponseStatusException</code> dùng để làm gì?</summary>

Ném ra để báo cho khách một mã trạng thái cụ thể kèm lời nhắn.

</details>

<details>
<summary><b>Câu 19:</b> Header <code>Location</code> trong response 201 có nghĩa gì?</summary>

Cho biết địa chỉ của tài nguyên vừa được tạo.

</details>

### Jackson

<details>
<summary><b>Câu 20:</b> Jackson lấy những trường nào của một record để viết ra JSON?</summary>

Mọi thành phần của record, theo thứ tự khai báo.

</details>

<details>
<summary><b>Câu 21:</b> Class thường trả về <code>{}</code> rỗng là do đâu?</summary>

Không có phương thức getter nên Jackson không thấy trường nào.

</details>

<details>
<summary><b>Câu 22:</b> JSON gửi lên có trường lạ thì sao?</summary>

Trong Spring Boot, trường lạ bị bỏ qua, không báo lỗi.

</details>

<details>
<summary><b>Câu 23:</b> JSON thiếu một trường kiểu chữ thì sao?</summary>

Trường đó thành `null` và vẫn chạy tiếp. Muốn bắt buộc phải tự kiểm tra.

</details>

<details>
<summary><b>Câu 24:</b> Muốn một trường không bao giờ xuất hiện trong JSON thì làm gì?</summary>

Gắn `@JsonIgnore`, hoặc tốt hơn là trả về một class riêng không có trường đó.

</details>

<details>
<summary><b>Câu 25:</b> Xem lý do chi tiết của lỗi 400 ở đâu?</summary>

Trong log của ứng dụng, dòng WARN có tên lỗi như `HttpMessageNotReadableException`.

</details>

### Thiết kế và luồng

<details>
<summary><b>Câu 26:</b> Vì sao không dùng <code>Product</code> để hứng dữ liệu gửi lên?</summary>

Khách có thể tự đặt những trường không được phép như `id`. Class riêng chỉ có những gì khách được gửi.

</details>

<details>
<summary><b>Câu 27:</b> Mỗi request được xử lý bởi mấy luồng?</summary>

Một luồng lấy từ bể luồng của Tomcat, lo từ đầu tới cuối.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao không dùng <code>HashMap</code> để giữ sản phẩm trong controller?</summary>

Nhiều luồng cùng sửa một `HashMap` có thể mất dữ liệu hoặc ném lỗi. Phải dùng bản an toàn với nhiều luồng.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao dùng <code>AtomicLong</code> để cấp mã?</summary>

`nextId++` là ba bước, hai luồng chen nhau có thể cấp trùng mã.

</details>

<details>
<summary><b>Câu 30:</b> Controller viết trong bài này có vấn đề gì về thiết kế?</summary>

Nó ôm cả việc nói chuyện với web, giữ luật và lưu trữ, nên thay đổi nào cũng phải sửa nó và nơi khác không dùng lại được.

</details>

---

| [« Bài 6: HTTP và REST](./06-http-and-rest.md) | [Về đầu trang](#bài-7-spring-mvc-từ-request-tới-phương-thức-java-spring-mvc) | [Bài 8: Chia ba lớp »](./08-layered-architecture.md) |
| :--- | :---: | ---: |
