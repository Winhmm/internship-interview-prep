# Bài 11: Quan hệ giữa các bảng và Flyway (Relationships and Flyway)

> **Spring Boot · Căn bản · Bài 11/20**
>
> Cửa hàng cần xếp sản phẩm theo danh mục, nghĩa là phải thêm bảng và **sửa một bảng đang có dữ liệu**. Sửa bằng tay trên máy mình thì dễ, nhưng máy đồng đội và máy chủ thì sao? Bài này giải quyết hai việc cùng lúc: ghi lại mọi thay đổi của database bằng **Flyway**, và dạy cho `Product` biết nó thuộc `Category` nào. Trên đường đi bạn sẽ gặp hai lỗi nổi tiếng nhất của JPA: **N+1** và `LazyInitializationException`.

**Sau bài này bạn sẽ nắm được:**

- [x] Quản lý cấu trúc database bằng các file migration đánh số
- [x] Sửa một bảng đang có dữ liệu mà không mất gì
- [x] Khai báo quan hệ nhiều một bằng `@ManyToOne`
- [x] Hiểu tải lười, proxy của entity và `LazyInitializationException`
- [x] Phát hiện và chữa lỗi N+1
- [x] Biết vì sao không bao giờ sửa file migration đã chạy

**Bản đồ bài học:**

```mermaid
mindmap
  root((Quan hệ và Flyway))
    Flyway
      File đánh số
      Sổ nhật ký
      Không sửa file cũ
    Quan hệ
      Khóa ngoại
      ManyToOne
      Bên giữ khóa
    Tải lười
      Người đóng thế
      Lỗi Lazy
    N cộng 1
      Nhìn log để thấy
      EntityGraph để chữa
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Trước khi chạy, đoán số câu SQL rồi mới mở log đếm. Bài này toàn những chỗ đoán sai.
> 2. Tự gây lỗi checksum ở mục 6 một lần. Lỗi này ai dùng Flyway cũng gặp trong tuần đầu tiên.
> 3. Khi dạy, hỏi lớp: "Hai máy có hai database, làm sao biết chắc chúng giống nhau?" Câu trả lời của Flyway là một cuốn sổ.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 10: Spring Data JPA](./10-spring-data-jpa.md), [Khóa ngoại và JOIN](../../database/sql/01-fundamentals.md).
>
> **Về kết quả trong bài:** mọi lệnh và mọi kết quả đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, MySQL 8. Flyway 12, MySQL 8.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, project đang ở đâu](#trước-khi-bắt-đầu)**

1. [Vì sao không sửa bảng bằng tay?](#1-vì-sao-không-sửa-bảng-bằng-tay)
2. [Thực hành: đưa Flyway vào project](#2-thực-hành-đưa-flyway-vào-project)
3. [Thực hành: thêm danh mục](#3-thực-hành-thêm-danh-mục)
4. [Tải lười: danh mục đang ở đâu?](#4-tải-lười-danh-mục-đang-ở-đâu)
5. [N+1: căn bệnh âm thầm](#5-n1-căn-bệnh-âm-thầm)
6. [Những quy tắc sống còn của Flyway](#6-những-quy-tắc-sống-còn-của-flyway)
7. [Bốn kiểu quan hệ, và phía còn lại](#7-bốn-kiểu-quan-hệ-và-phía-còn-lại)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Cửa hàng của An mở thêm chi nhánh. Hai kho, hai người giữ kho. An gọi điện: "Dũng ơi, thêm một ngăn ghi danh mục vào mỗi phiếu hàng nhé." Dũng làm xong. An quên gọi cho kho kia.

Một tháng sau, phiếu của hai kho không khớp nhau. Tệ hơn, **không ai biết** kho nào đang ở kiểu phiếu nào.

An đổi cách làm. Mỗi thay đổi viết thành một **tờ lệnh có đánh số**: lệnh 1 lập phiếu hàng, lệnh 2 thêm ngăn danh mục. Mỗi kho treo một **cuốn sổ**, làm xong lệnh nào thì ghi lệnh đó. Kho nào mới mở cứ làm lần lượt từ lệnh 1. Hai kho có sổ giống nhau thì phiếu chắc chắn giống nhau.

![Hai nhà kho cùng nhận một tập lệnh đánh số V1, V2, mỗi kho có một cuốn sổ ghi lệnh nào đã làm](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-11-story.png)

Tờ lệnh là **file migration**. Cuốn sổ là bảng **`flyway_schema_history`**. Người đọc sổ rồi làm nốt những lệnh còn thiếu là **Flyway**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Migration** | Một thay đổi của database, viết thành file có số | Tờ lệnh |
| **Checksum** | Con số tính từ nội dung file, sửa một chữ là khác | Dấu niêm phong trên tờ lệnh |
| **Khóa ngoại** | Cột trỏ sang khóa chính của bảng khác | Ngăn ghi mã danh mục trên phiếu hàng |
| **Bên giữ khóa** | Entity có cột khóa ngoại trong bảng của mình | Phiếu hàng, không phải tấm biển danh mục |
| **Lazy** (tải lười) | Chưa cần thì chưa lấy | Chỉ ghi mã danh mục, khi nào hỏi tên mới đi tra |
| **Eager** (tải sẵn) | Lấy luôn từ đầu, dù có dùng hay không | Lúc nào cũng ôm theo cả tập hồ sơ |
| **N+1** | Một câu lấy danh sách, rồi thêm N câu cho từng dòng | Chạy sang kho N lần thay vì đi một lần |

### Project đang ở đâu?

| | |
| :--- | :--- |
| **Trước bài này** | Một bảng `products`, tạo bằng tay |
| **Sau bài này** | Hai bảng có quan hệ, toàn bộ cấu trúc nằm trong Git, thêm API danh mục |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Có Flyway, có danh mục |
| **Lần hai** | 4, 5 | Hiểu tải lười và chữa được N+1 |
| **Khi ôn phỏng vấn** | 6, 7, 8 | Trả lời câu hỏi về migration và fetch |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành).

---

## 1. Vì sao không sửa bảng bằng tay?

Ở bài 9 bạn gõ `CREATE TABLE` trực tiếp. Nó chạy được, nhưng hãy thử trả lời:

- Bạn cùng nhóm tải code về. Họ lấy câu `CREATE TABLE` ở đâu?
- Máy chủ có bảng `products` cũ và **mười nghìn sản phẩm thật**. Làm sao thêm cột mà không mất dữ liệu?
- Ứng dụng chạy lỗi. Database trên máy chủ đang ở phiên bản nào?

Code thì có Git trả lời cả ba câu. Cấu trúc database cũng cần một thứ tương tự.

**Cách của Flyway:**

```mermaid
flowchart LR
    A["Ứng dụng khởi động"] --> B["Flyway đọc sổ<br/>flyway_schema_history"]
    B --> C{"Có file nào<br/>chưa ghi trong sổ?"}
    C -- Có --> D["Chạy file đó,<br/>ghi vào sổ"] --> C
    C -- Hết rồi --> E["Hibernate so entity<br/>với bảng (validate)"]
    E --> F["Phục vụ khách"]
