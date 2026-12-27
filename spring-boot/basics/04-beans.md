# Bài 4: Bean từ A tới Z (Beans in Depth)

> **Spring Boot · Căn bản · Bài 4/20**
>
> Bài trước bạn đã biết Spring tạo object, cất vào hộp và nối lại. Bài này trả lời những câu hỏi tiếp theo, đúng thứ tự bạn sẽ gặp khi làm thật: khai báo bean bằng những cách nào, có **hai bean cùng kiểu** thì Spring chọn ai, vì sao **một object dùng chung cho mọi khách** lại nguy hiểm, và một bean sống từ lúc nào tới lúc nào. Phần thực hành: cửa hàng có thêm giao nhanh và nhận tại tiệm, khách chọn cách nào thì tính theo cách đó, mà không có một chữ `if` nào.

**Sau bài này bạn sẽ nắm được:**

- [x] Dùng đúng `@Component`, `@Service`, `@Repository`, `@Controller` và `@Bean`
- [x] Xử lý khi có nhiều bean cùng kiểu: `@Primary`, `@Qualifier`, nhận cả `List` hay `Map`
- [x] Hiểu scope singleton và cái bẫy giữ dữ liệu trong bean
- [x] Kể được vòng đời của một bean, chạy code đúng lúc khởi động và lúc tắt
- [x] Gỡ được vòng lặp phụ thuộc
- [x] Ghi log đúng cách thay cho `System.out.println`

**Bản đồ bài học:**

```mermaid
mindmap
  root((Bean))
    Khai báo
      Component và họ hàng
      Bean trong Configuration
    Nhiều bean cùng kiểu
      Primary
      Qualifier
      Map theo tên
    Scope
      Singleton
      Bẫy dữ liệu dùng chung
      Prototype
    Vòng đời
      PostConstruct
      ApplicationRunner
      PreDestroy
    Vòng lặp
      Cách gỡ
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mục 4 (bẫy dữ liệu dùng chung) là mục phải nhớ suốt đời làm nghề. Hãy tự làm lại thí nghiệm hai khách hàng.
> 2. Khi dạy, dùng hình ảnh **bảng nội quy** và **tờ phiếu**. Bảng nội quy treo ở tường, ai cũng đọc chung một bảng. Tờ phiếu thì mỗi khách một tờ. Đừng ghi tên khách lên bảng nội quy.
> 3. Gặp lỗi `2 were found`, đừng vội thêm `@Primary` cho qua. Hãy tự hỏi: "lúc chạy, ai quyết định dùng cái nào?".

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 3: IoC và DI](./03-ioc-and-di.md). Project `shop` đang ở trạng thái cuối bài 3.
>
> **Về kết quả trong bài:** mọi lệnh và mọi kết quả đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, MySQL 8.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, project đang ở đâu](#trước-khi-bắt-đầu)**

1. [Hai cách khai báo bean](#1-hai-cách-khai-báo-bean)
2. [Thực hành: ba cách giao hàng](#2-thực-hành-ba-cách-giao-hàng)
3. [Thực hành: đồng hồ dùng chung và ghi log](#3-thực-hành-đồng-hồ-dùng-chung-và-ghi-log)
4. [Một object cho mọi khách: cái bẫy lớn nhất](#4-một-object-cho-mọi-khách-cái-bẫy-lớn-nhất)
5. [Vòng đời của một bean](#5-vòng-đời-của-một-bean)
6. [Vòng lặp phụ thuộc](#6-vòng-lặp-phụ-thuộc)
7. [Nhìn lại project](#7-nhìn-lại-project)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Cửa hàng của An giờ có ba cách giao: **giao thường**, **giao nhanh trong hai giờ**, và **nhận tại tiệm**. Mỗi cách do một nhân viên phụ trách.

Khách gọi tới: *"Giao cho tôi cái bàn phím."* An hỏi lại: *"Giao kiểu nào ạ?"* Nếu khách nói "giao nhanh", An gọi đúng người phụ trách giao nhanh. Nếu khách không nói gì, An dùng cách **mặc định** là giao thường.

Ba chuyện nhỏ xảy ra trong tuần:

- Nhân viên mới hỏi: *"Có người giao hàng nào đó, mà em phải gọi ai?"* Có tới ba người, phải có **tên** mới biết gọi ai.
- Một nhân viên ghi địa chỉ khách lên tay để nhớ. Khách thứ hai gọi tới, anh ghi đè. Khách đầu tiên nhận nhầm hàng của người khác.
- Mỗi sáng trước khi mở cửa phải kiểm tra xe, mỗi tối trước khi về phải khóa kho. **Đúng lúc** mới làm.

![Ba nhân viên giao hàng có bảng tên standard, express, pickup; quản lý tra tên để gọi đúng người](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-04-story.png)

Ba chuyện đó là ba phần chính của bài: **tên bean**, **trạng thái dùng chung**, và **vòng đời**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Stereotype** | Nhóm nhãn `@Component`, `@Service`... cho biết vai trò của class | Đồng phục theo bộ phận |
| **`@Bean`** | Nhãn đặt trên **phương thức**: object trả về sẽ là bean | Giới thiệu người quen vào làm |
| **`@Primary`** | Bean được chọn khi không ai chỉ định | Nhân viên trực chính |
| **`@Qualifier`** | Chỉ đích danh bean theo tên | Gọi đúng tên người |
| **Scope** | Một bean có bao nhiêu object, sống bao lâu | Hợp đồng dài hạn hay làm theo giờ |
| **Singleton** | Một object cho cả ứng dụng | Bảng nội quy treo tường |
| **Stateless** | Không ghi nhớ gì của từng khách | Không ghi lên tay |
| **Lifecycle (vòng đời)** | Các giai đoạn từ lúc tạo tới lúc hủy | Nhận việc, làm, nghỉ việc |

### Project đang ở đâu?

| | |
| :--- | :--- |
| **Trước bài này** | Một cách giao hàng duy nhất |
| **Sau bài này** | Ba cách giao, khách chọn được; có đồng hồ dùng chung; in báo cáo lúc khởi động |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4, 6 | Khai báo bean đúng cách, chọn được bean, tránh bẫy lớn nhất |
| **Lần hai** | 3, 5, 7 | Hiểu sâu về nhận nhiều bean, vòng đời, vòng lặp |
| **Khi ôn phỏng vấn** | 8, 9, 10 | Trả lời chắc các câu hỏi về scope và thread |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành).

---

## 1. Hai cách khai báo bean

### 1.1. Dán nhãn lên class của mình

Cách bạn đã dùng: `@Component` trên class. Spring quét package, thấy nhãn thì nhặt. Họ hàng của nó:

| Nhãn | Dùng cho | Khác `@Component` ở chỗ nào? |
| :--- | :--- | :--- |
| `@Component` | Thứ chung chung, không thuộc nhóm nào | Gốc |
| `@Service` | Class chứa luật nghiệp vụ | Chỉ khác **ý nghĩa** cho người đọc |
| `@Repository` | Class nói chuyện với database | Đổi lỗi riêng của từng loại database thành lỗi chung của Spring |
| `@Controller` | Class nhận request, trả về trang | Được Spring MVC tìm để lập bảng địa chỉ |
| `@RestController` | Class nhận request, trả về dữ liệu | `@Controller` cộng thêm `@ResponseBody` |
| `@Configuration` | Class khai báo bean khác | Xem mục 1.2 |

Mở `@Service` ra xem code gốc, bạn sẽ thấy nó gần như trống trơn và trên đầu có ghi `@Component`. Vì vậy với Spring, `@Service` **là** một `@Component`. Dùng đúng nhãn là để **người đọc code** biết ngay class đó làm gì.

**Tên bean:** mặc định là tên class viết thường chữ đầu. `ShippingController` thành `shippingController`. Muốn đặt khác thì ghi trong ngoặc: `@Component("standard")`.

### 1.2. Viết phương thức `@Bean`

Class của **người khác** thì sao? Bạn muốn có một bean kiểu `java.time.Clock`, mà không thể mở code của Java ra dán `@Component` lên. Khi đó viết một phương thức **tạo** ra nó:

```java
@Configuration                                   // class này chuyên khai báo bean
public class TimeConfig {

