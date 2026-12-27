# Bài 17: Việc chạy nền, hẹn giờ, cache và ảnh (Background Work)

> **Spring Boot · Căn bản · Bài 17/20**
>
> Khách bấm Đặt hàng rồi phải ngồi nhìn vòng xoay ba giây, chỉ vì máy chủ đang bận... gửi thư. Bài này dạy cách làm những việc **không cần khách chờ**: gửi thư sau khi đơn đã chắc chắn được lưu, tự hủy đơn bị bỏ quên lúc nửa đêm, nhớ sẵn những thứ hỏi đi hỏi lại, và cho An tải ảnh sản phẩm lên. Bốn việc khác nhau, chung một câu hỏi: *cái gì phải làm ngay, cái gì để sau được?*

**Sau bài này bạn sẽ nắm được:**

- [x] Tách việc phụ ra khỏi việc chính bằng sự kiện
- [x] Chỉ gửi thư **sau khi** transaction đã commit
- [x] Chạy việc ở thread khác bằng `@Async`
- [x] Hẹn giờ bằng `@Scheduled`, tự hủy đơn bỏ quên
- [x] Dùng cache đúng chỗ, biết lúc nào phải xóa
- [x] Nhận file tải lên một cách an toàn

**Bản đồ bài học:**

```mermaid
mindmap
  root((Để sau cũng được))
    Sự kiện
      Báo tin rồi đi tiếp
      Sau khi commit
    Bất đồng bộ
      Thread khác
      Mang theo mã theo dõi
      Tắt máy êm đẹp
    Hẹn giờ
      Cứ mỗi X phút
      Đúng giờ cron
      Nhiều máy chủ
    Cache
      Nhớ sẵn
      Hết hạn
      Xóa khi đổi
    Tải ảnh
      Không tin tên file
      Giới hạn cỡ
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Nhìn con số mili giây trong log của `RequestLogFilter` trước và sau mỗi bước. Đó là thứ khách cảm nhận được.
> 2. Để ý **tên thread** ở mục 4. Thấy tên khác là hiểu bất đồng bộ.
> 3. Khi dạy, hỏi lớp trước khi cho xem code: "Gửi thư trước hay sau khi commit? Nếu trước mà commit hỏng thì sao? Nếu sau mà gửi hỏng thì sao?"

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 13: Transaction](./13-orders-and-transactions.md), [Bài 15: Proxy](./15-filters-and-aop.md), [Thread](../../java-core/multithreading/01-threads.md).
>
> **Về kết quả trong bài:** mọi lệnh và mọi kết quả đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, MySQL 8. Việc gửi thư trong bài được **giả lập** bằng cách ghi ra log và chờ hai giây, để bạn học mà không cần máy chủ thư.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, project đang ở đâu](#trước-khi-bắt-đầu)**

1. [Việc nào khách phải chờ?](#1-việc-nào-khách-phải-chờ)
2. [Gửi thư kiểu ngây thơ](#2-gửi-thư-kiểu-ngây-thơ)
3. [Sự kiện: báo tin rồi đi tiếp](#3-sự-kiện-báo-tin-rồi-đi-tiếp)
4. [@Async: giao cho người khác](#4-async-giao-cho-người-khác)
5. [@Scheduled: hẹn giờ](#5-scheduled-hẹn-giờ)
6. [Cache: đừng hỏi lại điều vừa biết](#6-cache-đừng-hỏi-lại-điều-vừa-biết)
7. [Ảnh sản phẩm](#7-ảnh-sản-phẩm)
8. [Nhìn lại và lưu](#8-nhìn-lại-và-lưu)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Khách trả tiền xong, An nói: "Anh chờ em viết thư cảm ơn nhé," rồi ngồi viết, dán phong bì, đi ra bưu điện, về, rồi mới đưa hàng cho khách. Hàng người phía sau dài ra tận cửa.

An đổi cách. Bán xong, An thả một mẩu giấy vào **khay việc sau quầy**: "đơn 58, gửi thư cảm ơn", rồi tiếp khách kế tiếp. Hà ngồi phía sau nhặt giấy lên làm.

Có ba bài học An rút ra sau vài lần sai:

- Chỉ thả giấy **sau khi** khách đã trả tiền xong. Có lần thả sớm, khách đổi ý, thư cảm ơn vẫn được gửi.
- Mỗi tối, Hà đi một vòng: đơn nào đặt cả ngày mà không ai xác nhận thì **hủy, trả hàng về kệ**.
- Bảng giá danh mục khách hỏi suốt ngày, thì **dán lên tường**, đừng lần nào cũng vào kho xem.

![An thả giấy việc vào khay phía sau quầy cho Hà làm, trên tường dán bảng danh mục, đồng hồ hẹn giờ cho vòng kiểm tra buổi tối](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-17-story.png)

Khay việc là **sự kiện và `@Async`**. Vòng kiểm tra buổi tối là **`@Scheduled`**. Bảng dán tường là **cache**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Event** (sự kiện) | Object báo "chuyện này vừa xảy ra" | Mẩu giấy thả vào khay |
| **Listener** | Phương thức chạy khi có sự kiện | Hà nhặt giấy lên làm |
| **Asynchronous** (bất đồng bộ) | Giao việc rồi đi tiếp, không chờ kết quả | An tiếp khách kế tiếp |
| **Thread pool** | Nhóm thread có sẵn để giao việc | Số người ngồi sau quầy |
| **Cron** | Cách viết lịch lặp lại | "8 giờ sáng mỗi ngày" |
| **Cache** | Bản sao để gần, lấy nhanh | Bảng dán trên tường |
| **TTL** | Thời gian một bản cache còn dùng được | "Bảng này đúng tới hết hôm nay" |
| **Evict** | Xóa khỏi cache | Gỡ bảng cũ xuống |

### Project đang ở đâu?

| | |
| :--- | :--- |
| **Trước bài này** | Mọi việc làm hết trong lúc khách chờ |
| **Sau bài này** | Thư gửi ngầm, đơn bỏ quên tự hủy, danh mục được nhớ sẵn, sản phẩm có ảnh |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4 | Gửi thư đúng lúc mà không bắt khách chờ |
| **Lần hai** | 5, 6, 7 | Hẹn giờ, cache, tải ảnh |
| **Khi ôn phỏng vấn** | 3, 4, 6, 9 | Trả lời câu hỏi về sự kiện, `@Async`, cache |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành).

---

## 1. Việc nào khách phải chờ?

Khi khách đặt hàng, có một loạt việc. Hỏi hai câu cho mỗi việc: *hỏng thì đơn có còn ý nghĩa không? Khách có cần kết quả ngay không?*

| Việc | Hỏng thì đơn còn ý nghĩa? | Khách cần ngay? | Làm lúc nào |
| :--- | :---: | :---: | :--- |
| Trừ kho | Không | Có | **Trong** transaction |
| Ghi đơn | Không | Có | **Trong** transaction |
| Gửi thư xác nhận | Còn | Không | **Sau**, chạy nền |
| Báo cho kho đóng gói | Còn | Không | **Sau**, chạy nền |
| Cộng điểm thành viên | Còn | Không | **Sau**, chạy nền |

Hai dòng đầu bạn đã làm ở bài 13. Bài này lo phần còn lại.

---

## 2. Gửi thư kiểu ngây thơ

### 2.1. Bước 1: người gửi thư

Tạo package `notification`. Ta viết một **interface** trước, vì cách gửi thật sẽ thay đổi:

**Tạo file** `src/main/java/com/example/shop/notification/Mailer.java`:

```java
package com.example.shop.notification;

