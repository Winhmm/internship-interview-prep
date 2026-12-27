# Bài 8: Chia ba lớp cho gọn (Layered Architecture)

> **Spring Boot · Căn bản · Bài 8/20**
>
> `ProductController` ở bài trước chạy đúng, nhưng ôm ba việc trong một class. Bài này không thêm chức năng nào cho sản phẩm. Ta **sắp xếp lại** nó thành ba lớp controller, service, repository, đúng cách mà hầu như mọi dự án Spring ở công ty đang làm. Bạn sẽ hiểu vì sao người ta chia như vậy, luật giữa các lớp là gì, và thấy ngay cái lợi: chức năng mới "tính trước giỏ hàng" dùng lại được mọi thứ có sẵn.

**Sau bài này bạn sẽ nắm được:**

- [x] Nói được mỗi lớp lo việc gì và **không được** biết điều gì
- [x] Tách một controller ôm đồm thành ba lớp, từng bước một
- [x] Hiểu DTO là gì, vì sao không trả thẳng dữ liệu bên trong ra ngoài
- [x] Tự tạo exception riêng cho nghiệp vụ
- [x] Sắp package theo chức năng
- [x] Viết chức năng tính trước giỏ hàng bằng cách ghép các service

**Bản đồ bài học:**

```mermaid
mindmap
  root((Ba lớp))
    Controller
      Nói chuyện với web
    Service
      Giữ luật
    Repository
      Lo lưu trữ
    DTO
      Dữ liệu vào
      Dữ liệu ra
    Luật
      Đi một chiều
      Không nhảy lớp
    Package
      Theo chức năng
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Làm từng bước và **chạy lại năm request** trong Postman sau mỗi bước. Kết quả phải y như cũ. Sắp lại code mà kết quả đổi là đã làm hỏng.
> 2. Khi dạy, viết hai mươi dòng code lẫn lộn lên bảng, cho học viên tô ba màu: web, luật, lưu trữ. Tô xong là ra ba class.
> 3. Khi phân vân đặt đoạn code ở đâu, hãy hỏi: "nếu mai làm thêm ứng dụng dòng lệnh, không có web, thì đoạn này còn cần không?". Còn cần thì nó thuộc service.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 7: Spring MVC](./07-spring-mvc.md), [Bài 4: Bean](./04-beans.md).
>
> **Về kết quả trong bài:** mọi lệnh và mọi kết quả đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, MySQL 8.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, project đang ở đâu](#trước-khi-bắt-đầu)**

1. [Ba lớp, ba lý do để thay đổi](#1-ba-lớp-ba-lý-do-để-thay-đổi)
2. [Thực hành: tách ra từng lớp](#2-thực-hành-tách-ra-từng-lớp)
3. [DTO: vì sao không trả thẳng Product?](#3-dto-vì-sao-không-trả-thẳng-product)
4. [Sắp package: theo chức năng hay theo lớp?](#4-sắp-package-theo-chức-năng-hay-theo-lớp)
5. [Thực hành: tính trước giỏ hàng](#5-thực-hành-tính-trước-giỏ-hàng)
6. [Kiểm thử thử một chút](#6-kiểm-thử-thử-một-chút)
7. [Nhìn lại và lưu](#7-nhìn-lại-và-lưu)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Ngày đầu mở cửa, An làm hết: đón khách, tính giá, chạy xuống kho lấy hàng. Một ngày năm khách thì ổn.

Khi đông khách, An chia việc:

- **Bình ở quầy.** Nói chuyện với khách, ghi phiếu, trả lời lịch sự. Bình không biết hàng để ở kệ nào, cũng không tự ý giảm giá.
- **Chi ở phòng giữa.** Giữ mọi luật của cửa hàng: giá, khuyến mãi, còn hàng không. Chi không gặp khách.
- **Dũng ở kho.** Chỉ biết cất và lấy. Dũng không hỏi vì sao.

Một tháng sau, cửa hàng nhận thêm đơn **qua điện thoại**. Chỉ cần thêm một người trực máy, và người đó hỏi **Chi**, đúng như Bình vẫn hỏi. Kho chuyển sang nhà mới, chỉ **Dũng** phải học lại đường đi.

![Bình ở quầy nói chuyện với khách, Chi ở giữa giữ luật, Dũng ở kho cất và lấy; thêm người trực điện thoại thì chỉ cần hỏi Chi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-08-story.png)

Bình là **controller**, Chi là **service**, Dũng là **repository**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Layer (lớp, tầng)** | Nhóm class cùng lo một loại việc | Bộ phận trong cửa hàng |
| **Business logic (nghiệp vụ)** | Luật của cửa hàng, có hay không có web vẫn đúng | "Hết hàng thì không bán" |
| **DTO** | Data Transfer Object: object chỉ để chở dữ liệu qua ranh giới | Tờ phiếu đưa cho khách |
| **Refactor** | Sắp xếp lại code mà kết quả không đổi | Dọn kho, hàng vẫn đủ |
| **Coupling (dính nhau)** | Sửa bên này phải sửa theo bên kia | Hai cái ghế đóng liền nhau |

### Project đang ở đâu?

| | |
| :--- | :--- |
| **Trước bài này** | `ProductController` ôm hết, 81 dòng |
| **Sau bài này** | Ba lớp rõ ràng, có DTO, có exception riêng, thêm `/api/checkout/preview` tính trước giỏ hàng |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Tách được một controller thành ba lớp |
| **Lần hai** | 4, 5, 6 | Hiểu DTO, cách sắp package, cách các service gọi nhau |
| **Khi ôn phỏng vấn** | 7, 8, 9 | Trả lời câu "vì sao phải chia ba lớp?" |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành).

---

## 1. Ba lớp, ba lý do để thay đổi

### 1.1. Vì sao lại là ba?

Nhìn lại `ProductController` và hỏi: *chuyện gì có thể khiến tôi phải sửa class này?*

| Chuyện xảy ra | Thuộc về |
| :--- | :--- |
| Người viết giao diện muốn đổi tên trường trong JSON | Web |
| An muốn giá tối thiểu là 1.000 đồng | Luật |
| Chuyển từ `Map` sang MySQL | Lưu trữ |

Ba lý do khác hẳn nhau, tới từ ba người khác nhau, vào ba lúc khác nhau. Để chung một chỗ thì sửa cái này dễ làm hỏng cái kia. Đó là nguyên tắc **một class chỉ nên có một lý do để thay đổi** ([bài SOLID](../../java-core/oop/15-solid.md)).

### 1.2. Mỗi lớp biết gì và không được biết gì

```mermaid
flowchart TD
    K["Khách (HTTP, JSON)"] --> C
    C["Controller<br/>địa chỉ, mã trạng thái, JSON"] --> S["Service<br/>luật của cửa hàng"]
    S --> R["Repository<br/>cất và lấy dữ liệu"]
    R --> D[("Map, sau này là MySQL")]
