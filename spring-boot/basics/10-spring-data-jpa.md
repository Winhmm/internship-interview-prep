# Bài 10: Spring Data JPA và Hibernate (Spring Data JPA)

> **Spring Boot · Căn bản · Bài 10/20**
>
> `ProductRepository` ở bài trước dài năm mươi dòng, nhắc tên từng cột năm sáu lần, và mỗi bảng mới lại viết một class gần giống hệt. Bài này thay nó bằng **một interface rỗng ba dòng**. Nghe như phép thuật, nhưng tới cuối bài bạn sẽ biết chính xác ai viết câu SQL, lúc nào nó được gửi đi, và vì sao có lúc bạn **không gọi save** mà dữ liệu vẫn được lưu. Phần cuối đó, *persistence context*, là chỗ phân biệt người dùng JPA với người hiểu JPA.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt JPA, Hibernate và Spring Data JPA
- [x] Biến một class thành entity ứng với một bảng
- [x] Dùng `JpaRepository`, biết ai cài đặt cái interface rỗng đó
- [x] Hiểu persistence context: bộ nhớ tạm, theo dõi thay đổi, bốn trạng thái của entity
- [x] Viết truy vấn bằng tên phương thức và bằng `@Query`
- [x] Chọn đúng `ddl-auto`, và tắt `open-in-view`

**Bản đồ bài học:**

```mermaid
mindmap
  root((JPA))
    Ba cái tên
      JPA là quy ước
      Hibernate là người làm
      Spring Data là người rút gọn
    Entity
      Ghép class với bảng
      Mã tự sinh
    Repository
      Interface rỗng
      Proxy lúc chạy
      Tên thành truy vấn
    Persistence context
      Bộ nhớ tạm
      Tự phát hiện thay đổi
      Bốn trạng thái
    Cấu hình
      ddl-auto
      open-in-view
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Luôn bật log SQL. Trước mỗi thao tác, **đoán** Hibernate sẽ gửi câu gì, rồi mới nhìn log. Đoán sai là lúc bạn học được nhiều nhất.
> 2. Mục 4 là mục khó nhất và đáng giá nhất. Tự gõ lại phòng thí nghiệm `JpaLab` và sửa đủ kiểu.
> 3. Khi dạy, ví persistence context với **cái khay** của người thủ kho: lấy hàng ra để trên khay, sửa gì trên khay thì cuối buổi ghi hết vào sổ một lượt.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 9: MySQL và JDBC](./09-mysql-and-jdbc.md), [Interface](../../java-core/oop/08-interface.md).
>
> **Về kết quả trong bài:** mọi lệnh và mọi kết quả đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, MySQL 8. Hibernate ORM 7.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, project đang ở đâu](#trước-khi-bắt-đầu)**

1. [JPA, Hibernate, Spring Data JPA](#1-jpa-hibernate-spring-data-jpa)
2. [Thực hành: biến Product thành entity](#2-thực-hành-biến-product-thành-entity)
3. [Ai cài đặt cái interface rỗng?](#3-ai-cài-đặt-cái-interface-rỗng)
4. [Persistence context: cái khay của Hà](#4-persistence-context-cái-khay-của-hà)
5. [Viết truy vấn riêng](#5-viết-truy-vấn-riêng)
6. [Hai dòng cấu hình phải hiểu](#6-hai-dòng-cấu-hình-phải-hiểu)
7. [Nhìn lại và lưu](#7-nhìn-lại-và-lưu)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Kho lưu trữ chuyên nghiệp chỉ hiểu **phiếu có ô**: ô mã, ô tên, ô giá. Còn trong cửa hàng, mọi người cầm **món hàng thật**. Mỗi lần gửi hay lấy, Dũng phải ngồi chép tay từ món hàng ra phiếu, rồi từ phiếu dán lại lên món hàng. Rất chán, và hay chép nhầm.

An thuê **Hà**, một thủ thư. Hà làm việc rất lạ:

- Đưa Hà món hàng, Hà **tự điền phiếu**. Hỏi món số 1, Hà tự đọc phiếu và **đưa ra món hàng thật**.
- Hà có một **cái khay**. Món nào lấy ra cũng đặt trên khay. Hỏi lại món số 1, Hà lấy ngay trên khay, không gọi sang kho nữa.
- Cuối buổi, Hà nhìn khay, thấy món nào **khác lúc mới lấy ra** thì tự ghi vào sổ kho. Không ai phải nhắc.

![Hà đứng giữa cửa hàng và kho, trên khay có hai món, cuối buổi so với bản gốc rồi ghi những gì đã đổi vào sổ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-10-story.png)

Hà là **Hibernate**. Cái khay là **persistence context**. Điều thứ ba, "không ai phải nhắc", là điều làm người mới bất ngờ nhất.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **ORM** | Object Relational Mapping: ghép object với dòng trong bảng | Việc chép món hàng ra phiếu |
| **Entity** | Class ứng với một bảng, mỗi object ứng với một dòng | Món hàng có phiếu trong kho |
| **JPA** | Quy ước chuẩn của Java cho ORM, chỉ có interface và nhãn | Bản mô tả công việc thủ thư |
| **Hibernate** | Thư viện làm theo quy ước đó | Hà |
| **Persistence context** | Vùng nhớ tạm giữ các entity đang được theo dõi | Cái khay |
| **Dirty checking** | So entity với lúc mới lấy ra để biết cái gì đã đổi | Nhìn khay cuối buổi |
| **Flush** | Gửi các thay đổi đang chờ xuống database | Ghi hết vào sổ |
| **Proxy** | Object do thư viện tự sinh ra, đứng thay class thật | Người đóng thế |

### Project đang ở đâu?

| | |
| :--- | :--- |
| **Trước bài này** | `ProductRepository` viết SQL bằng tay |
| **Sau bài này** | `Product` thành entity, repository chỉ còn là một interface, API giữ nguyên |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 6 | Dùng được entity và repository trong project |
| **Lần hai** | 4, 5 | Hiểu persistence context, viết được truy vấn riêng |
| **Khi ôn phỏng vấn** | 7, 8, 9 | Trả lời câu hỏi về trạng thái entity và dirty checking |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành).

---

## 1. JPA, Hibernate, Spring Data JPA

Ba cái tên hay bị dùng lẫn. Xếp chúng thành tầng thì hết nhầm:

```mermaid
flowchart TD
    A["Code của bạn<br/>ProductService"] --> B["Spring Data JPA<br/>tự viết giúp repository"]
    B --> C["JPA<br/>quy ước: @Entity, EntityManager"]
    C --> D["Hibernate<br/>người làm thật: sinh SQL"]
    D --> E["JDBC và HikariCP"]
    E --> F[("MySQL")]
