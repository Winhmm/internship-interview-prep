# Bài 4: Tách hệ thống thành nhiều dịch vụ (Microservices)

> **Spring Boot · Nâng cao · Bài 4/7**
>
> Microservices không phải là "viết code hiện đại hơn". Nó là cách **đổi** một loại rắc rối lấy loại khác: bớt giẫm chân nhau khi nhiều nhóm cùng làm, nhưng thêm mạng chập chờn, dữ liệu nằm nhiều nơi, và lỗi khó lần theo. Bài này dạy cả hai mặt, rồi cho bạn chạy thật ba dịch vụ trên máy mình.

**Sau bài này bạn sẽ nắm được:**

- [x] Biết khi nào **không** nên tách
- [x] Tách dịch vụ theo nghiệp vụ, mỗi dịch vụ một database
- [x] Gọi dịch vụ khác có thời hạn, thử lại, và ngắt mạch
- [x] Dựng cổng vào chung (API gateway)
- [x] Hiểu service discovery, cấu hình chung, theo dấu một request

**Bản đồ bài học:**

```mermaid
mindmap
  root((Microservices))
    Có nên tách
      Monolith
      Monolith có module
      Nhiều dịch vụ
    Gọi nhau
      HTTP
      Tin nhắn
    Khi bên kia chết
      Timeout
      Retry
      Circuit breaker
      Fallback
    Hạ tầng
      Gateway
      Discovery
      Cấu hình
      Theo dấu
    Dữ liệu
      Mỗi nơi một kho
      Saga
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Chạy ba ứng dụng ở mục 5, rồi **tắt từng cái**. Quan sát cái nào còn sống. Đó là bài học chính.
> 2. Khi dạy, chia lớp thành ba nhóm, mỗi nhóm một "dịch vụ", chỉ được liên lạc bằng giấy. Sau mười phút ai cũng hiểu cái giá của việc tách.
> 3. Trước mỗi lời gọi qua mạng, hỏi: "Nếu nó không bao giờ trả lời thì sao?".

> [!NOTE]
> **Kiến thức cần có trước:** [Gọi API ngoài](../basics/13-files-email-and-external-apis.md), [RabbitMQ](./01-rabbitmq.md), [Docker Compose](../../devops/docker/06-docker-compose.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 1 phần căn bản](../basics/01-overview.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Mỗi dịch vụ là một dự án riêng với `spring-boot-starter-webmvc`. Thêm `spring-boot-starter-restclient` để gọi nhau, `resilience4j-circuitbreaker` cho mục 4, `spring-cloud-starter-gateway-server-webmvc` cho mục 5.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Nhiều ứng dụng chạy cùng lúc ở các cổng khác nhau.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Có nên tách không?](#1-có-nên-tách-không)
2. [Cắt ở đâu?](#2-cắt-ở-đâu)
3. [Hai dịch vụ gọi nhau](#3-hai-dịch-vụ-gọi-nhau)
4. [Đừng để chết chùm](#4-đừng-để-chết-chùm)
5. [Cổng vào chung](#5-cổng-vào-chung)
6. [Phần còn lại của bức tranh](#6-phần-còn-lại-của-bức-tranh)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán của bác Hải bán phở, cà phê và bánh ngọt trong **một** gian bếp. Lúc đầu rất tiện: thiếu đường thì với tay sang bên cạnh. Sáu người thì vui. Hai mươi người thì không: người làm bánh chờ người nấu phở nhường bếp, sửa ống nước là cả quán nghỉ.

Bác tách thành **ba quán** trên cùng con phố. Quán nào lo việc quán nấy, mở cửa giờ nào tùy ý. Quán bánh sửa bếp thì phở vẫn bán.

Nhưng giờ thiếu đường thì phải **gọi điện**. Có hôm quán bánh không nghe máy. Cô bán cà phê đứng cầm điện thoại chờ, khách xếp hàng dài sau lưng. Bác Hải dạy: "Đợi **mười giây** thôi. Gọi lại hai lần không được thì **treo máy**, nửa tiếng sau hẵng gọi. Trong lúc đó nói với khách là hôm nay không có bánh".

Khách cũng rối, không biết quán nào ở đâu. Bác đặt một **quầy đón** đầu phố: "Anh chị cần gì cứ hỏi ở đây".

![Một gian bếp chung thành ba quán, gọi điện cho nhau, và quầy đón ở đầu phố](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-advanced/04-story.png)

Đối chiếu sang phần mềm:

- Một gian bếp là **monolith**. Ba quán là **microservices**.
- Đợi mười giây là **timeout**. Gọi lại là **retry**.
- Treo máy, nửa tiếng sau hẵng gọi là **circuit breaker**.
- "Hôm nay không có bánh" là **fallback**. Quầy đón là **API gateway**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Monolith** | Cả hệ thống là một ứng dụng | Một gian bếp |
| **Microservice** | Ứng dụng nhỏ lo trọn một phần nghiệp vụ | Một quán |
| **Timeout** | Thời gian tối đa chịu chờ | Đợi mười giây |
| **Circuit breaker** | Cầu dao: lỗi nhiều thì tạm ngưng gọi | Treo máy, nửa tiếng sau thử lại |
| **Fallback** | Cách trả lời khi không gọi được | "Hôm nay không có bánh" |
| **API gateway** | Cổng vào chung | Quầy đón đầu phố |
| **Service discovery** | Cách tìm địa chỉ của nhau | Danh bạ của phố |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Biết khi nào tách, hai dịch vụ gọi được nhau |
| **Lần hai** | 4, 5 | Hệ thống không chết chùm, có cổng vào chung |
| **Khi ôn phỏng vấn** | 6, 7 | Trả lời về dữ liệu phân tán, discovery, theo dấu request |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Có nên tách không?

| | Monolith | Microservices |
| :--- | :--- | :--- |
| Viết và chạy thử | Một dự án, một lệnh | Mở năm dự án mới chạy được một màn hình |
| Gọi phần khác | Gọi hàm, gần như không hỏng | Gọi mạng, **chắc chắn có lúc hỏng** |
| Transaction | Một `@Transactional` | Không có, phải dùng saga |
| Triển khai | Cả khối | Từng phần |
| Mở rộng | Cả khối | Chỉ phần đang nóng |
| Hợp với | Hầu hết dự án, nhóm dưới 20 người | Nhiều nhóm độc lập, quy mô lớn |

**Câu trả lời thật lòng**: dự án mới hãy bắt đầu bằng monolith, nhưng **chia module rõ ràng** bên trong: `course`, `order`, `payment`, mỗi module một package, chỉ gọi nhau qua service, không đọc bảng của nhau. Cách này gọi là **modular monolith**. Sau này module nào thật sự cần thì tách ra, đường cắt đã có sẵn.

Dấu hiệu nên tách: các nhóm chờ nhau để phát hành, một phần cần nhiều máy hơn hẳn phần còn lại, một phần cần công nghệ khác.

---

## 2. Cắt ở đâu?

Cắt theo **nghiệp vụ**, không cắt theo tầng kỹ thuật:

| Cắt sai | Cắt đúng |
| :--- | :--- |
| Dịch vụ "database", dịch vụ "giao diện", dịch vụ "tiện ích" | Dịch vụ khóa học, đơn hàng, thanh toán |
| Thêm một trường phải sửa cả ba | Thêm một trường chỉ sửa một |

Hai luật cứng:

1. **Mỗi dịch vụ một database.** Không ai được đọc bảng của người khác. Đọc chung là buộc chặt vào nhau, đổi tên một cột làm hỏng hai dịch vụ.
2. **Một yêu cầu thường ngày không nên đi qua quá hai, ba dịch vụ.** Nếu phải đi qua sáu, bạn cắt sai chỗ, thành "monolith phân tán": gánh đủ cái dở của cả hai.

---

## 3. Hai dịch vụ gọi nhau

**Dịch vụ khóa học**, cổng 8081. Có thêm một công tắc để lát nữa giả lập sự cố:

```java
// com/example/course/CourseApplication.java
package com.example.course;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.server.ResponseStatusException;

