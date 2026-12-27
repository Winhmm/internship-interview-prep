# Bài 6: Một object dùng chung hay mỗi người một cái? (Bean Scopes)

> **Spring Boot · Core · Bài 6/11**
>
> Khi hai class cùng xin một `Coach`, chúng nhận **cùng một object** hay hai object khác nhau? Câu trả lời nằm ở **scope** của bean. Hiểu sai chỗ này dẫn tới một loại lỗi rất đáng sợ: giỏ hàng của khách này hiện ra món của khách kia.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích singleton trong Spring, và nó khác mẫu thiết kế Singleton ở đâu
- [x] Tạo bean `prototype` và kiểm chứng bằng phép so sánh `==`
- [x] Tránh bẫy dữ liệu của khách nằm trong bean dùng chung
- [x] Hiểu vì sao prototype nằm trong singleton thì mất tác dụng, và ba cách sửa
- [x] Dùng scope `request` và `session` trong ứng dụng web

**Bản đồ bài học:**

```mermaid
mindmap
  root((Bean Scopes))
    Singleton
      Mặc định
      Một object
      Không giữ dữ liệu khách
    Prototype
      Mỗi lần xin một cái mới
      Bẫy trong singleton
      ObjectProvider
    Web
      request
      session
      application
      Proxy
    Chọn
      Không trạng thái
      Có trạng thái
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Dùng phép `==` để kiểm tra hai biến có trỏ cùng một object không. Đừng tin cảm giác.
> 2. Khi dạy, hỏi: "Trong phòng tập, thứ gì cả phòng dùng chung, thứ gì mỗi người một cái?" Huấn luyện viên dùng chung, khăn tắm thì không.
> 3. Trước khi thêm một thuộc tính **không** `final` vào service, dừng lại và hỏi: "Hai khách cùng bấm một lúc thì sao?"

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1](./01-constructor-injection.md), [Bài 5: Lazy](./05-lazy-initialization.md) (phần proxy). Nên đọc [heap và stack](../../java-core/jvm/03-memory-areas.md) nếu chưa rõ hai biến trỏ cùng một object nghĩa là gì.
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Singleton: mặc định](#1-singleton-mặc-định)
2. [Prototype: mỗi lần một cái mới](#2-prototype-mỗi-lần-một-cái-mới)
3. [Cái bẫy lớn nhất của singleton](#3-cái-bẫy-lớn-nhất-của-singleton)
4. [Prototype nằm trong singleton](#4-prototype-nằm-trong-singleton)
5. [Scope trong ứng dụng web](#5-scope-trong-ứng-dụng-web)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp](#8-ví-dụ-tổng-hợp)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Ở FitZone có bốn loại đồ:

- **Bảng nội quy treo tường.** Cả phòng tập có đúng một cái. Ai cần thì nhìn vào.
- **Ly giấy uống nước.** Mỗi lần lấy là một cái mới. Uống xong tự vứt, phòng tập **không quan tâm** cái ly đi đâu.
- **Vé vào cửa.** Mỗi lượt vào một vé. Ra về là hết hạn.
- **Tủ đồ.** Khách giữ chìa khóa từ lúc tới cho tới lúc về, vào ra phòng tập bao nhiêu lần vẫn là tủ đó.

Có hôm một nhân viên mới tiết kiệm, viết lịch tập của từng khách **lên bảng nội quy**. Khách An tới, viết lịch của An. Hai phút sau Chi tới, xóa đi viết lịch của Chi. An quay lại nhìn bảng và tập nhầm bài của Chi.

![Bốn loại đồ trong phòng tập: bảng nội quy, ly giấy, vé vào cửa, tủ đồ](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/06-story.png)

Đối chiếu sang Spring:

- Bảng nội quy là scope **`singleton`**, mặc định.
- Ly giấy là **`prototype`**.
- Vé vào cửa là **`request`**.
- Tủ đồ là **`session`**.
- Viết lịch của khách lên bảng chung là **lưu dữ liệu của khách vào thuộc tính của service**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Scope** | Phạm vi: có bao nhiêu object, sống bao lâu | Quy định dùng chung hay dùng riêng |
| **Singleton** | Một object cho cả ứng dụng | Bảng nội quy |
| **Prototype** | Mỗi lần xin là một object mới | Ly giấy |
| **Request scope** | Một object cho mỗi request HTTP | Vé vào cửa |
| **Session scope** | Một object cho mỗi phiên của một trình duyệt | Tủ đồ |
| **Trạng thái (state)** | Dữ liệu object giữ và thay đổi theo thời gian | Chữ viết trên bảng |
| **Stateless** | Không giữ dữ liệu riêng của ai | Bảng chỉ có nội quy |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Phân biệt singleton và prototype, tránh bẫy dữ liệu dùng chung |
| **Lần hai** | 4, 5 | Dùng prototype trong singleton, dùng request và session |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi về mẫu Singleton, thread, tự viết scope |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Singleton: mặc định

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

@Component
class SwimCoach { }

@Component
class Gym {
    Gym(SwimCoach first, SwimCoach second) {
        System.out.println("Cùng một object? " + (first == second));
    }
}
```

