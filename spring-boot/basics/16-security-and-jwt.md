# Bài 16: Đăng nhập, phân quyền và JWT (Security and JWT)

> **Spring Boot · Căn bản · Bài 16/20**
>
> Lúc này ai biết địa chỉ cũng sửa được giá, xem được đơn của người khác, đọc được doanh thu. Bài này xây ba thứ: **đăng ký** (cất mật khẩu sao cho chính mình cũng không đọc được), **đăng nhập** (phát cho khách một chiếc vòng tay có đóng dấu, gọi là JWT), và **phân quyền** (vòng tay nào mở được cửa nào). Spring Security nổi tiếng khó, nhưng nhìn nó như một chuỗi filter thì mọi thứ vào đúng chỗ.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt xác thực và phân quyền, 401 và 403
- [x] Hiểu Spring Security là một chuỗi filter
- [x] Lưu mật khẩu bằng BCrypt, biết vì sao không mã hóa mà phải băm
- [x] Phát và kiểm tra JWT, đọc được bên trong nó có gì
- [x] Khóa API theo vai trò, và theo **chủ sở hữu**
- [x] Tránh những lỗ hổng người mới hay để lại

**Bản đồ bài học:**

```mermaid
mindmap
  root((Bảo mật))
    Hai câu hỏi
      Bạn là ai 401
      Bạn được làm gì 403
    Mật khẩu
      Băm một chiều
      Muối
      BCrypt
    JWT
      Ba phần
      Ký chứ không giấu
      Hết hạn
    Phân quyền
      Theo đường dẫn
      Theo vai trò
      Theo chủ đơn
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Lấy token của mình, dán vào phần giải mã ở mục 4.2 mà đọc. Thấy được bên trong thì hết sợ, và cũng biết vì sao không được nhét mật khẩu vào đó.
> 2. Sau mỗi bước, thử làm kẻ xấu: không token, token hết hạn, token của người khác, sửa một chữ trong token.
> 3. Khi dạy, dùng vòng tay của khu vui chơi: có đóng dấu, có ngày, có màu theo hạng vé. Người gác cửa chỉ nhìn vòng, không gọi điện hỏi quầy vé.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 6: HTTP](./06-http-and-rest.md), [Bài 15: Filter](./15-filters-and-aop.md).
>
> **Về kết quả trong bài:** mọi lệnh và mọi kết quả đều chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21, MySQL 8. Spring Security 7.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, project đang ở đâu](#trước-khi-bắt-đầu)**

1. [Hai câu hỏi](#1-hai-câu-hỏi)
2. [Spring Security làm việc thế nào?](#2-spring-security-làm-việc-thế-nào)
3. [Mật khẩu: cất mà chính mình cũng không đọc được](#3-mật-khẩu-cất-mà-chính-mình-cũng-không-đọc-được)
4. [JWT: vòng tay tự kể chuyện](#4-jwt-vòng-tay-tự-kể-chuyện)
5. [Thực hành: đăng ký và đăng nhập](#5-thực-hành-đăng-ký-và-đăng-nhập)
6. [Thực hành: đơn hàng có chủ](#6-thực-hành-đơn-hàng-có-chủ)
7. [Danh sách kiểm tra bảo mật](#7-danh-sách-kiểm-tra-bảo-mật)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Cửa hàng của An mở khu vui chơi. Lúc đầu, mỗi lần khách muốn chơi trò gì đều phải quay ra quầy đọc tên và mật khẩu. Quầy lật sổ kiểm tra, xếp hàng dài.

An đổi cách. Khách đọc mật khẩu **một lần** ở quầy. Đúng thì được đeo một **vòng tay**: ghi số khách, màu vàng cho nhân viên, màu xanh cho khách, ghi giờ hết hạn, và **đóng dấu nổi** mà chỉ quầy có khuôn. Từ đó, người gác mỗi cửa chỉ nhìn vòng tay: dấu thật không, còn hạn không, màu này có được vào không.

Có kẻ lấy bút sửa màu xanh thành vàng. Dấu nổi đè lên màu, sửa là lộ.

![Quầy phát vòng tay sau khi kiểm tra mật khẩu, người gác cửa chỉ nhìn dấu, hạn và màu trên vòng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-16-story.png)

Vòng tay là **JWT**. Khuôn dấu là **khóa bí mật** của máy chủ. Người gác là **chuỗi filter của Spring Security**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Authentication** (xác thực) | Trả lời "bạn là ai?" | Kiểm tra mật khẩu ở quầy |
| **Authorization** (phân quyền) | Trả lời "bạn được làm gì?" | Màu vòng tay mở được cửa nào |
| **Hash** (băm) | Biến dữ liệu thành một chuỗi không dịch ngược được | Xay thịt: từ miếng ra thịt xay thì được, ngược lại thì không |
| **Salt** (muối) | Chuỗi ngẫu nhiên trộn vào trước khi băm | Mỗi mẻ thịt cho một gia vị khác nhau |
| **Token** | Mẩu thông tin chứng minh đã đăng nhập | Vòng tay |
| **JWT** | Token tự chứa thông tin và có chữ ký | Vòng tay có ghi chữ và dấu nổi |
| **Claim** | Một mẩu thông tin trong JWT | Từng dòng chữ trên vòng |
| **Principal** | Người đang gọi, sau khi đã xác thực | Người đeo vòng |

### Project đang ở đâu?

| | |
| :--- | :--- |
| **Trước bài này** | Ai cũng làm được mọi thứ |
| **Sau bài này** | Có tài khoản, khách chỉ thấy đơn của mình, quản lý mới được sửa hàng và xem doanh thu |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 5 | Có đăng ký, đăng nhập, khóa được API |
| **Lần hai** | 4, 6 | Hiểu JWT, phân quyền theo chủ đơn |
| **Khi ôn phỏng vấn** | 2, 4, 7, 8 | Trả lời câu hỏi về băm mật khẩu, JWT, chuỗi filter |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành).

---

## 1. Hai câu hỏi

| | Xác thực | Phân quyền |
| :--- | :--- | :--- |
| Câu hỏi | Bạn là ai? | Bạn được làm việc này không? |
| Trả lời "không" bằng | **401** Unauthorized | **403** Forbidden |
| Khách nên làm gì | Đăng nhập, hoặc đăng nhập lại | Thôi, đăng nhập lại cũng vô ích |
| Xảy ra | Trước | Sau |

(Cái tên 401 *Unauthorized* đặt không khéo, ý nó là *unauthenticated*. Cả thế giới lỡ dùng rồi.)

Trong cửa hàng có hai vai trò: `CUSTOMER` và `ADMIN`. Nhưng vai trò chưa đủ. Bình và Chi cùng là `CUSTOMER`, mà Bình **không được** xem đơn của Chi. Đó là phân quyền theo **chủ sở hữu**, và là chỗ nhiều ứng dụng thật bị lộ dữ liệu nhất.

---

## 2. Spring Security làm việc thế nào?

### 2.1. Chỉ là một chuỗi filter

Bạn đã biết filter từ bài 15. Spring Security là **một filter** đứng trước ứng dụng, bên trong nó có một chuỗi filter con, mỗi cái một việc:

```mermaid
flowchart TD
    K["Request"] --> L["RequestLogFilter<br/>(của ta, bài 15)"]
    L --> S
    subgraph S["Chuỗi filter của Spring Security"]
        direction TB
        A["Đọc token trong header<br/>BearerTokenAuthenticationFilter"] --> B["Token đúng thì ghi vào<br/>SecurityContext: đây là khách số 2"]
        B --> C["AuthorizationFilter<br/>đường dẫn này có cho người này vào không?"]
    end
    S --> D["DispatcherServlet, controller"]
    A -. "token sai" .-> E["401"]
    C -. "chưa đăng nhập" .-> E
    C -. "không đủ quyền" .-> F["403"]
```

Mọi thứ khó hiểu của Spring Security đều quy về hai câu: **filter nào**, và **ai đang nằm trong `SecurityContext`**.

### 2.2. Thêm vào là khóa hết

Thêm starter:

Trong `pom.xml`, thêm vào cuối nhóm `dependencies`:

```xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security-oauth2-resource-server</artifactId>
        </dependency>
```

Tên dài, nhưng nó gồm Spring Security và phần đọc JWT. Chưa viết gì thêm, chạy thử:

```http
GET http://localhost:8080/api/products
```

**Trả về `401 Unauthorized`:**

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Basic realm="Realm", charset="UTF-8"

```

Đang chạy ngon bỗng dưng mọi API đều 401. Đây là chủ ý: **mặc định là khóa**, muốn mở gì thì phải nói ra. Quên mở thì khách kêu, bạn biết ngay. Còn nếu mặc định là mở, quên khóa thì không ai kêu cả, cho tới khi quá muộn.

---

## 3. Mật khẩu: cất mà chính mình cũng không đọc được

### 3.1. Vì sao không lưu thẳng, cũng không mã hóa?

