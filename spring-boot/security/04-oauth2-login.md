# Bài 4: Đăng nhập bằng Google, GitHub (OAuth2 và OpenID Connect)

> **Spring Boot · Security · Bài 4/4**
>
> Nút "Đăng nhập bằng Google" chỉ cần **ba dòng cấu hình**. Nhưng khi nó hỏng, bạn phải hiểu bảy bước chuyển hướng phía sau. Bài này dựng luôn một "Google thu nhỏ" trên máy bạn để nhìn rõ từng bước, rồi dạy cách lưu người dùng và gọi API của dịch vụ khác.

**Sau bài này bạn sẽ nắm được:**

- [x] Kể được bảy bước của đăng nhập qua bên thứ ba
- [x] Cấu hình đăng nhập bằng Google và GitHub
- [x] Tự dựng máy chủ xác thực với Spring Authorization Server
- [x] Lưu người dùng vào bảng của mình, nối đúng tài khoản
- [x] Gọi API giữa hai dịch vụ bằng `client_credentials`

**Bản đồ bài học:**

```mermaid
mindmap
  root((OAuth2 và OIDC))
    Ai tham gia
      Người dùng
      Ứng dụng
      Máy chủ xác thực
      API
    Đăng nhập
      Chuyển hướng
      Mã code
      Đổi lấy token
      ID token
    Trong Spring Boot
      Google
      GitHub
      Máy chủ của mình
    Sau khi vào
      Lưu người dùng
      Nối tài khoản
    Máy gọi máy
      client credentials
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mở F12, thẻ Network, bật "Preserve log", bấm "Đăng nhập bằng Google" ở một trang bất kỳ. Tìm tham số `code=` và `state=` trên địa chỉ.
> 2. Khi dạy, cho bốn bạn đóng bốn vai: An, trang Sao Mai, Google, và danh bạ của Google. Truyền tay nhau tờ giấy ghi mã.
> 3. Chạy hai ứng dụng ở mục 3. Tự làm "Google" một lần thì không còn gì bí ẩn.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1](./01-security-internals.md), [Bài 2: session](./02-form-login-and-sessions.md), [JWT](../basics/16-security-and-jwt.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Ứng dụng web cần `spring-boot-starter-security-oauth2-client`. Máy chủ xác thực cần `spring-boot-starter-security-oauth2-authorization-server`.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Mục 2 (Google, GitHub) cần tài khoản thật của bạn nên chỉ có cấu hình. Từ mục 3, mọi thứ chạy thật với máy chủ xác thực tự dựng, dùng đúng các bước như Google.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Bảy bước](#1-bảy-bước)
2. [Cấu hình với Google và GitHub](#2-cấu-hình-với-google-và-github)
3. [Tự dựng một "Google thu nhỏ"](#3-tự-dựng-một-google-thu-nhỏ)
4. [Lưu người dùng vào bảng của mình](#4-lưu-người-dùng-vào-bảng-của-mình)
5. [Máy gọi máy: client_credentials](#5-máy-gọi-máy-client_credentials)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An tới thư viện tỉnh làm thẻ. Cô thủ thư cần biết An là ai. Có một cách rất tệ: "Em đưa cô **chìa khóa nhà**, cô qua nhà em xem hộ khẩu".

Thư viện làm cách khác. Cô đưa An một tờ giấy: "Em cầm giấy này **qua phường**, xin xác nhận tên và ngày sinh thôi nhé".

An qua phường. Ở phường, An chìa giấy tờ thật. Cán bộ hỏi: "Thư viện tỉnh muốn biết **tên và ngày sinh** của em, em đồng ý không?". An gật đầu. Cán bộ không đưa hồ sơ cho An cầm, mà đưa một **mẩu giấy có mã số**, dùng một lần, hết hạn sau vài phút.

An mang mẩu giấy về đưa cô thủ thư. Cô gọi **đường dây riêng** tới phường, đọc mã số kèm **mật khẩu của thư viện**. Phường đọc cho cô: "Nguyễn An, sinh năm 2005".

Thư viện không bao giờ thấy chìa khóa nhà An. Ai nhặt được mẩu giấy giữa đường cũng vô ích, vì không có mật khẩu của thư viện.

![An, thư viện và phường: tờ giấy giới thiệu, mẩu giấy có mã, và cuộc gọi qua đường dây riêng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-security/04-story.png)

Đối chiếu sang OAuth2:

- Chìa khóa nhà là **mật khẩu Google**. Đừng bao giờ đưa cho trang khác.
- Thư viện là **client** (trang Sao Mai). Phường là **authorization server** (Google).
- "Tên và ngày sinh thôi" là **scope**. An gật đầu là **consent**.
- Mẩu giấy là **authorization code**. Mật khẩu của thư viện là **client secret**.
- Cuộc gọi riêng là bước **đổi code lấy token**, từ máy chủ tới máy chủ.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **OAuth2** | Cách cho phép ứng dụng truy cập thay mình mà không đưa mật khẩu | Quy trình xin xác nhận |
| **OpenID Connect (OIDC)** | Lớp thêm trên OAuth2 để biết **bạn là ai** | "Xác nhận tên và ngày sinh" |
| **Client** | Ứng dụng muốn đăng nhập người dùng | Thư viện |
| **Authorization server** | Nơi giữ mật khẩu và phát token | Phường |
| **Scope** | Phạm vi được phép | Chỉ tên và ngày sinh |
| **Authorization code** | Mã dùng một lần để đổi lấy token | Mẩu giấy có mã số |
| **ID token** | JWT nói người dùng là ai | Lời xác nhận của phường |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2 | Hiểu bảy bước, cấu hình đăng nhập bằng Google |
| **Lần hai** | 3, 4 | Tự dựng máy chủ xác thực, lưu người dùng vào bảng |
| **Khi ôn phỏng vấn** | 5, 6 | Gọi API giữa các dịch vụ, trả lời về state, PKCE, ID token |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Bảy bước

```mermaid
sequenceDiagram
    participant B as Trình duyệt của An
    participant W as Sao Mai (client)
    participant G as Google (authorization server)
    B->>W: 1. bấm "Đăng nhập bằng Google"
    W-->>B: 2. sang Google, kèm client_id, scope, state
    B->>G: 3. đăng nhập, bấm đồng ý
    G-->>B: 4. quay về Sao Mai, kèm code, state
    B->>W: 5. đưa code
    W->>G: 6. đổi code và client_secret lấy token
    G-->>W: access token, ID token
    W-->>B: 7. tạo session, vào trang chủ
