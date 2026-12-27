# Bài 13: Đơn hàng và transaction (Orders and Transactions)

> **Spring Boot · Căn bản · Bài 13/20**
>
> Đây là trái tim của cửa hàng: khách bấm Đặt hàng. Nghe đơn giản, nhưng trong một cú bấm đó phải trừ kho nhiều món, ghi đơn, ghi từng dòng hàng, và **không được phép chỉ làm một nửa**. Lại còn hai khách cùng bấm mua cái cuối cùng. Bài này cố tình viết sai trước, xem tiền và hàng biến mất ra sao, rồi sửa bằng hai công cụ: **transaction** và **khóa**.

**Sau bài này bạn sẽ nắm được:**

- [x] Thiết kế bảng đơn hàng, biết vì sao phải ghi lại giá lúc mua
- [x] Dùng `@OneToMany` với `cascade` cho dòng hàng
- [x] Hiểu transaction, và `@Transactional` làm gì phía sau
- [x] Biết khi nào rollback, khi nào không
- [x] Không bán quá số hàng còn, kể cả khi mười người bấm cùng lúc
- [x] Quản lý trạng thái đơn, hủy đơn trả hàng về kho

**Bản đồ bài học:**

```mermaid
mindmap
  root((Đặt hàng))
    Dữ liệu
      Đơn và dòng hàng
      Giá lúc mua
      Trạng thái
    Transaction
      Được hết hoặc không gì cả
      Commit
      Rollback
      Loại exception nào
    Tranh nhau
      Hai người một món
      Khóa dòng
      Khóa theo thứ tự
    Sau khi đặt
      Đổi trạng thái
      Hủy và trả kho
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đừng bỏ qua phiên bản sai ở mục 3 và mục 5. Tự chạy, tự nhìn kho bị trừ mà không có đơn nào. Cảm giác đó nhớ lâu hơn mọi định nghĩa.
> 2. Bật log của transaction một lần (mục 4.2) để thấy lúc nào mở, lúc nào commit.
> 3. Khi dạy, cho hai học viên cùng lúc "mua" cái bút cuối cùng trên bàn, mỗi người tự đọc số tồn rồi tự ghi lại số mới. Kho sẽ sai ngay.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 11: Quan hệ](./11-relationships-and-flyway.md), [Bài 12: Xử lý lỗi](./12-validation-and-error-handling.md), [Transaction trong SQL](../../database/sql/08-transactions.md).
>
> **Về kết quả trong bài:** mọi lệnh và mọi kết quả đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, MySQL 8.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, project đang ở đâu](#trước-khi-bắt-đầu)**

1. [Thiết kế](#1-thiết-kế)
2. [Thực hành: bảng và entity](#2-thực-hành-bảng-và-entity)
3. [Đặt hàng, phiên bản sai](#3-đặt-hàng-phiên-bản-sai)
4. [Transaction: được hết hoặc không gì cả](#4-transaction-được-hết-hoặc-không-gì-cả)
5. [Mười người, năm cái màn hình](#5-mười-người-năm-cái-màn-hình)
6. [Thực hành: xem, hủy, đổi trạng thái](#6-thực-hành-xem-hủy-đổi-trạng-thái)
7. [Nhìn lại và lưu](#7-nhìn-lại-và-lưu)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Bình gọi điện đặt một bàn phím và một màn hình. An lấy bàn phím trong kho, gạch sổ. Quay sang lấy màn hình thì... hết hàng. An xin lỗi, gác máy.

Tối kiểm kho, sổ ghi còn 11 bàn phím mà trên kệ có 12. Thiếu ở đâu? An **quên gạch lại**. Việc dở dang mà đã ghi sổ một nửa.

Hôm sau còn tệ hơn. Kho còn đúng một màn hình. An nghe điện thoại, nhìn sổ: "Còn một." Cùng lúc Dũng bán tại quầy, cũng nhìn sổ: "Còn một." Cả hai cùng bán. Hai khách, một màn hình.

An đặt ra hai luật:

1. **Ghi nháp trước.** Mọi thay đổi của một đơn ghi ra giấy nháp. Đủ hết thì chép vào sổ một lần. Thiếu thứ gì thì **xé cả tờ nháp**.
2. **Cầm sổ là của mình.** Ai đang tính món nào thì giữ trang sổ của món đó. Người kia phải đợi.

![Bên trái là tờ nháp được chép hết vào sổ hoặc bị xé bỏ, bên phải là hai người cùng muốn cầm trang sổ của món hàng cuối cùng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-13-story.png)

Luật 1 là **transaction**. Luật 2 là **khóa** (lock).

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Transaction** (giao dịch) | Nhóm thao tác hoặc thành công hết, hoặc coi như chưa từng xảy ra | Tờ nháp của một đơn |
| **Commit** | Chốt, ghi vĩnh viễn | Chép nháp vào sổ |
| **Rollback** | Hủy hết những gì đã làm trong transaction | Xé tờ nháp |
| **Cascade** | Lưu hay xóa cha thì làm luôn với con | Cất cả tập hồ sơ, không cất từng tờ |
| **Race condition** | Kết quả sai vì hai việc chen vào nhau | Hai người cùng bán cái cuối cùng |
| **Lock** (khóa) | Giữ một dòng, ai muốn sửa phải đợi | Cầm trang sổ trên tay |
| **Deadlock** | Hai bên giữ thứ của nhau và đợi nhau mãi | Người cầm trang 1 đợi trang 4, người cầm trang 4 đợi trang 1 |

### Project đang ở đâu?

| | |
| :--- | :--- |
| **Trước bài này** | Khách chỉ xem được và tính thử tiền |
| **Sau bài này** | Đặt hàng thật, kho trừ đúng, hủy được, đổi trạng thái được |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4 | Đặt được hàng, hiểu transaction |
| **Lần hai** | 5, 6 | Chặn được bán quá số lượng, hủy đơn đúng cách |
| **Khi ôn phỏng vấn** | 4, 5, 8 | Trả lời câu hỏi về `@Transactional`, rollback, khóa |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành).

---

## 1. Thiết kế

### 1.1. Hai bảng

```mermaid
erDiagram
    orders ||--|{ order_items : "gồm"
    products ||--o{ order_items : "được mua trong"
    orders {
        bigint id PK
        varchar customer_name
        varchar phone
        varchar address
        varchar shipping_method
        varchar status
        bigint subtotal
        bigint shipping_fee
        bigint total
        datetime created_at
    }
    order_items {
        bigint id PK
        bigint order_id FK
        bigint product_id FK
        varchar product_name
        bigint unit_price
        int quantity
    }
```

Tài khoản người dùng chưa có, bài 16 sẽ thêm. Tên bảng là `orders` có chữ `s`, vì `order` là từ khóa của SQL (`ORDER BY`).

### 1.2. Vì sao ghi lại giá và tên lúc mua?

`order_items` đã có `product_id`, cần giá thì sang `products` mà xem. Sao phải chép lại?

Vì **giá sẽ đổi**. Tháng trước Bình mua bàn phím giá 890.000. Tháng này An tăng lên 990.000. Nếu hóa đơn cũ đọc giá từ bảng `products`, hóa đơn của Bình tự dưng đổi thành 990.000, và doanh thu tháng trước cũng đổi theo.

Đơn hàng là **bản ghi về một chuyện đã xảy ra**, và quá khứ thì không được đổi. Nên ta chụp lại mọi thứ tại thời điểm mua: tên, giá, phí giao, tổng tiền.

### 1.3. Đời sống của một đơn

```mermaid
stateDiagram-v2
    [*] --> PENDING: khách đặt
    PENDING --> CONFIRMED: quán xác nhận
    CONFIRMED --> SHIPPING: giao cho người chuyển hàng
    SHIPPING --> COMPLETED: khách nhận
    PENDING --> CANCELLED: hủy
    CONFIRMED --> CANCELLED: hủy
    COMPLETED --> [*]
    CANCELLED --> [*]
```

Hàng đã lên xe (`SHIPPING`) thì không hủy được nữa. Vẽ hình này **trước khi viết code** giúp bạn thấy hết mọi đường đi, kể cả những đường bị cấm.

---

## 2. Thực hành: bảng và entity

### 2.1. Bước 1: migration

**Tạo file** `src/main/resources/db/migration/V3__create_orders.sql`:

```sql
CREATE TABLE orders (
    id              BIGINT       NOT NULL AUTO_INCREMENT PRIMARY KEY,
    customer_name   VARCHAR(100) NOT NULL,
    phone           VARCHAR(20)  NOT NULL,
    address         VARCHAR(300) NOT NULL,
    shipping_method VARCHAR(20)  NOT NULL,
    status          VARCHAR(20)  NOT NULL,
    subtotal        BIGINT       NOT NULL,
    shipping_fee    BIGINT       NOT NULL,
    total           BIGINT       NOT NULL,
    created_at      DATETIME     NOT NULL
);

CREATE TABLE order_items (
    id           BIGINT       NOT NULL AUTO_INCREMENT PRIMARY KEY,
    order_id     BIGINT       NOT NULL,
    product_id   BIGINT       NOT NULL,
    product_name VARCHAR(200) NOT NULL,
    unit_price   BIGINT       NOT NULL,
    quantity     INT          NOT NULL,
    CONSTRAINT fk_order_items_order   FOREIGN KEY (order_id)   REFERENCES orders (id),
    CONSTRAINT fk_order_items_product FOREIGN KEY (product_id) REFERENCES products (id),
    CONSTRAINT uk_order_items UNIQUE (order_id, product_id),
    CONSTRAINT ck_order_items_quantity CHECK (quantity > 0)
);
```

### 2.2. Bước 2: trạng thái

Tạo package `order`. Luật chuyển trạng thái nằm ngay trong enum, đúng theo hình ở mục 1.3:

**Tạo file** `src/main/java/com/example/shop/order/OrderStatus.java`:

```java
package com.example.shop.order;

public enum OrderStatus {

    PENDING,        // chờ xác nhận
    CONFIRMED,      // đã xác nhận
    SHIPPING,       // đang giao
    COMPLETED,      // đã nhận hàng
    CANCELLED;      // đã hủy

    public boolean canChangeTo(OrderStatus next) {
        return switch (this) {
            case PENDING -> next == CONFIRMED || next == CANCELLED;
            case CONFIRMED -> next == SHIPPING || next == CANCELLED;
            case SHIPPING -> next == COMPLETED;
            case COMPLETED, CANCELLED -> false;
        };
    }
}
```

### 2.3. Bước 3: `ConflictException`

"Yêu cầu của bạn đúng, nhưng tình trạng hiện tại không cho phép" là mã **409 Conflict**. Hết hàng, đơn đã giao, đều thuộc loại này:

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

Thêm handler vào `ApiExceptionHandler`, ngay trước lưới cuối cùng:

```java
    @ExceptionHandler(ConflictException.class)
    ProblemDetail conflict(ConflictException ex) {
        return problem(HttpStatus.CONFLICT, "Không thực hiện được lúc này", ex.getMessage());
    }
```

### 2.4. Bước 4: sản phẩm biết giữ kho của mình

Trong `Product`, thêm hai phương thức:

```java
    public void takeStock(int quantity) {
        if (quantity > stock) {
            throw new ConflictException(stock == 0
                    ? name + " đã hết hàng"
                    : name + " chỉ còn " + stock + " cái");
        }
        stock -= quantity;
    }

    public void returnStock(int quantity) {
        stock += quantity;
    }
```

Cần import thêm: `com.example.shop.common.ConflictException`.

Vì sao luật này nằm trong entity chứ không ở service? Vì nó chỉ cần đúng dữ liệu của chính sản phẩm. Đặt ở đây thì **không ai** trừ kho mà quên kiểm tra được.

### 2.5. Bước 5: `Order` và `OrderItem`

**Tạo file** `src/main/java/com/example/shop/order/OrderItem.java`:

```java
package com.example.shop.order;

import com.example.shop.product.Product;
import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.Table;

@Entity
@Table(name = "order_items")
public class OrderItem {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "order_id")
    private Order order;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "product_id")
    private Product product;

    private String productName;                                 // chụp lại lúc mua

    private long unitPrice;                                     // chụp lại lúc mua

    private int quantity;

    protected OrderItem() {
    }

    OrderItem(Order order, Product product, int quantity) {     // không public: chỉ Order được tạo
        this.order = order;
        this.product = product;
        this.productName = product.getName();
        this.unitPrice = product.getPrice();
        this.quantity = quantity;
    }

    public long amount() {
        return unitPrice * quantity;
    }

    public Product getProduct() {
        return product;
    }

    public String getProductName() {
        return productName;
    }

    public long getUnitPrice() {
        return unitPrice;
    }

    public int getQuantity() {
        return quantity;
    }
}
```

**Tạo file** `src/main/java/com/example/shop/order/Order.java`:

```java
package com.example.shop.order;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

