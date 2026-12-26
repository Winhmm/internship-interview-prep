# Bài 8: Cấu hình cho từng môi trường (Configuration and Profiles)

> **Spring Boot · Căn bản · Bài 8/15**
>
> Trên máy bạn, database ở `localhost`, mật khẩu là `secret`. Trên máy chủ thật thì khác hết. Làm sao để **cùng một file jar** chạy đúng ở cả hai nơi, mà không ai phải sửa code và không mật khẩu nào bị đẩy lên GitHub?

**Sau bài này bạn sẽ nắm được:**

- [x] Đưa mọi thứ hay thay đổi ra khỏi code
- [x] Gom cấu hình vào một `record` có kiểm tra, thay vì rải `@Value`
- [x] Tạo cấu hình riêng cho máy cá nhân và máy chủ bằng profile
- [x] Biết giá trị nào thắng khi khai báo ở nhiều nơi
- [x] Giữ mật khẩu an toàn, không lọt lên Git

**Bản đồ bài học:**

```mermaid
mindmap
  root((Cấu hình))
    Khai báo
      properties
      yaml
    Đọc ra
      Value
      ConfigurationProperties
    Theo môi trường
      Profile dev
      Profile prod
    Ai thắng
      Dòng lệnh
      Biến môi trường
      File cấu hình
    Bí mật
      Không đưa lên Git
      Biến môi trường
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Tìm trong project của bạn mọi con số và địa chỉ viết thẳng trong code. Với từng cái, hỏi: "lên máy chủ có đổi không?"
> 2. Khi dạy, dùng hình ảnh cái quạt: thân quạt giống nhau, **nút chỉnh nằm bên ngoài**. Không ai mở động cơ ra để đổi tốc độ.
> 3. Thử cố tình khai báo cùng một giá trị ở ba nơi rồi đoán xem nơi nào thắng.

> [!NOTE]
> **Kiến thức cần có trước:** `application.properties` ([bài 1, mục 8](./01-overview.md#8-cấu-hình-đầu-tiên)), bean và `@Bean` ([bài 3](./03-ioc-and-di.md)).
>
> **Về kết quả trong bài:** chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Cái gì nên đưa ra ngoài?](#1-cái-gì-nên-đưa-ra-ngoài)
2. [Hai cách viết: properties và yaml](#2-hai-cách-viết-properties-và-yaml)
3. [Đọc ra bằng @Value](#3-đọc-ra-bằng-value)
4. [Gom lại bằng @ConfigurationProperties](#4-gom-lại-bằng-configurationproperties)
5. [Profile: mỗi môi trường một bộ](#5-profile-mỗi-môi-trường-một-bộ)
6. [Khai báo nhiều nơi, ai thắng?](#6-khai-báo-nhiều-nơi-ai-thắng)
7. [Giữ bí mật](#7-giữ-bí-mật)
8. [Bật tắt tính năng](#8-bật-tắt-tính-năng)
9. [Auto-configuration hoạt động ra sao?](#9-auto-configuration-hoạt-động-ra-sao)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán của An mở chi nhánh thứ hai. Công thức cà phê hai nơi giống hệt nhau, chỉ khác vài thứ: địa chỉ, giờ mở cửa, số điện thoại nhà cung cấp sữa.

Lúc đầu An **chép nguyên quyển công thức** ra hai bản rồi sửa vài chỗ trong bản thứ hai. Một tháng sau, An chỉnh lại tỷ lệ cà phê ở bản một, quên bản hai. Khách bắt đầu than hai quán pha khác vị.

An làm lại: **một quyển công thức duy nhất** cho mọi chi nhánh, trong đó chỗ nào khác nhau thì ghi "xem **tờ giấy dán ở quầy**". Mỗi quán có một tờ giấy riêng. Còn mã két sắt thì không ghi vào đâu cả, quản lý mỗi quán tự nhớ.

![Một quyển công thức dùng chung, mỗi chi nhánh có một tờ giấy riêng, mã két thì không ghi ra giấy](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/08-story.png)

Quyển công thức là **code** (file jar). Tờ giấy là **cấu hình**. Mã két là **bí mật**.

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Cấu hình (configuration)** | Những giá trị thay đổi theo nơi chạy | Tờ giấy dán ở quầy |
| **Môi trường (environment)** | Nơi ứng dụng chạy: máy cá nhân, máy thử, máy chủ thật | Chi nhánh |
| **Profile** | Tên một bộ cấu hình, như `dev`, `prod` | Tờ giấy của chi nhánh nào |
| **Biến môi trường** | Giá trị đặt ở hệ điều hành, chương trình đọc được | Lời dặn miệng cho quản lý quán |
| **Ghi đè (override)** | Giá trị ở nơi ưu tiên cao thay giá trị ở nơi thấp | Lời dặn hôm nay thắng tờ giấy cũ |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 5 | Đưa cấu hình ra ngoài và tách theo môi trường |
| **Lần hai** | 4, 6, 7, 8 | Gom cấu hình gọn gàng, giữ bí mật, bật tắt tính năng |
| **Khi ôn phỏng vấn** | 9 | Giải thích auto-configuration hoạt động ra sao |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Cái gì nên đưa ra ngoài?

```java
String url = "http://localhost:9000/payments";      // lên máy chủ là sai
int maxItems = 20;                                  // tháng sau sếp đổi thành 30
String apiKey = "sk_live_8f3a...";                  // vừa lộ cho cả GitHub
```

| Loại | Ví dụ | Để ở đâu |
| :--- | :--- | :--- |
| **Đổi theo nơi chạy** | Địa chỉ database, cổng, địa chỉ dịch vụ khác | File cấu hình theo profile |
| **Hay chỉnh** | Số món tối đa, thời gian chờ | File cấu hình |
| **Bí mật** | Mật khẩu, khóa API | Biến môi trường, **không** nằm trong Git |
| **Không bao giờ đổi** | Số ngày trong tuần | Cứ để trong code |

> **Phép thử nhanh:** nếu ngày mai công khai toàn bộ code lên mạng, có thứ gì phải vội đổi ngay không? Có thì thứ đó đang nằm sai chỗ.

---

## 2. Hai cách viết: properties và yaml

Cùng một nội dung:

```properties
server.port=8080
shop.name=Nha sach An
shop.max-items-per-order=20
shop.shipping.free-from=300000
```

```yaml
server:
  port: 8080
