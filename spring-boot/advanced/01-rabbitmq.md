# Bài 1: Hàng đợi tin nhắn với RabbitMQ (Message Queue)

> **Spring Boot · Nâng cao · Bài 1/6**
>
> Khách bấm "Đặt hàng". Hệ thống phải lưu đơn, trừ kho, gửi email, báo cho kho đóng gói, cộng điểm. Làm hết rồi mới trả lời thì khách chờ mười giây, và máy chủ email chết là đơn hàng cũng chết theo. **Hàng đợi tin nhắn** tách những việc đó ra: ghi một mẩu giấy, để lên bàn, ai rảnh thì làm.

**Sau bài này bạn sẽ nắm được:**

- [x] Biết khi nào cần hàng đợi, khi nào không
- [x] Gửi và nhận tin nhắn JSON bằng RabbitMQ
- [x] Hiểu exchange, queue, binding và ba kiểu phát tin
- [x] Xử lý tin bị lỗi: thử lại, rồi đưa vào hàng chờ riêng
- [x] Chống xử lý trùng và chống mất tin

**Bản đồ bài học:**

```mermaid
mindmap
  root((RabbitMQ))
    Vì sao
      Không phải chờ
      Không chết chùm
      San đều tải
    Các phần
      Exchange
      Queue
      Binding
    Kiểu phát
      Direct
      Topic
      Fanout
    Khi lỗi
      Thử lại
      Dead letter
    An toàn
      Ack
      Chống trùng
      Outbox
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Chạy RabbitMQ kèm trang quản trị (`rabbitmq:4-management`), mở `localhost:15672`, nhìn con số tin nhắn lên xuống khi bạn bấm.
> 2. Khi dạy, làm một sợi dây kẹp phiếu thật. Một bạn kẹp phiếu, hai bạn lấy phiếu. Cho một bạn "ngất xỉu" giữa chừng rồi hỏi: phiếu đó đi đâu?
> 3. Tắt ứng dụng nhận tin, gửi mười tin, bật lại. Mười tin vẫn còn đó.

> [!NOTE]
> **Kiến thức cần có trước:** [Chạy nền với `@Async`](../basics/12-caching-async-and-scheduling.md), [Producer và Consumer](../../java-core/multithreading/05-producer-consumer.md), [Transaction](../data/08-transactions-in-depth.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 1 phần căn bản](../basics/01-overview.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cần `spring-boot-starter-rabbitmq`. Chạy máy chủ bằng `docker run -d -p 5672:5672 -p 15672:15672 rabbitmq:4-management`.
>
> **Để ý tên starter.** Ở các bản Spring Boot cũ, nó tên `spring-boot-starter-amqp`. Từ dòng 4, RabbitMQ dùng `spring-boot-starter-rabbitmq`, còn `spring-boot-starter-amqp` dành cho giao thức AMQP 1.0 nói chung.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Chạy với máy chủ RabbitMQ thật.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Khi nào cần hàng đợi?](#1-khi-nào-cần-hàng-đợi)
2. [Gửi và nhận tin đầu tiên](#2-gửi-và-nhận-tin-đầu-tiên)
3. [Exchange: phát tin cho nhiều nơi](#3-exchange-phát-tin-cho-nhiều-nơi)
4. [Khi xử lý bị lỗi](#4-khi-xử-lý-bị-lỗi)
5. [Không mất, không trùng](#5-không-mất-không-trùng)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán phở của bác Hải ban đầu chạy thế này: khách gọi món, chị thu ngân **đi vào bếp**, đứng nhìn bác nấu, bưng tô phở ra, rồi mới quay lại quầy nhận khách tiếp theo. Khách xếp hàng ra tận đường.

Bác căng một **sợi dây** giữa quầy và bếp. Chị thu ngân ghi phiếu, **kẹp lên dây**, quay lại nhận khách ngay. Trong bếp, ai rảnh tay thì lấy phiếu đầu tiên xuống làm. Đông khách thì gọi thêm người vào bếp, chị thu ngân không cần biết.

Có lần anh phụ bếp đang làm dở thì bị đứt tay. Phiếu của anh chưa ghim vào hộp "**đã xong**", nên bác kẹp nó **trở lại dây** cho người khác làm.

Có tờ phiếu ghi "phở không bánh phở không nước". Bếp thử đọc ba lần, không hiểu. Bác không để nó nằm chắn đầu dây mãi. Bác kẹp nó sang một **sợi dây riêng màu đỏ**, cuối buổi xem lại.

![Quầy thu ngân kẹp phiếu lên dây, bếp lấy từng phiếu, phiếu lỗi sang sợi dây đỏ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-advanced/01-story.png)

Đối chiếu sang phần mềm:

- Chị thu ngân là **producer**. Bếp là **consumer**.
- Sợi dây là **queue**. Tờ phiếu là **message**.
- Ghim vào hộp "đã xong" là **ack**. Không có ack thì tin quay lại hàng đợi.
- Sợi dây đỏ là **dead letter queue**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Message broker** | Phần mềm đứng giữa, giữ và chuyển tin | Sợi dây và người giữ dây |
| **Producer**, **Consumer** | Bên gửi, bên nhận | Thu ngân, bếp |
| **Queue** | Hàng đợi chứa tin chờ xử lý | Sợi dây |
| **Exchange** | Nơi nhận tin rồi quyết định bỏ vào queue nào | Người phân phiếu: đồ ăn sang bếp, đồ uống sang quầy nước |
| **Binding** | Luật nối exchange với queue | "Phiếu có chữ nước thì sang quầy nước" |
| **Ack** | Xác nhận đã xử lý xong | Ghim vào hộp "đã xong" |
| **Dead letter queue** | Nơi chứa tin không xử lý được | Sợi dây đỏ |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Gửi nhận được tin, chọn đúng kiểu phát |
| **Lần hai** | 4, 5 | Xử lý tin lỗi, chống trùng, chống mất tin |
| **Khi ôn phỏng vấn** | 6 | Trả lời về prefetch, thứ tự, RabbitMQ hay Kafka |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Khi nào cần hàng đợi?

| | Gọi thẳng (HTTP) | `@Async` | Hàng đợi |
| :--- | :--- | :--- | :--- |
| Người dùng phải chờ | Có | Không | Không |
| Ứng dụng khởi động lại thì việc đang chờ | Mất | **Mất** | Còn nguyên |
| Bên kia chết | Mình lỗi theo | Lỗi, mất việc | Tin nằm chờ, bên kia sống lại thì làm tiếp |
| Nhiều máy cùng làm | Không | Không | Có, thêm máy là thêm người làm |
| Cần kết quả ngay | Được | Không | **Không hợp** |

Cần câu trả lời ngay ("mật khẩu đúng không?") thì gọi thẳng. Việc **phải làm nhưng không cần xong ngay** (gửi email, tạo hóa đơn, cập nhật thống kê) thì dùng hàng đợi.

---

## 2. Gửi và nhận tin đầu tiên

```java
// OrderPlaced.java
package com.example.demo;