```

| Tên | Là gì | Bạn nhìn thấy nó ở đâu |
| :--- | :--- | :--- |
| **JPA** | Quy ước. Chỉ có interface và nhãn, **không chạy được** một mình | `import jakarta.persistence.*` |
| **Hibernate** | Thư viện cài đặt JPA, sinh ra câu SQL | Trong log: `org.hibernate.SQL` |
| **Spring Data JPA** | Lớp rút gọn của Spring, sinh sẵn repository | `extends JpaRepository` |

Quan hệ giữa JPA và Hibernate giống hệt JDBC và driver MySQL ở bài trước: một bên là quy ước, một bên là người làm.

**JDBC có biến mất không?** Không. Hibernate vẫn dùng JDBC, vẫn mượn kết nối từ HikariCP. Mọi điều bạn học ở bài 9 vẫn đang chạy ở dưới cùng.

---

## 2. Thực hành: biến `Product` thành entity

### 2.1. Bước 1: đổi starter

Trong `pom.xml`, đổi `spring-boot-starter-jdbc` thành `spring-boot-starter-data-jpa`. Nó đã bao gồm JDBC bên trong:

Trong `pom.xml`, thay:

```xml
            <artifactId>spring-boot-starter-jdbc</artifactId>
```

thành:

```xml
            <artifactId>spring-boot-starter-data-jpa</artifactId>
```

Tải lại Maven.

### 2.2. Bước 2: cấu hình

Trong `application.yml`, thêm vào nhóm `spring`, ngang hàng với `datasource`:

```yaml
  jpa:
    hibernate:
      ddl-auto: validate          # kiểm tra entity có khớp với bảng không, KHÔNG tự sửa bảng
    open-in-view: false           # xong service là trả kết nối (bài 10, mục 6.2)
```

Và trong `application-dev.yml`, đổi dòng log của JDBC thành log của Hibernate:

Trong `application-dev.yml`, thay:

```yaml
    org.springframework.jdbc.core: debug          # xem câu SQL được gửi đi
```

thành:

```yaml
    org.hibernate.SQL: debug                      # xem câu SQL do Hibernate viết
```

### 2.3. Bước 3: entity

Thay toàn bộ `Product`:

**Sửa file** `src/main/java/com/example/shop/product/Product.java`, nội dung đầy đủ:

```java
package com.example.shop.product;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity                                                         // (1) class này ứng với một bảng
@Table(name = "products")                                       // (2) bảng tên này
public class Product {

    @Id                                                         // (3) khóa chính
    @GeneratedValue(strategy = GenerationType.IDENTITY)         // (4) MySQL tự cấp số
    private Long id;

    @Column(nullable = false, length = 200)                     // (5) khớp với VARCHAR(200) NOT NULL
    private String name;

    private long price;                                         // (6) không ghi gì: cột cùng tên

    private int stock;

    protected Product() {                                       // (7) dành cho Hibernate
    }

    public Product(String name, long price, int stock) {
        this.name = name;
        this.price = price;
        this.stock = stock;
    }

    public void update(String name, long price, int stock) {    // (8) thay cho một loạt setter
        this.name = name;
        this.price = price;
        this.stock = stock;
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public long getPrice() {
        return price;
    }

    public int getStock() {
        return stock;
    }
}
```

| Số | Giải thích |
| :---: | :--- |
| 1 | Nhãn chính. Hibernate quét các class có nhãn này lúc khởi động |
| 2 | Tên bảng. Bỏ đi thì nó đoán là `product`, còn bảng của ta là `products` |
| 3, 4 | `IDENTITY` ứng với `AUTO_INCREMENT` |
| 5 | `nullable`, `length` chỉ dùng khi để Hibernate **tự tạo bảng**. Ghi ra để người đọc biết |
| 6 | `soldOut` trong Java ứng với cột `sold_out`, tự đổi giúp |
| 7 | Khi đọc dữ liệu lên, Hibernate tạo object **rỗng** trước rồi điền từng trường, nên cần constructor không tham số. Để `protected` cho người khác khỏi dùng nhầm |
| 8 | Một phương thức có ý nghĩa thay cho ba setter: đổi là đổi cả bộ, không ai sửa lung tung từng cái |

**Vì sao không dùng `record` được nữa?** `record` không đổi được sau khi tạo và không có constructor rỗng, mà Hibernate cần cả hai. `record` vẫn là lựa chọn tốt nhất cho **DTO**.

### 2.4. Bước 4: repository

Xóa **toàn bộ** năm mươi dòng cũ. Thay bằng:

**Sửa file** `src/main/java/com/example/shop/product/ProductRepository.java`, nội dung đầy đủ:

```java
package com.example.shop.product;

import org.springframework.data.jpa.repository.JpaRepository;

public interface ProductRepository extends JpaRepository<Product, Long> {
}
```

Đọc là: "kho chứa `Product`, mã kiểu `Long`". Hết. `findAll`, `findById`, `save`, `deleteById`, `count`, `existsById` và khoảng hai chục phương thức nữa đã có sẵn.

Không có class nào cài đặt interface này, cũng không có `@Repository`. Mục 3 sẽ hỏi: vậy ai làm?

### 2.5. Bước 5: sửa service và DTO

`Product` không còn là `record` nên `p.name()` thành `p.getName()`. Trong `ProductResponse`:

Trong `ProductResponse.java`, thay:

```java
        return new ProductResponse(product.id(), product.name(), product.price(), product.stock(),
                product.stock() > 0);
```

thành:

```java
        return new ProductResponse(product.getId(), product.getName(), product.getPrice(), product.getStock(),
                product.getStock() > 0);
```

`ProductService`:

**Sửa file** `src/main/java/com/example/shop/product/ProductService.java`, nội dung đầy đủ:

```java
package com.example.shop.product;

import java.util.List;

import com.example.shop.common.NotFoundException;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@Transactional(readOnly = true)                                 // (1) mặc định cho mọi phương thức: chỉ đọc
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