```

- Mật khẩu chỉ được gõ ở **trang của Google**. Sao Mai không bao giờ thấy.
- Token đi ở bước 6, **từ máy chủ tới máy chủ**. Trình duyệt chỉ thấy `code`, mà `code` không có `client_secret` thì vô dụng.
- Sau bước 7, Sao Mai dùng session bình thường như [bài 2](./02-form-login-and-sessions.md). Google không còn liên quan.

---

## 2. Cấu hình với Google và GitHub

**Bước 1.** Đăng ký ứng dụng. Google: Google Cloud Console, mục Credentials, tạo OAuth client ID. GitHub: Settings, Developer settings, OAuth Apps. Điền địa chỉ quay về:

```text
http://localhost:8080/login/oauth2/code/google
http://localhost:8080/login/oauth2/code/github
```

**Bước 2.** Chép `client-id` và `client-secret`:

```properties
spring.security.oauth2.client.registration.google.client-id=${GOOGLE_CLIENT_ID}
spring.security.oauth2.client.registration.google.client-secret=${GOOGLE_CLIENT_SECRET}
spring.security.oauth2.client.registration.github.client-id=${GITHUB_CLIENT_ID}
spring.security.oauth2.client.registration.github.client-secret=${GITHUB_CLIENT_SECRET}
```

**Bước 3.** Không có bước 3. Mở `http://localhost:8080` là thấy trang chọn cách đăng nhập. Spring Boot biết sẵn địa chỉ của Google, GitHub, Facebook, X, Okta. Bên khác thì thêm `issuer-uri` như mục 3.

> [!WARNING]
> `client-secret` là mật khẩu của ứng dụng. Để trong biến môi trường, không đưa lên GitHub. Lỡ đưa lên rồi thì **tạo cái mới**, xóa file thôi là không đủ vì lịch sử git vẫn còn.

---

## 3. Tự dựng một "Google thu nhỏ"

Hai dự án chạy cùng lúc. Dự án thứ nhất, cổng **9000**, giữ tài khoản và phát token:

```java
// com/example/auth/AuthApplication.java
package com.example.auth;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.oauth2.server.authorization.token.JwtEncodingContext;
import org.springframework.security.oauth2.server.authorization.token.OAuth2TokenCustomizer;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;

@SpringBootApplication
public class AuthApplication {

    public static void main(String[] args) { SpringApplication.run(AuthApplication.class, args); }

    @Bean
    UserDetailsService users() {
        return new InMemoryUserDetailsManager(User.withUsername("an").password("{noop}123").roles("USER").build());
    }

    @Bean
    OAuth2TokenCustomizer<JwtEncodingContext> profileClaims() {               // ghi thêm tên, email vào token
        return context -> {
            if (context.getPrincipal().getName().equals("an")) {
                context.getClaims().claim("name", "Nguyễn An").claim("email", "an@x.vn");
            }
        };
    }
}
```

```properties
# auth.properties
server.port=9000
server.servlet.session.cookie.name=AUTHSESSION

spring.security.oauth2.authorizationserver.client.web.registration.client-id=sao-mai
spring.security.oauth2.authorizationserver.client.web.registration.client-secret={noop}bi-mat
spring.security.oauth2.authorizationserver.client.web.registration.client-authentication-methods=client_secret_basic
spring.security.oauth2.authorizationserver.client.web.registration.authorization-grant-types=authorization_code,refresh_token
spring.security.oauth2.authorizationserver.client.web.registration.redirect-uris=http://localhost:8080/login/oauth2/code/saomai-id
spring.security.oauth2.authorizationserver.client.web.registration.scopes=openid,profile
```

Dự án thứ hai, cổng **8080**, là trang web của bạn:

```properties
# application.properties
spring.security.oauth2.client.registration.saomai-id.client-id=sao-mai
spring.security.oauth2.client.registration.saomai-id.client-secret=bi-mat
spring.security.oauth2.client.registration.saomai-id.scope=openid,profile
spring.security.oauth2.client.provider.saomai-id.issuer-uri=http://localhost:9000
```

```java
// HomeController.java
package com.example.demo;

import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.oauth2.core.oidc.user.OidcUser;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HomeController {
    @GetMapping("/")
    public String home(@AuthenticationPrincipal OidcUser user) {
        return "xin chào " + user.getFullName() + ", mã " + user.getSubject() + ", email " + user.getEmail();
    }
}
```

(Trong ví dụ này file cấu hình của dự án thứ nhất tên `auth.properties` để dễ phân biệt. Dự án thật thì mỗi dự án một file `application.properties`.)

Chỉ cần `issuer-uri`, Spring tự hỏi máy chủ xác thực mọi địa chỉ còn lại, ở `http://localhost:9000/.well-known/openid-configuration`.

Giờ đi từng bước. **Bước 1 và 2**, Sao Mai chuyển An sang máy chủ xác thực:

```console
$ curl -s -c an.jar -o /dev/null -w "%{redirect_url}\n" localhost:8080/oauth2/authorization/saomai-id | sed -E 's/%20/ /g; s/(state|nonce|code_challenge)=[^&]*/\1=.../g' | tr '&' '\n'
http://localhost:9000/oauth2/authorize?response_type=code
client_id=sao-mai
scope=openid profile
state=...
redirect_uri=http://localhost:8080/login/oauth2/code/saomai-id
nonce=...
code_challenge=...
code_challenge_method=S256
```

**Bước 3 tới 7**, An đăng nhập ở cổng 9000, rồi bị đẩy qua đẩy lại cho tới khi về trang chủ:

```console
$ curl -siL -c an.jar -b an.jar -d "username=an&password=123&_csrf=$(cat token.txt)" localhost:9000/login | grep -E '^Location' | sed -E 's/=[^&]{25,}/=.../g'
Location: http://localhost:9000/oauth2/authorize?response_type=code&client_id=sao-mai&scope=openid%20profile&state=...&redirect_uri=...&nonce=...&code_challenge=...&code_challenge_method=S256&continue
Location: http://localhost:8080/login/oauth2/code/saomai-id?code=...&state=...
Location: http://localhost:8080/?continue
$ curl -s -b an.jar localhost:8080/
xin chào Nguyễn An, mã an, email an@x.vn
```

Ba dòng `Location` là ba lần chuyển hướng: quay lại trang xin phép, về Sao Mai kèm `code`, rồi vào trang chủ. Bước 6 (đổi code lấy token) **không hiện ra ở đây**, vì nó đi thẳng từ máy chủ 8080 tới 9000, trình duyệt không thấy.

