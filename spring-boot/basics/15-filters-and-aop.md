# Bài 15: Filter, AOP và bí mật của proxy (Filters, AOP and Proxies)

> **Spring Boot · Căn bản · Bài 15/20**
>
> Có những việc không thuộc về chức năng nào mà lại cần ở **mọi** chức năng: ghi log, đo thời gian, mở transaction, kiểm tra quyền. Viết lặp ở từng phương thức thì khổ, quên một chỗ là hỏng. Bài này dạy cách đặt chúng vào một nơi duy nhất, và quan trọng hơn: **mở nắp người đóng thế** đứng sau `@Transactional`, `@Async`, `@Cacheable`. Hiểu proxy là hiểu vì sao Spring có lúc "tự dưng không chạy".

**Sau bài này bạn sẽ nắm được:**

- [x] Tự viết một proxy bằng Java thuần, hiểu nó chặn lời gọi ra sao
- [x] Giải thích được vì sao gọi `this.method()` làm `@Transactional` mất tác dụng
- [x] Viết filter ghi log mọi request, gắn mã theo dõi
- [x] Viết aspect đo thời gian và ghi nhật ký thao tác
- [x] Phân biệt filter, interceptor và AOP, biết chọn cái nào

**Bản đồ bài học:**

```mermaid
mindmap
  root((Chặn giữa đường))
    Proxy
      Người đóng thế
      JDK và CGLIB
      Gọi nội bộ thì mất
    Filter
      Trước mọi thứ
      Mã theo dõi
      MDC
    Interceptor
      Biết controller nào
    AOP
      Aspect
      Advice
      Pointcut
    Chọn cái nào
      Theo việc cần làm
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mục 2 không có Spring, chỉ có Java. Hãy tự gõ lại. Sau đó nhìn `@Transactional` bạn sẽ không còn thấy gì bí ẩn.
> 2. Chạy phòng thí nghiệm ở mục 3.3 trước khi tin lời giải thích.
> 3. Khi dạy, cho một học viên làm "thư ký" đứng trước "giám đốc". Mọi người chỉ nói chuyện với thư ký. Rồi hỏi: giám đốc tự nói với chính mình thì thư ký có biết không?

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 4: Bean](./04-beans.md), [Bài 13: Transaction](./13-orders-and-transactions.md), [Annotation](../../java-core/annotations-and-reflection/01-annotations.md).
>
> **Về kết quả trong bài:** mọi lệnh và mọi kết quả đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, MySQL 8.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, project đang ở đâu](#trước-khi-bắt-đầu)**

1. [Vấn đề: việc lặp lại ở khắp nơi](#1-vấn-đề-việc-lặp-lại-ở-khắp-nơi)
2. [Tự viết người đóng thế](#2-tự-viết-người-đóng-thế)
3. [Proxy thật của Spring](#3-proxy-thật-của-spring)
4. [Thực hành: filter ghi log mọi request](#4-thực-hành-filter-ghi-log-mọi-request)
5. [AOP: viết việc của thư ký](#5-aop-viết-việc-của-thư-ký)
6. [Interceptor, và chọn cái nào?](#6-interceptor-và-chọn-cái-nào)
7. [Nhìn lại và lưu](#7-nhìn-lại-và-lưu)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Công ty của An lớn dần. An có ba người gác ở ba nơi:

- **Bảo vệ cổng tòa nhà.** Ai vào cũng ghi sổ: giờ vào, giờ ra, phát cho một **thẻ có số**. Bảo vệ không biết khách lên phòng nào.
- **Lễ tân từng tầng.** Biết khách định gặp phòng nào, và chỉ lo khách của tầng mình.
- **Thư ký riêng** ngồi trước cửa một người. Mọi lời nhắn tới sếp đều qua thư ký: thư ký mở sổ, chuyển lời, sếp làm xong thì đóng sổ.

Có một điều lạ về thư ký. Khi sếp đang trong phòng mà **tự nhủ** "à, làm luôn việc kia đi", thư ký ngồi ngoài không hề hay biết, nên cũng không mở sổ cho việc đó.

![Ba lớp gác: bảo vệ cổng ghi sổ và phát thẻ, lễ tân tầng, thư ký riêng đứng trước cửa phòng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-15-story.png)

Bảo vệ là **filter**, lễ tân là **interceptor**, thư ký là **proxy** (và AOP là cách viết ra việc của thư ký). Chuyện "sếp tự nhủ" chính là lỗi kinh điển của `@Transactional`.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Cross-cutting concern** | Việc cần ở nhiều nơi mà không thuộc riêng nơi nào | Ghi sổ ra vào |
| **Filter** | Đứng trước ứng dụng, thấy mọi request | Bảo vệ cổng |
| **Interceptor** | Đứng trong Spring MVC, biết controller nào sắp được gọi | Lễ tân tầng |
| **Proxy** | Object đứng thay object thật, chặn lời gọi | Thư ký riêng |
| **Aspect** | Class chứa việc làm thêm | Bản mô tả công việc của thư ký |
| **Advice** | Phương thức trong aspect: làm gì, lúc nào | "Trước khi gặp sếp thì mở sổ" |
| **Pointcut** | Điều kiện chọn phương thức nào bị chặn | "Áp dụng cho các phòng ở tầng 3" |
| **MDC** | Ngăn nhỏ gắn với thread, để log tự in kèm | Số thẻ khách đeo trên ngực |

### Project đang ở đâu?

| | |
| :--- | :--- |
| **Trước bài này** | Khách báo lỗi, lục log không biết dòng nào của ai |
| **Sau bài này** | Mỗi request có mã riêng, việc chậm bị ghi lại, thao tác quản lý có nhật ký |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4 | Hiểu proxy, có log cho mọi request |
| **Lần hai** | 3, 5, 6 | Viết aspect, biết giới hạn của proxy |
| **Khi ôn phỏng vấn** | 3, 7, 8 | Trả lời câu hỏi về self-invocation, thứ tự, AOP |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành).

---

## 1. Vấn đề: việc lặp lại ở khắp nơi

Muốn biết phương thức nào chạy chậm, cách ngây thơ nhất:

```java
public OrderResponse place(PlaceOrderRequest request) {
    long start = System.nanoTime();
    try {
        // ... hai mươi dòng đặt hàng ...
    } finally {
        log.info("place mất {} ms", (System.nanoTime() - start) / 1_000_000);
    }
}
```

Rồi chép y hệt vào ba chục phương thức khác. Việc chính bị chôn giữa việc phụ. Muốn đổi cách ghi log là sửa ba chục chỗ.

Bạn đã dùng một giải pháp cho chuyện này từ bài 13 mà không để ý: `@Transactional`. Không có dòng `START TRANSACTION` nào trong `place`, vậy mà transaction vẫn mở ra và đóng lại. **Có ai đó đứng trước `OrderService`.** Ta sẽ tự làm một người như vậy.

---

## 2. Tự viết người đóng thế

Java có sẵn khả năng tạo ra một object **cài đặt một interface ngay lúc đang chạy**, mọi lời gọi tới nó đều dồn về một phương thức. Dùng nó để làm một `@Transactional` thu nhỏ, chưa tới bốn mươi dòng:

```java
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Proxy;