```

Thứ tự này là tự động. Flyway luôn chạy **trước** Hibernate, nên lúc `validate` kiểm tra thì bảng đã đúng.

---

## 2. Thực hành: đưa Flyway vào project

### 2.1. Bước 1: xóa database làm lại từ đầu

Database đang có là đồ tập, và từ nay Flyway sẽ tạo bảng. Mở MySQL bằng tài khoản `root`:

```sql
DROP DATABASE shop;
CREATE DATABASE shop CHARACTER SET utf8mb4;
```

> [!WARNING]
> Câu `DROP DATABASE` xóa sạch, không hỏi lại, không lấy lại được. Chỉ gõ trên máy học của mình.

Tài khoản `shop_app` không phải tạo lại, quyền trên `shop.*` vẫn còn.

### 2.2. Bước 2: thêm thư viện

Trong `pom.xml`, thêm vào cuối nhóm `dependencies`:

```xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-flyway</artifactId>
        </dependency>
        <dependency>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-mysql</artifactId>
        </dependency>
```

Cần **cả hai**. Cái đầu là Flyway cùng phần tự động cấu hình, cái sau dạy Flyway nói chuyện với MySQL. Tải lại Maven.

### 2.3. Bước 3: tờ lệnh số 1

Trong `src/main/resources`, tạo thư mục `db`, trong đó tạo thư mục `migration`. Rồi tạo file:

**Tạo file** `src/main/resources/db/migration/V1__create_products.sql`:

```sql
CREATE TABLE products (
    id    BIGINT       NOT NULL AUTO_INCREMENT PRIMARY KEY,
    name  VARCHAR(200) NOT NULL,
    price BIGINT       NOT NULL,
    stock INT          NOT NULL,
    CONSTRAINT ck_products_price CHECK (price >= 0),
    CONSTRAINT ck_products_stock CHECK (stock >= 0)
);
```

Vẫn là câu lệnh của bài 9, giờ nằm trong một file có tên đúng quy tắc:

| Phần | Ý nghĩa |
| :--- | :--- |
| `V` | Chữ V hoa, viết tắt của *version* |
| `1` | Số thứ tự |
| `__` | **Hai** dấu gạch dưới. Gõ một dấu thì Flyway bỏ qua file này |
| `create_products` | Mô tả cho người đọc |
| `.sql` | Đuôi file |

Kiểm tra lại thư mục, đây là chỗ hay sai nhất. Trong IntelliJ nhìn thấy `db.migration` thì phải chắc chắn đó là **hai thư mục lồng nhau**, không phải một thư mục có dấu chấm trong tên.

### 2.4. Bước 4: chạy

```text
INFO  org.flywaydb.core.FlywayExecutor : Database: jdbc:mysql://localhost:3306/shop (MySQL 8.0)
INFO  o.f.c.i.s.JdbcTableSchemaHistory : Schema history table `shop`.`flyway_schema_history` does not exist yet
INFO  o.f.core.internal.command.DbValidate : Successfully validated 1 migration (execution time 00:00.045s)
INFO  o.f.c.i.s.JdbcTableSchemaHistory : Creating Schema History table `shop`.`flyway_schema_history` ...
INFO  o.f.core.internal.command.DbMigrate : Current version of schema `shop`: << Empty Schema >>
INFO  o.f.core.internal.command.DbMigrate : Migrating schema `shop` to version "1 - create products"
INFO  o.f.core.internal.command.DbMigrate : Successfully applied 1 migration to schema `shop`, now at version v1 (execution time 00:00.015s)
```

Đọc từ trên xuống: tìm thấy một migration, tạo bảng nhật ký, chạy phiên bản 1, xong. Mở sổ ra xem:

```sql
SELECT installed_rank, version, description, script, checksum, success FROM flyway_schema_history;
```

**Kết quả:**

```text
+----------------+---------+-----------------+-------------------------+-------------+---------+
| installed_rank | version | description     | script                  | checksum    | success |
+----------------+---------+-----------------+-------------------------+-------------+---------+
|              1 | 1       | create products | V1__create_products.sql | -1273922379 |       1 |
+----------------+---------+-----------------+-------------------------+-------------+---------+
```

Và API vẫn chạy như trước, ba sản phẩm mẫu được `SampleData` thêm vào bảng mới tinh:

```sql
SELECT id, name, price, stock FROM products;
```

**Kết quả:**

```text
+----+---------------------+--------+-------+
| id | name                | price  | stock |
+----+---------------------+--------+-------+
|  1 | Bàn phím cơ         | 890000 |    12 |
|  2 | Chuột không dây     | 250000 |    40 |
|  3 | Tai nghe chụp tai   | 450000 |     0 |
+----+---------------------+--------+-------+
```

### 2.5. Bước 5: chạy lại lần nữa

```text
INFO  o.f.core.internal.command.DbMigrate : Current version of schema `shop`: 1
INFO  o.f.core.internal.command.DbMigrate : Schema `shop` is up to date. No migration necessary.
```

Flyway đọc sổ, thấy lệnh 1 đã làm, không làm gì cả. Bạn khởi động ứng dụng một nghìn lần thì `CREATE TABLE` cũng chỉ chạy **một lần duy nhất**.

---

## 3. Thực hành: thêm danh mục

### 3.1. Thiết kế

Một danh mục có nhiều sản phẩm, một sản phẩm thuộc một danh mục. Đó là quan hệ **một nhiều**, và khóa ngoại luôn nằm ở **phía nhiều**:

```mermaid
erDiagram
    categories ||--o{ products : "có"
    categories {
        bigint id PK
        varchar name UK
    }
    products {
        bigint id PK
        varchar name
        bigint price
        int stock
        bigint category_id FK
    }
```

Vì sao không để danh sách mã sản phẩm trong bảng `categories`? Vì một ô trong bảng chỉ chứa **một** giá trị. Còn mỗi sản phẩm chỉ có một danh mục, vừa đúng một ô.

### 3.2. Bước 1: tờ lệnh số 2

Bảng `products` **đang có ba dòng**. Cột mới phải `NOT NULL`, vậy ba dòng cũ điền gì? Phải làm theo từng bước:

**Tạo file** `src/main/resources/db/migration/V2__create_categories.sql`:

```sql
CREATE TABLE categories (
    id   BIGINT       NOT NULL AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    CONSTRAINT uk_categories_name UNIQUE (name)
);

INSERT INTO categories (name) VALUES ('Bàn phím'), ('Chuột'), ('Tai nghe'), ('Màn hình'), ('Phụ kiện');

-- 1. Thêm cột, tạm cho phép để trống
ALTER TABLE products ADD COLUMN category_id BIGINT;

-- 2. Điền cho các dòng cũ: tên bắt đầu bằng tên danh mục nào thì vào danh mục đó
UPDATE products p JOIN categories c ON p.name LIKE CONCAT(c.name, '%') SET p.category_id = c.id;
UPDATE products SET category_id = (SELECT id FROM categories WHERE name = 'Phụ kiện') WHERE category_id IS NULL;

-- 3. Giờ mới siết lại
ALTER TABLE products
    MODIFY category_id BIGINT NOT NULL,
    ADD CONSTRAINT fk_products_category FOREIGN KEY (category_id) REFERENCES categories (id);
```

Ba bước **thêm lỏng, điền, siết chặt** là cách sửa bảng có dữ liệu ở mọi nơi. `FOREIGN KEY` để MySQL không cho ghi một mã danh mục không tồn tại, kể cả khi code Java có lỗi.

Vì sao năm danh mục nằm trong migration còn sản phẩm mẫu lại nằm trong `SampleData`? Danh mục là **dữ liệu mà ứng dụng cần để chạy**, máy chủ thật cũng phải có. Sản phẩm mẫu chỉ để thử trên máy mình.

### 3.3. Bước 2: entity `Category`

Tạo package `category`:

**Tạo file** `src/main/java/com/example/shop/category/Category.java`:

```java
package com.example.shop.category;

import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "categories")
public class Category {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    protected Category() {
    }