Database của các công ty lớn bị lộ là chuyện có thật và xảy ra thường xuyên. Hãy thiết kế với giả định: **một ngày nào đó người ngoài sẽ đọc được bảng `users` của bạn.**

| Cách lưu | Khi lộ database |
| :--- | :--- |
| Lưu thẳng `binh123` | Mất hết. Tệ hơn, khách dùng chung mật khẩu đó cho cả email và ngân hàng |
| Mã hóa (dịch ngược được bằng khóa) | Khóa nằm trên cùng máy chủ, thường lộ theo |
| Băm nhanh, như SHA-256 | Máy tính thử được hàng tỉ mật khẩu mỗi giây |
| **Băm chậm có muối: BCrypt** | Mỗi lần thử tốn vài chục mili giây, dò từng người một, rất nản |

Băm là một chiều. Vậy lúc đăng nhập kiểm tra thế nào? **Băm lại** mật khẩu vừa gõ rồi so hai chuỗi.

### 3.2. Nhìn thử BCrypt

```java
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;

public class Main {

    public static void main(String[] args) {
        BCryptPasswordEncoder encoder = new BCryptPasswordEncoder();
        String first = encoder.encode("binh1234");
        String second = encoder.encode("binh1234");             // cùng một mật khẩu
        System.out.println(first.length() + " ký tự, bắt đầu bằng " + first.substring(0, 7));
        System.out.println("hai lần băm giống nhau? " + first.equals(second));
        System.out.println("khớp với chuỗi thứ nhất? " + encoder.matches("binh1234", first));
        System.out.println("khớp với chuỗi thứ hai?  " + encoder.matches("binh1234", second));
        System.out.println("gõ sai thì sao?          " + encoder.matches("binh12345", first));
    }
}
```

**Kết quả:**

```text
60 ký tự, bắt đầu bằng $2a$10$
hai lần băm giống nhau? false
khớp với chuỗi thứ nhất? true
khớp với chuỗi thứ hai?  true
gõ sai thì sao?          false
```

Cùng một mật khẩu mà băm ra hai chuỗi khác nhau, vì mỗi lần có một **muối** ngẫu nhiên, và muối được ghi luôn vào trong chuỗi. Nhờ vậy hai người trùng mật khẩu cũng không ai biết, và bảng tra sẵn của kẻ xấu thành vô dụng. Số `10` trong `$2a$10$` là độ chậm: tăng một là chậm gấp đôi.

---

## 4. JWT: vòng tay tự kể chuyện

### 4.1. Hai cách nhớ khách

HTTP không nhớ gì ([bài 6](./06-http-and-rest.md)). Có hai cách để nhận ra khách ở request sau:

| | Session | JWT |
| :--- | :--- | :--- |
| Máy chủ giữ | Một bảng "mã phiên này là ai" | Không giữ gì, chỉ giữ khóa ký |
| Khách giữ | Một mã vô nghĩa trong cookie | Token chứa sẵn thông tin |
| Nhiều máy chủ | Phải dùng chung bảng phiên | Máy nào cũng tự kiểm tra được |
| Đăng xuất ngay lập tức | Dễ, xóa phiên | **Khó**, token còn sống tới lúc hết hạn |
| Hợp với | Trang web truyền thống | API cho web, điện thoại, nhiều dịch vụ |

Ta chọn JWT vì cửa hàng là một API. Đó là một lựa chọn có cái giá của nó, không phải lúc nào cũng tốt hơn session.

### 4.2. Bên trong có gì?

Một JWT gồm ba phần, cách nhau bằng dấu chấm:

![Ba khúc của JWT: đầu ghi thuật toán, thân ghi thông tin, chữ ký tính từ hai khúc kia cộng khóa bí mật](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/shop-16-jwt.png)

Tự làm một cái bằng Java thuần để thấy không có gì bí ẩn:

```java
import java.util.Base64;
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;

public class Main {

    static final Base64.Encoder ENC = Base64.getUrlEncoder().withoutPadding();
    static final Base64.Decoder DEC = Base64.getUrlDecoder();

    static String sign(String text, String secret) throws Exception {
        Mac mac = Mac.getInstance("HmacSHA256");
        mac.init(new SecretKeySpec(secret.getBytes(), "HmacSHA256"));
        return ENC.encodeToString(mac.doFinal(text.getBytes()));
    }

    static boolean valid(String token, String secret) throws Exception {
        String[] p = token.split("\\.");
        return sign(p[0] + "." + p[1], secret).equals(p[2]);    // tính lại chữ ký rồi so
    }

    public static void main(String[] args) throws Exception {
        String secret = "khoa-bi-mat-chi-may-chu-biet-32-ky-tu";
        String header = ENC.encodeToString("{\"alg\":\"HS256\"}".getBytes());
        String body = ENC.encodeToString("{\"sub\":\"2\",\"role\":\"CUSTOMER\"}".getBytes());
        String token = header + "." + body + "." + sign(header + "." + body, secret);
        System.out.println("token:   " + token);
        System.out.println("hợp lệ?  " + valid(token, secret));

        System.out.println("ai cũng đọc được: " + new String(DEC.decode(token.split("\\.")[1])));

        String fakeBody = ENC.encodeToString("{\"sub\":\"2\",\"role\":\"ADMIN\"}".getBytes());
        String fake = header + "." + fakeBody + "." + token.split("\\.")[2];    // sửa thân, giữ chữ ký cũ
        System.out.println("sửa thành ADMIN, hợp lệ? " + valid(fake, secret));
    }
}
```

**Kết quả:**

```text
token:   eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIyIiwicm9sZSI6IkNVU1RPTUVSIn0.HtuZm9aTlZpKf1dfo7MxiEZd0dtjCZR0scMBZvmh-JY
hợp lệ?  true
ai cũng đọc được: {"sub":"2","role":"CUSTOMER"}
sửa thành ADMIN, hợp lệ? false
```

Hai điều phải khắc vào đầu:

1. **JWT được ký, không được giấu.** Phần thân chỉ là Base64, ai cầm token cũng đọc được. Không bao giờ để mật khẩu hay thông tin riêng tư vào đó.
2. **Không sửa được nếu không có khóa.** Đổi một chữ là chữ ký không khớp. Vậy nên cả hệ thống nằm ở **một** điều: khóa bí mật không được lộ.

---

## 5. Thực hành: đăng ký và đăng nhập

### 5.1. Bước 1: bảng người dùng

**Tạo file** `src/main/resources/db/migration/V6__create_users.sql`:

```sql
CREATE TABLE users (
    id            BIGINT       NOT NULL AUTO_INCREMENT PRIMARY KEY,
    email         VARCHAR(200) NOT NULL,
    name          VARCHAR(100) NOT NULL,
    password_hash VARCHAR(100) NOT NULL,
    role          VARCHAR(20)  NOT NULL,
    created_at    DATETIME     NOT NULL,
    CONSTRAINT uk_users_email UNIQUE (email)
);

-- Đơn đặt trước khi có tài khoản thì không có chủ: cho phép để trống
ALTER TABLE orders
    ADD COLUMN user_id BIGINT,
    ADD CONSTRAINT fk_orders_user FOREIGN KEY (user_id) REFERENCES users (id);
```

### 5.2. Bước 2: thư viện và entity

Trong `pom.xml`, thêm starter đã nói ở mục 2.2:

```xml
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-security-oauth2-resource-server</artifactId>
        </dependency>
```

Tạo package `user`:

**Tạo file** `src/main/java/com/example/shop/user/Role.java`:

```java
package com.example.shop.user;

public enum Role {
    CUSTOMER, ADMIN
}
```

**Tạo file** `src/main/java/com/example/shop/user/User.java`:

```java
package com.example.shop.user;

import java.time.LocalDateTime;

import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import org.hibernate.annotations.JdbcTypeCode;
import org.hibernate.type.SqlTypes;

@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String email;
    private String name;
    private String passwordHash;                                // tên nói rõ: đây KHÔNG phải mật khẩu

    @Enumerated(EnumType.STRING)
    @JdbcTypeCode(SqlTypes.VARCHAR)
    private Role role;

    private LocalDateTime createdAt;

    protected User() {
    }

    public User(String email, String name, String passwordHash, Role role, LocalDateTime createdAt) {
        this.email = email;
        this.name = name;
        this.passwordHash = passwordHash;
        this.role = role;
        this.createdAt = createdAt;
    }

    public Long getId() {
        return id;
    }

    public String getEmail() {
        return email;
    }

    public String getName() {
        return name;
    }

    public String getPasswordHash() {
        return passwordHash;
    }

    public Role getRole() {
        return role;
    }
}
```

**Tạo file** `src/main/java/com/example/shop/user/UserRepository.java`:

```java
package com.example.shop.user;

import java.util.Optional;

import org.springframework.data.jpa.repository.JpaRepository;

public interface UserRepository extends JpaRepository<User, Long> {

    Optional<User> findByEmail(String email);

    boolean existsByEmail(String email);
}
```

