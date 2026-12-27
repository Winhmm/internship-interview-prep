# Bài 2: Đăng nhập bằng form và session (Form Login)

> **Spring Boot · Security · Bài 2/4**
>
> Trang web có người dùng thật cần đủ bộ: trang đăng nhập của riêng mình, đăng xuất, ghi nhớ đăng nhập, ẩn hiện menu theo quyền, chống giả mạo form. Tất cả dựa trên một ý tưởng cũ mà vẫn rất tốt: **session**.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu session và cookie phối hợp với nhau thế nào
- [x] Làm trang đăng nhập, đăng xuất, trang báo thiếu quyền
- [x] Ẩn hiện nút theo quyền ngay trong HTML
- [x] Hiểu CSRF bằng cách tự tấn công thử
- [x] Dùng "Ghi nhớ đăng nhập", giới hạn số thiết bị, đặt cookie an toàn

**Bản đồ bài học:**

```mermaid
mindmap
  root((Form và session))
    Cơ chế
      Session ở máy chủ
      Cookie ở trình duyệt
    Trang của mình
      Đăng nhập
      Đăng xuất
      Thiếu quyền
      sec authorize
    Kẻ xấu
      CSRF
      Session fixation
      Trộm cookie
    Tiện ích
      Ghi nhớ
      Giới hạn thiết bị
      Hết hạn
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Mở F12, thẻ **Application**, mục Cookies. Xóa dòng `JSESSIONID` rồi tải lại trang: bạn bị đăng xuất. Session hiện ra trước mắt.
> 2. Khi dạy, phát cho mỗi bạn một thẻ giữ xe có số. Số trên thẻ không nói gì về chiếc xe, chỉ người giữ xe mới tra được.
> 3. Mục 4: cho lớp đóng vai kẻ tấn công trước, rồi mới dạy cách chống.

> [!NOTE]
> **Kiến thức cần có trước:** [Bài 1: Bên trong Spring Security](./01-security-internals.md), [Spring MVC và Thymeleaf](../web/01-spring-mvc-and-thymeleaf.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cần `spring-boot-starter-webmvc`, `spring-boot-starter-security`, `spring-boot-starter-thymeleaf` và `thymeleaf-extras-springsecurity6`.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Trình duyệt được thay bằng `curl` với hai tùy chọn: `-c` lưu cookie vào file, `-b` gửi cookie từ file.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Session hoạt động thế nào?](#1-session-hoạt-động-thế-nào)
2. [Trang đăng nhập của riêng bạn](#2-trang-đăng-nhập-của-riêng-bạn)
3. [Đăng xuất](#3-đăng-xuất)
4. [CSRF: tự tấn công thử](#4-csrf-tự-tấn-công-thử)
5. [Ghi nhớ đăng nhập](#5-ghi-nhớ-đăng-nhập)
6. [Quản lý phiên](#6-quản-lý-phiên)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An gửi xe ở siêu thị. Chú giữ xe đưa An một **thẻ nhựa ghi số 47**, còn chiếc xe thì ghi vào sổ của chú: "47: xe wave đỏ, biển số ...".

Thẻ số 47 tự nó không nói gì cả. Nhặt được thẻ mà không có cuốn sổ thì cũng chỉ là miếng nhựa. Nhưng **ai cầm thẻ 47** ra cổng thì chú đưa xe 47. Chú không hỏi lại tên. Vì vậy phải giữ thẻ cho kỹ.

Có lần, một người lạ mặc áo giống nhân viên tới bàn An đang ngồi ăn, nói: "Anh ký giúp vào tờ này". An ký mà không đọc. Hóa ra đó là giấy **nhờ lấy xe giùm**. Chữ ký là thật, của An. Ý muốn thì không phải.

Từ đó siêu thị đổi quy định: giấy nhờ lấy xe phải in trên **mẫu có mã riêng**, mỗi thẻ một mã, chỉ quầy của siêu thị phát. Giấy người lạ tự in thì chữ ký thật cũng không được nhận.

![Thẻ giữ xe số 47 và cuốn sổ, tờ giấy của người lạ bị từ chối vì không có mã riêng](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-security/02-story.png)

Đối chiếu sang web:

- Cuốn sổ là **session** ở máy chủ. Thẻ 47 là cookie **`JSESSIONID`**.
- Mất thẻ là mất xe: lộ cookie là lộ phiên đăng nhập.
- Người lạ xin chữ ký là **CSRF**: request thật từ trình duyệt của bạn, nhưng không phải ý của bạn.
- Mã riêng trên mẫu giấy là **mã CSRF**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Session** | Ngăn nhớ của máy chủ dành cho một người đang truy cập | Một dòng trong sổ giữ xe |
| **Cookie** | Mẩu dữ liệu trình duyệt giữ và tự gửi kèm mọi request | Thẻ nhựa số 47 |
| **CSRF** | Trang khác lợi dụng trình duyệt của bạn để gửi request | Người lạ xin chữ ký |
| **Session fixation** | Kẻ xấu cho bạn dùng sẵn thẻ mà hắn đã biết số | Đưa thẻ đã chép lại số |
| **Remember me** | Cookie sống lâu, tự đăng nhập lại | Thẻ tháng |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Làm trang đăng nhập, đăng xuất, ẩn hiện menu theo quyền |
| **Lần hai** | 4, 5, 6 | Hiểu CSRF, ghi nhớ đăng nhập, quản lý phiên |
| **Khi ôn phỏng vấn** | 7 | Trả lời session hay JWT, cookie an toàn, nhiều máy chủ |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Session hoạt động thế nào?

```mermaid
sequenceDiagram
    participant B as Trình duyệt
    participant S as Máy chủ
    B->>S: POST /login (tên, mật khẩu)
    S->>S: đúng, tạo session A1, ghi "đây là An"
    S-->>B: Set-Cookie: JSESSIONID=A1
    B->>S: GET /courses, Cookie: JSESSIONID=A1
    S->>S: tra sổ: A1 là An
    S-->>B: trang của An