    @Transactional                                              // (2) phương thức này có ghi
    public ProductResponse create(ProductRequest request) {
        Product saved = repository.save(new Product(request.name(), request.price(), request.stock()));
        log.info("Thêm sản phẩm {}: {}", saved.getId(), saved.getName());
        return ProductResponse.from(saved);
    }

    @Transactional
    public ProductResponse update(long id, ProductRequest request) {
        Product product = find(id);
        product.update(request.name(), request.price(), request.stock());
        return ProductResponse.from(product);                   // (3) không gọi save!
    }

    @Transactional
    public void delete(long id) {
        repository.delete(find(id));
        log.info("Xóa sản phẩm {}", id);
    }

    private Product find(long id) {
        return repository.findById(id).orElseThrow(() -> new NotFoundException("sản phẩm", id));
    }
}
```

`@Transactional` là chủ đề chính của bài 13. Tạm hiểu: nó đánh dấu **một buổi làm việc** của Hà. Bắt đầu buổi thì có khay trống, hết buổi thì ghi sổ. Còn số (3), nơi không có `save`, là chuyện của mục 4.

### 2.6. Bước 6: chạy

```http
GET http://localhost:8080/api/products
```

**Trả về `200 OK`:**

```json
[
  {"id": 1, "name": "Bàn phím cơ", "price": 890000, "stock": 12, "available": true},
  {"id": 2, "name": "Chuột không dây", "price": 250000, "stock": 40, "available": true},
  {"id": 3, "name": "Tai nghe chụp tai", "price": 450000, "stock": 0, "available": false},
  {"id": 4, "name": "Màn hình 24 inch", "price": 2990000, "stock": 5, "available": true}
]
```

```text
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.name,p1_0.price,p1_0.stock from products p1_0
```

Bạn không viết chữ SQL nào, nhưng câu SQL vẫn có thật, do Hibernate viết. `p1_0` là tên tắt nó tự đặt cho bảng.

```http
PUT http://localhost:8080/api/products/4
Content-Type: application/json

{ "name": "Màn hình 24 inch, 75Hz", "price": 3190000, "stock": 7 }
```

**Trả về `200 OK`:**

```json
{"id": 4, "name": "Màn hình 24 inch, 75Hz", "price": 3190000, "stock": 7, "available": true}
```

```text
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.name,p1_0.price,p1_0.stock from products p1_0 where p1_0.id=?
DEBUG org.hibernate.SQL : update products set name=?,price=?,stock=? where id=?
```

Một câu `select`, một câu `update`. Mà trong code không hề có `save`. Giữ câu hỏi đó lại.

---

## 3. Ai cài đặt cái interface rỗng?

### 3.1. Hỏi thẳng nó

**Tạo file** `src/main/java/com/example/shop/lab/WhoIsIt.java`:

```java
package com.example.shop.lab;

import com.example.shop.product.ProductRepository;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.aop.support.AopUtils;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.stereotype.Component;

@Component
public class WhoIsIt implements ApplicationRunner {

    private static final Logger log = LoggerFactory.getLogger(WhoIsIt.class);
    private final ProductRepository repository;

    public WhoIsIt(ProductRepository repository) {
        this.repository = repository;
    }

    @Override
    public void run(ApplicationArguments args) {
        log.info("Tôi nhận được một object thuộc class: {}", repository.getClass().getSimpleName());
        log.info("Phía sau nó là: {}", AopUtils.getTargetClass(repository).getSimpleName());
    }
}
```

```text
INFO  com.example.shop.lab.WhoIsIt : Tôi nhận được một object thuộc class: $Proxy122
INFO  com.example.shop.lab.WhoIsIt : Phía sau nó là: SimpleJpaRepository
```

Object đó thuộc một class **không có trong code của bạn**. Java cho phép sinh ra class ngay lúc chương trình đang chạy, gọi là **proxy động** ([bài Dynamic proxy](../../java-core/annotations-and-reflection/03-dynamic-proxy.md)). Lúc khởi động, Spring Data:

1. Tìm mọi interface kế thừa `JpaRepository`.
2. Với mỗi cái, sinh một proxy, bỏ vào hộp như một bean bình thường.
3. Gọi `findAll()` trên proxy thì proxy chuyển cho `SimpleJpaRepository`, một class **viết sẵn**, dùng chung cho mọi entity.

![Service gọi repository, thật ra gọi vào proxy; proxy chuyển phương thức có sẵn cho SimpleJpaRepository, còn phương thức tự đặt tên thì tự dịch thành truy vấn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-10-proxy.png)

Không có ai viết code thay bạn cả. Chỉ là phần code giống nhau của mọi repository đã được viết **một lần**.

### 3.2. Khởi động chậm hơn, vì sao?

Log lúc khởi động có thêm vài dòng: `Bootstrapping Spring Data JPA repositories`, `HHH... Hibernate ORM`, `Initialized JPA EntityManagerFactory`. Hibernate đang đọc mọi entity, dựng sẵn các câu SQL thường dùng, và với `ddl-auto: validate` thì so từng entity với bảng thật. Làm kỹ lúc khởi động để lúc phục vụ khách thì nhanh.

---

## 4. Persistence context: cái khay của Hà

### 4.1. Phòng thí nghiệm

Tạo một class để thử, chạy lúc khởi động. `TransactionTemplate` cho phép tự mở một "buổi làm việc" trong đoạn code nhỏ:

**Tạo file** `src/main/java/com/example/shop/lab/JpaLab.java`:

```java
package com.example.shop.lab;

