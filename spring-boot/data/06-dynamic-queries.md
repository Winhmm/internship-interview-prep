# Bài 6: Tìm kiếm với bộ lọc tùy chọn (Specification)

> **Spring Boot · Data · Bài 6/13**
>
> Trang tìm kiếm có năm ô lọc: tên, danh mục, giá từ, giá đến, còn hàng. Khách điền ô nào thì lọc ô đó. Năm ô bật tắt tùy ý là **32 tổ hợp**. Không ai viết 32 phương thức trong repository cả. Bài này dạy cách ghép điều kiện như ghép hình, thêm phân trang và sắp xếp an toàn.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích vì sao tên phương thức và `@Query` không đủ cho bộ lọc tùy chọn
- [x] Viết từng điều kiện nhỏ bằng `Specification` rồi ghép lại
- [x] Lọc qua quan hệ mà không bị nhân dòng
- [x] Chặn sắp xếp theo cột tùy tiện từ người dùng
- [x] Phân trang nhanh với dữ liệu lớn bằng cách "đi tiếp từ chỗ dừng"

**Bản đồ bài học:**

```mermaid
mindmap
  root((Truy vấn động))
    Vấn đề
      32 tổ hợp
      Nối chuỗi nguy hiểm
    Specification
      Một điều kiện một hàm
      and và or
      Bỏ qua khi trống
    Quan hệ
      join
      exists
    Kết quả
      Phân trang
      Sort có danh sách cho phép
      Keyset
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nghĩ mỗi điều kiện là **một miếng lọc** có thể xếp chồng lên nhau. Miếng nào không cần thì đừng đặt vào.
> 2. Khi dạy, mở một trang bán hàng bất kỳ, đếm số ô lọc, rồi cho lớp tính số tổ hợp.
> 3. Luôn xem câu SQL sinh ra. Specification viết sai vẫn chạy, chỉ là lọc sai.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 3: Một nhiều](./03-one-to-many.md), [Lambda](../../java-core/lambda-and-streams/01-lambda-expressions.md), [Index trong SQL](../../database/sql/07-indexes.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cấu hình database như [bài 1](./01-entity-manager-and-persistence-context.md#11-chuẩn-bị).
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Database là **MySQL 8**, Spring Data JPA 4.1.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Vì sao cách cũ không đủ?](#1-vì-sao-cách-cũ-không-đủ)
2. [Specification đầu tiên](#2-specification-đầu-tiên)
3. [Bộ lọc tùy chọn hoàn chỉnh](#3-bộ-lọc-tùy-chọn-hoàn-chỉnh)
4. [Lọc qua quan hệ](#4-lọc-qua-quan-hệ)
5. [Sắp xếp và phân trang an toàn](#5-sắp-xếp-và-phân-trang-an-toàn)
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

Tiệm kính của chú Sáu có một cái **gọng thử** với năm khe. Mỗi khe cắm được một miếng kính: miếng chống chói, miếng cận, miếng lọc xanh...

Khách tới nói cần gì, chú cắm đúng miếng đó. Cần hai thứ thì cắm hai miếng, ánh sáng phải đi qua **cả hai**. Không cần thì **để trống khe**, ánh sáng đi thẳng qua.

Tiệm đối diện làm kiểu khác: đúc sẵn mỗi tổ hợp một cặp kính. Năm loại miếng thành ba mươi hai cặp treo kín tường. Có thêm loại miếng thứ sáu, họ phải đúc thêm ba mươi hai cặp nữa.

![Gọng thử có năm khe cắm miếng kính, so với bức tường treo 32 cặp kính đúc sẵn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/06-story.png)

Đối chiếu sang Spring Data:

- Mỗi miếng kính là một **`Specification`**: một điều kiện nhỏ.
- Cắm nhiều miếng là **`and`**.
- Khe trống là **`unrestricted()`**: không lọc gì.
- 32 cặp đúc sẵn là 32 phương thức `findByXAndYAndZ...`.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Truy vấn động** | Câu truy vấn thay đổi tùy thứ người dùng chọn | Số miếng kính được cắm |
| **Specification** | Một điều kiện viết thành object, ghép được với nhau | Một miếng kính |
| **Criteria API** | Cách viết truy vấn JPA bằng code Java thay vì chuỗi | Cái máy mài ra miếng kính |
| **`root`** | Đại diện cho entity đang truy vấn | Mắt người đeo |
| **Allow list** | Danh sách những giá trị được chấp nhận | Bảng "chỉ nhận các cỡ sau" |
| **Keyset pagination** | Phân trang bằng cách nhớ dòng cuối cùng đã xem | Kẹp sách vào trang đang đọc |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Viết được bộ lọc nhiều ô có phân trang |
| **Lần hai** | 4, 5 | Lọc qua quan hệ, chặn sắp xếp bừa, phân trang sâu |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi về Criteria, Query by Example, Querydsl |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Vì sao cách cũ không đủ?

**Tên phương thức**: `findByNameContainingAndCategoryAndPriceBetween(...)` luôn đòi đủ mọi tham số. Bỏ trống một ô là phải có phương thức khác.

**`@Query` với `IS NULL`**: nhiều người viết thế này:

```sql
WHERE (:name IS NULL OR p.name LIKE :name)
  AND (:category IS NULL OR p.category = :category)
