# Bài 10: Auto-configuration và tự viết starter (Custom Starter)

> **Spring Boot · Core · Bài 10/11**
>
> Thêm một dòng vào `pom.xml`, khai báo ba dòng cấu hình, và bỗng dưng có sẵn kết nối database. Spring Boot làm điều đó thế nào? Bài này tháo phép màu ấy ra, rồi dùng đúng những mảnh ghép đó để viết một **starter của riêng bạn**: dự án khác chỉ cần thêm thư viện là gửi được tin nhắn.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích auto-configuration bằng một câu "nếu thì"
- [x] Dùng các nhãn `@ConditionalOn...`
- [x] Đọc báo cáo điều kiện để biết vì sao một bean có hay không có
- [x] Viết starter hoàn chỉnh: cấu hình, bean, file đăng ký, và test
- [x] Hiểu nguyên tắc "bạn đã có thì tôi nhường"

**Bản đồ bài học:**

```mermaid
mindmap
  root((Auto-configuration))
    Ý tưởng
      Nếu có thì tạo
      Bạn có thì nhường
    Điều kiện
      OnClass
      OnMissingBean
      OnProperty
    Starter
      Properties
      AutoConfiguration
      File imports
      Đặt tên
    Quan sát
      debug
      Báo cáo điều kiện
      ApplicationContextRunner
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đọc mỗi class auto-configuration như một câu tiếng Việt: "**Nếu** có thư viện này **và** bạn chưa tự khai báo, **thì** tôi tạo cho".
> 2. Khi dạy, cho lớp mở class `DataSourceAutoConfiguration` trong IDE (nhấn `Ctrl + N`), chỉ đọc phần nhãn, bỏ qua phần thân.
> 3. Tự viết một starter nhỏ một lần là hết sợ. Nó chỉ gồm ba file.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 8: Java Config](./08-java-config.md), [Cấu hình và profile](../basics/08-configuration-and-profiles.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 1 phần căn bản](../basics/01-overview.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Để dễ thử, bài này đặt starter trong **cùng** project nhưng ở package `com.example.sms`, nằm ngoài vùng quét. Mục 4.5 nói cách tách thành thư viện riêng.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Phép màu gồm những gì?](#1-phép-màu-gồm-những-gì)
2. [Các nhãn điều kiện](#2-các-nhãn-điều-kiện)
3. [Báo cáo điều kiện](#3-báo-cáo-điều-kiện)
4. [Tự viết starter](#4-tự-viết-starter)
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

An dọn vào một khu nhà trọ kiểu mới. Quản lý ở đây có quy tắc riêng:

- Thấy phòng **có tivi** thì tự kéo dây cáp tới. Không có tivi thì thôi.
- Thấy phòng có **bếp ga của khách mang theo** thì không lắp bếp của khu nữa. "Anh có rồi thì tôi nhường".
- Phòng nào ghi trên giấy "**không cần internet**" thì không kéo mạng.

An chẳng phải yêu cầu gì. Chỉ cần **mang đồ vào phòng**, mọi thứ liên quan tự được lắp. Mà đồ nào An đã tự lo thì không ai giành.

Người bạn hỏi: "Phép màu gì vậy?". Quản lý đưa ra một **cuốn sổ quy tắc** dày. Trang nào cũng cùng một kiểu câu: "**Nếu** phòng có ... **và** chưa có ... **thì** lắp ...". Không có phép màu nào, chỉ có rất nhiều câu "nếu thì".

![Quản lý khu trọ nhìn đồ trong phòng rồi lắp thêm theo cuốn sổ quy tắc nếu thì](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/10-story.png)

Đối chiếu sang Spring:

- Đồ mang vào phòng là **thư viện** trong `pom.xml`.
- Cuốn sổ là các class **auto-configuration**. Mỗi câu "nếu" là một nhãn **`@ConditionalOn...`**.
- "Anh có rồi thì tôi nhường" là **`@ConditionalOnMissingBean`**.
- Tờ giấy "không cần internet" là một dòng trong **`application.properties`**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Auto-configuration** | Class cấu hình chỉ có hiệu lực khi đủ điều kiện | Một trang trong sổ quy tắc |
| **Condition** | Điều kiện để một bean được tạo | Câu "nếu" |
| **Back off** | Nhường: thấy bạn đã có bean thì không tạo nữa | Khách có bếp rồi thì thôi |
| **Starter** | Gói thư viện kéo theo mọi thứ cần cho một việc | Bộ "phòng có tivi" trọn gói |
| **Condition report** | Bảng kê điều kiện nào đúng, điều kiện nào sai | Biên bản lắp đặt |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Hiểu auto-configuration, đọc được báo cáo điều kiện |
| **Lần hai** | 4 | Viết một starter hoàn chỉnh và test nó |
| **Khi ôn phỏng vấn** | 5 | Trả lời câu hỏi về thứ tự, tắt auto-configuration, metadata |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Phép màu gồm những gì?

### 1.1. Danh sách được viết sẵn

Trong mỗi thư viện của Spring Boot có một file tên dài:

```text
META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