import com.example.shop.common.ConflictException;
import com.example.shop.product.Product;
import jakarta.persistence.CascadeType;
import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.OneToMany;
import jakarta.persistence.Table;
import org.hibernate.annotations.JdbcTypeCode;
import org.hibernate.type.SqlTypes;

@Entity
@Table(name = "orders")
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String customerName;
    private String phone;
    private String address;
    private String shippingMethod;

    @Enumerated(EnumType.STRING)                                // (1) lưu chữ PENDING, không lưu số 0
    @JdbcTypeCode(SqlTypes.VARCHAR)                             //     vào cột VARCHAR
    private OrderStatus status = OrderStatus.PENDING;

    private long subtotal;
    private long shippingFee;
    private long total;
    private LocalDateTime createdAt;

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL)   // (2)
    private List<OrderItem> items = new ArrayList<>();

    protected Order() {
    }

    public Order(String customerName, String phone, String address, LocalDateTime createdAt) {
        this.customerName = customerName;
        this.phone = phone;
        this.address = address;
        this.createdAt = createdAt;
    }

    public void addItem(Product product, int quantity) {        // (3) cha tự nối hai phía và tự cộng tiền
        OrderItem item = new OrderItem(this, product, quantity);
        items.add(item);
        subtotal += item.amount();
        total = subtotal + shippingFee;
    }

    public void shipBy(String method, long fee) {
        this.shippingMethod = method;
        this.shippingFee = fee;
        this.total = subtotal + fee;
    }

    public void changeStatus(OrderStatus next) {                // (4) đường nào không có trong hình thì cấm
        if (!status.canChangeTo(next)) {
            throw new ConflictException("Đơn đang ở trạng thái " + status + ", không chuyển sang " + next + " được");
        }
        this.status = next;
    }

    public Long getId() {
        return id;
    }

    public String getCustomerName() {
        return customerName;
    }

    public String getPhone() {
        return phone;
    }

    public String getAddress() {
        return address;
    }

    public String getShippingMethod() {
        return shippingMethod;
    }

    public OrderStatus getStatus() {
        return status;
    }

    public long getSubtotal() {
        return subtotal;
    }

    public long getShippingFee() {
        return shippingFee;
    }

    public long getTotal() {
        return total;
    }

    public LocalDateTime getCreatedAt() {
        return createdAt;
    }

    public List<OrderItem> getItems() {
        return items;
    }
}
```

| Số | Giải thích |
| :---: | :--- |
| 1 | Mặc định JPA lưu enum bằng **số thứ tự**. Sau này ai chèn thêm một trạng thái vào giữa là mọi đơn cũ đổi nghĩa. Luôn dùng `STRING`. Dòng `@JdbcTypeCode` báo cho Hibernate biết cột của ta là `VARCHAR`, không phải kiểu `ENUM` riêng của MySQL |
| 2 | `mappedBy`: khóa ngoại do `OrderItem.order` giữ. `cascade = ALL`: lưu đơn thì **lưu luôn các dòng**, khỏi cần `OrderItemRepository` |
| 3 | Quan hệ hai chiều phải gán **cả hai phía**. Gom vào một phương thức thì không ai quên |
| 4 | Không có `setStatus`. Muốn đổi trạng thái chỉ có một cửa, và cửa đó có luật |

Ở bài 11 ta không cho `Category` giữ danh sách sản phẩm, sao ở đây lại có `List<OrderItem>`? Vì một đơn chỉ có vài dòng, và **dòng hàng không có ý nghĩa gì khi đứng một mình**.

### 2.6. Bước 6: DTO, repository

**Tạo file** `src/main/java/com/example/shop/order/PlaceOrderRequest.java`:

```java
package com.example.shop.order;

import java.util.List;

import com.example.shop.checkout.CheckoutRequest.Item;
import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotEmpty;
import jakarta.validation.constraints.Pattern;
import jakarta.validation.constraints.Size;

public record PlaceOrderRequest(

        @NotEmpty(message = "Giỏ hàng đang trống")
        List<@Valid Item> items,

        @NotBlank(message = "Phải chọn cách giao hàng")
        String shippingMethod,

        @NotBlank(message = "Phải có tên người nhận") @Size(max = 100)
        String customerName,

        @NotBlank(message = "Phải có số điện thoại")
        @Pattern(regexp = "0\\d{9}", message = "Số điện thoại gồm 10 chữ số, bắt đầu bằng 0")
        String phone,

        @NotBlank(message = "Phải có địa chỉ") @Size(max = 300)
        String address) {
}
```

**Tạo file** `src/main/java/com/example/shop/order/OrderResponse.java`:

```java
package com.example.shop.order;

import java.time.LocalDateTime;
import java.util.List;

public record OrderResponse(Long id, OrderStatus status, String customerName, String phone, String address,
                            List<Line> items, String shippingMethod, long subtotal, long shippingFee, long total,
                            LocalDateTime createdAt) {

    public record Line(Long productId, String name, long unitPrice, int quantity, long amount) {
    }

    public static OrderResponse from(Order order) {
        List<Line> lines = order.getItems().stream()
                .map(i -> new Line(i.getProduct().getId(), i.getProductName(), i.getUnitPrice(),
                        i.getQuantity(), i.amount()))
                .toList();
        return new OrderResponse(order.getId(), order.getStatus(), order.getCustomerName(), order.getPhone(),
                order.getAddress(), lines, order.getShippingMethod(), order.getSubtotal(), order.getShippingFee(),
                order.getTotal(), order.getCreatedAt());
    }
}
```

`i.getProduct().getId()` không sinh thêm câu SQL nào: proxy biết sẵn mã (bài 11, mục 4).

**Tạo file** `src/main/java/com/example/shop/order/OrderRepository.java`:

```java
package com.example.shop.order;