public interface Mailer {

    void send(String to, String subject, String body);
}
```

**Tạo file** `src/main/java/com/example/shop/notification/LogMailer.java`:

```java
package com.example.shop.notification;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

/** Giả làm máy chủ thư: chờ hai giây rồi ghi ra log. */
@Component
public class LogMailer implements Mailer {

    private static final Logger log = LoggerFactory.getLogger("MAIL");

    @Override
    public void send(String to, String subject, String body) {
        try {
            Thread.sleep(2000);                                 // máy chủ thư thật cũng hay chậm như vậy
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            return;
        }
        log.info("Gửi tới {}: {} | {}", to, subject, body);
    }
}
```

Muốn gửi thư thật, viết một class khác cài đặt `Mailer` bằng `JavaMailSender` ([bài Email](../advanced/09-files-email-and-external-apis.md)). Không nơi nào khác phải sửa.

### 2.2. Bước 2: gọi thẳng trong `place`

Trong `OrderService.java`, thay:

```java
    private final Clock clock;
    private final UserRepository users;

    public OrderService(OrderRepository orders, ProductRepository products, ShippingService shipping, Clock clock,
                        UserRepository users) {
        this.users = users;
```

thành:

```java
    private final Clock clock;
    private final UserRepository users;
    private final Mailer mailer;

    public OrderService(OrderRepository orders, ProductRepository products, ShippingService shipping, Clock clock,
                        UserRepository users, Mailer mailer) {
        this.mailer = mailer;
        this.users = users;
```

Cần import thêm: `com.example.shop.notification.Mailer`.

Trong `OrderService.java`, thay:

```java
        log.info("Đơn {}: {} món, {} đồng", order.getId(), order.getItems().size(), order.getTotal());
```

thành:

```java
        log.info("Đơn {}: {} món, {} đồng", order.getId(), order.getItems().size(), order.getTotal());
        mailer.send(order.getUser().getEmail(), "Đã nhận đơn " + order.getId(), "Tổng tiền " + order.getTotal());
```

Thêm vào `Order.java`, ngay trước `public String getCustomerName()`:

```java
    public User getUser() {
        return user;
    }
```

Đăng nhập bằng tài khoản Bình rồi đặt một cái chuột:

```text
INFO  [491b7640] com.example.shop.order.OrderService : Đơn 8: 1 món, 690000 đồng
INFO  [491b7640] MAIL : Gửi tới binh@shop.vn: Đã nhận đơn 8 | Tổng tiền 690000
INFO  [491b7640] com.example.shop.web.RequestLogFilter : POST /api/orders -> 201 (2207 ms)
```

Khách chờ hơn **hai giây**. Nhưng chậm chưa phải điều tệ nhất:

1. Suốt hai giây đó, transaction **vẫn mở**: dòng sản phẩm bị khóa, không ai khác mua được món đó, và một kết nối trong pool bị giam.
2. Thư gửi xong rồi mới commit. Lỡ commit thất bại thì khách nhận được thư "Đã nhận đơn 8" cho một đơn **không tồn tại**.
3. Máy chủ thư hỏng, ném exception, thì cả đơn hàng bị hủy theo. Mất một khách chỉ vì không gửi được lời cảm ơn.

Trả code về như trước khi làm bước 2.

---

## 3. Sự kiện: báo tin rồi đi tiếp

### 3.1. Ý tưởng

`OrderService` không cần biết có ai gửi thư. Nó chỉ **loan báo**: "vừa có đơn hàng mới". Ai quan tâm thì tự nghe:

```mermaid
flowchart LR
    O["OrderService"] -- "OrderPlaced" --> P(("ApplicationEventPublisher"))
    P --> A["Gửi thư"]
    P --> B["Báo cho kho"]
    P --> C["Cộng điểm"]
```

Thêm việc mới thì thêm một người nghe, không đụng vào `OrderService`. Đây là [mẫu Observer](../../design-patterns/behavioral/02-observer.md), và Spring làm sẵn cho bạn.

### 3.2. Bước 1: sự kiện

**Tạo file** `src/main/java/com/example/shop/order/OrderPlaced.java`:

```java
package com.example.shop.order;

/** Vừa có một đơn mới. Chứa đủ thông tin để người nghe khỏi phải hỏi lại database. */
public record OrderPlaced(Long orderId, String email, String customerName, long total) {
}
```

### 3.3. Bước 2: loan báo

Trong `OrderService.java`, thay:

```java
    private final Clock clock;
    private final UserRepository users;

    public OrderService(OrderRepository orders, ProductRepository products, ShippingService shipping, Clock clock,
                        UserRepository users) {
        this.users = users;
```

thành:

```java
    private final Clock clock;
    private final UserRepository users;
    private final ApplicationEventPublisher events;

    public OrderService(OrderRepository orders, ProductRepository products, ShippingService shipping, Clock clock,
                        UserRepository users, ApplicationEventPublisher events) {
        this.events = events;
        this.users = users;
```

Cần import thêm: `org.springframework.context.ApplicationEventPublisher`.

Trong `OrderService.java`, thay:

```java
        log.info("Đơn {}: {} món, {} đồng", order.getId(), order.getItems().size(), order.getTotal());
```

thành:

```java
        log.info("Đơn {}: {} món, {} đồng", order.getId(), order.getItems().size(), order.getTotal());
        events.publishEvent(new OrderPlaced(order.getId(), order.getUser().getEmail(), order.getCustomerName(),
                order.getTotal()));
```

Thêm vào `Order.java`, ngay trước `public String getCustomerName()`:

```java
    public User getUser() {
        return user;
    }
```

### 3.4. Bước 3: người nghe

**Tạo file** `src/main/java/com/example/shop/notification/OrderMailListener.java`:

```java
package com.example.shop.notification;

import com.example.shop.order.OrderPlaced;
import org.springframework.stereotype.Component;
import org.springframework.transaction.event.TransactionPhase;
import org.springframework.transaction.event.TransactionalEventListener;

@Component
public class OrderMailListener {

    private final Mailer mailer;

    public OrderMailListener(Mailer mailer) {
        this.mailer = mailer;
    }

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)      // chỉ khi đơn đã được lưu thật
    public void onOrderPlaced(OrderPlaced event) {
        mailer.send(event.email(), "Đã nhận đơn " + event.orderId(),
                "Chào " + event.customerName() + ", tổng tiền " + event.total() + " đồng");
    }
}
```

Có hai loại người nghe:

| Nhãn | Chạy lúc nào |
| :--- | :--- |
| `@EventListener` | **Ngay lập tức**, giữa chừng transaction. Exception ở đây làm hỏng luôn đơn |
| `@TransactionalEventListener` | Đợi transaction **commit xong**. Rollback thì không chạy, sự kiện bị bỏ |

```text
INFO  [aba1e6e6] com.example.shop.order.OrderService : Đơn 8: 1 món, 690000 đồng
INFO  [aba1e6e6] MAIL : Gửi tới binh@shop.vn: Đã nhận đơn 8 | Chào Bình, tổng tiền 690000 đồng
INFO  [aba1e6e6] com.example.shop.web.RequestLogFilter : POST /api/orders -> 201 (2276 ms)
```

Vấn đề số 2 và số 3 đã hết: không còn thư cho đơn ma, thư hỏng cũng không làm mất đơn. Nhưng khách **vẫn chờ hai giây**, vì người nghe chạy trên cùng một thread. Còn một bước nữa.

---

## 4. `@Async`: giao cho người khác

### 4.1. Bước 1: bật và gắn nhãn

**Tạo file** `src/main/java/com/example/shop/common/BackgroundConfig.java`:

```java
package com.example.shop.common;

import java.util.Map;

import org.slf4j.MDC;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.task.TaskDecorator;
import org.springframework.scheduling.annotation.EnableAsync;

@Configuration
@EnableAsync                                                    // không có dòng này thì @Async chỉ là lời ghi chú
public class BackgroundConfig {

    /** Mang mã theo dõi của request sang thread chạy nền. */
    @Bean
    TaskDecorator keepRequestId() {
        return task -> {
            Map<String, String> context = MDC.getCopyOfContextMap();        // chạy ở thread của request
            return () -> {                                                  // chạy ở thread nền
                if (context != null) {
                    MDC.setContextMap(context);
                }
                try {
                    task.run();
                } finally {
                    MDC.clear();
                }
            };
        };
    }
}
```

MDC gắn với thread (bài 15), sang thread khác là mất. `TaskDecorator` là chỗ để gói thêm hành lý trước khi giao việc. Spring Boot tự nhận bean này.

Trong `OrderMailListener.java`, thay:

```java
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)      // chỉ khi đơn đã được lưu thật
```

thành:

```java
    @Async                                                                  // ở một thread khác
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)      // chỉ khi đơn đã được lưu thật
```

Cần import thêm: `org.springframework.scheduling.annotation.Async`.

Trong `application.yml`, thêm vào nhóm `spring`:

```yaml
  task:
    execution:
      pool:
        core-size: 4              # bốn người làm việc sau quầy
        queue-capacity: 100       # khay chứa tối đa 100 mẩu giấy
      shutdown:
        await-termination: true   # tắt máy thì chờ làm nốt việc đang dở
        await-termination-period: 30s
```

`queue-capacity` mặc định gần như **vô hạn**: việc đổ vào nhanh hơn làm thì khay cứ dài mãi cho tới khi hết bộ nhớ. Đặt giới hạn thì sẽ có lỗi rõ ràng để biết đường xử lý.

### 4.2. Bước 2: nhìn tên thread

```text
2026-12-28T02:09:26.243+07:00  INFO 28652 --- [shop] [nio-8080-exec-1] [de99c076] com.example.shop.order.OrderService      : Đơn 9: 1 món, 690000 đồng
2026-12-28T02:09:26.303+07:00  INFO 28652 --- [shop] [nio-8080-exec-1] [de99c076] com.example.shop.web.RequestLogFilter    : POST /api/orders -> 201 (293 ms)
2026-12-28T02:09:28.279+07:00  INFO 28652 --- [shop] [         task-1] [de99c076] MAIL                                     : Gửi tới binh@shop.vn: Đã nhận đơn 9 | Chào Bình, tổng tiền 690000 đồng
```

Khách nhận câu trả lời ngay, không còn chờ thư. (Request đầu tiên sau khi khởi động luôn chậm hơn, những lần sau chỉ vài chục mili giây.) Hai giây sau, thread tên `task-1` mới gửi thư. Hai thread khác nhau, **cùng một mã theo dõi**, nên tìm theo mã vẫn ra đủ câu chuyện.

![Dòng thời gian hai làn: làn của request trả lời ngay sau commit, làn của thread nền gửi thư mất hai giây](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-17-async.png)

### 4.3. Ba điều phải biết về `@Async`

1. **Nó cũng là proxy.** Gọi `this.onOrderPlaced(...)` từ trong class thì chạy bình thường, không sang thread nào cả.
2. **Exception không quay về người gọi**, vì người gọi đã đi rồi. Spring chỉ ghi một dòng `ERROR` vào log.
3. **Việc nằm trong bộ nhớ.** Mất điện là mất hết những mẩu giấy trong khay. Thư cảm ơn thì chấp nhận được. Việc **không được phép mất** (báo cho kho, trừ tiền) thì phải ghi xuống database hoặc dùng hàng đợi: [RabbitMQ](../advanced/01-rabbitmq.md), [Kafka](../advanced/02-kafka.md).

---

## 5. `@Scheduled`: hẹn giờ

### 5.1. Bài toán

Khách đặt hàng rồi quên. Đơn nằm ở `PENDING`, hàng bị giữ, người khác không mua được. Luật của An: **quá 24 giờ không ai xác nhận thì hủy, trả hàng về kho.**

### 5.2. Code

Hai con số vào cấu hình:

Thêm vào `application.yml`, ngay trước `jwt:`:

```yaml
  pending-timeout: 24h            # đơn chờ quá lâu thì tự hủy
  cleanup-every: 10m              # bao lâu đi kiểm tra một lần
```

Thêm vào cuối interface `OrderRepository`, trước dấu `}` cuối cùng:

```java
    @Query("select o.id from Order o where o.status = com.example.shop.order.OrderStatus.PENDING "
            + "and o.createdAt < :before order by o.id")
    List<Long> findForgotten(@Param("before") LocalDateTime before);