public record OrderPlaced(long orderId, String email, int total) { }
```

```java
// RabbitConfig.java
package com.example.demo;

import org.springframework.amqp.core.Queue;                      // không phải java.util.Queue
import org.springframework.amqp.core.QueueBuilder;
import org.springframework.amqp.support.converter.JacksonJsonMessageConverter;
import org.springframework.amqp.support.converter.MessageConverter;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class RabbitConfig {

    @Bean
    Queue emailQueue() { return QueueBuilder.durable("email").build(); }      // tự tạo nếu chưa có

    @Bean
    MessageConverter jsonMessages() { return new JacksonJsonMessageConverter(); }
}
```

```java
// OrderController.java
package com.example.demo;

import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import java.util.concurrent.atomic.AtomicLong;

@RestController
public class OrderController {

    private final RabbitTemplate rabbit;
    private final AtomicLong ids = new AtomicLong();
    public OrderController(RabbitTemplate rabbit) { this.rabbit = rabbit; }

    @PostMapping("/orders")
    public String place(@RequestParam String email) {
        long id = ids.incrementAndGet();
        rabbit.convertAndSend("email", new OrderPlaced(id, email, 500));      // kẹp phiếu lên dây
        return "đã nhận đơn " + id;                                           // trả lời ngay
    }
}
```

```java
// EmailListener.java
package com.example.demo;

import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Component;

@Component
public class EmailListener {