import org.springframework.data.jpa.repository.JpaRepository;

public interface OrderRepository extends JpaRepository<Order, Long> {
}
```

---

## 3. Đặt hàng, phiên bản sai

### 3.1. Viết theo suy nghĩ tự nhiên

Với từng món: lấy ra, trừ kho, lưu. Xong thì ghi đơn.

**Tạo file** `src/main/java/com/example/shop/order/OrderService.java`:

```java
package com.example.shop.order;

import java.time.Clock;
import java.time.LocalDateTime;
import java.time.temporal.ChronoUnit;

import com.example.shop.checkout.CheckoutRequest.Item;
import com.example.shop.common.NotFoundException;
import com.example.shop.product.Product;
import com.example.shop.product.ProductRepository;
import com.example.shop.shipping.ShippingService;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

@Service
public class OrderService {

    private static final Logger log = LoggerFactory.getLogger(OrderService.class);

    private final OrderRepository orders;
    private final ProductRepository products;
    private final ShippingService shipping;
    private final Clock clock;

    public OrderService(OrderRepository orders, ProductRepository products, ShippingService shipping, Clock clock) {
        this.orders = orders;
        this.products = products;
        this.shipping = shipping;
        this.clock = clock;
    }

    public OrderResponse place(PlaceOrderRequest request) {
        Order order = new Order(request.customerName(), request.phone(), request.address(),
                LocalDateTime.now(clock).truncatedTo(ChronoUnit.SECONDS));
        for (Item item : request.items()) {
            Product product = products.findById(item.productId())
                    .orElseThrow(() -> new NotFoundException("sản phẩm", item.productId()));
            product.takeStock(item.quantity());                 // không đủ hàng thì ném ConflictException
            products.save(product);
            order.addItem(product, item.quantity());
        }
        order.shipBy(request.shippingMethod(), shipping.fee(request.shippingMethod(), order.getSubtotal()));
        orders.save(order);
        log.info("Đơn {}: {} món, {} đồng", order.getId(), order.getItems().size(), order.getTotal());
        return OrderResponse.from(order);
    }
}
```

**Tạo file** `src/main/java/com/example/shop/order/OrderController.java`:

```java
package com.example.shop.order;

import java.net.URI;

import jakarta.validation.Valid;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/orders")
public class OrderController {

    private final OrderService service;

    public OrderController(OrderService service) {
        this.service = service;
    }

    @PostMapping
    public ResponseEntity<OrderResponse> place(@Valid @RequestBody PlaceOrderRequest request) {
        OrderResponse order = service.place(request);
        return ResponseEntity.created(URI.create("/api/orders/" + order.id())).body(order);
    }
}
```

```http
POST http://localhost:8080/api/orders
Content-Type: application/json

{
  "items": [ { "productId": 2, "quantity": 2 } ],
  "shippingMethod": "standard",
  "customerName": "Bình", "phone": "0901234567", "address": "12 Lê Lợi, Quận 1"
}
```

**Trả về `201 Created`:**

```json
{
  "id": 1,
  "status": "PENDING",
  "customerName": "Bình",
  "phone": "0901234567",
  "address": "12 Lê Lợi, Quận 1",
  "items": [{"productId": 2, "name": "Chuột không dây", "unitPrice": 250000, "quantity": 2, "amount": 500000}],
  "shippingMethod": "standard",
  "subtotal": 500000,
  "shippingFee": 0,
  "total": 500000,
  "createdAt": "2026-12-28T02:02:53"
}
```

Đẹp. Chạy đúng. Rất nhiều người dừng ở đây và đưa lên máy chủ.

### 3.2. Đơn hỏng giữa chừng

Kho lúc này:

```sql
SELECT id, name, stock FROM products;
```

**Kết quả:**

```text
+----+---------------------+-------+
| id | name                | stock |
+----+---------------------+-------+
|  1 | Bàn phím cơ         |    12 |
|  2 | Chuột không dây     |    38 |
|  3 | Tai nghe chụp tai   |     0 |
|  4 | Màn hình 24 inch    |     5 |
+----+---------------------+-------+
```

Bình đặt **một bàn phím** (còn 12) và **một tai nghe** (hết hàng):

```http
POST http://localhost:8080/api/orders
Content-Type: application/json