```

| Lớp | Lo việc | **Không được** biết |
| :--- | :--- | :--- |
| **Controller** `@RestController` | Đọc request, gọi service, chọn mã trạng thái | Luật tính toán, dữ liệu nằm ở đâu |
| **Service** `@Service` | Mọi luật, phối hợp các bước | HTTP, JSON, mã trạng thái, câu SQL |
| **Repository** `@Repository` | Lưu, tìm, xóa | Luật, HTTP |

**Hai luật giữa các lớp:**

1. **Đi một chiều từ trên xuống.** Controller gọi service, service gọi repository. Không bao giờ ngược lại.
2. **Không nhảy lớp.** Controller không gọi thẳng repository, nếu không luật ở service bị bỏ qua.

---

## 2. Thực hành: tách ra từng lớp

Làm từ **dưới lên**: thứ được cần thì làm trước.

### 2.1. Bước 1: repository, lo cất và lấy

**Tạo file** `src/main/java/com/example/shop/product/ProductRepository.java`:

```java
package com.example.shop.product;

import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.concurrent.ConcurrentSkipListMap;
import java.util.concurrent.atomic.AtomicLong;

import org.springframework.stereotype.Repository;

/** Kho sản phẩm. Bài 9 sẽ thay ruột bằng MySQL, còn các phương thức giữ nguyên. */
@Repository
public class ProductRepository {

    private final Map<Long, Product> products = new ConcurrentSkipListMap<>();
    private final AtomicLong nextId = new AtomicLong(1);

    public List<Product> findAll() {
        return List.copyOf(products.values());
    }

    public Optional<Product> findById(long id) {
        return Optional.ofNullable(products.get(id));               // có thể không có, nói thẳng bằng kiểu dữ liệu
    }

    public Product save(Product product) {
        Product toSave = product.id() != null ? product
                : new Product(nextId.getAndIncrement(), product.name(), product.price(), product.stock());
        products.put(toSave.id(), toSave);
        return toSave;
    }

    public void deleteById(long id) {
        products.remove(id);
    }
}
```

Để ý `findById` trả về **`Optional`**: "có thể có, có thể không". Repository không quyết định "không có thì sao", vì đó là chuyện của luật ([bài Optional](../../java-core/lambda-and-streams/08-optional.md)).

Tên các phương thức `findAll`, `findById`, `save`, `deleteById` không phải đặt bừa. Bài 10, Spring Data sẽ cho sẵn đúng những tên này, và ta gần như không phải sửa gì.

### 2.2. Bước 2: exception của riêng mình

Service cần báo "không có sản phẩm này". Trước đây ta dùng `ResponseStatusException` kèm mã 404. Nhưng service **không được biết** về HTTP. Tạo một exception nói đúng chuyện nghiệp vụ:

**Tạo file** `src/main/java/com/example/shop/common/NotFoundException.java`:

```java
package com.example.shop.common;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.ResponseStatus;

/** Hỏi một thứ không có trong cửa hàng. */
@ResponseStatus(HttpStatus.NOT_FOUND)                               // nếu lọt ra tới web thì là 404
public class NotFoundException extends RuntimeException {

    public NotFoundException(String what, Object id) {
        super("Không tìm thấy " + what + " số " + id);
    }
}
```

`@ResponseStatus` ở đây là lời dặn dành cho **phần web**. Service chỉ ném `NotFoundException` mà không quan tâm nó thành mã gì. (Bài 12 dọn luôn nhãn này sang một nơi chuyên trách.)

### 2.3. Bước 3: dữ liệu trả ra

**Tạo file** `src/main/java/com/example/shop/product/ProductResponse.java`:

```java
package com.example.shop.product;

/** Những gì khách được thấy về một sản phẩm. */
public record ProductResponse(Long id, String name, long price, int stock, boolean available) {

