# Bài 3: Refresh token và đăng xuất thật sự (Token Lifecycle)

> **Spring Boot · Security · Bài 3/4**
>
> JWT ở phần căn bản có một điểm yếu: phát ra rồi thì **không thu lại được**. Cho sống lâu thì mất token là mất tài khoản. Cho sống ngắn thì người dùng cứ 15 phút lại phải đăng nhập. Bài này giải quyết cả hai bằng một cặp token, và làm nút "Đăng xuất" có tác dụng thật.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu vì sao cần hai token: một ngắn, một dài
- [x] Cất refresh token đúng cách ở database và ở trình duyệt
- [x] Xoay vòng token và phát hiện token bị trộm
- [x] Làm đăng xuất một thiết bị, đăng xuất mọi thiết bị
- [x] Chặn ngay một access token chưa hết hạn

**Bản đồ bài học:**

```mermaid
mindmap
  root((Vòng đời token))
    Hai token
      Access ngắn
      Refresh dài
    Cất ở đâu
      Database chỉ giữ bản băm
      Cookie http only
    Xoay vòng
      Dùng một lần
      Phát hiện trộm
    Đăng xuất
      Một thiết bị
      Mọi thiết bị
      Danh sách chặn
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Sau mỗi lệnh `curl`, mở bảng `refresh_tokens` xem dòng nào vừa đổi. Bảng đó kể lại toàn bộ câu chuyện.
> 2. Khi dạy, cho một bạn đóng vai kẻ trộm, chép lại refresh token trước khi chủ nhân dùng nó.
> 3. Vẽ trục thời gian: 0 phút, 15 phút, 30 ngày. Đặt từng sự kiện lên đó.

> [!NOTE]
> **Kiến thức cần có trước:** [JWT](../basics/16-security-and-jwt.md#4-jwt-vòng-tay-tự-kể-chuyện), [Bài 1](./01-security-internals.md), [Bài 2: session và cookie](./02-form-login-and-sessions.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cần `spring-boot-starter-webmvc`, `spring-boot-starter-security-oauth2-resource-server`, JPA và MySQL. Mục 5 cần thêm Redis.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Vì sao cần hai token?](#1-vì-sao-cần-hai-token)
2. [Viết phần phát token](#2-viết-phần-phát-token)
3. [Đưa token cho trình duyệt](#3-đưa-token-cho-trình-duyệt)
4. [Khi refresh token bị trộm](#4-khi-refresh-token-bị-trộm)
5. [Đăng xuất có hiệu lực ngay](#5-đăng-xuất-có-hiệu-lực-ngay)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Khu du lịch Suối Tiên bán vé kiểu mới.

An mua vé, nhận **hai** thứ. Một là **vòng tay giấy**, đeo để vào từng trò chơi. Nhân viên chỉ liếc màu vòng là cho vào, không gọi hỏi ai. Vòng tay chỉ dùng được **15 phút**, hết giờ là đổi màu.

Hai là **phiếu gốc**, An cất kỹ trong túi, không chìa ra ở trò chơi nào cả. Vòng tay hết giờ, An tới quầy vé, đưa phiếu gốc. Quầy tra sổ, thu phiếu cũ, đưa **vòng tay mới và phiếu gốc mới**.

Một hôm, kẻ gian chụp lén được phiếu gốc của An, in ra một bản. Hắn tới quầy trước, đổi được vòng tay. Lát sau An tới, đưa phiếu. Quầy giật mình: "**Phiếu này đã đổi rồi**. Một phiếu không thể dùng hai lần, chắc chắn có kẻ gian". Quầy hủy **mọi** phiếu sinh ra từ phiếu đó. Vòng tay của kẻ gian 15 phút sau cũng hết. An chỉ phải mua lại vé, còn kẻ gian thì trắng tay.

![Vòng tay 15 phút và phiếu gốc cất trong túi, phiếu dùng lần hai bị phát hiện](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-security/03-story.png)

Đối chiếu sang phần mềm:

- Vòng tay giấy là **access token**: đi khắp nơi, ngắn hạn, không ai phải tra sổ.
- Phiếu gốc là **refresh token**: chỉ đưa cho quầy vé, dài hạn, có ghi trong sổ.
- Thu phiếu cũ, đưa phiếu mới là **xoay vòng** (rotation).
- Phiếu dùng lần hai là dấu hiệu **bị trộm**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Access token** | Token gửi kèm mọi request, sống vài phút | Vòng tay giấy |
| **Refresh token** | Token chỉ dùng để xin access token mới, sống nhiều ngày | Phiếu gốc |
| **Rotation** | Mỗi lần dùng refresh token là đổi cái mới | Thu phiếu cũ, đưa phiếu mới |
| **Token family** | Chuỗi các refresh token sinh ra từ một lần đăng nhập | Mọi phiếu đổi từ một vé |
| **Denylist** | Danh sách token bị chặn trước hạn | Bảng "vòng tay số này bị hủy" |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Làm được đăng nhập, làm mới, đăng xuất |
| **Lần hai** | 4, 5 | Hiểu cách phát hiện trộm, chặn token ngay lập tức |
| **Khi ôn phỏng vấn** | 6 | Trả lời nên cất token ở đâu, thời hạn bao lâu |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Vì sao cần hai token?

![Trục thời gian: access token đổi mới mỗi 15 phút, refresh token sống 30 ngày](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-security/03-timeline.png)

| | Access token | Refresh token |
| :--- | :--- | :--- |
| Gửi tới đâu | **Mọi** API | Chỉ `/auth/refresh` và `/auth/logout` |
| Sống bao lâu | 5 tới 15 phút | 7 tới 30 ngày |
| Máy chủ có lưu không | Không, chỉ kiểm tra chữ ký | **Có**, trong database |
| Thu hồi được không | Không (trừ khi làm thêm mục 5) | Được, ngay lập tức |
| Dạng | JWT | Chuỗi ngẫu nhiên, không chứa thông tin |

Access token đi khắp nơi nên dễ lộ, vì vậy cho sống ngắn. Refresh token sống dài, vì vậy ít đi lại và phải kiểm soát được.

---

## 2. Viết phần phát token

```java
// RefreshToken.java
package com.example.demo;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

