# Bài 12: Nhanh hơn và tự động hơn (Caching, Async, Events and Scheduling)

> **Spring Boot · Căn bản · Bài 12/15**
>
> Trang chủ mất 2 giây để mở. Đặt hàng xong phải đứng nhìn vòng xoay chờ gửi email. Sáng nào cũng có người ngồi bấm nút tạo báo cáo. Ba chuyện này đều có cách chữa chỉ bằng **một hai cái nhãn**, miễn là bạn biết cái giá phải trả của từng cái.

**Sau bài này bạn sẽ nắm được:**

- [x] Nhớ lại kết quả đã tính bằng `@Cacheable`, và xóa đúng lúc
- [x] Cho việc phụ chạy nền bằng `@Async` để khách không phải chờ
- [x] Gọi nhiều dịch vụ cùng lúc thay vì lần lượt
- [x] Tách các phần của ứng dụng bằng sự kiện
- [x] Hẹn giờ cho công việc định kỳ, kể cả khi có nhiều server

**Bản đồ bài học:**

```mermaid
mindmap
  root((Nhanh và tự động))
    Cache
      Cacheable
      CacheEvict
      Hết hạn
    Chạy nền
      Async
      CompletableFuture
      Nhóm luồng
    Sự kiện
      Báo tin
      Ai quan tâm thì nghe
    Hẹn giờ
      fixedRate
      cron
      Nhiều server
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Luôn **đo** trước và sau. Không đo thì không biết mình vừa làm nhanh lên hay chỉ làm rối thêm.
> 2. Khi dạy cache, hỏi: "nếu giá đổi ngay sau khi lưu cache thì sao?" Người nào hỏi được câu này là hiểu cache rồi.
> 3. Đừng thêm cả bốn thứ vào project cùng lúc. Thêm một, chạy một tuần, rồi tới cái tiếp theo.

> [!NOTE]
> **Kiến thức cần có trước:** proxy và bẫy gọi nội bộ ([bài 11, mục 7](./11-filters-interceptors-and-aop.md#7-khi-aop-im-lặng-không-chạy)), transaction ([bài 6, mục 8](./06-spring-data-jpa.md#8-transactional-tất-cả-hoặc-không-gì-cả)).
>
> **Về kết quả trong bài:** chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21 và Caffeine 3. Số mili giây trên máy bạn sẽ khác, hãy nhìn vào **tỷ lệ**.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Cache: đừng tính lại thứ vừa tính](#1-cache-đừng-tính-lại-thứ-vừa-tính)
2. [Có nên cache không?](#2-có-nên-cache-không)
3. [Caffeine: cache biết tự dọn](#3-caffeine-cache-biết-tự-dọn)
4. [Chạy nền: khách không phải chờ](#4-chạy-nền-khách-không-phải-chờ)
5. [Hỏi nhiều nơi cùng lúc](#5-hỏi-nhiều-nơi-cùng-lúc)
6. [Sự kiện: báo tin thay vì gọi từng người](#6-sự-kiện-báo-tin-thay-vì-gọi-từng-người)
7. [Hẹn giờ](#7-hẹn-giờ)
8. [Câu hỏi thực tế](#8-câu-hỏi-thực-tế)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán của An ngày càng đông. An quan sát một buổi sáng và ghi lại ba chuyện:

- Khách nào vào cũng hỏi "**wifi mật khẩu gì?**". Mỗi lần nhân viên lại chạy vào phòng trong xem cục phát. An viết luôn mật khẩu lên bảng.
- Khách mua xong phải đứng chờ nhân viên **gói quà, viết thiệp** rồi mới được tính tiền. An đổi lại: tính tiền ngay, gói quà để người phía sau làm, xong thì gọi.
- Ngày nào cũng có người quên **khóa cửa kho lúc 22 giờ**. An lắp khóa hẹn giờ.

Tuần sau An đổi mật khẩu wifi mà quên sửa bảng. Cả sáng khách kêu không vào được mạng. An hiểu ra: ghi lên bảng thì nhanh thật, nhưng **đổi thì phải nhớ xóa bảng**.

![Mật khẩu wifi viết lên bảng, người phía sau gói quà, khóa hẹn giờ lúc 22 giờ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/12-story.png)

Cái bảng là **cache**. Người gói quà phía sau là **chạy nền**. Khóa hẹn giờ là **scheduler**.

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Cache** | Nơi nhớ tạm kết quả để lần sau khỏi tính lại | Bảng ghi mật khẩu wifi |
| **Cache hit / miss** | Có sẵn trong cache / chưa có, phải đi tính | Nhìn bảng thấy / không thấy |
| **TTL** | Thời gian sống của một mục trong cache | "Bảng này sáng mai lau" |
| **Bất đồng bộ (async)** | Giao việc rồi đi tiếp, không đứng chờ | Đưa quà cho người phía sau gói |
| **Thread pool** | Nhóm luồng có sẵn để nhận việc | Đội nhân viên phía sau |
| **Cron** | Cách viết lịch chạy định kỳ | "22 giờ mỗi ngày" |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4, 7 | Dùng được cache, chạy nền và hẹn giờ |
| **Lần hai** | 3, 5, 6 | Đặt hạn cho cache, chạy song song, tách bằng sự kiện |
| **Khi ôn phỏng vấn** | 8 | Trả lời về nhiều server, luồng ảo và hàng đợi |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Cache: đừng tính lại thứ vừa tính

### 1.1. Một nhãn

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
```