    public Category(String name) {
        this.name = name;
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }
}
```

**Tạo file** `src/main/java/com/example/shop/category/CategoryRepository.java`:

```java
package com.example.shop.category;

import org.springframework.data.jpa.repository.JpaRepository;

public interface CategoryRepository extends JpaRepository<Category, Long> {
}
```

**Tạo file** `src/main/java/com/example/shop/category/CategoryResponse.java`:

```java
package com.example.shop.category;

public record CategoryResponse(Long id, String name) {

    public static CategoryResponse from(Category category) {
        return new CategoryResponse(category.getId(), category.getName());
    }
}
```

**Tạo file** `src/main/java/com/example/shop/category/CategoryController.java`:

```java
package com.example.shop.category;

import java.util.List;

import org.springframework.data.domain.Sort;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/categories")
public class CategoryController {

    private final CategoryRepository repository;

    public CategoryController(CategoryRepository repository) {
        this.repository = repository;
    }

    @GetMapping
    public List<CategoryResponse> getAll() {
        return repository.findAll(Sort.by("id")).stream().map(CategoryResponse::from).toList();
    }
}
```

Controller gọi thẳng repository, không qua service? Ở đây không có luật bán hàng nào cả, một service chỉ chuyển lời thì không thêm được gì. Khi nào có luật thì thêm service. Quy tắc là để giúp bạn, không phải để viết thêm file cho đủ bộ.

### 3.4. Bước 3: `Product` biết danh mục của nó

Trong `Product.java`, thay:

```java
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
```

thành:

```java
    private int stock;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)        // nhiều sản phẩm, một danh mục
    @JoinColumn(name = "category_id")                           // nối bằng cột này
    private Category category;

    protected Product() {
    }

    public Product(String name, long price, int stock, Category category) {
        update(name, price, stock, category);
    }

    public void update(String name, long price, int stock, Category category) {
        this.name = name;
        this.price = price;
        this.stock = stock;
        this.category = category;
    }

    public Category getCategory() {
        return category;
    }
```

Cần import thêm: `com.example.shop.category.Category`, `jakarta.persistence.FetchType`, `jakarta.persistence.JoinColumn`, `jakarta.persistence.ManyToOne`.

Chú ý kiểu của thuộc tính: là `Category`, **không phải** `Long categoryId`. Trong Java, sản phẩm cầm theo cả object danh mục. Trong bảng, nó chỉ là một con số. Việc đổi qua lại là của Hibernate.

`LAZY` là gì thì mục 4 sẽ thấy tận mắt.

### 3.5. Bước 4: DTO và service

**Sửa file** `src/main/java/com/example/shop/product/ProductRequest.java`, nội dung đầy đủ:

```java
package com.example.shop.product;

public record ProductRequest(String name, long price, int stock, Long categoryId) {
}
```

**Sửa file** `src/main/java/com/example/shop/product/ProductResponse.java`, nội dung đầy đủ:

```java
package com.example.shop.product;

import com.example.shop.category.CategoryResponse;

public record ProductResponse(Long id, String name, long price, int stock, boolean available,
                              CategoryResponse category) {

    public static ProductResponse from(Product product) {
        return new ProductResponse(product.getId(), product.getName(), product.getPrice(), product.getStock(),
                product.getStock() > 0, CategoryResponse.from(product.getCategory()));
    }
}
```

Khách **gửi lên** chỉ cần mã (`categoryId`), còn khi **trả về** thì kèm cả tên để màn hình khỏi phải hỏi thêm lần nữa. Lại một lý do để tách request và response.

Service nhận thêm `CategoryRepository`:

Trong `ProductService.java`, thay:

```java
    private final ProductRepository repository;

    public ProductService(ProductRepository repository) {
        this.repository = repository;
    }
```

thành:

```java
    private final ProductRepository repository;
    private final CategoryRepository categories;

    public ProductService(ProductRepository repository, CategoryRepository categories) {
        this.repository = repository;
        this.categories = categories;
    }
```

Cần import thêm: `com.example.shop.category.Category`, `com.example.shop.category.CategoryRepository`.

Trong `ProductService.java`, thay:

```java
        Product saved = repository.save(new Product(request.name(), request.price(), request.stock()));
```

thành:

```java
        Product saved = repository.save(new Product(request.name(), request.price(), request.stock(),
                findCategory(request.categoryId())));
```

Trong `ProductService.java`, thay:

```java
        product.update(request.name(), request.price(), request.stock());
        return ProductResponse.from(product);                   // (3) không gọi save!
```

thành:

```java
        product.update(request.name(), request.price(), request.stock(), findCategory(request.categoryId()));
        return ProductResponse.from(product);                   // không gọi save: dirty checking lo
```

Thêm vào cuối class `ProductService`, trước dấu `}` cuối cùng:

```java
    private Category findCategory(long id) {
        return categories.findById(id).orElseThrow(() -> new NotFoundException("danh mục", id));
    }
```

Và `SampleData`:

Trong `SampleData.java`, thay:

```java
        products.create(new ProductRequest("Bàn phím cơ", 890_000, 12));
        products.create(new ProductRequest("Chuột không dây", 250_000, 40));
        products.create(new ProductRequest("Tai nghe chụp tai", 450_000, 0));
```

thành:

```java
        products.create(new ProductRequest("Bàn phím cơ", 890_000, 12, 1L));       // 1: Bàn phím
        products.create(new ProductRequest("Chuột không dây", 250_000, 40, 2L));   // 2: Chuột
        products.create(new ProductRequest("Tai nghe chụp tai", 450_000, 0, 3L));  // 3: Tai nghe
```

### 3.6. Bước 5: chạy

```text
INFO  o.f.core.internal.command.DbMigrate : Current version of schema `shop`: 1
INFO  o.f.core.internal.command.DbMigrate : Migrating schema `shop` to version "2 - create categories"
INFO  o.f.core.internal.command.DbMigrate : Successfully applied 1 migration to schema `shop`, now at version v2 (execution time 00:00.062s)
```

Chỉ lệnh số 2 được chạy. Ba sản phẩm cũ vẫn còn và đã được xếp đúng danh mục:

```sql
SELECT p.id, p.name, p.category_id, c.name AS category FROM products p JOIN categories c ON c.id = p.category_id;
```

**Kết quả:**

```text
+----+---------------------+-------------+------------+
| id | name                | category_id | category   |
+----+---------------------+-------------+------------+
|  1 | Bàn phím cơ         |           1 | Bàn phím   |
|  2 | Chuột không dây     |           2 | Chuột      |
|  3 | Tai nghe chụp tai   |           3 | Tai nghe   |
+----+---------------------+-------------+------------+
```

```http
GET http://localhost:8080/api/categories
```

**Trả về `200 OK`:**

```json
[
  {"id": 1, "name": "Bàn phím"},
  {"id": 2, "name": "Chuột"},
  {"id": 3, "name": "Tai nghe"},
  {"id": 4, "name": "Màn hình"},
  {"id": 5, "name": "Phụ kiện"}
]
```

```http
POST http://localhost:8080/api/products
Content-Type: application/json

