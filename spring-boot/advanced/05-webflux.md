# Bài 5: Lập trình phản ứng với WebFlux (Reactive)

> **Spring Boot · Nâng cao · Bài 5/10**
>
> Spring có hai cách làm web. Cách bạn đã học, Spring MVC, cho mỗi request **một thread**. **WebFlux** cho vài thread phục vụ hàng nghìn request, đổi lại code viết theo kiểu khác hẳn. Bài này giúp bạn đọc hiểu, viết được, và quan trọng nhất: biết khi nào **không** cần nó.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu "không chặn" nghĩa là gì
- [x] Dùng `Mono` và `Flux` với các phép biến đổi thường gặp
- [x] Viết REST API và luồng dữ liệu bằng WebFlux
- [x] Gọi nhiều API cùng lúc bằng `WebClient`
- [x] Chọn đúng giữa MVC, thread ảo và WebFlux

**Bản đồ bài học:**

```mermaid
mindmap
  root((WebFlux))
    Ý tưởng
      Không chặn
      Ít thread
    Kiểu dữ liệu
      Mono
      Flux
      Không ai nghe thì không chạy
    Phép biến đổi
      map
      flatMap
      zip
      onErrorResume
    Dùng
      Controller
      WebClient
      Luồng dữ liệu
    Có nên dùng
      Thread ảo
      MVC
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Trước mỗi dòng code reactive, đọc thành lời: "**khi nào** có kết quả **thì** làm tiếp...". Bạn đang viết công thức, chưa nấu.
> 2. Khi dạy, cho một bạn làm bồi bàn phục vụ năm bàn. Cách một: đứng chờ bếp nấu xong mới sang bàn khác. Cách hai: ghi món rồi đi ngay.
> 3. Quên `subscribe` và thấy code không chạy là trải nghiệm ai cũng phải có một lần. Mục 2 cho bạn trải nghiệm đó.

> [!NOTE]
> **Kiến thức cần có trước:** [Lambda và Stream](../../java-core/lambda-and-streams/01-lambda-expressions.md), [CompletableFuture](../../java-core/multithreading/07-completable-future.md), [Thread ảo](../../java-core/multithreading/09-virtual-threads.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cần `spring-boot-starter-webflux`, **không** kèm `spring-boot-starter-webmvc`.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Các ví dụ chạy WebFlux trên máy chủ Tomcat ở chế độ không chặn. Dự án của bạn mặc định dùng Netty, code không khác gì.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Vì sao có WebFlux?](#1-vì-sao-có-webflux)
2. [Mono và Flux](#2-mono-và-flux)
3. [REST API với WebFlux](#3-rest-api-với-webflux)
4. [WebClient: gọi nhiều API cùng lúc](#4-webclient-gọi-nhiều-api-cùng-lúc)
5. [Có nên dùng WebFlux?](#5-có-nên-dùng-webflux)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán ăn thứ nhất có mười bồi bàn. Mỗi người nhận **một** bàn, ghi món, đưa vào bếp, rồi **đứng chờ ở cửa bếp** cho tới khi món xong. Mười một bàn thì bàn cuối phải đợi, dù mười người kia đang đứng không.

Quán thứ hai chỉ có **hai** bồi bàn. Họ ghi món, kẹp phiếu, rồi **đi ngay** sang bàn khác. Bếp xong món nào thì rung chuông, ai đang rảnh thì ra bưng. Hai người phục vụ năm mươi bàn.

Nhưng quán thứ hai có một luật tuyệt đối: **không ai được đứng lại**. Có hôm một bồi bàn mải nói chuyện điện thoại mười phút. Một nửa quán đứng hình.

Quán thứ ba mới mở, làm kiểu khác: thuê **một nghìn** bồi bàn, vì tiền công gần như bằng không. Ai cũng được đứng chờ thoải mái như quán thứ nhất, mà không bao giờ thiếu người.

![Mười bồi bàn đứng chờ, hai bồi bàn không bao giờ đứng lại, và một nghìn bồi bàn gần như miễn phí](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-advanced/05-story.png)

Đối chiếu sang Spring:

- Quán một là **Spring MVC** với thread thường.
- Quán hai là **WebFlux**. Bồi bàn là **event loop**. Gọi điện thoại mười phút là **chặn event loop**.
- Quán ba là **Spring MVC với thread ảo**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Blocking** | Thread đứng chờ kết quả | Đứng ở cửa bếp |
| **Non-blocking** | Giao việc rồi đi, có kết quả thì được báo | Kẹp phiếu, nghe chuông |
| **Event loop** | Vài thread chạy vòng lo mọi request | Hai bồi bàn |
| **`Mono`** | Hứa hẹn 0 hoặc 1 kết quả | Một tờ phiếu |
| **`Flux`** | Hứa hẹn nhiều kết quả theo thời gian | Các món ra lần lượt |
| **Backpressure** | Bên nhận bảo bên gửi chậm lại | "Bưng từng món thôi, bàn hết chỗ" |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2 | Đọc hiểu được Mono, Flux |
| **Lần hai** | 3, 4 | Viết API và gọi API bằng WebFlux |
| **Khi ôn phỏng vấn** | 5, 6 | Biết khi nào nên dùng, trả lời phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Vì sao có WebFlux?

Một request thường chỉ tính toán vài mili giây, còn lại là **chờ**: chờ database, chờ API khác. Với MVC, thread bị giữ suốt thời gian chờ. 200 thread, mỗi request chờ 1 giây, thì tối đa 200 request mỗi giây, dù CPU gần như rảnh.

WebFlux không giữ thread khi chờ. Đổi lại, **toàn bộ** đường đi phải không chặn: cả driver database, cả thư viện gọi API. Một chỗ chặn là hỏng hết.

---

## 2. `Mono` và `Flux`

`Mono<T>` là "sẽ có 0 hoặc 1 giá trị". `Flux<T>` là "sẽ có nhiều giá trị". Chúng giống **công thức nấu ăn**: viết ra chưa có nghĩa là đã nấu.

```java
// DemoApplication.java
package com.example.demo;

