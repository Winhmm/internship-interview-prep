# Bài 2: Dòng sự kiện với Kafka (Event Streaming)

> **Spring Boot · Nâng cao · Bài 2/10**
>
> RabbitMQ là hộp thư: đọc xong thì thư biến mất. **Kafka** là một cuốn nhật ký: ghi vào rồi thì nằm đó, ai cũng đọc được, đọc lại cũng được. Vì vậy nó hợp với lượng sự kiện khổng lồ và nhiều hệ thống cùng quan tâm một chuyện: lượt xem, vị trí xe, giao dịch.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu topic, partition, offset, consumer group bằng một hình ảnh duy nhất
- [x] Gửi và nhận sự kiện JSON với Spring Boot
- [x] Giữ đúng thứ tự cho từng khách hàng bằng key
- [x] Đọc lại từ đầu, và để nhiều nhóm cùng đọc
- [x] Xử lý sự kiện hỏng mà không kẹt cả dòng

**Bản đồ bài học:**

```mermaid
mindmap
  root((Kafka))
    Cuốn nhật ký
      Topic
      Partition
      Offset
    Gửi
      KafkaTemplate
      Key và thứ tự
    Nhận
      KafkaListener
      Consumer group
      Đọc lại từ đầu
    Khi lỗi
      Thử lại
      Dead letter topic
    So sánh
      Kafka
      RabbitMQ
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Lấy một cuốn sổ thật. Cho cả lớp ghi vào cuối, còn mỗi bạn đọc giữ một thẻ kẹp sách riêng. Đó là toàn bộ Kafka.
> 2. In ra partition và offset ở mọi tin nhận được. Nhìn vài phút là hiểu key hoạt động thế nào.
> 3. Đừng học Kafka như "RabbitMQ nhanh hơn". Hai thứ khác nhau từ ý tưởng.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: RabbitMQ](./01-rabbitmq.md), [Đa luồng](../../java-core/multithreading/01-threads.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cần `spring-boot-starter-kafka`. Chạy máy chủ bằng `docker run -d -p 9092:9092 apache/kafka:4.4.0`.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Chạy với máy chủ Kafka 4 thật. Các lệnh `kafka-...sh` nằm trong thư mục `/opt/kafka/bin` của container.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Gửi và nhận sự kiện đầu tiên](#1-gửi-và-nhận-sự-kiện-đầu-tiên)
2. [Key quyết định thứ tự](#2-key-quyết-định-thứ-tự)
3. [Consumer group: chia việc và cùng đọc](#3-consumer-group-chia-việc-và-cùng-đọc)
4. [Đọc lại từ đầu](#4-đọc-lại-từ-đầu)
5. [Khi một sự kiện bị hỏng](#5-khi-một-sự-kiện-bị-hỏng)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Phòng bảo vệ của khu chung cư có một **cuốn sổ trực**. Chuyện gì xảy ra cũng ghi vào **cuối sổ**: "8:05 xe hàng vào", "8:12 khách của anh Khang tới". Mỗi dòng có **số thứ tự**. Không ai tẩy xóa, không ai chen vào giữa.

Nhiều người đọc cuốn sổ đó. Chú tổ trưởng đọc để viết báo cáo. Cô kế toán đọc để tính phí gửi xe. Mỗi người có **một thẻ kẹp sách của riêng mình**: "tôi đọc tới dòng 120". Chú tổ trưởng đọc xong, cuốn sổ vẫn nguyên cho cô kế toán. Hôm sau có người mới tới, muốn xem từ đầu tháng? Cứ lật về dòng 1.

Chung cư có ba tòa, một cuốn sổ ghi không kịp. Ban quản lý tách thành **ba cuốn**, tòa A, B, C mỗi tòa một cuốn. Chuyện của tòa A luôn nằm trong cuốn A, **đúng thứ tự**. Còn chuyện tòa A với tòa B, cái nào trước cái nào sau thì không ai chắc.

Kế toán nhiều việc quá, cô rủ thêm hai người. Ba người, **mỗi người giữ một cuốn**. Người thứ tư tới thì ngồi chơi, vì hết sổ để giữ.

![Ba cuốn sổ trực của ba tòa, mỗi người đọc có một thẻ kẹp riêng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-advanced/02-story.png)

Đối chiếu sang Kafka:

- Bộ sổ trực là **topic**, mỗi cuốn là một **partition**.
- Số thứ tự dòng là **offset**. Thẻ kẹp sách là **offset đã commit**.
- Chú tổ trưởng và phòng kế toán là hai **consumer group**.
- "Tòa nào ghi cuốn nấy" là **key**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Topic** | Một dòng sự kiện có tên | Bộ sổ trực |
| **Partition** | Một phần của topic, có thứ tự riêng | Cuốn sổ của một tòa |
| **Offset** | Số thứ tự của sự kiện trong partition | Số dòng |
| **Consumer group** | Nhóm cùng chia nhau đọc một topic | Phòng kế toán |
| **Commit offset** | Ghi lại đã đọc tới đâu | Kẹp thẻ vào dòng 120 |
| **Lag** | Số sự kiện chưa kịp đọc | Còn 30 dòng chưa đọc |
| **Retention** | Giữ dữ liệu bao lâu | Sổ cũ hơn 7 ngày thì cất kho |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Gửi nhận được sự kiện, hiểu partition và key |
| **Lần hai** | 4, 5 | Nhiều nhóm cùng đọc, đọc lại, xử lý lỗi |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi về số partition, lag, Kafka hay RabbitMQ |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Gửi và nhận sự kiện đầu tiên

```java
// PageViewed.java
package com.example.demo;

