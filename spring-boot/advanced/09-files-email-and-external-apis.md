# Bài 9: Nói chuyện với thế giới bên ngoài (Files, Email and External APIs)

> **Spring Boot · Nâng cao · Bài 9/10**
>
> Ứng dụng thật không sống một mình. Nó nhận ảnh khách tải lên, gửi email xác nhận, hỏi tỷ giá từ ngân hàng. Điểm chung của cả ba: **bên kia có thể chậm, có thể hỏng, có thể gửi thứ bạn không ngờ tới**. Bài này dạy cách làm, và cách không bị kéo sập theo.

**Sau bài này bạn sẽ nắm được:**

- [x] Nhận file tải lên, kiểm tra và cất an toàn
- [x] Cho tải file xuống đúng tên, đúng loại
- [x] Gửi email có tiếng Việt và mã HTML
- [x] Gọi API của dịch vụ khác bằng `RestClient`
- [x] Đặt thời gian chờ, xử lý lỗi và có phương án dự phòng

**Bản đồ bài học:**

```mermaid
mindmap
  root((Bên ngoài))
    File
      MultipartFile
      Kiểm tra loại
      Đổi tên khi cất
    Email
      JavaMailSender
      Mẫu HTML
      Gửi nền
    Gọi API
      RestClient
      Thời gian chờ
      Xử lý lỗi
    Tự vệ
      Không tin đầu vào
      Phương án dự phòng
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Với mỗi phần, tự hỏi: "nếu bên kia **không trả lời** thì sao?" trước khi hỏi "gọi thế nào?".
> 2. Khi dạy phần upload, đưa ra một file tên `../../../etc/passwd` và hỏi cả lớp chuyện gì sẽ xảy ra.
> 3. Đừng gửi email thật khi học. Dùng hộp thư giả ở mục 3.1.

> [!NOTE]
> **Kiến thức cần có trước:** controller ([bài 7 phần căn bản](../basics/07-spring-mvc.md)), cấu hình ([bài 5 phần căn bản](../basics/05-auto-configuration.md)), chạy nền ([bài 12](./08-caching-async-and-scheduling.md)).
>
> **Về kết quả trong bài:** chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Hộp thư và dịch vụ tỷ giá là hai chương trình nhỏ giả làm máy chủ, chạy ngay trên máy.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Nhận file tải lên](#1-nhận-file-tải-lên)
2. [Cho tải file xuống](#2-cho-tải-file-xuống)
3. [Gửi email](#3-gửi-email)
4. [Gọi API của người khác](#4-gọi-api-của-người-khác)
5. [Khi bên kia hỏng](#5-khi-bên-kia-hỏng)
6. [Danh sách tự kiểm tra](#6-danh-sách-tự-kiểm-tra)
7. [Câu hỏi thực tế](#7-câu-hỏi-thực-tế)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An hợp tác với ba bên. **Khách** gửi ảnh tới để in lên ly. **Bưu điện** nhận thư cảm ơn đi phát. Còn **nhà cung cấp** thì An gọi điện mỗi sáng để hỏi giá hạt cà phê.

Tuần đầu đã đủ chuyện. Có khách gửi "ảnh" mà mở ra là một file lạ, làm treo máy tính của quán. Có hôm nhà cung cấp không bắt máy, An cầm điện thoại chờ **40 phút**, khách xếp hàng dài ra tận đường.

An rút ra ba quy định. Ảnh nhận vào phải **mở ra xem có đúng là ảnh không** và tự đánh số lại, không dùng tên khách đặt. Gọi điện thì **đổ chuông 10 giây không ai nghe là cúp máy**. Và luôn có **bảng giá hôm qua** dán sẵn, để hôm nào không gọi được thì vẫn bán.

![Khách gửi ảnh phải qua kiểm tra, gọi nhà cung cấp quá 10 giây thì cúp máy và dùng bảng giá hôm qua](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/13-story.png)

Đó là **kiểm tra file**, **timeout** và **phương án dự phòng (fallback)**.

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Multipart** | Kiểu gửi yêu cầu gồm nhiều phần, có cả file | Phong bì to đựng cả thư lẫn ảnh |
| **MultipartFile** | File tải lên, trong Java | Tấm ảnh khách gửi |
| **SMTP** | Cách các máy chủ gửi email cho nhau | Quy trình của bưu điện |
| **HTTP client** | Công cụ để ứng dụng của bạn **đi gọi** API khác | Chiếc điện thoại |
| **Timeout** | Thời gian tối đa chịu chờ | Đổ chuông 10 giây thì cúp |
| **Fallback** | Cách làm thay thế khi cách chính hỏng | Bảng giá hôm qua |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 3, 4 | Nhận file, gửi email, gọi được API khác |
| **Lần hai** | 2, 5, 6 | Cho tải xuống, tự vệ khi bên kia hỏng |
| **Khi ôn phỏng vấn** | 7 | Trả lời câu hỏi về lưu file, webhook, dung lượng lớn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Nhận file tải lên

### 1.1. Bản ngây thơ

```java
@PostMapping("/upload")
public String upload(@RequestParam MultipartFile file) throws IOException {
    file.transferTo(Path.of("uploads/" + file.getOriginalFilename()));       // NGUY HIỂM
    return "ok";
}
```

Chạy được, và có **bốn** lỗ hổng:

| Khách gửi | Hậu quả |
| :--- | :--- |
| Tên file là `../../app/config.properties` | Ghi đè file **bên ngoài** thư mục uploads |
| Hai người cùng gửi `anh.jpg` | Người sau đè mất ảnh của người trước |
| File `virus.exe` đổi đuôi thành `.png` | Bạn trở thành nơi phát tán mã độc |
| File 5 GB | Hết ổ đĩa |

### 1.2. Bản tử tế

```java
package com.example.demo;

