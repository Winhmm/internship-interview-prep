# Bài 5: Khi nào cần mới tạo (Lazy Initialization)

> **Spring Boot · Core · Bài 5/11**
>
> Mặc định, Spring tạo **mọi** bean ngay lúc khởi động, kể cả những bean cả ngày không ai dùng. Với `@Lazy`, bean chỉ được tạo khi có người cần. Nghe rất hời, vậy sao Spring không bật sẵn? Bài này cho bạn thấy cả hai mặt, để biết lúc nào nên dùng.

**Sau bài này bạn sẽ nắm được:**

- [x] Chứng minh được bean mặc định tạo lúc khởi động
- [x] Dùng `@Lazy` cho một bean và biết khi nào nó **không có tác dụng**
- [x] Bật lazy cho cả ứng dụng bằng một dòng cấu hình
- [x] Kể được ba cái giá của lazy
- [x] Dùng `@Lazy` đúng chỗ khi gặp vòng tròn

**Bản đồ bài học:**

```mermaid
mindmap
  root((Lazy))
    Mặc định
      Tạo hết lúc khởi động
      Báo lỗi sớm
    Lazy một bean
      Nhãn trên class
      Bị kéo theo
      Lazy tại chỗ tiêm
    Lazy toàn bộ
      Một dòng cấu hình
      Lazy false
    Đánh đổi
      Khởi động nhanh
      Request đầu chậm
      Lỗi lộ muộn
      Bộ nhớ
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đặt `System.out.println` vào constructor của ba, bốn bean rồi chạy. Nhìn dòng in ra, đừng đoán.
> 2. Khi dạy, hỏi cả lớp: "Nhà hàng nên nấu sẵn hay khách gọi mới nấu?" Để mọi người cãi nhau một lúc, rồi nối sang bài.
> 3. Nhớ một câu: lazy không làm công việc **biến mất**, chỉ **dời** nó sang lúc khác.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Constructor Injection](./01-constructor-injection.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Mặc định: tạo hết từ đầu](#1-mặc-định-tạo-hết-từ-đầu)
2. [@Lazy cho một bean](#2-lazy-cho-một-bean)
3. [Bật lazy cho cả ứng dụng](#3-bật-lazy-cho-cả-ứng-dụng)
4. [Được gì, mất gì?](#4-được-gì-mất-gì)
5. [@Lazy ở chỗ tiêm](#5-lazy-ở-chỗ-tiêm)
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

Quán cơm của bác Ba có hai cách làm bếp.

**Cách một: nấu sẵn hết.** Năm giờ sáng bác đỏ lửa, nấu đủ hai mươi món. Bảy giờ mở cửa, khách gọi gì có ngay. Hôm nào cá bị ươn, bác biết **từ năm giờ sáng** và còn kịp đi mua. Đổi lại, phải dậy sớm, và có món ế cả ngày.

**Cách hai: gọi mới nấu.** Bảy giờ bác mới dậy, mở cửa liền. Khách đầu tiên gọi cá kho thì phải chờ bốn mươi phút. Và cá có ươn hay không thì tới lúc **khách ngồi đợi** bác mới biết.

Bác Ba chọn nấu sẵn. Riêng món **lẩu**, mỗi tuần một khách gọi, bác để gọi mới nấu.

![Quán cơm nấu sẵn từ năm giờ sáng so với khách gọi mới nấu](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/05-story.png)

Đối chiếu sang Spring:

- Nấu sẵn là **eager**, mặc định của Spring.
- Gọi mới nấu là **lazy**, bật bằng `@Lazy`.
- Cá ươn là **bean cấu hình sai**. Eager thì lộ lúc khởi động, lazy thì lộ lúc khách đang chờ.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Eager initialization** | Tạo bean ngay khi khởi động | Nấu sẵn |
| **Lazy initialization** | Tới lúc cần mới tạo bean | Khách gọi mới nấu |
| **Proxy** | Object đứng thay cho object thật, chuyển lời gọi tới khi cần | Thực đơn: cầm món trên giấy, chưa có món thật |
| **Startup time** | Thời gian từ lúc chạy tới lúc nhận được request | Từ lúc dậy tới lúc mở cửa |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 4 | Dùng `@Lazy` cho một bean, biết lợi và hại |
| **Lần hai** | 3, 5 | Bật lazy cho cả ứng dụng, dùng `@Lazy` ở chỗ tiêm |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi về proxy, vòng tròn, test |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Mặc định: tạo hết từ đầu

Bốn huấn luyện viên, không ai dùng tới cả:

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
        System.out.println("--- đã khởi động xong ---");
    }
}

@Component
class BoxingCoach {
    BoxingCoach() { System.out.println("tạo " + getClass().getSimpleName()); }
}

@Component
class RunningCoach {
    RunningCoach() { System.out.println("tạo " + getClass().getSimpleName()); }
}

@Component
class SwimCoach {
    SwimCoach() { System.out.println("tạo " + getClass().getSimpleName()); }
}

@Component
class YogaCoach {
    YogaCoach() { System.out.println("tạo " + getClass().getSimpleName()); }
}
```