```

Chạy đúng, nhưng câu SQL lúc nào cũng mang đủ mọi điều kiện, dài dần và khó thêm phần lọc qua quan hệ. Hai, ba ô thì chấp nhận được, nhiều hơn thì rối.

**Nối chuỗi JPQL**: `"... WHERE name = '" + name + "'"`. **Đừng bao giờ.** Đó là SQL injection.

---

## 2. `Specification` đầu tiên

### 2.1. Ba việc cần làm

1. Repository kế thừa thêm `JpaSpecificationExecutor`.
2. Viết mỗi điều kiện thành một hàm.
3. Ghép lại rồi đưa cho `findAll`.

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
    private String category;
    private int price;
    private int stock;

    protected Product() { }

    public Product(String name, String category, int price, int stock) {
        this.name = name;
        this.category = category;
        this.price = price;
        this.stock = stock;
    }

    public Long getId() { return id; }
    public String getName() { return name; }
    public int getPrice() { return price; }
}
```

```java
// ProductRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.JpaSpecificationExecutor;

public interface ProductRepository extends JpaRepository<Product, Long>, JpaSpecificationExecutor<Product> { }
```

```java
// ProductSpecs.java
package com.example.demo;

import org.springframework.data.jpa.domain.Specification;

public final class ProductSpecs {

    private ProductSpecs() { }

    public static Specification<Product> nameContains(String text) {
        return (root, query, builder) -> builder.like(root.get("name"), "%" + text + "%");
    }

    public static Specification<Product> inCategory(String category) {
        return (root, query, builder) -> builder.equal(root.get("category"), category);
    }

    public static Specification<Product> priceAtMost(int max) {
        return (root, query, builder) -> builder.lessThanOrEqualTo(root.get("price"), max);
    }

    public static Specification<Product> inStock() {
        return (root, query, builder) -> builder.greaterThan(root.get("stock"), 0);
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.data.jpa.domain.Specification;

import java.util.List;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        ProductRepository products = SpringApplication.run(DemoApplication.class, args).getBean(ProductRepository.class);
        products.saveAll(List.of(
                new Product("Trà sữa", "drink", 30_000, 5),
                new Product("Trà đào", "drink", 35_000, 0),
                new Product("Bánh trà xanh", "cake", 28_000, 7),
                new Product("Cà phê", "drink", 25_000, 9)));

        System.out.println("--- tên có chữ trà");
        print(products.findAll(ProductSpecs.nameContains("trà")));

        System.out.println("--- đồ uống, tối đa 30.000, còn hàng");
        print(products.findAll(ProductSpecs.inCategory("drink")
                .and(ProductSpecs.priceAtMost(30_000))
                .and(ProductSpecs.inStock())));

        System.out.println("--- bánh HOẶC từ 35.000 trở lên");
        print(products.findAll(ProductSpecs.inCategory("cake")
                .or(Specification.not(ProductSpecs.priceAtMost(34_999)))));
    }

    static void print(List<Product> products) {
        System.out.println(products.stream().map(Product::getName).toList());
    }
}
```

**Kết quả:**

```text
--- tên có chữ trà
Hibernate: select p1_0.id,p1_0.category,p1_0.name,p1_0.price,p1_0.stock from products p1_0 where p1_0.name like ? escape ''
[Trà sữa, Trà đào, Bánh trà xanh]
--- đồ uống, tối đa 30.000, còn hàng
Hibernate: select p1_0.id,p1_0.category,p1_0.name,p1_0.price,p1_0.stock from products p1_0 where p1_0.category=? and p1_0.price<=? and p1_0.stock>?
[Trà sữa, Cà phê]
--- bánh HOẶC từ 35.000 trở lên
Hibernate: select p1_0.id,p1_0.category,p1_0.name,p1_0.price,p1_0.stock from products p1_0 where p1_0.category=? or p1_0.price>?
[Trà đào, Bánh trà xanh]
```

Câu SQL chỉ chứa **đúng** những điều kiện bạn ghép. `"trà"` tìm được cả "Trà" vì bảng mã mặc định của MySQL không phân biệt hoa thường.

### 2.2. Đọc cái lambda ba tham số

```java
(root, query, builder) -> builder.equal(root.get("category"), category)
```

| Tham số | Là gì | Ví dụ |
| :--- | :--- | :--- |
| `root` | Entity đang truy vấn, tương đương chữ `p` trong `FROM Product p` | `root.get("price")` |
| `query` | Cả câu truy vấn, ít khi đụng tới | `query.distinct(true)` |
| `builder` | Nhà máy tạo điều kiện | `equal`, `like`, `between`, `isNull` |

Giá trị khách nhập luôn được gửi riêng dưới dạng tham số `?`, nên an toàn với SQL injection.

---

## 3. Bộ lọc tùy chọn hoàn chỉnh