shop:
  name: Nhà sách An
  max-items-per-order: 20
  shipping:
    free-from: 300000
```

| | `application.properties` | `application.yaml` |
| :--- | :--- | :--- |
| Kiểu viết | Mỗi dòng đủ cả tên | Thụt lề theo nhóm |
| Hợp khi | Ít cấu hình, mới học | Nhiều cấu hình lồng nhau |
| Hay sai ở | Ít sai | **Thụt lề** (chỉ dùng dấu cách, không dùng Tab) |

Chọn **một** kiểu cho cả project. Khóa học này dùng `.properties`.

> **Đặt tên** theo kiểu chữ thường nối bằng gạch ngang: `max-items-per-order`. Spring tự hiểu nó ứng với `maxItemsPerOrder` trong Java.

---

## 3. Đọc ra bằng @Value

```java
@Service
public class CartService {

    private final int maxItems;

    public CartService(@Value("${shop.max-items-per-order:20}") int maxItems) {
        this.maxItems = maxItems;
    }
}
```

Phần sau dấu hai chấm (`:20`) là **giá trị mặc định** khi không ai khai báo. Không có mặc định mà cũng không khai báo thì ứng dụng không khởi động được: `Could not resolve placeholder 'shop.max-items-per-order'`.

`@Value` tiện cho **một hai** giá trị. Nhiều hơn thì lộ điểm yếu: tên bị chép rải rác ở nhiều class, gõ sai một chữ không ai nhắc, và không kiểm tra được giá trị có hợp lý không.

---

## 4. Gom lại bằng @ConfigurationProperties

### 4.1. Một record cho cả nhóm

```java
package com.example.demo;

import jakarta.validation.constraints.*;
import java.time.Duration;
import java.util.List;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.bind.DefaultValue;
import org.springframework.validation.annotation.Validated;

@Validated                                              // kiểm tra ngay lúc khởi động
@ConfigurationProperties("shop")                        // lấy mọi thứ bắt đầu bằng "shop."
public record ShopProperties(
        @NotBlank String name,
        @Positive @DefaultValue("20") int maxItemsPerOrder,
        @DefaultValue("30m") Duration cartTimeout,
        List<String> payments,
        Shipping shipping) {

    public record Shipping(int fee, int freeFrom) {
    }
}
```

```properties
shop.name=Nha sach An
shop.max-items-per-order=20
shop.cart-timeout=45m
shop.payments=cash,card,momo
shop.shipping.fee=25000
shop.shipping.free-from=300000
```

Thêm `@ConfigurationPropertiesScan` để Spring Boot tìm thấy những record như vậy:

```java
@SpringBootApplication
@ConfigurationPropertiesScan
public class DemoApplication { ... }
```

Nó trở thành một bean, cần ở đâu thì nhận qua constructor ở đó:

```java
package com.example.demo;

import org.springframework.web.bind.annotation.*;

@RestController
public class ShopController {

    private final ShopProperties shop;

    public ShopController(ShopProperties shop) {
        this.shop = shop;
    }

    @GetMapping("/api/shop")
    public ShopProperties info() {
        return shop;
    }