Bật bằng `@EnableCaching` trên một class cấu hình, rồi:

```java
package com.example.demo;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import org.springframework.cache.annotation.CacheEvict;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.stereotype.Service;

@Service
public class BookService {

    private final Map<Integer, Integer> prices = new ConcurrentHashMap<>(Map.of(1, 38000, 2, 62000));

    @Cacheable("prices")                                 // có trong cache thì trả luôn, không chạy bên trong
    public int priceOf(int id) {
        System.out.println("    ... reading price of " + id + " from the slow database");
        sleep(300);
        return prices.get(id);
    }

    public void changePriceWrong(int id, int price) {    // quên xóa cache
        prices.put(id, price);
    }

    @CacheEvict(cacheNames = "prices", key = "#id")      // đổi giá thì xóa mục cũ
    public void changePrice(int id, int price) {
        prices.put(id, price);
    }

    private void sleep(long ms) {
        try {
            Thread.sleep(ms);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

**Kết quả:**

```text
    ... reading price of 1 from the slow database
priceOf(1) = 38000   slow, ~300 ms
priceOf(1) = 38000   instant
priceOf(1) = 38000   instant
    ... reading price of 2 from the slow database
priceOf(2) = 62000   slow, ~300 ms
--- changePriceWrong(1, 50000)
priceOf(1) = 38000   instant
--- changePrice(1, 50000)
    ... reading price of 1 from the slow database
priceOf(1) = 50000   slow, ~300 ms
priceOf(1) = 50000   instant
```

Lần đầu chậm, những lần sau **không hề chạy vào bên trong** phương thức. Khóa của cache là **tham số**, nên `priceOf(2)` là một mục khác.

![Hỏi giá: có trong cache thì trả ngay, chưa có thì hỏi database rồi ghi vào cache](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/12-cache-flow.png)

### 1.2. Hai câu nói khó nhất trong ngành

Có câu đùa: trong tin học chỉ có hai việc khó, là đặt tên biến và **xóa cache đúng lúc**. Nhìn lại kết quả trên: sau `changePriceWrong`, khách vẫn thấy giá **cũ**, dù database đã đổi.

| Nhãn | Việc |
| :--- | :--- |
| `@Cacheable` | Có thì trả từ cache, chưa có thì chạy rồi cất vào |
| `@CacheEvict` | Xóa một mục, hoặc cả cache với `allEntries = true` |
| `@CachePut` | Luôn chạy, và cất kết quả mới vào |

**Quy tắc:** viết `@Cacheable` ở đâu thì lập tức tìm **mọi** chỗ sửa dữ liệu đó và đặt `@CacheEvict`.

---

## 2. Có nên cache không?

| Nên | Không nên |
| :--- | :--- |
| Đọc nhiều, sửa ít: danh mục, cấu hình | Đổi liên tục: số lượng tồn kho lúc giảm giá |
| Tính tốn công: báo cáo, thống kê | Cần chính xác tuyệt đối: số dư tài khoản |
| Chậm một chút cũng không sao: bài nổi bật | Mỗi người một khác và hiếm khi hỏi lại |

> [!CAUTION]
> **Dữ liệu riêng của người dùng thì khóa phải chứa người dùng đó.** `@Cacheable("cart") public Cart myCart()` không có tham số nào, nên An mở giỏ hàng trước là Bình thấy giỏ hàng của An. Viết `myCart(String username)`.

> [!TIP]
> Trước khi cache, hãy xem **vì sao** nó chậm. Rất hay gặp trường hợp chỉ thiếu một index ([bài về Index](../../database/sql/07-indexes.md)) hoặc bị N+1. Cache lúc đó chỉ là lấy thảm che vết nứt.
>
> Muốn hiểu cache ở mức cả hệ thống (đặt ở đâu, vì sao trả lời sai, bốn tai nạn hay gặp) thì đọc [bài Caching](../../system-design/02-caching.md).

---

## 3. Caffeine: cache biết tự dọn

Cache mặc định của Spring chỉ là một `Map`: không giới hạn, không hết hạn, cứ phình ra tới lúc hết bộ nhớ. Thêm **Caffeine** để có giới hạn:

```xml
<dependency>
    <groupId>com.github.ben-manes.caffeine</groupId>
    <artifactId>caffeine</artifactId>
</dependency>
```

```properties
spring.cache.cache-names=prices
spring.cache.caffeine.spec=maximumSize=1000,expireAfterWrite=2s
```

(Hai giây chỉ để thấy ngay kết quả. Ngoài đời thường là vài phút.)

Vẫn dùng `changePriceWrong` (quên xóa cache), nhưng lần này:

**Kết quả:**

```text
    ... reading price of 1 from the slow database
