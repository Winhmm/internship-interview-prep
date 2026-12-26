# Bài 1: Bên trong Spring Security (Architecture)

> **Spring Boot · Security · Bài 1/4**
>
> Ở phần căn bản, bạn chép cấu hình bảo mật và nó chạy. Bài này mở nắp ra: request đi qua những ai, ai hỏi mật khẩu, ai quyết định 401 hay 403, và bạn chen luật của mình vào đâu. Hiểu được bài này thì mọi cấu hình bảo mật đều đọc được.

**Sau bài này bạn sẽ nắm được:**

- [x] Kể được đường đi của một request qua chuỗi filter bảo mật
- [x] Biết `Authentication`, `SecurityContext`, `UserDetailsService` là gì
- [x] Đăng nhập bằng tài khoản trong bảng của chính bạn
- [x] Phân quyền theo địa chỉ, theo phương thức, theo chủ sở hữu
- [x] Có hai bộ luật cho web và API, tự viết filter khóa API

**Bản đồ bài học:**

```mermaid
mindmap
  root((Bên trong Security))
    Chuỗi filter
      FilterChainProxy
      SecurityFilterChain
    Bạn là ai
      Authentication
      UserDetailsService
      PasswordEncoder
    Bạn được làm gì
      requestMatchers
      PreAuthorize
      Role và authority
    Khi bị chặn
      401
      403
    Mở rộng
      Nhiều chuỗi
      Filter riêng
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Bật `logging.level.org.springframework.security=DEBUG` rồi gọi một request. Đọc log theo thứ tự, đối chiếu với sơ đồ ở mục 1.
> 2. Khi dạy, cho lớp đóng vai: bảo vệ cổng, người soát thẻ, người giữ sổ nhân viên, người cầm bảng phân quyền.
> 3. Trước mỗi lỗi 401, 403, hỏi: "Ai trong chuỗi đã chặn?".

> [!NOTE]
> **Kiến thức cần có trước:** [Bảo mật và JWT](../basics/10-security-and-jwt.md), [Filter](../basics/11-filters-interceptors-and-aop.md), [Spring Data JPA](../basics/06-spring-data-jpa.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 1 phần căn bản](../basics/01-overview.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cần `spring-boot-starter-webmvc` và `spring-boot-starter-security`. Mục 3 cần thêm JPA và MySQL.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Spring Security 7.2.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Request đi qua những ai?](#1-request-đi-qua-những-ai)
2. [Bạn là ai?](#2-bạn-là-ai)
3. [Tài khoản trong bảng của bạn](#3-tài-khoản-trong-bảng-của-bạn)
4. [Bạn được làm gì?](#4-bạn-được-làm-gì)
5. [Khi bị chặn](#5-khi-bị-chặn)
6. [Mở rộng](#6-mở-rộng)
7. [Những chi tiết hay bị hỏi](#7-những-chi-tiết-hay-bị-hỏi)
8. [Đoán kết quả](#8-đoán-kết-quả)
9. [Lỗi thường gặp](#9-lỗi-thường-gặp)
10. [Tóm tắt nhanh](#10-tóm-tắt-nhanh)
11. [Bài tập thực hành](#11-bài-tập-thực-hành)
12. [Câu hỏi ôn tập](#12-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

An vào thăm một tòa nhà văn phòng.

**Cổng 1**: bác bảo vệ kiểm tra túi. Ai cũng phải qua, không cần biết là ai.

**Cổng 2**: quầy lễ tân. "Em tên gì, cho chị xem giấy tờ". Chị lễ tân không nhớ mặt ai cả. Chị mở **sổ nhân viên**, tìm tên, so ảnh. Khớp thì in cho An một **thẻ đeo**: tên An, phòng Kế toán. Từ đây, ai trong tòa nhà cũng chỉ cần nhìn thẻ.

**Cổng 3**: cửa phòng máy chủ. Anh trực cầm **bảng phân quyền**: "Phòng này chỉ cho Kỹ thuật". Anh nhìn thẻ của An. Anh biết An là ai, nhưng **không cho vào**.

Có người không đeo thẻ mà xông thẳng tới cổng 3. Anh trực nói khác hẳn: "**Chưa biết anh là ai**, mời quay lại lễ tân".

Cuối ngày, An trả thẻ.

![Ba cổng của tòa nhà: kiểm tra túi, lễ tân tra sổ và phát thẻ, anh trực cầm bảng phân quyền](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-security/01-story.png)

Đối chiếu sang Spring Security:

- Các cổng nối nhau là **chuỗi filter**.
- Chị lễ tân là **`AuthenticationManager`**, sổ nhân viên là **`UserDetailsService`**.
- Thẻ đeo là **`Authentication`**, chỗ đeo thẻ là **`SecurityContext`**.
- Bảng phân quyền là **`authorizeHttpRequests`**.
- "Không cho vào" là **403**. "Chưa biết anh là ai" là **401**.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Authentication** | Xác thực: bạn là ai. Cũng là tên object giữ kết quả | Tra sổ và phát thẻ |
| **Authorization** | Phân quyền: bạn được làm gì | So thẻ với bảng phân quyền |
| **Principal** | Người dùng hiện tại | Người trên thẻ |
| **Authority** | Một quyền cụ thể | "Được vào phòng máy" |
| **Role** | Nhóm quyền, là authority có tiền tố `ROLE_` | "Phòng Kỹ thuật" |
| **Filter chain** | Dãy bộ lọc mọi request phải đi qua | Các cổng |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Hiểu đường đi của request, đăng nhập bằng bảng của mình |
| **Lần hai** | 4, 5 | Phân quyền theo phương thức, xử lý 401 và 403 cho đẹp |
| **Khi ôn phỏng vấn** | 6, 7 | Nhiều chuỗi filter, viết filter riêng, trả lời phỏng vấn |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#11-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Request đi qua những ai?

![Đường đi của một request qua chuỗi filter bảo mật tới controller](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-security/01-chain.png)

Spring Security là **một servlet filter** đứng trước `DispatcherServlet`. Bên trong nó là một dãy filter nhỏ, mỗi cái một việc. Bật log để thấy danh sách thật:

```properties
# application.properties
logging.level.org.springframework.security.web.DefaultSecurityFilterChain=DEBUG
```

```java
// SecurityConfig.java
package com.example.demo;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
public class SecurityConfig {