public record PageViewed(String user, String page) { }
```

```java
// KafkaConfig.java
package com.example.demo;

import org.apache.kafka.clients.admin.NewTopic;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.config.TopicBuilder;
import org.springframework.kafka.support.converter.RecordMessageConverter;
import org.springframework.kafka.support.converter.StringJacksonJsonMessageConverter;

@Configuration
public class KafkaConfig {

    @Bean
    NewTopic views() { return TopicBuilder.name("views").partitions(3).replicas(1).build(); }

    @Bean
    RecordMessageConverter jsonEvents() { return new StringJacksonJsonMessageConverter(); }     // object thành JSON và ngược lại
}
```

```java
// ViewController.java
package com.example.demo;

import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.kafka.support.KafkaHeaders;
import org.springframework.messaging.support.MessageBuilder;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class ViewController {

    private final KafkaTemplate<String, Object> kafka;
    public ViewController(KafkaTemplate<String, Object> kafka) { this.kafka = kafka; }

    @PostMapping("/views")
    public void view(@RequestParam String user, @RequestParam String page) {
        kafka.send(MessageBuilder.withPayload(new PageViewed(user, page))
                .setHeader(KafkaHeaders.TOPIC, "views")
                .setHeader(KafkaHeaders.KEY, user)                          // cùng người dùng thì cùng partition
                .build());
    }
}
```

```java
// ViewListener.java
package com.example.demo;

import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.support.KafkaHeaders;
import org.springframework.messaging.handler.annotation.Header;
import org.springframework.stereotype.Component;

@Component
public class ViewListener {

    @KafkaListener(topics = "views", groupId = "thong-ke")
    public void count(PageViewed event,
                      @Header(KafkaHeaders.RECEIVED_PARTITION) int partition,
                      @Header(KafkaHeaders.OFFSET) long offset) {
        System.out.println(event.user() + " xem " + event.page() + "  (partition " + partition + ", offset " + offset + ")");
    }
}
```

```console
$ curl -X POST "localhost:8080/views?user=an&page=home"
$ curl -X POST "localhost:8080/views?user=chi&page=home"
$ curl -X POST "localhost:8080/views?user=an&page=toan-9"
$ curl -X POST "localhost:8080/views?user=lan&page=home"
$ curl -X POST "localhost:8080/views?user=an&page=thanh-toan"
```

**Cửa sổ chạy ứng dụng in ra:**

```text
an xem home  (partition 2, offset 0)
an xem toan-9  (partition 2, offset 1)
lan xem home  (partition 2, offset 2)
an xem thanh-toan  (partition 2, offset 3)
chi xem home  (partition 0, offset 0)
```

Nhìn các dòng của An: **cùng một partition**, offset tăng dần, đúng thứ tự An bấm. Chi ở partition khác, offset đếm riêng từ 0. Lan tình cờ chung partition với An: nhiều key có thể dùng chung một partition, nhưng một key không bao giờ nằm ở hai nơi.

---

## 2. Key quyết định thứ tự

Kafka chỉ hứa thứ tự **trong một partition**. Partition nào thì do key quyết định: `băm(key) % số partition`.

![Key đưa sự kiện của cùng một người vào cùng một partition](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-advanced/02-partitions.png)

| Bạn cần | Chọn key |
| :--- | :--- |
| Các bước của một đơn hàng theo đúng thứ tự | Mã đơn hàng |
| Mọi giao dịch của một tài khoản theo thứ tự | Số tài khoản |
| Không quan tâm thứ tự, chỉ cần chia đều | Không đặt key |

> [!WARNING]
> Tăng số partition thì phép chia lấy dư đổi, key cũ rơi sang partition **khác**. Trong một lúc, sự kiện cũ và mới của cùng một người nằm ở hai nơi, thứ tự bị xáo. Hãy chọn số partition dư ra từ đầu.

---

## 3. Consumer group: chia việc và cùng đọc

Hai luật, nhớ là đủ:

1. Trong **một** group, mỗi partition chỉ do **một** consumer đọc. Đó là chia việc.
2. **Hai** group khác nhau thì mỗi group đọc đủ **toàn bộ**. Đó là cùng quan tâm.

```java
// Listeners.java
package com.example.demo;