@SpringBootApplication
@RestController
public class CourseApplication {

    public static void main(String[] args) { SpringApplication.run(CourseApplication.class, args); }

    record Course(long id, String title, int fee) { }
    private volatile String mode = "ok";

    @GetMapping("/courses/{id}")
    public Course find(@PathVariable long id) throws InterruptedException {
        if (mode.equals("slow")) Thread.sleep(5_000);
        if (mode.equals("broken")) throw new ResponseStatusException(HttpStatus.SERVICE_UNAVAILABLE);
        return new Course(id, "Toán 9", 800);
    }

    @PostMapping("/mode/{value}") public void mode(@PathVariable String value) { mode = value; }
}
```

**Dịch vụ đơn hàng**, cổng 8080. Khai báo lời gọi bằng một interface, Spring viết phần còn lại:

```java
// CourseClient.java
package com.example.demo;

import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.service.annotation.GetExchange;
import org.springframework.web.service.annotation.HttpExchange;

@HttpExchange("/courses")
public interface CourseClient {

    record CourseView(long id, String title, int fee) { }              // bản của MÌNH, chỉ những gì mình cần

    @GetExchange("/{id}")
    CourseView find(@PathVariable long id);
}
```

```java
// ClientConfig.java
package com.example.demo;

import org.springframework.context.annotation.Configuration;
import org.springframework.web.service.registry.ImportHttpServices;