Bên trong chỉ là danh sách tên class, mỗi dòng một class. Khi khởi động, `@EnableAutoConfiguration` (nằm trong `@SpringBootApplication`) gom mọi file như vậy từ mọi thư viện, rồi xét từng class: **đủ điều kiện thì dùng, không đủ thì bỏ qua**.

```mermaid
flowchart LR
    A["Các file .imports trong mọi thư viện"] --> B[Danh sách class]
    B --> C{Đủ điều kiện?}
    C -->|Có| D[Tạo bean]
    C -->|Không| E[Bỏ qua, ghi lý do]
```

### 1.2. Một class auto-configuration thật

Lược bớt từ mã nguồn Spring Boot, phần tạo `DataSource`:

```java
@AutoConfiguration
@ConditionalOnClass({ DataSource.class, EmbeddedDatabaseType.class })
@ConditionalOnMissingBean(type = "io.r2dbc.spi.ConnectionFactory")
@EnableConfigurationProperties(DataSourceProperties.class)
public class DataSourceAutoConfiguration { ... }
```

Đọc thành lời: "**Nếu** trên classpath có `DataSource`, **và** ứng dụng không dùng kiểu kết nối R2DBC, **thì** đọc các dòng `spring.datasource.*` và lo phần kết nối". Không có gì bí ẩn.

---

## 2. Các nhãn điều kiện

![Bốn nhãn điều kiện hay dùng: có class, chưa có bean, có dòng cấu hình, là ứng dụng web](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/10-conditions.png)

| Nhãn | Đúng khi |
| :--- | :--- |
| `@ConditionalOnClass(X.class)` | Trên classpath **có** class `X`, tức là có thư viện đó |
| `@ConditionalOnMissingClass("...")` | Trên classpath **không** có class đó |
| `@ConditionalOnBean(X.class)` | Container đã có bean kiểu `X` |
| `@ConditionalOnMissingBean` | Container **chưa** có bean kiểu này |
| `@ConditionalOnProperty` | Một dòng cấu hình có giá trị mong muốn |
| `@ConditionalOnBooleanProperty` | Dòng cấu hình là `true` |
| `@ConditionalOnWebApplication` | Là ứng dụng web |

### 2.1. `@ConditionalOnProperty`: công tắc bật tắt

Đây là nhãn bạn dùng được ngay trong dự án thường, không cần viết starter:

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
        System.out.println("sẵn sàng");
    }
}

@Component
@ConditionalOnProperty(name = "shop.promotion", havingValue = "on")
class PromotionJob {
    PromotionJob() { System.out.println("bật chương trình khuyến mãi"); }
}

@Component
@ConditionalOnProperty(name = "shop.backup", havingValue = "on", matchIfMissing = true)
class BackupJob {
    BackupJob() { System.out.println("bật sao lưu"); }
}
```

Chạy không cấu hình gì:

**Kết quả:**

```text
bật sao lưu
sẵn sàng
```

Chạy với `--shop.promotion=on --shop.backup=off`:

**Kết quả:**

```text
bật chương trình khuyến mãi
sẵn sàng
```

`matchIfMissing` trả lời câu hỏi: "Không ghi dòng này thì coi như bật hay tắt?".

### 2.2. `@ConditionalOnMissingBean`: nhường

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.DeferredImportSelector;
import org.springframework.context.annotation.Import;
import org.springframework.core.type.AnnotationMetadata;

@SpringBootApplication
@Import(DefaultGreetingConfig.class)
public class DemoApplication {
    public static void main(String[] args) {
        System.out.println(SpringApplication.run(DemoApplication.class, args).getBean(Greeting.class).text());
    }
}

record Greeting(String text) { }

class DefaultGreetingConfig implements DeferredImportSelector {      // xét sau cùng, giống auto-configuration
    public String[] selectImports(AnnotationMetadata metadata) {
        return new String[] { Beans.class.getName() };
    }

    static class Beans {
        @Bean
        @ConditionalOnMissingBean
        Greeting greeting() { return new Greeting("Lời chào mặc định"); }
    }
}
```

**Kết quả:**

```text
Lời chào mặc định
```

Giờ thêm bean `Greeting` của riêng bạn, không sửa gì khác:

```java
// MyConfig.java
package com.example.demo;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
class MyConfig {
    @Bean
    Greeting myGreeting() { return new Greeting("Lời chào của An"); }
}
```