**Kết quả:**

```text
tạo BoxingCoach
tạo RunningCoach
tạo SwimCoach
tạo YogaCoach
--- đã khởi động xong ---
```

Cả bốn đều được tạo, dù chưa ai gọi. Viết `getClass().getSimpleName()` trong constructor là mẹo nhỏ để biết đúng tên class đang được tạo.

---

## 2. `@Lazy` cho một bean

### 2.1. Dán nhãn

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Lazy;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        System.out.println("--- đã khởi động xong ---");

        System.out.println("Giờ mới cần tới boxing");
        context.getBean(BoxingCoach.class);
        context.getBean(BoxingCoach.class);
    }
}

@Component
@Lazy
class BoxingCoach {
    BoxingCoach() { System.out.println("tạo BoxingCoach"); }
}

@Component
class SwimCoach {
    SwimCoach() { System.out.println("tạo SwimCoach"); }
}
```

**Kết quả:**

```text
tạo SwimCoach
--- đã khởi động xong ---
Giờ mới cần tới boxing
tạo BoxingCoach
```

- `BoxingCoach` chỉ được tạo khi gọi `getBean`.
- Gọi hai lần nhưng tạo **một lần**. Lazy vẫn là singleton, chỉ là sinh muộn hơn.

### 2.2. Vì sao dán `@Lazy` rồi mà vẫn bị tạo?

Đây là chỗ gây bối rối nhất:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Lazy;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
        System.out.println("--- đã khởi động xong ---");
    }
}

@Component
@Lazy
class BoxingCoach {
    BoxingCoach() { System.out.println("tạo BoxingCoach"); }
}

@Component
class Gym {                                     // không lazy
    Gym(BoxingCoach coach) { System.out.println("tạo Gym"); }
}
```

**Kết quả:**

```text
tạo BoxingCoach
tạo Gym
--- đã khởi động xong ---
```

`Gym` không lazy nên phải tạo ngay. Muốn tạo `Gym` thì **phải có** `BoxingCoach`. Thế là `BoxingCoach` bị kéo dậy theo.

> [!IMPORTANT]
> Lazy nghĩa là "chưa ai cần thì chưa tạo". Một bean eager nhận nó qua constructor, tức là **đã có người cần**.

---

## 3. Bật lazy cho cả ứng dụng

### 3.1. Một dòng cấu hình

```properties
# application.properties
spring.main.lazy-initialization=true
```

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
        System.out.println("--- đã khởi động xong ---");
        context.getBean(Gym.class);
    }
}

@Component
class BoxingCoach {
    BoxingCoach() { System.out.println("tạo BoxingCoach"); }
}

@Component
class SwimCoach {
    SwimCoach() { System.out.println("tạo SwimCoach"); }
}