import com.example.shop.product.Product;
import com.example.shop.product.ProductRepository;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.stereotype.Component;
import org.springframework.transaction.support.TransactionTemplate;

@Component
public class JpaLab implements ApplicationRunner {

    private static final Logger log = LoggerFactory.getLogger("LAB");
    private final ProductRepository products;
    private final TransactionTemplate session;

    public JpaLab(ProductRepository products, TransactionTemplate session) {
        this.products = products;
        this.session = session;
    }

    @Override
    public void run(ApplicationArguments args) {
        log.info("=== Thí nghiệm 1: hỏi cùng một món hai lần, trong một buổi");
        session.executeWithoutResult(s -> {
            Product a = products.findById(1L).orElseThrow();
            Product b = products.findById(1L).orElseThrow();
            log.info("cùng một object? {}", a == b);
        });

        log.info("=== Thí nghiệm 2: sửa mà không gọi save");
        session.executeWithoutResult(s -> {
            Product p = products.findById(2L).orElseThrow();
            p.update(p.getName(), 260_000, p.getStock());
            log.info("đã sửa xong trong Java, chưa hết buổi");
        });

        log.info("=== Thí nghiệm 3: sửa ngoài buổi làm việc");
        Product outside = products.findById(2L).orElseThrow();
        outside.update("TÊN MỚI", 1, 1);
        log.info("trong Java là {}, trong database là {}", outside.getName(),
                products.findById(2L).orElseThrow().getName());
    }
}
```

```text
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.name,p1_0.price,p1_0.stock from products p1_0
INFO  LAB : === Thí nghiệm 1: hỏi cùng một món hai lần, trong một buổi
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.name,p1_0.price,p1_0.stock from products p1_0 where p1_0.id=?
INFO  LAB : cùng một object? true
INFO  LAB : === Thí nghiệm 2: sửa mà không gọi save
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.name,p1_0.price,p1_0.stock from products p1_0 where p1_0.id=?
INFO  LAB : đã sửa xong trong Java, chưa hết buổi
DEBUG org.hibernate.SQL : update products set name=?,price=?,stock=? where id=?
INFO  LAB : === Thí nghiệm 3: sửa ngoài buổi làm việc
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.name,p1_0.price,p1_0.stock from products p1_0 where p1_0.id=?
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.name,p1_0.price,p1_0.stock from products p1_0 where p1_0.id=?
INFO  LAB : trong Java là TÊN MỚI, trong database là Chuột không dây
```

### 4.2. Đọc kết quả

(Câu `select` đầu tiên là của `SampleData`, đang kiểm tra kho có trống không.)

**Thí nghiệm 1.** Gọi `findById(1)` hai lần nhưng chỉ có **một** câu `select`. Lần thứ hai Hibernate lấy ngay trên khay. Và `a == b` là `true`: trong một buổi, mỗi dòng trong database ứng với **đúng một** object. Cái khay vì vậy còn được gọi là *first-level cache*.

**Thí nghiệm 2.** Dòng `đã sửa xong` in ra **trước** câu `update`. Hibernate không gửi ngay. Hết buổi, nó so object trên khay với bản chụp lúc mới lấy ra, thấy khác thì mới viết `update`. Việc này gọi là **dirty checking**. Đó là lý do `ProductService.update` không cần `save`.

**Thí nghiệm 3.** Không có buổi làm việc bao quanh, nên `findById` tự mở một buổi rất ngắn rồi đóng ngay. Object nhận về **không còn ai theo dõi**. Sửa nó là sửa một object Java bình thường, database không hay biết.

### 4.3. Bốn trạng thái của một entity

```mermaid
stateDiagram-v2
    [*] --> New: new Product(...)
    New --> Managed: save()
    [*] --> Managed: findById()
    Managed --> Detached: hết buổi làm việc
    Managed --> Removed: delete()
    Detached --> Managed: save() (nhập lại)
    Removed --> [*]: hết buổi
```

| Trạng thái | Nghĩa | Sửa nó thì sao? |
| :--- | :--- | :--- |
| **New** (mới) | Vừa `new`, database chưa biết | Không có gì xảy ra |
| **Managed** (đang quản lý) | Nằm trên khay | **Tự lưu** khi hết buổi |
| **Detached** (đã rời) | Từng trên khay, buổi đã kết thúc | Không ai để ý |
| **Removed** (chờ xóa) | Đã gọi `delete`, chờ ghi sổ | Bị xóa khi hết buổi |

### 4.4. Vậy khi nào mới cần `save`?

- Entity **mới** tạo bằng `new`: **cần**.
- Entity lấy ra bằng `findById` **trong cùng** một phương thức `@Transactional`: **không cần**. Gọi thêm cũng không sai, chỉ thừa.

> **Điều hay bị hỏi:** sửa entity rồi mới phát hiện không hợp lệ và `return` luôn, thay đổi có bị lưu không? **Có**, vì entity vẫn đang trên khay. Vậy nên hãy **kiểm tra trước, sửa sau**, hoặc ném exception để hủy cả buổi (bài 13).

> Đào sâu: [EntityManager và persistence context](../data/01-entity-manager-and-persistence-context.md).

---

## 5. Viết truy vấn riêng

### 5.1. Đặt tên phương thức cho đúng là có truy vấn

Spring Data đọc **tên phương thức** và dịch thành truy vấn:

```java
List<Product> findByStockGreaterThan(int stock);                    // where stock > ?
List<Product> findByNameContainingIgnoreCase(String keyword);       // where upper(name) like upper('%?%')
List<Product> findByPriceBetweenOrderByPriceAsc(long min, long max);// where price between ? and ? order by price
boolean existsByName(String name);
long countByStock(int stock);
Optional<Product> findFirstByOrderByPriceDesc();                    // order by price desc limit 1
```

Công thức: `findBy` + tên thuộc tính + điều kiện + (`And` hoặc `Or` + ...) + (`OrderBy` + ...). Gõ sai tên thuộc tính thì ứng dụng **không khởi động được**, báo rõ thuộc tính nào không có. Lỗi sớm, rất tốt.

### 5.2. Tên dài quá thì dùng `@Query`

```java
@Query("select p from Product p where p.price <= :max and p.stock > 0 order by p.price")
List<Product> findAffordable(@Param("max") long max);
```

Đây là **JPQL**, giống SQL nhưng hỏi trên **class và thuộc tính**, không phải bảng và cột. `Product` là tên class, `p.price` là tên thuộc tính. Hibernate dịch sang SQL của đúng loại database đang dùng.

### 5.3. Thêm vào project

Ta cần tìm theo tên. Thêm vào `ProductRepository`:

```java
    List<Product> findByNameContainingIgnoreCaseOrderByName(String keyword);