@Configuration
@ImportHttpServices(group = "courses", types = CourseClient.class)
public class ClientConfig { }
```

```properties
# application.properties
spring.http.serviceclient.courses.base-url=http://localhost:8081
spring.http.serviceclient.courses.connect-timeout=500ms
spring.http.serviceclient.courses.read-timeout=1s
```

```java
// OrderController.java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class OrderController {

    private final CourseClient courses;
    public OrderController(CourseClient courses) { this.courses = courses; }

    @GetMapping("/orders/preview/{courseId}")
    public String preview(@PathVariable long courseId) {
        CourseClient.CourseView course = courses.find(courseId);
        return course.title() + ", phải trả " + course.fee();
    }
}
```

```console
$ curl localhost:8080/orders/preview/5
Toán 9, phải trả 800
$ curl -s -o /dev/null -w "%{http_code} sau %{time_total} giây\n" localhost:8080/orders/preview/5 | sed -E 's/([0-9]\.[0-9])[0-9]*/\1/'
500 sau 1.0 giây
```

Lần thứ hai, dịch vụ khóa học bị treo 5 giây. Nhờ `read-timeout=1s`, ta bỏ cuộc sau **1 giây**. Không đặt timeout thì mỗi request của khách giữ một thread chờ, chẳng mấy chốc hết thread, và dịch vụ đơn hàng **chết theo** dù bản thân không có lỗi gì.

> [!NOTE]
> `CourseView` ở dịch vụ đơn hàng chỉ có ba trường, dù bên kia có thể trả về hai mươi. Đừng làm một thư viện chung chứa mọi DTO cho cả hai bên: đổi một chỗ là phải triển khai lại tất cả.

---

## 4. Đừng để chết chùm

### 4.1. Thử lại, có chừng mực

Lỗi mạng thoáng qua thì gọi lại là xong. Spring Framework 7 có sẵn:

```java
@Configuration @EnableResilientMethods
class ResilienceConfig { }

@Retryable(maxRetries = 2, delay = 200, multiplier = 2, jitter = 50, includes = ResourceAccessException.class)
public CourseView find(long id) { return client.find(id); }
```

Ba điều phải nhớ: chỉ thử lại với việc **gọi hai lần không sao** (đọc, hoặc có `Idempotency-Key`), chờ **tăng dần** và lệch ngẫu nhiên, và **đừng** thử lại ở mọi tầng. Ba tầng, mỗi tầng ba lần là 27 lời gọi dội vào một dịch vụ đang hấp hối.

### 4.2. Cầu dao

![Ba trạng thái của circuit breaker: đóng, mở, hé mở](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-advanced/04-breaker.png)

Bên kia đã chết hẳn thì gọi thêm chỉ tốn thời gian. **Circuit breaker** đếm tỉ lệ lỗi. Quá ngưỡng thì **mở mạch**: từ chối ngay, không gọi nữa. Sau một lúc thì thử một lời gọi. Được thì đóng lại như cũ.

```java
// SafeCourseClient.java
package com.example.demo;

import io.github.resilience4j.circuitbreaker.CallNotPermittedException;
import io.github.resilience4j.circuitbreaker.CircuitBreaker;
import io.github.resilience4j.circuitbreaker.CircuitBreakerConfig;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClientException;

import java.time.Duration;
import java.util.Map;
import java.util.Optional;
import java.util.concurrent.ConcurrentHashMap;

@Component
public class SafeCourseClient {

    private static final Logger log = LoggerFactory.getLogger(SafeCourseClient.class);

    private final CourseClient client;
    private final Map<Long, CourseClient.CourseView> lastKnown = new ConcurrentHashMap<>();
    private final CircuitBreaker breaker = CircuitBreaker.of("courses", CircuitBreakerConfig.custom()
            .slidingWindowSize(4).minimumNumberOfCalls(4)          // nhìn 4 lời gọi gần nhất
            .failureRateThreshold(50)                              // hỏng từ 50% thì mở mạch
            .waitDurationInOpenState(Duration.ofSeconds(1))        // nghỉ 1 giây rồi thử lại
            .permittedNumberOfCallsInHalfOpenState(1)
            .build());