**Kết quả:**

```text
Cùng một object? true
```

Xin hai lần, nhận hai biến trỏ tới **cùng một object**. Dù có 50 class cùng xin `SwimCoach` thì cả ứng dụng vẫn chỉ có một.

![Singleton: mọi nơi trỏ về một object. Prototype: mỗi nơi một object](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/06-singleton-prototype.png)

Vì sao lại chọn vậy? Vì service, repository, controller **không giữ dữ liệu riêng của ai**. Chúng chỉ là chỗ chứa hành động. Tạo một cái rồi dùng lại thì nhanh và tốn ít bộ nhớ.

---

## 2. Prototype: mỗi lần một cái mới

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.config.ConfigurableBeanFactory;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

@Component
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
class WaterCup {
    WaterCup() { System.out.println("lấy một ly mới"); }
}

@Component
class Gym {
    Gym(WaterCup first, WaterCup second) {
        System.out.println("Cùng một ly? " + (first == second));
    }
}
```

**Kết quả:**

```text
lấy một ly mới
lấy một ly mới
Cùng một ly? false
```

- `@Scope("prototype")` cũng được, nhưng dùng hằng số `SCOPE_PROTOTYPE` thì không gõ sai.
- **Mỗi chỗ tiêm** là một lần xin, nên hai tham số ra hai object.
- Không ai xin thì không có object nào được tạo. Prototype vốn đã "lazy" sẵn.

| | Singleton | Prototype |
| :--- | :--- | :--- |
| Số object | 1 | Mỗi lần xin một cái |
| Tạo lúc nào | Khi khởi động | Khi có người xin |
| Spring giữ lại không | Có | **Không**. Đưa xong là quên |
| `@PreDestroy` có chạy không | Có | **Không**, xem [bài 7](./07-bean-lifecycle.md) |
| Hợp với | Service, repository, controller | Object có trạng thái, dùng một lần rồi bỏ |

---

## 3. Cái bẫy lớn nhất của singleton

### 3.1. Lưu dữ liệu của khách vào thuộc tính

Service sau trông vô hại. Nó nhớ tên khách rồi vài bước sau mới dùng:

```java
// CheckoutService.java
package com.example.demo;

import org.springframework.stereotype.Service;

@Service
public class CheckoutService {

    private String customer;                       // SAI: dùng chung cho mọi khách

    public String checkout(String customer) throws InterruptedException {
        this.customer = customer;
        Thread.sleep(300);                         // gọi ngân hàng, mất một lúc
        return "Hóa đơn của " + this.customer;
    }
}
```

```java
// CheckoutController.java
package com.example.demo;

import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class CheckoutController {

    private final CheckoutService checkoutService;

    public CheckoutController(CheckoutService checkoutService) {
        this.checkoutService = checkoutService;
    }

    @PostMapping("/checkout")
    public String checkout(@RequestParam String customer) throws InterruptedException {
        return checkoutService.checkout(customer);
    }
}
```

An bấm thanh toán. Chi bấm sau An 0,1 giây (trên Windows, chạy lệnh này trong Git Bash):

```console
$ curl -s -X POST "localhost:8080/checkout?customer=An" -o an.txt & sleep 0.1; curl -s -X POST "localhost:8080/checkout?customer=Chi" -o chi.txt; wait; echo "An nhận:  $(cat an.txt)"; echo "Chi nhận: $(cat chi.txt)"
An nhận:  Hóa đơn của Chi
Chi nhận: Hóa đơn của Chi
```

**An nhận hóa đơn của Chi.** Không có lỗi nào được báo. Trên máy bạn, chạy một mình thì không bao giờ thấy, chỉ khi có nhiều khách cùng lúc mới lộ.

```mermaid
sequenceDiagram
    participant A as Thread của An
    participant S as CheckoutService (chỉ có 1)
    participant C as Thread của Chi
    A->>S: customer = "An"
    Note over A: chờ ngân hàng
    C->>S: customer = "Chi" (đè lên)
    A->>S: đọc customer
    S-->>A: "Chi"
