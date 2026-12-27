# Bài 14: Tìm kiếm, phân trang và báo cáo (Searching and Reporting)

> **Spring Boot · Căn bản · Bài 14/20**
>
> Khách muốn "bàn phím dưới một triệu, còn hàng, rẻ xếp trước, trang hai". An muốn "tuần này bán được bao nhiêu". Cả hai đều là câu hỏi cho database, và cách trả lời dở nhất là lôi hết dữ liệu lên Java rồi lọc. Bài này ghép bộ lọc từ những mảnh nhỏ như xếp gạch, phân trang đúng cách, đặt chỉ mục, và quay lại dùng `JdbcClient` cho báo cáo, nơi SQL viết tay tỏa sáng.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân trang bằng `Pageable`, biết phía sau có mấy câu SQL
- [x] Ghép bộ lọc động bằng `Specification`
- [x] Cho khách chọn cách sắp xếp mà vẫn an toàn
- [x] Đo và thấy tác dụng của chỉ mục trên 100.000 sản phẩm
- [x] Viết báo cáo doanh thu theo ngày bằng SQL
- [x] Biết khi nào dùng JPA, khi nào dùng SQL

**Bản đồ bài học:**

```mermaid
mindmap
  root((Tìm và báo cáo))
    Phân trang
      Pageable
      Câu đếm
      Thứ tự phải ổn định
    Lọc động
      Specification
      Ghép từng mảnh
      Danh sách trắng cho sắp xếp
    Chỉ mục
      EXPLAIN
      Cột lọc rồi cột xếp
    Báo cáo
      GROUP BY
      JdbcClient
      Ngày không có đơn
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đổi từng tham số trên địa chỉ rồi nhìn câu SQL đổi theo. Phần `where` dài ra ngắn lại chính là `Specification` đang ghép gạch.
> 2. Tự chạy phép đo ở mục 5 với 100.000 sản phẩm. Con số trên máy bạn sẽ khác, nhưng khoảng cách thì vẫn vậy.
> 3. Khi dạy, hỏi: "Google có hàng tỉ kết quả, sao trang đầu hiện ra ngay?" Vì nó chỉ lấy mười cái.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 10: Spring Data JPA](./10-spring-data-jpa.md), [Bài 13: Đơn hàng](./13-orders-and-transactions.md), [GROUP BY](../../database/sql/04-sorting-and-grouping.md).
>
> **Về kết quả trong bài:** mọi lệnh và mọi kết quả đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, MySQL 8. Các con số thời gian đo trên một máy Linux 2 nhân, máy bạn sẽ khác.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, project đang ở đâu](#trước-khi-bắt-đầu)**

1. [Chuẩn bị: cần nhiều hàng hơn](#1-chuẩn-bị-cần-nhiều-hàng-hơn)
2. [Phân trang](#2-phân-trang)
3. [Lọc động bằng Specification](#3-lọc-động-bằng-specification)
4. [Thực hành: API tìm kiếm](#4-thực-hành-api-tìm-kiếm)
5. [Đo thử với 100.000 sản phẩm](#5-đo-thử-với-100000-sản-phẩm)
6. [Thực hành: báo cáo doanh thu](#6-thực-hành-báo-cáo-doanh-thu)
7. [Nhìn lại và lưu](#7-nhìn-lại-và-lưu)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Khách hỏi Dũng: "Có bàn phím nào dưới một triệu không em?" Dũng chạy vào kho, **khuân hết** hàng ra quầy, bày la liệt, rồi ngồi lọc từng món. Có 20 món thì không sao. Có 2.000 món thì khách bỏ đi.

An dạy Dũng cách khác: đưa **tờ yêu cầu** cho thủ kho. "Kệ bàn phím, dưới một triệu, rẻ trước, cho anh mười món đầu." Thủ kho biết hàng nằm ở đâu, lấy đúng mười món mang ra.

![Bên trái Dũng khuân cả kho ra quầy, bên phải thủ kho cầm tờ yêu cầu và chỉ mang ra mười món](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-14-story.png)

Thủ kho là **database**. Tờ yêu cầu là câu `WHERE ... ORDER BY ... LIMIT`. Còn tấm bảng ở đầu kệ ghi "hàng xếp theo giá" là **chỉ mục**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Pagination** (phân trang) | Mỗi lần chỉ lấy một trang | Mười món đầu tiên |
| **`Pageable`** | Yêu cầu: trang mấy, bao nhiêu dòng, xếp theo gì | Phần cuối của tờ yêu cầu |
| **`Specification`** | Một điều kiện lọc viết thành object, ghép được với nhau | Một mảnh gạch |
| **Whitelist** (danh sách trắng) | Chỉ chấp nhận những giá trị đã liệt kê | Thực đơn in sẵn, không nhận món tự chế |
| **Index** (chỉ mục) | Cấu trúc giúp tìm nhanh mà không phải đọc cả bảng | Mục lục cuối sách |
| **Aggregate** (tổng hợp) | Tính một con số từ nhiều dòng: `SUM`, `COUNT` | Cộng sổ cuối ngày |

### Project đang ở đâu?

| | |
| :--- | :--- |
| **Trước bài này** | `GET /api/products` trả về tất cả, chỉ tìm được theo tên |
| **Sau bài này** | Lọc, xếp, phân trang, có báo cáo doanh thu |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4 | Có API tìm kiếm hoàn chỉnh |
| **Lần hai** | 5, 6 | Hiểu chỉ mục, viết được báo cáo |
| **Khi ôn phỏng vấn** | 2, 5, 8 | Trả lời câu hỏi về phân trang, chỉ mục, SQL injection |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành).

---

## 1. Chuẩn bị: cần nhiều hàng hơn

Ba bốn sản phẩm thì phân trang làm gì. Viết lại `SampleData`: có danh sách hai chục món, món nào **chưa có** thì thêm. Nhờ vậy chạy lại bao nhiêu lần cũng không bị trùng, và không phải xóa database.

**Sửa file** `src/main/java/com/example/shop/common/SampleData.java`, nội dung đầy đủ:

```java
package com.example.shop.common;

import java.util.List;

import com.example.shop.product.ProductRepository;
import com.example.shop.product.ProductRequest;
import com.example.shop.product.ProductService;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.context.annotation.Profile;
import org.springframework.stereotype.Component;

@Component
@Profile("dev")                                                 // chỉ có khi chạy với profile dev
public class SampleData implements ApplicationRunner {

    private static final long KEYBOARD = 1, MOUSE = 2, HEADPHONE = 3, MONITOR = 4, ACCESSORY = 5;

    private static final List<ProductRequest> SAMPLES = List.of(
            new ProductRequest("Bàn phím cơ", 890_000L, 12, KEYBOARD),
            new ProductRequest("Chuột không dây", 250_000L, 40, MOUSE),
            new ProductRequest("Tai nghe chụp tai", 450_000L, 0, HEADPHONE),
            new ProductRequest("Màn hình 24 inch", 2_990_000L, 5, MONITOR),
            new ProductRequest("Bàn phím giả cơ", 350_000L, 25, KEYBOARD),
            new ProductRequest("Bàn phím không dây mini", 590_000L, 18, KEYBOARD),
            new ProductRequest("Bàn phím công thái học", 1_790_000L, 4, KEYBOARD),
            new ProductRequest("Chuột chơi game", 690_000L, 15, MOUSE),
            new ProductRequest("Chuột đứng", 450_000L, 9, MOUSE),
            new ProductRequest("Tai nghe bluetooth", 790_000L, 22, HEADPHONE),
            new ProductRequest("Tai nghe chống ồn", 2_490_000L, 6, HEADPHONE),
            new ProductRequest("Màn hình 27 inch", 4_990_000L, 3, MONITOR),
            new ProductRequest("Màn hình di động 15 inch", 3_690_000L, 0, MONITOR),
            new ProductRequest("Lót chuột cỡ lớn", 150_000L, 60, ACCESSORY),
            new ProductRequest("Giá đỡ laptop", 290_000L, 30, ACCESSORY),
            new ProductRequest("Cáp USB-C 1 mét", 90_000L, 100, ACCESSORY),
            new ProductRequest("Bộ chia USB-C 7 cổng", 650_000L, 11, ACCESSORY),
            new ProductRequest("Đèn treo màn hình", 590_000L, 14, ACCESSORY));