    @RabbitListener(queues = "email")
    public void send(OrderPlaced event) throws InterruptedException {
        Thread.sleep(300);                                                    // gửi email mất thời gian
        System.out.println("đã gửi email đơn " + event.orderId() + " tới " + event.email());
    }
}
```

```console
$ curl -X POST "localhost:8080/orders?email=an@x.vn"
đã nhận đơn 1
$ curl -X POST "localhost:8080/orders?email=chi@x.vn"
đã nhận đơn 2
```

**Cửa sổ chạy ứng dụng in ra:**

```text
đã gửi email đơn 1 tới an@x.vn
đã gửi email đơn 2 tới chi@x.vn
```

Người dùng nhận câu trả lời ngay, email được gửi sau. Phương thức `send` trả về bình thường thì Spring tự gửi **ack**. Ném ngoại lệ thì tin quay lại hàng đợi.

**Tắt bếp, phiếu có mất không?** Dừng phần nhận, gửi ba tin rồi hỏi máy chủ:

```console
$ curl -X POST "localhost:8080/orders?email=an@x.vn"
đã nhận đơn 1
$ curl -X POST "localhost:8080/orders?email=chi@x.vn"
đã nhận đơn 2
$ curl -X POST "localhost:8080/orders?email=lan@x.vn"
đã nhận đơn 3
$ rabbitmqctl -q list_queues name messages consumers
name	messages	consumers
email	3	0
```

Ba tin nằm yên trong queue, không ai nhận. Bật phần nhận lên là chúng được xử lý. Đây là điều `@Async` không làm được.

---

## 3. Exchange: phát tin cho nhiều nơi

Producer thật ra **không** gửi thẳng vào queue. Nó gửi vào **exchange**, và exchange quyết định chép tin vào những queue nào. Ví dụ ở mục 2 dùng exchange mặc định: tên queue chính là địa chỉ.

![Ba kiểu exchange: direct, topic, fanout](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-advanced/01-exchanges.png)

| Kiểu | Luật | Ví dụ |
| :--- | :--- | :--- |
| **Direct** | Khớp đúng routing key | `payment.failed` tới queue `alert` |
| **Topic** | Khớp mẫu: `*` là một từ, `#` là nhiều từ | `order.*` nhận `order.placed`, `order.cancelled` |
| **Fanout** | Chép cho tất cả | Báo mọi máy chủ xóa cache |

Đặt hàng thì cần gửi email **và** báo kho. Hủy đơn chỉ báo kho. Dùng **topic**:

```java
// ShopEvents.java
package com.example.demo;

import org.springframework.amqp.core.BindingBuilder;
import org.springframework.amqp.core.Declarables;
import org.springframework.amqp.core.Queue;                      // không phải java.util.Queue
import org.springframework.amqp.core.TopicExchange;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class ShopEvents {

    @Bean TopicExchange shop() { return new TopicExchange("shop"); }
    @Bean Queue email() { return new Queue("shop.email"); }
    @Bean Queue warehouse() { return new Queue("shop.warehouse"); }

    @Bean
    Declarables bindings(TopicExchange shop, Queue email, Queue warehouse) {
        return new Declarables(
                BindingBuilder.bind(email).to(shop).with("order.placed"),
                BindingBuilder.bind(warehouse).to(shop).with("order.*"));
    }
}
```

```java
// Listeners.java
package com.example.demo;

import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.amqp.support.AmqpHeaders;
import org.springframework.messaging.handler.annotation.Header;
import org.springframework.stereotype.Component;

@Component
public class Listeners {
    @RabbitListener(queues = "shop.email")
    public void email(String event) { System.out.println("email nhận: " + event); }

    @RabbitListener(queues = "shop.warehouse")
    public void warehouse(String event, @Header(AmqpHeaders.RECEIVED_ROUTING_KEY) String key) {
        System.out.println("kho nhận: " + event + " (" + key + ")");
    }
}
```

```java
// EventController.java
package com.example.demo;

import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class EventController {
    private final RabbitTemplate rabbit;
    public EventController(RabbitTemplate rabbit) { this.rabbit = rabbit; }

    @PostMapping("/orders/{id}/{event}")
    public void publish(@PathVariable long id, @PathVariable String event) {
        rabbit.convertAndSend("shop", "order." + event, "đơn " + id);
    }
}
```

```console
$ curl -X POST localhost:8080/orders/1/placed
$ curl -X POST localhost:8080/orders/2/cancelled
```

**Cửa sổ chạy ứng dụng in ra:**

```text
email nhận: đơn 1
kho nhận: đơn 1 (order.placed)
kho nhận: đơn 2 (order.cancelled)
```

Tháng sau thêm phần tích điểm: tạo queue mới, nối vào `order.placed`. **Không sửa một dòng nào** ở phần đặt hàng. Producer không biết ai đang nghe. Đó là lợi ích lớn nhất của cách làm này.

---

## 4. Khi xử lý bị lỗi

Mặc định, ném ngoại lệ thì tin quay lại **đầu hàng**, được giao lại ngay lập tức, lại lỗi, lại quay lại. Vòng lặp vô tận, CPU 100%, và các tin phía sau bị kẹt. Phải có hai thứ: **giới hạn số lần thử** và **chỗ chứa tin hỏng**:

```properties
# application.properties
spring.rabbitmq.listener.simple.retry.enabled=true
spring.rabbitmq.listener.simple.retry.max-retries=2
spring.rabbitmq.listener.simple.retry.initial-interval=200ms
spring.rabbitmq.listener.simple.retry.multiplier=2
spring.rabbitmq.listener.simple.default-requeue-rejected=false
```