public class Main {

    @Retention(RetentionPolicy.RUNTIME)
    @interface MiniTransactional { }

    interface Shop {
        void place(String item);
        void placeAll(String... items);
        void hello();
    }

    static class RealShop implements Shop {                     // code nghiệp vụ, không biết gì về transaction
        @MiniTransactional
        public void place(String item) {
            if (item.equals("tai nghe")) throw new RuntimeException("hết hàng");
            System.out.println("    đặt " + item);
        }
        public void placeAll(String... items) {
            for (String item : items) place(item);              // thật ra là this.place(item)
        }
        public void hello() { System.out.println("    xin chào"); }
    }

    static Shop wrap(Shop real) {                               // tạo thư ký đứng trước real
        return (Shop) Proxy.newProxyInstance(Main.class.getClassLoader(), new Class<?>[]{Shop.class},
                (proxy, method, args) -> {                      // MỌI lời gọi đều vào đây
                    boolean tx = real.getClass().getMethod(method.getName(), method.getParameterTypes())
                            .isAnnotationPresent(MiniTransactional.class);
                    if (tx) System.out.println("  BEGIN");
                    try {
                        Object result = method.invoke(real, args);      // chuyển lời cho object thật
                        if (tx) System.out.println("  COMMIT");
                        return result;
                    } catch (InvocationTargetException e) {
                        if (tx) System.out.println("  ROLLBACK vì " + e.getCause().getMessage());
                        throw e.getCause();
                    }
                });
    }

    public static void main(String[] args) {
        Shop shop = wrap(new RealShop());                       // người dùng chỉ cầm proxy
        System.out.println("class thật sự: " + shop.getClass().getSimpleName());
        System.out.println("place(bàn phím)");   shop.place("bàn phím");
        System.out.println("place(tai nghe)");
        try { shop.place("tai nghe"); } catch (RuntimeException e) { System.out.println("khách thấy: " + e.getMessage()); }
        System.out.println("hello()");           shop.hello();
        System.out.println("placeAll(...)");     shop.placeAll("chuột", "màn hình");
    }
}
```

**Kết quả:**

```text
class thật sự: $Proxy0
place(bàn phím)
  BEGIN
    đặt bàn phím
  COMMIT
place(tai nghe)
  BEGIN
  ROLLBACK vì hết hàng
khách thấy: hết hàng
hello()
    xin chào
placeAll(...)
    đặt chuột
    đặt màn hình
```

Đọc kỹ bốn đoạn:

1. `place(bàn phím)`: có `BEGIN`, có `COMMIT`, dù `RealShop` không viết chữ nào về chúng.
2. `place(tai nghe)`: exception đi ngang qua proxy, proxy thấy và `ROLLBACK`, rồi ném tiếp.
3. `hello()`: không có nhãn nên proxy chỉ chuyển lời.
4. `placeAll(...)`: **không có `BEGIN` nào cả**, dù bên trong gọi `place` có nhãn. Đây là chỗ cần hiểu.

Khi `main` gọi `shop.placeAll`, lời gọi qua proxy rồi vào object thật. Từ đó trở đi, `place(item)` là `this.place(item)`, mà `this` là **object thật**, không phải proxy. Sếp đang tự nhủ, thư ký không nghe thấy.

![Lời gọi từ ngoài đi qua proxy rồi vào object thật, còn lời gọi this từ bên trong thì vòng lại chính nó, không qua proxy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-15-proxy.png)

> Đào sâu: [Dynamic proxy](../../java-core/annotations-and-reflection/03-dynamic-proxy.md), [Mẫu Proxy](../../design-patterns/structural/04-proxy.md).

---

## 3. Proxy thật của Spring

### 3.1. Ai tạo, lúc nào?

Nhớ lại đời sống của bean ở bài 4. Có một loại bean đặc biệt tên `BeanPostProcessor`, được xem từng bean **sau khi** nó khởi tạo xong và có quyền **trả về một object khác** để bỏ vào hộp:

```mermaid
flowchart LR
    A["new OrderService(...)"] --> B["@PostConstruct"]
    B --> C{"Class này có nhãn<br/>cần chặn không?"}
    C -- Không --> D["Bỏ chính nó vào hộp"]
    C -- Có --> E["Tạo proxy bọc quanh,<br/>bỏ PROXY vào hộp"]
    E --> F["Ai xin OrderService<br/>đều nhận proxy"]
```

Nhìn hình là trả lời được câu hỏi để dành từ bài 4: **vì sao `@Transactional` không có tác dụng trong `@PostConstruct`?** Vì lúc đó proxy còn chưa ra đời.

### 3.2. Hai loại proxy

| | JDK proxy | CGLIB |
| :--- | :--- | :--- |
| Cách làm | Cài đặt cùng interface | Tạo một **class con** của class thật |
| Cần gì | Phải có interface | Class và phương thức không được `final` |
| Spring dùng cho | Repository của Spring Data (vốn là interface) | Bean của bạn, mặc định trong Spring Boot |

Vì CGLIB là class con, nó ghi đè được phương thức `public`. Phương thức `private` và `final` thì không ai ghi đè được, nên **nhãn đặt trên chúng bị bỏ qua**, không một lời cảnh báo.

`@Configuration` cũng dùng CGLIB: class con ghi đè từng phương thức `@Bean`, nhìn vào hộp trước rồi mới gọi bản thật. Đó là "bản đặc biệt" mà bài 4 nhắc tới.

### 3.3. Nhìn tận mắt

**Tạo file** `src/main/java/com/example/shop/lab/ProxyLab.java`:

```java
package com.example.shop.lab;

