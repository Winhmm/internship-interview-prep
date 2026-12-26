# Bài 11: Việc lặp lại ở mọi nơi (Filters, Interceptors, AOP and Logging)

> **Spring Boot · Căn bản · Bài 11/15**
>
> Ghi log, đo thời gian, chặn người gọi quá nhiều. Những việc này **chỗ nào cũng cần** nhưng không thuộc về nghiệp vụ nào cả. Bài này dạy cách viết chúng **một lần** rồi áp dụng cho cả ứng dụng, mà không đụng tới một dòng nào trong service.

**Sau bài này bạn sẽ nắm được:**

- [x] Ghi log đúng cấp độ, tìm ra lỗi trên máy chủ mà không cần đoán
- [x] Viết filter và interceptor, biết khi nào dùng cái nào
- [x] Dùng AOP để thêm việc cho hàng loạt phương thức
- [x] Theo dấu một yêu cầu xuyên suốt log bằng mã riêng
- [x] Biết giới hạn của AOP để không mất công tìm lỗi vô ích

**Bản đồ bài học:**

```mermaid
mindmap
  root((Việc dùng chung))
    Log
      Cấp độ
      Mã yêu cầu
      Ghi ra file
    Filter
      Đứng ngoài cùng
      Biết request thô
    Interceptor
      Biết controller nào
      Trước và sau
    AOP
      Bất kỳ bean nào
      Nhãn tự viết
      Bẫy gọi nội bộ
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Chạy ví dụ ở mục 6 trước tiên. Nhìn **thứ tự** các dòng in ra là hiểu một nửa bài.
> 2. Khi dạy, dùng tòa nhà văn phòng: bảo vệ ở cổng (filter), lễ tân từng tầng (interceptor), camera trong phòng họp (AOP).
> 3. Mở project cũ của bạn, tìm đoạn code nào bị chép ở từ ba nơi trở lên. Đó là ứng viên cho bài này.

> [!NOTE]
> **Kiến thức cần có trước:** `DispatcherServlet` ([bài 4, mục 9](./04-rest-controller.md#9-chuyện-gì-xảy-ra-bên-trong)), proxy ([bài 6, mục 8.3](./06-spring-data-jpa.md#83-ba-cái-bẫy)).
>
> **Về kết quả trong bài:** chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Dòng log được rút gọn cho dễ đọc: Spring Boot in thêm ngày tháng và số tiến trình.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Vấn đề: code phụ lấn át code chính](#1-vấn-đề-code-phụ-lấn-át-code-chính)
2. [Ghi log cho đúng](#2-ghi-log-cho-đúng)
3. [Filter: bảo vệ ở cổng](#3-filter-bảo-vệ-ở-cổng)
4. [Interceptor: lễ tân từng tầng](#4-interceptor-lễ-tân-từng-tầng)
5. [AOP: camera trong phòng](#5-aop-camera-trong-phòng)
6. [Ai chạy trước?](#6-ai-chạy-trước)
7. [Khi AOP im lặng không chạy](#7-khi-aop-im-lặng-không-chạy)
8. [Tự viết proxy](#8-tự-viết-proxy)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Công ty của An có 30 phòng. Sau vụ mất laptop, sếp ra lệnh: "mỗi phòng tự ghi lại ai ra ai vào". Kết quả: phòng ghi sổ, phòng ghi giấy nhớ, phòng quên luôn. Kế toán than: "em làm sổ sách chứ có phải bảo vệ đâu?"

Tuần sau An đổi cách. **Một bảo vệ ở cổng** ghi mọi người ra vào tòa nhà. **Lễ tân mỗi tầng** biết khách đến gặp phòng nào. Riêng phòng máy chủ thì lắp **camera**, ghi lại từng thao tác bên trong. Ba mươi phòng ban không phải làm gì thêm, quay lại đúng việc của mình.

![Bảo vệ ở cổng tòa nhà, lễ tân ở từng tầng, camera trong phòng quan trọng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/11-story.png)

Bảo vệ là **filter**, lễ tân là **interceptor**, camera là **AOP**.

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Log** | Nhật ký chương trình tự ghi khi chạy | Sổ trực của bảo vệ |
| **Filter** | Đoạn code chạy trước và sau **mọi** yêu cầu | Bảo vệ ở cổng |
| **Interceptor** | Giống filter, nhưng biết yêu cầu sẽ tới controller nào | Lễ tân từng tầng |
| **AOP** | Kỹ thuật thêm việc vào phương thức mà không sửa phương thức đó | Lắp camera vào phòng |
| **Aspect** | Class chứa phần việc thêm vào | Bộ camera |
| **Pointcut** | Điều kiện chọn những phương thức nào | Danh sách phòng cần lắp |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Ghi log tử tế và viết được filter |
| **Lần hai** | 4, 5, 6, 7 | Dùng interceptor, AOP và chọn đúng công cụ |
| **Khi ôn phỏng vấn** | 8 | Tự viết một proxy để giải thích AOP |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Vấn đề: code phụ lấn át code chính

```java
public Order place(OrderRequest request) {
    long start = System.nanoTime();
    log.info("place started");
    try {
        checkPermission();
        Order order = doPlace(request);          // việc chính: MỘT dòng
        log.info("place ok");
        return order;
    } catch (RuntimeException e) {
        log.error("place failed", e);
        throw e;
    } finally {
        log.info("place took {} ms", (System.nanoTime() - start) / 1_000_000);
    }
}
```

Mười hai dòng cho một việc, và năm mươi phương thức khác cũng phải chép y vậy. Những việc cắt ngang qua mọi chức năng như thế gọi là **cross-cutting concerns**. Spring cho ba nơi để đặt chúng.

---

## 2. Ghi log cho đúng

### 2.1. Thay cho System.out.println

```java
package com.example.demo;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;

