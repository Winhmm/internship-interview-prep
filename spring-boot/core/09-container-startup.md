# Bài 9: Bên trong lúc khởi động (Container Startup)

> **Spring Boot · Core · Bài 9/11**
>
> Bạn bấm Run, vài giây sau màn hình báo `Started`. Trong vài giây đó Spring đã làm rất nhiều việc theo một trình tự chặt chẽ. Bài này mở nắp máy ra xem: **bản thiết kế** của bean, hai loại "thợ" được phép can thiệp, và chỗ đúng để đặt code cần chạy một lần lúc khởi động.

**Sau bài này bạn sẽ nắm được:**

- [x] Kể lại sáu chặng từ `main` tới `Started`
- [x] Phân biệt `BeanDefinition` (bản thiết kế) và bean (thành phẩm)
- [x] Dùng `CommandLineRunner`, `ApplicationRunner`, `ApplicationReadyEvent` đúng việc
- [x] Tự viết một `BeanPostProcessor` nhỏ và hiểu vì sao `@Transactional` chạy được
- [x] Đọc các dòng log khởi động và tìm chỗ chậm

**Bản đồ bài học:**

```mermaid
mindmap
  root((Khởi động))
    Bản thiết kế
      BeanDefinition
      Quét và đọc Bean
    Hai loại thợ
      BeanFactoryPostProcessor
      BeanPostProcessor
      Proxy sinh ra ở đây
    Chạy một lần
      CommandLineRunner
      ApplicationRunner
      ApplicationReadyEvent
    Quan sát
      Log
      debug
      Đo chỗ chậm
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đừng cố thuộc tên class. Hãy nhớ **trình tự xây nhà**: vẽ, duyệt bản vẽ, xây, hoàn thiện, khai trương.
> 2. Khi dạy, chạy ví dụ tổng ở mục 1 trước, để cả lớp thấy thứ tự in ra, rồi mới giảng từng chặng.
> 3. Phần hai loại "thợ" là kiến thức để **hiểu**, hiếm khi phải viết. Riêng runner thì tuần nào bạn cũng có thể dùng.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 7: Lifecycle](./07-bean-lifecycle.md), [Bài 8: Java Config](./08-java-config.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Sáu chặng từ main tới Started](#1-sáu-chặng-từ-main-tới-started)
2. [BeanDefinition: bản thiết kế](#2-beandefinition-bản-thiết-kế)
3. [Hai loại thợ được can thiệp](#3-hai-loại-thợ-được-can-thiệp)
4. [Chạy code một lần khi khởi động](#4-chạy-code-một-lần-khi-khởi-động)
5. [Những chi tiết hay bị hỏi](#5-những-chi-tiết-hay-bị-hỏi)
6. [Đoán kết quả](#6-đoán-kết-quả)
7. [Ví dụ tổng hợp](#7-ví-dụ-tổng-hợp)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

FitZone mở chi nhánh hai. Việc xây dựng đi theo đúng trình tự:

1. **Khảo sát** xem đất ở đâu, điện nước thế nào.
2. **Vẽ bản thiết kế** cho từng phòng. Chưa có viên gạch nào cả, chỉ có giấy.
3. **Kiến trúc sư duyệt**, sửa trực tiếp trên giấy: "Phòng yoga rộng thêm hai mét". Sửa trên giấy thì rẻ.
4. **Xây từng phòng** theo bản vẽ đã duyệt.
5. **Đội hoàn thiện** đi qua từng phòng vừa xây xong: sơn tường, gắn khóa. Đôi khi họ lắp thêm một **cánh cửa từ** bên ngoài, ai vào cũng phải quẹt thẻ, mà phòng bên trong không hề biết.
6. **Khai trương**: cắt băng, phát tờ rơi, đón khách.

Người phát tờ rơi mà tới từ lúc còn đang xây thì khách tới chỉ thấy đống gạch.

![Sáu chặng xây chi nhánh: khảo sát, vẽ, duyệt, xây, hoàn thiện, khai trương](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/09-story.png)

Đối chiếu sang Spring:

- Bản thiết kế là **`BeanDefinition`**.
- Kiến trúc sư duyệt giấy là **`BeanFactoryPostProcessor`**.
- Đội hoàn thiện là **`BeanPostProcessor`**. Cánh cửa từ là **proxy**.
- Cắt băng khai trương là **runner** và **`ApplicationReadyEvent`**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`BeanDefinition`** | Bản mô tả một bean: class nào, scope gì, có lazy không | Bản vẽ trên giấy |
| **`BeanFactoryPostProcessor`** | Sửa **bản mô tả** trước khi tạo bean | Kiến trúc sư duyệt bản vẽ |
| **`BeanPostProcessor`** | Can thiệp vào **từng bean** vừa tạo | Đội hoàn thiện |
| **Runner** | Đoạn code chạy một lần khi container đã sẵn sàng | Cắt băng khai trương |
| **`refresh()`** | Phương thức trung tâm, chạy hết các chặng tạo bean | Cả quá trình xây dựng |
| **Seed data** | Dữ liệu mẫu nạp sẵn để thử | Đồ trưng bày ngày đầu |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 4 | Biết trình tự khởi động, dùng runner để nạp dữ liệu mẫu |
| **Lần hai** | 5, 6 | Đọc log, tìm chỗ khởi động chậm |
| **Khi ôn phỏng vấn** | 2, 3 | Giải thích `BeanDefinition`, hai loại post processor, vì sao proxy tồn tại |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Sáu chặng từ `main` tới `Started`

```mermaid
flowchart TD
    A["1. Đọc cấu hình: application.properties, tham số, biến môi trường"] --> B["2. Tạo container, chọn loại web hay không"]
    B --> C["3. Quét package, đọc @Bean, ghi BeanDefinition"]
    C --> D["4. BeanFactoryPostProcessor sửa bản mô tả"]
    D --> E["5. Tạo mọi bean singleton, BeanPostProcessor đi qua từng cái"]
    E --> F["6. Mở cổng web, chạy runner, báo sẵn sàng"]