    @Bean
    SecurityFilterChain security(HttpSecurity http) throws Exception {
        return http
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/public/**").permitAll()
                        .requestMatchers("/admin/**").hasRole("ADMIN")
                        .anyRequest().authenticated())
                .httpBasic(Customizer.withDefaults())
                .build();
    }

    @Bean
    UserDetailsService users(PasswordEncoder encoder) {
        return new InMemoryUserDetailsManager(
                User.withUsername("an").password(encoder.encode("123")).roles("USER").build(),
                User.withUsername("thu").password(encoder.encode("456")).roles("ADMIN").build());
    }

    @Bean
    PasswordEncoder passwordEncoder() { return new BCryptPasswordEncoder(); }
}
```

```java
// MeController.java
package com.example.demo;

import org.springframework.security.core.Authentication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class MeController {

    @GetMapping("/public/hello") public String hello() { return "xin chào"; }

    @GetMapping("/me")
    public String me(Authentication authentication) {
        return authentication.getName() + " " + authentication.getAuthorities();
    }

    @GetMapping("/admin/report") public String report() { return "báo cáo"; }
}
```

```console
$ curl localhost:8080/public/hello
xin chào
$ curl -s -o /dev/null -w "%{http_code}\n" localhost:8080/me
401
$ curl -u an:123 localhost:8080/me
an [ROLE_USER, FactorGrantedAuthority [authority=FACTOR_PASSWORD, issuedAt=2026-12-26T00:50:58.432656004Z]]
$ curl -s -o /dev/null -w "%{http_code}\n" -u an:123 localhost:8080/admin/report
403
$ curl -u thu:456 localhost:8080/admin/report
báo cáo
```

**Cửa sổ chạy ứng dụng in ra:**

```text
DEBUG o.s.s.web.DefaultSecurityFilterChain : Will secure any request with filters: DisableEncodeUrlFilter, WebAsyncManagerIntegrationFilter, SecurityContextHolderFilter, HeaderWriterFilter, CsrfFilter, LogoutFilter, BasicAuthenticationFilter, RequestCacheAwareFilter, SecurityContextHolderAwareRequestFilter, AnonymousAuthenticationFilter, ExceptionTranslationFilter, AuthorizationFilter
```

Những filter đáng nhớ, theo thứ tự:

| Filter | Việc làm | Ở tòa nhà |
| :--- | :--- | :--- |
| `SecurityContextHolderFilter` | Lấy lại thẻ đã phát lần trước (từ session), cuối request thì cất đi | Đeo lại thẻ, trả thẻ |
| `HeaderWriterFilter` | Thêm các header an toàn | |
| `CsrfFilter` | Kiểm tra mã chống giả mạo | |
| `BasicAuthenticationFilter`, `UsernamePasswordAuthenticationFilter`, `BearerTokenAuthenticationFilter` | Đọc tên, mật khẩu hoặc token, hỏi lễ tân | Quầy lễ tân |
| `AnonymousAuthenticationFilter` | Chưa ai nhận ra thì gắn thẻ "khách vô danh" | |
| `ExceptionTranslationFilter` | Đổi ngoại lệ thành 401 hoặc 403 | |
| `AuthorizationFilter` | So thẻ với bảng luật | Anh trực cổng 3 |

---

## 2. Bạn là ai?

### 2.1. Ai hỏi ai

```mermaid
sequenceDiagram
    participant F as BasicAuthenticationFilter
    participant M as AuthenticationManager
    participant P as DaoAuthenticationProvider
    participant U as UserDetailsService
    participant E as PasswordEncoder
    F->>M: "an", "123"
    M->>P: ai xử lý được loại này?
    P->>U: loadUserByUsername("an")
    U-->>P: tên, mật khẩu đã băm, quyền
    P->>E: matches("123", "$2a$10$...")
    E-->>P: đúng
    P-->>F: Authentication, đã xác thực
    F->>F: đặt vào SecurityContextHolder
```

- **`AuthenticationManager`** là quầy lễ tân, giữ một danh sách provider.
- **`AuthenticationProvider`** là từng nhân viên: người xem mật khẩu, người xem token, người xem khóa API.
- **`UserDetailsService`** chỉ có **một** việc: tìm người theo tên. Nó không so mật khẩu.

Nhờ tách như vậy, đổi nơi lưu tài khoản chỉ cần thay `UserDetailsService`.

### 2.2. Lấy người dùng hiện tại

```java
@GetMapping("/a") String a(Authentication auth) { return auth.getName(); }

@GetMapping("/b") String b(@AuthenticationPrincipal UserDetails user) { return user.getUsername(); }

String c() { return SecurityContextHolder.getContext().getAuthentication().getName(); }   // ở service
```

Cách thứ ba dùng được mọi nơi vì thẻ được gắn vào **thread** đang xử lý request (`ThreadLocal`). Hệ quả: chuyển sang thread khác (`@Async`, `CompletableFuture`) thì **không thấy thẻ nữa**. Bọc bằng `DelegatingSecurityContextExecutor` để mang thẻ theo.

---

## 3. Tài khoản trong bảng của bạn

Dự án thật không để tài khoản trong bộ nhớ. Ta cần một entity và một `UserDetailsService`:

```java
// Account.java
package com.example.demo;

import jakarta.persistence.Column;
import jakarta.persistence.ElementCollection;
import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

import java.util.HashSet;
import java.util.List;
import java.util.Set;

@Entity
@Table(name = "accounts")
public class Account {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    @Column(unique = true) private String email;
    private String passwordHash;
    private boolean locked;
    @ElementCollection(fetch = FetchType.EAGER)
    @Enumerated(EnumType.STRING)
    private Set<Role> roles = new HashSet<>();

    public enum Role { STUDENT, TEACHER, ADMIN }

    protected Account() { }
    public Account(String email, String passwordHash, Role... roles) {
        this.email = email; this.passwordHash = passwordHash; this.roles.addAll(List.of(roles));
    }
    public void lock() { locked = true; }
    public String getEmail() { return email; }
    public String getPasswordHash() { return passwordHash; }
    public boolean isLocked() { return locked; }
    public Set<Role> getRoles() { return roles; }
}
```

```java
// AccountRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

public interface AccountRepository extends JpaRepository<Account, Long> {
    Optional<Account> findByEmail(String email);
}
```

```java
// AccountUserDetailsService.java
package com.example.demo;

import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Service;

@Service
public class AccountUserDetailsService implements UserDetailsService {

    private final AccountRepository accounts;
    public AccountUserDetailsService(AccountRepository accounts) { this.accounts = accounts; }

    @Override
    public UserDetails loadUserByUsername(String email) {
        Account account = accounts.findByEmail(email)
                .orElseThrow(() -> new UsernameNotFoundException(email));
        return User.withUsername(account.getEmail())
                .password(account.getPasswordHash())
                .roles(account.getRoles().stream().map(Enum::name).toArray(String[]::new))
                .accountLocked(account.isLocked())
                .build();
    }
}
```

```java
// SecurityConfig.java
package com.example.demo;

import org.springframework.boot.CommandLineRunner;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

@Configuration
public class SecurityConfig {
    @Bean
    PasswordEncoder passwordEncoder() { return new BCryptPasswordEncoder(); }

    @Bean
    CommandLineRunner seed(AccountRepository accounts, PasswordEncoder encoder) {
        return args -> {
            accounts.save(new Account("thu@saomai.vn", encoder.encode("matkhau1"), Account.Role.ADMIN));
            Account lan = new Account("lan@saomai.vn", encoder.encode("matkhau2"), Account.Role.STUDENT);
            lan.lock();
            accounts.save(lan);
        };
    }
}
```

```java
// MeController.java
package com.example.demo;

import org.springframework.security.core.Authentication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class MeController {
    @GetMapping("/me")
    public String me(Authentication auth) { return auth.getName() + " " + auth.getAuthorities(); }
}
```

```console
$ curl -u thu@saomai.vn:matkhau1 localhost:8080/me
thu@saomai.vn [ROLE_ADMIN, FactorGrantedAuthority [authority=FACTOR_PASSWORD, issuedAt=2026-12-26T00:50:33.072954869Z]]
$ curl -s -o /dev/null -w "%{http_code}\n" -u thu@saomai.vn:sai localhost:8080/me
401
$ curl -s -o /dev/null -w "%{http_code}\n" -u lan@saomai.vn:matkhau2 localhost:8080/me
401
```

Chỉ cần có bean `UserDetailsService` và `PasswordEncoder`, Spring Boot tự ghép chúng vào `DaoAuthenticationProvider`. Không viết `SecurityFilterChain` thì mặc định: mọi địa chỉ đều phải đăng nhập, dùng được cả form lẫn HTTP Basic.

> [!NOTE]
> Không tìm thấy email hay sai mật khẩu, người dùng nhận **cùng một** câu trả lời. Nói "email này không tồn tại" là giúp kẻ xấu dò xem ai có tài khoản. Spring Security còn băm thử một mật khẩu giả để thời gian trả lời cũng như nhau.

---

## 4. Bạn được làm gì?

### 4.1. Theo địa chỉ

Luật được xét **từ trên xuống, gặp cái khớp đầu tiên thì dừng**. Viết luật cụ thể trước, luật chung sau:

```java
.authorizeHttpRequests(auth -> auth
        .requestMatchers(HttpMethod.GET, "/courses/**").permitAll()
        .requestMatchers("/courses/**").hasAnyRole("TEACHER", "ADMIN")
        .requestMatchers("/reports/**").hasAuthority("report:read")
        .anyRequest().denyAll())                    // quên khai báo thì đóng, không mở
```

### 4.2. Theo phương thức

Luật kiểu "chỉ **chủ** của đơn hàng mới xem được" không viết được bằng địa chỉ. Đặt nó ngay trên service:

```java
// MethodSecurityConfig.java
package com.example.demo;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.access.hierarchicalroles.RoleHierarchy;
import org.springframework.security.access.hierarchicalroles.RoleHierarchyImpl;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;

@Configuration
@EnableMethodSecurity
public class MethodSecurityConfig {

    @Bean
    static RoleHierarchy roleHierarchy() {
        return RoleHierarchyImpl.fromHierarchy("ROLE_ADMIN > ROLE_TEACHER\nROLE_TEACHER > ROLE_STUDENT");
    }

    @Bean
    UserDetailsService users() {
        return new InMemoryUserDetailsManager(
                User.withUsername("an").password("{noop}1").roles("STUDENT").build(),
                User.withUsername("chi").password("{noop}1").roles("STUDENT").build(),
                User.withUsername("thu").password("{noop}1").roles("ADMIN").build());
    }
}
```

```java
// OrderService.java
package com.example.demo;

import org.springframework.security.access.prepost.PostAuthorize;
import org.springframework.security.access.prepost.PostFilter;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.stereotype.Service;

import java.util.ArrayList;
import java.util.List;
import java.util.Map;

@Service
public class OrderService {

    public record Order(long id, String owner, int total) { }
    private final Map<Long, Order> orders = Map.of(1L, new Order(1, "an", 500), 2L, new Order(2, "chi", 700));

    @PostAuthorize("returnObject.owner() == authentication.name or hasRole('ADMIN')")
    public Order find(long id) { return orders.get(id); }

    @PostFilter("filterObject.owner() == authentication.name or hasRole('ADMIN')")
    public List<Order> findAll() { return new ArrayList<>(orders.values()); }

    @PreAuthorize("hasRole('TEACHER')")
    public String grade() { return "đã chấm điểm"; }

    @PreAuthorize("@orderRules.canCancel(#id, authentication.name)")       // gọi một bean của bạn
    public String cancel(long id) { return "đã hủy đơn " + id; }
}
```

```java
// OrderRules.java
package com.example.demo;

import org.springframework.stereotype.Component;

@Component("orderRules")
public class OrderRules {
    public boolean canCancel(long id, String user) { return id == 1 && user.equals("an"); }
}
```

```java
// OrderController.java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
public class OrderController {
    private final OrderService service;
    public OrderController(OrderService service) { this.service = service; }

    @GetMapping("/orders/{id}") public OrderService.Order find(@PathVariable long id) { return service.find(id); }
    @GetMapping("/orders") public List<Long> all() { return service.findAll().stream().map(OrderService.Order::id).sorted().toList(); }
    @GetMapping("/grade") public String grade() { return service.grade(); }
    @GetMapping("/orders/{id}/cancel-preview") public String cancel(@PathVariable long id) { return service.cancel(id); }
}
```

```console
$ curl -u an:1 localhost:8080/orders/1
{"id":1,"owner":"an","total":500}
$ curl -s -o /dev/null -w "%{http_code}\n" -u an:1 localhost:8080/orders/2
403
$ curl -u an:1 localhost:8080/orders
[1]
$ curl -u thu:1 localhost:8080/orders
[1,2]
$ curl -u thu:1 localhost:8080/grade
đã chấm điểm
$ curl -s -o /dev/null -w "%{http_code}\n" -u an:1 localhost:8080/grade
403
$ curl -u an:1 localhost:8080/orders/1/cancel-preview
đã hủy đơn 1
```

| Annotation | Kiểm tra lúc nào | Dùng khi |
| :--- | :--- | :--- |
| `@PreAuthorize` | Trước khi chạy | Hầu hết trường hợp |
| `@PostAuthorize` | Sau khi chạy, xem kết quả | Cần đọc dữ liệu mới biết chủ là ai. Đừng dùng cho phương thức **ghi** |
| `@PostFilter` | Lọc bớt danh sách | Danh sách ngắn. Danh sách dài thì lọc trong câu SQL |

Chị Thư là `ADMIN` mà vẫn chấm điểm được, dù luật đòi `TEACHER`. Đó là nhờ **`RoleHierarchy`**: admin có mọi quyền của giáo viên.

> [!WARNING]
> `@PreAuthorize` chạy nhờ **proxy**, giống `@Transactional`. Gọi `this.cancel(...)` trong cùng class thì luật **bị bỏ qua**. Xem [AOP](../core/11-aop-in-depth.md). Ngoài ra, quên `@EnableMethodSecurity` thì mọi annotation này im lặng, không chặn ai.

### 4.3. Role và authority

`hasRole("ADMIN")` chính là `hasAuthority("ROLE_ADMIN")`. Role là chức danh, authority là việc cụ thể. Dự án nhỏ dùng role là đủ. Dự án lớn nên gán authority như `course:write` cho từng role, để đổi quyền của một chức danh không phải sửa code.

---

## 5. Khi bị chặn

`ExceptionTranslationFilter` đứng ngay trước `AuthorizationFilter`, bắt ngoại lệ và đổi thành câu trả lời:

| Tình huống | Ai xử lý | Mặc định |
| :--- | :--- | :--- |
| Chưa đăng nhập | `AuthenticationEntryPoint` | API: 401. Trang web: chuyển tới trang đăng nhập |
| Đăng nhập rồi, thiếu quyền | `AccessDeniedHandler` | 403 |

Lỗi xảy ra ở **filter**, chưa tới controller, nên `@RestControllerAdvice` không thấy. Muốn trả JSON cùng khuôn với các lỗi khác:

```java
// SecurityConfig.java
package com.example.demo;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.web.servlet.HandlerExceptionResolver;

@Configuration
public class SecurityConfig {

    @Bean
    SecurityFilterChain security(HttpSecurity http,
                                 @Qualifier("handlerExceptionResolver") HandlerExceptionResolver resolver) throws Exception {
        return http
                .authorizeHttpRequests(auth -> auth.requestMatchers("/admin").hasRole("ADMIN").anyRequest().authenticated())
                .httpBasic(basic -> basic.authenticationEntryPoint((req, res, e) -> resolver.resolveException(req, res, null, e)))
                .exceptionHandling(ex -> ex
                        .authenticationEntryPoint((req, res, e) -> resolver.resolveException(req, res, null, e))
                        .accessDeniedHandler((req, res, e) -> resolver.resolveException(req, res, null, e)))
                .build();
    }

    @Bean
    UserDetailsService users() {
        return new InMemoryUserDetailsManager(User.withUsername("an").password("{noop}1").roles("USER").build());
    }
}
```

```java
// ApiErrors.java
package com.example.demo;

import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.core.AuthenticationException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@RestControllerAdvice
public class ApiErrors {

    @ExceptionHandler(AuthenticationException.class)
    ProblemDetail unauthenticated(AuthenticationException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.UNAUTHORIZED, "Bạn cần đăng nhập");
    }

    @ExceptionHandler(AccessDeniedException.class)
    ProblemDetail forbidden(AccessDeniedException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.FORBIDDEN, "Bạn không có quyền làm việc này");
    }
}
```

```console
$ curl localhost:8080/admin
{"detail":"Bạn cần đăng nhập","status":401,"title":"Unauthorized"}
$ curl -u an:1 localhost:8080/admin
{"detail":"Bạn không có quyền làm việc này","status":403,"title":"Forbidden"}
$ curl -u an:sai localhost:8080/admin
{"detail":"Bạn cần đăng nhập","status":401,"title":"Unauthorized"}
```

`HandlerExceptionResolver` là cây cầu đưa ngoại lệ từ filter về lại `@RestControllerAdvice`. Mọi lỗi của ứng dụng giờ cùng một khuôn.

---

## 6. Mở rộng

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Hai bộ luật: web và API

Trang quản trị dùng session và form. API dùng token, không session. Khai báo **hai** `SecurityFilterChain`, cái nào khớp trước thì dùng:

```java
@Bean @Order(1)
SecurityFilterChain api(HttpSecurity http) throws Exception {
    return http.securityMatcher("/api/**")                                   // chỉ lo các địa chỉ này
            .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .csrf(csrf -> csrf.disable())                                    // không dùng cookie thì không cần
            .oauth2ResourceServer(oauth -> oauth.jwt(Customizer.withDefaults()))
            .build();
}

@Bean @Order(2)
SecurityFilterChain web(HttpSecurity http) throws Exception {
    return http.authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
            .formLogin(Customizer.withDefaults())
            .build();
}
```

`securityMatcher` chọn **chuỗi nào**. `requestMatchers` chọn **luật nào** trong chuỗi đó.

### 6.2. Filter của riêng bạn: khóa API

Hệ thống của đối tác gọi vào bằng một khóa cố định trong header. Viết filter đọc khóa rồi đặt thẻ vào `SecurityContext`:

```java
// ApiKeyFilter.java
package com.example.demo;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.authority.AuthorityUtils;
import org.springframework.security.core.context.SecurityContext;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.util.HexFormat;
import java.util.Map;

public class ApiKeyFilter extends OncePerRequestFilter {

    private final Map<String, String> partnersByKeyHash;                   // chỉ giữ bản băm của khóa
    public ApiKeyFilter(Map<String, String> partnersByKeyHash) { this.partnersByKeyHash = partnersByKeyHash; }

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {
        String key = request.getHeader("X-API-Key");
        String partner = key == null ? null : partnersByKeyHash.get(sha256(key));
        if (partner != null) {
            SecurityContext context = SecurityContextHolder.createEmptyContext();
            context.setAuthentication(UsernamePasswordAuthenticationToken.authenticated(
                    partner, null, AuthorityUtils.createAuthorityList("partner:read")));
            SecurityContextHolder.setContext(context);
        }
        chain.doFilter(request, response);                                 // không có khóa thì đi tiếp, để cổng sau chặn
    }

    static String sha256(String text) {
        try {
            return HexFormat.of().formatHex(MessageDigest.getInstance("SHA-256").digest(text.getBytes(StandardCharsets.UTF_8)));
        } catch (NoSuchAlgorithmException e) { throw new IllegalStateException(e); }
    }
}
```

```java
// SecurityConfig.java
package com.example.demo;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpStatus;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.access.intercept.AuthorizationFilter;
import org.springframework.security.web.authentication.HttpStatusEntryPoint;

import java.util.Map;

@Configuration
public class SecurityConfig {
    @Bean
    SecurityFilterChain partners(HttpSecurity http) throws Exception {
        ApiKeyFilter filter = new ApiKeyFilter(Map.of(ApiKeyFilter.sha256("khoa-cua-doi-tac"), "Công ty ABC"));
        return http
                .authorizeHttpRequests(auth -> auth.anyRequest().hasAuthority("partner:read"))
                .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .csrf(csrf -> csrf.disable())
                .addFilterBefore(filter, AuthorizationFilter.class)
                .exceptionHandling(ex -> ex.authenticationEntryPoint(new HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED)))
                .build();
    }
}
```

```java
// PartnerController.java
package com.example.demo;

import org.springframework.security.core.Authentication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class PartnerController {
    @GetMapping("/partner/courses")
    public String courses(Authentication auth) { return "danh sách cho " + auth.getName(); }
}
```

```console
$ curl -H "X-API-Key: khoa-cua-doi-tac" localhost:8080/partner/courses
danh sách cho Công ty ABC
$ curl -s -o /dev/null -w "%{http_code}\n" -H "X-API-Key: sai" localhost:8080/partner/courses
401
```

Cố ý **không** gắn `@Component` lên filter. Nếu gắn, Spring Boot đăng ký nó thêm một lần cho **mọi** request, ngoài chuỗi bảo mật.

---

## 7. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 7.1. Vì sao `POST` bị 403 dù đã đăng nhập đúng?

CSRF đang bật và request không có mã CSRF. API dùng token (không dùng cookie) thì tắt CSRF. Trang web dùng session thì **giữ** và gửi kèm mã. Chi tiết ở [bài 2](./02-form-login-and-sessions.md).

### 7.2. `permitAll` có bỏ qua filter bảo mật không?

Không. Request vẫn đi qua cả chuỗi, chỉ có cổng cuối cho qua. Token sai gửi tới địa chỉ `permitAll` vẫn bị 401, vì filter đọc token chặn trước.

### 7.3. CORS và Spring Security

Trình duyệt gửi request `OPTIONS` hỏi trước, **không kèm** đăng nhập. Nếu Security chặn nó thì mọi thứ hỏng. Thêm `.cors(Customizer.withDefaults())` để CORS được xử lý trước cổng đăng nhập, và khai báo bean `CorsConfigurationSource`.

### 7.4. Kiểm thử thế nào?

Thư viện `spring-security-test` có `@WithMockUser(roles = "ADMIN")` để giả người dùng, không cần đăng nhập thật. Test luôn cả trường hợp **bị chặn**: đó mới là thứ quan trọng.

### 7.5. `{noop}` trước mật khẩu là gì?

Không khai báo `PasswordEncoder` thì Spring dùng loại đọc tiền tố: `{noop}` là không băm, `{bcrypt}` là BCrypt. Nhờ tiền tố, một bảng chứa được mật khẩu băm bằng nhiều thuật toán và chuyển dần. `{noop}` chỉ dành cho ví dụ.

### 7.6. `FACTOR_PASSWORD` trong danh sách quyền là gì?

Từ Spring Security 7, thẻ còn ghi lại bạn đã chứng minh mình **bằng cách nào** và lúc nào: `FACTOR_PASSWORD` là bằng mật khẩu, `FACTOR_BEARER` là bằng token. Nhờ đó viết được luật như "trang chuyển tiền phải có thêm mã OTP", tức xác thực nhiều lớp (`@EnableMultiFactorAuthentication`). Khi chỉ quan tâm tới role, cứ bỏ qua dòng này.

---

## 8. Đoán kết quả

### 8.1. Luật nào thắng?

```java
.requestMatchers("/**").authenticated()
.requestMatchers("/public/**").permitAll()
```

Gọi `/public/hello` khi chưa đăng nhập.

<details>
<summary><b>Xem đáp án</b></summary>

**401.** Luật đầu tiên đã khớp mọi địa chỉ, luật thứ hai không bao giờ được xét. Đảo thứ tự lại.

</details>

### 8.2. Ai chặn?

`@PreAuthorize("hasRole('ADMIN')")` đặt trên `deleteAll()`. Trong cùng class, phương thức `cleanup()` không có annotation gọi `deleteAll()`. Học viên gọi `cleanup()`.

<details>
<summary><b>Xem đáp án</b></summary>

**Không ai chặn, dữ liệu bị xóa.** Lời gọi nội bộ không đi qua proxy. Đặt annotation lên cả `cleanup()`, hoặc tách `deleteAll()` sang class khác.

</details>

---

## 9. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| `POST` nào cũng 403 | CSRF | API dùng token: tắt. Trang web: gửi mã |
| `There is no PasswordEncoder mapped for the id "null"` | Mật khẩu trong database không có tiền tố, thiếu bean `PasswordEncoder` | Khai báo `BCryptPasswordEncoder` |
| `hasRole("ROLE_ADMIN")` báo lỗi khi khởi động | `hasRole` tự thêm tiền tố | `hasRole("ADMIN")` |
| Đúng role mà vẫn 403 | Quyền thiếu tiền tố `ROLE_` | Dùng `.roles("ADMIN")`, hoặc `hasAuthority` |
| `@PreAuthorize` không chặn ai | Quên `@EnableMethodSecurity`, hoặc gọi nội bộ | Thêm annotation, tách class |
| `getAuthentication()` là `null` trong `@Async` | Thẻ gắn với thread cũ | `DelegatingSecurityContextExecutor` |
| Lỗi 401 không ra khuôn JSON của mình | Lỗi nằm ở filter | `HandlerExceptionResolver` như mục 5 |

---

## 10. Tóm tắt nhanh

- Security là một dãy filter đứng trước controller.
- Xác thực: filter hỏi `AuthenticationManager`, nó hỏi provider, provider hỏi `UserDetailsService` và `PasswordEncoder`.
- Kết quả là `Authentication`, đặt trong `SecurityContextHolder`, gắn với thread.
- Luật địa chỉ xét từ trên xuống, dừng ở cái khớp đầu tiên. Cuối cùng nên là `denyAll` hoặc `authenticated`.
- Luật theo chủ sở hữu: `@PreAuthorize`, `@PostAuthorize`, nhớ `@EnableMethodSecurity`.
- 401 là chưa biết bạn là ai. 403 là biết rồi nhưng không cho.
- `securityMatcher` chọn chuỗi, `requestMatchers` chọn luật.

---

## 11. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 11.1. Dễ: Đọc luật

```java
.requestMatchers(HttpMethod.GET, "/courses/**").permitAll()
.requestMatchers("/courses/**").hasRole("TEACHER")
.anyRequest().authenticated()
```

Trả lời mã trạng thái: a) khách vô danh `GET /courses/1` b) khách vô danh `POST /courses` c) học viên `DELETE /courses/1` d) học viên `GET /profile`

<details>
<summary><b>Xem đáp án</b></summary>

a) 200. b) 401: chưa biết là ai. c) 403: biết rồi, không phải giáo viên. d) 200.

</details>

### 11.2. Vừa: Khóa sau năm lần sai

Sai mật khẩu 5 lần thì khóa tài khoản 15 phút. Bạn nghe sự kiện nào, lưu số lần sai ở đâu, chặn ở đâu?

<details>
<summary><b>Gợi ý</b></summary>

Spring Security phát `AuthenticationFailureBadCredentialsEvent` và `AuthenticationSuccessEvent`.

</details>

<details>
<summary><b>Lời giải</b></summary>

```java
// LoginAttempts.java
package com.example.demo;

import org.springframework.context.event.EventListener;
import org.springframework.security.authentication.event.AuthenticationFailureBadCredentialsEvent;
import org.springframework.security.authentication.event.AuthenticationSuccessEvent;
import org.springframework.stereotype.Component;

import java.time.Duration;
import java.time.Instant;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

@Component
public class LoginAttempts {

    private record Attempt(int count, Instant until) { }
    private final Map<String, Attempt> attempts = new ConcurrentHashMap<>();

    @EventListener
    public void failed(AuthenticationFailureBadCredentialsEvent event) {
        attempts.merge(event.getAuthentication().getName(), new Attempt(1, Instant.now().plus(Duration.ofMinutes(15))),
                (old, first) -> new Attempt(old.count() + 1, first.until()));
    }

    @EventListener
    public void succeeded(AuthenticationSuccessEvent event) { attempts.remove(event.getAuthentication().getName()); }

    public boolean isLocked(String user) {
        Attempt attempt = attempts.get(user);
        return attempt != null && attempt.count() >= 5 && attempt.until().isAfter(Instant.now());
    }
}
```

```java
// SecurityConfig.java
package com.example.demo;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetailsService;

@Configuration
public class SecurityConfig {
    @Bean
    UserDetailsService users(LoginAttempts attempts) {
        return name -> User.withUsername(name).password("{noop}dung").roles("USER")
                .accountLocked(attempts.isLocked(name)).build();
    }
}
```

```java
// HomeController.java
package com.example.demo;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HomeController { @GetMapping("/") public String home() { return "vào được"; } }
```

```console
$ for i in 1 2 3 4 5; do curl -s -o /dev/null -w "%{http_code} " -u an:sai localhost:8080/; done
401 401 401 401 401
$ curl -s -o /dev/null -w "%{http_code}\n" -u an:dung localhost:8080/
401
$ curl -u chi:dung localhost:8080/
vào được
```

An nhập đúng cũng không vào được nữa. Nhiều máy chủ thì chuyển bộ đếm sang [Redis](../data/11-redis.md). Cẩn thận: kẻ xấu có thể cố ý nhập sai để khóa tài khoản người khác, nên nhiều hệ thống đếm theo cả địa chỉ IP, hoặc chỉ làm chậm dần thay vì khóa hẳn.

</details>

### 11.3. Khó: Giáo viên của khóa học

Luật: chỉ giáo viên **đang dạy khóa đó** hoặc admin mới được sửa điểm. Viết annotation `@CanGrade` dùng lại được cho nhiều phương thức có tham số `courseId`.

<details>
<summary><b>Lời giải</b></summary>

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
@PreAuthorize("hasRole('ADMIN') or @courseRules.teaches(#courseId, authentication.name)")
public @interface CanGrade { }

@Component("courseRules")
class CourseRules {
    private final CourseRepository courses;
    CourseRules(CourseRepository courses) { this.courses = courses; }
    public boolean teaches(Long courseId, String email) { return courses.existsByIdAndTeacherEmail(courseId, email); }
}

@CanGrade
public void updateScore(Long courseId, Long studentId, int score) { ... }
```

Biểu thức dài gói vào một annotation có tên. Người đọc hiểu ngay, đổi luật chỉ sửa một chỗ.

</details>

---

## 12. Câu hỏi ôn tập

### Chuỗi filter

<details>
<summary><b>Câu 1:</b> Spring Security đứng ở đâu trong đường đi của request?</summary>

Là một dãy servlet filter, trước `DispatcherServlet` và controller.

</details>

<details>
<summary><b>Câu 2:</b> <code>SecurityFilterChain</code> là gì?</summary>

Một bộ luật bảo mật: danh sách filter áp dụng cho một nhóm địa chỉ.

</details>

<details>
<summary><b>Câu 3:</b> Filter nào quyết định cho vào hay không theo luật?</summary>

`AuthorizationFilter`, gần cuối chuỗi.

</details>

<details>
<summary><b>Câu 4:</b> Filter nào đổi ngoại lệ thành 401, 403?</summary>

`ExceptionTranslationFilter`.

</details>

<details>
<summary><b>Câu 5:</b> Có hai <code>SecurityFilterChain</code> thì cái nào được dùng?</summary>

Cái đầu tiên có `securityMatcher` khớp, xét theo `@Order`.

</details>

<details>
<summary><b>Câu 6:</b> <code>permitAll</code> có bỏ qua các filter bảo mật không?</summary>

Không. Request vẫn đi qua cả chuỗi, chỉ là cổng cuối cho qua.

</details>

### Xác thực

<details>
<summary><b>Câu 7:</b> Xác thực và phân quyền khác nhau gì?</summary>

Xác thực trả lời "bạn là ai", phân quyền trả lời "bạn được làm gì".

</details>

<details>
<summary><b>Câu 8:</b> <code>AuthenticationManager</code> làm gì?</summary>

Nhận thông tin đăng nhập, tìm provider phù hợp để kiểm tra.

</details>

<details>
<summary><b>Câu 9:</b> <code>UserDetailsService</code> có so mật khẩu không?</summary>

Không. Nó chỉ tìm người theo tên. `PasswordEncoder` so mật khẩu.

</details>

<details>
<summary><b>Câu 10:</b> <code>Authentication</code> chứa gì?</summary>

Người dùng, danh sách quyền, và đã xác thực hay chưa.

</details>

<details>
<summary><b>Câu 11:</b> <code>SecurityContextHolder</code> giữ thẻ ở đâu?</summary>

Trong `ThreadLocal`, gắn với thread đang xử lý request.

</details>

<details>
<summary><b>Câu 12:</b> Vì sao <code>@Async</code> không thấy người dùng hiện tại?</summary>

Chạy ở thread khác, không có `SecurityContext`.

</details>

<details>
<summary><b>Câu 13:</b> Ba cách lấy người dùng hiện tại?</summary>

Tham số `Authentication`, `@AuthenticationPrincipal`, hoặc `SecurityContextHolder`.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao sai email và sai mật khẩu nên trả lời giống nhau?</summary>

Để kẻ xấu không dò được ai có tài khoản.

</details>

### Phân quyền

<details>
<summary><b>Câu 15:</b> Luật địa chỉ được xét theo thứ tự nào?</summary>

Từ trên xuống, dừng ở luật khớp đầu tiên.

</details>

<details>
<summary><b>Câu 16:</b> Vì sao nên kết thúc bằng <code>denyAll</code> hoặc <code>authenticated</code>?</summary>

Địa chỉ mới quên khai báo thì đóng, không vô tình mở.

</details>

<details>
<summary><b>Câu 17:</b> Role và authority khác nhau gì?</summary>

Role là authority có tiền tố `ROLE_`, thường là chức danh. Authority là quyền cụ thể.

</details>

<details>
<summary><b>Câu 18:</b> <code>hasRole("ADMIN")</code> tương đương với gì?</summary>

`hasAuthority("ROLE_ADMIN")`.

</details>

<details>
<summary><b>Câu 19:</b> <code>@PreAuthorize</code> cần bật bằng gì?</summary>

`@EnableMethodSecurity`.

</details>

<details>
<summary><b>Câu 20:</b> Khi nào dùng <code>@PostAuthorize</code>?</summary>

Phải đọc dữ liệu mới biết chủ là ai. Chỉ cho phương thức đọc.

</details>

<details>
<summary><b>Câu 21:</b> Gọi bean của mình trong biểu thức thế nào?</summary>

Viết `@` rồi tới tên bean, ví dụ `@orderRules.canCancel(...)`, truyền tham số của phương thức bằng dấu `#`.

</details>

<details>
<summary><b>Câu 22:</b> <code>RoleHierarchy</code> giải quyết điều gì?</summary>

Role cao tự có quyền của role thấp, không phải liệt kê.

</details>

<details>
<summary><b>Câu 23:</b> Vì sao <code>@PreAuthorize</code> không chạy khi gọi trong cùng class?</summary>

Lời gọi nội bộ không đi qua proxy.

</details>

### Khi bị chặn và mở rộng

<details>
<summary><b>Câu 24:</b> 401 và 403 khác nhau gì?</summary>

401: chưa biết bạn là ai. 403: biết rồi, không có quyền.

</details>

<details>
<summary><b>Câu 25:</b> Vì sao <code>@RestControllerAdvice</code> không bắt được lỗi 401?</summary>

Lỗi xảy ra ở filter, trước controller.

</details>

<details>
<summary><b>Câu 26:</b> Cách đưa lỗi đó về cùng khuôn?</summary>

Trong entry point, gọi `HandlerExceptionResolver.resolveException`.

</details>

<details>
<summary><b>Câu 27:</b> Vì sao filter bảo mật tự viết không nên gắn <code>@Component</code>?</summary>

Spring Boot sẽ đăng ký nó thêm một lần cho mọi request, ngoài chuỗi.

</details>

<details>
<summary><b>Câu 28:</b> Lưu khóa API của đối tác thế nào?</summary>

Chỉ lưu bản băm, giống mật khẩu.

</details>

<details>
<summary><b>Câu 29:</b> <code>POST</code> bị 403 dù đăng nhập đúng, nghĩ tới điều gì đầu tiên?</summary>

CSRF.

</details>

<details>
<summary><b>Câu 30:</b> <code>{noop}</code> nghĩa là gì, có dùng thật được không?</summary>

Mật khẩu không băm. Chỉ dành cho ví dụ.

</details>

---

| [« Web, bài 5: Đa ngôn ngữ](../web/05-internationalization.md) | [Về đầu trang](#bài-1-bên-trong-spring-security-architecture) | [Bài 2: Đăng nhập bằng form »](./02-form-login-and-sessions.md) |
| :--- | :---: | ---: |