import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Component;

@Component
public class Listeners {

    @KafkaListener(topics = "orders", groupId = "kho", concurrency = "3")          // ba người chia nhau ba partition
    public void warehouse(ConsumerRecord<String, String> record) {
        System.out.println("kho (" + worker() + ") nhận " + record.key() + ", partition " + record.partition());
    }

    @KafkaListener(topics = "orders", groupId = "email")
    public void email(ConsumerRecord<String, String> record) {
        System.out.println("email nhận " + record.key());
    }

    private String worker() {
        String thread = Thread.currentThread().getName();                           // ...#0-2-C-1
        return "người " + thread.replaceAll(".*-(\\d+)-C-.*", "$1");
    }
}
```

```java
// OrderController.java
package com.example.demo;

import org.apache.kafka.clients.admin.NewTopic;
import org.springframework.context.annotation.Bean;
import org.springframework.kafka.config.TopicBuilder;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class OrderController {
    private final KafkaTemplate<String, String> kafka;
    public OrderController(KafkaTemplate<String, String> kafka) { this.kafka = kafka; }

    @Bean static NewTopic orders() { return TopicBuilder.name("orders").partitions(3).build(); }

    @PostMapping("/orders/{id}")
    public void place(@PathVariable String id) { kafka.send("orders", id, "đơn " + id); }
}
```

```console
$ curl -X POST localhost:8080/orders/A1
$ curl -X POST localhost:8080/orders/A3
$ curl -X POST localhost:8080/orders/A5
$ curl -X POST localhost:8080/orders/A6
$ kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group kho | awk '{printf "%-8s %-10s %-15s %-15s %s\n", $2, $3, $4, $5, $6}'

TOPIC    PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
orders   0          2               2               0
orders   2          1               1               0
orders   1          1               1               0
```

**Cửa sổ chạy ứng dụng in ra:**

```text
email nhận A1
email nhận A3
email nhận A5
email nhận A6
kho (người 0) nhận A1, partition 0
kho (người 0) nhận A6, partition 0
kho (người 1) nhận A3, partition 1
kho (người 2) nhận A5, partition 2
```

Bốn đơn, group `kho` chia nhau xử lý, group `email` nhận đủ cả bốn. Cột `LAG` là số sự kiện chưa đọc. **Đây là con số quan trọng nhất cần theo dõi**: lag tăng mãi nghĩa là đọc không kịp ghi.

Topic có 3 partition thì tối đa 3 consumer làm việc trong một group. Người thứ tư ngồi không. Muốn chia cho nhiều người hơn thì phải có nhiều partition hơn.

---

## 4. Đọc lại từ đầu

Dữ liệu vẫn nằm đó sau khi đọc. Tháng sau thêm tính năng gợi ý khóa học, cần toàn bộ lượt xem từ trước tới nay: tạo một **group mới**, bảo nó bắt đầu từ đầu:

```java
@KafkaListener(topics = "views", groupId = "goi-y", properties = "auto.offset.reset=earliest")
public void learn(PageViewed event) { ... }
```

`auto.offset.reset` chỉ có tác dụng khi group **chưa có** thẻ kẹp sách nào:

| Giá trị | Group mới bắt đầu từ đâu |
| :--- | :--- |
| `latest` (mặc định) | Từ bây giờ, bỏ qua chuyện cũ |
| `earliest` | Từ sự kiện cũ nhất còn giữ |

Phát hiện code tính sai suốt ba ngày? Sửa code, dừng ứng dụng, kéo thẻ kẹp về ba ngày trước, chạy lại:

```java
// ScoreListener.java
package com.example.demo;