price: 38000
price right after the change: 38000
    ... reading price of 1 from the slow database
price 2 seconds later: 50000
```

**Thời gian sống là lưới an toàn**: dù có quên xóa ở đâu đó, dữ liệu sai cũng chỉ sai trong một khoảng ngắn. Hãy luôn đặt nó.

**Có nhiều server thì sao?** Caffeine nằm trong bộ nhớ của **từng** ứng dụng. Server 1 xóa cache, server 2 vẫn giữ giá cũ. Khi đó dùng **Redis**, một cache nằm riêng mà mọi server cùng hỏi. Đổi sang chỉ cần thêm `spring-boot-starter-data-redis` và địa chỉ Redis, các nhãn trong code giữ nguyên.

---

## 4. Chạy nền: khách không phải chờ

Muốn hiểu bên dưới `@Async` là gì, đọc [đội luồng](../../java-core/multithreading/06-executor-service.md) và [CompletableFuture](../../java-core/multithreading/07-completable-future.md) ở phần Đa luồng.

### 4.1. Đặt hàng rồi gửi email

Gửi email mất gần một giây. Khách có cần đứng chờ không? Bật `@EnableAsync`, rồi:

```java
package com.example.demo;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Service;

@Service
public class EmailService {

    private static final Logger log = LoggerFactory.getLogger(EmailService.class);

    public void sendNow(String to) throws InterruptedException {
        Thread.sleep(800);
        log.info("Email sent to {}", to);
    }

    @Async                                               // giao cho luồng khác, trả về ngay
    public void sendInBackground(String to) throws InterruptedException {
        Thread.sleep(800);
        log.info("Email sent to {}", to);
    }
}
```

```console
$ curl -s -o /dev/null -w "%{time_total}s\n" -X POST localhost:8080/orders/wait
0.807334s
$ curl -s -o /dev/null -w "%{time_total}s\n" -X POST localhost:8080/orders/fast
0.004217s
```

**Kết quả:**

```text
00:43:50.068  INFO --- [nio-8080-exec-2] com.example.demo.EmailService  : Email sent to an@example.com
00:43:50.068  INFO --- [nio-8080-exec-2] com.example.demo.OrderController : Order done
00:43:50.085  INFO --- [nio-8080-exec-3] com.example.demo.OrderController : Order done
00:43:50.886  INFO --- [         task-2] com.example.demo.EmailService  : Email sent to binh@example.com
```

Để ý cột trong ngoặc vuông (tên luồng) và **thứ tự**: ở lần sau, đơn hàng xong trước, email gửi sau trên luồng `task-...`.

![Cách cũ khách chờ cả email, cách mới khách nhận kết quả ngay còn email chạy ở luồng khác](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/12-async.png)

### 4.2. Ba điều phải nhớ

1. **Lỗi trong việc chạy nền thì khách không biết.** Phương thức trả `void` mà ném exception, nó chỉ được ghi vào log. Việc quan trọng phải có cách làm lại.
2. **Ứng dụng tắt giữa chừng là mất việc.** Việc chưa chạy chỉ nằm trong bộ nhớ. Đơn hàng thật cần chắc chắn hơn: lưu vào bảng, hoặc dùng hàng đợi như RabbitMQ, Kafka.
3. **Gọi nội bộ thì vô tác dụng**, giống mọi nhãn dùng proxy.

**Nhóm luồng** mặc định có 8 luồng, còn hàng đợi thì **không giới hạn**: việc tới nhanh hơn làm thì cứ dồn lại cho đến khi hết bộ nhớ. Nên đặt giới hạn:

```properties
spring.task.execution.pool.core-size=8
spring.task.execution.pool.max-size=16
spring.task.execution.pool.queue-capacity=100
```

---

## 5. Hỏi nhiều nơi cùng lúc

Trang chi tiết sách cần ba thứ: giá, đánh giá, sách gợi ý. Mỗi thứ hỏi một dịch vụ mất 300 ms. Hỏi lần lượt là 900 ms. Ba câu hỏi **không phụ thuộc nhau**, sao phải chờ?

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public class Parallel {

    static String ask(String what) {
        try {
            Thread.sleep(300);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        return what;
    }

    public static void main(String[] args) {
        long start = System.nanoTime();
        String page = ask("price") + ", " + ask("reviews") + ", " + ask("suggestions");
        print(page, start);

        try (ExecutorService pool = Executors.newFixedThreadPool(3)) {
            start = System.nanoTime();
            var price = CompletableFuture.supplyAsync(() -> ask("price"), pool);            // giao việc 1
            var reviews = CompletableFuture.supplyAsync(() -> ask("reviews"), pool);        // giao việc 2
            var suggestions = CompletableFuture.supplyAsync(() -> ask("suggestions"), pool);
            page = price.join() + ", " + reviews.join() + ", " + suggestions.join();        // chờ cả ba
            print(page, start);
        }
    }

    static void print(String page, long start) {
        System.out.println(page + "  (about " + (System.nanoTime() - start) / 100_000_000 * 100 + " ms)");
    }
}
```

**Kết quả:**

