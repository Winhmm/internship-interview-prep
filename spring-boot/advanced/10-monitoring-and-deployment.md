# Bài 10: Đưa lên máy chủ và theo dõi (Monitoring and Deployment)

> **Spring Boot · Nâng cao · Bài 10/10**
>
> "Trên máy em chạy bình thường mà." Khoảng cách từ câu đó tới một ứng dụng chạy ổn định cho người thật dùng chính là bài này: đóng gói gọn, viết tài liệu API, tắt êm, và quan trọng nhất là **biết nó đang khỏe hay ốm trước khi khách gọi điện mắng**.

**Sau bài này bạn sẽ nắm được:**

- [x] Bật Actuator để hỏi thăm sức khỏe ứng dụng, mà không hở thông tin
- [x] Tự viết một phép kiểm tra sức khỏe
- [x] Đọc số đo đúng cách: vì sao trung bình hay nói dối
- [x] Sinh tài liệu API tự động cho frontend
- [x] Đóng gói thành Docker image gọn, chạy đúng trong giới hạn bộ nhớ
- [x] Có danh sách kiểm tra trước ngày lên mạng

**Bản đồ bài học:**

```mermaid
mindmap
  root((Lên máy chủ))
    Theo dõi
      Health
      Metrics
      Log
    Tài liệu API
      OpenAPI
      Swagger UI
    Đóng gói
      Jar
      Docker nhiều tầng
      Bộ nhớ
    Vận hành
      Tắt êm
      Cập nhật
      Quay lại bản cũ
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Làm từng mục trên project của chính bạn. Bài này đọc suông rất nhanh quên.
> 2. Khi dạy, hỏi: "3 giờ sáng ứng dụng chết, em biết bằng cách nào?" Câu trả lời thường là "khách gọi". Bài này để đổi câu trả lời đó.
> 3. Tắt thử MySQL đi rồi xem trang health nói gì.

> [!NOTE]
> **Kiến thức cần có trước:** cấu hình theo môi trường ([bài 5 phần căn bản](../basics/05-auto-configuration.md)), Docker cơ bản ([phần Docker](../../devops/docker/01-overview.md)).
>
> **Về kết quả trong bài:** Actuator, phép kiểm tra tự viết, bộ đếm và tắt êm đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Riêng springdoc (mục 5), Prometheus và lệnh đóng gói (mục 6) viết theo tài liệu chính thức, chưa chạy lại.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Ba thứ cần nhìn](#1-ba-thứ-cần-nhìn)
2. [Actuator: bảng đồng hồ](#2-actuator-bảng-đồng-hồ)
3. [Tự viết phép kiểm tra](#3-tự-viết-phép-kiểm-tra)
4. [Số đo: đừng tin trung bình](#4-số-đo-đừng-tin-trung-bình)
5. [Tài liệu API tự sinh](#5-tài-liệu-api-tự-sinh)
6. [Đóng gói](#6-đóng-gói)
7. [Tắt êm](#7-tắt-êm)
8. [Câu hỏi thực tế](#8-câu-hỏi-thực-tế)
9. [Trước ngày lên mạng](#9-trước-ngày-lên-mạng)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An mua một chiếc xe tải cũ để giao hàng. Xe không có đồng hồ xăng, không đèn báo dầu, không đồng hồ nhiệt. Chạy êm ru suốt hai tháng.

Tới một hôm giữa đèo, xe chết máy. Hết dầu từ lâu, máy cháy. Bác thợ lắc đầu: "xe có bệnh cả tuần rồi, mà chú **không có gì để nhìn**".

Chiếc xe thứ hai có đủ đồng hồ. Đèn dầu vừa nháy vàng, An tấp vào tiệm, mười phút là xong. Xe còn có cả **sổ hướng dẫn** trong hộc, ai lái cũng biết nút nào làm gì. Và khi tắt máy, nó chạy quạt thêm nửa phút cho nguội chứ không tắt phụt.

![Xe không đồng hồ chết máy giữa đèo, xe có đồng hồ thì đèn vàng báo trước](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/14-story.png)

Đồng hồ là **Actuator**, sổ hướng dẫn là **tài liệu API**, chạy quạt cho nguội là **tắt êm**.

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Actuator** | Phần của Spring Boot cho xem tình trạng bên trong | Bảng đồng hồ trên xe |
| **Health check** | Câu hỏi "có khỏe không?", trả lời `UP` hoặc `DOWN` | Đèn báo dầu |
| **Metrics** | Các con số đo theo thời gian | Đồng hồ tốc độ, nhiệt độ |
| **OpenAPI** | Chuẩn mô tả một API: có địa chỉ nào, nhận gì, trả gì | Sổ hướng dẫn |
| **Graceful shutdown (tắt êm)** | Làm nốt việc đang dở rồi mới tắt | Chạy quạt cho nguội máy |
| **Rollback** | Quay về phiên bản trước | Lắp lại bộ phận cũ |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 5, 6 | Có health check, tài liệu API và Docker image |
| **Lần hai** | 3, 4, 7, 9 | Tự kiểm tra sức khỏe, đọc số đo, tắt êm, rà soát trước khi lên |
| **Khi ôn phỏng vấn** | 8 | Trả lời về liveness, readiness và cập nhật không gián đoạn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Ba thứ cần nhìn

| | Trả lời câu hỏi | Công cụ |
| :--- | :--- | :--- |
| **Health** | Có sống không? | Actuator |
| **Metrics** | Chạy nhanh hay chậm, có đang xấu dần không? | Micrometer, Prometheus, Grafana |
| **Log** | Chuyện gì đã xảy ra với **yêu cầu này**? | Logback ([bài 15 phần căn bản](../basics/15-filters-and-aop.md#4-thực-hành-filter-ghi-log-mọi-request)) |

Thứ tự dùng khi có sự cố cũng như vậy: health báo **có chuyện**, metrics chỉ ra **ở đâu và từ lúc nào**, log cho biết **vì sao**.

---

## 2. Actuator: bảng đồng hồ

### 2.1. Bật lên

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

Vào `http://localhost:8080/actuator/health`:

```json
{"groups":["liveness","readiness"],"status":"UP"}
```

(`groups` là hai nhóm câu hỏi nhỏ hơn, nói ở mục 8.) Tắt MySQL rồi vào lại: `"status":"DOWN"` với mã **503**. Spring Boot tự thấy bạn dùng database nên tự kiểm tra giúp.

### 2.2. Mở thêm, nhưng cẩn thận

Mặc định **chỉ có** `health` xem được qua web. Muốn thêm thì liệt kê:

```properties
management.endpoints.web.exposure.include=health,info,metrics,prometheus
management.endpoint.health.show-details=when-authorized
```

| Địa chỉ | Cho xem | Để hở thì sao? |
| :--- | :--- | :--- |
| `/actuator/health` | Sống hay chết | Không sao, nếu không hiện chi tiết |
| `/actuator/info` | Phiên bản, thời điểm đóng gói | Thường không sao |
| `/actuator/metrics` | Các số đo | Nên giấu |
| `/actuator/env` | Toàn bộ cấu hình | **Nguy hiểm** |
| `/actuator/heapdump` | Tải về **cả bộ nhớ** | **Cực kỳ nguy hiểm**: có mật khẩu, token của khách |

> [!CAUTION]
> **Đừng bao giờ viết `include=*` trên máy chủ thật.** Đã có nhiều vụ lộ dữ liệu lớn chỉ vì `/actuator/heapdump` mở toang trên mạng.

Hai lớp bảo vệ nên có: yêu cầu quyền admin trong Spring Security, **và** chạy Actuator ở một cổng riêng không mở ra ngoài:

```java
.requestMatchers("/actuator/health/**").permitAll()
.requestMatchers("/actuator/**").hasRole("ADMIN")
```

```properties
management.server.port=9090
```

### 2.3. Đổi cấp log khi đang chạy

Lỗi chỉ xảy ra trên máy chủ, mà log đang ở `INFO`? Không cần khởi động lại (mở thêm `loggers` trong danh sách trên):

```bash
curl -X POST localhost:9090/actuator/loggers/com.example.demo -H "Content-Type: application/json" -d '{"configuredLevel":"DEBUG"}'
```

Xem xong nhớ trả về `INFO`.

---

## 3. Tự viết phép kiểm tra

Spring Boot tự kiểm tra database, ổ đĩa, Redis. Những gì riêng của bạn thì tự viết:

```java
import org.springframework.boot.health.contributor.Health;
import org.springframework.boot.health.contributor.HealthIndicator;
import org.springframework.stereotype.Component;

@Component
public class UploadFolderHealthIndicator implements HealthIndicator {

    private final Path folder = Path.of("uploads");

    @Override
    public Health health() {
        if (!Files.isWritable(folder)) {
            return Health.down().withDetail("reason", "upload folder is not writable").build();
        }
        return Health.up().build();
    }
}
```

Xóa thư mục `uploads` rồi hỏi lại (bật `show-details=always` để thấy từng phần, chỉ nên bật trên máy mình):

```console
$ curl -s localhost:8080/actuator/health
{"components":{"db":{"details":{"database":"MySQL","validationQuery":"isValid()"},"status":"UP"},
 ...
 "uploadFolder":{"details":{"reason":"upload folder is not writable"},"status":"DOWN"}},"groups":["liveness","readiness"],"status":"DOWN"}
```

Chỉ **một** phần hỏng là cả ứng dụng báo `DOWN`. Tên trong kết quả là tên class bỏ đuôi `HealthIndicator`: `uploadFolder`. (Trước Spring Boot 4, hai class này nằm ở package `org.springframework.boot.actuate.health`.)

> [!WARNING]
> **Đừng kiểm tra dịch vụ của người khác ở đây.** Cổng thanh toán hỏng 5 phút, health của bạn thành `DOWN`, hệ thống tưởng ứng dụng chết nên **khởi động lại liên tục**. Lỗi của họ biến thành sự cố của bạn. Health chỉ nên trả lời: "**tôi** có làm việc được không?"

---

## 4. Số đo: đừng tin trung bình

### 4.1. Một ví dụ