import org.apache.kafka.clients.admin.NewTopic;
import org.springframework.context.annotation.Bean;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.config.TopicBuilder;
import org.springframework.stereotype.Component;

@Component
public class ScoreListener {
    @Bean static NewTopic scores() { return TopicBuilder.name("scores").partitions(1).build(); }

    @KafkaListener(topics = "scores", groupId = "bang-diem", properties = "auto.offset.reset=earliest")
    public void read(String score) { System.out.println("đọc " + score); }
}
```

```java
// ScoreController.java
package com.example.demo;

import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class ScoreController {
    private final KafkaTemplate<String, String> kafka;
    public ScoreController(KafkaTemplate<String, String> kafka) { this.kafka = kafka; }
    @PostMapping("/scores/{score}") public void add(@PathVariable String score) { kafka.send("scores", score); }
}
```

```console
$ curl -X POST localhost:8080/scores/7
$ curl -X POST localhost:8080/scores/8
$ curl -X POST localhost:8080/scores/9
```

Chạy lần đầu

```text
đọc 7
đọc 8
đọc 9
```

Dừng ứng dụng, kéo thẻ về đầu, rồi chạy lại:

```console
$ kafka-consumer-groups.sh --bootstrap-server localhost:9092 --group bang-diem --topic scores \
  --reset-offsets --to-earliest --execute
```

**Kết quả:**

```text
đọc 7
đọc 8
đọc 9
```

Ba điểm số được đọc lại lần nữa, dù đã xử lý từ lần trước. RabbitMQ không làm được điều này.

---

## 5. Khi một sự kiện bị hỏng

Offset phải đi **lần lượt**. Sự kiện số 5 hỏng, thử mãi không được, thì số 6, 7, 8 phía sau cũng đứng chờ. Giải pháp: thử vài lần, rồi chép nó sang một topic riêng và đi tiếp.

```java
// ErrorConfig.java
package com.example.demo;

import org.apache.kafka.clients.admin.NewTopic;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.kafka.config.TopicBuilder;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.kafka.listener.CommonErrorHandler;
import org.springframework.kafka.listener.DeadLetterPublishingRecoverer;
import org.springframework.kafka.listener.DefaultErrorHandler;
import org.springframework.util.backoff.FixedBackOff;

@Configuration
public class ErrorConfig {

    @Bean
    CommonErrorHandler errorHandler(KafkaTemplate<Object, Object> template) {
        DeadLetterPublishingRecoverer toDeadTopic = new DeadLetterPublishingRecoverer(template);
        DefaultErrorHandler handler = new DefaultErrorHandler(toDeadTopic, new FixedBackOff(200, 2));   // chờ 200ms, thử lại 2 lần
        handler.addNotRetryableExceptions(IllegalArgumentException.class);                              // dữ liệu sai: khỏi thử
        return handler;
    }

    @Bean NewTopic payments() { return TopicBuilder.name("payments").partitions(1).build(); }
}
```

```java
// PaymentListener.java
package com.example.demo;

import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.support.KafkaHeaders;
import org.springframework.messaging.handler.annotation.Header;
import org.springframework.stereotype.Component;

@Component
public class PaymentListener {

    private int attempts;

    @KafkaListener(topics = "payments", groupId = "thu-tien", properties = "auto.offset.reset=earliest")
    public void charge(String payment) {
        if (payment.equals("sai-dinh-dang")) throw new IllegalArgumentException("không đọc được");
        if (payment.equals("mang-loi")) {
            System.out.println("thử lần " + ++attempts + ": " + payment);
            throw new IllegalStateException("ngân hàng không trả lời");
        }
        System.out.println("thu xong: " + payment);
    }