```

Cần import thêm: `java.time.LocalDateTime`.

**Tạo file** `src/main/java/com/example/shop/order/ForgottenOrderCleaner.java`:

```java
package com.example.shop.order;

import java.time.Clock;
import java.time.Duration;
import java.time.LocalDateTime;

import com.example.shop.common.ConflictException;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

@Component
public class ForgottenOrderCleaner {

    private static final Logger log = LoggerFactory.getLogger(ForgottenOrderCleaner.class);

    private final OrderRepository orders;
    private final OrderService service;
    private final Clock clock;
    private final Duration timeout;

    public ForgottenOrderCleaner(OrderRepository orders, OrderService service, Clock clock,
                                 @Value("${shop.pending-timeout}") Duration timeout) {
        this.orders = orders;
        this.service = service;
        this.clock = clock;
        this.timeout = timeout;
    }

    @Scheduled(fixedDelayString = "${shop.cleanup-every}")      // xong lần này, nghỉ 10 phút, rồi làm lần kế
    public void cancelForgotten() {
        for (Long id : orders.findForgotten(LocalDateTime.now(clock).minus(timeout))) {
            try {
                service.changeStatus(id, OrderStatus.CANCELLED);        // mỗi đơn một transaction riêng
                log.info("Tự hủy đơn {} vì chờ quá {} giờ", id, timeout.toHours());
            } catch (ConflictException e) {
                log.info("Bỏ qua đơn {}: {}", id, e.getMessage());      // vừa có người xác nhận mất rồi
            }
        }
    }
}
```

Ba quyết định đáng để ý:

- **Lấy danh sách mã, rồi xử lý từng đơn.** Một transaction cho cả nghìn đơn thì khóa rất lâu, và một đơn hỏng kéo theo cả nghìn đơn.
- **Gọi qua `service`**, một bean khác, nên transaction và khóa hoạt động đúng.
- **Có thể bị đụng.** Giữa lúc lấy danh sách và lúc hủy, quản lý vừa bấm xác nhận. `changeStatus` khóa đơn rồi mới kiểm tra trạng thái, nên không thể hủy nhầm.

Bật hẹn giờ:

Trong `BackgroundConfig.java`, thay:

```java
@EnableAsync                                                    // không có dòng này thì @Async chỉ là lời ghi chú
```

thành:

```java
@EnableAsync                                                    // không có dòng này thì @Async chỉ là lời ghi chú
@EnableScheduling                                               // tương tự với @Scheduled
```

Cần import thêm: `org.springframework.scheduling.annotation.EnableScheduling`.

### 5.3. Thử

Không ai chờ 24 giờ để thử. Kéo lùi giờ của đơn số 1, và cho đi kiểm tra mỗi 2 giây:

```sql
UPDATE orders SET created_at = NOW() - INTERVAL 2 DAY WHERE id = 1;
SELECT o.id, o.status, i.product_id, i.quantity, p.stock FROM orders o
  JOIN order_items i ON i.order_id = o.id JOIN products p ON p.id = i.product_id WHERE o.id = 1;