    public static ProductResponse from(Product product) {
        return new ProductResponse(product.id(), product.name(), product.price(), product.stock(),
                product.stock() > 0);
    }
}
```

Hiện giờ nó gần giống `Product`, chỉ thêm `available` cho giao diện dễ dùng. Vì sao vẫn phải có class riêng thì mục 3 trả lời.

### 2.4. Bước 4: service, nơi giữ luật

**Tạo file** `src/main/java/com/example/shop/product/ProductService.java`:

```java
package com.example.shop.product;

import java.util.List;

import com.example.shop.common.NotFoundException;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

@Service
public class ProductService {

    private static final Logger log = LoggerFactory.getLogger(ProductService.class);

    private final ProductRepository repository;

    public ProductService(ProductRepository repository) {
        this.repository = repository;
    }

    public List<ProductResponse> getAll() {
        return repository.findAll().stream().map(ProductResponse::from).toList();
    }

    public ProductResponse getById(long id) {
        return ProductResponse.from(find(id));
    }

    public ProductResponse create(ProductRequest request) {
        Product saved = repository.save(new Product(null, request.name(), request.price(), request.stock()));
        log.info("Thêm sản phẩm {}: {}", saved.id(), saved.name());
        return ProductResponse.from(saved);
    }

    public ProductResponse update(long id, ProductRequest request) {
        find(id);
        Product saved = repository.save(new Product(id, request.name(), request.price(), request.stock()));
        return ProductResponse.from(saved);
    }

    public void delete(long id) {
        find(id);
        repository.deleteById(id);
        log.info("Xóa sản phẩm {}", id);
    }

    private Product find(long id) {
        return repository.findById(id).orElseThrow(() -> new NotFoundException("sản phẩm", id));
    }
}
```

Đọc lại từ đầu tới cuối: có chữ nào về HTTP không? Không. Lấy class này sang một ứng dụng dòng lệnh vẫn dùng được nguyên vẹn.

### 2.5. Bước 5: controller gầy đi

**Sửa file** `src/main/java/com/example/shop/product/ProductController.java`, nội dung đầy đủ:

```java
package com.example.shop.product;

import java.net.URI;
import java.util.List;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductService service;

    public ProductController(ProductService service) {
        this.service = service;
    }

    @GetMapping
    public List<ProductResponse> getAll() {
        return service.getAll();
    }

    @GetMapping("/{id}")
    public ProductResponse getOne(@PathVariable long id) {
        return service.getById(id);
    }

    @PostMapping
    public ResponseEntity<ProductResponse> create(@RequestBody ProductRequest request) {
        ProductResponse created = service.create(request);
        return ResponseEntity.created(URI.create("/api/products/" + created.id())).body(created);
    }

    @PutMapping("/{id}")
    public ProductResponse update(@PathVariable long id, @RequestBody ProductRequest request) {
        return service.update(id, request);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable long id) {
        service.delete(id);
    }
}
```

Mỗi phương thức chỉ còn một, hai dòng: nhận, gọi, trả. Controller dài và nhiều `if` là dấu hiệu luật đang rò rỉ lên trên.

### 2.6. Bước 6: dữ liệu mẫu

Ba sản phẩm ban đầu trước nằm trong constructor của controller. Chuyển nó sang một bean chỉ có ở máy mình, đúng như [bài 5](./05-auto-configuration.md#64-bật-tắt-cả-một-bean) đã hẹn:

**Tạo file** `src/main/java/com/example/shop/common/SampleData.java`:

```java
package com.example.shop.common;

import com.example.shop.product.ProductRequest;
import com.example.shop.product.ProductService;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.context.annotation.Profile;
import org.springframework.stereotype.Component;

@Component
@Profile("dev")                                                    // chỉ có khi chạy với profile dev
public class SampleData implements ApplicationRunner {

    private final ProductService products;

    public SampleData(ProductService products) {
        this.products = products;
    }