    @KafkaListener(topics = "payments-dlt", groupId = "truc-ban", properties = "auto.offset.reset=earliest")
    public void dead(String payment, @Header(KafkaHeaders.DLT_ORIGINAL_OFFSET) long offset) {
        System.out.println("cần người xem: " + payment + " (offset gốc " + offset + ")");
    }
}
```

```java
// PaymentController.java
package com.example.demo;

import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class PaymentController {
    private final KafkaTemplate<String, String> kafka;
    public PaymentController(KafkaTemplate<String, String> kafka) { this.kafka = kafka; }
    @PostMapping("/payments/{payment}") public void pay(@PathVariable String payment) { kafka.send("payments", payment); }
}
```

```console
$ curl -X POST localhost:8080/payments/don-1
$ curl -X POST localhost:8080/payments/mang-loi
$ curl -X POST localhost:8080/payments/sai-dinh-dang
$ curl -X POST localhost:8080/payments/don-2
```

**Cửa sổ chạy ứng dụng in ra:**

```text
cần người xem: mang-loi (offset gốc 1)
cần người xem: sai-dinh-dang (offset gốc 2)
thu xong: don-1
thu xong: don-2
thử lần 1: mang-loi
thử lần 2: mang-loi
thử lần 3: mang-loi
```

`don-2` vẫn được thu tiền. Hai sự kiện hỏng nằm ở `payments-dlt` chờ người xem.

`DefaultErrorHandler` đứng chờ tại chỗ khi thử lại, các sự kiện sau cũng chờ. Cần thử lại cách nhau vài phút mà không chặn ai thì dùng `@RetryableTopic`: nó đưa sự kiện sang các topic phụ có hẹn giờ. Đổi lại, thứ tự không còn được giữ.

> [!NOTE]
> Giống RabbitMQ, Kafka giao **ít nhất một lần**. Ứng dụng xử lý xong mà sập trước khi kẹp thẻ thì lúc sống lại sẽ đọc lại. Consumer phải chống trùng, và gửi tin nên dùng **outbox**, xem [bài 1](./01-rabbitmq.md#5-không-mất-không-trùng).

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Nên có bao nhiêu partition?

Bằng số consumer tối đa bạn nghĩ sẽ cần, cộng dư một chút: 6 hoặc 12 cho phần lớn ứng dụng. Tăng được, **không giảm được**, và tăng thì xáo key.

### 6.2. Rebalance là gì?

Khi một consumer vào hoặc ra khỏi group, Kafka chia lại partition. Trong lúc chia, một số partition tạm không ai đọc. Xử lý một sự kiện quá lâu (quá `max.poll.interval.ms`, mặc định 5 phút) thì Kafka tưởng bạn đã chết và chia lại, sự kiện bị giao cho người khác. Việc lâu thì giảm `max.poll.records`, hoặc đẩy sang chỗ khác xử lý.

Kafka 4 có cách chia mới êm hơn, máy chủ tự điều phối và chỉ đổi đúng partition cần đổi. Bật bằng `spring.kafka.consumer.properties.group.protocol=consumer`.

### 6.3. Dữ liệu giữ bao lâu?

Theo thời gian (mặc định 7 ngày) hoặc dung lượng. Kiểu **compact** thì chỉ giữ giá trị mới nhất của mỗi key, hợp để làm bản sao trạng thái, ví dụ "giá hiện tại của từng sản phẩm".

### 6.4. `acks` là gì?

Producer chờ bao nhiêu máy xác nhận. `acks=all` (mặc định) là chờ mọi bản sao đang đồng bộ ghi xong. Đi cùng `min.insync.replicas=2` và 3 bản sao thì mất một máy không mất dữ liệu.

### 6.5. Kafka còn cần ZooKeeper không?

Không. Từ Kafka 4, ZooKeeper bị bỏ hẳn, thay bằng **KRaft** nằm ngay trong Kafka. Tài liệu nào còn dạy cài ZooKeeper là tài liệu cũ.

### 6.6. Kafka hay RabbitMQ?

| | RabbitMQ | Kafka |
| :--- | :--- | :--- |
| Ý tưởng | Hộp thư | Cuốn nhật ký |
| Đọc xong | Tin biến mất | Tin vẫn còn |
| Thêm người đọc mới | Chỉ nhận tin từ lúc nối vào | Đọc lại được từ đầu |
| Phân loại tin | Rất linh hoạt: topic, header, ưu tiên | Đơn giản: topic và key |
| Thứ tự | Khó giữ khi nhiều consumer | Giữ theo key |
| Lượng tin | Hàng chục nghìn mỗi giây | Hàng triệu mỗi giây |
| Vận hành | Dễ hơn | Cần hiểu nhiều hơn |

**Giao việc** ("gửi email này đi") thì RabbitMQ. **Ghi lại chuyện đã xảy ra** cho nhiều hệ thống cùng dùng thì Kafka. Dự án nhỏ, chưa rõ cần gì: RabbitMQ, hoặc chưa cần cả hai.

---

## 7. Đoán kết quả

### 7.1. Ai ngồi chơi?

Topic có 4 partition. Group có 6 consumer.

<details>
<summary><b>Xem đáp án</b></summary>

Bốn người làm, **hai người không nhận gì cả**. Họ chỉ có ích như người dự phòng: ai đó chết thì thế chỗ.

</details>

### 7.2. Có nhận được không?

Bạn gửi 10 sự kiện vào topic. Sau đó mới chạy ứng dụng nhận lần đầu tiên, với `groupId` mới và cấu hình mặc định.

<details>
<summary><b>Xem đáp án</b></summary>

**Không nhận gì.** Mặc định là `latest`: group mới bắt đầu từ lúc này trở đi. Đặt `spring.kafka.consumer.auto-offset-reset=earliest`. Đây là câu hỏi số một của người mới dùng Kafka.

</details>

---

## 8. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Nối được nhưng rồi `Connection to node ... could not be established` | `advertised.listeners` trả về tên mà máy bạn không hiểu | Trong Docker, khai đúng địa chỉ cho bên ngoài |
| Consumer mới không nhận sự kiện cũ | `auto.offset.reset` là `latest` | `earliest` |
| Một sự kiện lỗi, log lặp mãi | Dữ liệu không đọc được thành object | `ErrorHandlingDeserializer`, hoặc nhận chuỗi rồi chuyển đổi, có dead letter topic |
| Sự kiện của một đơn bị xử lý lộn xộn | Không đặt key | Dùng mã đơn làm key |
| Rebalance liên tục | Xử lý quá lâu | Giảm `max.poll.records` |
| Thêm máy mà không nhanh hơn | Số partition ít hơn số consumer | Tăng partition từ đầu |

---

## 9. Tóm tắt nhanh

- Topic là nhật ký chỉ ghi thêm, chia thành partition. Offset là số dòng.
- `KafkaTemplate` để gửi, `@KafkaListener` để nhận.
- Thứ tự chỉ có **trong một partition**. Cùng key thì cùng partition.
- Cùng group: chia việc. Khác group: ai cũng nhận đủ.
- Đọc xong không mất. Kéo offset về là đọc lại được.
- `DefaultErrorHandler` và dead letter topic để không kẹt.
- Theo dõi **lag**.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Chọn key

Chọn key cho: a) vị trí xe giao hàng gửi mỗi 2 giây b) log của mọi máy chủ c) nạp và rút tiền trong ví

<details>
<summary><b>Xem đáp án</b></summary>

a) Mã xe: các vị trí của một xe phải đúng thứ tự. b) Không cần key, chia đều cho nhanh. c) Mã ví: rút trước nạp sau là hỏng số dư.

</details>

### 10.2. Vừa: Đếm lượt xem theo lô

Ghi database mỗi lượt xem thì quá chậm. Nhận **cả lô**, gộp theo trang, rồi ghi một lần cho mỗi trang.

```text
một lô 300 lượt xem: {home=100, toan-9=200}
```

<details>
<summary><b>Gợi ý</b></summary>

`@KafkaListener(batch = "true")` và tham số kiểu `List`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// ViewCounter.java
package com.example.demo;

import org.apache.kafka.clients.admin.NewTopic;
import org.springframework.context.annotation.Bean;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.kafka.config.TopicBuilder;
import org.springframework.stereotype.Component;

import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Collectors;

@Component
public class ViewCounter {

    @Bean static NewTopic pages() { return TopicBuilder.name("pages").partitions(1).build(); }

    @KafkaListener(topics = "pages", groupId = "dem", batch = "true",
            properties = {"auto.offset.reset=earliest", "fetch.min.bytes=100000", "fetch.max.wait.ms=1000"})
    public void count(List<String> pages) {
        Map<String, Long> totals = new TreeMap<>(pages.stream()
                .collect(Collectors.groupingBy(p -> p, Collectors.counting())));
        System.out.println("một lô " + pages.size() + " lượt xem: " + totals);       // ở đây ghi database một lần
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.context.event.ApplicationStartedEvent;
import org.springframework.context.ApplicationListener;
import org.springframework.context.annotation.Bean;
import org.springframework.kafka.core.KafkaTemplate;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) { SpringApplication.run(DemoApplication.class, args); }

    @Bean
    ApplicationListener<ApplicationStartedEvent> visitors(KafkaTemplate<String, String> kafka) {
        return event -> { for (int i = 0; i < 300; i++) kafka.send("pages", i % 3 == 0 ? "home" : "toan-9"); };
    }
}
```