@Service
public class OrderService {

    private static final Logger log = LoggerFactory.getLogger(OrderService.class);

    public void place(String customer, int quantity) {
        log.debug("Checking stock for {} item(s)", quantity);
        if (quantity > 50) {
            log.warn("Unusually large order: {} items from {}", quantity, customer);
        }
        try {
            if (quantity == 0) {
                throw new IllegalArgumentException("quantity is zero");
            }
            log.info("Order placed by {}", customer);
        } catch (IllegalArgumentException e) {
            log.error("Cannot place order for {}", customer, e);       // exception ở CUỐI, không có {}
        }
    }
}
```

Spring Boot có sẵn thư viện log, không phải thêm gì. (Dùng Lombok thì dán `@Slf4j` lên class là có luôn biến `log`.) Gọi với 2, 80 rồi 0:

**Kết quả:**

```text
00:42:56.597  INFO --- [           main] com.example.demo.OrderService  : Order placed by An
00:42:56.599  WARN --- [           main] com.example.demo.OrderService  : Unusually large order: 80 items from Binh
00:42:56.599  INFO --- [           main] com.example.demo.OrderService  : Order placed by Binh
00:42:56.600 ERROR --- [           main] com.example.demo.OrderService  : Cannot place order for Chi
java.lang.IllegalArgumentException: quantity is zero
```

Không thấy dòng `debug` nào, vì mặc định chỉ in từ `INFO` trở lên.

### 2.2. Năm cấp độ

| Cấp | Dùng khi | Ví dụ |
| :--- | :--- | :--- |
| `ERROR` | Có việc hỏng, cần người xem | Không lưu được đơn hàng |
| `WARN` | Lạ, nhưng vẫn chạy tiếp được | Gọi lại lần hai mới thành công |
| `INFO` | Mốc quan trọng của nghiệp vụ | Đơn hàng đã đặt, ứng dụng đã khởi động |
| `DEBUG` | Chi tiết để tìm lỗi | Các bước tính toán |
| `TRACE` | Rất chi tiết | Từng giá trị gửi vào SQL |

Đổi cấp độ **theo từng package**, không phải sửa code:

```properties
logging.level.root=warn
logging.level.com.example.demo=debug
```

**Kết quả:**

```text
00:42:59.629 DEBUG --- [           main] com.example.demo.OrderService  : Checking stock for 2 item(s)
00:42:59.631  INFO --- [           main] com.example.demo.OrderService  : Order placed by An
00:42:59.631 DEBUG --- [           main] com.example.demo.OrderService  : Checking stock for 80 item(s)
```

### 2.3. Bốn quy tắc

1. **Dùng `{}`, không cộng chuỗi.** `log.debug("x = " + x)` tốn công ghép chuỗi kể cả khi dòng đó không được in.
2. **Truyền cả exception vào cuối**: `log.error("...", e)`. Viết `e.getMessage()` là mất dấu vết dòng code gây lỗi.
3. **Không ghi mật khẩu, token, số thẻ.** Log thường có nhiều người đọc được, và nằm lại rất lâu.
4. **Ghi kèm mã định danh**: `Order 42 cancelled` có ích, `Order cancelled` thì không.

### 2.4. Ghi ra file

```properties
logging.file.name=logs/app.log
```

Mặc định, mỗi file tối đa 10 MB, đầy thì tự nén lại và mở file mới, giữ 7 file cũ. Chạy bằng Docker thì **không cần** ghi ra file: cứ in ra màn hình, `docker logs` lo phần còn lại. Muốn gửi log vào hệ thống tìm kiếm tập trung thì bật dạng JSON: `logging.structured.format.console=ecs`.

---

## 3. Filter: bảo vệ ở cổng

### 3.1. Đo thời gian mọi yêu cầu

```java
package com.example.demo;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.util.UUID;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.slf4j.MDC;
import org.springframework.core.Ordered;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

@Component
@Order(Ordered.HIGHEST_PRECEDENCE)                       // đứng ngoài cùng
public class RequestLogFilter extends OncePerRequestFilter {