{
  "items": [ { "productId": 1, "quantity": 1 }, { "productId": 3, "quantity": 1 } ],
  "shippingMethod": "standard",
  "customerName": "Bình", "phone": "0901234567", "address": "12 Lê Lợi, Quận 1"
}
```

**Trả về `409 Conflict`:**

```json
{"detail": "Tai nghe chụp tai đã hết hàng", "status": 409, "title": "Không thực hiện được lúc này"}
```

Khách nhận câu trả lời đúng. Đơn không được tạo. Nhưng nhìn lại kho:

```sql
SELECT id, name, stock FROM products WHERE id = 1;
SELECT COUNT(*) AS orders FROM orders;
```

**Kết quả:**

```text
+----+----------------+-------+
| id | name           | stock |
+----+----------------+-------+
|  1 | Bàn phím cơ    |    11 |
+----+----------------+-------+
+--------+
| orders |
+--------+
|      1 |
+--------+
```

**Bàn phím mất một cái**, mà không có đơn nào giữ nó. Đúng tai nạn của An. Mỗi lần có khách đặt hụt là kho hao đi một ít, và không ai biết vì sao.

---

## 4. Transaction: được hết hoặc không gì cả

### 4.1. Ý tưởng

![Dòng thời gian của một transaction: BEGIN, trừ kho món 1, trừ kho món 2, ghi đơn, rồi rẽ hai nhánh COMMIT hoặc ROLLBACK](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-13-transaction.png)

Trong MySQL, bạn viết `START TRANSACTION`, làm nhiều câu, rồi `COMMIT` để chốt hoặc `ROLLBACK` để hủy hết. Bốn tính chất của nó gọi là **ACID** ([bài ACID](../../database/sql/09-acid.md)).

Ở mục 3, mỗi lần `save` là **một transaction riêng**, tự mở tự chốt. Bàn phím chốt xong rồi mới tới tai nghe. Ta cần **một** transaction bao trùm cả phương thức. Thêm đúng một dòng:

Trong `OrderService.java`, thay:

```java
    public OrderResponse place(PlaceOrderRequest request) {
```

thành:

```java
    @Transactional
    public OrderResponse place(PlaceOrderRequest request) {
```

Cần import thêm: `org.springframework.transaction.annotation.Transactional`.

Trả lại cái bàn phím bị mất, rồi chạy lại:

```sql
UPDATE products SET stock = 12 WHERE id = 1;
```

```sql
SELECT id, name, stock FROM products WHERE id = 1;
```

**Kết quả:**

```text
+----+----------------+-------+
| id | name           | stock |
+----+----------------+-------+
|  1 | Bàn phím cơ    |    12 |
+----+----------------+-------+
```

Vẫn 12. Kho nguyên vẹn.

### 4.2. Chuyện gì xảy ra phía sau?

Ở lần chạy trên, ta bật thêm log của bộ quản lý transaction (tham số `--logging.level.org.springframework.orm.jpa.JpaTransactionManager=debug`). Nó kể lại:

```text
DEBUG o.s.orm.jpa.JpaTransactionManager : Creating new transaction with name [com.example.shop.order.OrderService.place]: PROPAGATION_REQUIRED,ISOLATION_DEFAULT
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.category_id,c1_0.id,c1_0.name,p1_0.name,p1_0.price,p1_0.stock from products p1_0 join categories c1_0 on c1_0.id=p1_0.category_id where p1_0.id=...
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.category_id,c1_0.id,c1_0.name,p1_0.name,p1_0.price,p1_0.stock from products p1_0 join categories c1_0 on c1_0.id=p1_0.category_id where p1_0.id=...
DEBUG o.s.orm.jpa.JpaTransactionManager : Initiating transaction rollback
DEBUG o.s.orm.jpa.JpaTransactionManager : Rolling back JPA transaction on EntityManager [SessionImpl(1039919780<open>)]
```

Không có câu `update` nào cả. Hibernate còn đang giữ thay đổi trên khay, chưa kịp gửi đi thì đã rollback.

Còn một đơn thành công:

```text
DEBUG o.s.orm.jpa.JpaTransactionManager : Creating new transaction with name [com.example.shop.order.OrderService.place]: PROPAGATION_REQUIRED,ISOLATION_DEFAULT
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.category_id,c1_0.id,c1_0.name,p1_0.name,p1_0.price,p1_0.stock from products p1_0 join categories c1_0 on c1_0.id=p1_0.catego...
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.category_id,c1_0.id,c1_0.name,p1_0.name,p1_0.price,p1_0.stock from products p1_0 join categories c1_0 on c1_0.id=p1_0.catego...
DEBUG org.hibernate.SQL : insert into orders (address,created_at,customer_name,phone,shipping_fee,shipping_method,status,subtotal,total) values (?,?,?,?,?,?,?,?,?)
DEBUG org.hibernate.SQL : insert into order_items (order_id,product_id,product_name,quantity,unit_price) values (?,?,?,?,?)
DEBUG org.hibernate.SQL : insert into order_items (order_id,product_id,product_name,quantity,unit_price) values (?,?,?,?,?)
INFO  com.example.shop.order.OrderService : Đơn 2: 2 món, 1140000 đồng
DEBUG o.s.orm.jpa.JpaTransactionManager : Initiating transaction commit
DEBUG o.s.orm.jpa.JpaTransactionManager : Committing JPA transaction on EntityManager [SessionImpl(1102638596<open>)]
DEBUG org.hibernate.SQL : update products set category_id=?,name=?,price=?,stock=? where id=?
DEBUG org.hibernate.SQL : update products set category_id=?,name=?,price=?,stock=? where id=?
```

Đọc theo thứ tự: mở transaction, đọc hai sản phẩm, ghi đơn, ghi hai dòng hàng, **cuối cùng** mới gửi hai câu `update` trừ kho, rồi commit. Spring không sửa code của bạn. Nó đặt một **người đóng thế** trước `OrderService`:

```mermaid
sequenceDiagram
    participant C as OrderController
    participant P as Người đóng thế
    participant S as OrderService thật
    participant D as MySQL
    C->>P: place(request)
    P->>D: mở transaction
    P->>S: place(request)
    alt chạy xong
        S-->>P: kết quả
        P->>D: gửi thay đổi, COMMIT
        P-->>C: kết quả
    else ném RuntimeException
        S-->>P: exception
        P->>D: ROLLBACK
        P-->>C: ném tiếp exception
    end
```

Bài 15 mở nắp người đóng thế này ra xem. Hiện tại chỉ cần nhớ: **transaction chỉ có khi lời gọi đi qua người đóng thế.** Gọi `this.place(...)` từ trong chính class thì không qua ai cả.

### 4.3. Khi nào rollback, khi nào không?

| Phương thức kết thúc bằng | Mặc định |
| :--- | :--- |
| Trả về bình thường | **Commit** |
| `RuntimeException` hoặc `Error` | **Rollback** |
| Checked exception (`IOException`, `Exception`...) | **Vẫn commit!** |
| Exception bị `try catch` nuốt mất bên trong | **Vẫn commit** |

Dòng thứ ba làm nhiều người mất tiền thật. Cách phòng:

1. Exception của mình luôn kế thừa `RuntimeException`. Ta làm vậy từ đầu.
2. Buộc phải ném checked exception thì ghi `@Transactional(rollbackFor = Exception.class)`.

### 4.4. Đặt `@Transactional` ở đâu?

Ở **service**, vì mỗi phương thức service là một việc trọn vẹn của cửa hàng. Không đặt ở repository (quá nhỏ, mỗi câu một transaction), không đặt ở controller (quá rộng, gồm cả lúc đổi JSON).

Đọc dữ liệu thì `@Transactional(readOnly = true)`: cả phương thức chung một kết nối và một cái khay, và Hibernate khỏi so thay đổi.

> [!WARNING]
> Đừng gọi API bên ngoài (cổng thanh toán, gửi thư) **bên trong** transaction. Họ chậm ba giây thì bạn giữ kết nối và giữ khóa suốt ba giây. Bài 17 chỉ cách để việc đó ra sau khi commit.

> Đào sâu: [Transaction chuyên sâu](../data/08-transactions-in-depth.md), gồm propagation, isolation và những bẫy hay gặp.

---

## 5. Mười người, năm cái màn hình

### 5.1. Dựng giờ cao điểm

Transaction đã có. Giờ cho mười khách **cùng lúc** mua màn hình, kho chỉ có 5. Viết một class giả làm mười khách, chỉ chạy khi bật thêm profile `rush`:

**Tạo file** `src/main/java/com/example/shop/lab/RushHour.java`:

```java
package com.example.shop.lab;

import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

import com.example.shop.checkout.CheckoutRequest.Item;
import com.example.shop.order.OrderService;
import com.example.shop.order.PlaceOrderRequest;
import com.example.shop.product.ProductService;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.context.annotation.Profile;
import org.springframework.stereotype.Component;

@Component
@Profile("rush")                                                // chỉ chạy khi bật thêm profile rush
public class RushHour implements ApplicationRunner {

    private static final Logger log = LoggerFactory.getLogger("RUSH");
    private final OrderService orders;
    private final ProductService products;

    public RushHour(OrderService orders, ProductService products) {
        this.orders = orders;
        this.products = products;
    }

    @Override
    public void run(ApplicationArguments args) throws Exception {
        log.info("Trước: còn {} màn hình", products.getById(4).stock());
        Map<String, Integer> results = new TreeMap<>();
        CountDownLatch gate = new CountDownLatch(1);
        try (ExecutorService pool = Executors.newFixedThreadPool(10)) {
            for (int i = 1; i <= 10; i++) {
                PlaceOrderRequest request = new PlaceOrderRequest(List.of(new Item(4L, 1)), "standard",
                        "Khách " + i, "0900000000", "Tại quầy");
                pool.submit(() -> {
                    gate.await();                               // tất cả đứng đợi ở vạch xuất phát
                    String result;
                    try {
                        orders.place(request);
                        result = "mua được";
                    } catch (Exception e) {
                        result = e.getClass().getSimpleName();
                    }
                    synchronized (results) {
                        results.merge(result, 1, Integer::sum);
                    }
                    return null;
                });
            }
            gate.countDown();                                   // chạy!
        }
        log.info("Kết quả: {}", results);
        log.info("Sau: còn {} màn hình", products.getById(4).stock());
    }
}
```

### 5.2. Thử phiên bản chưa có transaction

Tạm bỏ dòng `@Transactional` trên `place`, rồi chạy với hai profile `dev,rush`:

```text
INFO  RUSH : Trước: còn 5 màn hình
INFO  RUSH : Kết quả: {mua được=10}
INFO  RUSH : Sau: còn 4 màn hình
```

**Mười người đều mua được, kho chỉ có năm.** Vậy mà sổ vẫn ghi còn hàng! Ai cũng đọc thấy "còn 5", ai cũng tự tính "5 trừ 1 bằng 4", rồi ai cũng ghi số 4 vào sổ, đè lên nhau. Lỗi này tên là **lost update**, một dạng của [race condition](../../system-design/01-race-condition.md).

### 5.3. Thử phiên bản có transaction

Trả lại dòng `@Transactional`, đặt kho về như cũ (`UPDATE products SET stock = 5 WHERE id = 4;`), chạy lại:

```text
INFO  RUSH : Trước: còn 5 màn hình
INFO  RUSH : Kết quả: {CannotAcquireLockException=9, mua được=1}
INFO  RUSH : Sau: còn 4 màn hình
```

Không bán lố nữa, nhưng nhìn kỹ: **chỉ một người mua được, chín người nhận lỗi**, trong khi kho còn bốn cái. Vì sao?

1. Mỗi transaction ghi một dòng `order_items` trỏ tới màn hình. Để chắc chắn màn hình không bị xóa giữa chừng, MySQL giữ một **khóa chung** trên dòng sản phẩm đó. Khóa chung thì nhiều người cùng giữ được.
2. Rồi ai cũng muốn `update` dòng đó, việc này cần **khóa riêng**, phải chờ mọi người khác buông khóa chung.
3. Mười người cùng giữ, cùng chờ nhau. Đó là **deadlock**. MySQL phát hiện ra và hủy bớt transaction cho tới khi có người đi tiếp được. Spring dịch lỗi đó thành `CannotAcquireLockException`.

Transaction bảo đảm **mỗi** đơn trọn vẹn. Nó không tự sắp hàng cho **nhiều** đơn tranh nhau. Đó là việc của khóa.

### 5.4. Khóa ngay từ lúc đọc

Cách chữa: ai muốn mua thì giữ **khóa riêng ngay khi đọc**. Người sau phải đợi ở câu đọc, tới lượt thì đọc được số mới nhất. Trong SQL là `SELECT ... FOR UPDATE`. Trong Spring Data là `@Lock`:

Thêm vào cuối interface `ProductRepository`, trước dấu `}` cuối cùng:

```java
    @Lock(LockModeType.PESSIMISTIC_WRITE)                       // SELECT ... FOR UPDATE
    @Query("select p from Product p where p.id in :ids order by p.id")
    List<Product> findAllForUpdate(@Param("ids") Collection<Long> ids);
```

Cần import thêm: `jakarta.persistence.LockModeType`, `java.util.Collection`, `org.springframework.data.jpa.repository.Lock`, `org.springframework.data.jpa.repository.Query`, `org.springframework.data.repository.query.Param`.

**Vì sao `order by p.id`?** Đơn thứ nhất mua món 1 và 4, đơn thứ hai mua món 4 và 1. Nếu mỗi bên khóa theo thứ tự riêng thì bên này giữ 1 đợi 4, bên kia giữ 4 đợi 1. Mọi người cùng khóa **theo một thứ tự** thì không bao giờ có vòng chờ.

Viết lại `place`:

Trong `OrderService.java`, thay:

```java
        for (Item item : request.items()) {
            Product product = products.findById(item.productId())
                    .orElseThrow(() -> new NotFoundException("sản phẩm", item.productId()));
            product.takeStock(item.quantity());                 // không đủ hàng thì ném ConflictException
            products.save(product);
            order.addItem(product, item.quantity());
        }
```

thành:

```java
        Map<Long, Integer> wanted = new TreeMap<>();            // cùng một món ghi hai dòng thì gộp lại
        for (Item item : request.items()) {
            wanted.merge(item.productId(), item.quantity(), Integer::sum);
        }
        for (Product product : lockProducts(wanted.keySet())) {
            int quantity = wanted.get(product.getId());
            product.takeStock(quantity);                        // đang giữ khóa nên con số này đáng tin
            order.addItem(product, quantity);
        }
```

Cần import thêm: `java.util.List`, `java.util.Map`, `java.util.Set`, `java.util.TreeMap`.

Thêm vào cuối class `OrderService`, trước dấu `}` cuối cùng:

```java
    private List<Product> lockProducts(Set<Long> ids) {
        List<Product> found = products.findAllForUpdate(ids);
        if (found.size() < ids.size()) {
            List<Long> foundIds = found.stream().map(Product::getId).toList();
            Long missing = ids.stream().filter(id -> !foundIds.contains(id)).findFirst().orElseThrow();
            throw new NotFoundException("sản phẩm", missing);
        }
        return found;
    }