Ý tưởng: ô nào trống thì trả về `unrestricted()`, tức là **khe trống**. Gói tất cả ô lọc vào một `record`:

```java
// ProductFilter.java
package com.example.demo;

import org.springframework.data.jpa.domain.Specification;

public record ProductFilter(String name, String category, Integer minPrice, Integer maxPrice, Boolean inStock) {

    public Specification<Product> toSpecification() {
        return Specification.allOf(
                when(name != null && !name.isBlank(), (root, q, cb) -> cb.like(root.get("name"), "%" + name.strip() + "%")),
                when(category != null, (root, q, cb) -> cb.equal(root.get("category"), category)),
                when(minPrice != null, (root, q, cb) -> cb.greaterThanOrEqualTo(root.get("price"), minPrice)),
                when(maxPrice != null, (root, q, cb) -> cb.lessThanOrEqualTo(root.get("price"), maxPrice)),
                when(Boolean.TRUE.equals(inStock), (root, q, cb) -> cb.greaterThan(root.get("stock"), 0)));
    }

    private static Specification<Product> when(boolean present, Specification<Product> specification) {
        return present ? specification : Specification.unrestricted();
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Sort;

import java.util.List;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        ProductRepository products = SpringApplication.run(DemoApplication.class, args).getBean(ProductRepository.class);
        products.saveAll(List.of(
                new Product("Trà sữa", "drink", 30_000, 5),
                new Product("Trà đào", "drink", 35_000, 0),
                new Product("Bánh trà xanh", "cake", 28_000, 7),
                new Product("Cà phê", "drink", 25_000, 9)));

        System.out.println("--- không điền gì");
        search(products, new ProductFilter(null, null, null, null, null));
        System.out.println("--- chỉ điền giá tối đa");
        search(products, new ProductFilter("  ", null, null, 28_000, null));
        System.out.println("--- điền ba ô");
        search(products, new ProductFilter("trà", "drink", null, null, true));
    }

    static void search(ProductRepository products, ProductFilter filter) {
        Page<Product> page = products.findAll(filter.toSpecification(), PageRequest.of(0, 2, Sort.by("price")));
        System.out.println(page.getContent().stream().map(Product::getName).toList() + " / tổng " + page.getTotalElements());
    }
}
```

**Kết quả:**

```text
--- không điền gì
Hibernate: select p1_0.id,p1_0.category,p1_0.name,p1_0.price,p1_0.stock from products p1_0 order by p1_0.price limit ?,?
Hibernate: select count(p1_0.id) from products p1_0
[Cà phê, Bánh trà xanh] / tổng 4
--- chỉ điền giá tối đa
Hibernate: select p1_0.id,p1_0.category,p1_0.name,p1_0.price,p1_0.stock from products p1_0 where p1_0.price<=? order by p1_0.price limit ?,?
Hibernate: select count(p1_0.id) from products p1_0 where p1_0.price<=?
[Cà phê, Bánh trà xanh] / tổng 2
--- điền ba ô
Hibernate: select p1_0.id,p1_0.category,p1_0.name,p1_0.price,p1_0.stock from products p1_0 where p1_0.name like ? escape '' and p1_0.category=? and p1_0.stock>? order by p1_0.price limit ?,?
[Trà sữa] / tổng 1
```

Một phương thức, ba câu SQL khác nhau. Không điền gì thì không có `WHERE`. Phân trang và câu đếm cũng tự dùng đúng bộ lọc đó.

---

## 4. Lọc qua quan hệ

Tìm sản phẩm có **ít nhất một** đánh giá từ 4 sao. `join` thẳng thì sản phẩm có ba đánh giá 5 sao sẽ hiện ba lần:

```java
// Product.java
package com.example.demo;

import jakarta.persistence.CascadeType;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.OneToMany;
import jakarta.persistence.Table;

import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "products")
public class Product {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;

    @OneToMany(mappedBy = "product", cascade = CascadeType.ALL)
    private List<Review> reviews = new ArrayList<>();

    protected Product() { }
    public Product(String name, int... stars) {
        this.name = name;
        for (int s : stars) reviews.add(new Review(this, s));
    }
    public String getName() { return name; }
}
```

```java
// Review.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.Table;

@Entity
@Table(name = "reviews")
public class Review {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private int stars;
    @ManyToOne(fetch = FetchType.LAZY) @JoinColumn(name = "product_id")
    private Product product;
    protected Review() { }
    Review(Product product, int stars) { this.product = product; this.stars = stars; }
}
```