@Component
class Gym {
    Gym(BoxingCoach coach) { System.out.println("tạo Gym"); }
}
```

**Kết quả:**

```text
--- đã khởi động xong ---
tạo BoxingCoach
tạo Gym
```

Không bean nào của bạn được tạo khi khởi động. Khi cần `Gym` thì tạo đúng `Gym` và thứ nó phụ thuộc. `SwimCoach` không ai gọi nên **không bao giờ** được tạo.

### 3.2. Với controller thì sao?

Bật lazy toàn bộ thì controller cũng chỉ được tạo khi có **request đầu tiên** tới nó:

```properties
# application.properties
spring.main.lazy-initialization=true
```

```java
// DemoController.java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class DemoController {

    public DemoController() {
        System.out.println("tạo DemoController");
    }

    @GetMapping("/workout")
    public String workout() {
        System.out.println("phục vụ /workout");
        return "Bơi 500 m";
    }
}
```

```console
$ curl localhost:8080/workout
Bơi 500 m
$ curl localhost:8080/workout
Bơi 500 m
```

**Cửa sổ chạy ứng dụng in ra:**

```text
tạo DemoController
phục vụ /workout
phục vụ /workout
```

Người dùng đầu tiên trả giá thay cho mọi người: họ phải chờ tạo controller, service, repository phía sau.

### 3.3. Chừa lại vài bean

Bật toàn bộ rồi, vẫn bắt được một bean tạo sớm bằng `@Lazy(false)`:

```properties
# application.properties
spring.main.lazy-initialization=true
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Lazy;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
        System.out.println("--- đã khởi động xong ---");
    }
}

@Component
@Lazy(false)
class ConfigChecker {
    ConfigChecker() { System.out.println("kiểm tra cấu hình ngay"); }
}

@Component
class Report {
    Report() { System.out.println("tạo Report"); }
}
```

**Kết quả:**

```text
kiểm tra cấu hình ngay
--- đã khởi động xong ---
```

---

## 4. Được gì, mất gì?

![Lợi và hại của lazy: khởi động nhanh hơn nhưng request đầu chậm và lỗi lộ muộn](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/05-tradeoff.png)

### 4.1. Đo thử thời gian

Ba bean, mỗi bean cần nửa giây để chuẩn bị (đọc file lớn, nạp danh mục):

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

import java.util.List;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        for (String lazy : List.of("false", "true")) {
            long start = System.nanoTime();
            var context = SpringApplication.run(DemoApplication.class, "--spring.main.lazy-initialization=" + lazy);
            long started = System.nanoTime();
            context.getBean(ProductCatalog.class);
            long used = System.nanoTime();

            boolean slowStart = (started - start) / 1_000_000 >= 1500;
            boolean slowFirstUse = (used - started) / 1_000_000 >= 400;
            System.out.println("lazy=" + lazy + " | khởi động thêm 1,5 giây: " + slowStart
                    + " | lần dùng đầu chờ nửa giây: " + slowFirstUse);
            context.close();
        }
    }
}

class Slow {
    Slow() {
        try { Thread.sleep(500); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}

@Component class ProductCatalog extends Slow { }
@Component class ProvinceList extends Slow { }
@Component class ReportTemplates extends Slow { }
```

**Kết quả:**

```text
lazy=false | khởi động thêm 1,5 giây: true | lần dùng đầu chờ nửa giây: false
lazy=true | khởi động thêm 1,5 giây: false | lần dùng đầu chờ nửa giây: true
```

Thời gian không biến mất. Nó **chuyển từ bạn sang khách hàng đầu tiên**.

### 4.2. Cái giá đắt nhất: lỗi lộ muộn

`PaymentService` cần một bean không tồn tại. Bình thường ứng dụng từ chối khởi động. Bật lazy thì sao?

```properties
# application.properties
spring.main.lazy-initialization=true
```

```java
// PaymentGateway.java
package com.example.demo;

public interface PaymentGateway { }
```

```java
// PaymentController.java
package com.example.demo;

import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class PaymentController {

    public PaymentController(PaymentGateway gateway) { }

    @PostMapping("/pay")
    public String pay() {
        return "ok";
    }
}
```

```java
// HomeController.java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HomeController {
    @GetMapping("/")
    public String home() {
        return "Trang chủ chạy ngon lành";
    }
}
```

```console
$ curl localhost:8080/
Trang chủ chạy ngon lành
$ curl -X POST localhost:8080/pay
{"timestamp":"2026-12-25T19:54:35.632Z","status":500,"error":"Internal Server Error","path":"/pay"}
```

Trang chủ chạy, màn hình báo `Started`, mọi người tưởng đã ổn. Cho tới khi có khách bấm thanh toán và nhận lỗi `500`.

> [!WARNING]
> Đây là lý do Spring Boot **không bật lazy mặc định**, và cũng là lý do không nên bật nó ở môi trường thật chỉ để khởi động nhanh hơn vài giây.