    private final ProductService products;
    private final ProductRepository repository;

    public SampleData(ProductService products, ProductRepository repository) {
        this.products = products;
        this.repository = repository;
    }

    @Override
    public void run(ApplicationArguments args) {
        for (ProductRequest sample : SAMPLES) {
            if (!repository.existsByName(sample.name())) {      // chưa có thì mới thêm
                products.create(sample);
            }
        }
    }
}
```

Thêm vào cuối interface `ProductRepository`, trước dấu `}` cuối cùng:

```java
    boolean existsByName(String name);
```

---

## 2. Phân trang

### 2.1. SQL phía sau

Một trang là một khúc của danh sách đã xếp thứ tự:

```sql
SELECT ... FROM products WHERE ... ORDER BY price, id LIMIT 6 OFFSET 12;   -- bỏ 12 dòng, lấy 6 dòng: trang 3
SELECT COUNT(*) FROM products WHERE ...;                                   -- để biết có tất cả bao nhiêu trang
```

Muốn vẽ được dãy nút "1 2 3 ... 9" thì phải biết tổng số, nên cần câu thứ hai.

### 2.2. Spring Data nói thế nào?

```java
Pageable pageable = PageRequest.of(2, 6, Sort.by("price"));   // trang thứ 3 (đếm từ 0), 6 dòng
Page<Product> page = repository.findAll(spec, pageable);
page.getContent();          // 6 sản phẩm
page.getTotalElements();    // tổng số dòng khớp điều kiện
page.getTotalPages();       // tổng số trang
```

`Page` tự chạy câu đếm khi cần. Nếu trang đầu trả về ít hơn số dòng đã xin, nó biết chắc là hết rồi và **bỏ qua** câu đếm. Không cần tổng số (kiểu nút "Xem thêm") thì trả về `Slice` thay cho `Page`, chỉ còn một câu.

### 2.3. Thứ tự phải ổn định

Hai món cùng giá 590.000, chỉ xếp theo giá thì món nào đứng trước? **Không ai hứa cả.** Trang 1 có thể xếp A trước B, trang 2 lại B trước A, kết quả là khách thấy A hai lần và không bao giờ thấy B.

Cách chữa: luôn thêm một cột **không trùng** vào cuối, thường là `id`.

---

## 3. Lọc động bằng `Specification`

### 3.1. Vấn đề

Khách có thể chọn: từ khóa, danh mục, giá thấp nhất, giá cao nhất, còn hàng. Mỗi thứ có thể có hoặc không, vậy là 2 mũ 5, tức **32 cách kết hợp**. Không ai viết 32 phương thức:

```java
findByCategoryIdAndPriceBetweenAndStockGreaterThanAndNameContaining...
```

### 3.2. Ý tưởng: mỗi điều kiện là một viên gạch

`Specification<Product>` là một object mang **một điều kiện**. Các viên ghép với nhau bằng "và", "hoặc". Khách chọn gì thì đặt viên đó vào:

![Năm viên gạch điều kiện, khách chọn viên nào thì viên đó được ghép vào câu WHERE](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-14-specification.png)

Mỗi viên là một lambda nhận ba thứ:

| Tham số | Là gì |
| :--- | :--- |
| `product` (root) | Đại diện cho bảng đang hỏi, `product.get("price")` là cột giá |
| `query` | Cả câu truy vấn, hiếm khi cần đụng tới |
| `cb` (CriteriaBuilder) | Hộp dụng cụ tạo điều kiện: `equal`, `like`, `ge` (lớn hơn hoặc bằng), `le`... |

---

## 4. Thực hành: API tìm kiếm

### 4.1. Bước 1: những viên gạch

**Tạo file** `src/main/java/com/example/shop/product/ProductSpecs.java`:

```java
package com.example.shop.product;

import org.springframework.data.jpa.domain.Specification;

/** Mỗi phương thức là một điều kiện, ghép tùy ý. */
final class ProductSpecs {

    private ProductSpecs() {
    }

    static Specification<Product> selling() {
        return (product, query, cb) -> cb.isTrue(product.get("active"));
    }

    static Specification<Product> nameContains(String keyword) {
        return (product, query, cb) -> cb.like(product.get("name"), "%" + keyword.strip() + "%");
    }

    static Specification<Product> inCategory(Long categoryId) {
        return (product, query, cb) -> cb.equal(product.get("category").get("id"), categoryId);
    }

    static Specification<Product> priceFrom(Long min) {
        return (product, query, cb) -> cb.ge(product.get("price"), min);
    }

    static Specification<Product> priceTo(Long max) {
        return (product, query, cb) -> cb.le(product.get("price"), max);
    }

    static Specification<Product> inStock() {
        return (product, query, cb) -> cb.gt(product.get("stock"), 0);
    }
}
```

### 4.2. Bước 2: cách sắp xếp

Khách chọn được cách xếp, nhưng chỉ trong **danh sách trắng**:

**Tạo file** `src/main/java/com/example/shop/product/ProductSort.java`:

```java
package com.example.shop.product;

import org.springframework.data.domain.Sort;

/** Danh sách trắng: khách chỉ chọn được một trong những cách này. */
public enum ProductSort {

    NEWEST(Sort.by("id").descending()),
    PRICE_ASC(Sort.by("price").and(Sort.by("id"))),             // id đứng cuối để thứ tự luôn ổn định
    PRICE_DESC(Sort.by("price").descending().and(Sort.by("id"))),
    NAME(Sort.by("name").and(Sort.by("id")));

    final Sort sort;

    ProductSort(Sort sort) {
        this.sort = sort;
    }
}
```

Sao không cho khách gửi thẳng tên cột? Vì họ sẽ xếp được theo cột bạn không muốn lộ, hoặc theo cột không có chỉ mục và làm chậm cả hệ thống.

### 4.3. Bước 3: gom tham số vào một object

**Tạo file** `src/main/java/com/example/shop/product/ProductFilter.java`:

```java
package com.example.shop.product;

import jakarta.validation.constraints.Max;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.PositiveOrZero;
import jakarta.validation.constraints.Size;

/** Mọi tham số trên địa chỉ của GET /api/products. Không gửi thì là null. */
public record ProductFilter(

        @Size(max = 100, message = "Từ khóa tối đa {max} ký tự")
        String keyword,

        Long categoryId,

        @PositiveOrZero(message = "Giá không được âm")
        Long minPrice,

        @PositiveOrZero(message = "Giá không được âm")
        Long maxPrice,

        Boolean inStock,

        ProductSort sort,

        @Min(value = 1, message = "Trang bắt đầu từ {value}")
        Integer page,

        @Min(value = 1, message = "Mỗi trang ít nhất {value} dòng")
        @Max(value = 50, message = "Mỗi trang tối đa {value} dòng")
        Integer size) {

    public ProductFilter {                                      // giá trị mặc định khi khách không gửi
        inStock = inStock != null && inStock;
        sort = sort == null ? ProductSort.NEWEST : sort;
        page = page == null ? 1 : page;
        size = size == null ? 12 : size;
    }
}
```

`@Max(50)` rất quan trọng. Thiếu nó, một người gửi `size=1000000` là đủ làm máy chủ khổ sở.

### 4.4. Bước 4: khuôn trả về

`Page` của Spring chứa nhiều thông tin nội bộ, khuôn JSON của nó không được hứa là giữ nguyên qua các phiên bản. Ta tự có một khuôn nhỏ, dùng chung cho mọi danh sách:

**Tạo file** `src/main/java/com/example/shop/common/PageResponse.java`:

```java
package com.example.shop.common;