```text
price, reviews, suggestions  (about 900 ms)
price, reviews, suggestions  (about 300 ms)
```

Trong Spring, một phương thức `@Async` cũng trả về được `CompletableFuture<String>`, cách dùng y như trên. Nhớ là bên gọi phải ở **class khác**.

> Đừng chạy song song những câu truy vấn trong **cùng một transaction**: transaction gắn với một luồng, luồng khác không thấy nó.

---

## 6. Sự kiện: báo tin thay vì gọi từng người

`OrderService` đặt hàng xong phải gọi gửi email, cộng điểm, báo kho, ghi thống kê... Mỗi tính năng mới lại phải mở `OrderService` ra sửa. Đảo lại: nó chỉ **thông báo** "có đơn mới", ai quan tâm thì tự nghe. Ý tưởng này là mẫu thiết kế **Observer**, học kỹ ở [phần Design Patterns](../../design-patterns/behavioral/02-observer.md).

```java
package com.example.demo;

import org.springframework.context.ApplicationEventPublisher;
import org.springframework.context.event.EventListener;
import org.springframework.stereotype.Component;
import org.springframework.stereotype.Service;

record OrderPlaced(String customer, int total) {}            // tin: chuyện ĐÃ xảy ra

@Service
class OrderService {

    private final ApplicationEventPublisher events;

    OrderService(ApplicationEventPublisher events) {
        this.events = events;
    }

    void place(String customer, int total) {
        System.out.println("Order saved for " + customer);
        events.publishEvent(new OrderPlaced(customer, total));     // không biết ai đang nghe
    }
}

@Component
class LoyaltyPoints {
    @EventListener
    void on(OrderPlaced e) {
        System.out.println("  +" + e.total() / 1000 + " points for " + e.customer());
    }
}

@Component
class ConfirmationMail {
    @EventListener
    void on(OrderPlaced e) {
        System.out.println("  mail to " + e.customer());
    }
}
```

**Kết quả:**

```text
Order saved for An
  mail to An
  +120 points for An
```

Thêm tính năng tặng voucher? Viết một class mới có `@EventListener`, không đụng tới `OrderService`.

![OrderService phát tin OrderPlaced, các phần quan tâm tự nghe và làm việc của mình](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/12-events.png)

> [!WARNING]
> **Mặc định, listener chạy ngay trong luồng và transaction của người phát tin.** Listener ném lỗi là đơn hàng hỏng theo. Và nếu gửi email trước khi transaction kết thúc, lỡ transaction bị hoàn lại thì khách nhận email xác nhận cho một đơn **không tồn tại**.
>
> Dùng `@TransactionalEventListener` để chờ tới khi **lưu xong hẳn** mới chạy, và thêm `@Async` nếu không muốn khách chờ.

---

## 7. Hẹn giờ

### 7.1. Ba cách đặt lịch

Bật `@EnableScheduling`, rồi dán `@Scheduled` lên phương thức không có tham số:

| Viết | Nghĩa |
| :--- | :--- |
| `@Scheduled(fixedRate = 60_000)` | Cứ 60 giây bắt đầu một lần |
| `@Scheduled(fixedDelay = 60_000)` | Làm xong, **nghỉ** 60 giây, rồi làm tiếp |
| `@Scheduled(cron = "0 0 22 * * *")` | Đúng 22 giờ mỗi ngày |

```java
package com.example.demo;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

@Component
public class Jobs {

    private static final Logger log = LoggerFactory.getLogger(Jobs.class);

    @Scheduled(fixedRate = 1000)
    public void checkStock() {
        log.info("Checking stock");
    }
}
```

**Kết quả:**

```text
00:43:58.945  INFO --- [   scheduling-1] com.example.demo.Jobs          : Checking stock
00:43:59.940  INFO --- [   scheduling-1] com.example.demo.Jobs          : Checking stock
00:44:00.940  INFO --- [   scheduling-1] com.example.demo.Jobs          : Checking stock
```

**`fixedRate` hay `fixedDelay`?** Việc có thể chạy lâu hơn chu kỳ thì dùng `fixedDelay`, để hai lần không dồn vào nhau.

![So sánh fixedRate bắt đầu đều đặn và fixedDelay nghỉ một khoảng sau khi xong](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/12-schedule.png)

### 7.2. Đọc cron của Spring

Sáu phần, từ trái sang: **giây, phút, giờ, ngày, tháng, thứ**.

| Cron | Nghĩa |
| :--- | :--- |
| `0 0 22 * * *` | 22:00:00 mỗi ngày |
| `0 */15 * * * *` | Mỗi 15 phút |
| `0 0 8 * * MON-FRI` | 8 giờ sáng, thứ hai tới thứ sáu |
| `0 0 0 1 * *` | 0 giờ ngày mùng 1 hằng tháng |

> [!WARNING]
> Cron trên Linux chỉ có **5** phần, không có giây. Chép từ trên mạng về mà thiếu một phần thì ứng dụng không khởi động. Và nhớ **múi giờ**: máy chủ thường chạy giờ UTC, 22 giờ ở đó là 5 giờ sáng Việt Nam. Ghi rõ: `@Scheduled(cron = "0 0 22 * * *", zone = "Asia/Ho_Chi_Minh")`.