import reactor.core.publisher.Mono;

public class DemoApplication {
    public static void main(String[] args) {
        Mono<String> recipe = Mono.fromSupplier(() -> {
            System.out.println("đang nấu...");
            return "phở";
        });
        System.out.println("đã viết xong công thức");
        recipe.subscribe(dish -> System.out.println("ăn " + dish));        // giờ mới nấu
        recipe.subscribe(dish -> System.out.println("ăn " + dish));        // nấu lại lần nữa
    }
}
```

**Kết quả:**

```text
đã viết xong công thức
đang nấu...
ăn phở
đang nấu...
ăn phở
```

**Không ai `subscribe` thì không có gì chạy.** Trong ứng dụng WebFlux, bạn trả `Mono` về cho Spring, và Spring subscribe giúp. Bạn hầu như không tự gọi `subscribe`.

### 2.1. Các phép biến đổi hằng ngày

```java
// DemoApplication.java
package com.example.demo;

import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

import java.time.Duration;

public class DemoApplication {

    static Mono<Integer> priceOf(String course) {                          // giả lập gọi API, mất 100 ms
        return course.equals("Hóa")
                ? Mono.error(new IllegalStateException("không có giá"))
                : Mono.just(course.length() * 100).delayElement(Duration.ofMillis(100));
    }

    public static void main(String[] args) {
        System.out.println("map      : " + Mono.just("toán").map(String::toUpperCase).block());

        System.out.println("flatMap  : " + Mono.just("Toán").flatMap(DemoApplication::priceOf).block());

        System.out.println("filter   : " + Flux.just(5, 12, 8).filter(n -> n > 6).collectList().block());

        System.out.println("zip      : " + Mono.zip(priceOf("Toán"), priceOf("Lý"), Integer::sum).block());

        System.out.println("lỗi      : " + priceOf("Hóa").onErrorResume(e -> Mono.just(0)).block());

        System.out.println("rỗng     : " + Mono.<String>empty().defaultIfEmpty("không có gì").block());
    }
}
```

**Kết quả:**

```text
map      : TOÁN
flatMap  : 400
filter   : [12, 8]
zip      : 600
lỗi      : 0
rỗng     : không có gì
```

| Phép | Dùng khi |
| :--- | :--- |
| `map` | Biến đổi ngay: `T` thành `R` |
| `flatMap` | Bước tiếp theo **cũng phải chờ**: `T` thành `Mono<R>` |
| `zip` | Làm nhiều việc **cùng lúc**, chờ đủ cả |
| `filter`, `take`, `collectList` | Như Stream |
| `onErrorResume` | Hỏng thì dùng cách khác |
| `switchIfEmpty`, `defaultIfEmpty` | Không có kết quả thì làm gì |
| `timeout`, `retryWhen` | Giới hạn thời gian, thử lại |

(`block()` dừng thread lại chờ kết quả. Chỉ dùng trong `main` và test, **không bao giờ** trong ứng dụng WebFlux.)

---

## 3. REST API với WebFlux

Controller trông y như cũ, chỉ khác kiểu trả về:

```java
// Course.java
package com.example.demo;