**Kết quả:**

```text
Lời chào của An
```

Bean mặc định **biến mất**. Đây là lý do khi bạn tự khai báo `SecurityFilterChain` hay `ObjectMapper`, bản của Spring Boot nhường chỗ.

> [!WARNING]
> `@ConditionalOnBean` và `@ConditionalOnMissingBean` phụ thuộc vào **thứ tự xét**. Chúng chỉ đáng tin trong auto-configuration, vì lúc đó mọi bean của bạn đã được ghi nhận xong. Đặt chúng trên `@Component` thường thì kết quả may rủi.

---

## 3. Báo cáo điều kiện

Muốn biết vì sao một thứ có hay không có, chạy với `--debug`. Spring Boot in ra một bản báo cáo dài. Đây là một đoạn, với một ứng dụng web nhỏ:

```java
// DemoController.java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class DemoController {
    @GetMapping("/")
    public String home() { return "ok"; }
}
```

**Kết quả:**

```text
============================
CONDITIONS EVALUATION REPORT
============================

Positive matches:
-----------------

   ...

   DispatcherServletAutoConfiguration matched:
      - @ConditionalOnClass found required class 'org.springframework.web.servlet.DispatcherServlet' (OnClassCondition)
      - found 'session' scope (OnWebApplicationCondition)

   ...

Negative matches:
-----------------

   ...

   MessageSourceAutoConfiguration#messageSource:
      Did not match:
         - ResourceBundle did not find bundle with basename messages (MessageSourceAutoConfiguration.ResourceBundleCondition)

   ...
```

Đọc thử: có class `DispatcherServlet` nên phần Spring MVC được bật. Không có file `messages.properties` nên phần đa ngôn ngữ bị bỏ qua. Báo cáo có ba phần cần đọc:

- **Positive matches**: những gì được bật, kèm điều kiện đã đúng.
- **Negative matches**: những gì bị bỏ qua, và **thiếu cái gì**. Tìm ở đây trước tiên khi "sao không thấy bean X".
- **Exclusions**: những gì bạn chủ động tắt.

Có Actuator thì xem cùng dữ liệu này ở `/actuator/conditions`.

---

## 4. Tự viết starter

Công ty có năm dự án đều cần gửi SMS. Thay vì chép code năm lần, ta viết starter. Yêu cầu:

- Thêm thư viện là có ngay bean `SmsSender`.
- Cấu hình bằng `sms.from`, `sms.enabled`.
- Dự án nào có `SmsSender` riêng thì dùng cái riêng đó.

![Ba mảnh của một starter: class cấu hình, class auto-configuration và file đăng ký](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-core/10-starter.png)

### 4.1. Phần lõi: class làm việc thật

Đây là Java bình thường, không có nhãn Spring nào:

```java
// com/example/sms/SmsSender.java
package com.example.sms;

public interface SmsSender {
    void send(String to, String text);
}
```

```java
// com/example/sms/DefaultSmsSender.java
package com.example.sms;

public class DefaultSmsSender implements SmsSender {

    private final String from;
    private final int maxLength;

    public DefaultSmsSender(String from, int maxLength) {
        this.from = from;
        this.maxLength = maxLength;
    }

    @Override
    public void send(String to, String text) {
        String shortText = text.length() <= maxLength ? text : text.substring(0, maxLength) + "...";
        System.out.println("[" + from + " -> " + to + "] " + shortText);
    }
}
```

### 4.2. Mảnh thứ nhất: class cấu hình

```java
// com/example/sms/SmsProperties.java
package com.example.sms;

import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.bind.DefaultValue;

@ConfigurationProperties("sms")
public record SmsProperties(
        @DefaultValue("SHOP") String from,
        @DefaultValue("20") int maxLength) {
}
```

Luôn có **giá trị mặc định hợp lý**. Người dùng thêm thư viện vào mà chưa cấu hình gì thì vẫn phải chạy được.

### 4.3. Mảnh thứ hai: class auto-configuration

```java
// com/example/sms/SmsAutoConfiguration.java
package com.example.sms;

import org.springframework.boot.autoconfigure.AutoConfiguration;
import org.springframework.boot.autoconfigure.condition.ConditionalOnBooleanProperty;
import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;

@AutoConfiguration
@ConditionalOnBooleanProperty(name = "sms.enabled", matchIfMissing = true)
@EnableConfigurationProperties(SmsProperties.class)
public class SmsAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    SmsSender smsSender(SmsProperties properties) {
        return new DefaultSmsSender(properties.from(), properties.maxLength());
    }
}
```

Đọc thành lời: "Nếu `sms.enabled` không bị tắt, và bạn chưa có `SmsSender`, thì tôi tạo một cái theo cấu hình `sms.*`".