### 7.3. Việc hẹn giờ chỉ có một luồng

Mặc định mọi việc hẹn giờ dùng chung **một** luồng. Báo cáo chạy 10 phút thì mọi việc khác xếp hàng chờ 10 phút. Tăng lên bằng `spring.task.scheduling.pool.size=4`.

---

## 8. Câu hỏi thực tế

*Phần nâng cao, lần đầu học có thể bỏ qua.*

**"Có ba server thì việc hẹn giờ chạy mấy lần?"** **Ba lần**, mỗi server một lần. Khách nhận ba email giống nhau. Cách chữa phổ biến là thư viện **ShedLock**: trước khi chạy, mỗi server thử ghi tên vào một bảng chung trong database, ai ghi được thì chạy.

**"Khi nào `@Async` là không đủ?"** Khi mất việc là không chấp nhận được. Lúc đó cần hàng đợi bền như **RabbitMQ** hoặc **Kafka**: việc được lưu lại, ứng dụng chết đi sống lại vẫn làm tiếp.

**"Luồng ảo (virtual threads) là gì?"** Từ Java 21, có loại luồng rất nhẹ, tạo hàng chục nghìn cái cũng được. Bật bằng `spring.threads.virtual.enabled=true`. Lợi nhiều khi ứng dụng chủ yếu **ngồi chờ** (gọi database, gọi API). Không giúp gì nếu việc nặng về tính toán, và số kết nối database vẫn là nút thắt cổ chai.

**"Nhiều khách cùng hỏi đúng lúc cache vừa hết hạn thì sao?"** Tất cả cùng lao vào database, gọi là *cache stampede*. Dùng `@Cacheable(sync = true)` để chỉ **một** người đi lấy, những người khác chờ rồi dùng chung.

---

## 9. Đoán kết quả

### 9.1. Có dùng cache không?

```java
@Service
public class BookService {
    public int totalPrice(List<Integer> ids) {
        return ids.stream().mapToInt(this::priceOf).sum();
    }

    @Cacheable("prices")
    public int priceOf(int id) { ... }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Không.** `totalPrice` gọi `priceOf` nội bộ, không đi qua proxy. Tách `priceOf` sang class khác, ví dụ `PriceService`.

</details>

### 9.2. In ra gì trước?

```java
email.sendInBackground("an@example.com");       // có @Async, mất 800 ms
System.out.println("done");
```

<details>
<summary><b>Xem đáp án</b></summary>

`done` in ra trước. Lời gọi `@Async` trả về ngay lập tức.

</details>

### 9.3. Chạy lúc nào?

`@Scheduled(fixedRate = 1000)` nhưng mỗi lần làm mất 3 giây. Chạy mấy lần trong 9 giây?

<details>
<summary><b>Xem đáp án</b></summary>

Khoảng **3 lần**, liền nhau. Chỉ có một luồng, và cùng một việc không chạy chồng lên chính nó, nên lần sau phải chờ lần trước xong rồi chạy ngay.

</details>

---

## 10. Lỗi thường gặp

| # | Lỗi | Nguyên nhân / Cách đúng |
| :---: | :--- | :--- |
| 1 | Nhãn không có tác dụng gì | Quên `@EnableCaching`, `@EnableAsync` hoặc `@EnableScheduling` |
| 2 | Cache vẫn trả dữ liệu cũ | Thiếu `@CacheEvict` ở chỗ sửa. Đặt thêm thời gian sống |
| 3 | Người này thấy dữ liệu của người kia | Khóa cache không chứa tên người dùng |
| 4 | Lỗi `NotSerializableException` khi dùng Redis | Object cất vào phải chuyển được sang dạng byte. Dùng DTO, cấu hình JSON |
| 5 | Cache entity rồi gặp `LazyInitializationException` | Cache **DTO**, không cache entity |
| 6 | `@Async` trả về object thường | Chỉ được trả `void` hoặc `CompletableFuture`. Kiểu khác thì bản Spring mới báo lỗi, bản cũ luôn trả `null` |
| 7 | Trong `@Async` không biết ai đang đăng nhập | Thông tin đăng nhập gắn với luồng cũ. Truyền tên người dùng qua tham số |
| 8 | Hẹn giờ chạy lệch 7 tiếng | Thiếu `zone = "Asia/Ho_Chi_Minh"` |
| 9 | Khách nhận nhiều email giống nhau | Nhiều server cùng chạy. Dùng ShedLock |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - **`@Cacheable`** nhớ kết quả theo tham số. Sửa dữ liệu thì **`@CacheEvict`**. Luôn đặt thời gian sống.
> - Cache hợp với dữ liệu đọc nhiều sửa ít. Đừng cache thứ cần chính xác tuyệt đối.
> - Một server: Caffeine. Nhiều server: Redis.
> - **`@Async`** cho việc phụ, khách không cần chờ. Lỗi và việc chưa làm có thể mất, nên việc quan trọng cần hàng đợi bền.
> - Nhiều việc độc lập thì chạy **song song** bằng `CompletableFuture`.
> - **Sự kiện** giúp thêm tính năng mà không sửa code cũ. Với database, dùng `@TransactionalEventListener`.
> - **`@Scheduled`**: `fixedDelay` an toàn hơn `fixedRate`, cron có 6 phần, nhớ múi giờ, và cẩn thận khi có nhiều server.

**Trả lời phỏng vấn trong 30 giây:** *"Với dữ liệu đọc nhiều sửa ít, em dùng @Cacheable, đặt thời gian hết hạn và @CacheEvict ở mọi chỗ sửa. Chạy một server thì dùng Caffeine, nhiều server thì dùng Redis để các server thấy cùng một cache. Việc phụ như gửi email thì em cho chạy nền bằng @Async, thường kích hoạt từ @TransactionalEventListener để chắc chắn dữ liệu đã lưu xong. Nếu không được phép mất việc thì em dùng hàng đợi như RabbitMQ. Việc định kỳ dùng @Scheduled, và khi có nhiều server thì thêm ShedLock để chỉ một server chạy."*

**Học sâu hơn chủ đề này:** [Redis](../data/11-redis.md), [RabbitMQ](../advanced/01-rabbitmq.md), [Spring Batch](../advanced/03-spring-batch.md).

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** in thời gian trước và sau ở mọi bài. Nhìn vào con số, đừng chỉ tin là "chắc nhanh hơn".

### 12.1. Dễ: Đếm số lần chạy thật

Viết `SquareService.square(int n)` có `@Cacheable`, bên trong tăng một biến đếm. Gọi với 2, 3, 2, 2, 3 thì phần bên trong chạy mấy lần?

<details>
<summary><b>Gợi ý</b></summary>

Khóa là tham số. Có mấy giá trị khác nhau?

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo;

import org.springframework.cache.annotation.Cacheable;
import org.springframework.stereotype.Service;

@Service
public class SquareService {

    private int runs = 0;

    @Cacheable("squares")
    public int square(int n) {
        runs++;
        return n * n;
    }

    public int runs() {                                  // đọc qua phương thức, không đọc thẳng thuộc tính
        return runs;
    }
}
```