### 5.3. Bước 3: khóa ký nằm trong cấu hình

Trong `ShopProperties.java`, thay:

```java
                             @DefaultValue("200ms") Duration slowCall) {        // shop.slow-call: 200ms, 1s, 2m...
```

thành:

```java
                             @DefaultValue("200ms") Duration slowCall,          // shop.slow-call: 200ms, 1s, 2m...
                             @Valid @NotNull Jwt jwt) {

    public record Jwt(
            @NotBlank @Size(min = 32) String secret,            // shop.jwt.secret, tối thiểu 32 ký tự
            @DefaultValue("2h") Duration ttl) {                 // shop.jwt.ttl, vòng tay sống bao lâu
    }
```

Cần import thêm: `jakarta.validation.constraints.NotNull`, `jakarta.validation.constraints.Size`.

Thêm vào `application.yml`, ngay sau dòng `slogan: Bàn phím, chuột, tai nghe`:

```yaml
  jwt:
    secret: ${JWT_SECRET:}        # không có giá trị mặc định: thiếu là không khởi động
    ttl: 2h
```

Khóa cho máy mình thì để trong `application-dev.yml`, thêm vào cuối file:

```yaml
shop:
  jwt:
    secret: khoa-chi-dung-tren-may-minh-khong-dem-di-dau-ca
```

Tại sao cấu hình chung không có giá trị mặc định? Vì khóa mặc định nằm trong Git thì **ai đọc được code cũng tự phát được vòng tay ADMIN**. Thiếu khóa thì ứng dụng không chịu chạy (`@NotBlank` ở trên), còn hơn chạy với một khóa ai cũng biết.

### 5.4. Bước 4: phát token

**Tạo file** `src/main/java/com/example/shop/security/TokenService.java`:

```java
package com.example.shop.security;

import java.time.Clock;
import java.time.Instant;

import com.example.shop.common.ShopProperties;
import com.example.shop.user.User;
import org.springframework.security.oauth2.jose.jws.MacAlgorithm;
import org.springframework.security.oauth2.jwt.JwsHeader;
import org.springframework.security.oauth2.jwt.JwtClaimsSet;
import org.springframework.security.oauth2.jwt.JwtEncoder;
import org.springframework.security.oauth2.jwt.JwtEncoderParameters;
import org.springframework.stereotype.Service;

@Service
public class TokenService {

    private final JwtEncoder encoder;
    private final ShopProperties.Jwt config;
    private final Clock clock;

    public TokenService(JwtEncoder encoder, ShopProperties properties, Clock clock) {
        this.encoder = encoder;
        this.config = properties.jwt();
        this.clock = clock;
    }

    public String issue(User user) {
        Instant now = clock.instant();
        JwtClaimsSet claims = JwtClaimsSet.builder()
                .subject(user.getId().toString())               // sub: vòng này của ai
                .claim("name", user.getName())
                .claim("role", user.getRole().name())
                .issuedAt(now)                                  // iat: phát lúc nào
                .expiresAt(now.plus(config.ttl()))              // exp: hết hạn lúc nào
                .build();
        JwsHeader header = JwsHeader.with(MacAlgorithm.HS256).build();
        return encoder.encode(JwtEncoderParameters.from(header, claims)).getTokenValue();
    }
}
```

### 5.5. Bước 5: cấu hình bảo mật

Đây là file quan trọng nhất của bài:

**Tạo file** `src/main/java/com/example/shop/security/SecurityConfig.java`:

```java
package com.example.shop.security;

import java.nio.charset.StandardCharsets;
import java.util.List;

import javax.crypto.SecretKey;
import javax.crypto.spec.SecretKeySpec;

import com.example.shop.common.ShopProperties;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.oauth2.jwt.JwtDecoder;
import org.springframework.security.oauth2.jwt.JwtEncoder;
import org.springframework.security.oauth2.jwt.NimbusJwtDecoder;
import org.springframework.security.oauth2.jwt.NimbusJwtEncoder;
import org.springframework.security.oauth2.server.resource.authentication.JwtAuthenticationConverter;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.web.servlet.HandlerExceptionResolver;

@Configuration
public class SecurityConfig {

    @Bean
    SecurityFilterChain apiSecurity(HttpSecurity http, JwtAuthenticationConverter roles,
            @Qualifier("handlerExceptionResolver") HandlerExceptionResolver errors) throws Exception {
        return http
                .csrf(csrf -> csrf.disable())                                               // (1)
                .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))   // (2)
                .authorizeHttpRequests(auth -> auth                                         // (3) xét từ trên xuống
                        .requestMatchers("/api/auth/**").permitAll()
                        .requestMatchers(HttpMethod.GET, "/api/products/**", "/api/categories/**",
                                "/api/shipping/**", "/api/info").permitAll()
                        .requestMatchers(HttpMethod.POST, "/api/checkout/preview").permitAll()
                        .requestMatchers("/api/products/**", "/api/admin/**", "/api/reports/**").hasRole("ADMIN")
                        .requestMatchers(HttpMethod.PATCH, "/api/orders/*/status").hasRole("ADMIN")
                        .requestMatchers("/api/**").authenticated()                         // còn lại: phải đăng nhập
                        .anyRequest().permitAll())                                          // trang web, ảnh (bài 18)
                .oauth2ResourceServer(o -> o                                                // (4) đọc vòng tay
                        .jwt(jwt -> jwt.jwtAuthenticationConverter(roles))
                        .authenticationEntryPoint((req, res, ex) -> errors.resolveException(req, res, null, ex))
                        .accessDeniedHandler((req, res, ex) -> errors.resolveException(req, res, null, ex)))
                .exceptionHandling(e -> e                                                   // (5) 401, 403 cùng một khuôn
                        .authenticationEntryPoint((req, res, ex) -> errors.resolveException(req, res, null, ex))
                        .accessDeniedHandler((req, res, ex) -> errors.resolveException(req, res, null, ex)))
                .build();
    }

    @Bean
    PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    SecretKey jwtKey(ShopProperties properties) {                                           // khuôn dấu
        return new SecretKeySpec(properties.jwt().secret().getBytes(StandardCharsets.UTF_8), "HmacSHA256");
    }

    @Bean
    JwtEncoder jwtEncoder(SecretKey jwtKey) {                                               // đóng dấu
        return NimbusJwtEncoder.withSecretKey(jwtKey).build();
    }

    @Bean
    JwtDecoder jwtDecoder(SecretKey jwtKey) {                                               // soi dấu, soi hạn
        return NimbusJwtDecoder.withSecretKey(jwtKey).build();
    }

    @Bean
    JwtAuthenticationConverter roles() {                                                    // "role":"ADMIN" thành ROLE_ADMIN
        JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(
                jwt -> List.of(new SimpleGrantedAuthority("ROLE_" + jwt.getClaimAsString("role"))));
        return converter;
    }
}
```

| Số | Giải thích |
| :---: | :--- |
| 1 | **CSRF** là kiểu tấn công lợi dụng việc trình duyệt **tự gửi kèm cookie**. Ta không dùng cookie để đăng nhập, token phải tự tay gắn vào header, nên không cần lớp chống này. Dùng cookie thì **phải** bật lại |
| 2 | Máy chủ không tạo phiên nào. Mỗi request tự chứng minh mình là ai |
| 3 | Xét **từ trên xuống, dòng đầu tiên khớp thì dừng**. Vì vậy luật cụ thể đứng trước, luật chung đứng sau |
| 4 | Bật filter đọc header `Authorization: Bearer <token>`, kiểm tra chữ ký và hạn |
| 5 | Lỗi xảy ra trong filter thì `@RestControllerAdvice` không thấy (bài 15). Ta **chuyển** nó cho bộ xử lý lỗi của Spring MVC để mọi câu trả lời cùng một khuôn |

`hasRole("ADMIN")` thật ra tìm quyền tên `ROLE_ADMIN`. Tiền tố đó là quy ước cũ của Spring Security, và là lý do phải tự ghép chuỗi ở cuối file.

Thêm hai handler vào `ApiExceptionHandler`:

```java
    @ExceptionHandler(AuthenticationException.class)                        // không có token, token sai, hết hạn
    ProblemDetail unauthenticated(AuthenticationException ex) {
        return problem(HttpStatus.UNAUTHORIZED, "Chưa đăng nhập", "Bạn cần đăng nhập để làm việc này");
    }

    @ExceptionHandler(AccessDeniedException.class)                          // biết là ai, nhưng không đủ quyền
    ProblemDetail forbidden(AccessDeniedException ex) {
        return problem(HttpStatus.FORBIDDEN, "Không có quyền", "Tài khoản của bạn không được làm việc này");
    }
```

Cần import thêm: `org.springframework.security.access.AccessDeniedException`, `org.springframework.security.core.AuthenticationException`.

### 5.6. Bước 6: service và controller

