# Bài 10: Đăng nhập và phân quyền (Spring Security and JWT)

> **Spring Boot · Căn bản · Bài 10/15**
>
> API của bạn đang mở toang: ai cũng xóa được sách. Bài này lắp ổ khóa cho nó. Spring Security nổi tiếng khó, nhưng nếu nắm được **hai câu hỏi** "bạn là ai?" và "bạn được làm gì?", mọi thứ còn lại chỉ là trả lời hai câu đó.

**Sau bài này bạn sẽ nắm được:**

- [x] Phân biệt xác thực và phân quyền, 401 và 403
- [x] Quy định địa chỉ nào ai cũng vào, địa chỉ nào chỉ admin
- [x] Lưu mật khẩu đúng cách bằng BCrypt
- [x] Hiểu JWT tới mức tự tay tạo được một cái
- [x] Làm trọn luồng đăng ký, đăng nhập, gọi API bằng token
- [x] Tránh lỗ hổng "xem được đơn hàng của người khác"

**Bản đồ bài học:**

```mermaid
mindmap
  root((Bảo mật))
    Bạn là ai
      Mật khẩu
      BCrypt
      JWT
    Được làm gì
      Theo địa chỉ
      Theo vai trò
      Theo chủ sở hữu
    Mã trả về
      401 chưa biết là ai
      403 biết nhưng không cho
    Cạm bẫy
      Lộ khóa bí mật
      Xem dữ liệu người khác
      Token sống quá lâu
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đọc mục 1 thật kỹ. Lẫn lộn 401 và 403 là lẫn lộn cả bài.
> 2. Khi dạy, dùng rạp chiếu phim: mua vé (đăng nhập) một lần, rồi cứ **chìa vé** ở mỗi cửa. Vé VIP mới vào được phòng VIP.
> 3. Làm xong, hãy **tự tấn công** API của mình: không token, token sửa bậy, token của người khác.

> [!NOTE]
> **Kiến thức cần có trước:** HTTP header và mã trạng thái ([bài 2](./02-http-and-json.md)), cấu hình và bí mật ([bài 8](./08-configuration-and-profiles.md)).
>
> **Về kết quả trong bài:** chạy thật với đúng code trong bài, bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21 và **Spring Security 7**. Chuỗi mã hóa mật khẩu và token trên máy bạn sẽ khác, vì chúng có phần ngẫu nhiên và thời gian.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Hai câu hỏi](#1-hai-câu-hỏi)
2. [Thêm Spring Security](#2-thêm-spring-security)
3. [Địa chỉ nào ai được vào](#3-địa-chỉ-nào-ai-được-vào)
4. [Cất mật khẩu cho đúng](#4-cất-mật-khẩu-cho-đúng)
5. [JWT: tự tay làm một cái](#5-jwt-tự-tay-làm-một-cái)
6. [Đăng ký, đăng nhập, gọi API](#6-đăng-ký-đăng-nhập-gọi-api)
7. [Phân quyền sâu hơn](#7-phân-quyền-sâu-hơn)
8. [Những câu hay bị hỏi](#8-những-câu-hay-bị-hỏi)
9. [Tự rà soát trước khi lên mạng](#9-tự-rà-soát-trước-khi-lên-mạng)
10. [Đoán kết quả](#10-đoán-kết-quả)
11. [Lỗi thường gặp](#11-lỗi-thường-gặp)
12. [Tóm tắt nhanh](#12-tóm-tắt-nhanh)
13. [Bài tập thực hành](#13-bài-tập-thực-hành)
14. [Câu hỏi ôn tập](#14-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An dẫn cả nhóm đi xem phim. Ở quầy vé, nhân viên hỏi tên, kiểm tra thẻ thành viên rồi đưa cho mỗi người một **tấm vé** có đóng dấu của rạp: tên An, phòng 3, suất 19 giờ.

Từ đó tới lúc vào phòng, không ai hỏi lại thẻ thành viên nữa. Người soát vé chỉ nhìn **con dấu** và chữ trên vé. Anh ta không cần gọi về quầy để hỏi "có bán vé cho người này không?".

Tí thử hai trò. Trò một: đi tay không vào cửa. "**Anh là ai? Mời ra quầy mua vé.**" Trò hai: cầm vé phòng 3 đi vào phòng VIP. "**Vé thật, nhưng phòng này anh không được vào.**" Bạn của Tí còn lấy bút sửa số 3 thành VIP, nhưng con dấu không khớp nên bị giữ lại ngay.

![Quầy vé kiểm tra thẻ rồi phát vé có đóng dấu, người soát vé chỉ nhìn dấu và chữ trên vé](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/10-story.png)

Quầy vé là **đăng nhập**. Tấm vé là **JWT**. "Anh là ai" là lỗi **401**, "anh không được vào phòng này" là lỗi **403**.

### Từ mới trong bài

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Authentication (xác thực)** | Xác định bạn **là ai** | Kiểm tra thẻ ở quầy |
| **Authorization (phân quyền)** | Quyết định bạn **được làm gì** | Vé này vào được phòng nào |
| **Token** | Chuỗi ký tự chứng minh đã đăng nhập | Tấm vé |
| **JWT** | Loại token chứa sẵn thông tin và chữ ký | Vé có in tên và đóng dấu |
| **Hash (băm)** | Biến đổi một chiều, không quay ngược lại được | Xay cà phê: không ghép lại thành hạt |
| **Role (vai trò)** | Nhóm quyền, như `USER`, `ADMIN` | Vé thường, vé VIP |

### Nên đọc mục nào trước?

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3, 4, 6 | Khóa được API và làm đăng nhập bằng JWT |
| **Lần hai** | 5, 7, 9 | Hiểu bên trong JWT, chặn xem trộm dữ liệu, tự rà soát |
| **Khi ôn phỏng vấn** | 8 | Trả lời về refresh token, đăng xuất, CSRF, CORS |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#13-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Hai câu hỏi

![Yêu cầu đi qua hai trạm: trạm một hỏi bạn là ai, sai thì 401; trạm hai hỏi bạn được làm gì, sai thì 403](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/10-two-gates.png)

| | Xác thực | Phân quyền |
| :--- | :--- | :--- |
| Câu hỏi | Bạn là ai? | Bạn có được làm việc này không? |
| Xảy ra | Trước | Sau |
| Thất bại thì trả | **401** Unauthorized | **403** Forbidden |
| Cách khắc phục | Đăng nhập (lại) | Đăng nhập lại cũng vô ích, phải được cấp quyền |

> Tên gọi 401 "Unauthorized" gây hiểu nhầm nổi tiếng. Nó thật ra nghĩa là **chưa xác thực**.

---

## 2. Thêm Spring Security

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security-oauth2-resource-server</artifactId>
</dependency>
```

