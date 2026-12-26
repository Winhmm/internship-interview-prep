# Bài 15: Project hoàn chỉnh từ A đến Z (Complete Project: Bookstore API)

> **Spring Boot · Căn bản · Bài 15/15**
>
> Mười bốn bài trước là từng viên gạch. Bài này xây **một ngôi nhà**: API cho nhà sách của An, có đăng nhập, phân quyền, kho hàng, đặt hàng, kiểm thử và đóng gói. Làm xong, bạn có một project thật để đưa vào CV, và quan trọng hơn, **kể được vì sao** mình làm như vậy.

**Sau bài này bạn sẽ nắm được:**

- [x] Đi từ yêu cầu bằng lời tới bảng dữ liệu và danh sách API
- [x] Ghép mọi thứ đã học vào một project có tổ chức
- [x] Viết chức năng đặt hàng đúng cả khi nhiều người mua cùng lúc
- [x] Kiểm thử những luật quan trọng nhất
- [x] Trình bày project này trong buổi phỏng vấn

**Bản đồ bài học:**

```mermaid
mindmap
  root((Bookstore API))
    Thiết kế
      Yêu cầu
      Bảng dữ liệu
      Danh sách API
    Xây dựng
      Tài khoản
      Sách
      Đơn hàng
    Bảo đảm
      Kiểm tra dữ liệu
      Transaction và khóa
      Kiểm thử
    Đưa ra ngoài
      Docker Compose
      Kể khi phỏng vấn
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. **Gõ lại, đừng chép.** Làm xong mỗi mục thì chạy thử ngay mục đó, đừng để dồn đến cuối.
> 2. Khi dạy, chia lớp thành nhóm ba người: một người lo tài khoản, một người lo sách, một người lo đơn hàng, rồi ghép lại.
> 3. Làm xong một lần có nhìn bài, hãy làm lại với đề khác: quản lý thư viện, đặt sân bóng, bán vé xem phim. Khung sườn y hệt.

> [!NOTE]
> **Kiến thức cần có trước:** các bài từ 4 tới 10. Quên phần nào thì bấm vào liên kết ở mục đó.
>
> **Về kết quả trong bài:** toàn bộ code ở mục 3 tới 9 đã **chạy trọn vẹn** bằng **Spring Boot 4.2.1**, Hibernate 7.4, Flyway, Spring Security 7 và **MySQL 8**, mọi test đều xanh. Mục 2 (`pom.xml`) và mục 10 (Docker) viết theo tài liệu, chưa chạy thử.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Thiết kế trước khi code](#1-thiết-kế-trước-khi-code)
2. [Dựng khung](#2-dựng-khung)
3. [Tạo bảng bằng Flyway](#3-tạo-bảng-bằng-flyway)
4. [Phần dùng chung: báo lỗi](#4-phần-dùng-chung-báo-lỗi)
5. [Tài khoản và bảo mật](#5-tài-khoản-và-bảo-mật)
6. [Sách](#6-sách)
7. [Đơn hàng: trái tim của hệ thống](#7-đơn-hàng-trái-tim-của-hệ-thống)
8. [Chạy trọn một vòng](#8-chạy-trọn-một-vòng)
9. [Kiểm thử](#9-kiểm-thử)
10. [Đóng gói và chạy ở nơi khác](#10-đóng-gói-và-chạy-ở-nơi-khác)
11. [Kể về project khi phỏng vấn](#11-kể-về-project-khi-phỏng-vấn)
12. [Đoán kết quả](#12-đoán-kết-quả)
13. [Lỗi thường gặp](#13-lỗi-thường-gặp)
14. [Tóm tắt nhanh](#14-tóm-tắt-nhanh)
15. [Bài tập thực hành](#15-bài-tập-thực-hành)
16. [Câu hỏi ôn tập](#16-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Quán cà phê sách của An giờ bán sách qua mạng. An gọi bạn tới và nói một hơi:

*"Anh muốn khách vào xem sách, tìm theo tên. Muốn mua thì đăng ký tài khoản. Khách đặt mấy cuốn một lúc cũng được, hết hàng thì báo liền chứ đừng nhận đơn rồi xin lỗi. Khách đổi ý thì cho hủy, sách trả lại kho. Chỉ có anh mới được thêm sách, sửa giá. À, mà đơn của ai người đó xem nha, đừng để người này thấy đơn người kia."*

Bạn gật đầu, mở sổ, và **chưa vội mở IntelliJ**. Người thợ giỏi vẽ bản thiết kế trước khi trộn hồ.

![Lời của An được chuyển thành ba tờ giấy: yêu cầu, bảng dữ liệu, danh sách API, rồi mới tới code](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/15-story.png)

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **User story** | Yêu cầu viết dưới dạng "ai, muốn gì" | Một câu trong lời kể của An |
| **Migration** | File SQL đánh số, thay đổi cấu trúc bảng từng bước | Nhật ký sửa nhà |
| **Snapshot giá** | Chép lại giá lúc mua vào đơn hàng | Giá in trên hóa đơn, mai tăng giá cũng không đổi |
| **Deadlock** | Hai bên giữ đồ của nhau và chờ nhau mãi | Hai xe đối đầu trong hẻm, không ai lùi |
| **Seed** | Dữ liệu ban đầu tự thêm khi khởi động | Chìa khóa đầu tiên trao cho chủ nhà |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4, 5, 6 | Có API tài khoản và sách chạy được |
| **Lần hai** | 7, 8, 9, 10 | Hoàn thành đặt hàng, kiểm thử và đóng gói |
| **Khi ôn phỏng vấn** | 11 | Kể về project và trả lời câu hỏi xoáy |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#15-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Thiết kế trước khi code

### 1.1. Lời của An thành danh sách việc

| # | Ai | Muốn | Luật kèm theo |
| :---: | :--- | :--- | :--- |
| 1 | Khách vãng lai | Xem, tìm sách | Không cần đăng nhập, chia trang |
| 2 | Khách vãng lai | Đăng ký, đăng nhập | Tên không trùng |
| 3 | Thành viên | Đặt nhiều cuốn trong một đơn | Đủ hàng **tất cả** mới nhận, trừ kho |
| 4 | Thành viên | Xem đơn của mình | Không xem được của người khác |
| 5 | Thành viên | Hủy đơn | Trả sách về kho, không hủy hai lần |
| 6 | Chủ quán | Thêm sách, sửa giá, nhập kho | Chỉ `ADMIN` |

### 1.2. Bốn bảng

![Sơ đồ bốn bảng: users, books, orders, order_items và khóa ngoại nối giữa chúng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/15-schema.png)

Hai quyết định đáng chú ý:

- **`order_items` chép lại giá** (`price`) thay vì tra từ `books`. Mai An tăng giá, đơn cũ vẫn phải đúng số tiền khách đã trả.
- **`orders` không phải `order`**, vì `order` là từ khóa của SQL.

### 1.3. Danh sách API

| Việc | Phương thức và địa chỉ | Ai được gọi | Thành công |
| :--- | :--- | :--- | :---: |
| Đăng ký | `POST /api/auth/register` | Ai cũng được | 201 |
| Đăng nhập | `POST /api/auth/login` | Ai cũng được | 200 |
| Tìm sách | `GET /api/books?keyword=&page=0&size=10` | Ai cũng được | 200 |
| Thêm sách | `POST /api/books` | ADMIN | 201 |
| Sửa giá, số lượng | `PUT /api/books/{id}` | ADMIN | 200 |
| Đặt hàng | `POST /api/orders` | Đã đăng nhập | 201 |
| Đơn của tôi | `GET /api/orders` | Đã đăng nhập | 200 |
| Xem một đơn | `GET /api/orders/{id}` | Chủ đơn | 200 |
| Hủy đơn | `POST /api/orders/{id}/cancel` | Chủ đơn | 200 |

Đưa bảng này cho người làm frontend, hai bên cùng gật đầu, rồi mới viết code. Sửa một ô trong bảng rẻ hơn sửa code rất nhiều.

---

## 2. Dựng khung

### 2.1. Thư viện

Trên [start.spring.io](https://start.spring.io) chọn: **Spring Web, Validation, Spring Data JPA, MySQL Driver, Flyway Migration, OAuth2 Resource Server, Spring Boot Actuator, H2 Database**. Trong `pom.xml` sẽ có những dòng này (H2 đổi `scope` thành `test`):

```xml
<dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-webmvc</artifactId></dependency>
<dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-validation</artifactId></dependency>
<dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-data-jpa</artifactId></dependency>
<dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-security-oauth2-resource-server</artifactId></dependency>
<dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-flyway</artifactId></dependency>
<dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-actuator</artifactId></dependency>
<dependency><groupId>org.flywaydb</groupId><artifactId>flyway-mysql</artifactId></dependency>
<dependency><groupId>com.mysql</groupId><artifactId>mysql-connector-j</artifactId><scope>runtime</scope></dependency>
<dependency><groupId>com.h2database</groupId><artifactId>h2</artifactId><scope>test</scope></dependency>
```

Trang đó còn tự thêm các gói kiểm thử đi kèm, tên là tên starter cộng đuôi `-test`, ví dụ `spring-boot-starter-webmvc-test` và `spring-boot-starter-data-jpa-test`. Đừng xóa chúng: mục 9 cần tới `MockMvc` nằm trong đó.

### 2.2. Thư mục

```text
src/main/java/com/example/demo/
├── DemoApplication.java
├── error/       NotFoundException, ConflictException, ApiExceptionHandler
├── security/    SecurityConfig
├── user/        User, Role, UserRepository, AuthService, AuthController, AdminSeeder
├── book/        Book, BookRepository, BookService, BookController, các DTO
└── order/       Order, OrderItem, OrderRepository, OrderService, OrderController, các DTO
src/main/resources/
├── application.properties
└── db/migration/V1__create_tables.sql
```

Xếp **theo chức năng** ([bài 5](./05-layered-architecture.md#9-xếp-file-vào-thư-mục-nào)): mở thư mục `order` là thấy mọi thứ về đơn hàng.

### 2.3. Cấu hình

```properties
spring.datasource.url=${DB_URL:jdbc:mysql://localhost:3306/bookstore}
spring.datasource.username=${DB_USER:root}
spring.datasource.password=${DB_PASSWORD:secret}

spring.jpa.hibernate.ddl-auto=validate
spring.jpa.open-in-view=false

app.jwt.secret=${JWT_SECRET:chi-dung-tren-may-ca-nhan-0123456789-abcdef}
app.jwt.lifetime=1h
app.admin-password=${ADMIN_PASSWORD:admin12345}
```

Mỗi giá trị nhạy cảm có dạng `${TÊN_BIẾN:mặc định cho máy cá nhân}`. Lên máy chủ thì đặt biến môi trường. ([Bài 8](./08-configuration-and-profiles.md))

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.scheduling.annotation.EnableAsync;

@SpringBootApplication
@EnableAsync
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

## 3. Tạo bảng bằng Flyway

File `src/main/resources/db/migration/V1__create_tables.sql` (**hai** dấu gạch dưới sau số phiên bản):

```sql
CREATE TABLE users (
    id            BIGINT       NOT NULL AUTO_INCREMENT PRIMARY KEY,
    username      VARCHAR(50)  NOT NULL UNIQUE,
    password_hash VARCHAR(100) NOT NULL,
    role          VARCHAR(20)  NOT NULL
);

CREATE TABLE books (
    id     BIGINT       NOT NULL AUTO_INCREMENT PRIMARY KEY,
    title  VARCHAR(200) NOT NULL UNIQUE,
    author VARCHAR(100) NOT NULL,
    price  INT          NOT NULL CHECK (price > 0),
    stock  INT          NOT NULL CHECK (stock >= 0)
);

CREATE TABLE orders (
    id          BIGINT      NOT NULL AUTO_INCREMENT PRIMARY KEY,
    customer_id BIGINT      NOT NULL,
    status      VARCHAR(20) NOT NULL,
    created_at  DATETIME(6) NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES users (id)
);

CREATE TABLE order_items (
    id       BIGINT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    order_id BIGINT NOT NULL,
    book_id  BIGINT NOT NULL,
    quantity INT    NOT NULL CHECK (quantity > 0),
    price    INT    NOT NULL,
    FOREIGN KEY (order_id) REFERENCES orders (id),
    FOREIGN KEY (book_id) REFERENCES books (id)
);
```

`CHECK (stock >= 0)` là lớp chắn cuối: dù code có lỗi, database cũng không cho kho xuống âm.

> [!WARNING]
> File đã chạy rồi thì **không sửa lại**. Flyway nhớ mã kiểm tra của từng file, sửa là báo lỗi. Muốn thêm cột thì tạo `V2__add_category_to_books.sql`.

---

## 4. Phần dùng chung: báo lỗi

Hai exception và một nơi xử lý, đúng như [bài 7](./07-validation-and-error-handling.md):

```java
package com.example.demo.error;

public class NotFoundException extends RuntimeException {
    public NotFoundException(String message) {
        super(message);
    }
}
```

```java
package com.example.demo.error;

public class ConflictException extends RuntimeException {
    public ConflictException(String message) {
        super(message);
    }
}
```

```java
package com.example.demo.error;

import java.util.Map;
import java.util.TreeMap;
import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.http.converter.HttpMessageNotReadableException;
import org.springframework.security.authentication.BadCredentialsException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@RestControllerAdvice
public class ApiExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleInvalid(MethodArgumentNotValidException e) {
        Map<String, String> errors = new TreeMap<>();
        e.getBindingResult().getFieldErrors()
                .forEach(f -> errors.putIfAbsent(f.getField(), f.getDefaultMessage()));
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Some fields are invalid");
        problem.setProperty("errors", errors);
        return problem;
    }

    @ExceptionHandler(HttpMessageNotReadableException.class)
    public ProblemDetail handleBadJson(HttpMessageNotReadableException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Request body is missing or not valid JSON");
    }

    @ExceptionHandler(BadCredentialsException.class)
    public ProblemDetail handleBadCredentials(BadCredentialsException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.UNAUTHORIZED, e.getMessage());
    }

    @ExceptionHandler(NotFoundException.class)
    public ProblemDetail handleNotFound(NotFoundException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, e.getMessage());
    }

    @ExceptionHandler(ConflictException.class)
    public ProblemDetail handleConflict(ConflictException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, e.getMessage());
    }
}
```

| Khi nào | Mã trả về | Ai ném |
| :--- | :---: | :--- |
| Dữ liệu gửi lên thiếu hoặc sai | 400 | Spring, nhờ `@Valid` |
| JSON viết hỏng | 400 | Spring |
| Sai tên hoặc mật khẩu | 401 | `AuthService` |
| Không có sách, không có đơn, hoặc đơn của người khác | 404 | Các service |
| Trùng tên, hết hàng, đơn đã hủy rồi | 409 | `Book`, `Order` và các service |

Viết phần này **trước** khi viết nghiệp vụ thì về sau service chỉ việc `throw`, không phải nghĩ tới HTTP nữa. Chưa đăng nhập (401) và không đủ quyền (403) thì Spring Security tự trả lời, không đi qua đây.

---

## 5. Tài khoản và bảo mật

### 5.1. Người dùng

Tài khoản chỉ cần ba thứ: tên đăng nhập, mật khẩu **đã băm**, và vai trò. Đặt tên thuộc tính là `passwordHash` chứ không phải `password`, để không ai nhầm mà cất mật khẩu gốc vào đó.

```java
package com.example.demo.user;