```

Thay vì tin sơ đồ, hãy đặt một dòng in vào từng chặng:

```java
// DemoApplication.java
package com.example.demo;

import jakarta.annotation.PostConstruct;
import org.springframework.beans.factory.config.BeanFactoryPostProcessor;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.context.event.ApplicationReadyEvent;
import org.springframework.boot.web.server.context.WebServerInitializedEvent;
import org.springframework.context.annotation.Bean;
import org.springframework.context.event.EventListener;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        System.out.println("main bắt đầu");
        SpringApplication.run(DemoApplication.class, args);
        System.out.println("run() trả về, main kết thúc");
    }

    @Bean
    static BeanFactoryPostProcessor architect() {
        return factory -> System.out.println("chặng 4: có bản mô tả coach chưa? " + factory.containsBeanDefinition("coach"));
    }

    @Bean
    CommandLineRunner opening() {
        return args -> System.out.println("chặng 6: runner chạy");
    }

    @EventListener
    void webReady(WebServerInitializedEvent event) {
        System.out.println("chặng 6: cổng web đã mở");
    }

    @EventListener(ApplicationReadyEvent.class)
    void ready() {
        System.out.println("chặng 6: ApplicationReadyEvent");
    }
}

@Component
class Coach {
    Coach() { System.out.println("chặng 5: constructor"); }

    @PostConstruct
    void init() { System.out.println("chặng 5: @PostConstruct"); }
}
```

**Kết quả:**

```text
main bắt đầu
chặng 4: có bản mô tả coach chưa? true
chặng 5: constructor
chặng 5: @PostConstruct
chặng 6: cổng web đã mở
chặng 6: runner chạy
chặng 6: ApplicationReadyEvent
run() trả về, main kết thúc
```

Đọc từ trên xuống, bạn có nguyên câu chuyện. Hai điều đáng nhớ:

- Ở chặng 4, bản mô tả của `coach` **đã có**, nhưng constructor **chưa chạy**.
- Runner chạy khi cổng web **đã mở**. `run()` chỉ trả về sau khi mọi runner xong.

---

## 2. `BeanDefinition`: bản thiết kế

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Trước khi tạo bất kỳ object nào, Spring ghi lại một danh sách mô tả. Xem thử:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.config.BeanDefinition;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.ConfigurableApplicationContext;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Lazy;
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Component;

import java.time.Clock;
import java.util.List;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        ConfigurableApplicationContext context = SpringApplication.run(DemoApplication.class, args);
        for (String name : List.of("swimCoach", "waterCup", "clock")) {
            BeanDefinition definition = context.getBeanFactory().getBeanDefinition(name);
            System.out.printf("%-10s scope=%-10s lazy=%-6s từ phương thức=%s%n", name,
                    definition.isPrototype() ? "prototype" : "singleton",
                    definition.isLazyInit(), definition.getFactoryMethodName());
        }
    }

    @Bean
    Clock clock() { return Clock.systemDefaultZone(); }
}

@Component
@Lazy
class SwimCoach { }

@Component
@Scope("prototype")
class WaterCup { }
```

**Kết quả:**

```text
swimCoach  scope=singleton  lazy=true   từ phương thức=null
waterCup   scope=prototype  lazy=false  từ phương thức=null
clock      scope=singleton  lazy=false  từ phương thức=clock
```