    @GetMapping("/api/shipping-fee")
    public int shippingFee(@RequestParam int total) {
        return total >= shop.shipping().freeFrom() ? 0 : shop.shipping().fee();
    }
}
```

```console
$ curl -s localhost:8080/api/shop
{"name":"Nha sach An","maxItemsPerOrder":20,"cartTimeout":"PT45M","payments":["cash","card","momo"],"shipping":{"fee":25000,"freeFrom":300000}}
$ curl -s "localhost:8080/api/shipping-fee?total=120000"
25000
$ curl -s "localhost:8080/api/shipping-fee?total=350000"
0
```

Để ý những thứ bạn được tặng: `45m` thành **45 phút** (`PT45M`), `cash,card,momo` thành danh sách, nhóm lồng nhau thành record lồng nhau.

### 4.2. Sai thì biết ngay

Ai đó gõ nhầm `shop.max-items-per-order=0`. Nhờ `@Validated`, ứng dụng **từ chối khởi động**:

**Kết quả:**

```text
***************************
APPLICATION FAILED TO START
***************************

Description:

Binding to target com.example.demo.ShopProperties failed:

    Property: shop.maxItemsPerOrder
    Value: "0"
    Origin: "shop.max-items-per-order" from property source "commandLineArgs"
    Reason: must be greater than 0

Action:

Update your application's configuration
```

Dòng `Origin` chỉ đúng **chỗ đặt giá trị sai**. Ở đây là tham số dòng lệnh. Viết sai trong file thì nó ghi tên file và số dòng.

Thà không chạy được lúc 3 giờ chiều khi mọi người còn đang ngồi đó, còn hơn chạy với giá trị sai và phát hiện lúc 3 giờ sáng.

| | `@Value` | `@ConfigurationProperties` |
| :--- | :--- | :--- |
| Hợp với | Một, hai giá trị lẻ | Cả nhóm giá trị |
| Kiểm tra giá trị | Không | Có, với `@Validated` |
| IntelliJ gợi ý tên | Không | Có |
| Kiểm thử | Phải bật Spring | `new ShopProperties(...)` là xong |

---

## 5. Profile: mỗi môi trường một bộ

### 5.1. Ba file

![application.properties là phần chung, thêm application-dev hoặc application-prod tùy profile đang bật](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/08-profiles.png)

```properties
# Phần chung, luôn được đọc
app.greeting=Hello
app.payment-url=http://localhost:9000
app.debug-tools=false
```

```properties
# Chỉ đọc khi bật profile dev
app.debug-tools=true
```

```properties
# Chỉ đọc khi bật profile prod
app.payment-url=https://pay.example.com
```

File `application-{tên}.properties` chỉ được đọc khi profile đó được bật, và **ghi đè** phần chung. Nó chỉ cần chứa **những chỗ khác**, không chép lại tất cả.

### 5.2. Bật profile

| Nơi chạy | Cách bật |
| :--- | :--- |
| IntelliJ | **Run**, **Edit Configurations**, ô **Active profiles**: `dev` |
| Dòng lệnh | `java -jar demo.jar --spring.profiles.active=prod` |
| Máy chủ, Docker | Biến môi trường `SPRING_PROFILES_ACTIVE=prod` |

In ba giá trị ra xem. Không bật profile nào:

**Kết quả:**

```text
No active profile set, falling back to 1 default profile: "default"
greeting    = Hello
payment-url = http://localhost:9000
debug-tools = false
```

Bật `prod`:

**Kết quả:**

```text
The following 1 profile is active: "prod"
greeting    = Hello
payment-url = https://pay.example.com
debug-tools = false
```

`payment-url` đổi, hai giá trị kia giữ nguyên từ phần chung.

> [!TIP]
> Dòng `The following 1 profile is active: "prod"` luôn nằm ngay đầu log. Ứng dụng trên máy chủ chạy lạ? Nhìn dòng này **trước tiên**, rất hay là quên bật profile.

### 5.3. Chọn bean theo profile

Trên máy cá nhân, bạn không muốn gửi email thật:

```java
package com.example.demo;

public interface MailSender {
    void send(String to, String text);
}
```

```java
package com.example.demo;

import org.springframework.context.annotation.Profile;
import org.springframework.stereotype.Component;

@Component
@Profile("!prod")                          // mọi nơi TRỪ prod
public class ConsoleMailSender implements MailSender {
    public void send(String to, String text) {
        System.out.println("[just printing] to " + to + ": " + text);
    }
}
```

```java
package com.example.demo;

import org.springframework.context.annotation.Profile;
import org.springframework.stereotype.Component;