public enum Role {
    USER, ADMIN
}
```

```java
package com.example.demo.user;

import jakarta.persistence.*;

@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 50)
    private String username;

    @Column(nullable = false, length = 100)
    private String passwordHash;

    @Enumerated(EnumType.STRING)                        // lưu chữ "ADMIN", đừng lưu số thứ tự
    @Column(nullable = false, length = 20)
    private Role role;

    protected User() {
    }

    public User(String username, String passwordHash, Role role) {
        this.username = username;
        this.passwordHash = passwordHash;
        this.role = role;
    }

    public Long getId() { return id; }
    public String getUsername() { return username; }
    public String getPasswordHash() { return passwordHash; }
    public Role getRole() { return role; }
}
```

```java
package com.example.demo.user;

import java.util.Optional;
import org.springframework.data.jpa.repository.JpaRepository;

public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByUsername(String username);
    boolean existsByUsername(String username);
}
```

### 5.2. Đăng ký và đăng nhập

```java
package com.example.demo.user;

import com.example.demo.error.ConflictException;
import java.time.Duration;
import java.time.Instant;
import java.util.List;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.security.authentication.BadCredentialsException;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.oauth2.jose.jws.MacAlgorithm;
import org.springframework.security.oauth2.jwt.*;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class AuthService {

    private final UserRepository users;
    private final PasswordEncoder encoder;
    private final JwtEncoder jwtEncoder;
    private final Duration lifetime;

    public AuthService(UserRepository users, PasswordEncoder encoder, JwtEncoder jwtEncoder,
                       @Value("${app.jwt.lifetime}") Duration lifetime) {
        this.users = users;
        this.encoder = encoder;
        this.jwtEncoder = jwtEncoder;
        this.lifetime = lifetime;
    }

    @Transactional
    public void register(String username, String password) {
        if (users.existsByUsername(username)) {
            throw new ConflictException("username is already taken");
        }
        users.save(new User(username, encoder.encode(password), Role.USER));
    }

    @Transactional(readOnly = true)
    public String login(String username, String password) {
        User user = users.findByUsername(username)
                .filter(u -> encoder.matches(password, u.getPasswordHash()))
                .orElseThrow(() -> new BadCredentialsException("wrong username or password"));
        Instant now = Instant.now();
        JwtClaimsSet claims = JwtClaimsSet.builder()
                .subject(user.getUsername())
                .issuedAt(now)
                .expiresAt(now.plus(lifetime))
                .claim("roles", List.of(user.getRole().name()))
                .build();
        JwsHeader header = JwsHeader.with(MacAlgorithm.HS256).build();
        return jwtEncoder.encode(JwtEncoderParameters.from(header, claims)).getTokenValue();
    }
}
```

```java
package com.example.demo.user;

import jakarta.validation.Valid;
import jakarta.validation.constraints.*;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/auth")
public class AuthController {

    record Credentials(@NotBlank @Size(max = 50) String username,
                       @NotBlank @Size(min = 8, max = 72) String password) {}

    record TokenResponse(String accessToken) {}

    private final AuthService auth;

    public AuthController(AuthService auth) {
        this.auth = auth;
    }

    @PostMapping("/register")
    @ResponseStatus(HttpStatus.CREATED)
    public void register(@Valid @RequestBody Credentials body) {
        auth.register(body.username(), body.password());
    }