import java.util.List;
import java.util.function.Function;

import org.springframework.data.domain.Page;

public record PageResponse<T>(List<T> items, int page, int size, long totalItems, int totalPages) {

    public static <E, T> PageResponse<T> of(Page<E> page, Function<E, T> toDto) {
        return new PageResponse<>(page.getContent().stream().map(toDto).toList(),
                page.getNumber() + 1, page.getSize(),           // Spring đếm từ 0, khách đếm từ 1
                page.getTotalElements(), page.getTotalPages());
    }
}
```

### 4.5. Bước 5: repository, service, controller

Repository kế thừa thêm `JpaSpecificationExecutor`, và bỏ hai phương thức danh sách cũ:

**Sửa file** `src/main/java/com/example/shop/product/ProductRepository.java`, nội dung đầy đủ:

```java
package com.example.shop.product;

import java.util.Collection;
import java.util.List;
import java.util.Optional;

import jakarta.persistence.LockModeType;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.domain.Specification;
import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.JpaSpecificationExecutor;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

public interface ProductRepository extends JpaRepository<Product, Long>, JpaSpecificationExecutor<Product> {

    @Override
    @EntityGraph(attributePaths = "category")
    Page<Product> findAll(Specification<Product> spec, Pageable pageable);

    @EntityGraph(attributePaths = "category")
    Optional<Product> findByIdAndActiveTrue(Long id);

    @Lock(LockModeType.PESSIMISTIC_WRITE)                       // SELECT ... FOR UPDATE
    @Query("select p from Product p where p.id in :ids order by p.id")
    List<Product> findAllForUpdate(@Param("ids") Collection<Long> ids);

    boolean existsByName(String name);
}
```

Trong `ProductService`, thay hai phương thức `getAll` và `search`:

Trong `ProductService.java`, thay:

```java
    public List<ProductResponse> getAll() {
        return repository.findByActiveTrueOrderById().stream().map(ProductResponse::from).toList();
    }

    public List<ProductResponse> search(String keyword) {
        return repository.findByActiveTrueAndNameContainingIgnoreCaseOrderByName(keyword).stream()
                .map(ProductResponse::from).toList();
    }
```

thành:

```java
    public PageResponse<ProductResponse> search(ProductFilter filter) {
        Specification<Product> spec = ProductSpecs.selling();   // viên gạch luôn có mặt
        if (filter.keyword() != null && !filter.keyword().isBlank()) {
            spec = spec.and(ProductSpecs.nameContains(filter.keyword()));
        }
        if (filter.categoryId() != null) {
            spec = spec.and(ProductSpecs.inCategory(filter.categoryId()));
        }
        if (filter.minPrice() != null) {
            spec = spec.and(ProductSpecs.priceFrom(filter.minPrice()));
        }
        if (filter.maxPrice() != null) {
            spec = spec.and(ProductSpecs.priceTo(filter.maxPrice()));
        }
        if (filter.inStock()) {
            spec = spec.and(ProductSpecs.inStock());
        }
        PageRequest page = PageRequest.of(filter.page() - 1, filter.size(), filter.sort().sort);
        return PageResponse.of(repository.findAll(spec, page), ProductResponse::from);
    }
```

Cần import thêm: `com.example.shop.common.PageResponse`, `org.springframework.data.domain.PageRequest`, `org.springframework.data.jpa.domain.Specification`.

Controller gọn hẳn. Tham số không có nhãn gì, kiểu là một object, thì Spring MVC tự lấy từng tham số trên địa chỉ điền vào:

Trong `ProductController.java`, thay:

```java
    @GetMapping
    public List<ProductResponse> getAll(@RequestParam(defaultValue = "") String keyword) {
        return keyword.isBlank() ? service.getAll() : service.search(keyword);
    }
```

thành:

```java
    @GetMapping
    public PageResponse<ProductResponse> search(@Valid ProductFilter filter) {
        return service.search(filter);
    }
```

Cần import thêm: `com.example.shop.common.PageResponse`.

Còn một góc nhỏ. Khách gõ `minPrice=abc` thì Spring báo lỗi bằng tiếng Anh, rất dài. Trong `ApiExceptionHandler.handleMethodArgumentNotValid`, thay bằng lời của mình:

Trong `ApiExceptionHandler.java`, thay:

```java
            errors.putIfAbsent(error.getField(), error.getDefaultMessage());
        }
        ProblemDetail body = problem(HttpStatus.BAD_REQUEST, "Dữ liệu chưa hợp lệ",
                "Có " + errors.size() + " chỗ cần sửa");
        body.setProperty("errors", errors);                                 // trường tự thêm
```

thành:

```java
            errors.putIfAbsent(error.getField(),
                    error.isBindingFailure() ? "Giá trị không đúng kiểu" : error.getDefaultMessage());
        }
        ProblemDetail body = problem(HttpStatus.BAD_REQUEST, "Dữ liệu chưa hợp lệ",
                "Có " + errors.size() + " chỗ cần sửa");
        body.setProperty("errors", errors);                                 // trường tự thêm
```

### 4.6. Bước 6: thử

```http
GET http://localhost:8080/api/products?size=3
```

**Trả về `200 OK`:**

```json
{
  "items": [
    {
      "id": 18,
      "name": "Đèn treo màn hình",
      "price": 590000,
      "stock": 14,
      "available": true,
      "category": {"id": 5, "name": "Phụ kiện"}
    },
    {
      "id": 17,
      "name": "Bộ chia USB-C 7 cổng",
      "price": 650000,
      "stock": 11,
      "available": true,
      "category": {"id": 5, "name": "Phụ kiện"}
    },
    {
      "id": 16,
      "name": "Cáp USB-C 1 mét",
      "price": 90000,
      "stock": 100,
      "available": true,
      "category": {"id": 5, "name": "Phụ kiện"}
    }
  ],
  "page": 1,
  "size": 3,
  "totalItems": 18,
  "totalPages": 6
}
```

Giờ câu hỏi của khách: bàn phím, dưới một triệu, còn hàng, rẻ trước, mỗi trang hai món, trang hai:

```http
GET http://localhost:8080/api/products?categoryId=1&maxPrice=1000000&inStock=true&sort=PRICE_ASC&size=2&page=2
```

**Trả về `200 OK`:**

```json
{
  "items": [
    {
      "id": 1,
      "name": "Bàn phím cơ",
      "price": 890000,
      "stock": 12,
      "available": true,
      "category": {"id": 1, "name": "Bàn phím"}
    }
  ],
  "page": 2,
  "size": 2,
  "totalItems": 3,
  "totalPages": 2
}
```

```text
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.active,p1_0.category_id,c1_0.id,c1_0.name,p1_0.name,p1_0.price,p1_0.stock from products p1_0 join categories c1_0 on c1_0.id=p1_0.category_id where p1_0.active and p1_0.category_id=? and p1_0.price<=? and p1_0.stock>? order by p1_0.price,p1_0.id limit ?,?
```

Nhìn phần `where`: đúng bốn viên gạch. Tiếp theo, chỉ gửi từ khóa:

```text
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.active,p1_0.category_id,c1_0.id,c1_0.name,p1_0.name,p1_0.price,p1_0.stock from products p1_0 join categories c1_0 on c1_0.id=p1_0.category_id where p1_0.active and p1_0.name like ? escape '' order by p1_0.id desc limit ?,?
```

`where` ngắn lại còn hai viên. Và chỉ có **một** câu, không có câu đếm: xin 12 dòng mà chỉ có 2, Spring Data biết là hết rồi.

```http
GET http://localhost:8080/api/products?size=1000000&minPrice=-1
```

**Trả về `400 Bad Request`:**

```json
{
  "detail": "Có 2 chỗ cần sửa",
  "status": 400,
  "title": "Dữ liệu chưa hợp lệ",
  "errors": {"minPrice": "Giá không được âm", "size": "Mỗi trang tối đa 50 dòng"}
}
```

**Trả về `400 Bad Request`:**

```json
{
  "detail": "Có 1 chỗ cần sửa",
  "status": 400,
  "title": "Dữ liệu chưa hợp lệ",
  "errors": {"sort": "Giá trị không đúng kiểu"}
}
```

Hai câu trả lời trên lần lượt là của `size=1000000&minPrice=-1` và `sort=RANDOM`.

> [!NOTE]
> Khuôn trả về của `GET /api/products` vừa đổi từ một mảng thành một object có `items`. Nếu đã có người dùng API này thì họ sẽ hỏng. Đổi khuôn là chuyện phải báo trước, hoặc phát hành phiên bản mới ([Thiết kế API trong thực tế](../web/03-api-design-in-practice.md)). Ở đây chưa ai dùng nên đổi lúc này là rẻ nhất.

### 4.7. Danh sách đơn cũng phân trang

Trong `OrderRepository.java`, thay:

```java
    List<Order> findAllByOrderByIdDesc();                       // đơn mới nhất đứng trước