```java
// ProductRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.JpaSpecificationExecutor;

public interface ProductRepository extends JpaRepository<Product, Long>, JpaSpecificationExecutor<Product> { }
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.data.jpa.domain.Specification;

import java.util.List;

@SpringBootApplication
public class DemoApplication {

    static Specification<Product> byJoin(int stars) {
        return (root, query, builder) ->
                builder.greaterThanOrEqualTo(root.join("reviews").get("stars"), stars);
    }

    static Specification<Product> byExists(int stars) {
        return (root, query, builder) -> {
            var subquery = query.subquery(Integer.class);
            var review = subquery.from(Review.class);
            subquery.select(builder.literal(1)).where(
                    builder.equal(review.get("product"), root),
                    builder.greaterThanOrEqualTo(review.get("stars"), stars));
            return builder.exists(subquery);
        };
    }

    public static void main(String[] args) {
        ProductRepository products = SpringApplication.run(DemoApplication.class, args).getBean(ProductRepository.class);
        products.saveAll(List.of(new Product("Trà sữa", 5, 5, 4), new Product("Cà phê", 2), new Product("Bánh")));

        System.out.println("--- join");
        System.out.println(products.count(byJoin(4)) + " kết quả");
        System.out.println("--- exists");
        System.out.println(products.count(byExists(4)) + " kết quả");
    }
}
```

**Kết quả:**

```text
--- join
Hibernate: select count(p1_0.id) from products p1_0 join reviews r1_0 on p1_0.id=r1_0.product_id where r1_0.stars>=?
3 kết quả
--- exists
Hibernate: select count(p1_0.id) from products p1_0 where exists(select 1 from reviews r1_0 where r1_0.product_id=p1_0.id and r1_0.stars>=?)
1 kết quả
```

`JOIN` đếm ra 3 trong khi chỉ có **một** sản phẩm. Có hai cách sửa: `query.distinct(true)`, hoặc `EXISTS`. `EXISTS` thường tốt hơn: dừng ngay khi thấy đánh giá đầu tiên, và không ảnh hưởng tới sắp xếp hay phân trang.

---

## 5. Sắp xếp và phân trang an toàn

### 5.1. Đừng nhận tên cột bất kỳ từ người dùng

Nhận thẳng `Pageable` ở controller thì khách gửi được `?sort=password`. Ít thì lỗi `500`, nhiều thì lộ thông tin: sắp theo cột bí mật rồi quan sát thứ tự là đoán được giá trị. Dùng danh sách cho phép:

```java
public enum ProductSort {
    NEWEST(Sort.by(Sort.Direction.DESC, "id")),
    CHEAPEST(Sort.by("price").and(Sort.by("id"))),
    NAME(Sort.by("name").and(Sort.by("id")));

    private final Sort sort;
    ProductSort(Sort sort) { this.sort = sort; }
    public Sort toSort() { return sort; }
}
```

Để ý `and(Sort.by("id"))`: nhiều món cùng giá thì database trả về thứ tự **không cố định**, món ở trang 1 có thể hiện lại ở trang 2. Thêm `id` vào cuối là hết.

### 5.2. Trang thứ một nghìn vì sao chậm?

`LIMIT 20 OFFSET 20000` bắt database đọc 20 020 dòng rồi vứt 20 000 dòng đầu. Trang càng sâu càng chậm.

![Phân trang bằng offset phải lật từ đầu, keyset thì mở ngay chỗ kẹp sách](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-data/06-keyset.png)

**Keyset** dùng cái kẹp sách: "cho tôi 20 dòng **sau dòng số 20000**". Với index, trang nào cũng nhanh như nhau:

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
    protected Product() { }
    public Product(String name) { this.name = name; }
    public Long getId() { return id; }
    public String getName() { return name; }
}
```

```java
// ProductRepository.java
package com.example.demo;

import org.springframework.data.domain.Limit;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.List;

public interface ProductRepository extends JpaRepository<Product, Long> {
    List<Product> findByIdLessThanOrderByIdDesc(Long lastSeenId, Limit limit);
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.data.domain.Limit;

import java.util.List;
import java.util.stream.IntStream;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        ProductRepository products = SpringApplication.run(DemoApplication.class, args).getBean(ProductRepository.class);
        products.saveAll(IntStream.rangeClosed(1, 7).mapToObj(i -> new Product("món " + i)).toList());

