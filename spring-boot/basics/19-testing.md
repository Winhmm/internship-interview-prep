# Bài 19: Kiểm thử (Testing)

> **Spring Boot · Căn bản · Bài 19/20**
>
> Mỗi lần sửa code, bạn mở Postman, đăng nhập, đặt hàng, xem kho, hủy, xem kho lại. Năm phút, và lần nào cũng quên thử một chỗ. Bài này giao việc đó cho máy: gõ một lệnh, vài chục trường hợp được kiểm tra trong chưa tới một phút, kể cả cảnh mười người giành nhau năm cái màn hình. Từ hôm nay bạn sửa code mà không còn sợ.

**Sau bài này bạn sẽ nắm được:**

- [x] Viết unit test không cần Spring, chạy trong vài mili giây
- [x] Dùng Mockito để thay những thứ xung quanh
- [x] Kiểm thử riêng lớp web, riêng lớp database
- [x] Viết integration test chạy cả ứng dụng với MySQL thật
- [x] Biết loại nào nên viết nhiều, loại nào ít, và thứ gì không đáng kiểm thử

**Bản đồ bài học:**

```mermaid
mindmap
  root((Kiểm thử))
    Không có Spring
      Entity
      Chính sách phí
      Service với Mockito
    Một lát Spring
      WebMvcTest
      DataJpaTest
    Cả ứng dụng
      SpringBootTest
      Người tranh nhau
    Viết cho tốt
      Chuẩn bị, làm, kiểm tra
      Trường hợp biên
      Phá thử xem có đỏ
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Viết xong một test xanh, hãy **cố tình làm hỏng code** xem nó có đỏ không. Test không bao giờ đỏ là test vô dụng.
> 2. Chạy bằng nút tam giác xanh cạnh tên phương thức trong IntelliJ. Bấm phím tắt để chạy lại mỗi vài phút.
> 3. Khi dạy, xóa một dòng `@Lock` trước mặt lớp rồi chạy test. Cảnh nó đỏ lên thuyết phục hơn mọi lời giảng.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 13: Đơn hàng](./13-orders-and-transactions.md), [Bài 16: Bảo mật](./16-security-and-jwt.md).
>
> **Về kết quả trong bài:** mọi lệnh và mọi kết quả đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, MySQL 8. Riêng các test được chạy bằng bộ chạy của JUnit 6, in lại gọn cho dễ đọc. Trên máy bạn, IntelliJ hiện cây xanh đỏ, còn `./mvnw test` in ra dòng tổng kết `Tests run: ..., Failures: ...`.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, project đang ở đâu](#trước-khi-bắt-đầu)**

1. [Chuẩn bị](#1-chuẩn-bị)
2. [Unit test: không có Spring nào ở đây](#2-unit-test-không-có-spring-nào-ở-đây)
3. [Mockito: khi xung quanh có người khác](#3-mockito-khi-xung-quanh-có-người-khác)
4. [Lát web: @WebMvcTest](#4-lát-web-webmvctest)
5. [Lát database: @DataJpaTest](#5-lát-database-datajpatest)
6. [Cả ứng dụng: @SpringBootTest](#6-cả-ứng-dụng-springboottest)
7. [Chạy tất cả, và viết bao nhiêu là đủ?](#7-chạy-tất-cả-và-viết-bao-nhiêu-là-đủ)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Trước giờ mở cửa, An tự tay thử mọi thứ: bật máy tính tiền, thử tủ lạnh, đi một vòng. Tới tháng thứ ba thì An lười, và đó đúng là hôm máy tính tiền tính sai cả buổi.

An lập một **danh sách kiểm tra**, và thuê ba người:

- **Người thứ nhất** thử từng món đồ riêng lẻ trên bàn: cái cân có đúng không, máy tính có cộng đúng không. Một phút xong vài chục món.
- **Người thứ hai** thử từng quầy: quầy tiếp khách có từ chối phiếu thiếu không, kho có tìm đúng kệ không.
- **Người thứ ba** đóng vai khách thật: vào cửa, đăng ký, mua, hủy, đi ra. Chậm, nên chỉ thử vài đường chính.

![Ba người kiểm tra: một người thử nhiều món nhỏ trên bàn, một người thử từng quầy, một người đóng vai khách đi trọn một vòng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-19-story.png)

Người thứ nhất là **unit test**, người thứ hai là **slice test**, người thứ ba là **integration test**. Nhiều người thứ nhất, ít người thứ ba.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Unit test** | Kiểm tra một mẩu code nhỏ, tách khỏi mọi thứ khác | Thử cái cân trên bàn |
| **Integration test** | Kiểm tra nhiều phần chạy cùng nhau | Đóng vai khách đi trọn vòng |
| **Slice test** | Chỉ dựng một lớp của ứng dụng | Thử riêng một quầy |
| **Assertion** | Câu khẳng định: kết quả phải là thế này | Dòng "cân 1 kg phải ra 1 kg" |
| **Mock** | Đồ giả đứng thay phần xung quanh, dặn trả lời gì thì trả lời nấy | Diễn viên đóng vai khách |
| **Regression** | Lỗi cũ quay lại sau khi sửa chỗ khác | Sửa tủ lạnh làm hỏng máy tính tiền |
| **Trường hợp biên** | Giá trị nằm sát ranh giới của luật | Đơn đúng 500.000, và 499.999 |

### Project đang ở đâu?

| | |
| :--- | :--- |
| **Trước bài này** | Mỗi lần sửa phải thử lại bằng tay |
| **Sau bài này** | Một lệnh kiểm tra cả cửa hàng |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Viết được test cho luật bán hàng |
| **Lần hai** | 4, 5, 6 | Kiểm thử web, database, cả ứng dụng |
| **Khi ôn phỏng vấn** | 3, 7, 8 | Trả lời câu hỏi về mock, test slice, kim tự tháp |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành).

---

## 1. Chuẩn bị

### 1.1. Cái test có sẵn đang đỏ

Từ ngày tạo project ở bài 2, Spring Initializr đã cho một file test. Chạy thử nó:

```text
ShopApplicationTests
    HỎNG  contextLoads
          BindValidationException: Binding validation errors on shop
             - Field error in object 'shop' on field 'jwt.secret': rejected value []; codes [Size.shop.jwt.secret,Size.jwt...
             - Field error in object 'shop' on field 'jwt.secret': rejected value []; codes [NotBlank.shop.jwt.secret,NotB...

Tests run: 1, Failures: 0, Errors: 1, Skipped: 0
```

`contextLoads` không có dòng nào bên trong, nhưng nó hỏi một câu quan trọng: *ứng dụng có khởi động nổi không?* Câu trả lời là không, vì thiếu `shop.jwt.secret`. Test không chạy với profile `dev`. Ta cần một profile riêng cho kiểm thử.

### 1.2. Bước 1: database riêng cho test

Test sẽ thêm, xóa, làm lộn xộn dữ liệu. **Không bao giờ** cho nó đụng vào database đang dùng. Mở MySQL bằng `root`:

```sql
DROP DATABASE IF EXISTS shop_test;
CREATE DATABASE shop_test CHARACTER SET utf8mb4;
GRANT ALL PRIVILEGES ON shop_test.* TO 'shop_app'@'localhost';
```

Không phải tạo bảng: Flyway tự chạy từ `V1` tới `V7` trên database trống này. Vậy là mỗi lần chạy test, các file migration cũng được kiểm tra luôn.

### 1.3. Bước 2: cấu hình cho test

Trong `src/test`, tạo thư mục `resources`:

**Tạo file** `src/test/resources/application-test.yml`:

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/shop_test    # database riêng
  test:
    database:
      replace: none               # đừng tự thay bằng database trong bộ nhớ

logging:
  level:
    root: warn
    com.example.shop: warn

shop:
  jwt:
    secret: khoa-danh-rieng-cho-kiem-thu-khong-dung-noi-khac
  upload-dir: target/test-uploads
  cleanup-every: 1h               # đừng để việc hẹn giờ chen vào giữa bài kiểm thử
```

Thư mục `src/test` chỉ dùng khi kiểm thử, không bao giờ có trong bản đưa lên máy chủ.

### 1.4. Bước 3: thư viện

Lúc tạo project đã có `spring-boot-starter-webmvc-test`. Thêm hai cái cho JPA và bảo mật, đều có `scope` là `test`:

Trong `pom.xml`, thêm vào cuối nhóm `dependencies`:

```xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security-oauth2-resource-server-test</artifactId>
            <scope>test</scope>
        </dependency>
```

Chúng mang theo ba thư viện bạn sẽ dùng liên tục:

| Thư viện | Việc |
| :--- | :--- |
| **JUnit** | Tìm và chạy các phương thức có `@Test` |
| **AssertJ** | Viết câu khẳng định: `assertThat(x).isEqualTo(5)` |
| **Mockito** | Tạo đồ giả |

### 1.5. Bước 4: sửa cái test đang đỏ

**Sửa file** `src/test/java/com/example/shop/ShopApplicationTests.java`, nội dung đầy đủ:

```java
package com.example.shop;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.ActiveProfiles;

@SpringBootTest
@ActiveProfiles("test")                                         // dùng application-test.yml
class ShopApplicationTests {

    @Test
    @DisplayName("ứng dụng khởi động được")
    void contextLoads() {
    }
}
```

```text
ShopApplicationTests
    đạt   ứng dụng khởi động được  (567 ms)

Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
```

---

## 2. Unit test: không có Spring nào ở đây

### 2.1. Luật trừ kho

Class test đặt **cùng package** với class được kiểm tra, trong `src/test/java`:

**Tạo file** `src/test/java/com/example/shop/product/ProductTest.java`:

```java
package com.example.shop.product;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

import com.example.shop.category.Category;
import com.example.shop.common.ConflictException;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

class ProductTest {                                             // không cần public, không kế thừa gì

    private final Product keyboard = new Product("Bàn phím cơ", 890_000, 5, new Category("Bàn phím"));

    @Test
    @DisplayName("mua 2 cái thì kho còn 3")
    void takesStock() {
        keyboard.takeStock(2);                                  // làm

        assertThat(keyboard.getStock()).isEqualTo(3);           // kiểm tra
    }

    @Test
    @DisplayName("mua đúng số còn lại thì kho về 0")
    void takesEverything() {
        keyboard.takeStock(5);

        assertThat(keyboard.getStock()).isZero();
    }

    @Test
    @DisplayName("mua quá một cái thì từ chối, kho giữ nguyên")
    void refusesTooMany() {
        assertThatThrownBy(() -> keyboard.takeStock(6))
                .isInstanceOf(ConflictException.class)
                .hasMessage("Bàn phím cơ chỉ còn 5 cái");

        assertThat(keyboard.getStock()).isEqualTo(5);           // từ chối thì không được trừ mất phần nào
    }

    @Test
    @DisplayName("món đã ngừng bán thì không mua được")
    void refusesWhenNotSelling() {
        keyboard.stopSelling();

        assertThatThrownBy(() -> keyboard.takeStock(1)).hasMessageContaining("đã ngừng bán");
    }
}
```

```text
ProductTest
    đạt   món đã ngừng bán thì không mua được  (131 ms)
    đạt   mua quá một cái thì từ chối, kho giữ nguyên  (16 ms)
    đạt   mua 2 cái thì kho còn 3  (0 ms)
    đạt   mua đúng số còn lại thì kho về 0  (0 ms)

Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
```

Phần lớn chỉ mất vài mili giây (cái chạy đầu tiên lâu hơn vì gồm cả thời gian nạp thư viện). Ở bài 13 ta đặt luật trừ kho vào trong `Product`, và đây là phần thưởng: kiểm tra luật đó **không cần gì cả**, chỉ cần `new`.

JUnit tạo **một object `ProductTest` mới cho mỗi phương thức**, nên `keyboard` luôn mới tinh. Test này không làm bẩn test kia.

### 2.2. Ba bước của mọi test

```mermaid
flowchart LR
    A["Chuẩn bị<br/>Arrange"] --> B["Làm một việc<br/>Act"] --> C["Kiểm tra<br/>Assert"]
```

Mỗi test chỉ kiểm tra **một chuyện**, và tên của nó là một câu nói rõ chuyện đó. Khi nó đỏ, đọc tên là biết luật nào vừa bị phá.

### 2.3. Trường hợp biên và test có tham số

Luật: đơn **từ** 500.000 thì miễn phí giao. Lỗi hay gặp nhất là gõ nhầm `>` thành `>=`. Muốn bắt được nó phải thử **ngay tại ranh giới**:

**Tạo file** `src/test/java/com/example/shop/shipping/ShippingPolicyTest.java`:

```java
package com.example.shop.shipping;

import static org.assertj.core.api.Assertions.assertThat;

import java.time.Duration;

import com.example.shop.common.ShopProperties;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

class ShippingPolicyTest {

    private final ShopProperties properties = new ShopProperties("An Shop", null,
            new ShopProperties.Shipping(30_000, 500_000, 60_000), Duration.ofMillis(200),
            new ShopProperties.Jwt("x".repeat(32), Duration.ofHours(1)));

    @ParameterizedTest(name = "đơn {0} đồng thì phí {1}")
    @CsvSource({
            "      0, 30000",
            " 499999, 30000",                                   // ngay dưới ranh giới
            " 500000,     0",                                   // đúng ranh giới
            "9000000,     0"})
    @DisplayName("giao thường, miễn phí từ 500.000")
    void standard(long subtotal, long expected) {
        assertThat(new StandardShippingPolicy(properties).fee(subtotal)).isEqualTo(expected);
    }
}
```

```text
ShippingPolicyTest
    giao thường, miễn phí từ 500.000
        đạt   đơn "0" đồng thì phí "30000"  (99 ms)
        đạt   đơn "499999" đồng thì phí "30000"  (1 ms)
        đạt   đơn "500000" đồng thì phí "0"  (1 ms)
        đạt   đơn "9000000" đồng thì phí "0"  (0 ms)

Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
```

Một phương thức, bốn lần chạy. Và nhờ tiêm qua constructor, `ShopProperties` tạo bằng `new` với giá trị tùy ý, không cần file cấu hình.

---

## 3. Mockito: khi xung quanh có người khác

### 3.1. Vấn đề

`OrderService` cần hai kho dữ liệu, một dịch vụ giao hàng, một đồng hồ, một nơi loan báo. Ta muốn kiểm tra **cách nó tính tiền và quyết định**, không phải kiểm tra MySQL. Những thứ xung quanh thay bằng **đồ giả**:

| Lệnh | Nghĩa |
| :--- | :--- |
| `@Mock ProductRepository products` | Một kho giả, hỏi gì cũng trả lời rỗng |
| `when(products.findAllForUpdate(any())).thenReturn(...)` | Dặn trước: ai hỏi câu này thì đáp thế này |
| `verify(events).publishEvent(...)` | Kiểm tra: nó **có** được gọi với tham số này |
| `verify(orders, never()).save(any())` | Kiểm tra: nó **không** được gọi lần nào |

### 3.2. Viết

**Tạo file** `src/test/java/com/example/shop/order/OrderServiceTest.java`:

```java
package com.example.shop.order;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyCollection;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import java.time.Clock;
import java.time.Instant;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.util.List;
import java.util.Map;

import com.example.shop.category.Category;
import com.example.shop.checkout.CheckoutRequest.Item;
import com.example.shop.common.ConflictException;
import com.example.shop.common.NotFoundException;
import com.example.shop.product.Product;
import com.example.shop.product.ProductRepository;
import com.example.shop.security.Caller;
import com.example.shop.shipping.ShippingPolicy;
import com.example.shop.shipping.ShippingService;
import com.example.shop.user.Role;
import com.example.shop.user.User;
import com.example.shop.user.UserRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.test.util.ReflectionTestUtils;

@ExtendWith(MockitoExtension.class)                             // để @Mock có tác dụng
class OrderServiceTest {

    @Mock OrderRepository orders;
    @Mock ProductRepository products;
    @Mock UserRepository users;
    @Mock ApplicationEventPublisher events;

    private final Caller binh = new Caller(2L, Role.CUSTOMER);
    private final Clock clock = Clock.fixed(Instant.parse("2026-12-31T03:00:00Z"), ZoneId.of("Asia/Ho_Chi_Minh"));
    private OrderService service;

    @BeforeEach                                                 // chạy trước MỖI test
    void setUp() {
        ShippingPolicy flat = new ShippingPolicy() {            // giả bằng tay cũng được, có khi còn gọn hơn
            public String label() { return "thử"; }
            public long fee(long subtotal) { return 30_000; }
        };
        service = new OrderService(orders, products, new ShippingService(Map.of("standard", flat)), clock, users, events);
    }

    @Test
    @DisplayName("tính tiền từ giá trong kho, gộp món trùng, báo tin có đơn")
    void placesOrder() {
        when(users.getReferenceById(2L)).thenReturn(new User("binh@shop.vn", "Bình", "x", Role.CUSTOMER, null));
        when(products.findAllForUpdate(anyCollection())).thenReturn(List.of(product(1, 890_000, 5), product(2, 250_000, 9)));

        OrderResponse order = service.place(binh, request(new Item(1L, 1), new Item(2L, 2), new Item(2L, 1)));

        assertThat(order.subtotal()).isEqualTo(890_000 + 3 * 250_000);
        assertThat(order.total()).isEqualTo(order.subtotal() + 30_000);
        assertThat(order.items()).extracting(OrderResponse.Line::quantity).containsExactly(1, 3);
        assertThat(order.createdAt()).isEqualTo(LocalDateTime.parse("2026-12-31T10:00:00"));
        verify(events).publishEvent(new OrderPlaced(null, "binh@shop.vn", "Bình", order.total()));
    }

    @Test
    @DisplayName("thiếu hàng thì không lưu đơn, không báo tin")
    void refusesWhenOutOfStock() {
        when(products.findAllForUpdate(anyCollection())).thenReturn(List.of(product(1, 890_000, 0)));

        assertThatThrownBy(() -> service.place(binh, request(new Item(1L, 1)))).isInstanceOf(ConflictException.class);

        verify(orders, never()).save(any());
        verify(events, never()).publishEvent(any(Object.class));
    }

    @Test
    @DisplayName("hỏi món không có thật thì nói rõ món số mấy")
    void refusesUnknownProduct() {
        when(products.findAllForUpdate(anyCollection())).thenReturn(List.of(product(1, 890_000, 5)));

        assertThatThrownBy(() -> service.place(binh, request(new Item(1L, 1), new Item(77L, 1))))
                .isInstanceOf(NotFoundException.class).hasMessageContaining("77");
    }

    private static Product product(long id, long price, int stock) {
        Product product = new Product("Món " + id, price, stock, new Category("Thử"));
        ReflectionTestUtils.setField(product, "id", id);        // mã vốn do database cấp, ở đây tự gán
        return product;
    }

    private static PlaceOrderRequest request(Item... items) {
        return new PlaceOrderRequest(List.of(items), "standard", "Bình", "0901234567", "12 Lê Lợi");
    }
}
```

```text
OrderServiceTest
    đạt   hỏi món không có thật thì nói rõ món số mấy  (1822 ms)
    đạt   tính tiền từ giá trong kho, gộp món trùng, báo tin có đơn  (47 ms)
    đạt   thiếu hàng thì không lưu đơn, không báo tin  (11 ms)

Tests run: 3, Failures: 0, Errors: 0, Skipped: 0
```

Hai điều đáng để ý:

- **`Clock.fixed`**: đồng hồ đứng yên ở một thời điểm. Bean `Clock` ở bài 4 ra đời chính là vì giây phút này. Nếu trong code viết `LocalDateTime.now()` thì không cách nào kiểm tra được `createdAt`.
- **Không có `@Transactional` nào chạy ở đây**, vì `service` tạo bằng `new` (bài 15). Test này trả lời "tính có đúng không", không trả lời "có rollback không". Câu sau dành cho mục 6.

> [!WARNING]
> Đừng giả mọi thứ. Test mà phần `when(...)` dài hơn phần kiểm tra thì thường chỉ đang chép lại code một lần nữa: code sai thì test cũng sai theo, vẫn xanh. Ưu tiên đồ thật khi nó rẻ (`Product`, `ShippingService`), chỉ giả những thứ chậm hoặc ở bên ngoài.

---

## 4. Lát web: `@WebMvcTest`

### 4.1. Kiểm tra gì ở lớp web?

Controller hầu như không có logic, nhưng **quanh nó** có rất nhiều thứ dễ sai: đường dẫn, đổi JSON, `@Valid`, mã trạng thái, phân quyền. Unit test không thấy được những thứ này vì chúng do Spring MVC làm.

`@WebMvcTest` chỉ dựng **lớp web**: controller, bộ xử lý lỗi, filter, bảo mật. Không có service, không có database. Service được thay bằng đồ giả qua `@MockitoBean`:

**Tạo file** `src/test/java/com/example/shop/product/ProductControllerTest.java`:

```java
package com.example.shop.product;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.verifyNoInteractions;
import static org.mockito.Mockito.when;
import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.jwt;

import com.example.shop.category.CategoryResponse;
import com.example.shop.common.NotFoundException;
import com.example.shop.common.ShopProperties;
import com.example.shop.security.SecurityConfig;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.context.annotation.Import;
import org.springframework.http.MediaType;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.assertj.MockMvcTester;
import org.springframework.test.web.servlet.request.RequestPostProcessor;

@WebMvcTest(ProductController.class)                            // chỉ dựng lớp web, chỉ controller này
@Import({SecurityConfig.class, ImageStorage.class})             // thêm luật bảo mật thật của mình
@EnableConfigurationProperties(ShopProperties.class)            // lát web không tự nạp class cấu hình
@ActiveProfiles("test")
class ProductControllerTest {

    @Autowired MockMvcTester mvc;                               // gửi request giả, không cần mở cổng 8080
    @MockitoBean ProductService service;                        // bean giả, đặt vào hộp thay bean thật

    private static final String VALID = """
            { "name": "Loa mini", "price": 350000, "stock": 9, "categoryId": 5 }""";

    @Test
    @DisplayName("ai cũng xem được sản phẩm")
    void anyoneCanRead() {
        when(service.getById(1)).thenReturn(new ProductResponse(1L, "Bàn phím", 890_000, 5, true,
                new CategoryResponse(1L, "Bàn phím"), null));

        assertThat(mvc.get().uri("/api/products/1")).hasStatusOk()
                .bodyJson().extractingPath("$.category.name").isEqualTo("Bàn phím");
    }

    @Test
    @DisplayName("sản phẩm không có thì 404, đúng khuôn lỗi")
    void notFound() {
        when(service.getById(99)).thenThrow(new NotFoundException("sản phẩm", 99));

        assertThat(mvc.get().uri("/api/products/99")).hasStatus(404)
                .bodyJson().extractingPath("$.detail").isEqualTo("Không tìm thấy sản phẩm số 99");
    }

    @Test
    @DisplayName("chưa đăng nhập mà thêm sản phẩm thì 401, khách thường thì 403")
    void onlyAdminCanWrite() {
        assertThat(mvc.post().uri("/api/products").contentType(MediaType.APPLICATION_JSON).content(VALID))
                .hasStatus(401);
        assertThat(mvc.post().uri("/api/products").with(as("CUSTOMER"))
                .contentType(MediaType.APPLICATION_JSON).content(VALID)).hasStatus(403);
        verifyNoInteractions(service);                          // cả hai lần, service không hề bị gọi
    }

    @Test
    @DisplayName("quản lý thêm được, nhận 201 và địa chỉ của sản phẩm mới")
    void adminCanWrite() {
        when(service.create(any())).thenReturn(new ProductResponse(19L, "Loa mini", 350_000, 9, true,
                new CategoryResponse(5L, "Phụ kiện"), null));

        assertThat(mvc.post().uri("/api/products").with(as("ADMIN"))
                .contentType(MediaType.APPLICATION_JSON).content(VALID))
                .hasStatus(201).hasHeader("Location", "/api/products/19");
    }

    @Test
    @DisplayName("dữ liệu sai thì 400, chỉ rõ từng ô")
    void validates() {
        assertThat(mvc.post().uri("/api/products").with(as("ADMIN")).contentType(MediaType.APPLICATION_JSON)
                .content("{ \"name\": \" \", \"price\": 5 }"))
                .hasStatus(400).bodyJson().extractingPath("$.errors").asMap()
                .containsOnlyKeys("name", "price", "stock", "categoryId");
        verifyNoInteractions(service);
    }

    private static RequestPostProcessor as(String role) {       // giả làm người đã đăng nhập
        return jwt().authorities(new SimpleGrantedAuthority("ROLE_" + role));
    }
}
```

```text
ProductControllerTest
    đạt   quản lý thêm được, nhận 201 và địa chỉ của sản phẩm mới  (304 ms)
    đạt   dữ liệu sai thì 400, chỉ rõ từng ô  (103 ms)
    đạt   ai cũng xem được sản phẩm  (19 ms)
    đạt   sản phẩm không có thì 404, đúng khuôn lỗi  (24 ms)
    đạt   chưa đăng nhập mà thêm sản phẩm thì 401, khách thường thì 403  (37 ms)

Tests run: 5, Failures: 0, Errors: 0, Skipped: 0
```

Bài 12 và bài 16 giờ có người canh. Ai lỡ tay xóa `@Valid`, hoặc đảo thứ tự luật trong `SecurityConfig`, sẽ thấy đỏ ngay.

---

## 5. Lát database: `@DataJpaTest`

`ProductSpecs` ghép câu truy vấn từ tên thuộc tính viết trong chuỗi. Gõ sai `"prize"` thì chỉ lộ ra khi chạy. Đồ giả không giúp được, phải có **database thật**:

**Tạo file** `src/test/java/com/example/shop/product/ProductRepositoryTest.java`:

```java
package com.example.shop.product;

import static org.assertj.core.api.Assertions.assertThat;

import com.example.shop.category.Category;
import com.example.shop.category.CategoryRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.jpa.domain.Specification;
import org.springframework.test.context.ActiveProfiles;

@DataJpaTest                                                    // chỉ dựng JPA, Flyway, DataSource
@ActiveProfiles("test")
class ProductRepositoryTest {

    @Autowired ProductRepository products;
    @Autowired CategoryRepository categories;

    @BeforeEach
    void someProducts() {
        Category keyboards = categories.findById(1L).orElseThrow();     // có sẵn từ migration V2
        Category mice = categories.findById(2L).orElseThrow();
        products.save(new Product("Bàn phím cơ", 890_000, 12, keyboards));
        products.save(new Product("Bàn phím giả cơ", 350_000, 0, keyboards));
        products.save(new Product("Chuột không dây", 250_000, 40, mice));
        Product old = products.save(new Product("Bàn phím đời cũ", 100_000, 3, keyboards));
        old.stopSelling();
    }

    @Test
    @DisplayName("chỉ ghép điều kiện được chọn")
    void combinesConditions() {
        assertThat(names(ProductSpecs.selling())).hasSize(3);
        assertThat(names(ProductSpecs.selling().and(ProductSpecs.inCategory(1L))))
                .containsExactly("Bàn phím giả cơ", "Bàn phím cơ");
        assertThat(names(ProductSpecs.selling().and(ProductSpecs.inCategory(1L)).and(ProductSpecs.inStock())))
                .containsExactly("Bàn phím cơ");
    }

    @Test
    @DisplayName("khoảng giá tính cả hai đầu")
    void priceRangeIsInclusive() {
        assertThat(names(ProductSpecs.priceFrom(250_000L).and(ProductSpecs.priceTo(350_000L))))
                .containsExactly("Chuột không dây", "Bàn phím giả cơ");
    }

    @Test
    @DisplayName("gõ không dấu, chữ hoa vẫn tìm ra")
    void searchIgnoresAccents() {
        assertThat(names(ProductSpecs.selling().and(ProductSpecs.nameContains("BAN PHIM")))).hasSize(2);
    }

    private java.util.List<String> names(Specification<Product> spec) {
        return products.findAll(spec, PageRequest.of(0, 10, ProductSort.PRICE_ASC.sort)).map(Product::getName).getContent();
    }
}
```

```text
ProductRepositoryTest
    đạt   khoảng giá tính cả hai đầu  (749 ms)
    đạt   gõ không dấu, chữ hoa vẫn tìm ra  (40 ms)
    đạt   chỉ ghép điều kiện được chọn  (46 ms)

Tests run: 3, Failures: 0, Errors: 0, Skipped: 0
```

**Dữ liệu đi đâu sau mỗi test?** `@DataJpaTest` bọc mỗi phương thức trong một transaction rồi **rollback** khi xong. Bảng luôn trống cho test kế tiếp.

**Vì sao không dùng database trong bộ nhớ như H2 cho nhanh?** Test thứ ba là câu trả lời: tìm `BAN PHIM` ra "Bàn phím" là đặc tính của **MySQL**. H2 không như vậy, và cũng không chạy được mọi câu trong migration. Test trên một database khác với máy chủ là tự lừa mình.

> **Trong công ty**, thay vì cài sẵn MySQL trên mỗi máy, người ta dùng **Testcontainers**: test tự khởi động một MySQL trong Docker, dùng xong thì bỏ. Xem [Kiểm thử chuyên sâu](../advanced/07-testing-in-depth.md).

---

## 6. Cả ứng dụng: `@SpringBootTest`

### 6.1. Những câu chỉ trả lời được khi mọi thứ ráp lại

Transaction có rollback thật không? Khóa có chặn được mười người không? Thư có được gửi sau khi commit không? Bình có xem được đơn của Chi không? Phải dựng **cả ứng dụng**:

**Tạo file** `src/test/java/com/example/shop/ShopFlowTest.java`:

```java
package com.example.shop;

import static org.assertj.core.api.Assertions.assertThat;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.ArgumentMatchers.contains;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.timeout;
import static org.mockito.Mockito.verify;

import java.util.List;
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.stream.IntStream;

import com.example.shop.notification.Mailer;
import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.webmvc.test.autoconfigure.AutoConfigureMockMvc;
import org.springframework.http.MediaType;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.assertj.MockMvcTester;
import org.springframework.test.web.servlet.assertj.MvcTestResult;
import tools.jackson.databind.JsonNode;
import tools.jackson.databind.json.JsonMapper;

@SpringBootTest                                                 // dựng tất cả bean, như lúc chạy thật
@AutoConfigureMockMvc
@ActiveProfiles("test")
class ShopFlowTest {

    @Autowired MockMvcTester mvc;
    @Autowired JdbcClient jdbc;
    @Autowired JsonMapper json;
    @MockitoBean Mailer mailer;                                 // chỉ giả đúng một thứ: thế giới bên ngoài

    @AfterEach
    void cleanDatabase() {                                      // ở đây không có rollback, phải tự dọn
        for (String table : List.of("order_items", "orders", "products", "users")) {
            jdbc.sql("DELETE FROM " + table).update();
        }
    }

    @BeforeEach
    void threeProducts() {
        cleanDatabase();                                        // lỡ lần chạy trước chết giữa chừng
        jdbc.sql("INSERT INTO products (id, name, price, stock, category_id) VALUES "
                + "(1, 'Bàn phím', 890000, 12, 1), (2, 'Màn hình', 2990000, 5, 4), (3, 'Tai nghe', 450000, 0, 3)").update();
    }

    @Test
    @DisplayName("đăng ký, đặt hàng, nhận thư, hủy, hàng về kho")
    void happyPath() {
        String chi = register("chi@shop.vn");

        JsonNode order = order(chi, 201, "{\"productId\": 1, \"quantity\": 2}");
        assertThat(order.get("total").asLong()).isEqualTo(2 * 890_000);
        assertThat(stock(1)).isEqualTo(10);
        verify(mailer, timeout(3000)).send(eq("chi@shop.vn"), contains("Đã nhận đơn"), anyString());    // chạy nền nên phải chờ

        assertThat(send(chi, "POST", "/api/orders/" + order.get("id").asLong() + "/cancel", null)).hasStatusOk();
        assertThat(stock(1)).isEqualTo(12);
    }

    @Test
    @DisplayName("một món hết hàng thì cả đơn bị hủy, kho nguyên vẹn, không có thư")
    void rollsBackEverything() {
        order(register("chi@shop.vn"), 409, "{\"productId\": 1, \"quantity\": 1}, {\"productId\": 3, \"quantity\": 1}");

        assertThat(stock(1)).isEqualTo(12);
        assertThat(count("orders")).isZero();
        verify(mailer, never()).send(anyString(), anyString(), anyString());
    }

    @Test
    @DisplayName("Bình không xem được, không hủy được đơn của Chi")
    void cannotTouchOthersOrders() {
        long id = order(register("chi@shop.vn"), 201, "{\"productId\": 1, \"quantity\": 1}").get("id").asLong();
        String binh = register("binh@shop.vn");

        assertThat(send(binh, "GET", "/api/orders/" + id, null)).hasStatus(404);
        assertThat(send(binh, "POST", "/api/orders/" + id + "/cancel", null)).hasStatus(404);
        assertThat(send(binh, "GET", "/api/admin/orders", null)).hasStatus(403);
    }

    @Test
    @DisplayName("mười người giành năm cái màn hình: đúng năm đơn")
    void neverOversells() throws Exception {
        String chi = register("chi@shop.vn");
        Callable<Integer> buyOne = () -> send(chi, "POST", "/api/orders", orderJson("{\"productId\": 2, \"quantity\": 1}"))
                .getResponse().getStatus();

        List<Integer> statuses;
        try (ExecutorService pool = Executors.newFixedThreadPool(10)) {
            statuses = pool.invokeAll(IntStream.range(0, 10).mapToObj(i -> buyOne).toList()).stream()
                    .map(future -> future.resultNow()).toList();
        }

        assertThat(statuses).filteredOn(status -> status == 201).hasSize(5);
        assertThat(statuses).filteredOn(status -> status == 409).hasSize(5);
        assertThat(stock(2)).isZero();
        assertThat(count("orders")).isEqualTo(5);
    }

    // ---------- đồ nghề ----------
    private String register(String email) {
        MvcTestResult result = send(null, "POST", "/api/auth/register",
                "{\"email\": \"" + email + "\", \"name\": \"Khách\", \"password\": \"matkhau123\"}");
        assertThat(result).hasStatus(201);
        return body(result).get("token").asString();
    }

    private JsonNode order(String token, int expectedStatus, String items) {
        MvcTestResult result = send(token, "POST", "/api/orders", orderJson(items));
        assertThat(result).hasStatus(expectedStatus);
        return body(result);
    }

    private static String orderJson(String items) {
        return "{\"items\": [" + items + "], \"shippingMethod\": \"standard\", \"customerName\": \"Chi\", "
                + "\"phone\": \"0912345678\", \"address\": \"Quận 3\"}";
    }

    private MvcTestResult send(String token, String method, String path, String content) {
        var request = mvc.method(org.springframework.http.HttpMethod.valueOf(method)).uri(path)
                .contentType(MediaType.APPLICATION_JSON);
        if (token != null) {
            request.header("Authorization", "Bearer " + token);
        }
        if (content != null) {
            request.content(content);
        }
        return request.exchange();
    }

    private JsonNode body(MvcTestResult result) {
        return json.readTree(result.getResponse().getContentAsByteArray());
    }

    private int stock(long id) {
        return jdbc.sql("SELECT stock FROM products WHERE id = ?").param(id).query(Integer.class).single();
    }

    private long count(String table) {
        return jdbc.sql("SELECT COUNT(*) FROM " + table).query(Long.class).single();
    }
}
```

```text
ShopFlowTest
    đạt   đăng ký, đặt hàng, nhận thư, hủy, hàng về kho  (801 ms)
    đạt   mười người giành năm cái màn hình: đúng năm đơn  (269 ms)
    đạt   Bình không xem được, không hủy được đơn của Chi  (246 ms)
    đạt   một món hết hàng thì cả đơn bị hủy, kho nguyên vẹn, không có thư  (119 ms)

Tests run: 4, Failures: 0, Errors: 0, Skipped: 0
```

**Vì sao không gắn `@Transactional` lên test để tự rollback cho tiện?** Vì khi đó đơn hàng **không bao giờ commit**: người nghe `AFTER_COMMIT` không chạy, và mười thread kia không nhìn thấy dữ liệu của nhau. Muốn kiểm tra hành vi thật thì phải để nó commit thật, rồi tự dọn.

### 6.2. Phá thử xem có đỏ không

Test cuối trông hoành tráng, nhưng nó có thật sự canh được gì? Xóa dòng `@Lock` trong `ProductRepository`, là dòng mà một người mới rất dễ tưởng là thừa:

Trong `ProductRepository.java`, thay:

```java
    @Lock(LockModeType.PESSIMISTIC_WRITE)                       // SELECT ... FOR UPDATE
    @Query("select p from Product p where p.id in :ids order by p.id")
```

thành:

```java
    @Query("select p from Product p where p.id in :ids order by p.id")
```

```text
ShopFlowTest
    đạt   đăng ký, đặt hàng, nhận thư, hủy, hàng về kho  (746 ms)
    HỎNG  mười người giành năm cái màn hình: đúng năm đơn
          AssertionError:
          Expected size: 5 but was: 1 in:
          [201]
    đạt   Bình không xem được, không hủy được đơn của Chi  (306 ms)
    đạt   một món hết hàng thì cả đơn bị hủy, kho nguyên vẹn, không có thư  (120 ms)

Tests run: 4, Failures: 1, Errors: 0, Skipped: 0
```

Ba test kia vẫn xanh, vì một người mua thì không cần khóa. Chỉ test tranh nhau mới bắt được. Bạn sửa code lúc nửa đêm sáu tháng sau, và chính dòng đỏ này cứu bạn.

Trả lại dòng `@Lock`.

---

## 7. Chạy tất cả, và viết bao nhiêu là đủ?

### 7.1. Một lệnh

```bash
./mvnw test
```

Trên Windows là `mvnw.cmd test`. Kết quả cho cả project:

```text
ProductControllerTest
    đạt   quản lý thêm được, nhận 201 và địa chỉ của sản phẩm mới  (312 ms)
    đạt   dữ liệu sai thì 400, chỉ rõ từng ô  (120 ms)
    đạt   ai cũng xem được sản phẩm  (29 ms)
    đạt   sản phẩm không có thì 404, đúng khuôn lỗi  (19 ms)
    đạt   chưa đăng nhập mà thêm sản phẩm thì 401, khách thường thì 403  (15 ms)
ProductTest
    đạt   món đã ngừng bán thì không mua được  (2 ms)
    đạt   mua quá một cái thì từ chối, kho giữ nguyên  (2 ms)
    đạt   mua 2 cái thì kho còn 3  (0 ms)
    đạt   mua đúng số còn lại thì kho về 0  (0 ms)
ProductRepositoryTest
    đạt   khoảng giá tính cả hai đầu  (270 ms)
    đạt   gõ không dấu, chữ hoa vẫn tìm ra  (69 ms)
    đạt   chỉ ghép điều kiện được chọn  (76 ms)
ShippingPolicyTest
    giao thường, miễn phí từ 500.000
        đạt   đơn "0" đồng thì phí "30000"  (16 ms)
        đạt   đơn "499999" đồng thì phí "30000"  (0 ms)
        đạt   đơn "500000" đồng thì phí "0"  (0 ms)
        đạt   đơn "9000000" đồng thì phí "0"  (0 ms)
ShopFlowTest
    đạt   đăng ký, đặt hàng, nhận thư, hủy, hàng về kho  (427 ms)
    đạt   mười người giành năm cái màn hình: đúng năm đơn  (256 ms)
    đạt   Bình không xem được, không hủy được đơn của Chi  (257 ms)
    đạt   một món hết hàng thì cả đơn bị hủy, kho nguyên vẹn, không có thư  (129 ms)
OrderServiceTest
    đạt   hỏi món không có thật thì nói rõ món số mấy  (456 ms)
    đạt   tính tiền từ giá trong kho, gộp món trùng, báo tin có đơn  (9 ms)
    đạt   thiếu hàng thì không lưu đơn, không báo tin  (3 ms)
ShopApplicationTests
    đạt   ứng dụng khởi động được  (5 ms)

Tests run: 24, Failures: 0, Errors: 0, Skipped: 0
```

Lệnh `./mvnw package` ở bài 20 cũng tự chạy hết test trước. **Có một test đỏ là không đóng gói.**

### 7.2. Kim tự tháp

![Kim tự tháp kiểm thử: đáy rộng là unit test chạy mili giây, giữa là slice test, đỉnh nhỏ là test cả ứng dụng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-19-pyramid.png)

| Loại | Tốc độ | Bắt được gì | Nên có |
| :--- | :--- | :--- | :--- |
| Unit | Mili giây | Luật tính toán, trường hợp biên | Nhiều nhất |
| Slice | Vài trăm mili giây, thêm vài giây dựng lần đầu | Đường dẫn, kiểm tra dữ liệu, câu truy vấn | Vừa |
| Cả ứng dụng | Chậm nhất | Transaction, khóa, bảo mật, các phần khớp nhau | Vài đường chính |

Spring **dùng lại** ứng dụng đã dựng giữa các class test có cùng cấu hình. Mỗi `@MockitoBean` khác nhau tạo ra một cấu hình khác, phải dựng lại từ đầu. Vì vậy đừng rải `@MockitoBean` khắp nơi.

### 7.3. Không đáng viết

- Getter, constructor chỉ gán giá trị.
- `repository.findById` của Spring Data. Họ đã kiểm thử rồi.
- Kiểm tra "phương thức A có gọi phương thức B không" khi kết quả cuối cùng nhìn thấy được.

Hãy viết cho: **luật tiền bạc, ranh giới, phân quyền, và mỗi lỗi từng xảy ra.** Gặp một lỗi thì viết test cho nó đỏ trước, rồi mới sửa. Lỗi đó sẽ không bao giờ quay lại.

### Nhìn lại và lưu

```text
src/test/
├── java/com/example/shop/
│   ├── order/
│   │   └── OrderServiceTest.java       # mới, Mockito
│   ├── product/
│   │   ├── ProductControllerTest.java  # mới, lát web
│   │   ├── ProductRepositoryTest.java  # mới, lát database
│   │   └── ProductTest.java            # mới, Java thuần
│   ├── shipping/
│   │   └── ShippingPolicyTest.java     # mới, Java thuần
│   ├── ShopApplicationTests.java       # sửa
│   └── ShopFlowTest.java               # mới, cả ứng dụng
└── resources/
    └── application-test.yml            # mới
```

```bash
git add .
git commit -m "Bài 19: kiểm thử"
```

---

## 8. Đoán kết quả

### 8.1. Quên khẳng định

```java
@Test
void createsProduct() {
    service.create(new ProductRequest("Loa", 350_000L, 9, 5L));
}
```

Code của `create` bị sửa nhầm, lưu giá thành 0. Test này xanh hay đỏ?

<details>
<summary><b>Xem đáp án</b></summary>

**Xanh.** Không có câu khẳng định nào nên nó chỉ kiểm tra "không ném exception". Số dòng được chạy qua rất đẹp trên báo cáo độ phủ, nhưng không bảo vệ được gì. Độ phủ cao không có nghĩa là test tốt.

</details>

### 8.2. Kho giả không được dặn trước

```java
@Mock ProductRepository products;

@Test
void x() {
    System.out.println(products.findAllForUpdate(List.of(1L)));
    System.out.println(products.findByIdAndActiveTrue(1L));
    System.out.println(products.existsByName("Loa"));
}
```

<details>
<summary><b>Xem đáp án</b></summary>

In ra `[]`, `Optional.empty`, `false`. Đồ giả chưa được dặn thì trả lời "rỗng" theo kiểu trả về: danh sách rỗng, `Optional` rỗng, `false`, `0`, còn lại là `null`. Rất nhiều `NullPointerException` trong test là vì quên dặn.

</details>

### 8.3. Test phụ thuộc thứ tự

Test A thêm sản phẩm mã 1. Test B giả định đã có sản phẩm mã 1. Chạy cả class thì xanh, chạy riêng B thì đỏ. Lỗi ở đâu?

<details>
<summary><b>Xem đáp án</b></summary>

Ở chính các test. JUnit **không hứa** thứ tự chạy, và người ta thường chạy riêng lẻ một test. Mỗi test phải tự chuẩn bị dữ liệu của mình và dọn sạch khi xong, như `ShopFlowTest` ở trên. Test lúc xanh lúc đỏ còn tệ hơn không có test, vì mọi người sẽ quen với việc bỏ qua màu đỏ.

</details>

---

## 9. Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `Unable to find a @SpringBootConfiguration` | Class test nằm ngoài package `com.example.shop` | Đặt đúng package |
| `No qualifying bean of type 'ProductService'` trong `@WebMvcTest` | Lát web không có service | Thêm `@MockitoBean` |
| `No qualifying bean of type 'ShopProperties'` trong `@WebMvcTest` | Lát web không nạp class cấu hình | `@EnableConfigurationProperties(ShopProperties.class)` |
| Mọi request trong `@WebMvcTest` đều 401, 403 | Chưa `@Import(SecurityConfig.class)`, đang dùng luật mặc định | Mục 4 |
| `UnnecessaryStubbingException` | Dặn đồ giả mà không ai dùng tới | Xóa dòng `when` thừa |
| `Access denied ... to database 'shop_test'` | Chưa cấp quyền | Mục 1.2 |
| `Failed to replace DataSource with an embedded database` | `@DataJpaTest` muốn dùng H2 | `spring.test.database.replace: none` |
| Test với `@Async` lúc xanh lúc đỏ | Kiểm tra trước khi việc nền xong | `verify(mock, timeout(3000))` |
| Chạy riêng thì xanh, chạy cả loạt thì đỏ | Test trước để lại dữ liệu | Dọn trước và sau mỗi test, như `ShopFlowTest` |
| Test xóa mất dữ liệu thật | Quên `@ActiveProfiles("test")` | Luôn dùng database riêng. Đặt nhãn đó lên mọi class dùng Spring |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - Mỗi test: **chuẩn bị, làm một việc, kiểm tra**. Tên là một câu nói rõ luật.
> - **Unit test** tạo object bằng `new`. Tiêm qua constructor và bean `Clock` làm việc này dễ dàng.
> - **Mockito** thay phần xung quanh. Chỉ giả thứ chậm hoặc ở bên ngoài.
> - `@WebMvcTest`: đường dẫn, kiểm tra dữ liệu, mã trạng thái, phân quyền.
> - `@DataJpaTest`: câu truy vấn, trên **đúng loại database** của máy chủ, tự rollback.
> - `@SpringBootTest`: transaction, khóa, các phần khớp nhau. Tự dọn dữ liệu.
> - Test tại **ranh giới**. Phá code thử xem test có đỏ không.
> - Database cho test phải **tách riêng**.

**Trả lời phỏng vấn trong 30 giây:** *"Em theo kim tự tháp kiểm thử: nhiều unit test với JUnit và Mockito cho business rule, tạo object bằng new nhờ constructor injection. Slice test thì @WebMvcTest cho mapping, validation, status code và security, @DataJpaTest cho query trên đúng loại database bằng Testcontainers thay vì H2. Cuối cùng vài @SpringBootTest cho luồng chính, gồm cả test đồng thời để chắc không oversell. Em không đặt @Transactional trên test cần kiểm tra AFTER_COMMIT hay đa luồng. Mỗi bug em viết một test tái hiện trước khi sửa."*

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước rồi mới mở gợi ý. Cách của bạn khác lời giải mà chạy đúng thì vẫn đúng.

### 11.1. Dễ: Luật chuyển trạng thái

Viết test cho `OrderStatus.canChangeTo`: kiểm tra **mọi** cặp, không sót cặp nào.

<details>
<summary><b>Gợi ý</b></summary>

5 trạng thái là 25 cặp. Thay vì viết 25 dòng, liệt kê 5 cặp được phép vào một `Set`, rồi duyệt hai vòng lặp: có trong tập thì phải `true`, không có thì phải `false`.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/test/java/com/example/shop/order/OrderStatusTest.java`:

```java
package com.example.shop.order;

import static com.example.shop.order.OrderStatus.*;
import static org.assertj.core.api.Assertions.assertThat;

import java.util.Map;
import java.util.Set;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

class OrderStatusTest {

    private static final Map<OrderStatus, Set<OrderStatus>> ALLOWED = Map.of(
            PENDING, Set.of(CONFIRMED, CANCELLED),
            CONFIRMED, Set.of(SHIPPING, CANCELLED),
            SHIPPING, Set.of(COMPLETED),
            COMPLETED, Set.of(),
            CANCELLED, Set.of());

    @Test
    @DisplayName("chỉ đi được theo hình vẽ, 25 cặp")
    void followsTheDiagram() {
        for (OrderStatus from : values()) {
            for (OrderStatus to : values()) {
                assertThat(from.canChangeTo(to)).as("%s sang %s", from, to).isEqualTo(ALLOWED.get(from).contains(to));
            }
        }
    }
}
```

```text
OrderStatusTest
    đạt   chỉ đi được theo hình vẽ, 25 cặp  (63 ms)

Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
```

`.as(...)` đặt tên cho câu khẳng định, để khi đỏ thì biết ngay cặp nào. Ai thêm trạng thái mới vào enum mà quên bảng `ALLOWED` cũng sẽ thấy đỏ.

</details>

### 11.2. Vừa: Đơn bỏ quên

Viết unit test cho `ForgottenOrderCleaner` (bài 17): giờ là 10:00 ngày 31/12, giới hạn 24 giờ. Kiểm tra nó hỏi đúng mốc thời gian, hủy đủ các đơn, và một đơn bị lỗi `ConflictException` **không làm dừng** các đơn sau.

<details>
<summary><b>Gợi ý</b></summary>

`Clock.fixed`, giả `OrderRepository` và `OrderService`. `when(service.changeStatus(8L, CANCELLED)).thenThrow(new ConflictException("..."))`.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/test/java/com/example/shop/order/ForgottenOrderCleanerTest.java`:

```java
package com.example.shop.order;

import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

import java.time.Clock;
import java.time.Duration;
import java.time.Instant;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.util.List;

import com.example.shop.common.ConflictException;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

class ForgottenOrderCleanerTest {

    private final OrderRepository orders = mock(OrderRepository.class);
    private final OrderService service = mock(OrderService.class);
    private final Clock clock = Clock.fixed(Instant.parse("2026-12-31T03:00:00Z"), ZoneId.of("Asia/Ho_Chi_Minh"));

    @Test
    @DisplayName("hủy mọi đơn quá 24 giờ, đơn lỗi không chặn đơn sau")
    void keepsGoing() {
        when(orders.findForgotten(LocalDateTime.parse("2026-12-30T10:00:00"))).thenReturn(List.of(7L, 8L, 9L));
        when(service.changeStatus(8L, OrderStatus.CANCELLED)).thenThrow(new ConflictException("vừa được xác nhận"));

        new ForgottenOrderCleaner(orders, service, clock, Duration.ofHours(24)).cancelForgotten();

        verify(service).changeStatus(7L, OrderStatus.CANCELLED);
        verify(service).changeStatus(9L, OrderStatus.CANCELLED);
    }
}
```

```text
ForgottenOrderCleanerTest
    đạt   hủy mọi đơn quá 24 giờ, đơn lỗi không chặn đơn sau  (119 ms)

Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
```

Không phải chờ 24 giờ, cũng không phải sửa ngày trong database như lúc thử tay ở bài 17.

</details>

### 11.3. Khó: Bấm hủy hai lần cùng lúc

Bài 13 nói phải khóa đơn khi hủy, nếu không hàng sẽ về kho hai lần. Viết test chứng minh: hai request hủy cùng một đơn, chạy đồng thời. Rồi cố tình làm sai xem nó có đỏ không.

<details>
<summary><b>Gợi ý</b></summary>

Thêm vào `ShopFlowTest`, làm tương tự `neverOversells` với hai thread. Khẳng định: đúng một lần 200, một lần 409, và kho về đúng số cũ. Muốn thấy nó đỏ, sửa `cancel` theo đúng cái bẫy đã nói ở bài 16.

</details>

<details>
<summary><b>Lời giải</b></summary>

Thêm vào `ShopFlowTest.java`, ngay trước `// ---------- đồ nghề ----------`:

```java
    @Test
    @DisplayName("bấm hủy hai lần cùng lúc: hàng chỉ về kho một lần")
    void cancelsOnce() throws Exception {
        String chi = register("chi@shop.vn");
        long id = order(chi, 201, "{\"productId\": 1, \"quantity\": 4}").get("id").asLong();
        Callable<Integer> cancel = () -> send(chi, "POST", "/api/orders/" + id + "/cancel", null).getResponse().getStatus();

        List<Integer> statuses;
        try (ExecutorService pool = Executors.newFixedThreadPool(2)) {
            statuses = pool.invokeAll(List.of(cancel, cancel)).stream().map(future -> future.resultNow()).toList();
        }

        assertThat(statuses).containsExactlyInAnyOrder(200, 409);
        assertThat(stock(1)).isEqualTo(12);
    }
```

```text
ShopFlowTest
    đạt   đăng ký, đặt hàng, nhận thư, hủy, hàng về kho  (667 ms)
    đạt   mười người giành năm cái màn hình: đúng năm đơn  (334 ms)
    đạt   Bình không xem được, không hủy được đơn của Chi  (310 ms)
    đạt   bấm hủy hai lần cùng lúc: hàng chỉ về kho một lần  (175 ms)
    đạt   một món hết hàng thì cả đơn bị hủy, kho nguyên vẹn, không có thư  (140 ms)

Tests run: 5, Failures: 0, Errors: 0, Skipped: 0
```

Giờ sửa `cancel` thành kiểu "kiểm tra trước, khóa sau":

Trong `OrderService.java`, thay:

```java
        Order order = orders.findByIdForUpdate(id)              // khóa TRƯỚC, rồi mới kiểm tra
                .filter(o -> caller.isAdmin() || o.belongsTo(caller.userId()))
                .orElseThrow(() -> new NotFoundException("đơn hàng", id));
        return change(order, OrderStatus.CANCELLED);
```

thành:

```java
        getById(caller, id);                                    // đặt đơn lên khay, chưa khóa
        return changeStatus(id, OrderStatus.CANCELLED);         // khóa rồi, nhưng nhận lại bản cũ trên khay
```

```text
ShopFlowTest
    đạt   đăng ký, đặt hàng, nhận thư, hủy, hàng về kho  (821 ms)
    đạt   mười người giành năm cái màn hình: đúng năm đơn  (323 ms)
    đạt   Bình không xem được, không hủy được đơn của Chi  (291 ms)
    HỎNG  bấm hủy hai lần cùng lúc: hàng chỉ về kho một lần
          AssertionError:
          Expecting actual:
            [200, 200]
          to contain exactly in any order:
            [200, 409]
          elements not found:
            [409]
          and elements not expected:
            [200]
    đạt   một món hết hàng thì cả đơn bị hủy, kho nguyên vẹn, không có thư  (112 ms)

Tests run: 5, Failures: 1, Errors: 0, Skipped: 0
```

Hai lần 200: hàng về kho hai lần. **Đây là một lỗi có thật.** Bản nháp đầu tiên của bài 16 viết đúng như vậy, thử bằng tay lần nào cũng đúng, và chính test này bắt được nó. Không ai nhìn ra lỗi đó khi đọc code. Đó là lý do bài này tồn tại.

Test tranh nhau bắt lỗi theo **xác suất**: hai request phải chạm nhau đúng khoảnh khắc. Lặp lại nhiều lần (`@RepeatedTest(20)`) thì chắc ăn hơn.

</details>

---

## 12. Câu hỏi ôn tập

### Nền tảng

<details>
<summary><b>Câu 1:</b> Kiểm thử tự động có lợi gì so với thử bằng tay?</summary>

Nhanh, lặp lại y hệt, không quên trường hợp nào, và báo ngay khi sửa chỗ này làm hỏng chỗ kia.

</details>

<details>
<summary><b>Câu 2:</b> Ba bước của một test là gì?</summary>

Chuẩn bị dữ liệu, làm một việc, kiểm tra kết quả.

</details>

<details>
<summary><b>Câu 3:</b> Unit test là gì?</summary>

Kiểm tra một mẩu code nhỏ tách khỏi mọi thứ xung quanh, thường không cần Spring.

</details>

<details>
<summary><b>Câu 4:</b> Trường hợp biên là gì, vì sao phải thử?</summary>

Là giá trị sát ranh giới của luật, nơi hay sai nhất như nhầm `>` với `>=`.

</details>

<details>
<summary><b>Câu 5:</b> <code>@ParameterizedTest</code> dùng khi nào?</summary>

Khi muốn chạy cùng một test với nhiều bộ dữ liệu.

</details>

<details>
<summary><b>Câu 6:</b> JUnit dùng chung hay tạo mới object test cho mỗi phương thức?</summary>

Tạo mới, nên các thuộc tính không bị test trước làm bẩn.

</details>

<details>
<summary><b>Câu 7:</b> <code>assertThatThrownBy</code> dùng để làm gì?</summary>

Khẳng định một đoạn code phải ném exception, và kiểm tra loại cùng lời nhắn.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao độ phủ cao chưa chắc là test tốt?</summary>

Vì dòng code được chạy qua nhưng có thể không có câu khẳng định nào kiểm tra kết quả.

</details>

<details>
<summary><b>Câu 9:</b> Làm sao biết một test có giá trị?</summary>

Cố tình làm hỏng code, test phải đỏ.

</details>

### Mockito

<details>
<summary><b>Câu 10:</b> Mock là gì?</summary>

Là đồ giả đứng thay một phụ thuộc, trả lời theo những gì mình dặn trước.

</details>

<details>
<summary><b>Câu 11:</b> <code>when(...).thenReturn(...)</code> và <code>verify(...)</code> khác nhau thế nào?</summary>

Cái đầu dặn đồ giả trả lời gì, cái sau kiểm tra nó có được gọi hay không.

</details>

<details>
<summary><b>Câu 12:</b> Đồ giả chưa được dặn thì trả về gì?</summary>

Giá trị rỗng theo kiểu: danh sách rỗng, `Optional` rỗng, `false`, 0, hoặc `null`.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao không nên giả mọi thứ?</summary>

Test sẽ chỉ chép lại code, code sai thì test sai theo mà vẫn xanh.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao tiêm qua constructor giúp dễ kiểm thử?</summary>

Vì tạo được object bằng `new` và đưa đồ giả vào trực tiếp, không cần Spring.

</details>

<details>
<summary><b>Câu 15:</b> <code>Clock.fixed</code> giúp gì?</summary>

Cho thời gian đứng yên, nhờ đó kiểm tra được code phụ thuộc vào giờ hiện tại.

</details>

<details>
<summary><b>Câu 16:</b> <code>UnnecessaryStubbingException</code> nghĩa là gì?</summary>

Có lời dặn cho đồ giả mà test không dùng tới, nên xóa đi.

</details>

### Lát và cả ứng dụng

<details>
<summary><b>Câu 17:</b> <code>@WebMvcTest</code> dựng những gì?</summary>

Chỉ lớp web: controller, xử lý lỗi, filter, bảo mật. Không có service và database.

</details>

<details>
<summary><b>Câu 18:</b> <code>@MockitoBean</code> khác <code>@Mock</code> ở điểm nào?</summary>

`@MockitoBean` đặt đồ giả vào container thay cho bean thật, còn `@Mock` chỉ tạo object cho test tự dùng.

</details>

<details>
<summary><b>Câu 19:</b> <code>MockMvcTester</code> gửi request có cần mở cổng không?</summary>

Không, nó gọi thẳng vào Spring MVC trong bộ nhớ.

</details>

<details>
<summary><b>Câu 20:</b> <code>@DataJpaTest</code> làm gì với dữ liệu sau mỗi test?</summary>

Rollback, nên bảng sạch cho test kế tiếp.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao nên kiểm thử trên MySQL thật thay vì H2?</summary>

Hai loại khác nhau về cú pháp, cách so sánh chữ, khóa. Chạy đúng trên H2 chưa chắc đúng trên máy chủ.

</details>

<details>
<summary><b>Câu 22:</b> Testcontainers là gì?</summary>

Thư viện tự khởi động database thật trong Docker cho test, dùng xong thì bỏ.

</details>

<details>
<summary><b>Câu 23:</b> <code>@SpringBootTest</code> dùng để trả lời những câu hỏi nào?</summary>

Những gì chỉ thấy khi ráp lại: transaction, khóa, bảo mật, sự kiện sau commit.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao không đặt <code>@Transactional</code> lên test kiểm tra thư gửi sau commit?</summary>

Vì transaction của test không commit nên người nghe `AFTER_COMMIT` không chạy.

</details>

<details>
<summary><b>Câu 25:</b> Kiểm tra việc chạy nền bằng cách nào?</summary>

Chờ có giới hạn, ví dụ `verify(mock, timeout(3000))`.

</details>

<details>
<summary><b>Câu 26:</b> Spring có dựng lại ứng dụng cho mỗi class test không?</summary>

Không, nó dùng lại nếu cấu hình giống nhau. Mỗi bộ `@MockitoBean` khác nhau thì phải dựng mới.

</details>

### Chiến lược

<details>
<summary><b>Câu 27:</b> Kim tự tháp kiểm thử nói gì?</summary>

Nên có nhiều unit test nhanh, ít hơn là slice test, và rất ít test cả ứng dụng.

</details>

<details>
<summary><b>Câu 28:</b> Thứ gì không đáng viết test?</summary>

Getter, constructor chỉ gán giá trị, và chức năng có sẵn của framework.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao database cho test phải tách riêng?</summary>

Vì test xóa và sửa dữ liệu, dùng chung sẽ mất dữ liệu đang có.

</details>

<details>
<summary><b>Câu 30:</b> Khi sửa một lỗi, nên viết test lúc nào?</summary>

Trước khi sửa: viết test tái hiện lỗi cho nó đỏ, sửa cho nó xanh, và lỗi đó không quay lại nữa.

</details>

---

| [« Bài 18: Trang bán hàng](./18-storefront.md) | [Về đầu trang](#bài-19-kiểm-thử-testing) | [Bài 20: Đưa lên máy chủ »](./20-deployment.md) |
| :--- | :---: | ---: |