public record Course(String id, String title, int fee) { }
```

```java
// CourseRepository.java
package com.example.demo;

import org.springframework.stereotype.Repository;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

import java.time.Duration;
import java.util.Map;
import java.util.concurrent.ConcurrentSkipListMap;

@Repository
public class CourseRepository {                                             // dự án thật: ReactiveCrudRepository với R2DBC

    private final Map<String, Course> data = new ConcurrentSkipListMap<>(Map.of(
            "1", new Course("1", "Toán 9", 800), "2", new Course("2", "Lý 9", 600)));

    public Mono<Course> find(String id) { return Mono.justOrEmpty(data.get(id)).delayElement(Duration.ofMillis(20)); }
    public Flux<Course> findAll() { return Flux.fromIterable(data.values()); }
    public Mono<Course> save(Course course) { return Mono.fromSupplier(() -> { data.put(course.id(), course); return course; }); }
}
```

```java
// CourseController.java
package com.example.demo;

import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Mono;

import java.time.Duration;

@RestController
@RequestMapping("/courses")
public class CourseController {

    private final CourseRepository courses;
    public CourseController(CourseRepository courses) { this.courses = courses; }

    @GetMapping
    public Flux<Course> all() { return courses.findAll(); }

    @GetMapping("/{id}")
    public Mono<ResponseEntity<Course>> one(@PathVariable String id) {
        return courses.find(id)
                .map(ResponseEntity::ok)
                .defaultIfEmpty(ResponseEntity.notFound().build());
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public Mono<Course> create(@RequestBody Mono<Course> body) { return body.flatMap(courses::save); }

    @GetMapping(path = "/countdown", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<String> countdown() {                                       // luồng dữ liệu, mỗi 200 ms một giá trị
        return Flux.interval(Duration.ofMillis(200)).take(3).map(i -> "còn " + (3 - i));
    }
}
```

```console
$ curl localhost:8080/courses
[{"id":"1","title":"Toán 9","fee":800},{"id":"2","title":"Lý 9","fee":600}]
$ curl localhost:8080/courses/1
{"id":"1","title":"Toán 9","fee":800}
$ curl -s -o /dev/null -w "%{http_code}\n" localhost:8080/courses/99
404
$ curl -X POST localhost:8080/courses \
  -H 'Content-Type: application/json' \
  -d '{"id":"3","title":"Hóa 9","fee":700}'
{"id":"3","title":"Hóa 9","fee":700}
$ curl -sN localhost:8080/courses/countdown
data: còn 3

data: còn 2

data: còn 1
```

Luồng dữ liệu (`Flux` với `text/event-stream`) là chỗ WebFlux viết gọn nhất. So với [SseEmitter](../web/04-websocket.md) của MVC, bạn không phải quản lý danh sách người nghe hay thread nào cả.

---

## 4. `WebClient`: gọi nhiều API cùng lúc

```java
// DashboardController.java
package com.example.demo;

import org.springframework.core.ParameterizedTypeReference;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.core.publisher.Mono;

import java.time.Duration;
import java.util.List;

@RestController
public class DashboardController {

    private final WebClient client = WebClient.create("http://localhost:8080");

    record Dashboard(String student, Integer unpaid, List<String> suggestions) { }

    @GetMapping("/dashboard")
    public Mono<Dashboard> dashboard() {
        Mono<String> student = client.get().uri("/fake/student").retrieve().bodyToMono(String.class);
        Mono<Integer> unpaid = client.get().uri("/fake/unpaid").retrieve().bodyToMono(Integer.class);
        Mono<List<String>> suggestions = client.get().uri("/fake/suggestions").retrieve()
                .bodyToMono(new ParameterizedTypeReference<List<String>>() { })
                .timeout(Duration.ofMillis(500))
                .onErrorReturn(List.of());                                     // phần phụ, hỏng thì thôi
        return Mono.zip(student, unpaid, suggestions).map(t -> new Dashboard(t.getT1(), t.getT2(), t.getT3()));
    }

    // ba API giả, mỗi cái mất 300 ms
    @GetMapping("/fake/student") Mono<String> a() { return Mono.just("An").delayElement(Duration.ofMillis(300)); }
    @GetMapping("/fake/unpaid") Mono<Integer> b() { return Mono.just(800).delayElement(Duration.ofMillis(300)); }
    @GetMapping("/fake/suggestions") Mono<String> c() { return Mono.error(new IllegalStateException("hỏng")); }
}
```

```console
$ curl localhost:8080/dashboard
{"student":"An","unpaid":800,"suggestions":[]}
$ curl -s -o /dev/null -w "%{time_total}\n" localhost:8080/dashboard | awk '{print ($1 < 0.55) ? "nhanh hơn 0,6 giây" : "chậm: " $1}'
nhanh hơn 0,6 giây
```

Hai lời gọi 300 mili giây chạy **cùng lúc**, tổng vẫn khoảng 300. Gọi lần lượt bằng `flatMap` thì thành 600.

`WebClient` dùng được cả trong ứng dụng MVC. Nhưng nếu chỉ cần gọi API bình thường, `RestClient` dễ đọc hơn nhiều.

---

## 5. Có nên dùng WebFlux?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

![Chọn MVC, thread ảo hay WebFlux](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-advanced/05-choose.png)

Từ Java 21, **thread ảo** làm phần lớn lý do tồn tại của WebFlux biến mất. Chỉ một dòng cấu hình cho ứng dụng MVC:

```properties
spring.threads.virtual.enabled=true
```

Code vẫn viết từng dòng như cũ, thread vẫn "đứng chờ", nhưng đứng chờ giờ gần như miễn phí.

| | MVC, thread thường | MVC, thread ảo | WebFlux |
| :--- | :--- | :--- | :--- |
| Cách viết | Từng dòng, dễ đọc | Từng dòng, dễ đọc | Chuỗi phép biến đổi |
| Nhiều request cùng chờ | Hết thread | Tốt | Tốt |
| Tìm lỗi | Stack trace rõ ràng | Stack trace rõ ràng | Khó |
| JPA, JDBC, thư viện có sẵn | Dùng được | Dùng được | **Không**, phải có bản reactive |
| Luồng dữ liệu, backpressure | Tự làm | Tự làm | Có sẵn, rất mạnh |

**Chọn thế nào:**

- Ứng dụng web, API bình thường: **MVC với thread ảo**.
- Dòng dữ liệu liên tục, gateway, ứng dụng mà mọi thư viện đều đã reactive: **WebFlux**.
- Đang có dự án MVC chạy tốt: **đừng** chuyển.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Chuyện gì xảy ra nếu lỡ chặn event loop?

Chỉ có vài thread cho cả ứng dụng, thường bằng số nhân CPU. Một thread ngủ 5 giây là một phần tư số request đứng hình. Bắt buộc phải gọi thư viện chặn thì đẩy nó sang chỗ khác:

```java
Mono.fromCallable(() -> jdbcRepository.findAll())
        .subscribeOn(Schedulers.boundedElastic());             // nhóm thread dành cho việc chặn
```

Thư viện **BlockHound** phát hiện chỗ chặn khi chạy test.

### 6.2. Dùng JPA trong WebFlux được không?

Không nên. JPA luôn chặn. Database reactive dùng **R2DBC** với `ReactiveCrudRepository`. R2DBC không có dirty checking, không có quan hệ tự nạp.

### 6.3. Backpressure là gì?

Bên nhận báo cho bên gửi biết mình xử lý được bao nhiêu: "cho tôi 10 cái nữa". Nhờ vậy đọc file 10 GB rồi gửi qua mạng chậm không làm tràn bộ nhớ.

### 6.4. `ThreadLocal` có dùng được không?

Không. Một request đi qua nhiều thread. `SecurityContextHolder`, `MDC` của log đều dựa vào `ThreadLocal`. Reactor có `Context` thay thế, và Spring Security có `ReactiveSecurityContextHolder`.

### 6.5. `map` hay `flatMap`?

Hàm của bạn trả về giá trị thường thì `map`. Trả về `Mono` hoặc `Flux` thì `flatMap`. Dùng nhầm `map` sẽ ra `Mono<Mono<T>>`, việc bên trong không bao giờ chạy.

### 6.6. Kiểm thử thế nào?

`StepVerifier.create(flux).expectNext("a", "b").verifyComplete()` cho từng dòng dữ liệu, và `WebTestClient` cho API.

---

## 7. Đoán kết quả

### 7.1. Có gửi email không?

```java
@PostMapping("/orders")
public Mono<Order> place(@RequestBody Order order) {
    emailService.send(order);                       // trả về Mono<Void>
    return repository.save(order);
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Không.** `send` chỉ tạo ra một công thức, không ai subscribe. Phải nối vào chuỗi: `return repository.save(order).flatMap(saved -> emailService.send(saved).thenReturn(saved));`

</details>

### 7.2. Mất bao lâu?

`a` và `b` mỗi cái 1 giây. So sánh `a.flatMap(x -> b)` với `Mono.zip(a, b)`.

<details>
<summary><b>Xem đáp án</b></summary>

`flatMap`: **2 giây**, vì `b` chỉ bắt đầu khi `a` xong. `zip`: **1 giây**, cả hai cùng bắt đầu. Chỉ dùng `flatMap` khi bước sau cần kết quả của bước trước.

</details>

---

## 8. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Code không chạy, không lỗi | Không ai subscribe | Nối vào chuỗi trả về |
| `block()/blockFirst()/blockLast() are blocking, which is not supported in thread ...` | Gọi `block()` trong event loop | Trả `Mono` về, dùng `flatMap` |
| Có cả hai starter mà ứng dụng chạy bằng MVC | Boot ưu tiên MVC khi thấy cả hai | Bỏ `spring-boot-starter-webmvc` |
| JSON ra `{"scanAvailable":true}` | Trả `Mono` bọc trong object khác | Chỉ trả `Mono` ở lớp ngoài cùng |
| Ứng dụng chậm bất thường khi đông | Có chỗ chặn event loop | BlockHound, `boundedElastic` |
| Stack trace không chỉ ra code của mình | Đặc điểm của reactive | `Hooks.onOperatorDebug()` khi phát triển, `checkpoint("tên")` |

---

## 9. Tóm tắt nhanh

- Không chặn: vài thread phục vụ hàng nghìn request đang chờ.
- `Mono` là 0 hoặc 1, `Flux` là nhiều. **Không subscribe thì không chạy.**
- `map` cho việc tức thời, `flatMap` cho việc phải chờ, `zip` cho việc cùng lúc.
- Trong WebFlux tuyệt đối không chặn: không JPA, không `block()`, không `Thread.sleep`.
- Phần lớn ứng dụng nên dùng **MVC với thread ảo**. WebFlux cho luồng dữ liệu và gateway.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Chọn phép

Chọn `map`, `flatMap`, `zip` hay `onErrorResume`: a) đổi `Course` thành `CourseView` b) có mã đơn, gọi API lấy đơn c) lấy tỉ giá và giá vàng để hiện cùng lúc d) API hỏng thì đọc cache