> [!NOTE]
> `server.servlet.session.cookie.name=AUTHSESSION` không thừa. Trình duyệt phân biệt cookie theo **tên miền, không theo cổng**. Hai ứng dụng cùng ở `localhost`, cùng tên cookie `JSESSIONID` thì cái này xóa phiên của cái kia, và bạn bị vòng lặp đăng nhập khó hiểu.

---

## 4. Lưu người dùng vào bảng của mình

Google cho biết "đây là An". Đơn hàng, khóa học của An thì vẫn ở database của bạn. Lần đầu đăng nhập phải tạo một dòng, lần sau thì tìm lại:

```java
@Service
public class SocialUserService extends OidcUserService {

    private final AccountRepository accounts;
    public SocialUserService(AccountRepository accounts) { this.accounts = accounts; }

    @Override
    @Transactional
    public OidcUser loadUser(OidcUserRequest request) {
        OidcUser user = super.loadUser(request);
        String provider = request.getClientRegistration().getRegistrationId();        // "google"
        Account account = accounts.findByProviderAndSubject(provider, user.getSubject())
                .orElseGet(() -> accounts.save(new Account(provider, user.getSubject(), user.getEmail(), user.getFullName())));

        Set<GrantedAuthority> authorities = new HashSet<>(user.getAuthorities());
        account.getRoles().forEach(role -> authorities.add(new SimpleGrantedAuthority("ROLE_" + role)));   // quyền của MÌNH
        return new DefaultOidcUser(authorities, user.getIdToken(), user.getUserInfo());
    }
}
```

```java
.oauth2Login(login -> login.userInfoEndpoint(info -> info.oidcUserService(socialUserService)))
```

Hai điều phải nhớ:

- **Khóa là cặp `provider` và `sub`**, không phải email. Email đổi được, có khi trống (GitHub cho phép ẩn). `sub` thì không bao giờ đổi.
- Google chỉ nói **bạn là ai**. **Bạn được làm gì** (role) là chuyện của bảng bên bạn.

> [!WARNING]
> Đã có tài khoản `an@x.vn` đăng ký bằng mật khẩu, nay có người vào bằng Google với cùng email. Tự động nối hai tài khoản chỉ an toàn khi bên kia **xác nhận email đã kiểm tra** (`email_verified = true`). Nếu không, kẻ xấu tạo tài khoản ở bên kia với email của người khác rồi chiếm tài khoản của họ. An toàn nhất: bắt đăng nhập bằng mật khẩu một lần rồi mới nối.

GitHub không hỗ trợ OIDC, chỉ có OAuth2. Khi đó kế thừa `DefaultOAuth2UserService`, và người dùng là `OAuth2User` thay vì `OidcUser`.

---

## 5. Máy gọi máy: `client_credentials`

*Phần nâng cao, lần đầu học có thể bỏ qua.*

Mỗi đêm, dịch vụ báo cáo gọi API của dịch vụ khóa học. Không có người dùng nào ở đây để bấm "đồng ý". Dịch vụ tự xưng bằng `client_id` và `client_secret` của chính nó:

```java
// com/example/auth/AuthApplication.java
package com.example.auth;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class AuthApplication {
    public static void main(String[] args) { SpringApplication.run(AuthApplication.class, args); }
}
```

```properties
# auth.properties
server.port=9000
spring.security.oauth2.authorizationserver.client.report.registration.client-id=report-service
spring.security.oauth2.authorizationserver.client.report.registration.client-secret={noop}bi-mat
spring.security.oauth2.authorizationserver.client.report.registration.client-authentication-methods=client_secret_basic
spring.security.oauth2.authorizationserver.client.report.registration.authorization-grant-types=client_credentials
spring.security.oauth2.authorizationserver.client.report.registration.scopes=courses:read
```

```java
// com/example/course/CourseApplication.java
package com.example.course;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
@RestController
public class CourseApplication {

    public static void main(String[] args) { SpringApplication.run(CourseApplication.class, args); }

    @GetMapping("/courses")
    public String courses(@AuthenticationPrincipal Jwt token) {
        return "danh sách khóa học, người gọi: " + token.getSubject();
    }

    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        return http
                .authorizeHttpRequests(auth -> auth.anyRequest().hasAuthority("SCOPE_courses:read"))
                .oauth2ResourceServer(oauth -> oauth.jwt(Customizer.withDefaults()))
                .build();
    }
}
```