### 4.4. Mảnh thứ ba: file đăng ký

Tạo file trong `src/main/resources`, đúng từng chữ trong đường dẫn:

```properties
# META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
com.example.sms.SmsAutoConfiguration
```

Xong. Dự án dùng nó chỉ việc xin `SmsSender`:

```java
// DemoApplication.java
package com.example.demo;

import com.example.sms.SmsSender;
import org.springframework.beans.factory.ObjectProvider;
import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }

    @Bean
    CommandLineRunner demo(ObjectProvider<SmsSender> sender) {
        return args -> sender
                .getIfAvailable(() -> (to, text) -> System.out.println("Không có SmsSender"))
                .send("0901", "Đơn hàng 101 đang trên đường giao tới bạn");
    }
}
```

`com.example.sms` nằm **ngoài** vùng quét của `com.example.demo`, vậy mà bean vẫn có, nhờ file `.imports`:

**Kết quả:**

```text
[SHOP -> 0901] Đơn hàng 101 đang tr...
```

Đổi cấu hình bằng `--sms.from=TRASUA --sms.max-length=100`:

**Kết quả:**

```text
[TRASUA -> 0901] Đơn hàng 101 đang trên đường giao tới bạn
```

Tắt hẳn bằng `--sms.enabled=false`:

**Kết quả:**

```text
Không có SmsSender
```

Và khi dự án tự có `SmsSender`, starter nhường:

```java
// MySmsConfig.java
package com.example.demo;

import com.example.sms.SmsSender;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
class MySmsConfig {
    @Bean
    SmsSender viettelSender() {
        return (to, text) -> System.out.println("Gửi qua Viettel tới " + to);
    }
}
```

**Kết quả:**

```text
Gửi qua Viettel tới 0901
```

### 4.5. Tách thành thư viện

Trong thực tế, starter là project riêng, chia hai module:

```text
sms-spring-boot-starter-parent
├── sms-spring-boot-autoconfigure        code ở mục 4.1 tới 4.4
└── sms-spring-boot-starter              chỉ có pom.xml, kéo autoconfigure và thư viện cần thiết
```

Dự án nhỏ thì gộp làm một module cũng được. Quy tắc đặt tên:

| Của ai | Dạng tên | Ví dụ |
| :--- | :--- | :--- |
| Spring Boot | `spring-boot-starter-xxx` | `spring-boot-starter-webmvc` |
| **Bạn và mọi người khác** | `xxx-spring-boot-starter` | `sms-spring-boot-starter`, `mybatis-spring-boot-starter` |

Starter **không** dùng `@ComponentScan` và không có `@SpringBootApplication`. Mọi bean đều khai báo rõ bằng `@Bean`.

### 4.6. Test cho starter

`ApplicationContextRunner` dựng một container nhỏ trong vài chục mili giây, để thử đủ mọi tình huống:

```java
// com/example/sms/SmsAutoConfigurationTest.java
package com.example.sms;

import org.junit.jupiter.api.Test;
import org.springframework.boot.autoconfigure.AutoConfigurations;
import org.springframework.boot.test.context.runner.ApplicationContextRunner;

import static org.assertj.core.api.Assertions.assertThat;

class SmsAutoConfigurationTest {

    private final ApplicationContextRunner runner = new ApplicationContextRunner()
            .withConfiguration(AutoConfigurations.of(SmsAutoConfiguration.class));

    @Test
    void createsDefaultSender() {
        runner.run(context -> assertThat(context).hasSingleBean(DefaultSmsSender.class));
    }

    @Test
    void canBeDisabled() {
        runner.withPropertyValues("sms.enabled=false")
                .run(context -> assertThat(context).doesNotHaveBean(SmsSender.class));
    }

    @Test
    void backsOffWhenUserHasOwnSender() {
        SmsSender mine = (to, text) -> { };
        runner.withBean("mySender", SmsSender.class, () -> mine)
                .run(context -> assertThat(context.getBean(SmsSender.class)).isSameAs(mine));
    }

    @Test
    void bindsProperties() {
        runner.withPropertyValues("sms.from=TRASUA")
                .run(context -> assertThat(context.getBean(SmsProperties.class).from()).isEqualTo("TRASUA"));
    }
}
```

**Kết quả:**

```text
SmsAutoConfigurationTest
  [PASS] bindsProperties()
  [PASS] canBeDisabled()
  [PASS] createsDefaultSender()
  [PASS] backsOffWhenUserHasOwnSender()

Tests run: 4, Failures: 0
```

Bốn test này tương ứng đúng bốn lần chạy tay ở mục 4.4, nhưng chạy lại được mãi mãi.

---

## 5. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 5.1. Tắt một auto-configuration có sẵn