<details>
<summary><b>Xem đáp án</b></summary>

a) `map`. b) `flatMap`. c) `zip`. d) `onErrorResume`.

</details>

### 10.2. Vừa: Nguồn dự phòng

Hỏi giá từ nguồn chính. Quá 200 mili giây hoặc lỗi thì hỏi nguồn dự phòng. Cả hai hỏng thì trả về -1.

<details>
<summary><b>Gợi ý</b></summary>

`timeout` biến việc chờ quá lâu thành một lỗi.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import reactor.core.publisher.Mono;

import java.time.Duration;

public class DemoApplication {

    static Mono<Integer> price(Mono<Integer> main, Mono<Integer> backup) {
        Duration limit = Duration.ofMillis(200);
        return main.timeout(limit)
                .onErrorResume(e -> backup.timeout(limit))
                .onErrorReturn(-1);
    }

    public static void main(String[] args) {
        Mono<Integer> fast = Mono.just(100);
        Mono<Integer> slow = Mono.just(200).delayElement(Duration.ofSeconds(5));
        Mono<Integer> broken = Mono.error(new IllegalStateException());
        System.out.println(price(fast, broken).block());
        System.out.println(price(slow, Mono.just(300)).block());
        System.out.println(price(slow, broken).block());
    }
}
```

**Kết quả:**

```text
100
300
-1
```

</details>

### 10.3. Khó: Không quá năm lời gọi cùng lúc

Có 100 mã khóa học. Gọi API lấy chi tiết từng khóa, nhưng bên kia chỉ cho tối đa 5 lời gọi cùng lúc.

<details>
<summary><b>Gợi ý</b></summary>

`flatMap` của `Flux` có tham số thứ hai.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
Flux.fromIterable(ids)
        .flatMap(id -> client.get().uri("/courses/{id}", id).retrieve().bodyToMono(Course.class), 5)
        .collectList();
```