```properties
# course.properties
server.port=8081
spring.security.oauth2.resourceserver.jwt.issuer-uri=http://localhost:9000
```

Dịch vụ báo cáo gọi sang. `OAuth2ClientHttpRequestInterceptor` tự xin token, giữ lại dùng tiếp, và xin cái mới khi hết hạn:

```properties
# application.properties
spring.security.oauth2.client.registration.courses.client-id=report-service
spring.security.oauth2.client.registration.courses.client-secret=bi-mat
spring.security.oauth2.client.registration.courses.authorization-grant-type=client_credentials
spring.security.oauth2.client.registration.courses.scope=courses:read
spring.security.oauth2.client.registration.courses.provider=saomai
spring.security.oauth2.client.provider.saomai.token-uri=http://localhost:9000/oauth2/token
```

```java
// CourseClientConfig.java
package com.example.demo;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.authentication.AnonymousAuthenticationToken;
import org.springframework.security.core.authority.AuthorityUtils;
import org.springframework.security.oauth2.client.AuthorizedClientServiceOAuth2AuthorizedClientManager;
import org.springframework.security.oauth2.client.OAuth2AuthorizedClientManager;
import org.springframework.security.oauth2.client.OAuth2AuthorizedClientService;
import org.springframework.security.oauth2.client.registration.ClientRegistrationRepository;
import org.springframework.security.oauth2.client.web.client.OAuth2ClientHttpRequestInterceptor;
import org.springframework.web.client.RestClient;

@Configuration
public class CourseClientConfig {

    @Bean
    OAuth2AuthorizedClientManager clientManager(ClientRegistrationRepository registrations, OAuth2AuthorizedClientService service) {
        return new AuthorizedClientServiceOAuth2AuthorizedClientManager(registrations, service);     // chạy được ngoài request
    }

    @Bean
    RestClient courseClient(OAuth2AuthorizedClientManager manager) {
        OAuth2ClientHttpRequestInterceptor token = new OAuth2ClientHttpRequestInterceptor(manager);
        token.setClientRegistrationIdResolver(request -> "courses");
        token.setPrincipalResolver(request -> new AnonymousAuthenticationToken(
                "report", "report-service", AuthorityUtils.createAuthorityList("ROLE_SERVICE")));
        return RestClient.builder().baseUrl("http://localhost:8081").requestInterceptor(token).build();
    }
}
```

```java
// DemoApplication.java
package com.example.demo;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.annotation.Bean;
import org.springframework.web.client.RestClient;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) { SpringApplication.run(DemoApplication.class, args); }

    @Bean
    CommandLineRunner report(RestClient courseClient) {
        return args -> System.out.println(courseClient.get().uri("/courses").retrieve().body(String.class));
    }
}
```

```console
$ curl -s -o /dev/null -w "không có token: %{http_code}\n" localhost:8081/courses
không có token: 401
$ curl -s -u report-service:bi-mat -d "grant_type=client_credentials&scope=courses:read" localhost:9000/oauth2/token | sed -E 's/"access_token":"[^"]{12}[^"]*"/"access_token":"eyJ..."/'
{"access_token":"eyJ...","scope":"courses:read","token_type":"Bearer","expires_in":299}
```

**Cửa sổ chạy ứng dụng in ra:**

```text
danh sách khóa học, người gọi: report-service
```

Dịch vụ khóa học **không gọi** máy chủ xác thực ở mỗi request. Nó tải khóa công khai một lần, rồi tự kiểm tra chữ ký JWT.

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. OAuth2 và OpenID Connect khác nhau gì?

OAuth2 trả lời "ứng dụng này **được làm gì** thay bạn", ví dụ đọc lịch. OIDC thêm phần "**bạn là ai**", bằng ID token. Đăng nhập là việc của OIDC. Dấu hiệu nhận biết: có scope `openid`.

### 6.2. Access token và ID token khác nhau gì?

**ID token** dành cho **client** đọc: tên, email, `sub`. **Access token** dành cho **API** đọc, client không nên mổ ra xem. Đừng gửi ID token tới API để xác thực.

### 6.3. `state` để làm gì?

Chuỗi ngẫu nhiên Sao Mai tạo ở bước 2, và phải nhận lại đúng ở bước 5. Không có nó, kẻ xấu có thể gửi cho bạn một đường dẫn chứa `code` của **hắn**, khiến bạn đăng nhập vào tài khoản của hắn mà không biết, rồi nhập thẻ ngân hàng vào đó.

