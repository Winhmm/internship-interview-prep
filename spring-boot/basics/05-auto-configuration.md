# Bài 5: Vì sao Spring Boot "tự biết"? (Auto-configuration)

> **Spring Boot · Căn bản · Bài 5/20**
>
> Ở bài 2 bạn mở hộp ra và thấy hơn trăm bean mình chưa từng viết. Ai tạo chúng? Dựa vào đâu? Muốn đổi thì làm sao? Nhiều người dùng Spring Boot nhiều năm vẫn coi đó là phép thuật, và mỗi khi phép thuật hỏng thì bó tay. Bài này mở nắp ra xem, rồi dùng đúng cơ chế đó để đưa mọi con số của cửa hàng (phí giao, mức miễn phí, tên shop) ra khỏi code, để đổi mà không cần biên dịch lại.

**Sau bài này bạn sẽ nắm được:**

- [x] Giải thích auto-configuration bằng hai chữ: **nếu** và **trừ khi**
- [x] Đọc báo cáo điều kiện để biết vì sao một thứ được bật hay không
- [x] Thay một bean mặc định của Spring Boot bằng bean của mình
- [x] Đưa cấu hình vào `application.yml` và đọc ra bằng `@ConfigurationProperties`
- [x] Dùng profile để có cấu hình riêng cho máy mình và máy chủ
- [x] Biết giá trị nào thắng khi cùng một khóa được khai báo ở nhiều nơi

**Bản đồ bài học:**

```mermaid
mindmap
  root((Tự cấu hình))
    Bên trong
      Danh sách ứng viên
      Điều kiện
      Nhường chỗ cho bạn
    Cấu hình
      application.yml
      ConfigurationProperties
      Thứ tự ưu tiên
    Profile
      dev
      prod
    Bí mật
      Biến môi trường
      Không đưa lên Git
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mục 1 và 2 là phần hiểu, mục 3 trở đi là phần dùng hằng ngày. Đừng bỏ phần hiểu: nó giúp bạn đoán được phần còn lại.
> 2. Khi dạy, viết lên bảng câu: "**Nếu** trong nhà có bếp ga **thì** lắp bình ga, **trừ khi** chủ nhà đã tự lắp". Mọi class tự cấu hình đều là câu đó.
> 3. Mỗi lần thêm một starter mới ở các bài sau, hãy tự hỏi: "nó sẽ tự tạo ra những bean nào?".

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 4: Bean](./04-beans.md), nhất là phần `@Configuration` và `@Bean`.
>
> **Về kết quả trong bài:** mọi lệnh và mọi kết quả đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, MySQL 8.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, project đang ở đâu](#trước-khi-bắt-đầu)**

1. [Mở nắp ra xem](#1-mở-nắp-ra-xem)
2. [Xem tận mắt](#2-xem-tận-mắt)
3. [Đưa cấu hình ra khỏi code](#3-đưa-cấu-hình-ra-khỏi-code)
4. [Đọc cấu hình cho đàng hoàng](#4-đọc-cấu-hình-cho-đàng-hoàng)
5. [Cùng một khóa, nhiều nơi khai báo](#5-cùng-một-khóa-nhiều-nơi-khai-báo)
6. [Profile: ở nhà một kiểu, máy chủ một kiểu](#6-profile-ở-nhà-một-kiểu-máy-chủ-một-kiểu)
7. [Giữ bí mật](#7-giữ-bí-mật)
8. [Nhìn lại và lưu](#8-nhìn-lại-và-lưu)
9. [Đoán kết quả](#9-đoán-kết-quả)
10. [Lỗi thường gặp](#10-lỗi-thường-gặp)
11. [Tóm tắt nhanh](#11-tóm-tắt-nhanh)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Câu hỏi ôn tập](#13-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An mua một căn nhà "thông minh". Lúc dọn vào, nhà tự kiểm tra:

- Có bếp điện? **Nếu có** thì tự bật ổ điện cho bếp.
- Có tủ lạnh? Không thấy, vậy **bỏ qua**.
- Có đèn? Có. Tự lắp bóng đèn vàng, **trừ khi** An đã tự mang bóng đèn tới.

An không phải khai báo gì. Nhưng An vẫn làm chủ: muốn bóng đèn trắng thì cứ lắp bóng trắng, nhà thấy có rồi sẽ **không** lắp đè lên. Muốn chỉnh độ sáng thì vặn núm, không cần thay đèn.

![Căn nhà tự kiểm tra có bếp, có tủ lạnh, có đèn không rồi tự lắp, thấy chủ nhà đã lắp thì thôi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-05-story.png)

Ba mức can thiệp đó cũng là ba mức bạn can thiệp vào Spring Boot:

| Mức | Ở nhà An | Ở Spring Boot |
| :---: | :--- | :--- |
| 1 | Không làm gì, dùng mặc định | Thêm starter là xong |
| 2 | Vặn núm chỉnh độ sáng | Sửa `application.yml` |
| 3 | Tự lắp bóng đèn của mình | Khai báo `@Bean` cùng loại |

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Auto-configuration** | Tự tạo bean dựa trên những gì có trong project | Nhà tự lắp đồ |
| **Classpath** | Tất cả class và thư viện mà chương trình nhìn thấy | Đồ đạc đang có trong nhà |
| **Điều kiện (condition)** | Luật để bật hay bỏ qua một phần cấu hình | "Nếu có bếp thì..." |
| **Property** | Một cặp khóa và giá trị cấu hình | Núm vặn |
| **YAML** | Dạng file cấu hình dùng thụt lề để chia nhóm | Dàn ý có thụt đầu dòng |
| **Profile** | Một bộ cấu hình có tên, bật tắt được | Chế độ "ở nhà" và "đi vắng" |
| **Biến môi trường** | Giá trị đặt ở hệ điều hành, bên ngoài chương trình | Tờ giấy dán ngoài cửa |

### Project đang ở đâu?

| | |
| :--- | :--- |
| **Trước bài này** | Phí giao 30.000, mức 500.000 nằm cứng trong code |
| **Sau bài này** | Mọi con số nằm trong file cấu hình; đổi được lúc chạy; có hai profile `dev` và `prod` |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 3, 4, 5 | Hiểu cơ chế, đưa được cấu hình ra ngoài |
| **Lần hai** | 2, 6, 7 | Đọc báo cáo điều kiện, dùng profile, giữ bí mật |
| **Khi ôn phỏng vấn** | 8, 9, 10 | Trả lời câu "auto-configuration hoạt động thế nào?" |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành).

---

## 1. Mở nắp ra xem

### 1.1. Một danh sách rất dài

Khi thấy `@SpringBootApplication` (bên trong có `@EnableAutoConfiguration`), Spring Boot làm việc sau: mở **từng file jar** trong classpath, tìm một file văn bản tên là

```text
META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