**Kết quả:**

```text
Called 5 times, really ran 2 times
```

</details>

### 12.2. Vừa: Danh sách và chi tiết

`findAll()` cache vào `books`, `findById(id)` cache vào `book`. Khi `rename(id, title)`, cả hai đều phải đúng. Chỉ được xóa **đúng những gì cần**.

<details>
<summary><b>Gợi ý</b></summary>

Một phương thức dán được nhiều thao tác cache bằng `@Caching(evict = {...})`. Danh sách không có khóa theo `id` nên phải xóa cả.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo;

import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import org.springframework.cache.annotation.CacheEvict;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.cache.annotation.Caching;
import org.springframework.stereotype.Service;

@Service
public class BookService {

    private final Map<Integer, String> data = new TreeMap<>(Map.of(1, "Tat den", 2, "Số đỏ"));

    @Cacheable("books")
    public List<String> findAll() {
        System.out.println("    load all");
        return List.copyOf(data.values());
    }

    @Cacheable("book")
    public String findById(int id) {
        System.out.println("    load book " + id);
        return data.get(id);
    }

    @Caching(evict = {
            @CacheEvict(cacheNames = "book", key = "#id"),            // chỉ cuốn vừa sửa
            @CacheEvict(cacheNames = "books", allEntries = true)      // danh sách thì bỏ hết
    })
    public void rename(int id, String title) {
        data.put(id, title);
    }
}
```

**Kết quả:**

```text
    load all
    load book 1
    load book 2
[Tat den, Số đỏ] | Tat den | Số đỏ
[Tat den, Số đỏ] | Tat den | Số đỏ
--- renamed book 1
    load all
    load book 1
[Tắt đèn, Số đỏ] | Tắt đèn | Số đỏ
```

Sau khi đổi tên, cuốn số 2 không phải tải lại.

</details>

### 12.3. Khó: Hủy đơn quá hạn

Đơn chưa thanh toán quá 30 phút thì tự hủy. Viết phương thức hẹn giờ mỗi phút chạy một lần, **và** kiểm thử được luật "quá 30 phút" mà không phải ngồi chờ.

<details>
<summary><b>Gợi ý</b></summary>

Tách đôi: phần **luật** nhận thời điểm hiện tại qua tham số, phần **hẹn giờ** chỉ gọi luật với giờ thật.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.time.Duration;
import java.time.Instant;
import java.util.List;

public class ExpiredOrders {

    record Order(int id, Instant createdAt, boolean paid) {}

    static List<Integer> findExpired(List<Order> orders, Instant now) {              // luật thuần, dễ kiểm thử
        Instant limit = now.minus(Duration.ofMinutes(30));
        return orders.stream()
                .filter(o -> !o.paid() && o.createdAt().isBefore(limit))
                .map(Order::id)
                .toList();
    }

    public static void main(String[] args) {
        Instant now = Instant.parse("2026-12-24T10:00:00Z");
        List<Order> orders = List.of(
                new Order(1, now.minus(Duration.ofMinutes(31)), false),
                new Order(2, now.minus(Duration.ofMinutes(31)), true),
                new Order(3, now.minus(Duration.ofMinutes(30)), false),
                new Order(4, now.minus(Duration.ofMinutes(5)), false));
        System.out.println("Expired: " + findExpired(orders, now));
    }
}
```