@Component
@Profile("prod")                           // chỉ ở prod
public class SmtpMailSender implements MailSender {
    public void send(String to, String text) {
        System.out.println("[REAL EMAIL] to " + to + ": " + text);
    }
}
```

Cùng một lệnh `mailSender.send("an@example.com", "Hi")`, chạy không profile rồi chạy với `prod`:

**Kết quả:**

```text
[just printing] to an@example.com: Hi
[REAL EMAIL] to an@example.com: Hi
```

Nơi gọi không hề biết mình đang cầm bản nào, và không có câu `if (môi trường là prod)` nào trong code nghiệp vụ. Hai điều kiện `!prod` và `prod` bù khít cho nhau nên lúc nào cũng có **đúng một** bean. Để hở (ví dụ một cái `dev`, một cái `prod`, mà chạy không bật profile nào) thì ứng dụng báo không tìm thấy bean.

---

## 6. Khai báo nhiều nơi, ai thắng?

Từ yếu tới mạnh, cái sau **đè** cái trước:

![Thứ tự ưu tiên tăng dần: file chung, file profile, biến môi trường, tham số dòng lệnh](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/08-precedence.png)

1. `application.properties`
2. `application-{profile}.properties`
3. **Biến môi trường**
4. **Tham số dòng lệnh** (`--ten=giatri`)

(Danh sách đầy đủ của Spring Boot dài tới 15 mục, nhưng bốn mục này là đủ cho hầu hết tình huống.)

Thử với `app.payment-url`, bật `prod`, thêm dần từng nơi:

**Kết quả:**

```text
file prod:                          https://pay.example.com
+ APP_PAYMENTURL:                   http://from-env
+ --app.payment-url:                http://from-command-line
```

**Đổi tên cấu hình thành tên biến môi trường** theo ba bước:

| Bước | `shop.max-items-per-order` |
| :--- | :--- |
| 1. Dấu chấm thành gạch dưới | `shop_max-items-per-order` |
| 2. **Bỏ** gạch ngang | `shop_maxitemsperorder` |
| 3. Viết hoa | `SHOP_MAXITEMSPERORDER` |

> [!WARNING]
> Bước 2 hay bị sai nhất: gạch ngang bị **bỏ đi**, không đổi thành gạch dưới. `spring.datasource.url` không có gạch ngang nên thành `SPRING_DATASOURCE_URL`.

Nhờ thứ tự này, bạn đóng gói jar **một lần**, rồi mỗi nơi chạy tự đè những gì cần đổi.

---

## 7. Giữ bí mật

### 7.1. Ba quy tắc

1. **Mật khẩu thật không bao giờ nằm trong file được Git theo dõi**, kể cả repo riêng tư.
2. Trong file cấu hình chỉ ghi **chỗ trống**:

```properties
spring.datasource.password=${DB_PASSWORD}
```

3. Giá trị thật đến từ biến môi trường ở nơi chạy. Thiếu thì ứng dụng không khởi động, tốt hơn nhiều so với chạy bằng mật khẩu mặc định.

### 7.2. Trên máy cá nhân: file .env

Gõ biến môi trường mỗi lần chạy thì phiền. Tạo file `.env` ở thư mục gốc của project:

```properties
DB_PASSWORD=secret
JWT_SECRET=chi-dung-tren-may-ca-nhan-0123456789
```

Bảo Spring Boot đọc thêm file đó, có thì đọc, không có thì thôi:

```properties
spring.config.import=optional:file:.env[.properties]
```

Và **ngay lập tức** thêm vào `.gitignore`:

```text
.env
```

Kèm theo một file `.env.example` chỉ có tên, không có giá trị, để người khác biết cần khai báo gì.

> [!CAUTION]
> **Lỡ đẩy mật khẩu lên GitHub rồi thì sao?** Xóa đi và commit lại **không đủ**, nó vẫn còn trong lịch sử, và có những chương trình quét GitHub liên tục. Việc đầu tiên phải làm là **đổi mật khẩu đó** ở nơi cấp, rồi mới dọn lịch sử.

### 7.3. Trên máy chủ

Với Docker Compose ([bài về Compose](../../devops/docker/06-docker-compose.md)):

```yaml
services:
  app:
    image: my-shop:1.0
    environment:
      SPRING_PROFILES_ACTIVE: prod
      SPRING_DATASOURCE_URL: jdbc:mysql://db:3306/shop
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD}
```

Công ty lớn dùng kho bí mật chuyên dụng như Vault hoặc dịch vụ của AWS, Google Cloud. Ý tưởng vẫn vậy: **code chỉ biết tên, không biết giá trị**.

---

## 8. Bật tắt tính năng

Muốn đưa code tính năng mới lên máy chủ nhưng **chưa mở** cho khách? Dùng một công tắc:

```java
package com.example.demo;

import java.util.List;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@ConditionalOnProperty(name = "feature.recommendation", havingValue = "true")
public class RecommendationController {