{ "name": "Màn hình 24 inch", "price": 2990000, "stock": 5, "categoryId": 4 }
```

**Trả về `201 Created`:**

```json
{
  "id": 4,
  "name": "Màn hình 24 inch",
  "price": 2990000,
  "stock": 5,
  "available": true,
  "category": {"id": 4, "name": "Màn hình"}
}
```

```http
POST http://localhost:8080/api/products
Content-Type: application/json

{ "name": "Màn hình 27 inch", "price": 4990000, "stock": 5, "categoryId": 99 }
```

**Trả về `404 Not Found`:**

```json
{
  "timestamp": "2026-12-27T19:00:14.240Z",
  "status": 404,
  "error": "Not Found",
  "message": "Không tìm thấy danh mục số 99",
  "path": "/api/products"
}
```

---

## 4. Tải lười: danh mục đang ở đâu?

### 4.1. Lấy một sản phẩm

```http
GET http://localhost:8080/api/products/1
```

**Trả về `200 OK`:**

```json
{
  "id": 1,
  "name": "Bàn phím cơ",
  "price": 890000,
  "stock": 12,
  "available": true,
  "category": {"id": 1, "name": "Bàn phím"}
}
```

```text
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.category_id,p1_0.name,p1_0.price,p1_0.stock from products p1_0 where p1_0.id=?
DEBUG org.hibernate.SQL : select c1_0.id,c1_0.name from categories c1_0 where c1_0.id=?
```

**Hai câu** `select`. Câu đầu lấy sản phẩm, trong đó có `category_id` là một con số. Câu thứ hai lấy danh mục, chỉ chạy khi `CategoryResponse.from` hỏi tới tên. Đó là **lazy**: chưa hỏi thì chưa lấy.

Vậy trước khi hỏi, `product.getCategory()` trả về cái gì? Không phải `null`. Thử soi:

**Tạo file** `src/main/java/com/example/shop/lab/LazyLab.java`:

```java
package com.example.shop.lab;

import com.example.shop.category.Category;
import com.example.shop.product.Product;
import com.example.shop.product.ProductRepository;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.stereotype.Component;
import org.springframework.transaction.support.TransactionTemplate;

@Component
public class LazyLab implements ApplicationRunner {

    private static final Logger log = LoggerFactory.getLogger("LAB");
    private final ProductRepository products;
    private final TransactionTemplate session;

    public LazyLab(ProductRepository products, TransactionTemplate session) {
        this.products = products;
        this.session = session;
    }