        System.out.println("--- kéo xuống dần, mỗi lần 3 món");
        Long lastSeen = Long.MAX_VALUE;
        while (true) {
            List<Product> page = products.findByIdLessThanOrderByIdDesc(lastSeen, Limit.of(3));
            if (page.isEmpty()) break;
            System.out.println(page.stream().map(Product::getName).toList());
            lastSeen = page.getLast().getId();
        }
    }
}
```

**Kết quả:**

```text
--- kéo xuống dần, mỗi lần 3 món
Hibernate: select p1_0.id,p1_0.name from products p1_0 where p1_0.id<? order by p1_0.id desc limit ?
[món 7, món 6, món 5]
Hibernate: select p1_0.id,p1_0.name from products p1_0 where p1_0.id<? order by p1_0.id desc limit ?
[món 4, món 3, món 2]
Hibernate: select p1_0.id,p1_0.name from products p1_0 where p1_0.id<? order by p1_0.id desc limit ?
[món 1]
Hibernate: select p1_0.id,p1_0.name from products p1_0 where p1_0.id<? order by p1_0.id desc limit ?
```

| | Offset (`Pageable`) | Keyset |
| :--- | :--- | :--- |
| Nhảy thẳng tới trang 57 | Được | Không |
| Trang sâu | Chậm dần | Luôn nhanh |
| Có dữ liệu mới chen vào giữa lúc xem | Bị lặp hoặc sót dòng | Không bị |
| Hợp với | Trang quản trị, có số trang | Kiểu "xem thêm", cuộn vô tận, API |

Spring Data cũng có kiểu `Window` và `ScrollPosition` làm sẵn việc này khi sắp theo nhiều cột.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Tránh gõ sai tên thuộc tính

`root.get("prcie")` biên dịch bình thường, chỉ lỗi khi chạy. Thêm `hibernate-processor` vào phần annotation processor thì lúc biên dịch nó sinh ra class `Product_`, và bạn viết `root.get(Product_.price)`. Gõ sai là đỏ ngay.

### 6.2. Query by Example

Điền một object mẫu rồi tìm những dòng giống nó: `products.findAll(Example.of(probe))`. Rất ngắn, nhưng chỉ làm được phép **bằng** và so chuỗi, không có `>`, `<`, không có `OR` theo nhóm. Hợp với màn hình quản trị đơn giản.

### 6.3. Querydsl

Thư viện riêng, viết đẹp hơn: `product.price.loe(30000).and(product.stock.gt(0))`. Đổi lại phải thêm phụ thuộc và bước sinh code. Với dự án mới, `Specification` có sẵn là đủ cho đa số trường hợp.

### 6.4. `LIKE '%trà%'` có dùng được index không?

**Không.** Dấu `%` ở đầu khiến database phải đọc cả bảng. Vài nghìn dòng thì không sao. Vài triệu dòng thì cần full-text index của MySQL, hoặc công cụ tìm kiếm riêng như Elasticsearch.

### 6.5. Khách nhập dấu `%` thì sao?

`%` và `_` có nghĩa đặc biệt trong `LIKE`. Khách gõ `%` là ra tất cả. Muốn tìm đúng ký tự đó, phải thêm dấu thoát: `builder.like(path, "%" + escape(text) + "%", '\\')`. Phương thức `ContainingXxx` của Spring Data tự làm việc này.

---

## 7. Đoán kết quả

### 7.1. Có bao nhiêu điều kiện trong `WHERE`?

`new ProductFilter("", "drink", 0, null, false).toSpecification()`, với `ProductFilter` ở mục 3.

<details>
<summary><b>Xem đáp án</b></summary>

**Hai**: `category = 'drink'` và `price >= 0`. Tên rỗng bị bỏ qua, `maxPrice` là `null` bị bỏ qua, `inStock = false` cũng bị bỏ qua. `minPrice = 0` khác `null` nên vẫn vào, dù không lọc được gì.

</details>

### 7.2. `and` và `or` trộn nhau

`a.or(b).and(c)` nghĩa là gì?

<details>
<summary><b>Xem đáp án</b></summary>

**(a hoặc b) và c.** Gọi phương thức chạy từ trái qua phải, không có chuyện `and` được ưu tiên như trong SQL. Muốn "a hoặc (b và c)" thì viết `a.or(b.and(c))`.

</details>

---

## 8. Ví dụ tổng hợp

API tìm kiếm sản phẩm đầy đủ: lọc tùy chọn, kiểm tra dữ liệu vào, sắp xếp có danh sách cho phép, phân trang có giới hạn.

```java
// Product.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Index;
import jakarta.persistence.Table;

@Entity
@Table(name = "products", indexes = @Index(columnList = "category, price"))
public class Product {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private String category;
    private int price;

    protected Product() { }
    public Product(String name, String category, int price) {
        this.name = name; this.category = category; this.price = price;
    }
    public Long getId() { return id; }
    public String getName() { return name; }
    public int getPrice() { return price; }
}
```

```java
// ProductRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.JpaSpecificationExecutor;

public interface ProductRepository extends JpaRepository<Product, Long>, JpaSpecificationExecutor<Product> { }
```

```java
// ProductSort.java
package com.example.demo;

import org.springframework.data.domain.Sort;

public enum ProductSort {
    NEWEST(Sort.by(Sort.Direction.DESC, "id")),
    CHEAPEST(Sort.by("price").and(Sort.by("id")));

    private final Sort sort;
    ProductSort(Sort sort) { this.sort = sort; }
    public Sort toSort() { return sort; }
}
```

```java
// ProductSearch.java
package com.example.demo;

import jakarta.validation.constraints.AssertTrue;
import jakarta.validation.constraints.Max;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.PositiveOrZero;
import jakarta.validation.constraints.Size;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.jpa.domain.Specification;

import java.util.ArrayList;
import java.util.List;