    private static final Logger log = LoggerFactory.getLogger(RequestLogFilter.class);

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {
        long start = System.nanoTime();
        String id = UUID.randomUUID().toString().substring(0, 8);
        MDC.put("requestId", id);                        // dán mã vào mọi dòng log của yêu cầu này
        response.setHeader("X-Request-Id", id);
        try {
            chain.doFilter(request, response);           // cho đi tiếp vào trong
        } finally {
            long ms = (System.nanoTime() - start) / 1_000_000;
            log.info("{} {} -> {} ({} ms)", request.getMethod(), request.getRequestURI(), response.getStatus(), ms);
            MDC.clear();                                 // luồng sẽ được dùng lại cho khách khác
        }
    }
}
```

`chain.doFilter(...)` là ranh giới. Code **trước** nó chạy lúc yêu cầu đi vào, code **sau** nó chạy lúc câu trả lời đi ra. **Quên gọi thì yêu cầu dừng lại tại đây**, client nhận trang trắng.

### 3.2. Mã yêu cầu: sợi chỉ xuyên suốt

Trăm khách cùng lúc thì log của họ **trộn lẫn** vào nhau. `MDC` là chiếc túi đi theo từng luồng, những gì để trong đó có thể in kèm mọi dòng log:

```properties
logging.pattern.level=%5p [%X{requestId}]
```

Gọi hai yêu cầu **cùng lúc**:

```console
$ curl -s "localhost:8080/api/price?book=A" & sleep 0.02; curl -s "localhost:8080/api/price?book=B"; wait
4500045000
$ curl -s -i "localhost:8080/api/price?book=C" | grep -i request-id
X-Request-Id: 12ec2254
```

Log của server:

**Kết quả:**

```text
00:43:03.404  INFO [df0230de] --- [nio-8080-exec-1] com.example.demo.PriceController : Looking for A
00:43:03.403  INFO [5a7941af] --- [nio-8080-exec-2] com.example.demo.PriceController : Looking for B
00:43:03.446  INFO [5a7941af] --- [nio-8080-exec-2] com.example.demo.PriceController : Found price of B
00:43:03.473  INFO [5a7941af] --- [nio-8080-exec-2] com.example.demo.RequestLogFilter : GET /api/price -> 200 (97 ms)
00:43:03.526  INFO [df0230de] --- [nio-8080-exec-1] com.example.demo.PriceController : Found price of A
00:43:03.528  INFO [df0230de] --- [nio-8080-exec-1] com.example.demo.RequestLogFilter : GET /api/price -> 200 (153 ms)
```

Dù xen kẽ, nhìn mã trong ngoặc vuông là biết dòng nào thuộc yêu cầu nào. Khách báo lỗi và gửi kèm mã `X-Request-Id`, bạn tìm một phát ra trọn câu chuyện:

```bash
grep "[mã yêu cầu]" logs/app.log
```

---

## 4. Interceptor: lễ tân từng tầng

Filter chỉ thấy yêu cầu thô: địa chỉ, header. **Interceptor** đứng sâu hơn một bậc, đã biết yêu cầu sắp vào **phương thức nào của controller nào**:

```java
package com.example.demo;

import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;
import org.springframework.web.method.HandlerMethod;
import org.springframework.web.servlet.HandlerInterceptor;

@Component
public class TimingInterceptor implements HandlerInterceptor {

    private static final Logger log = LoggerFactory.getLogger(TimingInterceptor.class);

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        if (handler instanceof HandlerMethod method) {
            log.info("About to call {}.{}", method.getBeanType().getSimpleName(), method.getMethod().getName());
        }
        return true;                                     // false là chặn lại, không vào controller
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception e) {
        log.info("Completed with status {}", response.getStatus());
    }
}
```

Khác với filter, interceptor phải được **đăng ký**, kèm theo áp dụng cho những địa chỉ nào:

```java
package com.example.demo;

import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class WebConfig implements WebMvcConfigurer {

    private final TimingInterceptor timing;

    public WebConfig(TimingInterceptor timing) {
        this.timing = timing;
    }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(timing)
                .addPathPatterns("/api/**")
                .excludePathPatterns("/api/health");
    }
}
```

```console
$ curl -s localhost:8080/api/books
["Tắt đèn"]
$ curl -s localhost:8080/api/health
ok
```

**Kết quả:**

```text
00:43:07.496  INFO --- [nio-8080-exec-2] com.example.demo.TimingInterceptor : About to call BookController.findAll
00:43:07.530  INFO --- [nio-8080-exec-2] com.example.demo.TimingInterceptor : Completed with status 200
```

Địa chỉ `/api/health` không bị ghi, vì đã loại trừ.

---

## 5. AOP: camera trong phòng

Filter và interceptor chỉ biết tới **yêu cầu web**. Muốn đo thời gian của một phương thức trong **service**, được gọi từ bất kỳ đâu, thì cần AOP.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aspectj</artifactId>
</dependency>
```

(Trước Spring Boot 4, tên là `spring-boot-starter-aop`.)

### 5.1. Đo thời gian mọi service

```java
package com.example.demo;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class ServiceTimingAspect {

    private static final Logger log = LoggerFactory.getLogger(ServiceTimingAspect.class);

    @Around("execution(public * com.example.demo..*Service.*(..))")      // chọn phương thức nào
    public Object time(ProceedingJoinPoint call) throws Throwable {
        long start = System.nanoTime();
        try {
            return call.proceed();                                       // chạy phương thức thật
        } finally {
            long ms = (System.nanoTime() - start) / 1_000_000;
            log.info("{} took {} ms", call.getSignature().toShortString(), ms);
        }
    }
}
```

```java
package com.example.demo;

import org.springframework.stereotype.Service;

@Service
public class ReportService {

    public String monthly() throws InterruptedException {
        Thread.sleep(120);
        return "report";
    }

    public String daily() {
        return "report";
    }
}
```