```java
// PaymentQueues.java
package com.example.demo;

import org.springframework.amqp.core.Queue;                      // không phải java.util.Queue
import org.springframework.amqp.core.QueueBuilder;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class PaymentQueues {

    @Bean
    Queue payment() {
        return QueueBuilder.durable("payment")
                .deadLetterExchange("")                                  // hỏng thì gửi qua exchange mặc định
                .deadLetterRoutingKey("payment.dead")                    // tới queue này
                .build();
    }

    @Bean Queue paymentDead() { return QueueBuilder.durable("payment.dead").build(); }
}
```

```java
// PaymentListener.java
package com.example.demo;

import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Component;

import java.util.concurrent.atomic.AtomicInteger;

@Component
public class PaymentListener {

    private final AtomicInteger attempts = new AtomicInteger();

    @RabbitListener(queues = "payment")
    public void charge(String order) {
        if (order.contains("hỏng")) {
            System.out.println("thử lần " + attempts.incrementAndGet() + ": " + order);
            throw new IllegalStateException("không đọc được đơn");
        }
        System.out.println("thu tiền xong: " + order);
    }
}
```

```java
// PaymentController.java
package com.example.demo;

import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class PaymentController {
    private final RabbitTemplate rabbit;
    public PaymentController(RabbitTemplate rabbit) { this.rabbit = rabbit; }

    @PostMapping("/pay") public void pay(@RequestBody String order) { rabbit.convertAndSend("payment", order); }
}
```

```console
$ curl -s -X POST -H "Content-Type: text/plain" -d "đơn hỏng" localhost:8080/pay
$ curl -s -X POST -H "Content-Type: text/plain" -d "đơn 2" localhost:8080/pay
$ rabbitmqctl -q list_queues name messages
name	messages
payment.dead	1
payment	0
```

**Cửa sổ chạy ứng dụng in ra:**

```text
thử lần 1: đơn hỏng
thử lần 2: đơn hỏng
thử lần 3: đơn hỏng
thu tiền xong: đơn 2
```

Thử lần đầu, chờ 200 mili giây, thử lại, chờ 400 mili giây, thử lần cuối, rồi tin sang `payment.dead`. Đơn 2 không bị kẹt mãi. Người trực xem hàng đợi đó, sửa lỗi, rồi gửi lại.

> [!TIP]
> Phân biệt hai loại lỗi. **Tạm thời** (mạng chập chờn, bên kia quá tải): thử lại có ích. **Vĩnh viễn** (dữ liệu sai): thử lại vô ích, ném `AmqpRejectAndDontRequeueException` để đưa thẳng sang hàng chờ riêng.

---

## 5. Không mất, không trùng

### 5.1. Tin có thể tới hai lần

Consumer xử lý xong, **đang định gửi ack** thì sập điện. RabbitMQ không nhận được ack, giao lại cho người khác. Tin được xử lý hai lần. Đây không phải lỗi, đây là cam kết của nó: **ít nhất một lần**.

Vì vậy consumer phải chịu được tin trùng. Cách chắc chắn: ghi mã tin vào bảng có khóa chính, **cùng transaction** với công việc:

```java
@RabbitListener(queues = "points")
@Transactional
public void addPoints(PointsEvent event) {
    if (processed.insertIfAbsent(event.eventId()) == 0) {
        return;                                                  // đã làm rồi, bỏ qua, ack bình thường
    }
    accounts.addPoints(event.userId(), event.points());
}
```

`insertIfAbsent` là câu `INSERT IGNORE INTO processed_events(id) VALUES (?)`, trả về 0 khi đã có.

### 5.2. Tin có thể không được gửi đi

```java
@Transactional
public void placeOrder(...) {
    orders.save(order);
    rabbit.convertAndSend("shop", "order.placed", event);        // hai hệ thống, một transaction không bao được cả hai
}
```

Gửi tin xong rồi database rollback: khách nhận email của một đơn **không tồn tại**. Đổi thứ tự, lưu xong rồi mới gửi: máy sập ở giữa thì đơn có mà **không ai được báo**.

Cách làm đúng là **outbox**: ghi tin vào **một bảng trong cùng database**, cùng transaction với đơn hàng. Một tác vụ chạy riêng đọc bảng đó và gửi đi:

```mermaid
flowchart LR
    A["Đặt hàng"] -->|"một transaction"| B[("orders")]
    A -->|"một transaction"| C[("outbox")]
    C --> D["Tác vụ mỗi giây"]
    D -->|"gửi, rồi đánh dấu"| E["RabbitMQ"]
```

