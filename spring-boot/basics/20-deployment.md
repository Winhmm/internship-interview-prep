# Bài 20: Đưa lên máy chủ (Deployment)

> **Spring Boot · Căn bản · Bài 20/20**
>
> Cửa hàng chạy tốt, nhưng chỉ trên máy bạn, và chỉ khi IntelliJ đang mở. Bài cuối gói tất cả lại: một file `jar` chạy ở đâu cũng được, một `Dockerfile` để máy nào cũng giống máy nào, và một file Compose dựng cả ứng dụng lẫn MySQL bằng **một lệnh**. Rồi học cách trông nom nó: biết nó còn sống không, tắt mà không làm rơi khách, sao lưu, và những việc phải làm trước khi mở cửa thật.

**Sau bài này bạn sẽ nắm được:**

- [x] Đóng gói thành `jar`, biết bên trong có gì
- [x] Tách cấu hình của máy chủ ra khỏi code
- [x] Viết Dockerfile nhiều tầng và file Compose hoàn chỉnh
- [x] Theo dõi bằng Actuator mà không để lộ thông tin
- [x] Tắt êm, sao lưu, khôi phục
- [x] Có danh sách kiểm tra trước ngày mở cửa

**Bản đồ bài học:**

```mermaid
mindmap
  root((Lên máy chủ))
    Đóng gói
      jar tự chạy
      Image nhiều tầng
    Cấu hình
      Biến môi trường
      Profile prod
      Không có mật khẩu trong Git
    Một lệnh
      Compose
      Chờ MySQL sẵn sàng
      Dữ liệu để trong volume
    Trông nom
      Health
      Log JSON
      Tắt êm
      Sao lưu
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Làm tới mục 5 rồi **tắt hẳn IntelliJ và MySQL trên máy**. Cửa hàng vẫn chạy. Lúc đó mới thật sự hiểu "đóng gói" nghĩa là gì.
> 2. Xóa container rồi dựng lại, xem dữ liệu còn không. Sau đó xóa cả volume, xem lại lần nữa.
> 3. Khi dạy, đưa thư mục project cho một bạn chưa cài Java, chưa cài MySQL, chỉ có Docker, và xem bạn ấy dựng cửa hàng trong ba phút.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 5: profile và biến môi trường](./05-auto-configuration.md), [Docker: image và Dockerfile](../../devops/docker/03-images-and-dockerfile.md), [Docker Compose](../../devops/docker/06-docker-compose.md).
>
> **Về kết quả trong bài:** mọi lệnh và mọi kết quả đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, MySQL 8. Các lệnh Docker được chạy thật. Riêng bước Maven (`./mvnw package`) không chạy được trên máy soạn bài vì mạng bị chặn, nên file `jar` ở đó được ráp bằng công cụ khác với cùng cấu trúc. Mục 7 và 8 (máy chủ thuê, GitHub Actions) là hướng dẫn, chưa chạy thử tại đây.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, project đang ở đâu](#trước-khi-bắt-đầu)**

1. [File jar tự chạy](#1-file-jar-tự-chạy)
2. [Cấu hình của máy chủ](#2-cấu-hình-của-máy-chủ)
3. [Actuator: bóng đèn trước cửa](#3-actuator-bóng-đèn-trước-cửa)
4. [Dockerfile](#4-dockerfile)
5. [Một lệnh dựng cả cửa hàng](#5-một-lệnh-dựng-cả-cửa-hàng)
6. [Trông nom](#6-trông-nom)
7. [Lên một máy chủ thật](#7-lên-một-máy-chủ-thật)
8. [Để GitHub chạy test thay bạn](#8-để-github-chạy-test-thay-bạn)
9. [Trước ngày mở cửa](#9-trước-ngày-mở-cửa)
10. [Bạn vừa xây được gì?](#10-bạn-vừa-xây-được-gì)
11. [Đoán kết quả](#11-đoán-kết-quả)
12. [Bài tập thực hành](#12-bài-tập-thực-hành)
13. [Lỗi thường gặp](#13-lỗi-thường-gặp)
14. [Tóm tắt nhanh](#14-tóm-tắt-nhanh)
15. [Câu hỏi ôn tập](#15-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An nấu ở nhà rất ngon. Mở quán thật thì bếp lạ: lò khác, gia vị khác, nước cũng khác. Món ăn không còn như cũ. An gọi về nhà: "Ở nhà vẫn ngon mà!"

Lần sau An chở theo cả **căn bếp**: một thùng container có đúng cái lò đó, đúng lọ gia vị đó, dây điện đấu sẵn. Tới nơi chỉ việc cắm điện. Bếp ở đâu cũng là bếp nhà An.

Trên thùng có dán một tờ giấy: *mã khóa két để ngoài, người nhận tự đặt*. An không bao giờ ghi mã khóa lên thùng, vì thùng đi qua tay nhiều người. Và trước cửa quán có một **bóng đèn xanh**: còn sáng là bếp đang chạy, tắt là phải có người tới xem.

![Căn bếp nằm gọn trong thùng container được cẩu tới mặt phố, trước cửa có đèn báo xanh, mã khóa két dán riêng bên ngoài](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-20-story.png)

Thùng bếp là **Docker image**. Mã khóa để ngoài là **biến môi trường**. Bóng đèn là **health check**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Fat jar** | File `.jar` chứa code của bạn cùng mọi thư viện và Tomcat | Hộp cơm có đủ món |
| **Image** | Bản đóng gói gồm hệ điều hành thu nhỏ, Java và ứng dụng | Thùng bếp đúc sẵn |
| **Container** | Một image đang chạy | Thùng bếp đã cắm điện |
| **Volume** | Nơi giữ dữ liệu bên ngoài container | Kho để ngoài thùng, thay thùng không mất kho |
| **Health check** | Địa chỉ trả lời "tôi còn khỏe không" | Bóng đèn trước cửa |
| **Graceful shutdown** (tắt êm) | Làm nốt việc đang dở rồi mới tắt | Phục vụ xong khách đang ngồi rồi mới đóng cửa |
| **Reverse proxy** | Máy chủ đứng trước nhận khách, lo HTTPS rồi chuyển vào trong | Người gác cửa ngoài mặt phố |

### Project đang ở đâu?

| | |
| :--- | :--- |
| **Trước bài này** | Chạy bằng IntelliJ trên máy bạn |
| **Sau bài này** | Một lệnh `docker compose up` là có cả cửa hàng, ở bất kỳ máy nào |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4, 5 | Dựng cả cửa hàng bằng một lệnh |
| **Lần hai** | 6, 7, 8 | Trông nom, sao lưu, đưa lên máy thuê |
| **Khi ôn phỏng vấn** | 4, 6, 10 | Trả lời câu hỏi về Docker, health, tắt êm |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Học xong, hãy tự làm [bài tập thực hành](#12-bài-tập-thực-hành).

---

## 1. File `jar` tự chạy

### 1.1. Đóng gói

```bash
./mvnw package
```

Lệnh này biên dịch, **chạy hết test ở bài 19**, rồi tạo `target/shop-0.0.1-SNAPSHOT.jar`. Test đỏ thì không có file nào.

### 1.2. Bên trong có gì?

File `jar` thật ra là file nén, mở ra xem được. Rút gọn lại:

```text
shop-0.0.1-SNAPSHOT.jar
├── META-INF/MANIFEST.MF            chạy class nào
├── org/springframework/boot/loader bộ nạp của Spring Boot
└── BOOT-INF/
    ├── classes/                    code của BẠN, application.yml, static/, db/migration/
    └── lib/                        mọi thư viện: Spring, Hibernate, Tomcat, driver MySQL...