```

**Kết quả:**

```text
+----+---------+------------+----------+-------+
| id | status  | product_id | quantity | stock |
+----+---------+------------+----------+-------+
|  1 | PENDING |          2 |        2 |    38 |
+----+---------+------------+----------+-------+
```

```text
INFO  AUDIT : [người dùng hệ thống] Đổi trạng thái đơn: [1, CANCELLED]
INFO  c.e.shop.order.ForgottenOrderCleaner : Tự hủy đơn 1 vì chờ quá 24 giờ
```

**Kết quả:**

```text
+----+-----------+------------+----------+-------+
| id | status    | product_id | quantity | stock |
+----+-----------+------------+----------+-------+
|  1 | CANCELLED |          2 |        2 |    40 |
+----+-----------+------------+----------+-------+
```

Hai con chuột đã về kho. Nhật ký ghi người làm là `hệ thống`, vì không có ai đăng nhập.

### 5.4. Các kiểu lịch

| Viết | Nghĩa |
| :--- | :--- |
| `fixedDelay = 60000` | **Xong** lần này, nghỉ 60 giây, rồi làm tiếp. Không bao giờ chồng lên nhau |
| `fixedRate = 60000` | Cứ đúng 60 giây tính từ lúc **bắt đầu** lần trước |
| `cron = "0 0 8 * * *"` | Đúng 8 giờ sáng mỗi ngày |
| `cron = "0 30 23 * * MON-FRI"` | 23 giờ 30, từ thứ Hai tới thứ Sáu |

Cron của Spring có **sáu** ô: giây, phút, giờ, ngày, tháng, thứ. Trên máy chủ, nhớ ghi thêm `zone = "Asia/Ho_Chi_Minh"`, vì giờ của máy chủ thường là giờ quốc tế.

> [!WARNING]
> Chạy **hai máy chủ** thì cả hai cùng làm việc hẹn giờ. Với việc hủy đơn thì không sao, vì có khóa và kiểm tra trạng thái. Với việc "gửi báo cáo lúc 8 giờ" thì An nhận hai thư. Cách xử lý: một cái khóa chung trong database hoặc Redis, xem [Cache, chạy nền, hẹn giờ](../advanced/08-caching-async-and-scheduling.md).

---

## 6. Cache: đừng hỏi lại điều vừa biết

### 6.1. Cái gì nên nhớ?

| Dữ liệu | Hỏi nhiều? | Đổi nhiều? | Cũ một chút có sao không? | Cache? |
| :--- | :---: | :---: | :--- | :---: |
| Danh mục | Rất nhiều | Vài tháng một lần | Không sao | **Nên** |
| Chi tiết sản phẩm | Nhiều | Thỉnh thoảng | Giá cũ vài giây, tạm được | Có thể |
| **Số tồn kho lúc đặt hàng** | Nhiều | Liên tục | **Bán lố** | **Không bao giờ** |
| Đơn hàng của tôi | Ít | Có | Khách hoang mang | Không |

### 6.2. Code

Trong `pom.xml`, thêm vào cuối nhóm `dependencies`:

```xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-cache</artifactId>
        </dependency>
        <dependency>
            <groupId>com.github.ben-manes.caffeine</groupId>
            <artifactId>caffeine</artifactId>
        </dependency>
```

**Caffeine** là thư viện giữ dữ liệu trong bộ nhớ của chính ứng dụng. Cấu hình, thêm vào nhóm `spring`:

Thêm vào `application.yml`, ngay trước `datasource:`:

```yaml
  cache:
    cache-names: categories
    caffeine:
      spec: maximumSize=100,expireAfterWrite=10m      # tối đa 100 mục, sống 10 phút
```

Ở bài 11, `CategoryController` gọi thẳng repository vì chưa có gì để làm ở giữa. Giờ có rồi:

**Tạo file** `src/main/java/com/example/shop/category/CategoryService.java`:

```java
package com.example.shop.category;

import java.util.List;

import org.springframework.cache.annotation.Cacheable;
import org.springframework.data.domain.Sort;
import org.springframework.stereotype.Service;

@Service
public class CategoryService {

    private final CategoryRepository repository;

    public CategoryService(CategoryRepository repository) {
        this.repository = repository;
    }

    @Cacheable("categories")                                    // có trong cache thì trả luôn, không vào đây
    public List<CategoryResponse> getAll() {
        return repository.findAll(Sort.by("id")).stream().map(CategoryResponse::from).toList();
    }
}
```

Trong `CategoryController.java`, thay:

```java
    private final CategoryRepository repository;

    public CategoryController(CategoryRepository repository) {
        this.repository = repository;
    }

    @GetMapping
    public List<CategoryResponse> getAll() {
        return repository.findAll(Sort.by("id")).stream().map(CategoryResponse::from).toList();
    }
```

thành:

```java
    private final CategoryService service;

    public CategoryController(CategoryService service) {
        this.service = service;
    }

    @GetMapping
    public List<CategoryResponse> getAll() {
        return service.getAll();
    }