    @PostMapping("/login")
    public TokenResponse login(@Valid @RequestBody Credentials body) {
        return new TokenResponse(auth.login(body.username(), body.password()));
    }
}
```

**Admin đầu tiên từ đâu ra?** Đăng ký chỉ tạo được `USER`. Hãy thêm một người lúc khởi động, nếu chưa có:

```java
package com.example.demo.user;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.CommandLineRunner;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Component;

@Component
public class AdminSeeder implements CommandLineRunner {

    private final UserRepository users;
    private final PasswordEncoder encoder;
    private final String password;

    public AdminSeeder(UserRepository users, PasswordEncoder encoder, @Value("${app.admin-password}") String password) {
        this.users = users;
        this.encoder = encoder;
        this.password = password;
    }

    @Override
    public void run(String... args) {
        if (!users.existsByUsername("admin")) {
            users.save(new User("admin", encoder.encode(password), Role.ADMIN));
        }
    }
}
```

So với [bài 10](./10-security-and-jwt.md#62-đăng-ký-và-đăng-nhập), `AuthService` chỉ đổi chỗ cất tài khoản: từ `Map` trong bộ nhớ sang `UserRepository`. Để ý hai điều:

- `register` hỏi `existsByUsername` rồi mới lưu, nên hai người đăng ký cùng tên đúng cùng lúc vẫn có thể cùng lọt qua bước hỏi. Khi đó ràng buộc `UNIQUE` của bảng `users` chặn người thứ hai. Câu hỏi trong code là để báo lỗi cho đẹp, còn `UNIQUE` mới là thứ bảo đảm. Người thứ hai khi đó nhận `DataIntegrityViolationException`, nên hãy thêm handler trả 409 cho nó vào `ApiExceptionHandler` như ở [bài 7, mục 8](./07-validation-and-error-handling.md#8-ba-lớp-chắn), nếu không khách thấy mã 500.
- Mật khẩu có nhiều chữ có dấu có thể vượt 72 byte dù chưa tới 72 ký tự. Cách chặn nằm ở [bài 10](./10-security-and-jwt.md#62-đăng-ký-và-đăng-nhập).
- `AdminSeeder` chạy ở **mỗi** lần khởi động, nên phải kiểm tra đã có `admin` chưa. Trên máy chủ thật, nhớ đặt biến `ADMIN_PASSWORD`, đừng để mật khẩu mặc định.

### 5.3. Luật ra vào

Giống hệt [bài 10, mục 6](./10-security-and-jwt.md#61-cấu-hình), không khác một dòng:

<details>
<summary><b>Xem <code>SecurityConfig.java</code></b></summary>

```java
package com.example.demo.security;