```

Một file `jar` thường không chứa được `jar` khác bên trong. Spring Boot thêm một **bộ nạp** nhỏ biết đọc `jar` lồng trong `jar`, và `MANIFEST.MF` trỏ tới bộ nạp đó. Vì vậy chỉ cần có Java là chạy được, **không cần cài Tomcat, không cần Maven**:

```bash
java -jar target/shop-0.0.1-SNAPSHOT.jar --spring.profiles.active=dev
```

Trước kia người ta cài Tomcat trên máy chủ rồi thả ứng dụng vào. Spring Boot làm ngược lại: Tomcat nằm **trong** ứng dụng.

---

## 2. Cấu hình của máy chủ

### 2.1. Nguyên tắc

**Cùng một file `jar` chạy ở mọi nơi.** Khác nhau giữa máy bạn và máy chủ chỉ là cấu hình, và cấu hình đến từ **bên ngoài** (bài 5):

| Biến môi trường | Thay cho | Vì sao |
| :--- | :--- | :--- |
| `SPRING_PROFILES_ACTIVE=prod` | `--spring.profiles.active` | Bật cấu hình máy chủ |
| `SPRING_DATASOURCE_URL` | `spring.datasource.url` | MySQL nằm ở máy khác |
| `DB_PASSWORD` | `${DB_PASSWORD:shop123}` | Mật khẩu thật, không có trong Git |
| `JWT_SECRET` | `${JWT_SECRET:}` | Khóa ký thật |

### 2.2. `application-prod.yml`

**Sửa file** `src/main/resources/application-prod.yml`, nội dung đầy đủ:

```yaml
logging:
  level:
    root: warn                     # máy chủ: chỉ ghi chuyện đáng lo
    com.example.shop: info
  structured:
    format:
      console: ecs                 # mỗi dòng log là một JSON, để máy đọc

server:
  forward-headers-strategy: framework      # đứng sau reverse proxy: tin header về địa chỉ thật của khách

spring:
  lifecycle:
    timeout-per-shutdown-phase: 25s        # tắt êm: chờ tối đa 25 giây cho việc đang dở
```

Profile `prod` không có `SampleData`, không hiện câu SQL, và không có khóa JWT mặc định.

---

## 3. Actuator: bóng đèn trước cửa

### 3.1. Thêm vào

Trong `pom.xml`, thêm vào cuối nhóm `dependencies`:

```xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
```

Actuator thêm một loạt địa chỉ dưới `/actuator` để xem tình trạng ứng dụng. Mặc định chỉ mở `health`. Ta mở thêm `metrics`, trong `application.yml`:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,metrics   # chỉ mở đúng hai thứ này
```

### 3.2. Khóa lại

Nhớ dòng cuối của `SecurityConfig` không: `anyRequest().permitAll()`. Nó đang mở **cả** `/actuator/metrics` cho mọi người. Thêm hai luật:

Trong `SecurityConfig.java`, thay:

```java
                        .requestMatchers("/api/**").authenticated()                         // còn lại: phải đăng nhập
```

thành:

```java
                        .requestMatchers("/api/**").authenticated()                         // còn lại: phải đăng nhập
                        .requestMatchers("/actuator/health/**").permitAll()                 // bóng đèn: ai cũng nhìn được
                        .requestMatchers("/actuator/**").hasRole("ADMIN")
```

Mở nhầm Actuator là một trong những lỗ hổng phổ biến nhất của ứng dụng Spring Boot: `/actuator/env` lộ cấu hình, `/actuator/heapdump` lộ nguyên bộ nhớ, trong đó có token và mật khẩu.

```http
GET http://localhost:8080/actuator/health
```

**Trả về `200 OK`:**

```json
{"groups": ["liveness", "readiness"], "status": "UP"}
```

Khách không đăng nhập mà hỏi `/actuator/metrics` thì nhận 401. Với token của An:

```http
GET http://localhost:8080/actuator/metrics/http.server.requests?tag=uri:/api/products
Authorization: Bearer eyJraWQiOiJQalp5OENi...-b_Bj8
```

**Trả về `200 OK`:**

```json
{
  "availableTags": [
    {"tag": "exception", "values": ["none"]},
    {"tag": "method", "values": ["GET"]},
    {"tag": "error", "values": ["none"]},
    {"tag": "outcome", "values": ["SUCCESS"]},
    {"tag": "status", "values": ["200"]}
  ],
  "baseUnit": "seconds",
  "measurements": [
    {"statistic": "COUNT", "value": 20.0},
    {"statistic": "TOTAL_TIME", "value": 0.534489318},
    {"statistic": "MAX", "value": 0.085093877}
  ],
  "name": "http.server.requests"
}
```