```

Trong `BackgroundConfig.java`, thay:

```java
@EnableScheduling                                               // tương tự với @Scheduled
```

thành:

```java
@EnableScheduling                                               // tương tự với @Scheduled
@EnableCaching                                                  // và với @Cacheable
```

Cần import thêm: `org.springframework.cache.annotation.EnableCaching`.

Cache lưu **DTO** (`record` không đổi được), không lưu entity. Entity trong cache là entity đã rời, đụng vào quan hệ lười là gãy.

Gọi `GET /api/categories` hai lần:

```text
DEBUG [bdf6f8fd] org.hibernate.SQL : select c1_0.id,c1_0.name from categories c1_0 order by c1_0.id
INFO  [bdf6f8fd] com.example.shop.web.RequestLogFilter : GET /api/categories -> 200 (102 ms)
INFO  [7a2a9059] com.example.shop.web.RequestLogFilter : GET /api/categories -> 200 (3 ms)
```

Lần đầu có câu `select`, lần hai **không có câu nào**.

### 6.3. Khi dữ liệu đổi

"Trong tin học chỉ có hai việc khó: xóa cache và đặt tên." Nếu có chức năng sửa danh mục thì phải gỡ bảng cũ xuống:

```java
@CacheEvict(cacheNames = "categories", allEntries = true)       // chạy xong phương thức này thì xóa sạch cache
public CategoryResponse create(String name) { ... }
```

Quên dòng đó thì khách thấy danh mục cũ tới 10 phút. Vì vậy **luôn đặt thời gian hết hạn**, kể cả khi bạn tin mình đã xóa đủ mọi chỗ.

> Đào sâu: [Caching trong thiết kế hệ thống](../../system-design/02-caching.md), [Redis](../data/11-redis.md).

---

## 7. Ảnh sản phẩm

### 7.1. Lưu ảnh ở đâu?

| Nơi | Ưu | Nhược |
| :--- | :--- | :--- |
| Trong database (`BLOB`) | Sao lưu chung một chỗ | Database phình to, chậm |
| **Thư mục trên đĩa** | Đơn giản | Nhiều máy chủ thì phải dùng chung ổ |
| Kho lưu trữ ngoài (S3) | Rộng vô tận, có CDN | Thêm một dịch vụ, tốn tiền |

Ta dùng thư mục trên đĩa. Database chỉ lưu **tên file**.

### 7.2. Đừng tin file người ta gửi

- **Tên file** có thể là `../../etc/passwd` hoặc trùng tên file người khác. Không dùng, tự đặt tên mới.
- **Đuôi file và `Content-Type`** do bên gửi tự ghi. Phải nhìn vài **byte đầu** của nội dung: PNG luôn bắt đầu bằng `89 50 4E 47`, JPEG bằng `FF D8 FF`.
- **Kích thước** phải có giới hạn.

### 7.3. Code

**Tạo file** `src/main/resources/db/migration/V7__add_product_image.sql`:

```sql
ALTER TABLE products ADD COLUMN image VARCHAR(100);
```

Cấu hình, trong `application.yml`:

```yaml
  servlet:
    multipart:
      max-file-size: 2MB
      max-request-size: 3MB
```

Thêm vào `application.yml`, ngay trước `pending-timeout:`:

```yaml
  upload-dir: uploads             # thư mục chứa ảnh, tính từ nơi chạy ứng dụng
```

Thêm `uploads/` vào `.gitignore`: ảnh khách tải lên không phải là code.

**Tạo file** `src/main/java/com/example/shop/product/ImageStorage.java`:

```java
package com.example.shop.product;

import java.io.IOException;
import java.io.InputStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.UUID;

import com.example.shop.common.InvalidRequestException;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;
import org.springframework.web.multipart.MultipartFile;

@Component
public class ImageStorage {

    private final Path folder;

    public ImageStorage(@Value("${shop.upload-dir}") Path folder) throws IOException {
        this.folder = Files.createDirectories(folder.toAbsolutePath());
    }

    /** Lưu ảnh, trả về tên file mới. */
    public String save(MultipartFile file) throws IOException {
        String name = UUID.randomUUID() + extensionOf(file);    // tên do MÌNH đặt
        try (InputStream in = file.getInputStream()) {
            Files.copy(in, folder.resolve(name));
        }
        return name;
    }

    public Path folder() {
        return folder;
    }

    private static String extensionOf(MultipartFile file) throws IOException {
        try (InputStream in = file.getInputStream()) {
            byte[] head = in.readNBytes(4);                     // nhìn nội dung, không nhìn tên
            if (startsWith(head, 0x89, 0x50, 0x4E, 0x47)) {
                return ".png";
            }
            if (startsWith(head, 0xFF, 0xD8, 0xFF)) {
                return ".jpg";
            }
            throw new InvalidRequestException("Chỉ nhận ảnh PNG hoặc JPEG");
        }
    }

    private static boolean startsWith(byte[] head, int... expected) {
        if (head.length < expected.length) {
            return false;
        }
        for (int i = 0; i < expected.length; i++) {
            if ((head[i] & 0xFF) != expected[i]) {              // byte trong Java có dấu, & 0xFF để so như số dương
                return false;
            }
        }
        return true;
    }
}
```

Thêm vào `Product.java`, ngay sau dòng `private boolean active = true;`:

```java
    private String image;                                       // tên file, null nếu chưa có ảnh
```

Thêm vào `Product.java`, ngay trước `public Long getId()`:

```java
    public void showImage(String image) {
        this.image = image;
    }

    public String getImage() {
        return image;
    }
```

Trong `ProductResponse.java`, thay:

```java
                              CategoryResponse category) {
```

thành:

```java
                              CategoryResponse category, String imageUrl) {
```

Trong `ProductResponse.java`, thay:

```java
                product.getStock() > 0, CategoryResponse.from(product.getCategory()));
```

thành:

```java
                product.getStock() > 0, CategoryResponse.from(product.getCategory()),
                product.getImage() == null ? null : "/images/" + product.getImage());
```

Thêm vào `ProductService.java`, ngay trước `private Product find`:

```java
    @Audited("Đổi ảnh sản phẩm")
    @Transactional
    public ProductResponse changeImage(long id, String image) {
        Product product = find(id);
        product.showImage(image);
        return ProductResponse.from(product);
    }
```

Trong `ProductController.java`, thay:

```java
    private final ProductService service;

    public ProductController(ProductService service) {
        this.service = service;
    }
```

thành:

```java
    private final ProductService service;
    private final ImageStorage images;

    public ProductController(ProductService service, ImageStorage images) {
        this.service = service;
        this.images = images;
    }

    @PostMapping("/{id}/image")                                 // SecurityConfig: chỉ ADMIN
    public ProductResponse uploadImage(@PathVariable long id, @RequestParam MultipartFile file) throws IOException {
        service.getById(id);                                    // sản phẩm có thật không, trước khi ghi đĩa
        return service.changeImage(id, images.save(file));
    }