100 yêu cầu, 95 cái mất 50 ms, 5 cái mất 4 giây. Trung bình là bao nhiêu?

```java
import java.util.stream.IntStream;

public class Percentile {

    static int percentile(int[] sorted, double p) {
        int index = (int) Math.ceil(p / 100 * sorted.length) - 1;
        return sorted[index];
    }

    public static void main(String[] args) {
        int[] times = IntStream.range(0, 100).map(i -> i < 95 ? 50 : 4000).sorted().toArray();
        System.out.println("average: " + (int) IntStream.of(times).average().orElse(0) + " ms");
        System.out.println("p50:     " + percentile(times, 50) + " ms");
        System.out.println("p95:     " + percentile(times, 95) + " ms");
        System.out.println("p99:     " + percentile(times, 99) + " ms");
    }
}
```

**Kết quả:**

```text
average: 247 ms
p50:     50 ms
p95:     50 ms
p99:     4000 ms
```

Trung bình 247 ms: **không có khách nào** thật sự gặp con số này. Đa số thấy rất nhanh, còn 5% thì khổ sở. **p99** nói thật hơn: "99% yêu cầu xong trong khoảng này". Mở một trang gọi 20 API thì gần như ai cũng dính ít nhất một cái chậm.

![Biểu đồ: 95 yêu cầu nhanh, 5 yêu cầu rất chậm, đường trung bình nằm ở khoảng không ai gặp](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/14-percentile.png)

### 4.2. Bốn con số nên theo dõi

| Số đo | Tên trong Spring Boot | Lo khi |
| :--- | :--- | :--- |
| **Thời gian trả lời** | `http.server.requests` | p99 tăng dần |
| **Tỷ lệ lỗi** | `http.server.requests`, lọc theo `status` 5xx | Vượt 1% |
| **Bộ nhớ** | `jvm.memory.used` | Tăng mãi, không giảm sau khi dọn rác |
| **Kết nối database** | `hikaricp.connections.pending` | Lớn hơn 0 kéo dài: đang thiếu kết nối |

### 4.3. Tự đếm chuyện của mình

Số đo kỹ thuật không cho biết việc kinh doanh có ổn không. Hãy đếm thêm:

```java
@Service
public class OrderService {

    private final Counter ordersPlaced;

    public OrderService(MeterRegistry registry) {
        this.ordersPlaced = registry.counter("shop.orders.placed");
    }

    public void place(...) {
        ...
        ordersPlaced.increment();
    }
}
```

Đặt một đơn rồi hỏi con số đó:

```console
$ curl -s localhost:8080/actuator/metrics/shop.orders.placed
{"availableTags":[],"measurements":[{"statistic":"COUNT","value":1.0}],"name":"shop.orders.placed"}
```

Máy chủ vẫn xanh hết mà số đơn hàng đột nhiên về 0 lúc 8 giờ tối thì chắc chắn có chuyện, ví dụ nút "Đặt hàng" trên web bị hỏng.

### 4.4. Vẽ thành biểu đồ

Thêm `micrometer-registry-prometheus`, mở `/actuator/prometheus`. **Prometheus** cứ vài giây ghé lấy số một lần và lưu lại. **Grafana** vẽ thành biểu đồ và gửi cảnh báo.

![Ứng dụng đưa số đo ở /actuator/prometheus, Prometheus ghé lấy định kỳ, Grafana vẽ biểu đồ và cảnh báo](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/14-monitoring.png)

---

## 5. Tài liệu API tự sinh