import java.time.Instant;

@Entity
@Table(name = "refresh_tokens")
public class RefreshToken {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @Column(nullable = false, unique = true, length = 64)
    private String tokenHash;                              // chỉ giữ bản băm, giống mật khẩu
    private String username;
    private String family;                                 // một lần đăng nhập là một family
    private Instant expiresAt;
    private Instant usedAt;                                // null: chưa dùng

    protected RefreshToken() { }
    public RefreshToken(String tokenHash, String username, String family, Instant expiresAt) {
        this.tokenHash = tokenHash; this.username = username; this.family = family; this.expiresAt = expiresAt;
    }
    public String getUsername() { return username; }
    public String getFamily() { return family; }
    public Instant getExpiresAt() { return expiresAt; }
}
```

```java
// RefreshTokenRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;

import java.time.Instant;
import java.util.Optional;

public interface RefreshTokenRepository extends JpaRepository<RefreshToken, Long> {

    Optional<RefreshToken> findByTokenHash(String tokenHash);

    @Modifying
    @Query("UPDATE RefreshToken t SET t.usedAt = :now WHERE t.tokenHash = :hash AND t.usedAt IS NULL")
    int markUsed(String hash, Instant now);                // trả về 1 cho đúng một người

    void deleteByFamily(String family);
    void deleteByUsername(String username);
}
```

```java
// TokenService.java
package com.example.demo;

import org.springframework.security.authentication.BadCredentialsException;
import org.springframework.security.oauth2.jose.jws.MacAlgorithm;
import org.springframework.security.oauth2.jwt.JwsHeader;
import org.springframework.security.oauth2.jwt.JwtClaimsSet;
import org.springframework.security.oauth2.jwt.JwtEncoder;
import org.springframework.security.oauth2.jwt.JwtEncoderParameters;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.security.SecureRandom;
import java.time.Duration;
import java.time.Instant;
import java.util.Base64;
import java.util.HexFormat;
import java.util.UUID;

@Service
public class TokenService {

    public record Tokens(String accessToken, String refreshToken) { }

    static final Duration ACCESS_LIFE = Duration.ofMinutes(15);
    static final Duration REFRESH_LIFE = Duration.ofDays(30);

    private final RefreshTokenRepository tokens;
    private final JwtEncoder encoder;
    private final SecureRandom random = new SecureRandom();

    public TokenService(RefreshTokenRepository tokens, JwtEncoder encoder) {
        this.tokens = tokens;
        this.encoder = encoder;
    }

    @Transactional
    public Tokens login(String username) { return issue(username, UUID.randomUUID().toString()); }

    @Transactional(noRollbackFor = BadCredentialsException.class)          // giữ lại việc xóa family dù ném lỗi
    public Tokens refresh(String raw) {
        String hash = sha256(raw);
        RefreshToken token = tokens.findByTokenHash(hash)
                .orElseThrow(() -> new BadCredentialsException("refresh token không hợp lệ"));
        if (tokens.markUsed(hash, Instant.now()) == 0) {                  // đã có người dùng rồi
            tokens.deleteByFamily(token.getFamily());
            throw new BadCredentialsException("refresh token bị dùng lại, hủy toàn bộ phiên");
        }
        if (token.getExpiresAt().isBefore(Instant.now())) {
            throw new BadCredentialsException("refresh token hết hạn");
        }
        return issue(token.getUsername(), token.getFamily());
    }

    @Transactional
    public void logout(String raw) {
        tokens.findByTokenHash(sha256(raw)).ifPresent(t -> tokens.deleteByFamily(t.getFamily()));
    }

    @Transactional
    public void logoutEverywhere(String username) { tokens.deleteByUsername(username); }