public record ProductSearch(
        @Size(max = 50) String name,
        String category,
        @PositiveOrZero Integer minPrice,
        @PositiveOrZero Integer maxPrice,
        ProductSort sort,
        @Min(0) Integer page,
        @Min(1) @Max(100) Integer size) {

    public ProductSearch {
        if (sort == null) sort = ProductSort.NEWEST;
        if (page == null) page = 0;
        if (size == null) size = 20;
    }

    @AssertTrue(message = "minPrice phải nhỏ hơn hoặc bằng maxPrice")
    public boolean isPriceRangeValid() {
        return minPrice == null || maxPrice == null || minPrice <= maxPrice;
    }

    Specification<Product> filter() {
        List<Specification<Product>> parts = new ArrayList<>();
        if (name != null && !name.isBlank()) parts.add((r, q, cb) -> cb.like(r.get("name"), "%" + name.strip() + "%"));
        if (category != null) parts.add((r, q, cb) -> cb.equal(r.get("category"), category));
        if (minPrice != null) parts.add((r, q, cb) -> cb.ge(r.get("price"), minPrice));
        if (maxPrice != null) parts.add((r, q, cb) -> cb.le(r.get("price"), maxPrice));
        return Specification.allOf(parts);
    }

    PageRequest pageRequest() { return PageRequest.of(page, size, sort.toSort()); }
}
```

```java
// ProductController.java
package com.example.demo;

import jakarta.validation.Valid;
import org.springframework.data.domain.Page;
import org.springframework.http.HttpStatus;
import org.springframework.validation.BindException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
public class ProductController {

    public record ProductView(Long id, String name, int price) { }
    public record PageView(List<ProductView> items, long total) { }

    private final ProductRepository products;

    public ProductController(ProductRepository products) { this.products = products; }

    @GetMapping("/products")
    public PageView search(@Valid @ModelAttribute ProductSearch search) {
        Page<Product> page = products.findAll(search.filter(), search.pageRequest());
        return new PageView(page.map(p -> new ProductView(p.getId(), p.getName(), p.getPrice())).getContent(),
                page.getTotalElements());
    }

