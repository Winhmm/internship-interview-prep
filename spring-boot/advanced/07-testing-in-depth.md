# Bài 7: Kiểm thử chuyên sâu (Testing in Depth)

> **Spring Boot · Nâng cao · Bài 7/10**
>
> Bộ test hai trăm cái, chạy mười hai phút, thỉnh thoảng đỏ vô cớ. Cả nhóm bắt đầu bấm "chạy lại cho xanh". Tới lúc đó, bộ test không còn bảo vệ được ai. Bài này giữ cho nó **nhanh** và **đáng tin**.

**Sau bài này bạn sẽ nắm được:**

- [x] Hiểu vì sao bộ test chậm, và cắt được phần chậm nhất
- [x] Kiểm thử phân quyền mà không cần đăng nhập thật
- [x] Kiểm thử code gọi API của người khác mà không gọi thật
- [x] Điều khiển thời gian, chờ việc chạy nền đúng cách
- [x] Nhận ra những test **xanh mà sai**

**Bản đồ bài học:**

```mermaid
mindmap
  root((Kiểm thử))
    Tốc độ
      Context dùng lại
      Lát cắt nhỏ
    Khó kiểm thử
      Phân quyền
      API người khác
      Thời gian
      Chạy nền
    Xanh mà sai
      Transactional trong test
      Mock quá tay
    Đo chất lượng
      Độ phủ
      Cố tình làm hỏng
```

> [!TIP]
> **Cách học (và cách dạy) bài này hiệu quả:**
> 1. Đo trước. Chạy bộ test của bạn, đếm số lần Spring khởi động. Con số đó nói lên gần hết câu chuyện.
> 2. Viết test xong, **cố tình làm hỏng** code. Test vẫn xanh thì test vô dụng.
> 3. Khi dạy mục 5, cho lớp xem test xanh trước, rồi chạy ứng dụng thật cho thấy tính năng hỏng.

> [!NOTE]
> **Kiến thức cần có trước:** [Kiểm thử căn bản](../basics/19-testing.md), [Bên trong Spring Security](../security/01-security-internals.md), [Transaction](../data/08-transactions-in-depth.md).
>
> **Cách chạy thử code:** tạo project `demo` như [bài 2 phần căn bản](../basics/02-project-setup.md), chép từng file vào đúng package rồi chạy `DemoApplication`. Cần thêm các bộ test của từng phần: `spring-boot-starter-webmvc-test`, `spring-boot-starter-security-test`, `spring-boot-starter-data-jpa-test`.
>
> **Về kết quả trong bài:** mọi ví dụ đều được biên dịch và chạy thật bằng **Spring Boot 4.2.1** (Spring Framework 7.1), JDK 21. Các dòng log khởi động của Spring được lược bớt cho dễ nhìn. Các test chạy bằng JUnit 6, phần trình bày kết quả được viết gọn lại.

---

## Mục lục