    private Tokens issue(String username, String family) {
        byte[] bytes = new byte[32];
        random.nextBytes(bytes);
        String refresh = Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);
        tokens.save(new RefreshToken(sha256(refresh), username, family, Instant.now().plus(REFRESH_LIFE)));

        JwtClaimsSet claims = JwtClaimsSet.builder().subject(username)
                .issuedAt(Instant.now()).expiresAt(Instant.now().plus(ACCESS_LIFE)).id(UUID.randomUUID().toString()).build();
        String access = encoder.encode(JwtEncoderParameters.from(JwsHeader.with(MacAlgorithm.HS256).build(), claims)).getTokenValue();
        return new Tokens(access, refresh);
    }

    private static String sha256(String text) {
        try {
            return HexFormat.of().formatHex(MessageDigest.getInstance("SHA-256").digest(text.getBytes(StandardCharsets.UTF_8)));
        } catch (NoSuchAlgorithmException e) { throw new IllegalStateException(e); }
    }
}
```

Những chỗ quan trọng:

- **Refresh token là chuỗi ngẫu nhiên**, không phải JWT. Nó không cần chứa gì, chỉ cần không đoán được.
- **Database chỉ giữ bản băm.** Lộ database thì kẻ xấu cũng không dùng được. Chuỗi 32 byte ngẫu nhiên không dò được, nên SHA-256 là đủ, không cần BCrypt.
- **`markUsed` là một câu `UPDATE` có điều kiện.** Hai request cùng lúc thì chỉ một cái nhận được số 1. Đọc rồi mới kiểm tra bằng `if` thì cả hai cùng lọt.

---

## 3. Đưa token cho trình duyệt

```java
// AuthController.java
package com.example.demo;

import jakarta.validation.Valid;
import jakarta.validation.constraints.NotBlank;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.http.ResponseCookie;
import org.springframework.http.ResponseEntity;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.AuthenticationException;
import org.springframework.web.bind.annotation.CookieValue;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import java.time.Duration;

@RestController
@RequestMapping("/auth")
public class AuthController {

    record LoginRequest(@NotBlank String username, @NotBlank String password) { }
    record AccessToken(String accessToken, long expiresInSeconds) { }

    private final AuthenticationManager authentication;
    private final TokenService tokens;

    public AuthController(AuthenticationManager authentication, TokenService tokens) {
        this.authentication = authentication;
        this.tokens = tokens;
    }

    @PostMapping("/login")
    public ResponseEntity<AccessToken> login(@Valid @RequestBody LoginRequest request) {
        Authentication user = authentication.authenticate(
                UsernamePasswordAuthenticationToken.unauthenticated(request.username(), request.password()));
        return respond(tokens.login(user.getName()));
    }

    @PostMapping("/refresh")
    public ResponseEntity<AccessToken> refresh(@CookieValue("refresh_token") String refreshToken) {
        return respond(tokens.refresh(refreshToken));
    }

    @PostMapping("/logout")
    public ResponseEntity<Void> logout(@CookieValue(name = "refresh_token", required = false) String refreshToken) {
        if (refreshToken != null) tokens.logout(refreshToken);
        return ResponseEntity.noContent().header(HttpHeaders.SET_COOKIE, cookie("", Duration.ZERO)).build();
    }

    private ResponseEntity<AccessToken> respond(TokenService.Tokens t) {
        return ResponseEntity.ok()
                .header(HttpHeaders.SET_COOKIE, cookie(t.refreshToken(), TokenService.REFRESH_LIFE))
                .body(new AccessToken(t.accessToken(), TokenService.ACCESS_LIFE.toSeconds()));
    }

    private String cookie(String value, Duration life) {
        return ResponseCookie.from("refresh_token", value)
                .httpOnly(true).secure(true).sameSite("Strict")
                .path("/auth")                                    // chỉ gửi tới quầy vé
                .maxAge(life).build().toString();
    }

    @ExceptionHandler(AuthenticationException.class)
    ProblemDetail unauthorized(AuthenticationException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.UNAUTHORIZED, e.getMessage());
    }
}
```

```java
// SecurityConfig.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.oauth2.jwt.JwtDecoder;
import org.springframework.security.oauth2.jwt.JwtEncoder;
import org.springframework.security.oauth2.jwt.NimbusJwtDecoder;
import org.springframework.security.oauth2.jwt.NimbusJwtEncoder;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;
import org.springframework.security.web.SecurityFilterChain;

import java.nio.charset.StandardCharsets;
import javax.crypto.SecretKey;
import javax.crypto.spec.SecretKeySpec;

@Configuration
public class SecurityConfig {

    @Bean
    SecurityFilterChain security(HttpSecurity http) throws Exception {
        return http
                .authorizeHttpRequests(auth -> auth.requestMatchers("/auth/**").permitAll().anyRequest().authenticated())
                .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .csrf(csrf -> csrf.disable())                     // cookie duy nhất đã có SameSite=Strict
                .oauth2ResourceServer(oauth -> oauth.jwt(Customizer.withDefaults()))
                .build();
    }