Đọc: `COUNT` là số lần gọi, `TOTAL_TIME` là tổng số giây, chia nhau ra thời gian trung bình, `MAX` là lần chậm nhất gần đây. Mỗi địa chỉ API đều được đo sẵn mà bạn không viết dòng nào.

| Địa chỉ | Trả lời câu gì | Ai hỏi |
| :--- | :--- | :--- |
| `/actuator/health` | Mọi thứ có ổn không, kể cả database | Người trực, công cụ theo dõi |
| `/actuator/health/liveness` | Còn sống không? Không thì **khởi động lại** | Docker, Kubernetes |
| `/actuator/health/readiness` | Sẵn sàng nhận khách chưa? Chưa thì **đừng đưa khách tới** | Bộ cân bằng tải |

---

## 4. Dockerfile

### 4.1. Viết

Ở thư mục gốc của project (ngang với `pom.xml`):

**Tạo file** `Dockerfile`:

```dockerfile
# ---------- Chặng 1: đóng gói. Có JDK, có Maven, có mã nguồn ----------
FROM eclipse-temurin:21-jdk-noble AS build
WORKDIR /src
COPY .mvn .mvn
COPY mvnw pom.xml ./
RUN ./mvnw -B dependency:go-offline
COPY src src
RUN ./mvnw -B package -DskipTests && cp target/*.jar application.jar
RUN java -Djarmode=tools -jar application.jar extract --layers --destination extracted

# ---------- Chặng 2: chỉ mang theo thứ cần để chạy ----------
FROM eclipse-temurin:21-jre-noble
WORKDIR /app
RUN useradd --system shop && mkdir uploads && chown shop uploads
USER shop
COPY --from=build /src/extracted/dependencies/ ./
COPY --from=build /src/extracted/spring-boot-loader/ ./
COPY --from=build /src/extracted/snapshot-dependencies/ ./
COPY --from=build /src/extracted/application/ ./
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75"
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "application.jar"]
```

| Chỗ | Vì sao |
| :--- | :--- |
| Hai chữ `FROM` | Image cuối không có JDK, Maven hay mã nguồn. Nhẹ hơn, và ít thứ cho kẻ xấu lợi dụng |
| Chép `pom.xml` trước, `src` sau | Docker nhớ kết quả từng bước. Chỉ sửa code thì không phải tải lại thư viện |
| `extract --layers` | Tách thư viện (nặng, ít đổi) khỏi code của bạn (nhẹ, đổi hằng ngày) |
| `-DskipTests` | Test cần MySQL, trong lúc build không có. Test đã chạy ở bước CI (mục 8) |
| `USER shop` | Không chạy bằng quyền cao nhất. Lỡ bị chiếm thì kẻ xấu cũng làm được ít hơn |
| `MaxRAMPercentage=75` | Mặc định Java chỉ dùng một phần tư bộ nhớ của container |
| `ENTRYPOINT` dạng mảng | Để lệnh dừng tới thẳng Java, nhờ đó tắt êm được |

Và nói cho Docker biết cái gì **không** cần mang vào:

**Tạo file** `.dockerignore`:

```text
target
uploads
.git
.idea
.env
```

### 4.2. Tạo image

```console
$ docker build -t shop:1.0 .
$ docker images shop
IMAGE      ID             DISK USAGE   CONTENT SIZE   EXTRA
shop:1.0   e83db4e9ca5f        553MB          167MB
```

Phần lớn dung lượng là hệ điều hành thu nhỏ và Java. Con số trên máy bạn sẽ khác, tùy phiên bản của image gốc.

Dấu chấm cuối lệnh `docker build` là "lấy Dockerfile ở thư mục này". Xem từng tầng:

```console
$ docker history shop:1.0 --format "{{.Size}}  {{.CreatedBy}}"
135kB  COPY /src/extracted/application/ ./
4.1kB  COPY /src/extracted/snapshot-dependencies/ ./
4.1kB  COPY /src/extracted/spring-boot-loader/ ./
61.7MB  COPY /src/extracted/dependencies/ ./
```

Sửa một dòng code rồi build lại, chỉ tầng trên cùng, chừng vài trăm kilobyte, là mới. Ba tầng kia dùng lại. Đẩy lên máy chủ vì thế chỉ mất vài giây.

---

## 5. Một lệnh dựng cả cửa hàng

### 5.1. File Compose

**Tạo file** `compose.yaml`:

```yaml
name: shop

services:
  mysql:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: shop
      MYSQL_USER: shop_app
      MYSQL_PASSWORD: ${DB_PASSWORD}
      MYSQL_RANDOM_ROOT_PASSWORD: "yes"
    volumes:
      - db-data:/var/lib/mysql                      # dữ liệu nằm NGOÀI container
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -u$$MYSQL_USER -p$$MYSQL_PASSWORD --silent"]
      interval: 5s
      timeout: 3s
      retries: 30
    restart: unless-stopped

  app:
    build: .
    image: shop:1.0
    environment:
      SPRING_PROFILES_ACTIVE: prod
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/shop      # "mysql" là tên service ở trên
      DB_PASSWORD: ${DB_PASSWORD}
      JWT_SECRET: ${JWT_SECRET}
      TZ: Asia/Ho_Chi_Minh
    ports:
      - "8080:8080"
    volumes:
      - uploads:/app/uploads                        # ảnh sản phẩm cũng nằm ngoài
    depends_on:
      mysql:
        condition: service_healthy                  # chờ MySQL THẬT SỰ sẵn sàng
    mem_limit: 512m
    stop_grace_period: 40s                          # lâu hơn 25 giây trong application-prod.yml
    restart: unless-stopped

volumes:
  db-data:
  uploads:
```

Bốn chỗ đáng để ý:

- **`mysql:3306`**, không phải `localhost`. Mỗi container là một máy riêng, `localhost` bên trong `app` là chính nó.
- **`service_healthy`**. MySQL mất chừng mười giây để khởi động lần đầu. Không chờ thì Flyway kết nối hụt và ứng dụng chết ngay.
- MySQL **không có `ports`**, từ bên ngoài không ai chạm tới được. Chỉ `app` nói chuyện với nó.
- `${DB_PASSWORD}` lấy từ file `.env` cạnh đó.

### 5.2. Bí mật nằm trong `.env`