import jakarta.annotation.PostConstruct;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.transaction.support.TransactionSynchronizationManager;

@Service
public class ProxyLab {

    private static final Logger log = LoggerFactory.getLogger("LAB");

    @PostConstruct
    void init() {
        log.info("this là: {}", getClass().getSimpleName());
        log.info("gọi trong @PostConstruct:");
        inTransaction();
    }

    @Transactional
    public void inTransaction() {
        log.info("    có transaction không? {}", TransactionSynchronizationManager.isActualTransactionActive());
    }

    public void callsItself() {
        inTransaction();                        // this.inTransaction()
    }
}
```

**Tạo file** `src/main/java/com/example/shop/lab/ProxyLabRunner.java`:

```java
package com.example.shop.lab;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.stereotype.Component;

@Component
public class ProxyLabRunner implements ApplicationRunner {

    private static final Logger log = LoggerFactory.getLogger("LAB");
    private final ProxyLab lab;

    public ProxyLabRunner(ProxyLab lab) {
        this.lab = lab;
    }

    @Override
    public void run(ApplicationArguments args) {
        log.info("thứ được tiêm vào là: {}", lab.getClass().getSimpleName());
        log.info("gọi từ bên ngoài:");
        lab.inTransaction();
        log.info("gọi qua chính nó:");
        lab.callsItself();
    }
}
```

```text
INFO  LAB : this là: ProxyLab
INFO  LAB : gọi trong @PostConstruct:
INFO  LAB :     có transaction không? false
INFO  LAB : thứ được tiêm vào là: ProxyLab$$SpringCGLIB$$0
INFO  LAB : gọi từ bên ngoài:
INFO  LAB :     có transaction không? true
INFO  LAB : gọi qua chính nó:
INFO  LAB :     có transaction không? false
```

Tên class có `$$SpringCGLIB$$`: đó là thư ký. Chỉ lời gọi **từ bên ngoài** mới có transaction.

### 3.4. Chữa lỗi gọi nội bộ

| Cách | Đánh giá |
| :--- | :--- |
| Tách phương thức có nhãn sang **một bean khác** | Tốt nhất, và thường làm thiết kế rõ hơn |
| Đặt nhãn lên phương thức **bên ngoài** | Đơn giản, nếu cả hai vốn thuộc cùng một việc |
| Dùng `TransactionTemplate` | Rõ ràng, không cần proxy, hợp với đoạn nhỏ |
| Tự tiêm chính mình vào mình | Chạy được nhưng khó hiểu, nên tránh |

---

## 4. Thực hành: filter ghi log mọi request

### 4.1. Vị trí của filter

Trước khi request tới `DispatcherServlet`, nó đi qua một chuỗi filter. Mỗi filter làm việc của mình rồi **gọi người kế tiếp**. Khi câu trả lời đi ra, nó đi ngược lại qua đúng những filter đó:

```mermaid
flowchart LR
    K["Khách"] --> F1["RequestLogFilter"] --> F2["Các filter khác<br/>(bảo mật ở bài 16)"] --> D["DispatcherServlet"] --> I["Interceptor"] --> C["Controller"] --> P["Proxy"] --> S["Service"]
```

### 4.2. Bước 1: viết filter

Yêu cầu: mỗi request được phát một mã, ghi lại phương thức, địa chỉ, mã trạng thái, thời gian. Tạo package `web`:

**Tạo file** `src/main/java/com/example/shop/web/RequestLogFilter.java`:

```java
package com.example.shop.web;

import java.io.IOException;
import java.util.UUID;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.slf4j.MDC;
import org.springframework.core.Ordered;
import org.springframework.core.annotation.Order;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

@Component                                                      // (1) là bean Filter thì tự được gắn vào chuỗi
@Order(Ordered.HIGHEST_PRECEDENCE)                              // (2) đứng đầu tiên
public class RequestLogFilter extends OncePerRequestFilter {    // (3)

    public static final String REQUEST_ID = "requestId";

    private static final Logger log = LoggerFactory.getLogger(RequestLogFilter.class);

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {
        String id = UUID.randomUUID().toString().substring(0, 8);
        MDC.put(REQUEST_ID, id);                                // (4) mọi dòng log từ đây đều mang mã này
        response.setHeader("X-Request-Id", id);                 // cho khách biết mã của mình
        long start = System.nanoTime();
        try {
            chain.doFilter(request, response);                  // (5) đi tiếp
        } finally {
            log.info("{} {} -> {} ({} ms)", request.getMethod(), request.getRequestURI(),
                    response.getStatus(), (System.nanoTime() - start) / 1_000_000);
            MDC.remove(REQUEST_ID);                             // (6) trả lại thread sạch sẽ
        }
    }

    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) {
        return !request.getRequestURI().startsWith("/api/");    // ảnh, CSS, JS: khỏi ghi
    }
}
```

| Số | Giải thích |
| :---: | :--- |
| 2 | Đứng đầu để ghi được cả những request bị filter bảo mật từ chối |
| 3 | Lớp cha của Spring, bảo đảm mỗi request chỉ chạy một lần dù có bị chuyển tiếp nội bộ |
| 4 | **MDC** là một ngăn nhỏ gắn với thread hiện tại. Thư viện log đọc ngăn đó mỗi khi in |
| 5 | Quên dòng này thì request **dừng ở đây**, khách nhận trang trống. Cố tình không gọi chính là cách filter chặn khách |
| 6 | Thread của Tomcat được **dùng lại** cho khách khác. Quên xóa thì khách sau mang mã của khách trước. Vì vậy phải nằm trong `finally` |

### 4.3. Bước 2: in mã vào từng dòng log

Trong `application.yml`, thêm lên đầu file:

```yaml
logging:
  pattern:
    correlation: "[%X{requestId:---------}] "     # lấy mã từ MDC, không có thì in tám dấu gạch