```

Cần import thêm: `java.io.IOException`, `org.springframework.web.multipart.MultipartFile`.

Cuối cùng, cho trình duyệt xem được thư mục đó qua đường dẫn `/images/`:

**Tạo file** `src/main/java/com/example/shop/web/WebConfig.java`:

```java
package com.example.shop.web;

import java.time.Duration;

import com.example.shop.product.ImageStorage;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.CacheControl;
import org.springframework.web.servlet.config.annotation.ResourceHandlerRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class WebConfig implements WebMvcConfigurer {

    private final ImageStorage images;

    public WebConfig(ImageStorage images) {
        this.images = images;
    }

    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        registry.addResourceHandler("/images/**")
                .addResourceLocations(images.folder().toUri().toString())
                .setCacheControl(CacheControl.maxAge(Duration.ofDays(365)));    // tên file không bao giờ dùng lại
    }
}
```

Ảnh mới luôn có tên mới, nên trình duyệt được phép giữ ảnh cũ cả năm mà không sợ xem nhầm.

### 7.4. Thử

Trong Postman: tab **Body**, chọn **form-data**, thêm khóa `file`, đổi kiểu từ *Text* sang *File*, rồi chọn ảnh.

```http
POST http://localhost:8080/api/products/1/image
Authorization: Bearer eyJraWQiOiJQalp5OENi...yg0yZA
Content-Type: multipart/form-data

file = (chọn file ban-phim-co.png)
```

**Trả về `200 OK`:**

```json
{
  "id": 1,
  "name": "Bàn phím cơ",
  "price": 920000,
  "stock": 12,
  "available": true,
  "category": {"id": 1, "name": "Bàn phím"},
  "imageUrl": "/images/8d58ef3d-b4a4-4cac-b507-ee078c98f0e1.png"
}
```

**Trả về `200 OK`:**

```http
HTTP/1.1 200 OK
Content-Type: image/png
Cache-Control: max-age=31536000

(nội dung ảnh)
```

Mở `http://localhost:8080` cộng với `imageUrl` trong trình duyệt là thấy ảnh. Giờ gửi một file văn bản đội lốt `.png`:

```http
POST http://localhost:8080/api/products/1/image
Authorization: Bearer eyJraWQiOiJQalp5OENi...yg0yZA
Content-Type: multipart/form-data

file = (chọn file gia-anh.png)
```

**Trả về `400 Bad Request`:**

```json
{"detail": "Chỉ nhận ảnh PNG hoặc JPEG", "status": 400, "title": "Yêu cầu không hợp lệ"}
```

---

## 8. Nhìn lại và lưu

```text
src/main/java/com/example/shop/notification/
├── LogMailer.java          # mới
├── Mailer.java             # mới
└── OrderMailListener.java  # mới
```

| Công cụ | Dùng khi | Nhớ bật |
| :--- | :--- | :--- |
| Sự kiện sau commit | Việc phụ, chỉ làm khi việc chính đã chắc chắn | Có sẵn |
| `@Async` | Không muốn bắt người gọi chờ | `@EnableAsync` |
| `@Scheduled` | Làm lặp lại theo giờ | `@EnableScheduling` |
| `@Cacheable` | Đọc nhiều, đổi ít | `@EnableCaching` |

```bash
git add .
git commit -m "Bài 17: thư xác nhận, tự hủy đơn, cache danh mục, ảnh sản phẩm"
```

---

## 9. Đoán kết quả

### 9.1. Sự kiện khi rollback

`place` loan báo `OrderPlaced`, rồi ở dòng kế tiếp ném `RuntimeException`. Thư có được gửi không? Nếu đổi thành `@EventListener` thường thì sao?

<details>
<summary><b>Xem đáp án</b></summary>

Với `@TransactionalEventListener(AFTER_COMMIT)`: **không gửi**. Transaction rollback nên sự kiện bị bỏ. Với `@EventListener`: **đã gửi rồi**, vì nó chạy ngay lúc loan báo, trước khi exception xảy ra.

</details>

### 9.2. Sự kiện ngoài transaction

Một phương thức **không có** `@Transactional` loan báo sự kiện. Người nghe có `@TransactionalEventListener`. Nó có chạy không?

<details>
<summary><b>Xem đáp án</b></summary>

**Không**, và im lặng hoàn toàn. Không có transaction thì không bao giờ có "sau khi commit". Muốn nó chạy ngay trong trường hợp đó thì thêm `fallbackExecution = true`. Đây là lỗi hay gặp khi viết test.

</details>

### 9.3. Cache và số tồn kho

Một bạn gắn `@Cacheable("products")` lên `ProductService.getById`, hết hạn sau 5 phút. Khách xem trang sản phẩm thấy "còn 3 cái", bấm mua thì nhận "đã hết hàng". Cửa hàng có bán lố không?

<details>
<summary><b>Xem đáp án</b></summary>

**Không bán lố.** `OrderService` đọc số tồn bằng câu `SELECT ... FOR UPDATE`, không đi qua cache. Khách chỉ thấy thông tin cũ. Nguyên tắc: cache để **hiển thị** thì được, còn lúc **quyết định** thì phải đọc nguồn thật.

</details>

---

## 10. Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `@Async` mà vẫn chờ | Quên `@EnableAsync`, hoặc gọi nội bộ | Mục 4.3 |
| `@Scheduled` không chạy | Quên `@EnableScheduling`, hoặc class không phải bean | Mục 5.2 |
| Người nghe không chạy | `@TransactionalEventListener` mà không có transaction | Mục 9.2 |
| `LazyInitializationException` trong việc nền | Đưa entity vào sự kiện | Đưa mã hoặc dữ liệu thường, không đưa entity |
| Việc hẹn giờ chạy sai 7 tiếng | Máy chủ dùng giờ quốc tế | Ghi `zone` |
| Sửa rồi mà vẫn thấy cũ | Quên `@CacheEvict` | Mục 6.3 |
| `TaskRejectedException` | Khay việc đầy | Tăng người làm, hoặc xem lại vì sao việc chậm |
| `413 Content Too Large` | File vượt `max-file-size` | Đúng ý đồ, hoặc nâng giới hạn |
| Ảnh biến mất sau khi triển khai lại | Lưu trong thư mục của ứng dụng, bị thay mới | Đặt `upload-dir` ra ngoài (bài 20) |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - Hỏi hai câu: hỏng thì việc chính còn ý nghĩa không, khách có cần ngay không.
> - **Sự kiện** giúp service chính không phải biết ai quan tâm tới nó.
> - `@TransactionalEventListener(AFTER_COMMIT)`: chỉ chạy khi dữ liệu đã lưu thật.
> - `@Async` chạy ở thread khác, dựa vào proxy, exception không quay về, mất điện là mất việc.
> - `@Scheduled`: `fixedDelay`, `fixedRate`, `cron` sáu ô. Hai máy chủ thì chạy hai lần.
> - **Cache** cho thứ đọc nhiều đổi ít. Luôn có thời hạn. Không dùng để quyết định tồn kho.
> - Tải file: tự đặt tên, nhìn byte đầu, giới hạn cỡ.

