# Bài 8: Khai báo bean bằng tay (@Configuration & @Bean)

> **Spring Boot · Core · Bài 8/11**
>
> `@Component` rất tiện, nhưng bạn phải **sửa được class** mới dán nhãn lên được. Còn class nằm trong thư viện thì sao? Muốn tạo hai object từ cùng một class với cấu hình khác nhau thì sao? Câu trả lời là `@Bean`: bạn tự viết cách tạo object, rồi giao kết quả cho Spring quản lý.

**Sau bài này bạn sẽ nắm được:**

- [x] Viết class `@Configuration` với các phương thức `@Bean`
- [x] Biết khi nào dùng `@Component`, khi nào dùng `@Bean`
- [x] Đưa một class của thư viện vào Spring, kèm cấu hình lấy từ file
- [x] Giải thích vì sao gọi phương thức `@Bean` hai lần vẫn ra một object
- [x] Chia cấu hình ra nhiều file cho gọn

**Bản đồ bài học:**

```mermaid
mindmap
  root((Java Config))
    Cách viết
      Configuration
      Bean
      Tên bean
      Tham số
    Khi nào dùng
      Class thư viện
      Nhiều bản
      Có điều kiện
    Phía sau
      CGLIB
      proxyBeanMethods
      Bẫy Component
    Tổ chức
      Chia file
      Import
      Profile
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đọc một phương thức `@Bean` như đọc **công thức nấu ăn**: tên món là tên phương thức, nguyên liệu là tham số, thành phẩm là giá trị trả về.
> 2. Khi dạy, bắt đầu từ câu hỏi: "Làm sao dán `@Component` lên một class nằm trong file `.jar`?"
> 3. Mở một dự án có sẵn, tìm thư mục `config`. Gần như dự án nào cũng có, và giờ bạn đọc được nó.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 2: Component Scanning](./02-component-scanning.md), [Bài 4: Qualifier](./04-qualifier-and-primary.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Viết bean đầu tiên bằng tay](#1-viết-bean-đầu-tiên-bằng-tay)
2. [Vì sao cần @Bean? Ba tình huống thật](#2-vì-sao-cần-bean-ba-tình-huống-thật)
3. [@Component hay @Bean?](#3-component-hay-bean)
4. [Gọi phương thức @Bean hai lần thì ra mấy object?](#4-gọi-phương-thức-bean-hai-lần-thì-ra-mấy-object)
5. [Những chi tiết hay bị hỏi](#5-những-chi-tiết-hay-bị-hỏi)
6. [Chia cấu hình cho gọn](#6-chia-cấu-hình-cho-gọn)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Ví dụ tổng hợp](#8-ví-dụ-tổng-hợp)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quản lý FitZone có hai cách bổ sung người và đồ vào sổ.

**Nhân viên nhà** thì đeo thẻ tên. Đi điểm danh là thấy, ghi vào sổ ngay.

**Máy chạy bộ thuê ngoài** thì khác. Nó là hàng của hãng, không ai được dán thẻ hay khoan đục gì lên đó. Hơn nữa nó tới dạng thùng: phải lắp chân, chỉnh tốc độ tối đa, cắm điện mới dùng được. Quản lý viết sẵn một **tờ hướng dẫn lắp đặt**: "Lấy máy trong thùng, chỉnh tốc độ 12, đặt tên là *máy khởi động*". Ai làm theo tờ đó xong thì ghi cái máy vào sổ.

Cũng loại máy ấy, phòng tập lắp **hai cái**: một cái tối đa 12 cho người mới, một cái tối đa 20 cho vận động viên. Hai tờ hướng dẫn, một loại máy.

![Nhân viên đeo thẻ được điểm danh, còn máy thuê ngoài thì phải có tờ hướng dẫn lắp đặt](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/08-story.png)

Đối chiếu sang Spring:

- Nhân viên đeo thẻ là class của bạn có **`@Component`**.
- Máy của hãng là class trong **thư viện**.
- Tờ hướng dẫn là **phương thức `@Bean`**. Tập giấy hướng dẫn là class **`@Configuration`**.
- Tên ghi trên tờ hướng dẫn là **tên bean**, mặc định là tên phương thức.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **`@Configuration`** | Nhãn cho class chứa các công thức tạo bean | Tập giấy hướng dẫn |
| **`@Bean`** | Nhãn cho phương thức tạo ra một bean | Một tờ hướng dẫn |
| **Third-party class** | Class của thư viện, bạn không sửa được | Máy của hãng |
| **CGLIB** | Thư viện sinh class con lúc đang chạy | Người giám sát đứng chặn trước tập giấy |
| **`proxyBeanMethods`** | Công tắc bật tắt người giám sát đó | Có thuê giám sát hay không |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Viết được `@Bean` cho class thư viện, chọn đúng giữa hai cách |
| **Lần hai** | 4, 6 | Hiểu vì sao gọi hai lần vẫn một object, chia file cấu hình |
| **Khi ôn phỏng vấn** | 5 | Trả lời câu hỏi về CGLIB, lite mode, ghi đè bean |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Viết bean đầu tiên bằng tay

### 1.1. Ba bước

1. Tạo class có `@Configuration`.
2. Viết phương thức có `@Bean`, trả về object cần tạo.
3. Tiêm nó vào nơi cần, y như mọi bean khác.

`SwimCoach` lần này **cố tình không có** `@Component`, để giả làm class của thư viện:

```java
// Coach.java
package com.example.demo;