```

### 4.4. Bước 3: dùng luôn mã đó làm mã sự cố

Ở bài 12, `ApiExceptionHandler` tự bịa ra một mã. Giờ đã có mã tốt hơn, gắn với **mọi** dòng log của request đó:

Trong `ApiExceptionHandler.java`, thay:

```java
        String code = UUID.randomUUID().toString().substring(0, 8);
        log.error("Lỗi ngoài dự kiến, mã {}", code, ex);                    // chi tiết: chỉ vào sổ của mình
```

thành:

```java
        String code = MDC.get(RequestLogFilter.REQUEST_ID);                 // mã của request này
        log.error("Lỗi ngoài dự kiến", ex);                                 // chi tiết: chỉ vào sổ của mình
```

Cần import thêm: `com.example.shop.web.RequestLogFilter`, `org.slf4j.MDC`.

Xóa dòng `import java.util.UUID;` vì không còn dùng.

### 4.5. Bước 4: thử

```http
POST http://localhost:8080/api/orders
Content-Type: application/json

{
  "items": [ { "productId": 1, "quantity": 2 }, { "productId": 4, "quantity": 99 } ],
  "shippingMethod": "standard",
  "customerName": "Lan", "phone": "0977777777", "address": "Quận 4"
}
```

**Trả về `409 Conflict`:**

```http
HTTP/1.1 409 Conflict
X-Request-Id: bcfccf15

{"detail": "Màn hình 24 inch chỉ còn 5 cái", "status": 409, "title": "Không thực hiện được lúc này"}
```

```text
DEBUG [bcfccf15] org.hibernate.SQL : select p1_0.id,p1_0.active,p1_0.category_id,p1_0.name,p1_0.price,p1_0.stock from products p1_0 where p1_0.id in (?,?) order by p1_0.i...
INFO  [bcfccf15] com.example.shop.web.RequestLogFilter : POST /api/orders -> 409 (172 ms)
```

Dòng nào cũng mang mã của request. Có một trăm khách cùng lúc, log của họ trộn vào nhau, chỉ cần tìm theo mã là ra trọn câu chuyện của **một** người:

```bash
grep 7f3a91bc logs/shop.log
```

---

## 5. AOP: viết việc của thư ký

### 5.1. Từ vựng

Ở mục 2 ta tự viết proxy. **AOP** (Aspect Oriented Programming) là cách viết ngắn gọn hơn nhiều: bạn chỉ nói **làm gì** và **ở đâu**, còn proxy thì Spring tự tạo.

| Từ | Nghĩa | Trong ví dụ sắp viết |
| :--- | :--- | :--- |
| **Aspect** | Class chứa việc làm thêm | `SlowCallAspect` |
| **Join point** | Một lời gọi phương thức có thể bị chặn | Lần gọi `OrderService.place(...)` |
| **Pointcut** | Biểu thức chọn những lời gọi nào | "mọi phương thức của class có `@Service`" |
| **Advice** | Việc cần làm, và lúc nào | Đo giờ, bao quanh lời gọi |

Năm loại advice:

| Nhãn | Chạy khi |
| :--- | :--- |
| `@Before` | Trước phương thức |
| `@AfterReturning` | Sau khi trả về bình thường |
| `@AfterThrowing` | Sau khi ném exception |
| `@After` | Sau cùng, dù thế nào (như `finally`) |
| `@Around` | Bao quanh, tự quyết định có gọi phương thức thật hay không. Mạnh nhất |

### 5.2. Thực hành: ai chạy chậm?

**Bước 1.** Thêm starter:

Trong `pom.xml`, thêm vào cuối nhóm `dependencies`:

```xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-aspectj</artifactId>
        </dependency>