Mọi nhãn bạn học từ bài 2 tới giờ (`@Lazy`, `@Scope`, `@Primary`...) cuối cùng đều thành **một dòng trong bản mô tả** này. Vì mô tả tách khỏi object, Spring mới biết trước ai cần ai, để tạo theo đúng thứ tự.

---

## 3. Hai loại thợ được can thiệp

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 3.1. `BeanFactoryPostProcessor`: sửa bản vẽ

Chạy một lần, **trước** khi bean được tạo. Ví dụ biến mọi bean có tên kết thúc bằng `Report` thành lazy:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.config.BeanFactoryPostProcessor;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
        System.out.println("đã khởi động");
    }

    @Bean
    static BeanFactoryPostProcessor lazyReports() {
        return factory -> {
            for (String name : factory.getBeanDefinitionNames()) {
                if (name.endsWith("Report")) {
                    factory.getBeanDefinition(name).setLazyInit(true);
                }
            }
        };
    }
}

@Component
class YearReport { YearReport() { System.out.println("tạo YearReport"); } }

@Component
class Cashier { Cashier() { System.out.println("tạo Cashier"); } }
```

**Kết quả:**

```text
tạo Cashier
đã khởi động
```

`YearReport` không có `@Lazy` mà vẫn không được tạo. Phương thức `@Bean` này phải `static`, để Spring lấy được nó **trước khi** tạo class cấu hình.

Bạn đã dùng một `BeanFactoryPostProcessor` có sẵn mà không biết: chính nó thay `${shop.name}` trong `@Value` bằng giá trị thật.

### 3.2. `BeanPostProcessor`: đội hoàn thiện

Chạy với **từng bean**, hai lần: trước và sau `@PostConstruct`. Nó được quyền **trả về một object khác** thay cho bean gốc. Đây là chỗ mọi phép màu của Spring diễn ra.

Tự viết một cái: class nào có nhãn `@Timed` thì mỗi lần gọi phương thức sẽ in thời gian chạy.

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.config.BeanPostProcessor;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import java.lang.reflect.Proxy;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        PriceService service = SpringApplication.run(DemoApplication.class, args).getBean(PriceService.class);
        System.out.println("giá: " + service.priceOf("trà"));
        System.out.println("đúng class của mình không? " + (service instanceof RealPriceService));
    }
}

@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@interface Timed { }

interface PriceService { int priceOf(String item); }

@Component
@Timed
class RealPriceService implements PriceService {
    public int priceOf(String item) { return 20_000; }
}

@Component
class TimedPostProcessor implements BeanPostProcessor {

    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) {
        if (!bean.getClass().isAnnotationPresent(Timed.class)) {
            return bean;                                             // không liên quan thì trả lại nguyên vẹn
        }
        return Proxy.newProxyInstance(bean.getClass().getClassLoader(), bean.getClass().getInterfaces(),
                (proxy, method, args) -> {
                    long start = System.nanoTime();
                    try {
                        return method.invoke(bean, args);            // gọi object thật
                    } finally {
                        boolean fast = System.nanoTime() - start < 1_000_000_000L;
                        System.out.println("[Timed] " + beanName + "." + method.getName() + (fast ? " nhanh" : " chậm"));
                    }
                });
    }
}
```

**Kết quả:**

```text
[Timed] realPriceService.priceOf nhanh
giá: 20000
đúng class của mình không? false
```

`service` **không phải** `RealPriceService` nữa. Nó là proxy đứng phía trước, đúng như cánh cửa từ trong câu chuyện.

`@Transactional`, `@Async`, `@Cacheable`, AOP đều hoạt động **y hệt cách này**: một `BeanPostProcessor` có sẵn của Spring thấy nhãn, rồi trả về proxy. Nhờ vậy bạn trả lời được ba câu phỏng vấn:

| Câu hỏi | Trả lời |
| :--- | :--- |
| Vì sao gọi `this.save()` thì `@Transactional` không chạy? | `this` là object thật, không đi qua cửa từ |
| Vì sao tự `new` service thì `@Transactional` không chạy? | Object đó chưa từng qua tay đội hoàn thiện |
| Vì sao trong `@PostConstruct` thì chưa có transaction? | Proxy được tạo **sau** `@PostConstruct` |

```mermaid
flowchart LR
    A[constructor] --> B[tiêm phụ thuộc] --> C[postProcess Before] --> D["@PostConstruct"] --> E["postProcess After: tạo proxy"] --> F[Bean đưa cho nơi khác]
```

![Hai loại thợ: một loại sửa bản vẽ trước khi xây, một loại hoàn thiện từng phòng sau khi xây](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/09-processors.png)