```sql
-- schema.sql
CREATE TABLE orders (id BIGINT AUTO_INCREMENT PRIMARY KEY, item VARCHAR(50));
CREATE TABLE outbox (id BIGINT AUTO_INCREMENT PRIMARY KEY, routing_key VARCHAR(50), payload VARCHAR(500), sent_at DATETIME NULL);
```

```java
// OrderService.java
package com.example.demo;

import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class OrderService {

    private final JdbcClient jdbc;
    public OrderService(JdbcClient jdbc) { this.jdbc = jdbc; }

    @Transactional
    public void place(String item) {
        jdbc.sql("INSERT INTO orders(item) VALUES (?)").param(item).update();
        jdbc.sql("INSERT INTO outbox(routing_key, payload) VALUES (?, ?)").params("order.placed", item).update();
        if (item.equals("hàng cấm")) throw new IllegalArgumentException("không bán");      // cả hai cùng bị hủy
    }
}
```

```java
// OutboxRelay.java
package com.example.demo;

import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.jdbc.core.simple.JdbcClient;
import org.springframework.scheduling.annotation.EnableScheduling;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Component
@EnableScheduling
public class OutboxRelay {

    private final JdbcClient jdbc;
    private final RabbitTemplate rabbit;
    public OutboxRelay(JdbcClient jdbc, RabbitTemplate rabbit) { this.jdbc = jdbc; this.rabbit = rabbit; }

    record Row(long id, String routingKey, String payload) { }

    @Scheduled(fixedDelay = 300)
    @Transactional
    public void send() {
        List<Row> rows = jdbc.sql("""
                SELECT id, routing_key, payload FROM outbox
                WHERE sent_at IS NULL ORDER BY id LIMIT 100 FOR UPDATE SKIP LOCKED""").query(Row.class).list();
        for (Row row : rows) {
            rabbit.convertAndSend("shop", row.routingKey(), row.payload());
            jdbc.sql("UPDATE outbox SET sent_at = NOW() WHERE id = ?").param(row.id()).update();
        }
    }
}
```

```java
// EmailListener.java
package com.example.demo;

import org.springframework.amqp.rabbit.annotation.Exchange;
import org.springframework.amqp.rabbit.annotation.Queue;
import org.springframework.amqp.rabbit.annotation.QueueBinding;
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Component;

@Component
public class EmailListener {
    @RabbitListener(bindings = @QueueBinding(value = @Queue("shop.email"),
            exchange = @Exchange(name = "shop", type = "topic"), key = "order.placed"))
    public void send(String item) { System.out.println("gửi email cho đơn: " + item); }
}
```

```java
// OrderController.java
package com.example.demo;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class OrderController {
    private final OrderService service;
    public OrderController(OrderService service) { this.service = service; }

    @PostMapping("/orders")
    public ResponseEntity<String> place(@RequestParam String item) {
        try { service.place(item); return ResponseEntity.ok("ok"); }
        catch (IllegalArgumentException e) { return ResponseEntity.badRequest().body(e.getMessage()); }
    }
}
```

```console
$ curl -s -G -X POST --data-urlencode "item=trà sữa" localhost:8080/orders
ok
$ curl -s -G -X POST --data-urlencode "item=hàng cấm" localhost:8080/orders
không bán
```

```sql
SELECT id, payload, sent_at IS NOT NULL AS sent FROM outbox
```

```text
+----+---------+------+
| id | payload | sent |
+----+---------+------+
|  1 | trà sữa |    1 |
+----+---------+------+
```

**Cửa sổ chạy ứng dụng in ra:**

```text
gửi email cho đơn: trà sữa
```

`FOR UPDATE SKIP LOCKED` cho phép hai máy chủ cùng chạy tác vụ này mà không gửi trùng: dòng nào máy kia đang giữ thì bỏ qua.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Prefetch và nhiều người làm

`spring.rabbitmq.listener.simple.concurrency=5` là năm thread cùng nhận. `prefetch` là số tin mỗi thread ôm sẵn (mặc định 250). Việc nặng thì đặt nhỏ, ví dụ 10, để tin không nằm chờ trong tay một người bận trong khi người khác rảnh.

### 6.2. Tin có đúng thứ tự không?

Trong một queue với **một** consumer thì có. Nhiều consumer thì không: tin 2 có thể xong trước tin 1. Cần đúng thứ tự cho từng khách hàng thì dùng một consumer, hoặc Kafka với khóa.

### 6.3. RabbitMQ khởi động lại có mất tin không?

Queue phải `durable` và tin phải `persistent` (Spring mặc định cả hai). Muốn chịu được cả khi một máy hỏng thì dùng **quorum queue**: `QueueBuilder.durable("x").quorum()`, tin được chép sang nhiều máy.