**Tạo file** `.env.example`:

```text
# Chép file này thành .env rồi điền giá trị thật. KHÔNG đưa .env lên Git.
DB_PASSWORD=
JWT_SECRET=
```

Tạo giá trị ngẫu nhiên bằng `openssl rand -hex 32` (Windows có sẵn trong Git Bash), dán vào file `.env`. Rồi thêm `.env` vào `.gitignore`.

### 5.3. Chạy

Tắt ứng dụng đang chạy trong IntelliJ trước, vì nó đang giữ cổng 8080. Rồi:

```console
$ docker compose up -d --build
$ docker compose ps --format "table {{.Name}}\t{{.Status}}\t{{.Ports}}"
NAME           STATUS                    PORTS
shop-app-1     Up 9 seconds              0.0.0.0:8080->8080/tcp
shop-mysql-1   Up 20 seconds (healthy)   3306/tcp, 33060/tcp
$ curl http://localhost:8080/actuator/health
{"groups":["liveness","readiness"],"status":"UP"}
```

Mở `http://localhost:8080`. Cửa hàng chạy, không cần Java, không cần MySQL trên máy. Flyway đã tự tạo bảng từ `V1` tới `V7` trong database trống:

```console
$ docker compose exec mysql sh -c 'mysql -ushop_app -p$MYSQL_PASSWORD shop -e "SELECT version, description FROM flyway_schema_history"'
+---------+--------------------+
| version | description        |
+---------+--------------------+
| 1       | create products    |
| 2       | create categories  |
| 3       | create orders      |
| 4       | add product active |
| 5       | add search indexes |
| 6       | create users       |
| 7       | add product image  |
+---------+--------------------+
```

### 5.4. Quản lý đầu tiên

Chưa có sản phẩm nào, vì `SampleData` chỉ chạy với `dev`. Đăng ký một tài khoản trên trang web như khách bình thường, rồi nâng quyền **một lần duy nhất** bằng tay:

```console
$ docker compose exec mysql sh -c 'mysql -ushop_app -p$MYSQL_PASSWORD shop -e "UPDATE users SET role = \"ADMIN\" WHERE email = \"an@shop.vn\"; SELECT id, email, role FROM users"'
+----+------------+-------+
| id | email      | role  |
+----+------------+-------+
|  1 | an@shop.vn | ADMIN |
+----+------------+-------+
```

Đăng xuất rồi đăng nhập lại để nhận token mới có quyền quản lý (bài 16, mục 8.2).

---

## 6. Trông nom

### 6.1. Log cho máy đọc

```console
$ docker compose logs app --tail 1
{
  "@timestamp": "2026-12-27T19:14:18.134029227Z",
  "log": {
    "level": "INFO",
    "logger": "com.example.shop.web.RequestLogFilter"
  },
  "process": {
    "pid": 1,
    "thread": {
      "name": "http-nio-8080-exec-4"
    }
  },
  "service": {
    "name": "shop",
    "version": "0.0.1-SNAPSHOT"
  },
  "message": "POST /api/auth/register -> 201 (396 ms)",
  "requestId": "05938858",
  "ecs": {
    "version": "8.11"
  }
}
```

(Đã xuống dòng cho dễ nhìn, log thật nằm trên một dòng.) Mỗi dòng là một JSON, có đủ thời gian, mức độ, thread, và **mã theo dõi** của bài 15. Người đọc thì khó, nhưng các công cụ gom log (Loki, Elasticsearch) tìm theo từng trường được ngay. Trên máy mình, profile `dev` vẫn in kiểu dễ đọc.

### 6.2. Tắt êm

Triển khai phiên bản mới nghĩa là tắt bản cũ. Khách đang bấm đặt hàng thì sao? Spring Boot mặc định **ngừng nhận khách mới, làm nốt việc đang dở**, rồi mới tắt. Để thấy nó kể lại, bật log mức `info` (`LOGGING_LEVEL_ROOT: info`) rồi dừng. Dưới đây chỉ in phần lời nhắn:

```console
$ docker compose stop app
Commencing graceful shutdown. Waiting for active requests to complete
Graceful shutdown complete
HikariPool-1 - Shutdown initiated...
HikariPool-1 - Shutdown completed.
```

Việc `@Async` đang gửi thư dở cũng được chờ, nhờ `await-termination` ở bài 17. Docker chỉ chờ mười giây theo mặc định, nên phải có `stop_grace_period`.

### 6.3. Dữ liệu còn không?

Xóa sạch container rồi dựng lại:

```console
$ docker compose down
$ docker compose up -d
$ docker compose exec mysql sh -c 'mysql -ushop_app -p$MYSQL_PASSWORD shop -e "SELECT id, email FROM users"'
+----+------------+
| id | email      |
+----+------------+
|  1 | an@shop.vn |
+----+------------+
```

Còn nguyên, vì dữ liệu nằm trong **volume**.

> [!WARNING]
> `docker compose down -v` có thêm chữ `-v` là xóa **cả volume**. Trên máy chủ thật, đó là lệnh xóa sạch cửa hàng.

### 6.4. Sao lưu

```console
$ docker compose exec -T mysql sh -c 'mysqldump --no-tablespaces --single-transaction -ushop_app -p$MYSQL_PASSWORD shop' > backup.sql
$ grep -c "CREATE TABLE" backup.sql
6
```

Đủ sáu bảng, tính cả cuốn sổ của Flyway. Khôi phục thì làm ngược lại, đổi `mysqldump` thành `mysql` và `>` thành `<`. Đặt lịch chạy mỗi đêm, chép bản sao sang **một máy khác**, và quan trọng nhất: **thử khôi phục ít nhất một lần.** Bản sao lưu chưa từng khôi phục thử thì coi như chưa có.

---

## 7. Lên một máy chủ thật

Máy chủ thuê (VPS) loại nhỏ, 2 GB bộ nhớ, chạy Ubuntu là đủ cho cửa hàng này. Các bước:

```bash
# 1. Từ máy mình, vào máy chủ
ssh ubuntu@dia-chi-ip

# 2. Trên máy chủ: cài Docker (theo trang docs.docker.com), rồi lấy code về
git clone https://github.com/ten-ban/shop.git && cd shop

# 3. Tạo file .env với bí mật THẬT, khác hẳn trên máy mình
cp .env.example .env && nano .env

# 4. Dựng
docker compose up -d --build
```