```

thành:

```java
    Page<Order> findAllByOrderByIdDesc(Pageable pageable);      // đơn mới nhất đứng trước
```

Cần import thêm: `org.springframework.data.domain.Page`, `org.springframework.data.domain.Pageable`.

Trong `OrderService.java`, thay:

```java
    public List<OrderSummary> getAll() {
        return orders.findAllByOrderByIdDesc().stream().map(OrderSummary::from).toList();
    }
```

thành:

```java
    public PageResponse<OrderSummary> getAll(int page, int size) {
        return PageResponse.of(orders.findAllByOrderByIdDesc(PageRequest.of(page - 1, size)), OrderSummary::from);
    }
```

Cần import thêm: `com.example.shop.common.PageResponse`, `org.springframework.data.domain.PageRequest`.

Trong `OrderController.java`, thay:

```java
    public List<OrderSummary> getAll() {
        return service.getAll();
    }
```

thành:

```java
    public PageResponse<OrderSummary> getAll(@RequestParam(defaultValue = "1") @Min(1) int page,
                                             @RequestParam(defaultValue = "20") @Min(1) @Max(50) int size) {
        return service.getAll(page, size);
    }
```

Cần import thêm: `com.example.shop.common.PageResponse`, `jakarta.validation.constraints.Max`, `jakarta.validation.constraints.Min`, `org.springframework.web.bind.annotation.RequestParam`.

---

## 5. Đo thử với 100.000 sản phẩm

### 5.1. Khuân cả kho và đưa tờ yêu cầu

Bơm 100.000 sản phẩm giả vào bảng:

```sql
SET SESSION cte_max_recursion_depth = 100000;
INSERT INTO products (name, price, stock, category_id)
WITH RECURSIVE seq AS (SELECT 1 AS n UNION ALL SELECT n + 1 FROM seq WHERE n < 100000)
SELECT CONCAT('Hàng thử ', n), 1000 * (50 + (n * 7919) % 5000), n % 50, 1 + n % 5 FROM seq;
ANALYZE TABLE products;
```

**Kết quả:**

```text
+---------------+---------+----------+----------+
| Table         | Op      | Msg_type | Msg_text |
+---------------+---------+----------+----------+
| shop.products | analyze | status   | OK       |
+---------------+---------+----------+----------+
```

So hai cách lấy 12 món rẻ nhất trong danh mục 1:

**Tạo file** `src/main/java/com/example/shop/lab/SearchLab.java`:

```java
package com.example.shop.lab;

import java.util.Comparator;
import java.util.List;

import com.example.shop.product.Product;
import com.example.shop.product.ProductFilter;
import com.example.shop.product.ProductRepository;
import com.example.shop.product.ProductService;
import com.example.shop.product.ProductSort;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.stereotype.Component;

@Component
public class SearchLab implements ApplicationRunner {

    private static final Logger log = LoggerFactory.getLogger("LAB");
    private final ProductRepository repository;
    private final ProductService service;

    public SearchLab(ProductRepository repository, ProductService service) {
        this.repository = repository;
        this.service = service;
    }

    @Override
    public void run(ApplicationArguments args) {
        measure("Lấy hết lên Java rồi lọc", () -> {
            List<Product> top = repository.findAll().stream()
                    .filter(p -> p.getCategory().getId() == 1)
                    .sorted(Comparator.comparingLong(Product::getPrice))
                    .limit(12).toList();
        });
        ProductFilter filter = new ProductFilter(null, 1L, null, null, false, ProductSort.PRICE_ASC, 1, 12);
        measure("Để database lọc", () -> service.search(filter));
    }