```java
@SpringBootApplication(exclude = DataSourceAutoConfiguration.class)
```

Hoặc trong cấu hình: `spring.autoconfigure.exclude=...`. Thường gặp khi có thư viện JPA trong `pom.xml` mà chưa muốn kết nối database.

### 5.2. Thứ tự giữa các auto-configuration

`@AutoConfiguration(after = DataSourceAutoConfiguration.class)`: class của bạn xét **sau** khi `DataSource` đã được quyết định. Cần khi bạn dùng `@ConditionalOnBean(DataSource.class)`. Chỉ ảnh hưởng thứ tự **ghi nhận**, không ảnh hưởng thứ tự tạo object.

### 5.3. File `spring.factories` là gì?

Trước Spring Boot 2.7, danh sách auto-configuration nằm trong `META-INF/spring.factories`. Từ Spring Boot 3, cách đó **không còn tác dụng** với auto-configuration. Gặp thư viện cũ thêm vào mà không chạy, hãy kiểm tra chỗ này.

### 5.4. Gợi ý trong IDE

Thêm `spring-boot-configuration-processor` vào starter, lúc biên dịch nó sinh ra file mô tả. Nhờ đó người dùng gõ `sms.` trong `application.properties` là IDE hiện gợi ý kèm giá trị mặc định.

### 5.5. Khi nào **không** nên viết starter?

Khi chỉ có một dự án dùng. Lúc đó một class `@Configuration` bình thường là đủ, dễ đọc hơn nhiều. Starter đáng công khi có **từ hai, ba dự án** trở lên.

---

## 6. Đoán kết quả

### 6.1. Bean nào có?

Chạy với `--shop.mode=vip`.

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

@Component
@ConditionalOnProperty(name = "shop.mode", havingValue = "vip")
class A { A() { System.out.println("A"); } }

@Component
@ConditionalOnProperty(name = "shop.mode")
class B { B() { System.out.println("B"); } }

@Component
@ConditionalOnProperty(name = "shop.color")
class C { C() { System.out.println("C"); } }
```

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
A
B
```

`A` khớp giá trị. `B` không ghi `havingValue`, nên chỉ cần dòng đó **có mặt và khác `false`**. `C` thiếu dòng cấu hình, mà `matchIfMissing` mặc định là `false`.

</details>

### 6.2. Đúng hay sai?

Starter `sms` ghi `@ConditionalOnMissingBean` trên `smsSender`. Dự án có `@Component class MySender` nhưng **quên** `implements SmsSender`. Starter có nhường không?

<details>
<summary><b>Xem đáp án</b></summary>

**Không.** Điều kiện xét theo **kiểu**. `MySender` không phải `SmsSender` nên starter vẫn tạo bean mặc định. Triệu chứng ngoài đời: "Tôi viết sender riêng rồi mà tin vẫn gửi kiểu cũ".

</details>

---

## 7. Ví dụ tổng hợp

Starter ghi nhật ký request, dùng cho mọi dự án web của công ty. Có đủ điều kiện "chỉ khi là web", bật tắt được, và bỏ qua được một số địa chỉ.

```java
// com/example/accesslog/AccessLogProperties.java
package com.example.accesslog;

import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.bind.DefaultValue;

import java.util.List;

@ConfigurationProperties("access-log")
public record AccessLogProperties(@DefaultValue List<String> ignore) { }
```

```java
// com/example/accesslog/AccessLogFilter.java
package com.example.accesslog;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;
import java.util.List;

public class AccessLogFilter extends OncePerRequestFilter {

    private final List<String> ignore;

    public AccessLogFilter(List<String> ignore) {
        this.ignore = ignore;
    }

    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) {
        return ignore.stream().anyMatch(request.getRequestURI()::startsWith);
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {
        try {
            chain.doFilter(request, response);
        } finally {
            System.out.println(request.getMethod() + " " + request.getRequestURI() + " -> " + response.getStatus());
        }
    }
}
```

```java
// com/example/accesslog/AccessLogAutoConfiguration.java
package com.example.accesslog;

import org.springframework.boot.autoconfigure.AutoConfiguration;
import org.springframework.boot.autoconfigure.condition.ConditionalOnBooleanProperty;
import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;
import org.springframework.boot.autoconfigure.condition.ConditionalOnWebApplication;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;

@AutoConfiguration
@ConditionalOnWebApplication(type = ConditionalOnWebApplication.Type.SERVLET)
@ConditionalOnBooleanProperty(name = "access-log.enabled", matchIfMissing = true)
@EnableConfigurationProperties(AccessLogProperties.class)
public class AccessLogAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    AccessLogFilter accessLogFilter(AccessLogProperties properties) {
        return new AccessLogFilter(properties.ignore());
    }
}
```