```

### 3.2. Sửa thế nào?

Đơn giản: **đừng cất vào thuộc tính**. Dùng tham số và biến cục bộ, vì mỗi lần gọi phương thức có vùng nhớ riêng:

```java
@Service
public class CheckoutService {

    public String checkout(String customer) throws InterruptedException {
        Thread.sleep(300);
        return "Hóa đơn của " + customer;
    }
}
```

> [!WARNING]
> Quy tắc sống còn: bean singleton chỉ nên có thuộc tính **`final`** trỏ tới bean khác hoặc tới cấu hình. Thấy một thuộc tính không `final` trong `@Service` thì phải hỏi ngay vì sao nó ở đó.

Nếu buộc phải giữ dữ liệu dùng chung (bộ đếm, cache nhỏ) thì dùng đồ an toàn với đa luồng: `AtomicInteger`, `ConcurrentHashMap`. Xem [phần đa luồng](../../java-core/multithreading/02-synchronized.md).

---

## 4. Prototype nằm trong singleton

### 4.1. Vấn đề

Bạn muốn mỗi lần `serve()` là một ly mới, nên để `WaterCup` là prototype. Nhưng:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.config.ConfigurableBeanFactory;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        FrontDesk desk = SpringApplication.run(DemoApplication.class, args).getBean(FrontDesk.class);
        desk.serve("An");
        desk.serve("Chi");
    }
}

@Component
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
class WaterCup {
    private static int count = 0;
    final int number = ++count;
}

@Component
class FrontDesk {
    private final WaterCup cup;

    FrontDesk(WaterCup cup) { this.cup = cup; }

    void serve(String member) { System.out.println(member + " uống ly số " + cup.number); }
}
```

**Kết quả:**

```text
An uống ly số 1
Chi uống ly số 1
```

Hai người uống chung một ly. Vì `FrontDesk` chỉ được tạo **một lần**, nên nó chỉ **xin ly một lần**, rồi giữ mãi cái ly đó.

### 4.2. Cách sửa: xin đúng lúc cần

Dùng `ObjectProvider`, tức là cầm **phiếu lấy ly** thay vì cầm luôn cái ly:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.ObjectProvider;
import org.springframework.beans.factory.config.ConfigurableBeanFactory;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        FrontDesk desk = SpringApplication.run(DemoApplication.class, args).getBean(FrontDesk.class);
        desk.serve("An");
        desk.serve("Chi");
    }
}

@Component
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
class WaterCup {
    private static int count = 0;
    final int number = ++count;
}

@Component
class FrontDesk {
    private final ObjectProvider<WaterCup> cups;

    FrontDesk(ObjectProvider<WaterCup> cups) { this.cups = cups; }

    void serve(String member) {
        WaterCup cup = cups.getObject();          // mỗi lần gọi là một ly mới
        System.out.println(member + " uống ly số " + cup.number);
    }
}
```

**Kết quả:**

```text
An uống ly số 1
Chi uống ly số 2
```

Ba cách để làm việc này:

| Cách | Viết thế nào | Nhận xét |
| :--- | :--- | :--- |
| `ObjectProvider<X>` | `cups.getObject()` | Rõ ràng nhất, **nên dùng** |
| `@Lookup` | Phương thức `abstract WaterCup newCup();` do Spring viết hộ phần thân | Ít gặp, class phải kế thừa được |
| Proxy của scope | `@Scope(value = "prototype", proxyMode = ScopedProxyMode.TARGET_CLASS)` | Mỗi **lời gọi phương thức** ra một object mới, rất dễ nhầm |

> [!TIP]
> Trước khi làm phức tạp, hãy hỏi: object này có cần **Spring tiêm gì vào** không? Nếu không thì viết thẳng `new WaterCup()` trong phương thức là đủ. `Order`, `Cart`, `Invoice` là dữ liệu, chúng không cần là bean.

---

## 5. Scope trong ứng dụng web

### 5.1. `request`: mỗi request một object

Hợp để giữ thông tin dùng xuyên suốt **một** request, ví dụ mã theo dõi, thời điểm bắt đầu:

```java
// RequestInfo.java
package com.example.demo;

import org.springframework.stereotype.Component;
import org.springframework.web.context.annotation.RequestScope;

import java.util.concurrent.atomic.AtomicInteger;

@Component
@RequestScope
public class RequestInfo {

    private static final AtomicInteger COUNTER = new AtomicInteger();
    private final int id = COUNTER.incrementAndGet();

    public int id() {
        return id;
    }
}
```

```java
// OrderService.java
package com.example.demo;

import org.springframework.stereotype.Service;

@Service
public class OrderService {