Frontend hỏi: "API này nhận gì, trả gì?" Viết tay thì hôm nay đúng, tuần sau sai. **springdoc** đọc thẳng controller của bạn mà sinh ra:

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>3.2.0</version>
</dependency>
```

| Địa chỉ | Có gì |
| :--- | :--- |
| `/swagger-ui.html` | Trang web liệt kê mọi API, bấm **Try it out** để gọi thử |
| `/v3/api-docs` | Bản JSON, để công cụ khác sinh code gọi API |

> **Chọn đúng phiên bản:** Spring Boot 4 dùng springdoc **3.x**, Spring Boot 3 dùng **2.x**. Lệch nhau thì ứng dụng lỗi khi khởi động, hoặc trang tài liệu trả 404. Các bài cũ hướng dẫn `springfox` thì đã lỗi thời.

Không thêm nhãn nào cũng đã dùng được. Muốn rõ hơn:

```java
@Operation(summary = "Bán một số lượng sách")
@ApiResponse(responseCode = "409", description = "Không đủ hàng")
@PostMapping("/{id}/sell")
public BookResponse sell(...) { ... }
```

Các nhãn kiểm tra như `@NotBlank`, `@Max` cũng tự hiện trong tài liệu. Trên máy chủ thật nên tắt trang này nếu API không công khai: `springdoc.api-docs.enabled=false`. Đang dùng Spring Security thì nhớ mở `/swagger-ui/**` và `/v3/api-docs/**` ở môi trường phát triển.

---

## 6. Đóng gói

### 6.1. File jar

```bash
./mvnw clean package
java -jar target/demo-0.0.1-SNAPSHOT.jar --spring.profiles.active=prod
```

Đặt `<finalName>app</finalName>` trong phần `build` của `pom.xml` thì file luôn tên `app.jar`, đỡ phải sửa lệnh mỗi lần tăng phiên bản.

### 6.2. Docker image nhiều tầng

Sửa một dòng code, mà mỗi lần lại đẩy lên cả 60 MB thư viện không đổi? File jar của Spring Boot tách ra được thành từng **tầng**:

```dockerfile
FROM eclipse-temurin:21-jdk AS build
WORKDIR /src
COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN ./mvnw -B dependency:go-offline
COPY src ./src
RUN ./mvnw -B package -DskipTests && cp target/*.jar application.jar
RUN java -Djarmode=tools -jar application.jar extract --layers --destination extracted

FROM eclipse-temurin:21-jre
WORKDIR /app
RUN useradd --system app
USER app
COPY --from=build /src/extracted/dependencies/ ./
COPY --from=build /src/extracted/spring-boot-loader/ ./
COPY --from=build /src/extracted/snapshot-dependencies/ ./
COPY --from=build /src/extracted/application/ ./
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75"
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "application.jar"]
```

![Image gồm bốn tầng, chỉ tầng code của bạn thay đổi mỗi lần build](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/14-layers.png)

| Dòng | Để làm gì |
| :--- | :--- |
| Hai chữ `FROM` | Image cuối chỉ có JRE, không kéo theo JDK và mã nguồn |
| `jarmode=tools ... extract --layers` | Tách thư viện và code ra các tầng riêng |
| `USER app` | Không chạy bằng quyền cao nhất |
| `MaxRAMPercentage=75` | Java dùng tối đa 75% bộ nhớ của container |

Không muốn viết Dockerfile? `./mvnw spring-boot:build-image` tự làm ra một image tốt. Chi tiết về Docker ở [bài về image](../../devops/docker/03-images-and-dockerfile.md).

### 6.3. Bộ nhớ trong container

Container giới hạn 512 MB, mặc định Java chỉ dành **một phần tư** cho dữ liệu. Tận mắt xem:

**Kết quả:**

```text
mặc định:              128 MB
MaxRAMPercentage=75:   384 MB
```

Đừng đặt 100%: ngoài phần này, Java còn cần chỗ cho luồng, cho mã đã biên dịch. Vượt giới hạn thì container bị **giết** với mã 137, không có lấy một dòng log.

---

## 7. Tắt êm

Cập nhật phiên bản mới nghĩa là tắt bản cũ. Đang có 30 khách bấm đặt hàng thì sao?

Spring Boot mặc định **tắt êm**: nhận lệnh dừng thì ngừng nhận khách mới, làm nốt những yêu cầu đang dở, rồi mới tắt. Bạn chỉ cần chỉnh thời gian chờ tối đa:

```properties
spring.lifecycle.timeout-per-shutdown-phase=20s
```

Thử với một API mất 3 giây: gọi nó, rồi ra lệnh dừng khi nó đang chạy. Khách cũ vẫn nhận `order saved`, khách mới thì không kết nối được nữa. Log ghi:

```text
08:47:52.867  INFO ... GracefulShutdown : Commencing graceful shutdown. Waiting for active requests to complete
08:47:55.177  INFO ... GracefulShutdown : Graceful shutdown complete
```

> [!WARNING]
> **`docker stop` chỉ chờ 10 giây** rồi giết thẳng tay. Đặt 20 giây cho Spring thì cũng phải tăng `stop_grace_period: 30s` trong Compose. Và `ENTRYPOINT` phải viết kiểu mảng `["java", ...]`. Viết kiểu chuỗi thì lệnh dừng không tới được Java.

Việc `@Async` đang dở cũng cần được chờ: `spring.task.execution.shutdown.await-termination=true`.

---

## 8. Câu hỏi thực tế

*Phần nâng cao, lần đầu học có thể bỏ qua.*

**"Liveness khác readiness thế nào?"** Hai địa chỉ có sẵn, cho hai câu hỏi khác nhau:

| | `/actuator/health/liveness` | `/actuator/health/readiness` |
| :--- | :--- | :--- |
| Câu hỏi | Còn sống không? | Sẵn sàng nhận khách chưa? |
| Trả lời "không" thì | **Khởi động lại** ứng dụng | **Tạm ngừng** đưa khách tới |
| Ví dụ | Bị treo cứng | Đang khởi động, đang nạp dữ liệu |

Mất kết nối database thì **đừng** để liveness báo chết: khởi động lại ứng dụng đâu có sửa được database. Spring Boot làm đúng như vậy sẵn: tắt MySQL thì `/actuator/health` báo `DOWN`, còn `/actuator/health/liveness` vẫn `UP`.

**"Cập nhật mà khách không thấy gián đoạn thì làm sao?"** Chạy ít nhất **hai** bản. Bật bản mới, chờ readiness báo sẵn sàng, chuyển khách sang, rồi mới tắt bản cũ. Kubernetes làm sẵn việc này. Với một máy chủ nhỏ, đứt vài giây lúc nửa đêm là chấp nhận được.

**"Đổi tên cột trong database khi cập nhật?"** Trong lúc chuyển, bản cũ và bản mới **cùng chạy**, bản cũ vẫn tìm tên cột cũ. Làm ba bước qua ba lần cập nhật: thêm cột mới và ghi cả hai, chuyển sang đọc cột mới, cuối cùng mới xóa cột cũ.

**"Bản mới có lỗi thì sao?"** Quay lại image trước: `docker compose up -d` với thẻ phiên bản cũ. Vì vậy **đừng dùng thẻ `latest`** trên máy chủ, sẽ không biết bản trước là bản nào.

**"GraalVM native image là gì?"** Biên dịch ứng dụng thành file chạy thẳng, không cần Java: khởi động trong chớp mắt, tốn ít bộ nhớ, đổi lại build rất lâu và một số thư viện không tương thích. Người mới chưa cần.

---

## 9. Trước ngày lên mạng

**Cấu hình**

- [ ] Profile `prod` được bật, log đầu tiên xác nhận điều đó
- [ ] Mật khẩu, khóa JWT nằm trong biến môi trường, khác với môi trường thử
- [ ] `ddl-auto=validate` hoặc `none`, bảng do Flyway quản lý
- [ ] `show-sql` tắt, log ở `INFO`

**An toàn**

- [ ] Chạy HTTPS (thường để Nginx hoặc Caddy lo)
- [ ] Actuator chỉ mở `health`, các phần khác cần quyền
- [ ] Cổng 3306 của MySQL không mở ra ngoài
- [ ] Trang tài liệu API đã tắt nếu không công khai

**Vận hành**

- [ ] Có health check, tự khởi động lại khi chết (`restart: unless-stopped`)
- [ ] Database được sao lưu mỗi ngày, và **đã thử khôi phục** ít nhất một lần
- [ ] Có cảnh báo khi ứng dụng chết, không chờ khách gọi
- [ ] Biết cách quay lại bản trước trong 5 phút

Triển khai từng bước lên một máy chủ thật, kèm HTTPS và GitHub Actions, có sẵn ở [bài Docker số 9](../../devops/docker/09-deployment-and-ci-cd.md).

---

## 10. Đoán kết quả

### 10.1. Sao cứ khởi động lại hoài?

Ứng dụng khởi động mất 40 giây. Docker kiểm tra sức khỏe mỗi 10 giây, sai 3 lần thì coi là chết và khởi động lại.

<details>
<summary><b>Xem đáp án</b></summary>

Giây thứ 30 bị coi là chết, khởi động lại, rồi lại chưa kịp lên... **không bao giờ chạy được**. Thêm thời gian ân hạn: `start_period: 60s` trong phần `healthcheck`.

</details>

### 10.2. Mã 137

Container tự tắt, log không có lỗi gì, `docker ps -a` ghi `Exited (137)`.

<details>
<summary><b>Xem đáp án</b></summary>

Bị hệ thống giết, gần như luôn do **vượt giới hạn bộ nhớ**. Kiểm tra `docker inspect` xem `OOMKilled` có phải `true`. Tăng giới hạn, hoặc giảm `MaxRAMPercentage`, hoặc tìm chỗ nạp quá nhiều dữ liệu (`findAll()` trên bảng lớn).

</details>

### 10.3. Số nào đáng lo?

Tuần trước: trung bình 80 ms, p99 300 ms. Tuần này: trung bình 82 ms, p99 **2500 ms**.

<details>
<summary><b>Xem đáp án</b></summary>

Rất đáng lo, dù trung bình gần như không đổi. Một nhóm nhỏ yêu cầu đã chậm đi 8 lần: có thể thiếu index cho một điều kiện hiếm, cache hết hạn, hoặc dọn rác bộ nhớ lâu. Xem số đo theo từng địa chỉ để khoanh vùng.

</details>

---

## 11. Lỗi thường gặp

| # | Lỗi | Nguyên nhân / Cách đúng |
| :---: | :--- | :--- |
| 1 | `/actuator/metrics` trả 404 | Chưa liệt kê trong `management.endpoints.web.exposure.include` |
| 2 | Health check trả 401 | Spring Security đang chặn. Mở `/actuator/health/**` |
| 3 | Trên Docker báo `Connection refused` tới MySQL | Dùng tên service thay cho `localhost`, và chờ database sẵn sàng bằng `depends_on` kèm `condition: service_healthy` |
| 4 | Giờ trong log lệch 7 tiếng | Đặt biến môi trường `TZ=Asia/Ho_Chi_Minh` |
| 5 | `./mvnw: Permission denied` khi build trên Linux | `git update-index --chmod=+x mvnw` |
| 6 | Địa chỉ trả về là `http://` dù khách vào bằng `https://` | Đứng sau Nginx: thêm `server.forward-headers-strategy=native` |
| 7 | Swagger UI trả 404 | Sai dòng phiên bản springdoc so với Spring Boot |
| 8 | Lên máy chủ mới phát hiện sai cấu hình | Dùng `@Validated` ([bài 12 phần căn bản](../basics/12-validation-and-error-handling.md#63-kiểm-tra-cấu-hình)) và chạy thử profile `prod` ở máy mình |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - **Health** báo có chuyện, **metrics** chỉ ở đâu, **log** nói vì sao.
> - Actuator mặc định chỉ mở `health`. Không bao giờ dùng `include=*` trên máy chủ thật.
> - Health chỉ trả lời về **chính mình**, đừng kiểm tra dịch vụ của người khác.
> - Nhìn **p95, p99**, đừng chỉ nhìn trung bình. Đếm thêm số đo kinh doanh.
> - **springdoc** sinh tài liệu từ code: Spring Boot 4 dùng bản 3.x.
> - Docker: tách tầng, chạy bằng người dùng thường, đặt `MaxRAMPercentage`.
> - Tắt êm có sẵn, nhưng nhớ chỉnh thời gian chờ của Docker cho khớp.
> - Dùng thẻ phiên bản rõ ràng để **quay lại được**.

**Trả lời phỏng vấn trong 30 giây:** *"Em dùng Actuator để có health check và metrics, chỉ mở những endpoint cần thiết và bảo vệ phần còn lại vì heapdump hay env có thể lộ bí mật. Metrics đi qua Micrometer sang Prometheus và Grafana, em theo dõi p95, p99, tỷ lệ lỗi, bộ nhớ và số kết nối database. Khi triển khai, em đóng gói thành Docker image tách tầng, chạy bằng user không phải root, giới hạn bộ nhớ bằng MaxRAMPercentage. Em phân biệt liveness để khởi động lại và readiness để tạm ngừng nhận khách. Spring Boot có graceful shutdown nên cập nhật phiên bản không cắt ngang yêu cầu đang xử lý."*

**Học sâu hơn chủ đề này:** [Microservices](./04-microservices.md), [bài Docker số 9](../../devops/docker/09-deployment-and-ci-cd.md).

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** dùng chính project của bạn. Sau mỗi bài, cố tình làm hỏng một thứ (tắt database, giảm bộ nhớ) và quan sát.

### 13.1. Dễ: Đọc danh sách

Người mới trong nhóm đưa cấu hình này cho máy chủ thật. Tìm ít nhất năm chỗ không ổn:

```properties
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.datasource.url=jdbc:mysql://localhost:3306/shop
spring.datasource.password=admin123
management.endpoints.web.exposure.include=*
logging.level.root=debug
```

<details>
<summary><b>Gợi ý</b></summary>

Đi từng dòng, hỏi hai câu: "có lộ gì không?" và "có làm chậm hay mất dữ liệu không?".

</details>

<details>
<summary><b>Lời giải</b></summary>

1. `ddl-auto=update`: để Hibernate tự sửa bảng thật. Dùng `validate` và Flyway.
2. `show-sql=true`: log phình to, chậm.
3. `localhost`: chạy trong Docker thì không trỏ tới MySQL. Dùng tên service.
4. Mật khẩu viết thẳng, lại quá yếu. Dùng `${DB_PASSWORD}`.
5. `include=*`: mở cả `heapdump` và `env`.
6. `root=debug`: rất nhiều log, có thể lộ dữ liệu khách.

</details>

### 13.2. Vừa: Tự tính p95 theo địa chỉ

Cho danh sách các yêu cầu gồm địa chỉ và thời gian, in p95 của từng địa chỉ, chậm nhất lên đầu.

<details>
<summary><b>Gợi ý</b></summary>

`Collectors.groupingBy`, rồi với mỗi nhóm thì sắp xếp và lấy phần tử ở vị trí 95%.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
import java.util.*;
import java.util.stream.Collectors;

public class SlowEndpoints {

    record Hit(String path, int ms) {}

    static int p95(List<Hit> hits) {
        List<Integer> sorted = hits.stream().map(Hit::ms).sorted().toList();
        return sorted.get((int) Math.ceil(0.95 * sorted.size()) - 1);
    }

    public static void main(String[] args) {
        List<Hit> hits = new ArrayList<>();
        for (int i = 1; i <= 100; i++) {
            hits.add(new Hit("/api/books", 20 + i % 10));
            hits.add(new Hit("/api/orders", i > 90 ? 1500 : 40));      // 10% rất chậm
        }

        Map<String, List<Hit>> byPath = hits.stream().collect(Collectors.groupingBy(Hit::path));
        byPath.entrySet().stream()
                .sorted(Comparator.comparingInt(e -> -p95(e.getValue())))
                .forEach(e -> System.out.printf("%-12s p95 = %d ms, average = %.0f ms%n", e.getKey(), p95(e.getValue()),
                        e.getValue().stream().mapToInt(Hit::ms).average().orElse(0)));
    }
}
```

**Kết quả:**

```text
/api/orders  p95 = 1500 ms, average = 186 ms
/api/books   p95 = 29 ms, average = 25 ms
```

Trung bình 186 ms của `/api/orders` trông chưa đến nỗi, p95 thì nói thẳng: cứ 10 người có 1 người chờ 1,5 giây.

</details>

### 13.3. Khó: Viết file Compose cho bản thật

Viết `compose.yaml` chạy ứng dụng cùng MySQL, thỏa: ứng dụng chỉ khởi động khi MySQL **sẵn sàng**, có health check cho cả hai, giới hạn 512 MB cho ứng dụng, dữ liệu không mất khi xóa container, cổng MySQL không mở ra ngoài, và tắt êm được.

<details>
<summary><b>Gợi ý</b></summary>

`depends_on` với `condition: service_healthy`. Image JRE có thể không có `curl`, kiểm tra trước hoặc dùng `wget`. Nhớ `start_period`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```yaml
services:
  app:
    image: my-shop:1.4.0                       # phiên bản rõ ràng, không dùng latest
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: prod
      SPRING_DATASOURCE_URL: jdbc:mysql://db:3306/shop
      SPRING_DATASOURCE_USERNAME: shop
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD}
      JWT_SECRET: ${JWT_SECRET}
      TZ: Asia/Ho_Chi_Minh
    mem_limit: 512m
    stop_grace_period: 30s
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "curl -fs http://localhost:8080/actuator/health || exit 1"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 60s

  db:
    image: mysql:8.4
    restart: unless-stopped
    environment:                               # không có "ports": chỉ app trong cùng mạng gọi được
      MYSQL_DATABASE: shop
      MYSQL_USER: shop
      MYSQL_PASSWORD: ${DB_PASSWORD}
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
    volumes:
      - db-data:/var/lib/mysql
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -u root -p$$MYSQL_ROOT_PASSWORD"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  db-data:
```

Image `eclipse-temurin:21-jre` có thể không có sẵn `curl`. Nếu health check luôn báo lỗi, thêm bước cài `curl` vào Dockerfile (trước dòng `USER app`).

</details>

---

## 14. Câu hỏi ôn tập

### Actuator

<details>
<summary><b>Câu 1:</b> Actuator dùng để làm gì?</summary>

Cho xem tình trạng của ứng dụng đang chạy: sức khỏe, số đo, cấu hình, cấp log.

</details>

<details>
<summary><b>Câu 2:</b> Mặc định endpoint nào xem được qua web?</summary>

Chỉ `health`. Muốn thêm thì ghi rõ từng cái: `management.endpoints.web.exposure.include=health,info,metrics`.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao không nên đặt <code>exposure.include=*</code> trên máy chủ thật?</summary>

Sẽ mở cả `env` và `heapdump`, có thể lộ mật khẩu và dữ liệu khách hàng.

</details>

<details>
<summary><b>Câu 4:</b> Tự viết một phép kiểm tra sức khỏe bằng cách nào?</summary>

Tạo bean cài `HealthIndicator` và trả về `Health.up()` hoặc `Health.down()`.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao health không nên kiểm tra dịch vụ của bên thứ ba?</summary>

Họ hỏng sẽ làm ứng dụng của mình bị coi là chết và khởi động lại vô ích.

</details>

<details>
<summary><b>Câu 6:</b> Đổi cấp log khi ứng dụng đang chạy bằng cách nào?</summary>

Gửi POST tới `/actuator/loggers/<package>` với cấp mới. Ví dụ gửi `{"configuredLevel": "DEBUG"}`. Khởi động lại là trở về như cũ, và nhớ khóa endpoint này lại cho admin.

</details>

<details>
<summary><b>Câu 7:</b> Health trả <code>DOWN</code> thì mã HTTP là gì?</summary>

503 Service Unavailable. Nhờ vậy Docker, Nginx hay Kubernetes chỉ cần nhìn mã trạng thái, không phải đọc nội dung JSON.

</details>

<details>
<summary><b>Câu 8:</b> Liveness khác readiness thế nào?</summary>

Liveness: còn sống không, không thì khởi động lại. Readiness: sẵn sàng nhận khách chưa, chưa thì tạm ngừng đưa khách tới.

</details>

### Số đo

<details>
<summary><b>Câu 9:</b> p99 = 800 ms nghĩa là gì?</summary>

99% yêu cầu hoàn thành trong 800 ms trở xuống. Còn 1% chậm hơn thế. Với 100.000 yêu cầu mỗi ngày thì đó là 1.000 lần khách phải chờ lâu.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao trung bình dễ gây hiểu nhầm?</summary>

Một nhóm nhỏ rất chậm bị che khuất bởi số đông nhanh. Ví dụ 95 yêu cầu mất 50 ms và 5 yêu cầu mất 10 giây: trung bình khoảng 550 ms, không giống trải nghiệm của ai cả.

</details>

<details>
<summary><b>Câu 11:</b> Kể ba số đo kỹ thuật nên theo dõi.</summary>

Thời gian trả lời, tỷ lệ lỗi, bộ nhớ, số kết nối database (ba trong số này).

</details>

<details>
<summary><b>Câu 12:</b> Vì sao nên đo cả số đơn hàng?</summary>

Máy chủ có thể vẫn khỏe trong khi khách không đặt được hàng.

</details>

<details>
<summary><b>Câu 13:</b> Prometheus và Grafana làm gì?</summary>

Prometheus thu thập và lưu số đo, Grafana vẽ biểu đồ và gửi cảnh báo.

</details>

<details>
<summary><b>Câu 14:</b> <code>hikaricp.connections.pending</code> lớn hơn 0 kéo dài nghĩa là gì?</summary>

Có yêu cầu đang phải chờ kết nối database. Nguyên nhân thường gặp: truy vấn chậm, transaction ôm cả lời gọi API bên ngoài, hoặc quên trả kết nối.

</details>

### Tài liệu API

<details>
<summary><b>Câu 15:</b> springdoc làm gì?</summary>

Đọc controller và sinh tài liệu OpenAPI cùng trang Swagger UI.

</details>

<details>
<summary><b>Câu 16:</b> Trang Swagger UI mặc định ở địa chỉ nào?</summary>

`/swagger-ui.html`. Bản JSON cho máy đọc ở `/v3/api-docs`. Trên máy chủ thật thì nên tắt hoặc chỉ cho người trong nhóm xem.

</details>

<details>
<summary><b>Câu 17:</b> Spring Boot 4 dùng springdoc dòng nào?</summary>

Dòng 3.x. Spring Boot 3 dùng dòng 2.x. Chọn nhầm dòng thì ứng dụng thường hỏng ngay lúc khởi động với lỗi thiếu class.

</details>

<details>
<summary><b>Câu 18:</b> Lợi ích của tài liệu sinh từ code?</summary>

Luôn khớp với code, không phải cập nhật bằng tay. Tài liệu viết tay thì chỉ vài tuần là lệch. Phần mô tả ý nghĩa vẫn phải tự thêm bằng `@Operation`.

</details>

### Đóng gói

<details>
<summary><b>Câu 19:</b> Vì sao tách jar thành nhiều tầng khi tạo Docker image?</summary>

Thư viện ít đổi được giữ lại, mỗi lần chỉ phải đẩy phần code nhỏ.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao dùng hai giai đoạn <code>FROM</code>?</summary>

Image cuối chỉ chứa JRE và ứng dụng, nhẹ và an toàn hơn. Giai đoạn đầu có JDK và Maven để build, xong việc thì bỏ lại.

</details>

<details>
<summary><b>Câu 21:</b> <code>-XX:MaxRAMPercentage=75</code> để làm gì?</summary>

Cho Java dùng tối đa 75% bộ nhớ của container thay vì mặc định 25%.

</details>

<details>
<summary><b>Câu 22:</b> Container thoát với mã 137 thường do đâu?</summary>

Vượt giới hạn bộ nhớ và bị hệ thống giết. Kiểm tra bằng `docker inspect` xem `OOMKilled` có phải `true` không. Rồi tăng giới hạn, hoặc giảm `MaxRAMPercentage`.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao không chạy ứng dụng bằng quyền root trong container?</summary>

Nếu bị xâm nhập, kẻ tấn công có ít quyền hơn. Thêm một tài khoản thường trong Dockerfile và chuyển sang bằng `USER`.

</details>

### Vận hành

<details>
<summary><b>Câu 24:</b> Graceful shutdown là gì?</summary>

Ngừng nhận yêu cầu mới, làm nốt việc đang dở rồi mới tắt. Từ Spring Boot 3.4 đã bật sẵn, chỉ cần chỉnh thời gian chờ tối đa bằng `spring.lifecycle.timeout-per-shutdown-phase`.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao <code>ENTRYPOINT</code> nên viết kiểu mảng?</summary>

Để tín hiệu dừng tới thẳng Java, nếu không sẽ không tắt êm được.

</details>

<details>
<summary><b>Câu 26:</b> <code>start_period</code> trong health check để làm gì?</summary>

Cho ứng dụng thời gian khởi động trước khi tính là lỗi. Ứng dụng Spring Boot thường cần 5 tới 30 giây. Không khai báo thì nó có thể bị coi là hỏng khi còn đang khởi động.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao không dùng thẻ <code>latest</code> trên máy chủ?</summary>

Không biết đang chạy bản nào và khó quay lại bản trước. Ghi số phiên bản hoặc mã commit, ví dụ `shop-api:1.4.2`. Muốn quay lại thì chỉ việc đổi số.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao phải thử khôi phục bản sao lưu?</summary>

Bản sao lưu chưa từng khôi phục được thì chưa chắc dùng được khi cần.

</details>

<details>
<summary><b>Câu 29:</b> Đổi tên cột an toàn khi cập nhật không gián đoạn thế nào?</summary>

Thêm cột mới và ghi cả hai, chuyển sang đọc cột mới, sau đó mới xóa cột cũ.

</details>

<details>
<summary><b>Câu 30:</b> <code>server.forward-headers-strategy=native</code> cần khi nào?</summary>

Khi ứng dụng đứng sau Nginx hoặc proxy, để biết đúng địa chỉ và giao thức gốc.

</details>

---

| [« Bài 9: Upload file, email và gọi API ngoài](./09-files-email-and-external-apis.md) | [Về đầu trang](#bài-10-đưa-lên-máy-chủ-và-theo-dõi-monitoring-and-deployment) | [Về lộ trình Spring Boot »](../basics/01-overview.md#7-lộ-trình-20-bài) |
| :--- | :---: | ---: |