```properties
# META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
com.example.accesslog.AccessLogAutoConfiguration
```

Dự án sử dụng không biết gì về filter, chỉ có controller và một dòng cấu hình:

```properties
# application.properties
access-log.ignore=/health
```

```java
// DemoController.java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class DemoController {

    @GetMapping("/orders")
    public String orders() { return "danh sách đơn"; }

    @GetMapping("/health")
    public String health() { return "ok"; }
}
```

```console
$ curl localhost:8080/orders
danh sách đơn
$ curl localhost:8080/health
ok
$ curl localhost:8080/khong-co
{"timestamp":"2026-12-25T20:09:25.690Z","status":404,"error":"Not Found","path":"/khong-co"}
```

**Cửa sổ chạy ứng dụng in ra:**

```text
GET /orders -> 200
GET /khong-co -> 404
```

---

## 8. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Thêm starter tự viết vào mà không có bean | Sai đường dẫn hoặc sai tên file `.imports` | Kiểm tra từng chữ `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` |
| Viết bean riêng mà starter vẫn tạo bản mặc định | Khác kiểu, hoặc starter thiếu `@ConditionalOnMissingBean` | Thực hiện đúng interface |
| `Failed to configure a DataSource: 'url' attribute is not specified` | Có thư viện JPA/JDBC nhưng chưa cấu hình | Điền `spring.datasource.*`, hoặc bỏ thư viện |
| Thư viện cũ không tự cấu hình với Spring Boot 4 | Còn dùng `spring.factories` | Cập nhật phiên bản thư viện |
| `@ConditionalOnBean` lúc đúng lúc sai | Đặt trên `@Component` thường | Chỉ dùng trong auto-configuration, kèm `after` |
| Bean của starter xuất hiện hai lần | Starter vừa nằm trong vùng quét vừa có `.imports` | Đặt package của starter ngoài vùng quét |

---

## 9. Tóm tắt nhanh

- Auto-configuration là **rất nhiều câu "nếu thì"** viết sẵn trong các thư viện.
- `@ConditionalOnClass`: có thư viện. `@ConditionalOnMissingBean`: bạn chưa có. `@ConditionalOnProperty`: công tắc.
- Bạn tự khai báo bean thì bản mặc định **nhường**.
- Không hiểu vì sao: chạy `--debug`, đọc **Negative matches**.
- Starter gồm ba mảnh: **class cấu hình, class `@AutoConfiguration`, file `.imports`**.
- Tên starter của bạn: `xxx-spring-boot-starter`.
- Test bằng `ApplicationContextRunner`.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Công tắc

Viết bean `NightMode` in "bật giao diện tối" chỉ khi `ui.dark=true`. Không ghi gì thì **không** bật. Chạy với `--ui.dark=true`:

```text
bật giao diện tối
```

<details>
<summary><b>Lời giải</b></summary>

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.autoconfigure.condition.ConditionalOnBooleanProperty;
import org.springframework.stereotype.Component;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

@Component
@ConditionalOnBooleanProperty("ui.dark")
class NightMode {
    NightMode() { System.out.println("bật giao diện tối"); }
}
```

</details>

### 10.2. Vừa: Đọc báo cáo

Đồng nghiệp nói: "Tôi thêm thư viện cache rồi mà `@Cacheable` không chạy". Bạn chạy `--debug` và thấy dòng dưới đây trong **Negative matches**. Kết luận gì?

```text
CacheAutoConfiguration:
   Did not match:
      - @ConditionalOnBean (types: org.springframework.cache.interceptor.CacheAspectSupport; SearchStrategy: all)
        did not find any beans of type org.springframework.cache.interceptor.CacheAspectSupport (OnBeanCondition)
```

<details>
<summary><b>Xem đáp án</b></summary>

Thiếu bean `CacheAspectSupport`. Bean này do nhãn **`@EnableCaching`** tạo ra. Vậy là đồng nghiệp đã thêm thư viện nhưng quên bật bằng `@EnableCaching`. Báo cáo không nói thẳng "bạn quên nhãn", nhưng chỉ đúng chỗ để tìm.

</details>

### 10.3. Khó: Starter đếm ngược

Viết auto-configuration `countdown`: đọc `countdown.event` (mặc định "Tết") và `countdown.days` (mặc định 30), tạo bean `Countdown` có `message()`. Ngày bằng 0 thì trả về "Hôm nay là ...". Viết **hai** test bằng `ApplicationContextRunner`: một cho giá trị mặc định, một cho ngày bằng 0.

```text
CountdownAutoConfigurationTest
  [PASS] saysTodayWhenZero()
  [PASS] usesDefaults()