**Trả lời phỏng vấn trong 30 giây:** *"Khi đặt hàng, em chỉ giữ việc trừ kho và ghi đơn trong transaction. Thư xác nhận đi qua một domain event với @TransactionalEventListener ở phase AFTER_COMMIT để không gửi cho đơn bị rollback, kết hợp @Async để không chặn request. Vì @Async nằm trong bộ nhớ nên việc không được phép mất thì em dùng outbox hoặc message queue. Job định kỳ dùng @Scheduled, khi chạy nhiều instance phải có distributed lock. Cache dùng @Cacheable cho dữ liệu đọc nhiều đổi ít, luôn đặt TTL và evict khi cập nhật, còn tồn kho lúc đặt hàng luôn đọc từ database."*

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước rồi mới mở gợi ý. Cách của bạn khác lời giải mà chạy đúng thì vẫn đúng.

### 12.1. Dễ: Báo cáo buổi sáng

8 giờ sáng mỗi ngày, gửi cho An một thư ghi số đơn và doanh thu của **hôm qua**. Thử bằng cách cho chạy mỗi 3 giây.

<details>
<summary><b>Gợi ý</b></summary>

`ReportService.revenue(from, to)` đã có sẵn. Lịch để trong cấu hình: `@Scheduled(cron = "${shop.report-cron:0 0 8 * * *}", zone = "Asia/Ho_Chi_Minh")`, khi thử thì chạy với `--shop.report-cron="*/3 * * * * *"`.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/report/MorningReport.java`:

```java
package com.example.shop.report;

import java.time.Clock;
import java.time.LocalDate;

import com.example.shop.notification.Mailer;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

@Component
public class MorningReport {

    private final ReportService reports;
    private final Mailer mailer;
    private final Clock clock;

    public MorningReport(ReportService reports, Mailer mailer, Clock clock) {
        this.reports = reports;
        this.mailer = mailer;
        this.clock = clock;
    }

    @Scheduled(cron = "${shop.report-cron:0 0 8 * * *}", zone = "Asia/Ho_Chi_Minh")
    public void send() {
        LocalDate yesterday = LocalDate.now(clock).minusDays(1);
        RevenueReport report = reports.revenue(yesterday, yesterday);
        mailer.send("an@shop.vn", "Doanh thu ngày " + yesterday,
                report.orders() + " đơn, " + report.revenue() + " đồng");
    }
}
```

```text
INFO  MAIL : Gửi tới an@shop.vn: Doanh thu ngày 2026-12-27 | 0 đơn, 0 đồng
```

</details>

### 12.2. Vừa: Thư báo hủy

Khi đơn bị hủy (khách hủy, quản lý hủy, hay hệ thống tự hủy), gửi thư báo cho chủ đơn.

<details>
<summary><b>Gợi ý</b></summary>

Cả ba đường đều đi qua phương thức `change` trong `OrderService`. Đơn cũ có thể không có chủ. Người nghe viết ở đâu?

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/order/OrderCancelled.java`:

```java
package com.example.shop.order;

public record OrderCancelled(Long orderId, String email) {
}
```

Trong `OrderService.java`, thay:

```java
            returnStock(order);
        }
```

thành:

```java
            returnStock(order);
            if (order.getUser() != null) {                      // đơn từ trước khi có tài khoản thì không có chủ
                events.publishEvent(new OrderCancelled(order.getId(), order.getUser().getEmail()));
            }
        }
```

Thêm vào cuối class `OrderMailListener`, trước dấu `}` cuối cùng:

```java
    @Async
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void onOrderCancelled(OrderCancelled event) {
        mailer.send(event.email(), "Đơn " + event.orderId() + " đã được hủy", "Hẹn gặp lại bạn lần sau");
    }
```

Cần import thêm: `com.example.shop.order.OrderCancelled`.

```text
INFO  [e8083981] com.example.shop.web.RequestLogFilter : POST /api/orders/9/cancel -> 200 (167 ms)
INFO  [e8083981] MAIL : Gửi tới binh@shop.vn: Đơn 9 đã được hủy | Hẹn gặp lại bạn lần sau
```

Vì mọi đường đều qua một cửa `change`, chỉ phải thêm ở một chỗ. Đó là phần thưởng của việc không có `setStatus` công khai.

</details>

### 12.3. Khó: Thêm danh mục, xóa cache

Viết `POST /api/admin/categories` với `{ "name": "Loa" }`. Tên trùng thì 409. Thêm xong thì `GET /api/categories` phải thấy **ngay**, không đợi 10 phút.

<details>
<summary><b>Gợi ý</b></summary>

`@CacheEvict(cacheNames = "categories", allEntries = true)`. Tên trùng: kiểm tra trước, và nhớ là đã có `UNIQUE` canh phía sau. `SecurityConfig` có phải sửa không?

</details>

<details>
<summary><b>Lời giải</b></summary>

Thêm vào cuối interface `CategoryRepository`, trước dấu `}` cuối cùng:

```java
    boolean existsByName(String name);
```

Thêm vào cuối class `CategoryService`, trước dấu `}` cuối cùng:

```java
    @Transactional
    @CacheEvict(cacheNames = "categories", allEntries = true)
    public CategoryResponse create(String name) {
        if (repository.existsByName(name)) {
            throw new ConflictException("Đã có danh mục tên " + name);
        }
        return CategoryResponse.from(repository.save(new Category(name)));
    }
```

Cần import thêm: `com.example.shop.common.ConflictException`, `org.springframework.cache.annotation.CacheEvict`, `org.springframework.transaction.annotation.Transactional`.

**Tạo file** `src/main/java/com/example/shop/category/AdminCategoryController.java`:

```java
package com.example.shop.category;

import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class AdminCategoryController {

    private final CategoryService service;

    public AdminCategoryController(CategoryService service) {
        this.service = service;
    }

    record CategoryRequest(@NotBlank(message = "Phải có tên") @Size(max = 100) String name) {
    }

    @PostMapping("/api/admin/categories")
    @ResponseStatus(HttpStatus.CREATED)
    public CategoryResponse create(@Valid @RequestBody CategoryRequest request) {
        return service.create(request.name().strip());
    }
}
```

```http
POST http://localhost:8080/api/admin/categories
Authorization: Bearer eyJraWQiOiJQalp5OENi...yg0yZA
Content-Type: application/json

{ "name": "Loa" }
```

**Trả về `201 Created`:**

```json
{"id": 6, "name": "Loa"}
```

**Trả về `200 OK`:**

```json
[
  {"id": 1, "name": "Bàn phím"},
  {"id": 2, "name": "Chuột"},
  {"id": 3, "name": "Tai nghe"},
  {"id": 4, "name": "Màn hình"},
  {"id": 5, "name": "Phụ kiện"},
  {"id": 6, "name": "Loa"}
]
```