    private void measure(String name, Runnable work) {
        work.run();                                             // lần đầu bỏ đi, để JVM khởi động xong
        long best = Long.MAX_VALUE;
        for (int i = 0; i < 5; i++) {
            long start = System.nanoTime();
            work.run();
            best = Math.min(best, System.nanoTime() - start);
        }
        log.info("{}: {} ms", name, best / 1_000_000);
    }
}
```

```text
INFO  LAB : Lấy hết lên Java rồi lọc: 332 ms
INFO  LAB : Để database lọc: 41 ms
```

### 5.2. Chỉ mục

Database lọc nhanh hơn nhiều, nhưng nó làm bằng cách nào? Hỏi bằng `EXPLAIN`:

```sql
EXPLAIN SELECT * FROM products WHERE active = 1 AND category_id = 1 ORDER BY price, id LIMIT 12;
```

**Kết quả:**

```text
+----+-------------+----------+------------+------+----------------------+----------------------+---------+-------+-------+----------+-----------------------------+
| id | select_type | table    | partitions | type | possible_keys        | key                  | key_len | ref   | rows  | filtered | Extra                       |
+----+-------------+----------+------------+------+----------------------+----------------------+---------+-------+-------+----------+-----------------------------+
|  1 | SIMPLE      | products | NULL       | ref  | fk_products_category | fk_products_category | 8       | const | 39694 |    10.00 | Using where; Using filesort |
+----+-------------+----------+------------+------+----------------------+----------------------+---------+-------+-------+----------+-----------------------------+
```

`key` là chỉ mục được dùng: MySQL tự tạo `fk_products_category` khi ta khai báo khóa ngoại, nhờ đó nó chỉ xem các dòng của danh mục 1. Nhưng `Using filesort` nghĩa là sau đó vẫn phải **xếp lại cả chục nghìn dòng** chỉ để lấy 12.

Nếu có sẵn một mục lục xếp theo danh mục, rồi **trong mỗi danh mục xếp theo giá**, thì chỉ cần mở đúng chỗ và đọc 12 dòng đầu:

**Tạo file** `src/main/resources/db/migration/V5__add_search_indexes.sql`:

```sql
CREATE INDEX ix_products_category_price ON products (category_id, price);
CREATE INDEX ix_orders_created_at ON orders (created_at);
```

Chạy ứng dụng để Flyway tạo chỉ mục, rồi hỏi lại:

```sql
EXPLAIN SELECT * FROM products WHERE active = 1 AND category_id = 1 ORDER BY price, id LIMIT 12;
```

**Kết quả:**

```text
+----+-------------+----------+------------+------+-------------------------------------------------+----------------------------+---------+-------+-------+----------+-------------+
| id | select_type | table    | partitions | type | possible_keys                                   | key                        | key_len | ref   | rows  | filtered | Extra       |
+----+-------------+----------+------------+------+-------------------------------------------------+----------------------------+---------+-------+-------+----------+-------------+
|  1 | SIMPLE      | products | NULL       | ref  | fk_products_category,ix_products_category_price | ix_products_category_price | 8       | const | 39694 |    10.00 | Using where |
+----+-------------+----------+------------+------+-------------------------------------------------+----------------------------+---------+-------+-------+----------+-------------+
```

Phép đo ở trên giờ ra sao?

```text
INFO  LAB : Lấy hết lên Java rồi lọc: 323 ms
INFO  LAB : Để database lọc: 26 ms
```

`Using filesort` biến mất. (`rows` không đổi vì đó là số dòng tối đa có thể phải xem, thực tế MySQL dừng ngay khi đủ 12.) Quy tắc đặt chỉ mục cho kiểu tìm này: **cột so sánh bằng đứng trước, cột sắp xếp đứng sau.**

Sao tổng thời gian chỉ giảm chừng đó? Đo riêng từng câu trong MySQL thì rõ: câu lấy 12 món từ **16 ms** còn **dưới 2 ms**. Phần lớn thời gian còn lại là của **câu đếm**, vì muốn biết có bao nhiêu thì phải đếm đủ hơn 20.000 dòng của danh mục, không có đường tắt. Đó là lý do nhiều trang lớn chỉ có nút "Xem thêm" mà không ghi tổng số.

### 5.3. Hai giới hạn nên biết

| Tình huống | Vì sao chậm | Hướng giải quyết |
| :--- | :--- | :--- |
| `LIKE '%chuột%'` | Mở đầu bằng `%` thì mục lục vô dụng, như tra từ điển mà không biết chữ cái đầu | Vài nghìn sản phẩm thì chưa sao. Lớn hơn thì `FULLTEXT` hoặc máy tìm kiếm riêng |
| Trang rất xa, `OFFSET 90000` | Vẫn phải đếm qua 90.000 dòng rồi vứt đi | Phân trang theo mốc (bài tập 11.3) |

> Đào sâu: [Chỉ mục](../../database/sql/07-indexes.md), [Phân trang](../../database/performance/04-pagination.md), [Truy vấn động](../data/06-dynamic-queries.md).

---

## 6. Thực hành: báo cáo doanh thu

### 6.1. Vì sao quay lại SQL?

Báo cáo không cần entity nào cả. Nó cần **vài con số** tính từ hàng vạn dòng. Lấy hàng vạn `Order` lên khay chỉ để cộng tổng là việc sai công cụ. `JdbcClient` ở bài 9 vẫn dùng được, vì `spring-boot-starter-data-jpa` đã gồm cả JDBC.

### 6.2. Quyết định trước khi viết

Câu "doanh thu tuần này" nghe rõ ràng, nhưng phải hỏi lại An:

1. **Đơn nào được tính?** Chỉ đơn `COMPLETED`. Đơn đang giao chưa chắc thu được tiền.
2. **Tính theo ngày nào?** Ngày đặt.
3. **Ngày không có đơn thì sao?** Vẫn phải hiện ra với số 0, để vẽ biểu đồ không bị thủng.

### 6.3. Code

Tạo package `report`:

**Tạo file** `src/main/java/com/example/shop/report/RevenueReport.java`:

```java
package com.example.shop.report;

import java.time.LocalDate;
import java.util.List;

public record RevenueReport(LocalDate from, LocalDate to, long orders, long revenue, List<Day> days) {

    public record Day(LocalDate date, long orders, long revenue) {
    }
}
```

**Tạo file** `src/main/java/com/example/shop/report/ReportRepository.java`:

```java
package com.example.shop.report;

import java.time.LocalDate;
import java.util.List;

import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Repository;

@Repository
public class ReportRepository {

    private final JdbcClient jdbc;

    public ReportRepository(JdbcClient jdbc) {
        this.jdbc = jdbc;
    }

    /** Chỉ trả về những ngày có đơn. */
    List<RevenueReport.Day> revenueByDay(LocalDate from, LocalDate to) {
        return jdbc.sql("""
                        SELECT DATE(created_at) AS date, COUNT(*) AS orders, SUM(total) AS revenue
                        FROM orders
                        WHERE status = 'COMPLETED' AND created_at >= :from AND created_at < :end
                        GROUP BY DATE(created_at)
                        ORDER BY date
                        """)
                .param("from", from)
                .param("end", to.plusDays(1))                   // tới HẾT ngày cuối
                .query(RevenueReport.Day.class)
                .list();
    }
}
```

**Vì sao `< ngày kế tiếp` mà không phải `<= ngày cuối`?** `created_at` có cả giờ. `<= '2026-12-31'` nghĩa là tới **0 giờ** ngày 31, mất trắng cả ngày cuối năm, ngày bán chạy nhất. Lấy từ đầu ngày này tới **trước** đầu ngày sau thì không bao giờ sai. Và không viết `WHERE DATE(created_at) = ...`, vì tính toán trên cột làm chỉ mục `ix_orders_created_at` thành vô dụng.

**Tạo file** `src/main/java/com/example/shop/report/ReportService.java`:

```java
package com.example.shop.report;

import java.time.Clock;
import java.time.LocalDate;
import java.util.List;
import java.util.Map;
import java.util.function.Function;
import java.util.stream.Collectors;

import com.example.shop.common.InvalidRequestException;
import com.example.shop.report.RevenueReport.Day;
import org.springframework.stereotype.Service;

@Service
public class ReportService {

    private final ReportRepository repository;
    private final Clock clock;

    public ReportService(ReportRepository repository, Clock clock) {
        this.repository = repository;
        this.clock = clock;
    }

    /** Không nói khoảng nào thì lấy 7 ngày gần nhất. */
    public RevenueReport revenue(LocalDate from, LocalDate to) {
        LocalDate end = to == null ? LocalDate.now(clock) : to;
        LocalDate start = from == null ? end.minusDays(6) : from;
        if (start.isAfter(end) || start.plusYears(1).isBefore(end)) {
            throw new InvalidRequestException("Ngày bắt đầu phải trước ngày kết thúc, và không quá một năm");
        }
        Map<LocalDate, Day> sold = repository.revenueByDay(start, end).stream()
                .collect(Collectors.toMap(Day::date, Function.identity()));
        List<Day> days = start.datesUntil(end.plusDays(1))      // đủ mọi ngày, ngày trống là số 0
                .map(date -> sold.getOrDefault(date, new Day(date, 0, 0)))
                .toList();
        return new RevenueReport(start, end,
                days.stream().mapToLong(Day::orders).sum(),
                days.stream().mapToLong(Day::revenue).sum(), days);
    }
}
```

**Tạo file** `src/main/java/com/example/shop/report/ReportController.java`:

```java
package com.example.shop.report;