### 4.3. Bảng tổng kết

| | Eager (mặc định) | Lazy |
| :--- | :--- | :--- |
| Khởi động | Chậm hơn | Nhanh hơn |
| Request đầu tiên | Nhanh | Chậm |
| Thiếu bean, cấu hình sai | Báo ngay khi khởi động | Báo khi có người dùng tới |
| Bộ nhớ lúc mới chạy | Dùng đủ ngay | Ít hơn, rồi **tăng dần**. Dễ tưởng là đủ RAM trong khi không đủ |

### 4.4. Nên dùng ở đâu?

| Tình huống | Nên |
| :--- | :--- |
| Chạy trên máy lúc viết code, muốn khởi động lại nhanh | Bật lazy toàn bộ trong `application-dev.properties` |
| Một bean nặng, hiếm khi dùng, ví dụ xuất báo cáo năm | `@Lazy` riêng bean đó |
| Máy chủ thật | Giữ mặc định |
| Khởi động chậm | Tìm nguyên nhân trước: đo bằng `/actuator/startup`, xem [bài giám sát](../advanced/10-monitoring-and-deployment.md) |

---

## 5. `@Lazy` ở chỗ tiêm

Ở mục 2.2, `Gym` kéo `BoxingCoach` dậy. Muốn `Gym` tạo ngay mà `BoxingCoach` vẫn ngủ, hãy đặt `@Lazy` ở **tham số**:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Lazy;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        Gym gym = SpringApplication.run(DemoApplication.class, args).getBean(Gym.class);
        System.out.println("--- đã khởi động xong ---");
        gym.train();
        gym.train();
    }
}

@Component
@Lazy
class BoxingCoach {
    BoxingCoach() { System.out.println("tạo BoxingCoach"); }
    String workout() { return "Đấm bao cát"; }
}

@Component
class Gym {
    private final BoxingCoach coach;

    Gym(@Lazy BoxingCoach coach) {
        this.coach = coach;
        System.out.println("Gym nhận: " + (coach.getClass() == BoxingCoach.class ? "đồ thật" : "đồ thế thân"));
    }

    void train() { System.out.println(coach.workout()); }
}
```

**Kết quả:**

```text
Gym nhận: đồ thế thân
--- đã khởi động xong ---
tạo BoxingCoach
Đấm bao cát
Đấm bao cát
```

Spring đưa cho `Gym` một **proxy**, tức là đồ thế thân trông giống hệt `BoxingCoach`. Lần đầu có ai gọi phương thức, proxy mới đi lấy đồ thật rồi chuyển lời.

```mermaid
sequenceDiagram
    participant G as Gym
    participant P as Proxy của BoxingCoach
    participant B as BoxingCoach thật
    Note over G,P: Khởi động: Gym chỉ cầm proxy
    G->>P: workout() lần đầu
    P->>B: tạo rồi gọi workout()
    B-->>G: "Đấm bao cát"
    G->>P: workout() lần sau
    P->>B: gọi thẳng, không tạo lại
```

Phải có `@Lazy` ở **cả hai nơi**. Nếu class `BoxingCoach` không lazy thì Spring vẫn tạo nó lúc khởi động như mọi bean khác.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. `@Lazy` phá vòng tròn

`A` cần `B`, `B` cần `A`. Đặt `@Lazy` ở một bên thì chạy được, vì một bên chỉ nhận proxy:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Lazy;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args).getBean(OrderService.class).place();
    }
}

@Component
class OrderService {
    private final CustomerService customers;
    OrderService(CustomerService customers) { this.customers = customers; }
    void place() { customers.addPoint(); }
    int count() { return 7; }
}

@Component
class CustomerService {
    private final OrderService orders;
    CustomerService(@Lazy OrderService orders) { this.orders = orders; }
    void addPoint() { System.out.println("Cộng điểm, đã có " + orders.count() + " đơn"); }
}
```

**Kết quả:**

```text
Cộng điểm, đã có 7 đơn
```