    @Bean                                        // object trả về sẽ được bỏ vào hộp, tên là "clock"
    public Clock clock() {
        return Clock.system(ZoneId.of("Asia/Ho_Chi_Minh"));
    }
}
```

Spring gọi phương thức này **một lần** lúc khởi động, lấy object trả về cất vào hộp. Tên bean là **tên phương thức**.

| | `@Component` | `@Bean` |
| :--- | :--- | :--- |
| Đặt ở đâu | Trên class | Trên phương thức |
| Ai viết chữ `new`? | Spring | Bạn |
| Dùng cho | Class của mình | Class của thư viện, hoặc cần tính toán trước khi tạo |
| Tạo nhiều bean từ một class | Không | Được, mỗi phương thức một bean |

> **Quy tắc:** class của mình thì `@Component` (hay `@Service`...). Class không sửa được, hoặc cách tạo phức tạp, thì `@Bean`.

### 1.3. Quét ở đâu?

Spring quét từ package của class có `@SpringBootApplication` **trở xuống**. Đó là lý do `ShopApplication` nằm ở `com.example.shop`, còn mọi thứ khác nằm trong `com.example.shop.shipping`, `com.example.shop.info`. Đặt `ShopApplication` lệch chỗ là mọi thứ biến mất mà không có lỗi nào.

> Đào sâu: [Component scanning](../core/02-component-scanning.md), [Khai báo bằng Java](../core/08-java-config.md).

---

## 2. Thực hành: ba cách giao hàng

### 2.1. Bước 1: thêm một class, và nhận một lỗi

Interface cần thêm một phương thức cho biết tên hiển thị. Sửa `ShippingPolicy`:

Trong `ShippingPolicy.java`, thay:

```java
public interface ShippingPolicy {

```

thành:

```java
public interface ShippingPolicy {

    /** Tên hiện cho khách xem. */
    String label();

```

**Sửa file** `src/main/java/com/example/shop/shipping/StandardShippingPolicy.java`, nội dung đầy đủ:

```java
package com.example.shop.shipping;

import org.springframework.stereotype.Component;

@Component("standard")                                  // đặt tên bean là "standard"
public class StandardShippingPolicy implements ShippingPolicy {

    private static final long FEE = 30_000;
    private static final long FREE_FROM = 500_000;

    @Override
    public String label() {
        return "Giao thường (2 đến 3 ngày)";
    }

    @Override
    public long fee(long subtotal) {
        return subtotal >= FREE_FROM ? 0 : FEE;
    }
}
```

**Tạo file** `src/main/java/com/example/shop/shipping/ExpressShippingPolicy.java`:

```java
package com.example.shop.shipping;

import org.springframework.stereotype.Component;

@Component("express")
public class ExpressShippingPolicy implements ShippingPolicy {

    @Override
    public String label() {
        return "Giao nhanh (trong 2 giờ)";
    }