`fetch.min.bytes` và `fetch.max.wait.ms` bảo Kafka: "đợi tối đa 1 giây cho đủ một lô rồi hãy đưa". Trễ thêm một giây, đổi lại ít lần ghi database hơn hàng trăm lần.

</details>

### 10.3. Khó: Số dư từ sự kiện

Topic `wallet` chứa mọi lần nạp, rút, key là mã ví. Muốn có số dư hiện tại mà **không** lưu cột số dư, chỉ dựa vào sự kiện. Thiết kế thế nào, và khởi động lại sau một năm với một tỉ sự kiện thì sao?

<details>
<summary><b>Gợi ý</b></summary>

Cộng dồn từ đầu. Để không phải cộng lại từ đầu mỗi lần, lưu kết quả giữa chừng.

</details>

<details>
<summary><b>Lời giải</b></summary>

Đây là ý tưởng **event sourcing**: sự kiện là gốc, số dư chỉ là kết quả tính ra. Consumer đọc từng sự kiện và cộng vào bảng `balances(wallet_id, amount, last_offset)`. Ghi `last_offset` **cùng transaction** với số dư, nên đọc trùng thì bỏ qua được.

Khởi động lại: đọc tiếp từ `last_offset`, không phải từ đầu. Bảng `balances` là **snapshot**. Nghi ngờ tính sai thì xóa bảng, đọc lại từ đầu với code mới. Topic phải đặt giữ vĩnh viễn (`retention.ms=-1`), hoặc chép dần sang nơi lưu trữ lâu dài.