public interface Coach {
    String dailyWorkout();
}
```

```java
// SwimCoach.java
package com.example.demo;

public class SwimCoach implements Coach {

    public SwimCoach() {
        System.out.println("tạo SwimCoach");
    }

    @Override
    public String dailyWorkout() {
        return "Bơi ếch 500 m";
    }
}
```

```java
// config/SportConfig.java
package com.example.demo.config;

import com.example.demo.Coach;
import com.example.demo.SwimCoach;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class SportConfig {

    @Bean
    public Coach swimCoach() {
        return new SwimCoach();
    }
}
```

```java
// DemoController.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class DemoController {

    private final Coach coach;

    public DemoController(@Qualifier("swimCoach") Coach coach) {
        this.coach = coach;
    }

    @GetMapping("/workout")
    public String workout() {
        return coach.dailyWorkout();
    }
}
```

**Cửa sổ chạy ứng dụng in ra:**

```text
tạo SwimCoach
```

```console
$ curl localhost:8080/workout
Bơi ếch 500 m
```

Tên bean là **tên phương thức**: `swimCoach`. Đó là thứ ghi trong `@Qualifier`. (Ở đây chỉ có một `Coach` nên bỏ `@Qualifier` đi vẫn chạy.)

### 1.2. Đặt tên khác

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
        System.out.println(context.containsBean("aquatic"));
        System.out.println(context.containsBean("swimCoach"));
    }

    @Bean("aquatic")
    SwimCoach swimCoach() {
        return new SwimCoach();
    }
}

class SwimCoach { }
```

**Kết quả:**

```text
true
false
```

Đặt tên riêng thì tên phương thức **không còn** là tên bean. Ví dụ này cũng cho thấy `@Bean` viết ngay trong `DemoApplication` được, vì `@SpringBootApplication` bao gồm cả `@Configuration`. Với dự án thật, nên tách ra class riêng trong package `config`.

### 1.3. Bean cần bean khác

Khai báo thứ cần dùng ở **tham số**. Spring tìm bean và đưa vào, theo đúng luật của constructor:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

class Pool { final int meters; Pool(int meters) { this.meters = meters; } }

class SwimCoach {
    SwimCoach(Pool pool) { System.out.println("dạy ở hồ " + pool.meters + " m"); }
}

@Configuration
class SportConfig {

    @Bean
    Pool pool() {
        return new Pool(25);
    }

    @Bean
    SwimCoach swimCoach(Pool pool) {        // Spring đưa bean Pool vào đây
        return new SwimCoach(pool);
    }
}
```

**Kết quả:**

```text
dạy ở hồ 25 m
```

---

## 2. Vì sao cần `@Bean`? Ba tình huống thật

![Bảng chọn: class của mình thì Component, class thư viện hoặc cần nhiều bản thì Bean](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/08-component-vs-bean.png)

### 2.1. Class của thư viện

`java.time.Clock` là class có sẵn trong Java. Không ai dán `@Component` lên được. Nhưng nhiều service cần nó để lấy giờ hiện tại (và để test giả được giờ):

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.stereotype.Component;

import java.time.Clock;
import java.time.Instant;
import java.time.LocalTime;
import java.time.ZoneId;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        System.out.println(context.getBean(HappyHour.class).isOpen() ? "đang giảm giá" : "chưa tới giờ");
    }
}

@Configuration
class TimeConfig {
    @Bean
    Clock clock() {
        return Clock.fixed(Instant.parse("2026-12-26T10:30:00Z"), ZoneId.of("Asia/Ho_Chi_Minh"));   // 17:30 giờ Việt Nam
    }
}

@Component
class HappyHour {
    private final Clock clock;

    HappyHour(Clock clock) { this.clock = clock; }

    boolean isOpen() {
        int hour = LocalTime.now(clock).getHour();
        return hour >= 17 && hour < 19;
    }
}
```