Trong đó chỉ là danh sách tên class, mỗi dòng một cái. Ví dụ thư viện Tomcat của Spring Boot có dòng:

```text
org.springframework.boot.tomcat.autoconfigure.servlet.TomcatServletWebServerAutoConfiguration
```

Gộp mọi jar của Spring Boot lại thì có hơn ba trăm class như vậy, lo cho web, database, bảo mật, gửi mail, Kafka, Redis... Project của bạn chỉ dùng vài starter nên chỉ thấy vài chục. Chúng là **ứng viên**, chưa phải là được dùng.

### 1.2. Mỗi class là một câu "nếu... trừ khi..."

Đây là class lo Tomcat, chép từ mã nguồn Spring Boot 4.2 và lược bớt:

```java
@AutoConfiguration
@ConditionalOnClass({ ServletRequest.class, Tomcat.class, ... })          // NẾU có class Tomcat trong classpath
@ConditionalOnWebApplication(type = Type.SERVLET)                         // và NẾU đây là ứng dụng web
@EnableConfigurationProperties(TomcatServerProperties.class)              // các núm vặn: server.tomcat.*
public final class TomcatServletWebServerAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean(value = ServletWebServerFactory.class, ...) // TRỪ KHI bạn đã tự khai báo
    TomcatServletWebServerFactory tomcatServletWebServerFactory(...) {
        ...
    }
}
```

Đọc thành tiếng người: *"**Nếu** trong project có Tomcat và đây là ứng dụng web, thì tạo một bean Tomcat, **trừ khi** lập trình viên đã tự tạo rồi."*

Không có phép thuật nào. Nó chính là `@Configuration` và `@Bean` mà bạn đã viết ở bài 4, có thêm **điều kiện**.

| Nhãn điều kiện | Nghĩa |
| :--- | :--- |
| `@ConditionalOnClass` | Chỉ khi class này có trong classpath, tức là đã thêm thư viện |
| `@ConditionalOnMissingBean` | Chỉ khi **chưa ai** khai báo bean kiểu này |
| `@ConditionalOnBean` | Chỉ khi **đã có** bean kiểu này |
| `@ConditionalOnProperty` | Chỉ khi cấu hình có giá trị như thế này |

### 1.3. Vì vậy starter mới "có tác dụng ngay"

Ghép hai ý lại, bạn hiểu trọn vẹn chuyện gì xảy ra khi thêm một starter:

```mermaid
flowchart TD
    A["Thêm spring-boot-starter-webmvc vào pom.xml"] --> B["Maven tải jar về<br/>class Tomcat xuất hiện trong classpath"]
    B --> C["Khởi động: đọc danh sách ứng viên"]
    C --> D{"ConditionalOnClass:<br/>có Tomcat không?"}
    D -- "Có" --> E{"ConditionalOnMissingBean:<br/>bạn đã tự tạo chưa?"}
    D -- "Không" --> X["Bỏ qua"]
    E -- "Chưa" --> F["Tạo bean Tomcat"]
    E -- "Rồi" --> Y["Nhường, dùng cái của bạn"]
```

Đó cũng là lý do **thêm thư viện mà chưa cấu hình có thể làm ứng dụng không lên**. Bài 9, khi thêm thư viện database, Spring Boot sẽ thấy ngay và đòi địa chỉ kết nối.

---

## 2. Xem tận mắt

### 2.1. Báo cáo điều kiện

Chạy ứng dụng với tham số `--debug`. Trong IntelliJ: mở **Edit Configurations** (góc trên bên phải), ô **Program arguments**, gõ `--debug`. Chạy lại, log có thêm một bản báo cáo dài, chia hai phần. Trích vài mục:

**Những gì được bật** (*Positive matches*):

```text
JacksonAutoConfiguration matched:
   - @ConditionalOnClass found required class 'tools.jackson.databind.json.JsonMapper' (OnClassCondition)

TomcatServletWebServerAutoConfiguration matched:
   - @ConditionalOnClass found required classes 'jakarta.servlet.ServletRequest', 'org.apache.catalina.startup.Tomcat', 'org.apache.coyote.UpgradeProtocol', 'org.springframework.boot.tomcat.servlet.TomcatServletWebServerFactory' (OnClassCondition)
   - found 'session' scope (OnWebApplicationCondition)
```

**Những gì bị bỏ qua** (*Negative matches*), kèm lý do:

```text
AopAutoConfiguration.AspectJAutoProxyingConfiguration:
   Did not match:
      - @ConditionalOnClass did not find required class 'org.aspectj.weaver.Advice' (OnClassCondition)

GsonHttpMessageConvertersConfiguration:
   Did not match:
      - @ConditionalOnClass did not find required class 'com.google.gson.Gson' (OnClassCondition)
```