**Kết quả:**

```text
00:43:11.447  INFO --- [           main] com.example.demo.ServiceTimingAspect : ReportService.monthly() took 129 ms
00:43:11.449  INFO --- [           main] com.example.demo.ServiceTimingAspect : ReportService.daily() took 0 ms
```

`ReportService` **không hề biết** mình đang bị đo. Đó là sức mạnh của AOP, và cũng là lý do phải dùng dè dặt.

**Đọc pointcut:** `execution(public * com.example.demo..*Service.*(..))`

| Phần | Nghĩa |
| :--- | :--- |
| `public *` | Phương thức `public`, trả về kiểu gì cũng được |
| `com.example.demo..` | Trong package này và mọi package con |
| `*Service.*` | Class có tên kết thúc bằng `Service`, phương thức bất kỳ |
| `(..)` | Tham số bất kỳ |

### 5.2. Chọn bằng nhãn: rõ ràng hơn

Chọn theo tên thì người đọc `ReportService` không biết có ai đang đứng nhìn. Cách được ưa chuộng hơn là **tự tạo một nhãn**, muốn áp dụng chỗ nào thì dán chỗ đó:

```java
package com.example.demo;

import java.lang.annotation.*;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Retry {
    int times() default 3;
}
```

```java
package com.example.demo;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class RetryAspect {

    private static final Logger log = LoggerFactory.getLogger(RetryAspect.class);

    @Around("@annotation(retry)")                        // mọi phương thức có dán @Retry
    public Object retry(ProceedingJoinPoint call, Retry retry) throws Throwable {
        for (int attempt = 1; ; attempt++) {
            try {
                return call.proceed();
            } catch (RuntimeException e) {
                log.warn("Attempt {} failed: {}", attempt, e.getMessage());
                if (attempt == retry.times()) {
                    throw e;
                }
            }
        }
    }
}
```

```java
package com.example.demo;

import org.springframework.stereotype.Component;

@Component
public class PaymentClient {

    private int calls = 0;                               // chỉ để minh họa: hai lần đầu hỏng

    @Retry(times = 3)
    public String pay() {
        if (++calls < 3) {
            throw new IllegalStateException("payment server is busy");
        }
        return "paid";
    }
}
```

**Kết quả:**

```text
00:43:14.927  WARN --- [           main] com.example.demo.RetryAspect   : Attempt 1 failed: payment server is busy
00:43:14.929  WARN --- [           main] com.example.demo.RetryAspect   : Attempt 2 failed: payment server is busy
Result: paid
```

Bạn vừa tự làm một nhãn hoạt động y như `@Transactional`: dán lên là có tác dụng. (Spring Framework 7 đã có sẵn `@Retryable` cho việc này, bật bằng `@EnableResilientMethods`. Tự viết là để hiểu.)

> [!WARNING]
> **Chỉ thử lại những việc làm hai lần không sao.** Thử lại một lệnh trừ tiền mà lần đầu thật ra đã thành công, chỉ là phản hồi về chậm, thì khách mất tiền hai lần.

**Năm loại advice:** `@Before` (trước), `@AfterReturning` (sau khi thành công), `@AfterThrowing` (sau khi ném lỗi), `@After` (luôn luôn), `@Around` (bao trọn, mạnh nhất).

---

## 6. Ai chạy trước?

Đặt cả ba vào một ứng dụng, mỗi thứ in một dòng trước và sau, rồi gọi `GET /hello`:

**Kết quả:**

```text
filter: before
  interceptor: before
    HelloController.hello
      aspect: before
        HelloService.hello
      aspect: after
  interceptor: after
filter: after
```

Như những lớp vỏ hành: ai vào **trước** thì ra **sau**.

![Các lớp lồng nhau từ ngoài vào trong: filter, interceptor, controller, aspect, service](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/11-onion.png)

**Chọn cái nào?**

| | Filter | Interceptor | AOP |
| :--- | :--- | :--- | :--- |
| Đứng ở | Ngoài cùng, trước Spring MVC | Ngay trước controller | Quanh bất kỳ bean nào |
| Biết | Địa chỉ, header, body thô | Thêm: phương thức controller nào | Tham số, kết quả của phương thức |
| Chặn được cả 404, file tĩnh | Có | Không phải lúc nào cũng được | Không |
| Dùng cho | Mã yêu cầu, giới hạn lượt gọi, bảo mật | Ghi nhận người dùng nào gọi chức năng nào | Đo thời gian service, thử lại, ghi nhật ký thao tác |

> Phân vân thì chọn **filter** cho mọi thứ liên quan tới HTTP, và **AOP** cho mọi thứ liên quan tới nghiệp vụ. Spring Security chính là một chuỗi filter, còn `@Transactional`, `@Cacheable`, `@PreAuthorize` là AOP.

---

## 7. Khi AOP im lặng không chạy

AOP của Spring hoạt động bằng **proxy**, nên có đúng những cái bẫy của `@Transactional`:

| Tình huống | Vì sao không chạy |
| :--- | :--- |
| Gọi `this.other()` trong cùng class | Không đi qua proxy |
| Phương thức `private` | Proxy không với tới |
| Class hoặc phương thức `final` | Proxy không kế thừa được |
| Object tạo bằng `new` | Không phải bean, không có proxy |
| Quên `@Component` trên aspect | Spring không biết aspect tồn tại |
| Pointcut gõ sai tên package | Không khớp ai, và **không báo lỗi gì** |

Cùng một phương thức `pay` có `@Retry(times = 2)`, gọi từ ngoài và gọi từ trong:

**Kết quả:**

```text
--- shop.pay()
00:43:22.765  WARN --- [           main] com.example.demo.RetryAspect   : Attempt 1 failed: busy
00:43:22.767  WARN --- [           main] com.example.demo.RetryAspect   : Attempt 2 failed: busy
gave up
--- shop.checkout(), which calls pay() inside
gave up
class of shop: Shop$$...
```

Gọi qua `checkout`, không có lần thử lại nào. Dòng cuối cho thấy bean bạn nhận được không phải `Shop` mà là một class **con** do Spring sinh ra lúc chạy.

> [!TIP]
> **Dùng AOP có chừng mực.** Nó làm code chạy những việc mà người đọc không nhìn thấy. Hợp với việc kỹ thuật (log, đo đạc, thử lại). Đừng giấu **luật nghiệp vụ** trong aspect.

---

## 8. Tự viết proxy

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Để hiểu tận gốc, hãy làm việc của Spring bằng Java thuần. Proxy là một object **giả dạng** object thật, đứng chắn phía trước:

```java
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Proxy;

public class MiniAop {

    interface Greeter {
        String greet(String name);
    }

    static class RealGreeter implements Greeter {
        public String greet(String name) {
            System.out.println("    real method runs");
            return "Hello " + name;
        }
    }

    static <T> T withLogging(T target, Class<T> type) {
        Object proxy = Proxy.newProxyInstance(type.getClassLoader(), new Class<?>[]{type},
                (self, method, args) -> {
                    System.out.println("  before " + method.getName());       // việc thêm vào
                    try {
                        return method.invoke(target, args);                   // giống call.proceed()
                    } catch (InvocationTargetException e) {
                        throw e.getCause();
                    } finally {
                        System.out.println("  after " + method.getName());
                    }
                });
        return type.cast(proxy);
    }

    public static void main(String[] args) {
        Greeter greeter = withLogging(new RealGreeter(), Greeter.class);
        System.out.println(greeter.greet("An"));
    }
}
```

**Kết quả:**

```text
  before greet
    real method runs
  after greet
Hello An
```

Có aspect khớp với bean nào thì Spring tạo proxy cho bean đó và cất **proxy** vào kho thay cho bản gốc. Ai nhận qua constructor là nhận proxy mà không hay biết.

Cách trên cần interface (*JDK proxy*). Với class thường, Spring sinh ra một **class con** (*CGLIB*), nên class và phương thức không được `final`. Spring Boot mặc định dùng cách thứ hai.

---

## 9. Đoán kết quả

### 9.1. Trang trắng

```java
protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain) {
    log.info("Request to {}", req.getRequestURI());
}
```

Gọi `GET /api/books` thì client nhận gì?

<details>
<summary><b>Xem đáp án</b></summary>

Mã **200** với nội dung **rỗng**, controller không hề chạy. Thiếu `chain.doFilter(req, res)`. Đây là lỗi kinh điển khi viết filter lần đầu.

</details>

### 9.2. Mất dấu lỗi

```java
catch (Exception e) {
    log.error("Failed: " + e.getMessage());
}
```

Lỗi là `NullPointerException`. Log giúp được gì?

<details>
<summary><b>Xem đáp án</b></summary>

Gần như không gì cả: `Failed: null` hoặc một câu ngắn không có tên file, không có dòng. Viết `log.error("Failed to load book {}", id, e)` để có cả stack trace.

</details>

### 9.3. Quên dọn túi

Filter ở mục 3 mà bỏ dòng `MDC.clear()` thì sao?

<details>
<summary><b>Xem đáp án</b></summary>

Tomcat **dùng lại** luồng cho khách khác. Những dòng log ghi ngoài phạm vi của filter vẫn mang mã của khách **trước**, dẫn bạn đi tìm sai hướng. Đã `put` thì phải dọn trong `finally`.

</details>

---

## 10. Lỗi thường gặp