**Kết quả:**

```text
đang giảm giá
```

Trong dự án thật bạn trả về `Clock.system(ZoneId.of("Asia/Ho_Chi_Minh"))`. Khi test thì đưa đồng hồ cố định như trên, muốn mấy giờ cũng được.

Những class hay được khai báo kiểu này: `PasswordEncoder`, `RestClient`, `ObjectMapper`, `S3Client` của AWS, `DataSource` thứ hai.

### 2.2. Nhiều bản từ một class

Một class, hai cấu hình, hai bean:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

class Treadmill {
    private final int maxSpeed;
    Treadmill(int maxSpeed) { this.maxSpeed = maxSpeed; }
    public String toString() { return "máy chạy tối đa " + maxSpeed + " km/h"; }
}

@Configuration
class GymConfig {
    @Bean
    Treadmill beginnerTreadmill() { return new Treadmill(12); }

    @Bean
    Treadmill proTreadmill() { return new Treadmill(20); }
}

@Component
class NewMember {
    NewMember(@Qualifier("beginnerTreadmill") Treadmill treadmill) {
        System.out.println("Người mới dùng " + treadmill);
    }
}
```

**Kết quả:**

```text
Người mới dùng máy chạy tối đa 12 km/h
```

`@Component` không làm được việc này, vì mỗi class chỉ dán được một nhãn.

### 2.3. Cần tính toán mới biết tạo cái gì

Đọc cấu hình rồi quyết định:

```properties
# application.properties
shop.storage=cloud
shop.bucket=anh-san-pham
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args).getBean(Storage.class).save("tra-sua.png");
    }
}

interface Storage { void save(String file); }

@Configuration
class StorageConfig {

    @Bean
    Storage storage(@Value("${shop.storage}") String type, @Value("${shop.bucket}") String bucket) {
        return switch (type) {
            case "cloud" -> file -> System.out.println("đưa " + file + " lên kho " + bucket);
            case "local" -> file -> System.out.println("lưu " + file + " vào ổ đĩa");
            default -> throw new IllegalArgumentException("shop.storage không hợp lệ: " + type);
        };
    }
}
```

**Kết quả:**

```text
đưa tra-sua.png lên kho anh-san-pham
```

---

## 3. `@Component` hay `@Bean`?

| | `@Component` | `@Bean` |
| :--- | :--- | :--- |
| Đặt trên | Class | Phương thức |
| Ai gọi `new` | Spring | **Bạn**, trong phương thức |
| Dùng cho class thư viện | Không | Có |
| Nhiều bean từ một class | Không | Có |
| Có thể viết `if`, đọc cấu hình trước khi tạo | Không | Có |
| Cần quét package | Có | Class `@Configuration` cần được quét, còn class kia thì không |
| Độ dài | Một nhãn | Thêm một phương thức |

Quy tắc: **class của mình thì `@Component`** (hoặc `@Service`, `@Repository`), **còn lại thì `@Bean`**.

> [!WARNING]
> Đừng làm **cả hai** cho cùng một class. Class có `@Component` mà lại có thêm `@Bean` trả về nó thì thành hai bean, và bạn gặp lại lỗi `required a single bean, but 2 were found`.

---

## 4. Gọi phương thức `@Bean` hai lần thì ra mấy object?

### 4.1. Một thí nghiệm bất ngờ

`oven()` được gọi trực tiếp từ hai phương thức khác. Đọc như Java thường thì phải có **hai** cái lò:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

class Oven { Oven() { System.out.println("mua một cái lò"); } }
class Bread { Bread(Oven oven) { } }
class Cake { Cake(Oven oven) { } }

@Configuration
class KitchenConfig {

    @Bean
    Oven oven() { return new Oven(); }

    @Bean
    Bread bread() { return new Bread(oven()); }

    @Bean
    Cake cake() { return new Cake(oven()); }
}
```

**Kết quả:**

```text
mua một cái lò
```

Chỉ **một** cái lò. Spring đã can thiệp.

### 4.2. Người giám sát đứng trước tập giấy

Khi khởi động, Spring sinh ra một **class con** của `KitchenConfig` bằng thư viện CGLIB, rồi dùng class con đó. Phương thức `oven()` trong class con đại khái như sau:

```java
@Override
Oven oven() {
    if (trong container đã có bean "oven") {
        return bean đó;
    }
    return super.oven();        // lần đầu mới chạy code của bạn
}
```

Kiểm chứng: in tên class thật của cấu hình.

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Configuration;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        Object config = context.getBean("kitchenConfig");
        System.out.println(config.getClass().getSimpleName());
        System.out.println("class cha: " + config.getClass().getSuperclass().getSimpleName());
    }
}