Thư viện **Kafka Streams** làm sẵn việc này: `stream.groupByKey().aggregate(...)`, tự giữ trạng thái và tự khôi phục.

</details>

---

## 11. Câu hỏi ôn tập

### Cuốn nhật ký

<details>
<summary><b>Câu 1:</b> Kafka khác hàng đợi truyền thống ở điểm nào?</summary>

Sự kiện đọc xong vẫn còn, nhiều nhóm đọc độc lập và đọc lại được.

</details>

<details>
<summary><b>Câu 2:</b> Topic và partition là gì?</summary>

Topic là dòng sự kiện có tên. Partition là một phần của topic, có thứ tự riêng.

</details>

<details>
<summary><b>Câu 3:</b> Offset là gì?</summary>

Số thứ tự của sự kiện trong một partition.

</details>

<details>
<summary><b>Câu 4:</b> Commit offset nghĩa là gì?</summary>

Ghi lại group đã xử lý tới đâu, để lần sau đọc tiếp từ đó.

</details>

<details>
<summary><b>Câu 5:</b> Lag là gì, tăng mãi nói lên điều gì?</summary>

Số sự kiện chưa đọc. Tăng mãi là đọc chậm hơn ghi.

</details>

<details>
<summary><b>Câu 6:</b> Retention là gì?</summary>

Thời gian hoặc dung lượng giữ dữ liệu, mặc định 7 ngày.

</details>

### Key và thứ tự

<details>
<summary><b>Câu 7:</b> Kafka bảo đảm thứ tự trong phạm vi nào?</summary>

Trong một partition, không phải cả topic.

</details>

<details>
<summary><b>Câu 8:</b> Key dùng để làm gì?</summary>

Quyết định partition. Cùng key thì cùng partition, nên đúng thứ tự.

</details>

<details>
<summary><b>Câu 9:</b> Không đặt key thì sao?</summary>

Sự kiện được chia đều cho các partition, không giữ thứ tự.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao tăng số partition có thể làm xáo thứ tự?</summary>

Phép chia key đổi, sự kiện mới của cùng key sang partition khác.