```

Cần import thêm: `java.util.List`.

Trong `ProductService.java`, thay:

```java
    public List<ProductResponse> getAll() {
        return repository.findAll().stream().map(ProductResponse::from).toList();
    }
```

thành:

```java
    public List<ProductResponse> getAll() {
        return repository.findAll().stream().map(ProductResponse::from).toList();
    }

    public List<ProductResponse> search(String keyword) {
        return repository.findByNameContainingIgnoreCaseOrderByName(keyword).stream()
                .map(ProductResponse::from).toList();
    }
```

Trong `ProductController.java`, thay:

```java
    @GetMapping
    public List<ProductResponse> getAll() {
        return service.getAll();
    }
```

thành:

```java
    @GetMapping
    public List<ProductResponse> getAll(@RequestParam(defaultValue = "") String keyword) {
        return keyword.isBlank() ? service.getAll() : service.search(keyword);
    }
```

Cần import thêm: `org.springframework.web.bind.annotation.RequestParam`.

```http
GET http://localhost:8080/api/products?keyword=chuot
```

**Trả về `200 OK`:**

```json
[{"id": 2, "name": "Chuột không dây", "price": 250000, "stock": 40, "available": true}]
```

```text
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.name,p1_0.price,p1_0.stock from products p1_0 where upper(p1_0.name) like upper(?) escape '\\' order by p1_0.name
```

Gõ `chuot` không dấu mà ra "Chuột không dây". Đó không phải công của Java. MySQL so sánh theo bảng quy tắc `utf8mb4_0900_ai_ci`, trong đó `ai` là *không phân biệt dấu* và `ci` là *không phân biệt hoa thường*.

---

## 6. Hai dòng cấu hình phải hiểu

### 6.1. `ddl-auto`

Cho Hibernate làm gì với **cấu trúc bảng** lúc khởi động?

| Giá trị | Làm gì | Dùng khi |
| :--- | :--- | :--- |
| `create`, `create-drop` | **Xóa sạch** bảng rồi tạo lại | Chỉ trong kiểm thử tự động |
| `update` | Thêm bảng, thêm cột còn thiếu. Không bao giờ sửa hay xóa cột cũ | Thử nghiệm nhanh một mình |
| **`validate`** | Chỉ **so sánh**, lệch thì không cho khởi động | **Project thật**, và project này |
| `none` | Không làm gì | Khi có công cụ khác lo |

Trên mạng hầu hết bài hướng dẫn dùng `update` vì khỏi phải viết `CREATE TABLE`. Tiện, nhưng dễ thành thói quen xấu: đổi tên thuộc tính thì nó **thêm cột mới** và để cột cũ nằm đó, và không ai biết bảng trên máy chủ đang ở trạng thái nào. Bài 11 dùng công cụ đúng cho việc này là **Flyway**.

`validate` hoạt động ra sao? Thử thêm một thuộc tính không có cột tương ứng:

Trong `Product.java`, thay:

```java
    private int stock;

```

thành:

```java
    private int stock;

    private String color;