### 6.4. PKCE là gì?

Client tạo một chuỗi bí mật cho **mỗi lần** đăng nhập, gửi trước bản băm (`code_challenge`), tới lúc đổi token mới đưa bản gốc. Ai trộm được `code` giữa đường cũng không đổi được. Bắt buộc với ứng dụng di động và React, vì chúng không giữ được `client_secret`. Ngày nay khuyên dùng cho mọi loại, và Spring Security 7 **tự bật sẵn**: nhìn lại dòng `code_challenge` ở mục 3.

### 6.5. React có nên tự làm OAuth2 không?

Cách được khuyên hiện nay: để **máy chủ** (Spring Boot) làm client, React chỉ dùng cookie session. Token không bao giờ xuống trình duyệt. Mẫu này gọi là BFF (Backend for Frontend).

### 6.6. Bấm "Đăng xuất" thì có thoát khỏi Google không?

Không. Chỉ hủy session bên bạn. Bấm "Đăng nhập bằng Google" lần nữa là vào thẳng, vì Google vẫn nhớ. Với máy chủ xác thực của công ty, muốn thoát cả hai thì dùng `OidcClientInitiatedLogoutSuccessHandler`.

### 6.7. Tự dựng hay dùng sẵn?

Một ứng dụng, chỉ cần nút Google: chỉ dùng phần client. Nhiều ứng dụng trong công ty dùng chung tài khoản: cần máy chủ xác thực riêng. Keycloak có sẵn giao diện quản trị. Spring Authorization Server hợp khi cần tùy biến sâu bằng Java.

---

## 7. Đoán kết quả

### 7.1. Báo lỗi gì?

Ở Google bạn khai địa chỉ quay về là `http://localhost:8080/login/oauth2/code/google`. Khi đưa lên mạng, ứng dụng chạy ở `https://saomai.vn` sau Nginx. Người dùng bấm đăng nhập.

<details>
<summary><b>Xem đáp án</b></summary>

**`redirect_uri_mismatch`.** Google chỉ chấp nhận địa chỉ đã khai, khớp **từng ký tự**. Khai thêm `https://saomai.vn/login/oauth2/code/google`. Nếu Google báo ứng dụng gửi lên `http://` thay vì `https://`, thêm `server.forward-headers-strategy=framework` để Spring tin header của Nginx.

</details>

### 7.2. Kẻ trộm `code`

Kẻ xấu nhìn thấy `code=abc` trên địa chỉ trong lịch sử trình duyệt của bạn. Hắn làm được gì?

<details>
<summary><b>Xem đáp án</b></summary>

Gần như **không gì cả**. `code` dùng một lần, đã được Sao Mai dùng rồi. Kể cả chưa dùng, hắn cũng cần `client_secret` và chuỗi gốc của PKCE.

</details>

---

## 8. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `redirect_uri_mismatch` | Địa chỉ quay về khác với khai báo | Khai đúng từng ký tự, kể cả `http`, `https` |
| `[authorization_request_not_found]` | Mất session giữa chừng: cookie trùng tên, nhiều máy chủ | Đổi tên cookie, dùng session chung |
| `invalid_client` | Sai secret, hoặc sai cách gửi | So lại, xem `client-authentication-methods` |
| Vòng lặp đăng nhập vô tận ở `localhost` | Hai ứng dụng dùng chung tên cookie | Đổi `server.servlet.session.cookie.name` |
| `user.getEmail()` là `null` | Chưa xin scope `email`, hoặc GitHub ẩn email | Thêm scope, xử lý trường hợp trống |
| Tạo tài khoản trùng mỗi lần đăng nhập | Tìm theo email thay vì `provider` và `sub` | Ràng buộc `UNIQUE (provider, subject)` |
| Ứng dụng không khởi động khi máy chủ xác thực tắt | `issuer-uri` được hỏi ngay lúc khởi động | Bật máy chủ xác thực trước, hoặc khai từng địa chỉ |

---

## 9. Tóm tắt nhanh