    @Override
    public void run(ApplicationArguments args) {
        log.info("=== Trong buổi làm việc");
        session.executeWithoutResult(s -> {
            Category c = products.findById(1L).orElseThrow().getCategory();
            log.info("class thật sự: {}", c.getClass().getSimpleName());
            log.info("hỏi mã: {}", c.getId());
            log.info("hỏi tên: {}", c.getName());
        });

        log.info("=== Ngoài buổi làm việc");
        Product p = products.findById(1L).orElseThrow();
        try {
            log.info("hỏi tên: {}", p.getCategory().getName());
        } catch (Exception e) {
            log.info("{}: {}", e.getClass().getSimpleName(), e.getMessage());
        }
    }
}
```

```text
INFO  LAB : === Trong buổi làm việc
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.category_id,p1_0.name,p1_0.price,p1_0.stock from products p1_0 where p1_0.id=?
INFO  LAB : class thật sự: Category$HibernateProxy
INFO  LAB : hỏi mã: 1
DEBUG org.hibernate.SQL : select c1_0.id,c1_0.name from categories c1_0 where c1_0.id=?
INFO  LAB : hỏi tên: Bàn phím
INFO  LAB : === Ngoài buổi làm việc
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.category_id,p1_0.name,p1_0.price,p1_0.stock from products p1_0 where p1_0.id=?
INFO  LAB : LazyInitializationException: Could not initialize proxy [com.example.shop.category.Category#1] - no session
...
```

Hibernate đưa cho bạn một **người đóng thế**, một class con của `Category` do nó tự sinh ra. Người này chỉ biết đúng một điều là mã số, vì mã đã nằm sẵn trong dòng sản phẩm. Hỏi mã thì trả lời ngay. Hỏi tên thì nó mới chạy đi lấy.

### 4.2. `LazyInitializationException`

Phần sau của phòng thí nghiệm: buổi làm việc đã kết thúc, khay đã dọn, người đóng thế **không còn đường** để đi hỏi database. `no session` nghĩa là vậy.

![Người đóng thế của danh mục: trong buổi làm việc thì chạy đi lấy tên được, hết buổi thì cánh cửa đã đóng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-11-lazy.png)

Đây là lỗi được tìm kiếm nhiều nhất của Hibernate. Cách chữa đúng là đổi entity thành DTO **bên trong service**, đúng như ta đang làm. Cách chữa sai thường thấy là bật lại `open-in-view`, hoặc đổi hết sang `EAGER`. Cả hai chỉ giấu bệnh đi.

---

## 5. N+1: căn bệnh âm thầm

### 5.1. Nhìn thấy nó

Xóa `LazyLab`, chạy lại ứng dụng, rồi lấy danh sách:

```text
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.category_id,p1_0.name,p1_0.price,p1_0.stock from products p1_0
DEBUG org.hibernate.SQL : select c1_0.id,c1_0.name from categories c1_0 where c1_0.id=?
DEBUG org.hibernate.SQL : select c1_0.id,c1_0.name from categories c1_0 where c1_0.id=?
DEBUG org.hibernate.SQL : select c1_0.id,c1_0.name from categories c1_0 where c1_0.id=?
DEBUG org.hibernate.SQL : select c1_0.id,c1_0.name from categories c1_0 where c1_0.id=?
```

Một câu lấy bốn sản phẩm, rồi thêm **bốn câu** nữa, mỗi danh mục một câu. Gọi là N+1: một câu lấy danh sách, N câu lấy phần kèm theo.

Bốn sản phẩm thì không ai thấy chậm. Nhưng 500 sản phẩm thuộc 200 danh mục là 201 câu. Tệ nhất là **không có lỗi nào cả**, kết quả vẫn đúng, chỉ chậm dần khi cửa hàng lớn lên. Vì thế mới phải tập nhìn log SQL.

> Vì sao là "mỗi danh mục một câu" chứ không phải "mỗi sản phẩm một câu"? Vì cái khay. Hai sản phẩm cùng danh mục thì lần thứ hai đã có sẵn trên khay.

### 5.2. Chữa

Báo trước: "lấy sản phẩm thì **tiện tay** lấy luôn danh mục". Trong repository:

**Sửa file** `src/main/java/com/example/shop/product/ProductRepository.java`, nội dung đầy đủ:

```java
package com.example.shop.product;

import java.util.List;
import java.util.Optional;

import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;

public interface ProductRepository extends JpaRepository<Product, Long> {

    @Override
    @EntityGraph(attributePaths = "category")                   // lấy kèm category trong cùng một câu
    List<Product> findAll();

    @Override
    @EntityGraph(attributePaths = "category")
    Optional<Product> findById(Long id);

    @EntityGraph(attributePaths = "category")
    List<Product> findByNameContainingIgnoreCaseOrderByName(String keyword);
}
```

```http
GET http://localhost:8080/api/products
```

**Trả về `200 OK`:**

```json
[
  {
    "id": 1,
    "name": "Bàn phím cơ",
    "price": 890000,
    "stock": 12,
    "available": true,
    "category": {"id": 1, "name": "Bàn phím"}
  },
  {
    "id": 2,
    "name": "Chuột không dây",
    "price": 250000,
    "stock": 40,
    "available": true,
    "category": {"id": 2, "name": "Chuột"}
  },
  {
    "id": 3,
    "name": "Tai nghe chụp tai",
    "price": 450000,
    "stock": 0,
    "available": false,
    "category": {"id": 3, "name": "Tai nghe"}
  },
  {
    "id": 4,
    "name": "Màn hình 24 inch",
    "price": 2990000,
    "stock": 5,
    "available": true,
    "category": {"id": 4, "name": "Màn hình"}
  }
]
```

```text
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.category_id,c1_0.id,c1_0.name,p1_0.name,p1_0.price,p1_0.stock from products p1_0 join categories c1_0 on c1_0.id=p1_0.category_id
```

**Một câu duy nhất**, có `join`. Tổng thời gian chờ mạng giảm từ năm lượt đi về xuống còn một.

Cách viết tương đương bằng JPQL là `join fetch`:

```java
@Query("select p from Product p join fetch p.category")
List<Product> findAllWithCategory();
```

### 5.3. Sao không để `EAGER` cho xong?

`@ManyToOne` mà không ghi gì thì mặc định **chính là** `EAGER`. Nghe có vẻ tiện, nhưng:

1. **Nó không chữa được N+1.** Khi chạy câu truy vấn của `findAll`, Hibernate vẫn lấy danh sách trước rồi chạy thêm từng câu cho danh mục, chỉ là làm ngay lập tức thay vì đợi hỏi.
2. **Nó không tắt được.** Chỗ không cần danh mục cũng phải lấy.

Vì vậy quy tắc là: **mọi quan hệ đều `LAZY`, chỗ nào cần thì xin lấy kèm.** Mục 8.1 cho bạn tự kiểm chứng điều số 1.

---

## 6. Những quy tắc sống còn của Flyway

### 6.1. Không bao giờ sửa file đã chạy

Giả sử bạn thấy tên danh mục "Phụ kiện" chưa ưng, sửa luôn trong `V2`:

Trong `V2__create_categories.sql`, thay:

```sql
INSERT INTO categories (name) VALUES ('Bàn phím'), ('Chuột'), ('Tai nghe'), ('Màn hình'), ('Phụ kiện');
```

thành:

```sql
INSERT INTO categories (name) VALUES ('Bàn phím'), ('Chuột'), ('Tai nghe'), ('Màn hình'), ('Đồ lặt vặt');
```

```text
Migration checksum mismatch for migration version 2
-> Applied to database : -955137155
-> Resolved locally    : -5812222
Either revert the changes to the migration, or run repair to update the schema history.
...
```

Flyway nhớ dấu niêm phong của từng file. Nội dung đổi thì dấu đổi, nó **từ chối khởi động**. Phiền, nhưng hợp lý: máy bạn chạy nội dung cũ, máy đồng đội sẽ chạy nội dung mới, hai database khác nhau mà cùng tự nhận là "phiên bản 2".

**Cách đúng:** trả file về như cũ, rồi viết tờ lệnh mới.

```sql
-- V3__rename_accessories_category.sql
UPDATE categories SET name = 'Đồ lặt vặt' WHERE name = 'Phụ kiện';
```

### 6.2. Khi còn đang học một mình

File mới viết, chưa ai chạy ngoài bạn, và bạn muốn sửa lại cho đẹp? Lúc đó xóa database làm lại là nhanh nhất (mục 2.1). Đó là phần thưởng của Flyway: **dựng lại toàn bộ database chỉ mất vài giây.** Từ lúc file đã lên Git cho người khác dùng, coi như nó đã khắc vào đá.

### 6.3. Migration hỏng giữa chừng

MySQL **không hoàn tác được** `CREATE TABLE` hay `ALTER TABLE`. File có năm câu mà câu thứ tư sai thì ba câu đầu vẫn đã chạy, và sổ ghi `success = 0`. Lần khởi động sau, Flyway từ chối cho tới khi bạn dọn dẹp.

Vì vậy: mỗi file làm **một việc**, và luôn chạy thử trên máy mình trước.

> Đào sâu: [Quản lý cấu trúc database với Flyway](../data/10-flyway-migrations.md), gồm đổi cấu trúc khi hệ thống đang chạy và đưa Flyway vào dự án có sẵn.

---

## 7. Bốn kiểu quan hệ, và phía còn lại

### 7.1. Bốn kiểu

| Kiểu | Ví dụ trong cửa hàng | Khóa ngoại nằm ở đâu |
| :--- | :--- | :--- |
| **Nhiều một** `@ManyToOne` | Nhiều sản phẩm, một danh mục | Bảng sản phẩm |
| **Một nhiều** `@OneToMany` | Một đơn hàng, nhiều dòng hàng (bài 13) | Bảng dòng hàng, vẫn là phía nhiều |
| **Một một** `@OneToOne` | Một đơn hàng, một phiếu giao | Một trong hai bảng |
| **Nhiều nhiều** `@ManyToMany` | Sản phẩm và nhãn khuyến mãi | Một **bảng thứ ba** ở giữa |

Một nhiều và nhiều một là **cùng một quan hệ** nhìn từ hai phía.

### 7.2. Có nên thêm `List<Product>` vào `Category`?

Viết được, và `mappedBy` nói rằng "bên kia mới là bên giữ khóa, tôi chỉ soi gương":

```java
@OneToMany(mappedBy = "category")          // "category" là tên thuộc tính bên Product
private List<Product> products = new ArrayList<>();
```

Nhưng ta **không thêm**. Danh mục "Phụ kiện" có thể có vài nghìn món, chỉ cần ai đó lỡ gọi `category.getProducts()` là lấy cả nghìn món về, không cách nào phân trang. Muốn sản phẩm của một danh mục thì hỏi thẳng repository của sản phẩm.

Quy tắc: thêm danh sách khi phía nhiều **ít và luôn đi cùng** (dòng hàng trong đơn hàng). Còn lại thì chỉ cần `@ManyToOne`.

> Đào sâu: [Một một](../data/02-one-to-one.md), [Một nhiều](../data/03-one-to-many.md), [Nhiều nhiều](../data/04-many-to-many.md), [Fetching và projection](../data/05-fetching-and-projections.md).

### 7.3. Nhìn lại và lưu

```text
src/main/
├── java/com/example/shop/
│   ├── category/
│   │   ├── Category.java              # mới
│   │   ├── CategoryController.java    # mới
│   │   ├── CategoryRepository.java    # mới
│   │   └── CategoryResponse.java      # mới
│   ├── checkout/
│   │   ├── CheckoutController.java
│   │   ├── CheckoutPreview.java
│   │   ├── CheckoutRequest.java
│   │   └── CheckoutService.java
│   ├── common/
│   │   ├── NotFoundException.java
│   │   ├── SampleData.java            # sửa
│   │   ├── ShopProperties.java
│   │   ├── StartupReport.java
│   │   └── TimeConfig.java
│   ├── info/
│   │   └── InfoController.java
│   ├── product/
│   │   ├── Product.java               # sửa, có thêm category
│   │   ├── ProductController.java
│   │   ├── ProductRepository.java     # sửa
│   │   ├── ProductRequest.java        # sửa
│   │   ├── ProductResponse.java       # sửa
│   │   └── ProductService.java        # sửa
│   ├── shipping/
│   │   ├── ExpressShippingPolicy.java
│   │   ├── PickupShippingPolicy.java
│   │   ├── ShippingController.java
│   │   ├── ShippingPolicy.java
│   │   ├── ShippingService.java
│   │   └── StandardShippingPolicy.java
│   └── ShopApplication.java
└── resources/
    ├── db/migration/
    │   ├── V1__create_products.sql    # mới
    │   └── V2__create_categories.sql  # mới
    ├── application-dev.yml
    ├── application-prod.yml
    └── application.yml
```

```bash
git add .
git commit -m "Bài 11: Flyway và danh mục sản phẩm"
```

---

## 8. Đoán kết quả

### 8.1. Đổi sang `EAGER`

Bỏ hết `@EntityGraph`, đổi `LAZY` thành `EAGER`. Gọi `GET /api/products` với bốn sản phẩm, bốn danh mục. Mấy câu `select`?

<details>
<summary><b>Xem đáp án</b></summary>

Trong `Product.java`, thay:

```java
    @ManyToOne(fetch = FetchType.LAZY, optional = false)        // nhiều sản phẩm, một danh mục
```

thành:

```java
    @ManyToOne(fetch = FetchType.EAGER, optional = false)
```

```text
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.category_id,p1_0.name,p1_0.price,p1_0.stock from products p1_0
DEBUG org.hibernate.SQL : select c1_0.id,c1_0.name from categories c1_0 where c1_0.id=?
DEBUG org.hibernate.SQL : select c1_0.id,c1_0.name from categories c1_0 where c1_0.id=?
DEBUG org.hibernate.SQL : select c1_0.id,c1_0.name from categories c1_0 where c1_0.id=?
DEBUG org.hibernate.SQL : select c1_0.id,c1_0.name from categories c1_0 where c1_0.id=?
```

Vẫn **năm câu**. `EAGER` chỉ nói "phải có ngay", không nói "gộp vào một câu".

</details>

### 8.2. Đặt nhầm tên file

Bạn tạo `V3_add_description.sql`, chỉ một dấu gạch dưới. Khởi động thì sao?

<details>
<summary><b>Xem đáp án</b></summary>

Ứng dụng chạy bình thường, **không báo lỗi gì**, và lệnh đó không được chạy. Flyway không nhận ra đó là file của nó nên bỏ qua. Nếu entity đã có thuộc tính mới thì `ddl-auto: validate` sẽ kêu thiếu cột. Lại một lý do để dùng `validate`: hai công cụ canh cho nhau.

</details>

### 8.3. Xóa danh mục đang có hàng

```sql
DELETE FROM categories WHERE id = 1;
```

**Kết quả:**

```text
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`shop`.`products`, CONSTRAINT `fk_products_category` FOREIGN KEY (`category_id`) REFERENCES `categories` (`id`))
```

Vì sao lại bị từ chối?

<details>
<summary><b>Xem đáp án</b></summary>

Khóa ngoại `fk_products_category` canh giữ: sản phẩm số 1 vẫn đang trỏ tới danh mục số 1. Xóa đi thì con số trong phiếu hàng trỏ vào khoảng không. Muốn xóa thì phải chuyển hết sản phẩm sang danh mục khác trước.

</details>

---

## 9. Lỗi thường gặp

| Thông báo hoặc hiện tượng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `Unsupported Database: MySQL 8.0` | Thiếu `flyway-mysql` | Thêm vào `pom.xml` |
| `Found non-empty schema(s) ... without schema history table` | Database đã có bảng từ trước, Flyway chưa từng chạy | Đồ tập thì xóa làm lại, dự án thật thì dùng *baseline* |
| `Migration checksum mismatch` | Đã sửa file cũ | Trả lại như cũ, viết file mới |
| `Detected failed migration to version` | Lần trước chạy dở | Dọn phần dở, xóa dòng `success = 0` hoặc dùng `flyway repair`. Máy học thì xóa database |
| `Schema validation: missing table` | File sai tên hoặc sai thư mục nên không chạy | Kiểm tra `db/migration` và hai dấu gạch dưới |
| `LazyInitializationException: ... no session` | Đọc quan hệ lười ngoài transaction | Đổi sang DTO trong service |
| Trang danh sách chậm dần | N+1 | Bật log SQL, thêm `@EntityGraph` hoặc `join fetch` |
| `object references an unsaved transient instance` | Gắn một entity mới, chưa lưu, vào quan hệ | Lưu nó trước, hoặc lấy từ database ra |
| `StackOverflowError` khi trả JSON | Trả thẳng entity có quan hệ hai chiều, A chứa B chứa A | Trả DTO |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **Flyway** chạy các file `V<số>__<mô_tả>.sql` theo thứ tự, mỗi file **một lần**, ghi vào `flyway_schema_history`.
> - File đã chạy thì **không sửa**. Muốn đổi thì viết file mới.
> - Sửa bảng có dữ liệu: thêm cột lỏng, điền dữ liệu, rồi mới siết `NOT NULL`.
> - Khóa ngoại nằm ở **phía nhiều**. Trong Java là `@ManyToOne` kèm `@JoinColumn`.
> - Luôn `LAZY`. Hibernate đưa ra một proxy, hỏi tới mới lấy.
> - Hỏi khi buổi làm việc đã hết: `LazyInitializationException`. Đổi sang DTO trong service.
> - **N+1** không báo lỗi, chỉ chậm. Chữa bằng `@EntityGraph` hoặc `join fetch`.
> - `EAGER` không chữa được N+1.

**Trả lời phỏng vấn trong 30 giây:** *"N+1 xảy ra khi ta lấy một danh sách bằng một câu query, rồi mỗi phần tử lại sinh thêm một câu để lấy quan hệ lazy của nó. Em phát hiện bằng cách bật log SQL hoặc thống kê của Hibernate, và chữa bằng join fetch, @EntityGraph, hoặc batch fetching. Đổi sang EAGER không giải quyết được vì với JPQL Hibernate vẫn bắn thêm query. Còn cấu trúc database em quản lý bằng Flyway: mỗi thay đổi là một file có version, chạy một lần, có checksum, nên mọi môi trường luôn giống nhau."*

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước rồi mới mở gợi ý. Cách của bạn khác lời giải mà chạy đúng thì vẫn đúng.

> [!TIP]
> Bài tập nào có thêm file migration thì khi làm xong, trước khi sang bài 12, hãy trả code về như cũ (`git restore .` và `git clean -fd src`), rồi xóa database làm lại như mục 2.1. Bài 13 sẽ dùng số `V3`.

### 11.1. Dễ: Mô tả sản phẩm

Thêm cột `description` (tối đa 1000 ký tự, được phép để trống) cho sản phẩm. API nhận và trả về được mô tả.

<details>
<summary><b>Gợi ý</b></summary>

Bốn chỗ: file `V3__add_product_description.sql`, thuộc tính trong `Product`, hai DTO, và service. Vì cho phép trống nên không cần ba bước như `V2`.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/resources/db/migration/V3__add_product_description.sql`:

```sql
ALTER TABLE products ADD COLUMN description VARCHAR(1000);
```

Trong `Product.java`, thay:

```java
    private int stock;

```

thành:

```java
    private int stock;

    @Column(length = 1000)
    private String description;

```

Trong `Product.java`, thay:

```java
    public Category getCategory() {
```

thành:

```java
    public String getDescription() {
        return description;
    }

    public void describe(String description) {
        this.description = description;
    }

    public Category getCategory() {
```

**Sửa file** `src/main/java/com/example/shop/product/ProductRequest.java`, nội dung đầy đủ:

```java
package com.example.shop.product;

public record ProductRequest(String name, long price, int stock, Long categoryId, String description) {

    public ProductRequest(String name, long price, int stock, Long categoryId) {    // SampleData vẫn dùng được
        this(name, price, stock, categoryId, null);
    }
}
```

Trong `ProductResponse.java`, thay:

```java
                              CategoryResponse category) {
```

thành:

```java
                              CategoryResponse category, String description) {
```

Trong `ProductResponse.java`, thay:

```java
CategoryResponse.from(product.getCategory()));
```

thành:

```java
CategoryResponse.from(product.getCategory()), product.getDescription());
```

Trong `ProductService.update`, thêm một dòng (và làm tương tự ở `create`):