### 6.4. Làm sao biết tin đã tới RabbitMQ?

`convertAndSend` trả về ngay, chưa chắc máy chủ đã nhận. Bật `spring.rabbitmq.publisher-confirm-type=correlated` để nhận xác nhận. Với outbox, chờ xác nhận rồi mới đánh dấu `sent_at`.

### 6.5. Tin quá hạn, tin hẹn giờ

Đặt TTL cho queue rồi cho tin hết hạn rơi sang dead letter exchange. Đây là mẹo làm "nhắc thanh toán sau 15 phút" mà không cần tác vụ hẹn giờ quét bảng.

### 6.6. RabbitMQ hay Kafka?

![Chọn RabbitMQ hay Kafka](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-advanced/01-choose.png)

RabbitMQ là **hộp thư**: tin đọc xong thì biến mất, giỏi phân loại và giao việc. Kafka là **cuốn nhật ký**: tin ghi vào thì nằm đó, ai cũng đọc lại được từ đầu. Xem [bài 2](./02-kafka.md).

---

## 7. Đoán kết quả

### 7.1. Tin đi đâu?

Producer gửi vào exchange `shop` với routing key `order.refunded`. Không có queue nào nối với key đó.

<details>
<summary><b>Xem đáp án</b></summary>

**Biến mất, không báo lỗi.** Exchange không giữ tin. Bật `spring.rabbitmq.publisher-returns=true` và `spring.rabbitmq.template.mandatory=true` để được trả lại và ghi log.

</details>

### 7.2. Mẫu nào khớp?

Binding `order.#` và `order.*`. Tin có key `order.item.added` vào những queue nào?

<details>
<summary><b>Xem đáp án</b></summary>

Chỉ `order.#`. Dấu `*` thay cho **đúng một** từ, `#` thay cho không hoặc nhiều từ.

</details>

---

## 8. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `Connection refused` cổng 5672 | RabbitMQ chưa chạy | Bật container |
| `inequivalent arg 'x-dead-letter-exchange'` | Queue đã có với cấu hình khác | Xóa queue cũ, hoặc đặt tên mới |
| Log lỗi lặp vô tận | Không giới hạn thử lại | Bật retry, `default-requeue-rejected=false` |
| Nhận được `byte[]` hoặc chuỗi lạ | Hai bên dùng bộ chuyển đổi khác nhau | Cả hai khai báo `JacksonJsonMessageConverter` |
| `ClassNotFoundException` khi nhận tin | Header chứa tên class của bên gửi | Bên nhận để Spring suy theo kiểu tham số, cùng tên trường là đủ |
| Khách nhận hai email | Tin giao lại, consumer không chống trùng | Bảng `processed_events` |
| Có đơn mà không có email | Gửi tin ngoài transaction, máy sập giữa chừng | Outbox |

---

## 9. Tóm tắt nhanh

- Hàng đợi cho việc **phải làm nhưng không cần xong ngay**.
- Producer gửi vào **exchange**, exchange chép vào **queue** theo **binding**.
- Direct khớp đúng, topic khớp mẫu, fanout cho tất cả.
- Không ack thì giao lại. Giới hạn thử lại, rồi đưa sang dead letter queue.
- Giao **ít nhất một lần**: consumer phải chống trùng.
- Lưu database và gửi tin phải đi cùng nhau: dùng **outbox**.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Chọn cách gọi

Gọi thẳng hay hàng đợi? a) kiểm tra còn phòng trống b) gửi hóa đơn PDF qua email c) thu nhỏ ảnh vừa tải lên d) kiểm tra mã giảm giá e) ghi nhận lượt xem bài viết

<details>
<summary><b>Xem đáp án</b></summary>

a) Gọi thẳng, cần trả lời ngay. b) Hàng đợi. c) Hàng đợi. d) Gọi thẳng. e) Hàng đợi, hoặc Kafka khi số lượng rất lớn.

</details>

### 10.2. Vừa: Nhắc thanh toán

Sau khi đặt, 1 giây (giả lập 15 phút) mà chưa thanh toán thì in "nhắc khách". Dùng TTL và dead letter, không dùng `@Scheduled`.

<details>
<summary><b>Gợi ý</b></summary>

Một queue **không có ai nhận**, có TTL. Tin hết hạn thì rơi sang queue có người nhận.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// ReminderQueues.java
package com.example.demo;