Đọc mục cuối: phần dùng thư viện Gson bị bỏ qua, vì trong project **không có** class `Gson`. Còn Jackson thì được bật, vì có class `JsonMapper`. Đúng như câu "nếu... thì..." ở mục 1.

Khi nào cần tới báo cáo này? Khi bạn đã thêm thư viện mà nó **im lặng không chạy**. Tìm tên class tự cấu hình của nó trong phần bị bỏ qua, đọc lý do, là biết thiếu gì.

### 2.2. Tự khai báo, xem Spring Boot nhường chỗ

Mặc định, `Clock` không có sẵn nên ta tự tạo ở bài 4. Giờ thử với một thứ Spring Boot **có tạo sẵn**: `JsonMapper` của Jackson. Hỏi trước: đang có mấy cái, do ai tạo?

```java
for (String name : box.getBeanNamesForType(JsonMapper.class)) {
    log.info("{} do {} tạo", name, box.getBeanDefinition(name).getResourceDescription());
}
```

```text
INFO  com.example.shop.info.WhoMadeIt : jacksonJsonMapper do class path resource [org/springframework/boot/jackson/autoconfigure/JacksonAutoConfiguration.class] tạo
```

Do Spring Boot tạo. Giờ tự khai báo một cái của mình:

```java
@Configuration
public class JsonConfig {

    @Bean
    public JsonMapper myJsonMapper() {
        return JsonMapper.builder().enable(SerializationFeature.INDENT_OUTPUT).build();      // JSON xuống dòng cho đẹp
    }
}
```

```text
INFO  com.example.shop.info.WhoMadeIt : myJsonMapper do class path resource [com/example/shop/common/JsonConfig.class] tạo
```

Cái của Spring Boot **biến mất**, vì điều kiện `@ConditionalOnMissingBean` không còn đúng nữa. Bạn không phải tắt gì cả, chỉ cần khai báo cái của mình.

> [!WARNING]
> Thay hẳn bean mặc định nghĩa là **mất luôn** những thứ Spring Boot đã chỉnh sẵn trong đó. Nếu chỉ muốn đổi một chút, hãy vặn núm trong file cấu hình (mức 2). Với Jackson, dòng `spring.jackson.serialization.indent-output: true` là đủ.

Thử xong thì xóa `JsonConfig` đi, project không cần tới nó.

---

## 3. Đưa cấu hình ra khỏi code

### 3.1. Vì sao phải đưa ra?

Mở `StandardShippingPolicy`:

```java
private static final long FEE = 30_000;
private static final long FREE_FROM = 500_000;
```

Cuối tuần An muốn miễn phí giao cho đơn từ 300.000. Phải gọi bạn, bạn sửa code, biên dịch, kiểm thử, đưa lên máy chủ, chỉ vì **một con số**. Thứ hai lại làm lần nữa để đổi về.

Quy tắc: **thứ gì đổi theo thời gian hoặc theo nơi chạy thì đừng để trong code.**

### 3.2. Hai dạng file, và một cái bẫy tiếng Việt

Project được tạo với file `application.properties`, mỗi dòng một cặp `khóa=giá trị`. Thử thêm thông tin cửa hàng vào đó:

**Sửa file** `src/main/resources/application.properties`, nội dung đầy đủ:

```properties
spring.application.name=shop
shop.slogan=Bàn phím, chuột, tai nghe
```

Rồi cho `InfoController` đọc ra bằng `@Value`, cách đọc **một** giá trị đơn giản nhất:

**Sửa file** `src/main/java/com/example/shop/info/InfoController.java`, nội dung đầy đủ:

```java
package com.example.shop.info;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class InfoController {

    private final String slogan;

    record ShopInfo(String name, String slogan) {
    }

    public InfoController(@Value("${shop.slogan}") String slogan) {       // lấy giá trị của khóa shop.slogan
        this.slogan = slogan;
    }

    @GetMapping("/api/info")
    public ShopInfo info() {
        return new ShopInfo("An Shop", slogan);
    }
}
```

```http
GET http://localhost:8080/api/info
```

**Trả về `200 OK`:**

```json
{"name": "An Shop", "slogan": "BÃ n phÃ­m, chuá»t, tai nghe"}
```

Chữ có dấu **nát hết**. Lý do có từ thời xa xưa: Spring Boot đọc file `.properties` bằng bảng mã ISO-8859-1, bảng mã không có chữ Việt. (Hiểu kỹ hơn ở [bài về bảng mã](../../java-core/strings/06-unicode-and-encoding.md).)

Cách gọn nhất là đổi sang dạng file thứ hai, **YAML**: luôn được đọc bằng UTF-8, và gom nhóm nhìn dễ hơn. Phần lớn công ty hiện nay cũng dùng dạng này.

### 3.3. Đổi sang `application.yml`

Trong `src/main/resources`, **đổi tên** `application.properties` thành `application.yml` (chuột phải, **Refactor**, **Rename**), rồi thay toàn bộ nội dung:

**Tạo file** `src/main/resources/application.yml`:

```yaml
spring:
  application:
    name: shop

shop:
  name: An Shop
  slogan: Bàn phím, chuột, tai nghe
  shipping:
    standard-fee: 30000
    free-from: 500000
    express-fee: 60000
```

So hai dạng:

| `.properties` | `.yml` |
| :--- | :--- |
| `shop.shipping.standard-fee=30000` | Thụt lề ba cấp `shop`, `shipping`, `standard-fee` |
| Lặp lại phần đầu ở mỗi dòng | Viết một lần |
| Khó sai cú pháp | **Sai thụt lề là sai nghĩa** |

Ba luật của YAML: thụt lề bằng **dấu cách**, không dùng Tab; các khóa cùng cấp phải **thẳng hàng**; sau dấu `:` phải có **một dấu cách**.

---

## 4. Đọc cấu hình cho đàng hoàng