    private final RequestInfo requestInfo;           // singleton giữ bean request?

    public OrderService(RequestInfo requestInfo) {
        this.requestInfo = requestInfo;
    }

    public String place() {
        return "service thấy request số " + requestInfo.id();
    }
}
```

```java
// OrderController.java
package com.example.demo;

import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class OrderController {

    private final RequestInfo requestInfo;
    private final OrderService orderService;

    public OrderController(RequestInfo requestInfo, OrderService orderService) {
        this.requestInfo = requestInfo;
        this.orderService = orderService;
    }

    @PostMapping("/orders")
    public String place() {
        return "controller thấy request số " + requestInfo.id() + ", " + orderService.place();
    }
}
```

```console
$ curl -X POST localhost:8080/orders
controller thấy request số 1, service thấy request số 1
$ curl -X POST localhost:8080/orders
controller thấy request số 2, service thấy request số 2
```

Trong cùng một request, controller và service thấy **cùng một** `RequestInfo`. Request sau là object khác.

Nhưng khoan: `OrderService` là singleton, tạo lúc khởi động, khi **chưa có request nào**. Sao nó giữ được bean của request? Vì thứ nó giữ là **proxy**. Mỗi lần gọi `id()`, proxy tìm object đúng của request đang chạy. `@RequestScope` đã bật sẵn proxy này cho bạn.

### 5.2. `session`: mỗi khách một object

Giỏ hàng của khách chưa đăng nhập là ví dụ quen thuộc:

```java
// Cart.java
package com.example.demo;

import org.springframework.stereotype.Component;
import org.springframework.web.context.annotation.SessionScope;

import java.io.Serializable;
import java.util.ArrayList;
import java.util.List;

@Component
@SessionScope
public class Cart implements Serializable {

    private final List<String> items = new ArrayList<>();

    public void add(String item) {
        items.add(item);
    }

    public List<String> items() {
        return List.copyOf(items);
    }
}
```

```java
// CartController.java
package com.example.demo;

import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
public class CartController {

    private final Cart cart;

    public CartController(Cart cart) {
        this.cart = cart;
    }

    @PostMapping("/cart/{item}")
    public List<String> add(@PathVariable String item) {
        cart.add(item);
        return cart.items();
    }
}
```

Hai khách dùng hai trình duyệt. Với `curl`, mỗi "trình duyệt" là một file cookie:

```console
$ curl -X POST -b an.txt -c an.txt localhost:8080/cart/tra-sua
["tra-sua"]
$ curl -X POST -b chi.txt -c chi.txt localhost:8080/cart/banh-mi
["banh-mi"]
$ curl -X POST -b an.txt -c an.txt localhost:8080/cart/ca-phe
["tra-sua","ca-phe"]
```

Giỏ của An có hai món của An, không lẫn bánh mì của Chi. Trình duyệt được nhận ra nhờ cookie `JSESSIONID`, xem [bài đăng nhập và session](../security/02-form-login-and-sessions.md).

### 5.3. Bảng đủ các scope

| Scope | Nhãn | Một object cho | Có trong ứng dụng không phải web? |
| :--- | :--- | :--- | :--- |
| `singleton` | (mặc định) | Cả ứng dụng | Có |
| `prototype` | `@Scope("prototype")` | Mỗi lần xin | Có |
| `request` | `@RequestScope` | Mỗi request HTTP | Không |
| `session` | `@SessionScope` | Mỗi phiên | Không |
| `application` | `@ApplicationScope` | Cả `ServletContext` | Không |
| `websocket` | `@Scope("websocket")` | Mỗi kết nối WebSocket | Không |

Trong thực tế: **hơn 95% bean là singleton**. API dùng JWT thì gần như không đụng tới `session`.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Singleton của Spring và mẫu thiết kế Singleton

(Mẫu Singleton tự viết được học kỹ ở [phần Design Patterns](../../design-patterns/creational/01-singleton.md).)

| | Mẫu Singleton (Gang of Four) | Singleton của Spring |
| :--- | :--- | :--- |
| Ai bảo đảm chỉ có một | **Chính class đó**: constructor `private`, `getInstance()` | **Container** |
| Phạm vi | Một cho mỗi class loader | Một cho mỗi **tên bean**, trong mỗi container |
| Tự `new` thêm được không | Không | Được, class vẫn bình thường |
| Test | Khó thay đồ giả | Dễ |

Từ dòng thứ hai suy ra: **cùng một class có thể có hai bean singleton**, chỉ cần hai tên:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        System.out.println(context.getBean("mainPool") == context.getBean("kidPool"));
        System.out.println(context.getBeansOfType(Pool.class).keySet());
    }

    @Bean
    Pool mainPool() { return new Pool(); }

    @Bean
    Pool kidPool() { return new Pool(); }
}

class Pool { }
```