Đây là **băng cá nhân**, không phải thuốc. Dùng khi cần chạy được ngay hôm nay, rồi quay lại tách phần chung như [bài 1, mục 13.3](./01-constructor-injection.md#133-khó-gỡ-vòng-tròn).

### 6.2. `@Lazy` trên `@Configuration` và `@Bean`

- Trên một phương thức `@Bean`: riêng bean đó lazy.
- Trên class `@Configuration`: **mọi** `@Bean` bên trong đều lazy.

### 6.3. Bean lazy có được đóng khi tắt ứng dụng không?

Có, nếu nó **đã từng được tạo**. Chưa tạo thì không có gì để đóng, `@PreDestroy` không chạy. Xem [bài 7](./07-bean-lifecycle.md).

### 6.4. Tác vụ hẹn giờ và lazy

Bật lazy toàn bộ thì bean chỉ có `@Scheduled` **không ai gọi tới**, nên có nguy cơ không bao giờ được tạo. Spring Boot đã tự chừa ra các bean có `@Scheduled`, nhưng bean **tự mở kết nối hay tự nghe hàng đợi trong constructor** thì không. Những bean đó cần `@Lazy(false)`.

### 6.5. Kiểm thử

Test với `@SpringBootTest` chạy chậm vì tạo mọi bean. Bật lazy riêng cho test giúp chỉ tạo bean mà test đó dùng: `@SpringBootTest(properties = "spring.main.lazy-initialization=true")`. Nhưng hãy giữ lại ít nhất **một** test chạy không lazy, để bắt lỗi thiếu bean.

---

## 7. Đoán kết quả

### 7.1. Tạo theo thứ tự nào?

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Lazy;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        System.out.println("---");
        context.getBean(Menu.class);
    }
}

@Component @Lazy
class Chef { Chef() { System.out.println("Chef"); } }

@Component @Lazy
class Menu { Menu(Chef chef, Table table) { System.out.println("Menu"); } }

@Component
class Table { Table() { System.out.println("Table"); } }
```

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
Table
---
Chef
Menu
```

`Table` không lazy nên có từ đầu. Khi cần `Menu`, Spring tạo `Chef` rồi tới `Menu`, còn `Table` lấy cái đã có.

</details>

### 7.2. `@Lazy` có tác dụng không?

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Lazy;
import org.springframework.stereotype.Component;

import java.util.List;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
        System.out.println("---");
    }
}

@Component @Lazy
class YogaCoach { YogaCoach() { System.out.println("YogaCoach"); } }

@Component
class Schedule {
    Schedule(List<YogaCoach> coaches) { System.out.println("Schedule có " + coaches.size()); }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
YogaCoach
Schedule có 1
---
```

Không. `Schedule` tạo ngay và cần **danh sách**, nên mọi bean trong danh sách phải có mặt. Muốn hoãn thì nhận `ObjectProvider<YogaCoach>`.

</details>

---

## 8. Ví dụ tổng hợp

Trang quản trị của một cửa hàng. Xem đơn hàng thì ai cũng dùng, còn **xuất báo cáo năm** phải nạp một mẫu rất nặng mà mỗi tháng dùng một lần. Chỉ hoãn đúng phần nặng đó:

```java
// ReportEngine.java
package com.example.demo;

import org.springframework.context.annotation.Lazy;
import org.springframework.stereotype.Component;

@Component
@Lazy
public class ReportEngine {

    public ReportEngine() {
        System.out.println("Nạp 200 mẫu báo cáo (nặng)...");
    }

    public String export(int year) {
        return "bao-cao-" + year + ".pdf";
    }
}
```

```java
// OrderService.java
package com.example.demo;

import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class OrderService {
    public OrderService() {
        System.out.println("OrderService sẵn sàng");
    }

    public List<String> latest() {
        return List.of("Đơn 101", "Đơn 102");
    }
}
```

```java
// AdminController.java
package com.example.demo;

import org.springframework.context.annotation.Lazy;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
public class AdminController {

    private final OrderService orders;
    private final ReportEngine reports;

    public AdminController(OrderService orders, @Lazy ReportEngine reports) {
        this.orders = orders;
        this.reports = reports;
    }

    @GetMapping("/orders")
    public List<String> orders() {
        return orders.latest();
    }