| # | Lỗi | Nguyên nhân / Cách đúng |
| :---: | :--- | :--- |
| 1 | Filter chạy hai lần cho một yêu cầu | Kế thừa `OncePerRequestFilter`, đừng cài `Filter` trực tiếp |
| 2 | Interceptor không chạy | Chưa đăng ký trong `addInterceptors` |
| 3 | Dùng `@EnableWebMvc` cùng `WebMvcConfigurer` | Nó **tắt** cấu hình sẵn của Spring Boot. Bỏ `@EnableWebMvc` đi |
| 4 | `@Around` làm phương thức trả về `null` | Quên `return call.proceed()` |
| 5 | Aspect nuốt mất exception | Bắt xong phải ném lại, nếu không `@Transactional` không hoàn lại |
| 6 | Ném lỗi trong filter mà `@RestControllerAdvice` không bắt được | Filter nằm **ngoài** Spring MVC. Tự ghi câu trả lời trong filter |
| 7 | Đọc body trong filter xong, controller nhận body rỗng | Body chỉ đọc được một lần. Dùng `ContentCachingRequestWrapper` |
| 8 | Log đầy ổ đĩa | Đang để `DEBUG` trên máy chủ. Đặt `INFO`, giới hạn dung lượng |
| 9 | Ghi cả request body vào log | Lộ mật khẩu, dữ liệu cá nhân |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - Log: dùng SLF4J với `{}`, đúng cấp độ, truyền exception ở cuối, không ghi bí mật.
> - **Mã yêu cầu** trong MDC giúp lần theo một khách giữa hàng nghìn dòng log.
> - **Filter:** ngoài cùng, mọi yêu cầu HTTP. Nhớ `chain.doFilter`.
> - **Interceptor:** biết controller nào sắp chạy. Phải đăng ký.
> - **AOP:** quanh phương thức của bất kỳ bean nào. Ưu tiên chọn bằng nhãn tự viết.
> - AOP chạy bằng **proxy**: gọi nội bộ, `private`, `final`, `new` đều không có tác dụng.
> - Việc kỹ thuật thì đưa vào aspect. Luật nghiệp vụ thì không.

**Trả lời phỏng vấn trong 30 giây:** *"Filter thuộc về servlet, chạy trước DispatcherServlet nên thấy mọi yêu cầu, em dùng để gắn mã yêu cầu và giới hạn lượt gọi. Interceptor thuộc Spring MVC, chạy ngay trước controller và biết phương thức nào sẽ xử lý. AOP thì áp dụng cho phương thức của bất kỳ bean nào, em dùng để đo thời gian hoặc thử lại. AOP của Spring dựa trên proxy: Spring bọc bean gốc bằng một object khác, nên gọi nội bộ trong cùng class sẽ không đi qua proxy và aspect không chạy. @Transactional và @Cacheable cũng dùng cơ chế này."*

**Học sâu hơn chủ đề này:** [AOP chuyên sâu](../core/11-aop-in-depth.md).

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** trước khi viết, trả lời hai câu: việc này cần biết những gì (địa chỉ, controller, hay tham số của phương thức)? Vậy nên đặt ở đâu?

### 12.1. Dễ: Cảnh báo chậm

Sửa `ServiceTimingAspect` để chỉ ghi log khi phương thức chạy **quá 100 ms**, ở cấp `WARN`.

<details>
<summary><b>Gợi ý</b></summary>

Chỉ thêm một câu `if` trong khối `finally`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
} finally {
    long ms = (System.nanoTime() - start) / 1_000_000;
    if (ms > 100) {
        log.warn("SLOW: {} took {} ms", call.getSignature().toShortString(), ms);
    }
}
```

**Kết quả:**

```text
00:43:26.854  WARN --- [           main] com.example.demo.ServiceTimingAspect : SLOW: ReportService.monthly() took 128 ms
```

`daily()` chạy nhanh nên không bị nhắc tới. Log ít mà đáng đọc thì tốt hơn log nhiều.

</details>

### 12.2. Vừa: Nhật ký thao tác

Tạo nhãn `@Audited("xóa sách")`. Phương thức có nhãn này, khi chạy **thành công**, sẽ ghi lại: việc gì, với tham số nào.

<details>
<summary><b>Gợi ý</b></summary>

Dùng `@AfterReturning` thay cho `@Around`, vì chỉ cần lúc thành công. Tham số lấy bằng `call.getArgs()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo;

import java.lang.annotation.*;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Audited {
    String value();
}
```

```java
package com.example.demo;

import java.util.Arrays;
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.AfterReturning;
import org.aspectj.lang.annotation.Aspect;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class AuditAspect {

    private static final Logger log = LoggerFactory.getLogger("com.example.AUDIT");

    @AfterReturning("@annotation(audited)")
    public void record(JoinPoint call, Audited audited) {
        log.info("{} {}", audited.value(), Arrays.toString(call.getArgs()));
    }
}
```

```java
package com.example.demo;

import org.springframework.stereotype.Service;

@Service
public class BookService {

    @Audited("delete book")
    public void delete(int id) {
        if (id > 100) {
            throw new IllegalArgumentException("book not found");
        }
    }
}
```

Gọi `delete(7)` rồi `delete(999)`:

**Kết quả:**

```text
00:43:30.083  INFO --- [           main] com.example.AUDIT              : delete book [7]
```

Lần thứ hai thất bại nên không ghi. Trong dự án thật, lấy thêm tên người dùng từ `SecurityContextHolder` và lưu vào một bảng riêng.

</details>

### 12.3. Khó: Giới hạn đăng nhập sai

Chặn kẻ dò mật khẩu: mỗi địa chỉ IP chỉ được gọi `/api/auth/login` **5 lần mỗi phút**. Quá thì trả **429 Too Many Requests**, không cho vào tới controller.

<details>
<summary><b>Gợi ý</b></summary>

Đây là việc của HTTP, nên dùng filter. Ghi đè `shouldNotFilter` để bỏ qua các địa chỉ khác. Với mỗi IP, lưu số lần gọi trong phút hiện tại vào `ConcurrentHashMap`, và dùng `compute` để cộng an toàn.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

@Component
public class LoginRateLimitFilter extends OncePerRequestFilter {

    private static final int LIMIT = 5;

    record Window(long minute, int count) {}

    private final Map<String, Window> windows = new ConcurrentHashMap<>();

    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) {
        return !request.getRequestURI().equals("/api/auth/login");
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {
        long minute = System.currentTimeMillis() / 60_000;
        Window window = windows.compute(request.getRemoteAddr(), (ip, old) ->
                old == null || old.minute() != minute ? new Window(minute, 1) : new Window(minute, old.count() + 1));

        if (window.count() > LIMIT) {
            response.setStatus(429);
            response.setContentType("application/json");
            response.getWriter().write("{\"detail\":\"Too many attempts, try again in a minute\"}");
            return;                                      // không gọi chain.doFilter: dừng tại đây
        }
        chain.doFilter(request, response);
    }
}
```