```

```text
Caused by: jakarta.persistence.PersistenceException: Unable to build Hibernate SessionFactory  [persistence unit: default] ; nested exception is org.hibernate.tool.schema.spi.SchemaManagementException: Schema validation: missing column [color] in table [products]
...
```

Báo thẳng: thiếu cột `color` trong bảng `products`. Ứng dụng từ chối chạy thay vì hỏng giữa chừng.

### 6.2. `open-in-view: false`

Mặc định Spring Boot giữ cái khay **mở suốt cả request**, từ controller tới lúc đổi xong JSON. Tiện, vì đọc dữ liệu ở đâu cũng được. Nhưng kết nối tới database cũng bị giữ theo suốt thời gian đó, và những câu SQL ngoài ý muốn có thể chạy ngầm lúc đang đổi JSON mà không ai biết.

Tắt nó đi thì luật trở nên rõ ràng: **đọc dữ liệu là việc của service, xong service là hết buổi.** Bài 11 bạn sẽ gặp một lỗi (`LazyInitializationException`) nhắc bạn mỗi khi quên luật đó. Đó là lỗi tốt.

---

## 7. Nhìn lại và lưu

```text
src/main/java/com/example/shop/product/
├── Product.java            # sửa, thành entity
├── ProductController.java  # sửa
├── ProductRepository.java  # sửa, interface, không cần cài đặt
├── ProductRequest.java
├── ProductResponse.java    # sửa
└── ProductService.java     # sửa, thêm @Transactional
```

| | JdbcClient (bài 9) | Spring Data JPA |
| :--- | :--- | :--- |
| Code cho mỗi bảng | Khoảng 50 dòng | 3 dòng |
| Ai viết SQL | Bạn | Hibernate |
| Thêm một cột | Sửa năm chỗ | Thêm một thuộc tính |
| Biết chính xác câu SQL nào chạy | Luôn luôn | Phải bật log mà xem |
| Hợp với | Báo cáo, câu phức tạp | Thêm, sửa, xóa, tìm thông thường |

```bash
git add .
git commit -m "Bài 10: chuyển sang Spring Data JPA"
```

---

## 8. Đoán kết quả

### 8.1. Sửa hai lần

```java
@Transactional
public void twice(long id) {
    Product p = find(id);
    p.update(p.getName(), 100_000, 5);
    p.update(p.getName(), 200_000, 5);
}
```

Mấy câu `update` được gửi?

<details>
<summary><b>Xem đáp án</b></summary>

**Một**, với giá 200.000. Hibernate chỉ so trạng thái **cuối cùng** với bản chụp lúc đầu. Các bước ở giữa không ai quan tâm. Sửa rồi sửa ngược lại như cũ thì là **không câu nào**.

</details>

### 8.2. Quên `@Transactional`

Bỏ `@Transactional` ở cả class và phương thức `update` của `ProductService`. Gọi `PUT /api/products/1`. JSON trả về ghi giá mới, còn trong database thì sao?

<details>
<summary><b>Xem đáp án</b></summary>

Database vẫn **giá cũ**. `findById` tự mở rồi đóng một buổi rất ngắn, `product` thành detached. Sửa nó không ai để ý. JSON thì đọc từ chính object vừa sửa nên trông như thành công. Đây là lỗi rất khó chịu, vì response **nói dối**. Tải lại trang mới lộ ra.

</details>

### 8.3. `save` trả về gì?

`repository.save(product)` với `product` là entity **mới**. Object trả về có phải chính `product` không? `product.getId()` trước và sau là gì?

<details>
<summary><b>Xem đáp án</b></summary>

Với entity mới thì **đúng là chính nó**. Trước khi `save`, `getId()` là `null`. Sau đó đã có số, vì với `IDENTITY` Hibernate phải gửi `insert` ngay để biết mã. Tuy nhiên với entity đã rời (detached), `save` trả về một object **khác**, đang được quản lý. Vì vậy hãy luôn dùng giá trị trả về.

</details>

---

## 9. Lỗi thường gặp

| Thông báo | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `Not a managed type: class ...Product` | Quên `@Entity`, hoặc entity nằm ngoài package gốc | Thêm nhãn, chuyển đúng package |
| `No identifier specified for entity` | Quên `@Id`, hoặc import nhầm `org.springframework.data.annotation.Id` | Dùng `jakarta.persistence.Id` |
| `No default constructor for entity` | Có constructor nhiều tham số mà quên cái rỗng | Thêm constructor `protected` không tham số |
| `Schema validation: missing table` hoặc `missing column` | Entity và bảng lệch nhau | Sửa bảng cho khớp, bài 11 dùng Flyway |
| `No property 'nam' found for type 'Product'` | Gõ sai tên thuộc tính trong tên phương thức | IntelliJ gợi ý được, để ý gạch đỏ |
| Sửa mà không lưu | Entity đã rời, thiếu `@Transactional` | Mục 8.2 |
| Tự dưng bị lưu | Entity đang được quản lý mà bạn sửa để "tính tạm" | Đừng sửa entity để tính tạm, dùng biến |
| `TransactionRequiredException` | Truy vấn sửa, xóa tự viết mà không có `@Transactional` | Thêm `@Transactional` ở service |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **JPA** là quy ước, **Hibernate** là người làm, **Spring Data JPA** sinh sẵn repository.
> - **Entity:** `@Entity`, `@Id`, constructor rỗng. Không dùng `record`.
> - **Repository** là interface kế thừa `JpaRepository`. Lúc chạy, Spring sinh proxy cài đặt nó.
> - **Persistence context** giữ các entity trong một buổi làm việc: hỏi lại thì lấy từ bộ nhớ, thay đổi thì **tự lưu** khi kết thúc.
> - Chỉ entity **managed** mới được theo dõi. Ngoài `@Transactional`, sửa entity không có tác dụng gì với database.
> - Truy vấn riêng: đặt tên phương thức, hoặc `@Query` bằng JPQL.
> - `ddl-auto: validate` và `open-in-view: false` cho project nghiêm túc.
> - Luôn bật log SQL khi phát triển.

**Trả lời phỏng vấn trong 30 giây:** *"JPA là đặc tả ORM của Java, Hibernate là implementation phổ biến nhất, còn Spring Data JPA sinh sẵn repository từ interface nhờ proxy động. Khi làm việc trong một transaction, Hibernate giữ các entity trong persistence context: cùng một id chỉ query một lần và trả về cùng một object, và nhờ dirty checking nên thay đổi trên entity managed tự được update khi flush mà không cần gọi save. Entity có bốn trạng thái: transient, managed, detached và removed."*

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước rồi mới mở gợi ý. Cách của bạn khác lời giải mà chạy đúng thì vẫn đúng.

### 11.1. Dễ: Hàng còn và rẻ

Thêm vào repository phương thức trả về sản phẩm **còn hàng** có giá không quá `max`, rẻ nhất đứng trước. Chỉ được dùng cách đặt tên. Cho hiện ở `/api/products/affordable?max=`.

<details>
<summary><b>Gợi ý</b></summary>

Hai điều kiện nối bằng `And`: `StockGreaterThan` và `PriceLessThanEqual`. Thứ tự tham số theo đúng thứ tự trong tên.

</details>

<details>
<summary><b>Lời giải</b></summary>

Thêm vào cuối interface `ProductRepository`, trước dấu `}` cuối cùng:

```java
    List<Product> findByStockGreaterThanAndPriceLessThanEqualOrderByPrice(int stock, long max);
```

Thêm vào cuối class `ProductService`, trước dấu `}` cuối cùng:

```java
    public List<ProductResponse> affordable(long max) {
        return repository.findByStockGreaterThanAndPriceLessThanEqualOrderByPrice(0, max).stream()
                .map(ProductResponse::from).toList();
    }
```

Thêm vào cuối class `ProductController`, trước dấu `}` cuối cùng:

```java
    @GetMapping("/affordable")
    public List<ProductResponse> affordable(@RequestParam long max) {
        return service.affordable(max);
    }