    @GetMapping("/api/recommendations")
    public List<String> list() {
        return List.of("Số đỏ", "Chí Phèo");
    }
}
```

Không khai báo, rồi khai báo `feature.recommendation=true`:

**Kết quả:**

```text
off -> 404
["Số đỏ","Chí Phèo"] <- on
```

Tắt thì bean **không được tạo**, địa chỉ đó coi như không tồn tại. Có trục trặc thì đổi một biến rồi khởi động lại, không cần quay về phiên bản cũ.

**`@Profile` hay `@ConditionalOnProperty`?** Khác theo **nơi chạy** thì dùng profile. Khác theo **tính năng** thì dùng công tắc. Đừng tạo profile kiểu `prod-co-goi-y-khong-co-momo`.

---

## 9. Auto-configuration hoạt động ra sao?

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Giờ bạn đủ kiến thức để hiểu "phép màu" ở bài 1. Thêm driver MySQL là có kết nối, **ai** đã làm? Bên trong thư viện của Spring Boot có những class cấu hình trông đại khái thế này (đã rút gọn):

```java
@AutoConfiguration
@ConditionalOnClass(DataSource.class)                 // có thư viện database không?
public class DataSourceAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean                         // bạn đã tự khai báo cái nào chưa?
    DataSource dataSource(DataSourceProperties properties) {
        return ...;                                   // tạo theo spring.datasource.*
    }
}
```

Toàn những thứ bạn vừa học: `@Bean`, điều kiện, và `@ConfigurationProperties`. Điều kiện hay gặp:

| Nhãn | Chỉ tạo khi |
| :--- | :--- |
| `@ConditionalOnClass` | Có thư viện đó trong project |
| `@ConditionalOnMissingBean` | Bạn **chưa** tự khai báo bean loại đó |
| `@ConditionalOnProperty` | Cấu hình có giá trị đó |

`@ConditionalOnMissingBean` chính là lý do **"ý của bạn luôn được ưu tiên"**: bạn tạo `DataSource` của mình thì Spring Boot tự rút lui.

**Muốn xem nó đã quyết định những gì?** Chạy với tham số `--debug`, log sẽ in bảng *Condition Evaluation Report* liệt kê từng cái được bật, từng cái bị bỏ và lý do.

---

## 10. Đoán kết quả

### 10.1. Cổng nào?

`application.properties` có `server.port=8080`. `application-prod.properties` có `server.port=80`. Chạy:

```bash
SERVER_PORT=9090 java -jar demo.jar --spring.profiles.active=prod
```

<details>
<summary><b>Xem đáp án</b></summary>

**9090.** Biến môi trường thắng mọi file bên trong jar, kể cả file của profile.

</details>

### 10.2. Hai profile cùng lúc

Chạy với `--spring.profiles.active=dev,prod`, dùng ba file ở mục 5.1. `payment-url` và `debug-tools` là gì?

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
payment-url = https://pay.example.com
debug-tools = true
```

Cả hai file cùng được đọc. Nếu trùng tên thì profile **đứng sau** thắng.

</details>

### 10.3. Vì sao không ăn?

Bạn đặt biến môi trường `SHOP_MAX_ITEMS_PER_ORDER=50` nhưng ứng dụng vẫn dùng 20.

<details>
<summary><b>Xem đáp án</b></summary>

Sai tên. Gạch ngang phải **bỏ đi**: `SHOP_MAXITEMSPERORDER=50`.

</details>

---

## 11. Lỗi thường gặp

| # | Lỗi | Nguyên nhân / Cách đúng |
| :---: | :--- | :--- |
| 1 | `Could not resolve placeholder 'xyz'` | Chưa khai báo, gõ sai tên, hoặc quên bật profile chứa nó |
| 2 | `@Value` ra `null` | Object tạo bằng `new`, hoặc đọc trong constructor khi dùng field. Nhận qua tham số constructor |
| 3 | `required a bean of type 'ShopProperties'` | Quên `@ConfigurationPropertiesScan` |
| 4 | Đổi file cấu hình mà không thấy gì đổi | Chưa khởi động lại, hoặc bị biến môi trường đè lên |
| 5 | File yaml báo lỗi lạ | Dùng Tab, hoặc thụt lề lệch |
| 6 | Giá trị có dấu cách thừa ở cuối dòng | `.properties` giữ nguyên dấu cách cuối dòng. Xóa đi |
| 7 | Chữ có dấu trong `.properties` thành ký tự lạ | Spring Boot đọc file `.properties` bằng bảng mã ISO-8859-1, không phải UTF-8. Để chữ đó trong file **yaml**. Muốn giữ `.properties` thì vào IntelliJ, **Settings**, **File Encodings**, đánh dấu **Transparent native-to-ascii conversion** |
| 8 | Mật khẩu nằm trong `application-prod.properties` trên Git | Đổi mật khẩu, chuyển sang `${DB_PASSWORD}` |
| 9 | Mỗi người trong nhóm sửa `application.properties` theo máy mình | Dùng `.env` hoặc `application-local.properties` không đưa lên Git |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - Thứ gì đổi theo nơi chạy thì **để ngoài code**. Đóng gói một lần, chạy mọi nơi.
> - Một hai giá trị: `@Value("${ten:macdinh}")`. Cả nhóm: `@ConfigurationProperties` với `record` và `@Validated`.
> - **Profile** tách cấu hình theo môi trường. File profile chỉ chứa chỗ khác.
> - Ưu tiên tăng dần: file chung, file profile, biến môi trường, dòng lệnh.
> - Tên biến môi trường: chấm thành `_`, **bỏ** gạch ngang, viết hoa.
> - Bí mật đi qua biến môi trường. `.env` luôn nằm trong `.gitignore`.
> - **Auto-configuration** là những class `@Bean` có điều kiện, và luôn nhường bean của bạn.