**Kết quả:**

```text
false
[mainPool, kidPool]
```

### 6.2. Singleton có an toàn với nhiều thread không?

Spring **không** làm gì để bảo vệ. Bean an toàn khi nó không giữ dữ liệu thay đổi. Bean có dữ liệu thay đổi thì **bạn** phải lo. Đổi sang prototype cũng không tự động an toàn, nếu object đó vẫn bị chia sẻ.

### 6.3. Tiêm bean `session` vào bean khác khi không có request

Tác vụ hẹn giờ gọi tới bean `session` thì lỗi, vì lúc đó không có trình duyệt nào cả:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;
import org.springframework.web.context.annotation.SessionScope;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        Cart cart = SpringApplication.run(DemoApplication.class, args).getBean(Cart.class);
        System.out.println("Lấy được proxy: " + (cart != null));
        try {
            cart.add("trà");
        } catch (Exception e) {
            System.out.println(e.getMessage().split(";")[0]);
        }
    }
}

@Component
@SessionScope
class Cart {
    void add(String item) { }
}
```

**Kết quả:**

```text
Lấy được proxy: true
Error creating bean with name 'scopedTarget.cart': Scope 'session' is not active for the current thread
```

### 6.4. Máy chủ chạy nhiều bản thì `session` còn dùng được không?

Session nằm trong bộ nhớ của **từng** máy. Lần này request vào máy 1, lần sau vào máy 2 là mất giỏ. Cách giải: lưu session ra Redis bằng Spring Session, hoặc lưu giỏ vào database.

---

## 7. Đoán kết quả

### 7.1. Tạo mấy object?

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
        System.out.println("tổng: " + Ticket.count);
    }
}

@Component
@Scope("prototype")
class Ticket {
    static int count = 0;
    Ticket() { count++; }
}

@Component
class GateA { GateA(Ticket ticket) { } }

@Component
class GateB { GateB(Ticket one, Ticket two) { } }
```

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
tổng: 3
```

`GateA` xin một, `GateB` xin hai. Mỗi **chỗ tiêm** là một object.

</details>

### 7.2. Có đổi không?

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        context.getBean(Counter.class).value++;
        context.getBean(Counter.class).value++;
        System.out.println(context.getBean(Counter.class).value);
        System.out.println(new Counter().value);
    }
}

@Component
class Counter { int value = 10; }
```

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
12
10
```

Ba lần `getBean` đều ra cùng một object nên cộng dồn thành 12. Dòng cuối tự `new` nên là object mới, vẫn là 10.

</details>

---

## 8. Ví dụ tổng hợp

Bộ nhập khách hàng từ file. Mỗi lần nhập phải nhớ **số dòng đúng, sai và danh sách lỗi**, tức là có trạng thái, nên không thể nhét vào service. Mà nó lại cần kho dữ liệu do Spring quản lý. Đây là lúc prototype phát huy tác dụng:

```java
// CustomerStore.java
package com.example.demo;

import org.springframework.stereotype.Repository;

import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;

@Repository
public class CustomerStore {
    private final Set<String> emails = ConcurrentHashMap.newKeySet();

    public boolean add(String email) {
        return emails.add(email);
    }
}
```

```java
// ImportJob.java
package com.example.demo;

import org.springframework.beans.factory.config.ConfigurableBeanFactory;
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Component;

import java.util.ArrayList;
import java.util.List;

@Component
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
public class ImportJob {

    private final CustomerStore store;                     // Spring đưa vào
    private final List<String> errors = new ArrayList<>(); // của riêng lần nhập này
    private int success;

    public ImportJob(CustomerStore store) {
        this.store = store;
    }

    public ImportResult run(String text) {
        int line = 0;
        for (String email : text.split(",")) {
            line++;
            if (!email.contains("@")) {
                errors.add("dòng " + line + ": sai email " + email);
            } else if (!store.add(email)) {
                errors.add("dòng " + line + ": trùng " + email);
            } else {
                success++;
            }
        }
        return new ImportResult(success, errors);
    }
}
```

```java
// ImportResult.java
package com.example.demo;

import java.util.List;

public record ImportResult(int success, List<String> errors) { }
```

```java
// ImportController.java
package com.example.demo;