Tests run: 2, Failures: 0
```

<details>
<summary><b>Gợi ý</b></summary>

Làm theo đúng ba mảnh ở mục 4. Với test, chưa cần file `.imports`, vì `AutoConfigurations.of(...)` chỉ đích danh class.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// com/example/countdown/CountdownProperties.java
package com.example.countdown;

import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.bind.DefaultValue;

@ConfigurationProperties("countdown")
public record CountdownProperties(@DefaultValue("Tết") String event, @DefaultValue("30") int days) { }
```

```java
// com/example/countdown/Countdown.java
package com.example.countdown;

public class Countdown {
    private final String event;
    private final int days;

    public Countdown(String event, int days) {
        this.event = event;
        this.days = days;
    }

    public String message() {
        return days == 0 ? "Hôm nay là " + event : "Còn " + days + " ngày nữa tới " + event;
    }
}
```

```java
// com/example/countdown/CountdownAutoConfiguration.java
package com.example.countdown;

import org.springframework.boot.autoconfigure.AutoConfiguration;
import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.context.annotation.Bean;

@AutoConfiguration
@EnableConfigurationProperties(CountdownProperties.class)
public class CountdownAutoConfiguration {
    @Bean
    @ConditionalOnMissingBean
    Countdown countdown(CountdownProperties properties) {
        return new Countdown(properties.event(), properties.days());
    }
}
```

```java
// com/example/countdown/CountdownAutoConfigurationTest.java
package com.example.countdown;

import org.junit.jupiter.api.Test;
import org.springframework.boot.autoconfigure.AutoConfigurations;
import org.springframework.boot.test.context.runner.ApplicationContextRunner;

import static org.assertj.core.api.Assertions.assertThat;

class CountdownAutoConfigurationTest {

    private final ApplicationContextRunner runner = new ApplicationContextRunner()
            .withConfiguration(AutoConfigurations.of(CountdownAutoConfiguration.class));

    @Test
    void usesDefaults() {
        runner.run(context -> assertThat(context.getBean(Countdown.class).message())
                .isEqualTo("Còn 30 ngày nữa tới Tết"));
    }

    @Test
    void saysTodayWhenZero() {
        runner.withPropertyValues("countdown.event=sinh nhật An", "countdown.days=0")
                .run(context -> assertThat(context.getBean(Countdown.class).message())
                        .isEqualTo("Hôm nay là sinh nhật An"));
    }
}
```

Để dự án khác dùng được, thêm file `.imports` ghi `com.example.countdown.CountdownAutoConfiguration`.

</details>

---

## 11. Câu hỏi ôn tập

### Ý tưởng

<details>
<summary><b>Câu 1:</b> Auto-configuration là gì?</summary>

Các class cấu hình viết sẵn, chỉ có hiệu lực khi đủ điều kiện, ví dụ có thư viện web thì tạo máy chủ web.

</details>

<details>
<summary><b>Câu 2:</b> Spring Boot biết có những auto-configuration nào nhờ đâu?</summary>

Nhờ file `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` trong mỗi thư viện.

</details>

<details>
<summary><b>Câu 3:</b> Nhãn nào bật auto-configuration?</summary>

`@EnableAutoConfiguration`, nằm sẵn trong `@SpringBootApplication`.

</details>

<details>
<summary><b>Câu 4:</b> Nguyên tắc "back off" nghĩa là gì?</summary>

Bạn đã khai báo bean thì bản mặc định không được tạo nữa.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao thêm thư viện JPA mà không cấu hình database thì ứng dụng không chạy?</summary>

Có thư viện nên phần tạo `DataSource` được bật, nhưng nó không biết `url` là gì.

</details>

### Điều kiện

<details>
<summary><b>Câu 6:</b> <code>@ConditionalOnClass</code> kiểm tra gì?</summary>

Trên classpath có class đó hay không, tức là dự án có thư viện đó hay không.

</details>

<details>
<summary><b>Câu 7:</b> <code>@ConditionalOnMissingBean</code> dùng để làm gì?</summary>

Chỉ tạo bean mặc định khi người dùng chưa tự khai báo bean cùng kiểu.

</details>

<details>
<summary><b>Câu 8:</b> <code>@ConditionalOnProperty</code> với <code>matchIfMissing = true</code> nghĩa là gì?</summary>

Không ghi dòng cấu hình đó thì coi như đúng điều kiện.

</details>

<details>
<summary><b>Câu 9:</b> <code>@ConditionalOnProperty(name = "x")</code> không ghi <code>havingValue</code> thì khi nào đúng?</summary>

Khi dòng `x` có mặt và giá trị khác `false`.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao không nên đặt <code>@ConditionalOnMissingBean</code> trên <code>@Component</code> thường?</summary>