```

HTTP không nhớ gì giữa hai request. Cookie là cách để request sau nói: "tôi là người lúc nãy". Trong cookie **chỉ có mã số**, không có tên hay quyền. Mọi thứ nằm ở máy chủ, nên máy chủ muốn đuổi ai thì xóa dòng trong sổ là xong.

---

## 2. Trang đăng nhập của riêng bạn

Chỉ cần thêm Spring Security là đã có trang đăng nhập mặc định, bằng tiếng Anh. Dùng trang của mình:

```java
// SecurityConfig.java
package com.example.demo;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
public class SecurityConfig {

    @Bean
    SecurityFilterChain security(HttpSecurity http) throws Exception {
        return http
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/", "/css/**").permitAll()
                        .requestMatchers("/admin/**").hasRole("ADMIN")
                        .anyRequest().authenticated())
                .formLogin(form -> form
                        .loginPage("/login")                        // trang của mình
                        .defaultSuccessUrl("/courses")
                        .permitAll())
                .logout(logout -> logout.logoutSuccessUrl("/login?logout"))
                .exceptionHandling(ex -> ex.accessDeniedPage("/no-access"))
                .build();
    }

    @Bean
    UserDetailsService users() {
        return new InMemoryUserDetailsManager(
                User.withUsername("an").password("{noop}123").roles("STUDENT").build(),
                User.withUsername("thu").password("{noop}456").roles("ADMIN").build());
    }
}
```

```java
// PageController.java
package com.example.demo;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseBody;

@Controller
public class PageController {
    @GetMapping("/login") public String login() { return "login"; }
    @GetMapping("/courses") public String courses() { return "courses"; }
    @GetMapping("/admin") @ResponseBody public String admin() { return "trang quản trị"; }
    @RequestMapping("/no-access") @ResponseBody public String noAccess() { return "Bạn không có quyền vào trang này"; }
}
```

```html
<!-- templates/login.html -->
<!DOCTYPE html>
<html lang="vi" xmlns:th="http://www.thymeleaf.org">
<body>
<p th:if="${param.error}">Sai tên đăng nhập hoặc mật khẩu</p>
<p th:if="${param.logout}">Bạn đã đăng xuất</p>
<form th:action="@{/login}" method="post">
    <input name="username">
    <input name="password" type="password">
    <button>Đăng nhập</button>
</form>
</body>
</html>
```

```html
<!-- templates/courses.html -->
<!DOCTYPE html>
<html lang="vi" xmlns:th="http://www.thymeleaf.org" xmlns:sec="http://www.thymeleaf.org/extras/spring-security">
<body>
<p>Xin chào <b sec:authentication="name">tên</b></p>
<a sec:authorize="hasRole('ADMIN')" th:href="@{/admin}">Quản trị</a>
<a sec:authorize="hasRole('STUDENT')" th:href="@{/my-courses}">Khóa của tôi</a>
<form th:action="@{/logout}" method="post"><button>Đăng xuất</button></form>
</body>
</html>
```

Đi hết một vòng: chưa đăng nhập, sai mật khẩu, đúng mật khẩu:

```console
$ curl -si localhost:8080/courses
HTTP/1.1 302
Location: /login
$ curl -s -c an.jar localhost:8080/login | grep -oP 'name="_csrf" value="\K[^"]+' > token.txt
$ curl -si -b an.jar -d "username=an&password=sai&_csrf=$(cat token.txt)" localhost:8080/login
HTTP/1.1 302
Location: /login?error
$ curl -si -b an.jar -c an.jar -d "username=an&password=123&_csrf=$(cat token.txt)" localhost:8080/login
HTTP/1.1 302
Location: /courses
$ curl -s -b an.jar localhost:8080/courses
<p>Xin chào <b>an</b></p>
<a href="/my-courses">Khóa của tôi</a>
$ curl -s -b an.jar localhost:8080/admin
Bạn không có quyền vào trang này
```

Lệnh thứ hai mở trang đăng nhập, cất cookie và chép mã CSRF ra file. Trình duyệt tự làm hết những việc này.

- Bạn chỉ viết **trang** `GET /login`. Phần `POST /login` do Spring Security xử lý, không có controller nào.
- Hai ô nhập phải tên `username` và `password`, trừ khi đổi bằng `usernameParameter`.
- An là học viên nên không thấy liên kết "Quản trị", và có gõ thẳng địa chỉ thì vẫn bị chặn.
- Người dùng bị đưa tới trang đăng nhập khi đang mở `/courses`, thì đăng nhập xong sẽ **quay lại đúng chỗ đó**. Spring nhớ request cũ giúp bạn.

> [!WARNING]
> `sec:authorize` chỉ **giấu nút**. Nó không bảo vệ gì cả. Luật thật nằm ở `authorizeHttpRequests` và `@PreAuthorize`. Luôn cần cả hai.

---

## 3. Đăng xuất

Đăng xuất phải là `POST`, và làm ba việc: xóa session ở máy chủ, xóa thẻ `Authentication`, xóa cookie ghi nhớ nếu có.

```console
$ curl -s -b an.jar localhost:8080/courses | grep -oP 'name="_csrf" value="\K[^"]+' > token.txt
$ curl -si -b an.jar -d "_csrf=$(cat token.txt)" localhost:8080/logout
HTTP/1.1 302
Location: /login?logout
$ curl -si -b an.jar localhost:8080/courses
HTTP/1.1 302
Location: /login
```

Lần gọi cuối vẫn gửi **đúng cookie cũ**, nhưng máy chủ đã xóa dòng đó trong sổ. Đây là lợi thế lớn của session so với JWT: đăng xuất là có hiệu lực ngay.

---

## 4. CSRF: tự tấn công thử

An đang đăng nhập trang ngân hàng. An mở một trang lạ. Trong trang đó có:

```html
<form action="https://bank.example/transfer" method="post" id="f">
    <input type="hidden" name="to" value="ke-xau">
    <input type="hidden" name="amount" value="5000000">
</form>
<script>document.getElementById("f").submit();</script>
```

Trình duyệt gửi form tới ngân hàng và **tự kèm cookie** của ngân hàng. Với máy chủ, đó là request của An. Thử xem Spring Security phản ứng thế nào khi không có mã CSRF:

```java
// TransferController.java
package com.example.demo;

import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class TransferController {
    @PostMapping("/transfer")
    public String transfer(@RequestParam String to, @RequestParam int amount) { return "đã chuyển " + amount + " cho " + to; }
}
```

```console
$ curl -s -o /dev/null -w "%{http_code}\n" -b an.jar -d "to=ke-xau&amount=5000000" localhost:8080/transfer
403
```

An **đã đăng nhập**, cookie đúng, mà vẫn 403. Thiếu mã CSRF.

Mã này là một chuỗi ngẫu nhiên máy chủ cất trong session và in vào mỗi form của mình. Trang lạ gửi được request, nhưng **không đọc được** nội dung trang ngân hàng (trình duyệt cấm), nên không biết mã.

| Bạn đang làm | CSRF |
| :--- | :--- |
| Trang web dùng session, Thymeleaf | **Giữ**. Dùng `th:action` là mã tự có |
| React dùng cookie để đăng nhập | **Giữ**, cấu hình `csrf(csrf -> csrf.spa())` để JavaScript đọc mã từ cookie `XSRF-TOKEN` và gửi lại trong header |
| API dùng token trong header `Authorization` | Tắt được. Trình duyệt không tự gắn header này |

---

## 5. Ghi nhớ đăng nhập

Session thường hết hạn sau 30 phút không dùng, và mất khi đóng trình duyệt. "Ghi nhớ" thêm một cookie thứ hai, sống lâu:

```java
.rememberMe(remember -> remember
        .key("khoa-bi-mat-lay-tu-bien-moi-truong")
        .tokenValiditySeconds(14 * 24 * 3600)                     // 14 ngày
        .tokenRepository(tokenRepository))                        // JdbcTokenRepositoryImpl: cất ở database
```

```html
<label><input type="checkbox" name="remember-me"> Ghi nhớ đăng nhập</label>
```

| Cách cất | Đặc điểm |
| :--- | :--- |
| Mặc định: chữ ký trong cookie | Không cần bảng. Đổi mật khẩu thì mọi cookie cũ mất hiệu lực |
| `tokenRepository`: bảng `persistent_logins` | Mỗi lần dùng đổi mã mới. Phát hiện được cookie bị trộm, thu hồi từng thiết bị |

Người vào bằng cookie ghi nhớ nên bị hỏi lại mật khẩu khi làm việc nhạy cảm: đổi email, chuyển tiền. Luật `fullyAuthenticated()` chính là để làm vậy: nó từ chối người chỉ mới được "nhớ mặt".

---

## 6. Quản lý phiên

### 6.1. Đổi số thẻ khi đăng nhập

**Session fixation**: kẻ xấu lấy một thẻ trống số 99, dụ bạn dùng thẻ đó để đăng nhập. Giờ hắn cũng cầm thẻ 99, và 99 là bạn. Cách chống: **đăng nhập xong thì đổi số thẻ**. Spring làm sẵn:

```java
// SecurityConfig.java
package com.example.demo;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.session.HttpSessionEventPublisher;

@Configuration
public class SecurityConfig {

    @Bean
    SecurityFilterChain security(HttpSecurity http) throws Exception {
        return http
                .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
                .formLogin(Customizer.withDefaults())
                .sessionManagement(session -> session
                        .maximumSessions(1)                       // mỗi người một thiết bị
                        .expiredUrl("/login?expired"))
                .build();
    }

    @Bean
    HttpSessionEventPublisher sessionEvents() { return new HttpSessionEventPublisher(); }     // báo khi session bị hủy

    @Bean
    UserDetailsService users() {
        return new InMemoryUserDetailsManager(User.withUsername("an").password("{noop}123").roles("USER").build());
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
public class MeController { @GetMapping("/me") public String me(Principal user) { return user.getName(); } }
```

```console
$ curl -s -c a.jar localhost:8080/login | grep -oP 'name="_csrf"[^>]*value="\K[^"]+' > a.txt; awk '/JSESSIONID/{print $7}' a.jar > truoc.txt
$ curl -s -o /dev/null -b a.jar -c a.jar -d "username=an&password=123&_csrf=$(cat a.txt)" localhost:8080/login; awk '/JSESSIONID/{print $7}' a.jar > sau.txt
$ cmp -s truoc.txt sau.txt && echo "số thẻ giữ nguyên" || echo "số thẻ đã đổi"
số thẻ đã đổi
$ curl -s -b a.jar localhost:8080/me
an
$ curl -s -o /dev/null -b b.jar -c b.jar -d "username=an&password=123&_csrf=$(cat b.txt)" localhost:8080/login
$ curl -s -b b.jar localhost:8080/me
an
$ curl -si -b a.jar localhost:8080/me
HTTP/1.1 302
Location: /login?expired
```

### 6.2. Giới hạn thiết bị

Ở trên, An đăng nhập trên thiết bị thứ hai (`b.jar`), thiết bị đầu (`a.jar`) bị đẩy ra. Muốn ngược lại, giữ thiết bị đầu và từ chối thiết bị sau, thêm `.maxSessionsPreventsLogin(true)`.

### 6.3. Hết hạn và cookie an toàn

```properties
server.servlet.session.timeout=30m
server.servlet.session.cookie.http-only=true
server.servlet.session.cookie.secure=true
server.servlet.session.cookie.same-site=lax
```

| Thuộc tính | Chống gì |
| :--- | :--- |
| `http-only` | JavaScript không đọc được cookie, nên XSS không lấy trộm được |
| `secure` | Chỉ gửi qua HTTPS, không bị nghe lén giữa đường |
| `same-site=lax` | Trang khác gửi `POST` tới thì trình duyệt không kèm cookie. Lớp chống CSRF thứ hai |

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Session hay JWT?

![Chọn session hay JWT](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-security/02-choose.png)

| | Session | JWT |
| :--- | :--- | :--- |
| Dữ liệu nằm ở | Máy chủ | Trong token |
| Đăng xuất, khóa tài khoản | Có hiệu lực ngay | Phải chờ token hết hạn, hoặc tự thêm danh sách chặn |
| Nhiều máy chủ | Cần chỗ chứa chung | Không cần |
| CSRF | Phải chống | Không lo, nếu để trong header |
| Hợp với | Trang web | Ứng dụng di động, gọi giữa các dịch vụ |

"JWT hiện đại hơn session" là hiểu lầm phổ biến. Với một trang web bình thường, session đơn giản và an toàn hơn.

### 7.2. Chạy ba máy chủ thì session để đâu?

Session mặc định nằm trong bộ nhớ của một máy. Request sau rơi vào máy khác là bị bắt đăng nhập lại. Cách làm phổ biến: thêm `spring-boot-starter-session-data-redis`, mọi máy dùng chung session trong [Redis](../data/11-redis.md).

### 7.3. Vì sao đăng xuất không dùng `GET`?

Trang lạ chỉ cần đặt `<img src="https://trang-cua-ban/logout">` là đăng xuất được mọi người xem. `POST` kèm mã CSRF thì không.

### 7.4. Làm sao vừa có trang web dùng session, vừa có API dùng token?

Hai `SecurityFilterChain`, xem [bài 1, mục 6](./01-security-internals.md#6-mở-rộng).

### 7.5. Đăng ký xong muốn đăng nhập luôn?

Gọi `request.login(email, password)` ngay sau khi lưu tài khoản. Servlet API có sẵn, Spring Security nối vào giúp bạn.

---

## 8. Đoán kết quả

### 8.1. Nút bị giấu

Nút "Xóa" có `sec:authorize="hasRole('ADMIN')"`. Địa chỉ `POST /courses/5/delete` chỉ yêu cầu `authenticated()`. Học viên có xóa được không?

<details>
<summary><b>Xem đáp án</b></summary>

**Được.** Học viên không thấy nút, nhưng gửi thẳng request thì qua. Giấu nút là chuyện giao diện, không phải bảo mật.

</details>

### 8.2. Form bị 403

```html
<form action="/courses" method="post">...</form>
```

Trang này nằm trong ứng dụng Thymeleaf có Spring Security. Người dùng đã đăng nhập, bấm gửi. Kết quả?

<details>
<summary><b>Xem đáp án</b></summary>

**403.** Viết `action` thường thì Thymeleaf không chen ô ẩn `_csrf`. Đổi thành `th:action="@{/courses}"`.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `ERR_TOO_MANY_REDIRECTS` ở trang đăng nhập | Chính `/login` cũng đòi đăng nhập | `.permitAll()` cho `formLogin` |
| Trang đăng nhập mất CSS | `/css/**` bị chặn | Thêm vào `permitAll` |
| Gửi form là 403 | Thiếu mã CSRF | `th:action` |
| `sec:authorize` không có tác dụng | Thiếu `thymeleaf-extras-springsecurity6` | Thêm thư viện |
| Đăng nhập xong nhảy tới ảnh hoặc `/error` | Trình duyệt xin một file bị chặn, Spring nhớ request đó | Mở file tĩnh, hoặc `defaultSuccessUrl("/", true)` |
| `maximumSessions` đếm sai sau khi đăng xuất | Thiếu `HttpSessionEventPublisher` | Khai báo bean |
| Bị bắt đăng nhập lại ngẫu nhiên | Nhiều máy chủ, session không dùng chung | Session trong Redis |

---

## 10. Tóm tắt nhanh

- Session ở máy chủ, cookie `JSESSIONID` chỉ là số thẻ.
- `loginPage("/login")` và một trang HTML có `username`, `password`. `POST /login` do Spring xử lý.
- `sec:authorize` giấu nút, luật thật nằm ở cấu hình.
- CSRF: trình duyệt tự gửi cookie, nên phải có mã riêng. Dùng `th:action`.
- Đăng nhập xong đổi số session. Cookie đặt `http-only`, `secure`, `same-site`.
- Trang web: session. Ứng dụng di động, gọi giữa dịch vụ: token.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Chọn cấu hình

Với mỗi loại, giữ hay tắt CSRF, dùng session hay không? a) trang quản trị Thymeleaf b) API cho ứng dụng di động gửi `Authorization: Bearer ...` c) React gọi API, đăng nhập bằng cookie

<details>
<summary><b>Xem đáp án</b></summary>

a) Giữ CSRF, có session. b) Tắt CSRF, `STATELESS`. c) **Giữ** CSRF (dùng cookie là có nguy cơ), cấu hình `csrf.spa()`.

</details>

### 11.2. Vừa: Mỗi vai trò một trang chủ

Đăng nhập xong: admin tới `/admin`, học viên tới `/courses`.

```console
$ curl -si -b t.jar -d "username=thu&password=456&_csrf=$(cat t.txt)" localhost:8080/login
Location: /admin
$ curl -si -b t.jar -d "username=an&password=123&_csrf=$(cat t.txt)" localhost:8080/login
Location: /courses
```

<details>
<summary><b>Gợi ý</b></summary>

`formLogin` có `successHandler`. Nó nhận `Authentication`, trong đó có danh sách quyền.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// SecurityConfig.java
package com.example.demo;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.core.authority.AuthorityUtils;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
public class SecurityConfig {

    @Bean
    SecurityFilterChain security(HttpSecurity http) throws Exception {
        return http
                .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
                .formLogin(form -> form.successHandler((request, response, authentication) -> {
                    boolean admin = AuthorityUtils.authorityListToSet(authentication.getAuthorities()).contains("ROLE_ADMIN");
                    response.sendRedirect(admin ? "/admin" : "/courses");
                }))
                .build();
    }

    @Bean
    UserDetailsService users() {
        return new InMemoryUserDetailsManager(
                User.withUsername("an").password("{noop}123").roles("STUDENT").build(),
                User.withUsername("thu").password("{noop}456").roles("ADMIN").build());
    }
}
```

</details>

### 11.3. Khó: Danh sách thiết bị

Làm trang "Thiết bị đang đăng nhập" cho phép đăng xuất từng thiết bị. Cần những gì?

<details>
<summary><b>Gợi ý</b></summary>

`SessionRegistry` biết mọi phiên của một người. `SessionInformation` có `expireNow()`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
@Bean SessionRegistry sessionRegistry() { return new SessionRegistryImpl(); }
// trong cấu hình: .maximumSessions(5).sessionRegistry(sessionRegistry())

@GetMapping("/devices")
public String devices(Authentication auth, HttpSession current, Model model) {
    model.addAttribute("devices", registry.getAllSessions(auth.getPrincipal(), false));
    model.addAttribute("currentId", current.getId());
    return "devices";
}

@PostMapping("/devices/{id}/logout")
public String kick(@PathVariable String id, Authentication auth) {
    registry.getAllSessions(auth.getPrincipal(), false).stream()
            .filter(s -> s.getSessionId().equals(id))                 // chỉ phiên của CHÍNH mình
            .forEach(SessionInformation::expireNow);
    return "redirect:/devices";
}
```

Muốn hiện "Chrome trên Windows, 10 phút trước", lưu thêm `User-Agent` và địa chỉ IP vào bảng riêng khi đăng nhập thành công. Không in thẳng mã session ra HTML: dùng một mã khác đại diện cho nó. Chạy nhiều máy chủ thì cần Spring Session để `SessionRegistry` thấy được mọi máy.

</details>

---

## 12. Câu hỏi ôn tập

### Session và cookie

<details>
<summary><b>Câu 1:</b> Session nằm ở đâu, cookie nằm ở đâu?</summary>

Session ở máy chủ, cookie ở trình duyệt. Cookie chỉ chứa mã số của session.

</details>

<details>
<summary><b>Câu 2:</b> Vì sao HTTP cần cookie để nhớ người dùng?</summary>

Mỗi request độc lập, không có gì cho biết hai request là của cùng một người.

</details>

<details>
<summary><b>Câu 3:</b> Lộ cookie <code>JSESSIONID</code> thì sao?</summary>

Người cầm nó được coi là bạn, cho tới khi phiên hết hạn hoặc bị hủy.

</details>

<details>
<summary><b>Câu 4:</b> Xóa session ở máy chủ thì cookie còn dùng được không?</summary>

Không. Mã số không còn dòng nào trong sổ.

</details>

### Trang đăng nhập

<details>
<summary><b>Câu 5:</b> Bạn phải viết controller cho <code>POST /login</code> không?</summary>

Không, Spring Security xử lý. Bạn chỉ viết trang `GET /login`.

</details>

<details>
<summary><b>Câu 6:</b> Hai ô nhập phải đặt tên gì?</summary>

`username` và `password`, trừ khi cấu hình tên khác.

</details>

<details>
<summary><b>Câu 7:</b> Sai mật khẩu thì trình duyệt được đưa về đâu?</summary>

`/login?error`, trang kiểm tra `param.error` để hiện thông báo.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao trang đăng nhập bị chuyển hướng vô tận?</summary>

Quên cho phép truy cập `/login` khi chưa đăng nhập.

</details>

<details>
<summary><b>Câu 9:</b> Đăng nhập xong được đưa về đâu?</summary>

Trang người dùng định mở trước đó. Không có thì về `defaultSuccessUrl`.

</details>

<details>
<summary><b>Câu 10:</b> <code>sec:authorize</code> có bảo vệ được dữ liệu không?</summary>

Không, chỉ giấu nút. Phải có luật ở máy chủ.

</details>

<details>
<summary><b>Câu 11:</b> Trang báo thiếu quyền cấu hình ở đâu?</summary>

`exceptionHandling(ex -> ex.accessDeniedPage("/no-access"))`.

</details>

### CSRF

<details>
<summary><b>Câu 12:</b> CSRF lợi dụng điều gì?</summary>

Trình duyệt tự gửi kèm cookie dù request xuất phát từ trang khác.

</details>

<details>
<summary><b>Câu 13:</b> Mã CSRF chống được vì sao?</summary>

Trang lạ gửi được request nhưng không đọc được trang của bạn để lấy mã.

</details>

<details>
<summary><b>Câu 14:</b> Phương thức nào được Spring kiểm tra CSRF?</summary>

Những phương thức làm đổi dữ liệu: `POST`, `PUT`, `PATCH`, `DELETE`.

</details>

<details>
<summary><b>Câu 15:</b> Thymeleaf thêm mã CSRF vào form khi nào?</summary>

Khi form dùng `th:action`.

</details>

<details>
<summary><b>Câu 16:</b> API dùng <code>Authorization: Bearer</code> có cần CSRF không?</summary>

Không. Trình duyệt không tự gắn header đó.

</details>

<details>
<summary><b>Câu 17:</b> React đăng nhập bằng cookie có cần CSRF không?</summary>

Có. Dùng `csrf(csrf -> csrf.spa())`.

</details>

### Phiên và cookie an toàn

<details>
<summary><b>Câu 18:</b> Session fixation là gì?</summary>

Kẻ xấu cho nạn nhân dùng mã session hắn đã biết trước khi đăng nhập.

</details>

<details>
<summary><b>Câu 19:</b> Spring chống bằng cách nào?</summary>

Đổi mã session ngay khi đăng nhập thành công.

</details>

<details>
<summary><b>Câu 20:</b> <code>maximumSessions(1)</code> có tác dụng gì?</summary>

Đăng nhập ở thiết bị mới thì thiết bị cũ bị đẩy ra.

</details>

<details>
<summary><b>Câu 21:</b> <code>http-only</code> chống được gì?</summary>

JavaScript không đọc được cookie, nên XSS không lấy trộm được.

</details>

<details>
<summary><b>Câu 22:</b> <code>same-site=lax</code> làm gì?</summary>

Không gửi cookie kèm `POST` từ trang khác tới.

</details>

<details>
<summary><b>Câu 23:</b> "Ghi nhớ đăng nhập" hoạt động bằng gì?</summary>

Một cookie thứ hai sống lâu, dùng để tự đăng nhập lại khi session hết.

</details>

<details>
<summary><b>Câu 24:</b> <code>fullyAuthenticated()</code> khác <code>authenticated()</code> ở đâu?</summary>

Không chấp nhận người chỉ vào bằng cookie ghi nhớ.

</details>

<details>
<summary><b>Câu 25:</b> Bảng <code>persistent_logins</code> có lợi gì?</summary>

Thu hồi được từng thiết bị và phát hiện cookie bị trộm.

</details>

### Vận dụng

<details>
<summary><b>Câu 26:</b> Trang web bình thường nên chọn session hay JWT?</summary>

Session: đăng xuất có hiệu lực ngay, đơn giản hơn.

</details>

<details>
<summary><b>Câu 27:</b> Nhiều máy chủ thì session xử lý thế nào?</summary>

Dùng Spring Session, cất chung trong Redis.

</details>

<details>
<summary><b>Câu 28:</b> Vì sao đăng xuất phải là <code>POST</code>?</summary>

Dùng `GET` thì trang lạ chỉ cần một thẻ ảnh là đăng xuất được người dùng.

</details>

<details>
<summary><b>Câu 29:</b> Đăng nhập xong mỗi vai trò tới một trang, dùng gì?</summary>

`successHandler`, đọc quyền trong `Authentication` rồi chuyển hướng.

</details>

<details>
<summary><b>Câu 30:</b> Đăng ký xong đăng nhập luôn bằng cách nào?</summary>

`request.login(tên, mật khẩu)`.

</details>

---

| [« Bài 1: Bên trong Spring Security](./01-security-internals.md) | [Về đầu trang](#bài-2-đăng-nhập-bằng-form-và-session-form-login) | [Bài 3: Refresh token và đăng xuất »](./03-refresh-token-and-logout.md) |
| :--- | :---: | ---: |