**Tạo file** `src/main/java/com/example/shop/user/AuthService.java`:

```java
package com.example.shop.user;

import java.time.Clock;
import java.time.LocalDateTime;
import java.time.temporal.ChronoUnit;
import java.util.Locale;

import com.example.shop.common.ConflictException;
import com.example.shop.security.TokenService;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@Transactional(readOnly = true)
public class AuthService {

    public record Session(String token, Long userId, String name, Role role) {
    }

    private final UserRepository users;
    private final PasswordEncoder passwords;
    private final TokenService tokens;
    private final Clock clock;

    public AuthService(UserRepository users, PasswordEncoder passwords, TokenService tokens, Clock clock) {
        this.users = users;
        this.passwords = passwords;
        this.tokens = tokens;
        this.clock = clock;
    }

    @Transactional
    public Session register(String email, String name, String password) {
        return open(createUser(email, name, password, Role.CUSTOMER));      // vai trò do MÌNH quyết, không phải khách
    }

    @Transactional
    public User createUser(String email, String name, String password, Role role) {
        String normalized = normalize(email);
        if (users.existsByEmail(normalized)) {
            throw new ConflictException("Email này đã có tài khoản");
        }
        return users.save(new User(normalized, name.strip(), passwords.encode(password), role,
                LocalDateTime.now(clock).truncatedTo(ChronoUnit.SECONDS)));
    }

    public Session login(String email, String password) {
        User user = users.findByEmail(normalize(email))
                .filter(u -> passwords.matches(password, u.getPasswordHash()))
                .orElseThrow(BadLoginException::new);           // sai email hay sai mật khẩu: nói y như nhau
        return open(user);
    }

    private Session open(User user) {
        return new Session(tokens.issue(user), user.getId(), user.getName(), user.getRole());
    }

    private static String normalize(String email) {             // Binh@Shop.vn và binh@shop.vn là một người
        return email.strip().toLowerCase(Locale.ROOT);
    }
}
```

**Tạo file** `src/main/java/com/example/shop/user/BadLoginException.java`:

```java
package com.example.shop.user;

/** Cố tình không nói rõ sai cái nào. */
public class BadLoginException extends RuntimeException {

    public BadLoginException() {
        super("Email hoặc mật khẩu không đúng");
    }
}
```

Thêm vào `ApiExceptionHandler.java`, ngay trước `@ExceptionHandler(AuthenticationException.class)`:

```java
    @ExceptionHandler(BadLoginException.class)
    ProblemDetail badLogin(BadLoginException ex) {
        return problem(HttpStatus.UNAUTHORIZED, "Đăng nhập không thành công", ex.getMessage());
    }
```

Cần import thêm: `com.example.shop.user.BadLoginException`.

**Tạo file** `src/main/java/com/example/shop/user/AuthController.java`:

```java
package com.example.shop.user;

import com.example.shop.user.AuthService.Session;
import jakarta.validation.Valid;
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/auth")
public class AuthController {

    private final AuthService service;

    public AuthController(AuthService service) {
        this.service = service;
    }

    record RegisterRequest(
            @NotBlank(message = "Phải có email") @Email(message = "Email không đúng dạng") @Size(max = 200) String email,
            @NotBlank(message = "Phải có tên") @Size(max = 100) String name,
            @NotBlank(message = "Phải có mật khẩu")
            @Size(min = 8, max = 72, message = "Mật khẩu dài từ {min} tới {max} ký tự") String password) {
    }

    record LoginRequest(@NotBlank(message = "Phải có email") String email,
                        @NotBlank(message = "Phải có mật khẩu") String password) {
    }

    @PostMapping("/register")
    @ResponseStatus(HttpStatus.CREATED)
    public Session register(@Valid @RequestBody RegisterRequest request) {
        return service.register(request.email(), request.name(), request.password());
    }

    @PostMapping("/login")
    public Session login(@Valid @RequestBody LoginRequest request) {
        return service.login(request.email(), request.password());
    }
}
```

`RegisterRequest` **không có** trường `role`. Có người thử gửi `"role": "ADMIN"` thì Jackson bỏ qua, vì không có chỗ nào để điền vào. Mật khẩu tối đa 72 ký tự vì BCrypt chỉ nhận tới 72 byte.

### 5.7. Bước 7: tài khoản quản lý đầu tiên

Trong `SampleData`, tạo sẵn hai tài khoản để thử (chỉ với profile `dev`):

Trong `SampleData.java`, thay:

```java
    private final ProductService products;
    private final ProductRepository repository;

    public SampleData(ProductService products, ProductRepository repository) {
        this.products = products;
        this.repository = repository;
    }

    @Override
    public void run(ApplicationArguments args) {
```

thành:

```java
    private final ProductService products;
    private final ProductRepository repository;
    private final AuthService auth;
    private final UserRepository users;

    public SampleData(ProductService products, ProductRepository repository, AuthService auth, UserRepository users) {
        this.products = products;
        this.repository = repository;
        this.auth = auth;
        this.users = users;
    }

    @Override
    public void run(ApplicationArguments args) {
        if (users.count() == 0) {
            auth.createUser("an@shop.vn", "An", "quanly123", Role.ADMIN);
            auth.createUser("binh@shop.vn", "Bình", "binh1234", Role.CUSTOMER);
        }
```

Cần import thêm: `com.example.shop.user.AuthService`, `com.example.shop.user.Role`, `com.example.shop.user.UserRepository`.

Trên máy chủ thật thì sao? Đăng ký như khách bình thường, rồi nâng quyền bằng tay một lần: `UPDATE users SET role = 'ADMIN' WHERE email = '...'`. Không bao giờ làm một API "tự nhận quyền quản lý".

### 5.8. Bước 8: thử

```http
POST http://localhost:8080/api/auth/register
Content-Type: application/json

{ "email": "Chi@Shop.vn", "name": "Chi", "password": "chi12345", "role": "ADMIN" }
```

**Trả về `201 Created`:**

```json
{
  "token": "eyJraWQiOiJQalp5OENiYktjcy1mbFFXX1FUQXhOc1hTTER1Y0R3VWtBTHhqUTV6T1pjIiwiYWxnIjoiSFMyNTYifQ.eyJuYW1lIjoiQ2hpIiwic3ViIjoiMyIsInJvbGUiOiJDVVNUT01FUiIsImV4cCI6MTc5ODQwNTY3MywiaWF0IjoxNzk4Mzk4NDczfQ.KjWXyBCqFPXjevU3YEfobx2w7O3DpoDmrWV6YJDdueg",
  "userId": 3,
  "name": "Chi",
  "role": "CUSTOMER"
}
```

Chi vẫn chỉ là `CUSTOMER`. Trong database:

```sql
SELECT id, email, role, LEFT(password_hash, 29) AS salt_part, LENGTH(password_hash) AS len FROM users;
```

**Kết quả:**

```text
+----+--------------+----------+-------------------------------+-----+
| id | email        | role     | salt_part                     | len |
+----+--------------+----------+-------------------------------+-----+
|  1 | an@shop.vn   | ADMIN    | $2a$10$YuKUfx5lDmEefeeGXZzIrO |  60 |
|  2 | binh@shop.vn | CUSTOMER | $2a$10$oH6AFeK9mEfk6BJqy0sWne |  60 |
|  3 | chi@shop.vn  | CUSTOMER | $2a$10$CtNwKTtQwJVnci.UTdS8Fe |  60 |
+----+--------------+----------+-------------------------------+-----+
```

```http
POST http://localhost:8080/api/auth/login
Content-Type: application/json

{ "email": "chi@shop.vn", "password": "sai-be-bet" }
```

**Trả về `401 Unauthorized`:**

```json
{"detail": "Email hoặc mật khẩu không đúng", "status": 401, "title": "Đăng nhập không thành công"}
```

An đăng nhập (kết quả tương tự, `role` là `ADMIN`):

Giờ thử các cửa. Không có token:

```http
GET http://localhost:8080/api/orders
```

**Trả về `401 Unauthorized`:**

```json
{"detail": "Bạn cần đăng nhập để làm việc này", "status": 401, "title": "Chưa đăng nhập"}
```

Có token của Chi, nhưng muốn xem doanh thu. Token gửi trong header `Authorization`, có chữ `Bearer` đứng trước (ở đây viết tắt, token thật dài hơn 200 ký tự):

```http
GET http://localhost:8080/api/reports/revenue
Authorization: Bearer eyJraWQiOiJQalp5OENi...JDdueg
```

**Trả về `403 Forbidden`:**

```json
{"detail": "Tài khoản của bạn không được làm việc này", "status": 403, "title": "Không có quyền"}
```

Cùng request đó với token của An:

Trả về `200` với báo cáo đầy đủ. Còn token bị sửa một ký tự:

```http
GET http://localhost:8080/api/reports/revenue
Authorization: Bearer eyJraWQiOiJQalp5OENi...OAAAAA
```