```

Bỏ luôn `products.save(product)`: trong transaction, dirty checking tự lo. Đặt kho về 5, cho giờ cao điểm chạy lại:

```text
INFO  RUSH : Trước: còn 5 màn hình
INFO  RUSH : Kết quả: {ConflictException=5, mua được=5}
INFO  RUSH : Sau: còn 0 màn hình
```

```text
DEBUG org.hibernate.SQL : select p1_0.id,p1_0.category_id,p1_0.name,p1_0.price,p1_0.stock from products p1_0 where p1_0.id in (?) order by p1_0.id for update of p1_0
...
```

**Năm người mua được, năm người được báo hết hàng, kho về 0.** Không ai nhận lỗi lạ. Xong việc thì xóa class `RushHour`.

![Mười người xếp hàng trước một dòng dữ liệu, từng người một cầm khóa, đọc số tồn, trừ rồi trả khóa](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-13-lock.png)

### 5.5. Ba cách chặn, chọn cách nào?

| Cách | Ý tưởng | Hợp khi |
| :--- | :--- | :--- |
| **Khóa bi quan** (đang dùng) | Khóa trước rồi mới làm | Tranh nhau nhiều, cần đọc rồi tính nhiều thứ |
| **Câu `UPDATE` có điều kiện** | `set stock = stock - 1 where id = ? and stock >= 1` | Chỉ cộng trừ một con số, cần nhanh nhất |
| **Khóa lạc quan** `@Version` | Không khóa. Lúc ghi mà thấy ai đã sửa thì báo lỗi, làm lại | Hiếm khi đụng nhau, ví dụ hai người cùng sửa một bài viết |

Thêm một lớp nữa ta đã có từ đầu: `CHECK (stock >= 0)` trong bảng. Dù code có sai thế nào, kho cũng không thể âm.

> Đào sâu: [Auditing và khóa](../data/07-auditing-and-locking.md), [Race condition](../../system-design/01-race-condition.md).

---

## 6. Thực hành: xem, hủy, đổi trạng thái

### 6.1. Repository

**Sửa file** `src/main/java/com/example/shop/order/OrderRepository.java`, nội dung đầy đủ:

```java
package com.example.shop.order;

import java.util.List;
import java.util.Optional;

import jakarta.persistence.LockModeType;
import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

public interface OrderRepository extends JpaRepository<Order, Long> {

    List<Order> findAllByOrderByIdDesc();                       // đơn mới nhất đứng trước

    @EntityGraph(attributePaths = "items")
    Optional<Order> findWithItemsById(Long id);

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select o from Order o where o.id = :id")
    Optional<Order> findByIdForUpdate(@Param("id") Long id);
}
```

Danh sách đơn chỉ cần vài thông tin chính, không cần từng dòng hàng. Dùng một DTO riêng, gọn hơn và khỏi lo N+1:

**Tạo file** `src/main/java/com/example/shop/order/OrderSummary.java`:

```java
package com.example.shop.order;

import java.time.LocalDateTime;

/** Một dòng trong danh sách đơn. Muốn xem kỹ thì gọi /api/orders/{id}. */
public record OrderSummary(Long id, OrderStatus status, String customerName, long total, LocalDateTime createdAt) {

    public static OrderSummary from(Order order) {
        return new OrderSummary(order.getId(), order.getStatus(), order.getCustomerName(), order.getTotal(),
                order.getCreatedAt());
    }
}
```

### 6.2. Service

Thêm vào `OrderService.java`, ngay trước `private List<Product> lockProducts`:

```java
    @Transactional(readOnly = true)
    public List<OrderSummary> getAll() {
        return orders.findAllByOrderByIdDesc().stream().map(OrderSummary::from).toList();
    }

    @Transactional(readOnly = true)
    public OrderResponse getById(long id) {
        return OrderResponse.from(orders.findWithItemsById(id).orElseThrow(() -> new NotFoundException("đơn hàng", id)));
    }

    @Transactional
    public OrderResponse changeStatus(long id, OrderStatus next) {
        Order order = orders.findByIdForUpdate(id).orElseThrow(() -> new NotFoundException("đơn hàng", id));
        order.changeStatus(next);                               // sai đường thì ném ConflictException
        if (next == OrderStatus.CANCELLED) {
            returnStock(order);
        }
        log.info("Đơn {} chuyển sang {}", id, next);
        return OrderResponse.from(order);
    }

    private void returnStock(Order order) {
        Map<Long, Integer> bought = order.getItems().stream()
                .collect(Collectors.toMap(i -> i.getProduct().getId(), OrderItem::getQuantity));
        for (Product product : lockProducts(bought.keySet())) {
            product.returnStock(bought.get(product.getId()));
        }
    }
```

Cần import thêm: `java.util.stream.Collectors`.

**Vì sao hủy đơn cũng phải khóa đơn?** Khách bấm Hủy hai lần thật nhanh. Không khóa thì cả hai cùng đọc thấy `PENDING`, cùng được phép hủy, và **hàng được trả về kho hai lần**. Có khóa thì người thứ hai đợi, rồi đọc thấy `CANCELLED`, và bị từ chối.

### 6.3. Controller

Thêm vào cuối class `OrderController`, trước dấu `}` cuối cùng:

```java
    @GetMapping
    public List<OrderSummary> getAll() {
        return service.getAll();
    }

    @GetMapping("/{id}")
    public OrderResponse getOne(@PathVariable long id) {
        return service.getById(id);
    }

    @PostMapping("/{id}/cancel")
    public OrderResponse cancel(@PathVariable long id) {
        return service.changeStatus(id, OrderStatus.CANCELLED);
    }

    record StatusRequest(@NotNull(message = "Thiếu trạng thái") OrderStatus status) {
    }

    @PatchMapping("/{id}/status")
    public OrderResponse changeStatus(@PathVariable long id, @Valid @RequestBody StatusRequest request) {
        return service.changeStatus(id, request.status());
    }
```

Cần import thêm: `java.util.List`, `jakarta.validation.constraints.NotNull`, `org.springframework.web.bind.annotation.GetMapping`, `org.springframework.web.bind.annotation.PatchMapping`, `org.springframework.web.bind.annotation.PathVariable`.

### 6.4. Chạy thử

```http
GET http://localhost:8080/api/orders
```

**Trả về `200 OK`:**

```json
[
  {"id": 2, "status": "PENDING", "customerName": "Chi", "total": 1140000, "createdAt": "2026-12-28T02:03:02"},
  {"id": 1, "status": "PENDING", "customerName": "Bình", "total": 500000, "createdAt": "2026-12-28T02:02:53"}
]
```

Quán xác nhận đơn số 2:

Chi đổi ý, hủy đơn. Xem kho trước và sau:

```sql
SELECT id, name, stock FROM products WHERE id IN (1, 2);
```

**Kết quả:**

```text
+----+---------------------+-------+
| id | name                | stock |
+----+---------------------+-------+
|  1 | Bàn phím cơ         |    11 |
|  2 | Chuột không dây     |    37 |
+----+---------------------+-------+
```

```http
POST http://localhost:8080/api/orders/2/cancel
```

**Trả về `200 OK`:**

```json
{
  "id": 2,
  "status": "CANCELLED",
  "customerName": "Chi",
  "phone": "0912345678",
  "address": "5 Hai Bà Trưng, Quận 3",
  "items": [
    {"productId": 1, "name": "Bàn phím cơ", "unitPrice": 890000, "quantity": 1, "amount": 890000},
    {"productId": 2, "name": "Chuột không dây", "unitPrice": 250000, "quantity": 1, "amount": 250000}
  ],
  "shippingMethod": "standard",
  "subtotal": 1140000,
  "shippingFee": 0,
  "total": 1140000,
  "createdAt": "2026-12-28T02:03:02"
}
```

**Kết quả:**

```text
+----+---------------------+-------+
| id | name                | stock |
+----+---------------------+-------+
|  1 | Bàn phím cơ         |    12 |
|  2 | Chuột không dây     |    38 |
+----+---------------------+-------+
```

Hàng đã về kho. Bấm hủy lần nữa:

```http
POST http://localhost:8080/api/orders/2/cancel
```

**Trả về `409 Conflict`:**

```json
{
  "detail": "Đơn đang ở trạng thái CANCELLED, không chuyển sang CANCELLED được",
  "status": 409,
  "title": "Không thực hiện được lúc này"
}
```

Đi tắt từ `PENDING` sang `COMPLETED` cũng không được:

```http
PATCH http://localhost:8080/api/orders/1/status
Content-Type: application/json