**Trả lời phỏng vấn trong 30 giây:** *"Em tách cấu hình ra khỏi code để cùng một file jar chạy được ở mọi môi trường. Cấu hình chung nằm trong application.properties, phần khác nhau nằm trong file theo profile như application-prod. Biến môi trường và tham số dòng lệnh được ưu tiên cao hơn file, nên em dùng biến môi trường cho mật khẩu và không bao giờ đưa bí mật lên Git. Với một nhóm cấu hình, em dùng @ConfigurationProperties kèm @Validated để sai là ứng dụng không khởi động. Auto-configuration của Spring Boot cũng dựa trên các điều kiện, ví dụ ConditionalOnMissingBean, nên bean em tự khai báo luôn được ưu tiên."*

**Học sâu hơn chủ đề này:** [Auto-configuration và tự viết starter](../core/10-custom-starter.md).

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** với mỗi bài, thử cả ba cách đổi giá trị: sửa file, đặt biến môi trường, thêm tham số dòng lệnh.

### 13.1. Dễ: Lời chào theo giờ

Tạo `GET /api/hello` trả về lời chào lấy từ cấu hình `app.greeting`, mặc định là `Hello`. Chạy với tham số để đổi thành `Xin chao` mà không sửa file nào.

<details>
<summary><b>Gợi ý</b></summary>

Giá trị mặc định viết sau dấu hai chấm trong `@Value`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    private final String greeting;

    public HelloController(@Value("${app.greeting:Hello}") String greeting) {
        this.greeting = greeting;
    }

    @GetMapping("/api/hello")
    public String hello() {
        return greeting + "!";
    }
}
```

Chạy bình thường, rồi chạy với `java -jar demo.jar "--app.greeting=Xin chao"`:

**Kết quả:**

```text
Hello!
Xin chao!
```

</details>

### 13.2. Vừa: Phí ship theo vùng

Phí giao hàng mỗi vùng một khác và hay thay đổi. Đọc từ cấu hình dạng bảng: `shipping.fees.hcm=15000`, `shipping.fees.hanoi=30000`, và `shipping.default-fee=45000` cho vùng không có trong bảng. Thêm một vùng mới **không được** phải sửa code.

<details>
<summary><b>Gợi ý</b></summary>

`Map<String, Integer>` trong record cấu hình nhận được mọi khóa nằm dưới `shipping.fees`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo;

import java.util.Map;
import org.springframework.boot.context.properties.ConfigurationProperties;

@ConfigurationProperties("shipping")
public record ShippingProperties(Map<String, Integer> fees, int defaultFee) {

    public int feeFor(String region) {
        return fees.getOrDefault(region, defaultFee);
    }
}
```

```properties
shipping.fees.hcm=15000
shipping.fees.hanoi=30000
shipping.default-fee=45000
```

```java
package com.example.demo;

import org.springframework.web.bind.annotation.*;

@RestController
public class ShippingController {

    private final ShippingProperties shipping;

    public ShippingController(ShippingProperties shipping) {
        this.shipping = shipping;
    }

    @GetMapping("/api/shipping/{region}")
    public int fee(@PathVariable String region) {
        return shipping.feeFor(region);
    }
}
```

Chạy kèm `--shipping.fees.danang=25000` để thêm Đà Nẵng mà không sửa gì:

```console
$ curl -s localhost:8080/api/shipping/hcm
15000
$ curl -s localhost:8080/api/shipping/danang
25000
$ curl -s localhost:8080/api/shipping/cantho
45000
```

</details>

### 13.3. Khó: Chặn cấu hình nguy hiểm ở prod

Viết một class làm ứng dụng **từ chối khởi động** nếu đang chạy `prod` mà `app.jwt-secret` ngắn hơn 32 ký tự, hoặc vẫn là giá trị mẫu có chữ `changeme`.

<details>
<summary><b>Gợi ý</b></summary>