```console
$ for i in 1 2 3 4 5 6 7; do curl -s -o /dev/null -w "%{http_code} " -X POST localhost:8080/api/auth/login; done
401 401 401 401 401 429 429
$ curl -s -X POST localhost:8080/api/auth/login
{"detail":"Too many attempts, try again in a minute"}
```

Bản này đủ cho **một** server. Có nhiều server thì phải đếm ở nơi dùng chung như Redis. Đứng sau Nginx thì `getRemoteAddr()` luôn là IP của Nginx, cần bật `server.forward-headers-strategy=native`. `Map` ở đây cũng lớn dần theo số IP, nên dự án thật dùng cache tự xóa mục cũ (bài 12) hoặc thư viện Bucket4j.

</details>

---

## 13. Câu hỏi ôn tập

### Log

<details>
<summary><b>Câu 1:</b> Vì sao nên dùng logger thay cho <code>System.out.println</code>?</summary>

Có cấp độ, thời gian, tên class, bật tắt được theo package và ghi ra file được.

</details>

<details>
<summary><b>Câu 2:</b> Kể năm cấp độ log từ nặng tới nhẹ.</summary>

`ERROR`, `WARN`, `INFO`, `DEBUG`, `TRACE`. `ERROR` là hỏng thật, phải có người xem. `WARN` là lạ nhưng vẫn chạy. `INFO` là mốc bình thường. `DEBUG` và `TRACE` là chi tiết để dò lỗi.

</details>

<details>
<summary><b>Câu 3:</b> Mặc định Spring Boot in từ cấp nào?</summary>

`INFO`. Vì vậy `log.debug` không hiện gì. Muốn thấy thì đặt `logging.level.com.example.demo=debug`.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao viết <code>log.debug("x = {}", x)</code> thay vì cộng chuỗi?</summary>

Chuỗi chỉ được ghép khi dòng đó thật sự được in. Cộng chuỗi thì Java ghép xong rồi mới hỏi có in không, tốn công vô ích ở mỗi lần gọi.

</details>

<details>
<summary><b>Câu 5:</b> Ghi exception vào log thế nào cho đúng?</summary>

Truyền cả exception làm tham số cuối để có stack trace. Ví dụ `log.error("cannot pay order {}", id, e)`. Không cần thêm `{}` cho `e`, thư viện tự hiểu.

</details>

<details>
<summary><b>Câu 6:</b> Những gì không được ghi vào log?</summary>

Mật khẩu, token, số thẻ và dữ liệu cá nhân nhạy cảm. File log thường được nhiều người đọc và giữ rất lâu. Cần nhận diện thì ghi mã số khách, đừng ghi số điện thoại.

</details>

<details>
<summary><b>Câu 7:</b> MDC dùng để làm gì?</summary>

Gắn thông tin như mã yêu cầu vào mọi dòng log của cùng một luồng.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao phải <code>MDC.clear()</code> trong <code>finally</code>?</summary>

Luồng được dùng lại cho yêu cầu khác, không dọn sẽ gắn nhầm mã.

</details>

### Filter và interceptor

<details>
<summary><b>Câu 9:</b> Filter chạy ở đâu?</summary>

Trước `DispatcherServlet`, với mọi yêu cầu HTTP. Vì vậy nó thấy cả những yêu cầu tới địa chỉ không tồn tại.

</details>

<details>
<summary><b>Câu 10:</b> Không gọi <code>chain.doFilter</code> thì sao?</summary>

Yêu cầu dừng lại, controller không chạy. Bạn phải tự ghi câu trả lời, nếu không client nhận mã 200 với nội dung rỗng, rất khó hiểu.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao nên kế thừa <code>OncePerRequestFilter</code>?</summary>

Bảo đảm filter chỉ chạy một lần cho mỗi yêu cầu. Một yêu cầu có thể đi qua dãy filter lần nữa khi bị chuyển tiếp nội bộ, ví dụ sang trang lỗi.

</details>

<details>
<summary><b>Câu 12:</b> Interceptor biết thêm điều gì so với filter?</summary>

Phương thức controller nào sẽ xử lý yêu cầu. Vì vậy nó đọc được nhãn dán trên phương thức đó, ví dụ `@AdminOnly`. Filter thì chỉ thấy địa chỉ và header.

</details>