import org.springframework.amqp.core.Queue;                      // không phải java.util.Queue
import org.springframework.amqp.core.QueueBuilder;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class ReminderQueues {
    @Bean Queue waiting() {
        return QueueBuilder.durable("payment.waiting").ttl(1000)
                .deadLetterExchange("").deadLetterRoutingKey("payment.reminder").build();
    }
    @Bean Queue reminder() { return QueueBuilder.durable("payment.reminder").build(); }
}
```

```java
// ReminderController.java
package com.example.demo;

import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;

@RestController
public class ReminderController {
    private final RabbitTemplate rabbit;
    private final Set<String> paid = ConcurrentHashMap.newKeySet();
    public ReminderController(RabbitTemplate rabbit) { this.rabbit = rabbit; }

    @PostMapping("/orders/{id}") public void place(@PathVariable String id) { rabbit.convertAndSend("payment.waiting", id); }
    @PostMapping("/orders/{id}/payment") public void pay(@PathVariable String id) { paid.add(id); }

    @RabbitListener(queues = "payment.reminder")
    public void remind(String id) {
        System.out.println(paid.contains(id) ? "đơn " + id + " đã trả tiền, thôi" : "nhắc khách của đơn " + id);
    }
}
```

```console
$ curl -X POST localhost:8080/orders/A1
$ curl -X POST localhost:8080/orders/A2
$ curl -X POST localhost:8080/orders/A1/payment
```

**Cửa sổ chạy ứng dụng in ra:**

```text
đơn A1 đã trả tiền, thôi
nhắc khách của đơn A2
```

Lúc tin tới nơi, **kiểm tra lại** trạng thái hiện tại. Trong 15 phút có rất nhiều chuyện xảy ra.

</details>

### 10.3. Khó: Đơn hàng qua ba dịch vụ

Đặt hàng, thu tiền, giữ kho là ba dịch vụ, ba database. Thu tiền xong mà kho hết hàng thì sao? Không có transaction nào bao được cả ba. Vẽ luồng tin nhắn.

<details>
<summary><b>Gợi ý</b></summary>

Không rollback được thì làm **việc ngược lại**: hoàn tiền.

</details>

<details>
<summary><b>Lời giải</b></summary>

Đây là mẫu **Saga**. Mỗi bước là một transaction riêng, kèm một bước bù:

1. Đơn hàng: tạo đơn `PENDING`, phát `order.placed`.
2. Thanh toán nghe, thu tiền, phát `payment.succeeded`.
3. Kho nghe, giữ hàng. Được thì phát `stock.reserved`, đơn thành `CONFIRMED`. Không được thì phát `stock.failed`.
4. Thanh toán nghe `stock.failed`, **hoàn tiền**, phát `payment.refunded`. Đơn thành `CANCELLED`.

Người dùng thấy "Đang xử lý" vài giây. Mỗi bước phải chống trùng và dùng outbox. Xem thêm [bài microservices](./04-microservices.md).

</details>

---

## 11. Câu hỏi ôn tập

### Vì sao

<details>
<summary><b>Câu 1:</b> Hàng đợi tin nhắn giải quyết những vấn đề gì?</summary>

Người dùng không phải chờ, bên này chết không kéo bên kia chết, và san đều tải.

</details>

<details>
<summary><b>Câu 2:</b> Khác <code>@Async</code> ở điểm quan trọng nhất nào?</summary>

Tin nằm ở máy chủ riêng, ứng dụng khởi động lại vẫn còn.

</details>

<details>
<summary><b>Câu 3:</b> Khi nào không nên dùng hàng đợi?</summary>

Khi cần kết quả ngay để trả lời người dùng.

</details>

<details>
<summary><b>Câu 4:</b> Broker là gì?</summary>

Phần mềm đứng giữa bên gửi và bên nhận, giữ tin và chuyển tin.

</details>

### Các phần

<details>
<summary><b>Câu 5:</b> Producer gửi tin vào đâu, queue hay exchange?</summary>

Vào exchange. Exchange chép tin vào các queue theo binding.

</details>

<details>
<summary><b>Câu 6:</b> Binding là gì?</summary>

Luật nối một queue với exchange, thường theo routing key.

</details>

<details>
<summary><b>Câu 7:</b> Direct, topic, fanout khác nhau gì?</summary>

Direct khớp đúng key, topic khớp theo mẫu, fanout gửi cho mọi queue.

</details>

<details>
<summary><b>Câu 8:</b> <code>*</code> và <code>#</code> trong topic khác nhau ra sao?</summary>

`*` thay đúng một từ, `#` thay không hoặc nhiều từ.

</details>

<details>
<summary><b>Câu 9:</b> Gửi thẳng theo tên queue hoạt động nhờ gì?</summary>

Exchange mặc định, nơi mọi queue được nối bằng chính tên của nó.

</details>