---

## 4. Chạy code một lần khi khởi động

### 4.1. `CommandLineRunner` và `ApplicationRunner`

Mọi thứ đã sẵn sàng, bạn muốn nạp dữ liệu mẫu, kiểm tra một điều gì đó, hoặc viết hẳn một chương trình dòng lệnh. Khai báo bean kiểu runner:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.ApplicationRunner;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.core.annotation.Order;

import java.util.List;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }

    @Bean
    @Order(1)
    CommandLineRunner seedProducts() {
        return args -> System.out.println("1. nạp sản phẩm mẫu, tham số thô: " + List.of(args));
    }

    @Bean
    @Order(2)
    ApplicationRunner checkArguments() {
        return args -> {
            System.out.println("2. có --reset không? " + args.containsOption("reset"));
            System.out.println("   file = " + args.getOptionValues("file"));
            System.out.println("   còn lại = " + args.getNonOptionArgs());
        };
    }
}
```

Chạy với `--reset --file=khach.csv gap`:

**Kết quả:**

```text
1. nạp sản phẩm mẫu, tham số thô: [--reset, --file=khach.csv, gap]
2. có --reset không? true
   file = [khach.csv]
   còn lại = [gap]
```

| | `CommandLineRunner` | `ApplicationRunner` |
| :--- | :--- | :--- |
| Nhận gì | `String...` thô | `ApplicationArguments` đã tách sẵn |
| Dùng khi | Không cần tham số | Cần đọc `--ten=gia-tri` |

Nhiều runner thì xếp bằng `@Order`. Runner **ném ngoại lệ** thì ứng dụng **dừng lại**.

### 4.2. Đặt việc khởi động ở đâu cho đúng?

| Việc | Đặt ở | Vì sao |
| :--- | :--- | :--- |
| Kiểm tra cấu hình của riêng một bean | `@PostConstruct` | Sai thì dừng sớm nhất |
| Nạp dữ liệu mẫu, cần transaction | `ApplicationRunner` | Mọi proxy đã sẵn sàng |
| Báo cho hệ thống khác biết mình đã chạy | `ApplicationReadyEvent` | Chỉ phát khi **mọi runner đã xong** |
| Làm nóng cache, mất 30 giây | `ApplicationReadyEvent` kèm `@Async` | Không bắt khách chờ |
| Tạo bảng, đổi cấu trúc database | Flyway | Có lịch sử, xem [bài Flyway](../data/10-flyway-migrations.md) |

### 4.3. Chỉ nạp dữ liệu mẫu trên máy của mình

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Profile;
import org.springframework.stereotype.Component;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
        System.out.println("sẵn sàng");
    }
}

@Component
class ProductStore {
    private final Map<String, Integer> prices = new ConcurrentHashMap<>();
    int count() { return prices.size(); }
    void save(String name, int price) { prices.put(name, price); }
}

@Component
@Profile("dev")
class SeedData implements ApplicationRunner {
    private final ProductStore store;

    SeedData(ProductStore store) { this.store = store; }

    @Override
    public void run(ApplicationArguments args) {
        if (store.count() > 0) {
            return;                                 // đã có dữ liệu thì thôi
        }
        store.save("Trà sữa", 30_000);
        store.save("Cà phê", 25_000);
        System.out.println("đã nạp " + store.count() + " sản phẩm mẫu");
    }
}
```

Chạy với `--spring.profiles.active=dev`:

**Kết quả:**

```text
đã nạp 2 sản phẩm mẫu
sẵn sàng
```

Hai lớp bảo vệ: `@Profile("dev")` để không bao giờ chạy ở máy chủ thật, và `count() > 0` để chạy lại không bị nhân đôi.

---

## 5. Những chi tiết hay bị hỏi

### 5.1. Đọc log khởi động

```text
Starting DemoApplication using Java 21 with PID 4821
No active profile set, falling back to 1 default profile: "default"
Tomcat initialized with port 8080 (http)
Root WebApplicationContext: initialization completed in 812 ms
Tomcat started on port 8080 (http) with context path '/'
Started DemoApplication in 1.9 seconds (process running for 2.2)
```

- Dòng hai: **đang chạy profile nào**. Quên bật `prod` là thấy ngay ở đây.
- `initialization completed`: thời gian của chặng 3 tới chặng 5.
- Con số trong `Started` chưa tính thời gian chạy runner.

### 5.2. Vì sao bean này có mà bean kia không?

Chạy với `--debug`, Spring Boot in **báo cáo điều kiện**: từng auto-configuration được bật hay bị bỏ qua, vì lý do gì. Học cách đọc ở [bài 10](./10-custom-starter.md).