### 4.1. `@ConfigurationProperties`

`@Value` ổn khi chỉ có một giá trị. Có năm, sáu giá trị cùng nhóm thì nên gom vào **một object có kiểu**:

**Tạo file** `src/main/java/com/example/shop/common/ShopProperties.java`:

```java
package com.example.shop.common;

import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.bind.DefaultValue;

/** Mọi khóa bắt đầu bằng "shop." trong application.yml. */
@ConfigurationProperties("shop")
public record ShopProperties(String name, String slogan, @DefaultValue Shipping shipping) {

    public record Shipping(
            @DefaultValue("30000") long standardFee,            // shop.shipping.standard-fee
            @DefaultValue("500000") long freeFrom,              // shop.shipping.free-from
            @DefaultValue("60000") long expressFee) {           // shop.shipping.express-fee
    }
}
```

Spring Boot tự ghép: `shop.name` vào `name`, `shop.shipping.standard-fee` vào `shipping().standardFee()`. Tên trong file viết kiểu `standard-fee`, tên trong Java viết kiểu `standardFee`, nó tự hiểu là một.

Bật việc tìm các class như vậy bằng một nhãn trên class chính:

Trong `ShopApplication.java`, thay:

```java
@SpringBootApplication
```

thành:

```java
@SpringBootApplication
@ConfigurationPropertiesScan                     // tìm mọi class có @ConfigurationProperties
```

Cần import thêm: `org.springframework.boot.context.properties.ConfigurationPropertiesScan`.

`ShopProperties` giờ là một **bean** như mọi bean khác, ai cần thì xin qua constructor.

### 4.2. Dùng nó

**Sửa file** `src/main/java/com/example/shop/shipping/StandardShippingPolicy.java`, nội dung đầy đủ:

```java
package com.example.shop.shipping;

import com.example.shop.common.ShopProperties;
import org.springframework.stereotype.Component;

@Component("standard")
public class StandardShippingPolicy implements ShippingPolicy {

    private final ShopProperties.Shipping config;

    public StandardShippingPolicy(ShopProperties properties) {
        this.config = properties.shipping();
    }

    @Override
    public String label() {
        return "Giao thường (2 đến 3 ngày)";
    }

    @Override
    public long fee(long subtotal) {
        return subtotal >= config.freeFrom() ? 0 : config.standardFee();
    }
}
```

**Sửa file** `src/main/java/com/example/shop/shipping/ExpressShippingPolicy.java`, nội dung đầy đủ:

```java
package com.example.shop.shipping;

import com.example.shop.common.ShopProperties;
import org.springframework.stereotype.Component;

@Component("express")
public class ExpressShippingPolicy implements ShippingPolicy {

    private final ShopProperties.Shipping config;

    public ExpressShippingPolicy(ShopProperties properties) {
        this.config = properties.shipping();
    }

    @Override
    public String label() {
        return "Giao nhanh (trong 2 giờ)";
    }

    @Override
    public long fee(long subtotal) {
        return config.expressFee();
    }
}
```

**Sửa file** `src/main/java/com/example/shop/info/InfoController.java`, nội dung đầy đủ:

```java
package com.example.shop.info;

import com.example.shop.common.ShopProperties;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class InfoController {

    private final ShopProperties shop;

    record ShopInfo(String name, String slogan, long freeShippingFrom) {
    }

    public InfoController(ShopProperties shop) {
        this.shop = shop;
    }

    @GetMapping("/api/info")
    public ShopInfo info() {
        return new ShopInfo(shop.name(), shop.slogan(), shop.shipping().freeFrom());
    }
}
```

```http
GET http://localhost:8080/api/info
```

**Trả về `200 OK`:**

```json
{"name": "An Shop", "slogan": "Bàn phím, chuột, tai nghe", "freeShippingFrom": 500000}
```

Tiếng Việt đã đúng, và không còn con số nào nằm cứng trong code.

| | `@Value` | `@ConfigurationProperties` |
| :--- | :--- | :--- |
| Hợp với | Một, hai giá trị lẻ | Một nhóm |
| Kiểu dữ liệu | Từng cái một | Cả object, có lồng nhau |
| Gõ sai tên khóa | Lỗi lúc khởi động, hoặc im lặng nếu có mặc định | Dùng giá trị mặc định |
| IntelliJ gợi ý | Ít | Tốt |
| Test | Phải khởi động Spring | `new ShopProperties(...)` là xong |

---

## 5. Cùng một khóa, nhiều nơi khai báo

### 5.1. Đổi mà không sửa file

Không động vào file nào, chạy ứng dụng với tham số:

```bash
java -jar shop.jar --shop.shipping.free-from=300000
```

```http
GET http://localhost:8080/api/shipping/fee?subtotal=350000
```

**Trả về `200 OK`:**

```json
{"method": "standard", "subtotal": 350000, "fee": 0, "total": 350000}
```

Miễn phí từ 300.000. Khuyến mãi cuối tuần của An xong trong một dòng.

Hoặc dùng **biến môi trường**, cách phổ biến nhất trên máy chủ và trong Docker. Tên khóa viết hoa, dấu chấm thành gạch dưới, dấu gạch ngang **bỏ đi**:

```bash
SHOP_SHIPPING_FREEFROM=100000 java -jar shop.jar
```

```http
GET http://localhost:8080/api/shipping/fee?subtotal=150000
```

**Trả về `200 OK`:**

```json
{"method": "standard", "subtotal": 150000, "fee": 0, "total": 150000}
```

(Trên PowerShell gõ `$env:SHOP_SHIPPING_FREEFROM=100000` ở một dòng riêng rồi mới chạy. Trong IntelliJ thì điền vào ô **Environment variables** của **Edit Configurations**.)

### 5.2. Ai thắng ai?