    @Override
    public void run(ApplicationArguments args) {
        products.create(new ProductRequest("Bàn phím cơ", 890_000, 12));
        products.create(new ProductRequest("Chuột không dây", 250_000, 40));
        products.create(new ProductRequest("Tai nghe chụp tai", 450_000, 0));
    }
}
```

### 2.7. Bước 7: chạy lại, mọi thứ phải như cũ

```http
GET http://localhost:8080/api/products
```

**Trả về `200 OK`:**

```json
[
  {"id": 1, "name": "Bàn phím cơ", "price": 890000, "stock": 12, "available": true},
  {"id": 2, "name": "Chuột không dây", "price": 250000, "stock": 40, "available": true},
  {"id": 3, "name": "Tai nghe chụp tai", "price": 450000, "stock": 0, "available": false}
]
```

```http
GET http://localhost:8080/api/products/99
```

**Trả về `404 Not Found`:**

```json
{
  "timestamp": "2026-12-27T18:57:36.295Z",
  "status": 404,
  "error": "Not Found",
  "message": "Không tìm thấy sản phẩm số 99",
  "path": "/api/products/99"
}
```

Chạy đủ cả năm request đã lưu trong Postman. Ngoài trường `available` mới, kết quả giống hệt bài 7. Đó là **refactor**: bên trong đổi hẳn, bên ngoài không ai hay.

---

## 3. DTO: vì sao không trả thẳng `Product`?

### 3.1. Thử làm "cho nhanh"

An muốn lưu thêm **giá nhập** để biết lời bao nhiêu. Bạn thêm trường `costPrice` vào `Product`. Nếu controller trả thẳng `Product`:

**Trả về `200 OK`:**

```json
{"id": 1, "name": "Bàn phím cơ", "price": 890000, "costPrice": 510000, "stock": 12}
```

Mọi khách hàng giờ biết cái bàn phím An nhập có 510.000 mà bán 890.000. **Không có lỗi nào hiện ra.** Bạn chỉ thêm một trường vào class dữ liệu, và nó tự chảy ra ngoài.

### 3.2. Ba class cho một thứ

| Class | Chiều | Chứa gì |
| :--- | :--- | :--- |
| `ProductRequest` | Từ khách vào | Những gì khách **được phép gửi**. Không có `id` |
| `Product` | Nằm bên trong | Mọi thứ hệ thống cần |
| `ProductResponse` | Từ hệ thống ra | Những gì khách **được phép thấy**, thêm trường tiện dùng |

![ProductRequest đi vào, Product nằm trong, ProductResponse đi ra, giá nhập bị giữ lại bên trong](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-08-dto.png)

Hai class ở hai đầu gọi là **DTO**. Chúng là hợp đồng với bên ngoài. `Product` ở giữa thì bạn sửa thoải mái mà hợp đồng không đổi.

**Có dài dòng không?** Có, nhất là khi chúng gần giống nhau. Nhưng nhờ `record`, mỗi cái chỉ vài dòng. Và từ bài 10 trở đi, khi `Product` thành class gắn với database, trả thẳng nó ra ngoài còn gây thêm hai lỗi nữa. Tập thói quen từ bây giờ.

### 3.3. Đổi qua lại ở đâu?

Ta đổi ở **service**: nhận `ProductRequest`, trả `ProductResponse`. `Product` không bao giờ ra khỏi service. Có nhóm lại đổi ở controller, cũng được, miễn là cả nhóm thống nhất.

---

## 4. Sắp package: theo chức năng hay theo lớp?

Có hai cách, và bạn sẽ gặp cả hai:

```text
Theo lớp                              Theo chức năng (project này)
com.example.shop                      com.example.shop
├── controller                        ├── product
│   ├── ProductController             │   ├── ProductController
│   └── OrderController               │   ├── ProductService
├── service                           │   ├── ProductRepository
│   ├── ProductService                │   └── Product
│   └── OrderService                  ├── order
└── repository                        │   ├── OrderController
    ├── ProductRepository             │   ├── OrderService
    └── OrderRepository               │   └── OrderRepository
                                      └── shipping
```

| | Theo lớp | Theo chức năng |
| :--- | :--- | :--- |
| Sửa một chức năng | Mở ba package | Mở **một** package |
| Project có 40 chức năng | Mỗi package 40 file | Mỗi package vài file |
| Nhìn vào biết hệ thống làm gì | Không, chỉ biết nó dùng Spring | Biết ngay: bán hàng, giao hàng |

Khóa này dùng cách thứ hai. Đồ án môn học hay dùng cách thứ nhất, không sai, chỉ khó quản lý khi lớn lên.

---

## 5. Thực hành: tính trước giỏ hàng

Giờ thu hoạch thành quả. Yêu cầu mới: khách đang có giỏ hàng, muốn biết **tổng cộng bao nhiêu** trước khi đặt. Cần: giá từng sản phẩm (có `ProductService`), phí giao (có `ShippingService`).

### 5.1. Dữ liệu vào và ra

**Tạo file** `src/main/java/com/example/shop/checkout/CheckoutRequest.java`:

```java
package com.example.shop.checkout;

import java.util.List;

/** Giỏ hàng khách gửi lên. Chú ý: KHÔNG có giá. */
public record CheckoutRequest(List<Item> items, String shippingMethod) {

    public record Item(long productId, int quantity) {
    }
}
```

**Tạo file** `src/main/java/com/example/shop/checkout/CheckoutPreview.java`:

```java
package com.example.shop.checkout;

import java.util.List;

public record CheckoutPreview(List<Line> lines, long subtotal, long shippingFee, long total) {

    public record Line(long productId, String name, long unitPrice, int quantity, long amount) {
    }
}
```

Khách chỉ gửi **mã và số lượng**. Giá do hệ thống tự tra. Nhận giá từ khách là mời người ta sửa thành `1`.

### 5.2. Service ghép hai service

**Tạo file** `src/main/java/com/example/shop/checkout/CheckoutService.java`:

```java
package com.example.shop.checkout;

import java.util.List;

import com.example.shop.checkout.CheckoutPreview.Line;
import com.example.shop.product.ProductResponse;
import com.example.shop.product.ProductService;
import com.example.shop.shipping.ShippingService;
import org.springframework.stereotype.Service;

@Service
public class CheckoutService {

    private final ProductService products;
    private final ShippingService shipping;

    public CheckoutService(ProductService products, ShippingService shipping) {
        this.products = products;
        this.shipping = shipping;
    }

    public CheckoutPreview preview(CheckoutRequest request) {
        List<Line> lines = request.items().stream().map(this::toLine).toList();
        long subtotal = lines.stream().mapToLong(Line::amount).sum();
        long fee = shipping.fee(request.shippingMethod(), subtotal);
        return new CheckoutPreview(lines, subtotal, fee, subtotal + fee);
    }

    private Line toLine(CheckoutRequest.Item item) {
        ProductResponse product = products.getById(item.productId());       // không có thì NotFoundException, khỏi lo
        return new Line(product.id(), product.name(), product.price(), item.quantity(),
                product.price() * item.quantity());
    }
}
```

**Tạo file** `src/main/java/com/example/shop/checkout/CheckoutController.java`:

```java
package com.example.shop.checkout;