Số 5 là số lời gọi tối đa cùng lúc. Kết quả về theo thứ tự **ai xong trước**. Cần giữ thứ tự ban đầu thì dùng `flatMapSequential`. Với MVC và thread ảo, cùng bài toán này dùng `Semaphore` với 5 giấy phép.

</details>

---

## 11. Câu hỏi ôn tập

### Ý tưởng

<details>
<summary><b>Câu 1:</b> Blocking và non-blocking khác nhau gì?</summary>

Blocking thì thread đứng chờ kết quả. Non-blocking thì thread đi làm việc khác, có kết quả thì được báo.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao MVC với thread thường gặp giới hạn khi nhiều request cùng chờ?</summary>

Mỗi request giữ một thread suốt thời gian chờ, hết thread thì request sau phải đợi.

</details>

<details>
<summary><b>Câu 3:</b> Event loop là gì?</summary>

Một vài thread chạy vòng, lo mọi request, không bao giờ được đứng chờ.

</details>

<details>
<summary><b>Câu 4:</b> WebFlux có làm một request đơn lẻ nhanh hơn không?</summary>

Không. Nó giúp phục vụ nhiều request cùng lúc hơn với ít thread.

</details>

### Mono và Flux

<details>
<summary><b>Câu 5:</b> <code>Mono</code> và <code>Flux</code> khác nhau gì?</summary>