### 5.3. Tìm chỗ khởi động chậm

Thêm `BufferingApplicationStartup`, Spring ghi lại thời gian từng bước. Đoạn dưới tự tìm bean chậm nhất:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.context.metrics.buffering.BufferingApplicationStartup;
import org.springframework.boot.context.metrics.buffering.StartupTimeline;
import org.springframework.stereotype.Component;

import java.util.Comparator;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication app = new SpringApplication(DemoApplication.class);
        BufferingApplicationStartup startup = new BufferingApplicationStartup(5000);
        app.setApplicationStartup(startup);
        app.run(args);

        startup.getBufferedTimeline().getEvents().stream()
                .filter(e -> e.getStartupStep().getName().equals("spring.beans.instantiate"))
                .max(Comparator.comparing(StartupTimeline.TimelineEvent::getDuration))
                .ifPresent(e -> e.getStartupStep().getTags().forEach(tag -> {
                    if (tag.getKey().equals("beanName")) {
                        System.out.println("bean chậm nhất: " + tag.getValue()
                                + ", hơn 700 ms: " + (e.getDuration().toMillis() > 700));
                    }
                }));
    }
}

@Component
class ProvinceList {
    ProvinceList() throws InterruptedException { Thread.sleep(800); }
}

@Component
class Cashier { }
```

**Kết quả:**

```text
bean chậm nhất: provinceList, hơn 700 ms: true
```

Có Actuator thì xem cùng dữ liệu này ở `/actuator/startup`.

### 5.4. Tắt banner, đổi banner

Dòng chữ `Spring` to đùng lúc khởi động đổi được: đặt file `banner.txt` vào `src/main/resources`, hoặc tắt bằng `spring.main.banner-mode=off`.

### 5.5. Chương trình không phải web

Không có starter web thì Spring chạy hết runner rồi **tự thoát**. Có starter web nhưng muốn chạy như chương trình dòng lệnh thì đặt `spring.main.web-application-type=none`.

---

## 6. Đoán kết quả

### 6.1. Thứ tự nào?

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.context.event.ContextRefreshedEvent;
import org.springframework.context.event.EventListener;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
        System.out.println("D");
    }

    @Bean
    CommandLineRunner runner() {
        System.out.println("A");
        return args -> System.out.println("C");
    }
}

@Component
class Coach {
    @EventListener(ContextRefreshedEvent.class)
    void refreshed() { System.out.println("B"); }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
A
B
C
D
```

`A` in khi Spring **tạo** bean runner (chặng 5). `B` in khi mọi bean đã tạo xong. `C` là lúc runner **thật sự chạy**. `D` in khi `run()` trả về. Tạo runner và chạy runner là hai việc khác nhau.

</details>

### 6.2. Dòng cuối có in không?

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
        System.out.println("sẵn sàng");
    }

    @Bean
    CommandLineRunner broken() {
        return args -> {
            System.out.println("bắt đầu nạp");
            throw new IllegalStateException("file hỏng");
        };
    }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
bắt đầu nạp
```

Không. Runner lỗi làm cả ứng dụng dừng, kể cả khi mọi bean đều ổn và cổng web đã mở. Việc không quan trọng thì nhớ bọc `try catch`.

</details>

---

## 7. Ví dụ tổng hợp

Một công cụ dòng lệnh: đọc danh sách khách từ tham số, bỏ dòng sai, in thống kê, và **trả mã thoát** để máy chủ CI biết thành công hay thất bại.

```java
// CustomerImporter.java
package com.example.demo;

import org.springframework.stereotype.Component;

import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

@Component
public class CustomerImporter {

    public record Result(List<String> accepted, List<String> rejected) { }

    public Result run(List<String> lines) {
        Map<Boolean, List<String>> parts = lines.stream()
                .collect(Collectors.partitioningBy(line -> line.contains("@")));
        return new Result(parts.get(true), parts.get(false));
    }
}
```

```java
// ImportRunner.java
package com.example.demo;

import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.boot.ExitCodeGenerator;
import org.springframework.stereotype.Component;

import java.util.List;

@Component
public class ImportRunner implements ApplicationRunner, ExitCodeGenerator {

    private final CustomerImporter importer;
    private int exitCode;

    public ImportRunner(CustomerImporter importer) {
        this.importer = importer;
    }

    @Override
    public void run(ApplicationArguments args) {
        List<String> lines = args.getNonOptionArgs();
        if (lines.isEmpty()) {
            System.out.println("Cách dùng: [--strict] email1 email2 ...");
            exitCode = 2;
            return;
        }
        CustomerImporter.Result result = importer.run(lines);
        System.out.println("Nhận " + result.accepted().size() + ", bỏ " + result.rejected());
        if (args.containsOption("strict") && !result.rejected().isEmpty()) {
            exitCode = 1;
        }
    }