import org.springframework.beans.factory.ObjectProvider;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class ImportController {

    private final ObjectProvider<ImportJob> jobs;

    public ImportController(ObjectProvider<ImportJob> jobs) {
        this.jobs = jobs;
    }

    @PostMapping("/imports")
    public ImportResult run(@RequestParam String data) {
        return jobs.getObject().run(data);        // mỗi lần nhập một job mới
    }
}
```

```console
$ curl -X POST "localhost:8080/imports?data=an@shop.vn,chi,binh@shop.vn"
{"success":2,"errors":["dòng 2: sai email chi"]}
$ curl -X POST "localhost:8080/imports?data=an@shop.vn,lan@shop.vn"
{"success":1,"errors":["dòng 1: trùng an@shop.vn"]}
```

Lần nhập thứ hai bắt đầu lại từ 0, không dính lỗi của lần trước. Còn `CustomerStore` là singleton nên vẫn nhớ `an@shop.vn` đã có.

> [!NOTE]
> Cách khác cũng rất tốt: để `ImportService` là singleton, và khai báo `errors`, `success` là **biến cục bộ** trong phương thức `run`. Với việc nhỏ, đó thường là cách gọn hơn. Prototype đáng dùng khi trạng thái phải đi qua nhiều phương thức.

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Thỉnh thoảng khách này thấy dữ liệu khách kia | Dữ liệu của khách nằm trong thuộc tính của singleton | Dùng tham số, biến cục bộ |
| Đặt `prototype` rồi mà lúc nào cũng cùng một object | Singleton chỉ xin một lần | `ObjectProvider.getObject()` |
| `Scope 'session' is not active for the current thread` | Gọi bean `session` hoặc `request` ngoài một request | Truyền dữ liệu cần dùng dưới dạng tham số |
| `No Scope registered for scope name 'request'` | Ứng dụng không phải web | Bỏ `@RequestScope`, hoặc thêm starter web |
| `@PreDestroy` của prototype không chạy | Spring không giữ prototype | Tự dọn, xem [bài 7](./07-bean-lifecycle.md) |
| Giỏ hàng mất khi chạy hai máy chủ | Session nằm trong bộ nhớ từng máy | Spring Session với Redis, hoặc lưu database |

---

## 10. Tóm tắt nhanh

- **Singleton** (mặc định): một object, mọi nơi dùng chung, tạo lúc khởi động.
- **Prototype**: mỗi lần xin một object, Spring đưa xong là quên.
- Bean singleton **không được giữ dữ liệu riêng của khách**. Dùng tham số và biến cục bộ.
- Prototype tiêm thẳng vào singleton thì chỉ có một object. Dùng `ObjectProvider`.
- Web có thêm `request` và `session`, hoạt động nhờ **proxy**.
- Singleton của Spring là một object cho mỗi **tên bean**, không phải cho mỗi class.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Chọn scope

Mỗi thứ sau nên là scope nào, hay **không nên là bean**?

1. `OrderRepository`
2. `Order` (một đơn hàng cụ thể)
3. Giỏ hàng của khách chưa đăng nhập, ứng dụng web cũ
4. Bộ tính thuế, chỉ có công thức
5. Mã theo dõi dùng trong mọi dòng log của một request

<details>
<summary><b>Xem đáp án</b></summary>

1. Singleton. 2. **Không phải bean**, tạo bằng `new` hoặc do JPA tạo. 3. Session. 4. Singleton, vì không giữ dữ liệu. 5. Request (hoặc MDC của thư viện log).

</details>

### 11.2. Vừa: Sửa service bị lẫn dữ liệu

Class sau tính tổng tiền. Gọi hai lần liên tiếp với `[10, 20]` và `[5]` thì lần hai ra 35. Hãy sửa để ra đúng:

```java
@Service
class TotalService {
    private int total = 0;

    int sum(List<Integer> prices) {
        for (int price : prices) total += price;
        return total;
    }
}
```

```text
30
5
```

<details>
<summary><b>Gợi ý</b></summary>

`total` thuộc về **một lần tính**, không thuộc về service.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Service;

import java.util.List;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        TotalService service = SpringApplication.run(DemoApplication.class, args).getBean(TotalService.class);
        System.out.println(service.sum(List.of(10, 20)));
        System.out.println(service.sum(List.of(5)));
    }
}

@Service
class TotalService {
    int sum(List<Integer> prices) {
        int total = 0;                    // biến cục bộ: mỗi lần gọi một cái riêng
        for (int price : prices) {
            total += price;
        }
        return total;
    }
}
```

Thêm dòng `total = 0;` ở đầu phương thức mà vẫn giữ thuộc tính thì chạy một mình đúng, nhưng hai khách cùng gọi vẫn sai.

</details>

### 11.3. Khó: Phiếu bốc số