@Configuration
class KitchenConfig { }
```

**Kết quả:**

```text
KitchenConfig$$SpringCGLIB$$0
class cha: KitchenConfig
```

### 4.3. Bẫy: dùng `@Component` thay cho `@Configuration`

`@Bean` đặt trong class `@Component` vẫn tạo bean, nhưng **không có người giám sát**. Tài liệu gọi đây là **lite mode**. Cùng đoạn code trên, đổi đúng một nhãn:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

class Oven { Oven() { System.out.println("mua một cái lò"); } }
class Bread { Bread(Oven oven) { } }
class Cake { Cake(Oven oven) { } }

@Component
class KitchenConfig {

    @Bean
    Oven oven() { return new Oven(); }

    @Bean
    Bread bread() { return new Bread(oven()); }

    @Bean
    Cake cake() { return new Cake(oven()); }
}
```

**Kết quả:**

```text
mua một cái lò
mua một cái lò
mua một cái lò
```

**Ba** cái lò. Nếu đó là ba `DataSource` thì bạn có ba connection pool, và không hiểu vì sao MySQL hết kết nối.

> [!TIP]
> Cách viết **luôn đúng** trong mọi trường hợp: đừng gọi `oven()`, hãy nhận qua **tham số**: `Bread bread(Oven oven)`. Không phụ thuộc vào phép màu nào cả.

### 4.4. `proxyBeanMethods = false`

Đã luôn dùng tham số thì không cần người giám sát nữa. Tắt đi để khởi động nhanh hơn chút xíu:

```java
@Configuration(proxyBeanMethods = false)
public class KitchenConfig { ... }
```

Mở mã nguồn của Spring Boot, bạn sẽ thấy mọi class auto-configuration đều viết kiểu này.

---

## 5. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. `@Bean` nên trả về interface hay class cụ thể?

Trả về **class cụ thể nhất** bạn có. Spring dựa vào kiểu trả về để biết bean này là gì **trước khi** gọi phương thức. Trả về interface thì vài nơi hỏi theo class cụ thể có thể không thấy. Ngoại lệ: khi bạn cố tình giấu cách làm bên trong, như `Storage` ở mục 2.3.

### 5.2. Hai `@Bean` trùng tên

Mặc định Spring Boot **không cho ghi đè**:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

class Coach { }

@Configuration
class MorningConfig { @Bean Coach coach() { return new Coach(); } }

@Configuration
class EveningConfig { @Bean Coach coach() { return new Coach(); } }
```

**Ứng dụng không khởi động được:**

```text
***************************
APPLICATION FAILED TO START
***************************

Description:

The bean 'coach', defined in class path resource [com/example/demo/MorningConfig.class], could not be registered. A bean with that name has already been defined in class path resource [com/example/demo/EveningConfig.class] and overriding is disabled.

Action:

Consider renaming one of the beans or enabling overriding by setting spring.main.allow-bean-definition-overriding=true
```

Đổi tên một phương thức là xong. Đừng bật `allow-bean-definition-overriding` chỉ để hết lỗi: khi đó ai thắng là tùy thứ tự đọc.

### 5.3. `@Bean` kết hợp với nhãn khác

Các nhãn đã học đều đặt được lên phương thức `@Bean`: `@Primary`, `@Lazy`, `@Scope("prototype")`, `@Qualifier`, `@Order`, `@Profile`.

### 5.4. Phương thức `@Bean` có được `static` không?

Được, và có lúc **phải** `static`: khi bean trả về là `BeanFactoryPostProcessor`, vì nó cần có mặt trước cả class cấu hình. Gặp ở [bài 9](./09-container-startup.md).

### 5.5. Còn cấu hình bằng XML?

Trước Spring 3, mọi bean khai báo trong file XML. Dự án cũ vẫn còn, dạng:

```xml
<bean id="swimCoach" class="com.example.demo.SwimCoach"/>
```

Đọc hiểu là đủ. Dự án mới dùng Java config: có kiểm tra kiểu, IDE nhảy tới được, viết được `if`.

---

## 6. Chia cấu hình cho gọn

Dự án lớn không để một `AppConfig` dài 800 dòng. Mỗi mối quan tâm một file:

```text
com.example.demo.config
├── TimeConfig.java            Clock
├── StorageConfig.java         nơi lưu ảnh
├── HttpClientConfig.java      RestClient gọi ra ngoài
└── SecurityConfig.java        phân quyền
```

Chúng nằm trong vùng quét nên tự được nhận. Nằm ngoài vùng quét thì `@Import(TimeConfig.class)`.

Khác nhau giữa các môi trường thì dùng `@Profile` trên từng `@Bean` hoặc cả class:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Profile;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args).getBean(SmsSender.class).send("Chào An");
    }
}

interface SmsSender { void send(String text); }

@Configuration
class SmsConfig {

    @Bean
    @Profile("prod")
    SmsSender realSender() { return text -> System.out.println("[gửi thật] " + text); }

    @Bean
    @Profile("!prod")
    SmsSender consoleSender() { return text -> System.out.println("[chỉ in ra] " + text); }
}
```