**Trả về `401 Unauthorized`:**

```json
{"detail": "Bạn cần đăng nhập để làm việc này", "status": 401, "title": "Chưa đăng nhập"}
```

Còn nếu quên khóa ký? Chạy thử không có profile `dev` và không đặt `JWT_SECRET`:

```text
    Property: shop.jwt.secret
    Reason: must not be blank
    Property: shop.jwt.secret
    Reason: size must be between 32 and 2147483647
```

Không chịu khởi động, đúng như ta muốn.

> **Trong Postman:** tab **Authorization**, chọn **Bearer Token**, dán token. Tiện hơn: lưu token vào biến của Collection rồi đặt Authorization cho cả Collection.

---

## 6. Thực hành: đơn hàng có chủ

### 6.1. Lấy người đang gọi

Sau khi filter kiểm tra xong, thông tin trên vòng tay nằm trong `SecurityContext`. Controller xin bằng `@AuthenticationPrincipal`:

```java
@GetMapping("/me")
public String me(@AuthenticationPrincipal Jwt jwt) {
    return jwt.getSubject();                    // "3"
}
```

Mã khách lấy **từ token**, không bao giờ lấy từ tham số khách gửi lên. `GET /api/orders?userId=5` là một lỗ hổng.

### 6.2. Entity và repository

Trong `Order.java`, thay:

```java
    private String customerName;
    private String phone;
```

thành:

```java
    @ManyToOne(fetch = FetchType.LAZY)                          // chủ đơn
    @JoinColumn(name = "user_id")
    private User user;

    private String customerName;                                // người nhận, có thể khác chủ đơn
    private String phone;
```

Cần import thêm: `com.example.shop.user.User`, `jakarta.persistence.FetchType`, `jakarta.persistence.JoinColumn`, `jakarta.persistence.ManyToOne`.

Trong `Order.java`, thay:

```java
    public Order(String customerName, String phone, String address, LocalDateTime createdAt) {
```

thành:

```java
    public Order(User user, String customerName, String phone, String address, LocalDateTime createdAt) {
        this.user = user;
```

Thêm vào `Order.java`, ngay trước `public Long getId()`:

```java
    public boolean belongsTo(Long userId) {
        return user != null && user.getId().equals(userId);
    }
```

Trong `OrderRepository.java`, thay:

```java
    Page<Order> findAllByOrderByIdDesc(Pageable pageable);      // đơn mới nhất đứng trước
```

thành:

```java
    Page<Order> findAllByOrderByIdDesc(Pageable pageable);      // mọi đơn, cho quản lý

    Page<Order> findByUserIdOrderByIdDesc(Long userId, Pageable pageable);      // đơn của một người
```

### 6.3. Người đang gọi, gói thành một object

Service không nên biết JWT là gì. Ta đổi token thành một `record` nhỏ:

**Tạo file** `src/main/java/com/example/shop/security/Caller.java`:

```java
package com.example.shop.security;

import com.example.shop.user.Role;
import org.springframework.security.oauth2.jwt.Jwt;

/** Người đang gọi API, đã được xác thực. */
public record Caller(Long userId, Role role) {

    public static Caller from(Jwt jwt) {
        return new Caller(Long.valueOf(jwt.getSubject()), Role.valueOf(jwt.getClaimAsString("role")));
    }

    public boolean isAdmin() {
        return role == Role.ADMIN;
    }
}
```

### 6.4. Service

Bốn chỗ thay đổi trong `OrderService`. Hàm tạo nhận thêm `UserRepository`:

Trong `OrderService.java`, thay:

```java
    private final Clock clock;

    public OrderService(OrderRepository orders, ProductRepository products, ShippingService shipping, Clock clock) {
        this.orders = orders;
```

thành:

```java
    private final Clock clock;
    private final UserRepository users;

    public OrderService(OrderRepository orders, ProductRepository products, ShippingService shipping, Clock clock,
                        UserRepository users) {
        this.users = users;
        this.orders = orders;
```

Cần import thêm: `com.example.shop.user.UserRepository`.

Trong `OrderService.java`, thay:

```java
    public OrderResponse place(PlaceOrderRequest request) {
        Order order = new Order(request.customerName(), request.phone(), request.address(),
                LocalDateTime.now(clock).truncatedTo(ChronoUnit.SECONDS));
```

thành:

```java
    public OrderResponse place(Caller caller, PlaceOrderRequest request) {
        Order order = new Order(users.getReferenceById(caller.userId()),        // chỉ cần mã, không tốn câu SELECT
                request.customerName(), request.phone(), request.address(),
                LocalDateTime.now(clock).truncatedTo(ChronoUnit.SECONDS));
```

Cần import thêm: `com.example.shop.security.Caller`.

`getReferenceById` trả về đúng "người đóng thế" bạn đã gặp ở bài 11: chỉ biết mã, và mã là tất cả những gì cột `user_id` cần.

Xem danh sách và xem một đơn:

Trong `OrderService.java`, thay:

```java
    @Transactional(readOnly = true)
    public OrderResponse getById(long id) {
        return OrderResponse.from(orders.findWithItemsById(id).orElseThrow(() -> new NotFoundException("đơn hàng", id)));
    }
```

thành:

```java
    @Transactional(readOnly = true)
    public PageResponse<OrderSummary> getMine(Caller caller, int page, int size) {
        return PageResponse.of(orders.findByUserIdOrderByIdDesc(caller.userId(), PageRequest.of(page - 1, size)),
                OrderSummary::from);
    }

    @Transactional(readOnly = true)
    public OrderResponse getById(Caller caller, long id) {
        Order order = orders.findWithItemsById(id)
                .filter(o -> caller.isAdmin() || o.belongsTo(caller.userId()))
                .orElseThrow(() -> new NotFoundException("đơn hàng", id));      // của người khác: coi như không có
        return OrderResponse.from(order);
    }

    @Audited("Hủy đơn")
    @Transactional
    public OrderResponse cancel(Caller caller, long id) {
        Order order = orders.findByIdForUpdate(id)              // khóa TRƯỚC, rồi mới kiểm tra
                .filter(o -> caller.isAdmin() || o.belongsTo(caller.userId()))
                .orElseThrow(() -> new NotFoundException("đơn hàng", id));
        return change(order, OrderStatus.CANCELLED);
    }
```

`cancel` và `changeStatus` làm cùng một việc sau khi đã có đơn, nên tách phần chung ra thành `change`:

Trong `OrderService.java`, thay:

```java
        Order order = orders.findByIdForUpdate(id).orElseThrow(() -> new NotFoundException("đơn hàng", id));
        order.changeStatus(next);                               // sai đường thì ném ConflictException
```

thành:

```java
        return change(orders.findByIdForUpdate(id).orElseThrow(() -> new NotFoundException("đơn hàng", id)), next);
    }

    private OrderResponse change(Order order, OrderStatus next) {       // đơn đưa vào đây phải đang được khóa
        order.changeStatus(next);                               // sai đường thì ném ConflictException
```

Trong `OrderService.java`, thay:

```java
        log.info("Đơn {} chuyển sang {}", id, next);
```

thành:

```java
        log.info("Đơn {} chuyển sang {}", order.getId(), next);
```

> [!WARNING]
> **Một cái bẫy rất kín.** Viết `cancel` theo kiểu "gọi `getById` để kiểm tra chủ đơn, rồi gọi `changeStatus` để khóa và hủy" trông gọn hơn, và **sai**. `getById` đã đặt đơn lên khay với trạng thái `PENDING`. Lúc sau câu `SELECT ... FOR UPDATE` có chờ khóa đàng hoàng, nhưng Hibernate thấy đơn đã có trên khay nên **trả lại bản cũ**, bỏ qua dữ liệu mới vừa đọc. Hai người bấm hủy cùng lúc thì cả hai cùng thấy `PENDING`. Quy tắc: **lần đọc đầu tiên trong transaction phải là lần đọc có khóa.** Bài 19 có một test canh đúng chỗ này.

### 6.5. Controller

Mỗi phương thức cần biết ai đang gọi:

**Sửa file** `src/main/java/com/example/shop/order/OrderController.java`, nội dung đầy đủ:

```java
package com.example.shop.order;

import java.net.URI;

import com.example.shop.common.PageResponse;
import com.example.shop.security.Caller;
import jakarta.validation.Valid;
import jakarta.validation.constraints.Max;
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotNull;
import org.springframework.http.ResponseEntity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class OrderController {

    private final OrderService service;

    public OrderController(OrderService service) {
        this.service = service;
    }

    @PostMapping("/api/orders")
    public ResponseEntity<OrderResponse> place(@AuthenticationPrincipal Jwt jwt,
                                               @Valid @RequestBody PlaceOrderRequest request) {
        OrderResponse order = service.place(Caller.from(jwt), request);
        return ResponseEntity.created(URI.create("/api/orders/" + order.id())).body(order);
    }

    @GetMapping("/api/orders")                                  // đơn của tôi
    public PageResponse<OrderSummary> getMine(@AuthenticationPrincipal Jwt jwt,
                                              @RequestParam(defaultValue = "1") @Min(1) int page,
                                              @RequestParam(defaultValue = "20") @Min(1) @Max(50) int size) {
        return service.getMine(Caller.from(jwt), page, size);
    }

    @GetMapping("/api/orders/{id}")
    public OrderResponse getOne(@AuthenticationPrincipal Jwt jwt, @PathVariable long id) {
        return service.getById(Caller.from(jwt), id);
    }

    @PostMapping("/api/orders/{id}/cancel")
    public OrderResponse cancel(@AuthenticationPrincipal Jwt jwt, @PathVariable long id) {
        return service.cancel(Caller.from(jwt), id);
    }

    @GetMapping("/api/admin/orders")                            // mọi đơn, SecurityConfig chỉ cho ADMIN
    public PageResponse<OrderSummary> getAll(@RequestParam(defaultValue = "1") @Min(1) int page,
                                             @RequestParam(defaultValue = "20") @Min(1) @Max(50) int size) {
        return service.getAll(page, size);
    }

    record StatusRequest(@NotNull(message = "Thiếu trạng thái") OrderStatus status) {
    }

    @PatchMapping("/api/orders/{id}/status")                    // chỉ ADMIN
    public OrderResponse changeStatus(@PathVariable long id, @Valid @RequestBody StatusRequest request) {
        return service.changeStatus(id, request.status());
    }
}
```

### 6.6. Nhật ký biết ai đã làm

Món nợ ở bài 15. `SecurityContextHolder` cho biết người đang gọi ở bất cứ đâu trong cùng thread:

Trong `AuditAspect.java`, thay:

```java
        log.info("{}: {}", audited.value(), Arrays.toString(call.getArgs()));
```

thành:

```java
        Authentication who = SecurityContextHolder.getContext().getAuthentication();
        log.info("[người dùng {}] {}: {}", who == null ? "hệ thống" : who.getName(),
                audited.value(), Arrays.toString(call.getArgs()));
```

Cần import thêm: `org.springframework.security.core.Authentication`, `org.springframework.security.core.context.SecurityContextHolder`.

### 6.7. Thử như một kẻ tò mò

Chi đặt một đơn:

```http
POST http://localhost:8080/api/orders
Authorization: Bearer eyJraWQiOiJQalp5OENi...JDdueg
Content-Type: application/json

{
  "items": [ { "productId": 14, "quantity": 1 }, { "productId": 16, "quantity": 2 } ],
  "shippingMethod": "standard",
  "customerName": "Chi", "phone": "0912345678", "address": "5 Hai Bà Trưng, Quận 3"
}
```

**Trả về `201 Created`:**

```json
{
  "id": 7,
  "status": "PENDING",
  "customerName": "Chi",
  "phone": "0912345678",
  "address": "5 Hai Bà Trưng, Quận 3",
  "items": [
    {"productId": 14, "name": "Lót chuột cỡ lớn", "unitPrice": 150000, "quantity": 1, "amount": 150000},
    {"productId": 16, "name": "Cáp USB-C 1 mét", "unitPrice": 90000, "quantity": 2, "amount": 180000}
  ],
  "shippingMethod": "standard",
  "subtotal": 330000,
  "shippingFee": 30000,
  "total": 360000,
  "createdAt": "2026-12-28T02:08:13"
}
```

Bình thử xem đơn đó bằng token của mình:

```http
GET http://localhost:8080/api/orders/{{order}}
Authorization: Bearer eyJraWQiOiJQalp5OENi...8uIv0Y
```

**Trả về `404 Not Found`:**

```json
{"detail": "Không tìm thấy đơn hàng số 7", "status": 404, "title": "Không tìm thấy"}
```

**404**, không phải 403. Bình không biết được đơn đó có tồn tại hay không. Thử hủy đơn của Chi cũng vậy:

```http
GET http://localhost:8080/api/orders
Authorization: Bearer eyJraWQiOiJQalp5OENi...JDdueg
```

**Trả về `200 OK`:**

```json
{
  "items": [{"id": 7, "status": "PENDING", "customerName": "Chi", "total": 360000, "createdAt": "2026-12-28T02:08:13"}],
  "page": 1,
  "size": 20,
  "totalItems": 1,
  "totalPages": 1
}
```

An xác nhận đơn, xem nhật ký:

```text
INFO  [ce3b9d2c] AUDIT : [người dùng 1] Đổi trạng thái đơn: [7, CONFIRMED]
```

`người dùng 1` là An.

---

## 7. Danh sách kiểm tra bảo mật

| Lỗ hổng | Ta đã làm gì |
| :--- | :--- |
| Lộ mật khẩu khi lộ database | BCrypt |
| Tự phong làm quản lý lúc đăng ký | DTO không có `role`, service tự gán |
| Xem đơn người khác bằng cách đổi số trên địa chỉ (**IDOR**) | Kiểm tra chủ đơn, trả 404 |
| Dò xem email nào có tài khoản | Đăng nhập sai chỉ có một câu trả lời |
| Khóa ký nằm trong Git | Lấy từ biến môi trường, không có mặc định |
| Token sống mãi | Hết hạn sau 2 giờ |
| Quên khóa API mới | `/api/**` mặc định phải đăng nhập |
| Dò mật khẩu bằng máy | **Chưa.** Bài tập 11.3, và [Rate limiting](../../system-design/03-rate-limiting.md) |
| Nghe lén trên đường truyền | **Chưa.** Phải có HTTPS, bài 20 |

**Đăng xuất thế nào?** Trình duyệt xóa token là xong phần nhìn thấy. Nhưng nếu token đã bị chép đi thì nó vẫn sống tới lúc hết hạn. Vì vậy token nên ngắn, đi kèm một *refresh token* thu hồi được. Đó là chủ đề của [Refresh token và đăng xuất](../security/03-refresh-token-and-logout.md).

> Đào sâu: [Bên trong Spring Security](../security/01-security-internals.md), [Đăng nhập bằng form và session](../security/02-form-login-and-sessions.md), [Đăng nhập bằng Google](../security/04-oauth2-login.md).

### Nhìn lại và lưu

```text
src/main/java/com/example/shop/security/
├── Caller.java          # mới, người đang gọi
├── SecurityConfig.java  # mới, luật vào cửa
└── TokenService.java    # mới, phát vòng tay
```

```text
src/main/java/com/example/shop/user/
├── AuthController.java     # mới
├── AuthService.java        # mới
├── BadLoginException.java  # mới
├── Role.java               # mới
├── User.java               # mới
└── UserRepository.java     # mới
```

```bash
git add .
git commit -m "Bài 16: đăng ký, đăng nhập, phân quyền"
```

---

## 8. Đoán kết quả

### 8.1. Thứ tự luật

```java
.requestMatchers("/api/**").authenticated()
.requestMatchers(HttpMethod.GET, "/api/products/**").permitAll()
```

Khách chưa đăng nhập xem được sản phẩm không?

<details>
<summary><b>Xem đáp án</b></summary>

**Không**, nhận 401. Dòng đầu đã khớp nên dòng thứ hai không bao giờ được xét tới. Luật cụ thể luôn phải đứng trước luật chung.

</details>

### 8.2. Hạ quyền

An phát hiện Dũng gian lận, lập tức sửa trong database: `UPDATE users SET role = 'CUSTOMER'`. Dũng đang có token ADMIN còn hạn 90 phút. Dũng còn xem được doanh thu không?

<details>
<summary><b>Xem đáp án</b></summary>

**Còn, thêm 90 phút nữa.** Người gác chỉ nhìn vòng tay, không hỏi lại database. Đây là cái giá của JWT. Việc nào thật nhạy cảm thì phải kiểm tra lại với database, hoặc giữ một danh sách token bị thu hồi, hoặc cho token sống thật ngắn.

</details>

### 8.3. Đọc trộm token

Bình lấy token của mình, dán vào một trang giải mã JWT trên mạng, thấy rõ `"role": "CUSTOMER"`. Đây có phải lỗ hổng không?

<details>
<summary><b>Xem đáp án</b></summary>

**Không.** Token vốn không giấu nội dung, chỉ chống sửa. Nhưng dán token **đang còn hạn** vào một trang lạ thì đúng là dại: trang đó cầm được vòng tay của bạn và dùng được ngay. Giải mã trên máy mình, bằng đoạn code ở mục 4.2.

</details>

---