**[Trước khi bắt đầu: câu chuyện, từ mới, nên đọc gì trước](#trước-khi-bắt-đầu)**

1. [Vì sao bộ test chậm?](#1-vì-sao-bộ-test-chậm)
2. [Phân quyền: người dùng giả](#2-phân-quyền-người-dùng-giả)
3. [Gọi API của người khác](#3-gọi-api-của-người-khác)
4. [Thời gian và việc chạy nền](#4-thời-gian-và-việc-chạy-nền)
5. [Test xanh mà ứng dụng hỏng](#5-test-xanh-mà-ứng-dụng-hỏng)
6. [Những chi tiết hay bị hỏi](#6-những-chi-tiết-hay-bị-hỏi)
7. [Đoán kết quả](#7-đoán-kết-quả)
8. [Lỗi thường gặp](#8-lỗi-thường-gặp)
9. [Tóm tắt nhanh](#9-tóm-tắt-nhanh)
10. [Bài tập thực hành](#10-bài-tập-thực-hành)
11. [Câu hỏi ôn tập](#11-câu-hỏi-ôn-tập)

---

## Trước khi bắt đầu

### Câu chuyện mở đầu

Chung cư nhà Bình có chuông báo cháy. Tháng đầu nó kêu ba lần, cả ba lần đều do ai đó nướng cá. Tháng thứ hai, chuông kêu, mọi người thở dài, kéo gối che tai. Tháng thứ ba, **cháy thật** ở tầng 5. Chuông kêu, không ai xuống.

Ban quản lý mời bác thợ. Bác không thay chuông mới. Bác làm bốn việc:

Chuyển đầu báo ra khỏi bếp, để nó chỉ kêu khi **thật sự** có chuyện. Đặt nút thử ở từng tầng, thử một tầng **mười giây**, khỏi phải sơ tán cả tòa. Dùng **bình khói giả** để thử, không cần đốt nhà. Và mỗi quý, bác xịt khói vào từng đầu báo xem nó **có kêu không**. Hai cái im re: đèn vẫn xanh suốt cả năm, mà bên trong đứt dây.

![Chuông kêu bậy, thử từng tầng, khói giả, và đầu báo đèn xanh nhưng đứt dây](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-advanced/07-story.png)

Đối chiếu sang phần mềm:

- Chuông kêu bậy là test **lúc xanh lúc đỏ** (flaky).
- Thử từng tầng là **lát cắt** (`@WebMvcTest`, `@DataJpaTest`), không khởi động cả ứng dụng.
- Khói giả là **máy chủ giả**, **người dùng giả**, **đồng hồ giả**.
- Đèn xanh mà đứt dây là test **không bao giờ đỏ** dù code sai.

### Từ mới trong bài

Chưa cần học thuộc. Khi đọc gặp từ lạ thì quay lại đây tra:

| Từ | Nghĩa đơn giản | Giống như trong đời thường |
| :--- | :--- | :--- |
| **Context cache** | Spring giữ lại ứng dụng đã khởi động để các test sau dùng tiếp | Đã mở điện cả tòa thì thử luôn tầng khác |
| **Test slice (lát cắt)** | Chỉ khởi động một phần ứng dụng | Thử một tầng |
| **Flaky** | Test lúc xanh lúc đỏ dù code không đổi | Chuông kêu vì nướng cá |
| **Stub** | Câu trả lời dựng sẵn thay cho dịch vụ thật | Bình khói giả |
| **Mutation testing** | Tự động làm hỏng code xem test có phát hiện không | Xịt khói vào từng đầu báo |

### Nên đọc mục nào trước?

Bài khá dài, **không cần đọc hết trong một lần**:

| Lượt đọc | Các mục | Đọc xong bạn sẽ |
| :--- | :--- | :--- |
| **Lần đầu** | 1, 2, 3 | Tăng tốc bộ test, thử phân quyền, thử lời gọi ra ngoài |
| **Lần hai** | 4, 5 | Điều khiển thời gian, nhận ra test xanh mà sai |
| **Khi ôn phỏng vấn** | 6 | Trả lời câu hỏi về độ phủ, flaky, thứ tự chạy |

Lượt nào cũng nên đọc **Tóm tắt nhanh** ở cuối bài và thử trả lời vài câu hỏi ôn tập. Những mục có dòng *Phần nâng cao* thì lần đầu cứ lướt qua, chưa hiểu cũng không sao.

Học xong, hãy tự làm [bài tập thực hành](#10-bài-tập-thực-hành) rồi mới trả lời câu hỏi ôn tập.

---

## 1. Vì sao bộ test chậm?

Khởi động Spring mất vài giây, nên Spring **giữ lại** ứng dụng để các lớp test sau dùng tiếp. Nhưng chỉ dùng lại được khi cấu hình **giống hệt nhau**. Đếm thử:

```java
// StartCounter.java
package com.example.demo;

import org.springframework.stereotype.Component;

@Component
public class StartCounter {

    static int started = 0;

    public StartCounter() {
        System.out.println("Spring khởi động lần thứ " + ++started);
    }
}
```

```java
// PriceService.java
package com.example.demo;

import org.springframework.stereotype.Service;

@Service
public class PriceService {
    public int price(String course) { return 800; }
}
```

```java
// FirstTest.java
package com.example.demo;

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class FirstTest {
    @Test void one() { }
}
```

```java
// SecondTest.java
package com.example.demo;

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest                                   // giống hệt FirstTest: dùng lại
class SecondTest {
    @Test void two() { }
}
```

```java
// ThirdTest.java
package com.example.demo;

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.bean.override.mockito.MockitoBean;

@SpringBootTest
class ThirdTest {
    @MockitoBean PriceService prices;             // khác: phải khởi động cái mới
    @Test void three() { }
}
```

```java
// FourthTest.java
package com.example.demo;

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest(properties = "app.mode=test")     // lại khác
class FourthTest {
    @Test void four() { }
}
```

**Kết quả:**

```text
Spring khởi động lần thứ 1
Spring khởi động lần thứ 2
Spring khởi động lần thứ 3
Tests run: 4, Failures: 0
```

Bốn lớp test, ba lần khởi động. Mỗi tổ hợp `@MockitoBean`, `properties`, `@ActiveProfiles`, `@Import` khác nhau là **một lần** khởi động nữa. Năm mươi lớp test, mỗi lớp giả một thứ khác nhau, là năm mươi lần.

**Ba cách làm nhanh hơn**, theo thứ tự hiệu quả:

1. Test luật nghiệp vụ bằng **Java thuần**, `new PriceService()`, không có Spring. Vài mili giây một cái.
2. Gom cấu hình chung vào **một** lớp cha: `abstract class IntegrationTest { ... }`, mọi `@SpringBootTest` kế thừa nó.
3. Dùng lát cắt cho phần còn lại. Và đừng dùng `@DirtiesContext`: nó vứt ứng dụng đi, bắt khởi động lại.

---

## 2. Phân quyền: người dùng giả

```java
// SecurityConfig.java
package com.example.demo;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain chain(HttpSecurity http) throws Exception {
        return http.authorizeHttpRequests(a -> a.requestMatchers(HttpMethod.GET, "/courses/**").permitAll()
                        .requestMatchers("/courses/**").hasRole("ADMIN").anyRequest().authenticated())
                .httpBasic(Customizer.withDefaults()).build();
    }
}
```

```java
// CourseController.java
package com.example.demo;

import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class CourseController {

    @GetMapping("/courses/{id}")
    public String find(@PathVariable long id) { return "Toán 9"; }

    @DeleteMapping("/courses/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable long id) { }
}
```

```java
// CourseSecurityTest.java
package com.example.demo;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.context.annotation.Import;
import org.springframework.http.HttpStatus;
import org.springframework.security.test.context.support.WithMockUser;
import org.springframework.test.web.servlet.assertj.MockMvcTester;

import static org.assertj.core.api.Assertions.assertThat;
import static org.springframework.security.test.web.servlet.request.SecurityMockMvcRequestPostProcessors.csrf;

@WebMvcTest(CourseController.class)
@Import(SecurityConfig.class)
class CourseSecurityTest {

    @Autowired MockMvcTester mvc;                                    // bản mới của MockMvc, viết bằng AssertJ

    @Test
    void anyoneCanRead() {
        assertThat(mvc.get().uri("/courses/1")).hasStatusOk().hasBodyTextEqualTo("Toán 9");
    }

    @Test
    void guestCannotDelete() {
        assertThat(mvc.delete().uri("/courses/1").with(csrf())).hasStatus(HttpStatus.UNAUTHORIZED);
    }

    @Test
    @WithMockUser(roles = "STUDENT")
    void studentCannotDelete() {
        assertThat(mvc.delete().uri("/courses/1").with(csrf())).hasStatus(HttpStatus.FORBIDDEN);
    }

    @Test
    @WithMockUser(roles = "ADMIN")
    void adminCanDelete() {
        assertThat(mvc.delete().uri("/courses/1").with(csrf())).hasStatus(HttpStatus.NO_CONTENT);
    }
}
```

**Kết quả:**

```text
CourseSecurityTest
  [PASS] studentCannotDelete()
  [PASS] guestCannotDelete()
  [PASS] anyoneCanRead()
  [PASS] adminCanDelete()

Tests run: 4, Failures: 0
```

- `@WithMockUser` đặt sẵn một người đã đăng nhập, không cần mật khẩu, không cần database.
- `csrf()` kèm mã chống giả mạo. Thiếu nó thì **mọi** lệnh ghi đều 403, và test "sinh viên không được xóa" sẽ xanh vì **sai lý do**.
- API dùng token thì thay bằng `.with(jwt().authorities(new SimpleGrantedAuthority("ROLE_ADMIN")))`.

> [!WARNING]
> **Test phân quyền phải có cả chiều "không được".** Chỉ thử admin xóa được thì ai xóa cũng được test vẫn xanh.

---

## 3. Gọi API của người khác

Không gọi thật: chậm, tốn tiền, và đỏ mỗi khi **họ** bảo trì. Đặt một máy chủ giả ngay sau `RestClient`:

```java
// RateClient.java
package com.example.demo;

import org.springframework.stereotype.Component;
import org.springframework.web.client.HttpServerErrorException;
import org.springframework.web.client.RestClient;

import java.math.BigDecimal;

@Component
public class RateClient {

    record Rate(String currency, BigDecimal value) { }

    private final RestClient http;

    public RateClient(RestClient.Builder builder) { this.http = builder.baseUrl("https://rates.example.com").build(); }

    public BigDecimal rate(String currency) {
        try {
            return http.get().uri("/rates/{c}", currency).retrieve().body(Rate.class).value();
        } catch (HttpServerErrorException e) {
            return new BigDecimal("25000");                          // bên kia hỏng: dùng giá dự phòng
        }
    }
}
```

```java
// RateClientTest.java
package com.example.demo;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.restclient.test.autoconfigure.RestClientTest;
import org.springframework.http.MediaType;
import org.springframework.test.web.client.MockRestServiceServer;

import static org.assertj.core.api.Assertions.assertThat;
import static org.springframework.test.web.client.match.MockRestRequestMatchers.requestTo;
import static org.springframework.test.web.client.response.MockRestResponseCreators.withServerError;
import static org.springframework.test.web.client.response.MockRestResponseCreators.withSuccess;

@RestClientTest(RateClient.class)
class RateClientTest {

    @Autowired RateClient client;
    @Autowired MockRestServiceServer server;

    @Test
    void readsRate() {
        server.expect(requestTo("https://rates.example.com/rates/USD"))
                .andRespond(withSuccess("{\"currency\":\"USD\",\"value\":26000}", MediaType.APPLICATION_JSON));

        assertThat(client.rate("USD")).isEqualByComparingTo("26000");
        server.verify();                                             // đúng địa chỉ đó đã được gọi
    }

    @Test
    void usesFallbackWhenServerIsDown() {
        server.expect(requestTo("https://rates.example.com/rates/USD")).andRespond(withServerError());

        assertThat(client.rate("USD")).isEqualByComparingTo("25000");
    }
}
```

**Kết quả:**

```text
RateClientTest
  [PASS] usesFallbackWhenServerIsDown()
  [PASS] readsRate()

Tests run: 2, Failures: 0
```

Đừng giả cả `RateClient` bằng Mockito rồi coi là đã kiểm thử nó: địa chỉ sai, tên trường JSON sai đều không lộ ra. Giả **đường dây**, không giả người gọi.

Trường hợp đáng thử nhất lại là trường hợp hỏng: trả 500, trả JSON thiếu trường, trả chậm.

---

## 4. Thời gian và việc chạy nền

### 4.1. Đồng hồ giả

"Mã giảm giá hết hạn sau 24 giờ." Không ai chờ 24 giờ trong test. Đừng gọi `Instant.now()` trực tiếp, nhận một `Clock`:

```java
// Coupon.java
package com.example.demo;

import java.time.Clock;
import java.time.Duration;
import java.time.Instant;

public record Coupon(Instant createdAt) {
    public boolean isExpired(Clock clock) { return Duration.between(createdAt, clock.instant()).toHours() >= 24; }
}
```

```java
// CouponTest.java
package com.example.demo;

import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

import java.time.Clock;
import java.time.Duration;
import java.time.Instant;
import java.time.ZoneOffset;

import static org.assertj.core.api.Assertions.assertThat;

class CouponTest {

    private final Instant start = Instant.parse("2027-01-01T00:00:00Z");
    private final Coupon coupon = new Coupon(start);

    @ParameterizedTest(name = "sau {0} phút, hết hạn: {1}")
    @CsvSource({"0,false", "1439,false", "1440,true"})               // sát biên: 23 giờ 59 phút, và đúng 24 giờ
    void expiresAfterOneDay(int minutes, boolean expired) {
        Clock later = Clock.fixed(start.plus(Duration.ofMinutes(minutes)), ZoneOffset.UTC);
        assertThat(coupon.isExpired(later)).isEqualTo(expired);
    }
}
```

**Kết quả:**

```text
CouponTest
  expiresAfterOneDay(int, boolean)
    [PASS] sau "0" phút, hết hạn: "false"
    [PASS] sau "1439" phút, hết hạn: "false"
    [PASS] sau "1440" phút, hết hạn: "true"

Tests run: 3, Failures: 0
```

Trong ứng dụng, khai báo `@Bean Clock clock() { return Clock.systemUTC(); }` rồi tiêm vào.

### 4.2. Việc chạy ở luồng khác

Gọi phương thức `@Async` rồi kiểm tra liền thì chưa xong. Ngủ `Thread.sleep(2000)` thì vừa chậm vừa vẫn có lúc đỏ. **Hỏi đi hỏi lại** tới khi được, có giới hạn:

```java
await().atMost(Duration.ofSeconds(5)).untilAsserted(() -> assertThat(mailbox).hasSize(1));   // thư viện Awaitility
```

Xong sau 40 ms thì test chỉ mất 40 ms. Chỉ hỏng thật mới chờ hết 5 giây.

---

## 5. Test xanh mà ứng dụng hỏng

### 5.1. `@Transactional` trên test

Gắn `@Transactional` lên test thì Spring tự hủy mọi thay đổi khi xong. Rất tiện. Nhưng transaction đó **không bao giờ được lưu**:

```java
// Member.java
package com.example.demo;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

@Entity
public class Member {

    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String name;

    protected Member() { }
    public Member(String name) { this.name = name; }
    public void rename(String name) { this.name = name; }
}
```

```java
// MemberRepository.java
package com.example.demo;

import org.springframework.data.jpa.repository.JpaRepository;

public interface MemberRepository extends JpaRepository<Member, Long> { }
```

```java
// MemberService.java
package com.example.demo;

import org.springframework.stereotype.Service;

@Service
public class MemberService {

    private final MemberRepository members;
    public MemberService(MemberRepository members) { this.members = members; }

    public void rename(long id, String name) {                       // QUÊN @Transactional
        members.findById(id).orElseThrow().rename(name);
    }
}
```

```java
// RenameWithTransactionalTest.java
package com.example.demo;

import jakarta.persistence.EntityManager;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.transaction.annotation.Transactional;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest
@Transactional
class RenameWithTransactionalTest {

    @Autowired MemberService service;
    @Autowired MemberRepository members;
    @Autowired EntityManager em;
    @Autowired JdbcTemplate jdbc;

    @Test
    void renames() {
        Member an = members.save(new Member("An"));
        long id = jdbc.queryForObject("SELECT MAX(id) FROM member", Long.class);
        service.rename(id, "Anh");
        em.flush();
        assertThat(jdbc.queryForObject("SELECT name FROM member WHERE id = ?", String.class, id)).isEqualTo("Anh");
    }
}
```

```java
// RenameForRealTest.java
package com.example.demo;

import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.jdbc.core.JdbcTemplate;

import static org.assertj.core.api.Assertions.assertThat;

@SpringBootTest
class RenameForRealTest {

    @Autowired MemberService service;
    @Autowired MemberRepository members;
    @Autowired JdbcTemplate jdbc;

    @AfterEach
    void clean() { members.deleteAll(); }

    @Test
    void renames() {
        members.save(new Member("An"));
        long id = jdbc.queryForObject("SELECT MAX(id) FROM member", Long.class);
        service.rename(id, "Anh");
        assertThat(jdbc.queryForObject("SELECT name FROM member WHERE id = ?", String.class, id)).isEqualTo("Anh");
    }
}
```

Hai test kiểm tra **cùng một thứ**:

**Kết quả:**

```text
RenameWithTransactionalTest
  [PASS] renames()
RenameForRealTest
  [FAIL] renames()
      expected: "Anh"
       but was: "An"

Tests run: 2, Failures: 1
```

Service quên `@Transactional`, nên trong ứng dụng thật tên **không hề đổi**. Test thứ nhất vẫn xanh, vì chính nó đã cho service mượn transaction. Những thứ khác bị che theo cùng cách: `LazyInitializationException`, `@TransactionalEventListener` (không bao giờ chạy vì không có commit).

**Quy tắc**: test repository thì `@Transactional` là ổn. Test **service** thì để nó chạy như thật, tự dọn dữ liệu.

### 5.2. Mock quá tay

```java
when(members.findById(1L)).thenReturn(Optional.of(an));
when(calculator.total(any())).thenReturn(800);
assertThat(service.checkout(1L)).isEqualTo(800);
```

Test này kiểm tra... Mockito. Mọi phần có thể sai đều đã được thay bằng câu trả lời đúng. Dấu hiệu nhận biết: đổi cách viết bên trong mà kết quả không đổi, test vẫn đỏ.

![Nên giả cái gì, giữ thật cái gì](https://raw.githubusercontent.com/Winhmm/internship-interview-prep/assets/spring-advanced/07-fake.png)

---

## 6. Những chi tiết hay bị hỏi

*Phần nâng cao, lần đầu học có thể bỏ qua.*

### 6.1. Độ phủ bao nhiêu là đủ?

Độ phủ (coverage) cho biết dòng nào **đã chạy**, không cho biết kết quả **có được kiểm tra** không. Test không có `assert` nào vẫn cho 100%. Dùng nó để tìm chỗ **chưa ai đụng tới**, đừng đặt làm chỉ tiêu. Công cụ: JaCoCo.

### 6.2. Làm sao biết test có tác dụng?

Đổi `>=` thành `>` trong code rồi chạy. Không test nào đỏ thì chỗ đó chưa được bảo vệ. **PIT** làm việc này tự động cho cả dự án, gọi là mutation testing.

### 6.3. Test lúc xanh lúc đỏ thì tìm từ đâu?

Bốn nghi phạm: phụ thuộc **thứ tự** (test trước để lại dữ liệu), **thời gian** (`now()`, múi giờ máy chủ), **chạy song song** (chờ bằng `sleep`), và **mạng ngoài**. Chưa sửa được ngay thì tắt nó đi kèm một phiếu việc. Đừng để cả nhóm quen với màu đỏ.

### 6.4. H2 hay database thật?

H2 không hiểu hết cú pháp MySQL, và khóa dòng khác hẳn. Có truy vấn viết tay hay `JSON` thì dùng database thật.

Muốn vậy mà không ai phải tự cài MySQL? **Testcontainers** dùng Docker bật một MySQL mới lúc bắt đầu test, xong thì xóa đi:

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)   // đừng thay bằng H2
@Testcontainers
class ProductRepositoryMySqlTest {

    @Container
    @ServiceConnection                       // tự nối spring.datasource.* vào container này
    static MySQLContainer mysql = new MySQLContainer("mysql:8.4");

    @Autowired ProductRepository products;

    // ... các test như bình thường
}
```

(Cần Docker đang chạy, và thêm `spring-boot-testcontainers` cùng module MySQL của Testcontainers vào `pom.xml` với `scope` là `test`. Đoạn này viết theo tài liệu, chưa chạy thử. Tên package của `MySQLContainer` khác nhau giữa các bản, để IntelliJ tự thêm `import`.)

| | H2 | Testcontainers |
| :--- | :--- | :--- |
| Tốc độ | Rất nhanh | Thêm vài giây lúc bật |
| Giống máy chủ thật | Gần giống | **Giống hệt** |
| Cần Docker | Không | Có |
| Nên dùng khi | Truy vấn đơn giản | Dự án thật |

### 6.5. `RestTestClient` là gì?

Cách gọi API trong test giống `RestClient`, dùng được cho cả hai kiểu: không mở cổng, hoặc `@SpringBootTest(webEnvironment = RANDOM_PORT)` gọi qua mạng thật. Nó thay cho `TestRestTemplate`.

### 6.6. Có nên test getter, controller chỉ gọi service không?

Không. Ưu tiên chỗ có `if`, có tính toán, có tiền, có quyền, và **mọi lỗi từng xảy ra**: sửa lỗi thì viết test tái hiện nó trước.

---

## 7. Đoán kết quả

### 7.1. Mấy lần khởi động?

Mười lớp `@SpringBootTest` không cấu hình gì. Năm lớp `@SpringBootTest` có `@MockitoBean EmailSender`. Năm lớp `@WebMvcTest`, mỗi lớp một controller khác nhau.

<details>
<summary><b>Xem đáp án</b></summary>

1 + 1 + 5 = **7**. Năm lớp cùng giả `EmailSender` thì cấu hình giống nhau nên dùng chung. Năm lớp `@WebMvcTest` khác controller là năm cấu hình, nhưng mỗi cái nhẹ hơn nhiều.

</details>

### 7.2. Xanh hay đỏ?

```java
@Test
void rejectsNegativeAmount() {
    try {
        account.withdraw(-5);
    } catch (IllegalArgumentException e) {
        assertThat(e.getMessage()).contains("negative");
    }
}
```

Code **quên** kiểm tra số âm.

<details>
<summary><b>Xem đáp án</b></summary>

**Xanh.** Không có exception thì khối `catch` không chạy, chẳng có gì được kiểm tra. Viết `assertThatThrownBy(() -> account.withdraw(-5)).isInstanceOf(IllegalArgumentException.class)`: không ném là đỏ.

</details>

---

## 8. Lỗi thường gặp

| Triệu chứng | Nguyên nhân | Cách sửa |
| :--- | :--- | :--- |
| Log khởi động Spring hiện hàng chục lần | Mỗi lớp test một cấu hình | Gom vào lớp cha chung |
| Lệnh ghi nào cũng 403 trong test | Thiếu mã CSRF | `.with(csrf())` |
| `No qualifying bean` trong `@WebMvcTest` | Lát cắt không nạp service | `@MockitoBean` cho service, `@Import` cho cấu hình |
| Test xanh, chạy thật thì dữ liệu không đổi | `@Transactional` trên test che lỗi | Bỏ nó ở test service |
| Chạy một mình xanh, chạy chung đỏ | Dữ liệu test khác để lại | Dọn trong `@AfterEach`, hoặc mỗi test tự tạo dữ liệu riêng |
| Trên GitHub đỏ, trên máy xanh | Múi giờ, ngôn ngữ, thứ tự file khác nhau | Dùng `Clock`, `Locale` rõ ràng |

---

## 9. Tóm tắt nhanh

- Bộ test chậm vì Spring khởi động nhiều lần. Cấu hình giống nhau thì được dùng lại.
- Luật nghiệp vụ test bằng Java thuần. Ít `@SpringBootTest`, chung một lớp cha.
- `@WithMockUser` và `csrf()` để thử quyền. Luôn thử chiều **không được**.
- `MockRestServiceServer` giả đường dây, không giả lớp gọi.
- Nhận `Clock` thay vì gọi `now()`. Chờ bằng Awaitility, không `sleep`.
- `@Transactional` trên test có thể che lỗi thiếu `@Transactional` trong code.
- Test chưa từng đỏ thì chưa đáng tin.

---

## 10. Bài tập thực hành

> [!TIP]
> **Cách luyện:** tự làm trước, trên giấy hoặc trên máy. Bí quá 10 phút thì mở gợi ý, làm xong mới mở lời giải để so. Cách của bạn khác lời giải mà ra đúng kết quả thì vẫn đúng.

### 10.1. Dễ: Vì sao vô dụng?

```java
@Test
void createsOrder() {
    service.create(new OrderRequest("An", 2));
    System.out.println("ok");
}
```

<details>
<summary><b>Xem đáp án</b></summary>

Không kiểm tra gì. Chỉ đỏ khi có exception. Mắt người đọc chữ `ok` thì không phải kiểm thử tự động. Thêm: đơn đã được lưu với đúng tên, đúng số lượng, đúng tổng tiền.

</details>

### 10.2. Vừa: Đơn của ai nấy xem

`GET /my-orders/{id}` chỉ cho chủ đơn xem, người khác nhận 404. Viết các trường hợp cần thử, rồi viết một test bằng `@WithMockUser`.

<details>
<summary><b>Gợi ý</b></summary>

`@WithMockUser(username = "an")` cho `Principal` tên `an`.

</details>

<details>
<summary><b>Lời giải</b></summary>

Bốn trường hợp: chủ đơn xem được, **người khác** nhận 404, chưa đăng nhập nhận 401, đơn không tồn tại nhận 404 (giống hệt trường hợp hai, để không lộ).

```java
// MyOrderTest.java
package com.example.demo;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.http.HttpStatus;
import org.springframework.security.test.context.support.WithMockUser;
import org.springframework.test.web.servlet.assertj.MockMvcTester;

import static org.assertj.core.api.Assertions.assertThat;

@WebMvcTest(MyOrderController.class)
class MyOrderTest {

    @Autowired MockMvcTester mvc;

    @Test
    @WithMockUser(username = "an")
    void ownerSeesOrder() { assertThat(mvc.get().uri("/my-orders/1")).hasStatusOk().bodyText().contains("of an"); }

    @Test
    @WithMockUser(username = "an")
    void othersGetNotFound() { assertThat(mvc.get().uri("/my-orders/2")).hasStatus(HttpStatus.NOT_FOUND); }

    @Test
    @WithMockUser(username = "an")
    void unknownOrderLooksTheSame() { assertThat(mvc.get().uri("/my-orders/99")).hasStatus(HttpStatus.NOT_FOUND); }

    @Test
    void guestMustLogIn() { assertThat(mvc.get().uri("/my-orders/1")).hasStatus(HttpStatus.UNAUTHORIZED); }
}
```

**Kết quả:**

```text
MyOrderTest
  [PASS] othersGetNotFound()
  [PASS] guestMustLogIn()
  [PASS] ownerSeesOrder()
  [PASS] unknownOrderLooksTheSame()

Tests run: 4, Failures: 0
```

</details>

### 10.3. Khó: Cứu bộ test 12 phút

Dự án có 180 lớp test, 120 lớp dùng `@SpringBootTest`, mỗi lớp giả vài bean khác nhau. Chạy 12 phút, tuần nào cũng đỏ vô cớ hai lần. Bạn có một tuần. Làm gì trước?

<details>
<summary><b>Lời giải</b></summary>

1. **Đo**, nửa ngày: đếm số lần Spring khởi động trong log, liệt kê 20 lớp chậm nhất, ghi lại những test từng đỏ rồi tự xanh.
2. **Test đỏ vô cớ trước**, một ngày: chúng phá lòng tin. Tìm `sleep`, `now()`, dữ liệu dùng chung. Chưa sửa được thì tắt kèm phiếu việc.
3. **Gom cấu hình**, hai ngày: một lớp cha `IntegrationTest` với bộ bean giả **chung**: email, thanh toán, đồng hồ. 120 lớp dùng chung thì chỉ còn vài lần khởi động. Đây là chỗ được nhiều nhất.
4. **Chuyển xuống thấp hơn**, thời gian còn lại: lớp nào chỉ thử tính toán thì bỏ Spring, lớp nào chỉ thử controller thì `@WebMvcTest`.
5. Đặt giới hạn: bộ test trên GitHub quá 5 phút thì cảnh báo, để nó không phình lại.

</details>

---

## 11. Câu hỏi ôn tập

### Tốc độ

<details>
<summary><b>Câu 1:</b> Vì sao Spring không khởi động lại cho mỗi lớp test?</summary>

Nó giữ lại ứng dụng đã khởi động và dùng tiếp khi cấu hình giống hệt.

</details>

<details>
<summary><b>Câu 2:</b> Kể ba thứ làm cấu hình khác nhau.</summary>

`@MockitoBean`, `properties`, `@ActiveProfiles`. Ngoài ra có `@Import`, `@TestConfiguration`.

</details>

<details>
<summary><b>Câu 3:</b> <code>@DirtiesContext</code> làm gì, vì sao nên tránh?</summary>

Bỏ ứng dụng sau khi test xong, lớp sau phải khởi động lại, nên rất chậm.

</details>

<details>
<summary><b>Câu 4:</b> Cách hiệu quả nhất để test nhanh?</summary>

Test luật nghiệp vụ bằng Java thuần, không cần Spring.

</details>

<details>
<summary><b>Câu 5:</b> Lát cắt là gì?</summary>

Chỉ khởi động một phần, như `@WebMvcTest` cho web, `@DataJpaTest` cho database.

</details>

<details>
<summary><b>Câu 6:</b> Mười lớp cùng giả một bean giống nhau thì khởi động mấy lần?</summary>

Một lần, vì cấu hình giống nhau.

</details>

### Phân quyền

<details>
<summary><b>Câu 7:</b> <code>@WithMockUser</code> làm gì?</summary>

Đặt sẵn một người dùng đã đăng nhập cho test, không cần mật khẩu.

</details>

<details>
<summary><b>Câu 8:</b> Vì sao test lệnh ghi cần <code>csrf()</code>?</summary>

Thiếu mã CSRF thì bị 403 trước khi xét quyền, test có thể xanh vì sai lý do.

</details>

<details>
<summary><b>Câu 9:</b> Test phân quyền phải có trường hợp nào?</summary>

Cả trường hợp được phép lẫn **không** được phép, và chưa đăng nhập.

</details>

<details>
<summary><b>Câu 10:</b> API dùng token thì giả người dùng bằng gì?</summary>

`.with(jwt())` kèm quyền mong muốn.

</details>

<details>
<summary><b>Câu 11:</b> <code>MockMvcTester</code> khác <code>MockMvc</code> thế nào?</summary>

Cùng cách chạy, nhưng kiểm tra bằng `assertThat` của AssertJ và không phải khai báo exception.

</details>

### Gọi ra ngoài

<details>
<summary><b>Câu 12:</b> Vì sao không gọi API thật trong test?</summary>

Chậm, có thể tốn tiền, và đỏ khi bên kia hỏng.

</details>

<details>
<summary><b>Câu 13:</b> <code>MockRestServiceServer</code> làm gì?</summary>

Đứng sau `RestClient`, nhận lời gọi và trả câu trả lời dựng sẵn.

</details>

<details>
<summary><b>Câu 14:</b> Vì sao không nên giả luôn lớp <code>RateClient</code> để kiểm thử nó?</summary>

Địa chỉ, tên trường JSON, cách xử lý lỗi đều không được kiểm tra.

</details>

<details>
<summary><b>Câu 15:</b> Trường hợp nào đáng thử nhất khi gọi ra ngoài?</summary>

Lúc bên kia hỏng: 5xx, chậm, dữ liệu thiếu.

</details>

### Thời gian

<details>
<summary><b>Câu 16:</b> Vì sao nên nhận <code>Clock</code> thay vì gọi <code>Instant.now()</code>?</summary>

Để test đặt được thời điểm tùy ý.

</details>

<details>
<summary><b>Câu 17:</b> Tạo đồng hồ đứng yên thế nào?</summary>

`Clock.fixed(thời điểm, múi giờ)`.

</details>

<details>
<summary><b>Câu 18:</b> Giá trị nào nên thử với luật "hết hạn sau 24 giờ"?</summary>

Sát hai bên biên: 23 giờ 59 phút và đúng 24 giờ.

</details>

<details>
<summary><b>Câu 19:</b> Vì sao <code>Thread.sleep</code> trong test là dở?</summary>

Ngắn thì có lúc đỏ, dài thì test nào cũng chậm. Dùng Awaitility để hỏi lặp lại tới khi xong.

</details>

### Xanh mà sai

<details>
<summary><b>Câu 20:</b> <code>@Transactional</code> trên lớp test có tác dụng gì?</summary>

Chạy test trong một transaction và hủy mọi thay đổi khi xong.

</details>

<details>
<summary><b>Câu 21:</b> Nó che được lỗi gì?</summary>

Service quên `@Transactional`, lỗi tải chậm, và việc chạy sau commit không bao giờ xảy ra.

</details>

<details>
<summary><b>Câu 22:</b> Khi nào <code>@Transactional</code> trên test là ổn?</summary>

Khi thử repository, như `@DataJpaTest` làm sẵn.

</details>

<details>
<summary><b>Câu 23:</b> Dấu hiệu của mock quá tay?</summary>

Mọi thứ có thể sai đều bị thay, hoặc đổi cách viết bên trong là test đỏ dù kết quả đúng.

</details>

<details>
<summary><b>Câu 24:</b> Kiểm tra "phải ném exception" viết thế nào cho chắc?</summary>

`assertThatThrownBy(...)`, không dùng `try catch` trong test.

</details>

### Chất lượng

<details>
<summary><b>Câu 25:</b> Độ phủ 100% có nghĩa là hết lỗi không?</summary>

Không. Nó chỉ nói dòng đó đã chạy, không nói kết quả được kiểm tra.

</details>

<details>
<summary><b>Câu 26:</b> Mutation testing là gì?</summary>

Tự động sửa hỏng code rồi xem có test nào đỏ không.

</details>

<details>
<summary><b>Câu 27:</b> Kể bốn nguyên nhân làm test lúc xanh lúc đỏ.</summary>

Phụ thuộc thứ tự, thời gian, chạy song song, và mạng ngoài.

</details>

<details>
<summary><b>Câu 28:</b> Test đỏ vô cớ mà chưa sửa được thì làm gì?</summary>

Tắt kèm phiếu việc, đừng để cả nhóm quen bỏ qua màu đỏ.

</details>

<details>
<summary><b>Câu 29:</b> Khi nào nên dùng database thật thay cho H2?</summary>

Có truy vấn viết tay, khóa dòng, kiểu dữ liệu riêng của MySQL.

</details>

<details>
<summary><b>Câu 30:</b> Sửa một lỗi thì nên làm gì trước?</summary>

Viết test tái hiện lỗi, thấy nó đỏ, rồi mới sửa cho xanh.

</details>

---

| [« Bài 6: GraphQL](./06-graphql.md) | [Về đầu trang](#bài-7-kiểm-thử-chuyên-sâu-testing-in-depth) | [Bài 8: Cache, chạy nền và hẹn giờ »](./08-caching-async-and-scheduling.md) |
| :--- | :---: | ---: |