Chạy bình thường:

**Kết quả:**

```text
[chỉ in ra] Chào An
```

Chạy với `--spring.profiles.active=prod`:

**Kết quả:**

```text
[gửi thật] Chào An
```

---

## 7. Đoán kết quả

### 7.1. Tên bean là gì?

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        System.out.println(String.join(", ", context.getBeanNamesForType(Coach.class)));
    }

    @Bean
    Coach getCoach() { return new Coach(); }

    @Bean(name = {"vip", "boss"})
    Coach vipCoach() { return new Coach(); }
}

@Component
class Coach { }
```

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
coach, getCoach, vip
```

Ba bean cùng kiểu: `coach` từ `@Component`, `getCoach` đúng nguyên tên phương thức (Spring **không** bỏ chữ `get`), và `vip`. `boss` chỉ là **tên phụ** của `vip`, không phải bean thứ tư.

</details>

### 7.2. In ra gì?

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.util.ArrayList;
import java.util.List;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        var context = SpringApplication.run(DemoApplication.class, args);
        NumberConfig config = context.getBean(NumberConfig.class);
        System.out.println(config.lucky() == config.lucky());
        System.out.println(new NumberConfig().lucky() == new NumberConfig().lucky());
    }
}

@Configuration
class NumberConfig {
    @Bean
    List<Integer> lucky() { return new ArrayList<>(List.of(7)); }
}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
true
false
```

Dòng đầu gọi qua class con do Spring sinh ra, nên hai lần đều ra bean có sẵn. Dòng sau bạn tự `new`, phương thức chạy như Java bình thường, mỗi lần một danh sách mới.

</details>

---

## 8. Ví dụ tổng hợp

Cửa hàng cần: mã hóa mật khẩu theo cấu hình, đồng hồ giờ Việt Nam, và hai bộ giới hạn số lần thử (đăng nhập thì chặt, gửi mã thì lỏng). Tất cả class dưới `library` coi như của người khác, không sửa được.

```properties
# application.properties
shop.login.max-attempts=3
shop.otp.max-attempts=5
```

```java
// library/AttemptLimiter.java
package com.example.demo.library;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class AttemptLimiter {

    private final int max;
    private final Map<String, Integer> used = new ConcurrentHashMap<>();

    public AttemptLimiter(int max) {
        this.max = max;
    }

    public boolean tryUse(String key) {
        return used.merge(key, 1, Integer::sum) <= max;
    }

    public int left(String key) {
        return Math.max(0, max - used.getOrDefault(key, 0));
    }
}
```

```java
// config/LimiterConfig.java
package com.example.demo.config;

import com.example.demo.library.AttemptLimiter;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration(proxyBeanMethods = false)
public class LimiterConfig {

    @Bean
    AttemptLimiter loginLimiter(@Value("${shop.login.max-attempts}") int max) {
        return new AttemptLimiter(max);
    }

    @Bean
    AttemptLimiter otpLimiter(@Value("${shop.otp.max-attempts}") int max) {
        return new AttemptLimiter(max);
    }
}
```

```java
// LoginController.java
package com.example.demo;