    @Override
    public int getExitCode() {
        return exitCode;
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
        int code = SpringApplication.exit(SpringApplication.run(DemoApplication.class, args));
        System.out.println("mã thoát: " + code);
        System.exit(code);
    }
}
```

Không có tham số:

**Kết quả:**

```text
Cách dùng: [--strict] email1 email2 ...
mã thoát: 2
```

Với `an@shop.vn chi`:

**Kết quả:**

```text
Nhận 1, bỏ [chi]
mã thoát: 0
```

Thêm `--strict`:

**Kết quả:**

```text
Nhận 1, bỏ [chi]
mã thoát: 1
```

Mã thoát 0 nghĩa là thành công, khác 0 là thất bại. Lệnh `java -jar tool.jar ... && ./buoc-tiep-theo.sh` dựa vào đúng con số này.

---

## 8. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Dữ liệu mẫu nhân đôi mỗi lần chạy | Runner không kiểm tra đã có hay chưa | Kiểm tra `count()`, hoặc dùng Flyway |
| Dữ liệu mẫu xuất hiện trên máy chủ thật | Runner không có `@Profile` | `@Profile("dev")` |
| Ứng dụng tắt ngay sau khi khởi động | Không có starter web, runner xong là hết việc | Đúng thiết kế. Cần chạy mãi thì thêm web hoặc `spring.main.keep-alive=true` |
| `Bean ... is not eligible for getting processed by all BeanPostProcessors` | `BeanPostProcessor` phụ thuộc vào bean thường, khiến bean đó được tạo quá sớm | Đừng tiêm service vào `BeanPostProcessor`, dùng `ObjectProvider` |
| `@Transactional` không chạy trong `@PostConstruct` | Proxy chưa có | Dời sang `ApplicationRunner` |
| Cảnh báo về phương thức `@Bean` không `static` | Trả về `BeanFactoryPostProcessor` | Thêm `static` |

---

## 9. Tóm tắt nhanh

- Trình tự: **đọc cấu hình, tạo container, ghi bản mô tả, sửa bản mô tả, tạo bean, mở cổng và chạy runner**.
- `BeanDefinition` là bản vẽ, bean là thành phẩm.
- `BeanFactoryPostProcessor` sửa **bản vẽ**. `BeanPostProcessor` can thiệp **từng bean**, và là nơi sinh ra proxy.
- Code chạy một lần: `CommandLineRunner` hoặc `ApplicationRunner`. Runner lỗi là ứng dụng dừng.
- `ApplicationReadyEvent` phát khi mọi thứ, kể cả runner, đã xong.
- Dữ liệu mẫu: luôn có `@Profile` và kiểm tra trùng.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Lời chào khi khởi động

Viết runner in "Quán An mở cửa với N món", trong đó N lấy từ bean `Menu`.

```text
Quán An mở cửa với 3 món
```

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.stereotype.Component;

import java.util.List;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }

    @Bean
    CommandLineRunner greeting(Menu menu) {
        return args -> System.out.println("Quán An mở cửa với " + menu.items().size() + " món");
    }
}

@Component
class Menu {
    List<String> items() { return List.of("trà", "cà phê", "bánh"); }
}
```

Runner là một bean, nên phương thức `@Bean` nhận phụ thuộc qua tham số như bình thường.

</details>

### 10.2. Vừa: Liệt kê bean của mình

Viết runner in tên mọi bean có class nằm trong package `com.example`, xếp theo bảng chữ cái, không tính các bean cấu hình.

```text
barista
beanPrinter
cashier
```

<details>
<summary><b>Gợi ý</b></summary>

Tiêm `ApplicationContext`. `getBeanDefinitionNames()` cho tên, `getType(name)` cho class mà không cần tạo bean.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.Configuration;
import org.springframework.stereotype.Component;

import java.util.Arrays;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

@Component
class Cashier { }

@Component
class Barista { }

@Component
class BeanPrinter implements ApplicationRunner {
    private final ApplicationContext context;

    BeanPrinter(ApplicationContext context) { this.context = context; }