    @PostMapping("/reports/{year}")
    public String report(@PathVariable int year) {
        return reports.export(year);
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
        SpringApplication.run(DemoApplication.class, args);
        System.out.println("--- đã khởi động xong ---");
    }
}
```

```console
$ curl localhost:8080/orders
["Đơn 101","Đơn 102"]
$ curl -X POST localhost:8080/reports/2026
bao-cao-2026.pdf
$ curl -X POST localhost:8080/reports/2025
bao-cao-2025.pdf
```

**Cửa sổ chạy ứng dụng in ra:**

```text
OrderService sẵn sàng
--- đã khởi động xong ---
Nạp 200 mẫu báo cáo (nặng)...
```

Phần nặng chỉ nạp một lần, ở lần xuất đầu tiên. `OrderService` vẫn được tạo và kiểm tra từ lúc khởi động như thường.

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Dán `@Lazy` mà bean vẫn tạo lúc khởi động | Có bean eager nhận nó | Thêm `@Lazy` ở tham số nơi nhận |
| Khởi động êm, request đầu báo `500` thiếu bean | Đã bật lazy toàn bộ | Tắt lazy ở môi trường thật |
| Request đầu tiên sau khi triển khai rất chậm | Lazy, hoặc kết nối chưa mở sẵn | Tắt lazy, gọi thử vài địa chỉ trước khi nhận khách |
| Bộ lắng nghe tự mở kết nối không chạy | Lazy toàn bộ nên không ai tạo nó | `@Lazy(false)` |
| `getClass()` của phụ thuộc ra tên lạ có `$$SpringCGLIB$$` | Đó là proxy của `@Lazy` | Bình thường, đừng so sánh bằng `getClass()` |

---

## 10. Tóm tắt nhanh

- Mặc định: **mọi** bean singleton được tạo lúc khởi động.
- `@Lazy` trên class: tới lúc có người cần mới tạo, và vẫn chỉ tạo một lần.
- Bean eager nhận bean lazy thì bean lazy **bị kéo dậy theo**. Muốn hoãn thật thì thêm `@Lazy` ở chỗ tiêm.
- Toàn ứng dụng: `spring.main.lazy-initialization=true`, chừa ra bằng `@Lazy(false)`.
- Được: khởi động nhanh. Mất: request đầu chậm, **lỗi lộ muộn**, bộ nhớ tăng dần.
- Dùng khi viết code trên máy, hoặc cho một bean nặng hiếm dùng. Máy chủ thật thì giữ mặc định.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Dự đoán rồi chạy

Có ba bean: `A` (thường), `B` (`@Lazy`), `C` (thường, constructor nhận `B`). Khi khởi động xong, bean nào đã được tạo?

<details>
<summary><b>Xem đáp án</b></summary>

**Cả ba.** `C` là eager và cần `B`, nên `B` bị tạo theo.

</details>

### 11.2. Vừa: Lazy chỉ khi viết code

Cấu hình sao cho: chạy với profile `dev` thì lazy toàn bộ, chạy bình thường thì không. In ra trạng thái hiện tại.

```text
--- đã khởi động xong ---
```

<details>
<summary><b>Gợi ý</b></summary>

Tạo thêm file `application-dev.properties`. Bật profile bằng `--spring.profiles.active=dev`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```properties
# application-dev.properties
spring.main.lazy-initialization=true
```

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
        System.out.println("--- đã khởi động xong ---");
    }
}

@Component
class HeavyService {
    HeavyService() { System.out.println("tạo HeavyService"); }
}
```

Chạy với `--spring.profiles.active=dev`:

Chạy bình thường:

**Kết quả:**

```text
tạo HeavyService
--- đã khởi động xong ---
```

</details>

### 11.3. Khó: Tự viết một "phiếu hẹn"

Không dùng `@Lazy`, hãy viết class `Lazily<T>` nhận một `Supplier<T>`, chỉ gọi supplier **đúng một lần** ở lần `get()` đầu tiên, kể cả khi nhiều thread cùng gọi. Thử với 4 thread:

```text
chưa ai cần
nạp mẫu báo cáo
nhận mẫu
nhận mẫu
nhận mẫu
nhận mẫu
```

<details>
<summary><b>Gợi ý</b></summary>

Đây chính là việc proxy của `@Lazy` làm bên trong. Nhớ lại **double-checked locking** với `volatile` trong [bài volatile và atomic](../../java-core/multithreading/03-volatile-and-atomic.md).

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import java.util.Collections;
import java.util.List;
import java.util.concurrent.Callable;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;
import java.util.function.Supplier;

public class DemoApplication {
    public static void main(String[] args) throws Exception {
        Lazily<String> report = new Lazily<>(() -> {
            System.out.println("nạp mẫu báo cáo");
            return "mẫu";
        });
        System.out.println("chưa ai cần");

        try (var pool = Executors.newFixedThreadPool(4)) {
            List<Callable<String>> jobs = Collections.nCopies(4, report::get);
            for (Future<String> result : pool.invokeAll(jobs)) {
                System.out.println("nhận " + result.get());
            }
        }
    }
}

class Lazily<T> {
    private final Supplier<T> supplier;
    private volatile T value;