(Gói này gồm Spring Security và phần đọc JWT. Chỉ cần đăng nhập kiểu cơ bản thì `spring-boot-starter-security` là đủ. Trước Spring Boot 4, tên là `spring-boot-starter-oauth2-resource-server`.)

Thêm xong, **chưa viết dòng nào**, khởi động lại rồi gọi API: tất cả đều bị **401**. Spring Security chọn cách an toàn nhất: khóa hết, bạn mở từng cửa một.

Bên trong, nó là một **dãy bộ lọc** đứng trước `DispatcherServlet`. Yêu cầu không qua được thì controller của bạn không hề biết có ai ghé:

![Yêu cầu đi qua dãy bộ lọc bảo mật trước khi tới DispatcherServlet và controller](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/10-filter-chain.png)

---

## 3. Địa chỉ nào ai được vào

Luật ra vào khai báo trong một bean `SecurityFilterChain`. Bắt đầu với hai người dùng viết sẵn và kiểu đăng nhập đơn giản nhất (gửi tên và mật khẩu theo từng yêu cầu):

```java
package com.example.demo;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.core.userdetails.*;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain security(HttpSecurity http) throws Exception {
        return http
                .csrf(csrf -> csrf.disable())                                            // mục 8 giải thích
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers(HttpMethod.GET, "/api/books/**").permitAll()    // ai cũng xem được
                        .requestMatchers("/api/books/**").hasRole("ADMIN")               // thêm, sửa, xóa: admin
                        .anyRequest().authenticated())                                   // còn lại: phải đăng nhập
                .httpBasic(Customizer.withDefaults())
                .build();
    }

    @Bean
    PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    UserDetailsService users(PasswordEncoder encoder) {
        UserDetails an = User.withUsername("an").password(encoder.encode("an123")).roles("USER").build();
        UserDetails boss = User.withUsername("boss").password(encoder.encode("boss123")).roles("ADMIN").build();
        return new InMemoryUserDetailsManager(an, boss);                                 // danh sách nằm trong RAM
    }
}
```

(`-u ten:matkhau` bảo `curl` gửi kèm tên và mật khẩu.)

```console
$ curl -s -w " -> %{http_code}\n" localhost:8080/api/books
["Tắt đèn","Số đỏ"] -> 200
$ curl -s -w " -> %{http_code}\n" localhost:8080/api/orders
 -> 401
$ curl -s -w " -> %{http_code}\n" -u an:an123 localhost:8080/api/orders
orders of an -> 200
$ curl -s -w " -> %{http_code}\n" -u an:sai localhost:8080/api/orders
 -> 401
$ curl -s -w " -> %{http_code}\n" -u an:an123 -X DELETE localhost:8080/api/books/1
{"timestamp":"2026-12-26T01:46:28.410Z","status":403,"error":"Forbidden","path":"/api/books/1"} -> 403
$ curl -s -w " -> %{http_code}\n" -u boss:boss123 -X DELETE localhost:8080/api/books/1
 -> 204
```

Đối chiếu từng dòng với hai câu hỏi ở mục 1: không đăng nhập là 401, sai mật khẩu là 401, An đăng nhập đúng nhưng không phải admin là **403**.

> [!WARNING]
> **Đừng tự viết `name -> an`, trả đi trả lại cùng một object `UserDetails`.** Đăng nhập xong, Spring Security **xóa mật khẩu** khỏi object đó cho an toàn. Lần đầu vào được, từ lần thứ hai trở đi là 401. `InMemoryUserDetailsManager` trả về bản sao nên không bị. Lấy từ database cũng không bị, vì mỗi lần là một object mới.

> [!CAUTION]
> **Luật được xét từ trên xuống, gặp dòng khớp đầu tiên là dừng.** Viết `requestMatchers("/api/**").permitAll()` lên đầu thì mọi dòng dưới vô dụng. Dòng cuối cùng luôn nên là `anyRequest().authenticated()`: quên khai báo thì bị **khóa**, chứ không bị hở.

---

## 4. Cất mật khẩu cho đúng

### 4.1. Ba cách, hai cách sai

| Cách lưu | Lộ database thì sao? |
| :--- | :--- |
| Lưu nguyên văn `an123` | Mất sạch, và mất luôn tài khoản ở nơi khác vì người ta hay dùng lại mật khẩu |
| Băm bằng MD5, SHA-256 | Quá **nhanh**: máy thường thử được hàng tỷ mật khẩu mỗi giây |
| **BCrypt** | Cố tình **chậm**, mỗi người một chuỗi khác nhau |

### 4.2. Xem tận mắt

```java
var encoder = new BCryptPasswordEncoder();
String first = encoder.encode("an123");
String second = encoder.encode("an123");          // cùng một mật khẩu, băm hai lần
```

**Kết quả:**

```text
$2a$10$F73P0HRdncoVMD4O3E3QmOx8jb2VgiUVHSmxudNkVI29XY1wTk4FS
$2a$10$AtYLfkVAEkCtC0c3134CX.U9zfuangFAhU9h.kHEFuRXmw7VtRhV2
same text?      false
matches first?  true
matches second? true
wrong password? false
```

Cùng một mật khẩu mà ra **hai chuỗi khác nhau**, vì mỗi lần băm BCrypt trộn thêm một chút ngẫu nhiên gọi là **muối** (salt), và cất luôn muối vào trong chuỗi. Nhờ vậy, nhìn vào bảng không thể biết hai người có dùng chung mật khẩu không.

Vì vậy **không thể** so sánh bằng `equals`. Luôn dùng `encoder.matches(mật khẩu vừa gõ, chuỗi đã lưu)`.

> **"Quên mật khẩu" sao không gửi lại mật khẩu cũ?** Vì hệ thống làm đúng thì **không ai biết** mật khẩu cũ, kể cả chủ hệ thống. Trang nào gửi lại được mật khẩu của bạn qua email là trang đang lưu sai cách.

---

## 5. JWT: tự tay làm một cái