Không phải sửa `SecurityConfig`: `/api/admin/**` đã dành cho `ADMIN` từ bài 16. Trước khi gọi `POST`, cache đang có 5 danh mục. Sau đó thấy ngay 6.

</details>

---

## 13. Câu hỏi ôn tập

### Sự kiện

<details>
<summary><b>Câu 1:</b> Vì sao không nên gửi thư ngay trong phương thức đặt hàng?</summary>

Khách phải chờ, transaction bị giữ lâu, thư hỏng làm hỏng đơn, và thư có thể được gửi cho đơn bị rollback.

</details>

<details>
<summary><b>Câu 2:</b> Dùng sự kiện có lợi gì cho <code>OrderService</code>?</summary>

Nó không cần biết ai quan tâm tới đơn mới, thêm việc mới thì thêm người nghe mà không sửa nó.

</details>

<details>
<summary><b>Câu 3:</b> <code>@EventListener</code> và <code>@TransactionalEventListener</code> khác nhau thế nào?</summary>

Loại đầu chạy ngay lúc loan báo, loại sau đợi tới một thời điểm của transaction, thường là sau khi commit.

</details>

<details>
<summary><b>Câu 4:</b> Transaction rollback thì <code>AFTER_COMMIT</code> listener có chạy không?</summary>

Không, sự kiện bị bỏ.

</details>

<details>
<summary><b>Câu 5:</b> Loan báo sự kiện khi không có transaction thì <code>@TransactionalEventListener</code> ra sao?</summary>

Không chạy, trừ khi đặt `fallbackExecution = true`.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao không nên đặt entity vào sự kiện?</summary>

Người nghe có thể chạy khi persistence context đã đóng, đụng quan hệ lười sẽ lỗi.

</details>

### Async

<details>
<summary><b>Câu 7:</b> <code>@Async</code> làm gì?</summary>

Chạy phương thức ở một thread khác, người gọi đi tiếp ngay.

</details>

<details>
<summary><b>Câu 8:</b> Cần bật gì để <code>@Async</code> có tác dụng?</summary>

`@EnableAsync` trên một class cấu hình.

</details>

<details>
<summary><b>Câu 9:</b> Gọi phương thức <code>@Async</code> từ trong chính class đó thì sao?</summary>

Chạy bình thường trên thread hiện tại, vì không đi qua proxy.

</details>

<details>
<summary><b>Câu 10:</b> Exception trong phương thức <code>@Async</code> trả về <code>void</code> đi đâu?</summary>

Chỉ được ghi vào log, người gọi không biết.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao mã theo dõi trong MDC bị mất khi sang thread khác, và chữa thế nào?</summary>

MDC gắn với thread. Dùng `TaskDecorator` để chép sang thread mới.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao nên giới hạn <code>queue-capacity</code>?</summary>

Để việc dồn lại không làm hết bộ nhớ, và có lỗi rõ ràng khi quá tải.

</details>

<details>
<summary><b>Câu 13:</b> Mất điện thì việc <code>@Async</code> đang chờ ra sao?</summary>

Mất hết, vì chỉ nằm trong bộ nhớ. Việc quan trọng phải dùng database hoặc hàng đợi.

</details>

### Hẹn giờ

<details>
<summary><b>Câu 14:</b> <code>fixedDelay</code> khác <code>fixedRate</code> thế nào?</summary>

`fixedDelay` tính từ lúc lần trước kết thúc, `fixedRate` tính từ lúc lần trước bắt đầu.

</details>

<details>
<summary><b>Câu 15:</b> Cron của Spring có mấy ô, gồm những gì?</summary>

Sáu ô: giây, phút, giờ, ngày, tháng, thứ.

</details>

<details>
<summary><b>Câu 16:</b> Chạy hai máy chủ thì việc <code>@Scheduled</code> chạy mấy lần?</summary>

Hai lần, mỗi máy một lần, nên cần khóa chung nếu việc đó chỉ được làm một lần.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao việc tự hủy đơn xử lý từng đơn trong transaction riêng?</summary>

Để không giữ khóa quá lâu, và một đơn hỏng không kéo theo các đơn khác.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao nên ghi <code>zone</code> cho cron?</summary>

Vì máy chủ thường chạy theo giờ quốc tế, lệch 7 tiếng so với Việt Nam.

</details>

### Cache

<details>
<summary><b>Câu 19:</b> Dữ liệu nào nên cache?</summary>

Dữ liệu đọc rất nhiều, ít thay đổi, và cũ một chút cũng không gây hại.

</details>

<details>
<summary><b>Câu 20:</b> <code>@Cacheable</code> hoạt động thế nào?</summary>

Xem cache trước, có thì trả luôn mà không chạy phương thức, chưa có thì chạy rồi cất kết quả.

</details>

<details>
<summary><b>Câu 21:</b> <code>@CacheEvict</code> dùng khi nào?</summary>

Khi dữ liệu gốc thay đổi, để bản cũ bị xóa đi.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao luôn phải đặt thời gian hết hạn?</summary>

Để nếu lỡ quên xóa ở đâu đó thì dữ liệu cũ cũng tự mất sau một thời gian.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao không dùng số tồn kho trong cache để quyết định bán?</summary>

Vì nó có thể đã cũ, dẫn tới bán quá số lượng. Lúc quyết định phải đọc database.

</details>

<details>
<summary><b>Câu 24:</b> Cache trong bộ nhớ có vấn đề gì khi có nhiều máy chủ?</summary>

Mỗi máy giữ một bản riêng, có thể khác nhau. Khi đó dùng cache chung như Redis.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao cache DTO chứ không cache entity?</summary>

Entity trong cache đã rời persistence context, quan hệ lười không đọc được, và có thể bị sửa nhầm.

</details>

### Tải file

<details>
<summary><b>Câu 26:</b> Vì sao không dùng tên file người dùng gửi lên?</summary>

Tên có thể chứa đường dẫn nguy hiểm hoặc trùng với file khác.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao không tin <code>Content-Type</code> của file?</summary>

Vì bên gửi tự ghi, phải kiểm tra vài byte đầu của nội dung.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao database chỉ lưu tên file chứ không lưu cả ảnh?</summary>

Ảnh lớn làm database phình to và chậm, còn hệ thống file phục vụ ảnh tốt hơn.

</details>

<details>
<summary><b>Câu 29:</b> Giới hạn kích thước file tải lên bằng cấu hình nào?</summary>

`spring.servlet.multipart.max-file-size`.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao ảnh có thể cho trình duyệt giữ cả năm?</summary>

Vì mỗi ảnh mới có một tên mới, không bao giờ có nội dung khác ở cùng địa chỉ.

</details>

---

| [« Bài 16: Bảo mật và JWT](./16-security-and-jwt.md) | [Về đầu trang](#bài-17-việc-chạy-nền-hẹn-giờ-cache-và-ảnh-background-work) | [Bài 18: Trang bán hàng »](./18-storefront.md) |
| :--- | :---: | ---: |