    public SafeCourseClient(CourseClient client) { this.client = client; }

    public Optional<CourseClient.CourseView> find(long id) {
        try {
            CourseClient.CourseView course = breaker.executeSupplier(() -> client.find(id));
            lastKnown.put(id, course);
            return Optional.of(course);
        } catch (CallNotPermittedException open) {
            log.warn("mạch đang mở, không gọi");
        } catch (RestClientException failed) {
            log.warn("gọi hỏng");
        }
        return Optional.ofNullable(lastKnown.get(id));             // fallback: dùng bản cũ
    }
}
```

```java
// OrderController.java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class OrderController {

    private final SafeCourseClient courses;
    public OrderController(SafeCourseClient courses) { this.courses = courses; }

    @GetMapping("/orders/preview/{courseId}")
    public String preview(@PathVariable long courseId) {
        return courses.find(courseId).map(c -> c.title() + ", phải trả " + c.fee())
                .orElse("Tạm thời chưa xem được, mời bạn quay lại sau");
    }
}
```

Gọi một lần lúc bình thường, cho dịch vụ khóa học hỏng, gọi thêm năm lần, rồi sửa nó lại:

```console
$ curl localhost:8080/orders/preview/5
Toán 9, phải trả 800
$ curl -s -X POST localhost:8081/mode/broken
$ for i in 1 2 3 4 5; do curl -s localhost:8080/orders/preview/5; echo; done | sort | uniq -c
      5 Toán 9, phải trả 800
$ curl -s -X POST localhost:8081/mode/ok
$ curl localhost:8080/orders/preview/5
Toán 9, phải trả 800
```

**Cửa sổ chạy ứng dụng in ra:**

```text
 WARN com.example.demo.SafeCourseClient : gọi hỏng
 WARN com.example.demo.SafeCourseClient : gọi hỏng
 WARN com.example.demo.SafeCourseClient : gọi hỏng
 WARN com.example.demo.SafeCourseClient : mạch đang mở, không gọi
 WARN com.example.demo.SafeCourseClient : mạch đang mở, không gọi