Có đủ mười mấy nguồn cấu hình, nhưng hằng ngày chỉ cần nhớ thứ tự này. **Dòng dưới thắng dòng trên:**

| Thứ tự | Nguồn | Ví dụ |
| :---: | :--- | :--- |
| 1 | Mặc định trong code | `@DefaultValue("30000")` |
| 2 | `application.yml` đóng trong jar | Cấu hình chung |
| 3 | `application-{profile}.yml` | Cấu hình cho từng môi trường, xem mục 6 |
| 4 | Biến môi trường | `SHOP_SHIPPING_FREEFROM` |
| 5 | Tham số dòng lệnh | `--shop.shipping.free-from=...` |

Dễ nhớ bằng ý này: **càng ở gần lúc chạy thì càng mạnh.** Người đứng trước máy chủ lúc bấm nút chạy có tiếng nói cuối cùng.

---

## 6. Profile: ở nhà một kiểu, máy chủ một kiểu

### 6.1. Vấn đề

Trên máy bạn: muốn log thật chi tiết, database ở `localhost`. Trên máy chủ: log gọn, database ở địa chỉ khác. Cùng một file jar, hai bộ cấu hình.

### 6.2. Tạo hai bộ

Tạo thêm hai file cạnh `application.yml`. Chỉ ghi những gì **khác** so với file chung:

**Tạo file** `src/main/resources/application-dev.yml`:

```yaml
logging:
  level:
    com.example.shop: debug        # máy mình: xem thật kỹ code của shop
```

**Tạo file** `src/main/resources/application-prod.yml`:

```yaml
logging:
  level:
    root: warn                     # máy chủ: chỉ ghi chuyện đáng lo
    com.example.shop: info
```

Thêm một dòng log mức `debug` để thấy khác biệt. Sửa `ShippingService`:

Trong `ShippingService.java`, thay:

```java
        return policy.fee(subtotal);
    }
```

thành:

```java
        long fee = policy.fee(subtotal);
        log.debug("Phí giao {} cho đơn {} là {}", method, subtotal, fee);
        return fee;
    }
```

Trong `ShippingService.java`, thay:

```java
    private final Map<String, ShippingPolicy> policies;             // {express=..., pickup=..., standard=...}
```

thành:

```java
    private static final Logger log = LoggerFactory.getLogger(ShippingService.class);

    private final Map<String, ShippingPolicy> policies;             // {express=..., pickup=..., standard=...}
```

Cần import thêm: `org.slf4j.Logger`, `org.slf4j.LoggerFactory`.

### 6.3. Bật

Chạy với profile `dev`. Trong IntelliJ: **Edit Configurations**, ô **Active profiles** gõ `dev` (nếu không thấy ô đó thì gõ `--spring.profiles.active=dev` vào **Program arguments**).

Gọi `/api/shipping/fee?subtotal=200000`, log hiện:

```text
DEBUG c.example.shop.shipping.ShippingService : Phí giao standard cho đơn 200000 là 30000
```

Và dòng lúc khởi động đã đổi:

```text
INFO  com.example.shop.ShopApplication : The following 1 profile is active: "dev"
```

Đổi sang `prod` thì mấy dòng của Tomcat biến mất (chúng ở mức `info`, mà `root` chỉ cho từ `warn`), chỉ còn log của chính shop:

```text
INFO  com.example.shop.ShopApplication : Starting ShopApplication using Java 21.0.13.1 with PID 21397 (D:\projects\shop\target\classes started by An in D:\projects\shop)
INFO  com.example.shop.ShopApplication : The following 1 profile is active: "prod"
INFO  com.example.shop.ShopApplication : Started ShopApplication in 1.974 seconds (process running for 2.257)
INFO  com.example.shop.common.StartupReport : Mở cửa ngày 2026-12-28, có 3 cách giao hàng
```

**Từ giờ trong khóa này, luôn chạy với profile `dev`** trên máy bạn.

> [!TIP]
> Đặt sẵn trong IntelliJ một lần rồi quên đi. **Đừng** ghi `spring.profiles.active: dev` vào `application.yml`: file đó đi theo lên máy chủ, và máy chủ sẽ chạy ở chế độ dev mà không ai biết.

### 6.4. Bật tắt cả một bean

Profile còn dùng để bật tắt bean. Ví dụ bean thêm dữ liệu mẫu chỉ nên có ở máy mình:

```java
@Component
@Profile("dev")                      // chỉ tồn tại khi chạy với profile dev
public class SampleData implements ApplicationRunner { ... }
```

Ta sẽ dùng đúng cách này ở bài 11.

---

## 7. Giữ bí mật

Mật khẩu database, khóa ký token, mật khẩu gửi mail: những thứ này **không bao giờ** được nằm trong Git, kể cả khi repo để chế độ riêng tư. Xóa đi ở lần commit sau cũng vô ích, vì lịch sử vẫn còn.

Cách làm: trong file cấu hình chỉ ghi **chỗ trống**, giá trị thật tới từ biến môi trường.

```yaml
spring:
  datasource:
    password: ${DB_PASSWORD}                 # bắt buộc phải có, thiếu là không khởi động
shop:
  payment-key: ${PAYMENT_KEY:khoa-thu}       # thiếu thì dùng giá trị sau dấu hai chấm
```

`${TÊN}` nghĩa là "lấy giá trị của `TÊN` ở nơi khác". `${TÊN:mặc định}` là "không có thì dùng cái này". Bài 9 sẽ dùng cách này cho mật khẩu MySQL.

| Được để trong Git | Không được |
| :--- | :--- |
| Tên shop, phí giao, mức log | Mật khẩu |
| Địa chỉ `localhost` | Khóa ký token, khóa API |
| Tên biến môi trường | Giá trị của biến đó trên máy chủ |

> Đào sâu: [Tự viết một starter](../core/10-custom-starter.md) để thấy trọn vẹn hai nửa: tự cấu hình và núm vặn.