- Đăng nhập qua bên thứ ba: chuyển hướng, đồng ý, nhận `code`, đổi `code` lấy token ở phía sau.
- Google, GitHub: chỉ cần `client-id` và `client-secret`. Bên khác: thêm `issuer-uri`.
- OIDC cho biết bạn là ai, OAuth2 cho biết được làm gì.
- Lưu người dùng theo `provider` và `sub`. Role là của mình.
- Máy gọi máy: `client_credentials`, `RestClient` với `OAuth2ClientHttpRequestInterceptor`.
- `state` chống ghép nhầm phiên, PKCE chống trộm `code`.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Ai là ai?

Ứng dụng nhạc xin quyền đọc danh bạ Google của bạn để gợi ý bạn bè. Chỉ ra: client, authorization server, resource server, scope.

<details>
<summary><b>Xem đáp án</b></summary>

Client: ứng dụng nhạc. Authorization server: máy chủ đăng nhập của Google. Resource server: API danh bạ của Google. Scope: quyền đọc danh bạ.

</details>

### 10.2. Vừa: Chọn luồng

Chọn `authorization_code`, `authorization_code` kèm PKCE, hay `client_credentials`: a) trang web Spring Boot có nút Google b) ứng dụng Android c) tác vụ mỗi đêm đồng bộ dữ liệu giữa hai hệ thống d) trợ lý trên TV không có bàn phím

<details>
<summary><b>Xem đáp án</b></summary>

a) `authorization_code` (Spring Security 7 tự thêm PKCE). b) `authorization_code` kèm PKCE, không có secret. c) `client_credentials`. d) Luồng thứ tư: **device code**. TV hiện một mã ngắn, bạn gõ mã đó trên điện thoại.

</details>

### 10.3. Khó: Nối tài khoản

An đăng ký bằng email và mật khẩu từ năm ngoái. Hôm nay An bấm "Đăng nhập bằng Google" với cùng email. Thiết kế bảng và luồng để An vẫn thấy đơn hàng cũ, mà kẻ xấu không lợi dụng được.

<details>
<summary><b>Gợi ý</b></summary>

Một người dùng có thể có nhiều cách đăng nhập. Đó là quan hệ một nhiều.

</details>

<details>
<summary><b>Lời giải</b></summary>

Hai bảng:

- `users(id, name, email, password_hash NULL)`
- `user_identities(id, user_id, provider, subject, UNIQUE(provider, subject))`

Luồng khi vào bằng Google:

1. Tìm `(google, sub)` trong `user_identities`. Có thì đăng nhập người đó, xong.
2. Không có, và email chưa ai dùng: tạo `users` mới và một dòng identity.
3. Không có, nhưng email **đã có người dùng**: không tự nối. Hiện trang "Email này đã có tài khoản. Nhập mật khẩu để nối với Google". Đúng mật khẩu thì thêm dòng identity.

Trang cài đặt cho phép xem và gỡ từng cách đăng nhập, nhưng không cho gỡ cách cuối cùng.

</details>

---

## 11. Câu hỏi ôn tập

### Ý tưởng

<details>
<summary><b>Câu 1:</b> OAuth2 giải quyết vấn đề gì?</summary>

Cho ứng dụng khác truy cập thay bạn mà không phải đưa mật khẩu.

</details>

<details>
<summary><b>Câu 2:</b> Bốn vai trong OAuth2 là gì?</summary>

Người dùng, client, authorization server, resource server.

</details>

<details>
<summary><b>Câu 3:</b> OpenID Connect thêm gì vào OAuth2?</summary>

ID token, cho biết người dùng là ai. Dùng để đăng nhập.

</details>

<details>
<summary><b>Câu 4:</b> Mật khẩu Google được gõ ở đâu?</summary>

Chỉ ở trang của Google. Ứng dụng không bao giờ thấy.

</details>

<details>
<summary><b>Câu 5:</b> Scope là gì?</summary>

Phạm vi quyền ứng dụng xin, ví dụ `profile`, `email`.

</details>

<details>
<summary><b>Câu 6:</b> Consent là gì?</summary>

Bước người dùng đồng ý cho ứng dụng các quyền đó.

</details>

### Bảy bước

<details>
<summary><b>Câu 7:</b> Authorization code là gì?</summary>

Mã dùng một lần, sống vài phút, dùng để đổi lấy token.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao không trả token thẳng về trình duyệt ở bước 4?</summary>

Địa chỉ trên trình duyệt dễ lộ: lịch sử, log, tiện ích mở rộng.

</details>

<details>
<summary><b>Câu 9:</b> Đổi code lấy token diễn ra giữa ai với ai?</summary>

Máy chủ của client với authorization server, kèm `client_secret`.