```

**Bước 2.** Ngưỡng "chậm" để trong cấu hình. Thêm một thành phần vào `ShopProperties`:

Trong `ShopProperties.java`, thay:

```java
public record ShopProperties(@NotBlank String name, String slogan, @Valid @DefaultValue Shipping shipping) {
```

thành:

```java
public record ShopProperties(@NotBlank String name, String slogan, @Valid @DefaultValue Shipping shipping,
                             @DefaultValue("200ms") Duration slowCall) {        // shop.slow-call: 200ms, 1s, 2m...
```

Cần import thêm: `java.time.Duration`.

**Bước 3.** Aspect:

**Tạo file** `src/main/java/com/example/shop/common/SlowCallAspect.java`:

```java
package com.example.shop.common;

import java.time.Duration;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

@Aspect                                                             // đây là một aspect
@Component                                                          // và cũng là một bean
public class SlowCallAspect {

    private static final Logger log = LoggerFactory.getLogger(SlowCallAspect.class);

    private final Duration limit;

    public SlowCallAspect(ShopProperties properties) {
        this.limit = properties.slowCall();
    }

    @Around("within(com.example.shop..*) && @within(org.springframework.stereotype.Service)")   // pointcut
    public Object measure(ProceedingJoinPoint call) throws Throwable {                          // advice
        long start = System.nanoTime();
        try {
            return call.proceed();                                  // gọi phương thức thật
        } finally {
            Duration took = Duration.ofNanos(System.nanoTime() - start);
            if (took.compareTo(limit) >= 0) {
                log.warn("CHẬM: {} mất {} ms", call.getSignature().toShortString(), took.toMillis());
            }
        }
    }
}
```

Đọc pointcut thành lời: *trong package `com.example.shop` và mọi package con, **và** nằm trong class có nhãn `@Service`*. So với đoạn code ở mục 2, `call.proceed()` chính là `method.invoke(real, args)`.

**Bước 4.** Thử với ngưỡng thật nhỏ để thấy nó chạy:

```text
WARN  [9a2d7765] com.example.shop.common.SlowCallAspect : CHẬM: ProductService.search(..) mất 73 ms
INFO  [9a2d7765] com.example.shop.web.RequestLogFilter : GET /api/products -> 200 (214 ms)
```

Không class service nào phải sửa. Bài 14 vừa thêm `ReportService`, nó cũng tự động được đo.

### 5.3. Thực hành: nhật ký thao tác

An muốn biết ai đã đổi giá, ai đã ngừng bán món nào. Lần này không chọn theo package mà chọn theo **nhãn do ta đặt ra**: phương thức nào quan trọng thì gắn vào.

**Tạo file** `src/main/java/com/example/shop/common/Audited.java`:

```java
package com.example.shop.common;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

/** Phương thức có nhãn này, chạy xong sẽ được ghi vào nhật ký. */
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Audited {

    String value();                                             // tên việc, ví dụ "Sửa sản phẩm"
}
```

**Tạo file** `src/main/java/com/example/shop/common/AuditAspect.java`:

```java
package com.example.shop.common;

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

    private static final Logger log = LoggerFactory.getLogger("AUDIT");

    @AfterReturning("@annotation(audited)")                     // chỉ ghi khi đã làm xong thật
    public void record(JoinPoint call, Audited audited) {       // nhãn được đưa thẳng vào tham số
        log.info("{}: {}", audited.value(), Arrays.toString(call.getArgs()));
    }
}
```

Gắn nhãn cho bốn việc của quản lý:

Trong `ProductService.java`, thay:

```java
    @Transactional                                              // (2) phương thức này có ghi
    public ProductResponse create(ProductRequest request) {
```

thành:

```java
    @Audited("Thêm sản phẩm")
    @Transactional
    public ProductResponse create(ProductRequest request) {
```

Cần import thêm: `com.example.shop.common.Audited`.

Trong `ProductService.java`, thay:

```java
    @Transactional
    public ProductResponse update(long id, ProductRequest request) {
```

thành:

```java
    @Audited("Sửa sản phẩm")
    @Transactional
    public ProductResponse update(long id, ProductRequest request) {
```

Trong `ProductService.java`, thay:

```java
    @Transactional
    public void delete(long id) {
```

thành:

```java
    @Audited("Ngừng bán sản phẩm")
    @Transactional
    public void delete(long id) {
```

Trong `OrderService.java`, thay:

```java
    @Transactional
    public OrderResponse changeStatus(long id, OrderStatus next) {
```

thành:

```java
    @Audited("Đổi trạng thái đơn")
    @Transactional
    public OrderResponse changeStatus(long id, OrderStatus next) {
```

Cần import thêm: `com.example.shop.common.Audited`.

Sửa giá bàn phím (thành công), rồi thử giao một đơn đã hủy (thất bại):

```text
INFO  [044499da] AUDIT : Sửa sản phẩm: [1, ProductRequest[name=Bàn phím cơ, price=920000, stock=12, categoryId=1]]
INFO  [044499da] com.example.shop.web.RequestLogFilter : PUT /api/products/1 -> 200 (213 ms)
INFO  [a372ddd0] com.example.shop.web.RequestLogFilter : PATCH /api/orders/2/status -> 409 (45 ms)
```

Chỉ việc thành công được ghi. Việc thứ hai ném exception nên `@AfterReturning` không chạy. Bài 16 sẽ thêm vào đây **ai** đã làm.

---

## 6. Interceptor, và chọn cái nào?

### 6.1. Interceptor

Nằm giữa filter và controller, thuộc về Spring MVC. Nó biết **phương thức controller nào** sắp được gọi:

```java
@Component
public class HandlerNameInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        if (handler instanceof HandlerMethod method) {
            log.debug("Sắp gọi {}", method.getShortLogMessage());
        }
        return true;                                            // false: dừng lại, không gọi controller
    }
}
```

Và phải khai báo nó áp dụng cho đường dẫn nào, trong một class `@Configuration` cài đặt `WebMvcConfigurer`:

```java
@Override
public void addInterceptors(InterceptorRegistry registry) {
    registry.addInterceptor(interceptor).addPathPatterns("/api/admin/**");
}
```

Project của ta chưa cần tới nó. Biết để chọn cho đúng.

### 6.2. Bảng chọn

| | Filter | Interceptor | AOP |
| :--- | :--- | :--- | :--- |
| Thuộc về | Servlet, có trước cả Spring MVC | Spring MVC | Spring container |
| Thấy gì | Request, response thô | Thêm phương thức controller | Tham số, kết quả của **bất kỳ bean nào** |
| Chặn được | Mọi request, cả file tĩnh | Request tới controller | Lời gọi phương thức qua proxy |
| Hợp với | Mã theo dõi, bảo mật, CORS, nén | Việc riêng của web theo nhóm đường dẫn | Transaction, đo giờ, nhật ký, thử lại |
| Exception ném ra | **Không** tới `@RestControllerAdvice` | Tới được | Tới được, nếu gọi từ controller |

Quy tắc: việc thuộc về **HTTP** thì filter, việc thuộc về **nghiệp vụ** thì AOP.

### 6.3. Đừng lạm dụng

AOP làm những việc **không nhìn thấy** trong code. Một chút thì gọn, nhiều quá thì đồng đội đọc `place()` mà không hiểu nổi vì sao có thêm ba câu SQL. Quy ước nên theo: aspect chỉ làm việc phụ (log, đo, thử lại). **Luật bán hàng thì viết thẳng ra trong service.**

> Đào sâu: [AOP chuyên sâu](../core/11-aop-in-depth.md).

---

## 7. Nhìn lại và lưu

Một phương thức có hai nhãn, `@Audited` và `@Transactional`, lại thêm `SlowCallAspect`. Ba việc phụ xếp thành **nhiều lớp vỏ hành** quanh phương thức thật, đi vào từ ngoài vô trong, đi ra từ trong ra ngoài. Muốn định thứ tự thì gắn `@Order` lên aspect, số nhỏ nằm ngoài.

```text
src/main/java/com/example/shop/common/
├── ApiExceptionHandler.java  # sửa
├── AuditAspect.java          # mới, nhật ký thao tác
├── Audited.java              # mới, nhãn tự đặt
├── ConflictException.java
├── InvalidRequestException.java
├── NotFoundException.java
├── PageResponse.java
├── SampleData.java
├── ShopProperties.java       # sửa
├── SlowCallAspect.java       # mới, đo thời gian
├── StartupReport.java
└── TimeConfig.java
```

```text
src/main/java/com/example/shop/web/
└── RequestLogFilter.java  # mới
```

```bash
git add .
git commit -m "Bài 15: mã theo dõi request, đo thời gian, nhật ký thao tác"
```

---

## 8. Đoán kết quả

### 8.1. Phương thức `private`

```java
@Transactional
private void saveAll() { ... }
```

Gọi `saveAll()` từ một phương thức `public` không có nhãn, trong cùng class. Có transaction không?

<details>
<summary><b>Xem đáp án</b></summary>

**Không**, và sai tới hai lần: phương thức `private` thì proxy không ghi đè được, và lời gọi lại là gọi nội bộ. Không có lỗi, không có cảnh báo lúc chạy, IntelliJ có gạch chân nhắc nhẹ.

</details>

### 8.2. Tự `new`

```java
OrderService service = new OrderService(orders, products, shipping, clock);
service.place(request);
```

`@Transactional` trên `place` có tác dụng không? `SlowCallAspect` có đo không?

<details>
<summary><b>Xem đáp án</b></summary>

Không cái nào chạy. Bạn cầm trên tay **object thật**, chưa hề đi qua hộp của Spring nên không có ai bọc proxy cho nó. Đây cũng là lý do unit test ở bài 19 rất nhanh: tạo bằng `new` thì chỉ có đúng code của bạn.

</details>

### 8.3. Quên `proceed()`

```java
@Around("within(com.example.shop..*) && @within(org.springframework.stereotype.Service)")
public Object measure(ProceedingJoinPoint call) {
    log.info("gọi {}", call.getSignature().toShortString());
    return null;
}
```

Chuyện gì xảy ra với cửa hàng?

<details>
<summary><b>Xem đáp án</b></summary>

**Mọi service đều ngừng làm việc** và trả về `null`. `@Around` nắm toàn quyền: không gọi `proceed()` thì phương thức thật không bao giờ chạy. Đặt hàng thì không có đơn, mà cũng không có lỗi nào, chỉ có những `NullPointerException` khó hiểu ở nơi khác. Nếu chỉ cần ghi log trước khi gọi thì dùng `@Before`, không thể quên được.

</details>

---

## 9. Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `@Transactional`, `@Async`, `@Cacheable` không có tác dụng | Gọi nội bộ, phương thức `private`, hoặc object tạo bằng `new` | Mục 3.4 |
| `Cannot subclass final class` | Bean là class `final` hoặc `record` mà lại cần proxy | Bỏ `final` |
| Aspect không chạy | Thiếu `@Component`, thiếu starter, hoặc pointcut sai package | Thử pointcut rộng trước rồi thu hẹp dần |
| Trang trắng, không lỗi | Filter quên gọi `chain.doFilter` | Mục 4.2 |
| Log của khách này mang mã của khách khác | Quên `MDC.remove` trong `finally` | Mục 4.2 |
| Mã theo dõi biến mất trong việc chạy nền | MDC gắn với thread, việc nền chạy ở thread khác | Bài 17 |
| Exception trong filter trả khuôn lỗi khác | Filter nằm ngoài `@RestControllerAdvice` | Tự viết response trong filter |
| Debug thấy class lạ `$$SpringCGLIB$$` | Đó là proxy, bình thường | Bấm *Step Into* thêm vài lần để vào object thật |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **Proxy** là object đứng thay object thật, chặn lời gọi để làm thêm việc. `@Transactional`, `@Async`, `@Cacheable`, AOP đều dựa vào nó.
> - Spring tạo proxy **sau khi** bean khởi tạo xong, rồi bỏ proxy vào hộp.
> - Lời gọi `this.x()` **không đi qua proxy**. Phương thức `private`, `final` cũng vậy.
> - **Filter** thấy mọi request, đứng ngoài Spring MVC. Luôn gọi `chain.doFilter`, luôn dọn dẹp trong `finally`.
> - Gắn **mã theo dõi** vào MDC để mọi dòng log của một request tìm được bằng một lệnh.
> - **Aspect** gồm advice (làm gì, lúc nào) và pointcut (ở đâu). `@Around` phải gọi `proceed()`.
> - Việc của HTTP dùng filter, việc phụ của nghiệp vụ dùng AOP, luật chính viết thẳng trong service.

**Trả lời phỏng vấn trong 30 giây:** *"Spring AOP hoạt động bằng proxy lúc runtime: sau khi bean khởi tạo xong, một BeanPostProcessor bọc nó bằng JDK proxy hoặc CGLIB, và mọi nơi khác được tiêm proxy đó. Vì vậy @Transactional chỉ có tác dụng khi lời gọi đi qua proxy. Gọi nội bộ qua this, phương thức private hay final đều bị bỏ qua. Cách khắc phục là tách sang bean khác hoặc dùng TransactionTemplate. Filter thuộc Servlet container, chạy trước DispatcherServlet, hợp với bảo mật và correlation id. Interceptor thuộc Spring MVC, biết handler. AOP áp dụng cho mọi bean, hợp với logging, transaction, retry."*

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước rồi mới mở gợi ý. Cách của bạn khác lời giải mà chạy đúng thì vẫn đúng.

### 11.1. Dễ: Ai gọi?

Thêm địa chỉ IP của khách vào dòng log của `RequestLogFilter`.

<details>
<summary><b>Gợi ý</b></summary>

`request.getRemoteAddr()`. Khi ứng dụng đứng sau một máy trung gian như Nginx thì địa chỉ này là của ai?

</details>

<details>
<summary><b>Lời giải</b></summary>

Trong `RequestLogFilter.java`, thay:

```java
            log.info("{} {} -> {} ({} ms)", request.getMethod(), request.getRequestURI(),
                    response.getStatus(), (System.nanoTime() - start) / 1_000_000);
```

thành:

```java
            log.info("{} {} {} -> {} ({} ms)", request.getRemoteAddr(), request.getMethod(),
                    request.getRequestURI(), response.getStatus(), (System.nanoTime() - start) / 1_000_000);
```

```text
INFO  [9f3a734b] com.example.shop.web.RequestLogFilter : 127.0.0.1 GET /api/categories -> 200 (97 ms)
```

Đứng sau Nginx thì đó là địa chỉ của **Nginx**. Địa chỉ thật nằm trong header `X-Forwarded-For`, và Spring Boot đọc giúp nếu đặt `server.forward-headers-strategy: framework`. Chỉ bật khi chắc chắn có máy trung gian do mình quản lý, vì header đó ai cũng tự ghi được.

</details>

### 11.2. Vừa: Đóng cửa kiểm kho

Khi `shop.closed: true`, mọi `POST` tới `/api/orders` nhận mã **503** với lời nhắn tử tế, còn xem hàng thì vẫn được. Làm bằng filter.

<details>
<summary><b>Gợi ý</b></summary>

`shouldNotFilter` để chỉ quan tâm `POST /api/orders`. Trong filter, `@RestControllerAdvice` không giúp được, phải tự ghi response: đặt mã, `Content-Type`, rồi `response.getWriter().write(...)`. Đọc cấu hình bằng `@Value("${shop.closed:false}")`.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/web/ClosedFilter.java`:

```java
package com.example.shop.web;

import java.io.IOException;

import jakarta.servlet.FilterChain;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ProblemDetail;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;
import tools.jackson.databind.json.JsonMapper;

@Component
public class ClosedFilter extends OncePerRequestFilter {

    private final boolean closed;
    private final JsonMapper json;

    public ClosedFilter(@Value("${shop.closed:false}") boolean closed, JsonMapper json) {
        this.closed = closed;
        this.json = json;
    }

    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) {
        return !closed || !request.getMethod().equals("POST") || !request.getRequestURI().equals("/api/orders");
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
            throws IOException {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.SERVICE_UNAVAILABLE,
                "Cửa hàng đang kiểm kho, mời bạn quay lại sau");
        problem.setTitle("Tạm ngừng nhận đơn");
        response.setStatus(503);
        response.setContentType(MediaType.APPLICATION_PROBLEM_JSON_VALUE);
        response.setCharacterEncoding("UTF-8");                 // thiếu dòng này thì tiếng Việt vỡ
        response.getWriter().write(json.writeValueAsString(problem));
        // cố tình KHÔNG gọi chain.doFilter: dừng ở đây
    }
}
```

```http
POST http://localhost:8080/api/orders
Content-Type: application/json

{ "items": [ { "productId": 1, "quantity": 1 } ] }
```

**Trả về `503 Service Unavailable`:**

```json
{"detail": "Cửa hàng đang kiểm kho, mời bạn quay lại sau", "status": 503, "title": "Tạm ngừng nhận đơn"}
```

Controller không được gọi, nên giỏ hàng thiếu đủ thứ như trên cũng không bị báo 400.

</details>

### 11.3. Khó: Tự động thử lại

Đôi khi database báo deadlock (`CannotAcquireLockException`), làm lại lần nữa là được. Viết nhãn `@RetryOnLock`: phương thức có nhãn này được thử lại tối đa ba lần khi gặp lỗi đó.

<details>
<summary><b>Gợi ý</b></summary>

`@Around("@annotation(...)")` với một vòng lặp quanh `call.proceed()`. Câu hỏi quan trọng: việc thử lại phải nằm **ngoài** hay **trong** transaction? Dùng `@Order` để quyết định.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/common/RetryOnLock.java`:

```java
package com.example.shop.common;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface RetryOnLock {
}
```

**Tạo file** `src/main/java/com/example/shop/common/RetryAspect.java`:

```java
package com.example.shop.common;

import org.aspectj.lang.ProceedingJoinPoint;
import org.aspectj.lang.annotation.Around;
import org.aspectj.lang.annotation.Aspect;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.core.Ordered;
import org.springframework.core.annotation.Order;
import org.springframework.dao.CannotAcquireLockException;
import org.springframework.stereotype.Component;

@Aspect
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)                              // lớp vỏ ngoài cùng, bọc cả transaction
public class RetryAspect {

    private static final Logger log = LoggerFactory.getLogger(RetryAspect.class);
    private static final int MAX = 3;

    @Around("@annotation(com.example.shop.common.RetryOnLock)")
    public Object retry(ProceedingJoinPoint call) throws Throwable {
        for (int attempt = 1; ; attempt++) {
            try {
                return call.proceed();                          // mỗi lần là một transaction MỚI
            } catch (CannotAcquireLockException e) {
                if (attempt == MAX) {
                    throw e;
                }
                log.warn("Đụng khóa, thử lại lần {}", attempt + 1);
                Thread.sleep(50L * attempt);                    // nghỉ một chút cho bên kia xong
            }
        }
    }
}
```

Thử bằng một phương thức cố tình thất bại hai lần đầu:

**Tạo file** `src/main/java/com/example/shop/lab/RetryLab.java`:

```java
package com.example.shop.lab;

import com.example.shop.common.RetryOnLock;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.dao.CannotAcquireLockException;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;

@Component
public class RetryLab {

    private static final Logger log = LoggerFactory.getLogger("LAB");
    private int calls;

    @RetryOnLock
    @Transactional
    public String work() {
        calls++;
        log.info("lần gọi thứ {}", calls);
        if (calls < 3) {
            throw new CannotAcquireLockException("deadlock giả");
        }
        return "xong";
    }
}
```

```text
INFO  LAB : lần gọi thứ 1
WARN  com.example.shop.common.RetryAspect : Đụng khóa, thử lại lần 2
INFO  LAB : lần gọi thứ 2
WARN  com.example.shop.common.RetryAspect : Đụng khóa, thử lại lần 3
INFO  LAB : lần gọi thứ 3
INFO  LAB : kết quả: xong
```

Phải thử lại từ **bên ngoài** transaction: khi đã deadlock, MySQL hủy cả transaction rồi, làm tiếp bên trong nó là vô nghĩa. Và chỉ thử lại những lỗi **tạm thời**. Hết hàng thì thử một trăm lần vẫn hết hàng.

</details>

---

## 12. Câu hỏi ôn tập

### Proxy

<details>
<summary><b>Câu 1:</b> Proxy là gì?</summary>

Là một object đứng thay object thật, mọi lời gọi đi qua nó trước nên nó làm thêm được việc trước và sau.

</details>

<details>
<summary><b>Câu 2:</b> Kể ba nhãn của Spring hoạt động nhờ proxy.</summary>

`@Transactional`, `@Async`, `@Cacheable`.

</details>

<details>
<summary><b>Câu 3:</b> Spring tạo proxy vào lúc nào trong đời một bean?</summary>

Sau khi bean khởi tạo xong, một `BeanPostProcessor` bọc nó lại rồi bỏ proxy vào container.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao <code>@Transactional</code> không có tác dụng trong <code>@PostConstruct</code>?</summary>

Vì lúc đó proxy chưa được tạo ra.

</details>

<details>
<summary><b>Câu 5:</b> Self-invocation là gì và gây ra chuyện gì?</summary>

Là phương thức gọi một phương thức khác của chính object đó qua `this`. Lời gọi không qua proxy nên nhãn không có tác dụng.

</details>

<details>
<summary><b>Câu 6:</b> Kể hai cách chữa lỗi self-invocation.</summary>

Tách phương thức sang bean khác, hoặc dùng `TransactionTemplate`.

</details>

<details>
<summary><b>Câu 7:</b> JDK proxy khác CGLIB thế nào?</summary>

JDK proxy cài đặt cùng interface, CGLIB tạo class con của class thật.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao nhãn trên phương thức <code>private</code> hoặc <code>final</code> bị bỏ qua?</summary>

Vì class con không ghi đè được chúng nên proxy không chặn được lời gọi.

</details>

<details>
<summary><b>Câu 9:</b> Tên class có <code>$$SpringCGLIB$$</code> nghĩa là gì?</summary>

Đó là class proxy do Spring sinh ra lúc chạy.

</details>

<details>
<summary><b>Câu 10:</b> Object tạo bằng <code>new</code> có được áp dụng <code>@Transactional</code> không?</summary>

Không, vì nó không đi qua container nên không có proxy.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao gọi phương thức <code>@Bean</code> nhiều lần trong class <code>@Configuration</code> vẫn ra một object?</summary>

Class đó được thay bằng class con CGLIB, luôn xem trong container trước khi gọi bản thật.

</details>

### Filter và interceptor

<details>
<summary><b>Câu 12:</b> Filter chạy trước hay sau <code>DispatcherServlet</code>?</summary>

Trước, nó thuộc về Servlet container.

</details>

<details>
<summary><b>Câu 13:</b> Quên gọi <code>chain.doFilter</code> thì sao?</summary>

Request dừng lại ở filter đó, không tới controller.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao phải gọi <code>MDC.remove</code> trong <code>finally</code>?</summary>

Thread được dùng lại cho request khác, không xóa thì request sau mang nhầm mã.

</details>

<details>
<summary><b>Câu 15:</b> MDC là gì?</summary>

Là một ngăn dữ liệu gắn với thread, thư viện log có thể in kèm vào mọi dòng.

</details>

<details>
<summary><b>Câu 16:</b> Mã theo dõi (request id) có ích gì?</summary>

Lọc được toàn bộ log của một request giữa rất nhiều request chạy cùng lúc.

</details>

<details>
<summary><b>Câu 17:</b> <code>OncePerRequestFilter</code> có gì hơn cài đặt <code>Filter</code> trực tiếp?</summary>

Bảo đảm mỗi request chỉ chạy một lần, và cho nhận sẵn kiểu `HttpServletRequest`.

</details>

<details>
<summary><b>Câu 18:</b> Exception ném trong filter có được <code>@RestControllerAdvice</code> xử lý không?</summary>

Không, vì filter nằm ngoài Spring MVC, phải tự ghi response.

</details>

<details>
<summary><b>Câu 19:</b> Interceptor biết điều gì mà filter không biết?</summary>

Biết phương thức controller nào sắp được gọi.

</details>

<details>
<summary><b>Câu 20:</b> <code>preHandle</code> trả về <code>false</code> nghĩa là gì?</summary>

Dừng lại, không gọi controller.

</details>

### AOP

<details>
<summary><b>Câu 21:</b> Aspect, advice, pointcut khác nhau thế nào?</summary>

Aspect là class chứa việc làm thêm, advice là việc và thời điểm, pointcut là điều kiện chọn phương thức.

</details>

<details>
<summary><b>Câu 22:</b> Kể năm loại advice.</summary>

`@Before`, `@AfterReturning`, `@AfterThrowing`, `@After`, `@Around`.

</details>

<details>
<summary><b>Câu 23:</b> <code>@Around</code> khác các loại còn lại ở điểm nào?</summary>

Nó bao quanh lời gọi và phải tự gọi `proceed()`, nên có quyền không gọi, gọi lại, hoặc đổi kết quả.

</details>

<details>
<summary><b>Câu 24:</b> Quên gọi <code>proceed()</code> thì sao?</summary>

Phương thức thật không chạy, người gọi nhận giá trị advice trả về.

</details>

<details>
<summary><b>Câu 25:</b> Pointcut <code>@annotation(audited)</code> chọn những phương thức nào?</summary>

Những phương thức có gắn nhãn `@Audited`.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao dùng <code>@AfterReturning</code> cho nhật ký thao tác?</summary>

Để chỉ ghi những việc đã hoàn thành, việc ném exception thì không ghi.

</details>

<details>
<summary><b>Câu 27:</b> Nhiều aspect cùng áp dụng thì thứ tự quyết định bằng gì?</summary>

Bằng `@Order`, số nhỏ hơn nằm ở lớp ngoài hơn.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao việc thử lại phải nằm ngoài transaction?</summary>

Transaction đã hỏng thì không dùng tiếp được, mỗi lần thử phải là một transaction mới.

</details>

<details>
<summary><b>Câu 29:</b> Khi nào chọn filter, khi nào chọn AOP?</summary>

Việc thuộc về HTTP thì filter, việc phụ quanh các phương thức nghiệp vụ thì AOP.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao không nên viết luật bán hàng trong aspect?</summary>

Vì người đọc service sẽ không thấy luật đó, rất khó hiểu và khó tìm lỗi.

</details>

---

| [« Bài 14: Tìm kiếm và báo cáo](./14-searching-and-reporting.md) | [Về đầu trang](#bài-15-filter-aop-và-bí-mật-của-proxy-filters-aop-and-proxies) | [Bài 16: Bảo mật và JWT »](./16-security-and-jwt.md) |
| :--- | :---: | ---: |