```

```http
GET http://localhost:8080/api/products/affordable?max=1000000
```

**Trả về `200 OK`:**

```json
[
  {"id": 2, "name": "Chuột không dây", "price": 250000, "stock": 40, "available": true},
  {"id": 1, "name": "Bàn phím cơ", "price": 890000, "stock": 12, "available": true}
]
```

```text
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.name,p1_0.price,p1_0.stock from products p1_0 where p1_0.stock>? and p1_0.price<=? order by p1_0.price
```

Tên phương thức đã dài tới mức khó đọc. Đó là lúc nên chuyển sang `@Query`.

</details>

### 11.2. Vừa: Ngày tạo tự động

Thêm cột `created_at` cho sản phẩm, tự ghi thời điểm thêm vào. Khách không được gửi lên, và sửa sản phẩm thì ngày tạo không đổi.

<details>
<summary><b>Gợi ý</b></summary>

Ba việc: `ALTER TABLE` thêm cột (dữ liệu cũ thì sao?), thuộc tính `LocalDateTime createdAt` với `@Column(updatable = false)`, và gán giá trị trong service bằng bean `Clock` của bài 4.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
ALTER TABLE products ADD COLUMN created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP;
```

`DEFAULT CURRENT_TIMESTAMP` để những dòng cũ có giá trị ngay. Trong `Product`:

Trong `Product.java`, thay:

```java
    private int stock;

```

thành:

```java
    private int stock;

    @Column(nullable = false, updatable = false)                // không bao giờ có trong câu UPDATE
    private LocalDateTime createdAt;

```

Cần import thêm: `java.time.LocalDateTime`.

Trong `Product.java`, thay:

```java
    public Product(String name, long price, int stock) {
        this.name = name;
```

thành:

```java
    public Product(String name, long price, int stock, LocalDateTime createdAt) {
        this.createdAt = createdAt;
        this.name = name;
```

Trong service, xin thêm `Clock`:

Trong `ProductService.java`, thay:

```java
    public ProductService(ProductRepository repository) {
        this.repository = repository;
    }
```

thành:

```java
    private final Clock clock;

    public ProductService(ProductRepository repository, Clock clock) {
        this.repository = repository;
        this.clock = clock;
    }
```

Cần import thêm: `java.time.Clock`, `java.time.LocalDateTime`.

Trong `ProductService.java`, thay:

```java
        Product saved = repository.save(new Product(request.name(), request.price(), request.stock()));
```

thành:

```java
        Product saved = repository.save(
                new Product(request.name(), request.price(), request.stock(), LocalDateTime.now(clock)));
```

```sql
SELECT id, name, created_at IS NOT NULL AS has_time FROM products ORDER BY id DESC LIMIT 2;
```

**Kết quả:**

```text
+----+--------------------------+----------+
| id | name                     | has_time |
+----+--------------------------+----------+
|  5 | Lót chuột                |        1 |
|  4 | Màn hình 24 inch, 75Hz   |        1 |
+----+--------------------------+----------+
```

Spring Data còn có cách tự động hơn nữa cho mọi entity, gọi là *auditing* ([bài Auditing](../data/07-auditing-and-locking.md)).

</details>

### 11.3. Khó: Tăng giá hàng loạt

An muốn tăng giá **mọi** sản phẩm thêm 10%. Viết hai cách: (a) lấy hết ra, sửa từng cái; (b) một câu `UPDATE` duy nhất. So số câu SQL.

<details>
<summary><b>Gợi ý</b></summary>

Cách (b): `@Modifying` cùng `@Query("update Product p set p.price = ...")` trong repository. Phép chia trong JPQL với số nguyên: `p.price * 110 / 100`.

</details>

<details>
<summary><b>Lời giải</b></summary>

Thêm vào cuối interface `ProductRepository`, trước dấu `}` cuối cùng:

```java
    @Modifying                                                  // câu này sửa dữ liệu, không phải SELECT
    @Query("update Product p set p.price = p.price * (100 + :percent) / 100")
    int raisePrices(@Param("percent") int percent);
```

Cần import thêm: `org.springframework.data.jpa.repository.Modifying`, `org.springframework.data.jpa.repository.Query`, `org.springframework.data.repository.query.Param`.

Thêm vào cuối class `ProductService`, trước dấu `}` cuối cùng:

```java
    @Transactional
    public void raiseOneByOne(int percent) {
        for (Product p : repository.findAll()) {
            p.update(p.getName(), p.getPrice() * (100 + percent) / 100, p.getStock());
        }
    }

    @Transactional
    public int raiseAtOnce(int percent) {
        return repository.raisePrices(percent);
    }
```

Chạy cả hai, log SQL:

```text
INFO  LAB : === cách a: từng cái
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.name,p1_0.price,p1_0.stock from products p1_0
DEBUG org.hibernate.SQL : update products set name=?,price=?,stock=? where id=?
DEBUG org.hibernate.SQL : update products set name=?,price=?,stock=? where id=?
DEBUG org.hibernate.SQL : update products set name=?,price=?,stock=? where id=?
DEBUG org.hibernate.SQL : update products set name=?,price=?,stock=? where id=?
INFO  LAB : === cách b: một câu
DEBUG org.hibernate.SQL : update products p1_0 set price=((p1_0.price*(100+?))/100)
INFO  LAB : 4 sản phẩm
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.name,p1_0.price,p1_0.stock from products p1_0
```

Bốn sản phẩm là một `select` cộng bốn `update`, so với một câu. Một vạn sản phẩm thì khoảng cách là một vạn lần. Đổi lại, cách (b) đi thẳng xuống database, **không qua cái khay**: entity nào đang nằm trên khay vẫn giữ giá cũ. Vì vậy nên để câu hàng loạt trong một phương thức riêng.

</details>

---

## 12. Câu hỏi ôn tập

### Ba cái tên

<details>
<summary><b>Câu 1:</b> JPA là gì?</summary>

Là quy ước chuẩn của Java cho việc ghép object với bảng, gồm các interface và nhãn, tự nó không chạy được.

</details>

<details>
<summary><b>Câu 2:</b> Hibernate là gì?</summary>

Là thư viện cài đặt JPA, lo việc sinh câu SQL và đổi qua lại giữa object và dòng dữ liệu.

</details>

<details>
<summary><b>Câu 3:</b> Spring Data JPA thêm gì?</summary>

Sinh sẵn repository từ một interface, và dịch tên phương thức thành truy vấn.

</details>

<details>
<summary><b>Câu 4:</b> Dùng JPA rồi thì JDBC và connection pool còn được dùng không?</summary>