</details>

<details>
<summary><b>Câu 10:</b> <code>state</code> chống điều gì?</summary>

Kẻ xấu ghép `code` của hắn vào phiên của bạn.

</details>

<details>
<summary><b>Câu 11:</b> PKCE chống điều gì?</summary>

Người trộm được `code` đem đi đổi lấy token.

</details>

<details>
<summary><b>Câu 12:</b> Loại ứng dụng nào không giữ được <code>client_secret</code>?</summary>

Ứng dụng di động và JavaScript chạy trong trình duyệt.

</details>

### Trong Spring Boot

<details>
<summary><b>Câu 13:</b> Cấu hình đăng nhập bằng Google cần tối thiểu gì?</summary>

`client-id` và `client-secret` trong `application.properties`.

</details>

<details>
<summary><b>Câu 14:</b> Địa chỉ quay về mặc định có dạng nào?</summary>

`/login/oauth2/code/{registrationId}`.

</details>

<details>
<summary><b>Câu 15:</b> <code>issuer-uri</code> giúp được gì?</summary>

Spring tự hỏi mọi địa chỉ còn lại từ trang `.well-known/openid-configuration`.

</details>

<details>
<summary><b>Câu 16:</b> Lấy tên và email người dùng ở đâu?</summary>

Tham số `@AuthenticationPrincipal OidcUser user`.

</details>

<details>
<summary><b>Câu 17:</b> Sau khi đăng nhập, ứng dụng nhớ người dùng bằng gì?</summary>

Session bình thường của chính ứng dụng.

</details>

<details>
<summary><b>Câu 18:</b> Vì sao hai ứng dụng ở <code>localhost</code> phải khác tên cookie?</summary>

Trình duyệt phân biệt cookie theo tên miền, không theo cổng.

</details>

### Lưu người dùng

<details>
<summary><b>Câu 19:</b> Nhận ra một người đăng nhập lại bằng khóa nào?</summary>

Cặp `provider` và `sub`.

</details>

<details>
<summary><b>Câu 20:</b> Vì sao không dùng email làm khóa?</summary>

Email đổi được, có thể trống, có thể chưa được xác nhận.

</details>

<details>
<summary><b>Câu 21:</b> Role của người dùng lấy từ đâu?</summary>

Từ database của ứng dụng, không phải từ Google.

</details>

<details>
<summary><b>Câu 22:</b> Tự động nối tài khoản theo email nguy hiểm khi nào?</summary>

Khi bên kia chưa xác nhận email đó thật sự thuộc về người dùng.

</details>

<details>
<summary><b>Câu 23:</b> GitHub khác Google ở điểm nào khi viết code?</summary>

GitHub không có OIDC, dùng `OAuth2User` và `DefaultOAuth2UserService`.

</details>

### Máy gọi máy và khác

<details>
<summary><b>Câu 24:</b> <code>client_credentials</code> dùng khi nào?</summary>

Dịch vụ gọi dịch vụ, không có người dùng tham gia.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao API không phải gọi máy chủ xác thực ở mỗi request?</summary>

JWT có chữ ký, API chỉ cần khóa công khai đã tải sẵn để tự kiểm tra.

</details>

<details>
<summary><b>Câu 26:</b> ID token và access token dành cho ai đọc?</summary>

ID token cho client, access token cho API.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao không gửi ID token tới API?</summary>

Nó nói bạn là ai với client, không nói bạn được làm gì ở API đó.

</details>

<details>
<summary><b>Câu 28:</b> Đăng xuất ứng dụng có thoát Google không?</summary>

Không, chỉ hủy session của ứng dụng.

</details>

<details>
<summary><b>Câu 29:</b> <code>redirect_uri_mismatch</code> sửa thế nào?</summary>

Khai đúng địa chỉ quay về ở bên Google, khớp từng ký tự.

</details>

<details>
<summary><b>Câu 30:</b> Khi nào cần máy chủ xác thực riêng?</summary>

Nhiều ứng dụng dùng chung tài khoản và đăng nhập một lần.

</details>

---

| [« Bài 3: Refresh token](./03-refresh-token-and-logout.md) | [Về đầu trang](#bài-4-đăng-nhập-bằng-google-github-oauth2-và-openid-connect) | [Nâng cao, bài 1: RabbitMQ »](../advanced/01-rabbitmq.md) |
| :--- | :---: | ---: |