**Kết quả:**

```text
Expired: [1]
```

Phần hẹn giờ trong Spring chỉ còn vài dòng:

```java
@Scheduled(fixedDelay = 60_000)
@Transactional
public void cancelExpired() {
    Instant limit = Instant.now().minus(Duration.ofMinutes(30));
    int cancelled = orders.cancelUnpaidBefore(limit);          // một câu UPDATE, không tải hết đơn về
    if (cancelled > 0) {
        log.info("Cancelled {} expired order(s)", cancelled);
    }
}
```

Để database lọc bằng một câu `UPDATE ... WHERE paid = false AND created_at < ?` thì nhanh hơn, và nhiều server cùng chạy cũng không hủy một đơn hai lần.

</details>

---

## 13. Câu hỏi ôn tập

### Cache

<details>
<summary><b>Câu 1:</b> <code>@Cacheable</code> hoạt động thế nào?</summary>

Có kết quả trong cache thì trả luôn, chưa có thì chạy phương thức rồi cất kết quả.

</details>

<details>
<summary><b>Câu 2:</b> Khóa mặc định của cache là gì?</summary>

Các tham số của phương thức. Không có tham số nào thì dùng một khóa cố định chung. Muốn chỉ định thì viết `key = "#id"`.

</details>

<details>
<summary><b>Câu 3:</b> <code>@CacheEvict</code> dùng khi nào?</summary>

Khi dữ liệu thay đổi, để xóa bản cũ trong cache. Đặt trên các phương thức sửa và xóa. Quên một chỗ là khách thấy giá cũ cho tới khi cache hết hạn.

</details>

<details>
<summary><b>Câu 4:</b> <code>@CachePut</code> khác <code>@Cacheable</code> thế nào?</summary>

`@CachePut` luôn chạy phương thức và ghi đè kết quả vào cache.

</details>

<details>
<summary><b>Câu 5:</b> Loại dữ liệu nào hợp để cache?</summary>

Đọc nhiều, sửa ít, và chấp nhận cũ một chút. Ví dụ danh mục, bảng xếp hạng sách bán chạy. Số lượng tồn kho và số dư tài khoản thì đừng.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao luôn nên đặt thời gian sống cho cache?</summary>

Lỡ quên xóa ở đâu đó thì dữ liệu sai cũng chỉ tồn tại trong thời gian ngắn.

</details>

<details>
<summary><b>Câu 7:</b> Cache dữ liệu riêng của người dùng cần chú ý gì?</summary>

Khóa phải chứa người dùng, nếu không người này thấy dữ liệu người kia.

</details>

<details>
<summary><b>Câu 8:</b> Khi nào dùng Redis thay cho Caffeine?</summary>

Khi có nhiều server cần dùng chung một cache. Caffeine nằm trong bộ nhớ của từng ứng dụng: rất nhanh, nhưng ba server là ba cache khác nhau, xóa ở server này không xóa ở server kia.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao nên cache DTO thay vì entity?</summary>

Entity có quan hệ tải chậm gắn với transaction đã đóng, dễ lỗi khi đọc lại.

</details>

### Chạy nền

<details>
<summary><b>Câu 10:</b> <code>@Async</code> làm gì?</summary>

Giao phương thức cho luồng khác chạy, bên gọi đi tiếp ngay. Khách không phải ngồi chờ gửi email xong mới thấy "đặt hàng thành công".

</details>

<details>
<summary><b>Câu 11:</b> Việc nào hợp để chạy nền?</summary>

Việc phụ mà người dùng không cần chờ kết quả, như gửi email.

</details>

<details>
<summary><b>Câu 12:</b> Phương thức <code>@Async void</code> ném lỗi thì bên gọi có biết không?</summary>

Không, lỗi chỉ được ghi vào log. Vì vậy bên trong phải tự bắt lỗi và ghi đủ thông tin để gửi lại sau.

</details>

<details>
<summary><b>Câu 13:</b> Ứng dụng tắt đột ngột thì việc đang chờ của <code>@Async</code> ra sao?</summary>

Bị mất, vì chỉ nằm trong bộ nhớ. Việc không được phép mất thì ghi vào database trước, hoặc dùng hàng đợi như RabbitMQ, Kafka.

</details>

<details>
<summary><b>Câu 14:</b> Phương thức <code>@Async</code> được trả về những kiểu nào?</summary>

`void` hoặc `CompletableFuture`. Trả về kiểu khác, ví dụ `String`, thì bên gọi không nhận được giá trị vì phương thức còn chưa chạy xong.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao nên giới hạn hàng đợi của nhóm luồng?</summary>

Mặc định không giới hạn, việc dồn lại có thể làm hết bộ nhớ.

</details>