Trong `ProductService.java`, thay:

```java
        return ProductResponse.from(product);                   // không gọi save: dirty checking lo
```

thành:

```java
        product.describe(request.description());
        return ProductResponse.from(product);
```

```text
INFO  o.f.core.internal.command.DbMigrate : Current version of schema `shop`: 2
INFO  o.f.core.internal.command.DbMigrate : Migrating schema `shop` to version "3 - add product description"
```

```http
PUT http://localhost:8080/api/products/1
Content-Type: application/json

{ "name": "Bàn phím cơ", "price": 890000, "stock": 12, "categoryId": 1, "description": "Switch đỏ, 87 phím" }
```

**Trả về `200 OK`:**

```json
{
  "id": 1,
  "name": "Bàn phím cơ",
  "price": 890000,
  "stock": 12,
  "available": true,
  "category": {"id": 1, "name": "Bàn phím"},
  "description": "Switch đỏ, 87 phím"
}
```

</details>

### 11.2. Vừa: Sản phẩm của một danh mục

Viết `GET /api/categories/{id}/products`, chỉ tốn **một** câu SQL khi danh mục có hàng. Danh mục không tồn tại thì 404.

<details>
<summary><b>Gợi ý</b></summary>

Tên phương thức có thể đi xuyên qua quan hệ: `findByCategoryId(Long id)` hiểu là `category.id`. Muốn chỉ một câu thì hỏi sản phẩm trước, rỗng mới kiểm tra danh mục có thật không.

</details>

<details>
<summary><b>Lời giải</b></summary>

Thêm vào cuối interface `ProductRepository`, trước dấu `}` cuối cùng:

```java
    @EntityGraph(attributePaths = "category")
    List<Product> findByCategoryIdOrderByName(Long categoryId);
```

Thêm vào cuối class `ProductService`, trước dấu `}` cuối cùng:

```java
    public List<ProductResponse> getByCategory(long categoryId) {
        List<Product> found = repository.findByCategoryIdOrderByName(categoryId);
        if (found.isEmpty()) {
            findCategory(categoryId);                           // rỗng vì chưa có hàng, hay vì danh mục không có?
        }
        return found.stream().map(ProductResponse::from).toList();
    }
```

Trong `CategoryController.java`, thay:

```java
    private final CategoryRepository repository;

    public CategoryController(CategoryRepository repository) {
        this.repository = repository;
    }
```

thành:

```java
    private final CategoryRepository repository;
    private final ProductService products;

    public CategoryController(CategoryRepository repository, ProductService products) {
        this.repository = repository;
        this.products = products;
    }

    @GetMapping("/{id}/products")
    public List<ProductResponse> productsOf(@PathVariable long id) {
        return products.getByCategory(id);
    }
```

Cần import thêm: `com.example.shop.product.ProductResponse`, `com.example.shop.product.ProductService`, `org.springframework.web.bind.annotation.PathVariable`.

```http
GET http://localhost:8080/api/categories/2/products
```

**Trả về `200 OK`:**

```json
[
  {
    "id": 2,
    "name": "Chuột không dây",
    "price": 250000,
    "stock": 40,
    "available": true,
    "category": {"id": 2, "name": "Chuột"}
  }
]
```

```text
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.category_id,c1_0.id,c1_0.name,p1_0.name,p1_0.price,p1_0.stock from products p1_0 join categories c1_0 on c1_0.id=p1_0.category_id where p1_0.category_id=? order by p1_0.name
```

Mã 5 (Phụ kiện) trả về `[]` và 200, mã 99 trả về 404. Hai chuyện khác nhau, khách cần phân biệt được.

</details>

### 11.3. Khó: Đếm hàng theo danh mục

Trả về mỗi danh mục kèm **số sản phẩm** đang có, kể cả danh mục chưa có sản phẩm nào (ghi 0). Chỉ một câu SQL.

<details>
<summary><b>Gợi ý</b></summary>

JPQL cho phép tạo luôn DTO trong câu truy vấn: `select new com.example...CategoryCount(c.id, c.name, count(p)) from Category c left join Product p on p.category = c group by c.id, c.name`. Vì sao `left join`? Vì danh mục rỗng.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/category/CategoryCount.java`:

```java
package com.example.shop.category;

public record CategoryCount(Long id, String name, long products) {
}
```

Thêm vào cuối interface `CategoryRepository`, trước dấu `}` cuối cùng:

```java
    @Query("""
            select new com.example.shop.category.CategoryCount(c.id, c.name, count(p))
            from Category c left join Product p on p.category = c
            group by c.id, c.name
            order by c.id
            """)
    List<CategoryCount> countProducts();
```

Cần import thêm: `java.util.List`, `org.springframework.data.jpa.repository.Query`.

Thêm vào cuối class `CategoryController`, trước dấu `}` cuối cùng:

```java
    @GetMapping("/count")
    public List<CategoryCount> count() {
        return repository.countProducts();
    }