    @Override
    public long fee(long subtotal) {
        return 60_000;                                  // giao nhanh thì không có miễn phí
    }
}
```

Chạy lại. Ứng dụng **không lên**:

```text
APPLICATION FAILED TO START
Description:
Parameter 0 of constructor in com.example.shop.shipping.ShippingController required a single bean, but 2 were found:
	- express: defined in file [target/classes/com/example/shop/shipping/ExpressShippingPolicy.class]
	- standard: defined in file [target/classes/com/example/shop/shipping/StandardShippingPolicy.class]
Action:
Consider marking one of the beans as @Primary, updating the consumer to accept multiple beans, or using @Qualifier to identify the bean that should be consumed
```

Dịch: *"`ShippingController` cần **một** bean, nhưng tìm được **hai**: `express` và `standard`."* Spring gợi ý luôn ba cách: đánh dấu một cái là `@Primary`, cho phép nhận nhiều bean, hoặc dùng `@Qualifier` để chỉ đích danh.

Ta thử lần lượt cả ba, vì mỗi cách hợp với một tình huống.

### 2.2. Bước 2: `@Primary`, chọn mặc định

"Không ai nói gì thì dùng giao thường":

Trong `StandardShippingPolicy.java`, thay:

```java
@Component("standard")                                  // đặt tên bean là "standard"
```

thành:

```java
@Component("standard")
@Primary                                                // ai xin mà không chỉ rõ thì nhận cái này
```

Cần import thêm: `org.springframework.context.annotation.Primary`.

```http
GET http://localhost:8080/api/shipping/fee?subtotal=200000
```

**Trả về `200 OK`:**

```json
{"subtotal": 200000, "fee": 30000, "total": 230000}
```

Chạy được rồi, với phí của giao thường.

### 2.3. Bước 3: `@Qualifier`, chỉ đích danh

Một class khác **luôn luôn** cần giao nhanh, bất kể mặc định là gì:

```java
public ShippingController(@Qualifier("express") ShippingPolicy shippingPolicy) {
    this.shippingPolicy = shippingPolicy;
}
```

Trong `ShippingController.java`, thay:

```java
    public ShippingController(ShippingPolicy shippingPolicy) {      // (2)
```

thành:

```java
    public ShippingController(@Qualifier("express") ShippingPolicy shippingPolicy) {
```

Cần import thêm: `org.springframework.beans.factory.annotation.Qualifier`.

```http
GET http://localhost:8080/api/shipping/fee?subtotal=200000
```

**Trả về `200 OK`:**

```json
{"subtotal": 200000, "fee": 60000, "total": 260000}
```

`@Qualifier` mạnh hơn `@Primary`: đã gọi đúng tên thì không xét mặc định nữa.

Trả `ShippingController` và `StandardShippingPolicy` về như ở bước 1 (`Ctrl + Z`). Vì cả hai cách trên đều **chưa đúng** với bài toán của ta. Vì sao?

`@Primary` và `@Qualifier` chọn bean lúc **viết code**. Còn ở đây, **khách** mới là người chọn, lúc chương trình **đang chạy**, và mỗi khách chọn một kiểu.

### 2.4. Bước 4: xin tất cả, rồi tra theo tên

Khai báo một `Map<String, ShippingPolicy>`. Spring hiểu là: *"đưa tôi **mọi** bean kiểu này, khóa là tên bean"*.

Thêm cách giao thứ ba:

**Tạo file** `src/main/java/com/example/shop/shipping/PickupShippingPolicy.java`:

```java
package com.example.shop.shipping;

import org.springframework.stereotype.Component;

@Component("pickup")
public class PickupShippingPolicy implements ShippingPolicy {

    @Override
    public String label() {
        return "Nhận tại cửa hàng";
    }

    @Override
    public long fee(long subtotal) {
        return 0;
    }
}
```

Rồi một class chuyên lo việc chọn. Đây là `@Service` đầu tiên của project:

**Tạo file** `src/main/java/com/example/shop/shipping/ShippingService.java`:

```java
package com.example.shop.shipping;

import java.util.List;
import java.util.Map;

import org.springframework.stereotype.Service;

@Service
public class ShippingService {

    /** Một lựa chọn giao hàng, kèm phí đã tính cho đơn này. */
    public record ShippingOption(String method, String label, long fee) {
    }

    private final Map<String, ShippingPolicy> policies;             // {express=..., pickup=..., standard=...}

    public ShippingService(Map<String, ShippingPolicy> policies) {  // Spring gom hết vào đây
        this.policies = policies;
    }

    public long fee(String method, long subtotal) {
        ShippingPolicy policy = policies.get(method);
        if (policy == null) {
            throw new IllegalArgumentException("Không có cách giao hàng: " + method);
        }
        return policy.fee(subtotal);
    }

    public List<ShippingOption> options(long subtotal) {
        return policies.entrySet().stream()
                .map(e -> new ShippingOption(e.getKey(), e.getValue().label(), e.getValue().fee(subtotal)))
                .toList();
    }
}
```

Controller giờ chỉ nói chuyện với service, không biết gì về từng cách giao nữa:

**Sửa file** `src/main/java/com/example/shop/shipping/ShippingController.java`, nội dung đầy đủ:

```java
package com.example.shop.shipping;

import java.util.List;

import com.example.shop.shipping.ShippingService.ShippingOption;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class ShippingController {

    private final ShippingService shippingService;

    public ShippingController(ShippingService shippingService) {
        this.shippingService = shippingService;
    }

    record Quote(String method, long subtotal, long fee, long total) {
    }

    @GetMapping("/api/shipping/options")
    public List<ShippingOption> options(@RequestParam long subtotal) {
        return shippingService.options(subtotal);
    }

    @GetMapping("/api/shipping/fee")
    public Quote fee(@RequestParam long subtotal, @RequestParam(defaultValue = "standard") String method) {
        long fee = shippingService.fee(method, subtotal);
        return new Quote(method, subtotal, fee, subtotal + fee);
    }
}
```

```http
GET http://localhost:8080/api/shipping/options?subtotal=200000
```

**Trả về `200 OK`:**

```json
[
  {"method": "express", "label": "Giao nhanh (trong 2 giờ)", "fee": 60000},
  {"method": "pickup", "label": "Nhận tại cửa hàng", "fee": 0},
  {"method": "standard", "label": "Giao thường (2 đến 3 ngày)", "fee": 30000}
]
```

```http
GET http://localhost:8080/api/shipping/fee?subtotal=600000&method=express
```

**Trả về `200 OK`:**

```json
{"method": "express", "subtotal": 600000, "fee": 60000, "total": 660000}
```

**Dừng lại và nhìn thành quả.** Muốn thêm "giao bằng drone", bạn làm gì? Tạo **một** file `DroneShippingPolicy.java` có `@Component("drone")`. Không sửa `ShippingService`, không sửa controller, không có `if` nào. Danh sách lựa chọn tự dài ra. Cách thiết kế này có tên là **Strategy** ([bài Strategy](../../design-patterns/behavioral/01-strategy.md)), và DI làm cho nó gần như miễn phí.

### 2.5. Tóm lại: chọn cách nào?

| Tình huống | Dùng |
| :--- | :--- |
| Có một cái mặc định, thỉnh thoảng mới cần cái khác | `@Primary` cho cái mặc định |
| Class này **luôn** cần đúng cái kia | `@Qualifier("tên")` |
| Người dùng chọn lúc đang chạy | `Map<String, T>` |
| Cần chạy qua tất cả (ví dụ kiểm tra mọi luật) | `List<T>`, sắp thứ tự bằng `@Order` |

> Đào sâu: [Qualifier và Primary](../core/04-qualifier-and-primary.md).

---

## 3. Thực hành: đồng hồ dùng chung và ghi log

### 3.1. Bean `Clock`

Sau này đơn hàng cần ghi lúc đặt, báo cáo cần biết hôm nay là ngày nào. Nếu gọi `LocalDateTime.now()` khắp nơi thì không test được chuyện "đơn đặt hôm qua". Tạo một bean `Clock` để mọi nơi hỏi giờ **qua nó**:

**Tạo file** `src/main/java/com/example/shop/common/TimeConfig.java`:

```java
package com.example.shop.common;

import java.time.Clock;
import java.time.ZoneId;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class TimeConfig {

    @Bean
    public Clock clock() {
        return Clock.system(ZoneId.of("Asia/Ho_Chi_Minh"));      // giờ Việt Nam, dù máy chủ đặt ở đâu
    }
}
```

### 3.2. Báo cáo lúc khởi động

Ta muốn ngay khi ứng dụng sẵn sàng, in ra một dòng cho biết shop đang có những cách giao hàng nào. Spring có sẵn interface `ApplicationRunner`: bean nào cài đặt nó thì được gọi **một lần**, sau khi mọi thứ đã xong.

**Tạo file** `src/main/java/com/example/shop/common/StartupReport.java`:

```java
package com.example.shop.common;

import java.time.Clock;
import java.time.LocalDateTime;

import com.example.shop.shipping.ShippingService;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.stereotype.Component;

@Component
public class StartupReport implements ApplicationRunner {

    private static final Logger log = LoggerFactory.getLogger(StartupReport.class);

    private final ShippingService shippingService;
    private final Clock clock;

    public StartupReport(ShippingService shippingService, Clock clock) {
        this.shippingService = shippingService;
        this.clock = clock;
    }

    @Override
    public void run(ApplicationArguments args) {
        log.info("Mở cửa ngày {}, có {} cách giao hàng", LocalDateTime.now(clock).toLocalDate(),
                shippingService.options(0).size());
    }
}
```

```text
INFO  com.example.shop.ShopApplication : Started ShopApplication in 2.067 seconds (process running for 2.327)
INFO  com.example.shop.common.StartupReport : Mở cửa ngày 2026-12-28, có 3 cách giao hàng
```

### 3.3. Vì sao không dùng `System.out.println`?

Từ giờ project dùng **logger**. So sánh:

| | `System.out.println` | `log.info(...)` |
| :--- | :--- | :--- |
| Biết lúc nào, class nào in | Không | Có, tự thêm |
| Tắt bớt khi chạy thật | Phải xóa code | Đổi một dòng cấu hình |
| Phân mức quan trọng | Không | `debug`, `info`, `warn`, `error` |
| Ghi ra file | Tự làm | Có sẵn |

Dấu `{}` là chỗ trống, logger điền giá trị vào theo thứ tự. Đừng nối chuỗi bằng `+`: với `{}`, nếu mức đó đang tắt thì Java khỏi tốn công ghép chuỗi.

---

## 4. Một object cho mọi khách: cái bẫy lớn nhất

### 4.1. Singleton

Mặc định mỗi bean chỉ có **một** object cho cả ứng dụng. Tomcat thì phục vụ nhiều khách **cùng lúc**, mỗi khách một luồng. Vậy trăm khách cùng gọi vào **một** object `ShippingController`.

Có sao không? `ShippingController` của ta không sao cả. Nhìn lại nó: field duy nhất là `shippingService`, gán một lần lúc tạo rồi không ai sửa. Mọi thứ của từng khách (`subtotal`, `method`) nằm trong **tham số** và **biến cục bộ**, mà mỗi luồng có vùng nhớ riêng cho những thứ đó.

### 4.2. Thí nghiệm: ghi tên khách lên bảng nội quy

Thử viết giỏ hàng theo cách "tự nhiên" nhất:

**Tạo file** `src/main/java/com/example/shop/info/BadCartController.java`:

```java
package com.example.shop.info;

import java.util.ArrayList;
import java.util.List;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class BadCartController {

    private final List<String> cart = new ArrayList<>();          // SAI: một giỏ cho cả thế giới

    @GetMapping("/bad-cart/add")
    public List<String> add(@RequestParam String item) {
        cart.add(item);
        return cart;
    }
}
```

An thêm một bàn phím vào giỏ:

```http
GET http://localhost:8080/bad-cart/add?item=ban-phim-cua-An
```

**Trả về `200 OK`:**

```json
["ban-phim-cua-An"]
```

Bình, ở một máy khác, thêm con chuột:

```http
GET http://localhost:8080/bad-cart/add?item=chuot-cua-Binh
```

**Trả về `200 OK`:**

```json
["ban-phim-cua-An", "chuot-cua-Binh"]
```

**Bình nhìn thấy đồ của An.** Lúc bạn thử một mình trên máy thì mọi thứ chạy đúng tuyệt đối. Tới khi có hai khách thật mới lộ. Với bàn phím thì chỉ buồn cười, với địa chỉ nhà hay số điện thoại thì là sự cố nghiêm trọng.

![Một object controller phục vụ hai luồng: biến cục bộ thì mỗi luồng một bản riêng, field thì dùng chung nên lẫn vào nhau](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-04-singleton.png)

### 4.3. Quy tắc

> **Bean không được giữ dữ liệu của từng khách trong field.** Field chỉ dành cho những thứ dùng chung và không đổi: bean khác, cấu hình.

| Dữ liệu | Để ở đâu |
| :--- | :--- |
| Của **một request** (từ khóa tìm kiếm, mã sản phẩm) | Tham số, biến cục bộ |
| Của **một khách**, cần nhớ lâu (giỏ hàng, đơn hàng) | Database, hoặc phía trình duyệt |
| Dùng chung và **phải sửa** (bộ đếm) | Class an toàn với nhiều luồng như `AtomicInteger`, hoặc database |

### 4.4. Các scope khác

| Scope | Bao nhiêu object | Khi nào dùng |
| :--- | :--- | :--- |
| `singleton` | Một cho cả ứng dụng | Mặc định, gần như mọi lúc |
| `prototype` | Mỗi lần xin là một cái mới | Hiếm. Thường `new` bằng tay là đủ |
| `request` | Mỗi request một cái | Dữ liệu cần truyền qua nhiều lớp trong cùng một request |
| `session` | Mỗi phiên đăng nhập một cái | Web kiểu cũ có trang HTML phía máy chủ |

> Đào sâu: [Phạm vi của bean](../core/06-bean-scopes.md).

---

## 5. Vòng đời của một bean

### 5.1. Bốn thời điểm

```mermaid
flowchart LR
    A["1. Constructor<br/>nhận dependency"] --> B["2. @PostConstruct<br/>đã đủ đồ, chuẩn bị"]
    B --> C["3. Sống<br/>phục vụ mọi request"]
    C --> D["4. @PreDestroy<br/>dọn dẹp trước khi tắt"]
```

```java
import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.stereotype.Component;

@Component
class Warehouse {
    Warehouse() {
        System.out.println("1. constructor: warehouse is built");
    }

    @PostConstruct
    void open() {
        System.out.println("2. @PostConstruct: turn on the lights");
    }

    void work() {
        System.out.println("3. working");
    }

    @PreDestroy
    void close() {
        System.out.println("4. @PreDestroy: turn off the lights, lock the door");
    }
}

public class Main {
    public static void main(String[] args) {
        var box = new AnnotationConfigApplicationContext(Warehouse.class);
        box.getBean(Warehouse.class).work();
        box.close();                                    // trong Spring Boot, tắt ứng dụng là tự gọi
    }
}
```

**Kết quả:**

```text
1. constructor: warehouse is built
2. @PostConstruct: turn on the lights
3. working
4. @PreDestroy: turn off the lights, lock the door
```

### 5.2. Dùng cái nào cho việc gì?

| Muốn | Đặt ở |
| :--- | :--- |
| Gán dependency | Constructor |
| Chuẩn bị thứ chỉ **bean này** cần: đọc file, kiểm tra cấu hình | `@PostConstruct` |
| Làm một việc khi **cả ứng dụng** đã xong: in báo cáo, thêm dữ liệu mẫu | `ApplicationRunner` |
| Đóng file, trả kết nối | `@PreDestroy` |

**Vì sao không làm hết trong constructor?** Constructor nên nhanh và chỉ gán giá trị. Lúc đó những bean khác chưa chắc đã tạo xong, và các tính năng như transaction cũng chưa có hiệu lực (bài 15 giải thích vì sao).

> Đào sâu: [Vòng đời của bean](../core/07-bean-lifecycle.md).

---

## 6. Vòng lặp phụ thuộc

### 6.1. Trông như thế nào?

`A` cần `B`, `B` cần `A`. Bạn đã gặp ở bài tập cuối [bài 3](./03-ioc-and-di.md). Dựng thử trong project:

```java
@Service
public class InvoiceService {
    public InvoiceService(CustomerService customers) { ... }      // cần khách hàng để in tên
}

@Service
public class CustomerService {
    public CustomerService(InvoiceService invoices) { ... }       // cần hóa đơn để tính tổng đã mua
}
```

```text
WARN  ConfigServletWebServerApplicationContext : Exception encountered during context initialization - cancelling refresh attempt: org.springframework.beans.factory.UnsatisfiedDependencyException: Error creating bean with name 'customerService' defined in file [target/classes/com/example/shop/info/CustomerService.class]: Unsatisfied dependency expressed through constructor parameter 0: Error creating bean with name 'invoiceService' defined in file [target/classes/com/example/shop/info/InvoiceService.class]: Unsatisfied dependency expressed through constructor parameter 0: Error creating bean with name 'customerService': Requested bean is currently in creation: Is there an unresolvable circular reference or an asynchronous initialization dependency?
APPLICATION FAILED TO START
Description:
The dependencies of some of the beans in the application context form a cycle:
┌─────┐
|  customerService defined in file [target/classes/com/example/shop/info/CustomerService.class]
↑     ↓
|  invoiceService defined in file [target/classes/com/example/shop/info/InvoiceService.class]
└─────┘
Action:
Relying upon circular references is discouraged and they are prohibited by default. Update your application to remove the dependency cycle between beans. As a last resort, it may be possible to break the cycle automatically by setting spring.main.allow-circular-references to true.
```

Spring vẽ hẳn ra vòng lặp cho bạn thấy.

### 6.2. Gỡ bằng cách nào?

Vòng lặp gần như luôn là dấu hiệu **chia việc chưa đúng**. Cách gỡ tốt nhất là tách phần cả hai cùng cần ra một class thứ ba:

```mermaid
flowchart LR
    subgraph Trước
        A1[InvoiceService] --> B1[CustomerService]
        B1 --> A1
    end
    subgraph Sau
        A2[InvoiceService] --> C2[PurchaseHistory]
        B2[CustomerService] --> C2
    end
```

Trên mạng có cách thêm `@Lazy` hoặc bật cấu hình cho phép vòng lặp. Chúng làm lỗi **biến mất**, không làm vấn đề biến mất. Chỉ dùng tạm khi chưa kịp sửa code cũ.

---

## 7. Nhìn lại project

```text
src/main/java/com/example/shop/
├── common/
│   ├── StartupReport.java           # mới, chạy một lần khi đã sẵn sàng
│   └── TimeConfig.java              # mới, bean Clock
├── info/
│   └── InfoController.java
├── shipping/
│   ├── ExpressShippingPolicy.java   # mới, bean "express"
│   ├── PickupShippingPolicy.java    # mới, bean "pickup"
│   ├── ShippingController.java      # sửa
│   ├── ShippingPolicy.java          # sửa, thêm label()
│   ├── ShippingService.java         # mới, chọn cách giao theo tên
│   └── StandardShippingPolicy.java  # sửa, bean "standard"
└── ShopApplication.java
```

Vẽ các bean và ai cần ai:

```mermaid
flowchart TD
    SC[shippingController] --> SS[shippingService]
    SS --> S[standard]
    SS --> E[express]
    SS --> P[pickup]
    R[startupReport] --> SS
    R --> C[clock]
    I[infoController]
```

Đọc hình từ dưới lên là ra thứ tự Spring tạo chúng.

```bash
git add .
git commit -m "Bài 4: ba cách giao hàng, Clock, báo cáo khởi động"
```

---

## 8. Đoán kết quả

### 8.1. Gọi `clock()` hai lần

```java
@Configuration
class DemoConfig {
    @Bean
    Clock clock() {
        System.out.println("tạo clock");
        return Clock.systemUTC();
    }

    @Bean
    String first() {
        return "A " + clock();
    }

    @Bean
    String second() {
        return "B " + clock();
    }
}
```

Dòng `tạo clock` in ra mấy lần?

<details>
<summary><b>Xem đáp án</b></summary>

**Một lần**, dù trong code có ba lần gọi. Class có `@Configuration` được Spring thay bằng một bản đặc biệt: gọi `clock()` trong đó thì nó kiểm tra hộp trước, có rồi thì trả về cái cũ. Nhờ vậy luật "một bean một object" vẫn đúng. (Cách Spring "thay bằng bản đặc biệt" chính là **proxy**, bài 15 sẽ mở ra xem.)

</details>

### 8.2. Khách gõ sai tên

Gọi `/api/shipping/fee?subtotal=100000&method=rocket`. Khách nhận được mã gì?

<details>
<summary><b>Xem đáp án</b></summary>

**500**, lỗi máy chủ. `ShippingService` ném `IllegalArgumentException`, không ai xử lý, nên Spring coi là máy chủ hỏng. Nhưng đây là lỗi **của khách**, đáng ra phải là 400 kèm lời giải thích. Ghi nhớ món nợ này, bài 12 sẽ trả.

</details>

### 8.3. `@Primary` hay `@Qualifier`?

`standard` có `@Primary`. Constructor ghi `@Qualifier("pickup") ShippingPolicy policy`. Nhận được ai?

<details>
<summary><b>Xem đáp án</b></summary>

**pickup.** Đã chỉ đích danh thì mặc định không còn ý nghĩa. `@Primary` chỉ dùng khi không ai nói gì.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `required a single bean, but 2 were found` | Nhiều bean cùng kiểu | Mục 2.5 |
| Khách này thấy dữ liệu của khách kia | Giữ dữ liệu trong field của bean | Chuyển sang tham số, biến cục bộ, database |
| `The dependencies of some of the beans form a cycle` | Vòng lặp phụ thuộc | Tách class thứ ba |
| `@Bean` đặt trong class thường, không có `@Configuration` | Phương thức gọi nhau tạo ra object mới mỗi lần | Thêm `@Configuration` |
| `ConflictingBeanDefinitionException` | Hai class trùng tên ở hai package | Đặt tên bean khác nhau: `@Component("tenKhac")` |
| `@Qualifier("Express")` không tìm thấy | Tên bean phân biệt chữ hoa, chữ thường | Ghi đúng `"express"` |
| `@PostConstruct` không chạy | Object do bạn `new`, không phải bean | Để Spring tạo |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **Khai báo bean:** nhãn trên class của mình, `@Bean` trên phương thức cho class của người khác.
> - `@Service`, `@Repository`, `@Controller` đều là `@Component`, khác ở ý nghĩa và vài tính năng thêm.
> - **Nhiều bean cùng kiểu:** `@Primary` cho mặc định, `@Qualifier` chỉ đích danh, `Map<String, T>` để chọn lúc chạy.
> - Mặc định bean là **singleton**: một object cho mọi khách. **Không giữ dữ liệu của từng khách trong field.**
> - **Vòng đời:** constructor, `@PostConstruct`, phục vụ, `@PreDestroy`. Việc lúc cả ứng dụng sẵn sàng thì dùng `ApplicationRunner`.
> - **Vòng lặp phụ thuộc** là dấu hiệu chia việc sai, hãy tách ra.
> - Dùng **logger**, không dùng `System.out.println`.

**Trả lời phỏng vấn trong 30 giây:** *"Bean là object do Spring container tạo và quản lý. Em khai báo bằng @Component và các stereotype cho class của mình, hoặc @Bean trong class @Configuration cho class của thư viện. Mặc định scope là singleton, nghĩa là một object phục vụ mọi request ở nhiều luồng, nên bean phải stateless, không giữ dữ liệu người dùng trong field. Khi có nhiều bean cùng kiểu, em dùng @Primary, @Qualifier, hoặc inject Map để chọn theo tên lúc runtime."*

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước rồi mới mở gợi ý. Cách của bạn khác lời giải mà chạy đúng thì vẫn đúng.

### 11.1. Dễ: Thêm một cách giao

Thêm "Giao tiết kiệm (5 đến 7 ngày)", mã `saver`, phí 15.000, miễn phí cho đơn từ 200.000. Đếm số file phải **sửa**.

<details>
<summary><b>Gợi ý</b></summary>

Số đó là 0.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/shipping/SaverShippingPolicy.java`:

```java
package com.example.shop.shipping;

import org.springframework.stereotype.Component;

@Component("saver")
public class SaverShippingPolicy implements ShippingPolicy {

    @Override
    public String label() {
        return "Giao tiết kiệm (5 đến 7 ngày)";
    }

    @Override
    public long fee(long subtotal) {
        return subtotal >= 200_000 ? 0 : 15_000;
    }
}
```

```http
GET http://localhost:8080/api/shipping/options?subtotal=100000
```

**Trả về `200 OK`:**

```json
[
  {"method": "express", "label": "Giao nhanh (trong 2 giờ)", "fee": 60000},
  {"method": "pickup", "label": "Nhận tại cửa hàng", "fee": 0},
  {"method": "saver", "label": "Giao tiết kiệm (5 đến 7 ngày)", "fee": 15000},
  {"method": "standard", "label": "Giao thường (2 đến 3 ngày)", "fee": 30000}
]
```

Một file mới, không file nào phải sửa. Các bài sau dùng ba cách ban đầu, nên thử xong bạn có thể giữ hoặc bỏ đều được.

</details>

### 11.2. Vừa: Dây chuyền kiểm tra

Trước khi nhận đơn, cửa hàng muốn chạy qua một loạt **luật**: đơn phải từ 20.000 trở lên, đơn không quá 50 triệu. Tuần nào cũng có thể thêm luật mới. Thiết kế bằng `List<OrderRule>`, và địa chỉ `/api/rules/check?subtotal=...` trả về danh sách lỗi.

<details>
<summary><b>Gợi ý</b></summary>

Interface `OrderRule` có `Optional<String> check(long subtotal)`: trả về lời nhắn nếu vi phạm. Khai báo `List<OrderRule>` ở constructor, Spring gom hết.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/rule/OrderRule.java`:

```java
package com.example.shop.rule;

import java.util.Optional;

public interface OrderRule {

    /** Trả về lời nhắn nếu vi phạm, rỗng nếu ổn. */
    Optional<String> check(long subtotal);
}
```

**Tạo file** `src/main/java/com/example/shop/rule/RuleConfig.java`:

```java
package com.example.shop.rule;

import java.util.Optional;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.annotation.Order;

@Configuration
public class RuleConfig {

    @Bean
    @Order(1)
    public OrderRule minimumRule() {                                  // luật ngắn thì viết lambda, khỏi cần class riêng
        return subtotal -> subtotal < 20_000 ? Optional.of("Đơn tối thiểu 20.000 đồng") : Optional.empty();
    }

    @Bean
    @Order(2)
    public OrderRule maximumRule() {
        return subtotal -> subtotal > 50_000_000 ? Optional.of("Đơn quá lớn, vui lòng gọi cửa hàng") : Optional.empty();
    }
}
```

**Tạo file** `src/main/java/com/example/shop/rule/RuleController.java`:

```java
package com.example.shop.rule;

import java.util.List;
import java.util.Optional;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class RuleController {

    private final List<OrderRule> rules;

    public RuleController(List<OrderRule> rules) {
        this.rules = rules;
    }

    @GetMapping("/api/rules/check")
    public List<String> check(@RequestParam long subtotal) {
        return rules.stream().map(rule -> rule.check(subtotal)).flatMap(Optional::stream).toList();
    }
}
```

```http
GET http://localhost:8080/api/rules/check?subtotal=5000
```

**Trả về `200 OK`:**

```json
["Đơn tối thiểu 20.000 đồng"]
```

```http
GET http://localhost:8080/api/rules/check?subtotal=300000
```

**Trả về `200 OK`:**

```json
[]
```

`@Order` quyết định thứ tự trong `List`. Đây cũng là dịp thấy `@Bean` tạo **nhiều** bean cùng kiểu trong một class.

</details>

### 11.3. Khó: Bộ đếm có chủ

Sửa `BadCartController` ở mục 4.2 cho đúng mà **chưa** dùng database: mỗi khách gửi kèm tham số `customer`, và chỉ thấy giỏ của mình. Nhiều khách, nhiều luồng cùng lúc vẫn phải đúng.

<details>
<summary><b>Gợi ý</b></summary>

Một `Map` từ tên khách tới giỏ. Cả `Map` lẫn danh sách bên trong đều phải an toàn với nhiều luồng ([ConcurrentHashMap](../../java-core/multithreading/08-concurrent-utilities.md)). Và đừng trả thẳng danh sách gốc ra ngoài.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/info/CartController.java`:

```java
package com.example.shop.info;

import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CopyOnWriteArrayList;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class CartController {

    private final Map<String, List<String>> carts = new ConcurrentHashMap<>();       // tên khách -> giỏ

    @GetMapping("/cart/add")
    public List<String> add(@RequestParam String customer, @RequestParam String item) {
        List<String> cart = carts.computeIfAbsent(customer, name -> new CopyOnWriteArrayList<>());
        cart.add(item);
        return List.copyOf(cart);
    }
}
```

```http
GET http://localhost:8080/cart/add?customer=An&item=ban-phim
```

**Trả về `200 OK`:**

```json
["ban-phim"]
```

```http
GET http://localhost:8080/cart/add?customer=Binh&item=chuot
```

**Trả về `200 OK`:**

```json
["chuot"]
```

Đúng rồi, nhưng vẫn còn ba vấn đề: tắt máy là mất hết; `Map` cứ phình ra mãi; và ai cũng có thể gõ `customer=An` để xem giỏ của An. Database (bài 9) chữa hai cái đầu, đăng nhập (bài 16) chữa cái cuối.

</details>

---

## 12. Câu hỏi ôn tập

### Khai báo

<details>
<summary><b>Câu 1:</b> Bean là gì?</summary>

Là object do Spring container tạo ra, nối dây và quản lý suốt vòng đời của nó.

</details>

<details>
<summary><b>Câu 2:</b> Có mấy cách khai báo bean?</summary>

Hai cách chính: dán nhãn như `@Component` lên class, hoặc viết phương thức `@Bean` trong một class `@Configuration`.

</details>

<details>
<summary><b>Câu 3:</b> Khi nào dùng <code>@Bean</code> thay vì <code>@Component</code>?</summary>

Khi class thuộc thư viện nên không dán nhãn lên được, hoặc khi việc tạo object cần tính toán.

</details>

<details>
<summary><b>Câu 4:</b> <code>@Service</code> khác <code>@Component</code> thế nào?</summary>

Về kỹ thuật gần như không khác. Nó cho người đọc biết class này chứa luật nghiệp vụ.

</details>

<details>
<summary><b>Câu 5:</b> <code>@Repository</code> có thêm tính năng gì?</summary>

Lỗi riêng của từng loại database được đổi thành bộ lỗi chung của Spring.

</details>

<details>
<summary><b>Câu 6:</b> Tên mặc định của bean là gì?</summary>

Với class là tên class viết thường chữ đầu, với `@Bean` là tên phương thức.

</details>

<details>
<summary><b>Câu 7:</b> Spring quét class từ đâu?</summary>

Từ package của class có `@SpringBootApplication` trở xuống.

</details>

### Nhiều bean cùng kiểu

<details>
<summary><b>Câu 8:</b> Có hai bean cùng kiểu mà constructor chỉ xin một thì sao?</summary>

Ứng dụng không khởi động, báo tìm thấy hai trong khi cần một.

</details>

<details>
<summary><b>Câu 9:</b> <code>@Primary</code> dùng khi nào?</summary>

Khi có một bean nên được chọn mặc định lúc không ai chỉ định.

</details>

<details>
<summary><b>Câu 10:</b> <code>@Qualifier</code> dùng khi nào?</summary>

Khi class này luôn cần đúng một bean cụ thể, chỉ theo tên.

</details>

<details>
<summary><b>Câu 11:</b> <code>@Primary</code> và <code>@Qualifier</code> cùng có thì ai thắng?</summary>

`@Qualifier`, vì đã chỉ đích danh.

</details>

<details>
<summary><b>Câu 12:</b> Khai báo <code>Map&lt;String, ShippingPolicy&gt;</code> ở constructor thì nhận được gì?</summary>

Mọi bean kiểu đó, với khóa là tên bean.

</details>

<details>
<summary><b>Câu 13:</b> Khi người dùng chọn cách làm lúc đang chạy thì nên dùng cách nào?</summary>

Nhận `Map` rồi tra theo tên, vì `@Primary` và `@Qualifier` đã cố định từ lúc viết code.

</details>

<details>
<summary><b>Câu 14:</b> Muốn thêm một cách giao hàng mới trong project thì phải sửa những file nào?</summary>

Không sửa file nào, chỉ thêm một class cài đặt `ShippingPolicy` có `@Component`.

</details>

### Scope

<details>
<summary><b>Câu 15:</b> Scope mặc định của bean là gì?</summary>

Singleton: một object cho cả ứng dụng, dùng chung cho mọi request.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao giữ giỏ hàng trong field của controller là sai?</summary>

Mọi khách dùng chung một object nên giỏ của người này lẫn vào giỏ của người kia.

</details>

<details>
<summary><b>Câu 17:</b> Bean stateless là gì?</summary>

Là bean không ghi nhớ dữ liệu của từng khách, field chỉ chứa bean khác và cấu hình không đổi.

</details>

<details>
<summary><b>Câu 18:</b> Biến cục bộ trong phương thức của bean có bị lẫn giữa các khách không?</summary>

Không. Mỗi luồng có vùng nhớ riêng cho biến cục bộ và tham số.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao lỗi dữ liệu dùng chung khó phát hiện khi tự thử?</summary>

Vì chỉ có một mình bạn dùng. Phải có hai khách cùng lúc mới lộ ra.

</details>

<details>
<summary><b>Câu 20:</b> Scope <code>prototype</code> nghĩa là gì?</summary>

Mỗi lần xin là một object mới.

</details>

### Vòng đời

<details>
<summary><b>Câu 21:</b> Kể các thời điểm chính trong vòng đời bean.</summary>

Constructor, `@PostConstruct`, phục vụ, rồi `@PreDestroy` khi tắt.

</details>

<details>
<summary><b>Câu 22:</b> <code>@PostConstruct</code> khác constructor ở điểm nào?</summary>

Nó chạy sau khi bean đã được tiêm đủ mọi thứ, hợp để chuẩn bị dữ liệu hoặc kiểm tra cấu hình.

</details>

<details>
<summary><b>Câu 23:</b> <code>ApplicationRunner</code> dùng để làm gì?</summary>

Chạy một việc đúng một lần khi cả ứng dụng đã sẵn sàng, như in báo cáo hay thêm dữ liệu mẫu.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao nên có bean <code>Clock</code> thay vì gọi <code>LocalDateTime.now()</code>?</summary>

Để khi kiểm thử thay được bằng đồng hồ giả, và để thống nhất múi giờ cả ứng dụng.

</details>

<details>
<summary><b>Câu 25:</b> Trong class <code>@Configuration</code>, gọi phương thức <code>@Bean</code> hai lần có tạo ra hai object không?</summary>

Không. Spring chặn lời gọi và trả về bean đã có.

</details>

### Vòng lặp và log

<details>
<summary><b>Câu 26:</b> Vòng lặp phụ thuộc là gì?</summary>

Bean A cần B, B lại cần A, nên không cái nào tạo trước được.

</details>

<details>
<summary><b>Câu 27:</b> Nên gỡ vòng lặp thế nào?</summary>

Tách phần cả hai cùng cần ra một class thứ ba. Dùng `@Lazy` chỉ là che đi.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao dùng logger thay cho <code>System.out.println</code>?</summary>

Có sẵn thời gian, tên class, mức quan trọng, tắt bớt được bằng cấu hình và ghi được ra file.

</details>

<details>
<summary><b>Câu 29:</b> Dấu <code>{}</code> trong <code>log.info("... {}", x)</code> là gì?</summary>

Chỗ trống để logger điền giá trị vào, chỉ ghép chuỗi khi mức log đó đang bật.

</details>

<details>
<summary><b>Câu 30:</b> Hai class trùng tên ở hai package khác nhau thì sao?</summary>

Trùng tên bean nên Spring báo lỗi, phải đặt tên khác cho một trong hai.

</details>

---

| [« Bài 3: IoC và DI](./03-ioc-and-di.md) | [Về đầu trang](#bài-4-bean-từ-a-tới-z-beans-in-depth) | [Bài 5: Tự cấu hình »](./05-auto-configuration.md) |
| :--- | :---: | ---: |