import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class CheckoutController {

    private final CheckoutService service;

    public CheckoutController(CheckoutService service) {
        this.service = service;
    }

    @PostMapping("/api/checkout/preview")
    public CheckoutPreview preview(@RequestBody CheckoutRequest request) {
        return service.preview(request);
    }
}
```

```http
POST http://localhost:8080/api/checkout/preview
Content-Type: application/json

{
  "items": [ { "productId": 1, "quantity": 1 }, { "productId": 2, "quantity": 2 } ],
  "shippingMethod": "express"
}
```

**Trả về `200 OK`:**

```json
{
  "lines": [
    {"productId": 1, "name": "Bàn phím cơ", "unitPrice": 890000, "quantity": 1, "amount": 890000},
    {"productId": 2, "name": "Chuột không dây", "unitPrice": 250000, "quantity": 2, "amount": 500000}
  ],
  "subtotal": 1390000,
  "shippingFee": 60000,
  "total": 1450000
}
```

```http
POST http://localhost:8080/api/checkout/preview
Content-Type: application/json

{ "items": [ { "productId": 77, "quantity": 1 } ], "shippingMethod": "standard" }
```

**Trả về `404 Not Found`:**

```json
{
  "timestamp": "2026-12-27T18:57:45.339Z",
  "status": 404,
  "error": "Not Found",
  "message": "Không tìm thấy sản phẩm số 77",
  "path": "/api/checkout/preview"
}
```

Bạn không viết dòng nào để báo 404 trong `CheckoutService`. `ProductService` đã ném `NotFoundException`, nó bay thẳng ra ngoài và thành 404. Nếu mọi thứ còn nằm trong `ProductController` như bài 7, muốn làm chức năng này phải chép code.

> **Vì sao dùng POST cho một việc chỉ "tính", không tạo gì?** Vì giỏ hàng là một danh sách có cấu trúc, không nhét gọn lên địa chỉ được. Đây là ngoại lệ thường gặp và được chấp nhận.

### 5.3. Ai gọi ai?

```mermaid
flowchart TD
    CC[CheckoutController] --> CS[CheckoutService]
    PC[ProductController] --> PS[ProductService]
    CS --> PS
    CS --> SS[ShippingService]
    SC[ShippingController] --> SS
    PS --> PR[ProductRepository]
```

Muốn dùng dữ liệu của chức năng khác thì gọi **service** của nó, đừng chạm vào repository của nó. Service là cánh cửa có người gác, repository là cửa sau.

---

## 6. Kiểm thử thử một chút

Lợi ích thứ ba của việc chia lớp: thử được phần luật mà không cần khởi động gì.

```java
ProductRepository repository = new ProductRepository();
ProductService service = new ProductService(repository);

long id = service.create(new ProductRequest("Bút", 5_000, 3)).id();
System.out.println(service.getById(id).available());          // true