{ "status": "COMPLETED" }
```

**Trả về `409 Conflict`:**

```json
{
  "detail": "Đơn đang ở trạng thái PENDING, không chuyển sang COMPLETED được",
  "status": 409,
  "title": "Không thực hiện được lúc này"
}
```

### 6.5. Xóa một món đã từng bán

Gọi `DELETE /api/products/1` lúc này nhận mã **500**. Khóa ngoại của `order_items` không cho xóa một sản phẩm mà hóa đơn cũ đang trỏ tới, và nó đúng.

An thật ra không muốn **xóa**, An muốn **ngừng bán**. Thêm một cột:

**Tạo file** `src/main/resources/db/migration/V4__add_product_active.sql`:

```sql
ALTER TABLE products ADD COLUMN active BOOLEAN NOT NULL DEFAULT TRUE;
```

Thêm vào `Product.java`, ngay sau dòng `private int stock;`:

```java
    private boolean active = true;                              // false: ngừng bán
```

Thêm vào `Product.java`, ngay trước `public Long getId()`:

```java
    public void stopSelling() {
        active = false;
    }
```

Repository chỉ trả về món đang bán:

**Sửa file** `src/main/java/com/example/shop/product/ProductRepository.java`, nội dung đầy đủ:

```java
package com.example.shop.product;

import java.util.Collection;
import java.util.List;
import java.util.Optional;

import jakarta.persistence.LockModeType;
import org.springframework.data.jpa.repository.EntityGraph;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

public interface ProductRepository extends JpaRepository<Product, Long> {

    @EntityGraph(attributePaths = "category")
    List<Product> findByActiveTrueOrderById();

    @EntityGraph(attributePaths = "category")
    Optional<Product> findByIdAndActiveTrue(Long id);

    @EntityGraph(attributePaths = "category")
    List<Product> findByActiveTrueAndNameContainingIgnoreCaseOrderByName(String keyword);

    @Lock(LockModeType.PESSIMISTIC_WRITE)                       // SELECT ... FOR UPDATE
    @Query("select p from Product p where p.id in :ids order by p.id")
    List<Product> findAllForUpdate(@Param("ids") Collection<Long> ids);
}
```

`ProductService` gọi tên mới, và `delete` không xóa nữa:

Trong `ProductService.java`, thay:

```java
        return repository.findAll().stream().map(ProductResponse::from).toList();
```

thành:

```java
        return repository.findByActiveTrueOrderById().stream().map(ProductResponse::from).toList();
```

Trong `ProductService.java`, thay:

```java
        return repository.findByNameContainingIgnoreCaseOrderByName(keyword).stream()
```

thành:

```java
        return repository.findByActiveTrueAndNameContainingIgnoreCaseOrderByName(keyword).stream()
```

Trong `ProductService.java`, thay:

```java
        repository.delete(find(id));
        log.info("Xóa sản phẩm {}", id);
```

thành:

```java
        find(id).stopSelling();                                 // không xóa dòng: hóa đơn cũ còn trỏ tới
        log.info("Ngừng bán sản phẩm {}", id);
```

Trong `ProductService.java`, thay:

```java
        return repository.findById(id).orElseThrow(() -> new NotFoundException("sản phẩm", id));
```

thành:

```java
        return repository.findByIdAndActiveTrue(id).orElseThrow(() -> new NotFoundException("sản phẩm", id));