Còn. Hibernate vẫn chạy trên JDBC và mượn kết nối từ HikariCP.

</details>

<details>
<summary><b>Câu 5:</b> ORM nghĩa là gì?</summary>

Object Relational Mapping, ghép object trong chương trình với dòng trong bảng.

</details>

### Entity

<details>
<summary><b>Câu 6:</b> Entity cần tối thiểu những gì?</summary>

Nhãn `@Entity`, một thuộc tính `@Id`, và một constructor không tham số.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao entity cần constructor không tham số?</summary>

Hibernate tạo object rỗng trước rồi mới điền giá trị đọc từ database.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao không dùng <code>record</code> làm entity?</summary>

`record` không đổi được sau khi tạo và không có constructor rỗng.

</details>

<details>
<summary><b>Câu 9:</b> <code>GenerationType.IDENTITY</code> nghĩa là gì?</summary>

Mã do database tự cấp, ứng với `AUTO_INCREMENT` của MySQL.

</details>

<details>
<summary><b>Câu 10:</b> Thuộc tính <code>soldOut</code> ứng với cột nào nếu không ghi gì?</summary>

Cột `sold_out`, Spring Boot tự đổi kiểu viết.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao nên có phương thức <code>update(...)</code> thay cho nhiều setter?</summary>

Việc sửa có ý nghĩa rõ ràng, đổi cả bộ một lúc, và không ai sửa lẻ từng trường tùy tiện.

</details>

### Repository

<details>
<summary><b>Câu 12:</b> Ai cài đặt interface <code>ProductRepository</code>?</summary>

Spring Data sinh ra một proxy lúc chạy, chuyển phương thức có sẵn cho class `SimpleJpaRepository`.

</details>

<details>
<summary><b>Câu 13:</b> <code>JpaRepository&lt;Product, Long&gt;</code> hai kiểu trong ngoặc là gì?</summary>

Kiểu entity và kiểu của khóa chính.

</details>

<details>
<summary><b>Câu 14:</b> <code>findByNameContainingIgnoreCase</code> dịch thành truy vấn gì?</summary>

Tìm các dòng có tên chứa từ khóa, không phân biệt hoa thường.

</details>

<details>
<summary><b>Câu 15:</b> Gõ sai tên thuộc tính trong tên phương thức thì lỗi lúc nào?</summary>

Lúc khởi động, vì Spring Data dịch tên phương thức ngay lúc đó.

</details>

<details>
<summary><b>Câu 16:</b> JPQL khác SQL ở điểm nào?</summary>

JPQL hỏi trên class và thuộc tính, không phải bảng và cột. Hibernate dịch nó sang SQL.

</details>

<details>
<summary><b>Câu 17:</b> Khi nào nên dùng <code>@Query</code>?</summary>

Khi điều kiện phức tạp khiến tên phương thức quá dài hoặc không diễn tả được.

</details>

<details>
<summary><b>Câu 18:</b> <code>@Modifying</code> dùng khi nào?</summary>

Khi câu `@Query` là lệnh sửa hoặc xóa dữ liệu.

</details>

### Persistence context

<details>
<summary><b>Câu 19:</b> Persistence context là gì?</summary>

Là vùng nhớ giữ các entity đang được theo dõi trong một buổi làm việc, thường ứng với một transaction.

</details>

<details>
<summary><b>Câu 20:</b> Gọi <code>findById(1)</code> hai lần trong cùng một transaction thì có mấy câu <code>select</code>?</summary>

Một câu. Lần sau lấy từ persistence context, và trả về đúng object cũ.

</details>

<details>
<summary><b>Câu 21:</b> Dirty checking là gì?</summary>

Hibernate so entity với bản chụp lúc mới lấy ra, thấy khác thì tự viết câu `update`.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao <code>ProductService.update</code> không gọi <code>save</code>?</summary>

Entity được lấy ra trong transaction nên đang được quản lý, thay đổi tự được lưu khi kết thúc.

</details>

<details>
<summary><b>Câu 23:</b> Kể bốn trạng thái của entity.</summary>

New vừa tạo, Managed đang được theo dõi, Detached đã rời khỏi, Removed đang chờ xóa.

</details>

<details>
<summary><b>Câu 24:</b> Sửa một entity ở trạng thái detached thì sao?</summary>

Database không thay đổi, vì không còn ai theo dõi nó.

</details>

<details>
<summary><b>Câu 25:</b> Khi nào bắt buộc phải gọi <code>save</code>?</summary>

Khi entity mới được tạo bằng `new`, hoặc khi muốn nhập lại một entity đã rời.

</details>

<details>
<summary><b>Câu 26:</b> Flush là gì?</summary>

Là lúc Hibernate gửi các thay đổi đang chờ xuống database, thường ngay trước khi kết thúc transaction.

</details>

### Cấu hình

<details>
<summary><b>Câu 27:</b> <code>ddl-auto: validate</code> làm gì?</summary>

So entity với bảng thật lúc khởi động, lệch thì không cho chạy, và không tự sửa bảng.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao không nên dùng <code>ddl-auto: update</code> cho project thật?</summary>

Nó chỉ thêm, không sửa hay xóa, để lại cột thừa, và không ai kiểm soát được cấu trúc bảng.

</details>

<details>
<summary><b>Câu 29:</b> <code>open-in-view</code> là gì, vì sao nên tắt?</summary>

Là giữ persistence context mở suốt request. Tắt đi để không giữ kết nối quá lâu và không có câu SQL chạy ngầm ngoài service.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao nên bật log SQL khi phát triển?</summary>

Vì Hibernate viết SQL thay mình, chỉ có nhìn log mới biết nó chạy câu gì và bao nhiêu câu.

</details>

---

| [« Bài 9: MySQL và JDBC](./09-mysql-and-jdbc.md) | [Về đầu trang](#bài-10-spring-data-jpa-và-hibernate-spring-data-jpa) | [Bài 11: Quan hệ và Flyway »](./11-relationships-and-flyway.md) |
| :--- | :---: | ---: |