import java.time.LocalDate;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class ReportController {

    private final ReportService service;

    public ReportController(ReportService service) {
        this.service = service;
    }

    @GetMapping("/api/reports/revenue")
    public RevenueReport revenue(@RequestParam(required = false) LocalDate from,        // dạng 2026-12-31
                                 @RequestParam(required = false) LocalDate to) {
        return service.revenue(from, to);
    }
}
```

### 6.4. Tạo vài đơn trong quá khứ

Đơn của ta toàn mới đặt hôm nay. Thêm ba đơn cũ đã giao xong, và một đơn cũ đã hủy, bằng SQL:

```sql
INSERT INTO orders (customer_name, phone, address, shipping_method, status, subtotal, shipping_fee, total, created_at) VALUES
  ('Dung',  '0933333333', 'Quận 5',  'standard', 'COMPLETED', 890000,  0,     890000,  NOW() - INTERVAL 5 DAY),
  ('Giang', '0944444444', 'Quận 7',  'express',  'COMPLETED', 250000,  60000, 310000,  NOW() - INTERVAL 3 DAY),
  ('Hải',   '0955555555', 'Quận 10', 'standard', 'COMPLETED', 1140000, 0,     1140000, NOW() - INTERVAL 3 DAY),
  ('Khoa',  '0966666666', 'Quận 1',  'pickup',   'CANCELLED', 890000,  0,     890000,  NOW() - INTERVAL 2 DAY);
INSERT INTO order_items (order_id, product_id, product_name, unit_price, quantity)
SELECT o.id, p.id, p.name, p.price, 1 FROM orders o JOIN products p
  ON (o.customer_name IN ('Dung', 'Hải', 'Khoa') AND p.name = 'Bàn phím cơ')
  OR (o.customer_name IN ('Giang', 'Hải') AND p.name = 'Chuột không dây');
```

```http
GET http://localhost:8080/api/reports/revenue
```

**Trả về `200 OK`:**

```json
{
  "from": "2026-12-22",
  "to": "2026-12-28",
  "orders": 3,
  "revenue": 2340000,
  "days": [
    {"date": "2026-12-22", "orders": 1, "revenue": 890000},
    {"date": "2026-12-23", "orders": 0, "revenue": 0},
    {"date": "2026-12-24", "orders": 2, "revenue": 1450000},
    {"date": "2026-12-25", "orders": 0, "revenue": 0},
    {"date": "2026-12-26", "orders": 0, "revenue": 0},
    {"date": "2026-12-27", "orders": 0, "revenue": 0},
    {"date": "2026-12-28", "orders": 0, "revenue": 0}
  ]
}
```

Ngày của Khoa là 0 vì đơn đã hủy. Hôm nay cũng là 0, vì đơn của Bình mới chỉ đang chờ.

```http
GET http://localhost:8080/api/reports/revenue?from=2026-12-31&to=2026-12-01
```

**Trả về `400 Bad Request`:**

```json
{
  "detail": "Ngày bắt đầu phải trước ngày kết thúc, và không quá một năm",
  "status": 400,
  "title": "Yêu cầu không hợp lệ"
}
```

> Log không hiện câu SQL của báo cáo, vì `org.hibernate.SQL` chỉ ghi câu của Hibernate. Muốn thấy câu của `JdbcClient` thì bật thêm `org.springframework.jdbc.core: debug` như bài 9.

### 6.5. Chọn công cụ nào?

| Việc | Dùng |
| :--- | :--- |
| Lấy ra, sửa, lưu lại, có luật kèm theo | JPA |
| Danh sách có bộ lọc | JPA với `Specification` |
| Cộng, đếm, nhóm trên nhiều dòng | SQL qua `JdbcClient` |
| Sửa hàng loạt | Một câu `UPDATE`, bằng `@Modifying` hoặc `JdbcClient` |

Dùng cả hai trong một project là chuyện bình thường, và chúng dùng chung connection pool, chung transaction.

---

## 7. Nhìn lại và lưu

```text
src/main/java/com/example/shop/product/
├── Product.java
├── ProductController.java  # sửa
├── ProductFilter.java      # mới, tham số tìm kiếm
├── ProductRepository.java  # sửa
├── ProductRequest.java
├── ProductResponse.java
├── ProductService.java     # sửa
├── ProductSort.java        # mới, danh sách trắng
└── ProductSpecs.java       # mới, các viên gạch
```

```text
src/main/java/com/example/shop/report/
├── ReportController.java  # mới
├── ReportRepository.java  # mới
├── ReportService.java     # mới
└── RevenueReport.java     # mới
```

```bash
git add .
git commit -m "Bài 14: tìm kiếm, phân trang, báo cáo doanh thu"
```

---

## 8. Đoán kết quả

### 8.1. Trang vượt quá

Có 18 sản phẩm, mỗi trang 12. Gọi `GET /api/products?page=99`. Trả về mã gì, thân là gì?

<details>
<summary><b>Xem đáp án</b></summary>

**Trả về `200 OK`:**

```json
{"items": [], "page": 99, "size": 12, "totalItems": 18, "totalPages": 2}
```

**200** với danh sách rỗng, không phải 404. Câu hỏi "có gì ở trang 99" hợp lệ, và câu trả lời là "không có gì". `totalPages` cho giao diện biết phải quay về đâu.

</details>

### 8.2. Từ khóa có dấu phần trăm

Khách tìm `keyword=%`. Trong `LIKE`, `%` nghĩa là "bất kỳ chuỗi nào". Kết quả là gì, có nguy hiểm không?

<details>
<summary><b>Xem đáp án</b></summary>

Trả về **tất cả** sản phẩm, vì câu thành `LIKE '%%%'`. Không nguy hiểm: từ khóa vẫn được gửi như một **giá trị** (dấu `?` trong log), không thể biến thành lệnh SQL. Muốn tìm đúng ký tự `%` thì phải thoát nó: `cb.like(cot, "%\\%%", '\\')`.

</details>

### 8.3. Ghép chuỗi để sắp xếp

Một bạn viết báo cáo có sắp xếp tùy chọn:

```java
jdbc.sql("SELECT * FROM products ORDER BY " + request.getParameter("sort"))
```

Khách gửi `sort=price; DROP TABLE products` thì sao? Dùng `ORDER BY ?` có được không?

<details>
<summary><b>Xem đáp án</b></summary>

Đây là **SQL injection**: chữ của khách trở thành lệnh. Câu `DROP` thứ hai thường bị driver MySQL chặn vì mặc định không cho chạy hai câu một lúc, nhưng kẻ xấu vẫn có thể viết `sort=(CASE WHEN (SELECT ...) THEN id ELSE price END)` để dò dữ liệu từng chút một.

`ORDER BY ?` không giúp được: tham số chỉ thay cho **giá trị**, không thay được cho tên cột, kết quả là xếp theo một hằng số, tức là không xếp gì. Cách đúng là danh sách trắng, như `ProductSort`.

</details>

---

## 9. Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Một món hiện ở hai trang, món khác biến mất | Thứ tự không ổn định | Thêm `id` vào cuối `Sort` |
| Trang bắt đầu lệch một | `PageRequest` đếm từ 0 | Trừ 1 khi nhận, cộng 1 khi trả |
| `Could not resolve attribute 'prize'` | Gõ sai tên thuộc tính trong `Specification`, chỉ lộ ra lúc chạy | Viết test, hoặc dùng metamodel |
| `firstResult/maxResults specified with collection fetch; applying in memory` | Phân trang cùng lúc lấy kèm một **danh sách** (`@OneToMany`) | Phân trang mã trước, rồi lấy chi tiết theo mã. `@ManyToOne` như `category` thì không sao |
| Báo cáo thiếu ngày cuối | Dùng `<=` với cột có giờ | Mục 6.3 |
| `Failed to convert 'sort'` | Gửi giá trị không có trong enum | Đúng rồi, trả 400 |
| Máy chủ chậm khi ai đó xin trang khổng lồ | Không giới hạn `size` | `@Max` |
| Đã có chỉ mục mà vẫn chậm | Có hàm bao quanh cột, `LIKE` mở đầu bằng `%`, hoặc sai thứ tự cột | Xem `EXPLAIN` |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - Lọc, xếp, cắt trang là việc của **database**, không phải của Java.
> - `Pageable` xin một trang. `Page` thường tốn hai câu SQL: lấy dữ liệu và đếm. `Slice` chỉ một câu.
> - Sắp xếp luôn kết thúc bằng cột **không trùng** để thứ tự ổn định.
> - `Specification` là một điều kiện viết thành object, ghép bằng `and`, `or`.
> - Cho khách chọn cách xếp thì dùng **danh sách trắng**. Luôn giới hạn `size`.
> - Chỉ mục nhiều cột: cột so sánh bằng trước, cột sắp xếp sau. Kiểm chứng bằng `EXPLAIN`.
> - Báo cáo dùng SQL qua `JdbcClient`. Khoảng thời gian viết `>= đầu` và `< cuối cộng một`.

**Trả lời phỏng vấn trong 30 giây:** *"Với tìm kiếm có nhiều điều kiện tùy chọn, em dùng Specification của Spring Data JPA để ghép predicate theo những gì client gửi, kết hợp Pageable và giới hạn page size. Sort em cho chọn từ một enum chứ không nhận tên cột tự do, và luôn thêm id để thứ tự ổn định giữa các trang. Em kiểm tra bằng EXPLAIN và đặt composite index theo cột lọc rồi đến cột sắp xếp. Offset lớn thì chuyển sang keyset pagination. Còn báo cáo tổng hợp em viết SQL trực tiếp với JdbcClient, không load entity."*

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước rồi mới mở gợi ý. Cách của bạn khác lời giải mà chạy đúng thì vẫn đúng.

### 11.1. Dễ: Xếp theo hàng còn nhiều

Thêm cách sắp xếp `STOCK_DESC`: món còn nhiều nhất đứng trước.

<details>
<summary><b>Gợi ý</b></summary>

Chỉ cần thêm một dòng trong `ProductSort`. Nhớ cột `id` ở cuối.

</details>

<details>
<summary><b>Lời giải</b></summary>

Trong `ProductSort.java`, thay:

```java
    NAME(Sort.by("name").and(Sort.by("id")));