    @Override
    public void run(ApplicationArguments args) {
        Arrays.stream(context.getBeanDefinitionNames())
                .filter(name -> {
                    Class<?> type = context.getType(name);
                    return type != null && type.getPackageName().startsWith("com.example")
                            && context.findAnnotationOnBean(name, Configuration.class) == null;
                })
                .sorted()
                .forEach(System.out::println);
    }
}
```

</details>

### 10.3. Khó: Nhãn `@Retry` của riêng bạn

Viết `BeanPostProcessor` để bean có nhãn `@Retry(3)` trên class được tự gọi lại khi ném ngoại lệ, tối đa 3 lần. Thử với `BankApi` lỗi hai lần đầu:

```text
lần 1 lỗi: mạng chập chờn
lần 2 lỗi: mạng chập chờn
đã chuyển 50000
```

<details>
<summary><b>Gợi ý</b></summary>

- Dùng `Proxy.newProxyInstance` như mục 3.2, `BankApi` phải là interface.
- Gọi bằng reflection thì ngoại lệ gốc bị bọc trong `InvocationTargetException`, lấy ra bằng `getCause()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.config.BeanPostProcessor;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Proxy;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        BankApi bank = SpringApplication.run(DemoApplication.class, args).getBean(BankApi.class);
        System.out.println(bank.transfer(50_000));
    }
}

@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@interface Retry { int value(); }

interface BankApi { String transfer(int amount); }

@Component
@Retry(3)
class UnstableBank implements BankApi {
    private int calls;

    public String transfer(int amount) {
        if (++calls < 3) {
            throw new IllegalStateException("mạng chập chờn");
        }
        return "đã chuyển " + amount;
    }
}