import com.example.demo.library.AttemptLimiter;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class LoginController {

    private final AttemptLimiter limiter;

    public LoginController(@Qualifier("loginLimiter") AttemptLimiter limiter) {
        this.limiter = limiter;
    }

    @PostMapping("/login")
    public ResponseEntity<String> login(@RequestParam String user, @RequestParam String password) {
        if (!limiter.tryUse(user)) {
            return ResponseEntity.status(HttpStatus.TOO_MANY_REQUESTS).body("Thử lại sau");
        }
        if (password.equals("dung-roi")) {
            return ResponseEntity.ok("Xin chào " + user);
        }
        return ResponseEntity.status(HttpStatus.UNAUTHORIZED).body("Sai mật khẩu, còn " + limiter.left(user) + " lần");
    }
}
```

```console
$ curl -X POST "localhost:8080/login?user=an&password=1"
Sai mật khẩu, còn 2 lần
$ curl -X POST "localhost:8080/login?user=an&password=2"
Sai mật khẩu, còn 1 lần
$ curl -X POST "localhost:8080/login?user=an&password=3"
Sai mật khẩu, còn 0 lần
$ curl -X POST "localhost:8080/login?user=an&password=dung-roi"
Thử lại sau
$ curl -X POST "localhost:8080/login?user=chi&password=dung-roi"
Xin chào chi
```

Hai bộ giới hạn từ **một** class, cấu hình lấy từ file, controller chọn bằng `@Qualifier`. Đây là dạng cấu hình bạn sẽ gặp nhiều nhất trong dự án thật.

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `required a single bean, but 2 were found` | Class vừa có `@Component` vừa có `@Bean` | Bỏ một trong hai |
| Có nhiều hơn một connection pool | `@Bean` gọi nhau trong class `@Component` | Dùng `@Configuration`, hoặc nhận qua tham số |
| `could not be registered. A bean with that name has already been defined` | Hai `@Bean` trùng tên | Đổi tên phương thức |
| `@Configuration class ... may not be final` | Class `final` thì CGLIB không kế thừa được | Bỏ `final`, hoặc `proxyBeanMethods = false` |
| Auto-configuration biến mất sau khi tự khai báo một bean | Spring Boot thấy bạn đã có nên nhường | Đúng thiết kế, xem [bài 10](./10-custom-starter.md) |
| Giá trị `@Value` là `null` trong `@Configuration` | Dùng field `@Value` trong phương thức `static` | Nhận `@Value` ở tham số |

---

## 10. Tóm tắt nhanh

- `@Configuration` là class chứa công thức, `@Bean` là một công thức. **Tên phương thức là tên bean.**
- Dùng `@Bean` khi: class của thư viện, cần nhiều bản, hoặc phải tính toán mới biết tạo gì.
- Bean cần bean khác: khai báo ở **tham số** phương thức.
- `@Configuration` được bọc bằng CGLIB nên gọi phương thức nhiều lần vẫn ra một object. Trong `@Component` thì **không** có điều đó.
- Trùng tên bean là lỗi khởi động.
- Chia cấu hình thành nhiều file nhỏ, khác môi trường thì `@Profile`.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Định dạng tiền

Khai báo bean `NumberFormat` theo kiểu Việt Nam (`Locale.of("vi", "VN")`), tiêm vào `PriceLabel` và in giá 1250000.

```text
1.250.000 đồng
```

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.stereotype.Component;

import java.text.NumberFormat;
import java.util.Locale;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

@Configuration
class FormatConfig {
    @Bean
    NumberFormat vietnameseNumber() {
        return NumberFormat.getInstance(Locale.of("vi", "VN"));
    }
}

@Component
class PriceLabel {
    PriceLabel(NumberFormat format) {
        System.out.println(format.format(1_250_000) + " đồng");
    }
}
```

`NumberFormat` **không an toàn** khi nhiều thread dùng chung. Trong dự án thật nên khai báo `@Scope("prototype")` và lấy qua `ObjectProvider`, hoặc tạo mới mỗi lần định dạng.

</details>

### 11.2. Vừa: Hai máy chủ gửi mail

Class `MailServer(String host, int port)` thuộc thư viện. Tạo hai bean: `marketing` (`mail1.shop.vn`, 25) là **mặc định**, và `invoice` (`mail2.shop.vn`, 587). `InvoiceService` dùng `invoice`, `NewsService` không ghi gì.

```text
Hóa đơn qua mail2.shop.vn
Bản tin qua mail1.shop.vn
```

<details>
<summary><b>Gợi ý</b></summary>

`@Primary` đặt được lên phương thức `@Bean`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Primary;
import org.springframework.stereotype.Service;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

record MailServer(String host, int port) { }

@Configuration
class MailConfig {
    @Bean
    @Primary
    MailServer marketing() { return new MailServer("mail1.shop.vn", 25); }

    @Bean
    MailServer invoice() { return new MailServer("mail2.shop.vn", 587); }
}

@Service
class InvoiceService {
    InvoiceService(@Qualifier("invoice") MailServer server) { System.out.println("Hóa đơn qua " + server.host()); }
}

@Service
class NewsService {
    NewsService(MailServer server) { System.out.println("Bản tin qua " + server.host()); }
}
```

</details>

### 11.3. Khó: Gắn thêm tính năng mà không sửa class cũ

`PriceApi` là interface, `SlowPriceApi` (mất 200 ms mỗi lần) là class của thư viện. Hãy khai báo bean `PriceApi` sao cho nơi dùng nhận được bản **có nhớ kết quả**: hỏi giá cùng một món lần hai thì không gọi `SlowPriceApi` nữa. Hỏi "trà", "trà", "bánh":

```text
  gọi máy chủ hỏi giá trà