<details>
<summary><b>Câu 10:</b> Tin gửi vào exchange mà không queue nào khớp thì sao?</summary>

Bị bỏ, không báo lỗi, trừ khi bật `mandatory`.

</details>

### Spring Boot

<details>
<summary><b>Câu 11:</b> Starter của RabbitMQ trong Spring Boot 4 tên gì?</summary>

`spring-boot-starter-rabbitmq`.

</details>

<details>
<summary><b>Câu 12:</b> Gửi tin bằng gì, nhận tin bằng gì?</summary>

`RabbitTemplate.convertAndSend` và `@RabbitListener`.

</details>

<details>
<summary><b>Câu 13:</b> Gửi object dạng JSON cần gì?</summary>

Bean `JacksonJsonMessageConverter`.

</details>

<details>
<summary><b>Câu 14:</b> Khai báo queue bằng bean <code>Queue</code> có tác dụng gì?</summary>

Ứng dụng tự tạo queue trên máy chủ khi kết nối, nếu chưa có.

</details>

<details>
<summary><b>Câu 15:</b> Đổi cấu hình của queue đã tồn tại thì sao?</summary>

Báo lỗi `inequivalent arg`. Phải xóa queue cũ hoặc đặt tên khác.

</details>

### Khi lỗi

<details>
<summary><b>Câu 16:</b> Ack là gì, Spring gửi lúc nào?</summary>

Xác nhận xử lý xong. Mặc định gửi khi phương thức nhận chạy xong không lỗi.

</details>

<details>
<summary><b>Câu 17:</b> Consumer chết giữa chừng thì tin đi đâu?</summary>

Quay lại queue, giao cho consumer khác.

</details>

<details>
<summary><b>Câu 18:</b> Mặc định ném ngoại lệ thì chuyện gì xảy ra?</summary>

Tin quay lại đầu hàng và được giao lại ngay, có thể lặp vô tận.

</details>

<details>
<summary><b>Câu 19:</b> Dead letter queue dùng để làm gì?</summary>

Chứa tin đã thử nhiều lần không được, để không chặn các tin khác và xem lại sau.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao thử lại nên chờ tăng dần?</summary>

Cho bên kia thời gian hồi phục, không dồn thêm tải.

</details>

<details>
<summary><b>Câu 21:</b> Lỗi nào không nên thử lại?</summary>

Lỗi vĩnh viễn như dữ liệu sai. Đưa thẳng sang dead letter.

</details>

### Không mất, không trùng

<details>
<summary><b>Câu 22:</b> "Ít nhất một lần" nghĩa là gì?</summary>

Tin không bị mất nhưng có thể được giao nhiều hơn một lần.

</details>

<details>
<summary><b>Câu 23:</b> Consumer chống trùng bằng cách nào?</summary>

Ghi mã tin vào bảng có khóa chính, cùng transaction với công việc.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao gửi tin trong transaction database vẫn có thể sai?</summary>

Tin đi rồi mà database rollback, thì tin nói về thứ không tồn tại.

</details>

<details>
<summary><b>Câu 25:</b> Outbox hoạt động thế nào?</summary>

Ghi tin vào bảng trong cùng transaction, một tác vụ khác đọc bảng và gửi đi.

</details>

<details>
<summary><b>Câu 26:</b> <code>FOR UPDATE SKIP LOCKED</code> trong outbox để làm gì?</summary>

Nhiều máy cùng chạy tác vụ mà không lấy trùng dòng.

</details>

<details>
<summary><b>Câu 27:</b> Muốn tin không mất khi RabbitMQ khởi động lại cần gì?</summary>

Queue `durable` và tin `persistent`. Cần chịu hỏng máy thì dùng quorum queue.

</details>

### Vận dụng

<details>
<summary><b>Câu 28:</b> <code>prefetch</code> là gì, việc nặng nên đặt thế nào?</summary>

Số tin một consumer ôm sẵn. Việc nặng nên đặt nhỏ để chia đều.

</details>

<details>
<summary><b>Câu 29:</b> Làm "nhắc sau 15 phút" bằng RabbitMQ thế nào?</summary>

Queue có TTL không ai nhận, hết hạn thì tin rơi sang queue có người nhận.

</details>

<details>
<summary><b>Câu 30:</b> Saga là gì?</summary>

Chuỗi transaction nhỏ ở nhiều dịch vụ, bước sau hỏng thì chạy bước bù cho các bước trước.

</details>

---

| [« Security, bài 4: OAuth2](../security/04-oauth2-login.md) | [Về đầu trang](#bài-1-hàng-đợi-tin-nhắn-với-rabbitmq-message-queue) | [Bài 2: Kafka »](./02-kafka.md) |
| :--- | :---: | ---: |