Một `@Component` có `@Profile("prod")` kiểm tra ngay trong constructor. Ném exception trong constructor thì ứng dụng dừng.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Profile;
import org.springframework.stereotype.Component;

@Component
@Profile("prod")
public class ProductionGuard {

    public ProductionGuard(@Value("${app.jwt-secret:}") String secret) {
        if (secret.length() < 32 || secret.contains("changeme")) {
            throw new IllegalStateException("app.jwt-secret is not safe for production");
        }
    }
}
```

Lần lượt: chạy ở máy cá nhân; chạy `prod` mà quên đặt; chạy `prod` có đặt đàng hoàng.

**Kết quả:**

```text
1. Started
2. Application run failed: java.lang.IllegalStateException: app.jwt-secret is not safe for production
3. Started
```

Không in giá trị của bí mật ra thông báo lỗi, vì log có nhiều người đọc được.

</details>

---

## 14. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Vì sao đưa cấu hình ra khỏi code?</summary>

Để cùng một file jar chạy được ở nhiều nơi mà không phải sửa và đóng gói lại.

</details>

<details>
<summary><b>Câu 2:</b> Những loại giá trị nào nên nằm ngoài code?</summary>

Giá trị đổi theo môi trường, giá trị hay chỉnh, và bí mật. Ví dụ địa chỉ database, số món tối đa trong một đơn, mật khẩu. Còn luật cố định của nghiệp vụ thì cứ để trong code.

</details>

<details>
<summary><b>Câu 3:</b> <code>application.properties</code> và <code>application.yaml</code> khác gì nhau?</summary>

Chỉ khác cách viết. Yaml gọn khi lồng nhiều cấp nhưng dễ sai thụt lề.

</details>

<details>
<summary><b>Câu 4:</b> Tên cấu hình nên viết theo kiểu nào?</summary>

Chữ thường nối bằng gạch ngang, như `max-items-per-order`. Trong Java vẫn đặt `maxItemsPerOrder`, Spring Boot tự ghép hai cách viết với nhau.

</details>

### Đọc cấu hình

<details>
<summary><b>Câu 5:</b> <code>@Value("${a.b:5}")</code> nghĩa là gì?</summary>

Lấy giá trị `a.b`, không có thì dùng 5. Không có dấu `:` thì bắt buộc phải khai báo. Viết `${a.b:}` thì mặc định là chuỗi rỗng.

</details>

<details>
<summary><b>Câu 6:</b> Khai báo thiếu mà <code>@Value</code> không có mặc định thì sao?</summary>

Ứng dụng không khởi động, báo `Could not resolve placeholder`.

</details>

<details>
<summary><b>Câu 7:</b> <code>@ConfigurationProperties("shop")</code> làm gì?</summary>

Gom mọi giá trị bắt đầu bằng `shop.` vào một object. Ví dụ `shop.max-items` đi vào `maxItems`. Khai báo bằng `record` là gọn nhất.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao nên dùng nó thay cho nhiều <code>@Value</code>?</summary>

Tên nằm một chỗ, có kiểu rõ ràng, kiểm tra được giá trị và dễ kiểm thử.

</details>

<details>
<summary><b>Câu 9:</b> Cần thêm nhãn gì để Spring Boot tìm thấy các class đó?</summary>

`@ConfigurationPropertiesScan`, hoặc `@EnableConfigurationProperties`.

</details>

<details>
<summary><b>Câu 10:</b> <code>@Validated</code> trên class cấu hình có lợi gì?</summary>

Giá trị sai thì ứng dụng không khởi động, phát hiện ngay lúc triển khai.

</details>

<details>
<summary><b>Câu 11:</b> <code>shop.cart-timeout=45m</code> gán được vào kiểu nào?</summary>

`Duration`, Spring Boot hiểu `45m` là 45 phút. Các cách viết khác: `10s`, `500ms`, `2h`. Dung lượng cũng vậy: `10MB` vào kiểu `DataSize`.

</details>

### Profile

<details>
<summary><b>Câu 12:</b> Profile là gì?</summary>

Tên một bộ cấu hình cho một môi trường, như `dev`, `prod`. Cùng một file jar, bật `dev` thì nối vào database trên máy mình, bật `prod` thì nối vào database thật.

</details>

<details>
<summary><b>Câu 13:</b> File <code>application-prod.properties</code> được đọc khi nào?</summary>

Khi profile `prod` được bật, và nó ghi đè file chung. Phần giữa dấu gạch và dấu chấm phải đúng tên profile. Gõ sai tên thì file bị bỏ qua mà không có lỗi nào.

</details>

<details>
<summary><b>Câu 14:</b> Bật profile bằng biến môi trường nào?</summary>

`SPRING_PROFILES_ACTIVE`. Ví dụ trong `compose.yaml`: `SPRING_PROFILES_ACTIVE: prod`. Chạy tay thì `java -jar app.jar --spring.profiles.active=prod`.

</details>

<details>
<summary><b>Câu 15:</b> Có cần chép lại toàn bộ cấu hình vào file profile không?</summary>

Không, chỉ ghi những chỗ khác với phần chung. Chép lại hết thì sau này sửa một giá trị phải sửa nhiều file và rất dễ sót.

</details>

<details>
<summary><b>Câu 16:</b> <code>@Profile("!prod")</code> nghĩa là gì?</summary>

Bean được tạo ở mọi nơi, trừ khi bật `prod`. Hợp với những thứ chỉ để thử, như dữ liệu mẫu hay hộp thư giả.

</details>

<details>
<summary><b>Câu 17:</b> Bật hai profile có cùng một giá trị thì ai thắng?</summary>

Profile đứng sau trong danh sách. `spring.profiles.active=dev,local` thì `local` ghi đè `dev`.

</details>

<details>
<summary><b>Câu 18:</b> Làm sao biết ứng dụng đang chạy profile nào?</summary>

Nhìn dòng `profile is active` ở đầu log. Ghi là `The following 1 profile is active: "prod"`. Không bật gì thì thấy `No active profile set`.

</details>

### Ưu tiên và bí mật

<details>
<summary><b>Câu 19:</b> Thứ tự ưu tiên tăng dần của bốn nguồn thường dùng?</summary>

File chung, file profile, biến môi trường, tham số dòng lệnh.

</details>

<details>
<summary><b>Câu 20:</b> <code>shop.max-items</code> ứng với biến môi trường nào?</summary>

`SHOP_MAXITEMS`: bỏ gạch ngang, chấm thành gạch dưới, viết hoa.

</details>

<details>
<summary><b>Câu 21:</b> Vì sao không để mật khẩu trong file cấu hình trên Git?</summary>

Ai đọc được repo cũng thấy, và nó nằm mãi trong lịch sử. Có những công cụ tự động quét GitHub để tìm mật khẩu và khóa API, thường chỉ sau vài phút.

</details>

<details>
<summary><b>Câu 22:</b> Lỡ đẩy mật khẩu lên GitHub, việc đầu tiên là gì?</summary>

Đổi mật khẩu đó ở nơi cấp, rồi mới dọn lịch sử Git. Xóa commit không đủ, vì có thể đã có người tải về. Mật khẩu cũ phải coi như đã lộ.

</details>

<details>
<summary><b>Câu 23:</b> <code>${DB_PASSWORD}</code> trong file cấu hình lấy giá trị từ đâu?</summary>

Từ biến môi trường hoặc nguồn cấu hình khác có tên đó. Không tìm thấy thì ứng dụng không khởi động, và như vậy là đúng ý: thà dừng còn hơn chạy với mật khẩu trống.

</details>

<details>
<summary><b>Câu 24:</b> Có <code>.env</code> rồi thì cần làm gì với Git?</summary>

Thêm vào `.gitignore`, và để lại `.env.example` không chứa giá trị.

</details>

### Điều kiện và auto-configuration

<details>
<summary><b>Câu 25:</b> <code>@ConditionalOnProperty</code> dùng để làm gì?</summary>

Chỉ tạo bean khi cấu hình có giá trị yêu cầu, hay dùng làm công tắc tính năng.

</details>

<details>
<summary><b>Câu 26:</b> Khi nào dùng profile, khi nào dùng công tắc tính năng?</summary>

Khác theo nơi chạy thì dùng profile. Khác theo tính năng thì dùng công tắc.

</details>

<details>
<summary><b>Câu 27:</b> Auto-configuration là gì?</summary>

Các class cấu hình có sẵn của Spring Boot, tạo bean khi thỏa điều kiện.

</details>

<details>
<summary><b>Câu 28:</b> <code>@ConditionalOnMissingBean</code> có ý nghĩa gì?</summary>

Chỉ tạo khi bạn chưa tự khai báo, nên bean của bạn luôn được ưu tiên.

</details>

<details>
<summary><b>Câu 29:</b> Muốn xem auto-configuration nào được bật thì làm gì?</summary>

Chạy với `--debug` và đọc Condition Evaluation Report. Báo cáo chia hai phần: `Positive matches` là được bật, `Negative matches` là bị bỏ qua kèm lý do.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao thà không khởi động còn hơn chạy với cấu hình sai?</summary>

Lỗi lộ ra ngay lúc triển khai, không âm thầm gây hậu quả cho khách.

</details>

---

| [« Bài 7: Kiểm tra dữ liệu và xử lý lỗi](./07-validation-and-error-handling.md) | [Về đầu trang](#bài-8-cấu-hình-cho-từng-môi-trường-configuration-and-profiles) | [Bài 9: Kiểm thử »](./09-testing.md) |
| :--- | :---: | ---: |