**HTTPS** là bắt buộc: không có nó, mật khẩu và token đi trên đường ở dạng đọc được. Cách nhẹ nhàng nhất là đặt **Caddy** đứng trước, nó tự xin và tự gia hạn chứng chỉ. Trỏ tên miền về máy chủ, rồi thêm vào `compose.yaml`:

```yaml
  caddy:
    image: caddy:2
    command: caddy reverse-proxy --from shop.ten-mien-cua-ban.vn --to app:8080
    ports: ["80:80", "443:443"]
    volumes: ["caddy-data:/data"]
    restart: unless-stopped
```

(Thêm `caddy-data:` vào mục `volumes` ở cuối file.) Khi đã có Caddy thì bỏ phần `ports` của `app`, để không ai đi vòng qua cửa sau. Dòng `forward-headers-strategy: framework` ở mục 2.2 giúp ứng dụng biết khách thật đang dùng `https`.

Lần cập nhật sau: `git pull` rồi `docker compose up -d --build`. Flyway tự chạy những migration mới.

> Làm từng bước kỹ hơn, có quay lui khi hỏng: [Docker: triển khai và CI/CD](../../devops/docker/09-deployment-and-ci-cd.md).

---

## 8. Để GitHub chạy test thay bạn

Mỗi lần đẩy code lên, cho máy của GitHub chạy hết bài 19. Tạo file `.github/workflows/test.yml`:

```yaml
name: test
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      mysql:                                        # MySQL thật cho các test
        image: mysql:8.4
        env:
          MYSQL_DATABASE: shop_test
          MYSQL_USER: shop_app
          MYSQL_PASSWORD: shop123
          MYSQL_RANDOM_ROOT_PASSWORD: "yes"
        ports: ["3306:3306"]
        options: >-
          --health-cmd "mysqladmin ping -h 127.0.0.1 -ushop_app -pshop123"
          --health-interval 5s --health-retries 30
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 21, cache: maven }
      - run: ./mvnw -B verify
```

Ai mở pull request mà làm hỏng luật "không bán quá năm cái màn hình" thì thấy dấu đỏ ngay trên GitHub, trước khi code kịp vào nhánh chính.

---

## 9. Trước ngày mở cửa

**Bảo mật**

- [ ] `.env` không nằm trong Git (`git log --all -- .env` phải trống)
- [ ] Có HTTPS, cổng 8080 và 3306 không mở ra ngoài
- [ ] Actuator chỉ mở `health`
- [ ] Mật khẩu quản lý dài và không dùng lại ở nơi khác

**Dữ liệu**

- [ ] Sao lưu chạy mỗi đêm, bản sao ở máy khác
- [ ] Đã **thử khôi phục** ít nhất một lần
- [ ] Mọi thay đổi bảng đều qua Flyway

**Vận hành**

- [ ] Có công cụ gọi `/actuator/health` mỗi phút và báo cho bạn khi không trả lời
- [ ] Biết cách xem log, tìm theo mã theo dõi
- [ ] Biết cách quay về phiên bản trước
- [ ] Việc hẹn giờ chạy đúng giờ Việt Nam

### Lưu lần cuối

```text
shop/
├── src/
├── .dockerignore      # mới
├── .env               # mới, KHÔNG vào Git
├── .env.example       # mới
├── .gitignore         # sửa, thêm .env
├── Dockerfile         # mới
├── compose.yaml       # mới
├── mvnw
├── mvnw.cmd
└── pom.xml            # sửa, thêm Actuator
```

```bash
git add .
git commit -m "Bài 20: đóng gói và triển khai"
git tag v1.0
```

---

## 10. Bạn vừa xây được gì?

### 10.1. Nhìn lại cả con đường

![Toàn cảnh project shop: từ trình duyệt qua filter, controller, service, repository tới MySQL, mỗi chặng ghi bài đã học](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-20-recap.png)

Lần theo **một cú bấm Đặt hàng**, và mỗi chặng là một bài học:

| Chặng | Điều xảy ra | Bài |
| :---: | :--- | :---: |
| 1 | Trình duyệt gửi `POST /api/orders` kèm token | 6, 18 |
| 2 | Tomcat nhận, `RequestLogFilter` phát mã theo dõi | 15 |
| 3 | Chuỗi filter bảo mật soi chữ ký và quyền | 16 |
| 4 | `DispatcherServlet` tìm đúng controller, Jackson đổi JSON thành `record` | 7 |
| 5 | `@Valid` soát từng ô | 12 |
| 6 | Người đóng thế mở transaction | 13, 15 |
| 7 | `OrderService`, được container tạo sẵn và tiêm đủ phụ thuộc, bắt đầu làm việc | 3, 4, 8 |
| 8 | Repository khóa sản phẩm theo thứ tự, qua HikariCP tới MySQL | 9, 10, 13 |
| 9 | Hibernate ghi đơn, trừ kho, commit | 10, 11, 13 |
| 10 | Sự kiện sau commit, thread nền gửi thư | 17 |
| 11 | DTO thành JSON, hoặc exception thành Problem Details | 8, 12 |

Hai mươi bài trước, `@SpringBootApplication` là một dòng thần bí. Giờ bạn có thể kể nó làm gì, từng bước một.

### 10.2. Năm ý cốt lõi của Spring

Quên hết chi tiết cũng được, chỉ cần giữ năm ý này:

1. **Container giữ các object và nối chúng lại.** Bạn khai báo cần gì, không tự đi tìm.
2. **Nhãn chỉ là lời ghi chú.** Luôn có ai đó đọc nó, và biết ai đọc là hiểu vì sao nó chạy hay không chạy.
3. **Proxy đứng giữa** để thêm transaction, bảo mật, cache. Không đi qua proxy thì không có gì cả.
4. **Spring Boot đoán giúp cấu hình**, và lùi lại khi bạn tự khai báo.
5. **Bên dưới vẫn là Java, HTTP và SQL.** Spring không thay thế chúng, nên học chúng không bao giờ phí.

### 10.3. Đi tiếp