Kết quả phụ thuộc thứ tự quét. Chỉ trong auto-configuration mới chắc chắn, vì được xét sau cùng.

</details>

<details>
<summary><b>Câu 11:</b> Điều kiện của <code>@ConditionalOnMissingBean</code> xét theo tên hay theo kiểu?</summary>

Theo kiểu. Bean khác tên nhưng cùng kiểu vẫn làm bản mặc định nhường.

</details>

<details>
<summary><b>Câu 12:</b> Dùng <code>@ConditionalOnProperty</code> trong dự án thường được không?</summary>

Được, rất hợp làm công tắc bật tắt một chức năng.

</details>

### Báo cáo

<details>
<summary><b>Câu 13:</b> Làm sao in báo cáo điều kiện?</summary>

Chạy với `--debug`, hoặc xem `/actuator/conditions`.

</details>

<details>
<summary><b>Câu 14:</b> "Sao không thấy bean X" thì đọc phần nào của báo cáo?</summary>

Negative matches. Ở đó ghi rõ điều kiện nào không đúng.

</details>

<details>
<summary><b>Câu 15:</b> Positive matches cho biết gì?</summary>

Auto-configuration nào được bật và những điều kiện đã đúng.

</details>

<details>
<summary><b>Câu 16:</b> Báo cáo ghi <code>did not find required class</code>. Nghĩa là gì?</summary>

Thiếu thư viện chứa class đó trong `pom.xml`.

</details>

### Viết starter

<details>
<summary><b>Câu 17:</b> Starter gồm ba mảnh nào?</summary>

Class `@ConfigurationProperties`, class `@AutoConfiguration`, và file `.imports`.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao class cấu hình của starter cần giá trị mặc định?</summary>

Để thêm thư viện vào là chạy được ngay, chưa cần cấu hình gì.

</details>

<details>
<summary><b>Câu 19:</b> Starter của công ty nên đặt tên thế nào?</summary>

`sms-spring-boot-starter`. Dạng `spring-boot-starter-xxx` dành cho Spring Boot.

</details>

<details>
<summary><b>Câu 20:</b> Starter có nên dùng <code>@ComponentScan</code> không?</summary>

Không. Khai báo rõ từng `@Bean` để biết chính xác mình thêm gì vào dự án của người khác.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao package của starter nên nằm ngoài vùng quét của dự án?</summary>

Nếu không, class cấu hình bị nhận hai lần: do quét và do file `.imports`, và điều kiện mất tác dụng.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao thường tách hai module autoconfigure và starter?</summary>

Phần code nằm ở autoconfigure, còn starter chỉ có `pom.xml` kéo theo các thư viện cần thiết.

</details>

<details>
<summary><b>Câu 23:</b> Test starter bằng gì?</summary>

`ApplicationContextRunner`: dựng container nhỏ rất nhanh, thử với nhiều cấu hình khác nhau.

</details>

<details>
<summary><b>Câu 24:</b> Kể ba tình huống nên test cho một starter.</summary>

Mặc định có bean, tắt được bằng cấu hình, và nhường khi người dùng có bean riêng.

</details>

<details>
<summary><b>Câu 25:</b> Khi nào không nên viết starter?</summary>

Khi chỉ một dự án dùng. Một class `@Configuration` là đủ.

</details>

### Chi tiết

<details>
<summary><b>Câu 26:</b> Tắt một auto-configuration có sẵn bằng cách nào?</summary>

`@SpringBootApplication(exclude = X.class)` hoặc `spring.autoconfigure.exclude`.

</details>

<details>
<summary><b>Câu 27:</b> <code>@AutoConfiguration(after = X.class)</code> để làm gì?</summary>

Bảo đảm class này được xét sau `X`, để `@ConditionalOnBean` thấy bean do `X` tạo.

</details>

<details>
<summary><b>Câu 28:</b> <code>spring.factories</code> còn dùng cho auto-configuration không?</summary>

Không, từ Spring Boot 3 phải dùng file `.imports`.

</details>

<details>
<summary><b>Câu 29:</b> Làm sao để IDE gợi ý được <code>sms.from</code>?</summary>

Thêm `spring-boot-configuration-processor`, nó sinh file mô tả lúc biên dịch.

</details>

<details>
<summary><b>Câu 30:</b> <code>@EnableConfigurationProperties(SmsProperties.class)</code> làm gì?</summary>

Đăng ký class cấu hình thành bean và gán giá trị từ `application.properties` vào.

</details>

---

| [« Bài 9: Container Startup](./09-container-startup.md) | [Về đầu trang](#bài-10-auto-configuration-và-tự-viết-starter-custom-starter) | [Bài 11: AOP chuyên sâu »](./11-aop-in-depth.md) |
| :--- | :---: | ---: |