Gửi mật khẩu theo **từng** yêu cầu như mục 3 thì vừa nguy hiểm vừa chậm (BCrypt chậm mà). Đăng nhập **một lần**, nhận một tấm vé, sau đó chỉ chìa vé.

### 5.1. Ba phần, nối bằng dấu chấm

![JWT gồm header, payload và chữ ký, chữ ký được tính từ hai phần trước cộng với khóa bí mật](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/10-jwt.png)

Không cần thư viện nào, 30 dòng Java thuần là tạo được JWT thật:

```java
import java.nio.charset.StandardCharsets;
import java.util.Base64;
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;

public class MiniJwt {
    static final byte[] SECRET = "a-very-long-secret-key-only-the-server-knows".getBytes();

    static String base64(byte[] bytes) {
        return Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);
    }

    static String sign(String text) throws Exception {
        Mac mac = Mac.getInstance("HmacSHA256");                    // con dấu: cần khóa bí mật mới đóng được
        mac.init(new SecretKeySpec(SECRET, "HmacSHA256"));
        return base64(mac.doFinal(text.getBytes(StandardCharsets.UTF_8)));
    }

    static String create(String payload) throws Exception {
        String head = base64("{\"alg\":\"HS256\",\"typ\":\"JWT\"}".getBytes());
        String body = base64(payload.getBytes(StandardCharsets.UTF_8));
        return head + "." + body + "." + sign(head + "." + body);
    }

    static boolean isValid(String token) throws Exception {
        int lastDot = token.lastIndexOf('.');
        return sign(token.substring(0, lastDot)).equals(token.substring(lastDot + 1));
    }

    public static void main(String[] args) throws Exception {
        String token = create("{\"sub\":\"an\",\"role\":\"USER\"}");
        System.out.println(token);
        System.out.println("valid? " + isValid(token));

        String[] parts = token.split("\\.");
        System.out.println("anyone can read: " + new String(Base64.getUrlDecoder().decode(parts[1])));

        String fakeBody = base64("{\"sub\":\"an\",\"role\":\"ADMIN\"}".getBytes());      // tự phong làm admin
        System.out.println("forged valid? " + isValid(parts[0] + "." + fakeBody + "." + parts[2]));
    }
}
```

**Kết quả:**

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJhbiIsInJvbGUiOiJVU0VSIn0.GHtTaSExWwYZ1D1MMI8xoUuADP-757WrUEiVYx4Za9c
valid? true
anyone can read: {"sub":"an","role":"USER"}
forged valid? false
```

Hai kết luận quan trọng nhất về JWT nằm ở hai dòng cuối:

1. **Ai cũng đọc được nội dung.** Base64 chỉ là cách viết khác, không phải mã hóa. **Không bao giờ** để mật khẩu hay thông tin nhạy cảm trong JWT.
2. **Không ai sửa được** nếu không có khóa bí mật. Đổi `USER` thành `ADMIN` thì chữ ký không khớp nữa.

Dán token vào [jwt.io](https://jwt.io) cũng thấy nội dung như vậy (đừng dán token của hệ thống thật).

### 5.2. Vì sao tiện?

Server **không phải lưu gì cả**. Mở token ra, kiểm tra chữ ký, đọc tên và vai trò là đủ. Có mười server thì server nào cũng tự kiểm tra được, chỉ cần chung khóa. Cái giá phải trả nằm ở mục 8.

> [!CAUTION]
> **Lộ khóa bí mật là mất tất cả**: kẻ xấu tự in vé admin. Khóa phải dài ít nhất **32 ký tự** ngẫu nhiên, để trong biến môi trường ([bài 8](./08-configuration-and-profiles.md#7-giữ-bí-mật)). Tạo nhanh bằng `openssl rand -base64 48`.

---

## 6. Đăng ký, đăng nhập, gọi API

### 6.1. Cấu hình

```properties
app.jwt.secret=${JWT_SECRET:chi-dung-tren-may-ca-nhan-0123456789-abcdef}
app.jwt.lifetime=1h
```

```java
package com.example.demo.security;

import javax.crypto.SecretKey;
import javax.crypto.spec.SecretKeySpec;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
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
@EnableMethodSecurity                                     // cho phép dùng @PreAuthorize ở mục 7
public class SecurityConfig {