`Mono` có 0 hoặc 1 giá trị, `Flux` có nhiều giá trị.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao tạo <code>Mono</code> xong mà code bên trong không chạy?</summary>

Nó chỉ là công thức, phải có người subscribe thì mới chạy.

</details>

<details>
<summary><b>Câu 7:</b> Trong WebFlux ai là người subscribe?</summary>

Spring, khi bạn trả `Mono` hoặc `Flux` về từ controller.

</details>

<details>
<summary><b>Câu 8:</b> Subscribe hai lần thì sao?</summary>

Chạy hai lần.

</details>

<details>
<summary><b>Câu 9:</b> <code>map</code> và <code>flatMap</code> khác nhau gì?</summary>

`map` với hàm trả về giá trị thường, `flatMap` với hàm trả về `Mono` hoặc `Flux`.

</details>

<details>
<summary><b>Câu 10:</b> Chạy hai việc cùng lúc rồi gộp kết quả dùng gì?</summary>

`Mono.zip`.

</details>

<details>
<summary><b>Câu 11:</b> Hỏng thì dùng giá trị khác bằng gì?</summary>

`onErrorReturn` cho giá trị có sẵn, `onErrorResume` để chạy cách khác.

</details>

<details>
<summary><b>Câu 12:</b> <code>block()</code> được dùng ở đâu?</summary>