<details>
<summary><b>Câu 16:</b> Ba lời gọi độc lập, mỗi lời 300 ms, chạy song song mất bao lâu?</summary>

Khoảng 300 ms thay vì 900 ms. Thời gian bằng lời gọi chậm nhất, không phải tổng cả ba.

</details>

<details>
<summary><b>Câu 17:</b> Virtual threads giúp ích khi nào?</summary>

Khi ứng dụng chủ yếu chờ vào ra như gọi database, gọi API. Bật bằng `spring.threads.virtual.enabled=true`. Việc tính toán nặng thì không nhanh hơn, xem [bài về luồng ảo](../../java-core/multithreading/09-virtual-threads.md).

</details>

### Sự kiện

<details>
<summary><b>Câu 18:</b> Phát sự kiện trong Spring bằng gì?</summary>

`ApplicationEventPublisher.publishEvent(...)`. Sự kiện chỉ là một `record` bình thường, ví dụ `OrderPlaced(long orderId)`. Ai có `@EventListener` nhận đúng kiểu đó thì được gọi.

</details>

<details>
<summary><b>Câu 19:</b> Lợi ích của sự kiện là gì?</summary>

Thêm việc mới bằng một listener mới, không phải sửa nơi phát tin.

</details>

<details>
<summary><b>Câu 20:</b> Mặc định <code>@EventListener</code> chạy ở luồng nào?</summary>

Cùng luồng và cùng transaction với nơi phát tin. Vì vậy listener chạy chậm thì khách phải chờ, listener ném lỗi thì đơn hàng cũng bị hoàn lại. Thêm `@Async` để tách ra.

</details>

<details>
<summary><b>Câu 21:</b> <code>@TransactionalEventListener</code> giải quyết việc gì?</summary>

Chỉ chạy sau khi transaction đã lưu xong, tránh gửi thông báo cho dữ liệu bị hoàn lại.

</details>

### Hẹn giờ

<details>
<summary><b>Câu 22:</b> <code>fixedRate</code> khác <code>fixedDelay</code> thế nào?</summary>

`fixedRate` tính từ lúc bắt đầu lần trước. `fixedDelay` tính từ lúc lần trước kết thúc.

</details>

<details>
<summary><b>Câu 23:</b> Cron của Spring có mấy phần?</summary>

Sáu: giây, phút, giờ, ngày, tháng, thứ. Cron của Linux chỉ có năm phần, bắt đầu từ phút. Chép từ đó sang là thiếu phần giây và ứng dụng báo lỗi.

</details>

<details>
<summary><b>Câu 24:</b> <code>0 0 8 * * MON-FRI</code> nghĩa là gì?</summary>

8 giờ sáng các ngày từ thứ hai tới thứ sáu. Đọc từ trái sang: giây 0, phút 0, giờ 8, ngày nào cũng được, tháng nào cũng được, từ thứ hai tới thứ sáu.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao việc hẹn giờ hay chạy lệch 7 tiếng?</summary>

Máy chủ dùng giờ UTC. Cần ghi `zone = "Asia/Ho_Chi_Minh"`. 8 giờ sáng UTC là 3 giờ chiều ở Việt Nam. Trên máy mình chạy đúng nên lỗi này chỉ lộ ra khi đưa lên máy chủ.

</details>

<details>
<summary><b>Câu 26:</b> Mặc định các việc hẹn giờ dùng mấy luồng?</summary>

Một luồng, nên việc chạy lâu sẽ làm việc khác phải chờ. Tăng bằng `spring.task.scheduling.pool.size=4`.

</details>

<details>
<summary><b>Câu 27:</b> Ba server cùng chạy thì việc hẹn giờ chạy mấy lần?</summary>

Ba lần. Dùng ShedLock để chỉ một server chạy. Khách nhận ba email giống nhau. ShedLock ghi một dòng khóa vào database, ai ghi được trước thì được chạy.

</details>

### Bẫy chung

<details>
<summary><b>Câu 28:</b> Ba nhãn cần để bật cache, chạy nền, hẹn giờ?</summary>

`@EnableCaching`, `@EnableAsync`, `@EnableScheduling`. Quên thì không có lỗi nào, các nhãn chỉ đơn giản là không có tác dụng.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao gọi nội bộ thì <code>@Cacheable</code> và <code>@Async</code> không có tác dụng?</summary>

Chúng dựa trên proxy, gọi nội bộ không đi qua proxy. Cách chữa quen thuộc: chuyển phương thức đó sang một bean khác rồi gọi qua bean đó.

</details>

<details>
<summary><b>Câu 30:</b> Cache stampede là gì?</summary>

Cache vừa hết hạn, rất nhiều yêu cầu cùng lao vào database. Dùng `sync = true` để giảm.

</details>

---

| [« Bài 11: Filter, Interceptor, AOP và log](./11-filters-interceptors-and-aop.md) | [Về đầu trang](#bài-12-nhanh-hơn-và-tự-động-hơn-caching-async-events-and-scheduling) | [Bài 13: Upload file, email và gọi API ngoài »](./13-files-email-and-external-apis.md) |
| :--- | :---: | ---: |