    @Bean
    SecretKey jwtKey(@Value("${app.jwt-secret}") String secret) {
        return new SecretKeySpec(secret.getBytes(StandardCharsets.UTF_8), "HmacSHA256");
    }
    @Bean JwtEncoder jwtEncoder(SecretKey key) { return NimbusJwtEncoder.withSecretKey(key).build(); }
    @Bean JwtDecoder jwtDecoder(SecretKey key) { return NimbusJwtDecoder.withSecretKey(key).build(); }

    @Bean
    UserDetailsService users() {
        return new InMemoryUserDetailsManager(User.withUsername("an").password("{noop}123").roles("USER").build());
    }

    @Bean
    AuthenticationManager authenticationManager(AuthenticationConfiguration config) throws Exception {
        return config.getAuthenticationManager();
    }
}
```

```java
// MeController.java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.security.Principal;

@RestController
public class MeController { @GetMapping("/me") public String me(Principal user) { return "xin chào " + user.getName(); } }
```

Đi một vòng: đăng nhập, gọi API, xin token mới:

```console
$ curl -s -c an.jar -H "Content-Type: application/json" -d '{"username":"an","password":"123"}' localhost:8080/auth/login > login.json; cut -c1-60 login.json
{"accessToken":"eyJraWQiOiJzcjgyVndPNmwwMDBhbEFodFcyejFOQTBV
$ grep -oP 'accessToken":"\K[^"]+' login.json > access.txt; curl -s -H "Authorization: Bearer $(cat access.txt)" localhost:8080/me
xin chào an
$ curl -si -b an.jar -c an.jar -X POST localhost:8080/auth/refresh | grep -E 'HTTP|Set-Cookie' | sed -E 's/refresh_token=[^;]{8}[^;]*/refresh_token=(chuỗi ngẫu nhiên)/'
HTTP/1.1 200
Set-Cookie: refresh_token=(chuỗi ngẫu nhiên); Path=/auth; Max-Age=2592000; Expires=Mon, 25 Jan 2027 00:56:01 GMT; Secure; HttpOnly; SameSite=Strict
```

```sql
SELECT id, username, LEFT(token_hash, 8) AS hash, used_at IS NOT NULL AS used FROM refresh_tokens
```

```text
+----+----------+----------+------+
| id | username | hash     | used |
+----+----------+----------+------+
|  1 | an       | c9b03708 |    1 |
|  2 | an       | f5cdbf80 |    0 |
+----+----------+----------+------+
```

Token thứ nhất đã dùng, token thứ hai đang chờ. **Access token** nằm trong JSON để JavaScript giữ trong bộ nhớ. **Refresh token** nằm trong cookie `HttpOnly`: JavaScript không đọc được, chỉ được gửi tới `/auth`.

Phía giao diện, khi gọi API mà nhận 401 thì gọi `/auth/refresh` **một lần**, rồi gửi lại request cũ:

```javascript
async function api(url, options = {}) {
    let res = await call(url, options);
    if (res.status === 401) {
        refreshing ??= fetch("/auth/refresh", { method: "POST" })     // mười request cùng 401 chỉ refresh một lần
            .then(async r => { if (!r.ok) throw new Error("hết phiên"); accessToken = (await r.json()).accessToken; })
            .finally(() => refreshing = null);
        await refreshing;
        res = await call(url, options);
    }
    return res;
}
```

> [!WARNING]
> Dòng `refreshing ??=` rất quan trọng. Mười request cùng gửi một refresh token thì chín cái bị coi là dùng lại, và người dùng bị đá ra ngoài.

---

## 4. Khi refresh token bị trộm

Kẻ trộm chép được cookie của An, dùng trước An:

```console
$ cp an.jar ke-trom.jar
$ curl -s -o /dev/null -w "kẻ trộm dùng trước: %{http_code}\n" -b ke-trom.jar -c ke-trom.jar -X POST localhost:8080/auth/refresh
kẻ trộm dùng trước: 200
$ curl -s -b an.jar -X POST localhost:8080/auth/refresh
{"detail":"refresh token bị dùng lại, hủy toàn bộ phiên","status":401,"title":"Unauthorized"}
$ curl -s -o /dev/null -w "kẻ trộm dùng tiếp: %{http_code}\n" -b ke-trom.jar -X POST localhost:8080/auth/refresh
kẻ trộm dùng tiếp: 401
```

```sql
SELECT COUNT(*) AS con_lai FROM refresh_tokens
```

```text
+---------+
| con_lai |
+---------+
|       0 |
+---------+
```

Máy chủ không biết ai thật, ai giả. Nó chỉ biết **một token được dùng hai lần**, tức là có hai người đang giữ. Cách an toàn duy nhất là hủy cả họ token. An phải đăng nhập lại, kẻ trộm mất hết. Đây cũng là lúc nên gửi email cảnh báo cho An.

> [!NOTE]
> `noRollbackFor` không phải trang trí. Bình thường ngoại lệ làm transaction bị hủy, và câu lệnh **xóa family cũng bị hủy theo**. Kẻ trộm vẫn dùng tiếp được. Đây là lỗi thật hay gặp, xem [rollback](../data/08-transactions-in-depth.md).

---

## 5. Đăng xuất có hiệu lực ngay

`/auth/logout` xóa refresh token. Access token đang cầm **vẫn dùng được** tới hết 15 phút. Với đa số ứng dụng, vậy là chấp nhận được. Nếu không (ngân hàng, tài khoản bị chiếm), thêm một **danh sách chặn** trong Redis. Mỗi JWT có mã riêng `jti`, chặn mã đó tới khi token tự hết hạn:

```java
// TokenDenylist.java
package com.example.demo;

import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.security.oauth2.core.OAuth2Error;
import org.springframework.security.oauth2.core.OAuth2TokenValidator;
import org.springframework.security.oauth2.core.OAuth2TokenValidatorResult;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.stereotype.Component;

import java.time.Duration;
import java.time.Instant;

@Component
public class TokenDenylist implements OAuth2TokenValidator<Jwt> {

    private final StringRedisTemplate redis;
    public TokenDenylist(StringRedisTemplate redis) { this.redis = redis; }

    public void block(Jwt token) {
        Duration left = Duration.between(Instant.now(), token.getExpiresAt()).plusMinutes(1);
        redis.opsForValue().set("blocked:" + token.getId(), "1", left);         // hết hạn thì tự dọn
    }

    @Override
    public OAuth2TokenValidatorResult validate(Jwt token) {
        return Boolean.TRUE.equals(redis.hasKey("blocked:" + token.getId()))
                ? OAuth2TokenValidatorResult.failure(new OAuth2Error("invalid_token", "đã đăng xuất", null))
                : OAuth2TokenValidatorResult.success();
    }
}
```

```java
// SecurityConfig.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.oauth2.core.DelegatingOAuth2TokenValidator;
import org.springframework.security.oauth2.jwt.JwtDecoder;
import org.springframework.security.oauth2.jwt.JwtEncoder;
import org.springframework.security.oauth2.jwt.JwtValidators;
import org.springframework.security.oauth2.jwt.NimbusJwtDecoder;
import org.springframework.security.oauth2.jwt.NimbusJwtEncoder;
import org.springframework.security.web.SecurityFilterChain;

import java.nio.charset.StandardCharsets;
import javax.crypto.SecretKey;
import javax.crypto.spec.SecretKeySpec;

@Configuration
public class SecurityConfig {

    @Bean
    SecurityFilterChain security(HttpSecurity http) throws Exception {
        return http
                .authorizeHttpRequests(auth -> auth.requestMatchers("/token").permitAll().anyRequest().authenticated())
                .csrf(csrf -> csrf.disable())
                .oauth2ResourceServer(oauth -> oauth.jwt(Customizer.withDefaults()))
                .build();
    }

    @Bean SecretKey jwtKey(@Value("${app.jwt-secret}") String secret) {
        return new SecretKeySpec(secret.getBytes(StandardCharsets.UTF_8), "HmacSHA256");
    }
    @Bean JwtEncoder jwtEncoder(SecretKey key) { return NimbusJwtEncoder.withSecretKey(key).build(); }

    @Bean
    JwtDecoder jwtDecoder(SecretKey key, TokenDenylist denylist) {
        NimbusJwtDecoder decoder = NimbusJwtDecoder.withSecretKey(key).build();
        decoder.setJwtValidator(new DelegatingOAuth2TokenValidator<>(JwtValidators.createDefault(), denylist));
        return decoder;
    }
}
```

```java
// SessionController.java
package com.example.demo;

import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.oauth2.jose.jws.MacAlgorithm;
import org.springframework.security.oauth2.jwt.JwsHeader;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.security.oauth2.jwt.JwtClaimsSet;
import org.springframework.security.oauth2.jwt.JwtEncoder;
import org.springframework.security.oauth2.jwt.JwtEncoderParameters;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RestController;

import java.time.Instant;
import java.util.UUID;

@RestController
public class SessionController {

    private final JwtEncoder encoder;
    private final TokenDenylist denylist;
    public SessionController(JwtEncoder encoder, TokenDenylist denylist) { this.encoder = encoder; this.denylist = denylist; }

    @GetMapping("/token")                                       // rút gọn cho ví dụ, không kiểm tra mật khẩu
    public String token() {
        JwtClaimsSet claims = JwtClaimsSet.builder().subject("an").id(UUID.randomUUID().toString())
                .expiresAt(Instant.now().plusSeconds(900)).build();
        return encoder.encode(JwtEncoderParameters.from(JwsHeader.with(MacAlgorithm.HS256).build(), claims)).getTokenValue();
    }

    @GetMapping("/me") public String me(@AuthenticationPrincipal Jwt token) { return token.getSubject(); }

    @PostMapping("/logout-now") public void logout(@AuthenticationPrincipal Jwt token) { denylist.block(token); }
}
```

```console
$ curl -s localhost:8080/token > t.txt; curl -s -H "Authorization: Bearer $(cat t.txt)" localhost:8080/me
an
$ curl -s -X POST -H "Authorization: Bearer $(cat t.txt)" localhost:8080/logout-now
$ curl -s -o /dev/null -w "%{http_code}\n" -H "Authorization: Bearer $(cat t.txt)" localhost:8080/me
401
```

Cái giá phải trả: mỗi request thêm một lần hỏi Redis. Ta đã đưa "tra sổ" trở lại, đúng thứ mà JWT muốn tránh. Vì vậy chỉ làm khi thật sự cần.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Cất token ở đâu trên trình duyệt?

| Chỗ | XSS lấy được? | CSRF? | Kết luận |
| :--- | :--- | :--- | :--- |
| `localStorage` | **Được**, chỉ một dòng JavaScript | Không | Tránh, nhất là với refresh token |
| Biến JavaScript trong bộ nhớ | Khó hơn | Không | Hợp cho access token. Tải lại trang thì xin lại bằng refresh |
| Cookie `HttpOnly`, `Secure`, `SameSite` | Không | Phải để ý | Hợp cho refresh token |

Ứng dụng di động: cất trong Keychain (iOS) hoặc Keystore (Android).

### 6.2. Thời hạn bao lâu là vừa?

Access token: 5 tới 15 phút. Refresh token: tùy ứng dụng, ngân hàng vài giờ, mạng xã hội vài tháng. Vì có xoay vòng, người dùng đều đặn thì không bao giờ bị đăng xuất. Nên đặt thêm một **trần tuyệt đối**, ví dụ 90 ngày kể từ lần đăng nhập, để không có phiên nào sống mãi.

### 6.3. Đổi mật khẩu thì làm gì?

Xóa **mọi** refresh token của người đó (`logoutEverywhere`), trừ thiết bị đang dùng nếu muốn. Người ta đổi mật khẩu thường vì nghi bị lộ.

### 6.4. Dọn bảng `refresh_tokens`

Mỗi 15 phút mỗi người thêm một dòng. Đặt tác vụ hẹn giờ mỗi đêm xóa những dòng đã hết hạn, và đặt index cho `expires_at`, `family`, `username`.

### 6.5. Đổi quyền của người dùng thì sao?

Quyền nằm trong access token cũ vẫn có hiệu lực tới khi hết hạn. Vì `refresh` đọc lại quyền từ database, chậm nhất 15 phút sau là đúng. Với thao tác nhạy cảm, kiểm tra quyền từ database chứ đừng tin token.

### 6.6. Có cần tự viết tất cả những thứ này không?

Dự án lớn thường dùng một máy chủ xác thực riêng như Keycloak, hoặc Spring Authorization Server. Tự viết như trên hợp với dự án vừa, và để bạn hiểu chúng làm gì bên trong. Xem [bài 4](./04-oauth2-login.md).

---

## 7. Đoán kết quả

### 7.1. Token hết hạn chưa?

Access token có hạn **1 phút**. Bạn gọi API ở giây thứ 90, dùng cấu hình mặc định.

<details>
<summary><b>Xem đáp án</b></summary>

**Vẫn được, 200.** Bộ kiểm tra mặc định cho phép đồng hồ hai máy **lệch nhau 60 giây**. Token thật sự bị từ chối ở giây thứ 120. Khi viết test hết hạn, nhiều người tưởng code hỏng vì điều này.

</details>

### 7.2. Đăng xuất

An bấm đăng xuất. Bảng `refresh_tokens` không còn dòng nào của An. Một phút trước, kẻ xấu đã chép được **access token**. Hắn làm được gì?

<details>
<summary><b>Xem đáp án</b></summary>

Gọi API bằng tên An cho tới khi access token hết hạn, tối đa 15 phút (cộng 60 giây lệch đồng hồ). Sau đó hết đường, vì không có refresh token. Muốn chặn ngay thì cần danh sách chặn ở mục 5.

</details>

---

## 8. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Người dùng thỉnh thoảng bị đá ra ngoài | Nhiều request cùng refresh một lúc | Phía giao diện chỉ refresh một lần, các request khác đợi |
| Phát hiện dùng lại mà kẻ trộm vẫn vào được | Ngoại lệ làm hủy luôn câu xóa | `noRollbackFor` |
| Cookie không được gửi | `Path` không khớp, hoặc `Secure` trên HTTP | Kiểm tra trong F12, mục Application |
| `No serializer`, `JwtEncodingException` khi tạo token | Khóa bí mật ngắn hơn 32 byte | Dùng khóa đủ dài |
| Lộ database là lộ mọi phiên | Lưu refresh token nguyên văn | Lưu bản băm |
| Hai trang khác tên miền, cookie mất | `SameSite=Strict` | Đặt API cùng tên miền gốc, hoặc `Lax` và cân nhắc CSRF |

---

## 9. Tóm tắt nhanh

- Access token ngắn, đi khắp nơi, không tra sổ. Refresh token dài, chỉ tới `/auth`, có trong database.
- Database giữ **bản băm**. Trình duyệt giữ trong cookie `HttpOnly`, `Path=/auth`.
- Dùng xong là đổi. Dùng lại token cũ thì hủy cả family.
- `markUsed` bằng `UPDATE ... WHERE used_at IS NULL` để an toàn khi có nhiều request.
- Đăng xuất là xóa refresh token. Cần chặn ngay thì thêm denylist trong Redis.
- Đổi mật khẩu thì xóa mọi phiên.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Sắp xếp

Xếp theo thứ tự xảy ra: a) API trả 401 b) gọi `/auth/refresh` c) đăng nhập d) access token hết hạn e) gửi lại request cũ với token mới f) nhận access và refresh token

<details>
<summary><b>Xem đáp án</b></summary>

c, f, d, a, b, e.

</details>

### 10.2. Vừa: Trần 90 ngày

Hiện tại người dùng đều đặn thì phiên sống mãi. Thêm quy định: quá 90 ngày kể từ **lần đăng nhập đầu**, phải đăng nhập lại. Sửa ở đâu?

<details>
<summary><b>Gợi ý</b></summary>

Mọi token trong một family cần nhớ một mốc thời gian chung.

</details>

<details>
<summary><b>Lời giải</b></summary>

Thêm cột `sessionStartedAt` vào `RefreshToken`. Khi `login` thì đặt là lúc này, khi `refresh` thì **chép lại** từ token cũ, không đặt mới. Hạn của token mới là mốc nào tới trước:

```java
Instant hardLimit = sessionStartedAt.plus(Duration.ofDays(90));
Instant normal = Instant.now().plus(REFRESH_LIFE);
Instant expiresAt = normal.isBefore(hardLimit) ? normal : hardLimit;
```

</details>

### 10.3. Khó: Khoảng ân hạn

Mạng chậm: máy chủ đã đổi token nhưng câu trả lời bị rớt. Ứng dụng gửi lại **token cũ**, và bị coi là kẻ trộm. Người dùng thật bị đá ra. Sửa thế nào mà vẫn an toàn?

<details>
<summary><b>Gợi ý</b></summary>

Cho phép dùng lại trong một khoảng rất ngắn sau lần dùng đầu tiên.

</details>

<details>
<summary><b>Lời giải</b></summary>

Nếu `usedAt` cách hiện tại **dưới 10 giây**, coi là gửi lại do mạng: cấp một cặp token mới trong cùng family, không hủy. Quá 10 giây thì xử lý như bị trộm.

Đánh đổi: kẻ trộm có 10 giây để dùng ké. Vì cả hai nhánh đều cùng family, lần refresh kế tiếp của một trong hai bên vẫn sẽ lộ ra. Nhiều dịch vụ xác thực lớn có tùy chọn này, thường gọi là "reuse interval" hoặc "grace period".

</details>

---

## 11. Câu hỏi ôn tập

### Hai token

<details>
<summary><b>Câu 1:</b> Vì sao không dùng một JWT sống 30 ngày cho đơn giản?</summary>

Bị lộ là kẻ xấu dùng được 30 ngày, và không thu hồi được.

</details>

<details>
<summary><b>Câu 2:</b> Access token và refresh token khác nhau gì?</summary>

Access ngắn hạn, gửi tới mọi API. Refresh dài hạn, chỉ dùng để xin access mới.

</details>

<details>
<summary><b>Câu 3:</b> Vì sao access token nên ngắn hạn?</summary>

Nó đi khắp nơi nên dễ lộ, và máy chủ không thu hồi được.

</details>

<details>
<summary><b>Câu 4:</b> Refresh token có cần là JWT không?</summary>

Không. Chuỗi ngẫu nhiên đủ dài là tốt nhất, vì đằng nào cũng tra database.

</details>

<details>
<summary><b>Câu 5:</b> Khi access token hết hạn, ứng dụng làm gì?</summary>

Nhận 401, gọi `/auth/refresh`, rồi gửi lại request cũ với token mới.

</details>

### Cất giữ

<details>
<summary><b>Câu 6:</b> Database lưu refresh token dạng nào?</summary>

Bản băm SHA-256, để lộ database cũng không dùng được.

</details>

<details>
<summary><b>Câu 7:</b> Vì sao SHA-256 là đủ mà không cần BCrypt?</summary>

Token là 32 byte ngẫu nhiên, không thể dò như mật khẩu do người đặt.

</details>

<details>
<summary><b>Câu 8:</b> Trình duyệt nên cất refresh token ở đâu?</summary>

Cookie `HttpOnly`, `Secure`, `SameSite`, `Path=/auth`.

</details>

<details>
<summary><b>Câu 9:</b> Vì sao không nên để token trong <code>localStorage</code>?</summary>

Một lỗi XSS là JavaScript của kẻ xấu đọc được ngay.

</details>

<details>
<summary><b>Câu 10:</b> Access token để ở đâu trong ứng dụng React?</summary>

Trong biến ở bộ nhớ. Tải lại trang thì xin lại bằng refresh token.

</details>

<details>
<summary><b>Câu 11:</b> <code>Path=/auth</code> trên cookie để làm gì?</summary>

Trình duyệt chỉ gửi cookie tới các địa chỉ `/auth`, bớt cơ hội lộ.

</details>

### Xoay vòng

<details>
<summary><b>Câu 12:</b> Rotation là gì?</summary>

Mỗi lần dùng refresh token thì cấp cái mới, cái cũ hết giá trị.

</details>

<details>
<summary><b>Câu 13:</b> Token family là gì?</summary>

Tất cả refresh token sinh ra từ một lần đăng nhập.

</details>

<details>
<summary><b>Câu 14:</b> Một refresh token được dùng lần thứ hai nói lên điều gì?</summary>

Có hai người đang giữ nó, tức là đã bị trộm.

</details>

<details>
<summary><b>Câu 15:</b> Khi đó máy chủ làm gì?</summary>

Hủy cả family, bắt đăng nhập lại.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao không chỉ hủy token đang bị dùng lại?</summary>

Kẻ trộm có thể đang giữ token mới nhất trong family.

</details>

<details>
<summary><b>Câu 17:</b> Vì sao cần <code>noRollbackFor</code> ở phương thức <code>refresh</code>?</summary>

Ngoại lệ làm hủy transaction, câu xóa family cũng bị hủy theo.

</details>

<details>
<summary><b>Câu 18:</b> <code>UPDATE ... WHERE used_at IS NULL</code> có lợi gì hơn đọc rồi kiểm tra?</summary>

Hai request cùng lúc chỉ có một cái đổi được dòng, không bị lọt cả hai.

</details>

<details>
<summary><b>Câu 19:</b> Mười request cùng nhận 401 thì giao diện nên làm gì?</summary>

Chỉ gọi refresh một lần, chín request còn lại đợi kết quả.

</details>

### Đăng xuất

<details>
<summary><b>Câu 20:</b> Đăng xuất với token thực chất là làm gì?</summary>

Xóa refresh token ở máy chủ và xóa cookie.

</details>

<details>
<summary><b>Câu 21:</b> Sau khi đăng xuất, access token cũ còn dùng được không?</summary>

Còn, tới khi hết hạn, trừ khi có danh sách chặn.

</details>

<details>
<summary><b>Câu 22:</b> Danh sách chặn lưu gì và lưu bao lâu?</summary>

Mã `jti` của token, đúng bằng thời gian còn lại của token đó.

</details>

<details>
<summary><b>Câu 23:</b> Nhược điểm của danh sách chặn?</summary>

Mỗi request phải hỏi thêm Redis.

</details>

<details>
<summary><b>Câu 24:</b> "Đăng xuất mọi thiết bị" làm thế nào?</summary>

Xóa mọi refresh token của người dùng đó.

</details>

<details>
<summary><b>Câu 25:</b> Đổi mật khẩu nên kèm theo việc gì?</summary>

Hủy các phiên đang đăng nhập.

</details>

### Vận dụng

<details>
<summary><b>Câu 26:</b> Token hết hạn 30 giây mà vẫn dùng được, vì sao?</summary>

Bộ kiểm tra cho phép lệch đồng hồ 60 giây.

</details>

<details>
<summary><b>Câu 27:</b> Hạ quyền một người, bao lâu sau có hiệu lực?</summary>

Chậm nhất khi access token hiện tại hết hạn.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao nên có trần tuyệt đối cho phiên?</summary>

Xoay vòng làm phiên có thể sống mãi nếu dùng đều đặn.

</details>

<details>
<summary><b>Câu 29:</b> Bảng refresh token phình to thì làm gì?</summary>

Tác vụ hẹn giờ xóa dòng hết hạn, có index cho `expires_at`.

</details>

<details>
<summary><b>Câu 30:</b> Khi nào nên dùng máy chủ xác thực riêng thay vì tự viết?</summary>

Nhiều ứng dụng dùng chung tài khoản, cần đăng nhập một lần, cần xác thực nhiều lớp.

</details>

---

| [« Bài 2: Đăng nhập bằng form](./02-form-login-and-sessions.md) | [Về đầu trang](#bài-3-refresh-token-và-đăng-xuất-thật-sự-token-lifecycle) | [Bài 4: Đăng nhập bằng Google, GitHub »](./04-oauth2-login.md) |
| :--- | :---: | ---: |