| Muốn | Đọc |
| :--- | :--- |
| Hiểu container tới tận đáy | [Spring Core, 11 bài](../core/01-constructor-injection.md) |
| Thạo JPA, tối ưu truy vấn | [Dữ liệu, 13 bài](../data/01-entity-manager-and-persistence-context.md) |
| Trang web dựng ở máy chủ, WebSocket | [Web, 5 bài](../web/01-spring-mvc-and-thymeleaf.md) |
| Refresh token, đăng nhập Google | [Bảo mật, 4 bài](../security/01-security-internals.md) |
| Hàng đợi, microservices, giám sát | [Nâng cao, 10 bài](../advanced/01-rabbitmq.md) |
| Chịu tải lớn | [Thiết kế hệ thống](../../system-design/01-race-condition.md) |

Và cách học tốt nhất vẫn là **thêm tính năng** cho cửa hàng này: đánh giá sản phẩm, mã giảm giá, thanh toán, xuất hóa đơn, thống kê. Mỗi tính năng sẽ hỏi bạn một câu mà cuốn sách nào cũng phải trả lời khác đi một chút.

---

## 11. Đoán kết quả

### 11.1. `localhost` trong container

Trong `compose.yaml`, một bạn viết `SPRING_DATASOURCE_URL: jdbc:mysql://localhost:3306/shop`. Trên máy bạn ấy có cài MySQL ở cổng 3306. Ứng dụng trong container kết nối được không?

<details>
<summary><b>Xem đáp án</b></summary>

**Không**, `Connection refused`. Bên trong container `app`, `localhost` là **chính container đó**, và trong đó không có MySQL nào. Phải dùng tên service: `mysql`.

</details>

### 11.2. Đổi mật khẩu trong `.env`

Cửa hàng đã chạy một tháng. Bạn sửa `DB_PASSWORD` trong `.env` rồi `docker compose up -d`. Chuyện gì xảy ra?

<details>
<summary><b>Xem đáp án</b></summary>

Ứng dụng **không kết nối được** nữa: `Access denied for user 'shop_app'`. Các biến `MYSQL_...` chỉ có tác dụng **lần đầu**, khi volume còn trống. Database cũ vẫn giữ mật khẩu cũ, trong khi `app` đã dùng mật khẩu mới. Muốn đổi thì phải chạy `ALTER USER` trong MySQL trước, rồi mới sửa `.env`.

</details>

### 11.3. Hai bản ứng dụng cùng lúc

Bạn chạy hai container `app`. Bình đăng nhập ở bản 1, request sau rơi vào bản 2. Bình có phải đăng nhập lại không? Danh mục trong cache có giống nhau không? Đơn bỏ quên bị hủy mấy lần?

<details>
<summary><b>Xem đáp án</b></summary>

- **Không phải đăng nhập lại.** Bản 2 có cùng `JWT_SECRET` nên tự kiểm tra được token. Đó là lợi ích của việc không giữ phiên.
- **Cache có thể khác nhau** tới 10 phút, vì mỗi bản giữ một cái riêng trong bộ nhớ.
- Cả hai cùng đi kiểm tra, nhưng mỗi đơn chỉ bị hủy **một lần**: `changeStatus` khóa đơn rồi mới xét trạng thái.

Bài tập 12.3 cho bạn chạy thử thật.

</details>

---

## 12. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước rồi mới mở gợi ý. Cách của bạn khác lời giải mà chạy đúng thì vẫn đúng.

### 12.1. Dễ: Phiên bản nào đang chạy?

Sau khi triển khai, làm sao chắc chắn máy chủ đang chạy bản mới? Cho `GET /api/info` trả thêm `version`, lấy từ biến môi trường `APP_VERSION`, không có thì ghi `dev`.

<details>
<summary><b>Gợi ý</b></summary>

`@Value("${APP_VERSION:dev}")`, hoặc thêm một khóa vào `ShopProperties`. Trong Compose: `APP_VERSION: "1.0"`.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/info/VersionController.java`:

```java
package com.example.shop.info;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class VersionController {

    record Version(String version) {
    }

    private final Version version;

    public VersionController(@Value("${APP_VERSION:dev}") String version) {
        this.version = new Version(version);
    }

    @GetMapping("/api/info/version")                            // làm địa chỉ riêng cho gọn
    public Version version() {
        return version;
    }
}
```

Trong `SecurityConfig`, đổi `"/api/info"` thành `"/api/info/**"` để ai cũng xem được:

Trong `SecurityConfig.java`, thay:

```java
                                "/api/shipping/**", "/api/info").permitAll()
```

thành:

```java
                                "/api/shipping/**", "/api/info/**").permitAll()
```

```http
GET http://localhost:8080/api/info/version
```

**Trả về `200 OK`:**

```json
{"version": "1.0"}
```

</details>

### 12.2. Vừa: Đèn báo cho thư mục ảnh

`/actuator/health` đã kiểm tra database. Viết thêm phần kiểm tra **thư mục ảnh**: không ghi được vào đó thì báo `DOWN`.

<details>
<summary><b>Gợi ý</b></summary>

Viết một bean cài đặt `HealthIndicator`, trả về `Health.up()` hoặc `Health.down()`. Tên bean `imagesHealthIndicator` thì phần này tên là `images`. Muốn xem chi tiết: `management.endpoint.health.show-details: when-authorized`.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/product/ImagesHealthIndicator.java`:

```java
package com.example.shop.product;

import java.nio.file.Files;

import org.springframework.boot.health.contributor.Health;
import org.springframework.boot.health.contributor.HealthIndicator;
import org.springframework.stereotype.Component;

@Component
public class ImagesHealthIndicator implements HealthIndicator {

    private final ImageStorage images;

    public ImagesHealthIndicator(ImageStorage images) {
        this.images = images;
    }

    @Override
    public Health health() {
        boolean ok = Files.isWritable(images.folder());
        return (ok ? Health.up() : Health.down())
                .withDetail("folder", images.folder().getFileName().toString()).build();
    }
}
```

```http
GET http://localhost:8080/actuator/health/images
Authorization: Bearer eyJraWQiOiJQalp5OENi...-b_Bj8
```

**Trả về `200 OK`:**