Trong `main` và test. Không dùng trong ứng dụng WebFlux.

</details>

### Viết ứng dụng

<details>
<summary><b>Câu 13:</b> Controller WebFlux khác controller MVC ở điểm nào?</summary>

Kiểu trả về là `Mono` hoặc `Flux`, các annotation giống nhau.

</details>

<details>
<summary><b>Câu 14:</b> Trả <code>404</code> khi không tìm thấy viết thế nào?</summary>

`.map(ResponseEntity::ok).defaultIfEmpty(ResponseEntity.notFound().build())`.

</details>

<details>
<summary><b>Câu 15:</b> Trả luồng sự kiện cần gì?</summary>

`Flux` với kiểu nội dung `text/event-stream`.

</details>

<details>
<summary><b>Câu 16:</b> <code>WebClient</code> dùng được trong ứng dụng MVC không?</summary>

Được, nhưng nếu không cần tính không chặn thì `RestClient` dễ hơn.

</details>

<details>
<summary><b>Câu 17:</b> Dùng JPA trong WebFlux được không?</summary>

Không nên vì JPA chặn. Dùng R2DBC.

</details>

<details>
<summary><b>Câu 18:</b> R2DBC là gì?</summary>

Chuẩn truy cập database quan hệ theo kiểu không chặn.

</details>

### Cẩn thận

<details>
<summary><b>Câu 19:</b> Chặn event loop thì hậu quả thế nào?</summary>

Rất nhiều request khác cùng đứng lại, vì chỉ có vài thread.

</details>

<details>
<summary><b>Câu 20:</b> Bắt buộc gọi thư viện chặn thì làm sao?</summary>

Bọc trong `Mono.fromCallable` và `subscribeOn(Schedulers.boundedElastic())`.

</details>

<details>
<summary><b>Câu 21:</b> <code>ThreadLocal</code> vì sao không dùng được?</summary>

Một request có thể chạy qua nhiều thread khác nhau.

</details>

<details>
<summary><b>Câu 22:</b> Backpressure là gì?</summary>

Bên nhận báo cho bên gửi số lượng mình xử lý được, tránh tràn bộ nhớ.

</details>

<details>
<summary><b>Câu 23:</b> BlockHound dùng để làm gì?</summary>

Phát hiện chỗ gọi hàm chặn trong thread không được phép chặn.

</details>

<details>
<summary><b>Câu 24:</b> Có cả hai starter MVC và WebFlux thì Boot chọn gì?</summary>

MVC.

</details>

### Có nên dùng

<details>
<summary><b>Câu 25:</b> Thread ảo ảnh hưởng gì tới lý do dùng WebFlux?</summary>

Viết code chặn bình thường mà vẫn phục vụ được rất nhiều request, nên ít khi cần WebFlux.

</details>

<details>
<summary><b>Câu 26:</b> Bật thread ảo trong Spring Boot thế nào?</summary>

`spring.threads.virtual.enabled=true`.

</details>

<details>
<summary><b>Câu 27:</b> Khi nào WebFlux vẫn là lựa chọn tốt?</summary>

Luồng dữ liệu liên tục, gateway, cần backpressure, mọi thư viện đã reactive.

</details>

<details>
<summary><b>Câu 28:</b> Nhược điểm lớn của code reactive?</summary>

Khó đọc, khó tìm lỗi, thư viện hỗ trợ ít hơn.

</details>

<details>
<summary><b>Câu 29:</b> <code>flatMap</code> với tham số thứ hai bằng 5 nghĩa là gì?</summary>

Tối đa 5 việc con chạy cùng lúc.

</details>

<details>
<summary><b>Câu 30:</b> Kiểm thử <code>Flux</code> bằng công cụ gì?</summary>

`StepVerifier`, và `WebTestClient` cho API.

</details>

---

| [« Bài 4: Microservices](./04-microservices.md) | [Về đầu trang](#bài-5-lập-trình-phản-ứng-với-webflux-reactive) | [Bài 6: GraphQL »](./06-graphql.md) |
| :--- | :---: | ---: |