```

Khách vẫn thấy giá (bản cũ) trong suốt sự cố. Nhìn log: ba lần đầu còn gọi thử, từ lần thứ tư **không gọi nữa**. Phải đủ 4 lời gọi thì cầu dao mới bắt đầu tính, và lúc đó 3 trong 4 lời gọi đã hỏng, vượt ngưỡng 50%.

> [!WARNING]
> Fallback phải **hợp lý về nghiệp vụ**. Giá khóa học cũ 5 phút thì được. Số dư ví hay số chỗ còn lại thì không: thà báo "thử lại sau".

---

## 5. Cổng vào chung

Ứng dụng điện thoại không nên biết có bao nhiêu dịch vụ, ở cổng nào. **Gateway** nhận mọi request, xem đường dẫn rồi chuyển tới đúng chỗ. Nó cũng là nơi làm một lần cho tất cả: kiểm tra token, giới hạn lượt gọi, ghi log.

```yaml
# application.yml
spring:
  cloud:
    gateway:
      server:
        webmvc:
          routes:
            - id: courses
              uri: http://localhost:8081
              predicates:
                - Path=/api/courses/**
              filters:
                - StripPrefix=1                                  # bỏ /api trước khi chuyển đi
                - AddRequestHeader=X-Request-Source, gateway
            - id: orders
              uri: http://localhost:8082
              predicates:
                - Path=/api/orders/**
              filters:
                - StripPrefix=1
```

Gateway là một ứng dụng Spring Boot bình thường, không có controller nào. Chạy cùng dịch vụ khóa học (8081) và đơn hàng (8082):

```console
$ curl localhost:8080/api/courses/5
{"source":"gateway","title":"Toán 9"}
$ curl localhost:8080/api/orders
["đơn 1","đơn 2"]
$ curl -s -o /dev/null -w "%{http_code}\n" localhost:8080/api/payments
404
```

Khách chỉ biết cổng 8080. Các dịch vụ phía sau nằm trong mạng nội bộ, bên ngoài không gọi thẳng được.

> [!NOTE]
> Đừng viết nghiệp vụ trong gateway. Nó thành nơi mọi nhóm cùng phải sửa, và bạn quay lại vấn đề ban đầu. Nhu cầu đơn giản thì **Nginx** làm gateway cũng tốt.

---

## 6. Phần còn lại của bức tranh

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Tìm địa chỉ của nhau

Viết cứng `http://localhost:8081` chỉ dùng khi học. Dịch vụ có thể chạy ba bản, địa chỉ đổi mỗi lần triển khai.

| Môi trường | Cách tìm |
| :--- | :--- |
| Docker Compose | Tên dịch vụ là tên miền: `http://course-service:8080` |
| Kubernetes | Giống vậy, kèm chia tải sẵn |
| Máy chủ thường, không có hai thứ trên | Eureka: mỗi dịch vụ tự báo danh, gọi nhau bằng tên |

Ngày nay phần lớn dự án chạy trên Docker hoặc Kubernetes nên **không cần Eureka** nữa.

### 6.2. Cấu hình chung

Năm dịch vụ cùng cần địa chỉ RabbitMQ. Dùng biến môi trường trong file Compose, ConfigMap và Secret của Kubernetes, hoặc Spring Cloud Config khi cần đổi cấu hình mà không khởi động lại.

### 6.3. Dữ liệu nằm nhiều nơi

- **Cần tên khóa học khi hiện đơn hàng**: chép tên vào đơn lúc đặt. Đây không phải trùng lặp xấu, đơn hàng nên ghi lại giá và tên **tại thời điểm mua**.
- **Cần danh sách khóa học thường xuyên**: nghe sự kiện `course.updated` và giữ một bản sao nhỏ của riêng mình.
- **Đặt hàng đụng tới ba dịch vụ**: dùng **saga** và **outbox**, xem [bài RabbitMQ](./01-rabbitmq.md#5-không-mất-không-trùng).

Hệ thống sẽ có lúc **chưa khớp** trong vài giây. Gọi là nhất quán cuối cùng (eventual consistency). Giao diện phải thiết kế cho điều đó: "Đơn đang được xử lý".

### 6.4. Theo dấu một request

Khách báo lỗi lúc 10:05. Request đó đi qua gateway, đơn hàng, thanh toán. Log nằm ở ba nơi. Cần một **mã chung** (`traceId`) đi theo suốt đường.

`spring-boot-starter-opentelemetry` tự tạo mã, tự gửi theo khi gọi bằng `RestClient`, tự in vào log. Gom log về một chỗ (Loki, Elasticsearch), tìm theo mã là thấy cả hành trình. Muốn xem dạng biểu đồ thì dùng Tempo hoặc Jaeger.

### 6.5. Bảo mật giữa các dịch vụ

Gateway kiểm tra token của người dùng rồi **chuyển tiếp** token đó. Mỗi dịch vụ vẫn tự kiểm tra lại chữ ký, vì "ở trong mạng nội bộ" không có nghĩa là đáng tin. Dịch vụ gọi nhau không có người dùng thì dùng `client_credentials`, xem [bài OAuth2](../security/04-oauth2-login.md#5-máy-gọi-máy-client_credentials).

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Gọi HTTP hay gửi tin nhắn?

Cần câu trả lời mới đi tiếp được: HTTP. Chỉ cần báo cho biết: tin nhắn. Càng nhiều tin nhắn thì các dịch vụ càng ít phụ thuộc vào việc bên kia đang sống.

### 7.2. Vì sao cần cả timeout, retry và circuit breaker?

Timeout để **không chờ mãi**. Retry cho lỗi **thoáng qua**. Circuit breaker cho lỗi **kéo dài**. Thiếu timeout thì hai cái kia vô dụng, vì không có lỗi nào được báo về.

### 7.3. Bulkhead là gì?

Khoang tàu ngăn nước: giới hạn số lời gọi cùng lúc tới mỗi dịch vụ, để một dịch vụ chậm không chiếm hết thread. Spring 7 có `@ConcurrencyLimit(10)`.

### 7.4. Khi đổi API thì sao?

Hai dịch vụ không triển khai cùng lúc. Bản mới của bên cung cấp phải chạy được với bản cũ của bên gọi: chỉ thêm, không xóa, không đổi tên. Xem [phiên bản API](../web/03-api-design-in-practice.md#4-phiên-bản-api).

### 7.5. Kiểm thử thế nào khi có nhiều dịch vụ?

Mỗi dịch vụ tự kiểm thử với bản giả của bên kia (`MockRestServiceServer`, WireMock). **Contract test** giữ cho bản giả giống bản thật. Chỉ vài test chạy toàn bộ hệ thống, vì chúng chậm và hay hỏng.

---

## 8. Đoán kết quả

### 8.1. Bao lâu thì trả lời?

Trang chủ gọi lần lượt bốn dịch vụ, mỗi cái mất 200 mili giây. Mỗi dịch vụ sẵn sàng 99% thời gian. Trang chủ mất bao lâu và sẵn sàng bao nhiêu?

<details>
<summary><b>Xem đáp án</b></summary>

**800 mili giây**, và 0,99 mũ 4 bằng khoảng **96%**. Tức là mỗi ngày hỏng gần một tiếng. Gọi song song còn 200 mili giây, và có fallback cho phần không quan trọng thì độ sẵn sàng mới lên lại.

</details>

### 8.2. Ai chết?

Dịch vụ gợi ý bị treo, không trả lời. Trang chủ gọi nó, không đặt timeout. Trang chủ có 200 thread, mỗi giây 50 lượt xem.

<details>
<summary><b>Xem đáp án</b></summary>

Sau **4 giây**, cả 200 thread đều đứng chờ dịch vụ gợi ý. **Trang chủ chết**, kể cả phần không liên quan gì tới gợi ý. Một dịch vụ phụ đánh sập cả hệ thống.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Một dịch vụ chậm kéo sập tất cả | Không có timeout | Đặt `connect-timeout` và `read-timeout` cho mọi lời gọi |
| Dịch vụ vừa sống lại thì chết tiếp | Mọi bên cùng thử lại một lúc | Chờ tăng dần có ngẫu nhiên, circuit breaker |
| Đổi một cột phải triển khai năm dịch vụ | Dùng chung database hoặc chung thư viện DTO | Mỗi dịch vụ một database, một bộ DTO |
| `Connection refused` tới `localhost` trong Docker | `localhost` là chính container đó | Dùng tên dịch vụ trong Compose |
| Không biết lỗi nằm ở dịch vụ nào | Log rời rạc | `traceId` và gom log |
| Khách thấy "đơn không tồn tại" ngay sau khi đặt | Dữ liệu chưa tới nơi | Trả về trạng thái "đang xử lý", thiết kế cho nhất quán cuối cùng |

---

## 10. Tóm tắt nhanh

- Bắt đầu bằng **modular monolith**. Tách khi có lý do rõ ràng.
- Cắt theo nghiệp vụ, mỗi dịch vụ một database.
- Gọi nhau: `@HttpExchange` với timeout. **Luôn có timeout.**
- Retry cho lỗi thoáng qua, circuit breaker cho lỗi kéo dài, fallback cho khách.
- Gateway là cổng vào chung, không chứa nghiệp vụ.
- Dữ liệu: sự kiện, outbox, saga, chấp nhận nhất quán cuối cùng.
- `traceId` đi theo suốt đường.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Tách hay không?

Nên tách không, vì sao? a) đồ án của nhóm bốn sinh viên b) phần xử lý video của một trang học trực tuyến, chiếm 90% CPU c) công ty 200 lập trình viên, 15 nhóm, cùng sửa một dự án d) "vì công ty lớn nào cũng dùng"

<details>
<summary><b>Xem đáp án</b></summary>

a) Không: tốn sức vào hạ tầng thay vì chức năng. b) Có: cần loại máy và số máy khác hẳn. c) Có thể: các nhóm đang chờ nhau. d) Không phải lý do.

</details>

### 11.2. Vừa: Gọi song song

Trang chủ cần thông tin khóa học, đánh giá và gợi ý từ ba dịch vụ. Gọi cùng lúc. Gợi ý hỏng thì hiện danh sách rỗng, hai cái kia hỏng thì cả trang hỏng.

<details>
<summary><b>Gợi ý</b></summary>

`CompletableFuture`, hoặc thread ảo. `exceptionally` để thay giá trị khi lỗi.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// HomeService.java
package com.example.demo;

import org.springframework.stereotype.Service;

import java.util.List;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

@Service
public class HomeService {

    public record Home(String course, int reviews, List<String> suggestions) { }
    private final ExecutorService io = Executors.newVirtualThreadPerTaskExecutor();

    public Home load() {
        CompletableFuture<String> course = CompletableFuture.supplyAsync(() -> call(200, "Toán 9"), io);
        CompletableFuture<Integer> reviews = CompletableFuture.supplyAsync(() -> call(200, 128), io);
        CompletableFuture<List<String>> suggestions = CompletableFuture
                .<List<String>>supplyAsync(() -> { throw new IllegalStateException("dịch vụ gợi ý chết"); }, io)
                .orTimeout(1, TimeUnit.SECONDS)
                .exceptionally(e -> List.of());                        // phần phụ: hỏng thì thôi
        return new Home(course.join(), reviews.join(), suggestions.join());
    }

    private <T> T call(int millis, T result) {                         // giả lập một lời gọi mạng
        try { Thread.sleep(millis); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        return result;
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        HomeService home = SpringApplication.run(DemoApplication.class, args).getBean(HomeService.class);
        long start = System.nanoTime();
        System.out.println(home.load());
        long millis = (System.nanoTime() - start) / 1_000_000;
        System.out.println("dưới 350 ms: " + (millis < 350));
    }
}
```

**Kết quả:**

```text
Home[course=Toán 9, reviews=128, suggestions=[]]
dưới 350 ms: true
```

Hai lời gọi 200 mili giây chạy cùng lúc nên tổng cộng vẫn khoảng 200.

</details>

### 11.3. Khó: Cắt hệ thống Sao Mai

Trung tâm Sao Mai có: khóa học, học viên, đăng ký, thanh toán, gửi email và SMS, báo cáo doanh thu. Một dự án, sáu người. Bạn chia module và dự kiến tách thế nào? Ai gọi ai, bằng cách nào?

<details>
<summary><b>Lời giải</b></summary>

**Hiện tại**: modular monolith, năm module `catalog`, `student`, `enrollment`, `payment`, `notification`, cộng `reporting`. Mỗi module một package, chỉ mở ra một interface. Dùng Spring Modulith để tự kiểm tra không ai gọi tắt.

Quan hệ:

- `enrollment` gọi `catalog` (còn chỗ không) và `payment` (thu tiền) bằng **gọi hàm**.
- `enrollment` phát sự kiện `EnrollmentConfirmed`. `notification` và `reporting` **nghe**, không ai gọi chúng.

**Tách trước tiên**: `notification`. Nó chỉ nghe sự kiện, không ai chờ nó, nên đổi sự kiện nội bộ thành tin RabbitMQ là xong. **Tách sau**: `reporting`, vì truy vấn nặng nên cần database riêng. `enrollment` và `payment` tách **cuối cùng**, hoặc không bao giờ, vì chúng cần chung transaction.

</details>

---

## 12. Câu hỏi ôn tập

### Có nên tách

<details>
<summary><b>Câu 1:</b> Monolith là gì, có xấu không?</summary>

Cả hệ thống là một ứng dụng. Không xấu, là lựa chọn đúng cho hầu hết dự án mới.

</details>

<details>
<summary><b>Câu 2:</b> Modular monolith là gì?</summary>

Một ứng dụng chia module rõ ràng bên trong, module chỉ gọi nhau qua interface.

</details>

<details>
<summary><b>Câu 3:</b> Dấu hiệu nào cho thấy nên tách dịch vụ?</summary>

Nhiều nhóm chờ nhau phát hành, một phần cần mở rộng hoặc công nghệ khác hẳn.

</details>

<details>
<summary><b>Câu 4:</b> Tách dịch vụ thì mất điều gì quý nhất?</summary>

Transaction chung, và sự chắc chắn của lời gọi hàm.

</details>

<details>
<summary><b>Câu 5:</b> Nên cắt theo tầng kỹ thuật hay theo nghiệp vụ?</summary>

Theo nghiệp vụ, để một thay đổi chỉ chạm một dịch vụ.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao mỗi dịch vụ phải có database riêng?</summary>

Dùng chung bảng thì đổi cấu trúc ở một nơi làm hỏng nơi khác.

</details>

<details>
<summary><b>Câu 7:</b> "Monolith phân tán" là gì?</summary>

Nhiều dịch vụ nhưng dính chặt nhau, phải triển khai cùng lúc. Gánh cái dở của cả hai.

</details>

### Gọi nhau

<details>
<summary><b>Câu 8:</b> Khai báo lời gọi HTTP bằng interface dùng gì?</summary>

`@HttpExchange` và `@ImportHttpServices`.

</details>

<details>
<summary><b>Câu 9:</b> Có nên dùng chung một thư viện DTO giữa các dịch vụ?</summary>

Không, vì buộc các dịch vụ phải nâng cấp cùng nhau.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao timeout là bắt buộc?</summary>

Không có thì thread chờ mãi, hết thread là dịch vụ gọi chết theo.

</details>

<details>
<summary><b>Câu 11:</b> Khi nào được thử lại?</summary>

Lỗi thoáng qua, và lời gọi lặp lại không gây hại.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao thời gian chờ giữa các lần thử nên có phần ngẫu nhiên?</summary>

Để hàng nghìn bên gọi không dội vào cùng một lúc.

</details>

<details>
<summary><b>Câu 13:</b> Thử lại ở mọi tầng nguy hiểm thế nào?</summary>

Số lời gọi nhân lên: ba tầng, mỗi tầng ba lần là 27 lần.

</details>

### Circuit breaker

<details>
<summary><b>Câu 14:</b> Ba trạng thái của circuit breaker?</summary>

Đóng (gọi bình thường), mở (từ chối ngay), hé mở (thử vài lời gọi).

</details>

<details>
<summary><b>Câu 15:</b> Mạch mở có lợi gì?</summary>

Không tốn thời gian chờ, và cho bên kia cơ hội hồi phục.

</details>

<details>
<summary><b>Câu 16:</b> Fallback là gì?</summary>

Cách trả lời thay thế khi không gọi được, như dùng dữ liệu cũ.

</details>

<details>
<summary><b>Câu 17:</b> Khi nào không nên dùng dữ liệu cũ làm fallback?</summary>

Khi sai là gây thiệt hại: số dư, số chỗ còn lại.

</details>

<details>
<summary><b>Câu 18:</b> Bulkhead là gì?</summary>

Giới hạn số lời gọi cùng lúc tới một dịch vụ, để nó chậm không chiếm hết tài nguyên.

</details>

### Hạ tầng

<details>
<summary><b>Câu 19:</b> API gateway làm gì?</summary>

Cổng vào chung: chuyển request tới đúng dịch vụ, kiểm tra token, giới hạn lượt gọi.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao không viết nghiệp vụ trong gateway?</summary>

Mọi nhóm đều phải sửa nó, thành nút thắt cổ chai mới.

</details>

<details>
<summary><b>Câu 21:</b> Service discovery giải quyết điều gì?</summary>

Tìm địa chỉ của dịch vụ khi nó có nhiều bản và địa chỉ hay đổi.

</details>

<details>
<summary><b>Câu 22:</b> Dùng Docker Compose hay Kubernetes thì có cần Eureka không?</summary>

Thường không, vì đã có sẵn tên miền nội bộ cho từng dịch vụ.

</details>

<details>
<summary><b>Câu 23:</b> <code>traceId</code> để làm gì?</summary>

Nối log của mọi dịch vụ cho cùng một request.

</details>

<details>
<summary><b>Câu 24:</b> Dịch vụ trong mạng nội bộ có cần kiểm tra token không?</summary>

Có. Không nên tin chỉ vì ở trong mạng nội bộ.

</details>

### Dữ liệu

<details>
<summary><b>Câu 25:</b> Nhất quán cuối cùng nghĩa là gì?</summary>

Dữ liệu ở các nơi có thể lệch trong chốc lát, rồi sẽ khớp.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao đơn hàng nên chép lại tên và giá khóa học?</summary>

Ghi lại đúng thời điểm mua, và không phải hỏi dịch vụ khác khi hiện đơn.

</details>

<details>
<summary><b>Câu 27:</b> Giao dịch qua ba dịch vụ thì làm thế nào?</summary>

Saga: mỗi nơi một transaction, hỏng thì chạy bước bù.

</details>

<details>
<summary><b>Câu 28:</b> HTTP hay tin nhắn khi chỉ cần báo cho dịch vụ khác biết?</summary>

Tin nhắn, vì không cần bên kia đang sống.

</details>

### Vận dụng

<details>
<summary><b>Câu 29:</b> Bốn lời gọi lần lượt, mỗi cái sẵn sàng 99%, cả chuỗi được bao nhiêu?</summary>

Khoảng 96%.

</details>

<details>
<summary><b>Câu 30:</b> Nên tách module nào ra trước?</summary>

Module chỉ nghe sự kiện, không ai phải chờ nó, như gửi thông báo.

</details>

---

| [« Bài 3: Spring Batch](./03-spring-batch.md) | [Về đầu trang](#bài-4-tách-hệ-thống-thành-nhiều-dịch-vụ-microservices) | [Bài 5: WebFlux »](./05-webflux.md) |
| :--- | :---: | ---: |