trà = 15000
trà = 15000
  gọi máy chủ hỏi giá bánh
bánh = 20000
```

<details>
<summary><b>Gợi ý</b></summary>

Viết `CachedPriceApi` cũng thực hiện `PriceApi`, nhận một `PriceApi` khác ở constructor. Đây là mẫu **Decorator**. Trong `@Bean`, bọc cái này quanh cái kia.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        PriceApi api = SpringApplication.run(DemoApplication.class, args).getBean(PriceApi.class);
        for (String item : List.of("trà", "trà", "bánh")) {
            System.out.println(item + " = " + api.priceOf(item));
        }
    }
}

interface PriceApi { int priceOf(String item); }

class SlowPriceApi implements PriceApi {
    public int priceOf(String item) {
        System.out.println("  gọi máy chủ hỏi giá " + item);
        try { Thread.sleep(200); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        return item.length() * 5_000;
    }
}

class CachedPriceApi implements PriceApi {
    private final PriceApi target;
    private final Map<String, Integer> cache = new ConcurrentHashMap<>();

    CachedPriceApi(PriceApi target) { this.target = target; }

    public int priceOf(String item) { return cache.computeIfAbsent(item, target::priceOf); }
}

@Configuration
class PriceConfig {
    @Bean
    PriceApi priceApi() {
        return new CachedPriceApi(new SlowPriceApi());
    }
}
```

Nơi dùng chỉ biết `PriceApi`, không hay có lớp bọc. Chính Spring cũng dùng ý tưởng này cho `@Transactional` và `@Cacheable`, chỉ khác là lớp bọc được sinh tự động, xem [bài 11](./11-aop-in-depth.md).

</details>

---

## 12. Câu hỏi ôn tập

### Cách viết

<details>
<summary><b>Câu 1:</b> <code>@Configuration</code> và <code>@Bean</code> làm gì?</summary>

`@Configuration` đánh dấu class chứa công thức. `@Bean` đánh dấu phương thức tạo ra một bean.

</details>

<details>
<summary><b>Câu 2:</b> Tên bean mặc định của phương thức <code>@Bean</code> là gì?</summary>

Chính là tên phương thức. Phương thức `swimCoach()` cho bean `swimCoach`.

</details>

<details>
<summary><b>Câu 3:</b> Đặt tên khác bằng cách nào?</summary>

`@Bean("aquatic")`. Khi đó tên phương thức không còn là tên bean.

</details>

<details>
<summary><b>Câu 4:</b> Bean này cần bean kia thì viết thế nào?</summary>

Khai báo tham số: `SwimCoach swimCoach(Pool pool)`. Spring tìm và đưa vào.

</details>

<details>
<summary><b>Câu 5:</b> Phương thức <code>getCoach()</code> cho bean tên gì?</summary>

`getCoach`. Spring không bỏ chữ `get`.

</details>

<details>
<summary><b>Câu 6:</b> <code>@Bean</code> viết trong <code>DemoApplication</code> có được không?</summary>

Được, vì `@SpringBootApplication` bao gồm `@Configuration`. Nhưng nên tách ra package `config`.

</details>

### Khi nào dùng

<details>
<summary><b>Câu 7:</b> Vì sao không dán <code>@Component</code> lên <code>java.time.Clock</code>?</summary>

Đó là class có sẵn của Java, không sửa mã nguồn được. Phải khai báo bằng `@Bean`.

</details>

<details>
<summary><b>Câu 8:</b> Kể ba tình huống cần <code>@Bean</code>.</summary>

Class của thư viện, cần nhiều bean từ một class, và phải tính toán hoặc đọc cấu hình mới biết tạo gì.

</details>

<details>
<summary><b>Câu 9:</b> Class của chính mình thì dùng gì?</summary>

`@Component`, `@Service` hoặc `@Repository`, ngắn hơn.

</details>

<details>
<summary><b>Câu 10:</b> Tạo hai <code>Treadmill</code> với tốc độ khác nhau rồi chọn thế nào?</summary>

Viết hai phương thức `@Bean`, nơi dùng ghi `@Qualifier("proTreadmill")`.

</details>

<details>
<summary><b>Câu 11:</b> Một class vừa có <code>@Component</code> vừa được <code>@Bean</code> trả về thì sao?</summary>

Có hai bean cùng kiểu, nơi tiêm sẽ báo thừa bean.

</details>

<details>
<summary><b>Câu 12:</b> Kể vài class thư viện hay khai báo bằng <code>@Bean</code>.</summary>

`PasswordEncoder`, `RestClient`, `Clock`, `S3Client`.

</details>

### Phía sau