import java.io.IOException;
import java.io.InputStream;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.Map;
import java.util.UUID;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;
import org.springframework.web.multipart.MultipartFile;

@Service
public class FileStorage {

    private static final Map<String, String> EXTENSIONS = Map.of("image/png", ".png", "image/jpeg", ".jpg");

    private final Path folder;

    public FileStorage(@Value("${app.upload-folder}") Path folder) throws IOException {
        this.folder = Files.createDirectories(folder);
    }

    public String save(MultipartFile file) throws IOException {
        if (file.isEmpty()) {
            throw new IllegalArgumentException("file is empty");
        }
        String type = detectType(file);                                 // tự xem nội dung, không tin lời khai
        String name = UUID.randomUUID() + EXTENSIONS.get(type);         // tự đặt tên, không dùng tên khách gửi
        try (InputStream in = file.getInputStream()) {
            Files.copy(in, folder.resolve(name));
        }
        return name;
    }

    private String detectType(MultipartFile file) throws IOException {
        byte[] head;
        try (InputStream in = file.getInputStream()) {
            head = in.readNBytes(4);
        }
        if (head.length == 4 && (head[0] & 0xFF) == 0x89 && head[1] == 'P' && head[2] == 'N' && head[3] == 'G') {
            return "image/png";
        }
        if (head.length == 4 && (head[0] & 0xFF) == 0xFF && (head[1] & 0xFF) == 0xD8) {
            return "image/jpeg";
        }
        throw new IllegalArgumentException("only PNG and JPEG images are accepted");
    }
}
```

Mỗi loại file có vài byte đầu cố định, gọi là **chữ ký file**. File PNG luôn bắt đầu bằng `89 50 4E 47`. Đổi đuôi file không đổi được những byte này.

```java
package com.example.demo;

import java.io.IOException;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.multipart.MultipartFile;

@RestController
@RequestMapping("/api/covers")
public class FileController {

    record Uploaded(String name) {}

    private final FileStorage storage;

    public FileController(FileStorage storage) {
        this.storage = storage;
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public Uploaded upload(@RequestParam MultipartFile file) throws IOException {
        return new Uploaded(storage.save(file));
    }
}
```

```properties
app.upload-folder=uploads
spring.servlet.multipart.max-file-size=2MB
spring.servlet.multipart.max-request-size=10MB
```

(Mặc định của Spring Boot là 1 MB cho mỗi file và 10 MB cho cả yêu cầu.)

Thử bốn file: ảnh thật, file giả mạo đuôi `.png`, ảnh quá nặng, và một cái tên xấu xa:

```console
$ curl -s -F "file=@cover.png" localhost:8080/api/covers
{"name":"897c7a21-107e-4b7c-a6b6-d1ff6953d745.png"}
$ curl -s -F "file=@fake.png" localhost:8080/api/covers
{"detail":"only PNG and JPEG images are accepted","status":400,"title":"Bad Request"}
$ curl -s -F "file=@big.png" localhost:8080/api/covers
{"detail":"file is too large","status":413,"title":"Content Too Large"}
$ curl -s -F "file=@cover.png;filename=../../hack.png" localhost:8080/api/covers
{"name":"e132d775-24f0-4759-a93b-774334c49350.png"}
$ ls uploads | wc -l
2
```

Tên `../../hack.png` không gây hại gì, vì ta **không dùng** nó. Muốn nhớ tên gốc để hiện cho khách thì cất vào database như một dòng chữ bình thường.

Lỗi quá dung lượng do Spring ném `MaxUploadSizeExceededException`, bắt nó trong `@RestControllerAdvice` để trả lời tử tế như trên. (Bản Spring cũ ghi `title` là "Payload Too Large". Con số 413 thì không đổi.)

![File tải lên đi qua ba bước: kiểm tra dung lượng, xem chữ ký file, đổi tên rồi mới cất](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/13-upload.png)

### 1.3. Cất ở đâu?

| Nơi | Hợp với | Lưu ý |
| :--- | :--- | :--- |
| Thư mục trên máy chủ | Đồ án, một server | Chạy Docker phải gắn volume, không thì mất ([bài về Volume](../../devops/docker/04-volumes.md)) |
| **Kho file trên mạng** (Amazon S3, MinIO, Cloudflare R2) | Dự án thật | Nhiều server dùng chung, không lo đầy ổ |
| Trong database | Gần như không bao giờ | Database phình to, sao lưu chậm |

Database chỉ lưu **tên hoặc đường dẫn** của file.

---

## 2. Cho tải file xuống

```java
@GetMapping("/{name}")
public ResponseEntity<Resource> download(@PathVariable String name) {
    if (!name.matches("[a-f0-9-]{36}\\.(png|jpg)")) {                 // chỉ nhận đúng dạng tên mình đã đặt
        return ResponseEntity.notFound().build();
    }
    Resource file = new FileSystemResource(folder.resolve(name));
    if (!file.exists()) {
        return ResponseEntity.notFound().build();
    }
    return ResponseEntity.ok()
            .contentType(name.endsWith(".png") ? MediaType.IMAGE_PNG : MediaType.IMAGE_JPEG)
            .cacheControl(CacheControl.maxAge(Duration.ofDays(30)))   // ảnh không đổi, trình duyệt cứ giữ
            .body(file);
}
```

Trả về `Resource`, Spring sẽ **đọc tới đâu gửi tới đó**, không nạp cả file vào bộ nhớ.

**Muốn trình duyệt tải về thay vì mở ra xem** (file PDF, Excel), thêm header `Content-Disposition` với tên file:

```java
.header(HttpHeaders.CONTENT_DISPOSITION,
        ContentDisposition.attachment().filename("hoá đơn tháng 12.pdf", StandardCharsets.UTF_8).build().toString())
```

Có `StandardCharsets.UTF_8` thì tên tiếng Việt mới không bị vỡ.

---

## 3. Gửi email

### 3.1. Hộp thư giả để thử

Gửi email thật trong lúc học vừa chậm vừa dễ bị đánh dấu là thư rác. **Mailpit** là một hộp thư giả: nhận mọi email và hiện lên trang web, không gửi đi đâu cả.

```bash
docker run -d --name mailpit -p 1025:1025 -p 8025:8025 axllent/mailpit
```

Gửi email tới cổng `1025`, mở `http://localhost:8025` để xem.

### 3.2. Viết code

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-mail</artifactId>
</dependency>
```

```properties
spring.mail.host=localhost
spring.mail.port=1025
```

```java
package com.example.demo;

import jakarta.mail.MessagingException;
import jakarta.mail.internet.MimeMessage;
import org.springframework.mail.javamail.JavaMailSender;
import org.springframework.mail.javamail.MimeMessageHelper;
import org.springframework.stereotype.Service;
import org.springframework.web.util.HtmlUtils;

@Service
public class OrderMailer {