    @Bean
    SecurityFilterChain security(HttpSecurity http) throws Exception {
        return http
                .csrf(csrf -> csrf.disable())
                .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))   // không lưu phiên
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/api/auth/**").permitAll()          // đăng ký, đăng nhập
                        .requestMatchers(HttpMethod.GET, "/api/books/**").permitAll()
                        .requestMatchers("/api/books/**").hasRole("ADMIN")
                        .anyRequest().authenticated())
                .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))               // đọc JWT
                .build();
    }

    @Bean
    SecretKey jwtKey(@Value("${app.jwt.secret}") String secret) {
        return new SecretKeySpec(secret.getBytes(), "HmacSHA256");
    }

    @Bean
    JwtEncoder jwtEncoder(SecretKey key) {                // in vé
        return NimbusJwtEncoder.withSecretKey(key).build();
    }

    @Bean
    JwtDecoder jwtDecoder(SecretKey key) {                // soát vé
        return NimbusJwtDecoder.withSecretKey(key).build();
    }

    @Bean
    JwtAuthenticationConverter jwtAuthenticationConverter() {     // "roles":["ADMIN"] thành quyền ROLE_ADMIN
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

Trông dài, nhưng mỗi bean chỉ làm **một** việc, và bạn gần như chép nguyên cho mọi dự án. (`NimbusJwtEncoder.withSecretKey` có từ Spring Security 7.)

> `hasRole("ADMIN")` thật ra tìm quyền tên `ROLE_ADMIN`. Spring tự thêm chữ `ROLE_`. Đây là nguồn gốc của vô số lỗi 403 khó hiểu, và là lý do có `setAuthorityPrefix("ROLE_")`.

### 6.2. Đăng ký và đăng nhập

```java
package com.example.demo.auth;

public record UserAccount(String username, String passwordHash, String role) {
}
```

```java
package com.example.demo.auth;

import com.example.demo.error.ConflictException;
import java.time.Duration;
import java.time.Instant;
import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.security.authentication.BadCredentialsException;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.oauth2.jose.jws.MacAlgorithm;
import org.springframework.security.oauth2.jwt.*;
import org.springframework.stereotype.Service;

@Service
public class AuthService {

    private final Map<String, UserAccount> users = new ConcurrentHashMap<>();     // dự án thật: UserRepository
    private final PasswordEncoder encoder;
    private final JwtEncoder jwtEncoder;
    private final Duration lifetime;

    public AuthService(PasswordEncoder encoder, JwtEncoder jwtEncoder,
                       @Value("${app.jwt.lifetime}") Duration lifetime) {
        this.encoder = encoder;
        this.jwtEncoder = jwtEncoder;
        this.lifetime = lifetime;
        users.put("boss", new UserAccount("boss", encoder.encode("boss12345"), "ADMIN"));
    }

    public void register(String username, String password) {
        UserAccount account = new UserAccount(username, encoder.encode(password), "USER");   // luôn là USER
        if (users.putIfAbsent(username, account) != null) {
            throw new ConflictException("username is already taken");
        }
    }

    public String login(String username, String password) {
        UserAccount account = users.get(username);
        if (account == null || !encoder.matches(password, account.passwordHash())) {
            throw new BadCredentialsException("wrong username or password");                 // không nói rõ sai cái nào
        }
        Instant now = Instant.now();
        JwtClaimsSet claims = JwtClaimsSet.builder()
                .subject(account.username())
                .issuedAt(now)
                .expiresAt(now.plus(lifetime))
                .claim("roles", List.of(account.role()))
                .build();
        JwsHeader header = JwsHeader.with(MacAlgorithm.HS256).build();
        return jwtEncoder.encode(JwtEncoderParameters.from(header, claims)).getTokenValue();
    }
}
```

```java
package com.example.demo.auth;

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

Thêm vào `ApiExceptionHandler` của [bài 7](./07-validation-and-error-handling.md#6-những-lỗi-còn-lại) một handler, để sai mật khẩu thành **401**:

```java
@ExceptionHandler(BadCredentialsException.class)
public ProblemDetail handleBadCredentials(BadCredentialsException e) {
    return ProblemDetail.forStatusAndDetail(HttpStatus.UNAUTHORIZED, e.getMessage());
}
```

Trong controller, muốn biết **ai** đang gọi thì nhận `Authentication` hoặc `@AuthenticationPrincipal Jwt`:

```java
package com.example.demo.auth;

import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class MeController {

    record Me(String username, Object roles) {}

    @GetMapping("/api/me")
    public Me me(@AuthenticationPrincipal Jwt jwt) {
        return new Me(jwt.getSubject(), jwt.getClaim("roles"));
    }
}
```

**Đọc lại `AuthService` cho chậm**, vì đây là đoạn dễ viết sai nhất bài:

| Dòng | Vì sao viết vậy |
| :--- | :--- |
| `new UserAccount(username, ..., "USER")` | Vai trò do server gán. Không bao giờ lấy từ dữ liệu client gửi |
| `putIfAbsent(...) != null` | Kiểm tra và ghi trong **một** bước, hai người đăng ký cùng tên cùng lúc thì chỉ một người được |
| `account == null \|\| !encoder.matches(...)` | Hai trường hợp sai gộp chung một lời báo |
| `.subject(...)` | Ghi tên người dùng vào token, sau này đọc bằng `jwt.getSubject()` |
| `.expiresAt(now.plus(lifetime))` | Hạn dùng. Thiếu dòng này thì token sống mãi |
| `.claim("roles", ...)` | Ghi vai trò để lần sau không phải tra database |
| `.getTokenValue()` | Lấy ra chuỗi `xxx.yyy.zzz` để gửi cho client |

**Vì sao mật khẩu tối đa 72?** BCrypt chỉ nhận 72 **byte**. Spring Security bản cũ âm thầm cắt bỏ phần thừa, còn từ bản vá tháng 3/2025 thì `encode` ném `IllegalArgumentException: password cannot be more than 72 bytes`, tức là khách nhận mã 500.

`@Size(max = 72)` đếm **ký tự**, nên vẫn hở một khe nhỏ: chữ có dấu tốn 2 tới 3 byte, 30 chữ `ế` đã là 90 byte. Muốn kín hẳn thì thêm một phép kiểm tra ngay trong record, để trả 400 kèm lời giải thích:

```java
record Credentials(@NotBlank @Size(max = 50) String username,
                   @NotBlank @Size(min = 8, max = 72) String password) {

    @AssertTrue(message = "password is too long")
    public boolean isPasswordShortEnough() {
        return password == null || password.getBytes(StandardCharsets.UTF_8).length <= 72;
    }
}
```

### 6.3. Đi hết một vòng

```console
$ curl -s -o /dev/null -w "%{http_code}\n" -X POST localhost:8080/api/auth/register -H "Content-Type: application/json" -d '{"username":"an","password":"mat-khau-cua-an"}'
201
$ curl -s -X POST localhost:8080/api/auth/login -H "Content-Type: application/json" -d '{"username":"an","password":"doan-bua-1"}'
{"detail":"wrong username or password","status":401,"title":"Unauthorized"}
$ curl -s -X POST localhost:8080/api/auth/login -H "Content-Type: application/json" -d '{"username":"an","password":"mat-khau-cua-an"}'
{"accessToken":"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhbiIsImlhdCI6MTc5ODA0Nzc2MiwiZXhwIjoxNzk4MDUxMzYyLCJyb2xlcyI6WyJVU0VSIl19.mQZzQAkUgmxYIpXn0wSef7oku4GcFpoJa-oAZ8B86sc"}
```

Chép chuỗi `accessToken` đó, gửi kèm trong header **`Authorization: Bearer <token>`**. Để lệnh gọn, ta cất token vào biến `AN`:

```bash
AN=$(curl -s -X POST localhost:8080/api/auth/login -H "Content-Type: application/json" -d '{"username":"an","password":"mat-khau-cua-an"}' | cut -d'"' -f4)
```

```console
$ curl -s -w " -> %{http_code}\n" localhost:8080/api/me
 -> 401
$ curl -s -w " -> %{http_code}\n" -H "Authorization: Bearer $AN" localhost:8080/api/me
{"username":"an","roles":["USER"]} -> 200
$ curl -s -w " -> %{http_code}\n" -H "Authorization: Bearer $AN" -X DELETE localhost:8080/api/books/1
 -> 403
$ curl -s -w " -> %{http_code}\n" -H "Authorization: Bearer $BOSS" -X DELETE localhost:8080/api/books/1
 -> 204
$ curl -s -w " -> %{http_code}\n" -H "Authorization: Bearer ${AN}x" localhost:8080/api/me
 -> 401
```

Không token: 401. Token đúng: vào được. An xóa sách: 403. Boss xóa sách: được. Sửa token dù **một** chữ: 401.

**Bằng Postman:** tab **Authorization**, chọn **Bearer Token**, dán token vào.

![Toàn cảnh: đăng nhập lấy token, sau đó mỗi yêu cầu gửi kèm token, server kiểm tra chữ ký](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-boot/10-login-flow.png)

---

## 7. Phân quyền sâu hơn

### 7.1. Theo phương thức

Luật theo địa chỉ hợp với quy định chung. Luật chi tiết hơn thì đặt ngay trên phương thức, nhờ `@EnableMethodSecurity`:

```java
@PreAuthorize("hasRole('ADMIN')")
public Report monthlyReport() { ... }
```

Đặt ở **service** thì dù được gọi từ controller nào cũng không lọt.

### 7.2. Lỗ hổng phổ biến nhất: xem đồ của người khác

An xem đơn hàng của mình ở `/api/orders/1`. An tò mò sửa thành `/api/orders/2`. Đó là đơn của Bình:

```java
@GetMapping("/{id}")
public Order findById(@PathVariable long id) {
    return orders.findById(id);              // đăng nhập rồi, nhưng có phải đơn CỦA HỌ không?
}
```

An **đã đăng nhập**, vai trò `USER` cũng đúng. Mọi ổ khóa ở trên đều mở. Lỗi này tên là **IDOR** (hay *broken access control*), nhiều năm liền đứng đầu danh sách lỗ hổng web của OWASP. Không nhãn nào tự cứu bạn, phải **kiểm tra chủ sở hữu**:

```java
package com.example.demo.order;

import com.example.demo.error.NotFoundException;
import java.util.List;
import java.util.Map;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/my-orders")
public class OrderController {

    record Order(long id, String owner, String title) {}

    private final Map<Long, Order> orders = Map.of(
            1L, new Order(1, "an", "Tắt đèn"),
            2L, new Order(2, "binh", "Số đỏ"));

    @GetMapping
    public List<Order> mine(@AuthenticationPrincipal Jwt jwt) {
        return orders.values().stream().filter(o -> o.owner().equals(jwt.getSubject())).toList();
    }

    @GetMapping("/{id}")
    public Order one(@PathVariable long id, @AuthenticationPrincipal Jwt jwt) {
        Order order = orders.get(id);
        if (order == null || !order.owner().equals(jwt.getSubject())) {
            throw new NotFoundException("order " + id + " not found");      // của người khác cũng coi như không có
        }
        return order;
    }
}
```

```console
$ curl -s -w " -> %{http_code}\n" -H "Authorization: Bearer $AN" localhost:8080/api/my-orders/1
{"id":1,"owner":"an","title":"Tắt đèn"} -> 200
$ curl -s -w " -> %{http_code}\n" -H "Authorization: Bearer $AN" localhost:8080/api/my-orders/2
{"detail":"order 2 not found","status":404,"title":"Not Found"} -> 404
```

Trả **404 thay vì 403** là có chủ ý: trả 403 tức là đã tiết lộ "đơn số 2 có tồn tại đấy". Với JPA, cách gọn nhất là đưa chủ sở hữu vào câu truy vấn: `findByIdAndOwner(id, username)`.

> [!IMPORTANT]
> **Luôn lấy danh tính từ token**, không bao giờ từ thứ client tự khai. `GET /api/orders?user=an` mà tin vào `user` thì ai cũng tự xưng là An được.

---

## 8. Những câu hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

**"Token nên sống bao lâu?"** Ngắn, thường 5 tới 60 phút. JWT đã phát ra thì **không thu hồi được**: server không lưu gì nên không có gì để xóa. Token bị trộm mà sống 30 ngày thì kẻ trộm dùng được 30 ngày.

**"Vậy cứ 15 phút lại bắt đăng nhập à?"** Không, dùng **hai** token:

| | Access token | Refresh token |
| :--- | :--- | :--- |
| Sống | Vài phút đến một giờ | Vài ngày đến vài tuần |
| Dùng để | Gọi API | Chỉ để xin access token mới |
| Lưu ở server | Không | **Có**, trong database, nên thu hồi được |

**"Đăng xuất làm thế nào?"** Client xóa token đang giữ, server xóa refresh token trong database. Access token còn sống nốt vài phút rồi hết hạn.

**"Client cất token ở đâu?"** Với trang web, `localStorage` dễ dùng nhưng bị mã độc JavaScript (XSS) đọc được. An toàn hơn là cookie có cờ `HttpOnly`, `Secure`, `SameSite`. Ứng dụng điện thoại thì dùng kho bảo mật của hệ điều hành.

**"Vì sao tắt CSRF?"** CSRF là trò lừa trình duyệt tự gửi kèm **cookie** tới trang khác. API nhận token qua header `Authorization` thì trình duyệt không tự gửi, nên tắt được. **Nếu cất token trong cookie thì phải bật lại.**

**"Frontend bị lỗi CORS sau khi thêm Security?"** Bộ lọc bảo mật đứng trước controller nên chặn luôn yêu cầu dò đường (`OPTIONS`). Thêm `.cors(Customizer.withDefaults())` và khai báo bean `CorsConfigurationSource`.

**"JWT hay session?"** Session: server nhớ ai đang đăng nhập, thu hồi tức thì, hợp với một trang web truyền thống. JWT: server không cần nhớ, hợp với API cho nhiều loại client và nhiều server. Không có cái nào luôn tốt hơn.

**"Đăng nhập bằng Google thì sao?"** Dùng `spring-boot-starter-security-oauth2-client`. Khi đó Google lo phần "bạn là ai", bạn vẫn tự lo phần "được làm gì".

---

## 9. Tự rà soát trước khi lên mạng

- [ ] Dòng cuối của luật là `anyRequest().authenticated()`
- [ ] Mật khẩu băm bằng BCrypt, không ghi vào log
- [ ] Khóa JWT dài từ 32 ký tự, nằm trong biến môi trường, khác nhau giữa các môi trường
- [ ] Sai tên hay sai mật khẩu đều trả **cùng một** câu
- [ ] Đăng ký không cho tự chọn `role`
- [ ] Mọi địa chỉ có `{id}` đều kiểm tra chủ sở hữu
- [ ] Chạy qua **HTTPS**. Không có nó, token đi trên mạng như bưu thiếp không phong bì
- [ ] Giới hạn số lần đăng nhập sai ([bài 11](./11-filters-interceptors-and-aop.md) có bài tập về việc này)
- [ ] Dùng thư viện đã được kiểm chứng. `MiniJwt` ở mục 5 chỉ để **hiểu**, đừng đem đi dùng thật

---

## 10. Đoán kết quả

### 10.1. Vì sao ai cũng xóa được?

```java
.authorizeHttpRequests(auth -> auth
        .requestMatchers("/api/books/**").permitAll()
        .requestMatchers(HttpMethod.DELETE, "/api/books/**").hasRole("ADMIN")
        .anyRequest().authenticated())
```

<details>
<summary><b>Xem đáp án</b></summary>

Dòng đầu đã khớp mọi phương thức, kể cả `DELETE`, nên dòng thứ hai không bao giờ được xét. Đặt luật **cụ thể** lên trên, luật chung xuống dưới.

</details>

### 10.2. Đổi vai trò

An được nâng lên `ADMIN` trong database lúc 9 giờ. Token của An phát lúc 8 giờ 30, sống 1 giờ. 9 giờ 5 phút An xóa sách thì sao?

<details>
<summary><b>Xem đáp án</b></summary>

**403.** Vai trò nằm **trong token**, vẫn là `USER`. Phải đăng nhập lại hoặc chờ token mới. Chiều ngược lại đáng lo hơn: người vừa bị gỡ quyền vẫn là admin cho tới khi token hết hạn. Thêm một lý do để token sống ngắn.

</details>

### 10.3. Token này có an toàn không?

```json
{"sub":"an","email":"an@example.com","password":"mat-khau-cua-an","roles":["USER"]}
```

<details>
<summary><b>Xem đáp án</b></summary>

**Không.** Ai cầm token cũng đọc được nội dung, kể cả không có khóa. Mật khẩu tuyệt đối không được nằm đây. Chỉ nên để tên hoặc mã người dùng, vai trò, và thời hạn.

</details>

---

## 11. Lỗi thường gặp

| # | Lỗi | Nguyên nhân / Cách đúng |
| :---: | :--- | :--- |
| 1 | Thêm Security xong, mọi thứ đều 401 | Đúng như thiết kế. Khai báo `SecurityFilterChain` |
| 2 | POST bị 403 dù đã đăng nhập hoặc đã `permitAll` | CSRF đang bật. Tắt với API dùng token |
| 3 | Đã là admin mà vẫn 403 | Thiếu tiền tố `ROLE_`, hoặc token cũ chưa có vai trò mới |
| 4 | Token đúng mà vẫn 401 | Thiếu chữ `Bearer ` (có dấu cách), token hết hạn, hoặc khóa hai bên khác nhau |
| 5 | Lỗi khi ký token | Khóa ngắn hơn 32 byte với HS256 |
| 6 | So sánh mật khẩu bằng `equals` luôn sai | Dùng `encoder.matches` |
| 7 | `@PreAuthorize` không có tác dụng | Quên `@EnableMethodSecurity`, hoặc gọi nội bộ trong cùng class |
| 8 | Không đủ quyền mà trả 500 | Handler `Exception.class` nuốt mất `AccessDeniedException`. Ném lại, hoặc xử lý riêng thành 403 |
| 9 | Gõ sai địa chỉ mà nhận 401 thay vì 404 | Trang báo lỗi `/error` cũng bị khóa. Thêm `.requestMatchers("/error").permitAll()` |
| 10 | Ai cũng đăng ký được làm admin | DTO đăng ký có trường `role`. Bỏ đi |

---

## 12. Tóm tắt nhanh

> [!NOTE]
> - **Xác thực:** bạn là ai, sai thì **401**. **Phân quyền:** bạn được làm gì, sai thì **403**.
> - Spring Security là dãy bộ lọc đứng **trước** controller. Luật xét từ trên xuống, khớp là dừng.
> - Mật khẩu: băm bằng **BCrypt**, so bằng `matches`, không bao giờ lưu nguyên văn.
> - **JWT** = nội dung ai cũng đọc được + chữ ký không ai giả được.
> - Token gửi trong header `Authorization: Bearer ...`. Sống ngắn, vì không thu hồi được.
> - Đăng nhập rồi chưa đủ: luôn kiểm tra **chủ sở hữu** của dữ liệu.
> - Danh tính lấy từ **token**, không lấy từ thứ client tự khai.

**Trả lời phỏng vấn trong 30 giây:** *"Em dùng Spring Security với JWT. Người dùng đăng nhập, server so mật khẩu bằng BCrypt rồi phát một access token có tên, vai trò và thời hạn, ký bằng khóa bí mật. Các yêu cầu sau gửi token trong header Authorization, bộ lọc của Spring Security kiểm tra chữ ký rồi mới cho vào controller. Em phân quyền theo địa chỉ trong SecurityFilterChain và theo phương thức bằng @PreAuthorize. Ngoài vai trò, em luôn kiểm tra dữ liệu có thuộc về người gọi không để tránh IDOR. Vì JWT không thu hồi được nên em để access token sống ngắn và dùng refresh token lưu trong database."*

**Học sâu hơn chủ đề này:** [Bên trong Spring Security](../security/01-security-internals.md), [Đăng nhập bằng form](../security/02-form-login-and-sessions.md), [Refresh token](../security/03-refresh-token-and-logout.md), [Đăng nhập bằng Google](../security/04-oauth2-login.md).

---

## 13. Bài tập thực hành

> [!TIP]
> **Cách luyện:** với mỗi bài, viết ra ba người gọi: chưa đăng nhập, người dùng thường, admin. Đoán mã cho từng người trước khi thử.

### 13.1. Dễ: Đọc luật

Dùng cấu hình ở mục 6.1. Điền mã trạng thái cho từng ô:

| Yêu cầu | Không token | USER | ADMIN |
| :--- | :---: | :---: | :---: |
| `GET /api/books` | ? | ? | ? |
| `DELETE /api/books/1` | ? | ? | ? |
| `GET /api/me` | ? | ? | ? |

<details>
<summary><b>Gợi ý</b></summary>

Với mỗi yêu cầu, đi từ dòng luật đầu tiên xuống và dừng ở dòng khớp.

</details>

<details>
<summary><b>Lời giải</b></summary>

**Kết quả:**

```text
                         no token   USER   ADMIN
GET /api/books           200        200    200
DELETE /api/books/1      401        403    204
GET /api/me              401        200    200
```

</details>

### 13.2. Vừa: Đổi mật khẩu

Thêm `POST /api/me/password` với body `{"oldPassword":"...","newPassword":"..."}`. Phải đăng nhập, mật khẩu cũ phải đúng, mật khẩu mới ít nhất 8 ký tự.

<details>
<summary><b>Gợi ý</b></summary>

Đổi mật khẩu **của ai**? Lấy tên từ token. Trường hợp sai mật khẩu cũ nên trả 400 hay 401? Người này đã đăng nhập đàng hoàng rồi.

</details>

<details>
<summary><b>Lời giải</b></summary>

Trong `AuthService`:

```java
public void changePassword(String username, String oldPassword, String newPassword) {
    UserAccount account = users.get(username);
    if (!encoder.matches(oldPassword, account.passwordHash())) {
        throw new ConflictException("old password is not correct");
    }
    users.put(username, new UserAccount(username, encoder.encode(newPassword), account.role()));
}
```

```java
package com.example.demo.auth;

import jakarta.validation.Valid;
import jakarta.validation.constraints.*;
import org.springframework.http.HttpStatus;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.web.bind.annotation.*;

@RestController
public class PasswordController {

    record ChangePassword(@NotBlank String oldPassword,
                          @NotBlank @Size(min = 8, max = 72) String newPassword) {}

    private final AuthService auth;

    public PasswordController(AuthService auth) {
        this.auth = auth;
    }

    @PostMapping("/api/me/password")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void change(@AuthenticationPrincipal Jwt jwt, @Valid @RequestBody ChangePassword body) {
        auth.changePassword(jwt.getSubject(), body.oldPassword(), body.newPassword());
    }
}
```

```console
$ curl -s -w " -> %{http_code}\n" -H "Authorization: Bearer $AN" -X POST localhost:8080/api/me/password -H "Content-Type: application/json" -d '{"oldPassword":"sai-roi","newPassword":"mat-khau-moi"}'
{"detail":"old password is not correct","status":409,"title":"Conflict"} -> 409
$ curl -s -w " -> %{http_code}\n" -H "Authorization: Bearer $AN" -X POST localhost:8080/api/me/password -H "Content-Type: application/json" -d '{"oldPassword":"mat-khau-cua-an","newPassword":"mat-khau-moi"}'
 -> 204
$ curl -s -o /dev/null -w "%{http_code}\n" -X POST localhost:8080/api/auth/login -H "Content-Type: application/json" -d '{"username":"an","password":"mat-khau-cua-an"}'
401
```

Không trả 401, vì client thấy 401 thường tự động đá người dùng ra trang đăng nhập. Lưu ý thêm: token cũ **vẫn dùng được** sau khi đổi mật khẩu, tới lúc hết hạn. Hệ thống có refresh token thì nên hủy hết ở bước này.

</details>

### 13.3. Khó: Chủ sở hữu hoặc admin

Sửa `GET /api/my-orders/{id}` để **admin xem được mọi đơn**, còn người thường chỉ xem đơn của mình. Viết sao cho luật nằm ở một chỗ và kiểm thử được mà không cần bật server.

<details>
<summary><b>Gợi ý</b></summary>

Tách luật thành một phương thức thuần: `boolean canView(Order order, String username, boolean admin)`. Controller chỉ lo lấy `username` và `admin` từ token.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
public class OrderPolicy {

    record Order(long id, String owner) {}

    static boolean canView(Order order, String username, boolean admin) {
        return admin || order.owner().equals(username);
    }

    public static void main(String[] args) {
        Order order = new Order(2, "binh");
        System.out.println("owner:      " + canView(order, "binh", false));
        System.out.println("other user: " + canView(order, "an", false));
        System.out.println("admin:      " + canView(order, "boss", true));
    }
}
```

**Kết quả:**

```text
owner:      true
other user: false
admin:      true
```

Trong controller, thay điều kiện cũ:

```java
List<String> roles = jwt.getClaim("roles");
if (order == null || !OrderPolicy.canView(order, jwt.getSubject(), roles.contains("ADMIN"))) {
    throw new NotFoundException("order " + id + " not found");
}
```

Sau này thêm nhân viên giao hàng được xem đơn mình giao, bạn chỉ sửa đúng `canView`.

</details>

---

## 14. Câu hỏi ôn tập

### Khái niệm

<details>
<summary><b>Câu 1:</b> Xác thực khác phân quyền thế nào?</summary>

Xác thực trả lời "bạn là ai". Phân quyền trả lời "bạn được làm gì".

</details>

<details>
<summary><b>Câu 2:</b> 401 khác 403 thế nào?</summary>

401: chưa xác thực được bạn là ai. 403: biết là ai nhưng không được phép.

</details>

<details>
<summary><b>Câu 3:</b> Vừa thêm Spring Security, chưa cấu hình gì thì API ra sao?</summary>

Mọi địa chỉ bị khóa, gọi vào nhận 401. Nếu chỉ thêm `spring-boot-starter-security`, mở bằng trình duyệt sẽ thấy trang đăng nhập có sẵn, tên là `user`, còn mật khẩu tạm thời được in ra trong log lúc khởi động.

</details>

<details>
<summary><b>Câu 4:</b> Spring Security đứng ở đâu trong đường đi của yêu cầu?</summary>

Là dãy bộ lọc trước `DispatcherServlet` và controller. Vì vậy yêu cầu bị chặn thì controller không hề biết, và `@RestControllerAdvice` cũng không bắt được lỗi đó.

</details>

<details>
<summary><b>Câu 5:</b> Luật trong <code>authorizeHttpRequests</code> được xét thế nào?</summary>

Từ trên xuống, gặp dòng khớp đầu tiên thì dừng. Vì vậy luật cụ thể đặt trước, luật chung đặt sau.

</details>

<details>
<summary><b>Câu 6:</b> Vì sao dòng cuối nên là <code>anyRequest().authenticated()</code>?</summary>

Để địa chỉ nào quên khai báo thì bị khóa, không bị hở. Quên mà bị khóa thì có người báo ngay. Quên mà bị hở thì có khi tới lúc mất dữ liệu mới biết.

</details>

### Mật khẩu

<details>
<summary><b>Câu 7:</b> Vì sao không lưu mật khẩu nguyên văn?</summary>

Lộ database là lộ mật khẩu, kể cả ở những trang khác mà người dùng đặt trùng.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao không dùng SHA-256 để băm mật khẩu?</summary>

Nó quá nhanh, kẻ tấn công thử được rất nhiều mật khẩu mỗi giây.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao BCrypt băm cùng một mật khẩu ra hai chuỗi khác nhau?</summary>

Mỗi lần thêm một phần ngẫu nhiên gọi là muối, và cất luôn trong chuỗi.

</details>

<details>
<summary><b>Câu 10:</b> So mật khẩu người dùng nhập với chuỗi đã lưu bằng cách nào?</summary>

`passwordEncoder.matches(raw, encoded)`. Không băm lại rồi so bằng `equals`, vì mỗi lần băm ra một chuỗi khác nhau.

</details>

<details>
<summary><b>Câu 11:</b> Sai tên hoặc sai mật khẩu nên trả lời thế nào?</summary>

Cùng một câu chung, để không lộ tên nào có tồn tại. Ví dụ "sai tên đăng nhập hoặc mật khẩu". Nói rõ "tên này không tồn tại" là giúp kẻ xấu dò danh sách tài khoản.

</details>

### JWT

<details>
<summary><b>Câu 12:</b> JWT gồm ba phần nào?</summary>

Header, payload và chữ ký, nối bằng dấu chấm. Header ghi thuật toán, payload ghi thông tin như tên và hạn dùng, chữ ký chứng minh hai phần trước chưa bị sửa.

</details>

<details>
<summary><b>Câu 13:</b> Người không có khóa có đọc được payload không?</summary>

Có. Nó chỉ được viết lại bằng Base64, không mã hóa. Dán token vào `jwt.io` là thấy ngay. Vì vậy chỉ để tên, vai trò, hạn dùng.

</details>

<details>
<summary><b>Câu 14:</b> Sửa payload của JWT thì sao?</summary>

Chữ ký không còn khớp, server từ chối với 401. Người sửa không có khóa bí mật nên không tạo được chữ ký mới.

</details>

<details>
<summary><b>Câu 15:</b> Những gì không được để trong JWT?</summary>

Mật khẩu và thông tin nhạy cảm. Số điện thoại, địa chỉ, số căn cước cũng không nên. Cần thì server tự tra trong database theo tên người dùng.

</details>

<details>
<summary><b>Câu 16:</b> Gửi JWT trong header nào?</summary>

`Authorization: Bearer <token>`. Giữa `Bearer` và token có đúng một dấu cách. Thiếu chữ `Bearer` là nhận 401.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao JWT nên sống ngắn?</summary>

Đã phát ra thì không thu hồi được, bị trộm sẽ dùng được tới lúc hết hạn.

</details>

<details>
<summary><b>Câu 18:</b> Refresh token dùng để làm gì?</summary>

Xin access token mới mà không phải đăng nhập lại. Nó được lưu ở server nên thu hồi được.

</details>

<details>
<summary><b>Câu 19:</b> Lộ khóa ký JWT thì hậu quả gì?</summary>

Kẻ xấu tự tạo token với bất kỳ tên và vai trò nào. Phải đổi khóa ngay, và khi đó mọi token đã phát đều hết hiệu lực, ai cũng phải đăng nhập lại.

</details>

<details>
<summary><b>Câu 20:</b> Khóa cho HS256 phải dài bao nhiêu?</summary>

Ít nhất 256 bit, tức 32 byte. Tạo bằng `openssl rand -base64 32`. Dùng một câu ngắn như `mysecret` thì ứng dụng báo lỗi, và cũng rất dễ bị đoán.

</details>

### Phân quyền

<details>
<summary><b>Câu 21:</b> <code>hasRole("ADMIN")</code> tìm quyền tên gì?</summary>

`ROLE_ADMIN`. Vì vậy trong token hoặc database phải là `ROLE_ADMIN`. Muốn so đúng nguyên văn thì dùng `hasAuthority("ADMIN")`.

</details>

<details>
<summary><b>Câu 22:</b> <code>@PreAuthorize</code> cần bật bằng nhãn nào?</summary>

`@EnableMethodSecurity`. Đặt trên class cấu hình. Quên nó thì nhãn `@PreAuthorize` nằm đó mà không chặn ai, cũng không báo lỗi.

</details>

<details>
<summary><b>Câu 23:</b> IDOR là lỗi gì?</summary>

Người đã đăng nhập xem hoặc sửa được dữ liệu của người khác bằng cách đổi số trên địa chỉ.

</details>

<details>
<summary><b>Câu 24:</b> Chống IDOR bằng cách nào?</summary>

Kiểm tra dữ liệu có thuộc về người gọi không, lấy danh tính từ token.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao xem đơn của người khác lại trả 404 thay vì 403?</summary>

Để không tiết lộ đơn đó có tồn tại. Trả 403 là xác nhận "có đơn số 57 đấy, chỉ là không phải của bạn".

</details>

<details>
<summary><b>Câu 26:</b> Đổi vai trò trong database thì token cũ có đổi theo không?</summary>

Không, vai trò nằm trong token cho tới khi phát token mới. Vì vậy token nên sống ngắn, ví dụ 15 phút. Cần chặn ngay thì phải tra database hoặc giữ một danh sách token bị hủy.

</details>

### Câu hỏi thực tế

<details>
<summary><b>Câu 27:</b> Khi nào được tắt CSRF?</summary>

Khi API nhận token qua header, không dựa vào cookie do trình duyệt tự gửi.

</details>

<details>
<summary><b>Câu 28:</b> Đăng xuất với JWT làm thế nào?</summary>

Client xóa token, server hủy refresh token. Access token tự hết hạn sau đó.

</details>

<details>
<summary><b>Câu 29:</b> Vì sao bắt buộc dùng HTTPS?</summary>

Không có HTTPS thì token và mật khẩu bị đọc trộm trên đường truyền.

</details>

<details>
<summary><b>Câu 30:</b> Vì sao DTO đăng ký không có trường <code>role</code>?</summary>

Để người dùng không tự phong mình làm admin. Nếu có, chỉ cần gửi thêm `"role": "ADMIN"` là xong. Vai trò phải do server gán.

</details>

---

| [« Bài 9: Kiểm thử](./09-testing.md) | [Về đầu trang](#bài-10-đăng-nhập-và-phân-quyền-spring-security-and-jwt) | [Bài 11: Filter, Interceptor, AOP và log »](./11-filters-interceptors-and-aop.md) |
| :--- | :---: | ---: |