## 9. Lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Thêm Security vào là mọi thứ 401 | Mặc định khóa hết | Viết `SecurityFilterChain` |
| `POST` nhận 403 dù đã `permitAll` | CSRF còn bật | Mục 5.5, số 1 |
| Có token ADMIN vẫn 403 | Quyền thiếu tiền tố `ROLE_`, hoặc luật xét sai thứ tự | Mục 5.5 |
| 401 mà token nhìn đúng | Thiếu chữ `Bearer `, thừa dấu cách, hoặc hết hạn | Xem header `WWW-Authenticate`, xem `exp` |
| Token hôm qua hôm nay hỏng | Đổi khóa ký, hoặc hết hạn | Đăng nhập lại |
| `Encoded password does not look like BCrypt` | Lưu mật khẩu chưa băm | Luôn đi qua `PasswordEncoder` |
| Ứng dụng không khởi động, báo `shop.jwt.secret` | Chạy không có profile `dev`, chưa đặt `JWT_SECRET` | Đúng ý đồ, hãy đặt biến môi trường |
| `StackOverflowError` khi tạo `SecurityFilterChain` | Bean của mình phụ thuộc vòng tròn với cấu hình | Tách bean ra class khác |

---

## 10. Tóm tắt nhanh

> [!NOTE]
> - **Xác thực:** bạn là ai, sai thì 401. **Phân quyền:** được làm gì không, sai thì 403.
> - Spring Security là một **chuỗi filter**. Kết quả xác thực nằm trong `SecurityContext`.
> - Mặc định khóa hết. Luật xét từ trên xuống, dòng khớp đầu tiên thắng.
> - Mật khẩu: **băm** bằng BCrypt, có muối, cố tình chậm. Không bao giờ lưu thẳng.
> - **JWT** được ký chứ không được giấu. Ai cũng đọc được, không ai sửa được nếu không có khóa.
> - JWT không thu hồi ngay được, nên phải ngắn hạn.
> - Mã khách lấy **từ token**, không lấy từ tham số.
> - Kiểm tra **chủ sở hữu** cho từng dữ liệu riêng, trả 404 khi không phải của họ.
> - Khóa ký lấy từ biến môi trường.

**Trả lời phỏng vấn trong 30 giây:** *"Spring Security là một chain các servlet filter chạy trước DispatcherServlet. Với REST API em để stateless: user đăng nhập, mật khẩu so bằng BCrypt, server ký một JWT chứa user id, role và thời hạn. Các request sau gửi Bearer token, BearerTokenAuthenticationFilter kiểm tra chữ ký và hạn rồi đặt Authentication vào SecurityContext, sau đó AuthorizationFilter xét quyền theo rule. Ngoài role, em luôn kiểm tra quyền sở hữu ở service để tránh IDOR. JWT không thu hồi được ngay nên em để access token ngắn và dùng refresh token. CSRF tắt được vì không dùng cookie để xác thực."*

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước rồi mới mở gợi ý. Cách của bạn khác lời giải mà chạy đúng thì vẫn đúng.

### 11.1. Dễ: Tôi là ai?

`GET /api/me` trả về mã, tên, email, vai trò của người đang đăng nhập.

<details>
<summary><b>Gợi ý</b></summary>

Lấy mã từ token rồi đọc `User` trong database. Vì sao không lấy hết từ token? Và nhớ **không** trả `passwordHash`: tạo DTO.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/user/MeController.java`:

```java
package com.example.shop.user;