<details>
<summary><b>Câu 13:</b> Trong class <code>@Configuration</code>, gọi <code>oven()</code> hai lần thì ra mấy object?</summary>

Một. Spring bọc class bằng CGLIB, lần gọi sau trả về bean đã có.

</details>

<details>
<summary><b>Câu 14:</b> Đổi <code>@Configuration</code> thành <code>@Component</code> thì khác gì?</summary>

Không còn lớp bọc, mỗi lần gọi `oven()` là một object mới.

</details>

<details>
<summary><b>Câu 15:</b> Chế độ <code>@Bean</code> trong <code>@Component</code> gọi là gì?</summary>

Lite mode.

</details>

<details>
<summary><b>Câu 16:</b> Cách viết tránh hoàn toàn vấn đề trên?</summary>

Không gọi phương thức `@Bean` trực tiếp, mà nhận bean qua tham số.

</details>

<details>
<summary><b>Câu 17:</b> <code>proxyBeanMethods = false</code> nghĩa là gì?</summary>

Không tạo lớp bọc CGLIB. Khởi động nhanh hơn chút, nhưng các `@Bean` không được gọi lẫn nhau.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao class <code>@Configuration</code> không được <code>final</code>?</summary>

CGLIB phải tạo class con của nó, mà class `final` thì không kế thừa được.

</details>

<details>
<summary><b>Câu 19:</b> Tên class dạng <code>KitchenConfig$$SpringCGLIB$$0</code> là gì?</summary>

Class con do Spring sinh ra lúc chạy để bọc class cấu hình của bạn.

</details>

### Lỗi và tổ chức

<details>
<summary><b>Câu 20:</b> Hai <code>@Bean</code> trùng tên ở hai class cấu hình thì sao?</summary>

Ứng dụng không khởi động, vì Spring Boot mặc định cấm ghi đè bean.

</details>

<details>
<summary><b>Câu 21:</b> Có nên bật <code>allow-bean-definition-overriding</code> không?</summary>

Không. Bean nào thắng tùy thứ tự đọc, rất khó lường. Đổi tên là đủ.

</details>

<details>
<summary><b>Câu 22:</b> <code>@Bean</code> nên trả về kiểu gì?</summary>

Class cụ thể nhất có thể, vì Spring dựa vào kiểu trả về để biết bean là gì trước khi tạo.

</details>

<details>
<summary><b>Câu 23:</b> Chia cấu hình lớn ra sao?</summary>

Mỗi mối quan tâm một class trong package `config`: `TimeConfig`, `StorageConfig`, `SecurityConfig`.

</details>

<details>
<summary><b>Câu 24:</b> Class cấu hình nằm ngoài vùng quét thì làm gì?</summary>

`@Import(TimeConfig.class)`.

</details>

<details>
<summary><b>Câu 25:</b> Bean gửi SMS thật chỉ có ở môi trường thật thì viết thế nào?</summary>

Hai phương thức `@Bean`, một cái `@Profile("prod")`, một cái `@Profile("!prod")`.

</details>

### Chi tiết

<details>
<summary><b>Câu 26:</b> <code>@Primary</code>, <code>@Lazy</code>, <code>@Scope</code> có đặt được lên phương thức <code>@Bean</code> không?</summary>

Có, ý nghĩa giống khi đặt trên class `@Component`.

</details>

<details>
<summary><b>Câu 27:</b> Khi nào phương thức <code>@Bean</code> nên là <code>static</code>?</summary>

Khi trả về `BeanFactoryPostProcessor`, vì nó phải có mặt trước class cấu hình.

</details>

<details>
<summary><b>Câu 28:</b> Đọc giá trị cấu hình trong phương thức <code>@Bean</code> thế nào?</summary>

Nhận ở tham số: `@Value("${shop.bucket}") String bucket`, hoặc nhận class `@ConfigurationProperties`.

</details>

<details>
<summary><b>Câu 29:</b> <code>initMethod</code> và <code>destroyMethod</code> của <code>@Bean</code> dùng khi nào?</summary>

Khi class thư viện có phương thức mở và đóng riêng, ví dụ `connect` và `disconnect`.

</details>

<details>
<summary><b>Câu 30:</b> Java config hơn cấu hình XML ở điểm nào?</summary>

Trình biên dịch kiểm tra được kiểu, IDE nhảy tới và đổi tên được, viết được điều kiện và vòng lặp.

</details>

---

| [« Bài 7: Bean Lifecycle](./07-bean-lifecycle.md) | [Về đầu trang](#bài-8-khai-báo-bean-bằng-tay-configuration--bean) | [Bài 9: Bên trong lúc khởi động »](./09-container-startup.md) |
| :--- | :---: | ---: |