```

Còn đơn hàng? Món đã ngừng bán mà vẫn nằm trong giỏ của ai đó thì phải từ chối. Trong `Product.takeStock`, thêm lên đầu:

Trong `Product.java`, thay:

```java
    public void takeStock(int quantity) {
```

thành:

```java
    public void takeStock(int quantity) {
        if (!active) {
            throw new ConflictException(name + " đã ngừng bán");
        }
```

```http
DELETE http://localhost:8080/api/products/2
```

**Trả về `204 No Content`**, thân rỗng.

```http
GET http://localhost:8080/api/products/2
```

**Trả về `404 Not Found`:**

```json
{"detail": "Không tìm thấy sản phẩm số 2", "status": 404, "title": "Không tìm thấy"}
```

Hóa đơn cũ của Bình vẫn còn nguyên, đủ tên và giá lúc mua:

```http
GET http://localhost:8080/api/orders/1
```

**Trả về `200 OK`:**

```json
{
  "id": 1,
  "status": "PENDING",
  "customerName": "Bình",
  "phone": "0901234567",
  "address": "12 Lê Lợi, Quận 1",
  "items": [{"productId": 2, "name": "Chuột không dây", "unitPrice": 250000, "quantity": 2, "amount": 500000}],
  "shippingMethod": "standard",
  "subtotal": 500000,
  "shippingFee": 0,
  "total": 500000,
  "createdAt": "2026-12-28T02:02:53"
}
```

Với khách, API vẫn đúng như đã hứa: `DELETE` rồi thì `GET` là 404. Bên trong lưu ra sao là việc của mình. Cách này gọi là **xóa mềm** (soft delete). Mở bán lại con chuột để dùng cho các bài sau:

```sql
UPDATE products SET active = TRUE WHERE id = 2;
```

---

## 7. Nhìn lại và lưu

```text
src/main/
├── java/com/example/shop/
│   ├── category/
│   │   ├── Category.java
│   │   ├── CategoryController.java
│   │   ├── CategoryRepository.java
│   │   └── CategoryResponse.java
│   ├── checkout/
│   │   ├── CheckoutController.java
│   │   ├── CheckoutPreview.java
│   │   ├── CheckoutRequest.java
│   │   └── CheckoutService.java
│   ├── common/
│   │   ├── ApiExceptionHandler.java    # sửa
│   │   ├── ConflictException.java      # mới
│   │   ├── InvalidRequestException.java
│   │   ├── NotFoundException.java
│   │   ├── SampleData.java
│   │   ├── ShopProperties.java
│   │   ├── StartupReport.java
│   │   └── TimeConfig.java
│   ├── info/
│   │   └── InfoController.java
│   ├── order/
│   │   ├── Order.java                  # mới
│   │   ├── OrderController.java        # mới
│   │   ├── OrderItem.java              # mới
│   │   ├── OrderRepository.java        # mới
│   │   ├── OrderResponse.java          # mới
│   │   ├── OrderService.java           # mới
│   │   ├── OrderStatus.java            # mới
│   │   ├── OrderSummary.java           # mới
│   │   └── PlaceOrderRequest.java      # mới
│   ├── product/
│   │   ├── Product.java                # sửa
│   │   ├── ProductController.java
│   │   ├── ProductRepository.java      # sửa
│   │   ├── ProductRequest.java
│   │   ├── ProductResponse.java
│   │   └── ProductService.java         # sửa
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
    │   ├── V1__create_products.sql
    │   ├── V2__create_categories.sql
    │   ├── V3__create_orders.sql       # mới
    │   └── V4__add_product_active.sql  # mới
    ├── application-dev.yml
    ├── application-prod.yml
    └── application.yml
```

Đường đi của một cú bấm Đặt hàng, từ đầu tới cuối:

| Bước | Ai | Việc |
| :---: | :--- | :--- |
| 1 | `@Valid` | Giỏ có hàng không, số điện thoại đúng dạng không |
| 2 | Người đóng thế | Mở transaction |
| 3 | `OrderService` | Gộp món trùng, khóa sản phẩm theo thứ tự mã |
| 4 | `Product.takeStock` | Đủ hàng thì trừ, thiếu thì ném `ConflictException` |
| 5 | `Order.addItem` | Chụp lại tên và giá, cộng tiền |
| 6 | `ShippingService` | Tính phí giao |
| 7 | Hibernate | Gửi `insert` và `update` |
| 8 | Người đóng thế | Commit, hoặc rollback nếu có exception |
| 9 | `ApiExceptionHandler` | Đổi exception thành 404, 409 |

```bash
git add .
git commit -m "Bài 13: đặt hàng, transaction, khóa, hủy đơn"
```

---

## 8. Đoán kết quả

### 8.1. Bắt exception bên trong

```java
@Transactional
public void place(...) {
    try {
        product.takeStock(5);              // ném ConflictException
        order.addItem(product, 5);
    } catch (ConflictException e) {
        log.warn("Bỏ qua món này");
    }
    orders.save(order);
}
```

Transaction commit hay rollback?

<details>
<summary><b>Xem đáp án</b></summary>

**Commit.** Người đóng thế chỉ nhìn thấy phương thức kết thúc bình thường, nó không biết bên trong đã có exception. Nếu bạn thật sự muốn "bỏ qua món hết hàng" thì đúng ý. Còn nếu viết vậy chỉ để khỏi thấy lỗi thì bạn vừa bán một đơn thiếu hàng.

</details>

### 8.2. Checked exception

```java
@Transactional
public void changePrice(long id) throws IOException {
    products.findById(id).orElseThrow().update(...giá mới...);
    throw new IOException("Máy in tem giá hết giấy");
}
```

Giá trong database đổi hay không?

<details>
<summary><b>Xem đáp án</b></summary>

```text
INFO  LAB : Giá trước: 890000
INFO  LAB : Ném ra: java.io.IOException: Máy in tem giá hết giấy
INFO  LAB : Giá sau: 1000000
```

**Có đổi.** `IOException` là checked exception, mặc định Spring vẫn commit. Muốn rollback thì `@Transactional(rollbackFor = Exception.class)`, hoặc tốt hơn là bọc nó vào một `RuntimeException`.

</details>

### 8.3. Số đơn bị nhảy

Đơn mới nhất là số 2. Một khách đặt hụt ở bước cuối (sau khi đã `insert into orders`), transaction rollback. Đơn thành công kế tiếp mang số mấy?

<details>
<summary><b>Xem đáp án</b></summary>

**Số 4.** Số 3 đã được phát cho đơn hỏng, và MySQL **không thu lại số** khi rollback. Mã tự tăng chỉ hứa là không trùng, không hứa là liền nhau. Vì vậy đừng đếm đơn bằng cách nhìn mã lớn nhất, và đừng dùng nó làm số hóa đơn phải liên tục theo luật.

</details>

---

## 9. Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Kho bị trừ mà không có đơn | Thiếu `@Transactional` | Đặt trên phương thức service |
| Có `@Transactional` mà không rollback | Checked exception, hoặc `try catch` nuốt mất | Mục 4.3 |
| Có `@Transactional` mà không có transaction | Gọi `this.method()`, hoặc phương thức `private` | Gọi từ bean khác, xem bài 15 |
| `CannotAcquireLockException: Deadlock found` | Khóa không theo thứ tự, hoặc đọc không khóa rồi mới ghi | Mục 5.4 |
| `wrong column type ... expecting [enum` | Hibernate mặc định dùng kiểu `ENUM` của MySQL | `@JdbcTypeCode(SqlTypes.VARCHAR)` |
| `order_id cannot be null` khi lưu đơn | Chỉ thêm vào danh sách mà quên gán phía con | Gom vào `addItem` |
| `object references an unsaved transient instance` | Thiếu `cascade` | `cascade = CascadeType.ALL` cho quan hệ cha con |
| Enum trong database là 0, 1, 2 | Quên `EnumType.STRING` | Thêm `@Enumerated(EnumType.STRING)` |
| Gửi `"status": "XYZ"` nhận 400 | Không có giá trị đó trong enum | Đúng rồi, bài 12 đã lo |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - Đơn hàng là **quá khứ**: chụp lại tên, giá, phí giao tại lúc mua.
> - `@OneToMany(mappedBy, cascade = ALL)` cho quan hệ cha con thật sự. Gán cả hai phía trong một phương thức.
> - **Transaction:** thành công hết hoặc coi như chưa có gì. `@Transactional` đặt ở **service**.
> - Mặc định chỉ rollback với `RuntimeException` và `Error`. **Checked exception vẫn commit.**
> - Transaction **không** tự chống tranh nhau. Đọc rồi ghi dựa trên cái vừa đọc thì phải khóa.
> - `@Lock(PESSIMISTIC_WRITE)` là `SELECT ... FOR UPDATE`. Luôn khóa theo **một thứ tự** để tránh deadlock.
> - Trạng thái có luật chuyển, viết trong enum. Không có `setStatus` tự do.
> - Dữ liệu đã có hóa đơn trỏ tới thì **ngừng bán**, không xóa.

**Trả lời phỏng vấn trong 30 giây:** *"Đặt hàng phải nằm trong một transaction ở tầng service: trừ kho, tạo order và order items cùng thành công hoặc cùng rollback. @Transactional hoạt động nhờ proxy, mặc định chỉ rollback với unchecked exception. Để không bán quá tồn kho, em đọc sản phẩm bằng SELECT FOR UPDATE qua @Lock(PESSIMISTIC_WRITE), sắp theo id để tránh deadlock, rồi mới kiểm tra và trừ. Một cách khác là UPDATE có điều kiện stock >= quantity, hoặc optimistic locking với @Version khi ít tranh chấp. Giá và tên sản phẩm được snapshot vào order_items vì giá sẽ thay đổi về sau."*

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước rồi mới mở gợi ý. Cách của bạn khác lời giải mà chạy đúng thì vẫn đúng.

### 11.1. Dễ: Lọc đơn theo trạng thái

`GET /api/orders?status=PENDING` chỉ trả đơn đang chờ. Không gửi `status` thì trả tất cả.

<details>
<summary><b>Gợi ý</b></summary>

`@RequestParam(required = false) OrderStatus status`. Spring tự đổi chữ thành enum. Thử gửi `status=ABC` xem nhận mã gì.

</details>

<details>
<summary><b>Lời giải</b></summary>

Thêm vào cuối interface `OrderRepository`, trước dấu `}` cuối cùng:

```java
    List<Order> findByStatusOrderByIdDesc(OrderStatus status);
```

Trong `OrderService.java`, thay:

```java
    public List<OrderSummary> getAll() {
        return orders.findAllByOrderByIdDesc().stream().map(OrderSummary::from).toList();
```

thành:

```java
    public List<OrderSummary> getAll(OrderStatus status) {
        List<Order> found = status == null
                ? orders.findAllByOrderByIdDesc()
                : orders.findByStatusOrderByIdDesc(status);
        return found.stream().map(OrderSummary::from).toList();
```

Trong `OrderController.java`, thay:

```java
    public List<OrderSummary> getAll() {
        return service.getAll();
```

thành:

```java
    public List<OrderSummary> getAll(@RequestParam(required = false) OrderStatus status) {
        return service.getAll(status);
```

Cần import thêm: `org.springframework.web.bind.annotation.RequestParam`.

```http
GET http://localhost:8080/api/orders?status=PENDING
```

**Trả về `200 OK`:**

```json
[{"id": 1, "status": "PENDING", "customerName": "Bình", "total": 500000, "createdAt": "2026-12-28T02:02:53"}]
```

```http
GET http://localhost:8080/api/orders?status=ABC
```

**Trả về `400 Bad Request`:**

```json
{"detail": "Failed to convert 'status' with value: 'ABC'", "status": 400, "title": "Bad Request"}
```

</details>

### 11.2. Vừa: Đổi địa chỉ giao

Khách gọi điện đổi địa chỉ. Viết `PATCH /api/orders/{id}/address`. Chỉ cho đổi khi hàng **chưa lên xe**, ngược lại trả 409.

<details>
<summary><b>Gợi ý</b></summary>

Luật nằm ở đâu? Trong `Order`, vì chỉ cần nhìn trạng thái của chính nó. Có cần khóa đơn không? Nghĩ xem chuyện gì xảy ra nếu quán bấm "đang giao" đúng lúc khách bấm đổi địa chỉ.

</details>

<details>
<summary><b>Lời giải</b></summary>

Thêm vào `Order.java`, ngay trước `public Long getId()`:

```java
    public void changeAddress(String address) {
        if (status != OrderStatus.PENDING && status != OrderStatus.CONFIRMED) {
            throw new ConflictException("Đơn đang ở trạng thái " + status + ", không đổi địa chỉ được nữa");
        }
        this.address = address;
    }
```

Thêm vào `OrderService.java`, ngay trước `private List<Product> lockProducts`:

```java
    @Transactional
    public OrderResponse changeAddress(long id, String address) {
        Order order = orders.findByIdForUpdate(id).orElseThrow(() -> new NotFoundException("đơn hàng", id));
        order.changeAddress(address);
        return OrderResponse.from(order);
    }
```

Thêm vào cuối class `OrderController`, trước dấu `}` cuối cùng:

```java
    record AddressRequest(@NotBlank(message = "Phải có địa chỉ") @Size(max = 300) String address) {
    }

    @PatchMapping("/{id}/address")
    public OrderResponse changeAddress(@PathVariable long id, @Valid @RequestBody AddressRequest request) {
        return service.changeAddress(id, request.address());
    }
```

Cần import thêm: `jakarta.validation.constraints.NotBlank`, `jakarta.validation.constraints.Size`.

```http
PATCH http://localhost:8080/api/orders/2/address
Content-Type: application/json

{ "address": "99 Nguyễn Huệ, Quận 1" }
```

**Trả về `409 Conflict`:**

```json
{
  "detail": "Đơn đang ở trạng thái CANCELLED, không đổi địa chỉ được nữa",
  "status": 409,
  "title": "Không thực hiện được lúc này"
}
```

Đơn 1 (đang chờ) đổi được, đơn 2 (đã hủy) thì không. Khóa đơn là cần: không có nó thì địa chỉ có thể đổi **sau khi** nhãn giao hàng đã in.

</details>

### 11.3. Khó: Trừ kho bằng một câu `UPDATE`

Thay khóa bi quan bằng cách thứ hai ở mục 5.5: một câu `UPDATE` có điều kiện. Chạy lại `RushHour` để kiểm chứng.

<details>
<summary><b>Gợi ý</b></summary>

`@Modifying @Query("update Product p set p.stock = p.stock - :q where p.id = :id and p.stock >= :q") int takeStock(...)`. Câu lệnh trả về số dòng bị sửa: 0 nghĩa là không đủ hàng. Vì sao phải làm việc này **trước** khi ghi `order_items`?

</details>

<details>
<summary><b>Lời giải</b></summary>

Thêm vào cuối interface `ProductRepository`, trước dấu `}` cuối cùng:

```java
    @Modifying
    @Query("update Product p set p.stock = p.stock - :quantity "
            + "where p.id = :id and p.active = true and p.stock >= :quantity")
    int takeStock(@Param("id") Long id, @Param("quantity") int quantity);
```

Cần import thêm: `org.springframework.data.jpa.repository.Modifying`.

Trong `OrderService.java`, thay:

```java
        for (Product product : lockProducts(wanted.keySet())) {
            int quantity = wanted.get(product.getId());
            product.takeStock(quantity);                        // đang giữ khóa nên con số này đáng tin
            order.addItem(product, quantity);
        }
```

thành:

```java
        wanted.forEach((id, quantity) -> {                      // TreeMap: luôn đi theo thứ tự mã
            Product product = products.findByIdAndActiveTrue(id)
                    .orElseThrow(() -> new NotFoundException("sản phẩm", id));
            if (products.takeStock(id, quantity) == 0) {        // 0 dòng bị sửa: không đủ hàng
                throw new ConflictException(product.getName() + " không đủ hàng");
            }
            order.addItem(product, quantity);
        });
```

Cần import thêm: `com.example.shop.common.ConflictException`.

```text
INFO  RUSH : Trước: còn 5 màn hình
INFO  RUSH : Kết quả: {ConflictException=5, mua được=5}
INFO  RUSH : Sau: còn 0 màn hình
```

Database tự đọc và trừ trong **một** thao tác, không có khe hở nào cho người khác chen vào. Câu `UPDATE` chạy trước nên transaction giữ khóa riêng ngay từ đầu, khi ghi `order_items` không còn ai giữ khóa chung để mà chờ nhau.

Cái giá: entity `product` trên khay vẫn giữ số tồn **cũ**, vì câu lệnh đi thẳng xuống database. Ở đây ta chỉ dùng tên và giá nên không sao.

</details>

---

## 12. Câu hỏi ôn tập

### Thiết kế đơn hàng

<details>
<summary><b>Câu 1:</b> Vì sao <code>order_items</code> phải lưu <code>unit_price</code> khi <code>products</code> đã có giá?</summary>

Giá sản phẩm sẽ thay đổi, còn hóa đơn phải giữ đúng giá tại thời điểm mua.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao bảng tên là <code>orders</code> chứ không phải <code>order</code>?</summary>

Vì `ORDER` là từ khóa của SQL.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao lưu enum bằng <code>EnumType.STRING</code>?</summary>

Lưu bằng số thứ tự thì chỉ cần chèn hay đổi chỗ một giá trị là dữ liệu cũ đổi nghĩa.

</details>

<details>
<summary><b>Câu 4:</b> <code>cascade = CascadeType.ALL</code> trên danh sách dòng hàng làm gì?</summary>

Lưu hay xóa đơn hàng thì làm luôn với các dòng hàng của nó.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao cần phương thức <code>addItem</code> thay vì gọi <code>getItems().add(...)</code>?</summary>

Quan hệ hai chiều phải gán cả hai phía, và tổng tiền phải được cộng theo. Gom một chỗ thì không quên.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao không viết <code>setStatus</code> công khai cho <code>Order</code>?</summary>

Để mọi lần đổi trạng thái đều phải đi qua luật chuyển trạng thái.

</details>

<details>
<summary><b>Câu 7:</b> Xóa mềm là gì?</summary>

Đánh dấu ngừng dùng thay vì xóa dòng, để dữ liệu cũ đang trỏ tới nó vẫn còn nguyên.

</details>

<details>
<summary><b>Câu 8:</b> Khi nào nên trả 409 thay vì 400?</summary>

Khi yêu cầu đúng hình dạng nhưng tình trạng hiện tại không cho phép, như hết hàng hoặc đơn đã giao.

</details>

### Transaction

<details>
<summary><b>Câu 9:</b> Transaction là gì?</summary>

Một nhóm thao tác hoặc thành công hết, hoặc coi như chưa từng xảy ra.

</details>

<details>
<summary><b>Câu 10:</b> Commit và rollback khác nhau thế nào?</summary>

Commit ghi vĩnh viễn mọi thay đổi, rollback hủy hết những gì đã làm trong transaction.

</details>

<details>
<summary><b>Câu 11:</b> Không có <code>@Transactional</code>, hai lần gọi <code>save</code> nằm trong mấy transaction?</summary>

Hai transaction riêng, lần đầu có thể thành công trong khi lần sau thất bại.

</details>

<details>
<summary><b>Câu 12:</b> Nên đặt <code>@Transactional</code> ở lớp nào?</summary>

Ở service, vì mỗi phương thức service là một việc trọn vẹn.

</details>

<details>
<summary><b>Câu 13:</b> <code>@Transactional</code> hoạt động nhờ đâu?</summary>

Nhờ một proxy đứng trước bean: mở transaction, gọi phương thức thật, rồi commit hoặc rollback.

</details>

<details>
<summary><b>Câu 14:</b> Mặc định loại exception nào làm transaction rollback?</summary>

`RuntimeException` và `Error`.

</details>

<details>
<summary><b>Câu 15:</b> Ném <code>IOException</code> ra khỏi phương thức <code>@Transactional</code> thì sao?</summary>

Mặc định vẫn commit, vì đó là checked exception. Muốn rollback phải khai báo `rollbackFor`.

</details>

<details>
<summary><b>Câu 16:</b> Bắt exception bên trong phương thức rồi chạy tiếp thì commit hay rollback?</summary>

Commit, vì proxy chỉ thấy phương thức kết thúc bình thường.

</details>

<details>
<summary><b>Câu 17:</b> <code>@Transactional(readOnly = true)</code> có ích gì?</summary>

Cả phương thức dùng chung một kết nối và persistence context, Hibernate bỏ qua việc so thay đổi.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao không nên gọi API bên ngoài trong transaction?</summary>

Vì phải giữ kết nối và khóa trong suốt lúc chờ, khiến người khác bị nghẽn.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao mã đơn hàng có thể bị nhảy số?</summary>

Số tự tăng đã cấp cho transaction bị rollback không được thu lại.

</details>

### Tranh nhau

<details>
<summary><b>Câu 20:</b> Lost update là gì?</summary>

Hai bên cùng đọc một giá trị, cùng tính rồi cùng ghi, người ghi sau đè mất kết quả của người ghi trước.

</details>

<details>
<summary><b>Câu 21:</b> Chỉ có <code>@Transactional</code> thì có chống được bán quá tồn kho một cách êm đẹp không?</summary>

Không. Nó không tự sắp hàng cho các transaction tranh nhau, có thể gây mất cập nhật hoặc deadlock.

</details>

<details>
<summary><b>Câu 22:</b> <code>@Lock(LockModeType.PESSIMISTIC_WRITE)</code> sinh ra câu SQL gì?</summary>

`SELECT ... FOR UPDATE`, giữ khóa riêng trên các dòng đọc được cho tới khi transaction kết thúc.

</details>

<details>
<summary><b>Câu 23:</b> Deadlock là gì?</summary>

Hai transaction giữ thứ mà bên kia cần và chờ nhau mãi. MySQL phát hiện và hủy một bên.

</details>

<details>
<summary><b>Câu 24:</b> Làm sao để tránh deadlock khi khóa nhiều sản phẩm?</summary>

Luôn khóa theo cùng một thứ tự, ví dụ theo mã tăng dần.

</details>

<details>
<summary><b>Câu 25:</b> Khóa bi quan khác khóa lạc quan thế nào?</summary>

Bi quan khóa trước rồi mới làm, lạc quan không khóa mà kiểm tra phiên bản lúc ghi, bị đụng thì làm lại.

</details>

<details>
<summary><b>Câu 26:</b> Câu <code>UPDATE ... WHERE stock &gt;= :q</code> chống bán quá số lượng nhờ đâu?</summary>

Database kiểm tra và trừ trong một thao tác duy nhất, trả về 0 dòng nếu không đủ.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao hủy đơn cũng cần khóa đơn đó?</summary>

Để bấm hủy hai lần cùng lúc không làm hàng được trả về kho hai lần.

</details>

<details>
<summary><b>Câu 28:</b> <code>CHECK (stock &gt;= 0)</code> có vai trò gì khi code đã kiểm tra rồi?</summary>

Là lớp cuối cùng, bảo đảm kho không bao giờ âm dù code có lỗi.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao gộp các dòng trùng sản phẩm trong giỏ trước khi trừ kho?</summary>

Để kiểm tra tồn kho trên tổng số lượng, và mỗi sản phẩm chỉ có một dòng trong đơn.

</details>

<details>
<summary><b>Câu 30:</b> Khóa được giữ tới lúc nào?</summary>

Tới khi transaction commit hoặc rollback, nên transaction càng ngắn càng tốt.

</details>

---

| [« Bài 12: Kiểm tra dữ liệu và xử lý lỗi](./12-validation-and-error-handling.md) | [Về đầu trang](#bài-13-đơn-hàng-và-transaction-orders-and-transactions) | [Bài 14: Tìm kiếm và báo cáo »](./14-searching-and-reporting.md) |
| :--- | :---: | ---: |