    private final JavaMailSender mailSender;

    public OrderMailer(JavaMailSender mailSender) {
        this.mailSender = mailSender;
    }

    public void sendConfirmation(String to, String customer, int orderId) throws MessagingException {
        MimeMessage message = mailSender.createMimeMessage();
        MimeMessageHelper helper = new MimeMessageHelper(message, "UTF-8");
        helper.setFrom("shop@example.com");
        helper.setTo(to);
        helper.setSubject("Đơn hàng #" + orderId + " đã được xác nhận");
        helper.setText("""
                <h2>Cảm ơn %s!</h2>
                <p>Đơn hàng <b>#%d</b> đang được chuẩn bị.</p>
                """.formatted(HtmlUtils.htmlEscape(customer, "UTF-8"), orderId), true);      // true: đây là HTML
        mailSender.send(message);
    }
}
```

Email mà hộp thư giả nhận được:

**Kết quả:**

```text
From:    shop@example.com
To:      an@example.com
Subject: Đơn hàng #42 đã được xác nhận
Type:    text/html

<h2>Cảm ơn An &lt;script&gt;!</h2>
<p>Đơn hàng <b>#42</b> đang được chuẩn bị.</p>
```

Ở đây khách khai tên là `An <script>`. Nhờ `htmlEscape`, nó hiện ra như **chữ** chứ không chạy như mã. Mọi thứ khách nhập mà đưa vào HTML đều phải qua bước này.

> [!TIP]
> Email dài thì đừng viết HTML trong Java. Thêm `spring-boot-starter-thymeleaf`, để mẫu trong `resources/templates/order.html`. Thymeleaf tự lo việc thay các ký tự nguy hiểm.

### 3.3. Gửi thật

Gmail cần **mật khẩu ứng dụng** (App Password), không dùng mật khẩu đăng nhập:

```properties
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=${MAIL_USER}
spring.mail.password=${MAIL_APP_PASSWORD}
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
spring.mail.properties.mail.smtp.connectiontimeout=5000
spring.mail.properties.mail.smtp.timeout=5000
```

Gmail giới hạn vài trăm thư mỗi ngày. Dự án thật dùng dịch vụ chuyên gửi thư như Amazon SES, SendGrid.

Và nhớ: gửi email mất gần một giây, nên hãy **chạy nền**, sau khi đơn hàng đã lưu xong ([bài 8, mục 6](./08-caching-async-and-scheduling.md#6-sự-kiện-báo-tin-thay-vì-gọi-từng-người)).

---

## 4. Gọi API của người khác

### 4.1. RestClient

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-restclient</artifactId>
</dependency>
```

Giả sử có một dịch vụ tỷ giá: `GET /rates/USD` trả về `{"currency":"USD","vnd":26000}`. Gom mọi thứ liên quan tới nó vào **một** class:

```java
package com.example.demo;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClient;

@Component
public class RateClient {

    record Rate(String currency, int vnd) {}

    private final RestClient http;

    public RateClient(RestClient.Builder builder, @Value("${app.rates-url}") String baseUrl) {
        this.http = builder.baseUrl(baseUrl).build();
    }

    public int vndPer(String currency) {
        Rate rate = http.get()
                .uri("/rates/{currency}", currency)           // tự mã hóa giá trị, đừng cộng chuỗi
                .retrieve()
                .body(Rate.class);                            // JSON thành object
        return rate.vnd();
    }
}
```

Gửi dữ liệu đi cũng cùng một kiểu:

```java
Payment payment = http.post()
        .uri("/payments")
        .header("Authorization", "Bearer " + apiKey)
        .body(new PaymentRequest(orderId, total))             // object thành JSON
        .retrieve()
        .body(Payment.class);
```

Nhận về một danh sách thì dùng `.body(new ParameterizedTypeReference<List<Rate>>() {})`.

> **Còn `RestTemplate` và `WebClient`?** `RestTemplate` là đời cũ, còn gặp nhiều trong dự án đang chạy. `WebClient` dành cho kiểu lập trình bất đồng bộ. Viết mới thì chọn `RestClient`.

### 4.2. Không viết code luôn

Spring cho phép chỉ khai báo **interface**, giống hệt Spring Data:

```java
@HttpExchange(url = "/rates")
public interface RateApi {

    @GetExchange("/{currency}")
    Rate get(@PathVariable String currency);
}
```

Từ Spring Boot 4, thêm `@ImportHttpServices(group = "rates", types = RateApi.class)` lên class cấu hình và khai báo địa chỉ:

```properties
spring.http.serviceclient.rates.base-url=https://rates.example.com
```

Vậy là `RateApi` thành một bean, inject vào dùng như thường. (Mục 4.2 viết theo [tài liệu](https://docs.spring.io/spring-boot/reference/io/rest-client.html), chưa chạy thử.)

---

## 5. Khi bên kia hỏng

### 5.1. Ba kiểu hỏng

Dịch vụ tỷ giá thử lần lượt: bình thường, không có loại tiền này, đang bảo trì, và **trả lời rất chậm** (4 giây):

**Kết quả:**

```text
USD     after a moment: 26000
XYZ     after a moment: NotFound: 404 Not Found: "{"error":"unknown currency"}"
BROKEN  after a moment: ServiceUnavailable: 503 Service Unavailable: "{"error":"maintenance"}"
SLOW    after 4 s: 26000
```

(`NotFound` và `ServiceUnavailable` là class con của `HttpClientErrorException` và `HttpServerErrorException`, nên bắt class cha là đủ.)

Dòng cuối đáng sợ nhất, vì **không có lỗi nào cả**. Mỗi khách giữ một luồng suốt 4 giây. Tomcat mặc định có 200 luồng, chỉ cần 50 khách mỗi giây là hết sạch, và **cả ứng dụng** đứng hình vì một dịch vụ phụ. Mặc định không có giới hạn chờ hợp lý, nên phải tự đặt:

```properties
spring.http.clients.connect-timeout=2s
spring.http.clients.read-timeout=1s
```

**Kết quả:**

```text
SLOW    after 1 s: ResourceAccessException: I/O error on GET request for "http://localhost:9000/rates/SLOW": Request cancelled
```

> [!CAUTION]
> **Mọi lời gọi ra ngoài đều phải có timeout.** Đây là nguyên nhân hàng đầu khiến một dịch vụ nhỏ hỏng kéo sập cả hệ thống lớn.

![Không có timeout thì mọi luồng bị giữ chờ, có timeout thì luồng được trả lại sau một giây](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/13-timeout.png)

### 5.2. Bắt lỗi và dự phòng

| Exception | Nghĩa | Nên làm |
| :--- | :--- | :--- |
| `HttpClientErrorException` | Bên kia trả 4xx | Mình gửi sai. **Đừng thử lại**, hãy sửa |
| `HttpServerErrorException` | Bên kia trả 5xx | Có thể thử lại sau một chút |
| `ResourceAccessException` | Không kết nối được, hoặc quá giờ | Thử lại, hoặc dùng phương án dự phòng |

```java
package com.example.demo;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Service;
import org.springframework.web.client.HttpClientErrorException;
import org.springframework.web.client.RestClientException;

@Service
public class RateService {

    private static final Logger log = LoggerFactory.getLogger(RateService.class);

    private final RateClient client;
    private final Map<String, Integer> lastKnown = new ConcurrentHashMap<>();     // bảng giá hôm qua

    public RateService(RateClient client) {
        this.client = client;
    }

    public int vndPer(String currency) {
        try {
            int rate = client.vndPer(currency);
            lastKnown.put(currency, rate);
            return rate;
        } catch (HttpClientErrorException e) {
            throw new IllegalArgumentException("unknown currency: " + currency);   // lỗi của người gọi mình
        } catch (RestClientException e) {                                          // hỏng, chậm, không kết nối được
            Integer old = lastKnown.get(currency);
            if (old == null) {
                throw e;
            }
            log.warn("Rate service failed, using last known rate for {}: {}", currency, e.getMessage());
            return old;
        }
    }
}
```

Gọi một lần lúc bình thường, rồi **tắt hẳn** dịch vụ tỷ giá và gọi lại:

**Kết quả:**

```text
First call:  26000
(rate server is now down)
00:44:34.791  WARN --- [           main] com.example.demo.RateService   : Rate service failed, using last known rate for USD: I/O error on GET request for "http://localhost:9000/rates/USD": null
Second call: 26000
```

(Chữ `null` ở cuối dòng cảnh báo là vì Java không nối được tới máy chủ mà không kèm lời giải thích nào.)

Khách vẫn mua hàng được, còn bạn thì thấy cảnh báo trong log.

> **Có phải cái gì cũng dự phòng được?** Không. Tỷ giá cũ vài phút thì tạm được. Còn "không gọi được cổng thanh toán nên coi như đã trả tiền" thì tuyệt đối không. Hãy hỏi người phụ trách nghiệp vụ: khi hỏng thì **được phép** làm gì?

### 5.3. Ngắt mạch

Bên kia đã hỏng 10 phút, mà mỗi khách tới bạn vẫn gọi thử và chờ 1 giây? **Circuit breaker** (cầu dao) đếm số lần hỏng: hỏng nhiều quá thì **ngắt**, trong 30 giây tiếp theo trả lỗi ngay không thèm gọi, rồi thử lại một lần xem đã sống chưa. Thư viện quen thuộc là **Resilience4j**. Người mới chỉ cần biết ý tưởng này, hay được hỏi. Cách viết có ở [bài Microservices](./04-microservices.md).

---

## 6. Danh sách tự kiểm tra

Trước khi nối với bất kỳ dịch vụ nào:

- [ ] Có timeout cho kết nối và cho đọc
- [ ] Địa chỉ và khóa nằm trong cấu hình, khóa nằm trong biến môi trường
- [ ] Mọi lời gọi tới dịch vụ đó nằm trong **một** class, dễ thay và dễ giả khi kiểm thử
- [ ] Phân biệt lỗi 4xx (mình sai) và 5xx (họ hỏng)
- [ ] Chỉ thử lại những việc làm hai lần không sao
- [ ] Không gọi ra ngoài khi đang **mở transaction** database
- [ ] Ghi log lúc hỏng, không ghi khóa API
- [ ] DTO chỉ khai báo những trường mình cần, họ thêm trường mới cũng không sao

---

## 7. Câu hỏi thực tế

*Phần nâng cao, lần đầu học có thể bỏ qua.*

**"File 2 GB thì upload kiểu gì?"** Đừng cho đi qua ứng dụng. Server tạo một **địa chỉ tải lên tạm thời** (*presigned URL*) của S3, trình duyệt gửi file thẳng lên đó. Ứng dụng chỉ giữ tên file.

**"Bên thanh toán báo kết quả cho mình bằng cách nào?"** Bằng **webhook**: họ gọi ngược vào một địa chỉ của bạn. Địa chỉ này ai cũng gọi được, nên phải **kiểm tra chữ ký** họ gửi kèm, và chịu được việc họ gửi **trùng** hai lần.

**"Kiểm thử phần gọi API ngoài thế nào?"** Kiểm thử service thì giả `RateClient` bằng Mockito. Kiểm thử chính `RateClient` thì dùng `@RestClientTest`, hoặc một server giả như WireMock.

**"Vì sao không gọi API ngoài trong `@Transactional`?"** Trong lúc chờ họ trả lời, kết nối database của bạn bị giữ chặt. Nhóm kết nối mặc định chỉ có 10 cái. Mười khách cùng chờ là không ai đọc được database nữa.

---

## 8. Đoán kết quả

### 8.1. Ghi vào đâu?

```java
Path folder = Path.of("/app/uploads");
System.out.println(folder.resolve("../../etc/hosts").normalize());
```

<details>
<summary><b>Xem đáp án</b></summary>

**Kết quả:**

```text
/etc/hosts
```

Đã ra khỏi thư mục uploads. Lỗ hổng này tên là **path traversal**. Tự đặt tên file là cách phòng đơn giản nhất.

</details>

### 8.2. Thử lại có đúng không?

Gọi `POST /payments`, sau 1 giây thì timeout. Code tự động thử lại lần hai và thành công. Khách bị trừ tiền mấy lần?

<details>
<summary><b>Xem đáp án</b></summary>

**Có thể là hai.** Timeout chỉ có nghĩa là bạn **không nhận được trả lời**, không có nghĩa là họ chưa làm. Cách đúng: gửi kèm một mã duy nhất cho mỗi đơn (*idempotency key*), họ thấy trùng mã thì không trừ lần hai.

</details>

### 8.3. Có gửi được không?

```java
@Transactional
public void placeOrder(...) {
    orders.save(order);
    mailer.sendConfirmation(...);        // ném lỗi vì máy chủ email hỏng
}
```

<details>
<summary><b>Xem đáp án</b></summary>

Đơn hàng **bị hoàn lại**, khách mất đơn chỉ vì không gửi được email. Việc phụ không được làm hỏng việc chính. Gửi email **sau** khi lưu xong, bằng `@TransactionalEventListener` và `@Async`.

</details>

---

## 9. Lỗi thường gặp

| # | Lỗi | Nguyên nhân / Cách đúng |
| :---: | :--- | :--- |
| 1 | `Required part 'file' is not present` | Tên trường ở form khác tên tham số, hoặc Postman chưa chọn kiểu **form-data**, **File** |
| 2 | `MaxUploadSizeExceededException` | Tăng `max-file-size`, và cả giới hạn của Nginx (`client_max_body_size`) |
| 3 | Khởi động lại container là mất file | Chưa gắn volume, hoặc nên dùng S3 |
| 4 | Email tiếng Việt thành ký tự lạ | Thiếu `"UTF-8"` trong `MimeMessageHelper` |
| 5 | `535 Authentication failed` với Gmail | Dùng mật khẩu ứng dụng, không dùng mật khẩu đăng nhập |
| 6 | Ứng dụng treo lúc cao điểm | Gọi ra ngoài không có timeout |
| 7 | Cộng chuỗi để tạo địa chỉ, gặp dấu cách hoặc `&` là hỏng | Dùng `uri("/x/{a}", giatri)` |
| 8 | Gọi được trên máy mình, lên Docker thì `Connection refused` | `localhost` trong container là chính container. Dùng tên service ([bài về mạng](../../devops/docker/05-networks.md)) |
| 9 | Đọc cả file vào `byte[]` | File lớn là hết bộ nhớ. Dùng `InputStream`, `Resource` |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **Upload:** giới hạn dung lượng, xem **chữ ký file**, tự đặt tên bằng `UUID`. Không bao giờ dùng tên khách gửi để ghi file.
> - Database lưu **đường dẫn**, file nằm ở thư mục có volume hoặc S3.
> - **Email:** `JavaMailSender`, `MimeMessageHelper` với UTF-8. Thay ký tự nguy hiểm trong dữ liệu khách nhập. Thử bằng Mailpit.
> - **Gọi API:** `RestClient`, gom vào một class, địa chỉ nằm trong cấu hình.
> - **Luôn có timeout.** 4xx là mình sai, 5xx là họ hỏng.
> - Có phương án dự phòng khi được phép. Không thử lại bừa với việc trừ tiền.
> - Việc phụ (email) không được làm hỏng việc chính (đơn hàng).

**Trả lời phỏng vấn trong 30 giây:** *"Khi gọi dịch vụ bên ngoài, em gom vào một class client riêng dùng RestClient, địa chỉ và khóa để trong cấu hình. Quan trọng nhất là đặt timeout, vì nếu họ chậm mà mình cứ chờ thì sẽ cạn luồng và sập theo. Em phân biệt lỗi 4xx là do mình gửi sai với 5xx là họ hỏng, chỉ thử lại những thao tác an toàn, và có phương án dự phòng như dùng dữ liệu gần nhất. Với upload, em không tin tên và kiểu file client gửi: em kiểm tra chữ ký file, tự đặt tên bằng UUID và giới hạn dung lượng, còn database chỉ lưu đường dẫn."*

**Học sâu hơn chủ đề này:** [Microservices, retry và circuit breaker](./04-microservices.md), [WebSocket](../web/04-websocket.md).

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** với bài 11.2 và 11.3, hãy cố tình tắt dịch vụ bên kia đi. Ứng dụng của bạn cư xử thế nào mới là điều đáng xem.

### 11.1. Dễ: Đọc file CSV tải lên

Viết `POST /api/books/import` nhận file CSV, mỗi dòng `tên;giá`, trả về số dòng hợp lệ và danh sách số thứ tự các dòng sai.

<details>
<summary><b>Gợi ý</b></summary>

Bọc `file.getInputStream()` bằng `BufferedReader` với UTF-8 để đọc từng dòng, không nạp cả file.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.List;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.multipart.MultipartFile;

@RestController
public class ImportController {

    record ImportResult(int imported, List<Integer> badLines) {}

    @PostMapping("/api/books/import")
    public ImportResult importBooks(@RequestParam MultipartFile file) throws IOException {
        int ok = 0;
        List<Integer> bad = new ArrayList<>();
        try (var reader = new BufferedReader(new InputStreamReader(file.getInputStream(), StandardCharsets.UTF_8))) {
            String line;
            for (int number = 1; (line = reader.readLine()) != null; number++) {
                String[] parts = line.split(";");
                if (parts.length == 2 && !parts[0].isBlank() && parts[1].trim().matches("\\d{1,9}")) {
                    ok++;                                 // dự án thật: gom lại rồi saveAll
                } else {
                    bad.add(number);
                }
            }
        }
        return new ImportResult(ok, bad);
    }
}
```

```console
$ cat books.csv
Tắt đèn;38000
Số đỏ;rẻ lắm
Lão Hạc;30000
;5000
$ curl -s -F "file=@books.csv" localhost:8080/api/books/import
{"imported":2,"badLines":[2,4]}
```

</details>

### 11.2. Vừa: Thử lại có chừng mực

Viết `callWithRetry` thử tối đa 3 lần, **chờ lâu dần** giữa các lần (200 ms, rồi 400 ms), và **không** thử lại khi lỗi là do mình gửi sai.

<details>
<summary><b>Gợi ý</b></summary>

Lỗi do mình gửi sai là `IllegalArgumentException` trong bài này (tương ứng 4xx ngoài đời). Bắt nó riêng, trước loại tổng quát.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.function.Supplier;

public class Backoff {

    static <T> T callWithRetry(Supplier<T> call) throws InterruptedException {
        long wait = 200;
        for (int attempt = 1; ; attempt++) {
            try {
                return call.get();
            } catch (IllegalArgumentException e) {               // mình gửi sai: thử nữa cũng vậy
                throw e;
            } catch (RuntimeException e) {
                if (attempt == 3) {
                    throw e;
                }
                System.out.println("  attempt " + attempt + " failed, waiting " + wait + " ms");
                Thread.sleep(wait);
                wait *= 2;
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        int[] calls = {0};
        System.out.println(callWithRetry(() -> {
            if (++calls[0] < 3) {
                throw new IllegalStateException("503");
            }
            return "OK on attempt " + calls[0];
        }));

        try {
            callWithRetry(() -> {
                throw new IllegalArgumentException("400");
            });
        } catch (IllegalArgumentException e) {
            System.out.println("Gave up at once: " + e.getMessage());
        }
    }
}
```

**Kết quả:**

```text
  attempt 1 failed, waiting 200 ms
  attempt 2 failed, waiting 400 ms
OK on attempt 3
Gave up at once: 400
```

Chờ lâu dần để bên kia có thời gian hồi phục. Nếu hàng nghìn client cùng thử lại một lúc thì họ càng khó sống lại, nên hệ thống lớn còn cộng thêm một khoảng **ngẫu nhiên** (*jitter*).

</details>

### 11.3. Khó: Xác minh webhook

Cổng thanh toán gọi `POST /api/webhooks/payment` với body JSON và header `X-Signature`, là HMAC-SHA256 của **body** với khóa chung. Hãy từ chối (401) nếu chữ ký sai, và **bỏ qua** nếu nhận lại một `eventId` đã xử lý.

<details>
<summary><b>Gợi ý</b></summary>

Nhận body bằng `@RequestBody String` để ký đúng **từng ký tự** họ gửi. So hai chữ ký bằng `MessageDigest.isEqual`. `Set.add` trả về `false` khi phần tử đã có.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
package com.example.demo;

import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.util.HexFormat;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import tools.jackson.databind.JsonNode;
import tools.jackson.databind.ObjectMapper;

@RestController
public class PaymentWebhook {

    private final byte[] secret;
    private final ObjectMapper json;
    private final Set<String> processed = ConcurrentHashMap.newKeySet();     // dự án thật: bảng có cột UNIQUE

    public PaymentWebhook(@Value("${app.webhook-secret}") String secret, ObjectMapper json) {
        this.secret = secret.getBytes(StandardCharsets.UTF_8);
        this.json = json;
    }

    @PostMapping("/api/webhooks/payment")
    public ResponseEntity<String> receive(@RequestBody String body,
                                          @RequestHeader("X-Signature") String signature) throws Exception {
        Mac mac = Mac.getInstance("HmacSHA256");
        mac.init(new SecretKeySpec(secret, "HmacSHA256"));
        String expected = HexFormat.of().formatHex(mac.doFinal(body.getBytes(StandardCharsets.UTF_8)));
        if (!MessageDigest.isEqual(expected.getBytes(), signature.getBytes())) {
            return ResponseEntity.status(401).body("bad signature");
        }

        JsonNode event = json.readTree(body);
        if (!processed.add(event.get("eventId").asString())) {
            return ResponseEntity.ok("already processed");                   // vẫn trả 200 để họ ngừng gửi lại
        }
        return ResponseEntity.ok("order " + event.get("orderId").asInt() + " marked as paid");
    }
}
```

Biến `B` là body, `S` là chữ ký đúng tính bằng `openssl`:

```console
$ curl -s -X POST localhost:8080/api/webhooks/payment -H "Content-Type: application/json" -H "X-Signature: abc" -d "$B"
bad signature
$ curl -s -X POST localhost:8080/api/webhooks/payment -H "Content-Type: application/json" -H "X-Signature: $S" -d "$B"
order 42 marked as paid
$ curl -s -X POST localhost:8080/api/webhooks/payment -H "Content-Type: application/json" -H "X-Signature: $S" -d "$B"
already processed
```

(Spring Boot 4 dùng Jackson 3, gói `tools.jackson`. Dự án cũ dùng Spring Boot 3 thì `import` từ `com.fasterxml.jackson.databind`, và `asString()` viết là `asText()`.)

`MessageDigest.isEqual` luôn so sánh hết cả chuỗi, trong khi `equals` dừng ngay ở ký tự sai đầu tiên. Chênh lệch thời gian đó đủ để kẻ tấn công kiên nhẫn dò ra chữ ký từng ký tự một.

</details>

---

## 12. Câu hỏi ôn tập

### File

<details>
<summary><b>Câu 1:</b> Kiểu nào trong Spring đại diện cho file tải lên?</summary>

`MultipartFile`. Nó cho biết tên gốc, dung lượng, và đọc nội dung bằng `getInputStream()`. Dữ liệu gửi lên phải là `multipart/form-data`, không phải JSON.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao không dùng tên file khách gửi để lưu?</summary>

Có thể chứa `../` để ghi ra ngoài thư mục, hoặc trùng tên và đè lên file khác.

</details>

<details>
<summary><b>Câu 3:</b> Path traversal là gì?</summary>

Lỗ hổng cho phép truy cập file ngoài thư mục cho phép bằng những đường dẫn như `../../`.

</details>

<details>
<summary><b>Câu 4:</b> Làm sao biết một file thật sự là PNG?</summary>

Xem vài byte đầu (chữ ký file), không tin phần đuôi hay `Content-Type`.

</details>

<details>
<summary><b>Câu 5:</b> Giới hạn dung lượng tải lên bằng cấu hình nào?</summary>

`spring.servlet.multipart.max-file-size` và `max-request-size`.

</details>

<details>
<summary><b>Câu 6:</b> Nên lưu file ở đâu khi có nhiều server?</summary>

Kho file dùng chung như Amazon S3 hoặc MinIO. Lưu trên đĩa của một server thì server khác không thấy, và tạo lại container là mất sạch.

</details>

<details>
<summary><b>Câu 7:</b> Database nên lưu gì về file?</summary>

Tên hoặc đường dẫn, không lưu nội dung file. Nhét file vào database làm bản sao lưu phình to và mọi câu truy vấn đụng tới cột đó đều chậm.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao trả về <code>Resource</code> khi cho tải file lớn?</summary>

Spring gửi dần từng phần, không nạp cả file vào bộ nhớ. Trả về `byte[]` thì mười khách cùng tải file 100 MB là mất 1 GB bộ nhớ.

</details>

<details>
<summary><b>Câu 9:</b> Presigned URL là gì?</summary>

Địa chỉ tạm thời cho phép client tải file thẳng lên kho file, không đi qua ứng dụng.

</details>

### Email

<details>
<summary><b>Câu 10:</b> Gửi email trong Spring bằng bean nào?</summary>

`JavaMailSender`. Thêm `spring-boot-starter-mail` và khai báo `spring.mail.host` là Spring Boot tự tạo bean này.

</details>

<details>
<summary><b>Câu 11:</b> Mailpit dùng để làm gì?</summary>

Hộp thư giả khi phát triển, nhận mọi email mà không gửi ra ngoài.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao phải thay các ký tự đặc biệt trong tên khách khi đưa vào HTML?</summary>

Để chúng hiện ra như chữ, không bị hiểu là mã HTML hay script.

</details>

<details>
<summary><b>Câu 13:</b> Gửi email qua Gmail dùng mật khẩu nào?</summary>

Mật khẩu ứng dụng (App Password). Tạo trong phần bảo mật của tài khoản Google, sau khi bật xác minh hai bước. Mật khẩu đăng nhập thường sẽ bị từ chối.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao không gửi email bên trong transaction lưu đơn hàng?</summary>

Lỗi gửi email sẽ làm hoàn lại đơn hàng, và kết nối database bị giữ trong lúc chờ.

</details>

### Gọi API ngoài

<details>
<summary><b>Câu 15:</b> Viết mới thì nên dùng công cụ nào để gọi API?</summary>

`RestClient`. `RestTemplate` còn gặp nhiều trong dự án cũ. `WebClient` hợp với ứng dụng viết theo kiểu reactive.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao gom mọi lời gọi tới một dịch vụ vào một class?</summary>

Dễ thay đổi, dễ giả khi kiểm thử, địa chỉ và cách xử lý lỗi nằm một chỗ.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao dùng <code>uri("/x/{a}", value)</code> thay vì cộng chuỗi?</summary>

Giá trị được mã hóa đúng, không hỏng khi có dấu cách hay ký tự đặc biệt.

</details>

<details>
<summary><b>Câu 18:</b> Không đặt timeout thì chuyện gì có thể xảy ra?</summary>

Bên kia chậm làm các luồng bị giữ chờ, cạn luồng và cả ứng dụng đứng lại.

</details>

<details>
<summary><b>Câu 19:</b> Hai loại timeout cần đặt là gì?</summary>

Thời gian chờ kết nối và thời gian chờ đọc dữ liệu. Ví dụ 2 giây để nối và 5 giây để đọc. Con số phải ngắn hơn thời gian khách chịu ngồi chờ.

</details>

<details>
<summary><b>Câu 20:</b> <code>HttpClientErrorException</code> ứng với mã nào?</summary>

4xx, lỗi do phía mình gửi sai. Còn 5xx là `HttpServerErrorException`: lỗi bên kia, thường có thể thử lại sau.

</details>

<details>
<summary><b>Câu 21:</b> <code>ResourceAccessException</code> xảy ra khi nào?</summary>

Không kết nối được hoặc quá thời gian chờ. Lỗi này nguy hiểm vì không biết bên kia đã làm xong hay chưa, nhất là với thanh toán.

</details>

<details>
<summary><b>Câu 22:</b> Có nên thử lại khi nhận mã 400?</summary>

Không, gửi lại y như cũ thì vẫn sai. Nên thử lại với lỗi mạng, 503 và 429. Riêng 429 thì phải chờ đúng thời gian ghi trong header `Retry-After` nếu có.

</details>

<details>
<summary><b>Câu 23:</b> Fallback là gì?</summary>

Cách làm thay thế khi cách chính hỏng, như dùng tỷ giá gần nhất.

</details>

<details>
<summary><b>Câu 24:</b> Circuit breaker hoạt động thế nào?</summary>

Hỏng nhiều lần thì ngắt, trả lỗi ngay một thời gian rồi mới thử lại.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao chờ lâu dần giữa các lần thử lại?</summary>

Để bên kia có thời gian hồi phục, không bị dồn thêm. Ví dụ 1 giây, 2 giây, 4 giây, cộng thêm một chút ngẫu nhiên để các client không cùng gọi lại một lúc.

</details>

### Webhook và thanh toán

<details>
<summary><b>Câu 26:</b> Webhook là gì?</summary>

Bên kia gọi ngược vào một địa chỉ của mình để báo có sự kiện.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao phải kiểm tra chữ ký của webhook?</summary>

Địa chỉ đó ai cũng gọi được, chữ ký chứng minh đúng là bên kia gửi.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao webhook phải chịu được gửi trùng?</summary>

Bên gửi sẽ gửi lại khi không nhận được 200, cùng một sự kiện có thể tới nhiều lần.

</details>

<details>
<summary><b>Câu 29:</b> Timeout khi gọi thanh toán có nghĩa là chưa trừ tiền?</summary>

Không chắc. Có thể họ đã làm xong nhưng câu trả lời không về tới.

</details>

<details>
<summary><b>Câu 30:</b> Idempotency key dùng để làm gì?</summary>

Mã duy nhất cho mỗi giao dịch, giúp bên kia nhận ra yêu cầu lặp và không làm hai lần.

</details>

---

| [« Bài 8: Cache, chạy nền và hẹn giờ](./08-caching-async-and-scheduling.md) | [Về đầu trang](#bài-9-nói-chuyện-với-thế-giới-bên-ngoài-files-email-and-external-apis) | [Bài 10: Theo dõi và triển khai »](./10-monitoring-and-deployment.md) |
| :--- | :---: | ---: |