try {
    service.getById(999);
} catch (NotFoundException e) {
    System.out.println(e.getMessage());                       // Không tìm thấy sản phẩm số 999
}
```

Chạy trong vài mili giây. Không Tomcat, không HTTP. Bài 19 biến ý này thành bộ kiểm thử tự động.

---

## 7. Nhìn lại và lưu

```text
src/main/java/com/example/shop/
├── checkout/
│   ├── CheckoutController.java  # mới
│   ├── CheckoutPreview.java     # mới
│   ├── CheckoutRequest.java     # mới
│   └── CheckoutService.java     # mới, ghép product và shipping
├── common/
│   ├── NotFoundException.java   # mới, thành 404
│   ├── SampleData.java          # mới, chỉ có ở profile dev
│   ├── ShopProperties.java
│   ├── StartupReport.java
│   └── TimeConfig.java
├── info/
│   └── InfoController.java
├── product/
│   ├── Product.java             # bên trong
│   ├── ProductController.java   # sửa, chỉ nói chuyện với web
│   ├── ProductRepository.java   # mới, cất và lấy
│   ├── ProductRequest.java      # khách gửi lên
│   ├── ProductResponse.java     # mới, khách nhận về
│   └── ProductService.java      # mới, luật
├── shipping/
│   ├── ExpressShippingPolicy.java
│   ├── PickupShippingPolicy.java
│   ├── ShippingController.java
│   ├── ShippingPolicy.java
│   ├── ShippingService.java
│   └── StandardShippingPolicy.java
└── ShopApplication.java
```

```bash
git add .
git commit -m "Bài 8: chia ba lớp, DTO, tính trước giỏ hàng"
```

**Khi nào thì ba lớp là thừa?** Một ứng dụng chỉ vài địa chỉ, không có luật gì, service chỉ chuyển tiếp lời gọi: khi đó viết gọn trong một, hai class cũng chẳng sao. Nhưng ứng dụng thật luôn lớn lên, và cả đội quen nhìn ba lớp, nên phần lớn dự án cứ chia ngay từ đầu.

---

## 8. Đoán kết quả

### 8.1. Đặt luật nhầm chỗ

"Giá tối thiểu 1.000 đồng" được kiểm tra trong `ProductController`. Sau này có thêm chức năng nhập sản phẩm từ file Excel, gọi thẳng `ProductService.create`. Chuyện gì xảy ra?

<details>
<summary><b>Xem đáp án</b></summary>

Sản phẩm giá 0 đồng lọt vào qua đường Excel. Luật đặt ở controller chỉ canh được cửa web. Luật phải nằm ở **service**, nơi mọi con đường đều đi qua.

</details>

### 8.2. Khách gửi `id`

Khách gửi `POST /api/products` với `{ "id": 1, "name": "Hàng giả", "price": 1, "stock": 1 }`. Sản phẩm số 1 có bị ghi đè không?

<details>
<summary><b>Xem đáp án</b></summary>

**Không.** `ProductRequest` không có trường `id` nên Jackson bỏ qua. Service luôn tạo `new Product(null, ...)`, kho cấp mã mới. Nếu dùng chung class `Product` để hứng thì sản phẩm số 1 đã bị thay. Đây là một lỗ hổng bảo mật có tên hẳn hoi: *mass assignment*.

</details>

### 8.3. Chạy không có profile

Chạy ứng dụng mà quên bật profile `dev`. `GET /api/products` trả về gì?

<details>
<summary><b>Xem đáp án</b></summary>

**`[]`**, danh sách rỗng với mã 200. Bean `SampleData` có `@Profile("dev")` nên không được tạo. Thấy dữ liệu mẫu biến mất thì kiểm tra dòng `The following 1 profile is active` trong log.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng hoặc thói quen | Hậu quả | Cách sửa |
| :--- | :--- | :--- |
| Controller gọi thẳng repository | Bỏ qua mọi luật ở service | Luôn qua service |
| Service nhận `HttpServletRequest` hoặc trả `ResponseEntity` | Dính chặt vào web, không dùng lại được | Chỉ nhận và trả dữ liệu |
| Trả thẳng class dữ liệu bên trong ra JSON | Lộ thông tin, đổi bên trong là vỡ hợp đồng | Dùng DTO |
| Service chỉ có một dòng chuyển tiếp ở mọi phương thức | Có thể luật đang nằm nhầm trên controller | Rà lại controller |
| Repository ném lỗi "hết hàng" | Luật nằm nhầm ở lớp lưu trữ | Trả `Optional` hoặc số liệu, để service quyết |
| Hai service gọi vòng quanh nhau | Vòng lặp phụ thuộc, không khởi động được | Tách phần chung ra ([bài 4](./04-beans.md#6-vòng-lặp-phụ-thuộc)) |
| Một `ProductService` hai nghìn dòng | Khó đọc, khó sửa | Tách theo nhóm việc |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **Controller** nói chuyện với web, **service** giữ luật, **repository** lo lưu trữ.
> - Gọi **một chiều từ trên xuống**, không nhảy lớp.
> - Service **không biết** HTTP. Nó ném exception nghiệp vụ như `NotFoundException`.
> - **DTO** là hợp đồng với bên ngoài: `Request` là thứ khách được gửi, `Response` là thứ khách được thấy.
> - Sắp package **theo chức năng** thì sửa một chức năng chỉ mở một chỗ.
> - Cần dữ liệu của chức năng khác thì gọi **service** của nó.
> - Phân vân để ở đâu: *không có web thì đoạn này còn cần không?* Còn thì là service.

**Trả lời phỏng vấn trong 30 giây:** *"Em chia ứng dụng thành ba lớp. Controller nhận request, gọi service và trả response, không chứa nghiệp vụ. Service chứa toàn bộ nghiệp vụ và quản lý transaction, không biết gì về HTTP. Repository truy cập dữ liệu. Chia vậy vì mỗi lớp có một lý do thay đổi khác nhau, nghiệp vụ dùng lại được ở nhiều nơi và test được riêng. Giữa các lớp em dùng DTO thay vì trả thẳng entity, để không lộ dữ liệu nội bộ và để đổi cấu trúc bên trong mà không ảnh hưởng API."*

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước rồi mới mở gợi ý. Cách của bạn khác lời giải mà chạy đúng thì vẫn đúng.

### 11.1. Dễ: Luật giá tối thiểu

Thêm luật: giá sản phẩm phải từ 1.000 đồng trở lên, cả khi thêm lẫn khi sửa. Đặt đúng lớp. Tạm thời ném `IllegalArgumentException`.

<details>
<summary><b>Gợi ý</b></summary>

Một phương thức `private` trong service, gọi ở cả `create` và `update`.

</details>

<details>
<summary><b>Lời giải</b></summary>

Thêm vào cuối class `ProductService`, trước dấu `}` cuối cùng:

```java
    private void checkRules(ProductRequest request) {
        if (request.price() < 1_000) {
            throw new IllegalArgumentException("Giá phải từ 1.000 đồng trở lên");
        }
    }