import com.example.shop.common.NotFoundException;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class MeController {

    private final UserRepository users;

    public MeController(UserRepository users) {
        this.users = users;
    }

    record Me(Long id, String email, String name, Role role) {
    }

    @GetMapping("/api/me")
    public Me me(@AuthenticationPrincipal Jwt jwt) {
        Long id = Long.valueOf(jwt.getSubject());
        return users.findById(id)
                .map(u -> new Me(u.getId(), u.getEmail(), u.getName(), u.getRole()))
                .orElseThrow(() -> new NotFoundException("người dùng", id));
    }
}
```

```http
GET http://localhost:8080/api/me
Authorization: Bearer eyJraWQiOiJQalp5OENi...JDdueg
```

**Trả về `200 OK`:**

```json
{"id": 3, "email": "chi@shop.vn", "name": "Chi", "role": "CUSTOMER"}
```

Đọc từ database thì luôn mới, còn thông tin trong token là của **lúc đăng nhập**. Đường dẫn `/api/me` không cần sửa `SecurityConfig`: luật `/api/**` đã bắt đăng nhập.

</details>

### 11.2. Vừa: Đổi mật khẩu

`POST /api/me/password` với `{ "current": "...", "next": "..." }`. Phải đúng mật khẩu cũ. Mật khẩu mới dài ít nhất 8 ký tự.

<details>
<summary><b>Gợi ý</b></summary>

Vì sao phải hỏi lại mật khẩu cũ khi người ta đã đăng nhập? Nghĩ tới chiếc máy tính quên khóa màn hình. Sai mật khẩu cũ thì trả mã gì: 401 hay 400?

</details>

<details>
<summary><b>Lời giải</b></summary>

Thêm vào cuối class `User`, trước dấu `}` cuối cùng:

```java
    public void changePassword(String newHash) {
        this.passwordHash = newHash;
    }
```

Thêm vào `AuthService.java`, ngay trước `private Session open(User user)`:

```java
    @Transactional
    public void changePassword(Long userId, String current, String next) {
        User user = users.findById(userId).orElseThrow();
        if (!passwords.matches(current, user.getPasswordHash())) {
            throw new InvalidRequestException("Mật khẩu hiện tại không đúng");
        }
        user.changePassword(passwords.encode(next));            // dirty checking tự lưu
    }
```

Cần import thêm: `com.example.shop.common.InvalidRequestException`.

**Tạo file** `src/main/java/com/example/shop/user/PasswordController.java`:

```java
package com.example.shop.user;

import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import org.springframework.http.HttpStatus;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class PasswordController {

    private final AuthService service;

    public PasswordController(AuthService service) {
        this.service = service;
    }

    record PasswordRequest(@NotBlank String current,
                           @NotBlank @Size(min = 8, max = 72, message = "Mật khẩu dài từ {min} tới {max} ký tự")
                           String next) {
    }

    @PostMapping("/api/me/password")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void change(@AuthenticationPrincipal Jwt jwt, @Valid @RequestBody PasswordRequest request) {
        service.changePassword(Long.valueOf(jwt.getSubject()), request.current(), request.next());
    }
}
```

```http
POST http://localhost:8080/api/me/password
Authorization: Bearer eyJraWQiOiJQalp5OENi...JDdueg
Content-Type: application/json

{ "current": "doan-mo", "next": "matkhaumoi" }
```

**Trả về `400 Bad Request`:**

```json
{"detail": "Mật khẩu hiện tại không đúng", "status": 400, "title": "Yêu cầu không hợp lệ"}
```

Trả **400**: khách đã được xác thực rồi, chỉ là dữ liệu gửi lên sai. Trả 401 sẽ khiến giao diện tưởng token hết hạn và đá khách ra trang đăng nhập.

</details>

### 11.3. Khó: Khóa tạm khi dò mật khẩu

Sai mật khẩu **5 lần liên tiếp** cho cùng một email thì từ chối đăng nhập trong 15 phút, trả mã **429**.

<details>
<summary><b>Gợi ý</b></summary>

Một bean giữ `ConcurrentHashMap<String, Attempt>`, `Attempt` gồm số lần sai và lúc hết khóa. Dùng `Clock` để sau này kiểm thử được. Đăng nhập đúng thì xóa. Nghĩ thêm: cách này hỏng khi có hai máy chủ, vì sao?

</details>

<details>
<summary><b>Lời giải</b></summary>

**Tạo file** `src/main/java/com/example/shop/user/LoginGuard.java`:

```java
package com.example.shop.user;

import java.time.Clock;
import java.time.Duration;
import java.time.Instant;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

import org.springframework.stereotype.Component;

@Component
public class LoginGuard {

    public static class LockedException extends RuntimeException {
        LockedException() {
            super("Bạn thử sai quá nhiều lần, hãy quay lại sau 15 phút");
        }
    }

    private record Attempt(int failures, Instant lockedUntil) {
    }

    private static final int MAX = 5;
    private static final Duration LOCK = Duration.ofMinutes(15);

    private final Map<String, Attempt> attempts = new ConcurrentHashMap<>();
    private final Clock clock;

    public LoginGuard(Clock clock) {
        this.clock = clock;
    }

    public void check(String email) {
        Attempt a = attempts.get(email);
        if (a != null && a.failures() >= MAX && clock.instant().isBefore(a.lockedUntil())) {
            throw new LockedException();
        }
    }

    public void failed(String email) {
        attempts.merge(email, new Attempt(1, clock.instant().plus(LOCK)), (old, one) -> {
            boolean expired = clock.instant().isAfter(old.lockedUntil());
            return new Attempt(expired ? 1 : old.failures() + 1, one.lockedUntil());
        });
    }

    public void succeeded(String email) {
        attempts.remove(email);
    }
}
```

Trong `AuthService.java`, thay:

```java
    private final Clock clock;

    public AuthService(UserRepository users, PasswordEncoder passwords, TokenService tokens, Clock clock) {
```

thành:

```java
    private final Clock clock;
    private final LoginGuard guard;

    public AuthService(UserRepository users, PasswordEncoder passwords, TokenService tokens, Clock clock,
                       LoginGuard guard) {
        this.guard = guard;
```

Trong `AuthService.java`, thay:

```java
        User user = users.findByEmail(normalize(email))
                .filter(u -> passwords.matches(password, u.getPasswordHash()))
                .orElseThrow(BadLoginException::new);           // sai email hay sai mật khẩu: nói y như nhau
        return open(user);
```

thành:

```java
        String key = normalize(email);
        guard.check(key);
        Optional<User> user = users.findByEmail(key).filter(u -> passwords.matches(password, u.getPasswordHash()));
        if (user.isEmpty()) {
            guard.failed(key);
            throw new BadLoginException();
        }
        guard.succeeded(key);
        return open(user.get());
```

Cần import thêm: `java.util.Optional`.

Thêm vào `ApiExceptionHandler.java`, ngay trước `@ExceptionHandler(AuthenticationException.class)`:

```java
    @ExceptionHandler(LoginGuard.LockedException.class)
    ProblemDetail locked(LoginGuard.LockedException ex) {
        return problem(HttpStatus.TOO_MANY_REQUESTS, "Tạm khóa đăng nhập", ex.getMessage());
    }
```

Cần import thêm: `com.example.shop.user.LoginGuard`.

Sai năm lần, rồi thử lại lần thứ sáu bằng mật khẩu **đúng**:

```http
POST http://localhost:8080/api/auth/login
Content-Type: application/json

{ "email": "binh@shop.vn", "password": "binh1234" }
```

**Trả về `429 Too Many Requests`:**

```json
{"detail": "Bạn thử sai quá nhiều lần, hãy quay lại sau 15 phút", "status": 429, "title": "Tạm khóa đăng nhập"}
```

Hai điểm yếu nên biết. Một, dữ liệu nằm trong bộ nhớ của **một** máy: có hai máy chủ thì kẻ xấu được mười lần, và khởi động lại là quên hết. Chỗ đúng để giữ là Redis. Hai, kẻ xấu có thể cố tình gõ sai để **khóa tài khoản của người khác**. Hệ thống thật kết hợp thêm địa chỉ IP và mã xác nhận.

</details>

---

## 12. Câu hỏi ôn tập

### Xác thực và phân quyền

<details>
<summary><b>Câu 1:</b> Xác thực và phân quyền khác nhau thế nào?</summary>

Xác thực trả lời bạn là ai, phân quyền trả lời bạn có được làm việc đó không.

</details>

<details>
<summary><b>Câu 2:</b> Khi nào trả 401, khi nào trả 403?</summary>

401 khi chưa biết người gọi là ai, 403 khi biết rồi nhưng không đủ quyền.

</details>

<details>
<summary><b>Câu 3:</b> Spring Security hoạt động dựa trên cơ chế gì?</summary>

Một chuỗi filter chạy trước `DispatcherServlet`.

</details>

<details>
<summary><b>Câu 4:</b> Vừa thêm Spring Security vào thì mọi API trả 401, vì sao?</summary>

Vì mặc định nó khóa hết, muốn mở gì phải khai báo.

</details>

<details>
<summary><b>Câu 5:</b> Các luật trong <code>authorizeHttpRequests</code> được xét theo thứ tự nào?</summary>

Từ trên xuống, dòng đầu tiên khớp thì áp dụng, nên luật cụ thể phải đứng trước.

</details>

<details>
<summary><b>Câu 6:</b> <code>SecurityContext</code> chứa gì?</summary>

Chứa thông tin người đang gọi sau khi đã xác thực, gồm danh tính và các quyền.

</details>

<details>
<summary><b>Câu 7:</b> <code>hasRole("ADMIN")</code> tìm quyền có tên là gì?</summary>

`ROLE_ADMIN`.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao tắt CSRF trong project này?</summary>

Vì token phải tự gắn vào header, trình duyệt không tự gửi kèm như cookie, nên kiểu tấn công đó không áp dụng được.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao lỗi 401 từ filter không tự tới <code>@RestControllerAdvice</code>, và ta làm gì?</summary>

Vì filter nằm ngoài Spring MVC. Ta chuyển exception cho `HandlerExceptionResolver` xử lý.

</details>

### Mật khẩu

<details>
<summary><b>Câu 10:</b> Vì sao băm mật khẩu chứ không mã hóa?</summary>

Mã hóa dịch ngược được nếu có khóa, còn băm là một chiều nên lộ database cũng không đọc ra được.

</details>

<details>
<summary><b>Câu 11:</b> Muối (salt) để làm gì?</summary>

Để hai mật khẩu giống nhau có hai chuỗi băm khác nhau, và bảng tra sẵn không dùng được.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao BCrypt cố tình chậm?</summary>

Để kẻ xấu mỗi giây chỉ thử được rất ít mật khẩu.

</details>

<details>
<summary><b>Câu 13:</b> Kiểm tra mật khẩu lúc đăng nhập thế nào khi chỉ có chuỗi băm?</summary>

Băm mật khẩu vừa gõ với cùng muối rồi so sánh, bằng `encoder.matches`.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao đăng nhập sai chỉ nên trả một câu chung?</summary>

Nói rõ "email không tồn tại" là giúp kẻ xấu dò ra ai có tài khoản.

</details>

### JWT

<details>
<summary><b>Câu 15:</b> JWT gồm ba phần nào?</summary>

Header ghi thuật toán, payload ghi thông tin, và chữ ký.

</details>

<details>
<summary><b>Câu 16:</b> JWT có giấu nội dung không?</summary>

Không, phần thân chỉ là Base64, ai cũng đọc được. Nó chỉ chống sửa.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao sửa <code>role</code> trong token thì bị phát hiện?</summary>

Chữ ký được tính từ nội dung và khóa bí mật, sửa nội dung thì chữ ký không khớp.

</details>

<details>
<summary><b>Câu 18:</b> Claim <code>sub</code>, <code>exp</code>, <code>iat</code> nghĩa là gì?</summary>

Chủ của token, thời điểm hết hạn, thời điểm phát.

</details>

<details>
<summary><b>Câu 19:</b> Token được gửi lên máy chủ ở đâu?</summary>

Trong header `Authorization`, dạng `Bearer <token>`.

</details>

<details>
<summary><b>Câu 20:</b> JWT hơn session ở điểm nào?</summary>

Máy chủ không phải lưu phiên, máy nào cũng tự kiểm tra được.

</details>

<details>
<summary><b>Câu 21:</b> JWT kém session ở điểm nào?</summary>

Không thu hồi ngay được, token bị lộ vẫn dùng được tới khi hết hạn.

</details>

<details>
<summary><b>Câu 22:</b> Hạ quyền một người trong database thì token cũ của họ ra sao?</summary>

Vẫn mang quyền cũ tới khi hết hạn.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao khóa ký không được để trong Git?</summary>

Ai có khóa đều tự phát được token với bất kỳ quyền nào.

</details>

<details>
<summary><b>Câu 24:</b> Người dùng đăng xuất thì làm gì với JWT?</summary>

Trình duyệt xóa token đi. Muốn vô hiệu thật sự thì cần token ngắn hạn kèm refresh token thu hồi được.

</details>

### Phân quyền theo chủ sở hữu

<details>
<summary><b>Câu 25:</b> IDOR là gì?</summary>

Là lỗ hổng cho phép xem hoặc sửa dữ liệu của người khác chỉ bằng cách đổi mã trên địa chỉ.

</details>

<details>
<summary><b>Câu 26:</b> Vì sao mã khách phải lấy từ token chứ không từ tham số?</summary>

Tham số do khách tự ghi, muốn ghi mã của ai cũng được.

</details>

<details>
<summary><b>Câu 27:</b> Bình xem đơn của Chi, vì sao trả 404 thay vì 403?</summary>

Để không xác nhận rằng đơn đó có tồn tại.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao DTO đăng ký không được có trường <code>role</code>?</summary>

Nếu có, ai cũng tự đăng ký làm quản lý được.

</details>

<details>
<summary><b>Câu 29:</b> <code>users.getReferenceById(id)</code> khác <code>findById(id)</code> thế nào?</summary>

Nó trả về proxy chỉ mang mã, không chạy câu `select`, đủ dùng khi chỉ cần gán khóa ngoại.

</details>

<details>
<summary><b>Câu 30:</b> <code>@AuthenticationPrincipal Jwt jwt</code> trong controller nhận gì?</summary>

Nhận token đã được kiểm tra của người đang gọi.

</details>

---

| [« Bài 15: Filter và AOP](./15-filters-and-aop.md) | [Về đầu trang](#bài-16-đăng-nhập-phân-quyền-và-jwt-security-and-jwt) | [Bài 17: Việc chạy nền »](./17-background-work.md) |
| :--- | :---: | ---: |