---

## 8. Nhìn lại và lưu

```text
src/main/
├── java/com/example/shop/
│   ├── common/
│   │   ├── ShopProperties.java          # mới, các khóa shop.*
│   │   ├── StartupReport.java
│   │   └── TimeConfig.java
│   ├── info/
│   │   └── InfoController.java          # sửa
│   ├── shipping/
│   │   ├── ExpressShippingPolicy.java   # sửa
│   │   ├── PickupShippingPolicy.java
│   │   ├── ShippingController.java
│   │   ├── ShippingPolicy.java
│   │   ├── ShippingService.java         # sửa
│   │   └── StandardShippingPolicy.java  # sửa
│   └── ShopApplication.java             # sửa
└── resources/
    ├── application-dev.yml              # mới, riêng cho máy mình
    ├── application-prod.yml             # mới, riêng cho máy chủ
    └── application.yml                  # mới, cấu hình chung
```

```bash
git add .
git commit -m "Bài 5: đưa cấu hình ra application.yml, thêm profile"
```

---

## 9. Đoán kết quả

### 9.1. Ba nơi cùng nói

`application.yml` ghi `free-from: 500000`. `application-dev.yml` ghi `free-from: 200000`. Chạy với `--spring.profiles.active=dev --shop.shipping.free-from=100000`. Đơn 150.000 có được miễn phí không?

<details>
<summary><b>Xem đáp án</b></summary>

**Có.** Tham số dòng lệnh thắng tất cả, nên mức là 100.000. Bỏ tham số đó đi thì mức là 200.000 (file profile thắng file chung), và đơn 150.000 phải trả phí.

</details>

### 9.2. Bỏ starter

Xóa `spring-boot-starter-webmvc` khỏi `pom.xml`, còn lại mỗi `spring-boot-starter`. Chạy một ứng dụng chỉ có `ShopApplication` thì sao?

<details>
<summary><b>Xem đáp án</b></summary>

Nó khởi động rồi **tắt luôn**, không lỗi gì. Không có Tomcat trong classpath thì điều kiện `@ConditionalOnClass` không đúng, không có máy chủ web nào được tạo, và hàm `main` chạy tới cuối là hết chuyện. Thứ giữ cho ứng dụng sống mãi chính là Tomcat đang ngồi chờ khách.

</details>

### 9.3. Thụt lề sai

```yaml
shop:
  name: An Shop
shipping:
  free-from: 100000
```

Mức miễn phí là bao nhiêu?

<details>
<summary><b>Xem đáp án</b></summary>

**500.000**, giá trị mặc định trong code. `shipping` bị viết sát lề nên khóa thành `shipping.free-from`, không phải `shop.shipping.free-from`. Không ai đọc khóa đó, và cũng không có lỗi nào. Thấy cấu hình "không ăn" thì kiểm tra thụt lề trước tiên.

</details>

---

## 10. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Sửa cấu hình mà không thấy đổi | Sai thụt lề, sai tên khóa, hoặc nguồn khác mạnh hơn đang đè lên | Mục 5.2 và 9.3 |
| Chữ Việt trong `application.properties` bị nát | File đó được đọc bằng ISO-8859-1 | Dùng `application.yml` |
| `Could not resolve placeholder 'DB_PASSWORD'` | Chưa đặt biến môi trường | Đặt trong Edit Configurations |
| `found character '\t(TAB)' that cannot start any token` | Dùng phím Tab trong YAML | Thay bằng dấu cách |
| `required a bean of type 'ShopProperties'` | Quên `@ConfigurationPropertiesScan` | Thêm vào class chính |
| Có cả `application.properties` lẫn `application.yml` | Hai file cùng khóa, `.properties` thắng, rất khó dò | Chỉ giữ một dạng |
| Thêm starter xong ứng dụng không lên | Tự cấu hình của nó đòi thông tin | Đọc phần Description, khai báo thứ nó cần |

---

## 11. Tóm tắt nhanh

> [!NOTE]
> - **Auto-configuration** là các class `@Configuration` có điều kiện: *nếu* có thư viện này *thì* tạo bean kia, *trừ khi* bạn đã tự tạo.
> - Danh sách ứng viên nằm trong file `AutoConfiguration.imports` của từng jar.
> - Muốn đổi: **vặn núm** trong file cấu hình, hoặc **khai báo bean** của mình.
> - Chạy với `--debug` để xem vì sao một phần được bật hay bỏ qua.
> - Cấu hình riêng thì gom bằng **`@ConfigurationProperties`**.
> - **Thứ tự ưu tiên:** mặc định, `application.yml`, file profile, biến môi trường, tham số dòng lệnh.
> - **Profile** để có cấu hình riêng cho từng môi trường.
> - **Bí mật** đi qua biến môi trường, không vào Git.

**Trả lời phỏng vấn trong 30 giây:** *"Khi khởi động, Spring Boot đọc danh sách các class auto-configuration trong file AutoConfiguration.imports của từng jar. Mỗi class có điều kiện như @ConditionalOnClass và @ConditionalOnMissingBean, nên chỉ được áp dụng khi có thư viện tương ứng và khi mình chưa tự khai báo bean đó. Nhờ vậy thêm starter là chạy được ngay, mà vẫn ghi đè được. Muốn tùy chỉnh em sửa application.yml, còn cấu hình riêng thì em dùng @ConfigurationProperties. Xem được vì sao một cấu hình bật hay tắt bằng cờ --debug."*

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước rồi mới mở gợi ý. Cách của bạn khác lời giải mà chạy đúng thì vẫn đúng.

### 12.1. Dễ: Số điện thoại hỗ trợ

Thêm `shop.hotline` với mặc định `1900 0000`, hiện ra ở `/api/info`. Chạy với tham số để đổi thành số khác mà không sửa file.