```json
{"details": {"folder": "uploads"}, "status": "UP"}
```

Khách không đăng nhập chỉ thấy `UP` hoặc `DOWN`, không thấy chi tiết.

</details>

### 12.3. Khó: Hai bản ứng dụng sau một Nginx

Chạy **hai** container `app`, đặt Nginx phía trước chia khách. Chứng minh: đăng nhập một lần, gọi `/api/orders` nhiều lần, request rơi vào cả hai bản mà không bản nào bắt đăng nhập lại.

<details>
<summary><b>Gợi ý</b></summary>

Viết file `compose.scale.yaml` chồng lên file chính. Hai container không thể cùng chiếm cổng 8080, nên phải bỏ `ports` của `app` (`ports: !reset []`). Trong Nginx, `proxy_pass http://app:8080`. Thêm header `X-Upstream $upstream_addr` để nhìn thấy bản nào trả lời.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `nginx.conf`:

```nginx
upstream shop {
    server app:8080;                    # tên "app" có hai địa chỉ, Nginx chia lần lượt
}
server {
    listen 80;
    location / {
        proxy_pass http://shop;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        add_header X-Upstream $upstream_addr always;
    }
}
```

**Tạo file** `compose.scale.yaml`:

```yaml
services:
  app:
    ports: !reset []                    # không mở cổng thẳng ra ngoài nữa
  nginx:
    image: nginx
    ports:
      - "8080:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - app
```

```console
$ docker compose -f compose.yaml -f compose.scale.yaml up -d --scale app=2
$ docker compose ps --format "table {{.Name}}\t{{.Status}}"
NAME           STATUS
shop-app-1     Up 26 seconds
shop-app-2     Up 26 seconds
shop-mysql-1   Up 31 seconds (healthy)
shop-nginx-1   Up 3 seconds
```

Đăng nhập một lần rồi gọi sáu lần, chỉ in mã trả về và bản nào trả lời:

```console
$ for i in 1 2 3 4 5 6; do curl -s -o /dev/null -w "%{http_code} %header{x-upstream}\n" -H "Authorization: Bearer $TOKEN" localhost:8080/api/orders; done
200 172.18.0.3:8080
200 172.18.0.4:8080
200 172.18.0.3:8080
200 172.18.0.4:8080
200 172.18.0.4:8080
200 172.18.0.3:8080
```

Hai địa chỉ thay phiên nhau, lần nào cũng 200. Ảnh sản phẩm cũng không lỗi, vì cả hai bản dùng **chung một volume** `uploads`. Còn cache danh mục và việc hẹn giờ thì đã bàn ở mục 11.3.

</details>

---

## 13. Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `no main manifest attribute` | Chạy nhầm file `-plain.jar`, hoặc thiếu `spring-boot-maven-plugin` | Kiểm tra `pom.xml` |
| Container khởi động lại liên tục | Thiếu biến môi trường, hoặc database chưa sẵn sàng | `docker compose logs app` |
| `Communications link failure` | Dùng `localhost` thay cho tên service | Mục 11.1 |
| `Access denied for user 'shop_app'` | Đổi mật khẩu trong `.env` sau khi volume đã có | Mục 11.2 |
| Container bị giết, mã **137** | Hết bộ nhớ | Tăng `mem_limit`, kiểm tra `MaxRAMPercentage` |
| `./mvnw: Permission denied` khi build | File `mvnw` mất quyền chạy khi commit từ Windows | `git update-index --chmod=+x mvnw` |
| `./mvnw: not found` dù file có đó | File `mvnw` bị đổi kiểu xuống dòng của Windows | Thêm `mvnw text eol=lf` vào `.gitattributes` |
| Giờ trong đơn hàng lệch 7 tiếng | Container chạy giờ quốc tế | Đặt `TZ`, và dùng bean `Clock` có múi giờ |

---

## 14. Tóm tắt nhanh

> [!NOTE]
> - **Fat jar** chứa code, thư viện và Tomcat. Chỉ cần Java là chạy.
> - Một bản đóng gói, nhiều nơi chạy. Khác nhau ở **biến môi trường**.
> - Dockerfile **nhiều chặng**, tách **tầng** thư viện khỏi tầng code, không chạy bằng quyền cao nhất.
> - Compose dựng cả ứng dụng và MySQL. Chờ bằng `service_healthy`. Dữ liệu để trong **volume**.
> - Bí mật trong `.env`, không bao giờ vào Git.
> - **Actuator**: chỉ mở thứ cần, khóa phần còn lại.
> - Tắt êm cần ba con số khớp nhau: Spring 25 giây, Docker 40 giây.
> - HTTPS bằng reverse proxy đứng trước. Sao lưu, và **thử khôi phục**.

**Trả lời phỏng vấn trong 30 giây:** *"Em đóng gói ứng dụng thành image bằng multi-stage build, dùng layered jar để tầng dependencies được cache, chạy bằng user thường và đặt MaxRAMPercentage theo container. Cấu hình theo 12-factor: cùng một image, khác nhau ở biến môi trường và profile prod. Docker Compose có healthcheck để app chờ MySQL, dữ liệu nằm trong volume. Actuator cung cấp liveness, readiness và metrics, chỉ mở health ra ngoài. Graceful shutdown cho request đang dở hoàn tất, và stop grace period của Docker phải dài hơn. Phía trước là reverse proxy lo HTTPS, còn CI chạy toàn bộ test với MySQL thật trước khi build."*

---

## 15. Câu hỏi ôn tập

### Đóng gói

<details>
<summary><b>Câu 1:</b> Fat jar là gì?</summary>

Là file jar chứa code của mình cùng mọi thư viện và Tomcat, chỉ cần Java là chạy được.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao máy chủ không cần cài Tomcat?</summary>

Vì Tomcat đã nằm sẵn bên trong ứng dụng Spring Boot.

</details>

<details>
<summary><b>Câu 3:</b> <code>./mvnw package</code> làm những việc gì?</summary>

Biên dịch, chạy test, rồi đóng gói thành jar. Test hỏng thì dừng.

</details>

<details>
<summary><b>Câu 4:</b> Code của mình nằm ở đâu trong fat jar?</summary>

Trong `BOOT-INF/classes`, còn thư viện nằm trong `BOOT-INF/lib`.