```

Trong `ProductService.java`, thay:

```java
    public ProductResponse create(ProductRequest request) {
```

thành:

```java
    public ProductResponse create(ProductRequest request) {
        checkRules(request);
```

Trong `ProductService.java`, thay:

```java
    public ProductResponse update(long id, ProductRequest request) {
```

thành:

```java
    public ProductResponse update(long id, ProductRequest request) {
        checkRules(request);
```

```http
POST http://localhost:8080/api/products
Content-Type: application/json

{ "name": "Hàng khuyến mãi", "price": 1, "stock": 3 }
```

**Trả về `500 Internal Server Error`:**

```json
{
  "timestamp": "2026-12-27T18:57:50.309Z",
  "status": 500,
  "error": "Internal Server Error",
  "message": "Giá phải từ 1.000 đồng trở lên",
  "path": "/api/products"
}
```

Luật đã chặn được, nhưng khách nhận mã **500**, như thể máy chủ hỏng. Đáng ra phải là 400. Món nợ này trả ở bài 12.

</details>

### 11.2. Vừa: Kho báo động

Thêm `GET /api/products/low-stock?threshold=5` trả về sản phẩm còn hàng nhưng ít hơn ngưỡng. Viết đủ qua ba lớp. Phần lọc nên nằm ở lớp nào?

<details>
<summary><b>Gợi ý</b></summary>

"Lấy những sản phẩm có tồn kho dưới X" là câu hỏi về dữ liệu, sau này sẽ thành câu SQL. Vậy nên đặt ở repository.

</details>

<details>
<summary><b>Lời giải</b></summary>

Thêm vào cuối class `ProductRepository`, trước dấu `}` cuối cùng:

```java
    public List<Product> findByStockBetween(int min, int max) {
        return products.values().stream().filter(p -> p.stock() >= min && p.stock() <= max).toList();
    }
```

Thêm vào cuối class `ProductService`, trước dấu `}` cuối cùng:

```java
    public List<ProductResponse> lowStock(int threshold) {
        return repository.findByStockBetween(1, threshold - 1).stream().map(ProductResponse::from).toList();
    }
```

Thêm vào cuối class `ProductController`, trước dấu `}` cuối cùng:

```java
    @GetMapping("/low-stock")
    public List<ProductResponse> lowStock(@RequestParam(defaultValue = "5") int threshold) {
        return service.lowStock(threshold);
    }
```

Cần import thêm: `org.springframework.web.bind.annotation.RequestParam`.

```http
GET http://localhost:8080/api/products/low-stock?threshold=20
```

**Trả về `200 OK`:**

```json
[{"id": 1, "name": "Bàn phím cơ", "price": 890000, "stock": 12, "available": true}]
```

"Thế nào là sắp hết" (từ 1 tới ngưỡng trừ một) là luật, nằm ở service. "Lấy những cái có tồn kho trong khoảng này" là truy vấn, nằm ở repository.

</details>

### 11.3. Khó: Hai loại phản hồi

Khách chỉ được thấy `available`, còn quản lý được thấy cả số lượng `stock` chính xác. Thiết kế hai địa chỉ: `/api/products` cho khách và `/api/admin/products` cho quản lý. Service có phải viết hai lần không?

<details>
<summary><b>Gợi ý</b></summary>

Hai `Response` khác nhau, hai controller. Để tránh viết lặp trong service, có thể cho service nhận vào **cách đổi** dưới dạng `Function<Product, T>`.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/product/AdminProductController.java`:

```java
package com.example.shop.product;

import java.util.List;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class AdminProductController {

    /** Quản lý thấy thêm giá trị hàng tồn. */
    public record AdminProduct(Long id, String name, long price, int stock, long stockValue) {
        static AdminProduct from(Product p) {
            return new AdminProduct(p.id(), p.name(), p.price(), p.stock(), p.price() * p.stock());
        }
    }

    private final ProductService service;

    public AdminProductController(ProductService service) {
        this.service = service;
    }

    @GetMapping("/api/admin/products")
    public List<AdminProduct> all() {
        return service.getAll(AdminProduct::from);
    }
}
```

Thêm vào cuối class `ProductService`, trước dấu `}` cuối cùng:

```java
    public <T> List<T> getAll(Function<Product, T> mapper) {        // người gọi quyết định muốn nhận dạng gì
        return repository.findAll().stream().map(mapper).toList();
    }
```

Cần import thêm: `java.util.function.Function`.

```http
GET http://localhost:8080/api/admin/products
```

**Trả về `200 OK`:**

```json
[
  {"id": 1, "name": "Bàn phím cơ", "price": 890000, "stock": 12, "stockValue": 10680000},
  {"id": 2, "name": "Chuột không dây", "price": 250000, "stock": 40, "stockValue": 10000000},
  {"id": 3, "name": "Tai nghe chụp tai", "price": 450000, "stock": 0, "stockValue": 0}
]
```

Địa chỉ `/api/admin/...` hiện giờ ai cũng gọi được. Bài 16 sẽ khóa cả nhánh đó lại, chỉ quản lý mới vào.

</details>

---

## 12. Câu hỏi ôn tập

### Ba lớp

<details>
<summary><b>Câu 1:</b> Kể ba lớp và việc của mỗi lớp.</summary>

Controller nói chuyện với web, service giữ luật nghiệp vụ, repository lo cất và lấy dữ liệu.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao phải chia lớp?</summary>

Mỗi lớp có lý do thay đổi riêng. Tách ra thì sửa một phần không làm hỏng phần khác, và luật dùng lại được ở nhiều nơi.

</details>

<details>
<summary><b>Câu 3:</b> Các lớp gọi nhau theo chiều nào?</summary>

Một chiều từ trên xuống: controller, service, repository.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao controller không nên gọi thẳng repository?</summary>

Vì sẽ bỏ qua mọi luật nằm ở service.

</details>

<details>
<summary><b>Câu 5:</b> Service có được biết về HTTP không?</summary>

Không. Nó không nên nhận request, trả `ResponseEntity` hay chọn mã trạng thái.

</details>

<details>
<summary><b>Câu 6:</b> Nghiệp vụ là gì? Cho một ví dụ.</summary>

Là luật của cửa hàng, có web hay không vẫn đúng. Ví dụ hết hàng thì không bán.

</details>

<details>
<summary><b>Câu 7:</b> Câu hỏi nào giúp quyết định đoạn code thuộc service hay controller?</summary>

Nếu không có web thì đoạn này còn cần không. Còn cần thì thuộc service.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao luật không nên đặt ở controller?</summary>

Chức năng khác gọi thẳng service sẽ không đi qua luật đó.

</details>

<details>
<summary><b>Câu 9:</b> Dấu hiệu nào cho thấy luật đang rò rỉ lên controller?</summary>

Phương thức của controller dài, có nhiều `if` và tính toán.

</details>

### Repository và exception

<details>
<summary><b>Câu 10:</b> Vì sao <code>findById</code> trả về <code>Optional</code>?</summary>

Để nói rõ có thể không tìm thấy, và để service quyết định khi đó phải làm gì.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao tạo <code>NotFoundException</code> riêng thay vì dùng <code>ResponseStatusException</code> trong service?</summary>

`ResponseStatusException` là chuyện của HTTP. Exception riêng nói đúng ý nghiệp vụ và dùng được ở nơi không có web.

</details>

<details>
<summary><b>Câu 12:</b> <code>@ResponseStatus</code> đặt trên exception có tác dụng gì?</summary>

Khi exception đó lọt ra tới web, khách nhận mã trạng thái đã ghi.

</details>

<details>
<summary><b>Câu 13:</b> Khi đổi từ <code>Map</code> sang MySQL thì những lớp nào phải sửa?</summary>

Chỉ repository. Service và controller giữ nguyên.

</details>

### DTO

<details>
<summary><b>Câu 14:</b> DTO là gì?</summary>

Là object chỉ để chở dữ liệu qua ranh giới, như giữa ứng dụng và khách.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao không trả thẳng <code>Product</code> ra JSON?</summary>

Trường nội bộ như giá nhập sẽ bị lộ, và mỗi lần đổi bên trong là API đổi theo.

</details>

<details>
<summary><b>Câu 16:</b> <code>ProductRequest</code> và <code>ProductResponse</code> khác nhau ở đâu?</summary>

Request chứa những gì khách được phép gửi, không có `id`. Response chứa những gì khách được phép thấy.

</details>

<details>
<summary><b>Câu 17:</b> Mass assignment là gì?</summary>

Là lỗ hổng khi khách gửi thêm những trường không được phép, và hệ thống gán luôn vào dữ liệu bên trong.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao giỏ hàng gửi lên không có giá?</summary>

Dữ liệu từ trình duyệt sửa được. Hệ thống phải tự tra giá.

</details>

<details>
<summary><b>Câu 19:</b> Nên đổi giữa DTO và dữ liệu bên trong ở lớp nào?</summary>

Trong project này là service. Đổi ở controller cũng được, miễn cả nhóm thống nhất.

</details>

<details>
<summary><b>Câu 20:</b> <code>record</code> hợp để viết DTO vì sao?</summary>

Ngắn gọn, không đổi được sau khi tạo, và Jackson đọc ghi được ngay.

</details>

### Package và phối hợp

<details>
<summary><b>Câu 21:</b> Sắp package theo chức năng có lợi gì?</summary>

Sửa một chức năng chỉ mở một package, và nhìn cây thư mục là biết hệ thống làm gì.

</details>

<details>
<summary><b>Câu 22:</b> Sắp package theo lớp là thế nào?</summary>

Gom mọi controller vào một package, mọi service vào một package, mọi repository vào một package.

</details>

<details>
<summary><b>Câu 23:</b> Service này cần dữ liệu của chức năng khác thì làm sao?</summary>

Gọi service của chức năng đó, không chạm vào repository của nó.

</details>

<details>
<summary><b>Câu 24:</b> <code>CheckoutService</code> báo 404 bằng cách nào khi sản phẩm không có?</summary>

Không phải làm gì, vì `ProductService` đã ném `NotFoundException` và nó bay ra ngoài.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao <code>/api/checkout/preview</code> dùng POST dù không tạo gì?</summary>

Giỏ hàng có cấu trúc phức tạp, phải gửi trong thân. Đây là ngoại lệ được chấp nhận.

</details>

<details>
<summary><b>Câu 26:</b> <code>SampleData</code> có <code>@Profile("dev")</code> để làm gì?</summary>

Dữ liệu mẫu chỉ được thêm khi chạy trên máy mình, không lên máy chủ thật.

</details>

### Đánh giá

<details>
<summary><b>Câu 27:</b> Refactor là gì?</summary>

Sắp xếp lại bên trong mà kết quả nhìn từ bên ngoài không đổi.

</details>

<details>
<summary><b>Câu 28:</b> Chia lớp giúp kiểm thử thế nào?</summary>

Có thể tạo service bằng `new` và thử luật ngay, không cần khởi động Spring hay Tomcat.

</details>

<details>
<summary><b>Câu 29:</b> Khi nào chia ba lớp là thừa?</summary>

Khi ứng dụng rất nhỏ, không có luật gì và service chỉ chuyển tiếp lời gọi.

</details>

<details>
<summary><b>Câu 30:</b> Repository có nên quyết định "hết hàng thì từ chối" không?</summary>

Không. Nó chỉ trả dữ liệu, quyết định thuộc về service.

</details>

---

| [« Bài 7: Spring MVC](./07-spring-mvc.md) | [Về đầu trang](#bài-8-chia-ba-lớp-cho-gọn-layered-architecture) | [Bài 9: MySQL và JDBC »](./09-mysql-and-jdbc.md) |
| :--- | :---: | ---: |