```

```http
GET http://localhost:8080/api/categories/count
```

**Trả về `200 OK`:**

```json
[
  {"id": 1, "name": "Bàn phím", "products": 1},
  {"id": 2, "name": "Chuột", "products": 1},
  {"id": 3, "name": "Tai nghe", "products": 1},
  {"id": 4, "name": "Màn hình", "products": 1},
  {"id": 5, "name": "Phụ kiện", "products": 0}
]
```

```text
DEBUG org.hibernate.SQL : select c1_0.id,c1_0.name,count(p1_0.id) from categories c1_0 left join products p1_0 on p1_0.category_id=c1_0.id group by c1_0.id,c1_0.name order by c1_0.id
```

Không có entity nào được tạo ra, database tự đếm rồi chỉ gửi về năm dòng kết quả. Lấy hết sản phẩm lên Java rồi đếm thì cũng ra số đúng, nhưng phải chở cả kho hàng qua mạng.

</details>

---

## 12. Câu hỏi ôn tập

### Flyway

<details>
<summary><b>Câu 1:</b> Flyway giải quyết vấn đề gì?</summary>

Giữ cho cấu trúc database ở mọi máy giống nhau, và biết chắc mỗi database đang ở phiên bản nào.

</details>

<details>
<summary><b>Câu 2:</b> Tên file migration viết theo quy tắc nào?</summary>

`V`, số thứ tự, hai dấu gạch dưới, mô tả, đuôi `.sql`. Ví dụ `V2__create_categories.sql`.

</details>

<details>
<summary><b>Câu 3:</b> Đặt file migration ở đâu?</summary>

Trong `src/main/resources/db/migration`.

</details>

<details>
<summary><b>Câu 4:</b> Flyway biết file nào đã chạy nhờ đâu?</summary>

Nhờ bảng `flyway_schema_history` trong chính database đó.

</details>

<details>
<summary><b>Câu 5:</b> Khởi động ứng dụng mười lần thì <code>V1</code> chạy mấy lần?</summary>

Một lần, những lần sau Flyway thấy đã có trong sổ nên bỏ qua.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao không được sửa file migration đã chạy?</summary>

Vì checksum thay đổi, Flyway từ chối khởi động, và các máy khác nhau sẽ có cấu trúc khác nhau.

</details>

<details>
<summary><b>Câu 7:</b> Muốn sửa một điều đã làm ở <code>V2</code> thì làm sao?</summary>

Viết một file mới số lớn hơn để thay đổi tiếp.

</details>

<details>
<summary><b>Câu 8:</b> Flyway và Hibernate, cái nào chạy trước lúc khởi động?</summary>

Flyway chạy trước để tạo bảng, sau đó Hibernate mới so entity với bảng.

</details>

<details>
<summary><b>Câu 9:</b> Thêm một cột <code>NOT NULL</code> vào bảng đang có dữ liệu thế nào?</summary>

Thêm cột cho phép trống, điền giá trị cho dòng cũ, rồi mới đổi thành `NOT NULL`.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao mỗi file migration nên làm ít việc?</summary>

MySQL không hoàn tác được lệnh đổi cấu trúc, file dài mà hỏng giữa chừng thì rất khó dọn.

</details>

<details>
<summary><b>Câu 11:</b> Dữ liệu nào nên nằm trong migration, dữ liệu nào không?</summary>

Dữ liệu ứng dụng bắt buộc phải có thì nên, còn dữ liệu mẫu để thử thì để trong class chạy với profile dev.

</details>

### Quan hệ

<details>
<summary><b>Câu 12:</b> Trong quan hệ một nhiều, khóa ngoại nằm ở bảng nào?</summary>

Ở bảng phía nhiều, vì mỗi dòng ở đó chỉ trỏ tới một dòng bên kia.

</details>

<details>
<summary><b>Câu 13:</b> <code>@ManyToOne</code> và <code>@JoinColumn</code> khác vai trò thế nào?</summary>

`@ManyToOne` nói kiểu quan hệ, `@JoinColumn` nói cột nào giữ khóa ngoại.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao <code>Product</code> có thuộc tính kiểu <code>Category</code> chứ không phải <code>Long categoryId</code>?</summary>

Để trong Java làm việc với object, Hibernate tự đổi thành con số trong bảng.

</details>

<details>
<summary><b>Câu 15:</b> <code>mappedBy</code> nghĩa là gì?</summary>

Bên này không giữ khóa ngoại, chỉ soi theo thuộc tính tương ứng ở bên kia.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao không thêm <code>List&lt;Product&gt;</code> vào <code>Category</code>?</summary>

Danh mục có thể có hàng nghìn sản phẩm, lỡ gọi tới là lấy hết về và không phân trang được.

</details>

<details>
<summary><b>Câu 17:</b> Quan hệ nhiều nhiều lưu trong database thế nào?</summary>

Bằng một bảng thứ ba chứa cặp khóa ngoại trỏ về hai bảng.

</details>

<details>
<summary><b>Câu 18:</b> Khóa ngoại bảo vệ được điều gì?</summary>

Không cho ghi mã trỏ tới dòng không tồn tại, và không cho xóa dòng đang được trỏ tới.

</details>

### Tải lười

<details>
<summary><b>Câu 19:</b> Lazy nghĩa là gì?</summary>

Chưa lấy dữ liệu của quan hệ cho tới khi có người hỏi tới nó.

</details>

<details>
<summary><b>Câu 20:</b> Trước khi được hỏi, <code>product.getCategory()</code> trả về gì?</summary>

Một proxy, là class con của `Category` do Hibernate sinh ra, chỉ biết sẵn mã số.

</details>

<details>
<summary><b>Câu 21:</b> Gọi <code>getCategory().getId()</code> có sinh thêm câu SQL không?</summary>

Không, vì mã đã nằm trong dòng sản phẩm.

</details>

<details>
<summary><b>Câu 22:</b> Khi nào xảy ra <code>LazyInitializationException</code>?</summary>

Khi hỏi tới quan hệ lười sau khi buổi làm việc với database đã kết thúc.

</details>

<details>
<summary><b>Câu 23:</b> Cách chữa đúng cho lỗi đó là gì?</summary>

Đổi entity thành DTO ngay trong service, lúc transaction còn mở, hoặc lấy kèm quan hệ từ đầu.

</details>

<details>
<summary><b>Câu 24:</b> Mặc định của <code>@ManyToOne</code> là lazy hay eager?</summary>

Là eager, nên phải tự ghi `fetch = FetchType.LAZY`.

</details>

### N+1

<details>
<summary><b>Câu 25:</b> Lỗi N+1 là gì?</summary>

Một câu lấy danh sách, rồi thêm N câu nữa để lấy phần kèm theo của từng dòng.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao N+1 khó phát hiện?</summary>

Kết quả vẫn đúng, không có lỗi nào, chỉ chậm dần khi dữ liệu nhiều lên.

</details>

<details>
<summary><b>Câu 27:</b> Phát hiện N+1 bằng cách nào?</summary>

Bật log SQL rồi đếm số câu cho một request.

</details>

<details>
<summary><b>Câu 28:</b> Kể hai cách chữa N+1.</summary>

Dùng `@EntityGraph` trên phương thức repository, hoặc viết `join fetch` trong JPQL.

</details>

<details>
<summary><b>Câu 29:</b> Đổi sang <code>EAGER</code> có chữa được N+1 không?</summary>

Không. Với `findAll`, Hibernate vẫn chạy thêm từng câu, chỉ là chạy sớm hơn.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao với bốn sản phẩm cùng một danh mục thì chỉ thêm một câu chứ không phải bốn?</summary>

Danh mục đã nằm trong persistence context sau lần lấy đầu tiên nên không phải hỏi lại.

</details>

---

| [« Bài 10: Spring Data JPA](./10-spring-data-jpa.md) | [Về đầu trang](#bài-11-quan-hệ-giữa-các-bảng-và-flyway-relationships-and-flyway) | [Bài 12: Kiểm tra dữ liệu và xử lý lỗi »](./12-validation-and-error-handling.md) |
| :--- | :---: | ---: |