    @ExceptionHandler(BindException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public List<String> badRequest(BindException e) {
        return e.getFieldErrors().stream().map(x -> x.getField() + ": " + x.getDefaultMessage()).toList();
    }
}
```

(Dữ liệu mẫu: Trà sữa 30 000, Trà đào 35 000, Bánh trà xanh 28 000, Cà phê 25 000.)

```console
$ curl "localhost:8080/products?category=drink&sort=CHEAPEST&size=2"
{"items":[{"id":4,"name":"Cà phê","price":25000},{"id":1,"name":"Trà sữa","price":30000}],"total":3}
$ curl "localhost:8080/products?maxPrice=28000"
{"items":[{"id":4,"name":"Cà phê","price":25000},{"id":3,"name":"Bánh trà xanh","price":28000}],"total":2}
$ curl "localhost:8080/products?minPrice=50000&maxPrice=10000"
["priceRangeValid: minPrice phải nhỏ hơn hoặc bằng maxPrice"]
```

`@ModelAttribute` gom mọi tham số trên địa chỉ vào `ProductSearch`. Thêm một ô lọc mới là thêm một thuộc tính và một dòng trong `filter()`.

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `Could not resolve attribute 'prcie'` | Sai tên thuộc tính trong `root.get` | Dùng class sinh sẵn `Product_` |
| Kết quả bị lặp | `join` qua danh sách | `EXISTS`, hoặc `query.distinct(true)` |
| Món ở trang 1 lại hiện ở trang 2 | Sắp theo cột có giá trị trùng | Thêm `id` vào cuối `Sort` |
| Trang sâu rất chậm | `OFFSET` lớn | Keyset |
| `500` khi khách gửi `sort` lạ | Nhận thẳng `Pageable` | Danh sách cho phép |
| Tìm kiếm chậm khi dữ liệu nhiều | `LIKE '%...%'` không dùng được index | Full-text index |
| `NullPointerException` khi ghép điều kiện | Trả về `null` cho ô trống | `Specification.unrestricted()` |

---

## 10. Tóm tắt nhanh

- Nhiều ô lọc tùy chọn thì dùng **`Specification`**: mỗi điều kiện một hàm, ghép bằng `and`, `or`, `allOf`.
- Ô trống trả về **`unrestricted()`**.
- Repository thêm `JpaSpecificationExecutor`.
- Lọc qua danh sách con: **`EXISTS`** hơn `JOIN`.
- **Không** nhận tên cột sắp xếp tùy ý. Luôn thêm `id` để thứ tự ổn định.
- Trang quản trị dùng offset. Cuộn vô tận, API lớn dùng **keyset**.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Ghép điều kiện

Đã có `inCategory`, `priceAtMost`, `inStock`. Viết biểu thức cho: "đồ uống còn hàng, **hoặc** bất kỳ món nào dưới 10 000".

<details>
<summary><b>Xem đáp án</b></summary>

```java
inCategory("drink").and(inStock()).or(priceAtMost(9_999))
```

Chạy từ trái sang phải: (đồ uống và còn hàng) hoặc rẻ. Đúng ý. Nếu viết `priceAtMost(9_999).or(inCategory("drink")).and(inStock())` thì món rẻ cũng phải còn hàng, sai ý.

</details>

### 11.2. Vừa: Tìm đơn hàng

`PurchaseOrder(customer, status, total)`. Viết hàm `search(Set<String> statuses, Integer minTotal)`: tập rỗng thì không lọc trạng thái. Dữ liệu: An PAID 50, Chi NEW 90, Lan PAID 120, Bình CANCELLED 200. Tìm trạng thái PAID hoặc NEW, từ 60 trở lên:

```text
[Chi, Lan]
4
```

<details>
<summary><b>Gợi ý</b></summary>

`root.get("status").in(statuses)`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// PurchaseOrder.java
package com.example.demo;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "orders")
public class PurchaseOrder {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String customer;
    private String status;
    private int total;
    protected PurchaseOrder() { }
    public PurchaseOrder(String customer, String status, int total) {
        this.customer = customer; this.status = status; this.total = total;
    }
    public String getCustomer() { return customer; }
}
```

```java
// OrderRepository.java
package com.example.demo;

import org.springframework.data.domain.Sort;
import org.springframework.data.jpa.domain.Specification;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.JpaSpecificationExecutor;

import java.util.List;
import java.util.Set;

public interface OrderRepository extends JpaRepository<PurchaseOrder, Long>, JpaSpecificationExecutor<PurchaseOrder> {

    default List<PurchaseOrder> search(Set<String> statuses, Integer minTotal) {
        Specification<PurchaseOrder> filter = Specification.unrestricted();
        if (!statuses.isEmpty()) {
            filter = filter.and((root, query, builder) -> root.get("status").in(statuses));
        }
        if (minTotal != null) {
            filter = filter.and((root, query, builder) -> builder.ge(root.get("total"), minTotal));
        }
        return findAll(filter, Sort.by("id"));
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

import java.util.List;
import java.util.Set;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        OrderRepository orders = SpringApplication.run(DemoApplication.class, args).getBean(OrderRepository.class);
        orders.saveAll(List.of(new PurchaseOrder("An", "PAID", 50), new PurchaseOrder("Chi", "NEW", 90),
                new PurchaseOrder("Lan", "PAID", 120), new PurchaseOrder("Bình", "CANCELLED", 200)));
        System.out.println(orders.search(Set.of("PAID", "NEW"), 60).stream().map(PurchaseOrder::getCustomer).toList());
        System.out.println(orders.search(Set.of(), null).size());
    }
}
```

Phương thức `default` trong interface repository giúp service gọi `orders.search(...)` gọn gàng, không phải biết tới `Specification`.

</details>

### 11.3. Khó: Keyset theo giá

Danh sách sắp theo giá tăng dần, nhiều món cùng giá. Chỉ nhớ "giá cuối cùng đã xem" thì sót món. Viết điều kiện đúng cho trang kế tiếp, khi dòng cuối của trang trước có giá `p` và `id` là `i`.

<details>
<summary><b>Gợi ý</b></summary>

Cần tìm những dòng đứng **sau** cặp `(p, i)`: giá lớn hơn, **hoặc** cùng giá mà `id` lớn hơn.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
static Specification<Product> after(int price, long id) {
    return (root, query, builder) -> builder.or(
            builder.greaterThan(root.get("price"), price),
            builder.and(
                    builder.equal(root.get("price"), price),
                    builder.greaterThan(root.get("id"), id)));
}
```

Tương đương SQL:

```sql
WHERE price > :p OR (price = :p AND id > :i)
ORDER BY price, id
LIMIT 20
```

Kèm index `(price, id)` thì trang nào cũng nhanh. Đây chính là việc `KeysetScrollPosition` của Spring Data làm hộ.

</details>

---

## 12. Câu hỏi ôn tập

### Vấn đề

<details>
<summary><b>Câu 1:</b> Năm ô lọc tùy chọn có bao nhiêu tổ hợp?</summary>

32, vì mỗi ô có hai trạng thái: có điền hoặc không.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao không dùng tên phương thức cho bộ lọc tùy chọn?</summary>

Mỗi phương thức đòi đủ tham số, nên phải viết một phương thức cho mỗi tổ hợp.

</details>

<details>
<summary><b>Câu 3:</b> Nhược điểm của <code>:name IS NULL OR p.name = :name</code>?</summary>

Câu SQL luôn mang đủ mọi điều kiện, dài và khó mở rộng khi có quan hệ.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao không được nối chuỗi để tạo truy vấn?</summary>

Dễ bị SQL injection. Giá trị phải đi qua tham số.

</details>

### Specification

<details>
<summary><b>Câu 5:</b> <code>Specification</code> là gì?</summary>

Một điều kiện truy vấn viết thành object, ghép được với điều kiện khác.

</details>

<details>
<summary><b>Câu 6:</b> Repository cần gì để dùng <code>Specification</code>?</summary>

Kế thừa thêm `JpaSpecificationExecutor<Product>`.

</details>

<details>
<summary><b>Câu 7:</b> Ba tham số của lambda trong <code>Specification</code> là gì?</summary>

`root` là entity, `query` là cả câu truy vấn, `builder` là nơi tạo điều kiện.

</details>

<details>
<summary><b>Câu 8:</b> Ô lọc trống thì trả về gì?</summary>

`Specification.unrestricted()`, nghĩa là không thêm điều kiện.

</details>

<details>
<summary><b>Câu 9:</b> <code>Specification.allOf(...)</code> làm gì?</summary>

Ghép mọi điều kiện bằng `AND`.

</details>

<details>
<summary><b>Câu 10:</b> <code>a.or(b).and(c)</code> tương đương biểu thức nào?</summary>

`(a OR b) AND c`, vì các lời gọi chạy từ trái sang phải.

</details>

<details>
<summary><b>Câu 11:</b> Giá trị khách nhập trong <code>Specification</code> có an toàn với SQL injection không?</summary>

Có, chúng được gửi dưới dạng tham số `?`.

</details>

<details>
<summary><b>Câu 12:</b> Làm sao tránh gõ sai tên thuộc tính?</summary>

Sinh class `Product_` bằng `hibernate-processor`, rồi viết `root.get(Product_.price)`.

</details>

### Quan hệ

<details>
<summary><b>Câu 13:</b> Lọc qua <code>join</code> với danh sách con gặp vấn đề gì?</summary>

Dòng cha bị lặp theo số con khớp, làm sai cả số đếm.

</details>

<details>
<summary><b>Câu 14:</b> Hai cách sửa?</summary>

`query.distinct(true)` hoặc dùng `EXISTS` với truy vấn con.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao <code>EXISTS</code> thường tốt hơn?</summary>

Dừng ngay khi thấy một dòng khớp, và không nhân dòng nên phân trang vẫn đúng.

</details>

### Sắp xếp

<details>
<summary><b>Câu 16:</b> Vì sao không nhận tên cột sắp xếp tùy ý từ người dùng?</summary>

Có thể gây lỗi 500, hoặc để lộ thông tin của cột bí mật qua thứ tự.

</details>

<details>
<summary><b>Câu 17:</b> Cách nhận kiểu sắp xếp an toàn?</summary>

Dùng `enum` liệt kê các kiểu cho phép, mỗi kiểu ứng với một `Sort`.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao nên thêm <code>id</code> vào cuối <code>Sort</code>?</summary>

Khi nhiều dòng cùng giá trị, thứ tự không cố định, dễ lặp hoặc sót giữa các trang.

</details>

### Phân trang

<details>
<summary><b>Câu 19:</b> Vì sao <code>OFFSET</code> lớn lại chậm?</summary>

Database phải đọc và bỏ hết các dòng đứng trước.

</details>

<details>
<summary><b>Câu 20:</b> Keyset pagination hoạt động thế nào?</summary>

Nhớ dòng cuối đã xem rồi lấy các dòng đứng sau nó, ví dụ `WHERE id < :last ORDER BY id DESC LIMIT 20`.

</details>

<details>
<summary><b>Câu 21:</b> Keyset không làm được gì?</summary>

Không nhảy thẳng tới một số trang bất kỳ.

</details>

<details>
<summary><b>Câu 22:</b> Khách đang xem mà có dữ liệu mới, offset gặp chuyện gì?</summary>

Các dòng bị đẩy lùi, khách thấy lại dòng cũ hoặc sót dòng.

</details>

<details>
<summary><b>Câu 23:</b> Keyset theo giá cần nhớ những gì?</summary>

Cả giá và `id` của dòng cuối, vì nhiều món có thể cùng giá.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao phải giới hạn <code>size</code>?</summary>

Để khách không yêu cầu một trang chứa cả bảng.

</details>

### Khác

<details>
<summary><b>Câu 25:</b> <code>LIKE '%trà%'</code> có dùng được index thường không?</summary>

Không, vì có `%` ở đầu. Dữ liệu lớn cần full-text index.

</details>

<details>
<summary><b>Câu 26:</b> Query by Example hợp với việc gì?</summary>

Màn hình lọc đơn giản chỉ có phép bằng và so chuỗi.

</details>

<details>
<summary><b>Câu 27:</b> Khách gõ ký tự <code>%</code> vào ô tìm kiếm thì sao?</summary>

Nó thành ký tự đại diện và khớp mọi thứ, nếu không thêm dấu thoát.

</details>

<details>
<summary><b>Câu 28:</b> <code>@ModelAttribute</code> với một <code>record</code> để làm gì?</summary>

Gom nhiều tham số trên địa chỉ vào một object, kèm kiểm tra bằng `@Valid`.

</details>

<details>
<summary><b>Câu 29:</b> Kiểm tra <code>minPrice &lt;= maxPrice</code> đặt ở đâu?</summary>

Trong `record` bằng một phương thức có `@AssertTrue`, vì nó liên quan tới hai trường.

</details>

<details>
<summary><b>Câu 30:</b> Đặt hàm <code>search</code> ở phương thức <code>default</code> của repository có lợi gì?</summary>

Service không cần biết tới `Specification`, chỉ gọi một phương thức có tên rõ nghĩa.

</details>

---

| [« Bài 5: Tải dữ liệu và Projection](./05-fetching-and-projections.md) | [Về đầu trang](#bài-6-tìm-kiếm-với-bộ-lọc-tùy-chọn-specification) | [Bài 7: Auditing và khóa dòng »](./07-auditing-and-locking.md) |
| :--- | :---: | ---: |