<details>
<summary><b>Câu 13:</b> <code>preHandle</code> trả về <code>false</code> nghĩa là gì?</summary>

Dừng lại, không vào controller. Bạn phải tự đặt mã trạng thái trước khi trả về `false`, ví dụ `response.setStatus(403)`.

</details>

<details>
<summary><b>Câu 14:</b> Đăng ký interceptor ở đâu?</summary>

Trong `addInterceptors` của một class cài `WebMvcConfigurer`.

</details>

<details>
<summary><b>Câu 15:</b> Lỗi ném trong filter có được <code>@RestControllerAdvice</code> xử lý không?</summary>

Không, vì filter nằm ngoài Spring MVC. Vì vậy trong filter phải tự bắt lỗi và tự ghi câu trả lời. Đây là lý do lỗi 401 của Spring Security có hình dạng khác các lỗi còn lại.

</details>

<details>
<summary><b>Câu 16:</b> Thứ tự chạy của filter, interceptor, controller, aspect quanh service?</summary>

Filter, interceptor, controller, aspect, service, rồi ngược ra.

</details>

### AOP

<details>
<summary><b>Câu 17:</b> AOP giải quyết vấn đề gì?</summary>

Tách những việc lặp lại ở nhiều nơi, như log, đo thời gian, ra khỏi code nghiệp vụ.

</details>

<details>
<summary><b>Câu 18:</b> Aspect, pointcut, advice là gì?</summary>

Aspect là class chứa việc thêm vào, pointcut chọn phương thức nào, advice là việc làm và lúc làm.

</details>

<details>
<summary><b>Câu 19:</b> <code>@Around</code> khác <code>@Before</code> thế nào?</summary>

`@Around` bao trọn phương thức, quyết định có chạy không và sửa được kết quả. `@Before` chỉ chạy trước.

</details>

<details>
<summary><b>Câu 20:</b> <code>call.proceed()</code> làm gì?</summary>

Chạy phương thức thật. Không gọi nó thì phương thức thật không chạy. Quên trả về kết quả của nó thì bên gọi nhận `null`.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao nên chọn bằng nhãn tự viết thay vì theo tên class?</summary>

Người đọc code nhìn thấy ngay phương thức có việc thêm vào. Đổi tên class cũng không làm mất tác dụng, khác với kiểu chọn theo tên.

</details>

<details>
<summary><b>Câu 22:</b> Kể ba nhãn của Spring hoạt động nhờ AOP.</summary>

`@Transactional`, `@Cacheable`, `@PreAuthorize` (hoặc `@Async`).

</details>

<details>
<summary><b>Câu 23:</b> Vì sao gọi <code>this.pay()</code> thì aspect không chạy?</summary>

Lời gọi nội bộ không đi qua proxy. `this` là object thật, còn aspect nằm ở lớp vỏ bên ngoài. Chuyển phương thức đó sang một bean khác là xong.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao class <code>final</code> không dùng được với CGLIB?</summary>

CGLIB tạo class con, mà class `final` không kế thừa được. Phương thức `final` hoặc `private` cũng vậy: class con không ghi đè được nên không chen thêm việc vào được.

</details>

<details>
<summary><b>Câu 25:</b> JDK proxy khác CGLIB thế nào?</summary>

JDK proxy dựa trên interface, CGLIB sinh class con. Spring Boot mặc định dùng CGLIB, nên class không có interface nào vẫn dùng được `@Transactional`.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao không nên đặt luật nghiệp vụ trong aspect?</summary>

Nó bị giấu đi, người đọc service không biết luật đó tồn tại.

</details>

### Chọn công cụ

<details>
<summary><b>Câu 27:</b> Giới hạn số lần gọi theo IP nên đặt ở đâu?</summary>

Filter, vì chỉ cần thông tin HTTP và nên chặn càng sớm càng tốt.

</details>

<details>
<summary><b>Câu 28:</b> Đo thời gian của mọi phương thức service nên dùng gì?</summary>

AOP. Hoặc dùng luôn nhãn `@Timed` của Micrometer để số đo hiện trong Actuator (cần bật `management.observations.annotations.enabled=true`), xem [bài 14](./14-monitoring-and-deployment.md).

</details>

<details>
<summary><b>Câu 29:</b> Tự động thử lại nguy hiểm khi nào?</summary>

Khi việc đó làm hai lần gây hậu quả, như trừ tiền. Yêu cầu đầu có thể đã thành công, chỉ là câu trả lời bị mất trên đường. Chỉ thử lại những việc làm nhiều lần cũng như một lần.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao không nên thêm <code>@EnableWebMvc</code> vào project Spring Boot?</summary>

Nó tắt phần tự cấu hình Spring MVC của Spring Boot. Khi đó mất cách đổi JSON mặc định, file tĩnh và nhiều thứ khác. Chỉ cần cài `WebMvcConfigurer` là đủ để chỉnh thêm.

</details>

---

| [« Bài 10: Đăng nhập và phân quyền](./10-security-and-jwt.md) | [Về đầu trang](#bài-11-việc-lặp-lại-ở-mọi-nơi-filters-interceptors-aop-and-logging) | [Bài 12: Cache, chạy nền và hẹn giờ »](./12-caching-async-and-scheduling.md) |
| :--- | :---: | ---: |