<details>
<summary><b>Gợi ý</b></summary>

Thêm một thành phần có `@DefaultValue` vào `ShopProperties`, rồi thêm vào `ShopInfo`.

</details>

<details>
<summary><b>Lời giải</b></summary>

Trong `ShopProperties.java`, thay:

```java
public record ShopProperties(String name, String slogan, @DefaultValue Shipping shipping) {
```

thành:

```java
public record ShopProperties(String name, String slogan, @DefaultValue("1900 0000") String hotline,
                             @DefaultValue Shipping shipping) {
```

Trong `InfoController.java`, thay:

```java
    record ShopInfo(String name, String slogan, long freeShippingFrom) {
```

thành:

```java
    record ShopInfo(String name, String slogan, String hotline, long freeShippingFrom) {
```

Trong `InfoController.java`, thay:

```java
        return new ShopInfo(shop.name(), shop.slogan(), shop.shipping().freeFrom());
```

thành:

```java
        return new ShopInfo(shop.name(), shop.slogan(), shop.hotline(), shop.shipping().freeFrom());
```

Chạy với `--shop.hotline="0901 234 567"`:

**Trả về `200 OK`:**

```json
{
  "name": "An Shop",
  "slogan": "Bàn phím, chuột, tai nghe",
  "hotline": "0901 234 567",
  "freeShippingFrom": 500000
}
```

</details>

### 12.2. Vừa: Công tắc giao nhanh

Mùa mưa bão, An muốn **tắt hẳn** giao nhanh bằng cấu hình `shop.shipping.express-enabled=false`. Khi tắt, `/api/shipping/options` không còn lựa chọn đó. Không được viết `if`.

<details>
<summary><b>Gợi ý</b></summary>

Dùng đúng thứ Spring Boot dùng: `@ConditionalOnProperty` đặt trên `ExpressShippingPolicy`. Thuộc tính `matchIfMissing` để mặc định là bật.

</details>

<details>
<summary><b>Lời giải</b></summary>

Trong `ExpressShippingPolicy.java`, thay:

```java
@Component("express")
```

thành:

```java
@Component("express")
@ConditionalOnProperty(name = "shop.shipping.express-enabled", havingValue = "true", matchIfMissing = true)
```

Cần import thêm: `org.springframework.boot.autoconfigure.condition.ConditionalOnProperty`.

Chạy với `--shop.shipping.express-enabled=false`:

```http
GET http://localhost:8080/api/shipping/options?subtotal=100000
```

**Trả về `200 OK`:**

```json
[
  {"method": "pickup", "label": "Nhận tại cửa hàng", "fee": 0},
  {"method": "standard", "label": "Giao thường (2 đến 3 ngày)", "fee": 30000}
]
```

Bean không được tạo, `Map` trong `ShippingService` tự thiếu đi một phần tử, mọi thứ khác vẫn chạy. Bạn vừa viết một "auto-configuration" của riêng mình.

</details>

### 12.3. Khó: Bắt lỗi cấu hình sớm

Ai đó gõ nhầm `free-from: -1`. Ứng dụng vẫn chạy, và mọi đơn đều được miễn phí giao. Làm sao để cấu hình sai thì ứng dụng **từ chối khởi động**, kèm lời giải thích?

<details>
<summary><b>Gợi ý</b></summary>

`ShopProperties.Shipping` là `record`, nên có thể kiểm tra ngay trong constructor rút gọn. Object này được tạo lúc khởi động.

</details>

<details>
<summary><b>Lời giải</b></summary>

Trong `ShopProperties.java`, thay:

```java
            @DefaultValue("60000") long expressFee) {           // shop.shipping.express-fee
```

thành:

```java
            @DefaultValue("60000") long expressFee) {           // shop.shipping.express-fee

        public Shipping {
            if (standardFee < 0 || freeFrom < 0 || expressFee < 0) {
                throw new IllegalArgumentException("shop.shipping.*: các con số không được âm");
            }
        }
```

```text
APPLICATION FAILED TO START
Description:
Failed to bind properties under 'shop.shipping' to com.example.shop.common.ShopProperties$Shipping:
    Reason: java.lang.IllegalArgumentException: shop.shipping.*: các con số không được âm
Action:
```

Hỏng sớm, hỏng rõ ràng, trước khi có khách nào vào. Ở bài 12, bạn sẽ thấy cách gọn hơn: gắn `@Validated` và `@Min(0)` lên từng thành phần.

</details>

---

## 13. Câu hỏi ôn tập

### Bên trong

<details>
<summary><b>Câu 1:</b> Auto-configuration là gì?</summary>

Là việc Spring Boot tự tạo bean dựa trên những thư viện có trong project và cấu hình hiện có.

</details>

<details>
<summary><b>Câu 2:</b> Spring Boot lấy danh sách các class tự cấu hình ở đâu?</summary>

Trong file `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` của từng jar.

</details>

<details>
<summary><b>Câu 3:</b> <code>@ConditionalOnClass</code> nghĩa là gì?</summary>

Chỉ áp dụng khi class chỉ định có trong classpath, tức là thư viện đó đã được thêm vào.

</details>

<details>
<summary><b>Câu 4:</b> <code>@ConditionalOnMissingBean</code> nghĩa là gì?</summary>

Chỉ tạo bean khi chưa ai khai báo bean cùng kiểu, nhờ vậy bean của mình được ưu tiên.

</details>

<details>
<summary><b>Câu 5:</b> Class tự cấu hình khác class <code>@Configuration</code> mình viết ở điểm nào?</summary>

Về bản chất giống nhau, chỉ thêm điều kiện để biết lúc nào nên áp dụng.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao thêm một starter là tính năng đó chạy được ngay?</summary>