</details>

<details>
<summary><b>Câu 11:</b> Có giảm số partition được không?</summary>

Không. Phải tạo topic mới rồi chép sang.

</details>

### Consumer group

<details>
<summary><b>Câu 12:</b> Trong một group, một partition có mấy consumer đọc?</summary>

Đúng một.

</details>

<details>
<summary><b>Câu 13:</b> Topic 3 partition, group 5 consumer thì sao?</summary>

Ba người làm, hai người ngồi dự phòng.

</details>

<details>
<summary><b>Câu 14:</b> Muốn hai hệ thống cùng nhận đủ mọi sự kiện thì làm gì?</summary>

Cho mỗi hệ thống một `groupId` riêng.

</details>

<details>
<summary><b>Câu 15:</b> <code>concurrency = "3"</code> làm gì?</summary>

Chạy ba consumer trong cùng ứng dụng, chia nhau partition.

</details>

<details>
<summary><b>Câu 16:</b> Rebalance là gì?</summary>

Chia lại partition khi có consumer vào hoặc ra khỏi group.

</details>

<details>
<summary><b>Câu 17:</b> Xử lý một sự kiện quá 5 phút thì gặp gì?</summary>

Kafka coi consumer đã chết, chia partition cho người khác, sự kiện bị xử lý lại.

</details>

### Đọc lại và lỗi

<details>
<summary><b>Câu 18:</b> <code>auto.offset.reset=earliest</code> có tác dụng khi nào?</summary>

Khi group chưa có offset nào được ghi.

</details>

<details>
<summary><b>Câu 19:</b> Chạy lại ba ngày dữ liệu bằng cách nào?</summary>

Dừng ứng dụng, dùng `kafka-consumer-groups.sh --reset-offsets`, rồi chạy lại.

</details>

<details>
<summary><b>Câu 20:</b> Một sự kiện hỏng ảnh hưởng gì tới các sự kiện sau?</summary>

Chặn cả partition, vì offset phải đi lần lượt.

</details>

<details>
<summary><b>Câu 21:</b> <code>DefaultErrorHandler</code> làm gì?</summary>

Thử lại theo số lần và khoảng chờ đã cấu hình, rồi giao cho phần xử lý cuối cùng.

</details>

<details>
<summary><b>Câu 22:</b> Dead letter topic là gì?</summary>

Topic chứa sự kiện đã thử nhiều lần không được, tên mặc định thêm `-dlt`.

</details>

<details>
<summary><b>Câu 23:</b> <code>@RetryableTopic</code> khác gì <code>DefaultErrorHandler</code>?</summary>

Thử lại qua topic phụ, không chặn sự kiện khác, nhưng mất thứ tự.

</details>

<details>
<summary><b>Câu 24:</b> Kafka giao tin theo cam kết nào?</summary>

Ít nhất một lần. Consumer phải chống trùng.

</details>

### Vận dụng

<details>
<summary><b>Câu 25:</b> <code>acks=all</code> nghĩa là gì?</summary>

Producer chờ mọi bản sao đang đồng bộ ghi xong mới coi là thành công.

</details>

<details>
<summary><b>Câu 26:</b> Kafka 4 còn dùng ZooKeeper không?</summary>

Không, dùng KRaft có sẵn bên trong.

</details>

<details>
<summary><b>Câu 27:</b> Khi nào chọn RabbitMQ thay vì Kafka?</summary>

Giao việc, phân loại phức tạp, quy mô vừa, muốn vận hành đơn giản.

</details>

<details>
<summary><b>Câu 28:</b> Khi nào chọn Kafka?</summary>

Lượng sự kiện rất lớn, nhiều hệ thống cùng đọc, cần đọc lại hoặc giữ thứ tự theo key.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao nên nhận theo lô khi ghi database?</summary>

Gộp nhiều sự kiện thành ít lần ghi, nhanh hơn nhiều.

</details>

<details>
<summary><b>Câu 30:</b> Compact topic giữ lại gì?</summary>

Giá trị mới nhất của mỗi key.

</details>

---

| [« Bài 1: RabbitMQ](./01-rabbitmq.md) | [Về đầu trang](#bài-2-dòng-sự-kiện-với-kafka-event-streaming) | [Bài 3: Spring Batch »](./03-spring-batch.md) |
| :--- | :---: | ---: |