</details>

<details>
<summary><b>Câu 5:</b> Vì sao không đóng gói riêng một bản cho máy chủ?</summary>

Cùng một bản phải chạy ở mọi nơi để chắc chắn thứ đã thử là thứ được chạy, khác nhau chỉ ở cấu hình bên ngoài.

</details>

<details>
<summary><b>Câu 6:</b> Biến môi trường <code>SPRING_DATASOURCE_URL</code> ứng với khóa cấu hình nào?</summary>

`spring.datasource.url`.

</details>

<details>
<summary><b>Câu 7:</b> Profile <code>prod</code> trong project này khác <code>dev</code> ở điểm nào?</summary>

Không có dữ liệu mẫu, không hiện SQL, log dạng JSON, và bắt buộc phải có khóa JWT từ bên ngoài.

</details>

### Docker

<details>
<summary><b>Câu 8:</b> Vì sao Dockerfile có hai chữ <code>FROM</code>?</summary>

Chặng đầu dùng để biên dịch, chặng sau chỉ mang kết quả, nên image cuối nhẹ và ít rủi ro.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao chép <code>pom.xml</code> trước rồi mới chép <code>src</code>?</summary>

Để khi chỉ sửa code, bước tải thư viện được dùng lại từ bộ nhớ đệm.

</details>

<details>
<summary><b>Câu 10:</b> Tách tầng (layers) có lợi gì?</summary>

Thư viện nặng nhưng ít đổi nằm ở tầng riêng, mỗi lần sửa code chỉ phải tạo và gửi đi tầng nhỏ.

</details>

<details>
<summary><b>Câu 11:</b> Vì sao nên có <code>USER</code> trong Dockerfile?</summary>

Để ứng dụng không chạy bằng quyền cao nhất, giảm thiệt hại nếu bị tấn công.

</details>

<details>
<summary><b>Câu 12:</b> <code>MaxRAMPercentage=75</code> để làm gì?</summary>

Cho Java dùng tới 75% bộ nhớ của container thay vì một phần tư như mặc định.

</details>

<details>
<summary><b>Câu 13:</b> Vì sao <code>ENTRYPOINT</code> nên viết dạng mảng?</summary>

Để tín hiệu dừng tới thẳng tiến trình Java, nhờ đó tắt êm được.

</details>

### Compose

<details>
<summary><b>Câu 14:</b> Trong container, <code>localhost</code> là máy nào?</summary>

Là chính container đó, muốn gọi container khác phải dùng tên service.

</details>

<details>
<summary><b>Câu 15:</b> <code>depends_on</code> với <code>service_healthy</code> khác gì <code>depends_on</code> thường?</summary>

Nó chờ tới khi kiểm tra sức khỏe đạt, còn loại thường chỉ chờ container được khởi động.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao dữ liệu MySQL phải nằm trong volume?</summary>

Để xóa hay thay container thì dữ liệu vẫn còn.

</details>

<details>
<summary><b>Câu 17:</b> <code>docker compose down -v</code> nguy hiểm ở chỗ nào?</summary>

Chữ `-v` xóa luôn volume, tức là mất hết dữ liệu.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao không mở cổng 3306 của MySQL?</summary>

Chỉ ứng dụng cần nói chuyện với nó, mở ra là cho người ngoài cơ hội dò mật khẩu.

</details>

<details>
<summary><b>Câu 19:</b> File <code>.env</code> dùng để làm gì, và có đưa lên Git không?</summary>

Chứa các giá trị bí mật cho Compose. Không bao giờ đưa lên Git, chỉ đưa file mẫu `.env.example`.

</details>

<details>
<summary><b>Câu 20:</b> Đổi <code>MYSQL_PASSWORD</code> khi volume đã có dữ liệu thì sao?</summary>

Không có tác dụng với database cũ, ứng dụng sẽ bị từ chối. Phải đổi mật khẩu bên trong MySQL.

</details>

### Vận hành

<details>
<summary><b>Câu 21:</b> Actuator là gì?</summary>

Là phần thêm các địa chỉ để xem tình trạng ứng dụng như sức khỏe và số đo.

</details>

<details>
<summary><b>Câu 22:</b> Vì sao phải khóa các địa chỉ của Actuator?</summary>

Vì chúng có thể lộ cấu hình, bộ nhớ và thông tin nội bộ.

</details>

<details>
<summary><b>Câu 23:</b> Liveness và readiness khác nhau thế nào?</summary>

Liveness hỏi còn sống không để khởi động lại, readiness hỏi đã sẵn sàng nhận khách chưa để đưa khách tới.

</details>

<details>
<summary><b>Câu 24:</b> Tắt êm là gì?</summary>

Ngừng nhận khách mới, làm nốt các request đang dở rồi mới tắt.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao <code>stop_grace_period</code> phải dài hơn thời gian tắt êm của Spring?</summary>

Nếu ngắn hơn, Docker sẽ giết tiến trình khi nó chưa làm xong.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao log trên máy chủ nên là JSON?</summary>

Để công cụ gom log tìm và lọc được theo từng trường.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao phải thử khôi phục bản sao lưu?</summary>

Vì chỉ khi khôi phục được mới biết chắc bản sao đó dùng được.

</details>

<details>
<summary><b>Câu 28:</b> HTTPS thường được lo ở đâu?</summary>

Ở reverse proxy đứng trước ứng dụng, như Caddy hoặc Nginx.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao chạy hai bản ứng dụng mà khách không phải đăng nhập lại?</summary>

Vì token tự chứa thông tin và cả hai bản có cùng khóa ký để kiểm tra.

</details>

<details>
<summary><b>Câu 30:</b> Kể năm ý cốt lõi của Spring.</summary>

Container giữ và nối các object, nhãn cần có người đọc, proxy đứng giữa, cấu hình được đoán sẵn và biết lùi lại, bên dưới vẫn là Java, HTTP và SQL.

</details>

---

| [« Bài 19: Kiểm thử](./19-testing.md) | [Về đầu trang](#bài-20-đưa-lên-máy-chủ-deployment) | [Đào sâu: Spring Core »](../core/01-constructor-injection.md) |
| :--- | :---: | ---: |