Starter mang thư viện vào classpath, làm cho điều kiện của class tự cấu hình tương ứng trở thành đúng.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao có khi thêm starter xong ứng dụng lại không khởi động được?</summary>

Phần tự cấu hình được bật và đòi thông tin chưa có, ví dụ địa chỉ database.

</details>

<details>
<summary><b>Câu 8:</b> Làm sao biết vì sao một phần tự cấu hình không được bật?</summary>

Chạy với `--debug` và đọc phần Negative matches trong báo cáo điều kiện.

</details>

<details>
<summary><b>Câu 9:</b> Muốn thay một bean mặc định của Spring Boot thì làm gì?</summary>

Khai báo `@Bean` cùng kiểu của mình, bean mặc định sẽ tự nhường.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao nên ưu tiên chỉnh trong file cấu hình hơn là thay hẳn bean?</summary>

Thay hẳn thì mất luôn những thứ Spring Boot đã chỉnh sẵn trong bean đó.

</details>

### File cấu hình

<details>
<summary><b>Câu 11:</b> Vì sao phải đưa cấu hình ra khỏi code?</summary>

Để đổi theo thời gian và theo nơi chạy mà không phải sửa, biên dịch và phát hành lại.

</details>

<details>
<summary><b>Câu 12:</b> <code>application.yml</code> khác <code>application.properties</code> ở điểm nào?</summary>

YAML gom nhóm bằng thụt lề và luôn đọc bằng UTF-8. Dạng properties viết khóa đầy đủ trên từng dòng.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao tiếng Việt trong <code>application.properties</code> bị lỗi?</summary>

Spring Boot đọc file đó bằng ISO-8859-1, bảng mã không có chữ Việt.

</details>

<details>
<summary><b>Câu 14:</b> Ba luật cú pháp của YAML cần nhớ là gì?</summary>

Thụt lề bằng dấu cách, khóa cùng cấp phải thẳng hàng, sau dấu hai chấm có một dấu cách.

</details>

<details>
<summary><b>Câu 15:</b> <code>@Value</code> và <code>@ConfigurationProperties</code> khác nhau thế nào?</summary>

`@Value` lấy từng giá trị lẻ. `@ConfigurationProperties` gom cả nhóm vào một object có kiểu.

</details>

<details>
<summary><b>Câu 16:</b> <code>shop.shipping.standard-fee</code> ghép vào tên nào trong Java?</summary>

`standardFee`. Spring Boot tự hiểu các cách viết khác nhau của cùng một tên.

</details>

<details>
<summary><b>Câu 17:</b> <code>@ConfigurationPropertiesScan</code> để làm gì?</summary>

Để tìm các class có `@ConfigurationProperties` và biến chúng thành bean.

</details>

<details>
<summary><b>Câu 18:</b> <code>@DefaultValue</code> dùng để làm gì?</summary>

Cho giá trị mặc định khi không nơi nào khai báo khóa đó.

</details>

### Thứ tự ưu tiên

<details>
<summary><b>Câu 19:</b> Tham số dòng lệnh và <code>application.yml</code> cùng có một khóa thì ai thắng?</summary>

Tham số dòng lệnh.

</details>

<details>
<summary><b>Câu 20:</b> Kể thứ tự ưu tiên từ yếu tới mạnh.</summary>

Mặc định trong code, `application.yml`, file theo profile, biến môi trường, tham số dòng lệnh.

</details>

<details>
<summary><b>Câu 21:</b> Khóa <code>shop.shipping.free-from</code> viết thành biến môi trường thế nào?</summary>

`SHOP_SHIPPING_FREEFROM`: viết hoa, dấu chấm thành gạch dưới, bỏ dấu gạch ngang.

</details>

<details>
<summary><b>Câu 22:</b> Cấu hình sửa mà không có tác dụng thì kiểm tra gì trước?</summary>

Thụt lề và tên khóa, sau đó xem có nguồn mạnh hơn đang đè lên không.

</details>

### Profile và bí mật

<details>
<summary><b>Câu 23:</b> Profile là gì?</summary>

Một bộ cấu hình có tên, bật lên khi chạy, để mỗi môi trường dùng cấu hình khác nhau.

</details>

<details>
<summary><b>Câu 24:</b> File cấu hình của profile <code>dev</code> tên là gì?</summary>

`application-dev.yml`.

</details>

<details>
<summary><b>Câu 25:</b> Bật profile bằng cách nào?</summary>

Tham số `--spring.profiles.active=dev`, hoặc biến môi trường `SPRING_PROFILES_ACTIVE`.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao không ghi <code>spring.profiles.active: dev</code> vào <code>application.yml</code>?</summary>

File đó đi theo lên máy chủ, khiến máy chủ chạy nhầm chế độ dev.

</details>

<details>
<summary><b>Câu 27:</b> <code>@Profile("dev")</code> trên một bean có nghĩa gì?</summary>

Bean chỉ được tạo khi profile `dev` đang bật.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao không được đưa mật khẩu lên Git?</summary>

Ai xem được repo là thấy, và xóa đi thì lịch sử vẫn còn giữ.

</details>

<details>
<summary><b>Câu 29:</b> <code>${DB_PASSWORD:abc}</code> nghĩa là gì?</summary>

Lấy giá trị của `DB_PASSWORD`, không có thì dùng `abc`.

</details>

<details>
<summary><b>Câu 30:</b> Kiểm tra cấu hình sai nên làm lúc nào?</summary>

Ngay lúc khởi động, để ứng dụng từ chối chạy thay vì hoạt động sai âm thầm.

</details>

---

| [« Bài 4: Bean từ A tới Z](./04-beans.md) | [Về đầu trang](#bài-5-vì-sao-spring-boot-tự-biết-auto-configuration) | [Bài 6: HTTP và REST »](./06-http-and-rest.md) |
| :--- | :---: | ---: |