Quầy có máy bốc số. `TicketMachine` là singleton, mỗi lần `next()` trả về một `Ticket` prototype. `Ticket` được Spring tiêm `ShopInfo` (tên quán) và **nhận số thứ tự truyền vào lúc xin**. Chạy với 3 lần bốc:

```text
Trà sữa An - số 1
Trà sữa An - số 2
Trà sữa An - số 3
```

<details>
<summary><b>Gợi ý</b></summary>

`ObjectProvider` có `getObject(Object... args)`: các giá trị truyền vào được dùng làm tham số constructor. Khi dùng cách này, phải khai báo bean bằng `@Bean` có tham số, hoặc truyền **đủ** mọi tham số của constructor.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.ObjectProvider;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Component;

import java.util.concurrent.atomic.AtomicInteger;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        TicketMachine machine = SpringApplication.run(DemoApplication.class, args).getBean(TicketMachine.class);
        for (int i = 0; i < 3; i++) {
            System.out.println(machine.next().text());
        }
    }

    @Bean
    @Scope("prototype")
    Ticket ticket(int number, ShopInfo shopInfo) {
        return new Ticket(number, shopInfo);
    }
}

@Component
class ShopInfo {
    String name() { return "Trà sữa An"; }
}

class Ticket {
    private final int number;
    private final ShopInfo shopInfo;

    Ticket(int number, ShopInfo shopInfo) {
        this.number = number;
        this.shopInfo = shopInfo;
    }

    String text() { return shopInfo.name() + " - số " + number; }
}

@Component
class TicketMachine {
    private final ObjectProvider<Ticket> tickets;
    private final ShopInfo shopInfo;
    private final AtomicInteger counter = new AtomicInteger();

    TicketMachine(ObjectProvider<Ticket> tickets, ShopInfo shopInfo) {
        this.tickets = tickets;
        this.shopInfo = shopInfo;
    }