```

thành:

```java
    NAME(Sort.by("name").and(Sort.by("id"))),
    STOCK_DESC(Sort.by("stock").descending().and(Sort.by("id")));
```

```http
GET http://localhost:8080/api/products?sort=STOCK_DESC&size=2
```

**Trả về `200 OK`:**

```json
{
  "items": [
    {
      "id": 16,
      "name": "Cáp USB-C 1 mét",
      "price": 90000,
      "stock": 100,
      "available": true,
      "category": {"id": 5, "name": "Phụ kiện"}
    },
    {
      "id": 14,
      "name": "Lót chuột cỡ lớn",
      "price": 150000,
      "stock": 60,
      "available": true,
      "category": {"id": 5, "name": "Phụ kiện"}
    }
  ],
  "page": 1,
  "size": 2,
  "totalItems": 18,
  "totalPages": 9
}
```

Controller, service, repository không đổi dòng nào.

</details>

### 11.2. Vừa: Hàng bán chạy

`GET /api/reports/best-sellers?limit=3` trả về tên, số lượng đã bán, doanh thu của các món bán chạy nhất, tính trên đơn `COMPLETED`.

<details>
<summary><b>Gợi ý</b></summary>

`JOIN order_items` với `orders`, `GROUP BY product_id`, `SUM(quantity)`, `SUM(quantity * unit_price)`. Dùng `unit_price` của dòng hàng, không dùng giá hiện tại. Khi hai món bán bằng nhau thì sao?

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/report/BestSeller.java`:

```java
package com.example.shop.report;

public record BestSeller(long productId, String name, long sold, long revenue) {
}
```

Thêm vào cuối class `ReportRepository`, trước dấu `}` cuối cùng:

```java
    List<BestSeller> bestSellers(int limit) {
        return jdbc.sql("""
                        SELECT i.product_id, MAX(i.product_name) AS name,
                               SUM(i.quantity) AS sold, SUM(i.quantity * i.unit_price) AS revenue
                        FROM order_items i JOIN orders o ON o.id = i.order_id
                        WHERE o.status = 'COMPLETED'
                        GROUP BY i.product_id
                        ORDER BY sold DESC, revenue DESC, i.product_id
                        LIMIT :limit
                        """)
                .param("limit", limit)
                .query(BestSeller.class)
                .list();
    }
```

Thêm vào cuối class `ReportService`, trước dấu `}` cuối cùng:

```java
    public List<BestSeller> bestSellers(int limit) {
        return repository.bestSellers(limit);
    }
```

Thêm vào cuối class `ReportController`, trước dấu `}` cuối cùng:

```java
    @GetMapping("/api/reports/best-sellers")
    public List<BestSeller> bestSellers(@RequestParam(defaultValue = "5") @Min(1) @Max(50) int limit) {
        return service.bestSellers(limit);
    }
```

Cần import thêm: `java.util.List`, `jakarta.validation.constraints.Max`, `jakarta.validation.constraints.Min`.

```http
GET http://localhost:8080/api/reports/best-sellers?limit=3
```

**Trả về `200 OK`:**

```json
[
  {"productId": 1, "name": "Bàn phím cơ", "sold": 2, "revenue": 1780000},
  {"productId": 2, "name": "Chuột không dây", "sold": 2, "revenue": 500000}
]
```

Tên lấy bằng `MAX` vì một sản phẩm có thể từng đổi tên, mà `GROUP BY` chỉ theo mã.

</details>

### 11.3. Khó: Nút "Xem thêm"

Viết `GET /api/products/feed?before=ID&size=5`: trả về các món có mã **nhỏ hơn** `before`, mới nhất trước. Cách này gọi là phân trang theo mốc (keyset). Vì sao nó không chậm đi khi khách kéo xuống rất sâu?

<details>
<summary><b>Gợi ý</b></summary>

`where p.active = true and p.id < :before order by p.id desc`, và một `Limit`. Lần đầu không có `before` thì dùng `Long.MAX_VALUE`. Trả về kèm mốc cho lần sau.

</details>

<details>
<summary><b>Lời giải</b></summary>

Thêm vào cuối interface `ProductRepository`, trước dấu `}` cuối cùng:

```java
    @EntityGraph(attributePaths = "category")
    List<Product> findByActiveTrueAndIdLessThanOrderByIdDesc(Long before, Limit limit);
```

Cần import thêm: `org.springframework.data.domain.Limit`.

Thêm vào `ProductService.java`, ngay trước `private Product find`:

```java
    public record Feed(List<ProductResponse> items, Long nextBefore) {      // null: hết hàng để xem
    }

    public Feed feed(long before, int size) {
        List<ProductResponse> items = repository.findByActiveTrueAndIdLessThanOrderByIdDesc(before, Limit.of(size))
                .stream().map(ProductResponse::from).toList();
        return new Feed(items, items.size() < size ? null : items.getLast().id());
    }
```

Cần import thêm: `org.springframework.data.domain.Limit`.

Thêm vào cuối class `ProductController`, trước dấu `}` cuối cùng:

```java
    @GetMapping("/feed")
    public ProductService.Feed feed(@RequestParam(defaultValue = "9223372036854775807") long before,
                                    @RequestParam(defaultValue = "5") int size) {
        return service.feed(before, size);
    }
```

```http
GET http://localhost:8080/api/products/feed?before=4&size=2
```

**Trả về `200 OK`:**

```json
{
  "items": [
    {
      "id": 3,
      "name": "Tai nghe chụp tai",
      "price": 450000,
      "stock": 0,
      "available": false,
      "category": {"id": 3, "name": "Tai nghe"}
    },
    {
      "id": 2,
      "name": "Chuột không dây",
      "price": 250000,
      "stock": 38,
      "available": true,
      "category": {"id": 2, "name": "Chuột"}
    }
  ],
  "nextBefore": 2
}
```