    Lazily(Supplier<T> supplier) {
        this.supplier = supplier;
    }

    T get() {
        T result = value;
        if (result == null) {
            synchronized (this) {
                result = value;
                if (result == null) {
                    value = result = supplier.get();
                }
            }
        }
        return result;
    }
}
```

</details>

---

## 12. Câu hỏi ôn tập

### Mặc định

<details>
<summary><b>Câu 1:</b> Bean singleton mặc định được tạo khi nào?</summary>

Ngay lúc khởi động ứng dụng, trước khi nhận request đầu tiên.

</details>

<details>
<summary><b>Câu 2:</b> Bean không ai dùng có được tạo không?</summary>

Có, nếu không lazy. Bốn huấn luyện viên đều được tạo dù chỉ dùng một.

</details>

<details>
<summary><b>Câu 3:</b> Tạo hết từ đầu có lợi gì?</summary>

Thiếu bean hay cấu hình sai lộ ra ngay lúc khởi động, và request đầu tiên không phải chờ.

</details>

<details>
<summary><b>Câu 4:</b> Làm sao tự kiểm chứng bean được tạo lúc nào?</summary>

In tên class trong constructor: `System.out.println(getClass().getSimpleName())`.

</details>

### `@Lazy` trên một bean

<details>
<summary><b>Câu 5:</b> <code>@Lazy</code> trên class làm gì?</summary>

Hoãn việc tạo bean tới khi có người cần: một bean khác nhận nó, hoặc ai đó gọi `getBean`.

</details>

<details>
<summary><b>Câu 6:</b> Bean lazy lấy ra hai lần thì tạo mấy object?</summary>

Một. Lazy vẫn là singleton, chỉ tạo muộn hơn.

</details>

<details>
<summary><b>Câu 7:</b> Bean lazy bị một bean eager nhận qua constructor thì sao?</summary>

Nó được tạo ngay lúc khởi động, vì bean eager cần có nó.

</details>

<details>
<summary><b>Câu 8:</b> Làm sao để bean eager không kéo bean lazy dậy?</summary>

Đặt thêm `@Lazy` ở tham số constructor nơi nhận. Spring sẽ đưa vào một proxy.

</details>

<details>
<summary><b>Câu 9:</b> Chỉ đặt <code>@Lazy</code> ở tham số, class không lazy thì sao?</summary>

Class vẫn được tạo lúc khởi động như mọi singleton khác. Cần cả hai chỗ.

</details>

<details>
<summary><b>Câu 10:</b> Tiêm <code>List&lt;YogaCoach&gt;</code> vào bean eager, các coach đều lazy. Có hoãn được không?</summary>

Không, danh sách cần object thật. Dùng `ObjectProvider<YogaCoach>` để hoãn.

</details>

### Lazy toàn bộ

<details>
<summary><b>Câu 11:</b> Bật lazy cho cả ứng dụng bằng cách nào?</summary>

`spring.main.lazy-initialization=true` trong `application.properties`.

</details>

<details>
<summary><b>Câu 12:</b> Khi đó controller được tạo lúc nào?</summary>

Khi có request đầu tiên tới địa chỉ của nó.

</details>

<details>
<summary><b>Câu 13:</b> Bật lazy toàn bộ mà muốn một bean vẫn tạo sớm?</summary>

Dán `@Lazy(false)` lên bean đó.

</details>

<details>
<summary><b>Câu 14:</b> Bean không ai gọi tới trong suốt thời gian chạy thì sao, khi bật lazy toàn bộ?</summary>

Không bao giờ được tạo.

</details>

<details>
<summary><b>Câu 15:</b> Bật lazy riêng cho lúc viết code thế nào?</summary>

Đặt dòng cấu hình trong `application-dev.properties` rồi chạy với profile `dev`.

</details>

### Đánh đổi

<details>
<summary><b>Câu 16:</b> Lazy có làm tổng công việc ít đi không?</summary>

Với bean được dùng thì không, chỉ dời sang lần dùng đầu. Chỉ tiết kiệm thật với bean không bao giờ dùng.

</details>

<details>
<summary><b>Câu 17:</b> Nhược điểm nguy hiểm nhất của lazy toàn bộ?</summary>

Lỗi thiếu bean hay cấu hình sai không lộ khi khởi động, mà lộ khi khách dùng tới chức năng đó.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao bộ nhớ là một rủi ro của lazy?</summary>

Lúc mới chạy dùng ít, sau tăng dần khi bean được tạo. Dễ cấp thiếu RAM mà không biết.

</details>

<details>
<summary><b>Câu 19:</b> Có nên bật lazy trên máy chủ thật để khởi động nhanh hơn không?</summary>

Thường là không. Nên tìm nguyên nhân khởi động chậm trước.

</details>

<details>
<summary><b>Câu 20:</b> Khi nào <code>@Lazy</code> cho một bean là hợp lý?</summary>

Bean nặng và hiếm dùng, như bộ xuất báo cáo năm.

</details>

### Proxy và vòng tròn

<details>
<summary><b>Câu 21:</b> Proxy là gì trong trường hợp này?</summary>

Object thế thân trông giống bean thật, lần đầu bị gọi mới lấy bean thật rồi chuyển lời gọi.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao <code>getClass()</code> của phụ thuộc lại ra tên có <code>$$SpringCGLIB$$</code>?</summary>

Vì đó là class proxy do Spring sinh ra lúc chạy, là class con của class thật.

</details>

<details>
<summary><b>Câu 23:</b> <code>@Lazy</code> giúp phá vòng tròn thế nào?</summary>

Một bên chỉ nhận proxy, không cần bean kia có trước, nên tạo được cả hai.

</details>

<details>
<summary><b>Câu 24:</b> Vì sao gọi cách đó là băng cá nhân?</summary>

Hai class vẫn dính vào nhau. Thiết kế đúng là tách phần chung ra class thứ ba.

</details>

<details>
<summary><b>Câu 25:</b> Class <code>final</code> có làm proxy kiểu này được không?</summary>

Không, vì proxy là class con của class thật. Khi đó nên tiêm qua interface.

</details>

### Chi tiết

<details>
<summary><b>Câu 26:</b> <code>@Lazy</code> trên class <code>@Configuration</code> có tác dụng gì?</summary>

Mọi `@Bean` trong class đó đều lazy.

</details>

<details>
<summary><b>Câu 27:</b> Bean lazy chưa từng được tạo thì <code>@PreDestroy</code> có chạy khi tắt không?</summary>

Không, vì không có object nào để dọn.

</details>

<details>
<summary><b>Câu 28:</b> Bean tự mở kết nối trong constructor gặp vấn đề gì khi bật lazy toàn bộ?</summary>

Không ai gọi thì nó không được tạo, nên không bao giờ mở kết nối. Cần `@Lazy(false)`.

</details>

<details>
<summary><b>Câu 29:</b> Dùng lazy trong test có lợi gì và cần chú ý gì?</summary>

Test chạy nhanh hơn vì chỉ tạo bean cần dùng. Vẫn nên giữ một test không lazy để bắt lỗi thiếu bean.

</details>

<details>
<summary><b>Câu 30:</b> Ứng dụng khởi động chậm, nên làm gì trước khi nghĩ tới lazy?</summary>

Đo xem bean nào chậm, ví dụ qua `/actuator/startup`, rồi sửa đúng chỗ đó.

</details>

---

| [« Bài 4: Qualifier và Primary](./04-qualifier-and-primary.md) | [Về đầu trang](#bài-5-khi-nào-cần-mới-tạo-lazy-initialization) | [Bài 6: Bean Scopes »](./06-bean-scopes.md) |
| :--- | :---: | ---: |