@Component
class RetryPostProcessor implements BeanPostProcessor {

    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) {
        Retry retry = bean.getClass().getAnnotation(Retry.class);
        if (retry == null) {
            return bean;
        }
        return Proxy.newProxyInstance(bean.getClass().getClassLoader(), bean.getClass().getInterfaces(),
                (proxy, method, args) -> {
                    for (int attempt = 1; ; attempt++) {
                        try {
                            return method.invoke(bean, args);
                        } catch (InvocationTargetException e) {
                            System.out.println("lần " + attempt + " lỗi: " + e.getCause().getMessage());
                            if (attempt == retry.value()) {
                                throw e.getCause();
                            }
                        }
                    }
                });
    }
}
```

Trong dự án thật đừng tự viết: Spring Framework 7 có sẵn `@Retryable`, bật bằng `@EnableResilientMethods`. Và hãy nhớ, chuyển tiền mà thử lại thì phải bảo đảm **không chuyển hai lần**, xem [tính idempotent](../web/03-api-design-in-practice.md).

</details>

---

## 11. Câu hỏi ôn tập

### Trình tự

<details>
<summary><b>Câu 1:</b> Kể các chặng chính từ <code>main</code> tới <code>Started</code>.</summary>

Đọc cấu hình, tạo container, quét và ghi bản mô tả bean, sửa bản mô tả, tạo bean, mở cổng web và chạy runner.

</details>

<details>
<summary><b>Câu 2:</b> <code>BeanDefinition</code> là gì?</summary>

Bản mô tả một bean: class, scope, có lazy không, tạo bằng phương thức nào. Chưa phải object.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao Spring cần bản mô tả trước khi tạo bean?</summary>

Để biết ai cần ai và tạo theo đúng thứ tự, đồng thời cho phép sửa trước khi tạo.

</details>

<details>
<summary><b>Câu 4:</b> Constructor của bean chạy trước hay sau <code>BeanFactoryPostProcessor</code>?</summary>

Sau. Lúc post processor đó chạy, mới chỉ có bản mô tả.

</details>

<details>
<summary><b>Câu 5:</b> Cổng web mở trước hay sau khi runner chạy?</summary>

Trước. Runner chạy khi máy chủ web đã sẵn sàng.

</details>

### Hai loại post processor

<details>
<summary><b>Câu 6:</b> <code>BeanFactoryPostProcessor</code> làm gì?</summary>

Sửa bản mô tả bean trước khi tạo, ví dụ đặt một nhóm bean thành lazy.

</details>

<details>
<summary><b>Câu 7:</b> <code>BeanPostProcessor</code> làm gì?</summary>

Can thiệp vào từng bean vừa được tạo, có thể trả về object khác thay thế, ví dụ proxy.

</details>

<details>
<summary><b>Câu 8:</b> Ví dụ <code>BeanFactoryPostProcessor</code> có sẵn trong Spring?</summary>

Bộ thay `${...}` trong `@Value` bằng giá trị cấu hình thật.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao phương thức <code>@Bean</code> trả về <code>BeanFactoryPostProcessor</code> phải là <code>static</code>?</summary>

Để Spring lấy được nó mà không phải tạo class cấu hình quá sớm.

</details>

<details>
<summary><b>Câu 10:</b> <code>@Transactional</code> hoạt động nhờ loại post processor nào?</summary>

`BeanPostProcessor`: thấy nhãn thì trả về proxy có mở và đóng transaction.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao gọi <code>this.save()</code> không có transaction?</summary>

`this` là object thật, lời gọi không đi qua proxy.

</details>

<details>
<summary><b>Câu 12:</b> Proxy được tạo trước hay sau <code>@PostConstruct</code>?</summary>

Sau, ở bước `postProcessAfterInitialization`.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao không nên tiêm service vào <code>BeanPostProcessor</code>?</summary>

Service đó sẽ bị tạo quá sớm, trước khi đủ post processor, nên có thể mất proxy.

</details>

### Runner và sự kiện

<details>
<summary><b>Câu 14:</b> <code>CommandLineRunner</code> khác <code>ApplicationRunner</code> thế nào?</summary>

Cái đầu nhận `String...` thô, cái sau nhận `ApplicationArguments` đã tách `--ten=gia-tri`.

</details>

<details>
<summary><b>Câu 15:</b> Nhiều runner thì chạy theo thứ tự nào?</summary>

Theo `@Order`, số nhỏ trước.

</details>

<details>
<summary><b>Câu 16:</b> Runner ném ngoại lệ thì sao?</summary>

Ứng dụng dừng lại, dù mọi bean đã tạo xong.

</details>

<details>
<summary><b>Câu 17:</b> <code>ApplicationReadyEvent</code> phát lúc nào?</summary>

Sau khi mọi runner chạy xong, ứng dụng sẵn sàng nhận khách.

</details>

<details>
<summary><b>Câu 18:</b> Nạp dữ liệu mẫu cần transaction thì đặt ở đâu?</summary>

Trong runner, không đặt trong `@PostConstruct`.

</details>

<details>
<summary><b>Câu 19:</b> Hai điều cần có ở runner nạp dữ liệu mẫu?</summary>

`@Profile("dev")` để không chạy ở máy chủ thật, và kiểm tra đã có dữ liệu chưa.

</details>

<details>
<summary><b>Câu 20:</b> Việc khởi động mất 30 giây nhưng không gấp thì làm sao?</summary>

Lắng nghe `ApplicationReadyEvent` và chạy nền bằng `@Async`.

</details>

<details>
<summary><b>Câu 21:</b> Đổi cấu trúc bảng lúc khởi động có nên viết bằng runner không?</summary>

Không. Dùng Flyway để có lịch sử và chạy đúng một lần.

</details>

### Quan sát

<details>
<summary><b>Câu 22:</b> Dòng log nào cho biết đang chạy profile nào?</summary>

`The following 1 profile is active: "dev"`, hoặc `No active profile set` khi không bật.

</details>

<details>
<summary><b>Câu 23:</b> Muốn biết vì sao một auto-configuration không bật thì làm gì?</summary>

Chạy với `--debug` rồi đọc báo cáo điều kiện.

</details>

<details>
<summary><b>Câu 24:</b> Tìm bean khởi động chậm bằng cách nào?</summary>

Dùng `BufferingApplicationStartup`, hoặc xem `/actuator/startup`.

</details>

<details>
<summary><b>Câu 25:</b> Ứng dụng không có starter web thì sau khi khởi động sẽ thế nào?</summary>

Chạy xong runner là tự thoát, vì không còn thread nào giữ lại.

</details>

<details>
<summary><b>Câu 26:</b> Viết công cụ dòng lệnh trả mã thoát bằng cách nào?</summary>

Runner thực hiện `ExitCodeGenerator`, rồi `System.exit(SpringApplication.exit(context))`.

</details>

<details>
<summary><b>Câu 27:</b> Mã thoát khác 0 để làm gì?</summary>

Báo cho script hoặc CI biết chương trình thất bại, để dừng các bước sau.

</details>

### Chi tiết

<details>
<summary><b>Câu 28:</b> Tạo runner và chạy runner khác nhau chỗ nào?</summary>

Tạo là lúc phương thức `@Bean` được gọi, cùng lúc với các bean khác. Chạy là sau khi container sẵn sàng.

</details>

<details>
<summary><b>Câu 29:</b> <code>refresh()</code> là gì?</summary>

Phương thức trung tâm của container, thực hiện từ ghi bản mô tả cho tới tạo xong mọi singleton.

</details>

<details>
<summary><b>Câu 30:</b> Đổi hoặc tắt banner thế nào?</summary>

Đặt `banner.txt` trong `src/main/resources`, hoặc `spring.main.banner-mode=off`.

</details>

---

| [« Bài 8: Java Config](./08-java-config.md) | [Về đầu trang](#bài-9-bên-trong-lúc-khởi-động-container-startup) | [Bài 10: Auto-configuration và Starter »](./10-custom-starter.md) |
| :--- | :---: | ---: |