    Ticket next() {
        return tickets.getObject(counter.incrementAndGet(), shopInfo);
    }
}
```

Bộ đếm dùng `AtomicInteger` vì nhiều khách có thể bốc cùng lúc. Nhìn lại, `new Ticket(counter.incrementAndGet(), shopInfo)` cho kết quả y hệt mà dễ đọc hơn nhiều. Biết kỹ thuật này để đọc code, còn khi viết thì chọn cách đơn giản.

</details>

---

## 12. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Bean scope là gì?</summary>

Quy định có bao nhiêu object của một bean và mỗi object sống bao lâu.

</details>

<details>
<summary><b>Câu 2:</b> Scope mặc định của bean?</summary>

Singleton: một object cho cả container.

</details>

<details>
<summary><b>Câu 3:</b> Làm sao kiểm tra hai chỗ có nhận cùng một object không?</summary>

So sánh bằng `==`, hoặc in `System.identityHashCode(bean)`.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao service và repository hợp với singleton?</summary>

Chúng không giữ dữ liệu riêng của ai, dùng chung một object vừa nhanh vừa tiết kiệm bộ nhớ.

</details>

### Prototype

<details>
<summary><b>Câu 5:</b> Khai báo bean prototype thế nào?</summary>

`@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)` hoặc `@Scope("prototype")` trên class.

</details>

<details>
<summary><b>Câu 6:</b> Khi nào một object prototype mới được tạo?</summary>

Mỗi lần có chỗ tiêm hoặc mỗi lần gọi `getBean`, `getObject`.

</details>

<details>
<summary><b>Câu 7:</b> Constructor có hai tham số kiểu prototype thì có mấy object?</summary>

Hai object khác nhau.

</details>

<details>
<summary><b>Câu 8:</b> Spring có tạo prototype lúc khởi động không?</summary>

Chỉ khi một bean singleton cần nó. Không ai xin thì không tạo.

</details>

<details>
<summary><b>Câu 9:</b> Prototype nằm trong singleton gặp vấn đề gì?</summary>

Singleton chỉ được tạo một lần nên chỉ xin một lần, từ đó dùng mãi một object.

</details>

<details>
<summary><b>Câu 10:</b> Cách sửa vấn đề trên nên dùng là gì?</summary>

Tiêm `ObjectProvider<WaterCup>` rồi gọi `getObject()` mỗi khi cần.

</details>

<details>
<summary><b>Câu 11:</b> <code>Order</code>, <code>Invoice</code> có nên là bean prototype không?</summary>

Thường là không. Đó là dữ liệu, tạo bằng `new` là đủ.

</details>

### Bẫy dữ liệu dùng chung

<details>
<summary><b>Câu 12:</b> Vì sao không được cất tên khách vào thuộc tính của <code>@Service</code>?</summary>

Service là singleton, mọi thread dùng chung. Khách sau ghi đè lên khách trước.

</details>

<details>
<summary><b>Câu 13:</b> Lỗi này có hiện khi bạn thử một mình không?</summary>

Hầu như không. Chỉ lộ khi có nhiều request chồng lên nhau.

</details>

<details>
<summary><b>Câu 14:</b> Thuộc tính nào được phép có trong bean singleton?</summary>

Thuộc tính `final` trỏ tới bean khác hoặc cấu hình. Dữ liệu dùng chung phải dùng đồ an toàn đa luồng.

</details>

<details>
<summary><b>Câu 15:</b> Vì sao biến cục bộ lại an toàn?</summary>

Mỗi lần gọi phương thức, mỗi thread có vùng nhớ riêng trên stack.

</details>

<details>
<summary><b>Câu 16:</b> Đổi service sang prototype có chữa được lỗi lẫn dữ liệu không?</summary>

Không, nếu controller singleton chỉ xin nó một lần. Cách đúng là bỏ dữ liệu khỏi thuộc tính.

</details>

<details>
<summary><b>Câu 17:</b> Spring có tự bảo vệ singleton khi nhiều thread cùng dùng không?</summary>

Không. Bạn phải tự lo, tốt nhất là không giữ dữ liệu thay đổi.

</details>

<details>
<summary><b>Câu 18:</b> Bộ đếm lượt truy cập trong singleton nên dùng kiểu gì?</summary>

`AtomicInteger` hoặc `LongAdder`, không dùng `int` với `++`.

</details>

### Scope web

<details>
<summary><b>Câu 19:</b> Scope <code>request</code> sống bao lâu?</summary>

Trong đúng một request HTTP. Request sau là object khác.

</details>

<details>
<summary><b>Câu 20:</b> Scope <code>session</code> sống bao lâu?</summary>

Suốt phiên của một trình duyệt, cho tới khi đăng xuất hoặc hết hạn.

</details>

<details>
<summary><b>Câu 21:</b> Singleton giữ được bean <code>request</code> bằng cách nào?</summary>

Nó giữ một proxy. Mỗi lần gọi, proxy tìm object của request đang chạy.

</details>

<details>
<summary><b>Câu 22:</b> <code>@RequestScope</code> khác <code>@Scope("request")</code> ở đâu?</summary>

`@RequestScope` đã bật sẵn proxy. `@Scope("request")` thì phải tự thêm `proxyMode`.

</details>

<details>
<summary><b>Câu 23:</b> Tác vụ hẹn giờ gọi bean <code>session</code> thì sao?</summary>

Lỗi `Scope 'session' is not active for the current thread`, vì không có phiên nào.

</details>

<details>
<summary><b>Câu 24:</b> Chạy hai máy chủ thì scope <code>session</code> gặp vấn đề gì?</summary>

Session nằm trong bộ nhớ từng máy. Cần Spring Session với Redis, hoặc lưu vào database.

</details>

<details>
<summary><b>Câu 25:</b> Scope <code>application</code> khác singleton thế nào?</summary>

Một object cho mỗi `ServletContext`. Với Spring Boot thường chỉ có một, nên gần như giống singleton.

</details>

### Singleton và mẫu thiết kế

<details>
<summary><b>Câu 26:</b> Singleton của Spring khác mẫu Singleton thế nào?</summary>

Mẫu Singleton do chính class bảo đảm. Với Spring, container bảo đảm, class vẫn `new` được bình thường.

</details>

<details>
<summary><b>Câu 27:</b> Một class có thể có hai bean singleton không?</summary>

Có, nếu khai báo hai bean với hai tên, ví dụ `mainPool` và `kidPool`.

</details>

<details>
<summary><b>Câu 28:</b> Tự <code>new</code> một class đã là bean singleton thì được gì?</summary>

Một object mới, không liên quan gì tới bean trong container.

</details>

<details>
<summary><b>Câu 29:</b> Ứng dụng không phải web có dùng được <code>@SessionScope</code> không?</summary>

Không, báo `No Scope registered for scope name 'session'`.

</details>

<details>
<summary><b>Câu 30:</b> Trong dự án API dùng JWT, scope nào gần như không dùng?</summary>

`session`, vì máy chủ không giữ phiên cho từng khách.

</details>

---

| [« Bài 5: Lazy Initialization](./05-lazy-initialization.md) | [Về đầu trang](#bài-6-một-object-dùng-chung-hay-mỗi-người-một-cái-bean-scopes) | [Bài 7: Bean Lifecycle »](./07-bean-lifecycle.md) |
| :--- | :---: | ---: |