import javax.crypto.SecretKey;
import javax.crypto.spec.SecretKeySpec;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.oauth2.jwt.*;
import org.springframework.security.oauth2.server.resource.authentication.*;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain security(HttpSecurity http) throws Exception {
        return http
                .csrf(csrf -> csrf.disable())
                .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/auth/**", "/actuator/health/**", "/error").permitAll()
                        .requestMatchers(HttpMethod.GET, "/api/books/**").permitAll()
                        .requestMatchers("/api/books/**").hasRole("ADMIN")
                        .anyRequest().authenticated())
                .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
                .build();
    }

    @Bean
    SecretKey jwtKey(@Value("${app.jwt.secret}") String secret) {
        return new SecretKeySpec(secret.getBytes(), "HmacSHA256");
    }

    @Bean
    JwtEncoder jwtEncoder(SecretKey key) {
        return NimbusJwtEncoder.withSecretKey(key).build();
    }

    @Bean
    JwtDecoder jwtDecoder(SecretKey key) {
        return NimbusJwtDecoder.withSecretKey(key).build();
    }

    @Bean
    JwtAuthenticationConverter jwtAuthenticationConverter() {
        JwtGrantedAuthoritiesConverter roles = new JwtGrantedAuthoritiesConverter();
        roles.setAuthoritiesClaimName("roles");
        roles.setAuthorityPrefix("ROLE_");
        JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(roles);
        return converter;
    }

    @Bean
    PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

</details>

---

## 6. Sách

```java
package com.example.demo.book;

import com.example.demo.error.ConflictException;
import jakarta.persistence.*;

@Entity
@Table(name = "books")
public class Book {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 200)
    private String title;

    @Column(nullable = false, length = 100)
    private String author;

    @Column(nullable = false)
    private int price;

    @Column(nullable = false)
    private int stock;

    protected Book() {
    }

    public Book(String title, String author, int price, int stock) {
        this.title = title;
        this.author = author;
        this.price = price;
        this.stock = stock;
    }

    public void take(int quantity) {                    // luật nằm ngay trong Book, không ai quên được
        if (stock < quantity) {
            throw new ConflictException("'" + title + "' has only " + stock + " left");
        }
        stock -= quantity;
    }

    public void putBack(int quantity) {
        stock += quantity;
    }

    public void update(int newPrice, int newStock) {
        this.price = newPrice;
        this.stock = newStock;
    }

    public Long getId() { return id; }
    public String getTitle() { return title; }
    public String getAuthor() { return author; }
    public int getPrice() { return price; }
    public int getStock() { return stock; }
}
```

Lần này `Book` không có `setStock`. Muốn bớt hàng thì phải gọi `take`, và `take` luôn kiểm tra. Đặt luật sát với dữ liệu như vậy thì không nơi nào trong code lách qua được.

```java
package com.example.demo.book;

import jakarta.persistence.LockModeType;
import java.util.Optional;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.*;
import org.springframework.data.repository.query.Param;

public interface BookRepository extends JpaRepository<Book, Long> {

    Page<Book> findByTitleContainingIgnoreCase(String keyword, Pageable pageable);

    boolean existsByTitleIgnoreCase(String title);

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select b from Book b where b.id = :id")
    Optional<Book> findByIdForUpdate(@Param("id") Long id);
}
```

```java
package com.example.demo.book;

import jakarta.validation.constraints.*;
import java.util.List;

public final class BookDtos {

    private BookDtos() {
    }

    public record CreateBook(@NotBlank @Size(max = 200) String title,
                             @NotBlank @Size(max = 100) String author,
                             @NotNull @Positive Integer price,
                             @NotNull @PositiveOrZero Integer stock) {}

    public record UpdateBook(@NotNull @Positive Integer price,
                             @NotNull @PositiveOrZero Integer stock) {}

    public record BookResponse(Long id, String title, String author, int price, boolean inStock) {
        static BookResponse from(Book b) {
            return new BookResponse(b.getId(), b.getTitle(), b.getAuthor(), b.getPrice(), b.getStock() > 0);
        }
    }

    public record PageResponse<T>(List<T> items, int page, int totalPages, long totalItems) {}
}
```

```java
package com.example.demo.book;

import com.example.demo.book.BookDtos.*;
import com.example.demo.error.ConflictException;
import com.example.demo.error.NotFoundException;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.PageRequest;
import org.springframework.data.domain.Sort;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class BookService {

    private final BookRepository books;

    public BookService(BookRepository books) {
        this.books = books;
    }

    @Transactional(readOnly = true)
    public PageResponse<BookResponse> search(String keyword, int page, int size) {
        PageRequest request = PageRequest.of(Math.max(page, 0), Math.min(Math.max(size, 1), 50), Sort.by("title", "id"));
        Page<BookResponse> found = books.findByTitleContainingIgnoreCase(keyword, request).map(BookResponse::from);
        return new PageResponse<>(found.getContent(), found.getNumber(), found.getTotalPages(), found.getTotalElements());
    }

    @Transactional
    public BookResponse create(CreateBook request) {
        if (books.existsByTitleIgnoreCase(request.title())) {
            throw new ConflictException("book already exists: " + request.title());
        }
        Book book = new Book(request.title(), request.author(), request.price(), request.stock());
        return BookResponse.from(books.save(book));
    }

    @Transactional
    public BookResponse update(long id, UpdateBook request) {
        Book book = books.findByIdForUpdate(id).orElseThrow(() -> new NotFoundException("book " + id + " not found"));
        book.update(request.price(), request.stock());
        return BookResponse.from(book);
    }
}
```

```java
package com.example.demo.book;

import com.example.demo.book.BookDtos.*;
import jakarta.validation.Valid;
import java.net.URI;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/books")
public class BookController {

    private final BookService service;

    public BookController(BookService service) {
        this.service = service;
    }

    @GetMapping
    public PageResponse<BookResponse> search(@RequestParam(defaultValue = "") String keyword,
                                             @RequestParam(defaultValue = "0") int page,
                                             @RequestParam(defaultValue = "10") int size) {
        return service.search(keyword, page, size);
    }

    @PostMapping
    public ResponseEntity<BookResponse> create(@Valid @RequestBody CreateBook request) {
        BookResponse saved = service.create(request);
        return ResponseEntity.created(URI.create("/api/books/" + saved.id())).body(saved);
    }

    @PutMapping("/{id}")
    public BookResponse update(@PathVariable long id, @Valid @RequestBody UpdateBook request) {
        return service.update(id, request);
    }
}
```

Vài dòng dễ lướt qua mà lại quan trọng:

| Đoạn | Vì sao |
| :--- | :--- |
| `Math.min(Math.max(size, 1), 50)` | Khách gửi `size=1000000` cũng chỉ nhận tối đa 50 dòng, không kéo sập server |
| `Sort.by("title", "id")` | Hai sách trùng tên thì xếp tiếp theo `id`, nhờ vậy các trang không bị lặp hay sót |
| `findByIdForUpdate` trong `update` | Admin sửa kho đúng lúc khách đang mua thì phải chờ, không ghi đè lên số của nhau |
| Trong `update` không gọi `save` | Cuối transaction, Hibernate thấy `book` thay đổi thì tự `update` (dirty checking, [bài 6](./06-spring-data-jpa.md)) |
| `BookResponse` chỉ có `inStock` | Khách chỉ cần biết còn hàng hay không, số lượng tồn là chuyện của cửa hàng |

---

## 7. Đơn hàng: trái tim của hệ thống

### 7.1. Hai entity

Một đơn gồm nhiều món, nên cần hai class. Để ý: không nơi nào khác được tự ý thêm món hay đổi trạng thái, tất cả phải qua `add` và `cancel`, là hai phương thức có kiểm tra luật.

```java
package com.example.demo.order;

import com.example.demo.book.Book;
import com.example.demo.error.ConflictException;
import com.example.demo.user.User;
import jakarta.persistence.*;
import java.time.Instant;
import java.util.ArrayList;
import java.util.List;

@Entity
@Table(name = "orders")
public class Order {

    public enum Status { PLACED, CANCELLED }

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "customer_id", nullable = false)
    private User customer;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false, length = 20)
    private Status status = Status.PLACED;

    @Column(nullable = false)
    private Instant createdAt = Instant.now();

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL)      // lưu đơn là lưu luôn các món
    private List<OrderItem> items = new ArrayList<>();

    protected Order() {
    }

    public Order(User customer) {
        this.customer = customer;
    }

    public void add(Book book, int quantity) {
        book.take(quantity);                                        // hết hàng thì ném lỗi tại đây
        items.add(new OrderItem(this, book, quantity, book.getPrice()));
    }

    public void cancel() {
        if (status == Status.CANCELLED) {
            throw new ConflictException("order is already cancelled");
        }
        status = Status.CANCELLED;
    }

    public long total() {
        return items.stream().mapToLong(i -> (long) i.getPrice() * i.getQuantity()).sum();
    }

    public Long getId() { return id; }
    public User getCustomer() { return customer; }
    public Status getStatus() { return status; }
    public Instant getCreatedAt() { return createdAt; }
    public List<OrderItem> getItems() { return items; }
}
```

```java
package com.example.demo.order;

import com.example.demo.book.Book;
import jakarta.persistence.*;

@Entity
@Table(name = "order_items")
public class OrderItem {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "order_id", nullable = false)
    private Order order;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "book_id", nullable = false)
    private Book book;

    @Column(nullable = false)
    private int quantity;

    @Column(nullable = false)
    private int price;                                              // giá LÚC MUA

    protected OrderItem() {
    }

    OrderItem(Order order, Book book, int quantity, int price) {
        this.order = order;
        this.book = book;
        this.quantity = quantity;
        this.price = price;
    }

    public Book getBook() { return book; }
    public int getQuantity() { return quantity; }
    public int getPrice() { return price; }
}
```

```java
package com.example.demo.order;

import jakarta.persistence.LockModeType;
import java.util.List;
import java.util.Optional;
import org.springframework.data.jpa.repository.*;
import org.springframework.data.repository.query.Param;

public interface OrderRepository extends JpaRepository<Order, Long> {

    @Query("""
            select distinct o from Order o
            join fetch o.items i join fetch i.book
            where o.customer.username = :username
            order by o.id desc
            """)
    List<Order> findMine(@Param("username") String username);       // một câu SQL, không bị N+1

    Optional<Order> findByIdAndCustomerUsername(Long id, String username);

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select o from Order o where o.id = :id and o.customer.username = :username")
    Optional<Order> findMineForUpdate(@Param("id") Long id, @Param("username") String username);
}
```

Ba chỗ đáng dừng lại:

- **`OrderItem` nằm giữa `Order` và `Book`.** Một đơn có nhiều sách, một sách nằm trong nhiều đơn, và mỗi cặp còn cần ghi số lượng cùng giá. Vì vậy phải có một bảng riêng ở giữa.
- **`mappedBy = "order"`** nghĩa là khóa ngoại nằm ở bảng `order_items`, do thuộc tính `order` của `OrderItem` giữ. Thiếu nó thì Hibernate tưởng có hai quan hệ khác nhau và đòi thêm một bảng nối.
- **Constructor của `OrderItem` không có chữ `public`.** Chỉ các class cùng package mới tạo được, nên ở ngoài không ai lách qua `Order.add` để thêm món mà quên trừ kho.

### 7.2. Service: nơi mọi luật gặp nhau

```java
package com.example.demo.order;

import jakarta.validation.Valid;
import jakarta.validation.constraints.*;
import java.time.Instant;
import java.util.List;

public final class OrderDtos {

    private OrderDtos() {
    }

    public record ItemRequest(@NotNull Long bookId, @NotNull @Min(1) @Max(99) Integer quantity) {}

    public record OrderRequest(@NotEmpty @Size(max = 20) @Valid List<ItemRequest> items) {}

    public record ItemResponse(String title, int quantity, int price) {}

    public record OrderResponse(Long id, String status, long total, Instant createdAt, List<ItemResponse> items) {
        static OrderResponse from(Order o) {
            return new OrderResponse(o.getId(), o.getStatus().name(), o.total(), o.getCreatedAt(),
                    o.getItems().stream()
                            .map(i -> new ItemResponse(i.getBook().getTitle(), i.getQuantity(), i.getPrice()))
                            .toList());
        }
    }

    public record OrderPlaced(Long orderId, String username, long total) {}      // sự kiện
}
```

```java
package com.example.demo.order;

import com.example.demo.book.Book;
import com.example.demo.book.BookRepository;
import com.example.demo.error.NotFoundException;
import com.example.demo.order.OrderDtos.*;
import com.example.demo.user.User;
import com.example.demo.user.UserRepository;
import java.util.Comparator;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class OrderService {

    private final OrderRepository orders;
    private final BookRepository books;
    private final UserRepository users;
    private final ApplicationEventPublisher events;

    public OrderService(OrderRepository orders, BookRepository books, UserRepository users,
                        ApplicationEventPublisher events) {
        this.orders = orders;
        this.books = books;
        this.users = users;
        this.events = events;
    }

    @Transactional                                                             // tất cả hoặc không gì cả
    public OrderResponse place(String username, OrderRequest request) {
        User customer = users.findByUsername(username)
                .orElseThrow(() -> new NotFoundException("user " + username + " not found"));

        Map<Long, Integer> quantities = new TreeMap<>();                       // gộp món trùng, XẾP theo mã sách
        request.items().forEach(i -> quantities.merge(i.bookId(), i.quantity(), Integer::sum));

        Order order = new Order(customer);
        quantities.forEach((bookId, quantity) -> {
            Book book = lockBook(bookId);
            order.add(book, quantity);
        });
        orders.save(order);

        events.publishEvent(new OrderPlaced(order.getId(), username, order.total()));
        return OrderResponse.from(order);
    }

    @Transactional(readOnly = true)
    public List<OrderResponse> findMine(String username) {
        return orders.findMine(username).stream().map(OrderResponse::from).toList();
    }

    @Transactional(readOnly = true)
    public OrderResponse findOne(String username, long id) {
        return orders.findByIdAndCustomerUsername(id, username).map(OrderResponse::from)
                .orElseThrow(() -> new NotFoundException("order " + id + " not found"));
    }

    @Transactional
    public OrderResponse cancel(String username, long id) {
        Order order = orders.findMineForUpdate(id, username)                   // khóa đơn: không hủy hai lần
                .orElseThrow(() -> new NotFoundException("order " + id + " not found"));
        order.cancel();
        order.getItems().stream()
                .sorted(Comparator.comparing(i -> i.getBook().getId()))
                .forEach(i -> lockBook(i.getBook().getId()).putBack(i.getQuantity()));
        return OrderResponse.from(order);
    }

    private Book lockBook(Long id) {
        return books.findByIdForUpdate(id).orElseThrow(() -> new NotFoundException("book " + id + " not found"));
    }
}
```

**Vì sao phải xếp theo mã sách?** An mua sách 1 rồi sách 2. Bình mua sách 2 rồi sách 1. Nếu khóa theo thứ tự khách gửi:

![An khóa sách 1 chờ sách 2, Bình khóa sách 2 chờ sách 1, cả hai chờ nhau mãi](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/15-deadlock.png)

An giữ sách 1 và chờ sách 2, Bình giữ sách 2 và chờ sách 1. Không ai nhường: **deadlock**. MySQL phát hiện ra thì hủy một người. Mọi đơn đều khóa **theo cùng một thứ tự** thì chuyện này không xảy ra. `TreeMap` lo việc đó, tiện thể gộp luôn hai dòng cùng một cuốn.

### 7.3. Controller và email nền

```java
package com.example.demo.order;

import com.example.demo.order.OrderDtos.*;
import jakarta.validation.Valid;
import java.net.URI;
import java.util.List;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/orders")
public class OrderController {

    private final OrderService service;

    public OrderController(OrderService service) {
        this.service = service;
    }

    @PostMapping
    public ResponseEntity<OrderResponse> place(@AuthenticationPrincipal Jwt jwt, @Valid @RequestBody OrderRequest request) {
        OrderResponse order = service.place(jwt.getSubject(), request);        // tên lấy từ token
        return ResponseEntity.created(URI.create("/api/orders/" + order.id())).body(order);
    }

    @GetMapping
    public List<OrderResponse> mine(@AuthenticationPrincipal Jwt jwt) {
        return service.findMine(jwt.getSubject());
    }

    @GetMapping("/{id}")
    public OrderResponse one(@AuthenticationPrincipal Jwt jwt, @PathVariable long id) {
        return service.findOne(jwt.getSubject(), id);
    }

    @PostMapping("/{id}/cancel")
    public OrderResponse cancel(@AuthenticationPrincipal Jwt jwt, @PathVariable long id) {
        return service.cancel(jwt.getSubject(), id);
    }
}
```

```java
package com.example.demo.order;

import com.example.demo.order.OrderDtos.OrderPlaced;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Component;
import org.springframework.transaction.event.TransactionalEventListener;

@Component
public class OrderNotifier {

    private static final Logger log = LoggerFactory.getLogger(OrderNotifier.class);

    @Async
    @TransactionalEventListener                          // chỉ chạy khi đơn đã lưu chắc chắn
    public void on(OrderPlaced e) {
        log.info("Sending confirmation of order {} to {}, total {}", e.orderId(), e.username(), e.total());
    }
}
```

(Thay dòng `log` bằng `JavaMailSender` ở [bài 13](./13-files-email-and-external-apis.md#3-gửi-email) là gửi email thật.)

![Đường đi của một lần đặt hàng: kiểm tra token, kiểm tra dữ liệu, khóa sách, trừ kho, lưu, rồi mới gửi email](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/15-order-flow.png)

Controller chỉ còn đúng ba việc: lấy tên người dùng từ token, gọi service, chọn mã trả về. Không có câu `if` nào về nghiệp vụ. Nếu thấy mình đang viết `if` về kho hay trạng thái đơn ở đây thì nó đang nằm sai chỗ.

---

## 8. Chạy trọn một vòng

Chủ quán đăng nhập và thêm hai cuốn sách. (`$ADMIN`, `$AN`, `$BINH` là token của từng người, lấy như ở [bài 10](./10-security-and-jwt.md#63-đi-hết-một-vòng).)

```console
$ curl -s -H "Authorization: Bearer $ADMIN" -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"Tắt đèn","author":"Ngô Tất Tố","price":38000,"stock":5}'
{"id":1,"title":"Tắt đèn","author":"Ngô Tất Tố","price":38000,"inStock":true}
$ curl -s -H "Authorization: Bearer $ADMIN" -X POST localhost:8080/api/books -H "Content-Type: application/json" -d '{"title":"Số đỏ","author":"Vũ Trọng Phụng","price":62000,"stock":1}'
{"id":2,"title":"Số đỏ","author":"Vũ Trọng Phụng","price":62000,"inStock":true}
```

An và Bình đăng ký. An đặt hai cuốn trong một đơn:

```console
$ curl -s -H "Authorization: Bearer $AN" -X POST localhost:8080/api/orders -H "Content-Type: application/json" -d '{"items":[{"bookId":2,"quantity":1},{"bookId":1,"quantity":2}]}'
{"id":1,"status":"PLACED","total":138000,"createdAt":"2026-12-23T17:49:33.071841294Z","items":[{"title":"Tắt đèn","quantity":2,"price":38000},{"title":"Số đỏ","quantity":1,"price":62000}]}
```

Bình đặt "Tắt đèn" (còn 3) **và** "Số đỏ" (vừa hết). Rồi Bình tò mò xem đơn của An:

```console
$ curl -s -H "Authorization: Bearer $BINH" -X POST localhost:8080/api/orders -H "Content-Type: application/json" -d '{"items":[{"bookId":1,"quantity":1},{"bookId":2,"quantity":1}]}'
{"detail":"'Số đỏ' has only 0 left","status":409,"title":"Conflict"}
$ curl -s -H "Authorization: Bearer $BINH" localhost:8080/api/orders/1
{"detail":"order 1 not found","status":404,"title":"Not Found"}
$ curl -s -H "Authorization: Bearer $BINH" -X PUT localhost:8080/api/books/1 -H "Content-Type: application/json" -d '{"price":1,"stock":999}' -w "%{http_code}"
403
```

Đơn của Bình bị từ chối **trọn vẹn**. Kho của "Tắt đèn" có bị trừ nhầm không?

```sql
SELECT id, title, price, stock FROM books;
```

**Kết quả:**

```text
+----+-------------+-------+-------+
| id | title       | price | stock |
+----+-------------+-------+-------+
|  1 | Tắt đèn     | 38000 |     3 |
|  2 | Số đỏ       | 62000 |     0 |
+----+-------------+-------+-------+
```

Vẫn là 3, nhờ `@Transactional`. Giờ An đổi ý, hủy đơn, rồi lỡ tay bấm hủy lần nữa:

```console
$ curl -s -H "Authorization: Bearer $AN" -X POST localhost:8080/api/orders/1/cancel
{"id":1,"status":"CANCELLED","total":138000,"createdAt":"2026-12-23T17:49:33.071841Z","items":[{"title":"Tắt đèn","quantity":2,"price":38000},{"title":"Số đỏ","quantity":1,"price":62000}]}
$ curl -s -H "Authorization: Bearer $AN" -X POST localhost:8080/api/orders/1/cancel
{"detail":"order is already cancelled","status":409,"title":"Conflict"}
```

```sql
SELECT id, title, stock FROM books;
```

**Kết quả:**

```text
+----+-------------+-------+
| id | title       | stock |
+----+-------------+-------+
|  1 | Tắt đèn     |     5 |
|  2 | Số đỏ       |     1 |
+----+-------------+-------+
```

Sách về lại kho **đúng một lần**. Cuối cùng là bài thử khó nhất: 20 đơn tranh 5 cuốn "Tắt đèn", một nửa đặt theo thứ tự sách 1 rồi 2, một nửa ngược lại:

**Kết quả:**

```text
      5 201
     15 409
```

```sql
SELECT b.title, b.stock, SUM(i.quantity) AS sold FROM books b JOIN order_items i ON i.book_id = b.id JOIN orders o ON o.id = i.order_id WHERE o.status = 'PLACED' GROUP BY b.id;
```

**Kết quả:**

```text
+-------------+-------+------+
| title       | stock | sold |
+-------------+-------+------+
| Tắt đèn     |     0 |    5 |
| Số đỏ       |    95 |    5 |
+-------------+-------+------+
```

Đúng 5 đơn thành công, không đơn nào lỗi 500 vì deadlock, và kho "Số đỏ" cũng chỉ giảm đúng 5. Log của server cho thấy email chỉ gửi cho những đơn đã lưu:

**Kết quả:**

```text
00:49:33.139  INFO --- [         task-1] com.example.demo.order.OrderNotifier : Sending confirmation of order 1 to an, total 138000
00:49:33.988  INFO --- [         task-2] com.example.demo.order.OrderNotifier : Sending confirmation of order 2 to an, total 100000
00:49:34.060  INFO --- [         task-3] com.example.demo.order.OrderNotifier : Sending confirmation of order 3 to an, total 100000
```

---

## 9. Kiểm thử

Không cần kiểm thử mọi thứ. Hãy chọn những chỗ **sai là mất tiền**: tính tổng, đủ hàng, hủy đơn, xem đơn người khác.

### 9.1. Luật của đơn hàng, không cần Spring

```java
package com.example.demo.order;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

import com.example.demo.book.Book;
import com.example.demo.error.ConflictException;
import com.example.demo.user.Role;
import com.example.demo.user.User;
import org.junit.jupiter.api.Test;

class OrderTest {

    private final Order order = new Order(new User("an", "hash", Role.USER));

    @Test
    void addingBooksReducesStockAndSumsTotal() {
        Book tatDen = new Book("Tắt đèn", "Ngô Tất Tố", 38000, 5);

        order.add(tatDen, 2);
        order.add(new Book("Số đỏ", "Vũ Trọng Phụng", 62000, 1), 1);

        assertThat(order.total()).isEqualTo(138000);
        assertThat(tatDen.getStock()).isEqualTo(3);
    }

    @Test
    void totalKeepsThePriceAtPurchaseTime() {
        Book book = new Book("Tắt đèn", "Ngô Tất Tố", 38000, 5);
        order.add(book, 1);

        book.update(99000, 5);

        assertThat(order.total()).isEqualTo(38000);
    }

    @Test
    void cannotTakeMoreThanStock() {
        assertThatThrownBy(() -> order.add(new Book("Số đỏ", "Vũ Trọng Phụng", 62000, 1), 2))
                .isInstanceOf(ConflictException.class)
                .hasMessage("'Số đỏ' has only 1 left");
    }

    @Test
    void cannotCancelTwice() {
        order.cancel();

        assertThatThrownBy(order::cancel).isInstanceOf(ConflictException.class);
    }
}
```

Nhờ đặt luật ngay trong `Order` và `Book`, bốn test này chạy trong chớp mắt, không cần giả thứ gì.

### 9.2. Cả luồng

File `src/test/resources/application-test.properties`:

```properties
spring.datasource.url=jdbc:h2:mem:bookstore;MODE=MySQL
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=create-drop
spring.flyway.enabled=false
```

```java
package com.example.demo.order;

import static org.assertj.core.api.Assertions.assertThat;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

import com.example.demo.book.Book;
import com.example.demo.book.BookRepository;
import com.example.demo.user.AuthService;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.webmvc.test.autoconfigure.AutoConfigureMockMvc;
import org.springframework.http.MediaType;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.transaction.annotation.Transactional;

@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
@Transactional
class OrderFlowTest {

    @Autowired MockMvc mvc;
    @Autowired BookRepository books;
    @Autowired AuthService auth;
    @Autowired OrderRepository orders;

    private String an;
    private String binh;
    private long bookId;

    @BeforeEach
    void setUp() {
        auth.register("an", "mat-khau-an");
        auth.register("binh", "mat-khau-binh");
        an = "Bearer " + auth.login("an", "mat-khau-an");
        binh = "Bearer " + auth.login("binh", "mat-khau-binh");
        bookId = books.save(new Book("Tắt đèn", "Ngô Tất Tố", 38000, 5)).getId();
    }

    private String body(int quantity) {
        return "{\"items\":[{\"bookId\":" + bookId + ",\"quantity\":" + quantity + "}]}";
    }

    @Test
    void anonymousCannotOrder() throws Exception {
        mvc.perform(post("/api/orders").contentType(MediaType.APPLICATION_JSON).content(body(1)))
                .andExpect(status().isUnauthorized());
    }

    @Test
    void customerCanOrderAndSeeIt() throws Exception {
        mvc.perform(post("/api/orders").header("Authorization", an)
                        .contentType(MediaType.APPLICATION_JSON).content(body(2)))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.total").value(76000));

        mvc.perform(get("/api/orders").header("Authorization", an))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.length()").value(1));
    }

    @Test
    void customerCannotSeeOrdersOfOthers() throws Exception {
        mvc.perform(post("/api/orders").header("Authorization", an)
                .contentType(MediaType.APPLICATION_JSON).content(body(1)));
        long orderId = orders.findMine("an").get(0).getId();

        mvc.perform(get("/api/orders/" + orderId).header("Authorization", binh))
                .andExpect(status().isNotFound());
    }

    @Test
    void ordinaryUserCannotAddBooks() throws Exception {
        mvc.perform(post("/api/books").header("Authorization", an).contentType(MediaType.APPLICATION_JSON)
                        .content("{\"title\":\"X\",\"author\":\"Y\",\"price\":1,\"stock\":1}"))
                .andExpect(status().isForbidden());

        assertThat(books.count()).isEqualTo(1);
    }

    @Test
    void emptyOrderIsRejected() throws Exception {
        mvc.perform(post("/api/orders").header("Authorization", an)
                        .contentType(MediaType.APPLICATION_JSON).content("{\"items\":[]}"))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.errors.items").exists());
    }
}
```

**Kết quả:**

```text
[INFO]  T E S T S
[INFO] Running com.example.demo.order.OrderTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0 -- in com.example.demo.order.OrderTest
[INFO] Running com.example.demo.order.OrderFlowTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0 -- in com.example.demo.order.OrderFlowTest
[INFO] Results:
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

Vì sao file cấu hình cho test lại tắt Flyway và đổi `ddl-auto` thành `create-drop`? File `V1__create_tables.sql` viết theo cú pháp của MySQL, H2 không hiểu hết. Ở đây cứ để Hibernate tự tạo bảng từ các entity rồi xóa đi khi xong. Cái giá là test này **không** kiểm tra được file migration. Muốn kiểm tra luôn cả nó thì dùng Testcontainers với MySQL thật ([bài 9](./09-testing.md#8-testcontainers-database-thật-cho-test)).

`@Transactional` trên class test nghĩa là mỗi test chạy xong thì mọi thay đổi được hoàn lại, nên test sau luôn bắt đầu với database sạch.

---

## 10. Đóng gói và chạy ở nơi khác

Dùng lại Dockerfile nhiều tầng ở [bài 14, mục 6.2](./14-monitoring-and-deployment.md#62-docker-image-nhiều-tầng) và file Compose ở [bài 14, mục 13.3](./14-monitoring-and-deployment.md#133-khó-viết-file-compose-cho-bản-thật), đổi tên biến cho khớp với `application.properties` của project này:

```yaml
    environment:
      DB_URL: jdbc:mysql://db:3306/bookstore
      DB_USER: shop
      DB_PASSWORD: ${DB_PASSWORD}
      JWT_SECRET: ${JWT_SECRET}
      ADMIN_PASSWORD: ${ADMIN_PASSWORD}
```

Tạo `.env` (đã nằm trong `.gitignore`), rồi:

```bash
docker compose up -d --build
docker compose logs -f app
```

Lần đầu chạy, log sẽ có dòng Flyway báo đã áp dụng phiên bản 1, tiếp theo là `Started DemoApplication`.

**Đưa lên GitHub:** nhớ có `.gitignore` (chứa `target/`, `.env`), kèm `.env.example`. Thêm GitHub Actions chạy `./mvnw verify` mỗi lần đẩy code ([bài Docker số 9](../../devops/docker/09-deployment-and-ci-cd.md)).

---

## 11. Kể về project khi phỏng vấn

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 11.1. Bài kể một phút

Theo khung: **là gì, khó ở đâu, giải quyết ra sao, học được gì**.

> *"Em làm API cho một nhà sách, gồm tài khoản, kho sách và đơn hàng, dùng Spring Boot, MySQL và JWT. Phần em thấy khó nhất là đặt hàng khi nhiều người mua cùng lúc. Ban đầu em chỉ kiểm tra số lượng rồi trừ, thử với 20 yêu cầu đồng thời thì có thể bán quá số còn lại. Em chuyển sang khóa dòng sách bằng SELECT FOR UPDATE trong transaction, và luôn khóa theo thứ tự mã sách để tránh deadlock. Em kiểm chứng lại bằng 20 đơn tranh 5 cuốn, đúng 5 đơn thành công. Em cũng chép giá vào chi tiết đơn để sau này đổi giá không ảnh hưởng đơn cũ."*

Nói được **một** khó khăn thật và cách bạn kiểm chứng, giá trị hơn liệt kê mười công nghệ.

### 11.2. Câu hỏi xoáy thường gặp

| Người phỏng vấn hỏi | Ý chính để trả lời |
| :--- | :--- |
| Vì sao khóa dòng mà không dùng `synchronized`? | `synchronized` chỉ khóa trong một ứng dụng, nhiều server là hỏng |
| Khóa như vậy có chậm không? | Chỉ khóa đúng dòng sách đó trong vài mili giây. Rất đông thì cân nhắc cập nhật có điều kiện, hàng đợi, hoặc giữ chỗ trong Redis |
| Sao không xóa hẳn đơn khi hủy? | Cần giữ lịch sử để đối soát, chỉ đổi trạng thái |
| Vì sao trả 404 khi xem đơn người khác? | Không tiết lộ đơn đó có tồn tại |
| JWT bị lộ thì sao? | Sống ngắn một giờ. Nâng cấp: thêm refresh token lưu trong database |
| Nếu gửi email lỗi thì đơn có mất không? | Không. Gửi sau khi đã lưu, ở luồng khác. Muốn chắc chắn gửi được thì dùng hàng đợi |
| Project còn thiếu gì? | Thanh toán, giới hạn lượt đăng nhập, theo dõi bằng Prometheus. **Biết rõ điểm yếu của mình là điểm cộng** |

### 11.3. Nâng cấp tiếp

Xếp từ dễ tới khó, mỗi mục là một lần đẩy code lên GitHub:

1. Tài liệu API bằng springdoc ([bài 14](./14-monitoring-and-deployment.md#5-tài-liệu-api-tự-sinh))
2. Upload ảnh bìa sách ([bài 13](./13-files-email-and-external-apis.md#1-nhận-file-tải-lên))
3. Giới hạn số lần đăng nhập sai ([bài 11](./11-filters-interceptors-and-aop.md#123-khó-giới-hạn-đăng-nhập-sai))
4. Cache danh sách sách bán chạy ([bài 12](./12-caching-async-and-scheduling.md#1-cache-đừng-tính-lại-thứ-vừa-tính))
5. Tự hủy đơn chưa thanh toán sau 30 phút ([bài 12](./12-caching-async-and-scheduling.md#123-khó-hủy-đơn-quá-hạn))
6. Refresh token lưu trong database ([bài 10](./10-security-and-jwt.md#8-những-câu-hay-bị-hỏi))
7. Kiểm thử với MySQL thật bằng Testcontainers ([bài 9](./09-testing.md#8-testcontainers-database-thật-cho-test))

---

## 12. Đoán kết quả

### 12.1. Gửi hai dòng cùng một cuốn

Sách số 1 còn 5 cuốn. Đặt `{"items":[{"bookId":1,"quantity":3},{"bookId":1,"quantity":3}]}`.

<details>
<summary><b>Xem đáp án</b></summary>

**409.** Hai dòng được gộp thành 6 cuốn, vượt quá 5. Nếu không gộp, dòng thứ nhất qua được, dòng thứ hai mới báo lỗi, kết quả cuối cùng vẫn đúng nhờ transaction, nhưng đơn 2 + 2 sẽ có hai dòng trùng nhau.

</details>

### 12.2. Tăng giá sau khi mua

An mua "Tắt đèn" giá 38.000. Hôm sau giá lên 45.000. An mở lại đơn cũ thì thấy bao nhiêu?

<details>
<summary><b>Xem đáp án</b></summary>

**38.000**, vì `order_items.price` là bản chép lúc mua. Nếu đơn tra giá từ `books`, tổng tiền của mọi đơn cũ sẽ đổi theo, và kế toán sẽ rất buồn.

</details>

### 12.3. Bỏ @Lock đi thì sao?

Đổi `findByIdForUpdate` thành `findById` trong `lockBook`. 20 đơn tranh 5 cuốn sẽ ra sao?

<details>
<summary><b>Xem đáp án</b></summary>

Mình đã thử bỏ khóa và chạy lại đúng bài thử ở mục 8: **cả 20 đơn đều thành công**, mà kho vẫn báo "còn 3". Bán 20 cuốn trong khi chỉ có 5. Các yêu cầu cùng đọc thấy một con số, cùng trừ, rồi ghi đè lên nhau. `CHECK (stock >= 0)` cũng không cứu được, vì mỗi lần ghi đều là một số không âm.

</details>

---

## 13. Lỗi thường gặp

| # | Lỗi | Nguyên nhân / Cách đúng |
| :---: | :--- | :--- |
| 1 | `Schema validation: missing column` khi khởi động | Entity và file SQL lệch nhau. Tên cột dạng `password_hash` ứng với `passwordHash` |
| 2 | Flyway báo `checksum mismatch` | Đã sửa file migration cũ. Trả lại như cũ rồi tạo file `V2` |
| 3 | Flyway không chạy gì | Tên file sai: phải là `V1__ten.sql`, hai gạch dưới, nằm trong `db/migration` |
| 4 | `Table 'order' ...` lỗi cú pháp SQL | Trùng từ khóa. Đặt `@Table(name = "orders")` |
| 5 | JSON lặp vô tận | Trả thẳng entity `Order` có `items` trỏ ngược lại. Dùng DTO |
| 6 | `LazyInitializationException` | Đổi sang DTO bên trong phương thức `@Transactional` |
| 7 | Bảng `order_items` trống dù đã lưu đơn | Quên `cascade`, hoặc quên gán `order` cho từng món |
| 8 | Xem danh sách đơn chậm dần | N+1. Dùng `join fetch` như `findMine` |
| 9 | Test xanh trên máy, đỏ trên GitHub | Test đang dùng MySQL trên máy bạn. Kiểm tra `@ActiveProfiles("test")` |
| 10 | Làm hết mọi thứ rồi mới chạy lần đầu | Không biết lỗi từ đâu. Làm xong một mục là chạy một lần |

---

## 14. Tóm tắt nhanh

> [!NOTE]
> - Thiết kế trước: **ai muốn gì**, **bảng nào**, **API nào**. Rồi mới code.
> - Mỗi chức năng một thư mục, mỗi thư mục đủ ba lớp.
> - Luật sát với dữ liệu thì đặt trong entity (`take`, `cancel`), điều phối nhiều thứ thì đặt trong service.
> - Đặt hàng: **một transaction**, **khóa** dòng sách, **cùng thứ tự** để tránh deadlock, **chép giá** vào đơn.
> - Danh tính lấy từ token, dữ liệu riêng luôn truy vấn kèm chủ sở hữu.
> - Email gửi **sau khi** đã lưu xong, ở luồng khác.
> - Kiểm thử trước những chỗ sai là mất tiền.
> - Khi kể về project: một khó khăn thật, cách giải quyết, cách kiểm chứng.

**Học gì tiếp theo?** Xem [lộ trình toàn bộ Spring Boot](./01-overview.md#lộ-trình-toàn-bộ-spring-boot): còn năm phần nữa, chọn theo thứ bạn đang cần.

**Trả lời phỏng vấn trong 30 giây:** *"Khi đặt hàng, em mở một transaction, gộp các món trùng, rồi khóa từng dòng sách bằng SELECT FOR UPDATE theo thứ tự mã sách để tránh deadlock. Mỗi cuốn được kiểm tra và trừ kho, giá được chép vào chi tiết đơn. Có cuốn nào không đủ thì ném lỗi, cả transaction được hoàn lại nên không bao giờ trừ kho dở dang. Lưu xong, em phát một sự kiện để gửi email ở luồng khác, nên email chậm hay lỗi không ảnh hưởng tới đơn hàng."*

---

## 15. Bài tập thực hành

> [!TIP]
> **Cách luyện:** làm thẳng trên project này. Mỗi bài một nhánh Git, xong thì gộp vào `main`.

### 15.1. Dễ: Xem chi tiết một cuốn sách

Thêm `GET /api/books/{id}`, ai cũng xem được, không có thì 404. Có phải sửa `SecurityConfig` không?

<details>
<summary><b>Gợi ý</b></summary>

Đọc lại từng dòng luật: `GET /api/books/**` đã nói gì?

</details>

<details>
<summary><b>Lời giải</b></summary>

Không phải sửa bảo mật. Trong `BookService`:

```java
@Transactional(readOnly = true)
public BookResponse findOne(long id) {
    return books.findById(id).map(BookResponse::from)
            .orElseThrow(() -> new NotFoundException("book " + id + " not found"));
}
```

Trong `BookController`:

```java
@GetMapping("/{id}")
public BookResponse findOne(@PathVariable long id) {
    return service.findOne(id);
}
```

</details>

### 15.2. Vừa: Doanh thu theo sách

Thêm `GET /api/reports/top-books` cho admin: tên sách, số lượng đã bán, doanh thu, xếp giảm dần theo doanh thu. Không tính đơn đã hủy. Viết câu SQL trước.

<details>
<summary><b>Gợi ý</b></summary>

Nối `order_items` với `orders` và `books`, lọc theo `status`, rồi `GROUP BY` sách. Doanh thu tính từ `order_items.price`, không phải `books.price`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```sql
SELECT b.title, SUM(i.quantity) AS sold, SUM(i.quantity * i.price) AS revenue FROM order_items i JOIN orders o ON o.id = i.order_id JOIN books b ON b.id = i.book_id WHERE o.status = 'PLACED' GROUP BY b.id, b.title ORDER BY revenue DESC;
```

**Kết quả:**

```text
+-------------+------+---------+
| title       | sold | revenue |
+-------------+------+---------+
| Số đỏ       |    5 |  310000 |
| Tắt đèn     |    5 |  190000 |
+-------------+------+---------+
```

Đưa vào `OrderRepository` dưới dạng JPQL, trả thẳng ra một record:

```java
public record TopBook(String title, Long sold, Long revenue) {}

@Query("""
        select new com.example.demo.order.TopBook(i.book.title, sum(i.quantity), sum(i.quantity * i.price))
        from OrderItem i
        where i.order.status = com.example.demo.order.Order.Status.PLACED
        group by i.book.id, i.book.title
        order by sum(i.quantity * i.price) desc
        """)
List<TopBook> findTopBooks(Pageable pageable);
```

Và thêm một dòng luật **trước** `anyRequest()`: `.requestMatchers("/api/reports/**").hasRole("ADMIN")`. (Phần JPQL này chưa chạy thử, chỉ câu SQL ở trên là kết quả thật.)

</details>

### 15.3. Khó: Đề mới, khung cũ

Áp dụng cùng khung này cho **đặt sân bóng**: sân có giá theo giờ, khách đặt sân theo khung giờ, **hai người không được đặt trùng giờ**, hủy trước 2 tiếng thì được. Chỉ cần thiết kế: bảng, API, và cách chống đặt trùng.

<details>
<summary><b>Gợi ý</b></summary>

Hai khoảng thời gian chồng lên nhau khi: bắt đầu của A trước kết thúc của B, **và** bắt đầu của B trước kết thúc của A. Để chống đặt trùng thì khóa dòng nào? Chưa có dòng đặt sân nào để khóa cả.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Bảng:** `users`, `fields` (tên, giá mỗi giờ), `bookings` (`field_id`, `customer_id`, `start_at`, `end_at`, `price`, `status`).

**API:** `GET /api/fields`, `GET /api/fields/{id}/bookings?date=2026-12-25`, `POST /api/bookings`, `GET /api/bookings`, `POST /api/bookings/{id}/cancel`.

**Chống trùng:** khóa **dòng của sân** trước, rồi mới kiểm tra và thêm:

```java
@Transactional
public BookingResponse book(String username, BookingRequest request) {
    Field field = fields.findByIdForUpdate(request.fieldId()).orElseThrow(...);   // ai đặt sân này cũng phải xếp hàng
    if (bookings.existsOverlap(field.getId(), request.startAt(), request.endAt())) {
        throw new ConflictException("this time slot is already taken");
    }
    ...
}
```

```java
@Query("""
        select count(b) > 0 from Booking b
        where b.field.id = :fieldId and b.status = 'BOOKED'
          and b.startAt < :endAt and b.endAt > :startAt
        """)
boolean existsOverlap(...);
```

Kiểm tra luật chồng giờ bằng Java thuần:

```java
import java.time.LocalTime;

public class Overlap {

    static boolean overlap(String start1, String end1, String start2, String end2) {
        return LocalTime.parse(start1).isBefore(LocalTime.parse(end2))
                && LocalTime.parse(start2).isBefore(LocalTime.parse(end1));
    }

    public static void main(String[] args) {
        System.out.println("18-19 vs 19-20:       " + overlap("18:00", "19:00", "19:00", "20:00"));
        System.out.println("18-20 vs 19-21:       " + overlap("18:00", "20:00", "19:00", "21:00"));
        System.out.println("17-22 vs 19-20:       " + overlap("17:00", "22:00", "19:00", "20:00"));
        System.out.println("18-19 vs 20-21:       " + overlap("18:00", "19:00", "20:00", "21:00"));
    }
}
```

**Kết quả:**

```text
18-19 vs 19-20:       false
18-20 vs 19-21:       true
17-22 vs 19-20:       true
18-19 vs 20-21:       false
```

Khung giờ nối đuôi nhau (18-19 và 19-20) không tính là trùng. Phần còn lại, từ đăng nhập tới xử lý lỗi, giữ nguyên từ project này.

</details>

---

## 16. Câu hỏi ôn tập

### Thiết kế

<details>
<summary><b>Câu 1:</b> Trước khi viết code nên có ba thứ gì?</summary>

Danh sách yêu cầu (ai muốn gì), bảng dữ liệu, và danh sách API.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao <code>order_items</code> lưu lại giá?</summary>

Để đơn cũ giữ đúng số tiền lúc mua, dù giá sách thay đổi. Tương tự, hóa đơn giấy bạn cầm về không tự đổi số khi cửa hàng tăng giá.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao đặt tên bảng là <code>orders</code> thay vì <code>order</code>?</summary>

`order` là từ khóa của SQL. Nó nằm trong `ORDER BY`. Muốn dùng vẫn được nhưng phải bọc dấu nháy ngược ở mọi câu lệnh, rất dễ quên.

</details>

<details>
<summary><b>Câu 4:</b> Vì sao xếp code theo chức năng?</summary>

Mở một thư mục là thấy mọi thứ liên quan, dễ tìm và dễ sửa. Sửa phần đơn hàng thì chỉ mở thư mục `order`, không phải nhảy giữa bốn thư mục khác nhau.

</details>

<details>
<summary><b>Câu 5:</b> Hủy đơn thì nên xóa dòng hay đổi trạng thái?</summary>

Đổi trạng thái, để giữ lịch sử. Còn trả lời được khách "đơn này tôi hủy hôm nào", và báo cáo doanh thu không bị lệch.

</details>

### Database

<details>
<summary><b>Câu 6:</b> Tên file migration của Flyway theo mẫu nào?</summary>

`V<số>__<mô tả>.sql`, hai dấu gạch dưới. Ví dụ `V1__create_tables.sql`. Viết một dấu gạch dưới thì Flyway không nhận ra file.

</details>

<details>
<summary><b>Câu 7:</b> Đã chạy <code>V1</code> rồi muốn thêm cột thì làm sao?</summary>

Tạo file `V2__...sql`, không sửa file cũ. Flyway giữ mã kiểm tra của từng file đã chạy. Sửa file cũ là ứng dụng không khởi động, báo `checksum mismatch`.

</details>

<details>
<summary><b>Câu 8:</b> <code>ddl-auto=validate</code> làm gì?</summary>

Kiểm tra entity có khớp với bảng không, lệch thì không khởi động.

</details>

<details>
<summary><b>Câu 9:</b> <code>CHECK (stock &gt;= 0)</code> có ý nghĩa gì?</summary>

Lớp chắn cuối ở database, không cho kho xuống số âm. Code có thể sai, ràng buộc ở database thì không ai đi vòng qua được. MySQL kiểm tra nó từ bản 8.0.16.

</details>

<details>
<summary><b>Câu 10:</b> Vì sao dùng <code>@Enumerated(EnumType.STRING)</code>?</summary>

Lưu tên thay vì số thứ tự, thêm bớt giá trị trong enum không làm sai dữ liệu cũ.

</details>

<details>
<summary><b>Câu 11:</b> <code>cascade = CascadeType.ALL</code> trên <code>items</code> làm gì?</summary>

Lưu đơn hàng thì lưu luôn các món trong đơn. Chỉ cần `orders.save(order)`. Hợp ở đây vì món hàng không thể tồn tại nếu không có đơn.

</details>

### Đặt hàng

<details>
<summary><b>Câu 12:</b> Vì sao đặt hàng phải nằm trong một transaction?</summary>

Một cuốn không đủ thì mọi cuốn đã trừ phải được hoàn lại. Mua ba cuốn mà cuốn thứ ba hết hàng thì hai cuốn đầu phải trở lại kho, và không có đơn nào được tạo.

</details>

<details>
<summary><b>Câu 13:</b> Hai người cùng mua cuốn cuối cùng thì xử lý thế nào?</summary>

Khóa dòng sách bằng `SELECT ... FOR UPDATE`, người sau phải chờ rồi thấy đã hết.

</details>

<details>
<summary><b>Câu 14:</b> Deadlock là gì?</summary>

Hai transaction giữ khóa của nhau và cùng chờ nhau. MySQL tự phát hiện, hủy một bên và báo lỗi 1213. Bên bị hủy có thể thử lại.

</details>

<details>
<summary><b>Câu 15:</b> Phòng deadlock trong project này bằng cách nào?</summary>

Luôn khóa các cuốn sách theo thứ tự mã sách. Ai cũng khóa số nhỏ trước, nên không thể có chuyện người này giữ 1 chờ 2 còn người kia giữ 2 chờ 1.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao dùng <code>TreeMap</code> để gom các món?</summary>

Vừa gộp món trùng, vừa xếp theo mã sách. Một khách gửi hai dòng cùng một cuốn sách thì cộng lại thành một, rồi mới khóa.

</details>

<details>
<summary><b>Câu 17:</b> Bỏ khóa đi thì chuyện gì xảy ra?</summary>

Nhiều yêu cầu cùng đọc một số lượng rồi ghi đè lên nhau, bán quá số còn lại.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao khóa cả dòng đơn hàng khi hủy?</summary>

Để hai lần bấm hủy cùng lúc không trả sách về kho hai lần. Lần bấm sau phải chờ lần trước xong, rồi thấy trạng thái đã là `CANCELLED` và dừng lại.

</details>

<details>
<summary><b>Câu 19:</b> Email xác nhận gửi lúc nào?</summary>

Sau khi transaction lưu xong, ở luồng khác. Dùng `@TransactionalEventListener` cùng `@Async`. Gửi trước khi lưu thì có thể báo tin cho một đơn cuối cùng không tồn tại.

</details>

### Bảo mật

<details>
<summary><b>Câu 20:</b> Tên người đặt hàng lấy từ đâu?</summary>

Từ token, không lấy từ dữ liệu client gửi. Tin vào dữ liệu gửi lên thì ai cũng đặt hàng dưới tên người khác được.

</details>

<details>
<summary><b>Câu 21:</b> Làm sao để người này không xem được đơn người kia?</summary>

Truy vấn đơn kèm tên chủ sở hữu, không khớp thì trả 404. Đây là cách chống IDOR ở [bài 10](./10-security-and-jwt.md). Điều kiện nằm ngay trong câu truy vấn nên không sợ quên kiểm tra.

</details>

<details>
<summary><b>Câu 22:</b> Tài khoản admin đầu tiên được tạo thế nào?</summary>

Tự thêm lúc khởi động nếu chưa có, mật khẩu lấy từ biến môi trường.

</details>

<details>
<summary><b>Câu 23:</b> Ai được thêm sách, và luật đó nằm ở đâu?</summary>

`ADMIN`, khai báo trong `SecurityFilterChain`. Người dùng thường gọi vào thì nhận 403, và luật này có test riêng để không ai lỡ tay gỡ mất.

</details>

### Kiểm thử và trình bày

<details>
<summary><b>Câu 24:</b> Nên ưu tiên kiểm thử phần nào?</summary>

Những luật mà sai là mất tiền: tổng tiền, đủ hàng, hủy đơn, quyền xem.

</details>

<details>
<summary><b>Câu 25:</b> Đặt luật trong entity có lợi gì cho kiểm thử?</summary>

Chỉ cần tạo object và gọi phương thức, không cần Spring hay mock.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao test dùng profile riêng?</summary>

Để chạy với database tạm, không đụng tới dữ liệu thật. File `application-test.properties` ghi đè địa chỉ database. Bật bằng `@ActiveProfiles("test")`.

</details>

<details>
<summary><b>Câu 27:</b> <code>findMine</code> dùng <code>join fetch</code> để tránh gì?</summary>

Vấn đề N+1 khi lấy các món và sách của từng đơn. Có 20 đơn mà không gộp thì là 1 câu lấy đơn, cộng thêm hàng chục câu nữa để lấy từng món.

</details>

<details>
<summary><b>Câu 28:</b> Kể về project nên theo khung nào?</summary>

Là gì, khó ở đâu, giải quyết ra sao, kiểm chứng và học được gì.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao nên nói được điểm yếu của project?</summary>

Cho thấy mình hiểu giới hạn và biết hướng cải tiến. Ví dụ "chưa có thanh toán thật, nếu làm tiếp em sẽ thêm idempotency key". Nói vậy đáng tin hơn là "project không có điểm yếu".

</details>

<details>
<summary><b>Câu 30:</b> Bước tiếp theo sau project này nên làm gì?</summary>

Làm lại với một đề khác, hoặc nâng cấp từng tính năng như thanh toán, upload, cache. Song song, học tiếp [phần Spring Core](../core/01-constructor-injection.md) để hiểu Spring làm việc bên trong ra sao.

</details>

---

| [« Bài 14: Theo dõi và triển khai](./14-monitoring-and-deployment.md) | [Về đầu trang](#bài-15-project-hoàn-chỉnh-từ-a-đến-z-complete-project-bookstore-api) | [Phần Spring Core, bài 1: Constructor Injection »](../core/01-constructor-injection.md) |
| :--- | :---: | ---: |