```text
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.active,p1_0.category_id,c1_0.id,c1_0.name,p1_0.name,p1_0.price,p1_0.stock from products p1_0 join categories c1_0 on c1_0.id=p1_0.category_id where p1_0.active=true and p1_0.id<? order by p1_0.id desc limit ?
```

Database mở mục lục khóa chính, nhảy **thẳng** tới số `before` rồi đọc vài dòng. Không đếm qua dòng nào thừa, nên trang thứ một nghìn nhanh như trang đầu. Đổi lại, không nhảy tới "trang 57" được.

</details>

---

## 12. Câu hỏi ôn tập

### Phân trang

<details>
<summary><b>Câu 1:</b> Vì sao không lấy hết dữ liệu lên Java rồi lọc?</summary>

Phải đọc, truyền và tạo object cho cả bảng chỉ để dùng vài dòng, vừa chậm vừa tốn bộ nhớ.

</details>

<details>
<summary><b>Câu 2:</b> <code>Pageable</code> mang những thông tin gì?</summary>

Trang thứ mấy, bao nhiêu dòng, và xếp theo gì.

</details>

<details>
<summary><b>Câu 3:</b> <code>PageRequest.of(2, 10)</code> lấy những dòng nào?</summary>

Trang thứ ba vì đếm từ 0, tức là các dòng từ 21 tới 30.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao <code>Page</code> thường chạy hai câu SQL?</summary>

Một câu lấy dữ liệu của trang, một câu đếm tổng để biết có bao nhiêu trang.

</details>

<details>
<summary><b>Câu 5:</b> <code>Slice</code> khác <code>Page</code> ở điểm nào?</summary>

`Slice` không đếm tổng, chỉ biết còn trang kế tiếp hay không, nên bớt được một câu.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao phải thêm <code>id</code> vào cuối phần sắp xếp?</summary>

Để thứ tự luôn ổn định khi có nhiều dòng bằng nhau, tránh lặp hoặc sót giữa các trang.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao phải giới hạn <code>size</code>?</summary>

Để không ai xin được một trang khổng lồ làm quá tải máy chủ.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao <code>OFFSET</code> lớn thì chậm?</summary>

Database vẫn phải đi qua hết các dòng bị bỏ rồi mới tới dòng cần lấy.

</details>

<details>
<summary><b>Câu 9:</b> Phân trang theo mốc (keyset) là gì?</summary>

Lấy các dòng đứng sau một giá trị đã biết, ví dụ `id < :before`, nên nhảy thẳng tới được bằng chỉ mục.

</details>

<details>
<summary><b>Câu 10:</b> Hỏi một trang vượt quá số trang thì nên trả gì?</summary>

200 với danh sách rỗng, kèm tổng số trang.

</details>

### Lọc động

<details>
<summary><b>Câu 11:</b> <code>Specification</code> giải quyết vấn đề gì?</summary>

Có nhiều điều kiện tùy chọn thì không phải viết một phương thức cho mỗi cách kết hợp.

</details>

<details>
<summary><b>Câu 12:</b> Ba tham số của lambda <code>Specification</code> là gì?</summary>

Root đại diện cho entity, câu truy vấn, và `CriteriaBuilder` để tạo điều kiện.

</details>

<details>
<summary><b>Câu 13:</b> Repository phải kế thừa thêm gì để dùng <code>Specification</code>?</summary>

`JpaSpecificationExecutor<Product>`.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao cách sắp xếp khách chọn phải là danh sách trắng?</summary>

Để khách không xếp theo cột không được phép, không chèn được SQL, và không chọn cột không có chỉ mục.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao không trả thẳng <code>Page</code> của Spring ra JSON?</summary>

Nó có nhiều thông tin nội bộ và khuôn JSON không được bảo đảm giữ nguyên, nên tự làm một khuôn nhỏ.

</details>

<details>
<summary><b>Câu 16:</b> Controller nhận một <code>record</code> không kèm nhãn <code>@RequestBody</code> thì dữ liệu lấy từ đâu?</summary>

Từ các tham số trên địa chỉ, Spring MVC điền theo tên.

</details>

<details>
<summary><b>Câu 17:</b> SQL injection là gì?</summary>

Dữ liệu của người dùng bị ghép vào câu lệnh và trở thành một phần của lệnh.

</details>

<details>
<summary><b>Câu 18:</b> Từ khóa tìm kiếm trong <code>cb.like(...)</code> có bị SQL injection không?</summary>

Không, vì nó được gửi như một tham số, không ghép vào chuỗi lệnh.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao không thể dùng <code>ORDER BY ?</code> với tên cột?</summary>

Tham số chỉ thay cho giá trị, không thay cho tên cột, nên sẽ xếp theo một hằng số.

</details>

### Chỉ mục

<details>
<summary><b>Câu 20:</b> Chỉ mục giúp gì cho tìm kiếm?</summary>

Cho phép nhảy thẳng tới các dòng cần tìm mà không phải đọc cả bảng.

</details>

<details>
<summary><b>Câu 21:</b> <code>Using filesort</code> trong <code>EXPLAIN</code> nghĩa là gì?</summary>

MySQL phải tự xếp lại kết quả vì không có chỉ mục nào có sẵn thứ tự đó.

</details>

<details>
<summary><b>Câu 22:</b> Tìm theo danh mục rồi xếp theo giá thì chỉ mục nên gồm cột nào, thứ tự ra sao?</summary>

`(category_id, price)`: cột so sánh bằng đứng trước, cột sắp xếp đứng sau.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao <code>LIKE '%chuột%'</code> không dùng được chỉ mục thường?</summary>

Vì không biết ký tự đầu, giống như tra từ điển mà chỉ nhớ chữ ở giữa.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao <code>WHERE DATE(created_at) = '2026-12-31'</code> là không tốt?</summary>

Vì tính toán trên cột làm cho chỉ mục của cột đó không dùng được.

</details>

### Báo cáo

<details>
<summary><b>Câu 25:</b> Vì sao báo cáo nên viết bằng SQL thay vì JPA?</summary>

Báo cáo chỉ cần vài con số tổng hợp, database tính sẵn rồi gửi về, không cần tạo entity.

</details>

<details>
<summary><b>Câu 26:</b> Dùng <code>JdbcClient</code> trong project có JPA được không?</summary>

Được, chúng dùng chung DataSource và cùng tham gia một transaction.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao điều kiện thời gian viết là <code>&gt;= from</code> và <code>&lt; to + 1 ngày</code>?</summary>

Vì cột có cả giờ, `<= to` sẽ chỉ tính tới 0 giờ của ngày cuối.

</details>

<details>
<summary><b>Câu 28:</b> Ngày không có đơn nào thì <code>GROUP BY</code> trả về gì?</summary>

Không trả về dòng nào cho ngày đó, nên phải tự bù số 0 trong Java.

</details>

<details>
<summary><b>Câu 29:</b> Tính doanh thu nên lấy giá từ <code>products</code> hay <code>order_items</code>?</summary>

Từ `order_items`, vì đó là giá thật lúc bán.

</details>

<details>
<summary><b>Câu 30:</b> Khi nào chọn JPA, khi nào chọn SQL?</summary>

JPA khi lấy ra để sửa và áp dụng luật, SQL khi tổng hợp hoặc sửa hàng loạt.

</details>

---

| [« Bài 13: Đơn hàng và transaction](./13-orders-and-transactions.md) | [Về đầu trang](#bài-14-tìm-kiếm-phân-trang-và-báo-cáo-searching-and-reporting) | [Bài 15: Filter và AOP »](./15-filters-and-aop.md) |
| :--- | :---: | ---: |
